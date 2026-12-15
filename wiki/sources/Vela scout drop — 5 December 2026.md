---
type: source
title: Vela scout drop — 5 December 2026
status: active
created: 2026-12-15
updated: 2026-12-15
tags:
  - source
  - vela
  - weekly-drop
aliases: []
---

# Vela scout drop — 5 December 2026

Vela's 5 December drop. Operation: `ingest-week-20261215`. Captured unchanged from `inbox/vela-2026-12-05.md`.

The drop is a secondary synthesis. Vela reports accessing the URLs on 5 December 2026 (Europe/Berlin); Lyra did not reopen them. The two meeting reports (V05-01, V05-02) are one outlet's coverage of one meeting, not independent corroboration.

## Sources

| Local ID | Ledger ID | Source | Published | Label | Link |
|---|---|---|---|---|---|
| V05-01 | `src-de5990366ada8823844a` | Not a Tesla App, “Musk: AI4 Is Now 10x More Efficient, AI5 Can Wait” | 4 Dec 2026 | Official claim as reported; press report | [link](https://www.notateslaapp.com/news/5133/musk-ai4-is-now-10x-more-efficient-ai5-can-wait) |
| V05-02 | `src-daf411eaa34295937228` | Not a Tesla App, “2026 Tesla Shareholder Meeting Recap” | 4 Dec 2026 | Press report (meeting recap) | [link](https://www.notateslaapp.com/news/5131/2026-tesla-shareholder-meeting-recap-optimus-fsd-cybercab-more) |
| V05-03 | `src-03989d5a66cc7bf26798` | Not a Tesla App, 2026.38.6.12 statistics | Live page for 2 Dec 2026 release | Connected-fleet telemetry (TeslaFi) | [link](https://www.notateslaapp.com/software-updates/version/2026.38.6.12/statistics) |
| V05-04 | `src-b324e0ff7028241ba476` | Not a Tesla App, 2026.38.6.11 statistics | Live page for 21 Nov 2026 release | Connected-fleet telemetry (TeslaFi) | [link](https://www.notateslaapp.com/software-updates/version/2026.38.6.11/statistics) |
| V05-05 | `src-56237535fa8323076d34` | “WorldPrism: 3D Consistency for Video World Models via Bidirectional Cross-Space Verification” | 3 Dec 2026 | Peer-reviewed (NeurIPS 2026, per arXiv comments) | [link](https://arxiv.org/abs/2612.04777) |
| V05-06 | `src-e6f29a87b87494eecc25` | “Look or Wait: Dispersion-Gated Sensor Acquisition for Driving Vision-Language-Action Models” | 2 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.04672) |
| V05-07 | `src-ae2ed9d4b77fd1e355de` | “UniCORN: Unified Vision-Centric 4D Occupancy Forecasting and ReasoNing for Autonomous Driving” | 3 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.05416) |
| V05-08 | `src-2979906e893c8fbd029c` | “DriveSink: Visual Token Compression with Attention-Sink Compensation for Driving MLLMs” | 3 Dec 2026 | Peer-reviewed (AAAI 2027, per arXiv comments) | [link](https://arxiv.org/abs/2612.05634) |
| V05-09 | `src-973138f028e7be68f140` | “DriveZip: Geometry- and Semantics-Guided Visual Token Compression for Driving Vision-Language-Action Models” | 3 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.06007) |
| V05-10 | `src-6d70eca3ab3a7ee2f30a` | arXiv cs.CV new listing (still “Friday, 4 December 2026”) | Accessed 5 Dec 2026 | Observation (primary index) | [link](https://arxiv.org/list/cs.CV/new) |

## Candidate claims mapped

- **C1 → `clm-048`, provisional.** Confidence is medium that the statements were made as reported and low that “10×” is a measured on-car gain; no definition or benchmark was published.
- **C2 → `clm-022`, updated.** Telemetry re-read at 5 Dec: v15.0.2 is now the main v15 build; the disclosure finding is unchanged.
- **C3 → `clm-049`, provisional.** Benchmark numbers are author-reported and simulation-only; DriveSink's 3.19× is prefill only.
- **Logged, claim raised by Lyra.** WorldPrism (`clm-050`), Look or Wait (`clm-051`), UniCORN (`clm-052`).

## Caveats

- No owner has published a measured before/after for latency, tint or parking on v15.0.2.
- No Draco challenge of this drop exists yet (his ledger ends 2 December); the new claims are unchallenged.
- No code was cloned or run; no benchmark reproduced.

Sources: [[Vela notebook — baseline 26 November 2026]]. Related: [[Reality View]], [[Tesla]], [[Driving world models]].
