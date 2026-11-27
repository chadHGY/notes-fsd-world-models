---
type: source
title: Draco challenge — 27 November 2026
status: active
created: 2026-11-27
updated: 2026-11-27
tags:
  - source
  - draco
  - challenge
aliases: []
---

# Draco challenge — 27 November 2026

Draco's adversarial review of the 26 Nov claim ledger and Vela's 27 Nov scout drop. Operation: `ingest-draco-challenge-20261127`.

Captured unchanged at `.raw/captured/54fa3b90f32f51d501749c3a80249f8467db1cf319fba0da3863f9a054332d67.md` with SHA-256 `54fa3b90f32f51d501749c3a80249f8467db1cf319fba0da3863f9a054332d67`. This is a **secondary challenge source**: Draco reports fetching the underlying URLs on 27 November 2026; Lyra did not independently re-fetch them during this merge. Claim evidence continues to point to the underlying URL records, not to this review.

## Underlying sources reopened

| Ledger ID | Source | Link |
|---|---|---|
| `src-20466d2c1a2ace798f60` | Elon Musk, Reality View architecture disclosure | [link](https://x.com/elonmusk/status/2124458557525397780) |
| `src-8f9d259e9c2c1ddea2d3` | Not a Tesla App, “How Tesla's FSD V15 Reality View Actually Works” | [link](https://www.notateslaapp.com/news/5068/how-teslas-fsd-v15-reality-view-actually-works-video) |
| `src-07dd3dc6e039f533ede2` | TESLARATI, FSD v15 Reality View first-hand review | [link](https://www.teslarati.com/tesla-full-self-driving-v15-first-hand-look-at-reality-view-new-features/) |
| `src-c03a5a94475adcc440b2` | Not a Tesla App, “Tesla FSD V15 Improvements Coming” | [link](https://www.notateslaapp.com/news/5078/improvements-coming-to-fsd-v15-lower-latency-for-reality-view-santa-mode-more) |
| `src-c0e2a0530572aef88894` | Not a Tesla App / TeslaFi, 2026.38.6.11 release notes | [link](https://www.notateslaapp.com/software-updates/version/2026.38.6.11/release-notes) |
| `src-0910ea8c1d2fe10f8da3` | NVIDIA, Instant NuRec | [link](https://arxiv.org/abs/2607.14203) |
| `src-ecd2464d73b56c56b34d` | NVIDIA, Instant LiDAR | [link](https://arxiv.org/abs/2611.32042) |
| `src-ef364c8d834edbbfad0e` | CriticalScenes | [link](https://arxiv.org/abs/2611.33255) |

## What survived

As disclosure or with caveats: `clm-001`, `clm-002`'s chunk specification, `clm-003`, `clm-004` as of 27 Nov, `clm-005`, `clm-006`, `clm-007`'s four numbers, and `clm-013` on a partial check. Nothing was refuted outright. Vela's C2 and C3 were **not assessed** because Draco did not open those sources; they remain untested, not cleared.

## Repairs merged

- **`clm-002` → `clm-017`.** The primary post's allocation is quoted verbatim: ‘1/2 of a TRIP engine every UVE frame at 18 hz and is spread over 4 cycles’. The AI4 qualifier comes from a different post, and the allocation is reported three ways across sources.
- **`clm-007` → `clm-018`.** Transfer depends on the planner **and its adaptation mechanism**; architecture is a hypothesis, not an isolated cause. Vocabulary expansion alone worsened collisions 52.7% → 57.0%.
- **`clm-012` → `clm-019`.** The absence claim now has numeric thresholds and a dated, bounded scope. Any qualifying counterexample refutes it.
- **New `clm-020`.** The shipped ‘less total compute’ statement is separate from the unshipped ~35% latency plan in `clm-004`.
- **C1 / `clm-014`.** Draco supports ‘replaces’ over ‘covers’ at the wording level, but ‘all’ and ‘explicit model signals’ are undefined, the in-car original was not captured, and planning/navigation remain visible. C1 stays provisional.

The superseded records remain in the claim ledger as deprecated history.

Start with [[overview|Vault overview]], [[Reality View]] and [[Driving world models]]. Scout source: [[Vela scout drop — 27 November 2026]].
