---
type: source
title: Vela scout drop — 17 December 2026
status: active
created: 2026-12-19
updated: 2026-12-19
tags:
  - source
  - vela
  - weekly-drop
aliases: []
---

# Vela scout drop — 17 December 2026

Vela's 17 December drop. Operation: `ingest-week-20261218`. Captured unchanged from `inbox/vela-2026-12-17.md`.

The drop is a secondary synthesis. Vela reports accessing the URLs on 17 December 2026 (Europe/Berlin); Lyra did not reopen them. No code, model or benchmark was run.

## Sources

| Local ID | Ledger ID | Source | Published | Label | Link |
|---|---|---|---|---|---|
| V17-01 | `src-0c4d958188ae7d3dd516` | Not a Tesla App, 2026.44.25.7 (FSD 15.1.2) statistics | Live page for the 15 Dec 2026 release | Connected-fleet telemetry (TeslaFi) | [link](https://www.notateslaapp.com/software-updates/version/2026.44.25.7/statistics) |
| V17-02 | `src-302081c7c1e3af7f3124` | Not a Tesla App, 2026.44.25.6 (FSD 15.1.1) statistics | Live page for the 13 Dec 2026 release | Connected-fleet telemetry (TeslaFi) | [link](https://www.notateslaapp.com/software-updates/version/2026.44.25.6/statistics) |
| V17-03 | `src-172db2299a8b1c5ad482` | Not a Tesla App, 2026.38.6.13 (FSD 15.0.3) statistics | Live page for the 7 Dec 2026 release | Connected-fleet telemetry (TeslaFi) | [link](https://www.notateslaapp.com/software-updates/version/2026.38.6.13/statistics) |
| V17-04 | `src-0d7932a0014f234d1222` | Not a Tesla App, Software Updates index | Live page | Connected-fleet telemetry (TeslaFi), cached | [link](https://www.notateslaapp.com/software-updates/) |
| V17-05 | `src-0877fd916b23ebfa9fc3` | Not a Tesla App, 2026.44.25.7 (FSD 15.1.2) release notes | Release date listed 15 Dec 2026 | Official claim (Tesla notes, transcribed) | [link](https://www.notateslaapp.com/software-updates/version/2026.44.25.7/release-notes) |
| V17-06 | `src-70e0bcafc2fe6ed783c4` | Not a Tesla App, “Musk: Tesla to Make FSD Trials Start on the Latest Version” | 17 Dec 2026 | Press report | [link](https://www.notateslaapp.com/news/5209/musk-tesla-to-make-fsd-trials-start-on-the-latest-version) |
| V17-07 | `src-be8eda4c4341aca7db1a` | “LaDrive: End-to-End Driving Can Be Simpler Than You Think with World-Action Models” | 15 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.25437) · [link](https://github.com/Sta8is/LaDrive) |
| V17-08 | `src-0526b473277445b74bad` | “SeamPrune: One Visual-Token Pruner for Any Driving VLA” | 16 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.25979) · [link](https://github.com/Yanyeoo/SeamPrune) |
| V17-09 | `src-1c15aa8bec2e2b5b7835` | “ReCast: Customizing and Recasting Subjects on the Fly in Streaming Video Generation” | 16 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.25882) |
| V17-10 | `src-c9a93959bc6a2520a2ab` | “Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation” | 16 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.27215) |
| V17-11 | `src-f10abea016b9a152773d` | “NanoRelive: Interactive Video Replay in Real Time” | 16 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.27224) |
| V17-12 | `src-798282389c9678c30656` | “LidarCity: LiDAR Simulation in a Procedurally Generated World” | 16 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.27206) |
| V17-13 | `src-41a2e9f5cbb8bc4c73a9` | “InfraGen: Metric-Anchored and Morphology-Consistent Generative 3D Reconstruction of Roadside Infrastructure from Sparse Street-view Images” | 16 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.26194) |

## Candidate claims mapped

- **C1 → `clm-023`, updated.** By about 14:05 CET on 17 December the TeslaFi statistics page showed v15.1.2 (2026.44.25.7) at 1,143 vehicles (20.7% of its connected fleet), up from 98 (1.8%) at 08:35 CET on 16 December, with v15.0.3 at 440 (8.0%) and v15.1.1 at 11 (0.2%). A software-index snapshot around 14:00 still showed a cached 8.0% and 124 rollouts today. Notes remain unchanged from v15.1.1 and name no Reality View latency cut, purple-tint fix or point-to-drive change.
- **C2 → `clm-058`, provisional.** SeamPrune: an 18,561-parameter interface MLP keeps 50%/30% of visual tokens at 0.06/0.05 PDMS cost across 11,576 NAVSIM scenarios (1.27×/1.45× speedup), transfers across model scale and family, and raises closed-loop CARLA route completion 39 points in a single-frame variant.
- **C3 → `clm-059`, provisional.** LaDrive learns a compact future-prediction latent on frozen vision-foundation-model features with one front camera and reports strong NAVSIM results, zero-shot HUGSIM transfer and closed-loop driving on Odyssey and AlpaSim; code and weights linked, no numbers in the abstract.

Logged, no claim raised: Musk's “We will make this change” on FSD trials starting on the latest widely available version (V17-06); preprints ReCast, Causal PDD, NanoRelive, LidarCity and InfraGen.

## Caveats

- TeslaFi pages disagreed by cache at access; these are connected-sample counters, not total fleet adoption.
- No Tesla statement read calls v15.1.2 the wide release.
- No code was cloned or run; no benchmark reproduced.

Sources: [[Vela notebook — baseline 26 November 2026]]. Related: [[Reality View]], [[Tesla]], [[Driving world models]].
