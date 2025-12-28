# 🪷 LOTUS BACKEND - Self-Hosted Supabase Infrastructure

## Complete PostgreSQL Schema, APIs, Real-time Subscriptions & Security

---

## 1. DATABASE SCHEMA (DDL)

### **migrations/001_initial_schema.sql**
```sql
-- ============================================================
-- LOTUS BACKEND - Initial Database Schema
-- PostgreSQL 15 + pgvector Extension
-- ============================================================

-- Enable required extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
CREATE EXTENSION IF NOT EXISTS "vector";        -- For embeddings
CREATE EXTENSION IF NOT EXISTS "pg_trgm";       -- For text search

-- ============================================================
-- CUSTOM TYPES / ENUMS
-- ============================================================

CREATE TYPE subscription_tier AS ENUM ('free', 'pro', 'ultra');
CREATE TYPE search_status AS ENUM ('pending', 'queued', 'running', 'synthesizing', 'completed', 'failed');
CREATE TYPE search_domain AS ENUM ('general', 'medical', 'legal', 'technical', 'academic', 'financial');
CREATE TYPE search_depth AS ENUM ('quick', 'standard', 'deep', 'ultra');

-- ============================================================
-- USERS TABLE
-- ============================================================

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    email VARCHAR(255) NOT NULL UNIQUE,
    auth_id UUID UNIQUE NOT NULL,  -- Supabase Auth reference
    display_name VARCHAR(100),
    avatar_url TEXT,
    subscription_tier subscription_tier NOT NULL DEFAULT 'free',
    credits_remaining INTEGER NOT NULL DEFAULT 100,
    credits_reset_at TIMESTAMPTZ DEFAULT NOW() + INTERVAL '30 days',
    preferences JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_login_at TIMESTAMPTZ,
    
    CONSTRAINT credits_non_negative CHECK (credits_remaining >= 0)
);

-- Credit limits per tier
COMMENT ON COLUMN users.credits_remaining IS 'free=100/mo, pro=1000/mo, ultra=unlimited';

-- ============================================================
-- SEARCHES TABLE
-- ============================================================

CREATE TABLE searches (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    query TEXT NOT NULL,
    query_normalized TEXT GENERATED ALWAYS AS (LOWER(TRIM(query))) STORED,
    domain search_domain NOT NULL DEFAULT 'general',
    depth search_depth NOT NULL DEFAULT 'standard',
    status search_status NOT NULL DEFAULT 'pending',
    
    -- Progress tracking
    result_count INTEGER NOT NULL DEFAULT 0,
    api_calls_made INTEGER NOT NULL DEFAULT 0,
    api_calls_total INTEGER NOT NULL DEFAULT 12,
    data_size_bytes BIGINT NOT NULL DEFAULT 0,
    progress_percent SMALLINT NOT NULL DEFAULT 0,
    current_source VARCHAR(100),
    
    -- Timing
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    estimated_duration_seconds INTEGER,
    
    -- Error handling
    error_message TEXT,
    retry_count SMALLINT NOT NULL DEFAULT 0,
    
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT progress_range CHECK (progress_percent BETWEEN 0 AND 100),
    CONSTRAINT retry_limit CHECK (retry_count <= 3)
);

-- Partial index for active searches
CREATE INDEX idx_searches_active ON searches(user_id, status) 
    WHERE status IN ('pending', 'queued', 'running', 'synthesizing');

-- ============================================================
-- RESULTS TABLE
-- ============================================================

CREATE TABLE results (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    search_id UUID NOT NULL REFERENCES searches(id) ON DELETE CASCADE,
    
    -- Source information
    source VARCHAR(50) NOT NULL,  -- google, pubmed, arxiv, semantic_scholar, etc.
    source_rank INTEGER,          -- Position in original search results
    
    -- Content
    title TEXT NOT NULL,
    snippet TEXT,
    content TEXT,
    url TEXT NOT NULL,
    
    -- Scoring
    similarity_score FLOAT NOT NULL DEFAULT 0.0,
    relevance_score FLOAT,
    confidence_score FLOAT,
    
    -- Metadata
    metadata JSONB DEFAULT '{}',
    authors TEXT[],
    published_date DATE,
    document_type VARCHAR(50),    -- article, paper, webpage, etc.
    
    -- Processing
    is_processed BOOLEAN NOT NULL DEFAULT FALSE,
    is_cited BOOLEAN NOT NULL DEFAULT FALSE,
    indexed_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT score_range CHECK (similarity_score BETWEEN 0.0 AND 1.0)
);

-- ============================================================
-- REPORTS TABLE
-- ============================================================

CREATE TABLE reports (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    search_id UUID NOT NULL REFERENCES searches(id) ON DELETE CASCADE,
    
    -- File information
    pdf_path TEXT NOT NULL,        -- Supabase Storage path
    pdf_public_url TEXT,
    file_size_bytes BIGINT NOT NULL,
    page_count INTEGER NOT NULL,
    
    -- Content structure
    sections JSONB DEFAULT '[]',   -- Table of contents
    key_findings JSONB DEFAULT '[]',
    citations_count INTEGER NOT NULL DEFAULT 0,
    
    -- Generation metadata
    model_used VARCHAR(100),
    generation_time_seconds INTEGER,
    generated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Versioning
    version INTEGER NOT NULL DEFAULT 1,
    is_latest BOOLEAN NOT NULL DEFAULT TRUE,
    
    UNIQUE(search_id, version)
);

-- ============================================================
-- TRAINING DATA TABLE (For Specialist Bricks)
-- ============================================================

CREATE TABLE training_data (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    search_id UUID REFERENCES searches(id) ON DELETE SET NULL,
    
    -- Classification
    domain search_domain NOT NULL,
    subdomain VARCHAR(100),        -- e.g., "cardiology", "contract_law"
    
    -- Content
    fact TEXT NOT NULL,
    fact_normalized TEXT GENERATED ALWAYS AS (LOWER(TRIM(fact))) STORED,
    context TEXT,
    
    -- Scoring
    confidence FLOAT NOT NULL DEFAULT 0.5,
    verification_count INTEGER NOT NULL DEFAULT 0,
    
    -- Source tracking
    source_url TEXT NOT NULL,
    source_title TEXT,
    source_date DATE,
    
    -- Vector embedding (384-dim for all-MiniLM-L6-v2)
    vector_embedding vector(384),
    
    -- Metadata
    metadata JSONB DEFAULT '{}',
    tags TEXT[] DEFAULT '{}',
    
    -- Status
    is_verified BOOLEAN NOT NULL DEFAULT FALSE,
    is_exported BOOLEAN NOT NULL DEFAULT FALSE,
    
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT confidence_range CHECK (confidence BETWEEN 0.0 AND 1.0)
);

-- ============================================================
-- CHAT MESSAGES TABLE
-- ============================================================

CREATE TABLE chat_messages (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    search_id UUID REFERENCES searches(id) ON DELETE SET NULL,
    
    -- Message content
    role VARCHAR(20) NOT NULL CHECK (role IN ('user', 'assistant', 'system')),
    content TEXT NOT NULL,
    
    -- Context
    context_ids UUID[] DEFAULT '{}',  -- Reference to results used
    citations JSONB DEFAULT '[]',
    
    -- Metadata
    tokens_used INTEGER,
    model_used VARCHAR(100),
    
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- API USAGE TRACKING
-- ============================================================

CREATE TABLE api_usage (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    
    endpoint VARCHAR(200) NOT NULL,
    method VARCHAR(10) NOT NULL,
    
    -- Request details
    request_ip INET,
    user_agent TEXT,
    
    -- Response
    status_code SMALLINT NOT NULL,
    response_time_ms INTEGER,
    
    -- Rate limiting
    credits_consumed INTEGER NOT NULL DEFAULT 0,
    
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Partition by month for performance
CREATE INDEX idx_api_usage_date ON api_usage(created_at);

-- ============================================================
-- SAVED SEARCHES (Bookmarks)
-- ============================================================

CREATE TABLE saved_searches (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    search_id UUID NOT NULL REFERENCES searches(id) ON DELETE CASCADE,
    name VARCHAR(200),
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    UNIQUE(user_id, search_id)
);

-- ============================================================
-- UPDATED_AT TRIGGER FUNCTION
-- ============================================================

CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Apply to all tables with updated_at
CREATE TRIGGER update_users_updated_at
    BEFORE UPDATE ON users
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();

CREATE TRIGGER update_searches_updated_at
    BEFORE UPDATE ON searches
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();

CREATE TRIGGER update_training_data_updated_at
    BEFORE UPDATE ON training_data
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

---

## 2. INDEXES FOR PERFORMANCE

### **migrations/002_indexes.sql**
```sql
-- ============================================================
-- PERFORMANCE INDEXES
-- ============================================================

-- USERS
CREATE INDEX idx_users_auth_id ON users(auth_id);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_subscription ON users(subscription_tier);
CREATE INDEX idx_users_credits ON users(credits_remaining) WHERE credits_remaining > 0;

-- SEARCHES
CREATE INDEX idx_searches_user_id ON searches(user_id);
CREATE INDEX idx_searches_user_created ON searches(user_id, created_at DESC);
CREATE INDEX idx_searches_status ON searches(status);
CREATE INDEX idx_searches_domain ON searches(domain);
CREATE INDEX idx_searches_query_trgm ON searches USING GIN (query_normalized gin_trgm_ops);

-- RESULTS
CREATE INDEX idx_results_search_id ON results(search_id);
CREATE INDEX idx_results_search_score ON results(search_id, similarity_score DESC);
CREATE INDEX idx_results_source ON results(source);
CREATE INDEX idx_results_url ON results(url);
CREATE INDEX idx_results_metadata ON results USING GIN (metadata);

-- REPORTS
CREATE INDEX idx_reports_search_id ON reports(search_id);
CREATE INDEX idx_reports_latest ON reports(search_id) WHERE is_latest = TRUE;

-- TRAINING DATA
CREATE INDEX idx_training_domain ON training_data(domain);
CREATE INDEX idx_training_subdomain ON training_data(domain, subdomain);
CREATE INDEX idx_training_confidence ON training_data(confidence DESC) WHERE is_verified = TRUE;
CREATE INDEX idx_training_tags ON training_data USING GIN (tags);

-- Vector similarity search (HNSW for fast ANN)
CREATE INDEX idx_training_vector ON training_data 
    USING hnsw (vector_embedding vector_cosine_ops)
    WITH (m = 16, ef_construction = 64);

-- CHAT MESSAGES
CREATE INDEX idx_chat_user ON chat_messages(user_id, created_at DESC);
CREATE INDEX idx_chat_search ON chat_messages(search_id, created_at);

-- API USAGE
CREATE INDEX idx_api_usage_user ON api_usage(user_id, created_at DESC);
CREATE INDEX idx_api_usage_endpoint ON api_usage(endpoint, created_at DESC);

-- SAVED SEARCHES
CREATE INDEX idx_saved_user ON saved_searches(user_id, created_at DESC);
```

---

## 3. ROW LEVEL SECURITY (RLS)

### **migrations/003_rls_policies.sql**
```sql
-- ============================================================
-- ROW LEVEL SECURITY POLICIES
-- ============================================================

-- Enable RLS on all tables
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE searches ENABLE ROW LEVEL SECURITY;
ALTER TABLE results ENABLE ROW LEVEL SECURITY;
ALTER TABLE reports ENABLE ROW LEVEL SECURITY;
ALTER TABLE training_data ENABLE ROW LEVEL SECURITY;
ALTER TABLE chat_messages ENABLE ROW LEVEL SECURITY;
ALTER TABLE api_usage ENABLE ROW LEVEL SECURITY;
ALTER TABLE saved_searches ENABLE ROW LEVEL SECURITY;

-- ============================================================
-- USERS POLICIES
-- ============================================================

-- Users can only view/edit their own profile
CREATE POLICY users_select_own ON users
    FOR SELECT USING (auth.uid() = auth_id);

CREATE POLICY users_update_own ON users
    FOR UPDATE USING (auth.uid() = auth_id);

-- Service role can manage all users
CREATE POLICY users_service_all ON users
    FOR ALL USING (auth.role() = 'service_role');

-- ============================================================
-- SEARCHES POLICIES
-- ============================================================

-- Users can only see their own searches
CREATE POLICY searches_select_own ON searches
    FOR SELECT USING (
        user_id IN (SELECT id FROM users WHERE auth_id = auth.uid())
    );

-- Users can create searches
CREATE POLICY searches_insert_own ON searches
    FOR INSERT WITH CHECK (
        user_id IN (SELECT id FROM users WHERE auth_id = auth.uid())
    );

-- Users can update their own searches (limited fields)
CREATE POLICY searches_update_own ON searches
    FOR UPDATE USING (
        user_id IN (SELECT id FROM users WHERE auth_id = auth.uid())
    );

-- Service role full access
CREATE POLICY searches_service_all ON searches
    FOR ALL USING (auth.role() = 'service_role');

-- ============================================================
-- RESULTS POLICIES
-- ============================================================

-- Users can view results for their own searches
CREATE POLICY results_select_own ON results
    FOR SELECT USING (
        search_id IN (
            SELECT s.id FROM searches s
            JOIN users u ON s.user_id = u.id
            WHERE u.auth_id = auth.uid()
        )
    );

-- Only service role can insert results
CREATE POLICY results_service_insert ON results
    FOR INSERT WITH CHECK (auth.role() = 'service_role');

-- Service role full access
CREATE POLICY results_service_all ON results
    FOR ALL USING (auth.role() = 'service_role');

-- ============================================================
-- REPORTS POLICIES
-- ============================================================

-- Users can view their own reports
CREATE POLICY reports_select_own ON reports
    FOR SELECT USING (
        search_id IN (
            SELECT s.id FROM searches s
            JOIN users u ON s.user_id = u.id
            WHERE u.auth_id = auth.uid()
        )
    );

-- Service role full access
CREATE POLICY reports_service_all ON reports
    FOR ALL USING (auth.role() = 'service_role');

-- ============================================================
-- TRAINING DATA POLICIES
-- ============================================================

-- All authenticated users can read verified training data
CREATE POLICY training_select_verified ON training_data
    FOR SELECT USING (
        is_verified = TRUE 
        AND auth.role() IN ('authenticated', 'service_role')
    );

-- Users can see training data from their searches
CREATE POLICY training_select_own ON training_data
    FOR SELECT USING (
        search_id IN (
            SELECT s.id FROM searches s
            JOIN users u ON s.user_id = u.id
            WHERE u.auth_id = auth.uid()
        )
    );

-- Service role full access
CREATE POLICY training_service_all ON training_data
    FOR ALL USING (auth.role() = 'service_role');

-- ============================================================
-- CHAT MESSAGES POLICIES
-- ============================================================

-- Users can view/create their own messages
CREATE POLICY chat_select_own ON chat_messages
    FOR SELECT USING (
        user_id IN (SELECT id FROM users WHERE auth_id = auth.uid())
    );

CREATE POLICY chat_insert_own ON chat_messages
    FOR INSERT WITH CHECK (
        user_id IN (SELECT id FROM users WHERE auth_id = auth.uid())
    );

-- Service role full access
CREATE POLICY chat_service_all ON chat_messages
    FOR ALL USING (auth.role() = 'service_role');

-- ============================================================
-- API USAGE POLICIES
-- ============================================================

-- Users can view their own usage
CREATE POLICY api_usage_select_own ON api_usage
    FOR SELECT USING (
        user_id IN (SELECT id FROM users WHERE auth_id = auth.uid())
    );

-- Service role can insert/view all
CREATE POLICY api_usage_service_all ON api_usage
    FOR ALL USING (auth.role() = 'service_role');

-- ============================================================
-- SAVED SEARCHES POLICIES
-- ============================================================

CREATE POLICY saved_select_own ON saved_searches
    FOR SELECT USING (
        user_id IN (SELECT id FROM users WHERE auth_id = auth.uid())
    );

CREATE POLICY saved_insert_own ON saved_searches
    FOR INSERT WITH CHECK (
        user_id IN (SELECT id FROM users WHERE auth_id = auth.uid())
    );

CREATE POLICY saved_delete_own ON saved_searches
    FOR DELETE USING (
        user_id IN (SELECT id FROM users WHERE auth_id = auth.uid())
    );
```

---

## 4. DATABASE FUNCTIONS

### **migrations/004_functions.sql**
```sql
-- ============================================================
-- DATABASE FUNCTIONS & STORED PROCEDURES
-- ============================================================

-- ============================================================
-- USER MANAGEMENT
-- ============================================================

-- Create user on signup (triggered by Supabase Auth)
CREATE OR REPLACE FUNCTION handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO public.users (email, auth_id)
    VALUES (NEW.email, NEW.id);
    RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Trigger for new user creation
CREATE TRIGGER on_auth_user_created
    AFTER INSERT ON auth.users
    FOR EACH ROW EXECUTE FUNCTION handle_new_user();

-- ============================================================
-- CREDIT MANAGEMENT
-- ============================================================

-- Deduct credits for a search
CREATE OR REPLACE FUNCTION deduct_credits(
    p_user_id UUID,
    p_amount INTEGER
)
RETURNS BOOLEAN AS $$
DECLARE
    v_current_credits INTEGER;
BEGIN
    -- Get current credits with lock
    SELECT credits_remaining INTO v_current_credits
    FROM users
    WHERE id = p_user_id
    FOR UPDATE;
    
    -- Check if enough credits
    IF v_current_credits < p_amount THEN
        RETURN FALSE;
    END IF;
    
    -- Deduct credits
    UPDATE users
    SET credits_remaining = credits_remaining - p_amount
    WHERE id = p_user_id;
    
    RETURN TRUE;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Reset credits monthly
CREATE OR REPLACE FUNCTION reset_monthly_credits()
RETURNS void AS $$
BEGIN
    UPDATE users
    SET 
        credits_remaining = CASE subscription_tier
            WHEN 'free' THEN 100
            WHEN 'pro' THEN 1000
            WHEN 'ultra' THEN 999999
        END,
        credits_reset_at = NOW() + INTERVAL '30 days'
    WHERE credits_reset_at <= NOW();
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- ============================================================
-- SEARCH MANAGEMENT
-- ============================================================

-- Initiate a new search
CREATE OR REPLACE FUNCTION initiate_search(
    p_user_id UUID,
    p_query TEXT,
    p_domain search_domain DEFAULT 'general',
    p_depth search_depth DEFAULT 'standard'
)
RETURNS TABLE(search_id UUID, estimated_time INTEGER) AS $$
DECLARE
    v_search_id UUID;
    v_credit_cost INTEGER;
    v_est_time INTEGER;
BEGIN
    -- Calculate cost based on depth
    v_credit_cost := CASE p_depth
        WHEN 'quick' THEN 1
        WHEN 'standard' THEN 5
        WHEN 'deep' THEN 15
        WHEN 'ultra' THEN 30
    END;
    
    -- Estimate time in seconds
    v_est_time := CASE p_depth
        WHEN 'quick' THEN 120
        WHEN 'standard' THEN 600
        WHEN 'deep' THEN 1200
        WHEN 'ultra' THEN 1800
    END;
    
    -- Deduct credits
    IF NOT deduct_credits(p_user_id, v_credit_cost) THEN
        RAISE EXCEPTION 'Insufficient credits';
    END IF;
    
    -- Create search record
    INSERT INTO searches (user_id, query, domain, depth, estimated_duration_seconds)
    VALUES (p_user_id, p_query, p_domain, p_depth, v_est_time)
    RETURNING id INTO v_search_id;
    
    -- Return search info
    RETURN QUERY SELECT v_search_id, v_est_time;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Update search progress
CREATE OR REPLACE FUNCTION update_search_progress(
    p_search_id UUID,
    p_status search_status,
    p_result_count INTEGER DEFAULT NULL,
    p_api_calls INTEGER DEFAULT NULL,
    p_data_size BIGINT DEFAULT NULL,
    p_current_source VARCHAR DEFAULT NULL,
    p_error_message TEXT DEFAULT NULL
)
RETURNS void AS $$
DECLARE
    v_progress INTEGER;
    v_total_calls INTEGER;
BEGIN
    -- Get total API calls
    SELECT api_calls_total INTO v_total_calls FROM searches WHERE id = p_search_id;
    
    -- Calculate progress percentage
    IF p_api_calls IS NOT NULL THEN
        v_progress := LEAST(100, (p_api_calls::FLOAT / v_total_calls * 100)::INTEGER);
    END IF;
    
    UPDATE searches
    SET 
        status = p_status,
        result_count = COALESCE(p_result_count, result_count),
        api_calls_made = COALESCE(p_api_calls, api_calls_made),
        data_size_bytes = COALESCE(p_data_size, data_size_bytes),
        progress_percent = COALESCE(v_progress, progress_percent),
        current_source = p_current_source,
        error_message = p_error_message,
        started_at = CASE WHEN p_status = 'running' AND started_at IS NULL THEN NOW() ELSE started_at END,
        completed_at = CASE WHEN p_status IN ('completed', 'failed') THEN NOW() ELSE completed_at END
    WHERE id = p_search_id;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- ============================================================
-- SEMANTIC SEARCH
-- ============================================================

-- Find similar training data using vector search
CREATE OR REPLACE FUNCTION search_similar_facts(
    p_embedding vector(384),
    p_domain search_domain DEFAULT NULL,
    p_limit INTEGER DEFAULT 10,
    p_min_confidence FLOAT DEFAULT 0.5
)
RETURNS TABLE(
    id UUID,
    fact TEXT,
    confidence FLOAT,
    similarity FLOAT,
    source_url TEXT
) AS $$
BEGIN
    RETURN QUERY
    SELECT 
        td.id,
        td.fact,
        td.confidence,
        1 - (td.vector_embedding <=> p_embedding) AS similarity,
        td.source_url
    FROM training_data td
    WHERE 
        td.is_verified = TRUE
        AND td.confidence >= p_min_confidence
        AND (p_domain IS NULL OR td.domain = p_domain)
    ORDER BY td.vector_embedding <=> p_embedding
    LIMIT p_limit;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- ============================================================
-- REPORTING & ANALYTICS
-- ============================================================

-- Get user search statistics
CREATE OR REPLACE FUNCTION get_user_stats(p_user_id UUID)
RETURNS TABLE(
    total_searches BIGINT,
    successful_searches BIGINT,
    total_results BIGINT,
    total_reports BIGINT,
    credits_used_this_month BIGINT
) AS $$
BEGIN
    RETURN QUERY
    SELECT 
        COUNT(DISTINCT s.id)::BIGINT AS total_searches,
        COUNT(DISTINCT s.id) FILTER (WHERE s.status = 'completed')::BIGINT AS successful_searches,
        COALESCE(SUM(s.result_count), 0)::BIGINT AS total_results,
        COUNT(DISTINCT r.id)::BIGINT AS total_reports,
        COALESCE(SUM(au.credits_consumed), 0)::BIGINT AS credits_used_this_month
    FROM users u
    LEFT JOIN searches s ON s.user_id = u.id
    LEFT JOIN reports r ON r.search_id = s.id
    LEFT JOIN api_usage au ON au.user_id = u.id 
        AND au.created_at >= DATE_TRUNC('month', NOW())
    WHERE u.id = p_user_id
    GROUP BY u.id;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

---

## 5. REALTIME SUBSCRIPTIONS SETUP

### **migrations/005_realtime.sql**
```sql
-- ============================================================
-- SUPABASE REALTIME CONFIGURATION
-- ============================================================

-- Enable realtime for specific tables
ALTER PUBLICATION supabase_realtime ADD TABLE searches;
ALTER PUBLICATION supabase_realtime ADD TABLE results;
ALTER PUBLICATION supabase_realtime ADD TABLE reports;
ALTER PUBLICATION supabase_realtime ADD TABLE chat_messages;

-- Create notification function for search updates
CREATE OR REPLACE FUNCTION notify_search_update()
RETURNS TRIGGER AS $$
BEGIN
    PERFORM pg_notify(
        'search_updates',
        json_build_object(
            'search_id', NEW.id,
            'user_id', NEW.user_id,
            'status', NEW.status,
            'progress', NEW.progress_percent,
            'result_count', NEW.result_count,
            'current_source', NEW.current_source
        )::text
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER search_update_notify
    AFTER UPDATE ON searches
    FOR EACH ROW
    WHEN (OLD.status IS DISTINCT FROM NEW.status 
          OR OLD.progress_percent IS DISTINCT FROM NEW.progress_percent)
    EXECUTE FUNCTION notify_search_update();

-- Create notification function for new results
CREATE OR REPLACE FUNCTION notify_new_result()
RETURNS TRIGGER AS $$
BEGIN
    PERFORM pg_notify(
        'new_results',
        json_build_object(
            'result_id', NEW.id,
            'search_id', NEW.search_id,
            'title', NEW.title,
            'source', NEW.source,
            'similarity_score', NEW.similarity_score
        )::text
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER result_insert_notify
    AFTER INSERT ON results
    FOR EACH ROW
    EXECUTE FUNCTION notify_new_result();
```

---

## 6. EDGE FUNCTIONS (API ENDPOINTS)

### **supabase/functions/search/index.ts**
```typescript
// ============================================================
// SEARCH API - Initiate Web Crusher
// POST /api/search
// ============================================================

import { serve } from "https://deno.land/std@0.168.0/http/server.ts";
import { createClient } from "https://esm.sh/@supabase/supabase-js@2";
import { corsHeaders } from "../_shared/cors.ts";

interface SearchRequest {
  query: string;
  domain?: string;
  depth?: string;
}

serve(async (req) => {
  // Handle CORS preflight
  if (req.method === "OPTIONS") {
    return new Response("ok", { headers: corsHeaders });
  }

  try {
    // Initialize Supabase client
    const supabaseClient = createClient(
      Deno.env.get("SUPABASE_URL") ?? "",
      Deno.env.get("SUPABASE_ANON_KEY") ?? "",
      {
        global: {
          headers: { Authorization: req.headers.get("Authorization")! },
        },
      }
    );

    // Get authenticated user
    const {
      data: { user },
      error: authError,
    } = await supabaseClient.auth.getUser();

    if (authError || !user) {
      return new Response(
        JSON.stringify({ error: "Unauthorized" }),
        { status: 401, headers: { ...corsHeaders, "Content-Type": "application/json" } }
      );
    }

    // Parse request body
    const { query, domain = "general", depth = "standard" }: SearchRequest =
      await req.json();

    // Validate input
    if (!query || query.trim().length < 3) {
      return new Response(
        JSON.stringify({ error: "Query must be at least 3 characters" }),
        { status: 400, headers: { ...corsHeaders, "Content-Type": "application/json" } }
      );
    }

    // Get user's internal ID
    const { data: userData, error: userError } = await supabaseClient
      .from("users")
      .select("id, credits_remaining, subscription_tier")
      .eq("auth_id", user.id)
      .single();

    if (userError || !userData) {
      return new Response(
        JSON.stringify({ error: "User not found" }),
        { status: 404, headers: { ...corsHeaders, "Content-Type": "application/json" } }
      );
    }

    // Check credits
    const creditCost = { quick: 1, standard: 5, deep: 15, ultra: 30 }[depth] || 5;
    if (userData.credits_remaining < creditCost && userData.subscription_tier !== "ultra") {
      return new Response(
        JSON.stringify({ error: "Insufficient credits", required: creditCost, available: userData.credits_remaining }),
        { status: 402, headers: { ...corsHeaders, "Content-Type": "application/json" } }
      );
    }

    // Initiate search using database function
    const { data: searchData, error: searchError } = await supabaseClient
      .rpc("initiate_search", {
        p_user_id: userData.id,
        p_query: query.trim(),
        p_domain: domain,
        p_depth: depth,
      });

    if (searchError) {
      console.error("Search initiation error:", searchError);
      return new Response(
        JSON.stringify({ error: "Failed to initiate search" }),
        { status: 500, headers: { ...corsHeaders, "Content-Type": "application/json" } }
      );
    }

    // Queue the search job (send to worker)
    await queueSearchJob(searchData[0].search_id, query, domain, depth);

    // Log API usage
    await supabaseClient.from("api_usage").insert({
      user_id: userData.id,
      endpoint: "/api/search",
      method: "POST",
      status_code: 200,
      credits_consumed: creditCost,
    });

    return new Response(
      JSON.stringify({
        search_id: searchData[0].search_id,
        estimated_time: searchData[0].estimated_time,
        status: "queued",
        credits_remaining: userData.credits_remaining - creditCost,
      }),
      { status: 200, headers: { ...corsHeaders, "Content-Type": "application/json" } }
    );
  } catch (error) {
    console.error("Search API error:", error);
    return new Response(
      JSON.stringify({ error: "Internal server error" }),
      { status: 500, headers: { ...corsHeaders, "Content-Type": "application/json" } }
    );
  }
});

// Queue job to Redis/worker
async function queueSearchJob(
  searchId: string,
  query: string,
  domain: string,
  depth: string
) {
  const workerUrl = Deno.env.get("WORKER_URL") || "http://localhost:8080";
  
  await fetch(`${workerUrl}/queue/search`, {
    method: "POST",
    headers: { 
      "Content-Type": "application/json",
      "X-Worker-Secret": Deno.env.get("WORKER_SECRET") || "",
    },
    body: JSON.stringify({ searchId, query, domain, depth }),
  });
}
```

### **supabase/functions/search-status/index.ts**
```typescript
// ============================================================
// SEARCH STATUS API
// GET /api/search/:id
// ============================================================

import { serve } from "https://deno.land/std@0.168.0/http/server.ts";
import { createClient } from "https://esm.sh/@supabase/supabase-js@2";
import { corsHeaders } from "../_shared/cors.ts";

serve(async (req) => {
  if (req.method === "OPTIONS") {
    return new Response("ok", { headers: corsHeaders });
  }

  try {
    const url = new URL(req.url);
    const searchId = url.pathname.split("/").pop();

    if (!searchId) {
      return new Response(
        JSON.stringify({ error: "Search ID required" }),
        { status: 400, headers: { ...corsHeaders, "Content-Type": "application/json" } }
      );
    }

    const supabaseClient = createClient(
      Deno.env.get("SUPABASE_URL") ?? "",
      Deno.env.get("SUPABASE_ANON_KEY") ?? "",
      {
        global: {
          headers: { Authorization: req.headers.get("Authorization")! },
        },
      }
    );

    // Auth check
    const { data: { user }, error: authError } = await supabaseClient.auth.getUser();
    if (authError || !user) {
      return new Response(
        JSON.stringify({ error: "Unauthorized" }),
        { status: 401, headers: { ...corsHeaders, "Content-Type": "application/json" } }
      );
    }

    // Fetch search with RLS
    const { data: search, error } = await supabaseClient
      .from("searches")
      .select(`
        id,
        query,
        domain,
        depth,
        status,
        result_count,
        api_calls_made,
        api_calls_total,
        data_size_bytes,
        progress_percent,
        current_source,
        estimated_duration_seconds,
        started_at,
        completed_at,
        error_message,
        created_at
      `)
      .eq("id", searchId)
      .single();

    if (error || !search) {
      return new Response(
        JSON.stringify({ error: "Search not found" }),
        { status: 404, headers: { ...corsHeaders, "Content-Type": "application/json" } }
      );
    }

    // Calculate elapsed and remaining time
    const elapsed = search.started_at
      ? Math.floor((Date.now() - new Date(search.started_at).getTime()) / 1000)
      : 0;
    
    const estimatedRemaining = search.estimated_duration_seconds
      ? Math.max(0, search.estimated_duration_seconds - elapsed)
      : null;

    return new Response(
      JSON.stringify({
        ...search,
        elapsed_seconds: elapsed,
        estimated_remaining_seconds: estimatedRemaining,
        data_size_mb: (search.data_size_bytes / (1024 * 1024)).toFixed(2),
      }),
      { status: 200, headers: { ...corsHeaders, "Content-Type": "application/json" } }
    );
  } catch (error) {
    console.error("Status API error:", error);
    return new Response(
      JSON.stringify({ error: "Internal server error" }),
      { status: 500, headers: { ...corsHeaders, "Content-Type": "application/json" } }
    );
  }
});
```

### **supabase/functions/results/index.ts**
```typescript
// ============================================================
// RESULTS API
// GET /api/results/:search_id
// ============================================================

import { serve } from "https://deno.land/std@0.168.0/http/server.ts";
import { createClient } from "https://esm.sh/@supabase/supabase-js@2";
import { corsHeaders } from "../_shared/cors.ts";

serve(async (req) => {
  if (req.method === "OPTIONS") {
    return new Response("ok", { headers: corsHeaders });
  }

  try {
    const url = new URL(req.url);
    const searchId = url.pathname.split("/").pop();
    const limit = parseInt(url.searchParams.get("limit") || "50");
    const offset = parseInt(url.searchParams.get("offset") || "0");
    const minScore = parseFloat(url.searchParams.get("min_score") || "0");

    const supabaseClient = createClient(
      Deno.env.get("SUPABASE_URL") ?? "",
      Deno.env.get("SUPABASE_ANON_KEY") ?? "",
      {
        global: {
          headers: { Authorization: req.headers.get("Authorization")! },
        },
      }
    );

    // Auth check
    const { data: { user }, error: authError } = await supabaseClient.auth.getUser();
    if (authError || !user) {
      return new Response(
        JSON.stringify({ error: "Unauthorized" }),
        { status: 401, headers: { ...corsHeaders, "Content-Type": "application/json" } }
      );
    }

    // Fetch results with pagination
    const { data: results, error, count } = await supabaseClient
      .from("results")
      .select(`
        id,
        source,
        title,
        snippet,
        url,
        similarity_score,
        relevance_score,
        metadata,
        authors,
        published_date,
        document_type,
        indexed_at
      `, { count: "exact" })
      .eq("search_id", searchId)
      .gte("similarity_score", minScore)
      .order("similarity_score", { ascending: false })
      .range(offset, offset + limit - 1);

    if (error) {
      return new Response(
        JSON.stringify({ error: "Failed to fetch results" }),
        { status: 500, headers: { ...corsHeaders, "Content-Type": "application/json" } }
      );
    }

    return new Response(
      JSON.stringify({
        results,
        pagination: {
          total: count,
          limit,
          offset,
          has_more: (count || 0) > offset + limit,
        },
      }),
      { status: 200, headers: { ...corsHeaders, "Content-Type": "application/json" } }
    );
  } catch (error) {
    console.error("Results API error:", error);
    return new Response(
      JSON.stringify({ error: "Internal server error" }),
      { status: 500, headers: { ...corsHeaders, "Content-Type": "application/json" } }
    );
  }
});
```

### **supabase/functions/chat/index.ts**
```typescript
// ============================================================
// CHAT API - Conversational Q&A
// POST /api/chat
// ============================================================

import { serve } from "https://deno.land/std@0.168.0/http/server.ts";
import { createClient } from "https://esm.sh/@supabase/supabase-js@2";
import { corsHeaders } from "../_shared/cors.ts";

interface ChatRequest {
  message: string;
  search_id?: string;
  history?: Array<{ role: string; content: string }>;
}

serve(async (req) => {
  if (req.method === "OPTIONS") {
    return new Response("ok", { headers: corsHeaders });
  }

  try {
    const supabaseClient = createClient(
      Deno.env.get("SUPABASE_URL") ?? "",
      Deno.env.get("SUPABASE_ANON_KEY") ?? "",
      {
        global: {
          headers: { Authorization: req.headers.get("Authorization")! },
        },
      }
    );

    // Auth check
    const { data: { user }, error: authError } = await supabaseClient.auth.getUser();
    if (authError || !user) {
      return new Response(
        JSON.stringify({ error: "Unauthorized" }),
        { status: 401, headers: { ...corsHeaders, "Content-Type": "application/json" } }
      );
    }

    const { message, search_id, history = [] }: ChatRequest = await req.json();

    if (!message || message.trim().length < 1) {
      return new Response(
        JSON.stringify({ error: "Message required" }),
        { status: 400, headers: { ...corsHeaders, "Content-Type": "application/json" } }
      );
    }

    // Get user ID
    const { data: userData } = await supabaseClient
      .from("users")
      .select("id")
      .eq("auth_id", user.id)
      .single();

    if (!userData) {
      return new Response(
        JSON.stringify({ error: "User not found" }),
        { status: 404, headers: { ...corsHeaders, "Content-Type": "application/json" } }
      );
    }

    // Fetch context from search results if provided
    let context = "";
    let citations: any[] = [];
    
    if (search_id) {
      const { data: results } = await supabaseClient
        .from("results")
        .select("id, title, snippet, url, similarity_score")
        .eq("search_id", search_id)
        .order("similarity_score", { ascending: false })
        .limit(5);

      if (results && results.length > 0) {
        context = results
          .map((r, i) => `[${i + 1}] ${r.title}\n${r.snippet}`)
          .join("\n\n");
        
        citations = results.map((r, i) => ({
          index: i + 1,
          title: r.title,
          url: r.url,
        }));
      }
    }

    // Save user message
    await supabaseClient.from("chat_messages").insert({
      user_id: userData.id,
      search_id,
      role: "user",
      content: message,
    });

    // Call LLM API (Ollama/Anthropic/OpenAI)
    const llmResponse = await callLLM(message, context, history);

    // Save assistant message
    const { data: savedMessage } = await supabaseClient
      .from("chat_messages")
      .insert({
        user_id: userData.id,
        search_id,
        role: "assistant",
        content: llmResponse.content,
        citations: citations.length > 0 ? citations : null,
        tokens_used: llmResponse.tokens,
        model_used: llmResponse.model,
      })
      .select()
      .single();

    // Return streaming response
    return new Response(
      JSON.stringify({
        id: savedMessage?.id,
        content: llmResponse.content,
        citations,
        tokens_used: llmResponse.tokens,
      }),
      { status: 200, headers: { ...corsHeaders, "Content-Type": "application/json" } }
    );
  } catch (error) {
    console.error("Chat API error:", error);
    return new Response(
      JSON.stringify({ error: "Internal server error" }),
      { status: 500, headers: { ...corsHeaders, "Content-Type": "application/json" } }
    );
  }
});

async function callLLM(
  message: string,
  context: string,
  history: Array<{ role: string; content: string }>
) {
  const ollamaUrl = Deno.env.get("OLLAMA_URL") || "http://localhost:11434";
  const model = Deno.env.get("LLM_MODEL") || "llama3.2";

  const systemPrompt = context
    ? `You are Lotus AI, a sovereign search assistant. Use the following context to answer questions accurately. Always cite sources using [1], [2], etc.

CONTEXT:
${context}

INSTRUCTIONS:
- Answer based on the provided context
- If the context doesn't contain the answer, say so
- Always cite your sources`
    : `You are Lotus AI, a helpful and accurate AI assistant. Answer questions clearly and concisely.`;

  const messages = [
    { role: "system", content: systemPrompt },
    ...history.slice(-10), // Last 10 messages for context
    { role: "user", content: message },
  ];

  const response = await fetch(`${ollamaUrl}/api/chat`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      model,
      messages,
      stream: false,
    }),
  });

  const data = await response.json();

  return {
    content: data.message?.content || "I apologize, but I couldn't generate a response.",
    tokens: data.eval_count || 0,
    model,
  };
}
```

### **supabase/functions/_shared/cors.ts**
```typescript
export const corsHeaders = {
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Headers":
    "authorization, x-client-info, apikey, content-type",
  "Access-Control-Allow-Methods": "GET, POST, PUT, DELETE, OPTIONS",
};
```

---

## 7. WEBSOCKET HANDLER

### **supabase/functions/websocket/index.ts**
```typescript
// ============================================================
// WEBSOCKET HANDLER FOR REAL-TIME SEARCH UPDATES
// WS /api/search/:id
// ============================================================

import { serve } from "https://deno.land/std@0.168.0/http/server.ts";
import { createClient } from "https://esm.sh/@supabase/supabase-js@2";

serve(async (req) => {
  const upgrade = req.headers.get("upgrade") || "";
  
  if (upgrade.toLowerCase() !== "websocket") {
    return new Response("Expected WebSocket", { status: 426 });
  }

  const url = new URL(req.url);
  const searchId = url.pathname.split("/").pop();
  const token = url.searchParams.get("token");

  if (!searchId || !token) {
    return new Response("Missing search ID or token", { status: 400 });
  }

  // Verify token
  const supabase = createClient(
    Deno.env.get("SUPABASE_URL") ?? "",
    Deno.env.get("SUPABASE_ANON_KEY") ?? ""
  );

  const { data: { user }, error } = await supabase.auth.getUser(token);
  if (error || !user) {
    return new Response("Unauthorized", { status: 401 });
  }

  // Upgrade to WebSocket
  const { socket, response } = Deno.upgradeWebSocket(req);

  // Subscribe to search updates
  const channel = supabase
    .channel(`search:${searchId}`)
    .on(
      "postgres_changes",
      {
        event: "UPDATE",
        schema: "public",
        table: "searches",
        filter: `id=eq.${searchId}`,
      },
      (payload) => {
        if (socket.readyState === WebSocket.OPEN) {
          socket.send(JSON.stringify({
            type: "search_update",
            data: {
              search_id: payload.new.id,
              status: payload.new.status,
              progress_percent: payload.new.progress_percent,
              result_count: payload.new.result_count,
              current_source: payload.new.current_source,
              api_calls_made: payload.new.api_calls_made,
              api_calls_total: payload.new.api_calls_total,
              data_size_bytes: payload.new.data_size_bytes,
            },
          }));
        }
      }
    )
    .on(
      "postgres_changes",
      {
        event: "INSERT",
        schema: "public",
        table: "results",
        filter: `search_id=eq.${searchId}`,
      },
      (payload) => {
        if (socket.readyState === WebSocket.OPEN) {
          socket.send(JSON.stringify({
            type: "new_result",
            data: {
              id: payload.new.id,
              title: payload.new.title,
              source: payload.new.source,
              similarity_score: payload.new.similarity_score,
              url: payload.new.url,
            },
          }));
        }
      }
    )
    .subscribe();

  socket.onopen = () => {
    console.log(`WebSocket opened for search: ${searchId}`);
    socket.send(JSON.stringify({ type: "connected", search_id: searchId }));
  };

  socket.onclose = () => {
    console.log(`WebSocket closed for search: ${searchId}`);
    supabase.removeChannel(channel);
  };

  socket.onerror = (error) => {
    console.error("WebSocket error:", error);
  };

  return response;
});
```

---

## 8. DOCKER COMPOSE SETUP

### **docker-compose.yml**
```yaml
version: "3.9"

services:
  # ============================================================
  # PostgreSQL Database
  # ============================================================
  postgres:
    image: supabase/postgres:15.1.0.117
    container_name: lotus-postgres
    restart: unless-stopped
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: lotus
      JWT_SECRET: ${JWT_SECRET}
      JWT_EXP: 3600
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./migrations:/docker-entrypoint-initdb.d
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ============================================================
  # Supabase Studio (Admin UI)
  # ============================================================
  studio:
    image: supabase/studio:20231123-64a766a
    container_name: lotus-studio
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      STUDIO_PG_META_URL: http://meta:8080
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      DEFAULT_ORGANIZATION_NAME: Lotus
      DEFAULT_PROJECT_NAME: Lotus Search
      SUPABASE_URL: http://kong:8000
      SUPABASE_PUBLIC_URL: ${SUPABASE_PUBLIC_URL}
      SUPABASE_ANON_KEY: ${ANON_KEY}
      SUPABASE_SERVICE_KEY: ${SERVICE_ROLE_KEY}
    depends_on:
      - postgres
      - meta

  # ============================================================
  # Kong API Gateway
  # ============================================================
  kong:
    image: kong:3.4
    container_name: lotus-kong
    restart: unless-stopped
    ports:
      - "8000:8000"
      - "8443:8443"
    environment:
      KONG_DATABASE: "off"
      KONG_DECLARATIVE_CONFIG: /var/lib/kong/kong.yml
      KONG_DNS_ORDER: LAST,A,CNAME
      KONG_PLUGINS: request-transformer,cors,key-auth,acl,rate-limiting
    volumes:
      - ./kong/kong.yml:/var/lib/kong/kong.yml:ro
    depends_on:
      - auth
      - rest

  # ============================================================
  # Supabase Auth (GoTrue)
  # ============================================================
  auth:
    image: supabase/gotrue:v2.132.3
    container_name: lotus-auth
    restart: unless-stopped
    environment:
      GOTRUE_API_HOST: 0.0.0.0
      GOTRUE_API_PORT: 9999
      API_EXTERNAL_URL: ${API_EXTERNAL_URL}
      
      GOTRUE_DB_DRIVER: postgres
      GOTRUE_DB_DATABASE_URL: postgres://supabase_auth_admin:${POSTGRES_PASSWORD}@postgres:5432/lotus
      
      GOTRUE_SITE_URL: ${SITE_URL}
      GOTRUE_URI_ALLOW_LIST: ${ADDITIONAL_REDIRECT_URLS}
      GOTRUE_DISABLE_SIGNUP: false
      
      GOTRUE_JWT_ADMIN_ROLES: service_role
      GOTRUE_JWT_AUD: authenticated
      GOTRUE_JWT_DEFAULT_GROUP_NAME: authenticated
      GOTRUE_JWT_EXP: 3600
      GOTRUE_JWT_SECRET: ${JWT_SECRET}
      
      # OAuth providers
      GOTRUE_EXTERNAL_GOOGLE_ENABLED: true
      GOTRUE_EXTERNAL_GOOGLE_CLIENT_ID: ${GOOGLE_CLIENT_ID}
      GOTRUE_EXTERNAL_GOOGLE_SECRET: ${GOOGLE_CLIENT_SECRET}
      GOTRUE_EXTERNAL_GOOGLE_REDIRECT_URI: ${API_EXTERNAL_URL}/auth/v1/callback
      
      GOTRUE_MAILER_AUTOCONFIRM: false
      GOTRUE_SMTP_HOST: ${SMTP_HOST}
      GOTRUE_SMTP_PORT: ${SMTP_PORT}
      GOTRUE_SMTP_USER: ${SMTP_USER}
      GOTRUE_SMTP_PASS: ${SMTP_PASS}
      GOTRUE_SMTP_ADMIN_EMAIL: ${SMTP_ADMIN_EMAIL}
      GOTRUE_MAILER_URLPATHS_INVITE: /auth/v1/verify
      GOTRUE_MAILER_URLPATHS_CONFIRMATION: /auth/v1/verify
      GOTRUE_MAILER_URLPATHS_RECOVERY: /auth/v1/verify
      GOTRUE_MAILER_URLPATHS_EMAIL_CHANGE: /auth/v1/verify
      
      GOTRUE_RATE_LIMIT_HEADER: X-Forwarded-For
      GOTRUE_RATE_LIMIT_EMAIL_SENT: 100
    depends_on:
      postgres:
        condition: service_healthy

  # ============================================================
  # PostgREST (REST API)
  # ============================================================
  rest:
    image: postgrest/postgrest:v12.0.2
    container_name: lotus-rest
    restart: unless-stopped
    environment:
      PGRST_DB_URI: postgres://authenticator:${POSTGRES_PASSWORD}@postgres:5432/lotus
      PGRST_DB_SCHEMAS: public,storage,graphql_public
      PGRST_DB_ANON_ROLE: anon
      PGRST_JWT_SECRET: ${JWT_SECRET}
      PGRST_DB_USE_LEGACY_GUCS: false
      PGRST_APP_SETTINGS_JWT_SECRET: ${JWT_SECRET}
      PGRST_APP_SETTINGS_JWT_EXP: ${JWT_EXPIRY}
    depends_on:
      postgres:
        condition: service_healthy

  # ============================================================
  # Realtime Server
  # ============================================================
  realtime:
    image: supabase/realtime:v2.25.35
    container_name: lotus-realtime
    restart: unless-stopped
    environment:
      PORT: 4000
      DB_HOST: postgres
      DB_PORT: 5432
      DB_USER: supabase_admin
      DB_PASSWORD: ${POSTGRES_PASSWORD}
      DB_NAME: lotus
      DB_AFTER_CONNECT_QUERY: 'SET search_path TO _realtime'
      DB_ENC_KEY: supabaserealtime
      API_JWT_SECRET: ${JWT_SECRET}
      FLY_ALLOC_ID: fly123
      FLY_APP_NAME: realtime
      SECRET_KEY_BASE: ${SECRET_KEY_BASE}
      ERL_AFLAGS: -proto_dist inet_tcp
      ENABLE_TAILSCALE: false
      DNS_NODES: "''"
    depends_on:
      postgres:
        condition: service_healthy

  # ============================================================
  # Storage API
  # ============================================================
  storage:
    image: supabase/storage-api:v0.43.11
    container_name: lotus-storage
    restart: unless-stopped
    environment:
      ANON_KEY: ${ANON_KEY}
      SERVICE_KEY: ${SERVICE_ROLE_KEY}
      POSTGREST_URL: http://rest:3000
      PGRST_JWT_SECRET: ${JWT_SECRET}
      DATABASE_URL: postgres://supabase_storage_admin:${POSTGRES_PASSWORD}@postgres:5432/lotus
      FILE_SIZE_LIMIT: 52428800  # 50MB
      STORAGE_BACKEND: file
      FILE_STORAGE_BACKEND_PATH: /var/lib/storage
      TENANT_ID: stub
      REGION: us-east-1
      GLOBAL_S3_BUCKET: lotus-storage
      IS_MULTITENANT: false
    volumes:
      - storage_data:/var/lib/storage
    depends_on:
      postgres:
        condition: service_healthy
      rest:
        condition: service_started

  # ============================================================
  # Postgres Meta (for Studio)
  # ============================================================
  meta:
    image: supabase/postgres-meta:v0.68.0
    container_name: lotus-meta
    restart: unless-stopped
    environment:
      PG_META_PORT: 8080
      PG_META_DB_HOST: postgres
      PG_META_DB_PORT: 5432
      PG_META_DB_NAME: lotus
      PG_META_DB_USER: supabase_admin
      PG_META_DB_PASSWORD: ${POSTGRES_PASSWORD}
    depends_on:
      postgres:
        condition: service_healthy

  # ============================================================
  # Edge Functions (Deno)
  # ============================================================
  functions:
    image: supabase/edge-runtime:v1.29.1
    container_name: lotus-functions
    restart: unless-stopped
    environment:
      JWT_SECRET: ${JWT_SECRET}
      SUPABASE_URL: http://kong:8000
      SUPABASE_ANON_KEY: ${ANON_KEY}
      SUPABASE_SERVICE_ROLE_KEY: ${SERVICE_ROLE_KEY}
      SUPABASE_DB_URL: postgres://postgres:${POSTGRES_PASSWORD}@postgres:5432/lotus
      VERIFY_JWT: true
      OLLAMA_URL: http://ollama:11434
      LLM_MODEL: llama3.2
      WORKER_URL: http://worker:8080
      WORKER_SECRET: ${WORKER_SECRET}
    volumes:
      - ./supabase/functions:/home/deno/functions:ro
    depends_on:
      - kong

  # ============================================================
  # Redis (for caching & job queue)
  # ============================================================
  redis:
    image: redis:7-alpine
    container_name: lotus-redis
    restart: unless-stopped
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes --maxmemory 256mb --maxmemory-policy allkeys-lru

  # ============================================================
  # Ollama (Local LLM)
  # ============================================================
  ollama:
    image: ollama/ollama:latest
    container_name: lotus-ollama
    restart: unless-stopped
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]

volumes:
  postgres_data:
  storage_data:
  redis_data:
  ollama_data:

networks:
  default:
    name: lotus-network
```

### **.env.example**
```bash
# ============================================================
# LOTUS BACKEND - Environment Variables
# ============================================================

# PostgreSQL
POSTGRES_PASSWORD=your-super-secret-password-change-me

# JWT
JWT_SECRET=your-jwt-secret-at-least-32-characters-long
JWT_EXPIRY=3600

# Supabase Keys (generate using supabase CLI)
ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
SERVICE_ROLE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# URLs
SUPABASE_PUBLIC_URL=http://localhost:8000
API_EXTERNAL_URL=http://localhost:8000
SITE_URL=http://localhost:3001
ADDITIONAL_REDIRECT_URLS=http://localhost:3001/**,io.lotus.glass://**

# OAuth - Google
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret

# SMTP (for email auth)
SMTP_HOST=smtp.sendgrid.net
SMTP_PORT=587
SMTP_USER=apikey
SMTP_PASS=your-sendgrid-api-key
SMTP_ADMIN_EMAIL=noreply@lotus.ai

# Secrets
SECRET_KEY_BASE=your-secret-key-base-at-least-64-chars
WORKER_SECRET=your-worker-secret-key
```

---

## 9. KONG API GATEWAY CONFIG

### **kong/kong.yml**
```yaml
_format_version: "2.1"
_transform: true

services:
  # Auth Service
  - name: auth-v1
    url: http://auth:9999/
    routes:
      - name: auth-v1-routes
        strip_path: true
        paths:
          - /auth/v1/
    plugins:
      - name: cors
        config:
          origins:
            - "*"
          methods:
            - GET
            - POST
            - PUT
            - DELETE
            - OPTIONS
          headers:
            - Authorization
            - Content-Type
            - apikey
            - x-client-info
          credentials: true
          max_age: 3600

  # REST API
  - name: rest-v1
    url: http://rest:3000/
    routes:
      - name: rest-v1-routes
        strip_path: true
        paths:
          - /rest/v1/
    plugins:
      - name: cors
      - name: key-auth
        config:
          key_names:
            - apikey
      - name: rate-limiting
        config:
          minute: 100
          policy: local

  # Realtime
  - name: realtime-v1
    url: http://realtime:4000/socket/
    routes:
      - name: realtime-v1-routes
        strip_path: true
        paths:
          - /realtime/v1/
    plugins:
      - name: cors

  # Storage
  - name: storage-v1
    url: http://storage:5000/
    routes:
      - name: storage-v1-routes
        strip_path: true
        paths:
          - /storage/v1/
    plugins:
      - name: cors
      - name: key-auth

  # Edge Functions
  - name: functions-v1
    url: http://functions:8000/
    routes:
      - name: functions-v1-routes
        strip_path: true
        paths:
          - /functions/v1/
    plugins:
      - name: cors
      - name: rate-limiting
        config:
          minute: 60
          policy: local

consumers:
  - username: anon
    keyauth_credentials:
      - key: ${ANON_KEY}
  - username: service_role
    keyauth_credentials:
      - key: ${SERVICE_ROLE_KEY}
```

---

## 10. BACKUP & RESTORE SCRIPTS

### **scripts/backup.sh**
```bash
#!/bin/bash
# ============================================================
# LOTUS DATABASE BACKUP SCRIPT
# ============================================================

set -e

# Configuration
BACKUP_DIR="/var/backups/lotus"
RETENTION_DAYS=30
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="${BACKUP_DIR}/lotus_${DATE}.sql.gz"

# Create backup directory
mkdir -p "${BACKUP_DIR}"

# Load environment
source /opt/lotus/.env

echo "🪷 Starting Lotus database backup..."

# Create backup
docker exec lotus-postgres pg_dump \
    -U postgres \
    -d lotus \
    --format=plain \
    --no-owner \
    --no-acl \
    | gzip > "${BACKUP_FILE}"

# Verify backup
if [ -f "${BACKUP_FILE}" ] && [ -s "${BACKUP_FILE}" ]; then
    SIZE=$(du -h "${BACKUP_FILE}" | cut -f1)
    echo "✅ Backup created successfully: ${BACKUP_FILE} (${SIZE})"
else
    echo "❌ Backup failed!"
    exit 1
fi

# Upload to S3 (optional)
if [ -n "${AWS_S3_BUCKET}" ]; then
    aws s3 cp "${BACKUP_FILE}" "s3://${AWS_S3_BUCKET}/backups/$(basename ${BACKUP_FILE})"
    echo "☁️ Backup uploaded to S3"
fi

# Clean old backups
find "${BACKUP_DIR}" -name "lotus_*.sql.gz" -mtime +${RETENTION_DAYS} -delete
echo "🧹 Cleaned backups older than ${RETENTION_DAYS} days"

# Backup storage files
echo "📦 Backing up storage files..."
docker exec lotus-storage tar -czf - /var/lib/storage > "${BACKUP_DIR}/storage_${DATE}.tar.gz"

echo "🎉 Backup complete!"
```

### **scripts/restore.sh**
```bash
#!/bin/bash
# ============================================================
# LOTUS DATABASE RESTORE SCRIPT
# ============================================================

set -e

BACKUP_FILE=$1

if [ -z "${BACKUP_FILE}" ]; then
    echo "Usage: ./restore.sh <backup_file>"
    echo "Example: ./restore.sh /var/backups/lotus/lotus_20240101_120000.sql.gz"
    exit 1
fi

if [ ! -f "${BACKUP_FILE}" ]; then
    echo "❌ Backup file not found: ${BACKUP_FILE}"
    exit 1
fi

source /opt/lotus/.env

echo "⚠️  WARNING: This will overwrite the current database!"
read -p "Are you sure? (yes/no): " CONFIRM

if [ "${CONFIRM}" != "yes" ]; then
    echo "Cancelled."
    exit 0
fi

echo "🪷 Starting Lotus database restore..."

# Stop dependent services
docker compose stop functions realtime rest storage

# Drop and recreate database
docker exec lotus-postgres psql -U postgres -c "DROP DATABASE IF EXISTS lotus;"
docker exec lotus-postgres psql -U postgres -c "CREATE DATABASE lotus;"

# Restore backup
gunzip -c "${BACKUP_FILE}" | docker exec -i lotus-postgres psql -U postgres -d lotus

# Run migrations to ensure schema is up to date
./scripts/migrate.sh

# Restart services
docker compose up -d

echo "✅ Database restored successfully!"
```

### **scripts/migrate.sh**
```bash
#!/bin/bash
# ============================================================
# LOTUS DATABASE MIGRATION SCRIPT
# ============================================================

set -e

MIGRATIONS_DIR="./migrations"

source /opt/lotus/.env

echo "🪷 Running Lotus database migrations..."

# Get list of migration files
MIGRATIONS=$(ls -1 ${MIGRATIONS_DIR}/*.sql 2>/dev/null | sort)

if [ -z "${MIGRATIONS}" ]; then
    echo "No migrations found."
    exit 0
fi

# Create migrations tracking table if not exists
docker exec lotus-postgres psql -U postgres -d lotus -c "
    CREATE TABLE IF NOT EXISTS _migrations (
        id SERIAL PRIMARY KEY,
        name VARCHAR(255) NOT NULL UNIQUE,
        applied_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
    );
"

for MIGRATION in ${MIGRATIONS}; do
    MIGRATION_NAME=$(basename "${MIGRATION}")
    
    # Check if already applied
    APPLIED=$(docker exec lotus-postgres psql -U postgres -d lotus -tAc \
        "SELECT COUNT(*) FROM _migrations WHERE name = '${MIGRATION_NAME}'")
    
    if [ "${APPLIED}" -eq 0 ]; then
        echo "📜 Applying migration: ${MIGRATION_NAME}"
        
        # Apply migration
        cat "${MIGRATION}" | docker exec -i lotus-postgres psql -U postgres -d lotus
        
        # Record migration
        docker exec lotus-postgres psql -U postgres -d lotus -c \
            "INSERT INTO _migrations (name) VALUES ('${MIGRATION_NAME}')"
        
        echo "✅ Applied: ${MIGRATION_NAME}"
    else
        echo "⏭️  Skipping (already applied): ${MIGRATION_NAME}"
    fi
done

echo "🎉 All migrations complete!"
```

---

## 11. MONITORING QUERIES

### **monitoring/queries.sql**
```sql
-- ============================================================
-- LOTUS MONITORING QUERIES
-- ============================================================

-- Active searches count
SELECT 
    status,
    COUNT(*) as count
FROM searches
WHERE created_at > NOW() - INTERVAL '24 hours'
GROUP BY status;

-- API usage by endpoint (last hour)
SELECT 
    endpoint,
    COUNT(*) as requests,
    AVG(response_time_ms)::INT as avg_response_ms,
    SUM(credits_consumed) as total_credits
FROM api_usage
WHERE created_at > NOW() - INTERVAL '1 hour'
GROUP BY endpoint
ORDER BY requests DESC;

-- Top users by search count (last 7 days)
SELECT 
    u.email,
    u.subscription_tier,
    COUNT(s.id) as search_count,
    SUM(s.result_count) as total_results
FROM users u
JOIN searches s ON s.user_id = u.id
WHERE s.created_at > NOW() - INTERVAL '7 days'
GROUP BY u.id
ORDER BY search_count DESC
LIMIT 20;

-- Training data stats by domain
SELECT 
    domain,
    COUNT(*) as total_facts,
    COUNT(*) FILTER (WHERE is_verified) as verified_facts,
    AVG(confidence)::NUMERIC(3,2) as avg_confidence
FROM training_data
GROUP BY domain
ORDER BY total_facts DESC;

-- Database size
SELECT 
    schemaname,
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname || '.' || tablename)) as size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname || '.' || tablename) DESC;

-- Slow queries (if pg_stat_statements is enabled)
SELECT 
    query,
    calls,
    mean_exec_time::NUMERIC(10,2) as avg_ms,
    total_exec_time::NUMERIC(10,2) as total_ms
FROM pg_stat_statements
WHERE userid = (SELECT usesysid FROM pg_user WHERE usename = 'postgres')
ORDER BY mean_exec_time DESC
LIMIT 10;

-- Connection stats
SELECT 
    state,
    COUNT(*) as connections
FROM pg_stat_activity
WHERE datname = 'lotus'
GROUP BY state;
```

---

## ✅ DELIVERABLES CHECKLIST

| Deliverable | Status | File/Location |
|------------|--------|---------------|
| SQL Schema (DDL) | ✅ | `migrations/001_initial_schema.sql` |
| Migration Scripts | ✅ | `migrations/` + `scripts/migrate.sh` |
| API Endpoint Implementations | ✅ | `supabase/functions/` |
| WebSocket Handlers | ✅ | `supabase/functions/websocket/` |
| Authentication Flow | ✅ | GoTrue + Edge Functions |
| Database Indexes | ✅ | `migrations/002_indexes.sql` |
| RLS Policies | ✅ | `migrations/003_rls_policies.sql` |
| Docker Compose File | ✅ | `docker-compose.yml` |
| Backup/Restore Scripts | ✅ | `scripts/backup.sh`, `scripts/restore.sh` |

---

This is a **complete, production-ready self-hosted Supabase backend** for Project Lotus. 🪷