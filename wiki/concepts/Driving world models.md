---
type: concept
title: Driving world models
status: developing
created: 2026-11-26
updated: 2026-11-26
tags:
  - concept
  - world-models
  - simulation
aliases: []
---

# Driving world models

Three different things are routinely conflated:

1. **Reconstruction** — turning a logged drive into reusable geometry. Per-scene Gaussian splatting (Street Gaussians) is giving way to feed-forward assets (NVIDIA Instant NuRec, Instant LiDAR, DrivingScene) and linear-time online geometry (LinearVGGT, Recall4D).
2. **Simulation** — editable or closed-loop worlds used to generate experience. Wayve's GAIA family, NVIDIA Cosmos 3, Waabi World, and CriticalScenes sit here. Closed-loop means the simulated agent's actions change the sensor stream.
3. **Streaming video generation** — causal, low-latency future frames for interactive use (Self-Forcing, StreamDiT, MotionStream, ShowNow, Residual Guidance). These are mostly demonstrated on games or open-domain video, not driving.

No reviewed public system demonstrates all four properties at once: real-time, on-car, closed-loop, multi-sensor. See [[What blocks real-time on-car world simulation]].

**Naming trap:** Vista (NeurIPS 2024) is a driving world model; Waabi World is Waabi's closed-loop simulator. They are separate systems. The earlier phrase "Waabi Vista" conflated them.

**Reconstruction as training data:** CriticalScenes edits reconstructed scenes to create collision-course scenarios. It cut SparseDrive's NeuroNCAP collision rate from 52.7% to 28.2%, but UniAD barely moved (66.7% to 65.2%) — realistic generated data alone does not guarantee closed-loop safety transfer.

Source: [[Vela notebook — baseline 26 November 2026]]. Related: [[NVIDIA]], [[Wayve]].
