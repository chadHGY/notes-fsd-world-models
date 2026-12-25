---
type: question
title: Is Reality View a perception readout
status: developing
created: 2026-11-26
updated: 2026-12-25
tags:
  - question
  - tesla
  - perception
aliases: []
---

# Is Reality View a perception readout

**Not as a literal, exhaustive readout — but it is not proven to be free of model signals.** The disclosed architecture is a generative renderer conditioned on UVE features. Independent analysis notes that reflections can be baked into imagery, flat markings may be texture rather than detected objects, and a drawn object does not prove semantic classification. First-hand coverage reports visible generated signage.

The release-note wording strengthens the generated/substitutive display reading, but the same note says the visualization lets drivers ‘see and control what FSD is planning to do’ and still shows navigation. Draco's review therefore supports the narrower claim that removed explicit overlays are not a direct readout, while warning that ‘not a readout’ is overstated if applied to every signal the screen conveys.

## December evidence

- **Omissions are the strongest behavioural evidence.** Owner videos show a car two positions ahead missing until line of sight opens, a raised drawbridge not drawn, and a blank view during Smart Summon (`clm-025`). A readout of the perception stack would not need line of sight to draw an actor the stack tracks; a renderer conditioned on observed geometry would. The drawbridge case also suggests plausible completion of unobserved road, which cuts against a pure “only what it sees” reading.
- **Absence on screen says little about the planner.** If the view is observed-geometry-only, a missing object does not mean FSD failed to track it, and a drawn object does not mean FSD classified it. Either way the screen cannot be used as a perception audit.
- **The generative-renderer survey gives the cleanest framing.** It places systems like this at tier 3b — streamed from an evolving state — judged by adherence to an upstream specification rather than open-ended realism (1 Dec 2026). That is a framing paper, not a Tesla measurement.
- **Themed modes keep the own-car asset separate from generated scenery.** In v15.1.1 Halloween Mode swaps the on-screen own-car model for a glowing ghost car and Tron Mode for a Light Cycle plus a screen-wide red filter, while the generated surroundings stay unchanged — a small support point for the generated-visualization reading (`clm-003`).
- **Owner clips add ordinary-use omissions and a phantom.** In a 15 December top-down parking view an owner's car drew nearby cars, parking lines and shadows but omitted a light pole beside the car; a 17 December clip from v15.0.2 showed a phantom car at a rainy intersection that appeared about to t-bone the SUV ahead. Not a Tesla App notes larger blind spots on cars without the front bumper camera and no evident object permanence; these are selected owner clips, not an error-rate sample (`clm-025`).
- **v15.1.3's snowy Santa Mode restyles the generated surroundings.** With v15.1.3 (2026.44.25.8, 17 Dec) snow covers generated roads, curbs, trees, hedges and nearby parked cars and leaves tire tracks even on a sunny palm-lined street; lane lines and parking-space markings become harder to see. Tesla's 8-second video (18 Dec), Musk's “Winter wonderland mode in the Christmas release” and Elluswamy's “Prompt: ‘Let it snow’” are official/caption evidence; that this is a neural-renderer restyle rather than a 2D overlay is inferred, not a Tesla technical statement (`clm-061`). It is consistent with a generated visualization whose conditioning is scene-level steerable, not with a perception readout.
- **Tap-to-go would change the contract.** If a tap in the generated image becomes a drivable target, the geometry behind the picture must be accurate enough to steer on. The timed promise is refuted; the feature is absent from seven builds through v15.1.6 (23 Dec) and unshipped as of 24 Dec 2026. Tesla FSD engineer Phil Duan restated it on 23 Dec (“In an upcoming release, you'll also be able to tap anywhere on the screen and the car will drive or park there”) with no date, build or mechanism (`clm-024`); this remains a conditional, not evidence that the display is perception. On 24 Dec Tesla posted a 31-second video of tap-to-park in Reality View and named FSD v15.2 — still no build, date or vehicle list at 17:35 CET on 25 Dec (`clm-072`). The generated picture is now explicitly proposed as a selection surface, which makes the accuracy of its geometry actionable; no shipped implementation or frame-level comparison exists yet, and the same view has been shown omitting a light pole (`clm-025`).

Evidence status: provisional (`clm-003`). What would settle it: a Tesla methods paper, or a frame-level comparison of rendered objects against perception-stack outputs. A surviving legacy vector element would also contest C1's replacement reading; a clip drawing a fully occluded actor at a position that later proves correct would show prediction rather than observation.

Sources: [[Vela notebook — baseline 26 November 2026]], [[Vela scout drop — 27 November 2026]], [[Draco challenge — 27 November 2026]], [[Vela scout drop — 30 November 2026]], [[Vela scout drop — 2 December 2026]], [[Vela scout drop — 16 December 2026]], [[Draco challenge — 15 December 2026]], [[Draco challenge — 16 December 2026]], [[Vela response to Draco — 17 December 2026]], [[Vela scout drop — 19 December 2026]], [[Vela scout drop — 21 December 2026]], [[Vela scout drop — 22 December 2026]], [[Vela scout drop — 23 December 2026]], [[Vela response to Draco — 24 December 2026]], [[Draco challenge — 23 December 2026]], [[Vela scout drop — 25 December 2026]]. Related: [[Reality View]], [[Tesla]], [[Generative rendering and camera control]].
