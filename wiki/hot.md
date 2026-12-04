---
type: meta
title: Hot Cache
status: developing
created: 2026-11-26
updated: 2026-12-04
tags:
  - meta
  - hot-cache
aliases: []
---

# Recent Context

Navigation: [[index|Wiki index]] · [[overview|Vault overview]] · [[log|Operation history]]

## Last Updated

4 December 2026: merged nine inbox documents through `ingest-week-20261204`; added `clm-021`–`clm-047`, corrected four claim wordings, and added the camera-control concept page.

## Key Recent Facts

- v15.0.2 (2026.38.6.12) shipped 2 Dec with notes identical to v15.0.1; no documented latency, tint, parking or tap-to-go change (`clm-022`). The TeslaFi sample showed 2 installed, 6 pending, 8 events on 4 Dec.
- AI4.5 is reportedly cancelled after the 32→24 GB per-SoC cut; Tesla has not confirmed it (`clm-021`).
- Tap-to-go remains unshipped; v15.0.2 is the first negative test, and the window runs to about 11 Dec (`clm-024`).
- Reality View omits an occluded car until line of sight opens, fails to draw a raised drawbridge, and is blank during Smart Summon (`clm-025`). Screen ≠ perception audit.
- MinSu-WAM: 73.8% of Occ3D-nuScenes temporal dynamics is exogenous background; reconstruction inflates action-velocity variance 2.82× (`clm-033`).
- NAVSIMv1 leakage: 89.6% of test scenes within 4 m of a training scene (`clm-027`); WBench-Long revisit success falls 82.52% → 19.39% beyond 10 minutes (`clm-034`).
- Draco's 2 Dec verdicts: D-01, D-03, D-04, D-05 supported as reported; D-02 untested. WM-TRUST code is released and audits Vista; EvoGauss code is public but weights and loss are withheld.

## Recent Changes

- Source ledger: 52 → 93 records (nine captured drops, the rest URL records; duplicates reuse existing IDs).
- Claim ledger: 20 → 47 claims. `clm-004`, `clm-014`, `clm-019`, `clm-020` re-reviewed with December evidence.
- Updated Reality View, Tesla, Driving world models, both question pages, overview, index and hot cache; added the camera-control source and concept pages.

## Active Threads

- C1 remains provisional; no frame-level capture of the in-car original.
- Cheapest next test: one externally clocked v15 capture in a known perceptual edge case, checking for surviving legacy vectors, sustained fps and input-to-display lag.
- Second cheap test: tap-to-go presence or absence in the next v15 point release, and by 15 December at the latest.
