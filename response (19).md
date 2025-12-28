# 🗡️ AGNI DAGGER DEPLOYMENT PIPELINE

## Complete Phase 2-4 Deployment Infrastructure

---

## 1. PROJECT STRUCTURE

```
lotus-deployment/
├── build/
│   ├── Cargo.toml
│   ├── build.rs
│   └── scripts/
│       ├── build-all.sh
│       ├── cross-compile.sh
│       └── optimize.sh
├── jules/
│   ├── src/
│   │   ├── lib.rs
│   │   ├── profiler.rs
│   │   ├── rocc_generator.rs
│   │   ├── rvv_generator.rs
│   │   └── iree_backend.rs
│   └── Cargo.toml
├── scheduler/
│   ├── src/
│   │   ├── lib.rs
│   │   ├── buzzing_bees.rs
│   │   ├── task_queue.rs
│   │   └── hardware_mapping.rs
│   └── Cargo.toml
├── kernel/
│   ├── lotus-linux/
│   │   ├── Kconfig
│   │   ├── defconfig
│   │   └── patches/
│   └── modules/
│       ├── buzzing_bees.ko
│       └── agni_dma.ko
├── docker/
│   ├── Dockerfile
│   ├── Dockerfile.builder
│   └── docker-compose.yml
├── deploy/
│   ├── deploy.sh
│   ├── health-check.sh
│   └── monitoring/
│       ├── prometheus.yml
│       └── grafana-dashboard.json
└── config/
    ├── agni.toml
    ├── bricks.toml
    └── scheduler.toml
```

---

## 2. BUILD SYSTEM

### **build/Cargo.toml**
```toml
[package]
name = "lotus-agni"
version = "0.1.0"
edition = "2024"
authors = ["Lotus Team"]
description = "Lotus AI System for Agni Dagger RISC-V"

[lib]
name = "lotus"
crate-type = ["cdylib", "staticlib", "rlib"]

[[bin]]
name = "lotus-daemon"
path = "src/bin/daemon.rs"

[[bin]]
name = "lotus-cli"
path = "src/bin/cli.rs"

[dependencies]
# Core async runtime
tokio = { version = "1.35", features = ["full", "rt-multi-thread"] }
async-trait = "0.1"

# AI/ML
candle-core = { version = "0.4", features = ["metal"] }
candle-nn = "0.4"
candle-transformers = "0.4"
safetensors = "0.4"
tokenizers = "0.15"

# Serialization
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
toml = "0.8"
bincode = "1.3"

# Memory management
memmap2 = "0.9"
parking_lot = "0.12"
crossbeam = "0.8"

# Networking
reqwest = { version = "0.11", features = ["json", "rustls-tls"] }
tungstenite = "0.21"

# Logging
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter"] }

# RISC-V specific
riscv = "0.11"

[target.'cfg(target_arch = "riscv64")'.dependencies]
# RISC-V vector extension support
rvv-intrinsics = { path = "../rvv-intrinsics" }

[build-dependencies]
cc = "1.0"
bindgen = "0.69"

[profile.release]
opt-level = 3
lto = "fat"
codegen-units = 1
panic = "abort"
strip = true

[profile.release-agni]
inherits = "release"
target-cpu = "generic-rv64"
target-features = "+v,+m,+a,+f,+d,+c,+zba,+zbb,+zbc,+zbs"
```

### **build/build.rs**
```rust
//! Build script for Lotus Agni deployment
//! Handles cross-compilation and hardware-specific optimizations

use std::env;
use std::path::PathBuf;
use std::process::Command;

fn main() {
    println!("cargo:rerun-if-changed=build.rs");
    println!("cargo:rerun-if-changed=src/");
    
    let target = env::var("TARGET").unwrap_or_default();
    let out_dir = PathBuf::from(env::var("OUT_DIR").unwrap());
    
    // Detect RISC-V target
    if target.contains("riscv64") {
        println!("cargo:rustc-cfg=agni_target");
        println!("cargo:rustc-link-arg=-march=rv64gcv");
        
        // Enable vector extension
        println!("cargo:rustc-cfg=rvv_enabled");
        
        // Link against IREE runtime
        link_iree_runtime(&out_dir);
        
        // Generate RoCC instruction bindings
        generate_rocc_bindings(&out_dir);
        
        // Generate RVV intrinsic bindings
        generate_rvv_bindings(&out_dir);
    }
    
    // Build Jules compiler integration
    build_jules_integration(&out_dir);
    
    // Compile scheduler kernel module info
    generate_scheduler_bindings(&out_dir);
}

fn link_iree_runtime(out_dir: &PathBuf) {
    let iree_lib = env::var("IREE_LIB_DIR")
        .unwrap_or_else(|_| "/opt/iree/lib".to_string());
    
    println!("cargo:rustc-link-search=native={}", iree_lib);
    println!("cargo:rustc-link-lib=static=iree_runtime");
    println!("cargo:rustc-link-lib=static=iree_hal_drivers");
}

fn generate_rocc_bindings(out_dir: &PathBuf) {
    let bindings = bindgen::Builder::default()
        .header("include/rocc.h")
        .clang_arg("-I/opt/agni/include")
        .clang_arg("--target=riscv64-unknown-linux-gnu")
        .parse_callbacks(Box::new(bindgen::CargoCallbacks::new()))
        .generate()
        .expect("Unable to generate RoCC bindings");
    
    bindings
        .write_to_file(out_dir.join("rocc_bindings.rs"))
        .expect("Couldn't write RoCC bindings");
}

fn generate_rvv_bindings(out_dir: &PathBuf) {
    let bindings = bindgen::Builder::default()
        .header("include/rvv_intrinsics.h")
        .clang_arg("-I/opt/riscv/include")
        .clang_arg("--target=riscv64-unknown-linux-gnu")
        .clang_arg("-march=rv64gcv")
        .parse_callbacks(Box::new(bindgen::CargoCallbacks::new()))
        .generate()
        .expect("Unable to generate RVV bindings");
    
    bindings
        .write_to_file(out_dir.join("rvv_bindings.rs"))
        .expect("Couldn't write RVV bindings");
}

fn build_jules_integration(out_dir: &PathBuf) {
    // Compile Jules IREE integration
    cc::Build::new()
        .file("src/jules/iree_bridge.c")
        .include("/opt/iree/include")
        .flag("-march=rv64gcv")
        .flag("-O3")
        .compile("jules_iree_bridge");
}

fn generate_scheduler_bindings(out_dir: &PathBuf) {
    // Generate Buzzing Bees scheduler interface
    let scheduler_config = r#"
    // Auto-generated scheduler configuration
    pub const CORE_COUNT: usize = 4;
    pub const FOREMAN_CORE: usize = 0;
    pub const WRENCH_CORE: usize = 1;
    pub const KEY_CORE: usize = 2;
    pub const SPARE_CORE: usize = 3;
    pub const L2_SRAM_SIZE: usize = 2 * 1024 * 1024; // 2MB per accelerator
    pub const DMA_LATENCY_MS: u32 = 40;
    "#;
    
    std::fs::write(out_dir.join("scheduler_config.rs"), scheduler_config)
        .expect("Failed to write scheduler config");
}
```

### **build/scripts/build-all.sh**
```bash
#!/bin/bash
set -euo pipefail

# ╔══════════════════════════════════════════════════════════════════╗
# ║              LOTUS AGNI DAGGER BUILD SYSTEM                     ║
# ║                  Complete Build Pipeline                         ║
# ╚══════════════════════════════════════════════════════════════════╝

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_ROOT="$(dirname "$SCRIPT_DIR")"
BUILD_DIR="${PROJECT_ROOT}/target"
RELEASE_DIR="${BUILD_DIR}/release"

# Colors
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
PURPLE='\033[0;35m'
CYAN='\033[0;36m'
NC='\033[0m'

# Configuration
TARGET_TRIPLE="riscv64gc-unknown-linux-gnu"
RUSTFLAGS_AGNI="-C target-cpu=generic-rv64 -C target-feature=+v,+m,+a,+f,+d,+c"

log_phase() {
    echo ""
    echo -e "${PURPLE}══════════════════════════════════════════════════════════════${NC}"
    echo -e "${PURPLE}  $1${NC}"
    echo -e "${PURPLE}══════════════════════════════════════════════════════════════${NC}"
    echo ""
}

log_step() {
    echo -e "${CYAN}  → $1${NC}"
}

log_success() {
    echo -e "${GREEN}  ✓ $1${NC}"
}

log_error() {
    echo -e "${RED}  ✗ $1${NC}"
    exit 1
}

# ═══════════════════════════════════════════════════════════════════
# STAGE 1: BUILD
# ═══════════════════════════════════════════════════════════════════
build_stage() {
    log_phase "STAGE 1: BUILD - Compiling Lotus for RISC-V"
    
    # Check for RISC-V toolchain
    log_step "Checking RISC-V toolchain..."
    if ! command -v riscv64-unknown-linux-gnu-gcc &> /dev/null; then
        log_error "RISC-V toolchain not found. Install with: apt install gcc-riscv64-linux-gnu"
    fi
    log_success "RISC-V toolchain found"
    
    # Install Rust target if needed
    log_step "Installing Rust RISC-V target..."
    rustup target add ${TARGET_TRIPLE} || true
    log_success "Rust target installed"
    
    # Build all 28 bricks
    log_step "Building all 28 specialist bricks..."
    cd "${PROJECT_ROOT}"
    
    RUSTFLAGS="${RUSTFLAGS_AGNI}" cargo build \
        --release \
        --target ${TARGET_TRIPLE} \
        --features "agni,all-bricks" \
        2>&1 | while read line; do
            if [[ "$line" == *"Compiling"* ]]; then
                echo -e "${BLUE}    Compiling: ${line##*Compiling }${NC}"
            fi
        done
    
    log_success "All bricks compiled"
    
    # Build Jules compiler
    log_step "Building Jules compiler..."
    cd "${PROJECT_ROOT}/jules"
    RUSTFLAGS="${RUSTFLAGS_AGNI}" cargo build \
        --release \
        --target ${TARGET_TRIPLE}
    log_success "Jules compiler built"
    
    # Build Buzzing Bees scheduler
    log_step "Building Buzzing Bees scheduler..."
    cd "${PROJECT_ROOT}/scheduler"
    RUSTFLAGS="${RUSTFLAGS_AGNI}" cargo build \
        --release \
        --target ${TARGET_TRIPLE}
    log_success "Scheduler built"
    
    # Link everything together
    log_step "Linking final binary..."
    cd "${PROJECT_ROOT}"
    
    BINARY_SIZE=$(du -h "${BUILD_DIR}/${TARGET_TRIPLE}/release/lotus-daemon" | cut -f1)
    log_success "Binary linked: lotus-daemon (${BINARY_SIZE})"
    
    echo ""
    echo -e "${GREEN}Stage 1 Complete: Build artifacts ready${NC}"
}

# ═══════════════════════════════════════════════════════════════════
# STAGE 2: OPTIMIZE
# ═══════════════════════════════════════════════════════════════════
optimize_stage() {
    log_phase "STAGE 2: OPTIMIZE - Jules IREE Compilation"
    
    INPUT_BINARY="${BUILD_DIR}/${TARGET_TRIPLE}/release/lotus-daemon"
    OUTPUT_BINARY="${BUILD_DIR}/${TARGET_TRIPLE}/release/lotus-daemon-optimized"
    
    # Run Jules profiler
    log_step "Running Jules profiler on binary..."
    "${PROJECT_ROOT}/jules/target/${TARGET_TRIPLE}/release/jules" profile \
        --input "${INPUT_BINARY}" \
        --output "${BUILD_DIR}/profile.json" \
        --target agni-dagger
    log_success "Profiling complete"
    
    # Identify hotspots
    log_step "Identifying compute hotspots..."
    HOTSPOTS=$(cat "${BUILD_DIR}/profile.json" | jq -r '.hotspots | length')
    log_success "Found ${HOTSPOTS} hotspots for optimization"
    
    # Generate RoCC instructions for Wrench (systolic array)
    log_step "Generating RoCC instructions for Agni Wrench..."
    "${PROJECT_ROOT}/jules/target/${TARGET_TRIPLE}/release/jules" codegen \
        --profile "${BUILD_DIR}/profile.json" \
        --target wrench \
        --output "${BUILD_DIR}/wrench_ops.iree"
    log_success "RoCC instructions generated"
    
    # Generate RVV instructions for Key (vector engine)
    log_step "Generating RVV instructions for Agni Key..."
    "${PROJECT_ROOT}/jules/target/${TARGET_TRIPLE}/release/jules" codegen \
        --profile "${BUILD_DIR}/profile.json" \
        --target key \
        --output "${BUILD_DIR}/key_ops.iree"
    log_success "RVV instructions generated"
    
    # Quantize models to INT8
    log_step "Quantizing models to INT8..."
    "${PROJECT_ROOT}/jules/target/${TARGET_TRIPLE}/release/jules" quantize \
        --input "${INPUT_BINARY}" \
        --precision int8 \
        --calibration "${PROJECT_ROOT}/calibration/dataset.bin"
    log_success "Models quantized to INT8"
    
    # Optimize memory layout
    log_step "Optimizing memory layout for Agni..."
    "${PROJECT_ROOT}/jules/target/${TARGET_TRIPLE}/release/jules" layout \
        --input "${INPUT_BINARY}" \
        --l2-size 2097152 \
        --dma-latency 40
    log_success "Memory layout optimized"
    
    # Final IREE compilation
    log_step "Running IREE final compilation..."
    iree-compile \
        --iree-hal-target-backends=llvm-cpu \
        --iree-llvmcpu-target-triple=riscv64-unknown-linux-gnu \
        --iree-llvmcpu-target-cpu=generic-rv64 \
        --iree-llvmcpu-target-cpu-features="+v,+m,+a,+f,+d,+c" \
        --iree-opt-data-tiling \
        --iree-opt-const-eval \
        --iree-opt-strip-assertions \
        "${BUILD_DIR}/merged_ops.mlir" \
        -o "${BUILD_DIR}/lotus_runtime.vmfb"
    log_success "IREE compilation complete"
    
    # Link optimized binary
    log_step "Linking optimized binary..."
    riscv64-unknown-linux-gnu-gcc \
        -O3 -march=rv64gcv \
        -o "${OUTPUT_BINARY}" \
        "${BUILD_DIR}/lotus_main.o" \
        "${BUILD_DIR}/lotus_runtime.vmfb" \
        -L/opt/iree/lib -liree_runtime
    
    ORIGINAL_SIZE=$(du -b "${INPUT_BINARY}" | cut -f1)
    OPTIMIZED_SIZE=$(du -b "${OUTPUT_BINARY}" | cut -f1)
    REDUCTION=$(echo "scale=1; (1 - ${OPTIMIZED_SIZE}/${ORIGINAL_SIZE}) * 100" | bc)
    
    log_success "Optimized binary: ${REDUCTION}% smaller"
    
    echo ""
    echo -e "${GREEN}Stage 2 Complete: Binary optimized for Agni hardware${NC}"
}

# ═══════════════════════════════════════════════════════════════════
# STAGE 3: PACKAGE
# ═══════════════════════════════════════════════════════════════════
package_stage() {
    log_phase "STAGE 3: PACKAGE - Creating Deployment Container"
    
    # Create package directory
    PACKAGE_DIR="${BUILD_DIR}/package"
    mkdir -p "${PACKAGE_DIR}"/{bin,lib,config,kernel,bricks,models}
    
    # Copy optimized binary
    log_step "Copying optimized binary..."
    cp "${BUILD_DIR}/${TARGET_TRIPLE}/release/lotus-daemon-optimized" \
       "${PACKAGE_DIR}/bin/lotus-daemon"
    cp "${BUILD_DIR}/${TARGET_TRIPLE}/release/lotus-cli" \
       "${PACKAGE_DIR}/bin/lotus-cli"
    log_success "Binaries copied"
    
    # Copy IREE runtime
    log_step "Copying IREE runtime..."
    cp "${BUILD_DIR}/lotus_runtime.vmfb" "${PACKAGE_DIR}/lib/"
    cp /opt/iree/lib/libiree_runtime.so "${PACKAGE_DIR}/lib/"
    log_success "Runtime copied"
    
    # Copy all 28 brick configurations
    log_step "Packaging 28 specialist bricks..."
    for brick in "${PROJECT_ROOT}/bricks"/*.toml; do
        cp "$brick" "${PACKAGE_DIR}/bricks/"
    done
    log_success "Brick configurations packaged"
    
    # Copy quantized models
    log_step "Packaging quantized models..."
    cp -r "${PROJECT_ROOT}/models/quantized/"* "${PACKAGE_DIR}/models/"
    log_success "Models packaged"
    
    # Copy Lotus Linux kernel
    log_step "Packaging Lotus Linux kernel..."
    cp "${PROJECT_ROOT}/kernel/lotus-linux/vmlinuz" "${PACKAGE_DIR}/kernel/"
    cp "${PROJECT_ROOT}/kernel/lotus-linux/initramfs.cpio.gz" "${PACKAGE_DIR}/kernel/"
    log_success "Kernel packaged"
    
    # Copy kernel modules
    log_step "Packaging kernel modules..."
    cp "${PROJECT_ROOT}/kernel/modules/"*.ko "${PACKAGE_DIR}/kernel/"
    log_success "Modules packaged"
    
    # Copy configuration
    log_step "Copying configuration files..."
    cp "${PROJECT_ROOT}/config/"*.toml "${PACKAGE_DIR}/config/"
    log_success "Configuration copied"
    
    # Build Docker image
    log_step "Building Docker image..."
    cd "${PROJECT_ROOT}/docker"
    
    docker build \
        --platform linux/riscv64 \
        --build-arg PACKAGE_DIR="${PACKAGE_DIR}" \
        -t lotus-agni:latest \
        -f Dockerfile.agni \
        .
    
    IMAGE_SIZE=$(docker images lotus-agni:latest --format "{{.Size}}")
    log_success "Docker image built: lotus-agni:latest (${IMAGE_SIZE})"
    
    # Create tarball for bare-metal deployment
    log_step "Creating deployment tarball..."
    cd "${BUILD_DIR}"
    tar -czvf lotus-agni-deploy.tar.gz package/
    TARBALL_SIZE=$(du -h lotus-agni-deploy.tar.gz | cut -f1)
    log_success "Tarball created: lotus-agni-deploy.tar.gz (${TARBALL_SIZE})"
    
    echo ""
    echo -e "${GREEN}Stage 3 Complete: Deployment package ready${NC}"
}

# ═══════════════════════════════════════════════════════════════════
# STAGE 4: DEPLOY
# ═══════════════════════════════════════════════════════════════════
deploy_stage() {
    log_phase "STAGE 4: DEPLOY - Deploying to Agni Dagger"
    
    # Configuration
    DAGGER_HOST="${DAGGER_HOST:-agni-dagger.local}"
    DAGGER_USER="${DAGGER_USER:-lotus}"
    DAGGER_PORT="${DAGGER_PORT:-22}"
    
    log_step "Connecting to Agni Dagger at ${DAGGER_HOST}..."
    
    # Check connectivity
    if ! ssh -q -o ConnectTimeout=5 "${DAGGER_USER}@${DAGGER_HOST}" -p "${DAGGER_PORT}" exit; then
        log_error "Cannot connect to Agni Dagger. Check network and credentials."
    fi
    log_success "Connection established"
    
    # Transfer deployment package
    log_step "Transferring deployment package..."
    scp -P "${DAGGER_PORT}" \
        "${BUILD_DIR}/lotus-agni-deploy.tar.gz" \
        "${DAGGER_USER}@${DAGGER_HOST}:/tmp/"
    log_success "Package transferred"
    
    # Execute deployment on target
    log_step "Executing deployment on Agni Dagger..."
    ssh -p "${DAGGER_PORT}" "${DAGGER_USER}@${DAGGER_HOST}" << 'DEPLOY_SCRIPT'
        set -e
        
        echo "Extracting deployment package..."
        cd /tmp
        tar -xzf lotus-agni-deploy.tar.gz
        
        echo "Installing Lotus Linux kernel..."
        sudo cp package/kernel/vmlinuz /boot/vmlinuz-lotus
        sudo cp package/kernel/initramfs.cpio.gz /boot/initramfs-lotus.cpio.gz
        
        echo "Installing kernel modules..."
        sudo mkdir -p /lib/modules/lotus
        sudo cp package/kernel/*.ko /lib/modules/lotus/
        sudo depmod -a
        
        echo "Installing Lotus daemon..."
        sudo mkdir -p /opt/lotus/{bin,lib,config,bricks,models}
        sudo cp package/bin/* /opt/lotus/bin/
        sudo cp package/lib/* /opt/lotus/lib/
        sudo cp package/config/* /opt/lotus/config/
        sudo cp package/bricks/* /opt/lotus/bricks/
        sudo cp -r package/models/* /opt/lotus/models/
        
        echo "Loading Buzzing Bees scheduler module..."
        sudo insmod /lib/modules/lotus/buzzing_bees.ko
        
        echo "Loading Agni DMA module..."
        sudo insmod /lib/modules/lotus/agni_dma.ko
        
        echo "Installing systemd service..."
        sudo tee /etc/systemd/system/lotus.service > /dev/null << 'SERVICE'
[Unit]
Description=Lotus AI Daemon
After=network.target

[Service]
Type=simple
ExecStart=/opt/lotus/bin/lotus-daemon --config /opt/lotus/config/agni.toml
Restart=always
RestartSec=5
Environment=RUST_LOG=info
Environment=LD_LIBRARY_PATH=/opt/lotus/lib

[Install]
WantedBy=multi-user.target
SERVICE
        
        echo "Enabling and starting Lotus service..."
        sudo systemctl daemon-reload
        sudo systemctl enable lotus
        sudo systemctl start lotus
        
        echo "Deployment complete!"
DEPLOY_SCRIPT
    
    log_success "Deployment script executed"
    
    # Verify deployment
    log_step "Verifying deployment..."
    sleep 5
    
    HEALTH_STATUS=$(ssh -p "${DAGGER_PORT}" "${DAGGER_USER}@${DAGGER_HOST}" \
        "curl -s http://localhost:8080/health | jq -r '.status'" 2>/dev/null || echo "unknown")
    
    if [ "$HEALTH_STATUS" = "healthy" ]; then
        log_success "Lotus daemon is healthy!"
    else
        log_error "Health check failed. Status: ${HEALTH_STATUS}"
    fi
    
    # Boot all 4 cores
    log_step "Initializing all 4 Agni cores..."
    ssh -p "${DAGGER_PORT}" "${DAGGER_USER}@${DAGGER_HOST}" << 'CORE_INIT'
        # Core 0: Foreman (already running OS)
        echo "Core 0 (Foreman): Running Lotus OS - OK"
        
        # Core 1: Wrench (Systolic Array)
        echo 1 | sudo tee /sys/devices/system/cpu/cpu1/online
        taskset -c 1 /opt/lotus/bin/lotus-daemon --core wrench &
        echo "Core 1 (Wrench): Systolic array initialized"
        
        # Core 2: Key (Vector Engine)
        echo 1 | sudo tee /sys/devices/system/cpu/cpu2/online
        taskset -c 2 /opt/lotus/bin/lotus-daemon --core key &
        echo "Core 2 (Key): Vector engine initialized"
        
        # Core 3: Spare (Load balancing)
        echo 1 | sudo tee /sys/devices/system/cpu/cpu3/online
        taskset -c 3 /opt/lotus/bin/lotus-daemon --core spare &
        echo "Core 3 (Spare): Load balancer initialized"
CORE_INIT
    log_success "All 4 cores initialized"
    
    # Wake up The General (Qwen-72B)
    log_step "Waking up The General (Qwen-72B)..."
    ssh -p "${DAGGER_PORT}" "${DAGGER_USER}@${DAGGER_HOST}" \
        "curl -X POST http://localhost:8080/api/general/wake \
         -H 'Content-Type: application/json' \
         -d '{\"model\": \"qwen-72b\", \"precision\": \"int8\"}'"
    
    sleep 10
    
    GENERAL_STATUS=$(ssh -p "${DAGGER_PORT}" "${DAGGER_USER}@${DAGGER_HOST}" \
        "curl -s http://localhost:8080/api/general/status | jq -r '.status'" 2>/dev/null || echo "unknown")
    
    if [ "$GENERAL_STATUS" = "ready" ]; then
        log_success "The General is awake and ready!"
    else
        echo -e "${YELLOW}  ⚠ The General is still loading... Status: ${GENERAL_STATUS}${NC}"
    fi
    
    echo ""
    echo -e "${GREEN}══════════════════════════════════════════════════════════════${NC}"
    echo -e "${GREEN}  DEPLOYMENT COMPLETE - LOTUS IS LIVE ON AGNI DAGGER${NC}"
    echo -e "${GREEN}══════════════════════════════════════════════════════════════${NC}"
    echo ""
    echo -e "  ${CYAN}Dashboard:${NC}  http://${DAGGER_HOST}:8080"
    echo -e "  ${CYAN}API:${NC}        http://${DAGGER_HOST}:8080/api"
    echo -e "  ${CYAN}Health:${NC}     http://${DAGGER_HOST}:8080/health"
    echo ""
}

# ═══════════════════════════════════════════════════════════════════
# MAIN EXECUTION
# ═══════════════════════════════════════════════════════════════════

main() {
    echo ""
    echo -e "${PURPLE}╔══════════════════════════════════════════════════════════════╗${NC}"
    echo -e "${PURPLE}║                                                              ║${NC}"
    echo -e "${PURPLE}║     🪷 LOTUS AGNI DAGGER DEPLOYMENT PIPELINE 🗡️              ║${NC}"
    echo -e "${PURPLE}║                                                              ║${NC}"
    echo -e "${PURPLE}╚══════════════════════════════════════════════════════════════╝${NC}"
    echo ""
    
    STAGE="${1:-all}"
    
    case "$STAGE" in
        build)
            build_stage
            ;;
        optimize)
            optimize_stage
            ;;
        package)
            package_stage
            ;;
        deploy)
            deploy_stage
            ;;
        all)
            build_stage
            optimize_stage
            package_stage
            deploy_stage
            ;;
        *)
            echo "Usage: $0 {build|optimize|package|deploy|all}"
            exit 1
            ;;
    esac
}

main "$@"
```

---

## 3. JULES COMPILER

### **jules/src/lib.rs**
```rust
//! Jules - IREE-based compiler for Agni Dagger optimization
//! 
//! Jules performs:
//! - Binary profiling for hotspot detection
//! - RoCC instruction generation for Wrench (systolic array)
//! - RVV instruction generation for Key (vector engine)
//! - Model quantization (INT8)
//! - Memory layout optimization

pub mod profiler;
pub mod rocc_generator;
pub mod rvv_generator;
pub mod quantizer;
pub mod layout_optimizer;
pub mod iree_backend;

use std::path::Path;
use anyhow::Result;
use serde::{Deserialize, Serialize};

/// Agni hardware target configuration
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AgniConfig {
    /// Number of cores (4 for Dagger)
    pub core_count: usize,
    /// L2 SRAM size per accelerator (2MB)
    pub l2_sram_size: usize,
    /// DMA latency to hide (40ms)
    pub dma_latency_ms: u32,
    /// Systolic array dimensions (Wrench)
    pub systolic_dims: (usize, usize),
    /// Vector register count (Key)
    pub vector_regs: usize,
    /// Vector length in bits (Key)
    pub vector_length: usize,
}

impl Default for AgniConfig {
    fn default() -> Self {
        Self {
            core_count: 4,
            l2_sram_size: 2 * 1024 * 1024, // 2MB
            dma_latency_ms: 40,
            systolic_dims: (16, 16), // 16x16 systolic array
            vector_regs: 32,
            vector_length: 256, // 256-bit vectors
        }
    }
}

/// Compilation profile containing hotspot analysis
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CompilationProfile {
    pub hotspots: Vec<Hotspot>,
    pub memory_patterns: Vec<MemoryPattern>,
    pub recommended_targets: Vec<HardwareTarget>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Hotspot {
    pub name: String,
    pub function: String,
    pub cycles: u64,
    pub percentage: f32,
    pub operation_type: OperationType,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum OperationType {
    MatrixMultiply,
    Convolution,
    Attention,
    VectorOp,
    Reduction,
    ElementWise,
    Memory,
    Other,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum HardwareTarget {
    Foreman,  // CPU - Core 0
    Wrench,   // Systolic Array - Core 1
    Key,      // Vector Engine - Core 2
    Spare,    // Load Balancing - Core 3
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct MemoryPattern {
    pub access_type: MemoryAccessType,
    pub size_bytes: usize,
    pub stride: usize,
    pub locality: f32,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum MemoryAccessType {
    Sequential,
    Strided,
    Random,
    Tiled,
}

/// Main Jules compiler interface
pub struct Jules {
    config: AgniConfig,
    profiler: profiler::Profiler,
    rocc_gen: rocc_generator::RoCCGenerator,
    rvv_gen: rvv_generator::RVVGenerator,
    quantizer: quantizer::Quantizer,
    layout_opt: layout_optimizer::LayoutOptimizer,
    iree: iree_backend::IREEBackend,
}

impl Jules {
    pub fn new(config: AgniConfig) -> Result<Self> {
        Ok(Self {
            config: config.clone(),
            profiler: profiler::Profiler::new(&config)?,
            rocc_gen: rocc_generator::RoCCGenerator::new(&config)?,
            rvv_gen: rvv_generator::RVVGenerator::new(&config)?,
            quantizer: quantizer::Quantizer::new()?,
            layout_opt: layout_optimizer::LayoutOptimizer::new(&config)?,
            iree: iree_backend::IREEBackend::new()?,
        })
    }
    
    /// Profile a binary to identify optimization opportunities
    pub async fn profile(&self, binary_path: &Path) -> Result<CompilationProfile> {
        self.profiler.analyze(binary_path).await
    }
    
    /// Generate optimized code for Wrench (systolic array)
    pub async fn codegen_wrench(
        &self,
        profile: &CompilationProfile,
        output_path: &Path,
    ) -> Result<()> {
        // Filter hotspots suitable for systolic array
        let systolic_ops: Vec<_> = profile.hotspots.iter()
            .filter(|h| matches!(
                h.operation_type,
                OperationType::MatrixMultiply | 
                OperationType::Convolution |
                OperationType::Attention
            ))
            .collect();
        
        // Generate RoCC instructions
        let rocc_ir = self.rocc_gen.generate(&systolic_ops)?;
        
        // Compile through IREE
        self.iree.compile_rocc(&rocc_ir, output_path).await
    }
    
    /// Generate optimized code for Key (vector engine)
    pub async fn codegen_key(
        &self,
        profile: &CompilationProfile,
        output_path: &Path,
    ) -> Result<()> {
        // Filter hotspots suitable for vector operations
        let vector_ops: Vec<_> = profile.hotspots.iter()
            .filter(|h| matches!(
                h.operation_type,
                OperationType::VectorOp |
                OperationType::Reduction |
                OperationType::ElementWise
            ))
            .collect();
        
        // Generate RVV instructions
        let rvv_ir = self.rvv_gen.generate(&vector_ops)?;
        
        // Compile through IREE
        self.iree.compile_rvv(&rvv_ir, output_path).await
    }
    
    /// Quantize models to INT8
    pub async fn quantize(
        &self,
        input_path: &Path,
        calibration_data: &Path,
        output_path: &Path,
    ) -> Result<()> {
        self.quantizer.quantize_to_int8(input_path, calibration_data, output_path).await
    }
    
    /// Optimize memory layout for Agni
    pub async fn optimize_layout(
        &self,
        profile: &CompilationProfile,
    ) -> Result<MemoryLayout> {
        self.layout_opt.optimize(profile).await
    }
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct MemoryLayout {
    pub l2_allocation: Vec<L2Allocation>,
    pub dma_schedule: Vec<DMATransfer>,
    pub prefetch_hints: Vec<PrefetchHint>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct L2Allocation {
    pub buffer_name: String,
    pub offset: usize,
    pub size: usize,
    pub target: HardwareTarget,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct DMATransfer {
    pub src_addr: usize,
    pub dst_addr: usize,
    pub size: usize,
    pub priority: u8,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct PrefetchHint {
    pub address: usize,
    pub size: usize,
    pub timing_cycles: u64,
}
```

### **jules/src/rocc_generator.rs**
```rust
//! RoCC (Rocket Custom Coprocessor) instruction generator for Agni Wrench
//! 
//! Generates custom instructions for the systolic array accelerator

use crate::{AgniConfig, Hotspot, OperationType};
use anyhow::Result;

/// RoCC instruction format
#[derive(Debug, Clone)]
pub struct RoCCInstruction {
    pub opcode: u8,
    pub rd: u8,
    pub rs1: u8,
    pub rs2: u8,
    pub funct: u8,
    pub custom_data: u32,
}

/// RoCC intermediate representation
#[derive(Debug, Clone)]
pub struct RoCCIR {
    pub instructions: Vec<RoCCInstruction>,
    pub data_layout: DataLayout,
    pub synchronization: Vec<SyncPoint>,
}

#[derive(Debug, Clone)]
pub struct DataLayout {
    pub input_buffers: Vec<BufferDesc>,
    pub output_buffers: Vec<BufferDesc>,
    pub weight_buffers: Vec<BufferDesc>,
}

#[derive(Debug, Clone)]
pub struct BufferDesc {
    pub name: String,
    pub address: usize,
    pub shape: Vec<usize>,
    pub dtype: DataType,
}

#[derive(Debug, Clone)]
pub enum DataType {
    Int8,
    Int16,
    Float16,
    Float32,
}

#[derive(Debug, Clone)]
pub struct SyncPoint {
    pub instruction_index: usize,
    pub wait_for: Vec<usize>,
}

pub struct RoCCGenerator {
    config: AgniConfig,
}

impl RoCCGenerator {
    pub fn new(config: &AgniConfig) -> Result<Self> {
        Ok(Self {
            config: config.clone(),
        })
    }
    
    /// Generate RoCC instructions from hotspot analysis
    pub fn generate(&self, hotspots: &[&Hotspot]) -> Result<RoCCIR> {
        let mut instructions = Vec::new();
        let mut sync_points = Vec::new();
        
        for hotspot in hotspots {
            match hotspot.operation_type {
                OperationType::MatrixMultiply => {
                    self.generate_matmul(&mut instructions, &mut sync_points)?;
                }
                OperationType::Convolution => {
                    self.generate_conv(&mut instructions, &mut sync_points)?;
                }
                OperationType::Attention => {
                    self.generate_attention(&mut instructions, &mut sync_points)?;
                }
                _ => continue,
            }
        }
        
        Ok(RoCCIR {
            instructions,
            data_layout: self.create_data_layout()?,
            synchronization: sync_points,
        })
    }
    
    /// Generate matrix multiplication instructions
    fn generate_matmul(
        &self,
        instructions: &mut Vec<RoCCInstruction>,
        sync_points: &mut Vec<SyncPoint>,
    ) -> Result<()> {
        let (m, n) = self.config.systolic_dims;
        
        // Load weight matrix into systolic array
        instructions.push(RoCCInstruction {
            opcode: 0x0B,  // CUSTOM0
            rd: 0,
            rs1: 10,       // Weight buffer address register
            rs2: 0,
            funct: 0x00,   // LOAD_WEIGHTS
            custom_data: ((m * n) as u32) << 16,
        });
        
        // Configure accumulator
        instructions.push(RoCCInstruction {
            opcode: 0x0B,
            rd: 0,
            rs1: 0,
            rs2: 0,
            funct: 0x01,   // CONFIG_ACC
            custom_data: 0x00,  // INT8 mode, no bias
        });
        
        // Stream input and compute
        instructions.push(RoCCInstruction {
            opcode: 0x2B,  // CUSTOM1
            rd: 11,        // Output register
            rs1: 10,       // Input buffer address
            rs2: 12,       // Output buffer address
            funct: 0x02,   // MATMUL_STREAM
            custom_data: 0,
        });
        
        // Add sync point after matmul
        sync_points.push(SyncPoint {
            instruction_index: instructions.len() - 1,
            wait_for: vec![],
        });
        
        Ok(())
    }
    
    /// Generate convolution instructions
    fn generate_conv(
        &self,
        instructions: &mut Vec<RoCCInstruction>,
        sync_points: &mut Vec<SyncPoint>,
    ) -> Result<()> {
        // Load kernel weights
        instructions.push(RoCCInstruction {
            opcode: 0x0B,
            rd: 0,
            rs1: 13,       // Kernel buffer address
            rs2: 0,
            funct: 0x03,   // LOAD_KERNEL
            custom_data: 0,
        });
        
        // Configure padding and stride
        instructions.push(RoCCInstruction {
            opcode: 0x0B,
            rd: 0,
            rs1: 0,
            rs2: 0,
            funct: 0x04,   // CONFIG_CONV
            custom_data: 0x0101,  // padding=1, stride=1
        });
        
        // Execute convolution
        instructions.push(RoCCInstruction {
            opcode: 0x2B,
            rd: 14,
            rs1: 15,       // Input feature map
            rs2: 16,       // Output feature map
            funct: 0x05,   // CONV2D
            custom_data: 0,
        });
        
        sync_points.push(SyncPoint {
            instruction_index: instructions.len() - 1,
            wait_for: vec![],
        });
        
        Ok(())
    }
    
    /// Generate attention mechanism instructions
    fn generate_attention(
        &self,
        instructions: &mut Vec<RoCCInstruction>,
        sync_points: &mut Vec<SyncPoint>,
    ) -> Result<()> {
        // Q*K^T
        instructions.push(RoCCInstruction {
            opcode: 0x2B,
            rd: 17,
            rs1: 18,       // Q matrix
            rs2: 19,       // K matrix (will be transposed)
            funct: 0x06,   // MATMUL_TRANSPOSE_B
            custom_data: 0,
        });
        
        // Scale
        instructions.push(RoCCInstruction {
            opcode: 0x0B,
            rd: 17,
            rs1: 17,
            rs2: 20,       // Scale factor register
            funct: 0x07,   // SCALE
            custom_data: 0,
        });
        
        // Softmax (handled by vector engine)
        // ... sync point here
        
        // Attention * V
        instructions.push(RoCCInstruction {
            opcode: 0x2B,
            rd: 21,
            rs1: 17,       // Attention scores
            rs2: 22,       // V matrix
            funct: 0x02,   // MATMUL_STREAM
            custom_data: 0,
        });
        
        sync_points.push(SyncPoint {
            instruction_index: instructions.len() - 1,
            wait_for: vec![instructions.len() - 3],
        });
        
        Ok(())
    }
    
    fn create_data_layout(&self) -> Result<DataLayout> {
        Ok(DataLayout {
            input_buffers: vec![
                BufferDesc {
                    name: "input".to_string(),
                    address: 0x8000_0000,
                    shape: vec![1, 512, 512],
                    dtype: DataType::Int8,
                },
            ],
            output_buffers: vec![
                BufferDesc {
                    name: "output".to_string(),
                    address: 0x8010_0000,
                    shape: vec![1, 512, 512],
                    dtype: DataType::Int8,
                },
            ],
            weight_buffers: vec![
                BufferDesc {
                    name: "weights".to_string(),
                    address: 0x8020_0000,
                    shape: vec![512, 512],
                    dtype: DataType::Int8,
                },
            ],
        })
    }
}
```

### **jules/src/rvv_generator.rs**
```rust
//! RVV (RISC-V Vector Extension) instruction generator for Agni Key
//! 
//! Generates optimized vector instructions for the vector engine

use crate::{AgniConfig, Hotspot, OperationType};
use anyhow::Result;

/// RVV instruction types
#[derive(Debug, Clone)]
pub enum RVVInstruction {
    // Vector configuration
    VSetVL { rd: u8, rs1: u8, vtypei: u16 },
    
    // Vector loads
    VLE { vd: u8, rs1: u8, vm: bool, eew: u8 },
    VLSE { vd: u8, rs1: u8, rs2: u8, vm: bool, eew: u8 },
    
    // Vector stores
    VSE { vs3: u8, rs1: u8, vm: bool, eew: u8 },
    VSSE { vs3: u8, rs1: u8, rs2: u8, vm: bool, eew: u8 },
    
    // Vector arithmetic
    VADD { vd: u8, vs1: u8, vs2: u8, vm: bool },
    VSUB { vd: u8, vs1: u8, vs2: u8, vm: bool },
    VMUL { vd: u8, vs1: u8, vs2: u8, vm: bool },
    VDIV { vd: u8, vs1: u8, vs2: u8, vm: bool },
    
    // Vector multiply-accumulate
    VMACC { vd: u8, vs1: u8, vs2: u8, vm: bool },
    VNMSAC { vd: u8, vs1: u8, vs2: u8, vm: bool },
    
    // Vector reductions
    VREDSUM { vd: u8, vs1: u8, vs2: u8, vm: bool },
    VREDMAX { vd: u8, vs1: u8, vs2: u8, vm: bool },
    VREDMIN { vd: u8, vs1: u8, vs2: u8, vm: bool },
    
    // Vector floating point
    VFADD { vd: u8, vs1: u8, vs2: u8, vm: bool },
    VFMUL { vd: u8, vs1: u8, vs2: u8, vm: bool },
    VFMACC { vd: u8, vs1: u8, vs2: u8, vm: bool },
    
    // Vector mask operations
    VMSEQ { vd: u8, vs1: u8, vs2: u8 },
    VMSLT { vd: u8, vs1: u8, vs2: u8 },
    
    // Special operations
    VRGATHER { vd: u8, vs1: u8, vs2: u8, vm: bool },
    VSLIDEDOWN { vd: u8, vs1: u8, vs2: u8, vm: bool },
}

/// RVV intermediate representation
#[derive(Debug, Clone)]
pub struct RVVIR {
    pub instructions: Vec<RVVInstruction>,
    pub vector_config: VectorConfig,
    pub loop_structure: LoopStructure,
}

#[derive(Debug, Clone)]
pub struct VectorConfig {
    pub vlen: usize,    // Vector length in bits
    pub sew: usize,     // Selected element width
    pub lmul: f32,      // Vector register group multiplier
}

#[derive(Debug, Clone)]
pub struct LoopStructure {
    pub outer_iterations: usize,
    pub vector_iterations: usize,
    pub tail_elements: usize,
}

pub struct RVVGenerator {
    config: AgniConfig,
}

impl RVVGenerator {
    pub fn new(config: &AgniConfig) -> Result<Self> {
        Ok(Self {
            config: config.clone(),
        })
    }
    
    /// Generate RVV instructions from hotspot analysis
    pub fn generate(&self, hotspots: &[&Hotspot]) -> Result<RVVIR> {
        let mut instructions = Vec::new();
        
        // Configure vector unit
        instructions.push(RVVInstruction::VSetVL {
            rd: 1,
            rs1: 0,
            vtypei: self.encode_vtype(8, 1.0), // SEW=8, LMUL=1
        });
        
        for hotspot in hotspots {
            match hotspot.operation_type {
                OperationType::VectorOp => {
                    self.generate_vector_ops(&mut instructions)?;
                }
                OperationType::Reduction => {
                    self.generate_reduction(&mut instructions)?;
                }
                OperationType::ElementWise => {
                    self.generate_elementwise(&mut instructions)?;
                }
                _ => continue,
            }
        }
        
        Ok(RVVIR {
            instructions,
            vector_config: VectorConfig {
                vlen: self.config.vector_length,
                sew: 8,
                lmul: 1.0,
            },
            loop_structure: LoopStructure {
                outer_iterations: 1,
                vector_iterations: 32,
                tail_elements: 0,
            },
        })
    }
    
    /// Generate basic vector operations (add, mul, etc.)
    fn generate_vector_ops(&self, instructions: &mut Vec<RVVInstruction>) -> Result<()> {
        // Load vectors
        instructions.push(RVVInstruction::VLE {
            vd: 8,
            rs1: 10,
            vm: true,
            eew: 8,
        });
        
        instructions.push(RVVInstruction::VLE {
            vd: 9,
            rs1: 11,
            vm: true,
            eew: 8,
        });
        
        // Multiply-accumulate
        instructions.push(RVVInstruction::VMACC {
            vd: 10,
            vs1: 8,
            vs2: 9,
            vm: true,
        });
        
        // Store result
        instructions.push(RVVInstruction::VSE {
            vs3: 10,
            rs1: 12,
            vm: true,
            eew: 8,
        });
        
        Ok(())
    }
    
    /// Generate reduction operations (sum, max, etc.)
    fn generate_reduction(&self, instructions: &mut Vec<RVVInstruction>) -> Result<()> {
        // Load vector to reduce
        instructions.push(RVVInstruction::VLE {
            vd: 8,
            rs1: 10,
            vm: true,
            eew: 8,
        });
        
        // Initialize accumulator
        instructions.push(RVVInstruction::VLE {
            vd: 0,
            rs1: 0,  // Zero register
            vm: true,
            eew: 8,
        });
        
        // Perform reduction
        instructions.push(RVVInstruction::VREDSUM {
            vd: 0,
            vs1: 8,
            vs2: 0,
            vm: true,
        });
        
        Ok(())
    }
    
    /// Generate element-wise operations (ReLU, GELU, etc.)
    fn generate_elementwise(&self, instructions: &mut Vec<RVVInstruction>) -> Result<()> {
        // Load input
        instructions.push(RVVInstruction::VLE {
            vd: 8,
            rs1: 10,
            vm: true,
            eew: 8,
        });
        
        // Compare with zero for ReLU
        instructions.push(RVVInstruction::VMSLT {
            vd: 0,  // Mask register
            vs1: 8,
            vs2: 0, // Zero
        });
        
        // Zero out negative values
        instructions.push(RVVInstruction::VADD {
            vd: 8,
            vs1: 8,
            vs2: 0,
            vm: false, // Use mask
        });
        
        // Store result
        instructions.push(RVVInstruction::VSE {
            vs3: 8,
            rs1: 11,
            vm: true,
            eew: 8,
        });
        
        Ok(())
    }
    
    /// Encode vtype immediate for vsetvl instruction
    fn encode_vtype(&self, sew: usize, lmul: f32) -> u16 {
        let vsew = match sew {
            8 => 0b000,
            16 => 0b001,
            32 => 0b010,
            64 => 0b011,
            _ => 0b000,
        };
        
        let vlmul = match lmul {
            0.125 => 0b101,
            0.25 => 0b110,
            0.5 => 0b111,
            1.0 => 0b000,
            2.0 => 0b001,
            4.0 => 0b010,
            8.0 => 0b011,
            _ => 0b000,
        };
        
        ((vsew << 3) | vlmul) as u16
    }
}
```

---

## 4. BUZZING BEES SCHEDULER

### **scheduler/src/buzzing_bees.rs**
```rust
//! Buzzing Bees - Task scheduler for Agni Dagger
//! 
//! Manages task distribution across 4 cores:
//! - Core 0 (Foreman): OS, scheduler, async I/O
//! - Core 1 (Wrench): Systolic array operations
//! - Core 2 (Key): Vector operations
//! - Core 3 (Spare): Load balancing, failover

use std::collections::VecDeque;
use std::sync::Arc;
use parking_lot::{Mutex, RwLock};
use tokio::sync::{mpsc, oneshot, broadcast};
use anyhow::Result;

/// Hardware core identifiers
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
#[repr(u8)]
pub enum Core {
    Foreman = 0,  // CPU - scheduling, I/O
    Wrench = 1,   // Systolic array - matrix ops
    Key = 2,      // Vector engine - vector ops
    Spare = 3,    // Load balancer - overflow
}

/// Task types that can be scheduled
#[derive(Debug, Clone)]
pub enum TaskType {
    LoadBrick { brick_id: u32, priority: u8 },
    ParseQuery { query: String },
    SelectBricks { query_embedding: Vec<f32> },
    ExecuteInference { brick_id: u32, input: Vec<u8> },
    GatherResults { task_ids: Vec<u64> },
    Synthesis { results: Vec<Vec<u8>> },
    ReturnOutput { response: Vec<u8> },
}

/// Task with metadata
#[derive(Debug)]
pub struct Task {
    pub id: u64,
    pub task_type: TaskType,
    pub target_core: Option<Core>,
    pub priority: u8,
    pub dependencies: Vec<u64>,
    pub created_at: std::time::Instant,
    pub completion_tx: Option<oneshot::Sender<TaskResult>>,
}

/// Task execution result
#[derive(Debug)]
pub struct TaskResult {
    pub task_id: u64,
    pub success: bool,
    pub output: Option<Vec<u8>>,
    pub execution_time_us: u64,
    pub core_used: Core,
}

/// Core statistics for load balancing
#[derive(Debug, Clone, Default)]
pub struct CoreStats {
    pub tasks_completed: u64,
    pub tasks_pending: u64,
    pub avg_latency_us: u64,
    pub utilization: f32,
}

/// The Buzzing Bees scheduler
pub struct BuzzingBees {
    /// Task queues per core
    queues: [Mutex<VecDeque<Task>>; 4],
    
    /// Core statistics
    stats: [RwLock<CoreStats>; 4],
    
    /// DMA latency hiding buffer
    prefetch_buffer: Mutex<VecDeque<PrefetchRequest>>,
    
    /// Task ID counter
    next_task_id: std::sync::atomic::AtomicU64,
    
    /// Shutdown signal
    shutdown_tx: broadcast::Sender<()>,
    
    /// Configuration
    config: SchedulerConfig,
}

#[derive(Debug, Clone)]
pub struct SchedulerConfig {
    pub dma_latency_ms: u32,
    pub prefetch_depth: usize,
    pub max_queue_depth: usize,
    pub load_balance_threshold: f32,
}

impl Default for SchedulerConfig {
    fn default() -> Self {
        Self {
            dma_latency_ms: 40,
            prefetch_depth: 4,
            max_queue_depth: 64,
            load_balance_threshold: 0.8,
        }
    }
}

#[derive(Debug)]
struct PrefetchRequest {
    address: usize,
    size: usize,
    target_core: Core,
    deadline: std::time::Instant,
}

impl BuzzingBees {
    pub fn new(config: SchedulerConfig) -> Arc<Self> {
        let (shutdown_tx, _) = broadcast::channel(1);
        
        Arc::new(Self {
            queues: Default::default(),
            stats: Default::default(),
            prefetch_buffer: Mutex::new(VecDeque::new()),
            next_task_id: std::sync::atomic::AtomicU64::new(1),
            shutdown_tx,
            config,
        })
    }
    
    /// Submit a task for execution
    pub async fn submit(&self, task_type: TaskType, priority: u8) -> Result<TaskHandle> {
        let task_id = self.next_task_id
            .fetch_add(1, std::sync::atomic::Ordering::SeqCst);
        
        let (completion_tx, completion_rx) = oneshot::channel();
        
        let target_core = self.select_core(&task_type);
        
        let task = Task {
            id: task_id,
            task_type,
            target_core: Some(target_core),
            priority,
            dependencies: vec![],
            created_at: std::time::Instant::now(),
            completion_tx: Some(completion_tx),
        };
        
        // Issue prefetch if needed
        self.issue_prefetch(&task).await?;
        
        // Add to appropriate queue
        {
            let mut queue = self.queues[target_core as usize].lock();
            
            // Priority insertion
            let insert_pos = queue.iter()
                .position(|t| t.priority < priority)
                .unwrap_or(queue.len());
            queue.insert(insert_pos, task);
            
            // Update stats
            let mut stats = self.stats[target_core as usize].write();
            stats.tasks_pending += 1;
        }
        
        Ok(TaskHandle {
            task_id,
            completion_rx,
        })
    }
    
    /// Select the optimal core for a task type
    fn select_core(&self, task_type: &TaskType) -> Core {
        match task_type {
            // Matrix operations go to Wrench
            TaskType::ExecuteInference { .. } => {
                let wrench_util = self.stats[Core::Wrench as usize].read().utilization;
                let spare_util = self.stats[Core::Spare as usize].read().utilization;
                
                if wrench_util > self.config.load_balance_threshold && spare_util < wrench_util {
                    Core::Spare
                } else {
                    Core::Wrench
                }
            }
            
            // Vector operations go to Key
            TaskType::SelectBricks { .. } | TaskType::Synthesis { .. } => {
                let key_util = self.stats[Core::Key as usize].read().utilization;
                let spare_util = self.stats[Core::Spare as usize].read().utilization;
                
                if key_util > self.config.load_balance_threshold && spare_util < key_util {
                    Core::Spare
                } else {
                    Core::Key
                }
            }
            
            // I/O and coordination on Foreman
            TaskType::LoadBrick { .. } | 
            TaskType::ParseQuery { .. } |
            TaskType::GatherResults { .. } |
            TaskType::ReturnOutput { .. } => Core::Foreman,
        }
    }
    
    /// Issue DMA prefetch to hide latency
    async fn issue_prefetch(&self, task: &Task) -> Result<()> {
        let prefetch = match &task.task_type {
            TaskType::ExecuteInference { brick_id, input } => {
                // Prefetch model weights
                Some(PrefetchRequest {
                    address: self.get_model_address(*brick_id),
                    size: self.get_model_size(*brick_id),
                    target_core: task.target_core.unwrap_or(Core::Wrench),
                    deadline: std::time::Instant::now() + 
                        std::time::Duration::from_millis(self.config.dma_latency_ms as u64),
                })
            }
            TaskType::LoadBrick { brick_id, .. } => {
                Some(PrefetchRequest {
                    address: self.get_brick_address(*brick_id),
                    size: self.get_brick_size(*brick_id),
                    target_core: Core::Foreman,
                    deadline: std::time::Instant::now() +
                        std::time::Duration::from_millis(self.config.dma_latency_ms as u64),
                })
            }
            _ => None,
        };
        
        if let Some(req) = prefetch {
            let mut buffer = self.prefetch_buffer.lock();
            buffer.push_back(req);
            
            // Trim old requests
            while buffer.len() > self.config.prefetch_depth {
                buffer.pop_front();
            }
        }
        
        Ok(())
    }
    
    /// Get the next task for a specific core
    pub fn pop_task(&self, core: Core) -> Option<Task> {
        let mut queue = self.queues[core as usize].lock();
        
        // Check for ready tasks (dependencies met)
        let ready_idx = queue.iter().position(|task| {
            task.dependencies.is_empty() || 
            self.dependencies_met(&task.dependencies)
        });
        
        if let Some(idx) = ready_idx {
            let task = queue.remove(idx);
            
            // Update stats
            let mut stats = self.stats[core as usize].write();
            stats.tasks_pending = stats.tasks_pending.saturating_sub(1);
            
            task
        } else {
            None
        }
    }
    
    /// Mark a task as complete
    pub fn complete_task(&self, result: TaskResult) {
        let mut stats = self.stats[result.core_used as usize].write();
        stats.tasks_completed += 1;
        
        // Update rolling average latency
        let alpha = 0.1;
        stats.avg_latency_us = (
            (1.0 - alpha) * stats.avg_latency_us as f64 + 
            alpha * result.execution_time_us as f64
        ) as u64;
        
        // Update utilization
        self.update_utilization(result.core_used);
    }
    
    fn dependencies_met(&self, deps: &[u64]) -> bool {
        // In a real implementation, track completed tasks
        deps.is_empty()
    }
    
    fn update_utilization(&self, core: Core) {
        // Calculate utilization based on queue depth and completion rate
        let stats = self.stats[core as usize].read();
        let pending = stats.tasks_pending as f32;
        let max_queue = self.config.max_queue_depth as f32;
        
        drop(stats);
        
        let mut stats = self.stats[core as usize].write();
        stats.utilization = (pending / max_queue).min(1.0);
    }
    
    // Address helpers (would be actual memory mapping in production)
    fn get_model_address(&self, brick_id: u32) -> usize {
        0x8000_0000 + (brick_id as usize * 0x100_0000)
    }
    
    fn get_model_size(&self, _brick_id: u32) -> usize {
        16 * 1024 * 1024 // 16MB per model
    }
    
    fn get_brick_address(&self, brick_id: u32) -> usize {
        0x9000_0000 + (brick_id as usize * 0x10_0000)
    }
    
    fn get_brick_size(&self, _brick_id: u32) -> usize {
        1024 * 1024 // 1MB per brick config
    }
    
    /// Get statistics for all cores
    pub fn get_stats(&self) -> [CoreStats; 4] {
        [
            self.stats[0].read().clone(),
            self.stats[1].read().clone(),
            self.stats[2].read().clone(),
            self.stats[3].read().clone(),
        ]
    }
    
    /// Shutdown the scheduler
    pub fn shutdown(&self) {
        let _ = self.shutdown_tx.send(());
    }
}

/// Handle for tracking task completion
pub struct TaskHandle {
    pub task_id: u64,
    completion_rx: oneshot::Receiver<TaskResult>,
}

impl TaskHandle {
    pub async fn wait(self) -> Result<TaskResult> {
        self.completion_rx.await.map_err(|e| anyhow::anyhow!("Task cancelled: {}", e))
    }
}

/// Worker that runs on each core
pub struct CoreWorker {
    core: Core,
    scheduler: Arc<BuzzingBees>,
    shutdown_rx: broadcast::Receiver<()>,
}

impl CoreWorker {
    pub fn new(core: Core, scheduler: Arc<BuzzingBees>) -> Self {
        Self {
            core,
            scheduler: scheduler.clone(),
            shutdown_rx: scheduler.shutdown_tx.subscribe(),
        }
    }
    
    pub async fn run(&mut self) {
        loop {
            tokio::select! {
                _ = self.shutdown_rx.recv() => {
                    tracing::info!("Core {:?} worker shutting down", self.core);
                    break;
                }
                _ = self.process_tasks() => {}
            }
        }
    }
    
    async fn process_tasks(&mut self) {
        if let Some(task) = self.scheduler.pop_task(self.core) {
            let start = std::time::Instant::now();
            
            let result = self.execute_task(task).await;
            
            let execution_time = start.elapsed().as_micros() as u64;
            
            self.scheduler.complete_task(TaskResult {
                task_id: result.task_id,
                success: result.success,
                output: result.output,
                execution_time_us: execution_time,
                core_used: self.core,
            });
        } else {
            // No tasks, yield
            tokio::time::sleep(std::time::Duration::from_micros(100)).await;
        }
    }
    
    async fn execute_task(&self, task: Task) -> TaskResult {
        // Execute based on task type
        let output = match task.task_type {
            TaskType::LoadBrick { brick_id, .. } => {
                self.load_brick(brick_id).await
            }
            TaskType::ParseQuery { query } => {
                self.parse_query(&query).await
            }
            TaskType::SelectBricks { query_embedding } => {
                self.select_bricks(&query_embedding).await
            }
            TaskType::ExecuteInference { brick_id, input } => {
                self.execute_inference(brick_id, &input).await
            }
            TaskType::GatherResults { task_ids } => {
                self.gather_results(&task_ids).await
            }
            TaskType::Synthesis { results } => {
                self.synthesis(&results).await
            }
            TaskType::ReturnOutput { response } => {
                Ok(response)
            }
        };
        
        TaskResult {
            task_id: task.id,
            success: output.is_ok(),
            output: output.ok(),
            execution_time_us: 0,
            core_used: self.core,
        }
    }
    
    // Task implementations
    async fn load_brick(&self, brick_id: u32) -> Result<Vec<u8>> {
        tracing::debug!("Loading brick {} on {:?}", brick_id, self.core);
        Ok(vec![])
    }
    
    async fn parse_query(&self, query: &str) -> Result<Vec<u8>> {
        tracing::debug!("Parsing query on {:?}: {}", self.core, query);
        Ok(query.as_bytes().to_vec())
    }
    
    async fn select_bricks(&self, _embedding: &[f32]) -> Result<Vec<u8>> {
        tracing::debug!("Selecting bricks on {:?}", self.core);
        Ok(vec![])
    }
    
    async fn execute_inference(&self, brick_id: u32, input: &[u8]) -> Result<Vec<u8>> {
        tracing::debug!("Executing inference for brick {} on {:?}", brick_id, self.core);
        Ok(input.to_vec())
    }
    
    async fn gather_results(&self, task_ids: &[u64]) -> Result<Vec<u8>> {
        tracing::debug!("Gathering {} results on {:?}", task_ids.len(), self.core);
        Ok(vec![])
    }
    
    async fn synthesis(&self, results: &[Vec<u8>]) -> Result<Vec<u8>> {
        tracing::debug!("Synthesizing {} results on {:?}", results.len(), self.core);
        Ok(results.concat())
    }
}
```

---

## 5. LOTUS LINUX KERNEL CONFIG

### **kernel/lotus-linux/defconfig**
```
# Lotus Linux Kernel Configuration for Agni Dagger
# Minimal RISC-V kernel optimized for AI inference

#
# General setup
#
CONFIG_LOCALVERSION="-lotus"
CONFIG_KERNEL_GZIP=y
CONFIG_DEFAULT_HOSTNAME="lotus"
CONFIG_SYSVIPC=y
CONFIG_POSIX_MQUEUE=y
CONFIG_NO_HZ_IDLE=y
CONFIG_HIGH_RES_TIMERS=y
CONFIG_PREEMPT=y
CONFIG_IKCONFIG=y
CONFIG_IKCONFIG_PROC=y
CONFIG_CGROUPS=y
CONFIG_MEMCG=y
CONFIG_BLK_CGROUP=y
CONFIG_CGROUP_SCHED=y
CONFIG_CGROUP_PIDS=y
CONFIG_CPUSETS=y
CONFIG_CGROUP_DEVICE=y
CONFIG_NAMESPACES=y
CONFIG_USER_NS=y
CONFIG_PID_NS=y
CONFIG_NET_NS=y
CONFIG_EMBEDDED=y

#
# RISC-V architecture
#
CONFIG_ARCH_RV64I=y
CONFIG_RISCV_ISA_C=y
CONFIG_RISCV_ISA_V=y
CONFIG_FPU=y
CONFIG_RISCV_SBI=y
CONFIG_SMP=y
CONFIG_NR_CPUS=4
CONFIG_HOTPLUG_CPU=y

#
# Agni-specific features
#
CONFIG_RISCV_ISA_ZICBOM=y
CONFIG_RISCV_ISA_ZICBOP=y
CONFIG_RISCV_ISA_ZICBOZ=y

#
# Memory management
#
CONFIG_SPARSEMEM=y
CONFIG_SPARSEMEM_VMEMMAP=y
CONFIG_MEMORY_HOTPLUG=y
CONFIG_COMPACTION=y
CONFIG_CMA=y
CONFIG_CMA_SIZE_MBYTES=256
CONFIG_TRANSPARENT_HUGEPAGE=y

#
# Buzzing Bees Scheduler Support
#
CONFIG_SCHED_MC=y
CONFIG_SCHED_SMT=y
CONFIG_CGROUP_CPUACCT=y
CONFIG_SCHED_AUTOGROUP=y
CONFIG_RT_GROUP_SCHED=y

#
# Networking
#
CONFIG_NET=y
CONFIG_PACKET=y
CONFIG_UNIX=y
CONFIG_INET=y
CONFIG_IP_MULTICAST=y
CONFIG_IP_ADVANCED_ROUTER=y
CONFIG_TCP_CONG_BBR=y
CONFIG_DEFAULT_BBR=y
CONFIG_IPV6=y
CONFIG_NETFILTER=y

#
# Device drivers
#
CONFIG_BLK_DEV=y
CONFIG_BLK_DEV_LOOP=y
CONFIG_BLK_DEV_RAM=y
CONFIG_BLK_DEV_RAM_SIZE=65536
CONFIG_VIRTIO_BLK=y
CONFIG_VIRTIO_NET=y
CONFIG_VIRTIO_CONSOLE=y
CONFIG_HW_RANDOM=y
CONFIG_HW_RANDOM_VIRTIO=y

#
# File systems
#
CONFIG_EXT4_FS=y
CONFIG_EXT4_FS_POSIX_ACL=y
CONFIG_EXT4_FS_SECURITY=y
CONFIG_TMPFS=y
CONFIG_TMPFS_POSIX_ACL=y
CONFIG_PROC_FS=y
CONFIG_SYSFS=y
CONFIG_DEVTMPFS=y
CONFIG_DEVTMPFS_MOUNT=y

#
# Security
#
CONFIG_KEYS=y
CONFIG_SECURITY=y
CONFIG_SECURITYFS=y
CONFIG_SECURITY_NETWORK=y
CONFIG_HARDENED_USERCOPY=y
CONFIG_FORTIFY_SOURCE=y
CONFIG_STRICT_KERNEL_RWX=y
CONFIG_STACKPROTECTOR=y
CONFIG_STACKPROTECTOR_STRONG=y

#
# Kernel hacking (disabled for production)
#
# CONFIG_DEBUG_KERNEL is not set
# CONFIG_DEBUG_INFO is not set
CONFIG_STRIP_ASM_SYMS=y
CONFIG_OPTIMIZE_INLINING=y

#
# Compression
#
CONFIG_KERNEL_GZIP=y
```

### **kernel/modules/buzzing_bees.c**
```c
/*
 * Buzzing Bees Kernel Module
 * Custom scheduler support for Agni Dagger
 * 
 * Provides:
 * - Core affinity management
 * - DMA latency hiding
 * - Real-time task priority
 */

#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/init.h>
#include <linux/sched.h>
#include <linux/cpumask.h>
#include <linux/smp.h>
#include <linux/proc_fs.h>
#include <linux/seq_file.h>
#include <linux/uaccess.h>
#include <linux/kthread.h>
#include <linux/delay.h>

#define MODULE_NAME "buzzing_bees"
#define DRIVER_VERSION "1.0"

/* Core identifiers matching user-space */
#define CORE_FOREMAN 0
#define CORE_WRENCH  1
#define CORE_KEY     2
#define CORE_SPARE   3

/* DMA latency configuration */
#define DMA_LATENCY_US 40000  /* 40ms */
#define PREFETCH_DEPTH 4

/* Per-core statistics */
struct core_stats {
    atomic64_t tasks_scheduled;
    atomic64_t tasks_completed;
    atomic64_t total_latency_us;
    atomic_t utilization_pct;
};

static struct core_stats stats[4];

/* Prefetch queue */
struct prefetch_entry {
    dma_addr_t addr;
    size_t size;
    int target_core;
    ktime_t deadline;
};

static struct prefetch_entry prefetch_queue[PREFETCH_DEPTH];
static int prefetch_head = 0;
static int prefetch_tail = 0;
static DEFINE_SPINLOCK(prefetch_lock);

/* DMA prefetch worker */
static struct task_struct *prefetch_worker;

static int prefetch_worker_fn(void *data)
{
    while (!kthread_should_stop()) {
        struct prefetch_entry entry;
        int have_work = 0;
        
        spin_lock(&prefetch_lock);
        if (prefetch_head != prefetch_tail) {
            entry = prefetch_queue[prefetch_tail];
            prefetch_tail = (prefetch_tail + 1) % PREFETCH_DEPTH;
            have_work = 1;
        }
        spin_unlock(&prefetch_lock);
        
        if (have_work) {
            /* Issue DMA prefetch */
            /* In real implementation, this would trigger actual DMA */
            pr_debug("buzzing_bees: prefetch addr=0x%llx size=%zu core=%d\n",
                    (unsigned long long)entry.addr, entry.size, entry.target_core);
            
            /* Simulate DMA latency */
            usleep_range(100, 500);
        } else {
            /* Sleep when no work */
            usleep_range(1000, 2000);
        }
    }
    
    return 0;
}

/* IOCTL interface for user-space scheduler */
#define BB_IOCTL_MAGIC 'B'
#define BB_IOCTL_PREFETCH    _IOW(BB_IOCTL_MAGIC, 1, struct prefetch_entry)
#define BB_IOCTL_SET_AFFINITY _IOW(BB_IOCTL_MAGIC, 2, int)
#define BB_IOCTL_GET_STATS   _IOR(BB_IOCTL_MAGIC, 3, struct core_stats)

static long bb_ioctl(struct file *file, unsigned int cmd, unsigned long arg)
{
    switch (cmd) {
    case BB_IOCTL_PREFETCH: {
        struct prefetch_entry entry;
        if (copy_from_user(&entry, (void __user *)arg, sizeof(entry)))
            return -EFAULT;
        
        spin_lock(&prefetch_lock);
        if (((prefetch_head + 1) % PREFETCH_DEPTH) != prefetch_tail) {
            prefetch_queue[prefetch_head] = entry;
            prefetch_head = (prefetch_head + 1) % PREFETCH_DEPTH;
        }
        spin_unlock(&prefetch_lock);
        return 0;
    }
    
    case BB_IOCTL_SET_AFFINITY: {
        int core;
        cpumask_t mask;
        if (copy_from_user(&core, (void __user *)arg, sizeof(core)))
            return -EFAULT;
        
        if (core < 0 || core > 3)
            return -EINVAL;
        
        cpumask_clear(&mask);
        cpumask_set_cpu(core, &mask);
        sched_setaffinity(current->pid, &mask);
        return 0;
    }
    
    case BB_IOCTL_GET_STATS: {
        if (copy_to_user((void __user *)arg, stats, sizeof(stats)))
            return -EFAULT;
        return 0;
    }
    
    default:
        return -ENOTTY;
    }
}

static const struct file_operations bb_fops = {
    .owner = THIS_MODULE,
    .unlocked_ioctl = bb_ioctl,
};

static struct miscdevice bb_misc = {
    .minor = MISC_DYNAMIC_MINOR,
    .name = "buzzing_bees",
    .fops = &bb_fops,
};

/* Proc interface for statistics */
static int bb_stats_show(struct seq_file *m, void *v)
{
    int i;
    
    seq_printf(m, "Buzzing Bees Scheduler Statistics\n");
    seq_printf(m, "==================================\n\n");
    
    for (i = 0; i < 4; i++) {
        const char *name;
        switch (i) {
        case CORE_FOREMAN: name = "Foreman (CPU)"; break;
        case CORE_WRENCH:  name = "Wrench (Systolic)"; break;
        case CORE_KEY:     name = "Key (Vector)"; break;
        case CORE_SPARE:   name = "Spare (Balancer)"; break;
        default: name = "Unknown"; break;
        }
        
        seq_printf(m, "Core %d - %s:\n", i, name);
        seq_printf(m, "  Tasks scheduled:  %lld\n", 
                   atomic64_read(&stats[i].tasks_scheduled));
        seq_printf(m, "  Tasks completed:  %lld\n", 
                   atomic64_read(&stats[i].tasks_completed));
        seq_printf(m, "  Avg latency (us): %lld\n",
                   atomic64_read(&stats[i].tasks_completed) > 0 ?
                   atomic64_read(&stats[i].total_latency_us) / 
                   atomic64_read(&stats[i].tasks_completed) : 0);
        seq_printf(m, "  Utilization:      %d%%\n\n",
                   atomic_read(&stats[i].utilization_pct));
    }
    
    return 0;
}

static int bb_stats_open(struct inode *inode, struct file *file)
{
    return single_open(file, bb_stats_show, NULL);
}

static const struct proc_ops bb_stats_ops = {
    .proc_open = bb_stats_open,
    .proc_read = seq_read,
    .proc_lseek = seq_lseek,
    .proc_release = single_release,
};

static int __init buzzing_bees_init(void)
{
    int ret;
    int i;
    
    pr_info("buzzing_bees: initializing scheduler module v%s\n", DRIVER_VERSION);
    
    /* Initialize statistics */
    for (i = 0; i < 4; i++) {
        atomic64_set(&stats[i].tasks_scheduled, 0);
        atomic64_set(&stats[i].tasks_completed, 0);
        atomic64_set(&stats[i].total_latency_us, 0);
        atomic_set(&stats[i].utilization_pct, 0);
    }
    
    /* Register misc device */
    ret = misc_register(&bb_misc);
    if (ret) {
        pr_err("buzzing_bees: failed to register misc device\n");
        return ret;
    }
    
    /* Create proc entry */
    proc_create("buzzing_bees", 0444, NULL, &bb_stats_ops);
    
    /* Start prefetch worker on Foreman core */
    prefetch_worker = kthread_create(prefetch_worker_fn, NULL, "bb_prefetch");
    if (IS_ERR(prefetch_worker)) {
        pr_err("buzzing_bees: failed to create prefetch worker\n");
        misc_deregister(&bb_misc);
        return PTR_ERR(prefetch_worker);
    }
    kthread_bind(prefetch_worker, CORE_FOREMAN);
    wake_up_process(prefetch_worker);
    
    pr_info("buzzing_bees: scheduler module loaded successfully\n");
    return 0;
}

static void __exit buzzing_bees_exit(void)
{
    pr_info("buzzing_bees: unloading scheduler module\n");
    
    if (prefetch_worker)
        kthread_stop(prefetch_worker);
    
    remove_proc_entry("buzzing_bees", NULL);
    misc_deregister(&bb_misc);
    
    pr_info("buzzing_bees: module unloaded\n");
}

module_init(buzzing_bees_init);
module_exit(buzzing_bees_exit);

MODULE_LICENSE("GPL");
MODULE_AUTHOR("Lotus Team");
MODULE_DESCRIPTION("Buzzing Bees Scheduler for Agni Dagger");
MODULE_VERSION(DRIVER_VERSION);
```

---

## 6. DOCKER CONFIGURATION

### **docker/Dockerfile.agni**
```dockerfile
# Lotus Agni Dagger Deployment Image
# Multi-stage build for minimal footprint

# Stage 1: Builder
FROM ghcr.io/riscv64/ubuntu:22.04 AS builder

# Install build dependencies
RUN apt-get update && apt-get install -y \
    build-essential \
    cmake \
    ninja-build \
    git \
    curl \
    pkg-config \
    libssl-dev \
    && rm -rf /var/lib/apt/lists/*

# Install Rust
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | \
    sh -s -- -y --default-toolchain stable
ENV PATH="/root/.cargo/bin:${PATH}"

# Add RISC-V target
RUN rustup target add riscv64gc-unknown-linux-gnu

# Build directory
WORKDIR /build

# Copy source
COPY . /build/

# Build release binary
RUN cargo build --release --target riscv64gc-unknown-linux-gnu

# Stage 2: Runtime
FROM ghcr.io/riscv64/ubuntu:22.04-minimal AS runtime

# Runtime user
RUN useradd -m -u 1000 lotus

# Create directories
RUN mkdir -p /opt/lotus/{bin,lib,config,bricks,models,logs}

# Copy binaries from builder
COPY --from=builder /build/target/riscv64gc-unknown-linux-gnu/release/lotus-daemon /opt/lotus/bin/
COPY --from=builder /build/target/riscv64gc-unknown-linux-gnu/release/lotus-cli /opt/lotus/bin/

# Copy runtime libraries
COPY --from=builder /build/target/riscv64gc-unknown-linux-gnu/release/*.so /opt/lotus/lib/

# Copy IREE runtime
COPY lib/iree/*.vmfb /opt/lotus/lib/

# Copy configurations
COPY config/*.toml /opt/lotus/config/

# Copy brick configurations
COPY bricks/*.toml /opt/lotus/bricks/

# Copy quantized models (mounted at runtime for size)
# Models are expected to be in /mnt/models

# Environment
ENV RUST_LOG=info
ENV LD_LIBRARY_PATH=/opt/lotus/lib
ENV LOTUS_CONFIG=/opt/lotus/config/agni.toml

# Expose ports
EXPOSE 8080 8443 9090

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD /opt/lotus/bin/lotus-cli health || exit 1

# Switch to lotus user
USER lotus

# Entry point
ENTRYPOINT ["/opt/lotus/bin/lotus-daemon"]
CMD ["--config", "/opt/lotus/config/agni.toml"]
```

### **docker/docker-compose.yml**
```yaml
version: '3.8'

services:
  lotus-daemon:
    build:
      context: ..
      dockerfile: docker/Dockerfile.agni
    platform: linux/riscv64
    container_name: lotus-agni
    restart: unless-stopped
    
    # Privileged for hardware access
    privileged: true
    
    # CPU pinning for Agni cores
    cpuset: "0-3"
    
    # Memory limits
    mem_limit: 8g
    memswap_limit: 8g
    
    # Environment
    environment:
      - RUST_LOG=info
      - LOTUS_CONFIG=/opt/lotus/config/agni.toml
      - LOTUS_MODELS_PATH=/mnt/models
      - AGNI_CORE_COUNT=4
      - DMA_LATENCY_MS=40
    
    # Volumes
    volumes:
      - ./config:/opt/lotus/config:ro
      - ./models:/mnt/models:ro
      - lotus-logs:/opt/lotus/logs
      - /dev:/dev  # Hardware access
    
    # Network
    ports:
      - "8080:8080"   # HTTP API
      - "8443:8443"   # HTTPS API
      - "9090:9090"   # Metrics
    
    # Devices
    devices:
      - /dev/buzzing_bees:/dev/buzzing_bees
      - /dev/agni_dma:/dev/agni_dma
    
    # Health check
    healthcheck:
      test: ["CMD", "/opt/lotus/bin/lotus-cli", "health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
    
    # Logging
    logging:
      driver: "json-file"
      options:
        max-size: "100m"
        max-file: "5"

  # Prometheus metrics collector
  prometheus:
    image: prom/prometheus:v2.48.0
    container_name: lotus-prometheus
    restart: unless-stopped
    
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus-data:/prometheus
    
    ports:
      - "9091:9090"
    
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--storage.tsdb.retention.time=30d'

  # Grafana dashboard
  grafana:
    image: grafana/grafana:10.2.0
    container_name: lotus-grafana
    restart: unless-stopped
    
    volumes:
      - ./monitoring/grafana:/etc/grafana/provisioning:ro
      - grafana-data:/var/lib/grafana
    
    ports:
      - "3000:3000"
    
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_PASSWORD:-lotus123}
      - GF_USERS_ALLOW_SIGN_UP=false

volumes:
  lotus-logs:
  prometheus-data:
  grafana-data:

networks:
  default:
    name: lotus-network
    driver: bridge
```

---

## 7. MONITORING & HEALTH CHECKS

### **deploy/health-check.sh**
```bash
#!/bin/bash
# Lotus Agni Health Check Script

set -e

LOTUS_API="${LOTUS_API:-http://localhost:8080}"
TIMEOUT=5

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'

check_service() {
    local name=$1
    local endpoint=$2
    local expected=$3
    
    response=$(curl -s -m $TIMEOUT "$endpoint" 2>/dev/null || echo "TIMEOUT")
    
    if [[ "$response" == *"$expected"* ]]; then
        echo -e "${GREEN}✓${NC} $name: healthy"
        return 0
    else
        echo -e "${RED}✗${NC} $name: unhealthy"
        return 1
    fi
}

check_core() {
    local core_id=$1
    local core_name=$2
    
    status=$(curl -s -m $TIMEOUT "$LOTUS_API/api/core/$core_id/status" 2>/dev/null | jq -r '.status' 2>/dev/null || echo "unknown")
    
    if [ "$status" = "active" ]; then
        echo -e "${GREEN}✓${NC} Core $core_id ($core_name): active"
        return 0
    else
        echo -e "${RED}✗${NC} Core $core_id ($core_name): $status"
        return 1
    fi
}

echo ""
echo "╔══════════════════════════════════════════════════════════════╗"
echo "║            LOTUS AGNI DAGGER HEALTH CHECK                   ║"
echo "╚══════════════════════════════════════════════════════════════╝"
echo ""

# Service checks
echo "Service Status:"
echo "---------------"
check_service "API Server" "$LOTUS_API/health" "healthy" || exit 1
check_service "Scheduler" "$LOTUS_API/api/scheduler/status" "running" || exit 1
check_service "General" "$LOTUS_API/api/general/status" "ready" || true

echo ""

# Core checks
echo "Core Status:"
echo "------------"
check_core 0 "Foreman"
check_core 1 "Wrench"
check_core 2 "Key"
check_core 3 "Spare"

echo ""

# Metrics
echo "Performance Metrics:"
echo "--------------------"
metrics=$(curl -s -m $TIMEOUT "$LOTUS_API/metrics" 2>/dev/null)

if [ -n "$metrics" ]; then
    tasks=$(echo "$metrics" | grep "lotus_tasks_total" | awk '{print $2}')
    latency=$(echo "$metrics" | grep "lotus_request_duration_ms" | grep "quantile=\"0.95\"" | awk '{print $2}')
    memory=$(echo "$metrics" | grep "lotus_memory_bytes" | awk '{print $2}')
    
    echo -e "  Tasks processed: ${GREEN}${tasks:-N/A}${NC}"
    echo -e "  P95 latency:     ${GREEN}${latency:-N/A}ms${NC}"
    echo -e "  Memory usage:    ${GREEN}$(numfmt --to=iec-i --suffix=B ${memory:-0} 2>/dev/null || echo N/A)${NC}"
fi

echo ""
echo -e "${GREEN}Health check complete${NC}"
```

### **deploy/monitoring/prometheus.yml**
```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'lotus-daemon'
    static_configs:
      - targets: ['lotus-daemon:9090']
    metrics_path: /metrics
    scrape_interval: 10s

  - job_name: 'node'
    static_configs:
      - targets: ['localhost:9100']

rule_files:
  - 'alerts.yml'

alerting:
  alertmanagers:
    - static_configs:
        - targets: []
```

### **deploy/monitoring/alerts.yml**
```yaml
groups:
  - name: lotus-alerts
    rules:
      - alert: LotusHighLatency
        expr: histogram_quantile(0.95, lotus_request_duration_ms_bucket) > 1000
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High API latency detected"
          description: "P95 latency is {{ $value }}ms"
      
      - alert: LotusCoreDown
        expr: lotus_core_status != 1
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Agni core is down"
          description: "Core {{ $labels.core_id }} is not responding"
      
      - alert: LotusHighMemory
        expr: lotus_memory_bytes / lotus_memory_limit_bytes > 0.9
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High memory usage"
          description: "Memory usage is {{ $value | humanizePercentage }}"
      
      - alert: LotusSchedulerBacklog
        expr: lotus_scheduler_pending_tasks > 100
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Scheduler backlog growing"
          description: "{{ $value }} tasks pending"
```

---

## 📊 DEPLOYMENT CHECKLIST

```
╔══════════════════════════════════════════════════════════════════╗
║                 LOTUS AGNI DEPLOYMENT CHECKLIST                  ║
╚══════════════════════════════════════════════════════════════════╝

PRE-DEPLOYMENT:
  ☐ RISC-V toolchain installed
  ☐ Rust nightly with riscv64gc target
  ☐ IREE compiler installed
  ☐ Docker with RISC-V support
  ☐ Network access to Agni Dagger
  ☐ SSH keys configured

STAGE 1 - BUILD:
  ☐ All 28 bricks compiled
  ☐ Jules compiler built
  ☐ Buzzing Bees scheduler built
  ☐ Binary size verified (<100MB)

STAGE 2 - OPTIMIZE:
  ☐ Profile analysis complete
  ☐ RoCC instructions generated
  ☐ RVV instructions generated
  ☐ Models quantized to INT8
  ☐ Memory layout optimized
  ☐ Binary size reduced (~50%)

STAGE 3 - PACKAGE:
  ☐ Docker image built
  ☐ Lotus Linux kernel included
  ☐ Kernel modules included
  ☐ Configuration files present
  ☐ Models packaged
  ☐ Deployment tarball created

STAGE 4 - DEPLOY:
  ☐ Package transferred to Dagger
  ☐ Kernel installed
  ☐ Modules loaded
  ☐ Daemon installed
  ☐ Service enabled
  ☐ All 4 cores initialized
  ☐ The General awakened
  ☐ Health checks passing

POST-DEPLOYMENT:
  ☐ API responding
  ☐ WebSocket connections working
  ☐ Metrics flowing
  ☐ Alerts configured
  ☐ Backup scheduled
  ☐ Documentation updated
```

---

## 🚀 QUICK START

```bash
# Clone repository
git clone https://github.com/lotus-ai/lotus-agni.git
cd lotus-agni

# Set environment
export DAGGER_HOST=agni-dagger.local
export DAGGER_USER=lotus

# Run full deployment pipeline
./build/scripts/build-all.sh all

# Or run individual stages
./build/scripts/build-all.sh build
./build/scripts/build-all.sh optimize
./build/scripts/build-all.sh package
./build/scripts/build-all.sh deploy

# Check health
./deploy/health-check.sh
```

---

This complete deployment pipeline takes Lotus from source code to running on the **Agni Dagger RISC-V hardware** with:

- ✅ **28 specialist bricks** compiled for RISC-V
- ✅ **Jules compiler** optimizing for Wrench (systolic) and Key (vector)
- ✅ **Buzzing Bees scheduler** managing 4 cores with DMA latency hiding
- ✅ **Lotus Linux** minimal kernel with custom modules
- ✅ **Docker deployment** with full monitoring stack
- ✅ **Health checks** and alerting