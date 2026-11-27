---
type: concept
title: Driving world models
status: developing
created: 2026-11-26
updated: 2026-11-27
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

No counterexample meeting the vault's dated thresholds was found in the bounded review as of 27 Nov 2026 (`clm-019`): at least 24 fps at ≤720p and ≤100 ms sensor-to-display latency, vehicle-mounted embedded compute, action-conditioned closed-loop sensor generation, and at least two complementary modalities including camera plus LiDAR or radar. This is a scoped absence, not a universal claim. See [[What blocks real-time on-car world simulation]].

**Naming trap:** Vista (NeurIPS 2024) is a driving world model; Waabi World is Waabi's closed-loop simulator. They are separate systems. The earlier phrase "Waabi Vista" conflated them.

**Reconstruction as training data:** CriticalScenes edits reconstructed scenes to create collision-course scenarios. It cut SparseDrive's NeuroNCAP collision rate from 52.7% to 28.2%, but UniAD barely moved (66.7% to 65.2%). The repaired reading (`clm-018`) is that transfer differed between these two planners under different adaptation protocols: effectiveness depends on the planner **and its adaptation mechanism**, while architecture remains a hypothesis. SparseDrive's anchor vocabulary expanded from 18 to 27; vocabulary expansion alone worsened collisions from 52.7% to 57.0% (Draco review of the paper, 27 Nov 2026).

## 27 November frontier additions

- **Camera-native 4D reconstruction (C2 / `clm-015`, provisional).** AnyCam4D trains native 4D Gaussians on original fisheye/wide-angle footage with ray-based rasterization. It reports +3.0–8.1 dB PSNR on a synthetic 170° fisheye camera over undistort-then-project pipelines, at about standard projection's per-step cost (V27-04; 25 Nov 2026, accessed 27 Nov 2026). The headline is author-reported and synthetic; real-driving transfer is not established.
- **Cheaper dynamic updates at the edge.** CueSplat reports 6.74× speedup on Jetson AGX Orin and 8.15× on Orin NX across four 4DGS methods, with ≤0.16 dB PSNR loss (V27-05; v2 25 Nov 2026, accessed 27 Nov 2026). This is a promising edge-inference direction, not an on-car automotive qualification.
- **Temporal control for occlusion tests (C3 / `clm-016`, provisional).** OnCue reports requested exposure/contact timing within ±0.2 s for 90.1–96.6% of valid trajectories and a 92.8% reaction-window match versus ≤42.1% for adapted adversarial generators. It changes closed-loop planner outcomes, but the direction depends on the planner (V27-08; 24 Nov 2026, accessed 27 Nov 2026). Timing control is not itself a safety gain.
- **Also logged, no canonical claim.** Embodied-VGGT reports long-sequence geometry gains (V27-06); GeoTex reports a compact 2.33M-parameter occupancy forecaster (V27-07); Neural Rendering Compiler reports model-specific controllability gains (V27-09). All were accessed 27 Nov 2026 and remain unreviewed author reports.

Sources: [[Vela scout drop — 27 November 2026]], [[Draco challenge — 27 November 2026]]; baseline [[Vela notebook — baseline 26 November 2026]]. Related: [[NVIDIA]], [[Wayve]], [[Reality View]].
