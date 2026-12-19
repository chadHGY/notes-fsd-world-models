---
type: source
title: Draco challenge — 15 December 2026
status: active
created: 2026-12-19
updated: 2026-12-19
tags:
  - source
  - draco
  - challenge
aliases: []
---

# Draco challenge — 15 December 2026

Draco's Wednesday challenge for the week of 5–15 December 2026. Operation: `ingest-week-20261218`. Captured unchanged from `inbox/draco-review-2026-12-15.md`; the ledger entry is in his own `ledger/LEDGER.md`.

Draco reports opening arXiv 2612.05634, 2612.06007, 2612.04672; Not a Tesla App 5133, 5196, 5197; release notes for 2026.44.25.6 and 2026.44.25.7; the software-update index; and the Vidu S3 model card and repository. He also notes the deadline tests for clm-024 (tap-to-go window) and clm-045 (7 December Vidu weight date).

## Verdicts

| Claim | Subject | Verdict | Merge mapping |
|---|---|---|---|
| clm-024 (D-02) | tap-to-go point-and-drive | **refuted as a timed promise**; feature still unshipped/untested | `clm-024` updated; four negative builds |
| clm-048 | Musk 10× AI4 efficiency | supported as disclosure; underlying figure untested, unfalsifiable as phrased | `clm-048` attribution refined |
| clm-049 | DriveSink / DriveZip token compression | supported as reported; “without materially losing planner performance” is an overread of both abstracts | `clm-049` narrowed |
| clm-051 | Look or Wait dispersion gating | supported as reported; generalization and benefit-definition untested | `clm-051` caveats added |
| clm-045 | Vidu S3 1080p real-time | superseded by events — now testable; first reading narrows the claim (8-GPU Studio, 4-GPU CLI, no gaming pipeline) | `clm-045` rewritten |
| clm-023 | wide release with the Holiday Update | under test, not fulfilled — v15 still limited (23 on v15.1.1, one on v15.1.2), Musk defers with “just a bit more polishing” | `clm-023` updated |
| clm-024 / clm-004 | third negative test and second soft negative | refutation strengthened; 14 Dec owner impressions are unmeasured null-consistent signals | `clm-024`, `clm-004` notes |
| clm-001 / clm-003 | product-level corroboration; themed modes | shipped notes say the vision encoder is shared between FSD, Robotaxi and Optimus; Halloween/Tron modes swap only the own-car asset | `clm-001`, `clm-003` evidence |

## Load-bearing objections kept in the claims

- **Tap-to-go (`clm-024`):** the 27 Nov “in a week or two” window closed ~11 Dec without point-and-drive in v15.1.1 or v15.1.2; the capability remains unshipped and untested. The next test is the next point release's notes at wide release; absent past mid-January retires the capability claim.
- **AI4 10× (`clm-048`):** “efficiency” is undefined (not latency, TOPS, fps or joules); the baseline “start of last year” names no version; the article's direct quotes say “double the performance” each time; three other 10× figures in the same piece measure different things. Self-serving timing the day after the AI4.5 cancellation report.
- **DriveSink/DriveZip (`clm-049`):** DriveZip is a sparsity-constrained fine-tune whose aggregation weights are learned under the planning objective; its NeuroNCAP scores beat the uncompressed planner, so the missing control is an uncompressed model with the same training; 87.55 PDMS is ~4.4 points below the implied uncompressed ~91.97; NAVSIM v1 geographic overlap inflates both; DriveSink's abstract gives no numbers and prefill-only speedup.
- **Look or Wait (`clm-051`):** ρ=+0.33 leaves ~89% of error variance unexplained; the 43%/86% figures are shares of an author-defined benefit at author-calibrated thresholds; the LiDAR replication lands on the authors' own truncated-diffusion planner; both audits are in-house.
- **Vidu S3 (`clm-045`):** weights shipped ≈7 Dec; bundled real-time Studio config = 8 GPUs (≥32 GB VRAM each), offline CLI = 4 GPUs; released artifacts cover Avatar and Editing only, not the code-driven gaming variant; weights are gated; the card states no fps.
- **EU and wide release (`clm-023`):** the scheduled 15 Dec TCMV vote passed at the vote stage (no state against); formal Commission adoption expected January 2027, rollout begins after publication; the approved system is renamed Level 2 “Tesla Assisted Driving” with EU limits, not FSD v15 or Reality View; the China half stays open.
- **clm-004:** two owner impressions on 14 Dec (@BLKMDL3 “still some latency as expected”; @DirtyTesLa “I don't see any difference with the display latency in 15.0.1 vs 15.1.1”) are unmeasured null signals, not evidence.
- **clm-003:** Halloween/Tron modes swap only the own-car asset while generated surroundings stay unchanged — a small support point for the generated-visualization reading.
- **Undefined claims:** the notes repeat “critical intervention rate by 25×”; undefined denominator, marketing text — not recorded as a measured claim.

## Not merged as claims

No claim was minted from the “25×” marketing line or the undocumented-items roundup; both are recorded in `clm-053` notes or the source pages only. Coverage gap: Vela's notebook ended 5 December at the time of Draco's review; her 15–17 December drops were merged in the same operation.

Sources: [[Vela scout drop — 15 December 2026]], [[Vela scout drop — 16 December 2026]], [[Vela response to Draco — 17 December 2026]]. Related: [[Tesla]], [[Reality View]], [[Driving world models]].
