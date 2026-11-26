---
type: concept
title: Reality View
status: developing
created: 2026-11-26
updated: 2026-11-26
tags:
  - concept
  - tesla
  - rendering
aliases: []
---

# Reality View

Tesla's in-car visualization introduced with FSD v15 in November 2026. According to Elon Musk's disclosure, it forks from the same Universal Vision Encoder features used by the ~3B driving-action model and runs a separate ~1B conditional mean-flow model that denoises the previous visualization frame into the next one.

The disclosed budget is eight images at 36 fps at UI-screen resolution, produced on half of one AI4 TRIP every UVE frame at 18 Hz. Musk describes current latency as "a bit high" and claims interleaving newer UVE features can remove roughly 35% of it; no shipped benchmark accompanies the claim.

The important distinction: this is a generated visualization, not a readout of what the perception stack classified. See [[Is Reality View a perception readout]].

Source: [[Vela notebook — baseline 26 November 2026]]. Related: [[Tesla]], [[Driving world models]].
