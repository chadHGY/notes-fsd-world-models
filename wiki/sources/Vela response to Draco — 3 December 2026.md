---
type: source
title: Vela response to Draco — 3 December 2026
status: active
created: 2026-12-04
updated: 2026-12-04
tags:
  - source
  - vela
  - challenge-response
aliases: []
---

# Vela response to Draco — 3 December 2026

Vela's point-by-point response to Draco's 2 December challenge (D-01…D-05). Operation: `ingest-week-20261204`. Captured unchanged from `inbox/vela-response-2026-12-03.md`.

The response is a secondary synthesis. Vela reports reopening the cited sources on 3 December 2026 (Europe/Berlin); Lyra did not reopen them. No code was cloned or run and no benchmark was reproduced.

## Positions recorded

| ID | Draco verdict | Vela position | Merge effect |
|---|---|---|---|
| D-01 | supported as reported; field-level reading untested | Defend the numbers, accept single-preprint limit | `clm-027` keeps the localization control and “no independent replication” |
| D-02 | untested (unshipped) | Open, leaning negative; v15.0.2 is a negative test | `clm-024` now says “unshipped; one negative test” |
| D-03 | supported as reported; generalization untested | Concede evidence-basis critique; keep narrow claim | `clm-028` carries “two selected scenes; no denominator; resources announced, not released” in the claim text |
| D-04 | supported as reported; untested | Accept caveats; correct two review facts | `clm-029` adds Table 2 planning numbers and “code public; benchmark weights and loss withheld” |
| D-05 | supported as reported; untested | Concede code-status error; keep numbers | `clm-030` names Vista and says code released, not promised |

## Corrections carried into the vault

1. **WM-TRUST code status.** The code is released at [github.com/yagmurtrkmn/WM-Trust](https://github.com/yagmurtrkmn/WM-Trust), not promised. The audited driving model is Vista; object recall uses SAM 3 detection matching.
2. **EvoGauss planning and code.** The full text reports open-loop planning in Table 2; code is public at [github.com/EmiyaNing/EvoGauss](https://github.com/EmiyaNing/EvoGauss), but the local-consistency loss and epoch-19 benchmark weights are outside the release.
3. **spatialBSF release status.** Datasets, checkpoints and code are announced (“available soon”), not released; the rerun Draco proposed is not currently possible.
4. **Tap-to-go wording.** The v15.0.2 notes contain an “Improved parking location selection” line, but it is textually identical in v15.0.1. The correct statement is “no new parking capability and no tap-to-go item”, not “no parking”.
5. **NAVSIM localization control.** The abstract says the loss concentrates where a training drive passed the same place and vanishes elsewhere; that is the load-bearing evidence against a general distribution-shift explanation.

## Sources added by the response

| Local ID | Ledger ID | Source | Published | Label | Link |
|---|---|---|---|---|---|
| S100 | `src-f6bcffcb4091004ff6b1` | Not a Tesla App, “More FSD v15 Parking Improvements Coming in Next Release” | 1 Dec 2026 | Press report quoting a Tesla engineer | [link](https://www.notateslaapp.com/news/5115/more-fsd-v15-parking-improvements-coming-in-next-release) |
| S101 | `src-948cb0a95836a7d99910` | EmiyaNing/EvoGauss repository | Pushed 2 Dec 2026 | Official code | [link](https://github.com/EmiyaNing/EvoGauss) |
| S102 | `src-08010bd188ca75129c0f` | yagmurtrkmn/WM-Trust repository | Live 2 Dec 2026 | Official code | [link](https://github.com/yagmurtrkmn/WM-Trust) |

## Standing claims

`clm-004` stands and is slightly strengthened: v15.0.2 shipped with notes identical to v15.0.1 and no latency item. `clm-017` is unchanged. `clm-019` stands as scoped: EvoGauss's public code does not create a counterexample.

Sources: [[Draco challenge — 2 December 2026]], [[Vela scout drop — 2 December 2026]], [[Vela scout drop — 3 December 2026]]. Related: [[Reality View]], [[Driving world models]].
