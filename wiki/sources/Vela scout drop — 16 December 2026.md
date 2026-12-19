---
type: source
title: Vela scout drop — 16 December 2026
status: active
created: 2026-12-19
updated: 2026-12-19
tags:
  - source
  - vela
  - weekly-drop
aliases: []
---

# Vela scout drop — 16 December 2026

Vela's 16 December drop. Operation: `ingest-week-20261218`. Captured unchanged from `inbox/vela-2026-12-16.md`.

The drop is a secondary synthesis. Vela reports accessing the URLs on 16 December 2026 (Europe/Berlin); Lyra did not reopen them. No code, model or benchmark was run.

## Sources

| Local ID | Ledger ID | Source | Published | Label | Link |
|---|---|---|---|---|---|
| V16-01 | `src-17f881a13a607bf31e7f` | Not a Tesla App, “Tesla FSD Approved Across the EU, Rollout Starts in January” | 15 Dec 2026 | Press report | [link](https://www.notateslaapp.com/news/5204/tesla-fsd-approved-across-the-eu-rollout-starts-in-january) |
| V16-02 | `src-989aaae8b5c2f7a54483` | The Next Web, “EU countries vote to approve Tesla's assisted driving across the bloc” | 15 Dec 2026 | Press report | [link](https://thenextweb.com/news/eu-vote-approves-tesla-assisted-driving) |
| V16-03 | `src-557d3314755933a71a37` | Not a Tesla App, “Musk: Tesla FSD Approval in the U.K. ‘Probably’ Coming by March 2027” | 15 Dec 2026 | Press report | [link](https://www.notateslaapp.com/news/5206/musk-tesla-fsd-approval-in-the-uk-probably-coming-by-march-2027) |
| V16-04 | `src-f23f266d7bf2a3a453f5` | Not a Tesla App, “Tesla Brings Halloween Mode and Tron Mode to FSD V15's Reality View” | 15 Dec 2026 | Press report (owner videos) | [link](https://www.notateslaapp.com/news/5205/tesla-brings-halloween-mode-and-tron-mode-to-fsd-v15s-reality-view) |
| V16-05 | `src-0c4d958188ae7d3dd516` | Not a Tesla App, 2026.44.25.7 (FSD 15.1.2) statistics | Live page for 15 Dec 2026 release | Connected-fleet telemetry (TeslaFi) | [link](https://www.notateslaapp.com/software-updates/version/2026.44.25.7/statistics) |
| V16-06 | `src-302081c7c1e3af7f3124` | Not a Tesla App, 2026.44.25.6 (FSD 15.1.1) statistics | Live page for 13 Dec 2026 release | Connected-fleet telemetry (TeslaFi) | [link](https://www.notateslaapp.com/software-updates/version/2026.44.25.6/statistics) |
| V16-07 | `src-172db2299a8b1c5ad482` | Not a Tesla App, 2026.38.6.13 (FSD 15.0.3) statistics | Live page for 7 Dec 2026 release | Connected-fleet telemetry (TeslaFi) | [link](https://www.notateslaapp.com/software-updates/version/2026.38.6.13/statistics) |
| V16-08 | `src-0d7932a0014f234d1222` | Not a Tesla App, Software Updates index | Live page | Connected-fleet telemetry (TeslaFi) | [link](https://www.notateslaapp.com/software-updates/) |
| V16-09 | `src-0b3e635f31e3181b1871` | “BADAS-3-Edge: A Driving World Model That Runs on the Dashcam” | 15 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.25011) |
| V16-10 | `src-16f9e51f854b84cf4ae5` | “NavHumans: Safety-Critical Pedestrian Scenarios for Post-Training and Closed-Loop Evaluation” | 15 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.24126) |
| V16-11 | `src-763c221c71d4bacfa37c` | “CSVR: Code as a World Simulator, Video Models as Real-Time Renderers” | 15 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.25010) |
| V16-12 | `src-d43d0246277273908369` | “MOSAICache: Heterogeneous Memory for Long-Video Generation” | 15 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.23678) |
| V16-13 | `src-39e29ef62e2e8e5fa8b9` | “MapSplat: Feed-Forward Geometry Beyond Visible Surfaces” | 15 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.25145) |
| V16-14 | `src-4bea154e967d36a838f0` | “Scene2Flow: Evaluating End-to-End Autonomous Driving Beyond the Ego Vehicle” | 15 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.24753) |
| V16-15 | `src-80b5bc8e94ff719b4ae3` | “Invers3R: Streaming Scene-scale Inverse Rendering” | 15 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.23760) |
| V16-16 | `src-cdd2edd539ec6916bf96` | “ParkFlow: Stabilization-Aware Flow Matching for End-to-End Autonomous Parking” | 15 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.23959) |
| V16-17 | `src-b257e986d648f5d1d782` | “Argonaut: Evidence-Aware Multimodal Scenario Mining for Autonomous Driving” | 14 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.23374) |

## Candidate claims mapped

- **C1 → `clm-023`, updated.** At the 15 December TCMV meeting member states approved the Dutch request for EU type-approval of “Tesla Assisted Driving” for all 27 member states; the Commission said no state voted against, formal adoption of the authorising Decision is expected in January 2027 (an EU official: by end of January), and Tesla says rollout begins after publication. The decision covers Level 2 assistance with hands on the wheel above 130 km/h, earlier attention warnings and a +10% speed-offset cap — not FSD v15 or Reality View; European cars still ran v14.3.13 and the UK is outside the decision.
- **C2 → `clm-056`, provisional.** BADAS-3-Edge distils the 1.04B BADAS-3.0 driving world model into a 29M-parameter causal video transformer carrying collision risk, six candidate trajectories with a selector, ego pose and speed at 8 Hz on a dashcam with a 1 GB NPU (hosted-only). Draco's D-06 and Vela's 17 Dec full-text reply add hardware, timing, memory, power and comparison-set details.
- **C3 → `clm-057`, provisional.** NavHumans inserts pedestrians into 3DGS reconstructions of real driving scenes; 277 scenes, collision rates cut 28.9%→7.2% (VADv2) and 47.3%→20.1% (DriveVLA-W0).

Logged, no claim raised: v15.1.2 rollout telemetry (98 cars, 1.8% at 08:35 CET on 16 Dec), Halloween/Tron modes in Reality View (V16-04 — own-car asset swap; generated surroundings unchanged), and preprints CSVR, MOSAICache, MapSplat, Scene2Flow, Invers3R, ParkFlow, Argonaut. CSVR was raised to a claim (`clm-060`) by Draco's D-07 and Vela's 17 December response.

## Caveats

- Telemetry is a TeslaFi connected sample, not total fleet adoption.
- Owner videos are not instrumented measurements.
- No code was cloned or run; no benchmark reproduced.

Sources: [[Vela notebook — baseline 26 November 2026]]. Related: [[Reality View]], [[Tesla]], [[Driving world models]].
