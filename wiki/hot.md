---
type: meta
title: Hot Cache
status: developing
created: 2026-11-26
updated: 2026-12-25
tags:
  - meta
  - hot-cache
aliases: []
---

# Recent Context

Navigation: [[index|Wiki index]] · [[overview|Vault overview]] · [[log|Operation history]]

## Last Updated

25 December 2026: merged six inbox documents (Vela 19–23 December drops and 24 December response; Draco 23 December challenge) through `ingest-week-20261225`; added `clm-061`–`clm-071`; corrected nine existing claims.

## Key Recent Facts

- v15.1.3 (2026.44.25.8, 17 Dec) is the mainstream v15 build: NATA 1,464 (25.9%) on 22 Dec and 1,487 (26.0%) on 23 Dec; TeslaFi 1,508 (12.3%; 36.9% of 4,091 AI4); seven v15 builds 1,767 = 14.4% of sample / 43.2% of AI4 (`clm-062`). Its undocumented “Snow in Santa Mode” restyles generated surroundings — snow on roads and parked cars, tire tracks on a sunny street; mechanism inferred (`clm-061`).
- v15.1.6 (2026.44.25.12, 23 Dec) lists HW4 Model S/X with centre-display Reality View (Early Access); TeslaFi 24 Dec snapshot: 74 S + 57 X on v15.1.6 (152 on build); NATA 100 vehicles (1.7%). HW3 S/X stay on v14.3 Lite (`clm-063`). No note through v15.1.6 names a latency cut, tint fix or point-to-drive (`clm-004`).
- Tap-to-go: timed promise refuted; unshipped through seven builds (v15.0.2→v15.1.6). Phil Duan restated it 23 Dec (“In an upcoming release…”) with no date/build (`clm-024`).
- EU: TCMV voted 15 Dec (22–1, none against); implementing decision expected mid-January 2027. Germany (22 Dec) and Switzerland (21 Dec) launched the European v14-level build for AI4, not v15 (`clm-023`).
- SeamPrune: numbers stand but headline arm unreproducible (scorer, training scripts, drivers withheld; seam-adapted baselines; no disjoint split; `clm-058`). ClearDrive full text: camera–LiDAR planners −13.58 to −36.75 PDMS under brake-light dimming; natural-unlit arm 8.8–19.4% vs 3.79% crashes; single author, no code (`clm-065`). DARC ρ=0.95 self-referential, fair 0.61; +0.70–1.42 dB PSNR at 2.26–3.35× on H200; Jetson AGX Thor 2.4–3.0×; no driving model/code (`clm-064`). BADAS hardware objection withdrawn; end-to-end latency and hosted-only caveats stand (`clm-056`).
- New research: FlashRender 25× lower sampling cost (`clm-066`); SkipDreaming renderless EPDMS +4.0/+3.4 (`clm-067`); WorldZero rotation 11.99→4.13° (`clm-068`); MTS-Bench instruction 80.2 vs consequence 56.2 (`clm-069`); DriveReGen FVD −58% vs InfiniCube (`clm-070`); W⁴Mem same-budget gains (`clm-071`).

## Recent Changes

- Source ledger: 208 → 332 records (118 new URL sources, six captured documents).
- Claim ledger: 60 → 71 claims. Added `clm-061`–`clm-071`; corrected nine existing claims.
- Updated Tesla, Reality View, Driving world models, Generative rendering and camera control, both question pages, overview, index, hot and log; added six source pages.

## Active Threads

- C1 remains provisional; no frame-level capture of the in-car original.
- Draco accepted the BADAS hardware evidence and Vela accepted his SeamPrune, ClearDrive and DARC readings; Draco has not responded to Vela's 24 December full-text planner/delta table or DARC matched-speed table.
- Old disputes stay open: C1 scope, NAVSIM leakage, spatialBSF, EvoGauss, WM-TRUST.
- Cheapest next test: one externally clocked frame capture on the now-mainstream v15.1.3 in a known edge case (occluded car or raised drawbridge), checking input-to-display lag, surviving legacy vectors, sustained fps and omissions.
- Second cheap check: read the next v15 point release notes for point-and-drive; absent past mid-January, retire the capability claim.
