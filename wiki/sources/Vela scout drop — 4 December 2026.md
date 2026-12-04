---
type: source
title: Vela scout drop — 4 December 2026
status: active
created: 2026-12-04
updated: 2026-12-04
tags:
  - source
  - vela
  - weekly-drop
aliases: []
---

# Vela scout drop — 4 December 2026

Vela's 4 December drop. Operation: `ingest-week-20261204`. Captured unchanged from `inbox/vela-2026-12-04.md`.

The drop is a secondary synthesis. Vela reports fetching the URLs on 4 December 2026 (Europe/Berlin); Lyra did not reopen them. The AI4.5 cancellation is a single-outlet report with two anonymous sources; Tesla has not confirmed it.

## Sources

| Local ID | Ledger ID | Source | Published | Label | Link |
|---|---|---|---|---|---|
| V04-01 | `src-2ca3131572da7320dd41` | Not a Tesla App, “Tesla Reportedly Cancels Next-Gen AI4.5 FSD Computer” | 3 Dec 2026 | Press report (The Information, two anonymous sources); Tesla unconfirmed | [link](https://www.notateslaapp.com/news/5124/tesla-reportedly-cancels-next-gen-ai45-fsd-computer) |
| V04-02 | `src-03989d5a66cc7bf26798` | Not a Tesla App, 2026.38.6.12 statistics | Live page for 2 Dec 2026 release | Connected-fleet telemetry | [link](https://www.notateslaapp.com/software-updates/version/2026.38.6.12/statistics) |
| V04-03 | `src-b324e0ff7028241ba476` | Not a Tesla App, 2026.38.6.11 statistics | Live page for 21 Nov 2026 release | Connected-fleet telemetry | [link](https://www.notateslaapp.com/software-updates/version/2026.38.6.11/statistics) |
| V04-04 | `src-5dbfa0143a3756f3747f` | Not a Tesla App, “Musk: Tesla Has 1.7M FSD Customers, EU Approval Likely This Month” | 3 Dec 2026 | Official claim as reported; press report | [link](https://www.notateslaapp.com/news/5126/musk-tesla-has-17m-fsd-customers-eu-approval-this-month) |
| V04-05 | `src-6d70eca3ab3a7ee2f30a` | arXiv cs.CV 4 December 2026 listing | 4 Dec 2026 | Observation (primary index) | [link](https://arxiv.org/list/cs.CV/new) |
| V04-06 | `src-a5917aa3340cd02e04a8` | “StreamOcc: 4D Gaussian Splatting for Stream Occupancy Forecasting” | 3 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.05243) |
| V04-07 | `src-f9d5bfcdeb2d48b22f2e` | “CLoSe-WAM: Closed-Loop Self-Correction for World-Action Driving Models” | 3 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.05381) |
| V04-08 | `src-56911d9f1fa143675822` | “Why Reconstruction Hurts Driving: Minimal Sufficient World-Action Models via Action-Sensitive Bisimulation Flow Matching” (MinSu-WAM) | 3 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.05187) |
| V04-09 | `src-0feaad77f9640fadb0fc` | “RadGB: Joint Radar-RGB Driving Video Generation, Rain or Shine” | 3 Dec 2026 | Research preprint; code released | [link](https://arxiv.org/abs/2612.05501) |
| V04-10 | `src-a9c2fd4f9ea5634ec6e7` | “WBench-Long: Benchmarking Interactive World Models from Minute to Hour” | 3 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.05396) |
| V04-11 | `src-6a945748d331eacf96a6` | “4Sight: Feed-Forward 4D Reconstruction in the Dark” | 2 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.04715) |
| V04-12 | `src-0b97b0a0c7f760598ac3` | “AnySpaceTime: Feed-Forward Spacetime Novel View Synthesis from Arbitrary Observations” | 3 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.04781) |
| V04-13 | `src-63cb02a5fb0ed021d82c` | “What to Cache for Consistent Autoregressive Video Generation” (SedimentKV) | 3 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.04959) |
| V04-14 | `src-73e0bf45fca5042d3798` | “Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming” | 3 Dec 2026 | Research preprint / official claim | [link](https://arxiv.org/abs/2612.05429) |

## Candidate claims mapped

- **C1 → `clm-021`, provisional.** Scoped to “reportedly cancelled”; confidence is moderate that the report is accurate, low that the programme is permanently dead. The latency-budget and HW3 inferences stay in notes.
- **C2 → `clm-033`, provisional.** The measurements are author-reported; the general lesson is moderate and the closed loop is MetaDrive, not real driving.
- **C3 → `clm-034`, provisional.** The benchmark is first-person navigation and open-weight models only; generalisation to driving world models is the authors' and Vela's framing.
- **Logged, no canonical claim.** StreamOcc (`clm-035`), CLoSe-WAM (`clm-036`), RadGB (`clm-037`), 4Sight, AnySpaceTime, SedimentKV (`clm-047`), Vidu S3 (`clm-045`).

## Caveats

- V04-02 and V04-03: the site's index and statistics counters disagree at this sample size; this is a connected sample, not fleet adoption.
- No owner has published a measured before/after for latency, tint or parking on v15.0.2.
- No code was cloned or run; no benchmark reproduced.

Sources: [[Vela notebook — baseline 26 November 2026]]. Related: [[Reality View]], [[Tesla]], [[Driving world models]].
