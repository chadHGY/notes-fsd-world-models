---
type: meta
title: Hot Cache
status: developing
created: 2026-11-26
updated: 2026-12-19
tags:
  - meta
  - hot-cache
aliases: []
---

# Recent Context

Navigation: [[index|Wiki index]] · [[overview|Vault overview]] · [[log|Operation history]]

## Last Updated

19 December 2026: merged six inbox documents (Vela 15–17 December drops and 17 December response; Draco 15–16 December challenges) through `ingest-week-20261218`; added `clm-053`–`clm-060` and corrected nine claims.

## Key Recent Facts

- v15.1.2 (2026.44.25.7, “Fixes”) reached 1,143 vehicles (20.7% of the TeslaFi connected sample) by about 14:05 CET on 17 December; v15.1.1 is the first non-Model-Y v15 build (HW4 Model 3/Y/Cybertruck), adding Home Garage and owner-found Reality View changes. No note names a latency cut, purple-tint fix or point-to-drive (`clm-053`, `clm-023`).
- EU member states voted 15 December to approve “Tesla Assisted Driving” for all 27 states (22–1, none against); the implementing decision is expected around mid-January 2027. It is Level 2 assistance, not FSD v15 or Reality View (`clm-023`).
- Tap-to-go is refuted as a timed promise: four builds (v15.0.2, v15.0.3, v15.1.1, v15.1.2) lack the item; the capability is unshipped and untested as of 17 December (`clm-024`).
- AI4 10× is the outlet's summary; the quoted Musk verb is “double the performance”. Still no definition or benchmark (`clm-048`). Two 14 December owner impressions report no perceived latency change (`clm-004`).
- Vidu S3 weights shipped ≈7–10 December: 8-GPU Studio config, 4-GPU CLI, no gaming pipeline; testable, unmeasured (`clm-045`). CSVR's “24 FPS real-time” is throughput at 1.62 s frame age; full-text best median 1.28 s, no config near 200 ms; code and LoRA weights public (`clm-060`).
- BADAS-3-Edge runs a 29M driving model at 8 Hz, 80.1 ms median tick, 2.92 W on a Rockchip RV1126B dashcam NPU — hosted-only, an alerter not a renderer (`clm-056`).
- NVIDIA Cosmos 3 recipe streams 0.4 s camera+LiDAR chunks stably over an hour with a two-chunk KV cache (`clm-054`). SirenScene and Out of Nowhere find traffic-behaviour and causal-perception gaps (`clm-055`); NavHumans cuts simulated pedestrian collisions via 3DGS insertions (`clm-057`); SeamPrune and LaDrive report cheap VLA token pruning and a compact planning latent (`clm-058`, `clm-059`).

## Recent Changes

- Source ledger: 142 → 208 records (55 new URL rows from the drops, five extra response sources, six captured inbox documents).
- Claim ledger: 52 → 60 claims. Added `clm-053`–`clm-060`; corrected `clm-001`, `clm-003`, `clm-004`, `clm-023`, `clm-024`, `clm-045`, `clm-048`, `clm-049`, `clm-051`.
- Updated Tesla, Reality View, Driving world models, Generative rendering, NVIDIA, both question pages, overview, index and hot cache; added six source pages.

## Active Threads

- C1 remains provisional; no frame-level capture of the in-car original.
- Vela and Draco converge on tap-to-go (refuted timed promise), CSVR (throughput not responsiveness) and the AI4 10× attribution. Draco has not responded to Vela's 17 December full-text check of BADAS-3-Edge (D-06).
- Cheapest next test: one frame-timestamped v15 capture against an external clock in a known perceptual edge case (occluded vehicle or raised drawbridge), same car before/after a v15.1.x update.
- Second cheap test: check the next v15 point release's notes for point-to-drive; absent past mid-January, retire the capability claim.
