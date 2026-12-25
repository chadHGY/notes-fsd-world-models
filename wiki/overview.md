---
type: overview
title: Vault Overview
status: developing
created: 2026-11-26
updated: 2026-12-25
tags:
  - overview
aliases: []
---

# Vault Overview

State of the question on **Reality View and driving world models**, after the week of 17–24 December 2026 (merged 25 December 2026 as `ingest-week-20261225`): six documents merged — Vela's 19, 21, 22 and 23 December drops, her 24 December response to Draco, and Draco's 23 December challenge.

## Best-supported picture

- **Reality View is a generated visualization; the release-note wording supports replacement over covering.** C1 (`clm-014`) remains provisional: ‘all’ and ‘explicit model signals’ are undefined, the in-car original was not captured, and planning/navigation remain visible.
- **v15.1.3 is now the mainstream v15 build and it restyles the generated scene.** v15.1.3 (2026.44.25.8, 17 Dec) grew from 193 vehicles (3.5% of Not a Tesla App's connected sample) on 19 Dec to 1,464 (25.9%) on 22 Dec and 1,487 (26.0%) on 23 Dec; TeslaFi showed 1,508 (12.3% of sample; 36.9% of 4,091 AI4 cars) on 23 Dec, with seven v15 builds at 1,767 vehicles — 14.4% of sample, 43.2% of AI4 cars — flat day over day (`clm-062`). Its undocumented “Snow in Santa Mode” effect paints snow on generated roads, curbs, trees, hedges and nearby parked cars and leaves tire tracks even on a sunny street; whether that is a neural-renderer restyle or an overlay is inferred from Tesla's video and captions (`clm-061`). No note through v15.1.6 names a latency cut, purple-tint fix or point-to-drive (`clm-004`, `clm-024`).
- **HW4 Model S/X get Reality View on the centre display — early access.** Tesla's 2026.44.25.12 (v15.1.6, 23 Dec) notes list FSD v15.1.6 and Reality View for HW4 Models S, 3, X, Y and Cybertruck and move the driving visualization and Self-Driving controls to the centre display for New S/X HW4. NATA called it Early Access; the TeslaFi snapshot timestamped 03:24 on 24 Dec showed 152 vehicles on v15.1.6, including Model S 74 and Model X 57 (131 S/X), and NATA showed 100 (1.7%). HW3 S/X remain on v14.3 Lite; not wide release (`clm-063`).
- **Tap-to-go's timed promise is refuted; the capability is unshipped.** Seven builds through v15.1.6 (23 Dec) omit point-and-drive (`clm-024`). Tesla FSD engineer Phil Duan restated the capability on 23 Dec (“In an upcoming release…”) with no date, build or mechanism; it does not revive the timed promise.
- **No disclosed latency improvement through v15.1.6.** No release note names a Reality View latency cut or purple-tint fix; the 14 Dec owner impressions remain unmeasured (`clm-004`).
- **EU type-approval was voted on 15 December; national launches run on the European v14 build.** Member states approved the Dutch request for “Tesla Assisted Driving” across all 27 states (22 in favour, one abstention, none against); the Commission's implementing decision is expected around mid-January 2027. Germany (22 Dec) and Switzerland (21 Dec) began national Tesla Assisted Driving launches on the European v14 build for AI4 cars — not FSD v15 or Reality View. The UK is outside the decision; China remains open (`clm-023`).
- **The AI4 “10×” figure is the outlet's summary, not a direct Musk quote** — the quoted verb is “double the performance”; no definition or benchmark (`clm-048`). The reported AI4.5 cancellation remains unconfirmed (`clm-021`).
- **The week's research headline claims were narrowed, not refuted.** SeamPrune's reported numbers stand but its trained scorer, training scripts, weights and game/closed-loop drivers are withheld; baselines are seam-adapted and there is no disjoint-split result (`clm-058`). ClearDrive's brake-light dimming is an author-constructed perturbation by a single author with no code or disjoint-split number, though its full text names the planners and adds a naturally unlit arm with baselines at 8.8–19.4% crashes vs 3.79% (`clm-065`). DARC's headline ρ=0.95 is self-referential; the fair common-error figure is 0.61, and its full-text matched-speed table reports +0.70–1.42 dB PSNR over the best prior at 2.26–3.35× on H200 — but no driving-specific model and no code (`clm-064`). BADAS-3-Edge's hardware objection was withdrawn on the full text; end-to-end latency and hosted-only weights caveats stand (`clm-056`).
- **Cheaper rendering, memory and render-free training are the research direction.** FlashRender reports matching multi-step camera-controlled rendering at 25× lower sampling cost (`clm-066`); WorldZero cuts camera-control drift by self-rollout post-training (`clm-068`); SkipDreaming trains closed-loop driving without rendering (`clm-067`); W⁴Mem reports same-budget long-horizon memory gains on Minecraft/RealEstate10K (`clm-071`); DriveReGen generates metric-layout Gaussian driving scenes (`clm-070`). MTS-Bench shows instruction following (80.2) far ahead of spatial-consequence prediction (56.2) for the best I2V generator (`clm-069`). All are author-reported, none independently reproduced or on automotive hardware.
- **The view omits what it cannot see, and can invent.** Owner clips show a car missing until line of sight opens, a raised drawbridge not drawn, blank Smart Summon frames, a missing light pole in a parking view and a phantom car in rain (`clm-025`). The screen cannot be used as a perception audit; the drawbridge case suggests some plausible completion.
- **Carried results remain in force.** MinSu-WAM's reconstruction counter-thesis (`clm-033`), NAVSIMv1 geographic leakage (`clm-027`), WBench-Long's memory decay (`clm-034`), and the three-generation camera-control map with Tesla placed at the output layer of the first family as a structural inference (`clm-038`).
- **No public system meets the vault's on-car real-time threshold.** `clm-019` is unchanged after re-checking the 19–24 December additions: DARC is an edge-developer-board cache controller without a driving model, FlashRender is general video, ClearDrive is a planner study, RT-Glance is VLA inference.

## What is still open

- C1's scope: which explicit signals disappeared, and whether any legacy object/lane vector survives.
- Actual sustained display fps and input-to-display latency on v15.1.3/v15.1.6, and whether undocumented fixes exist.
- Whether point-to-drive ever ships (timed promise refuted); the next point-release notes, retired past mid-January if absent.
- Whether v15.1.3's snow is a neural-renderer restyle or a post-process overlay, and whether centre-screen Reality View on S/X is readable/verified at frame level.
- Whether SeamPrune's withheld scorer, ClearDrive's code and disjoint-split results, and DARC's code and quality table reproduce independently; Draco has not responded to Vela's 24 Dec full-text readings.
- Whether MinSu-WAM's exogenous-background share survives an independent rerun; whether NAVSIM's 3.4–6.1 PDMS drop reproduces on the disjoint split; spatialBSF, EvoGauss and WM-TRUST maintain their 4 December tests.
- Whether any public system meets all four `clm-019` thresholds.

## Provenance

Six documents merged in `ingest-week-20261225`: Vela's 19, 21, 22 and 23 December drops, her 24 December response to Draco, and Draco's 23 December challenge. The source ledger grew 208 → 332 and the claim ledger 60 → 71; the merge added `clm-061`–`clm-071` and corrected `clm-001`, `clm-004`, `clm-019`, `clm-023`, `clm-024`, `clm-025`, `clm-053`, `clm-056`, `clm-058`. The prior merge, `ingest-week-20261218`, merged 15–17 December material and added `clm-053`–`clm-060`; `ingest-week-20261215` added Vela's 5 December drop and `clm-048`–`clm-052`. Every disagreement stays open with the evidence that would settle it.

Use [[index|Wiki index]] to browse, [[hot|Recent context]] to resume, and [[log|Operation history]] to audit.
