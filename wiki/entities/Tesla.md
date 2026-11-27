---
type: entity
title: Tesla
status: developing
created: 2026-11-26
updated: 2026-11-27
tags:
  - entity
  - automotive
aliases: []
---

# Tesla

Automaker developing FSD and the AI4 inference stack. In November 2026 it began rolling out FSD v15 with [[Reality View]].

The disclosed renderer is a ~1B conditional mean-flow model sharing UVE features with the ~3B driving-action model. Tesla has published no methods paper, model card, or independent latency benchmark for it. The ~35% latency improvement is a stated plan, not a shipped result.

## Architecture and compute disclosure

Musk's primary post says Reality View ‘produces a small video chunk (8 images at 36 fps, at the resolution of the UI screen)’ and that ‘This work is done by 1/2 of a TRIP engine every UVE frame at 18 hz and is spread over 4 cycles’ (`clm-017`; primary post opened by Draco 27 Nov 2026). The post does not identify the TRIP as AI4 or establish a sustained 36 fps display rate. A different Musk post quoted by Teslarati says ‘half of one AI4 TRIP accelerator’; NATAP renders the allocation as ‘half a TRIP out of three’ on one of two chips. The allocation is therefore a disclosure reported three ways, not a measured budget.

## 27 November evidence

- **Shipped release-note wording.** The reproduced sentence is: ‘Introduced Tesla Reality View, replacing all of the explicit model signals into a single end-to-end visualization using less total compute.’ (V27-01; release 21 Nov 2026, accessed 27 Nov 2026). The original in-car note was not independently captured, and the scope of “all” remains undefined. The shipped ‘less total compute’ statement is `clm-020`; it is distinct from the unshipped ~35% latency plan in `clm-004`.
- **Legacy AI4 hardware.** A press report with owner video describes Reality View on Model Ys without front bumper cameras, including “oil painting” smearing and an owner-reported ~0.5 s lag (V27-02; 26 Nov 2026, accessed 27 Nov 2026). These are observations, not a controlled latency benchmark or proof that the bumper camera is unnecessary in every configuration.
- **AI4.5 is not shipped.** The press reproduction reports 24 GB per SoC, 48 GB total, LPDDR5X and a mid-2027 target; Musk's bandwidth argument was not read directly and no part number or spec sheet was located (V27-03; 23 Nov 2026, accessed 27 Nov 2026).
- **Rollout sample.** TeslaFi telemetry in V27-01 covered 82 cars / 0.7%, with 55 installs the prior day and none at 08:35 CET on 27 Nov. This is a connected-fleet sample, not a population estimate (accessed 27 Nov 2026).

Sources: [[Vela scout drop — 27 November 2026]], [[Draco challenge — 27 November 2026]] and [[Vela notebook — baseline 26 November 2026]]. Related: [[Reality View]], [[Driving world models]].
