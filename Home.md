# codex-litellm — Wiki

This wiki is a **living notebook** for routing strategies, cache tuning, model picks, and fast-moving research based on real-world production experience with the codex-litellm project.

Authoritative, versioned docs live in the repo’s `docs/` directory; use this wiki for **what works best this week** and emerging best practices.

### Who is this for?

* **DevOps & Platform Engineers** running **LiteLLM** as a hub with Redis, semantic cache, and multi-provider routing
* **Cost/Performance Engineers** who care about cache hit rates, prefix reuse, and model economics at scale
* **AI/ML Engineers** building agentic workflows that need reliable, cost-effective LLM infrastructure
* **Security Teams** looking for production-ready caching and observability patterns
* Folks who want pragmatic, battle-tested recipes, not just reference docs

### Core Concepts

This wiki focuses on the **four-tier caching architecture** implemented in codex-litellm:

1. **Tier-0 (Exact-Match)**: Pre-proxy canonicalization + SHA-256 hashing
2. **Tier-1 (Literal)**: Redis byte-identical request caching
3. **Tier-2 (Semantic)**: High-fidelity embedding similarity caching
4. **Tier-3 (Provider)**: Leveraging provider-side prompt/KV caching

### Start here

* **[🚀 Quick Start Guide](./Quick-Start)** — Get running in 5 minutes on any platform (npm, termux, openwrt)
* **[An Example of LiteLLM Configuration](./An-Example-of-LiteLLM-Configuration)** — production-ready baseline (Vercel-first, dual cache)
* **[Model Routing Recipes](./Model-Routing-Recipes)** — latency/cost/code-heavy routing strategies
* **[Embedding Geometry Shootout](./Embedding-Geometry-Shootout)** — how to test 005 vs TE3-Large vs OSS models
* **[Agentic CLI Cost Playbook](./Agentic-CLI-Cost-Playbook)** — budget levers & cost optimization math
* **[KV Cache vs Redis vs Semantic](./KV-Cache-vs-Redis-vs-Semantic)** — what triggers when, and why
* **[Tier-0 Exact-Match Cache](./Tier-0-Exact-Match-Cache)** — canonicalization + hashing proxy details

### Advanced Topics

* **[Agent Architecture Guide](./AGENTS.md)** — Understanding the codex-litellm development workflow
* **[Project Roadmap](./TODOS.md)** — Current priorities and future development plans
* **[Production Deployment Patterns](./Production-Patterns)** — Real-world deployment strategies
* **[Monitoring & Observability](./Monitoring-Guide)** — Telemetry, alerting, and performance tuning


---

*Wiki last updated: Mon Nov  3 06:18:57 UTC 2025*
