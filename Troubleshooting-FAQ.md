# Troubleshooting & FAQ

### “My hit rate is low on long contexts.”

* Segment static vs dynamic parts; canonicalize; raise τ for code to **0.90**.

### “Different temps are colliding.”

* Put `model`, `temperature`, `top_p`, `max_tokens`, and a **tools schema hash** into the cache key.

### “Semantic cache is fast but sometimes wrong.”

* Raise τ by 0.01 steps; log false merges; prefer literal/Tier-0 for boilerplate.

### “Do I need RediSearch?”

* If using Redis vector indexing for semantic cache, yes. Otherwise use a vector DB like Qdrant.

### “How do I test quickly?”

* Send the same request twice and check Redis keys for `llm:t0:v1:*`. The second call should hit.
