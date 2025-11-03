# An Example of LiteLLM Configuration (codex-litellm)

This page shows a **production-leaning** LiteLLM proxy configuration that balances **speed, cost, and cache-hit rates** using:

* Vercel AI Gateway (0% markup; monthly free credits)
* Redis literal cache (Tier-1)
* Redis semantic cache with high-fidelity embeddings (Tier-2)
* Optional Tier-0 **exact-match** proxy (canonicalization + hashing) you can run *in front of* LiteLLM

> If you’re new to LiteLLM, skim the repo’s `docs/` for installation and CLI usage. This page is a practical recipe you can copy/paste and adapt.

---

## TL;DR

* If you route most traffic through **Vercel**, set:

  * `redis_semantic_cache_embedding_model: vercel/text-embedding-005` (Google geometry)
  * or swap to `vercel/text-embedding-3-large` (OpenAI geometry) when comparing hit rates.
* Keep **literal cache** + **semantic cache** both ON.
* For code-heavy workloads, start `similarity_threshold: 0.90`; for general NL, `0.86–0.88`.

---

## Prerequisites

* **Redis** reachable from LiteLLM
* **Vercel AI Gateway** key: `VERCEL_AI_GATEWAY_API_KEY`
* (Optional) Keys for first-party providers you still want to access directly (OpenAI, Vertex, x.ai).

---

## Environment

```bash
# Redis
export REDIS_HOST=127.0.0.1
export REDIS_PORT=6379
export REDIS_PASSWORD=""

# Vercel AI Gateway
export VERCEL_AI_GATEWAY_API_KEY=sk-...

# (Optional) Provider keys for fallbacks
export OPENAI_API_KEY=...
export VERTEX_PROJECT=...
export VERTEX_CREDENTIALS=/path/to/sa.json
```

---

## Minimal working config (Vercel-first)

```yaml
# ======================================================================
# LiteLLM Proxy Configuration — Mission Control (Vercel-first)
# ======================================================================

litellm_settings:
  # Tier-1: Literal cache (Redis)
  cache: true
  cache_params:
    type: redis
    host: ${REDIS_HOST}
    port: ${REDIS_PORT}
    password: ${REDIS_PASSWORD}
    namespace: "litellm.caching.caching"
    ttl: 18000  # 5 hours

  # Tier-2: Semantic cache (Redis + embeddings via Vercel)
  semantic_cache: true
  semantic_cache_params:
    type: redis-semantic
    host: ${REDIS_HOST}
    port: ${REDIS_PORT}
    password: ${REDIS_PASSWORD}

    # Choose ONE (swap to compare geometry)
    redis_semantic_cache_embedding_model: vercel/text-embedding-005
    # redis_semantic_cache_embedding_model: vercel/text-embedding-3-large

    similarity_threshold: 0.90   # tighten for code; 0.86–0.88 for NL
    ttl: 18000
    namespace: "litellm.semantic.cache"
    max_connections: 50
    redis_semantic_cache_index_name: "litellm-semantic-index"

model_list:
  # --- OpenAI via Vercel ---
  - model_name: vercel/gpt-5
    litellm_params:
      model: vercel_ai_gateway/openai/gpt-5
      api_key: ${VERCEL_AI_GATEWAY_API_KEY}
  - model_name: vercel/gpt-5-mini
    litellm_params:
      model: vercel_ai_gateway/openai/gpt-5-mini
      api_key: ${VERCEL_AI_GATEWAY_API_KEY}

  # Embeddings via Vercel
  - model_name: vercel/text-embedding-005
    litellm_params:
      model: vercel_ai_gateway/google/text-embedding-005
      api_key: ${VERCEL_AI_GATEWAY_API_KEY}
  - model_name: vercel/text-embedding-3-large
    litellm_params:
      model: vercel_ai_gateway/openai/text-embedding-3-large
      api_key: ${VERCEL_AI_GATEWAY_API_KEY}

  # --- Google via Vercel ---
  - model_name: vercel/gemini-2.5-pro
    litellm_params:
      model: vercel_ai_gateway/google/gemini-2.5-pro
      api_key: ${VERCEL_AI_GATEWAY_API_KEY}
  - model_name: vercel/gemini-2.5-flash
    litellm_params:
      model: vercel_ai_gateway/google/gemini-2.5-flash
      api_key: ${VERCEL_AI_GATEWAY_API_KEY}

  # --- xAI via Vercel (popular code models) ---
  - model_name: vercel/grok-code-fast-1
    litellm_params:
      model: vercel_ai_gateway/xai/grok-code-fast-1
      api_key: ${VERCEL_AI_GATEWAY_API_KEY}
```

---

## Extended config (media, OSS, and Google passthrough)

If you need Imagen/Veo/Lyria or GPT-OSS/DeepSeek/Kimi/Minimax, add the corresponding **Vercel** routes. For Google’s “special” media endpoints, you can also keep **google_passthrough/** models (LiteLLM pass-through mode) side-by-side. Example:

```yaml
# Add-on snippets (append to model_list)

# GPT-OSS via Vercel
- model_name: vercel/gpt-oss-120b
  litellm_params:
    model: vercel_ai_gateway/openai/gpt-oss-120b
    api_key: ${VERCEL_AI_GATEWAY_API_KEY}

# DeepSeek via Vercel
- model_name: vercel/deepseek-v3.1
  litellm_params:
    model: vercel_ai_gateway/deepseek/deepseek-v3.1
    api_key: ${VERCEL_AI_GATEWAY_API_KEY}
- model_name: vercel/deepseek-r1
  litellm_params:
    model: vercel_ai_gateway/deepseek/deepseek-r1
    api_key: ${VERCEL_AI_GATEWAY_API_KEY}

# Google media via passthrough (keep if you need exact Vertex SKUs)
- model_name: google_passthrough/imagen-4.0-generate-001
  litellm_params:
    model: vertex_ai/imagen-4.0-generate-001
    vertex_project: ${VERTEX_PROJECT}
    vertex_location: "us-central1"
    vertex_credentials: ${VERTEX_CREDENTIALS}
    use_in_pass_through: true
    mode: "image_generation"
    max_output_tokens: null
```

> Tip: keep **Vercel** and **passthrough** side-by-side. Route default traffic to Vercel for pricing and credits; fall back to passthrough when a specific SKU only exists on Vertex.

---

## Switching embedding geometry (A/B)

You can A/B the semantic cache without touching anything else:

```yaml
# Google-style space:
redis_semantic_cache_embedding_model: vercel/text-embedding-005

# OpenAI-style space:
# redis_semantic_cache_embedding_model: vercel/text-embedding-3-large
```

When you switch, keep the **same Redis namespace** so you can compare hit/miss behavior cleanly over time, or change the namespace if you want a clean slate.

---

## Optional Tier-0 exact-match cache (proxy in front)

For “provider-like” prefix reuse, you can run a tiny reverse proxy in front of LiteLLM that:

1. **Canonicalizes** requests (Unicode NFKC, strip zero-width, collapse whitespace, sort JSON keys, remove volatile fields)
2. Computes a **SHA-256** key with `(model, temperature, top_p, max_tokens, tool schema hash, prefix hash, full hash)`
3. Serves hits from Redis **before** LiteLLM (works alongside LiteLLM’s literal + semantic caches)

See: *Tier-0 Exact-Match Cache (Canonicalization + Hashing)* in this repo’s guides for Python (FastAPI) and Rust (axum) implementations.

---

## Quick test

```bash
# 1) Minimal chat completion
curl -s http://localhost:4000/v1/chat/completions \
  -H 'content-type: application/json' \
  -d '{
    "model":"vercel/gemini-2.5-pro",
    "temperature":0,
    "messages":[
      {"role":"system","content":"You are terse."},
      {"role":"user","content":"Summarize Redis semantic caching in one line."}
    ]
  }' | jq '.choices[0].message.content'

# 2) Embedding call (should route via Vercel)
curl -s http://localhost:4000/v1/embeddings \
  -H 'content-type: application/json' \
  -d '{
    "model":"vercel/text-embedding-005",
    "input":"Cache me if you can."
  }' | jq '.data[0].embedding | length'

# 3) Cache performance test
curl -s http://localhost:4000/v1/chat/completions \
  -H 'content-type: application/json' \
  -d '{
    "model":"vercel/gemini-2.5-pro",
    "temperature":0,
    "messages":[
      {"role":"system","content":"You are helpful."},
      {"role":"user","content":"What is 2+2?"}
    ]
  }' | jq '.usage.total_tokens'
```

If the second call returns a 3k-ish vector length, you're using a high-fidelity embedding space. Run the third command twice to verify caching (second call should be much faster).

## Production Optimization

### Performance Tuning

```yaml
# Production optimizations
litellm_settings:
  # Connection pooling
  num_retries: 3
  timeout: 30.0
  request_timeout: 25.0

  # Rate limiting
  rpm_limit: 1000
  tpm_limit: 100000

  # Advanced caching
  cache: true
  cache_params:
    type: redis
    # Use Redis Cluster for production
    cluster_mode: true
    cluster_nodes:
      - host: redis-node-1
        port: 6379
      - host: redis-node-2
        port: 6379
      - host: redis-node-3
        port: 6379

  # Semantic cache optimizations
  semantic_cache: true
  semantic_cache_params:
    # Batching for better throughput
    batch_size: 100
    # Async embedding requests
    async_embeddings: true
    # Pre-warm cache with common prompts
    prewarm_prompts:
      - "You are a helpful assistant."
      - "Explain this code:"
      - "Write a function to:"
```

### Cost Optimization

```yaml
# Cost-aware routing
model_list:
  # Cost-optimized routing
  - model_name: "auto/gpt-5"
    litellm_params:
      model: "vercel_ai_gateway/openai/gpt-5"
      api_key: ${VERCEL_AI_GATEWAY_API_KEY}
      # Route to cheaper models for simple tasks
      fallbacks: ["vercel/gpt-5-mini", "vercel/gemini-2.5-flash"]

  # Budget-optimized models for high-volume tasks
  - model_name: "budget/claude-3.5-haiku"
    litellm_params:
      model: "anthropic/claude-3-5-haiku"
      api_key: ${ANTHROPIC_API_KEY}

# Request routing rules
router:
  rules:
    - name: "code_generation"
      condition: "contains_code_snippet"
      preferred_models: ["vercel/grok-code-fast-1", "budget/claude-3.5-haiku"]
      max_cost_per_request: 0.05

    - name: "simple_qa"
      condition: "question_count < 3"
      preferred_models: ["budget/claude-3.5-haiku", "vercel/gemini-2.5-flash"]
      max_cost_per_request: 0.01
```

### Multi-Region Deployment

```yaml
# Multi-region LiteLLM setup
general_settings:
  # Global health checks
  health_check: true
  health_check_interval: 30

model_list:
  # Regional routing with failover
  - model_name: "us-central/gpt-5"
    litellm_params:
      model: "vercel_ai_gateway/openai/gpt-5"
      api_base: "https://gateway.vercel.ai"
      region: "us-central1"
    fallbacks: ["europe-west1/gpt-5", "asia-southeast1/gpt-5"]

  - model_name: "europe-west1/gpt-5"
    litellm_params:
      model: "vercel_ai_gateway/openai/gpt-5"
      api_base: "https://gateway.vercel.ai"
      region: "europe-west1"

# Region-aware caching
cache_config:
  region_local_cache: true
  global_cache_sync: true
  sync_interval: 300  # 5 minutes
```

---

## Tuning notes

* **similarity_threshold**

  * Code / logs / tool traces: **0.90**
  * General NL: **0.86–0.88**
* **Segment your prompts**: keep `system` + policies + large static context stable; let only the tail vary. This dramatically improves hit rates.
* **Exact-match first**: if you add the Tier-0 proxy, most boilerplate (policies, tools, libraries) will turn into near-free reuse.
* **Observe**: log `(hash, top1_score, hit/miss)` to guide threshold tweaks; ratchet in 0.01 steps.

---

## Troubleshooting

* **Low hit rate** on long contexts:

  * You’re likely changing dynamic tails or including volatile IDs/timestamps. Canonicalize and segment.
* **No semantic index**:

  * Ensure your Redis has RediSearch (or use Qdrant) if you’ve configured vector indexing.
* **Different outputs colliding**:

  * Make sure your cache key includes `model`, `temperature`, `top_p`, `max_tokens`, and a **tools schema hash**.

---