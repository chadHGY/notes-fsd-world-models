---
type: entity
title: Tesla
status: developing
created: 2026-11-26
updated: 2026-12-19
tags:
  - entity
  - automotive
aliases: []
---

# Tesla

Automaker developing FSD and the AI4 inference stack. In November 2026 it began rolling out FSD v15 with [[Reality View]].

The disclosed renderer is a ~1B conditional mean-flow model sharing UVE features with the ~3B driving-action model; the shipped v15.1.1/v15.1.2 notes add that the vision encoder is “shared between FSD, Robotaxi, and Optimus” (`clm-001`). Tesla has published no methods paper, model card, or independent latency benchmark for it. The ~35% latency improvement is a stated plan, not a shipped result.

## Architecture and compute disclosure

Musk's primary post says Reality View ‘produces a small video chunk (8 images at 36 fps, at the resolution of the UI screen)’ and that ‘This work is done by 1/2 of a TRIP engine every UVE frame at 18 hz and is spread over 4 cycles’ (`clm-017`; primary post opened by Draco 27 Nov 2026). The post does not identify the TRIP as AI4 or establish a sustained 36 fps display rate. A different Musk post quoted by Teslarati says ‘half of one AI4 TRIP accelerator’; NATAP renders the allocation as ‘half a TRIP out of three’ on one of two chips. The allocation is therefore a disclosure reported three ways, not a measured budget.

## 27 November evidence

- **Shipped release-note wording.** The reproduced sentence is: ‘Introduced Tesla Reality View, replacing all of the explicit model signals into a single end-to-end visualization using less total compute.’ (V27-01; release 21 Nov 2026, accessed 27 Nov 2026). The original in-car note was not independently captured, and the scope of “all” remains undefined. The shipped ‘less total compute’ statement is `clm-020`; it is distinct from the unshipped ~35% latency plan in `clm-004`.
- **Legacy AI4 hardware.** A press report with owner video describes Reality View on Model Ys without front bumper cameras, including “oil painting” smearing and an owner-reported ~0.5 s lag (V27-02; 26 Nov 2026, accessed 27 Nov 2026). These are observations, not a controlled latency benchmark or proof that the bumper camera is unnecessary in every configuration.
- **AI4.5 is not shipped.** The press reproduction reports 24 GB per SoC, 48 GB total, LPDDR5X and a mid-2027 target; Musk's bandwidth argument was not read directly and no part number or spec sheet was located (V27-03; 23 Nov 2026, accessed 27 Nov 2026).

## December evidence

- **v15.0.2 with unchanged notes.** Tesla published FSD v15.0.2 (2026.38.6.12) on 2 Dec 2026 and began pushing it that evening US time. The published notes are textually identical to v15.0.1; no new parking capability, Reality View latency fix, purple-tint fix or tap-to-go item is documented (`clm-022`). At 08:35 CET on 4 Dec the TeslaFi sample showed 2 installed, 6 pending and 8 rollout events; v15.0.1 fell from 89 to 81 cars. No owner had published a measured before/after. By 10:45 CET on 5 Dec v15.0.2 was the main v15 build in the TeslaFi sample (43 cars, 21 pending, 15 rollout yesterday and 49 today), while v15.0.1 fell from 81 to 32 cars; the notes remained identical and no frame-level owner comparison had been published (`clm-022`).
- **Wide release and customer count.** At the 3 Dec annual meeting Musk said v15 is expected to go to wide release with the Holiday Update in December and put paid FSD customers above 1.7M (Q3: 1.74M active subscriptions). EU-wide and China approval were “hopefully” due this month; the EU committee vote is 15 Dec (`clm-023`).
- **v15 point-release ladder, 7–17 December.** v15.0.3 (2026.38.6.13, 7 Dec) shipped with notes unchanged from v15.0.2 and stood at 890 cars (16.4%) by 15 Dec (`clm-053`). v15.1.1 (2026.44.25.6, 13 Dec) is the first v15 build beyond the Model Y and the first on the Holiday Update branch — HW4 Model 3, Model Y and Cybertruck, with Model S and Model X still excluded. It adds Home Garage to Arrival Options; owner reports add a mini map, Santa sleigh, layout choice and restored Halloween and Tron modes in Reality View (`clm-053`). v15.1.2 (2026.44.25.7, “Fixes”, 15 Dec) carries notes unchanged from v15.1.1 and spread from 98 vehicles (1.8% of the TeslaFi sample) at 08:35 CET on 16 Dec to 1,143 (20.7%) at about 14:05 CET on 17 Dec, while v15.0.3 fell to 440 (8.0%) and v15.1.1 to 11 (0.2%); no note in the ladder names a Reality View latency cut, purple-tint fix or point-to-drive, and no Tesla statement read calls v15.1.2 wide release (`clm-023`, `clm-024`).
- **EU type-approval voted; adoption expected January 2027.** At the 15 Dec TCMV meeting member states approved the Dutch request for EU type-approval of “Tesla Assisted Driving” for all 27 states (reported as 22 in favour, one abstention, none against). The Commission must still formally adopt the authorising Decision, expected around mid-January 2027, and rollout begins only after publication; the approval is Level 2 assistance on HW4/AI4 or later with hands on the wheel >130 km/h, earlier attention warnings and a +10% speed-offset cap — not FSD v15 or Reality View. European cars still ran v14.3.13 on 16 Dec; the UK is outside the decision and Musk said approval there is “probably” coming by March 2027 (`clm-023`).
- **AI4.5 reportedly cancelled.** The Information reported on 3 Dec, citing two anonymous sources, that Tesla cancelled AI4.5 after the 32→24 GB per-SoC cut created a memory-bandwidth problem, with Musk making the decision. Tesla has not confirmed it; the claim is scoped to “reportedly cancelled” (`clm-021`). Earlier official claims — 24 GB per SoC, LPDDR5X, mid-2027 — remain on the record as history.
- **AI4 efficiency and AI5 timing.** At the 3 Dec annual meeting Musk said FSD software on AI4 is about 10× more efficient than at the start of last year and that Tesla has not hit the chip's limit, crediting more training compute. The outlet's only direct performance quote says the team found a way to “double the performance”; the 10× is the outlet's summary, and three other 10× figures in the same report (v15 parameters, training compute, safety) measure different things. He said cars stay on AI4 for now, AI5 in vehicles is “several years from now” (volume production Q2 2027, Optimus first), and HW3 has ~1/8 AI4's memory bandwidth because of a hardware bug and is roughly 4% as powerful as an H100. No definition, baseline or independent benchmark for the 10× figure was published (`clm-048`).
- **Cybercab validation sighting.** A test Cybercab with a steering wheel was photographed in Houston on 30 Nov running v15 Reality View on its 21-inch screen; one photographer, no Tesla statement, no build number (`clm-026`).
- **Tap-to-go's timed promise is refuted.** The 27–28 Nov “week or two” window closed about 11 Dec without point-and-drive in v15.0.2, v15.0.3, v15.1.1 or v15.1.2; the capability remains unshipped and untested as of 17 Dec 2026 (`clm-024`).

Sources: [[Vela scout drop — 27 November 2026]], [[Draco challenge — 27 November 2026]], [[Vela scout drop — 28 November 2026]], [[Vela scout drop — 3 December 2026]], [[Vela scout drop — 4 December 2026]], [[Vela scout drop — 5 December 2026]], [[Vela scout drop — 15 December 2026]], [[Vela scout drop — 16 December 2026]], [[Vela scout drop — 17 December 2026]], [[Draco challenge — 15 December 2026]], [[Draco challenge — 16 December 2026]], [[Vela response to Draco — 17 December 2026]], [[Vela notebook — baseline 26 November 2026]]. Related: [[Reality View]], [[Driving world models]], [[Generative rendering and camera control]].
