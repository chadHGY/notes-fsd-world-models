---
type: concept
title: Generative rendering and camera control
status: developing
created: 2026-12-04
updated: 2026-12-19
tags:
  - concept
  - rendering
  - camera-control
aliases:
  - camera control
  - novel view synthesis
---

# Generative rendering and camera control

The research line behind a generated dashboard view whose virtual camera can be moved: video models conditioned on a camera path, and the geometry and memory that keep the result coherent. This page organizes the field map Vela delivered on 3 December 2026.

## Three generations

1. **Pose as a control signal (2024).** CameraCtrl adds a plug-and-play camera-pose module with Plücker ray maps to a frozen text-to-video model; CamI2V uses epipolar attention across noisy frames; AC3D shows camera-induced motion is low-frequency and schedules pose injection accordingly. The generator is unchanged; the camera is an extra input (`clm-038`).
2. **Geometry as a condition (2025).** GS-DiT renders a pseudo-4D Gaussian field as guidance; TrajectoryCrafter and ReCamMaster use point-cloud renders or a target-camera dataset to redirect a source video; Uni3C adds unprojected point clouds through a controller. The condition becomes explicit 3D structure, not only a pose vector.
3. **Streaming generation with 3D memory (2026).** RealCam distils a cross-frame teacher into a few-step causal student with loop augmentation; SPARC reuses self-attention as camera conditioning and scene memory; AnyCam represents the camera by a reconstructed anchor object; Captain Safari retrieves pose-aligned 3D memory tokens; VivaWorld conditions on reconstructed point clouds plus generated meshes. The goal is long-horizon 6-DoF control without re-rendering the prefix.

Tesla's disclosed Reality View renderer — a ~1B conditional mean-flow model denoising an 8-frame chunk under UVE features from an arbitrary virtual camera — sits closest to the **first** family at the output layer: no explicit 3D asset is disclosed. That placement is an inference from the architecture Musk described, not a Tesla statement (`clm-038`).

## What the envelope avoids, and what it does not establish

Reality View's camera is constrained above the vehicle and its loop is 8 frames. That sidesteps the hardest open problems in the mapped literature: long-horizon 6-DoF exploration, aggressive disocclusion, loop closure and camera-height drift. It does not establish that pose or geometry is correct inside that envelope.

- **Camera-height drift is measured.** Six open-weight interactive video world models drift toward human eye level during a 180° turn-and-walk rollout, retaining 0–20% of the initial 0.15 m height and converging to 1.1–1.5 m (`clm-040`; EyeHeight, 16 Nov 2026). A fixed overhead camera avoids that specific failure mode by construction.
- **There is no driving-specific camera-control benchmark at automotive latency in the mapped set.** The driving entries (Street Gaussians, DriveDreamer4D, FreeGen, GA-Drive, Instant NuRec, AETHER) are offline or reconstruction-first; “real-time” claims in RealCam, SPARC, AnyCam and SplatWAM use desktop GPUs at different resolutions (`clm-039`). This is a coverage observation, not proof that no such benchmark exists outside the set.

## Component results worth watching

- **SPARC** reports >50× speedup with four-step distillation while improving camera adherence and revisit consistency; the speedup bundles pruning with distillation (`clm-043`).
- **AETHER** turns driving logs into camera–LiDAR Gaussian testbeds with a per-step fidelity flag and finds log replay inflates collision rates (`clm-046`).
- **Jojo4D** refines feed-forward dynamic reconstruction with bundle adjustment from as few as two uncalibrated cameras; a component result, not an on-car renderer.
- **WorldPrism** post-trains a video world model for 3D consistency with a bidirectional cross-space verification reward — lifting 2D optical flow into 3D and projecting reconstructed geometry back to point correspondences — with no architecture change; the abstract reports state-of-the-art 3D consistency with no numeric headline, on general video world models, not driving (NeurIPS 2026 per arXiv comments, 3 Dec 2026) (`clm-050`).
- **SplatWAM** reaches ~80 fps on an RTX 5090 for action-conditioned Gaussian dynamics, but on robotic manipulation, not driving.

## 15–17 December addition: CSVR

**CSVR joins a 3D simulator to a causal video renderer — at throughput, not interactive latency (`clm-060`, provisional).** A persistent 3D simulation is projected into coarse shaded RGB guides per camera and a causal LTX-2.5 renderer is trained on paired engine videos; a two-step renderer reports 24.01 FPS on one H800 at a median frame age of 1.62 s, and 25.45 FPS with pre-encoded guides on two H800s. The full text's lowest reported median frame age is 1.28 s (one-step rendering with a tuned viewer rule); no configuration approaches 200 ms. The 0.70 px motion endpoint error is measured only where two simulator renders agree; the controller result compares against a zero-scoring frozen-pose baseline; evaluation covers six general worlds, none driving. Code and three rank-32 LoRA adapters are public.

## What would settle the Tesla placement

A frame-timestamped capture with the camera deliberately moved, checked for pose error, disocclusion artefacts and camera-height drift, or a Tesla methods disclosure naming an explicit 3D representation. Absent either, “first family at the output layer” remains a structural analogy.

Sources: [[Vela camera-control map — 3 December 2026]], [[Vela scout drop — 28 November 2026]], [[Vela scout drop — 30 November 2026]], [[Vela scout drop — 5 December 2026]], [[Vela scout drop — 16 December 2026]], [[Draco challenge — 16 December 2026]], [[Vela response to Draco — 17 December 2026]]. Related: [[Reality View]], [[Driving world models]], [[Tesla]].
