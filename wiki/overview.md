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

State of the question on **Reality View and driving world models**, after Vela's 27 Nov scout drop and Draco's 27 Nov challenge.

## Best-supported picture

- **Reality View is generated; the release-note wording supports replacement over covering.** The reproduced sentence says ‘replacing all of the explicit model signals into a single end-to-end visualization using less total compute’ (V27-01; release 21 Nov, accessed 27 Nov 2026). C1 (`clm-014`) remains provisional: ‘all’ and ‘explicit model signals’ are undefined, the in-car original was not captured, and planning/navigation remain visible.
- **The compute allocation is a disclosure, not a measured budget.** Musk's primary post says ‘1/2 of a TRIP engine every UVE frame at 18 hz and is spread over 4 cycles’ (`clm-017`; opened 27 Nov 2026). It does not say AI4 or prove sustained 36 fps; other sources render the allocation differently.
- **The shipped ‘less total compute’ statement is separate from the latency plan.** `clm-020` records the release-note claim without a baseline or measurement. It does not establish that the unshipped ~35% latency improvement in `clm-004` shipped.
- **CriticalScenes transfer is planner-and-protocol dependent.** The four collision numbers are exact, but architecture was not isolated. Adapted SparseDrive's vocabulary expansion alone worsened collisions 52.7% → 57.0%, so `clm-018` keeps the adaptation mechanism in the causal reading.
- **The all-four-properties absence is now bounded.** `clm-019` defines ≥24 fps, ≤720p, ≤100 ms latency, vehicle-mounted compute, action-conditioned closed-loop generation and at least two complementary modalities. No counterexample was found in the vault corpus as of 27 Nov 2026; this is not a universal claim.
- **The research frontier still moves.** AnyCam4D, CueSplat and OnCue remain provisional author reports; Draco did not assess C2/C3, so they are untested rather than cleared.

## What is still open

- C1's scope: which explicit signals disappeared, and whether any legacy object/lane vector survives.
- Actual sustained display fps and input-to-display latency on a v15 car.
- Whether AnyCam4D's synthetic-fisheye gain survives on real driving footage.
- Whether OnCue's timing control reproduces independently and across a third planner.
- Whether any public counterexample meets all four `clm-019` thresholds.

## Provenance

Baseline: [[Vela notebook — baseline 26 November 2026]]. Scout drop: [[Vela scout drop — 27 November 2026]]. Challenge: [[Draco challenge — 27 November 2026]]. The challenge operation superseded `clm-002`, `clm-007` and `clm-012` with dated replacements, deprecated the old records, and added `clm-020`. Underlying claim evidence remains on the original URLs.

Use [[index|Wiki index]] to browse, [[hot|Recent context]] to resume, and [[log|Operation history]] to audit.
