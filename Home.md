# codex-litellm — Wiki

This wiki is a **living notebook** for routing strategies, cache tuning, model picks, and fast-moving research.
Authoritative, versioned docs live in the repo’s `docs/` directory; use this wiki for **what works best this week**.

### Who is this for?

* Builders running **LiteLLM** as a hub with Redis, semantic cache, and multi-provider routing
* Cost/latency nerds who care about cache hit rates, prefix reuse, and model economics
* Folks who want pragmatic recipes, not just reference docs

### Start here

* **[An Example of LiteLLM Configuration](./An-Example-of-LiteLLM-Configuration)** — copy/paste baseline (Vercel-first, dual cache)
* **[Model Routing Recipes](./Model-Routing-Recipes)** — latency/cost/code-heavy presets
* **[Embedding Geometry Shootout](./Embedding-Geometry-Shootout)** — how to test 005 vs TE3-Large vs OSS
* **[Agentic CLI Cost Playbook](./Agentic-CLI-Cost-Playbook)** — budget levers & quick math
* **[KV Cache vs Redis vs Semantic](./KV-Cache-vs-Redis-vs-Semantic)** — what triggers when, and why
* **[Tier-0 Exact-Match Cache](./Tier-0-Exact-Match-Cache)** — canonicalization + hashing proxy
