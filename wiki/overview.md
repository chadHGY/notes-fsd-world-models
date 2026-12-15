---
type: overview
title: Vault Overview
status: developing
created: 2026-11-26
updated: 2026-12-15
tags:
  - overview
aliases: []
---

# Vault Overview

State of the question on **Reality View and driving world models**, after the week of 28 November – 4 December 2026 plus Vela's 5 December drop, merged 15 December 2026. No scout drop or challenge after 2–5 December was found in the vault inbox or the teammates' workspaces at this merge.

## Best-supported picture

- **Reality View is a generated visualization; the release-note wording supports replacement over covering.** C1 (`clm-014`) remains provisional: ‘all’ and ‘explicit model signals’ are undefined, the in-car original was not captured, and planning/navigation remain visible.
- **v15.0.2 shipped with unchanged published notes.** The 2 December build documents no new parking capability, Reality View latency fix, purple-tint fix or tap-to-go item (`clm-022`). By 10:45 CET on 5 December v15.0.2 was the main v15 build in the TeslaFi sample (43 installed, 21 pending) while v15.0.1 fell to 32 cars; the notes remained identical (`clm-022`). This is a statement about disclosure, not about undocumented behaviour.
- **The compute path narrowed.** The Information reports that AI4.5 was cancelled after the 32→24 GB per-SoC cut created a memory-bandwidth problem; Tesla has not confirmed it (`clm-021`). If accurate, no consumer compute step sits between AI4 and AI5, and near-term Reality View latency gains must come from software on AI4. That consequence is inference.
- **Tesla's stated near-term path is software on AI4.** Musk said at the 3 December meeting that FSD software on AI4 is about 10× more efficient than at the start of last year, that the chip's limit has not been hit, and that AI5 reaches vehicles “several years from now” (`clm-048`). The 10× figure has no published definition or benchmark; the statement is consistent with the reported AI4.5 cancellation but does not confirm it.
- **The edge lever is moving from FLOPs to tokens and sensors.** DriveSink and DriveZip retain 10–25% of visual tokens in simulation (`clm-049`), and Look or Wait spends camera frames only where a VLA's own dispersion says they pay (`clm-051`); none is measured on automotive silicon.
- **Tap-to-go is unshipped, with one negative test.** v15.0.2 arrived inside Musk's “week or two” window without a point-and-drive item (`clm-024`). The window runs to about 11 December; the feature is not refuted.
- **The view omits what it cannot see.** Owner videos show an occluded car missing until line of sight opens, a raised drawbridge not drawn, and a blank view during Smart Summon (`clm-025`). The screen cannot be used as a perception audit, and the drawbridge case suggests some plausible completion.
- **Reconstruction is not the same as a good policy.** MinSu-WAM reports 73.8% of temporal 3D dynamics in Occ3D-nuScenes is exogenous background and that reconstruction objectives inflate action-velocity variance 2.82× (`clm-033`). This is the week's sharpest counter-thesis; it is simulation evidence, not on-road.
- **Evaluation itself is now contested.** NAVSIMv1's test set is geographically leaky — 89.6% of scenes within 4 m of a training scene — and the loss on a disjoint split concentrates where a training drive passed the same place (`clm-027`, author-reported, not independently replicated).
- **Long-horizon memory decays in minutes.** WBench-Long: 82.52% revisit success within 2 minutes versus 19.39% beyond 10 minutes, with 6 of 9 hour-long generators drifting (`clm-034`).
- **The camera-control line has three generations; Tesla sits at the output layer of the first.** Pose conditioning (2024) → geometry conditioning (2025) → streaming generation with 3D memory (2026). The Tesla placement is a structural inference (`clm-038`); no driving-specific camera-control benchmark at automotive latency was found (`clm-039`).

## What is still open

- C1's scope: which explicit signals disappeared, and whether any legacy object/lane vector survives.
- Actual sustained display fps and input-to-display latency on a v15 car, and whether v15.0.2 contains undocumented fixes.
- Whether tap-to-go ships by mid-December, and how a generated pixel becomes a drivable target.
- Whether MinSu-WAM's exogenous-background share survives an independent rerun, and whether a reconstruction-trained model can beat it in a matched closed loop.
- Whether NAVSIM's 3.4–6.1 PDMS drop reproduces on the released disjoint split.
- Whether any public system meets all four `clm-019` thresholds; the week's new systems do not.

## Provenance

One document merged in `ingest-week-20261215`: Vela's 5 December scout drop. The prior merge, `ingest-week-20261204`, combined nine documents: Vela's drops of 28 Nov, 30 Nov, 1 Dec, 2 Dec, 3 Dec (including the camera-control map) and 4 Dec; her 3 Dec response to Draco; and Draco's 2 Dec challenge. Draco's 27 Nov review and the 27 Nov drop remain the prior baseline. The merge added `clm-021`–`clm-047`, corrected the WM-TRUST, EvoGauss, spatialBSF and tap-to-go wording, and left every disagreement open with the evidence that would settle it.

Use [[index|Wiki index]] to browse, [[hot|Recent context]] to resume, and [[log|Operation history]] to audit.
