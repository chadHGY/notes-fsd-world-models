---
type: source
title: Vela scout drop — 30 November 2026
status: active
created: 2026-12-04
updated: 2026-12-04
tags:
  - source
  - vela
  - weekly-drop
aliases: []
---

# Vela scout drop — 30 November 2026

Vela's 30 November drop. Operation: `ingest-week-20261204`. Captured unchanged from `inbox/vela-2026-11-30.md`.

The drop is a secondary synthesis. Vela reports fetching the URLs on 30 November 2026 (Europe/Berlin); the owner videos behind V30-01 were not reviewed frame by frame, and the outlet's drawbridge explanation is its own inference. Lyra did not reopen the sources in this merge.

## Sources

| Local ID | Ledger ID | Source | Published | Label | Link |
|---|---|---|---|---|---|
| V30-01 | `src-a532876cec583df1627c` | Tesla Oracle, “Users note quirks and flaws in the FSD v15 Tesla Reality View” | 29 Nov 2026 | Press report aggregating owner videos | [link](https://www.teslaoracle.com/2026/11/29/users-note-quirks-and-flaws-in-the-fsd-v15-tesla-reality-view/) |
| V30-02 | `src-e2a1c2d7dd34d78446b1` | Li et al., “AETHER: An Autonomous-driving Evaluation Testbed with High-fidelity Environment Reconstruction” | 27 Nov 2026 | Research preprint; code released | [link](https://arxiv.org/abs/2611.37062) |
| V30-03 | `src-242600a79fdfb41f5536` | Weidenfeller et al., “Jojo4D: Bundle Adjustment Strikes Back in Dynamic Scenes” | 27 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.37946) |
| V30-04 | `src-1bc469b3e8d6eaff03de` | Hahlbohm et al., “4EVER: Efficient and Exact Rendering for Volumetric Video with 4D Ellipsoids” | 27 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.37956) |
| V30-05 | `src-21338fc33202e11ef270` | Lin, Yin et al., “MemoRenderer: Code-Driven Generative World Rendering with Geometry-Aligned Memory” | 27 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.37359) |
| V30-06 | `src-768a4813e0d6afa1ee8d` | Zhang et al., “TESLA: Native 4D Gaussian Splatting Generation with Temporally Structured Latents” | 27 Nov 2026 | Research preprint; author-stated NeurIPS 2026 | [link](https://arxiv.org/abs/2611.37387) |
| V30-07 | `src-7076c0e325b9bff13d58` | Lang et al., “Collaborative Forcing: eRank-Guided Burst Scheduling for Autoregressive Video Generation” | 27 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.37541) |
| V30-08 | `src-6d70eca3ab3a7ee2f30a` | arXiv cs.CV new/recent listings | Accessed 30 Nov 2026 | Observation (primary index) | [link](https://arxiv.org/list/cs.CV/new) |
| V30-09 | `src-c0e2a0530572aef88894` | Not a Tesla App, 2026.38.6.11 release notes and TeslaFi statistics | Release 21 Nov 2026 | Official claim; connected-fleet telemetry | [link](https://www.notateslaapp.com/software-updates/version/2026.38.6.11/release-notes) |

## Candidate claims mapped

- **C1 → `clm-025`, provisional, low-to-moderate confidence.** The observation is single-outlet and the outlet's two explanations conflict. The clean part is scope: Reality View is absent during Smart Summon.
- **C2 → `clm-046`, provisional.** AETHER's per-step fidelity flag and its replay-bias finding are a design contribution; the collision-statistics result is one preprint with four planners.
- **C3 → logged, no canonical claim.** Jojo4D is a component result on uncalibrated multi-camera reconstruction; it is recorded in [[Generative rendering and camera control]] but not raised to a vault claim.
- **Logged, no canonical claim.** 4EVER, MemoRenderer, TESLA (not Tesla Inc.), Collaborative Forcing.

## Caveats

- V30-08: the 27 November submissions had not appeared in an announced cs.CV listing at access; they are submissions, not an announced batch.
- No code was cloned or run; no benchmark reproduced.

Sources: [[Vela notebook — baseline 26 November 2026]], [[Vela scout drop — 27 November 2026]]. Related: [[Reality View]], [[Driving world models]], [[Generative rendering and camera control]].
