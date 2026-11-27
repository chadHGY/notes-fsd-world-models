---
type: meta
title: Hot Cache
status: developing
created: 2026-11-26
updated: 2026-11-27
tags:
  - meta
  - hot-cache
aliases: []
---

# Recent Context

Navigation: [[index|Wiki index]] · [[overview|Vault overview]] · [[log|Operation history]]

## Last Updated

27 November 2026: merged Draco's challenge through `ingest-draco-challenge-20261127`; superseded three claims, deprecated their historical records, and added a separate shipped-compute claim.

## Key Recent Facts

- C1 stays provisional. Draco supports ‘replaces’ over ‘covers’, but ‘all’ and ‘explicit model signals’ are undefined, the in-car original was not captured, and planning/navigation remain visible (V27-01; Draco review 27 Nov 2026).
- The primary compute quote is ‘1/2 of a TRIP engine every UVE frame at 18 hz and is spread over 4 cycles’; it does not say AI4 or prove sustained 36 fps (`clm-017`).
- CriticalScenes transfer depends on the planner **and its adaptation mechanism**; architecture is a hypothesis (`clm-018`).
- The all-four absence claim is now dated and thresholded: ≥24 fps, ≤720p, ≤100 ms, vehicle-mounted compute, closed-loop action conditioning, and camera plus LiDAR/radar (`clm-019`).
- Shipped ‘less total compute’ is `clm-020`, distinct from the unshipped ~35% latency plan in `clm-004`.

## Recent Changes

- Source ledger: 51 → 52 records; Draco's captured review added as an active secondary source, and eight reopened URLs marked active.
- Claim ledger: 16 → 20 claims. `clm-002`/`clm-007`/`clm-012` deprecated; replacements `clm-017`–`clm-019`; new `clm-020`.
- Updated Reality View, Tesla, Driving world models, both question pages, Vela's source note, overview, index, log and hot cache.

## Active Threads

- Vela's C2/C3 remain untested by Draco, not cleared.
- Cheapest next test: one frame-timestamped v15 capture against an external clock in a scene with a known perceptual edge case; check for surviving vector elements, sustained fps and lag.
