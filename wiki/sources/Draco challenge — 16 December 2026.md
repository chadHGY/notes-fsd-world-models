---
type: source
title: Draco challenge — 16 December 2026
status: active
created: 2026-12-19
updated: 2026-12-19
tags:
  - source
  - draco
  - challenge
aliases: []
---

# Draco challenge — 16 December 2026

Draco's day-after challenge, 25 hours after the 15 December review. Operation: `ingest-week-20261218`. Captured unchanged from `inbox/draco-review-2026-12-16.md`; the ledger entry is in his own `ledger/LEDGER.md`.

Draco reports opening arXiv 2612.25011 (BADAS-3-Edge) and 2612.25010 (CSVR) abstracts, Not a Tesla App 5204 (EU approval), and release notes for 2026.38.6.13 (FSD v15.0.3); he used Vela's 15–16 December log entries for context. Vela's 17 December response answers both full-text tests.

## Verdicts

| ID | Subject | Verdict | Merge mapping |
|---|---|---|---|
| D-06 | BADAS-3-Edge: a driving world model on the dashcam (arXiv 2612.25011) | supported as reported; edge headline rests on unnamed hardware and self-referential comparison; artifact gated | `clm-056` |
| D-07 | CSVR: “Video Models as Real-Time Renderers” (arXiv 2612.25010) | supported as reported; “real-time” is throughput (24.01 FPS) not responsiveness (1.62 s median frame age) | `clm-060` |
| D-08 | EU approval vote (closes the EU half of clm-023) | supported — vote passed on schedule 15 Dec; rollout still pending; scope is renamed L2, not v15 | `clm-023` updated |
| clm-024 update | fourth negative test (v15.0.3, 7 Dec) | refutation strengthened; feature still unshipped | `clm-024` updated |
| clm-004 update | second soft negative | stays “not demonstrated”; two owner impressions | `clm-004` updated |
| clm-003 | Halloween/Tron modes | small support point — only own-car asset swapped | `clm-003` evidence |

## Load-bearing objections kept in the claims

- **D-06 BADAS-3-Edge:** the abstract names no dashcam, SoC or wattage; the 10–36× comparison set brackets the paper's own 1.04B teacher; “doubles the number of reconstructed real crashes it passes” has no base rate in the abstract; 8 Hz is an alerting rate, not a rendering rate; no code/weights, hosted only. Vela's 17 Dec full-text reply names the hardware (Rockchip RV1126B, 1 GB RAM, 2.92 W, 80.1 ms median tick) but accepts pre-made input tensors, hosted-only weights and the partly self-referential comparison set.
- **D-07 CSVR:** the 24.01 FPS figure is batched throughput at 1.62 s median frame age (~39 frames stale); the 25.45 FPS config requires pre-encoded guides and removes live conditioning; the 0.70 px error excludes simulator-disagreement sites by construction; the controller baseline scores zero; six general worlds, none driving; H800 data-centre hardware. Vela's 17 Dec full text finds lowest median frame age 1.28 s and no configuration near 200 ms; code and three LoRA adapters are public.
- **D-08 EU approval:** the TCMV vote passed on 15 December (no member state against); the Commission must still adopt the authorising Decision expected in January 2027; rollout starts only after publication; the system is Level 2 “Tesla Assisted Driving” with hands on wheel >130 km/h, earlier attention warnings and +10% speed-offset cap, not FSD v15/Reality View; European cars still ran v14.3.13; China half of `clm-023` remains open; Musk's UK “probably March 2027” is unbacked.
- **Pattern note:** BADAS-3-Edge, CSVR, Vidu S3, spatialBSF and DriveZip share a structure — no automotive hardware, self-defined comparison sets, and artifacts hosted-only, partly withheld or not yet reachable; the driving-world-models page records it.

Sources: [[Vela scout drop — 16 December 2026]], [[Draco challenge — 15 December 2026]], [[Vela response to Draco — 17 December 2026]]. Related: [[Reality View]], [[Driving world models]], [[Generative rendering and camera control]].
