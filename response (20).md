<think>
[Searching...] Rust target riscv64gc-unknown-linux-gnu tier support

[Searching...] IREE iree-compile aot vmfb iree-run-module documentation
</think>## End-to-end deployment pipeline (code → Jules/IREE optimize → package → deploy to Agni Dagger)

You’re targeting **Agni Dagger (RV64, 4 cores)** and you want a **repeatable, fully-automated pipeline** that:

1) cross-compiles the Rust “28 bricks” workspace to `riscv64gc-unknown-linux-gnu` ([doc.rust-lang.org](https://doc.rust-lang.org/rustc/platform-support/riscv64gc-unknown-linux-gnu.html?utm_source=openai))  
2) runs **Jules** as an optimization pass that emits **IREE VMFB artifacts** + patches the runtime dispatch layer ([iree.dev](https://iree.dev/developers/design-docs/vm/?utm_source=openai))  
3) packages everything into an OCI/Docker image (plus kernel artifacts as a bundle)  
4) deploys to Dagger, boots, pins workloads to cores, and exposes health/metrics

> Note on the “Docker includes kernel” requirement: containers don’t *boot* kernels; they *run on* a host kernel. The clean way to satisfy your “include Lotus Linux kernel” requirement is to ship an **OCI “update bundle”** that contains: kernel + dtb + rootfs/container image, and a **device-side agent** installs the kernel and starts the container.

---

# 0) Repo layout (opinionated, minimal moving parts)

```
lotus/
  Cargo.toml                  # workspace incl. 28 bricks
  crates/
    lotusd/                   # main daemon (HTTP + scheduler)
    buzzing_bees/             # scheduler
    hal_agni/                 # Wrench/Key HAL shims (RoCC + RVV)
    bricks/*                  # 28 bricks (Rust crates)
  jules/
    jules.toml                # rules + targets
  iree/
    models/*.mlir             # per-brick lowered graphs (input to IREE)
  kernel/
    lotus_defconfig.fragment  # kernel config fragment (RISC-V)
  docker/
    Dockerfile
  scripts/
    01_build_riscv.sh
    02_jules_optimize.sh
    03_package_oci.sh
    04_deploy_dagger.sh
    monitor.sh
    health_probe.sh
  systemd/
    lotus-agent.service
    lotusd.service
```

---

# 1) Stage 1 — Build (Rust → riscv64gc release binary)

### `scripts/01_build_riscv.sh`
```bash
#!/usr/bin/env bash
set -euo pipefail

TARGET="riscv64gc-unknown-linux-gnu"
PROFILE="release"

rustup target add "${TARGET}" >/dev/null 2>&1 || true

# Ensure a RISC-V linker exists (Debian/Ubuntu example):
# sudo apt-get install gcc-riscv64-linux-gnu g++-riscv64-linux-gnu libc6-dev-riscv64-cross
# Rust target notes: ([doc.rust-lang.org](https://doc.rust-lang.org/rustc/platform-support/riscv64gc-unknown-linux-gnu.html?utm_source=openai))

export RUSTFLAGS="-C target-cpu=generic-rv64 -C lto=thin -C codegen-units=1"

# Build the whole workspace (28 bricks compile as deps of lotusd or via workspace build)
cargo build --workspace --locked --profile "${PROFILE}" --target "${TARGET}"

# Output
BIN="target/${TARGET}/${PROFILE}/lotusd"
test -x "${BIN}"
echo "Built: ${BIN}"
```

### `.cargo/config.toml` (forces the correct linker)
```toml
[target.riscv64gc-unknown-linux-gnu]
linker = "riscv64-linux-gnu-gcc"

[build]
target = "riscv64gc-unknown-linux-gnu"
```

---

# 2) Stage 2 — Optimize (Jules + IREE AOT + INT8)

## 2.1 Jules “driver” contract
Jules is your wrapper around:
- profiling (perf/pprof or custom counters)
- hotspot identification
- generating **RoCC** calls (Wrench) and **RVV** kernels (Key)
- compiling ML graphs to **IREE VMFB** (AOT artifacts) ([iree.dev](https://iree.dev/developers/design-docs/vm/?utm_source=openai))

### `jules/jules.toml` (example)
```toml
[target]
triple = "riscv64gc-unknown-linux-gnu"
agni_wrench = true
agni_key = true
quantize = "int8"

[iree]
hal_backends = ["llvm-cpu"]           # plus your custom "agni-wrench/agni-key" if implemented
device = "local-task"
llvmcpu_target = "riscv64"
opt_level = "O3"

[hotspots]
min_percent = 2.5

[layout]
prefer_sram_mb = 2
dma_hide_ms = 40
```

### `scripts/02_jules_optimize.sh`
```bash
#!/usr/bin/env bash
set -euo pipefail

TARGET="riscv64gc-unknown-linux-gnu"
IN_BIN="target/${TARGET}/release/lotusd"
OUT_DIR="build/opt"
mkdir -p "${OUT_DIR}/vmfb" "${OUT_DIR}/bin" "${OUT_DIR}/models"

# 1) Quantize weights (placeholder hook; implement with your tooling)
# tools/quantize.py --in models/qwen72b.fp16 --out "${OUT_DIR}/models/qwen72b.int8"

# 2) Compile MLIR -> VMFB via IREE for riscv64 ([iree.dev](https://iree.dev/guides/deployment-configurations/cpu/?utm_source=openai))
for f in iree/models/*.mlir; do
  base="$(basename "$f" .mlir)"
  iree-compile \
    --iree-hal-target-backends=llvm-cpu \
    --iree-llvmcpu-target-triple=riscv64 \
    --iree-opt-level=O3 \
    "$f" -o "${OUT_DIR}/vmfb/${base}.vmfb"
done

# 3) Run Jules patching step (profiles + emits RoCC/RVV stubs + rewrites dispatch tables)
jules optimize \
  --config jules/jules.toml \
  --in-binary "${IN_BIN}" \
  --vmfb-dir "${OUT_DIR}/vmfb" \
  --out-binary "${OUT_DIR}/bin/lotusd.opt"

test -x "${OUT_DIR}/bin/lotusd.opt"
echo "Optimized binary: ${OUT_DIR}/bin/lotusd.opt"
```

Why VMFB: IREE’s compiler typically emits **VMFB** bytecode modules for its VM runtime ([iree.dev](https://iree.dev/developers/design-docs/vm/?utm_source=openai)). Cross-targeting is done via `--iree-llvmcpu-target-triple` and it supports `riscv64` ([iree.dev](https://iree.dev/guides/deployment-configurations/cpu/?utm_source=openai)).

---

# 3) Stage 3 — Package (OCI image + kernel bundle)

## 3.1 Dockerfile (riscv64 runtime image)
### `docker/Dockerfile`
```dockerfile
# syntax=docker/dockerfile:1.6

ARG TARGETPLATFORM=linux/riscv64
ARG BUILDPLATFORM=linux/amd64

FROM --platform=$BUILDPLATFORM rust:1-bookworm AS build
WORKDIR /src
COPY . .
RUN apt-get update && apt-get install -y gcc-riscv64-linux-gnu pkg-config && rm -rf /var/lib/apt/lists/*
RUN bash scripts/01_build_riscv.sh
RUN bash scripts/02_jules_optimize.sh

FROM --platform=$TARGETPLATFORM debian:bookworm-slim AS runtime
WORKDIR /opt/lotus
RUN useradd -r -u 10001 lotus
COPY --from=build /src/build/opt/bin/lotusd.opt /opt/lotus/bin/lotusd
COPY --from=build /src/build/opt/vmfb /opt/lotus/vmfb
COPY --from=build /src/build/opt/models /opt/lotus/models
COPY scripts/health_probe.sh /opt/lotus/bin/health_probe.sh
RUN chmod +x /opt/lotus/bin/* && chown -R lotus:lotus /opt/lotus

USER lotus
EXPOSE 8080 9091
HEALTHCHECK --interval=10s --timeout=2s --retries=3 CMD ["/opt/lotus/bin/health_probe.sh"]
ENTRYPOINT ["/opt/lotus/bin/lotusd"]
```

## 3.2 Package kernel artifacts into the same “update bundle”
### `scripts/03_package_oci.sh`
```bash
#!/usr/bin/env bash
set -euo pipefail

TAG="${1:-lotus:dagger}"
OUT="dist"
mkdir -p "${OUT}"

# Build riscv64 image (buildx required)
docker buildx build --platform linux/riscv64 -f docker/Dockerfile -t "${TAG}" --load .

# Export OCI image tar (handy for airgapped scp)
docker save "${TAG}" -o "${OUT}/lotus_image.tar"

# Kernel artifacts (built separately via your kernel toolchain)
# Expect:
#   kernel/out/vmlinuz
#   kernel/out/agni.dtb
#   kernel/out/modules.tar.zst
tar -C kernel/out -czf "${OUT}/lotus_kernel_bundle.tgz" vmlinuz agni.dtb modules.tar.zst

echo "Wrote:"
echo "  ${OUT}/lotus_image.tar"
echo "  ${OUT}/lotus_kernel_bundle.tgz"
```

---

# 4) Stage 4 — Deploy (send → install kernel → boot → start scheduler → wake General)

### `scripts/04_deploy_dagger.sh`
```bash
#!/usr/bin/env bash
set -euo pipefail

DAGGER_HOST="${DAGGER_HOST:-root@dagger.local}"
DIST="${DIST:-dist}"
IMG_TAR="${DIST}/lotus_image.tar"
KERNEL_BUNDLE="${DIST}/lotus_kernel_bundle.tgz"

# 1) Copy artifacts
scp "${IMG_TAR}" "${KERNEL_BUNDLE}" "${DAGGER_HOST}:/opt/lotus/update/"

# 2) Remote install: load image, install kernel, reboot
ssh "${DAGGER_HOST}" bash -lc "
set -euo pipefail
mkdir -p /opt/lotus/update /opt/lotus/state

# Load container image (containerd/nerdctl example; replace with docker/podman as needed)
if command -v nerdctl >/dev/null; then
  nerdctl load -i /opt/lotus/update/lotus_image.tar
fi

# Install kernel bundle (device-specific: copy vmlinuz+dtb, update bootloader)
tar -C /opt/lotus/update -xzf /opt/lotus/update/lotus_kernel_bundle.tgz
install -m 0644 /opt/lotus/update/vmlinuz /boot/vmlinuz-lotus
install -m 0644 /opt/lotus/update/agni.dtb /boot/agni.dtb

# Example bootloader hook (stub):
# /usr/sbin/agni-bootctl set-kernel /boot/vmlinuz-lotus --dtb /boot/agni.dtb

systemctl enable lotus-agent.service || true
systemctl restart lotus-agent.service || true

reboot
"
```

---

# 5) Buzzing Bees scheduler (core pinning + task graph)

## 5.1 Core mapping implementation (Rust)
### `crates/buzzing_bees/src/lib.rs`
```rust
use std::{sync::Arc, time::Instant};
use tokio::{sync::mpsc, task::JoinHandle};

#[derive(Clone, Copy, Debug)]
pub enum CoreRole { Foreman0, Wrench1, Key2, Spare3 }

#[derive(Clone, Debug)]
pub struct Query { pub text: String, pub domain: String }

#[derive(Clone, Debug)]
pub struct BrickJob { pub brick_id: u8, pub payload: Vec<u8> }

#[derive(Clone, Debug)]
pub struct BrickResult { pub brick_id: u8, pub score: f32, pub bytes: Vec<u8> }

pub struct Scheduler {
  tx_wrench: mpsc::Sender<BrickJob>,
  tx_key: mpsc::Sender<BrickJob>,
  tx_spare: mpsc::Sender<BrickJob>,
}

impl Scheduler {
  pub fn new() -> (Self, Workers) {
    let (tx_wrench, rx_wrench) = mpsc::channel(64);
    let (tx_key, rx_key) = mpsc::channel(64);
    let (tx_spare, rx_spare) = mpsc::channel(64);

    let workers = Workers {
      wrench: spawn_pinned(CoreRole::Wrench1, rx_wrench, crate::worker::run_wrench),
      key:    spawn_pinned(CoreRole::Key2,    rx_key,    crate::worker::run_key),
      spare:  spawn_pinned(CoreRole::Spare3,  rx_spare,  crate::worker::run_spare),
    };

    (Self { tx_wrench, tx_key, tx_spare }, workers)
  }

  pub async fn run_query(&self, q: Query) -> Vec<BrickResult> {
    // Task 1: load specialist bricks (implicit: warm caches, vmfb modules)
    // Task 2: parse user query
    let parsed = crate::planner::parse(&q);

    // Task 3: select optimal bricks
    let plan = crate::planner::select_bricks(&parsed);

    // Task 4: execute in parallel (Foreman dispatches)
    let t0 = Instant::now();
    let mut out = Vec::with_capacity(plan.len());

    for job in plan {
      let lane = crate::planner::lane_for(&job); // Wrench vs Key vs Spare
      match lane {
        crate::planner::Lane::Wrench => { let _ = self.tx_wrench.send(job).await; }
        crate::planner::Lane::Key    => { let _ = self.tx_key.send(job).await; }
        crate::planner::Lane::Spare  => { let _ = self.tx_spare.send(job).await; }
      }
    }

    // Task 5/6: gather + synthesis (simplified; real code collects via result channels)
    out.extend(crate::synthesis::collect_and_rank().await);
    crate::synthesis::finalize(out, t0.elapsed())
  }
}

pub struct Workers { pub wrench: JoinHandle<()>, pub key: JoinHandle<()>, pub spare: JoinHandle<()> }

fn spawn_pinned<F, Fut>(role: CoreRole, mut rx: mpsc::Receiver<BrickJob>, f: F) -> JoinHandle<()>
where
  F: Fn(mpsc::Receiver<BrickJob>) -> Fut + Send + Sync + 'static,
  Fut: std::future::Future<Output=()> + Send + 'static
{
  tokio::spawn(async move {
    crate::affinity::pin(role);
    f(rx).await
  })
}
```

### `crates/buzzing_bees/src/affinity.rs`
```rust
pub fn pin(role: super::CoreRole) {
  // Minimal Linux affinity pinning; replace with `core_affinity` crate if preferred.
  // Core mapping:
  // 0 Foreman (scheduler + async I/O)
  // 1 Wrench (systolic/RoCC)
  // 2 Key (RVV)
  // 3 Spare (lb/failover)
  let cpu = match role {
    super::CoreRole::Foreman0 => 0,
    super::CoreRole::Wrench1 => 1,
    super::CoreRole::Key2 => 2,
    super::CoreRole::Spare3 => 3,
  };

  unsafe {
    let mut set: libc::cpu_set_t = std::mem::zeroed();
    libc::CPU_ZERO(&mut set);
    libc::CPU_SET(cpu, &mut set);
    libc::sched_setaffinity(0, std::mem::size_of::<libc::cpu_set_t>(), &set);
  }
}
```

## 5.2 Enabling RVV in userspace (Key core)
Linux exposes control over the RISC‑V Vector extension via `prctl(PR_RISCV_V_SET_CONTROL, ...)` ([docs.kernel.org](https://docs.kernel.org/6.5/riscv/vector.html?utm_source=openai)). Your Key worker should call a small helper at startup to ensure V is enabled for that thread (and inherited only when you want it).

---

# 6) Jules/IREE integration code (runtime dispatch hooks)

You’ll typically:
- load VMFB modules (one per brick) at startup
- dispatch “dense compute” to:
  - **Wrench** via RoCC interface (custom driver / `/dev/agni_wrench`)
  - **Key** via RVV kernels (or IREE CPU path that autovectorizes + your RVV intrinsics)
- keep the Foreman thread doing async I/O + orchestration to hide DMA latency

### `crates/hal_agni/src/lib.rs` (sketch)
```rust
pub mod rocc_wrench;
pub mod rvv_key;

pub enum Lane { Cpu, Wrench, Key }

pub fn dispatch(lane: Lane, op: &[u8]) -> anyhow::Result<Vec<u8>> {
  match lane {
    Lane::Cpu => Ok(op.to_vec()),
    Lane::Wrench => rocc_wrench::submit(op),
    Lane::Key => rvv_key::run(op),
  }
}
```

---

# 7) Lotus Linux kernel config (fragment)

Your spec says “ARM-optimized kernel” but the target is **RISC‑V**; below is a **RISC‑V-focused fragment** (apply on top of a known-good defconfig).

### `kernel/lotus_defconfig.fragment`
```text
# RISC-V base
CONFIG_RISCV=y
CONFIG_64BIT=y
CONFIG_SMP=y
CONFIG_NR_CPUS=4

# Preemption / latency (tune as needed)
CONFIG_PREEMPT=y
CONFIG_HZ_1000=y

# DMA / IOMMU knobs (device-specific)
CONFIG_DMA_SHARED_BUFFER=y
CONFIG_DMABUF_HEAPS=y

# Containers / minimal OCI runtime
CONFIG_CGROUPS=y
CONFIG_NAMESPACES=y
CONFIG_OVERLAY_FS=y

# Networking essentials
CONFIG_NET=y
CONFIG_INET=y

# Vector extension support is largely userspace-controlled (prctl interface) ([docs.kernel.org](https://docs.kernel.org/6.5/riscv/vector.html?utm_source=openai))
```

---

# 8) Monitoring + health checks

### `scripts/health_probe.sh` (container healthcheck)
```bash
#!/usr/bin/env bash
set -euo pipefail
# Expect lotusd to expose a local health endpoint
curl -fsS http://127.0.0.1:8080/healthz >/dev/null
```

### `scripts/monitor.sh` (simple node stats; can be textfile-exported)
```bash
#!/usr/bin/env bash
set -euo pipefail

OUT="${1:-/var/lib/node_exporter/textfile_collector/lotus.prom}"
TS=$(date +%s)

CPU_IDLE=$(awk '/cpu /{print $5}' /proc/stat)
MEM_AVAIL=$(awk '/MemAvailable/{print $2}' /proc/meminfo)

cat > "${OUT}" <<EOF
# HELP lotus_cpu_idle_jiffies CPU idle jiffies
# TYPE lotus_cpu_idle_jiffies gauge
lotus_cpu_idle_jiffies ${CPU_IDLE} ${TS}

# HELP lotus_mem_available_kb MemAvailable (kB)
# TYPE lotus_mem_available_kb gauge
lotus_mem_available_kb ${MEM_AVAIL} ${TS}
EOF
```

---

# 9) Deployment checklist (Phase 2–4)

**Build host (CI or dev machine)**
- [ ] `rustup target add riscv64gc-unknown-linux-gnu` ([doc.rust-lang.org](https://doc.rust-lang.org/rustc/platform-support/riscv64gc-unknown-linux-gnu.html?utm_source=openai))  
- [ ] RISC‑V cross linker installed (`riscv64-linux-gnu-gcc`)
- [ ] `iree-compile` available; verify `iree-compile --iree-llvmcpu-list-targets` includes `riscv64` ([iree.dev](https://iree.dev/guides/deployment-configurations/cpu/?utm_source=openai))  
- [ ] Run `scripts/01_build_riscv.sh`
- [ ] Run `scripts/02_jules_optimize.sh`
- [ ] Run `scripts/03_package_oci.sh`

**On Agni Dagger**
- [ ] `lotus-agent` present (systemd service) to apply kernel bundle + start container
- [ ] Kernel updated (vmlinuz + dtb installed), reboot successful
- [ ] `lotusd` starts, pins threads to cores 0–3, enables RVV on Key thread as policy ([docs.kernel.org](https://docs.kernel.org/6.5/riscv/vector.html?utm_source=openai))  
- [ ] `/healthz` returns 200 and `/metrics` exports counters
- [ ] “Wake The General (Qwen‑72B)” step validates: weights found, INT8 path selected, first-token latency within target

---

If you want this to be *fully CI-ready*, the next step is wiring these scripts into a single pipeline (GitHub Actions/GitLab CI) that:
- builds with caching
- produces signed artifacts (image tar + kernel bundle)
- pushes to a registry (or scp’s to a staging server)
- triggers the Dagger agent with an atomic A/B update model.