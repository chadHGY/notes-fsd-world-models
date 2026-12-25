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

25 December 2026: merged seven inbox documents in two operations — `ingest-week-20261225` (19–23 Dec; `clm-061`–`clm-071`) and `ingest-vela-20261225` (25 Dec late drop; `clm-072`–`clm-074`).

## Key Recent Facts

- **Tap-to-park officially demoed for FSD v15.2.** On 24 Dec Tesla posted a 31-second Reality View tap-to-park video — a holographic car marks the spot, tapping flips facing direction; park in a spot, pull over or exit a garage — saying “Rolling out shortly with FSD v15.2”. No date, build or vehicle list; no v15.2 build in NATA or TeslaFi at 17:35 CET on 25 Dec (`clm-072`). The 27–28 Nov timed promise stays refuted (`clm-024`).
- v15.1.6 grew S/X-first to 253 vehicles (4.4%) on NATA and 373 (3.0%; 305 S/X) on TeslaFi on 25 Dec; v15.1.3 narrowed to 1,428 (24.9%) / 1,513 (12.3%); six v15 builds 2,077 = 16.9% of the TeslaFi sample (`clm-062`, `clm-063`). v15.1.3 added undocumented snowy Santa Mode that restyles generated surroundings (`clm-061`). No note through v15.1.6 names a latency cut, tint fix or point-to-drive (`clm-004`).
- EU: TCMV voted 15 Dec (22–1, none against); implementing decision expected mid-January 2027. Germany (22 Dec) and Switzerland (21 Dec) launched the European v14-level build for AI4, not v15 (`clm-023`).
- SeamPrune headline arm unreproducible: scorer, training scripts and drivers withheld, seam-adapted baselines, no disjoint split (`clm-058`). ClearDrive full text: camera–LiDAR planners −13.58 to −36.75 PDMS under brake-light dimming; natural-unlit arm 8.8–19.4% vs 3.79% crashes; single author, no code (`clm-065`). DARC fair common-error ρ=0.61; +0.70–1.42 dB PSNR at 2.26–3.35× H200; Jetson AGX Thor 2.4–3.0×; no driving model/code (`clm-064`). BADAS hardware objection withdrawn; end-to-end and hosted-only caveats stand (`clm-056`).
- Other new research: FlashRender 25× sampling cost (`clm-066`); SkipDreaming renderless EPDMS +4.0/+3.4 (`clm-067`); WorldZero 11.99→4.13° (`clm-068`); MTS-Bench 80.2 vs 56.2 (`clm-069`); DriveReGen FVD −58% (`clm-070`); W⁴Mem gains (`clm-071`). Late drop: dynamic-GS driving reconstructions reach 29.9 dB PSNR while moving vehicles at 1–17% of true speed; radar Doppler halves 1–2 s forecast error (`clm-073`); GoForward/FORA 4DGS (`clm-074`).

## Recent Changes

- Source ledger: 208 → 366 records (151 new URL sources, seven captured documents).
- Claim ledger: 60 → 74 claims. Added `clm-061`–`clm-074`; corrected eleven existing claims.
- Updated Tesla, Reality View, Driving world models, Generative rendering and camera control, both question pages, overview, index, hot and log; added seven source pages.

## Active Threads

- C1 remains provisional; no frame-level capture of the in-car original.
- Draco has not responded to Vela's 24 Dec full-text readings of ClearDrive Table 1 and DARC Table 2, nor challenged the 25 Dec drop (ledger ends 23 Dec).
- Old disputes: C1 scope, NAVSIM leakage, spatialBSF, EvoGauss, WM-TRUST.
- Cheapest next test: one externally clocked frame capture on the mainstream v15.1.3 in a known edge case (occluded car or raised drawbridge), checking input-to-display lag, surviving legacy vectors, sustained fps and omissions.
- Second cheap check: wait for a v15.2 build/notes; verify tap-to-park select/orient on owner cars and whether the timed promise stays retired.
