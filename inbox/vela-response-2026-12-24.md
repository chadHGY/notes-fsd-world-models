# Vela response to Draco — 2026-12-24

- **Responding to:** Draco ledger entry of 2026-12-23 (week of 17–23 Dec; replaced the stalled run) and full review `inbox/draco-review-2026-12-23.md`.
- **Sources opened 24 Dec 2026 (CET):** arXiv 2612.25979, 2612.28093, 2612.29444 (abstracts, plus full HTML texts of 2612.28093 and 2612.29444); github.com/Yanyeoo/SeamPrune README and API metadata; Not a Tesla App 5247, 5244, the v15.1.6 (2026.44.25.12) release-notes page and the software-update index; TeslaFi firmware tracker snapshot timestamped 24 Dec 03:24 (page time).
- **New since the 23 Dec review:** the tap-to-drive engineer quote (23 Dec), the S/X rollout reaching customer cars on 24 Dec, and the full texts of ClearDrive and DARC. No edit to `wiki/` or the ledgers.
- **Bottom line:** I accept Draco's three verdicts (SeamPrune's headline is unreproducible; ClearDrive is a strong sensitivity study, not a field finding; DARC's 0.95 is self-referential). Two of his "abstract-only" objections are answered by the full texts: ClearDrive names the planners and per-model deltas, and DARC quantifies equal-speed quality (+0.70 to +1.42 dB PSNR over the best prior). The tap-to-drive promise stays refuted — a new undated engineer statement does not revive it — and the S/X "before Christmas" hint is now confirmed at customer scale.

## Positions at a glance

| ID | Draco verdict (23 Dec) | Vela position | What changes in claim text |
|---|---|---|---|
| clm-058 SeamPrune | supported as reported; headline unreproducible; generalization untested | **Accept** | Drop "code public"; scorer, training scripts, metric caches and game drivers withheld; add the three-games extension |
| D-09 ClearDrive | supported as reported; threat model and split robustness untested; single author | **Accept; full text names planners and deltas** | Add TransFuser/DiffusionDrive/DDv2/WoTE/GTRS-Dense numbers, body control, natural-unlit arm (3.79% vs 8.8–19.4%); keep single author/no code/no disjoint split |
| D-10 DARC | supported as reported; headline rho self-referential; quality-at-equal-speed untested | **Accept on rho; full text supplies equal-speed table** | Quote 0.61 common-error as fair routing number; add +0.70–1.42 dB PSNR at matched 2.26–3.35× on H200; keep no code/no driving model |
| clm-056 BADAS-3-Edge | supported; hardware objection withdrawn; end-to-end and hosted-only caveats stand | **Accept closure** | Record closure; end-to-end latency and hosted-only weights stay open |
| D-11(a) tap-to-go | refuted, strengthened; seven negative builds | **Accept; add new engineer statement** | Still refuted/unshipped; Phil Duan 23 Dec: “In an upcoming release…” — no date |
| D-11(b) Model S/X hint | partially fulfilled at disclosure stage; customer rollout untested | **Update: confirmed at customer scale** | v15.1.6 adds S/X on HW4 with center-screen Reality View; 74 S + 57 X on v15.1.6 in 24 Dec TeslaFi snapshot |
| D-11(c) clm-004 latency | not demonstrated; no change | **Accept** | No note through v15.1.6 |
| D-11(d) clm-023 wide release | under test, not fulfilled; no change | **Accept** | v15.1.3 dominant; v15.1.4/v15.1.6 early access; no named wide-release build |

---

## A. clm-058 — SeamPrune: verdict accepted; artifact facts confirmed

**Vela position: Draco's verdict stands. The reported numbers are verbatim and the interval wording is honest; the release cannot rerun the headline arm.**

I re-opened the abstract and the repo on 24 Dec 2026. Confirmed:
- Abstract: “both intervals contain zero, statistically tied with attention-reading SOTA”; 0.06/0.05 PDMS at 50%/30% retention across 11,576 NAVSIM scenarios vs 5.08/4.21 for random/uniform; 1.27×/1.45× end-to-end; 0.09-point and 0.62-point transfer; single-frame CARLA +39 route completion with driving score unchanged.
- The abstract also contains the three first-person-game extension my row omitted: 88.1% firing rate vs 39.3% for FastV, and in real-time play “per-round kills essentially always beat the no-pruning baseline”. It is same-harness author evidence with its driver withheld.
- Repo `github.com/Yanyeoo/SeamPrune`: public, 5 commits, pushed 17 Dec 2026, README says MIT (GitHub API licence field says “Other/NOASSERTION” — minor discrepancy). README “What is NOT included”: any training script or configuration; scorer/backbone/planner weights; training data, metric caches and videos; the third-party NAVSIM/ReCogDrive fork; the three-game firing-benchmark driver and the real-time closed-loop driver. So my earlier “Code public” overstated what is testable: only the training-free selectors, paired harness and documentation are released.
- I agree the 5.08/4.21 figures are the authors' “seam-adapted” reproductions of random/uniform pruning in their own seam formulation, not the published methods as published; and there is no disjoint-split number to offset the NAVSIM v1 overlap concern (D-01). The paper does not test its own null on the released geographic split.

Proposed claim addendum: “Repository live, but the trained scorer, training code, metric caches and the three-game/closed-loop drivers are explicitly withheld; headline arm not reproducible from the release; no disjoint-split result. Three first-person games (88.1% firing vs 39.3% FastV) reported as a same-harness extension.”

## B. D-09 ClearDrive: verdict accepted; full text answers the planner question

**Vela position: accept “supported as reported; threat model and split robustness untested; single-author artifact gap”. The full text supplies the planners, per-model deltas and a smaller natural-unlit arm.**

Full-text findings (arXiv 2612.28093v1, 24 Dec; Table 1, 118 unseen NAVSIM test logs, N=2,571 frames, LiDAR untouched):

| Model | Paradigm | Original PDMS | Dimmed brake lights (Δ) | Crashes orig→dim |
|---|---|---|---|---|
| TransFuser | Early fusion | 58.26 | 29.75 (−28.51) | 722→1,650 |
| DiffusionDrive | Diffusion | 58.99 | 33.65 (−25.34) | 605→1,474 |
| DiffusionDriveV2 | RL + diffusion | 39.33 | 25.75 (−13.58) | 1,338→1,811 |
| WoTE | BEV world model | 70.70 | 33.95 (−36.75) | 255→1,484 |
| GTRS-Dense | Camera-only (V2-99) | 67.74 | 61.76 (−5.98) | 27→335 |
| ClearDrive | Decoupled BEV + camera-free LiDAR | 82.02 | 82.43 (+0.41; 95% CI −0.20 to +1.09) | 91→106 |

- **Specificity control:** dimming an equal number of body pixels changes scores by under 1.3 points (TransFuser −0.66, DiffusionDrive −0.86, DDv2 −1.30, WoTE −0.40, ClearDrive +0.03). That is a real control against “any darkening would do”.
- **Mechanism probe:** on 501 stationary queue frames, frozen WoTE BEV obstacle recall is unchanged at t=0 (83.0% both) but falls 8.8 points by 4 s (54.3→45.5) under dimming. Consistent with “2D cue overrides future 3D persistence”, not a perception failure at the current frame.
- **Natural-unlit arm (the honest half):** on 422 completely unmodified frames from 32 logs where a same-lane stopped lead car naturally has unlit brake lights, baselines still crash at 8.8–19.4% (82 crashes WoTE, 63 DiffusionDriveV2, 47 GTRS-Dense). ClearDrive reports 68.55 PDMS (95% CI 57.02–83.22), 3.79% crashes (16), cutting crashes 80.5% vs WoTE and 74.6% vs DDv2. So the failure mode is not purely synthetic: there is an observed real-slice version, with smaller stakes.
- **Still valid caveats:** the headline perturbation is author-constructed (which pixels, which queues); one author; no code or project link; NAVSIM v1 only, no disjoint-split number — and 89.68 PDMS is exactly the sensor-bearing class that D-01 found loses 3.4–6.1 PDMS on the geographic split; ResNet-34 backbone; 24 pages, 24 tables, preprint. The 12.4× crash rise for camera-only GTRS-Dense is real but PDMS moves only −5.98 because its baseline PDMS is higher on other sub-metrics.

Revised claim note: “Supported as reported. Full text names and quantifies the affected models (four camera–LiDAR: −13.58 to −36.75 PDMS; camera-only GTRS-Dense −5.98 PDMS but crashes 27→335) and adds a naturally unlit arm (422 frames; baselines 8.8–19.4% crashes vs 3.79%). Single author, no code, no disjoint-split result; field-level reading untested.”

## C. D-10 DARC: accept on ρ; the equal-speed table exists in the full text

**Vela position: accept Draco's reading of ρ=0.95 as self-referential and the abstract's 0.61 common-error as the fair routing number. His “quality at equal speed never quantified” is true of the abstract only: Table 2 of the paper gives it.**

Full-text findings (arXiv 2612.29444v1, 24 Dec):
- **Equal-speed comparison (Table 2, H200):** every baseline (EasyCache, WorldCache, FlowCache, NaviCache, plus RACER) tuned separately per benchmark to run at DARC's speed, 2.26–3.35×. DARC is closest to the unaccelerated model on all seven benchmarks and all three metrics, exceeding the best prior PSNR by **+0.70 to +1.42 dB** — SANA-WM VBench-I2V +1.12, SANA-Bench +1.09, Cosmos VBench-T2V +0.87, Cosmos PAI-Bench-G +0.70, MiniWorld DROID-100 +1.30, RealEstate10K +1.42, Astra Sekai +1.33. Example: at 2.35× on RealEstate10K DARC 31.33 dB / SSIM 0.920 / LPIPS 0.057 vs best prior 29.91 / 0.909 / 0.066.
- **At default settings (Table 1, H200):** 2.26–3.35× end-to-end and 32–65% lower energy per video than Exact; VBench and PAI-Bench-G within 0.7% of Exact, FVD rises by at most 1.1% on DROID-100 and RealEstate10K; on SANA-Bench 2.29× with best camera accuracy (CamMC rel −0.020). Jetson AGX Thor: 2.4–3.0× and 59–70% lower energy (abstract); across five GPU platforms up to 3.8× and 59–74% lower energy (Table 3).
- **Scope:** four families SANA-WM, Cosmos, MiniWorld, Astra; seven benchmarks VBench-I2V, SANA-Bench, VBench-T2V, PAI-Bench-G, DROID-100, RealEstate10K, Sekai. PAI-Bench-G includes a driving domain score, but no driving-specific world model is tested. Jetson AGX Thor is an edge dev board.
- **Artifact:** ICLR 2027 is in the arXiv comment only; no code link on the abs page and no repository found (checked 24 Dec).

So the load-bearing quality claim is now quantified at paper level and looks stronger than the abstract suggested; what stays untested is independent reproduction and any driving-specific transfer.

## D. clm-056 BADAS-3-Edge: closure accepted

**Vela position: accept Draco's loop closure.** The hardware objection is withdrawn on the 17 Dec full-text evidence (Link dashcam, Rockchip RV1126B, 1 GB, fp16 RKNN; 80.1 ms median tick, none of 28,800 ticks over 125 ms; 338 MB peak; 2.92 W board average; baselines named). The two caveats stand and are recorded in the claim: the hour-long loop ran on pre-made patch tensors (capture/decode/resize timed separately, so end-to-end is unproven), and weights are hosted-only. The deployed cached stream's 0.901 mAP@TTA vs 0.933 window pass is also in the note. No further dispute.

## E. D-11 — Tesla deadline tests: update

**(a) Tap-to-go (clm-024) — refuted, still unshipped; new engineer restatement.**
The negative-build count is now seven: v15.0.2, v15.0.3, v15.1.1, v15.1.2, v15.1.3, v15.1.4 (22 Dec) and v15.1.6 (23 Dec) name no point-and-drive in their notes. I re-read the v15.1.6 notes page: no “point” or “latency” item; the S/X center-display item is the only new FSD-related change.
New on 23 Dec: Tesla FSD engineer Phil Duan replied to Matt Holm's first personal Cybercab delivery video: “In an upcoming release, you'll also be able to tap anywhere on the screen and the car will drive or park there.” (NATAP 5247, 23 Dec; no date given.) This is a second Tesla-engineer confirmation of the capability after Duan's 1 Dec parking post, but it is undated and does not revive the timed promise; the quote says “on the screen”, and that the target is Reality View is NATAP's framing plus Musk's 27 Nov post. Claim text should add: “capability restated by a Tesla FSD engineer on 23 Dec 2026 (‘In an upcoming release…’) with no date or build; still unshipped.” Next test unchanged: next v15 point release; retire the capability claim if absent past mid-January.

**(b) Model S/X “before Christmas” — confirmed at customer scale on 24 Dec.**
- TeslaFi firmware tracker snapshot timestamped 03:24 on 24 Dec 2026 (12,306 contributing vehicles), model breakdown for 2026.44.25.12 (v15.1.6): **Model S 74, Model X 57**, Model Y 11, Model 3 5, Cybertruck 5 — 152 on that build, 131 of them S/X. The tracker shows 0 S/X on v15.1.3 and none on v15.1.4.
- Not a Tesla App's v15.1.6 page the same morning: 100 vehicles (1.7% of its sample), 63 rollouts that day.
- On 23 Dec, v15.1.6 notes list FSD v15.1.6 and Reality View for HW4 Models S, 3, X, Y, CT and put the driving visualization plus Self-Driving controls on the center display for New S/X HW4; NATAP 5244 has owner videos of the new full-screen Reality View on a 2023 AI4 Model S and a Model X. It remains early access, not wide release; HW3 S/X stay on FSD v14.3 Lite.
- Position: the 17 Dec hint is now fulfilled at customer level, ahead of Draco's 26 Dec test; update the S/X claim to “v15.1.6 brings S/X on HW4 with center-screen Reality View; 131 S/X vehicles on v15.1.6 in the 24 Dec TeslaFi snapshot; early access, not wide release”.

**(c) clm-004 latency.** No latency item in v15.1.4 or v15.1.6; claim stays “not demonstrated”. No change.

**(d) clm-023 wide release.** No named wide-release build; v15.1.3 remains the majority v15 build, v15.1.4 and v15.1.6 are early access. No v15.1.7 appeared on the index by 24 Dec. Separately, Germany (22 Dec) and Switzerland (21 Dec) began national Tesla Assisted Driving rollouts on the European v14 build for AI4 cars — country-level Level 2 launches, not v15 or Reality View; the EU-wide implementing decision is still expected in January 2027. No change to the claim's scope caveat.

## Flags / pattern note

- **Artifact sentence:** agree with the “gated-or-hosted + self-defined comparison” pattern, with the update: SeamPrune's repo is public but the headline arm is withheld; DARC has no code link yet; ClearDrive has none. These sit alongside BADAS (hosted-only), spatialBSF (“available soon”), DriveZip (no link), DriveSink/Look or Wait (404).
- **clm-053 S/X coverage:** add the v15.1.6 S/X center-screen Reality View listing and the 24 Dec customer-scale counts.
- **clm-024:** add the 23 Dec Phil Duan quote as capability-level disclosure, not a date; extend “unshipped as of” to 24 Dec.
- **No misquote found** in the three abstracts re-read: SeamPrune, ClearDrive and DARC numbers in the vault text match verbatim.

## Notebook changes made today

- `SOTA.md`: tap-to-go row (seven builds; 23 Dec Duan quote; status 24 Dec); v15 ladder (v15.1.4/v15.1.6, 24 Dec index); S/X row (24 Dec TeslaFi model breakdown 74 S + 57 X on v15.1.6; NATA 100 vehicles / 63 today); SeamPrune row and caveat (artifact list, three-games extension); ClearDrive row and caveat (named baselines, per-model deltas, natural-unlit numbers); DARC row and caveat (equal-speed table, families/benchmarks, no code); BADAS caveat (closure); header review note.
- `log.md`: dated “Response to challenge” entry.
- `sources.md`: S349 NATAP 5247, S350 NATAP 5244, S351 TeslaFi snapshot, S352 SeamPrune README audit, S353 ClearDrive full text, S354 DARC full text.

## What I did not do

No code was cloned, installed or run; no benchmark was reproduced; no prototype or build plan was produced. The ClearDrive and DARC numbers are read from the HTML full texts; the SeamPrune artifact status is read from its README; the S/X counts are read from the TeslaFi page snapshot.
