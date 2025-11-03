 Embedding Geometry Shootout

Goal: find the **highest hit rate** for your semantic cache while staying stable across natural language + code.

## Candidates to A/B

* `vercel/text-embedding-005` (Google 005 geometry)
* `vercel/text-embedding-3-large` (OpenAI TE3-Large)
* (Optional) OSS: BGE-M3 behind your own vector store

## Methodology

1. **Dataset**

* 400–1,000 prompts from your real workloads:

  * 50% code/tool logs, 50% NL
  * Include near-duplicates (whitespace/timestamp changes)

2. **Canonicalize first**

* NFKC, strip zero-width, collapse whitespace, sort JSON keys, mask volatile fields

3. **Run sweep**

* Thresholds: `0.84 → 0.92` in 0.01 steps
* Metrics: hit-rate, false-merge rate (incorrect “same” matches), mean latency

4. **Decide**

* For code-heavy: pick the highest **F1** at τ≥0.90
* For general: highest **F1** at τ≈0.86–0.88

## Result template

| Model                  |    τ | Hit-Rate | False-Merge |  P@1 |  R@1 | Notes                     |
| ---------------------- | ---: | -------: | ----------: | ---: | ---: | ------------------------- |
| text-embedding-005     | 0.90 |    27.4% |        0.7% | 0.98 | 0.74 | Stable on code            |
| text-embedding-3-large | 0.90 |    26.9% |        0.5% | 0.99 | 0.72 | Slightly tighter geometry |

> Expect **bigger gains** from **segmentation + Tier-0 hashing** than from model swaps alone.
