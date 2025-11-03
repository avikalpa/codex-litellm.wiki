## `Agentic-CLI-Cost-Playbook.md`

# Agentic CLI Cost Playbook

A quick, reproducible way to keep daily spend under control without gutting quality.

## Cost levers (ranked by impact)

1. **Tier-0 exact-match cache**: canonicalize + hash → free reuse of static boilerplate.
2. **Prompt segmentation**: cache system/policy/libs separately from tail.
3. **Provider KV/prompt caching**: stick to providers that discount cached reads.
4. **Semantic cache**: recover near-duplicates with high-fidelity embeddings.
5. **Context diets**: dedupe, truncate, and summarize tool logs.

## Back-of-the-envelope

Let:

* `C_raw` = raw provider cost for N requests
* `h0` = Tier-0 hit rate
* `h1` = literal cache hit rate
* `h2` = semantic cache hit rate (on the *misses* above)
* `α` = average fraction of the prompt that is reused as a cached prefix
* `δ` = provider discount factor for cached reads (0 < δ < 1)

Approximate effective cost:

```
C_eff ≈ C_raw * [ (1 - h0) * (1 - h1) * (1 - h2)
                 + δ * α * ((1 - h0) * (1 - h1) * (1 - h2)) ]
```

Interpretation: first term is fully uncached; second term applies when providers credit the reused prefix.

## Checklist

* [ ] Canonicalize (NFKC, strip ZW, collapse WS, stable JSON)
* [ ] Add Tier-0 proxy
* [ ] Set semantic τ = 0.90 (code) / 0.86–0.88 (NL)
* [ ] Chunk static context; avoid volatile IDs/timestamps
* [ ] Monitor `(hash, top1_score, hit/miss)` and iterate weekly
