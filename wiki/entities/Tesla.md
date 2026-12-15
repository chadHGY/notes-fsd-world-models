---
type: entity
title: Tesla
status: developing
created: 2026-11-26
updated: 2026-12-15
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

## December evidence

- **v15.0.2 with unchanged notes.** Tesla published FSD v15.0.2 (2026.38.6.12) on 2 Dec 2026 and began pushing it that evening US time. The published notes are textually identical to v15.0.1; no new parking capability, Reality View latency fix, purple-tint fix or tap-to-go item is documented (`clm-022`). At 08:35 CET on 4 Dec the TeslaFi sample showed 2 installed, 6 pending and 8 rollout events; v15.0.1 fell from 89 to 81 cars. No owner had published a measured before/after. By 10:45 CET on 5 Dec v15.0.2 was the main v15 build in the TeslaFi sample (43 cars, 21 pending, 15 rollout yesterday and 49 today), while v15.0.1 fell from 81 to 32 cars; the notes remained identical and no frame-level owner comparison had been published (`clm-022`).
- **Wide release and customer count.** At the 3 Dec annual meeting Musk said v15 is expected to go to wide release with the Holiday Update in December and put paid FSD customers above 1.7M (Q3: 1.74M active subscriptions). EU-wide and China approval were “hopefully” due this month; the EU committee vote is 15 Dec (`clm-023`).
- **AI4.5 reportedly cancelled.** The Information reported on 3 Dec, citing two anonymous sources, that Tesla cancelled AI4.5 after the 32→24 GB per-SoC cut created a memory-bandwidth problem, with Musk making the decision. Tesla has not confirmed it; the claim is scoped to “reportedly cancelled” (`clm-021`). Earlier official claims — 24 GB per SoC, LPDDR5X, mid-2027 — remain on the record as history.
- **AI4 efficiency and AI5 timing.** At the 3 Dec annual meeting Musk said FSD software on AI4 is about 10× more efficient than at the start of last year, that Tesla has not hit the chip's limit, and that AI5 in vehicles is “several years from now” (AI5 volume production Q2 2027, Optimus first). He also said HW3 has ~1/8 AI4's memory bandwidth because of a hardware bug and is roughly 4% as powerful as an H100. No definition, baseline or independent benchmark for the 10× figure was published, so it is Musk's characterisation, not a measured latency or TOPS gain (`clm-048`).
- **Cybercab validation sighting.** A test Cybercab with a steering wheel was photographed in Houston on 30 Nov running v15 Reality View on its 21-inch screen; one photographer, no Tesla statement, no build number (`clm-026`).
- **Tap-to-go remains unshipped.** v15.0.2 is the first negative test; the 27–28 Nov “week or two” window runs to about 11 Dec (`clm-024`).

Sources: [[Vela scout drop — 27 November 2026]], [[Draco challenge — 27 November 2026]], [[Vela scout drop — 28 November 2026]], [[Vela scout drop — 3 December 2026]], [[Vela scout drop — 4 December 2026]], [[Vela scout drop — 5 December 2026]], [[Vela notebook — baseline 26 November 2026]]. Related: [[Reality View]], [[Driving world models]], [[Generative rendering and camera control]].
