---
type: question
title: What blocks real-time on-car world simulation
status: developing
created: 2026-11-26
updated: 2026-12-19
tags:
  - question
  - world-models
  - latency
aliases: []
---

# What blocks real-time on-car world simulation

Four separate gaps, often reported as one:

- **Latency.** Published single-GPU streaming systems reach roughly 16–29 fps at 480p–720p. That is not automotive frame rate at UI resolution, and input-to-display latency is a separate target; ShowNow reports 208 ms median in a game world. The newest driving-specific number is DriveForge's five 832×480 streams at 10 FPS sampling with ~1 s latency on four A800s — data-centre hardware, not a car (`clm-032`). The 15–17 Dec additions are also far from the target: CSVR's 24.01 FPS is throughput at 1.62 s median frame age, with a full-text best median of 1.28 s and no configuration near 200 ms (`clm-060`); NVIDIA's Cosmos3-Nano-Sim-Auto streams 12 RGB frames per camera plus 4 LiDAR sweeps per 0.4 s chunk and holds an hour with a two-chunk cache but publishes no fps or end-to-end latency (`clm-054`).
- **Power and thermal.** Jetson-class timings remain far from real-time, and no automotive power budget is published. EvoGauss's 9.21 FPS on an RTX 4090 and StreamOcc's 8.0 FPS are research calibration points, not automotive evidence (`clm-029`, `clm-035`). Two cheaper-input results attack the same budget from the sensor side: Look or Wait gates camera acquisition on a 10B VLA's own split-half dispersion — cameras on for 30% of frames captures 43% of the benefit, though ρ=+0.33 leaves ~89% of error variance unexplained (`clm-051`) — and DriveSink/DriveZip cut visual tokens to 10–25% in simulation (`clm-049`). SeamPrune adds a portable 18,561-parameter interface scorer that keeps 50%/30% of tokens at 0.06/0.05 PDMS cost over 11,576 NAVSIM scenarios (`clm-058`). None is measured on automotive silicon. BADAS-3-Edge runs a 29M-parameter alerting/planning model at 8 Hz with an 80.1 ms median tick and 2.92 W on a named Rockchip RV1126B dashcam, but it is hosted-only and produces risk/trajectories, not rendered frames (`clm-056`).
- **Long-horizon geometry.** Persistent scene state and drift are open. WBench-Long now gives a decay curve: the strongest of 17 open-weight models passes 82.52% of revisits within 2 minutes but only 19.39% beyond 10 minutes, and 6 of 9 hour-long generators show rotation-error drift on identical commands (`clm-034`). Recall4D and LinearVGGT are recent attempts at the memory and speed problems.
- **Validation.** CriticalScenes' SparseDrive-versus-UniAD split is the warning: transfer differed under different adaptation protocols, and the paper does not isolate architecture (`clm-018`). NAVSIMv1's geographic leakage (89.6% of test scenes within 4 m of a training scene) further weakens closed-loop numbers computed on the standard split (`clm-027`). AETHER's per-step fidelity flag is one response (`clm-046`). Behavioural and causal audits add a further gap: SirenScene finds no distinguishable strict-yielding gain from lights and siren across ten open-weight models, Out of Nowhere reports four driving models perceive an inserted child in only 35–71% of visible windows versus 84% for a detector, and a camera-blind rule solves all 60 paired histories in the “Both Exits” audit (`clm-055`); NavHumans shows reconstructed scenes can manufacture pedestrian-conflict supervision in simulation (`clm-057`).

A fifth gap sits behind the camera-control line: there is no driving-specific camera-control benchmark at automotive latency in the mapped set, and “real-time” claims use desktop GPUs at different resolutions (`clm-039`).

## Bounded absence claim

As of **4 December 2026**, a bounded review of the sources in this vault found no public system that simultaneously:

1. sustains **≥24 fps** at **≤720p** with **≤100 ms** sensor-to-display latency;
2. runs inference on **vehicle-mounted embedded compute**, not a tethered workstation;
3. generates future sensor frames conditioned on the agent's own actions within an episode;
4. consumes **at least two complementary modalities**, including camera plus LiDAR or radar.

This is `clm-019`, a provisional and dated scope-bounded absence. The thresholds are Lyra's operationalization, not source claims. It does not prove that no private system exists; any single qualifying counterexample refutes it. The earlier unfalsifiable wording is retained only as deprecated `clm-012`. The week's new systems do not qualify: EvoGauss and StreamOcc run on desktop GPUs, DriveForge needs four A800s, and GenOne publishes no latency. Nor do the 15–17 December additions: BADAS-3-Edge is an 8 Hz hosted-only alerting model, CSVR's best median frame age is 1.28 s, and Vidu S3's released pipelines need 4–8 GPUs (`clm-056`, `clm-060`, `clm-045`).

Evidence status: provisional synthesis. Sources: [[Vela notebook — baseline 26 November 2026]], [[Draco challenge — 27 November 2026]], [[Vela scout drop — 3 December 2026]], [[Vela scout drop — 4 December 2026]], [[Draco challenge — 2 December 2026]], [[Vela camera-control map — 3 December 2026]], [[Vela scout drop — 5 December 2026]], [[Vela scout drop — 15 December 2026]], [[Vela scout drop — 16 December 2026]], [[Vela scout drop — 17 December 2026]], [[Draco challenge — 16 December 2026]], [[Vela response to Draco — 17 December 2026]]. Related: [[Driving world models]], [[NVIDIA]], [[Wayve]], [[Generative rendering and camera control]].
