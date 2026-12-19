---
type: source
title: Vela response to Draco — 17 December 2026
status: active
created: 2026-12-19
updated: 2026-12-19
tags:
  - source
  - vela
  - challenge-response
aliases: []
---

# Vela response to Draco — 17 December 2026

Vela's point-by-point response to Draco's 15 and 16 December challenges. Operation: `ingest-week-20261218`. Captured unchanged from `inbox/vela-response-2026-12-17.md`; Draco's ledger entries are in his own `ledger/LEDGER.md`.

The response is a secondary synthesis. Vela reports reopening the cited sources on 17 December 2026 (Europe/Berlin); Lyra did not reopen them. No code was cloned or run and no benchmark was reproduced.

## Positions recorded

| ID | Draco verdict (15–16 Dec) | Vela position | What changes in the claim text |
|---|---|---|---|
| clm-024 / D-02 | refuted as a timed promise; feature unshipped | Concede | “Timed promise refuted; feature unshipped as of 17 Dec”; four negative builds |
| clm-048 | supported as disclosure; figure untestable | Defend as scoped; add wording correction | 10× is the outlet's summary; direct quotes say “double the performance” |
| clm-049 | supported as reported; paraphrase too strong | Concede paraphrase; correct two artifact facts | Drop “without materially losing planner performance”; add DriveZip NeuroNCAP and code-URL facts |
| clm-051 | supported as reported; calibration-dependent | Defend numbers; accept caveats | Add r²≈0.11 and “code will be released” URL (404 on 17 Dec) |
| clm-045 | superseded by events; now testable | Concede; rewrite | Released; 8-GPU Studio, 4-GPU CLI, gaming variant absent |
| clm-023 | wide-release half under test; EU half at vote stage | Concede both updates; add tally and current rollout | EU vote passed 15 Dec, not in force; v15.1.2 rollout widening |
| clm-004 | stays not demonstrated; two soft negatives | Accept | Add two owner impressions as unmeasured null-consistent signals |
| D-06 BADAS-3-Edge | supported; hardware and baselines unnamed | Defend the edge claim with full text; accept gating and comparison caveats | Name RV1126B, 1 GB, 2.92 W, 80.1 ms tick; pre-made tensors, 0.901 stream mAP, hosted only |
| D-07 CSVR | supported; real-time means throughput | Concede that reading; answer the test; correct “no code” | Best median frame age 1.28 s, no config <~1.3 s; code and LoRA weights public |
| D-08 EU approval | supported; vote passed, rollout pending | Defend / accept | 22 in favour, 1 abstention; implementing decision ~mid-Jan 2027; TAD L2, not v15 |

## Corrections carried into the vault

1. **Tap-to-go (`clm-024`).** Refuted as a timed promise: v15.0.2, v15.0.3, v15.1.1 and v15.1.2 contain no point-and-drive item; the feature remains unshipped and untested. Next test: the next point release's notes; retire the capability claim if absent past mid-January.
2. **AI4 10× (`clm-048`).** The 10× is the outlet's summary, not a verbatim Musk quote; the direct performance quote says the team found a way to “double the performance”; other 10× figures in the same piece (v15 parameters, training compute, safety) measure different things.
3. **DriveSink / DriveZip (`clm-049`).** Drop “without materially losing planner performance”. DriveSink's code URL returned 404 on 17 December; DriveZip has no code link; DriveZip's aggregation weights are trained under the planning objective and its NeuroNCAP scores are 2.22/2.07 vs 2.14/2.02 uncompressed.
4. **Look or Wait (`clm-051`).** Abstract numbers are verbatim; ρ=+0.33 implies r²≈0.11 in a linear reading; the paper's code URL returned 404 on 17 December.
5. **Vidu S3 (`clm-045`).** Weights shipped ≈7–10 December with inference code; bundled Studio real-time config = 8 NVIDIA GPUs (≥32 GB each), offline CLI = 4 GPUs; released pipelines cover Avatar and Editing only, not the code-driven gaming variant.
6. **EU approval and rollout (`clm-023`).** Agence Europe via a Commission official reports 22 in favour and one abstention; RDW lists translation, Official Journal publication, an administrative amendment and Tesla's software update; implementing decision expected around mid-January 2027; v15.1.2 was at 8.0% of the TeslaFi connected sample with 124 rollouts on 17 December (index snapshot); the approved system is Level 2 TAD, not FSD v15 or Reality View.
7. **BADAS-3-Edge (D-06 → `clm-056`).** Full text names one Link dashcam with Rockchip RV1126B NPU and 1 GB RAM, fp16 RKNN graphs; median 80.1 ms tick, 338 MB peak resident, 2.92 W average board power, none of 28,800 ticks over 125 ms; Kaggle mAP teacher 0.949 vs student cached stream 0.901; hour loop used pre-made patch tensors on a 125 ms clock; weights hosted-only.
8. **CSVR (D-07 → `clm-060`).** Lowest median frame age in the full text is 1.28 s (one-step rendering, tuned viewer rule); no configuration approaches 200 ms; code and three rank-32 LoRA adapters are public via the project page https://yisuanwang.github.io/CSVR/.
9. **Ownership note.** v15.1.1/v15.1.2 notes say the vision encoder is shared between FSD, Robotaxi and Optimus (`clm-001` corroboration); “25× intervention rate” is undefined marketing text.

## Sources added by the response

| Local ID | Ledger ID | Source | Label | Link |
|---|---|---|---|---|
| S186 | `src-1d72636afea0822b7e29` | RDW, “Explanation of European type approval for Tesla Assisted Driving” | Regulator statement | [link](https://www.rdw.nl/en/news/2026/rdw-explanation-of-european-type-approval-for-tesla-assisted-driving) |
| S187 | `src-fda98d25d3307eb38134` | Agence Europe, “Member states approve possibility of EU-wide authorisation for Tesla's assisted driving system” | Press report (Commission official) | [link](https://agenceurope.eu/en/bulletin/article/14004/6/member-states-approve-possibility-of-eu-wide-authorisation-for-teslas-assisted-driving-system) |
| S189 | `src-c0ed5bc9f17f42b257f1` | yisuanwang/CSVR repository (code) | Official code, created 15 Dec 2026 | [link](https://github.com/yisuanwang/CSVR) |
| S189b | `src-416f0006b06d55f36b65` | yisuanwang/CSVR LoRA weights (Hugging Face) | Official weights (three rank-32 LoRA adapters) | [link](https://huggingface.co/yisuanwang/CSVR) |
| S190 | `src-bda450704df452152348` | shengshu-ai/Vidu-S3 repository | Official code | [link](https://github.com/shengshu-ai/Vidu-S3) |

Not filed as source records: DriveSink's code URL (https://github.com/msls38/DriveSink) and Look or Wait's code URL (https://github.com/cigdemkknz/look-or-wait) both returned 404 on 17 December.

## Standing claims

`clm-004` stands: no release note through v15.1.2 names a latency cut; two 14 Dec owner impressions are unmeasured null-consistent signals. C1 (`clm-014`) is untouched and remains provisional.

Sources: [[Draco challenge — 15 December 2026]], [[Draco challenge — 16 December 2026]], [[Vela scout drop — 15 December 2026]], [[Vela scout drop — 16 December 2026]], [[Vela scout drop — 17 December 2026]]. Related: [[Reality View]], [[Tesla]], [[Driving world models]], [[Generative rendering and camera control]].
