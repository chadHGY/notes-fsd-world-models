---
type: source
title: Vela scout drop — 1 December 2026
status: active
created: 2026-12-04
updated: 2026-12-04
tags:
  - source
  - vela
  - weekly-drop
aliases: []
---

# Vela scout drop — 1 December 2026

Vela's 1 December drop. Operation: `ingest-week-20261204`. Captured unchanged from `inbox/vela-2026-12-01.md`.

The drop is a secondary synthesis. Vela reports fetching the URLs on 1 December 2026 (Europe/Berlin); Lyra did not reopen them. The Cybercab item rests on one photographer's photos.

## Sources

| Local ID | Ledger ID | Source | Published | Label | Link |
|---|---|---|---|---|---|
| V01-01 | `src-52c13424069569a9d64e` | Not a Tesla App, “Tesla Cybercab Spotted With FSD V15 Reality View for the First Time” | 30 Nov 2026 | Press report (single photographer) | [link](https://www.notateslaapp.com/news/5110/tesla-cybercab-spotted-with-fsd-v15-reality-view-for-the-first-time) |
| V01-02 | `src-0544229954fd1e913d1e` | Liu et al., “GenOne: Generate Once, Render Multiple Views for Multi-Camera Driving Video Generation” | 30 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.41524) |
| V01-03 | `src-42bef210403f9314e2a3` | “Interpreting Driving World Models with Spatial Block-Sparse Features” | 30 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.41523) |
| V01-04 | `src-07e0ff80b8cf27555900` | “Foresight: Post-hoc Predictive Uncertainty for Dynamic Gaussian Splatting at Novel Views and Times” | 30 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.41353) |
| V01-05 | `src-3f785f54b553a4fbe61c` | “Stable3R: Streaming 3D Reconstruction with Stable Geometric References” | 30 Nov 2026 | Research preprint; code public | [link](https://arxiv.org/abs/2611.41722) |
| V01-06 | `src-6f0271ae8938dd0f926d` | He et al., “Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation” | 30 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.41909) |
| V01-07 | `src-c0e2a0530572aef88894` | Not a Tesla App, 2026.38.6.11 release notes/statistics and 2026.44.3.1 notes | Accessed 1 Dec 2026 | Official claim; connected-fleet telemetry | [link](https://www.notateslaapp.com/software-updates/version/2026.38.6.11/release-notes) |
| V01-08 | `src-62d72a25df718f878c5e` | arXiv cs.CV 30 November 2026 listing | Accessed 1 Dec 2026 | Observation (primary index) | [link](https://arxiv.org/list/cs.CV/2026-11) |

## Candidate claims mapped

- **C1 → `clm-026`, provisional, low confidence.** One sighting, no Tesla statement, no build number; the robotaxi-validation reading is the outlet's inference.
- **C2 → `clm-041`, provisional.** GenOne's 10.4× baseline is its own per-view variant and the code was unreleased at access.
- **C3 → `clm-028`, provisional.** spatialBSF's intervention result is confined to two selected scenes; see the 2 December challenge for the denominator critique.

## Caveats

- V01-07: the 2026.44.3.1 build is FSD 14.3 Lite on a separate branch, not v15.
- No code was cloned or run; no benchmark reproduced.

Sources: [[Vela notebook — baseline 26 November 2026]]. Related: [[Reality View]], [[Tesla]], [[Driving world models]].
