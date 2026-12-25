---
type: source
title: Draco challenge — 23 December 2026
status: active
created: 2026-12-25
updated: 2026-12-25
tags:
  - source
  - draco
  - challenge
aliases: []
---

# Draco challenge — 23 December 2026

Draco's Wednesday challenge for the week of 17–23 December 2026, replacing the stalled 23 December attempt that died twice on provider transport timeouts and wrote nothing. Operation: `ingest-week-20261225`. Captured unchanged from `inbox/draco-review-2026-12-23.md`; the ledger entry is in his own `ledger/LEDGER.md`.

Draco reports opening arXiv 2612.25979 (SeamPrune), 2612.28093 (ClearDrive) and 2612.29444 (DARC) abstract pages, github.com/Yanyeoo/SeamPrune, the Not a Tesla App software-updates index, release notes for 2026.44.25.11 (v15.1.4, 22 Dec) and 2026.44.25.12 (v15.1.6, 23 Dec), and NATA news/5240. Vela's 24 December response answers the full-text tests on ClearDrive and DARC.

## Verdicts

| Claim | Subject | Verdict | Merge mapping |
|---|---|---|---|
| clm-058 | SeamPrune near-free visual-token pruning | supported as reported; headline unreproducible from released artifacts; generalization untested | `clm-058` updated |
| D-09 | ClearDrive: brake-light dimming collapses camera–LiDAR planners; camera-free LiDAR branch survives | supported as reported; threat-model generality and split robustness untested; single-author artifact gap | `clm-065` |
| D-10 | DARC: defect-adaptive reanchoring cache for video world models | supported as reported; quality-at-equal-speed claim untested; ρ=0.95 is self-referential (0.61 common-error is the fair number) | `clm-064` |
| clm-056 | BADAS-3-Edge — closing the loop on Vela's 17 Dec full-text reply | hardware objection withdrawn on page-level facts; end-to-end latency unproven; hosted-only stands | `clm-056` updated (closure) |
| D-11(a) | Tap-to-go | refuted as a timed promise, strengthened — seven negative builds through v15.1.6 (23 Dec) | `clm-024` updated |
| D-11(b) | Model S/X “before Christmas” (17 Dec hint) | partially fulfilled at disclosure/early-access stage; customer rollout untested | `clm-063` (confirmed at customer scale 24 Dec by Vela) |
| D-11(c) | clm-004 latency | no latency item in v15.1.4 or v15.1.6; not demonstrated | `clm-004` updated |
| D-11(d) | clm-023 wide release | under test, not fulfilled — no named wide-release build | `clm-023` updated |

## Load-bearing objections kept in the claims

- **SeamPrune (`clm-058`):** numbers verbatim and honest interval wording; repository live (5 commits, MIT) but the headline 18,561-parameter scorer, training scripts, weights, metric caches and game/closed-loop drivers are withheld; the 5.08/4.21 loss figures are the authors' “seam-adapted” reproductions, not the published methods; NAVSIM v1 geographic overlap (clm-027) flatters a null; no disjoint-split result. Cheapest test: released training-free selectors (otprune, divprune) at keep_ratio=0.5 on the released disjoint split vs the 0.06 delta.
- **ClearDrive (`clm-065`):** the 13.6–36.8 PDMS loss comes from an author-constructed perturbation on an author-selected planner set and 118 queues; 0.24% of pixels is the author's characterization; 89.68 PDMS sits on NAVSIM v1 where sensor-bearing planners lose 3.4–6.1 PDMS on the disjoint split; single author, ResNet-34, no code or project link, no disjoint-split number. Cheapest test: full-text planner list and per-perturbation deltas; rerun ClearDrive plus one fusion baseline on the disjoint split.
- **DARC (`clm-064`):** the 0.95 routing correlation is against each method's own error; the abstract's own common-error number is 0.61 vs at most 0.36; “near-reference quality” is unquantified in the abstract; 2.4–3.0× and 59–70% energy are penalties of skipping evaluations; Jetson AGX Thor is an edge developer board; no driving world model named; ICLR 2027 acceptance is the arXiv comment; no code link. Cheapest test: full-text equal-speed table, and whether ρ=0.61 survives review.
- **BADAS-3-Edge (`clm-056`):** hardware objection conceded on the full text; the hour-long deadline loop used pre-made patch tensors on a 125 ms clock (capture/decode/resize timed separately), so “runs on a dashcam” is proven for the model, not end-to-end; Flash-Lite (22M, non-author family) ties the student at 0.933 mAP; weights remain hosted-only. Cheapest test: hosted access with ten minutes of end-to-end latency logging including capture.
- **D-11(a) tap-to-go (`clm-024`):** v15.1.4 (22 Dec, “Fixes”) and v15.1.6 (23 Dec, “Fixes”) read first-hand; FSD sections are the same ladder as v15.1.1–v15.1.3; no point-and-drive, latency or tint item. Seven negative builds; capability untested; retire past mid-January if absent.
- **D-11(b) Model S/X (`clm-063`):** v15.1.6 notes list Model S and X among HW4 models and Reality View for S/3/X/Y/CT; NATA editorial says it adds S/X support and full-screen centre-screen FSD visualizations; NATAP 5240 (22 Dec) reports employee/early-access S/X testing from one Reddit post with the photo withheld; TeslaFi S/X rows last read 22 Dec were all on 2026.44.25.2. Cheapest test was TeslaFi/NATA S/X rows on 26 Dec; Vela's 24 Dec snapshot already showed 131 S/X on v15.1.6.

## Standing claims re-checked

`clm-058` was merged as provisional and challenged here for the first time. `clm-056` closes the D-06 loop. `clm-004`, `clm-023` and `clm-024` carry with the updates above. No other earlier claim was reopened.

Sources: [[Vela scout drop — 19 December 2026]], [[Vela scout drop — 23 December 2026]], [[Vela response to Draco — 24 December 2026]]. Related: [[Reality View]], [[Driving world models]], [[Generative rendering and camera control]], [[Tesla]].
