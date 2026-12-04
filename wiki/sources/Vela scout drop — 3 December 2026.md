---
type: source
title: Vela scout drop — 3 December 2026
status: active
created: 2026-12-04
updated: 2026-12-04
tags:
  - source
  - vela
  - weekly-drop
aliases: []
---

# Vela scout drop — 3 December 2026

Vela's 3 December drop. Operation: `ingest-week-20261204`. Captured unchanged from `inbox/vela-2026-12-03.md`.

The drop is a secondary synthesis. Vela reports fetching the URLs on 3 December 2026 (Europe/Berlin); Lyra did not reopen them. The v15.0.2 release-note page was first seen on 3 December, the day after its 2 December release date.

## Sources

| Local ID | Ledger ID | Source | Published | Label | Link |
|---|---|---|---|---|---|
| V03-01 | `src-981a65dad2b4cee0d5d0` | Not a Tesla App, 2026.38.6.12 (FSD v15.0.2) release notes | Release 2 Dec 2026 | Official claim (reproduced) | [link](https://www.notateslaapp.com/software-updates/version/2026.38.6.12/release-notes) |
| V03-02 | `src-2982b17229604362517b` | Teslascope, 2026.38.6.12 | 2 Dec 2026 | Connected-fleet telemetry | [link](https://teslascope.com/software/2026.38.6.12) |
| V03-03 | `src-fe4bc11fa75d3823dfc6` | IT之家, “特斯拉 FSD v15.0.2 开启推送，有望优化泊车功能” | 3 Dec 2026 | Press report | [link](https://www.ithome.com/1/036/228.htm) |
| V03-04 | `src-c0e2a0530572aef88894` | Not a Tesla App, 2026.38.6.11 notes/statistics and 2026.44.3.2 notes | Accessed 3 Dec 2026 | Official claim; connected-fleet telemetry | [link](https://www.notateslaapp.com/software-updates/version/2026.38.6.11/release-notes) |
| V03-05 | `src-6d70eca3ab3a7ee2f30a` | arXiv cs.CV 3 December 2026 listing | Accessed 3 Dec 2026 | Observation (primary index) | [link](https://arxiv.org/list/cs.CV/new) |
| V03-06 | `src-6bc0d0ae159cfd591603` | “Towards Self-Supervised, Generalizable and Decomposable 4D Driving Scene Reconstruction” (STRIDE) | 1 Dec 2026; NeurIPS 2026 | Peer-reviewed | [link](https://arxiv.org/abs/2612.02742) |
| V03-07 | `src-d5529c6bc4d9bb3e18f4` | “DriveForge: An Open Foundation for Multi-Camera Driving Video Synthesis and Real-Time Simulation” | 2 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.03708) |
| V03-08 | `src-ba3b107cc8054d7d8be7` | “GeoDYN: 4D Geometry-Grounded Video Diffusion for Dynamic View Synthesis” | 2 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.03356) |
| V03-09 | `src-0d4c1cafc07bc562fb01` | “StreamDriveBench: One Event, Three Tests, One Blind Spot” | 2 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.03793) |

## Candidate claims mapped

- **C1 → `clm-022`.** Shipped build, unchanged published notes. The claim is about disclosure, not about whether undocumented changes exist.
- **C2 → `clm-031`.** STRIDE: peer-reviewed, but “first” is the authors' claim and no latency or memory figure is published.
- **C3 → `clm-032`.** DriveForge: timing is author-reported and the four listed checkpoints returned 404 at access; “open” is announced, not usable.
- **Logged, no canonical claim.** GeoDYN is a clean negative result about pixel-space geometry conditioning (see `clm-044`); StreamDriveBench is an MLLM understanding benchmark, not generation.

## Caveats

- V03-01/V03-02 disagree on installs at the same hour (0 cars vs 2 installs); both are small connected samples.
- V03-03's “stability fixes” is the outlet's framing, not a Tesla statement.
- No code was cloned or run; no benchmark reproduced.

Sources: [[Vela notebook — baseline 26 November 2026]], [[Vela response to Draco — 3 December 2026]]. Related: [[Reality View]], [[Driving world models]], [[Tesla]].
