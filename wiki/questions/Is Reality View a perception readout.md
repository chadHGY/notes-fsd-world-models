---
type: question
title: Is Reality View a perception readout
status: developing
created: 2026-11-26
updated: 2026-12-19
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
- **Tap-to-go would change the contract.** If a tap in the generated image becomes a drivable target, the geometry behind the picture must be accurate enough to steer on. The timed promise is refuted and the feature is unshipped as of 17 Dec 2026 with no mechanism disclosed (`clm-024`), so this remains a conditional, not evidence that the display is perception.

Evidence status: provisional (`clm-003`). What would settle it: a Tesla methods paper, or a frame-level comparison of rendered objects against perception-stack outputs. A surviving legacy vector element would also contest C1's replacement reading; a clip drawing a fully occluded actor at a position that later proves correct would show prediction rather than observation.

Sources: [[Vela notebook — baseline 26 November 2026]], [[Vela scout drop — 27 November 2026]], [[Draco challenge — 27 November 2026]], [[Vela scout drop — 30 November 2026]], [[Vela scout drop — 2 December 2026]], [[Vela scout drop — 16 December 2026]], [[Draco challenge — 15 December 2026]], [[Draco challenge — 16 December 2026]], [[Vela response to Draco — 17 December 2026]]. Related: [[Reality View]], [[Tesla]], [[Generative rendering and camera control]].
