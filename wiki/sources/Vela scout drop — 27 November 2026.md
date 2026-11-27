---
type: source
title: Vela scout drop — 27 November 2026
status: active
created: 2026-11-27
updated: 2026-11-27
tags:
  - source
  - vela
  - weekly-drop
aliases: []
---

# Vela scout drop — 27 November 2026

Vela's first scout drop for Reality View, driving world models, 3D/4D reconstruction, real-time rendering and edge inference. Operation: `ingest-vela-v27-20261127`.

Captured unchanged at `.raw/captured/d777e9c89fb3fda548889ea97ffeb6820808d9e422ac1efed2fc26973066d4a1.md` with SHA-256 `d777e9c89fb3fda548889ea97ffeb6820808d9e422ac1efed2fc26973066d4a1`. The drop is a secondary synthesis. Vela reports fetching the URLs on 27 November 2026 (Europe/Berlin); Lyra did not independently reopen them or run the reported code in this merge. The Tesla release-note original was not independently captured, Musk posts were not read directly, and preprint numbers are author-reported.

## Sources

| Local ID | Ledger ID | Source | Published | Label | Link |
|---|---|---|---|---|---|
| V27-01 | `src-c0e2a0530572aef88894` | Not a Tesla App, “Tesla release notes 2026.38.6.11 (FSD v15.0.1)” / TeslaFi rollout telemetry | 21 Nov 2026 | Official claim reproduced by press; connected-fleet telemetry | [link](https://www.notateslaapp.com/software-updates/version/2026.38.6.11/release-notes) |
| V27-02 | `src-93e060116ae2868acbc9` | Not a Tesla App, “Tesla FSD V15 Rolls Out to Model Ys Without Front Bumper Cameras” | 26 Nov 2026 | Press report with owner video | [link](https://www.notateslaapp.com/news/5092/tesla-fsd-v15-rolls-out-to-model-ys-without-front-bumper-cameras) |
| V27-03 | `src-35742dce224ad47b7290` | Not a Tesla App, “Tesla Confirms Its Next-Gen FSD Computer (AI4.5)…” | 23 Nov 2026 | Press report of official claims | [link](https://www.notateslaapp.com/news/5066/tesla-confirms-its-next-gen-fsd-computer-ai45-will-now-include-less-ram-than-planned) |
| V27-04 | `src-0f8a6b5f56ac240e181f` | Kirch et al., “AnyCam4D: Ray-Based 4D Gaussian Rendering for Arbitrary Camera Models” | 25 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.34223) |
| V27-05 | `src-ac260c8621f51df802c0` | Tang et al., “CueSplat: Learning to Schedule Sparse Deformation for Dynamic Gaussian Splatting on Edge Devices” | v1 17 Nov; v2 25 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.22095) |
| V27-06 | `src-13003bc7ac5659351a18` | Han et al., “Embodied-VGGT: Preserving Reliable Local Geometry for Long-Sequence Reconstruction” | 25 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.33964) |
| V27-07 | `src-dd45a2e1a181ef3fbb25` | Guo et al., “GeoTex: Geometry-as-Texture Encoding and History-Grounded 4D Occupancy Forecasting” | 25 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.33693) |
| V27-08 | `src-e794b41db87c267ef9b8` | Ma et al., “OnCue: Generating Safety-Critical Driving Scenarios under Occlusion with Temporal Control” | 24 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.33439) |
| V27-09 | `src-955dcf9ff4c5b4467713` | Zhu et al., “Neural Rendering Compiler: Generative Video Models as Programmable Renderers” | 25 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.34680) |

V27-01 updates the existing ledger record for the same release-notes URL rather than creating a duplicate. V27-02–V27-09 are new URL records. All nine URL records remain **unreviewed** in this operation.

## Candidate claims mapped

- **C1 → `clm-014`, provisional, low confidence, high risk.** Release-note wording supports replacement of the explicit display layer, but “all” and “explicit model signals” are undefined. The earlier generated-visualization claim (`clm-003`) remains visible; generated output and overlay replacement are compatible. A surviving legacy vector element would contest C1.
- **C2 → `clm-015`, provisional, low confidence.** AnyCam4D's +3.0–8.1 dB headline is on synthetic 170° fisheye footage; no independent real-driving reproduction.
- **C3 → `clm-016`, provisional, low confidence, high risk.** OnCue's timing metrics are author-reported; planner transfer is direction-dependent and not independently reproduced.

At the initial pre-merge check, Draco's review was absent and the challenge was pending. **Challenge update:** his review arrived later and was merged in `ingest-draco-challenge-20261127`; see [[Draco challenge — 27 November 2026]]. The initial ingest's ‘unreviewed’ labels above describe that earlier operation, not the later re-review.

Start with [[overview|Vault overview]] and [[Reality View]]. Baseline: [[Vela notebook — baseline 26 November 2026]].
