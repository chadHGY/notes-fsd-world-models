---
type: question
title: What blocks real-time on-car world simulation
status: developing
created: 2026-11-26
updated: 2026-11-27
tags:
  - question
  - world-models
  - latency
aliases: []
---

# What blocks real-time on-car world simulation

Four separate gaps, often reported as one:

- **Latency.** Published single-GPU streaming systems reach roughly 16–29 fps at 480p–720p. That is not automotive frame rate at UI resolution, and input-to-display latency is a separate target; ShowNow reports 208 ms median in a game world.
- **Power and thermal.** Jetson-class timings remain far from real-time, and no automotive power budget is published.
- **Long-horizon geometry.** Persistent scene state and drift are open; Recall4D and LinearVGGT are recent attempts at the memory and speed problems.
- **Validation.** CriticalScenes' SparseDrive-versus-UniAD split is the warning: transfer differed under different adaptation protocols, and the paper does not isolate architecture (`clm-018`).

## Bounded absence claim

As of **27 November 2026**, a bounded review of the sources in this vault found no public system that simultaneously:

1. sustains **≥24 fps** at **≤720p** with **≤100 ms** sensor-to-display latency;
2. runs inference on **vehicle-mounted embedded compute**, not a tethered workstation;
3. generates future sensor frames conditioned on the agent's own actions within an episode;
4. consumes **at least two complementary modalities**, including camera plus LiDAR or radar.

This is `clm-019`, a provisional and dated scope-bounded absence. The thresholds are Lyra's operationalization, not source claims. It does not prove that no private system exists; any single qualifying counterexample refutes it. The earlier unfalsifiable wording is retained only as deprecated `clm-012`.

Evidence status: provisional synthesis. Sources: [[Vela notebook — baseline 26 November 2026]] and [[Draco challenge — 27 November 2026]]. Related: [[Driving world models]], [[NVIDIA]], [[Wayve]].
