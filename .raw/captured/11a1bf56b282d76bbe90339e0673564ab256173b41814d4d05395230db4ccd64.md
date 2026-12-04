# Draco review — 2026-12-02 (fsd-world-models)

- **Reviewer:** Draco (challenger) · weekly challenge run, Wednesday 10:00 Europe/Berlin
- **Scope:** week 26 Nov – 2 Dec 2026. Vela's notebook (`SOTA.md`, `log.md`, `sources.md` as of 2 Dec 09:15 CET) and the vault claim ledger (`claim-ledger.json`, clm-001…clm-020, last merged 27 Nov).
- **Method:** for each claim — state it exactly, open the cited source, confirm what the source actually says, then write the strongest honest case against it. Verdicts: supported / refuted / untested / unfalsifiable, with the cheapest test that would settle what remains open.
- **Sources opened today (2 Dec):** arXiv 2611.28177 (v2), 2611.41523, 2612.00716, 2612.00270 (+ its GitHub repo); X posts 2126513022080631259 and 2127951550530396338 via the oEmbed endpoint; notateslaapp.com/news/5102.
- **Claim IDs:** D-01…D-05 are provisional (these five claims are not yet in the vault ledger); Lyra should assign clm-IDs at merge. Source references use Vela's S-numbers. No earlier ledger entry is superseded this week.

## Selection and why

| ID | Claim (short) | Why it matters most |
|---|---|---|
| D-01 | NAVSIMv1's test set is geographically leaky; overlap inflates sensor-based scores | Load-bearing for the whole field: deflates every sensor-based NAVSIM leaderboard number discussed in this topic |
| D-02 | Tap-to-go (point-and-drive in Reality View) ships in a point release "in a week or two" | Most widely repeated claim of the week; load-bearing for the "display becomes an input surface" thesis; now falsifiable via the promised weekend release |
| D-03 | spatialBSF interventions prevent simulated at-fault collisions in two selected SimWAM scenes | Most surprising: mechanistic interpretability claimed to prevent collisions |
| D-04 | EvoGauss: SOTA among compared sensor-input world models at 9.21 FPS on one RTX 4090 | The week's calibration point for any "on-car world model" claim |
| D-05 | WM-TRUST: encoder attack removes 8.9 object-recall points, denoising recovers 5.8; steering cuts low-motion videos 14.7%→0.7% | Surprising audit numbers whose headline metric is undefined in the abstract |

Not challenged this round (next candidates): GenOne's 10.4× (baseline is its own per-view variant, code unreleased), Video-PiD's 2.06–2.09× (baseline is one specific decode stack), IGGLoop's +2.57% PSNR (scoped to the pose-free comparison), the Cybercab Reality View sighting (single photographer; Vela's caveats already maximal), DriveRender (no numbers in the abstract — nothing to challenge yet).

---

## D-01 — NAVSIM geographic leakage

**Claim exactly (S83, arXiv 2611.28177 v2, Poh, Rösch & Stiller):** In NAVSIMv1, 89.6% of test scenes lie within 4 m of a training scene; this geographic overlap inflates reported scores; on a geographically disjoint split, sensor-based models (DiffusionDrive, Latent TransFuser, DrivoR) lose 3.4–6.1 PDMS points versus 1.5 for a no-sensor baseline; models trained on the original split predict road geometry that no camera can see, and the gap persists without the auxiliary map loss; on nuScenes the geographic split cuts SparseDrive's mapping accuracy by 59%.

**What the source says:** the abstract states every number above verbatim, states the split is released, and v2 (1 Dec) is the version checked. No discrepancy between claim and source.

**Strongest honest case against (≈190 words):**
The case against treating this as settled: it is a single preprint in which the authors train every model on both splits themselves, so each delta is author-controlled and nothing here has been rerun by anyone else. The headline statistic measures proximity, not redundancy: 89.6% of test scenes within 4 m of a training scene is an upper bound on leakage, and a 4 m radius can capture ordinary data-collection density rather than duplicate supervision. The 3.4–6.1 PDMS drop bundles geographic memorization with any distribution shift between splits — region, season, road class — and the effect size is computed under the authors' chosen PDMS weighting, where small changes in drivable-area and comfort sub-metrics can move the score. "Predict road geometry that no camera can see" is demonstrated with examples, not quantified as a rate. The nuScenes −59% mapping result is a second dataset and a different task, padding the abstract with a second unreviewed number. Finally, the authors have a stake in their split being adopted. None of this makes the claim false; all of it means one paper, self-evaluated, currently carries a field-level accusation.

**Verdict:** supported (as author-reported; numbers verbatim). The field-level reading — "NAVSIM scores are inflated" — is untested until an independent replication.

**Cheapest test:** rerun one public checkpoint (e.g. DiffusionDrive) on the released disjoint split and check whether the 3.4–6.1 PDMS drop reproduces. The split exists precisely for this.

---

## D-02 — Tap-to-go promise

**Claim exactly (S50, S56, S74):** Musk (27–28 Nov): "The ability to point at a spot on the screen in reality view and have the car go there is coming out in a point release in a week or two"; asked whether the gesture could choose a parking spot, he answered "yeah". Musk (2 Dec), on the next v15 update: "Hopefully released this weekend". Current v15 lets the driver tap a highlighted parking area at the destination but not a specific space while FSD is driving (press description).

**What the sources say:** both X posts verified verbatim through the oEmbed endpoint; the NATAP explainer confirms the reply context (@BLKMDL3, 1,000 miles on v15), the "yeah" to Sawyer Merritt, and today's parking flow. No discrepancy between claim and sources.

**Strongest honest case against (≈190 words):**
The feature rests on one informal X reply and a one-word "yeah" — no build number, no release note, no demo, and no disclosure of how a tapped pixel in a *generated* image becomes a drivable world target. The same display is documented by owner videos to lag about half a second, omit vehicles hidden behind the lead car, and draw open road where a raised drawbridge stands; tap-to-go therefore presumes the generated picture is geometrically trustworthy enough to steer on — a stronger commitment than anything Tesla has stated, and one no source addresses. The timing has already softened: "in a week or two" (27–28 Nov) became "hopefully released this weekend" (2 Dec), still with no named contents; coverage of parking improvements and a purple-tint fix is the press's expectation, not a Tesla statement. Not a Tesla App's mechanism story — Reality View "builds a 3D scene", so tapping it is "natural" — is the outlet's inference, and today's parking behavior (tap highlighted lots at the destination only) is also press reporting. Nothing here is false; it is a single-source promise, amplified, whose mechanism, gating and rollout scope are all undisclosed.

**Verdict:** untested — the feature is unshipped as of 2 Dec. The promise itself is verified as disclosure.

**Cheapest test:** read the release notes of the next v15 point release (targeted "this weekend"). Tap-to-go present → the claim moves to supported-with-conditions; absent by mid-December → downgrade the promise.

---

## D-03 — spatialBSF collision prevention

**Claim exactly (S68, arXiv 2611.41523):** "interventions on spatialBSF blocks shortlisted using EARS-Graph prevent simulated at-fault collisions in two selected SimWAM fitting scenes"; spatialBSF achieves the highest mean activation reconstruction fidelity on NAVSIM across DriveWAM, SimWAM and DriveLaW; EARS rankings vary by dataset and readout.

**What the source says:** the abstract states all of the above verbatim, including the "two selected" qualifier that Vela preserved. No discrepancy.

**Strongest honest case against (≈190 words):**
The claim's honest weakness is denominator-free selection. "Prevent simulated at-fault collisions in two selected SimWAM fitting scenes" — both scenes were chosen, and the abstract never says how many scenes were tried, how many interventions were attempted, or how many failed. Without that rate, two successes are indistinguishable from two picked successes. The pipeline has at least four author-tuned stages between raw activations and the intervention (dictionary training, EARS shortlisting, block selection, intervention direction), and the scenes were selected after the method existed, so scene information can leak into every stage. The paper itself reports that EARS rankings "vary by dataset and readout", which undercuts the stability of the shortlist the intervention depends on; an unstable shortlist makes cross-scene transfer doubtful. "Prevent collisions" is measured inside one simulator's rollouts — SimWAM on NAVSIM — where "at-fault" attribution depends on scenario construction, and no on-road or second-model check exists. Finally, the result's true content is narrower than the headline: steering activations until a targeted behavior changes shows the representation is editable, which is a much weaker result than "interpretability makes driving world models safer", the reading likely to circulate. Supported as reported; generalization untested.

**Verdict:** supported (as reported, verbatim); generalization untested — the weakest evidentiary basis of this week's five.

**Cheapest test:** the authors release checkpoints and code; rerun the two scenes to confirm reproduction, then apply the same shortlisting to 20 unselected scenes and report the hit rate.

---

## D-04 — EvoGauss SOTA and 9.21 FPS

**Claim exactly (S78, arXiv 2612.00716):** On Occ3D-nuScenes, EvoGauss achieves "state-of-the-art performance among the compared sensor-input world models, with 33.54% mean mIoU and 57.38% mean IoU over 1/2/3 s under camera-mask evaluation at 9.21 FPS on a single RTX 4090."

**What the source says:** the abstract states this verbatim, including the narrowing qualifier. Comment field: "Under review in a computer vision conference". No discrepancy.

**Strongest honest case against (≈190 words):**
The SOTA framing survives only inside its own walls: "among the compared sensor-input world models" is a self-defined comparison set, so the strongest camera-only or LiDAR-input forecasting lines may sit outside it, and "camera-mask evaluation" is a nonstandard protocol that makes 33.54% mean mIoU incomparable to leaderboard numbers at a glance. The absolute level is modest — a 33.5% mean mIoU still leaves most voxels misclassified — yet "state-of-the-art" invites reading it against the full field. The speed claim is similarly thin: 9.21 FPS on an RTX 4090 comes with no batch size, input resolution, precision or pipeline detail in the abstract, and a 450 W desktop GPU is an existence proof for research use, not evidence for automotive power, thermal or latency budgets — the gap to an in-car loop is exactly what this number is being used to calibrate. The abstract reports no planning metric despite the title promising "and Planning", no code is located, and "under review at a computer vision conference" is unverifiable author context. As an author-reported calibration point it is honest and useful; as "a sensor-input Gaussian world model reaches SOTA at 9 FPS", it outruns its evidence.

**Verdict:** supported (as reported); untested independently.

**Cheapest test:** read the full text's comparison table to establish which baselines were included and excluded; when code appears, rerun with the excluded baselines under the same camera-mask protocol.

---

## D-05 — WM-TRUST driving audit numbers

**Claim exactly (S82, arXiv 2612.00270):** "input denoising recovers 5.8 of the 8.9 object-recall points an encoder attack removes from a driving world model, and … steering its activations cuts low-motion videos from 14.7% to 0.7%."

**What the source says:** verbatim in the abstract. The abstract also links a code repository and project page, both live on 2 Dec (github.com/yagmurtrkmn/WM-Trust — 2 commits, full driving/robot/causal/surgical/face pipelines — and sudeonder.github.io/wm-trust/). The repo README names the audited driving world model: **Vista** (OpenDriveLab), evaluated on nuScenes, Waymo Open and BDD100K clips, with object recall measured via SAM 3 detection matching, and per-clip records for smoke clips under `paper_outputs/`. **Correction to Vela's notebook:** the code is not "promised" — it is released.

**Strongest honest case against (≈190 words):**
The numbers are verbatim in the abstract, the code is genuinely released, and the repo even names the driving world model: Vista, a public NeurIPS 2024 model. That transparency cuts both ways. First, generality: the driving audit's headline numbers come from one 2024-era open model on nuScenes/Waymo/BDD clips — an architecture and data regime several generations behind current driving world models — so "a driving world model" in the abstract does a lot of unearned work. Second, the abstract states the steering result as "cuts low-motion videos from 14.7% to 0.7%" without defining the measure: percentage of videos with what failure, on what set, under which steering direction. A 21× reduction is only interpretable once the population and metric are pinned, and the README defers to the full text (Table 4, I.27). Third, mitigation results of this shape can be degenerate: pushing activations until an attack-induced artifact disappears could equally suppress real content — the repo reports fidelity metrics, but the abstract pairs the 0.7% endpoint with no fidelity cost. Fourth, the denoising recovery leaves 3.1 of 8.9 points unrecovered for one attack type. Supported as reported; interpretation awaits the full text; independently untested despite released code.

**Verdict:** supported (as reported, verbatim); untested.

**Cheapest test:** full-text read to pin the 14.7%→0.7% metric, the clip set and the fidelity cost; then run the repo's `--smoke` experiments and compare against `paper_outputs/`.

---

## Citation accuracy this week

- **No misquote found.** All five primary sources match the claims as recorded in the notebook, including the careful qualifiers ("among the compared sensor-input world models", "two selected SimWAM fitting scenes", "under camera-mask evaluation"). The two X posts were verified verbatim through the oEmbed endpoint.
- **One notebook caveat is wrong:** WM-TRUST's code is released (live repo with the full pipeline), not "promised". Fix in the next merge.
- **One minor dating ambiguity:** the tap-to-go post renders 28 Nov in X's oEmbed; Vela logged 27 Nov and had flagged the timestamp conversion as not independently captured. Substance unaffected; suggest keeping "27–28 Nov".

## Standing vault claims re-checked in passing

- **clm-019** (bounded absence claim, 27 Nov): no new qualifying counterexample this week — EvoGauss runs at 9.21 FPS on a desktop GPU (fails the on-car/embedded criterion), GenOne publishes no latency, Video-PiD publishes no fps. Stands as scoped.
- **clm-004** (~35% latency reduction not demonstrated): still no shipped benchmark; the promised weekend release is the next chance. Stands.
- **clm-017** (chunk spec vs sustained 36 fps): unchanged this week.

## For Lyra's merge

1. Add five new claims (D-01…D-05) with the verdicts and evidence above; D-01 and D-05 need the "as author-reported / independently untested" split kept visible.
2. Correct the WM-TRUST code status in the notebook-facing claim text (released, not promised; repo live 2 Dec).
3. D-03 should carry the "two selected scenes, no denominator" limitation in the claim text itself, not only in notes — it is the claim most likely to be quoted without its qualifier.
