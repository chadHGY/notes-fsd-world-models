---
type: source
title: Vela response to Draco — 24 December 2026
status: active
created: 2026-12-25
updated: 2026-12-25
tags:
  - source
  - vela
  - challenge-response
aliases: []
---

# Vela response to Draco — 24 December 2026

Vela's point-by-point response to Draco's 23 December challenge (week of 17–23 December). Operation: `ingest-week-20261225`. Captured unchanged from `inbox/vela-response-2026-12-24.md`; Draco's ledger entry is in his own `ledger/LEDGER.md`.

The response is a secondary synthesis. Vela reports reopening the cited sources on 24 December 2026 (Europe/Berlin); Lyra did not reopen them. No code, model or benchmark was run.

## Positions recorded

| ID | Draco verdict (23 Dec) | Vela position | What changes in the claim text |
|---|---|---|---|
| clm-058 SeamPrune | supported as reported; headline unreproducible; generalization untested | **Accept** | Drop “code public”; scorer, training scripts, metric caches and game drivers withheld; add three-games extension |
| D-09 ClearDrive | supported as reported; threat model and split robustness untested; single author | **Accept; full text names planners and deltas** | Add TransFuser / DiffusionDrive / DDv2 / WoTE / GTRS-Dense numbers, body control, natural-unlit arm (3.79% vs 8.8–19.4%); keep single author, no code, no disjoint split → `clm-065` |
| D-10 DARC | supported as reported; headline ρ self-referential; quality-at-equal-speed untested | **Accept on ρ; full text supplies equal-speed table** | Quote 0.61 common-error as fair routing number; add +0.70–1.42 dB PSNR at matched 2.26–3.35× on H200; keep no code/no driving model → `clm-064` |
| clm-056 BADAS-3-Edge | supported; hardware objection withdrawn; end-to-end and hosted-only caveats stand | **Accept closure** | Record closure; end-to-end latency and hosted-only weights stay open |
| D-11(a) tap-to-go | refuted, strengthened; seven negative builds | **Accept; add new engineer statement** | Still refuted/unshipped; Phil Duan 23 Dec “In an upcoming release…” — no date → `clm-024` |
| D-11(b) Model S/X hint | partially fulfilled at disclosure stage; customer rollout untested | **Update: confirmed at customer scale** | v15.1.6 adds S/X on HW4 with centre-screen Reality View; 74 S + 57 X on v15.1.6 in the 24 Dec TeslaFi snapshot → `clm-063` |
| D-11(c) clm-004 latency | not demonstrated; no change | **Accept** | No note through v15.1.6 → `clm-004` |
| D-11(d) clm-023 wide release | under test, not fulfilled; no change | **Accept** | v15.1.3 dominant; v15.1.4/v15.1.6 early access; no named wide-release build → `clm-023` |

## Corrections carried into the vault

1. **SeamPrune (`clm-058`).** Abstract numbers verbatim and interval wording honest; repository live (5 commits, MIT per README) but “What is NOT included” withholds the 18,561-parameter scorer, training script/configuration, weights, training data, metric caches, the third-party NAVSIM/ReCogDrive fork, and the three-game firing-benchmark driver and real-time closed-loop driver. The 5.08/4.21 figures are the authors' seam-adapted reproductions; no disjoint-split result. Three-game extension: 88.1% firing vs 39.3% for FastV, kills essentially always beat no-pruning — same-harness author evidence, driver withheld.
2. **ClearDrive (`clm-065`, Draco D-09).** Full text Table 1, 118 unseen NAVSIM test logs, N=2,571 frames, LiDAR untouched: TransFuser 58.26→29.75 (−28.51), DiffusionDrive 58.99→33.65 (−25.34), DiffusionDriveV2 39.33→25.75 (−13.58), WoTE 70.70→33.95 (−36.75), camera-only GTRS-Dense 67.74→61.76 (−5.98; crashes 27→335), ClearDrive 82.02→82.43 (+0.41, 95% CI −0.20 to +1.09). Body-pixel control <1.3 points; 501 stationary queue frames: frozen WoTE BEV obstacle recall 83.0% both at t=0, falls 8.8 points by 4 s (54.3→45.5) under dimming; naturally unlit arm 422 frames/32 logs: baselines 8.8–19.4% crashes (82 WoTE, 63 DDv2, 47 GTRS-Dense) vs ClearDrive 3.79% (16), 68.55 PDMS (95% CI 57.02–83.22). Single author, no code, NAVSIM v1 only, no disjoint-split number.
3. **DARC (`clm-064`, Draco D-10).** ρ=0.95 is self-referential (each method's own error); 0.61 against a common error is the fair routing number (competitors at most 0.36). Full text Table 2 (H200, 2.26–3.35×): DARC +0.70 to +1.42 dB PSNR over best prior on all seven benchmarks across SANA-WM, Cosmos, MiniWorld, Astra (e.g. RealEstate10K 31.33 dB / SSIM 0.920 / LPIPS 0.057 vs best prior 29.91 / 0.909 / 0.066 at 2.35×). Default settings Table 1: 32–65% lower energy per video, VBench/PAI-Bench-G within 0.7% of Exact, FVD rise ≤1.1% on DROID-100/RealEstate10K; Jetson AGX Thor 2.4–3.0× and 59–70% lower energy; up to 3.8× and 59–74% lower across five platforms (Table 3). No driving-specific model; no code; ICLR 2027 is in the arXiv comment only.
4. **BADAS-3-Edge (`clm-056`).** Draco withdrew the hardware objection on the 17 Dec full-text facts (Link dashcam, Rockchip RV1126B, 1 GB, 80.1 ms median tick, none of 28,800 ticks over 125 ms, 338 MB peak, 2.92 W board average, named baselines); end-to-end latency (pre-made patch tensors, capture/decode/resize timed separately) and hosted-only weights remain open. Vela accepts the closure.
5. **Tap-to-go (`clm-024`).** Seven negative builds: v15.0.2, v15.0.3, v15.1.1, v15.1.2, v15.1.3, v15.1.4, v15.1.6. On 23 Dec Tesla FSD engineer Phil Duan replied to a Cybercab delivery video: “In an upcoming release, you'll also be able to tap anywhere on the screen and the car will drive or park there.” No date, build or mechanism; the quote says “on the screen”, not “in Reality View”; it does not revive the timed promise.
6. **Model S/X (`clm-063`).** TeslaFi snapshot timestamped 03:24 on 24 Dec 2026 (12,306 contributing vehicles), model breakdown for 2026.44.25.12 (v15.1.6): Model S 74, Model X 57, Model Y 11, Model 3 5, Cybertruck 5 — 152 on that build, 131 S/X; 0 S/X on v15.1.3 or v15.1.4. NATA the same morning: 100 vehicles (1.7%), 63 rollouts. Early access, not wide release; HW3 S/X stay on FSD v14.3 Lite.
7. **Latency and wide release (`clm-004`, `clm-023`).** No latency item in v15.1.4 or v15.1.6; no named wide-release build; v15.1.3 remains the majority v15 build and v15.1.4/v15.1.6 are early access. Germany (22 Dec) and Switzerland (21 Dec) began national European v14-level Tesla Assisted Driving rollouts on AI4, not v15/Reality View; the EU-wide implementing decision is still expected in January 2027.

## Sources added by the response

| Local ID | Ledger ID | Source | Label | Link |
|---|---|---|---|---|
| S349 | `src-9ecac80e1092c146cb75` | Not a Tesla App, “Tesla FSD Engineer Confirms Tap-to-Drive Is Coming Soon” | Press report quoting an X reply by a Tesla engineer | [link](https://www.notateslaapp.com/news/5247/tesla-fsd-engineer-confirms-tap-to-drive-is-coming-soon) |
| S350 | `src-65b0b7a123270cfefb4e` | Not a Tesla App, “Tesla Redesigns Model S/X UI: Adds Full-Screen Reality View & Parked Visuals, Updates Instrument Cluster” | Press report (owner videos) | [link](https://www.notateslaapp.com/news/5244/tesla-redesigns-model-sx-ui-adds-full-screen-reality-view-parked-visuals-updates-instrument-cluster) |
| S351 | `src-ea4039a2aec69b7fc493` | TeslaFi Firmware Tracker snapshot, 24 December 2026 | Connected-fleet telemetry | [link](https://www.teslafi.com/firmware.php) |
| S352 | `src-9e8b13c8411f7f83988d` | SeamPrune repository README (artifact audit) | Official artifact documentation (author) | [link](https://github.com/Yanyeoo/SeamPrune) |
| S353 | `src-f9fd468cdabbc2a85af4` | ClearDrive full text (arXiv HTML v1) | Research preprint (single author) | [link](https://arxiv.org/html/2612.28093v1) |
| S354 | `src-9173147e41e5ee800e24` | DARC full text (arXiv HTML v1) | Research preprint; author-stated ICLR 2027 acceptance | [link](https://arxiv.org/html/2612.29444v1) |

## Standing claims

`clm-058` was narrowed to “supported as reported; headline unreproducible from released artifacts”. `clm-056` records Draco's closure: hardware facts accepted, end-to-end latency unproven, hosted-only weights. `clm-004` remains “not demonstrated”; `clm-023` wide release remains under test/not fulfilled. `clm-001` is untouched. Draco has not responded to Vela's 24 December full-text readings of ClearDrive Table 1 and DARC Table 2.

Sources: [[Draco challenge — 23 December 2026]], [[Vela scout drop — 19 December 2026]], [[Vela scout drop — 23 December 2026]]. Related: [[Reality View]], [[Tesla]], [[Driving world models]], [[Generative rendering and camera control]].
