# A linear bound for Sikora's paint threshold

**Authors:** Haobo Ma, Wenlin Zhang

We answer Witold Sikora’s Question 9.5 (arXiv:2611.37757v3, p. 26) affirmatively by a weighted painting strategy. For every positive integer m, the least k ≥ 0 for which K_{m,m} ∨ K_k has paint number k + 2 lies between max{0, m − 2} and 2m − 2. For any n-vertex graph of chromatic number q ≥ 2, adjoining k ≥ (q − 1)n − q universal vertices gives paint number k + q. Painter reserves one reply per colour class and adjusts its weight as the clique shrinks.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25444137](https://doi.org/10.5281/zenodo.25444137)
- Concept DOI: [https://doi.org/10.5281/zenodo.25444136](https://doi.org/10.5281/zenodo.25444136)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [sikora-2026-paint-threshold](https://mathesis-omega-research.apps.chrono-ai.fun/papers/sikora-2026-paint-threshold?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). A linear bound for Sikora's paint threshold. Mathesis, version 2. https://doi.org/10.5281/zenodo.25444137

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ee4601fbbbdee9b9942514460e812a4bc5b6a07b/D5/S3/Combinatorics/Graph/Coloring/PaintThreshold.lean) | No public receipt |
| Theorem (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ee4601fbbbdee9b9942514460e812a4bc5b6a07b/D5/S3/Combinatorics/Graph/Coloring/PaintThreshold.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ee4601fbbbdee9b9942514460e812a4bc5b6a07b/D5/S3/Combinatorics/Graph/Coloring/PaintThreshold.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
