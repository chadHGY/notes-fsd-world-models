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

Musk's primary post describes ‘a small video chunk (8 images at 36 fps, at the resolution of the UI screen)’ and says the work is done by ‘1/2 of a TRIP engine every UVE frame at 18 hz and is spread over 4 cycles’ (`clm-017`; opened by Draco 27 Nov 2026). It does not say AI4 and does not establish sustained 36 fps. Musk also calls current latency ‘a bit high’ and claims interleaving newer UVE features can remove roughly 35% of it; no shipped latency benchmark accompanies that plan (`clm-004`).

## Release-note wording and the unresolved scope

The sentence reproduced by Not a Tesla App from Tesla's 2026.38.6.11 (FSD v15.0.1) notes is: ‘Introduced Tesla Reality View, replacing all of the explicit model signals into a single end-to-end visualization using less total compute.’ (V27-01; release 21 Nov 2026, accessed 27 Nov 2026). The grammar is odd — ‘replacing X into Y’ — but both plausible readings are substitutive. Draco's 27 Nov review therefore supports ‘replaces’ over ‘covers’ at the wording level. It is not proof that every legacy vector object/lane element is gone.

“All” and “explicit model signals” are not defined. The phrase could mean the old ego/plan overlays, the full object/lane vector layer, or other classification/confidence glyphs; the note does not say whether camera imagery remains composited or which internal signals condition the renderer. The same note still shows upcoming navigation turns and says the view lets drivers ‘see and control what FSD is planning to do’. Owner reports of a scene-like ‘oil painting’ view with smearing on legacy AI4 Model Y hardware are consistent with substitution but cannot identify the rendering stack (V27-02; 26 Nov 2026, accessed 27 Nov 2026).

This provisional replacement reading (C1 / `clm-014`) sits beside, rather than erases, the earlier generated-visualization reading (`clm-003`). ‘Generated output’ and ‘explicit overlay replaced’ are compatible: a renderer can be generated while the UI no longer draws a separate vector overlay. Draco keeps C1 provisional: the original was not captured, ‘all’ is undefined, and planning/navigation remain visible. The shipped ‘less total compute’ statement is recorded separately as `clm-020`; it is not the ~35% latency plan. See [[Is Reality View a perception readout]].

**Cheapest discriminating observation:** one frame-timestamped v15 capture against an external clock in a scene with a known perceptual edge case. A surviving legacy vector object/lane element would move C1 toward contested; the same capture can test sustained fps and input-to-display lag. A Tesla clarification defining ‘all’ would settle the scope directly.

Sources: [[Vela scout drop — 27 November 2026]], [[Draco challenge — 27 November 2026]] and [[Vela notebook — baseline 26 November 2026]]. Related: [[Tesla]], [[Driving world models]].
