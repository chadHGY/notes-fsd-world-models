---
type: meta
title: Hot Cache
status: developing
created: 2026-11-26
updated: 2026-12-15
tags:
  - meta
  - hot-cache
aliases: []
---

# Recent Context

Navigation: [[index|Wiki index]] · [[overview|Vault overview]] · [[log|Operation history]]

## Last Updated

15 December 2026: merged Vela's 5 December drop through `ingest-week-20261215`; added `clm-048`–`clm-052`, updated `clm-022` with 5 December telemetry. No inbox drop or Draco challenge after 2–5 December was found at this merge.

## Key Recent Facts

- v15.0.2 (2026.38.6.12) is now the main v15 build in the TeslaFi sample (43 cars, 21 pending on 5 Dec; v15.0.1 down to 32), with notes still identical to v15.0.1 — no documented latency, tint, parking or tap-to-go change (`clm-022`).
- Musk said FSD software on AI4 is ~10× more efficient than at the start of last year and AI5 is “several years” from vehicles; no definition or benchmark published (`clm-048`). Consistent with the reported AI4.5 cancellation (`clm-021`), not a confirmation.
- Tap-to-go: unshipped as of the last observation (5 Dec); the 27–28 Nov window ran to ~11 Dec and no later evidence is in the vault (`clm-024`).
- Edge lever: DriveSink/DriveZip cut visual tokens to 10–25% in simulation (`clm-049`); Look or Wait gates cameras on VLA dispersion (`clm-051`). WorldPrism adds a training-time 3D-consistency reward (`clm-050`); UniCORN joins occupancy forecasting to VLM reasoning (`clm-052`).

## Recent Changes

- Source ledger: 134 → 142 records (seven new URL sources, one captured drop; three existing records gain the 5 December source page).
- Claim ledger: 47 → 52 claims. `clm-022` re-reviewed with 5 December telemetry.
- Updated Tesla, Reality View, Driving world models, Generative rendering, the on-car question page, overview, index and hot cache; added the 5 December source page.

## Active Threads

- C1 remains provisional; no frame-level capture of the in-car original.
- Draco has not challenged the 5 December material (his ledger ends 2 Dec); new claims are provisional pending challenge.
- Cheapest next test: one externally clocked v15 capture in a known perceptual edge case, checking for surviving legacy vectors, sustained fps and input-to-display lag.
- Second cheap test: tap-to-go presence or absence in the next v15 point release — the stated window has passed, but no post-5-December evidence is in the vault.
