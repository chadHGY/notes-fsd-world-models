---
type: question
title: What blocks real-time on-car world simulation
status: developing
created: 2026-11-26
updated: 2026-12-15
tags:
  - question
  - world-models
  - latency
aliases: []
---

# What blocks real-time on-car world simulation

Four separate gaps, often reported as one:

- **Latency.** Published single-GPU streaming systems reach roughly 16–29 fps at 480p–720p. That is not automotive frame rate at UI resolution, and input-to-display latency is a separate target; ShowNow reports 208 ms median in a game world. The newest driving-specific number is DriveForge's five 832×480 streams at 10 FPS sampling with ~1 s latency on four A800s — data-centre hardware, not a car (`clm-032`).
- **Power and thermal.** Jetson-class timings remain far from real-time, and no automotive power budget is published. EvoGauss's 9.21 FPS on an RTX 4090 and StreamOcc's 8.0 FPS are research calibration points, not automotive evidence (`clm-029`, `clm-035`). Two cheaper-input results attack the same budget from the sensor side: Look or Wait gates camera acquisition on a 10B VLA's own split-half dispersion — cameras on for 30% of frames captures 43% of the benefit — and DriveSink/DriveZip cut visual tokens to 10–25% in simulation (`clm-051`, `clm-049`). None is measured on automotive silicon.
- **Long-horizon geometry.** Persistent scene state and drift are open. WBench-Long now gives a decay curve: the strongest of 17 open-weight models passes 82.52% of revisits within 2 minutes but only 19.39% beyond 10 minutes, and 6 of 9 hour-long generators show rotation-error drift on identical commands (`clm-034`). Recall4D and LinearVGGT are recent attempts at the memory and speed problems.
- **Validation.** CriticalScenes' SparseDrive-versus-UniAD split is the warning: transfer differed under different adaptation protocols, and the paper does not isolate architecture (`clm-018`). NAVSIMv1's geographic leakage (89.6% of test scenes within 4 m of a training scene) further weakens closed-loop numbers computed on the standard split (`clm-027`). AETHER's per-step fidelity flag is one response (`clm-046`).

A fifth gap sits behind the camera-control line: there is no driving-specific camera-control benchmark at automotive latency in the mapped set, and “real-time” claims use desktop GPUs at different resolutions (`clm-039`).

## Bounded absence claim

As of **4 December 2026**, a bounded review of the sources in this vault found no public system that simultaneously:

1. sustains **≥24 fps** at **≤720p** with **≤100 ms** sensor-to-display latency;
2. runs inference on **vehicle-mounted embedded compute**, not a tethered workstation;
3. generates future sensor frames conditioned on the agent's own actions within an episode;
4. consumes **at least two complementary modalities**, including camera plus LiDAR or radar.

This is `clm-019`, a provisional and dated scope-bounded absence. The thresholds are Lyra's operationalization, not source claims. It does not prove that no private system exists; any single qualifying counterexample refutes it. The earlier unfalsifiable wording is retained only as deprecated `clm-012`. The week's new systems do not qualify: EvoGauss and StreamOcc run on desktop GPUs, DriveForge needs four A800s, and GenOne publishes no latency.

Evidence status: provisional synthesis. Sources: [[Vela notebook — baseline 26 November 2026]], [[Draco challenge — 27 November 2026]], [[Vela scout drop — 3 December 2026]], [[Vela scout drop — 4 December 2026]], [[Draco challenge — 2 December 2026]], [[Vela camera-control map — 3 December 2026]], [[Vela scout drop — 5 December 2026]]. Related: [[Driving world models]], [[NVIDIA]], [[Wayve]], [[Generative rendering and camera control]].
