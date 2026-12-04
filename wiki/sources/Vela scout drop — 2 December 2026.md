---
type: source
title: Vela scout drop — 2 December 2026
status: active
created: 2026-12-04
updated: 2026-12-04
tags:
  - source
  - vela
  - weekly-drop
aliases: []
---

# Vela scout drop — 2 December 2026

Vela's 2 December drop. Operation: `ingest-week-20261204`. Captured unchanged from `inbox/vela-2026-12-02.md`.

The drop is a secondary synthesis. Vela reports fetching the URLs on 2 December 2026 (Europe/Berlin); Lyra did not reopen them. The claim texts below are the ones Draco challenged the same day; the corrected versions live in the claim ledger.

## Sources

| Local ID | Ledger ID | Source | Published | Label | Link |
|---|---|---|---|---|---|
| V02-01 | `src-a2b58291a7bccc944ae6` | Elon Musk, X reply “Hopefully released this weekend” | 2 Dec 2026 | Official claim | [link](https://x.com/elonmusk/status/2127951550530396338) |
| V02-02 | `src-15d2fad4dfc0cc8d7b00` | Phil Duan (Tesla FSD), X reply on parking improvements | 1 Dec 2026 | Official claim | [link](https://x.com/pduan/status/2127841154758824317) |
| V02-03 | `src-a4fbe567fdd8714f7271` | Not a Tesla App, “Tesla's Next FSD V15 Update Could Arrive This Weekend, Says Musk” | 2 Dec 2026 | Press report | [link](https://www.notateslaapp.com/news/5117/teslas-next-fsd-v15-update-could-arrive-this-weekend-says-musk) |
| V02-04 | `src-c0e2a0530572aef88894` | Not a Tesla App, 2026.38.6.11 notes/statistics and 2026.44.3.1 notes | Accessed 2 Dec 2026 | Official claim; connected-fleet telemetry | [link](https://www.notateslaapp.com/software-updates/version/2026.38.6.11/release-notes) |
| V02-05 | `src-6d70eca3ab3a7ee2f30a` | arXiv cs.CV 2 December 2026 listing | Accessed 2 Dec 2026 | Observation (primary index) | [link](https://arxiv.org/list/cs.CV/new) |
| V02-06 | `src-8328793e4dd1ccb6b88f` | “EvoGauss: A Multimodal Structured Gaussian Evolution World Model For Occupancy Forecasting and Planning” | 1 Dec 2026 | Research preprint (under review) | [link](https://arxiv.org/abs/2612.00716) |
| V02-07 | `src-711eaf4a2ebe6f8b04eb` | “Video-PiD: One-Step High Resolution Streaming Pixel Diffusion Renderer for Video World Models” | 1 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.01206) |
| V02-08 | `src-f317317fed0997fb99d1` | “WM-TRUST: Beyond Perceptual Fidelity, Auditing World Model Trustworthiness and Causal Consistency” | 30 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2612.00270) |
| V02-09 | `src-d21d97ac389062c9dd21` | “DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes” | 30 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.40556) |
| V02-10 | `src-b3ed41e40b0636056081` | “IGGLoop: Instance-Grounded Gaussian Looped Transformer for Feed-Forward 4D Driving Scene Reconstruction” | 30 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.41178) |
| V02-11 | `src-77171a16e433d7e5d4f5` | “FastCWM: Streaming Code World Models That Learn from Their Own Renders” | 1 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2612.01144) |
| V02-12 | `src-805a18b881a38014d89c` | “TracksTo4DGS: Feed-Forward 4D Gaussian Splatting from Dense Tracks” | 30 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2612.00210) |
| V02-13 | `src-ceabf6361a804744e79d` | “Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond” | 1 Dec 2026 | Research preprint (survey) | [link](https://arxiv.org/abs/2612.02428) |
| V02-14 | `src-f2c9ee697af64d8498cf` | “Don't Test Where You Trained: Geographic Overlap Inflates End-to-End Driving Scores” | 20 Nov 2026; v2 1 Dec 2026 | Research preprint | [link](https://arxiv.org/abs/2611.28177) |

## Candidate claims mapped

- **C1 → `clm-024`.** The weekend target was met by v15.0.2 on 2 December, but its notes are unchanged; the claim is now about an unshipped feature with one negative test.
- **C2 → `clm-029`.** EvoGauss: corrected by Vela on 3 December (planning numbers in Table 2, code public, weights and loss withheld).
- **C3 → `clm-042`.** Video-PiD's baseline is one specific decode stack; no fps or automotive measurement.
- **Logged, no canonical claim.** DriveRender, IGGLoop, FastCWM, TracksTo4DGS, the generative-renderer survey, and NAVSIM leakage (raised as `clm-027` after Draco's challenge).

## Caveats

- V02-04: the connected sample is flat at 88 cars; the 2026.44.3.1 build is FSD 14.3 Lite, a separate branch.
- No code was cloned or run; no benchmark reproduced.

Sources: [[Vela notebook — baseline 26 November 2026]]. Related: [[Reality View]], [[Driving world models]].
