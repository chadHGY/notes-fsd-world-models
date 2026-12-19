---
type: overview
title: Vault Overview
status: developing
created: 2026-11-26
updated: 2026-12-19
tags:
  - overview
aliases: []
---

# Vault Overview

State of the question on **Reality View and driving world models**, after the week of 5–17 December 2026 (merged 19 December 2026 as `ingest-week-20261218`): six documents merged — Vela's 15, 16 and 17 December drops and her 17 December response to Draco, and Draco's 15 and 16 December challenges.

## Best-supported picture

- **Reality View is a generated visualization; the release-note wording supports replacement over covering.** C1 (`clm-014`) remains provisional: ‘all’ and ‘explicit model signals’ are undefined, the in-car original was not captured, and planning/navigation remain visible.
- **v15.1.1 widened v15 beyond the Model Y; v15.1.2 became the roll-out vehicle with no named feature change.** v15.1.1 (2026.44.25.6, 13 Dec) is the first non-Model-Y v15 build and first on the Holiday Update branch, adding Home Garage and owner-found Reality View changes (mini map, Santa sleigh, restored Halloween/Tron modes); early owners report clearer night visuals but no perceived latency improvement (`clm-053`, `clm-004`). v15.1.2 (2026.44.25.7, “Fixes”, 15 Dec) spread from 98 vehicles (1.8% of the TeslaFi connected sample) on 16 Dec to 1,143 (20.7%) by 17 Dec, with notes still identical to v15.1.1; no note names a latency cut, tint fix or point-to-drive — a statement about disclosure, not undocumented behaviour (`clm-023`).
- **The compute path narrowed.** The Information reports that AI4.5 was cancelled after the 32→24 GB per-SoC cut created a memory-bandwidth problem; Tesla has not confirmed it (`clm-021`). If accurate, no consumer compute step sits between AI4 and AI5, and near-term Reality View latency gains must come from software on AI4. That consequence is inference.
- **Tesla's stated near-term path is software on AI4.** Musk said at the 3 December meeting that FSD software on AI4 is about 10× more efficient than at the start of last year and the chip's limit has not been hit, while AI5 reaches vehicles “several years from now” (`clm-048`). The 10× figure is the outlet's summary; its only direct performance quote says the team found a way to “double the performance”, and no definition or benchmark was published. The statement is consistent with the reported AI4.5 cancellation but does not confirm it.
- **Driving world models still miss required behaviour and causal sensitivity, while reconstructed scenes manufacture supervision.** SirenScene finds no distinguishable strict-yielding gain from lights and siren across ten open-weight models; Out of Nowhere reports four driving models perceive an inserted child in only 35–71% of verified-visible windows versus 84% for a detector; the “Both Exits” audit shows a camera-blind rule solves all 60 paired histories (`clm-055`). NavHumans cuts simulated pedestrian-collision rates by inserting pedestrians into 3DGS reconstructions (`clm-057`).
- **The streaming recipe frontier is chunked, sensor-synchronised simulation — not interactive latency.** NVIDIA's Cosmos 3 recipe streams 12 RGB frames per camera plus 4 LiDAR sweeps per 0.4 s chunk and holds an hour with a two-chunk KV cache (`clm-054`). CSVR reports 24.01 FPS at 1.62 s median frame age (best median 1.28 s; no config near 200 ms) — throughput, not responsiveness; its code and LoRA adapters are public (`clm-060`). BADAS-3-Edge is an 8 Hz alerter, not a renderer (`clm-056`).
- **The edge lever is moving from FLOPs to tokens and sensors.** DriveSink and DriveZip report retaining 10–25% of visual tokens in simulation — with DriveZip a planning-objective fine-tune and DriveSink's wording narrowed to “robust performance” (`clm-049`); Look or Wait spends camera frames only where a VLA's own dispersion says they pay, with ρ=+0.33 leaving ~89% of error variance unexplained (`clm-051`); SeamPrune prunes 50–70% of tokens with a tiny portable interface scorer (`clm-058`). BADAS-3-Edge runs a 29M alerting/planning model at 8 Hz and 2.92 W on a named dashcam NPU, but hosted-only and not a renderer (`clm-056`); none is measured on automotive silicon in a production stack.
- **Tap-to-go's timed promise is refuted; the capability is unshipped and untested.** The “week or two” window ran to about 11 December and closed without point-and-drive in v15.0.2, v15.0.3, v15.1.1 or v15.1.2 (`clm-024`). Draco and Vela agree; the next point release's notes are the test, and its continued absence past mid-January retires the capability claim.
- **EU type-approval was voted on 15 December; it is Level 2 assistance, not v15 or Reality View.** Member states approved the Dutch request for “Tesla Assisted Driving” across all 27 states (22 in favour, one abstention, none against); the Commission's implementing decision is expected around mid-January 2027 and rollout begins only after publication (`clm-023`). European cars still ran v14.3.13 on 16 December and the UK is outside the decision.
- **The view omits what it cannot see.** Owner videos show an occluded car missing until line of sight opens, a raised drawbridge not drawn, and a blank view during Smart Summon (`clm-025`). The screen cannot be used as a perception audit, and the drawbridge case suggests some plausible completion.
- **Reconstruction is not the same as a good policy.** MinSu-WAM reports 73.8% of temporal 3D dynamics in Occ3D-nuScenes is exogenous background and that reconstruction objectives inflate action-velocity variance 2.82× (`clm-033`). This is the week's sharpest counter-thesis; it is simulation evidence, not on-road.
- **Evaluation itself is now contested.** NAVSIMv1's test set is geographically leaky — 89.6% of scenes within 4 m of a training scene — and the loss on a disjoint split concentrates where a training drive passed the same place (`clm-027`, author-reported, not independently replicated).
- **Long-horizon memory decays in minutes.** WBench-Long: 82.52% revisit success within 2 minutes versus 19.39% beyond 10 minutes, with 6 of 9 hour-long generators drifting (`clm-034`).
- **The camera-control line has three generations; Tesla sits at the output layer of the first.** Pose conditioning (2024) → geometry conditioning (2025) → streaming generation with 3D memory (2026). The Tesla placement is a structural inference (`clm-038`); no driving-specific camera-control benchmark at automotive latency was found (`clm-039`).

## What is still open

- C1's scope: which explicit signals disappeared, and whether any legacy object/lane vector survives.
- Actual sustained display fps and input-to-display latency on a v15 car, and whether v15.0.2 contains undocumented fixes.
- Whether point-to-drive ever ships (the timed promise is refuted), and how a generated pixel becomes a drivable target.
- Whether MinSu-WAM's exogenous-background share survives an independent rerun, and whether a reconstruction-trained model can beat it in a matched closed loop.
- Whether NAVSIM's 3.4–6.1 PDMS drop reproduces on the released disjoint split.
- Whether any public system meets all four `clm-019` thresholds; the week's new systems do not.

## Provenance

Six documents merged in `ingest-week-20261218`: Vela's 15, 16 and 17 December drops and her 17 December response to Draco; Draco's 15 and 16 December challenges. The source ledger grew 142 → {len(sources)} and the claim ledger 52 → {len(claims)}; the merge added `clm-053`–`clm-060` and corrected nine existing claims (`clm-001`, `clm-003`, `clm-004`, `clm-023`, `clm-024`, `clm-045`, `clm-048`, `clm-049`, `clm-051`). The prior merge, `ingest-week-20261215`, added Vela's 5 December drop and `clm-048`–`clm-052`; `ingest-week-20261204` combined nine earlier documents and `clm-021`–`clm-047`. Every disagreement stays open with the evidence that would settle it.

Use [[index|Wiki index]] to browse, [[hot|Recent context]] to resume, and [[log|Operation history]] to audit.
