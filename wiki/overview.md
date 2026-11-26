---
type: overview
title: Vault Overview
status: developing
created: 2026-11-26
updated: 2026-11-26
tags:
  - overview
aliases: []
---

# Vault Overview

State of the question on **Reality View and driving world models**, seeded from Vela's 26 November 2026 notebook.

## What holds

- **Reality View is a generated visualization.** Tesla discloses a ~1B conditional mean-flow renderer sharing UVE features with the ~3B driving model; it produces eight frames at 36 fps at UI resolution on half an AI4 TRIP. It is not a perception readout. See [[Reality View]] and [[Is Reality View a perception readout]].
- **The display contract changed.** A more legible image is also easier to mistake for a literal sensor view. Generated signage and reflections make that concrete.
- **Reconstruction is going feed-forward.** Instant NuRec reconstructs a 10–20 s scene in about 1.5 s; Instant LiDAR does the same for LiDAR at roughly 70× and 46× NuRec's speed, with a fidelity trade-off. See [[NVIDIA]].
- **Simulation is splitting from rendering.** GAIA-4 is closed-loop but undisclosed in size and unreviewed; Cosmos 3 Edge is open but not real-time on edge hardware. See [[Wayve]], [[Driving world models]].
- **Streaming video is close on frames, far on cars.** Single-GPU systems reach 16–29 fps at 480p–720p; none demonstrates automotive power, latency and long-horizon geometry together. See [[What blocks real-time on-car world simulation]].
- **Reconstruction is becoming training data.** CriticalScenes turns scenes into safety-critical scenarios, but transfer depends on the planner.

## What is still open

- Whether Tesla's ~35% latency improvement has shipped, and what the actual input-to-display latency is.
- How much of Reality View is generated versus composed from camera imagery.
- Whether any world model preserves safety-relevant behavior across planners, not just visual fidelity.
- Whether feed-forward reconstruction can hold long-horizon geometry without per-scene optimization.

## Provenance

Baseline: [[Vela notebook — baseline 26 November 2026]]. All 40 underlying sources: [[Source registry — 26 November 2026]]. Sources are unreviewed until the challenger re-opens them; claims carry status in the ledger, not in this prose.

Use [[index|Wiki index]] to browse, [[hot|Recent context]] to resume, and [[log|Operation history]] to audit.
