---
type: concept
title: Reality View
status: developing
created: 2026-11-26
updated: 2026-12-19
tags:
  - concept
  - tesla
  - rendering
aliases: []
---

# Reality View

Tesla's in-car visualization introduced with FSD v15 in November 2026. According to Elon Musk's disclosure, it forks from the same Universal Vision Encoder features used by the ~3B driving-action model and runs a separate ~1B conditional mean-flow model that denoises the previous visualization frame into the next one.

Musk's primary post describes ‘a small video chunk (8 images at 36 fps, at the resolution of the UI screen)’ and says the work is done by ‘1/2 of a TRIP engine every UVE frame at 18 hz and is spread over 4 cycles’ (`clm-017`; opened by Draco 27 Nov 2026). It does not say AI4 and does not establish sustained 36 fps. Musk also calls current latency ‘a bit high’ and claims interleaving newer UVE features can remove roughly 35% of it; no shipped latency benchmark accompanies that plan (`clm-004`).

## Release-note wording and the unresolved scope

The sentence reproduced by Not a Tesla App from Tesla's 2026.38.6.11 (FSD v15.0.1) notes is: ‘Introduced Tesla Reality View, replacing all of the explicit model signals into a single end-to-end visualization using less total compute.’ (V27-01; release 21 Nov 2026, accessed 27 Nov 2026). The grammar is odd — ‘replacing X into Y’ — but both plausible readings are substitutive. Draco's 27 Nov review therefore supports ‘replaces’ over ‘covers’ at the wording level. It is not proof that every legacy vector object/lane element is gone.

“All” and “explicit model signals” are not defined. The phrase could mean the old ego/plan overlays, the full object/lane vector layer, or other classification/confidence glyphs; the note does not say whether camera imagery remains composited or which internal signals condition the renderer. The same note still shows upcoming navigation turns and says the view lets drivers ‘see and control what FSD is planning to do’. Owner reports of a scene-like ‘oil painting’ view with smearing on legacy AI4 Model Y hardware are consistent with substitution but cannot identify the rendering stack (V27-02; 26 Nov 2026, accessed 27 Nov 2026).

This provisional replacement reading (C1 / `clm-014`) sits beside, rather than erases, the earlier generated-visualization reading (`clm-003`). ‘Generated output’ and ‘explicit overlay replaced’ are compatible: a renderer can be generated while the UI no longer draws a separate vector overlay. Draco keeps C1 provisional: the original was not captured, ‘all’ is undefined, and planning/navigation remain visible. The shipped ‘less total compute’ statement is recorded separately as `clm-020`; it is not the ~35% latency plan. See [[Is Reality View a perception readout]].

## December build and rollout

- **v15.0.2 shipped with unchanged notes.** Tesla published FSD v15.0.2 (2026.38.6.12) with a 2 Dec 2026 release date and began pushing it the same evening US time, ahead of Musk's “this weekend” target. The published notes are textually identical to v15.0.1: no new parking capability, Reality View latency fix, purple-tint fix or tap-to-go item is documented (`clm-022`). A build can carry undocumented fixes, so this is a statement about disclosure, not behaviour.
- **v15.0.2 becomes the main v15 build, still undocumented.** The push grew from 2 installed on 4 Dec to 43 cars (0.3%, 21 pending, 15 rollout yesterday and 49 today) at 10:45 CET on 5 Dec, while v15.0.1 fell from 81 to 32 cars. Published notes remained textually identical to v15.0.1 and no frame-level owner comparison of latency, tint or parking had been published (`clm-022`). These are connected-fleet samples, not fleet adoption.
- **v15.1.x widens the rollout without a named Reality View change.** FSD v15.1.1 (2026.44.25.6, released 13 Dec 2026) is the first v15 build beyond the Model Y and the first on the 2026 Holiday Update branch, reaching HW4 Model 3, Model Y and Cybertruck (Model S and Model X remain excluded). It adds Home Garage to Arrival Options and, per owner reports, a mini map, Santa sleigh, layout choice and restored Halloween and Tron modes in Reality View (`clm-053`). Early v15.1.1 owners report clearer, less purple night visuals but no perceived latency improvement; no note through v15.1.2 names a latency cut, purple-tint fix or point-to-drive (`clm-004`, `clm-024`). At 09:05 CET on 15 Dec v15.1.1 stood at 23 cars (0.4% of the TeslaFi connected sample), while v15.0.3 had 890 cars (16.4%) and v15.1.2 had 1 car. By about 14:05 CET on 17 Dec v15.1.2 (2026.44.25.7, “Fixes”, 15 Dec) had spread to 1,143 vehicles (20.7%), v15.0.3 had fallen to 440 (8.0%) and v15.1.1 to 11 (0.2%); its notes remain unchanged from v15.1.1 and no Tesla statement read calls it wide release (`clm-023`).
- **EU approval voted; wide release still unfulfilled.** On 15 Dec the TCMV voted to approve the Dutch request for EU type-approval of “Tesla Assisted Driving” for all 27 member states (22 in favour, one abstention, no state against per Agence Europe); the Commission's implementing decision is expected around mid-January 2027 and rollout begins only after publication. It is Level 2 assistance on HW4/AI4 or later, not FSD v15 or Reality View; European cars still ran v14.3.13 on 16 Dec (`clm-023`). At the 3 Dec annual meeting Musk had said v15 is expected to go to wide release with the Holiday Update in December and put paid FSD customers above 1.7M (Tesla reported 1.74M active subscriptions in Q3); China approval stayed unobserved (`clm-023`).
- **Cybercab sighting.** A test Cybercab with a steering wheel was photographed in a Houston parking lot on 30 Nov running v15 Reality View on its 21-inch centre screen. It is the first sighting outside customer Model Ys, but one photographer, no Tesla statement and no build number; “validating Reality View for robotaxi” is the outlet's inference (`clm-026`).

## What the view refuses to draw

Owner videos reported on 29 Nov 2026 show three omissions: a vehicle two positions ahead was absent from both chase and overhead views until the lead vehicle turned and line of sight opened; a raised drawbridge was not drawn, with open road shown instead; and Reality View was blank during Smart Summon (`clm-025`). The outlet's two readings conflict — “renders what it sees” versus “assumes what should be ahead” — and neither is a Tesla statement. The clean part is scope: the renderer is scoped to FSD, not Summon. There is no frame-level measurement, so the screen still cannot be used as a perception audit.

## From output to input: tap-to-go

Musk said on 27–28 Nov that a point release “in a week or two” would let a driver point at a spot in Reality View and have the car drive there, including choosing a parking spot (`clm-024`). No build number, rollout scope, speed gating or mechanism for turning a generated pixel into a drivable target was given. The stated window ran to about 11 Dec and closed without the feature: v15.0.2 (2 Dec), v15.0.3 (7 Dec), v15.1.1 (13 Dec — whose only new FSD item is Home Garage to Arrival Options) and v15.1.2 (15 Dec) contain no point-and-drive item, documented or in the undocumented-change lists. The promise is refuted as a timed promise; the capability remains unshipped and untested as of 17 Dec 2026 (`clm-024`).

If it ships, the display becomes an input surface whose geometry must agree with the planner, and display latency becomes a control-loop issue. That is an inference from the promise, not a disclosed design.

## Compute path

The Information reported on 3 Dec, citing two people familiar with the matter, that Tesla cancelled the AI4.5 FSD computer after its reduction from 32 GB to 24 GB per SoC (48 GB total) created a memory-bandwidth problem, and that Musk made the decision; Tesla has not confirmed it (`clm-021`). If accurate, no consumer compute step sits between AI4 and AI5, so any near-term Reality View latency gain must come from software on AI4, and the HW3 upgrade path most plausibly waits for AI5. That consequence is analyst inference, not a Tesla statement. At the 3 Dec shareholder meeting Musk said FSD software on AI4 is about 10× more efficient than at the start of last year, that Tesla has not hit the chip's limit, and that AI5 reaches vehicles “several years from now”, with HW3 at ~1/8 AI4's memory bandwidth. The 10× figure is the outlet's summary; its only direct performance quote says the team found a way to “double the performance”, and no definition or benchmark was published (`clm-048`).

**Cheapest discriminating observation:** one frame-timestamped v15 capture against an external clock in a scene with a known perceptual edge case. A surviving legacy vector object/lane element would move C1 toward contested; the same capture can test sustained fps, input-to-display lag and whether the camera-height or occlusion failures appear. A Tesla clarification defining ‘all’ would settle the scope directly.

Sources: [[Vela scout drop — 27 November 2026]], [[Draco challenge — 27 November 2026]], [[Vela scout drop — 30 November 2026]], [[Vela scout drop — 1 December 2026]], [[Vela scout drop — 3 December 2026]], [[Vela scout drop — 4 December 2026]], [[Vela scout drop — 5 December 2026]], [[Vela scout drop — 15 December 2026]], [[Vela scout drop — 16 December 2026]], [[Vela scout drop — 17 December 2026]], [[Draco challenge — 15 December 2026]], [[Draco challenge — 16 December 2026]], [[Vela response to Draco — 17 December 2026]], [[Vela notebook — baseline 26 November 2026]]. Related: [[Tesla]], [[Driving world models]], [[Generative rendering and camera control]].
