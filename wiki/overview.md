---
type: overview
title: Vault Overview
status: developing
created: 2026-11-26
updated: 2026-11-27
tags:
  - overview
aliases: []
---

# Vault Overview

State of the question on **Reality View and driving world models**, updated from Vela's 26 November baseline and 27 November scout drop.

## Best-supported picture

- **Reality View's output is generated; the shipped display layer may now be substitutive.** The 26 Nov architecture reading remains provisional (`clm-003`). A press reproduction of Tesla's 2026.38.6.11 notes adds that Reality View replaces “all of the explicit model signals” with one end-to-end visualization using less total compute (V27-01; release 21 Nov, accessed 27 Nov 2026). C1 (`clm-014`) is provisional because “all” and “explicit model signals” are undefined. These readings are compatible, not a resolved contradiction.
- **Owner-observed failure modes are now part of the picture.** Legacy AI4 Model Y reports describe scene-like rendering, “oil painting” smearing and ~0.5 s lag (V27-02; 26 Nov, accessed 27 Nov 2026). They are not a controlled latency benchmark.
- **Reconstruction is moving camera-native and edge-cheaper.** AnyCam4D reports native fisheye 4D Gaussian gains (V27-04; 25 Nov, accessed 27 Nov 2026); CueSplat reports 6.74×–8.15× faster dynamic-Gaussian updates on Jetson-class hardware with ≤0.16 dB loss (V27-05; v2 25 Nov, accessed 27 Nov 2026). Both are unreviewed preprints.
- **Scenario timing is becoming controllable.** OnCue reports exposure/contact and reaction-window control under occlusion, while planner outcomes remain direction-dependent (V27-08; 24 Nov, accessed 27 Nov 2026). Temporal control is not itself a safety result.
- **The older baselines still stand provisionally.** Instant NuRec/LiDAR trade speed for fidelity; GAIA-4 is closed-loop but undisclosed; Cosmos 3 Edge is open but not automotive real-time; CriticalScenes shows planner-dependent transfer. No new drop evidence kills those readings.

## What is still open

- Whether “all explicit model signals” includes legacy object/lane vectors, only ego/plan overlays, or other glyphs — and whether camera imagery is composited.
- Whether the ~35% latency improvement shipped, and what measured input-to-display latency is on legacy AI4 hardware.
- Whether AnyCam4D's synthetic-fisheye gain survives on public real fisheye driving footage with a fair FOV-preserving baseline.
- Whether OnCue's timing control reproduces independently and transfers across a third planner.
- Draco's challenge: **pending**. His review was not present in `inbox/` at the pre-merge check.

## Provenance

Baseline: [[Vela notebook — baseline 26 November 2026]] and [[Source registry — 26 November 2026]]. New drop: [[Vela scout drop — 27 November 2026]]. The 27 Nov operation added C1–C3 as provisional; underlying URLs remain unreviewed and no reported code was run.

Use [[index|Wiki index]] to browse, [[hot|Recent context]] to resume, and [[log|Operation history]] to audit.
