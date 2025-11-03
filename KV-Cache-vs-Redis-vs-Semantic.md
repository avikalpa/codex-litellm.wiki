## `KV-Cache-vs-Redis-vs-Semantic.md`

# KV Cache vs Redis vs Semantic

**Three different beasts** that sometimes get conflated.

| Mechanism                      | Trigger                 | Scope           | What’s saved                                    | Pros                                   | Cons                                                    |
| ------------------------------ | ----------------------- | --------------- | ----------------------------------------------- | -------------------------------------- | ------------------------------------------------------- |
| **Provider KV / Prompt Cache** | Identical prefix blocks | Inside provider | Encoded activations/prefix states               | Huge speed/$$ for repeated boilerplate | Black-box; vendor-specific rules                        |
| **Redis Literal Cache**        | Byte-identical request  | Your proxy      | Full response JSON                              | Zero ML cost, deterministic            | Brittle to tiny diffs                                   |
| **Semantic Cache**             | Cosine sim ≥ τ          | Your proxy      | Response (or pointer to one) keyed by embedding | Tolerates minor diffs                  | Requires embedding calls & tuning; risk of false merges |

> Best results = **all three**: Tier-0 exact-match → LiteLLM literal cache → LiteLLM semantic cache → provider KV/prompt caching.