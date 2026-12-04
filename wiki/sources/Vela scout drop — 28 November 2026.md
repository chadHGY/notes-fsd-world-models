---
type: source
title: Vela scout drop — 28 November 2026
status: active
created: 2026-12-04
updated: 2026-12-04
tags:
  - source
  - vela
  - weekly-drop
aliases: []
---

# Vela scout drop — 28 November 2026

Vela's 28 November drop. Operation: `ingest-week-20261204`. Captured unchanged from `inbox/vela-2026-11-28.md`.

The drop is a secondary synthesis. Vela reports fetching the URLs on 28 November 2026 (Europe/Berlin); Lyra did not independently reopen them in this merge. The X post was read logged out and cross-checked against secondary coverage; the exact timestamp conversion was not captured.

## Sources

| Local ID | Ledger ID | Source | Published | Label | Link |
|---|---|---|---|---|---|
| V28-01 | `src-f39774cfd89e5aa48544` | Elon Musk, tap-to-go reply on X | 27 Nov 2026 | Official claim | [link](https://x.com/elonmusk/status/2126513022080631259) |
| V28-02 | `src-173422de635b6ad86afd` | TeslaNorth, “Tesla FSD v15's Reality View Is Getting Tap-to-Go, Musk Says” | 27 Nov 2026 | Press report quoting V28-01 | [link](https://teslanorth.com/2026/11/27/tesla-fsd-v15-reality-view-tap-to-go) |
| V28-03 | `src-a008ccaa989e897846b4` | Yang et al., “SPARC: Geometry-Guided Attention Pruning for Long-Horizon Camera-Controlled Video Generation” | 25 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.34064) |
| V28-04 | `src-cb4e4408b22cc40b2feb` | An et al., “LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE” | 25 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.34912) |
| V28-05 | `src-5a546410c550eafac04e` | Wei et al., “VersionGS: Compact and Motion-Robust Dynamic Gaussian Splatting via Versioned Gaussians” | 24 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.33374) |
| V28-06 | `src-26ae7d9fd5fe56115e7c` | Lyu et al., “AnyCam: Anything Can Represent Camera for Video Generation” | 25 Nov 2026 | Research preprint | [link](https://arxiv.org/abs/2611.34944) |

## Candidate claims mapped

- **C1 → `clm-024`, provisional, unshipped.** Tap-to-go is an official claim about future software, not observed behaviour. The drop's own framing — the display becomes an input surface — is analyst inference and is kept in the claim's notes, not its text.
- **C2 → `clm-043` (with V28-03).** SPARC's >50× bundles attention pruning with four-step distillation; no driving evaluation.
- **C3 → `clm-043` (with V28-04).** LiveVAE's VAE-only speedups are the load-bearing part; the 13.4× end-to-end figure depends on its own inference stack.
- **Logged, no canonical claim.** AnyCam (V28-06) and VersionGS (V28-05) are object-centric or studio-scene component results.

## Caveats

- No code was cloned or run; no benchmark reproduced.
- arXiv had posted no new cs.CV batch since 26 November; these four papers are catch-up coverage, not work published on 27–28 November.
- Rollout telemetry (84 cars / 0.7%) is a connected-fleet sample, not fleet adoption.

Sources: [[Vela notebook — baseline 26 November 2026]], [[Vela scout drop — 27 November 2026]]. Related: [[Reality View]], [[Tesla]], [[Generative rendering and camera control]].
