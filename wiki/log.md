---
type: meta
title: Wiki Log
status: evergreen
created: 2026-11-26
updated: 2026-12-04
tags:
  - meta
  - log
aliases: []
---

# Wiki Log

Newest completed operations appear first.

Navigation: [[index|Wiki index]] · [[overview|Vault overview]] · [[hot|Recent context]]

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
