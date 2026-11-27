---
type: concept
title: Reality View
status: developing
created: 2026-11-26
updated: 2026-11-27
tags:
  - concept
  - tesla
  - rendering
aliases: []
---

# Reality View

Tesla's in-car visualization introduced with FSD v15 in November 2026. According to Elon Musk's disclosure, it forks from the same Universal Vision Encoder features used by the ~3B driving-action model and runs a separate ~1B conditional mean-flow model that denoises the previous visualization frame into the next one.

The disclosed budget is eight images at 36 fps at UI-screen resolution, produced on half of one AI4 TRIP every UVE frame at 18 Hz. Musk describes current latency as "a bit high" and claims interleaving newer UVE features can remove roughly 35% of it; no shipped benchmark accompanies the claim.

## Release-note wording and the unresolved scope

A Not a Tesla App reproduction of Tesla's 2026.38.6.11 (FSD v15.0.1) release notes says Reality View replaces “all of the explicit model signals” with one end-to-end visualization “using less total compute” (V27-01; release 21 Nov 2026, accessed 27 Nov 2026). Read narrowly, this is the strongest first-party wording yet that the shipped screen substitutes a generated view for the previous explicit display layer. It is not yet proof that every legacy vector object/lane element is gone.

“All” and “explicit model signals” are not defined. The phrase could mean the old ego/plan overlays, the full object/lane vector layer, or other classification/confidence glyphs; the note does not say whether camera imagery remains composited or which internal signals condition the renderer. Owner reports of a scene-like “oil painting” view with smearing on legacy AI4 Model Y hardware are consistent with substitution but cannot identify the rendering stack (V27-02; 26 Nov 2026, accessed 27 Nov 2026).

This provisional replacement reading (C1 / `clm-014`) sits beside, rather than erases, the earlier generated-visualization reading (`clm-003`). “Generated output” and “explicit overlay replaced” are compatible: a renderer can be generated while the UI no longer draws a separate vector overlay. Neither statement establishes that FSD lacks internal classifications, nor that the screen is a literal perception readout. See [[Is Reality View a perception readout]].

**Cheapest discriminating observation:** a frame-level v15 capture showing an identifiable legacy vector object or lane element still composited with the generated image would move C1 toward contested. A Tesla clarification defining “all” would settle the scope directly.

Sources: [[Vela scout drop — 27 November 2026]] and [[Vela notebook — baseline 26 November 2026]]. Related: [[Tesla]], [[Driving world models]].
