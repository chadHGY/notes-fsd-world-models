---
type: source
title: Vela camera-control map — 3 December 2026
status: active
created: 2026-12-04
updated: 2026-12-04
tags:
  - source
  - vela
  - field-map
aliases: []
---

# Vela camera-control map — 3 December 2026

Vela's field map of camera-controlled and interactive novel-view generation, the research line behind dragging the virtual camera in Tesla Reality View. Operation: `ingest-week-20261204`. Captured unchanged from `inbox/vela-2026-12-03-camera-control-map.md`; the underlying notebook map is `notebook/camera-control-map.md`.

The map is a secondary synthesis. Vela reports accessing every URL on 3 December 2026; no code was cloned or run and no benchmark was reproduced. Venue labels come from arXiv comments and repository descriptions except where previously verified.

## Sources

| Local ID | Ledger ID | Source | Published | Label | Link |
|---|---|---|---|---|---|
| VCC-01 | `src-5ea0de20b7d27780cdd8` | CameraCtrl | 2 Apr 2024; ECCV 2024 | Peer-reviewed; code | [link](https://arxiv.org/abs/2404.02101) |
| VCC-02 | `src-a09cc1bb479f02198bfc` | CamI2V | 21 Oct 2024 | Research preprint; code | [link](https://arxiv.org/abs/2410.15957) |
| VCC-03 | `src-7095cc6d6b13ffb9a0b6` | AC3D | 27 Nov 2024; CVPR 2025 | Peer-reviewed; code | [link](https://arxiv.org/abs/2411.18673) |
| VCC-04 | `src-afa1c6bab0db83413d7d` | 4Real-Video | 5 Dec 2024 | Research preprint | [link](https://arxiv.org/abs/2412.04462) |
| VCC-05 | `src-f8d4d6b5a2da3aab0f87` | GS-DiT | 5 Jan 2025 | Research preprint; code | [link](https://arxiv.org/abs/2501.02690) |
| VCC-06 | `src-0661795ee7a57f49051d` | CamCtrl3D | 10 Jan 2025; 3DV 2025 | Peer-reviewed | [link](https://arxiv.org/abs/2501.06006) |
| VCC-07 | `src-3b956d3c9aa5e963f74b` | TrajectoryCrafter | 7 Mar 2025; ICCV 2025 Oral | Peer-reviewed; code | [link](https://arxiv.org/abs/2503.05638) |
| VCC-08 | `src-078fd54a08bfd30e71bc` | ReCamMaster | 14 Mar 2025; ICCV 2025 | Peer-reviewed; code | [link](https://arxiv.org/abs/2503.11647) |
| VCC-09 | `src-e61d76d600a62f7484b0` | CameraCtrl II | 13 Mar 2025 | Research preprint | [link](https://arxiv.org/abs/2503.10592) |
| VCC-10 | `src-e7c0615df8948b70f080` | Uni3C | 21 Apr 2025; SIGGRAPH Asia 2025 | Peer-reviewed; code | [link](https://arxiv.org/abs/2504.14899) |
| VCC-11 | `src-853e7ec80d16b4d27ceb` | CamCloneMaster | 3 Jun 2025; SIGGRAPH Asia 2025 | Peer-reviewed; code | [link](https://arxiv.org/abs/2506.03140) |
| VCC-12 | `src-0eb827ea867180afd3d6` | Captain Safari | 28 Nov 2025; v2 23 Mar 2026 | Research preprint | [link](https://arxiv.org/abs/2511.22815) |
| VCC-13 | `src-30c4fb72714b84f70bbb` | RealCam | 7 May 2026 | Research preprint; project | [link](https://arxiv.org/abs/2605.06051) |
| VCC-14 | `src-a008ccaa989e897846b4` | SPARC | 25 Nov 2026 | Research preprint; project | [link](https://arxiv.org/abs/2611.34064) |
| VCC-15 | `src-26ae7d9fd5fe56115e7c` | AnyCam | 25 Nov 2026 | Research preprint; project | [link](https://arxiv.org/abs/2611.34944) |
| VCC-16 | `src-b937b3aa05b507598332` | VivaWorld | 25 Nov 2026 | Research preprint; project | [link](https://arxiv.org/abs/2611.33591) |
| VCC-17 | `src-e92f9cb827f311c43653` | SplatWAM | 24 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.33467) |
| VCC-18 | `src-291f750aaa1a6d37a7e1` | Street Gaussians | 2 Jan 2024; ECCV 2024 | Peer-reviewed | [link](https://arxiv.org/abs/2401.01339) |
| VCC-19 | `src-7d5b989d2209dbe04517` | DriveDreamer4D | 17 Oct 2024; CVPR 2025 | Peer-reviewed; code | [link](https://arxiv.org/abs/2410.13571) |
| VCC-20 | `src-88ecc30177e41f34733c` | FreeGen | 4 Dec 2025 | Research preprint | [link](https://arxiv.org/abs/2512.04830) |
| VCC-21 | `src-112a349f76e4d8bd90ca` | GA-Drive | 24 Feb 2026; v2 13 Mar 2026 | Research preprint | [link](https://arxiv.org/abs/2602.20673) |
| VCC-22 | `src-0910ea8c1d2fe10f8da3` | Instant NuRec | 15 Jul 2026; v3 25 Nov 2026 | Research preprint; official project | [link](https://arxiv.org/abs/2607.14203) |
| VCC-23 | `src-e2a1c2d7dd34d78446b1` | AETHER | 27 Nov 2026 | Research preprint; code released | [link](https://arxiv.org/abs/2611.37062) |
| — | `src-01490186a89dbd63d5c7` | Camera-Height Regression / EyeHeight | 16 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.21782) |

## Candidate claims mapped

- **C1 → `clm-038`, supported as a lineage claim.** The three-generation reading (pose → geometry → streaming memory) is a synthesis of the mapped papers. The Tesla placement at the output layer is an inference, not a Tesla statement.
- **C2 → `clm-039`, supported as a coverage observation.** The driving-specific entries are offline or reconstruction-first; “real-time” claims use desktop GPUs at different resolutions.
- **C3 → `clm-040`.** The camera-height measurement is the authors'; the implication for Tesla's fixed overhead camera is inference.

## Caveats

- Maturity scores in the notebook map are analyst judgment.
- Venue labels are not independently verified against proceedings pages except where already checked.
- “Real-time” is recorded only where authors claim interactive latency; hardware, resolution and frame time differ.

Sources: [[Vela notebook — baseline 26 November 2026]], [[Vela scout drop — 28 November 2026]]. Related: [[Generative rendering and camera control]], [[Reality View]], [[Driving world models]].
