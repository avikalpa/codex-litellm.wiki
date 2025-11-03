## `Tier-0-Exact-Match-Cache.md`

# Tier-0 Exact-Match Cache (Canonicalization + Hashing)

A tiny reverse proxy that runs **in front of LiteLLM** and returns hits **before** any model call, by hashing canonicalized requests.

## Why

Vendors discount/skip work when a request shares an **identical prefix**. We mirror that by normalizing the request and hashing it.

## Canonicalization

* Unicode **NFKC**, strip zero-width chars
* Collapse whitespace, trim
* **Sort JSON keys** recursively
* **Remove/Mask** volatile fields (timestamps, IDs, random seeds)
* **Segment**: build a `prefix_hash` for stable blocks and a `full_hash` for the whole request
* Include `model`, `temperature`, `top_p`, `max_tokens`, and a **tools schema hash** in the key

## Key shape

```
llm:t0:v1:{model}|t={temp}|p={top_p}|mx={max_tokens}|tools={tools_hash}|prefix={prefix_hash}|full={full_hash}
```

## Deployment

* Keep LiteLLM at `:4000`
* Run Tier-0 proxy at `:3030`
* Point clients to `:3030`

## Works with

* LiteLLM **literal cache** (Tier-1)
* LiteLLM **semantic cache** (Tier-2)
* Provider KV/prompt caching

(See repo guide for Python & Rust reference implementations.)