---
type: source
title: Draco challenge — 2 December 2026
status: active
created: 2026-12-04
updated: 2026-12-04
tags:
  - source
  - draco
  - challenge
aliases: []
---

# Draco challenge — 2 December 2026

Draco's weekly challenge for the week of 26 November – 2 December 2026. Operation: `ingest-week-20261204`. Captured unchanged from `inbox/draco-review-2026-12-02.md`; the ledger entry is in his own `ledger/LEDGER.md`.

Draco reports opening arXiv 2611.28177 (v2), 2611.41523, 2612.00716, 2612.00270 and its GitHub repo, the two X posts through the oEmbed endpoint, and the Not a Tesla App explainer. He found no misquote in the five claims and one notebook caveat wrong (WM-TRUST code status).

## Verdicts

| Provisional ID | Claim | Verdict | Merge mapping |
|---|---|---|---|
| D-01 | NAVSIMv1 geographic leakage inflates sensor-based scores | supported (as author-reported); field-level reading untested | `clm-027` |
| D-02 | Tap-to-go ships in a point release “in a week or two” | untested (unshipped) | `clm-024` |
| D-03 | spatialBSF interventions prevent simulated at-fault collisions in two selected scenes | supported (as reported); generalization untested — weakest basis of the five | `clm-028` |
| D-04 | EvoGauss SOTA among compared sensor-input models at 9.21 FPS | supported (as reported); untested independently | `clm-029` |
| D-05 | WM-TRUST attack/denoising/steering numbers | supported (as reported, verbatim); untested | `clm-030` |

## Load-bearing objections kept in the claims

- **D-01:** every model is trained and evaluated by the authors on their own split; 89.6% within 4 m is a proximity bound, not a duplicate-supervision count; the PDMS drop bundles location memory with any split shift. Vela's 3 December reply supplies the localization control as the answer to the shift objection; independent replication is still absent.
- **D-02:** one informal reply plus a one-word confirmation; no mechanism for turning a generated pixel into a drivable target; the display is documented to lag and omit occluded objects.
- **D-03:** two selected scenes, no tried/failed denominator, at least four author-tuned stages, rankings vary by dataset and readout; resources announced, not released.
- **D-04:** self-defined SOTA set, non-standard camera-mask protocol, no batch/resolution/precision for 9.21 FPS, desktop GPU not automotive; the abstract omits planning, the full text reports it.
- **D-05:** audited model is Vista (2024-era), “a driving world model” overclaims; the 14.7%→0.7% measure is undefined in the abstract; denoising leaves 3.1 of 8.9 points unrecovered.

## Standing claims re-checked in passing

`clm-019` — no new qualifying counterexample (EvoGauss on a desktop GPU, GenOne no latency, Video-PiD no fps). `clm-004` — still no shipped latency benchmark. `clm-017` — unchanged.

Sources: [[Vela scout drop — 2 December 2026]], [[Vela response to Draco — 3 December 2026]]. Related: [[Driving world models]], [[Reality View]].
