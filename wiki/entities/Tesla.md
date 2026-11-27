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

## 27 November evidence

- **Shipped release-note wording.** A press reproduction of the 2026.38.6.11 / FSD v15.0.1 notes says Reality View replaces “all of the explicit model signals” with one end-to-end visualization using less total compute (V27-01; release 21 Nov 2026, accessed 27 Nov 2026). The original in-car note was not independently captured, and the scope of “all” remains undefined.
- **Legacy AI4 hardware.** A press report with owner video describes Reality View on Model Ys without front bumper cameras, including “oil painting” smearing and an owner-reported ~0.5 s lag (V27-02; 26 Nov 2026, accessed 27 Nov 2026). These are observations, not a controlled latency benchmark or proof that the bumper camera is unnecessary in every configuration.
- **AI4.5 is not shipped.** The press reproduction reports 24 GB per SoC, 48 GB total, LPDDR5X and a mid-2027 target; Musk's bandwidth argument was not read directly and no part number or spec sheet was located (V27-03; 23 Nov 2026, accessed 27 Nov 2026).
- **Rollout sample.** TeslaFi telemetry in V27-01 covered 82 cars / 0.7%, with 55 installs the prior day and none at 08:35 CET on 27 Nov. This is a connected-fleet sample, not a population estimate (accessed 27 Nov 2026).

Sources: [[Vela scout drop — 27 November 2026]] and [[Vela notebook — baseline 26 November 2026]]. Related: [[Reality View]], [[Driving world models]].
