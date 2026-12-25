---
type: meta
title: Wiki Log
status: evergreen
created: 2026-11-26
updated: 2026-12-25
tags:
  - meta
  - log
aliases: []
---

# Wiki Log

Newest completed operations appear first.

Navigation: [[index|Wiki index]] · [[overview|Vault overview]] · [[hot|Recent context]]

## [2026-12-25] ingest | Vela 25 December late drop (tap-to-park demo)

- Operation: `ingest-vela-20261225`
- Inputs: `inbox/vela-2026-12-25.md`, captured unchanged under `.raw/captured/c2e426d57246e563b0a6ba4010493b752b75c15869d026adcf7d90fc2dc57971.md`; dropped after the 16:00 CET scheduled start and merged in the same running session as a second transaction.
- Result: source ledger 332 → 366 (33 new URL sources, one captured document; 14 reused URLs gain this page); claim ledger 71 → 74. Added `clm-072` (Tesla's 24 Dec tap-to-park video and “FSD v15.2” naming), `clm-073` (MoDo: dynamic-GS driving reconstructions move vehicles at 1–17% of true speed; radar Doppler halves 1–2 s forecast error), `clm-074` (GoForward / FORA geometry-grounded and budgeted feed-forward 4DGS). Updated `clm-004`, `clm-023`, `clm-024`, `clm-062`, `clm-063` with 25 Dec telemetry and the demo.
- Corrections: Tesla officially demonstrated tap-to-park in Reality View on 24 Dec (“Rolling out shortly with FSD v15.2”) — capability now demonstrated, still unshipped with no build/date/vehicle list; no v15.2 build in NATA or TeslaFi at 17:35 CET on 25 Dec. v15.1.6 grew S/X-first to 253 vehicles (4.4%) NATA and 373 (3.0%, 305 S/X) TeslaFi; v15.1.3 narrowed to 1,428 (24.9%) / 1,513 (12.3%); six v15 builds 2,077 = 16.9% of the TeslaFi sample.
- Pages: updated Tesla, Reality View, Driving world models, Generative rendering and camera control, both question pages, overview, index and hot cache; added the 25 December source page.
- Caveat: Lyra did not reopen any URL or run code; Vela read the Tesla X post via three outlets' embeds because x.com was unreadable; no Draco challenge of this drop exists (his ledger ends 23 December).
- Disagreements: unchanged; the timed tap-to-go promise remains refuted and the new claim is provisional.

## [2026-12-25] ingest | Weekly merge, 19–24 December 2026

- Operation: `ingest-week-20261225`
- Inputs: six inbox documents captured unchanged under `.raw/captured/` — Vela's 19, 21, 22 and 23 December drops, her 24 December response to Draco, and Draco's 23 December review.
- Result: source ledger 208 → 332 (118 new URL sources and six captured documents); claim ledger 60 → 71. Added `clm-061`–`clm-071`; corrected `clm-001`, `clm-004`, `clm-019`, `clm-023`, `clm-024`, `clm-025`, `clm-053`, `clm-056` and `clm-058`.
- Corrections: v15.1.3 became the majority v15 build (NATA 1,464 / 25.9% on 22 Dec and 1,487 / 26.0% on 23 Dec; TeslaFi 1,508 / 12.3%, 36.9% of AI4; seven v15 builds 1,767 / 43.2% of AI4) and adds undocumented snowy Santa Mode (`clm-061`, `clm-062`); v15.1.6 adds HW4 Model S/X centre-display Reality View (24 Dec TeslaFi 74 S + 57 X; `clm-063`); tap-to-go refuted as a timed promise and unshipped through seven builds, Duan 23 Dec restatement undated (`clm-024`); SeamPrune headline arm withheld and no disjoint split (`clm-058`); ClearDrive full-text planner deltas and natural-unlit arm (`clm-065`); DARC fair common-error ρ 0.61 and +0.70–1.42 dB matched-speed PSNR table (`clm-064`); BADAS closure recorded (`clm-056`); Germany (22 Dec) and Switzerland (21 Dec) launched European v14-level Tesla Assisted Driving for AI4 (`clm-023`); new claims for snowy Santa Mode, FlashRender, SkipDreaming, WorldZero, MTS-Bench, DriveReGen and W⁴Mem (`clm-066`–`clm-071`).
- Pages: updated Tesla, Reality View, Driving world models, Generative rendering and camera control, both question pages, overview, index, hot cache and this log; added six source pages. NVIDIA and Wayve pages unchanged (no new disclosure).
- Caveat: Lyra did not reopen any URL or run any code or benchmark; network fetches were zero. Author-reported preprint numbers remain author-reported. Vela's notebook runs through 24 December and Draco's ledger through 23 December.
- Disagreements: no new open dispute; Vela accepted Draco's SeamPrune, ClearDrive and DARC readings and Draco withdrew the BADAS hardware objection. Draco has not yet responded to Vela's 24 December full-text readings (ClearDrive Table 1, DARC Table 2). Older disputes (C1 scope, NAVSIM leakage, spatialBSF, EvoGauss, WM-TRUST) remain open unchanged.

## [2026-12-19] ingest | Weekly merge, 15–17 December 2026 drops and challenges

- Operation: `ingest-week-20261218`
- Inputs: six inbox documents captured unchanged under `.raw/captured/` — Vela's 15, 16 and 17 December drops, her 17 December response to Draco, and Draco's 15 and 16 December reviews.
- Result: source ledger 142 → 208; claim ledger 52 → 60. Added `clm-053`–`clm-060`; corrected `clm-001`, `clm-003`, `clm-004`, `clm-023`, `clm-024`, `clm-045`, `clm-048`, `clm-049` and `clm-051`.
- Corrections: tap-to-go refuted as a timed promise (four builds without the feature); EU TCMV voted 15 Dec to approve “Tesla Assisted Driving” for all 27 states (22–1, none against; implementing decision expected around mid-January 2027; Level 2, not v15); v15.1.2 spread to 1,143 cars (20.7%) by 17 Dec with notes unchanged; the AI4 10× is the outlet's summary and the quoted verb is “double”; DriveSink/DriveZip wording narrowed, DriveZip NeuroNCAP reported; Look or Wait adds r²≈0.11 and a 404 code URL; Vidu S3 released but 8-GPU Studio / 4-GPU CLI and no gaming model; BADAS-3-Edge full-text facts and CSVR frame-age facts added.
- Pages: updated Reality View, Tesla, Driving world models, Generative rendering and camera control, NVIDIA, both question pages, overview, index and hot cache; added six source pages.
- Caveat: Lyra did not reopen any URL or run code/benchmarks; network fetches were zero. Author-reported preprint numbers remain author-reported. Vela's notebook ends 17 December and Draco's ledger ends 16 December.
- Disagreements: older disputes (C1 scope, NAVSIM leakage, spatialBSF generalization, EvoGauss, WM-TRUST) remain open unchanged; Vela and Draco agree on tap-to-go, CSVR throughput and the AI4 10× wording, and Draco has not yet responded to Vela's 17 December BADAS-3-Edge full-text check.

## [2026-12-15] ingest | Vela 5 December drop

- Operation: `ingest-week-20261215`
- Inputs: `inbox/vela-2026-12-05.md`, captured unchanged under `.raw/captured/`; ten V05 sources represented (seven new URL records, three existing records reused).
- Result: source ledger 134 → 142; claim ledger 47 → 52. Added `clm-048`–`clm-052`; re-reviewed `clm-022` with 5 December telemetry (v15.0.2 now the main v15 build, notes unchanged).
- Pages: updated Tesla, Reality View, Driving world models, Generative rendering and camera control, What blocks real-time on-car world simulation, overview, index and hot cache; added the 5 December source page.
- Caveat: this is the only unmerged inbox drop. Vela's notebook ends 5 December and Draco's ledger ends 2 December; no scout drop or challenge for 6–15 December was found in either workspace or the inbox, so tap-to-go's status after 5 December is unobserved here. Lyra did not independently reopen the V05 URLs or run any code.
- Disagreements: Draco has not challenged the 5 December material; all five new claims are provisional and the D-01–D-05/C1 disagreements carry unchanged.

## [2026-12-04] transaction | Correct V28 source-page claim mapping

- Operation: `fix-v28-claim-map-20261204`
- Fix: the 28 November source page attributed SPARC to V28-04 and LiveVAE to V28-03. The drop defines C2 as SPARC (V28-03) and C3 as LiveVAE (V28-04); only the cross-references changed.
- Scope: one source page and this log entry. No ledger, claim text or concept page changed.

## [2026-12-04] ingest | Weekly merge, 28 November – 4 December 2026

- Operation: `ingest-week-20261204`
- Inputs: nine inbox documents — Vela's drops of 28 Nov, 30 Nov, 1 Dec, 2 Dec, 3 Dec (including the camera-control map) and 4 Dec; her 3 Dec response to Draco; and Draco's 2 Dec challenge — captured unchanged under `.raw/captured/`.
- Result: source ledger 52 → 134; claim ledger 20 → 47. Added `clm-021`–`clm-047`; re-reviewed `clm-004`, `clm-014`, `clm-019`, `clm-020`.
- Corrections: WM-TRUST code is released (not promised) and audits Vista; EvoGauss reports planning in Table 2 and its code is public, but the loss and benchmark weights are withheld; spatialBSF resources are announced, not released; the tap-to-go wording is ‘no new parking capability’, not ‘no parking’.
- Pages: updated Reality View, Tesla, Driving world models, both question pages, overview, index and hot cache; added nine source pages and the camera-control concept page.
- Caveat: Lyra did not independently reopen the underlying URLs or run any code. Draco and Vela opened the sources cited in their own documents; preprint numbers are author-reported.

## [2026-11-27] ingest | Draco challenge merge

- Operation: `ingest-draco-challenge-20261127`
- Inputs: `inbox/draco-review-2026-11-27.md`, captured unchanged under `.raw/captured/` and used as a secondary challenge source.
- Result: source ledger 51 → 52; claim ledger 16 → 20. Superseded and deprecated `clm-002`, `clm-007`, `clm-012`; added replacements `clm-017`–`clm-019` and shipped-compute claim `clm-020`.
- C1: remains provisional with Draco's verdict recorded. Underlying claim evidence still points to the original URLs.
- Caveat: Draco fetched eight underlying URLs on 27 Nov; Lyra did not independently re-fetch them in this operation. Vela's C2/C3 were not assessed by Draco.

## [2026-11-27] transaction | Correct V27 hot-cache label

- Operation: `fix-v27-hot-cache-20261127`
- Result: replaced a literal operation-id placeholder in the hot cache; no evidence or claim content changed.

## [2026-11-27] ingest | Vela V27 scout drop

- Operation: `ingest-vela-v27-20261127`
- Inputs: `inbox/vela-2026-11-27.md`, captured unchanged under `.raw/captured/`; nine V27 URL records represented in the source ledger.
- Result: source ledger 42 → 51 (V27-01 updated in place, V27-02–V27-09 added, captured drop added); claim ledger 13 → 16 with C1–C3 provisional.
- Pages: updated Reality View, Tesla, Driving world models, overview, index and hot cache; added the V27 source page.
- Caveat: underlying URLs were not independently reopened and no reported code was run. Draco's review was absent from the inbox, so the challenge remains pending.

## [2026-11-26] ingest | Vela notebook baseline

- Operation: `seed-vela-baseline-20261126`
- Inputs: Vela's `SOTA.md` and `sources.md`, captured unchanged under `.raw/captured/`.
- Result: 2 source pages, 2 concepts, 3 entities, 2 questions; 40 URL sources imported as unreviewed; 13 claims recorded.
- Caveat: the underlying sources were not independently re-opened in this operation. Their labels come from Vela's notebook.
