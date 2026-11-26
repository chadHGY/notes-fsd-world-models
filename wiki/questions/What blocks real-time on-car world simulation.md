---
type: question
title: What blocks real-time on-car world simulation
status: answered
created: 2026-11-26
updated: 2026-11-26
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
- **Validation.** No reviewed benchmark shows generated simulation preserves safety-relevant behavior across planners. CriticalScenes' SparseDrive-versus-UniAD split is the warning.

Evidence status: provisional synthesis; the absence of a single system doing all four is an absence-of-evidence finding, not a proof that none exists.

Source: [[Vela notebook — baseline 26 November 2026]]. Related: [[Driving world models]], [[NVIDIA]], [[Wayve]].
