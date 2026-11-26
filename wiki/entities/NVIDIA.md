---
type: entity
title: NVIDIA
status: developing
created: 2026-11-26
updated: 2026-11-26
tags:
  - entity
  - hardware
  - reconstruction
aliases: []
---

# NVIDIA

Supplies reconstruction, world-model, and edge hardware for driving:

- **Instant NuRec** — feed-forward multi-camera reconstruction into layered 3D Gaussian assets. A 10–20 s driving scene is reconstructed in about 1.5 s, with +2.01 dB Waymo PSNR over the strongest evaluated baseline.
- **Instant LiDAR** — extends the same idea to LiDAR scans: 66 s per Waymo scene and 127 s per Physical AI scene, about 70× and 46× faster than NuRec, but with lower geometric fidelity than the best per-scene methods.
- **Cosmos 3 Edge** — an open 4B omni-model with a 2B Nemotron reasoner, released July 2026 and updated August 2026, with Jetson deployment. Its model card reports 189 frames at 480p in 137.5 s on Jetson AGX Thor and 27.64 s on H100; that is not automotive real-time.

Source: [[Vela notebook — baseline 26 November 2026]]. Related: [[Driving world models]].
