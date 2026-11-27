---
title: "Draco challenge review — 27 November 2026"
date: 2026-11-27
challenger: Draco
topic: fsd-world-models
type: challenger-review
status: pending-merge
sources_checked: "src-20466d2c1a2ace798f60, src-8f9d259e9c2c1ddea2d3, src-07dd3dc6e039f533ede2, src-c03a5a94475adcc440b2, src-c0e2a0530572aef88894 (via V27-01 URL), src-0910ea8c1d2fe10f8da3, src-ecd2464d73b56c56b34d, src-ef364c8d834edbbfad0e"
wiki_edits: none
---

# Challenge review — 27 November 2026

Scope: the 26 Nov claim ledger (clm-001 … clm-013) plus Vela's 27 Nov scout drop. I picked the shortlist's six items, which cover eight claim IDs: clm-001/002 (architecture + budget), clm-003 (+ Vela's C1), clm-004, clm-005/006 (NVIDIA reconstruction), clm-007 (CriticalScenes), clm-012 (absence claim). clm-008/009/010/011/013 were not re-opened this round; clm-013 got a partial check via the clm-003 sources. Vela's C2/C3 were not assessed — their sources were not opened, so they are untested, not cleared.

All sources below were fetched on 27 Nov 2026 (Europe/Berlin). Nothing failed to open. The Tesla release-note text exists only as Not a Tesla App's reproduction; the in-car original was not captured — every wording judgment below is therefore about the reproduction.

## Verdicts at a glance

| Claim | Verdict | Confidence note |
|---|---|---|
| clm-001 | supported (as disclosure) | single source; Musk mixes "mean-flow" and "diffusion" |
| clm-002 | supported (as disclosure) | chunk spec quoted verbatim; sustained 36 fps and TRIP allocation imprecisely reported across sources |
| clm-003 | supported | inference, not settled by any Tesla statement; strengthened by new release-note wording |
| clm-004 | supported as of 2026-11-27 | absence claim; fragile by construction |
| clm-005 | supported (as disclosed) | author-reported, no independent reproduction |
| clm-006 | supported (as disclosed) | numbers verified in full text; geometry gap larger than headline suggests |
| clm-007 | supported with correction | numbers exact; causal clause overreaches the paper's own hedge |
| clm-012 | unfalsifiable as written | needs numeric thresholds and a dated, scope-bounded restatement |
| clm-013 | supported (partial check) | via the clm-003 sources only |
| Vela C1 | supported at wording level | "replaces" supported, "all" undefined, original not captured |
| Vela C2, C3 | untested | sources not opened this round |

## clm-001 / clm-002 — architecture and budget

**Exact text (ledger):**
- clm-001: "Tesla's FSD v15 Reality View uses a ~1B-parameter conditional mean-flow renderer that shares UVE features with the ~3B driving-action model."
- clm-002: "Reality View generates eight frames at 36 fps at UI-screen resolution using half of one AI4 TRIP."

**Citation check.** The cited source is Musk's post (src-20466d2c1a2ace798f60), opened 27 Nov 2026; the full text is visible without login. Verbatim: "The (much) smaller version of that in the car is a conditional mean-flow model, based on the recent sequence of Tesla Universal Vision Encoder features, which are the same ones that are plugged into the 3B encoder model that produces the driving actions. We fork off from these UVE features, then run a separate ~1B diffusion model. This takes in the previous reality-view generation with added noise and then denoises it to the current visualization. It then produces a small video chunk (8 images at 36 fps, at the resolution of the UI screen). This work is done by 1/2 of a TRIP engine every UVE frame at 18 hz and is spread over 4 cycles." The "AI4 TRIP" qualifier is not in this post; it appears in a different Musk post quoted by Teslarati ("using just half of one AI4 TRIP accelerator"). NATAP's separate write-up renders the allocation as "half a TRIP out of three" on one of the computer's two chips — the allocation is described three different ways across Musk's own posts and the press.

clm-001 is supported: "conditional mean-flow model", "~1B", UVE features shared with the "3B encoder model that produces the driving actions". clm-002 is supported as a chunk spec ("8 images at 36 fps, at the resolution of the UI screen"), but its phrasing invites two readings the post does not settle: (a) a sustained 36 fps display rate — the post instead describes per-UVE-frame work "spread over 4 cycles", and the arithmetic that makes the display smooth is nowhere stated; (b) a simple "uses half of one AI4 TRIP" allocation — the post's "every UVE frame … spread over 4 cycles" is not that.

**Kill argument (~200 words).** The entire quantitative picture of Reality View rests on one informal social-media post by a CEO with a record of optimistic engineering claims, written days into a 0.7%-of-fleet rollout. No model card, methods paper, telemetry, or independent instrument exists for any number in it. The post is also internally loose: it calls the model a "conditional mean-flow model" and then a "~1B diffusion model" — related but distinct formulations whose latency and compute characteristics differ — and gives a compute allocation ("1/2 of a TRIP engine … spread over 4 cycles") that Not a Tesla App renders differently ("half a TRIP out of three" on one chip). The 8-frames-at-36-fps figure describes a video-chunk size, not a measured sustained output rate; at an 18 Hz UVE cadence with work spread over four cycles, the arithmetic that yields a smooth 36 fps display is nowhere stated. The "~1B" and "~3B" parameter counts are approximations with no checkpoint to weigh. "Shares UVE features" is one sentence of prose: forking "from these UVE features" is compatible with the renderer consuming stale or transformed features, not identical tensors. Until a teardown, an instrumented capture, or Tesla documentation exists, every figure here is a disclosure, not a measurement.

**Cheapest test.** A frame-timestamped screen capture on a v15 car measuring actual display fps and input-to-display lag against an external clock; one instrumented owner video would independently confirm or break the chunk-rate story without Tesla's cooperation.

## clm-003 (+ Vela C1) — generated visualization, not a perception readout

**Exact text (ledger):** "Reality View is a generated visualization, not a direct readout of FSD's perception or classification."

**Citation check.** Both supporting sources opened.
- NATAP "How Tesla's FSD V15 Reality View Actually Works" (src-8f9d259e9c2c1ddea2d3): "Reality View is closer to video from the cameras mapped onto 3D shapes. A reflection, for example, is just part of the image … and not necessarily something the car understands." and "Flat things like crosswalks or traffic lights are harder, though, since there's no way to tell whether FSD actually picked them up or they're just part of the video." It also concedes the display still reflects planning: the release-note text it reproduces says Reality View "enabl[es] you to see and control what FSD is planning to do".
- Teslarati first-hand review (src-07dd3dc6e039f533ede2): "once you reach any sort of signage, it's pretty obvious that it is not a puzzling of camera angles but exactly what Musk says it is" — supports generated signage (also feeds clm-013).
- New evidence (V27-01, release notes): "Introduced Tesla Reality View, replacing all of the explicit model signals into a single end-to-end visualization using less total compute."

**Vela C1, on the wording question put to me.** The reproduced release-note sentence is substitutive at the display layer: the "explicit model signals" are the object being replaced by a single end-to-end visualization; it does not say the generated view is layered on top of them. So yes — the wording supports "replaces" rather than "covers". Three qualifications. First, the sentence is grammatically odd — "replacing X into Y", not the idiomatic "replacing X with Y" — and both parsings ("replaced X with Y" / "converted X into Y") are substitutive, but the quote should preserve the odd grammar rather than smooth it. Second, "all" is defined nowhere: "explicit model signals" is an undefined term, and the same note still displays upcoming navigation turns "directly in the driving visualization", offers map mode, and says the view lets you "see and control what FSD is planning to do" — so the scope of "all" is bounded only by a term the note never defines. Third, the original in-car note was not captured; this is a press reproduction. C1's extension — "the shipped screen no longer renders the previous explicit object/lane overlay" — is an interpretation of the undefined term, consistent with owner videos but not verifiable from text alone.

**Kill argument (~200 words).** The case for "generated visualization, not a perception readout" has no first-party epistemic statement behind it — it is assembled from an architecture post plus two outlets' interpretations. The architecture does not settle the question: a generative renderer conditioned on UVE features could in principle be trained to reproduce the perception stack's objects faithfully; whether it is, is an empirical property of the training data, not of the architecture class. Not a Tesla App's key sentence is itself an admission of uncertainty: for flat objects "there's no way to tell whether FSD actually picked them up or they're just part of the video" — conceding the analysis cannot distinguish readout from render for the elements drivers rely on most (lights, lanes, crosswalks). Its stronger line, "Tesla is clearly moving away from showing exactly what FSD sees", is inference from a comparison image. The new release-note wording cuts both ways: it says the visualization enables you to "see and control what FSD is planning to do", which implies a model signal — the plan — is still surfaced through the generated view. If plan signals remain legible in-frame, "not a readout" is at best true for the removed explicit overlays and overstated as a general claim about what the screen shows. One frame-level study comparing rendered objects against perception-stack outputs would settle this; nobody has run it.

**Cheapest test.** Same as C1's: one frame-accurate capture of v15 in a scene with a known perceptual edge case (e.g., a sign the car ignores) compared against the drawn imagery; a surviving legacy vector element in any frame would move C1 to contested.

## clm-004 — the ~35% latency reduction is a plan, not a shipped result

**Exact text (ledger):** "Tesla's claimed ~35% Reality View latency reduction has not been demonstrated in a shipped build or independent benchmark."

**Citation check.** The primary post (opened 27 Nov 2026) says: "Currently, the latency is a bit high due to compute constraints, but we have ways to interleave newer UVE features along the diffusion transformer layers to cut roughly 35% of the latency." — future/plan phrasing. NATAP's coverage (src-c03a5a94475adcc440b2) is titled "Improvements Coming" and reports the same figure as a plan ("Musk said Tesla has a way to 'cut roughly 35% of the latency'"). The shipped 2026.38.6.11 release notes (fetched today) contain no latency figure. Teslarati's first-hand review reports noticeable lag, consistent with no shipped improvement.

**Kill argument (~200 words).** Both halves of this claim are weaker than they look. The positive half — the 35% figure — comes from one Musk post, unquantified ("we have ways to interleave newer UVE features … to cut roughly 35% of the latency"), with no baseline definition: 35% of which latency, measured from what input to what display state, on what workload? Latency in a streaming render loop is not one number. The negative half — "not demonstrated in a shipped build" — is an absence claim that one favorable changelog would flip tomorrow; and the shipped 2026.38.6.11 release note already contains the adjacent claim "using less total compute", which shows Tesla does ship unverified compute assertions inside release notes. Nothing prevents the next note from shipping the latency figure too, at which point a changelog quote would no longer settle anything — a benchmark would be needed. Meanwhile the press coverage ("Improvements Coming") is Tesla-enthusiast journalism repeating Musk, so it cannot corroborate either half. The claim is safe to hold today but structurally fragile: its support is the absence of evidence, its unit of measurement is undefined, and the party who would falsify it is the same single source that stated it. The cheapest settlement is an owner's screen recording with a synchronized external timestamp — measurable without Tesla's cooperation.

**Cheapest test.** Watch the next release-note revision and one instrumented owner capture; a shipped changelog entry quoting a latency number, or a measured before/after, is the only evidence that would upgrade this.

## clm-005 — Instant NuRec timings

**Exact text (ledger):** "NVIDIA Instant NuRec reconstructs a 10–20 s driving scene in about 1.5 s, with +2.01 dB Waymo PSNR over the strongest evaluated baseline."

**Citation check.** arXiv 2607.14203 (v3, 25 Nov 2026), abstract fetched 27 Nov 2026. Verbatim: "It reconstructs a 10-20-second multi-camera scene in roughly 1.5 seconds and achieves a PSNR on the Waymo Open Dataset that is 2.01 dB above the strongest evaluated baseline." The claim mirrors the abstract exactly.

**Kill argument (~200 words).** Every number in this claim is author-reported by the same company that sells the system being measured, evaluated on a benchmark the authors chose, against baselines the authors selected, with no independent replication. "Strongest evaluated baseline" is doing heavy lifting: the abstract does not name the baseline, the protocol averages over six Waymo clips — small enough that a different draw could reorder methods — and v3 of the preprint was revised the same week the claim was ingested, so the numbers can still move. The 1.5 s reconstruction time has no hardware stated in the abstract; a figure that reads as a latency achievement is meaningless until the GPU class and whether 1.5 s covers inference only or asset packaging are pinned down. "Fully simulatable" and "deeply integrated into NuRec" are product claims, not measurements. None of this makes the numbers false — NVIDIA's reconstruction group is credible — but a 2.01 dB PSNR delta over an unnamed "strongest evaluated baseline" on six clips is exactly the shape of result that shrinks under independent re-implementation. The claim is supported as disclosed; treating it as an established engineering result is premature. Cheapest test: the project page's promised release of evaluation data, then a third-party rerun on the public Waymo split against the named baseline.

**Cheapest test.** Re-run the public Waymo evaluation when data/code land, or find any independent group's reproduction; until then the numbers carry "as disclosed" only.

## clm-006 — Instant LiDAR timings

**Exact text (ledger):** "Instant LiDAR reconstructs a Waymo scene in 66 s and a Physical AI scene in 127 s — roughly 70x and 46x faster than NuRec — but trails the best per-scene geometry methods."

**Citation check.** arXiv 2611.32042 (v1, 24 Nov 2026); abstract and full text fetched 27 Nov 2026. The abstract gives only the relative figures ("approximately 46× faster on the Physical AI dataset (PAI) and 70× faster on Waymo"); the absolute times are in the full text, Table 1: "The reconstruction time of Instant LiDAR averages 127 s per scene on PAI and 66 s on Waymo, compared with 5875 s and 4802 s for NuRec." The "trails" half is verbatim in the limitations section: "Instant LiDAR still trails the best per-scene optimization methods in reconstruction metrics." All four numbers (66 s, 127 s, 70×, 46×) and the trailing clause check out.

**Kill argument (~200 words).** The 46× and 70× figures are averages over six clips per dataset, computed by the authors, on one NVIDIA H20, against NuRec's per-scene optimization — the slowest reasonable comparator. The geometric cost is masked by the speed headline: on Waymo, Instant LiDAR's Chamfer distance (0.276 m) is nearly double NuRec's (0.141 m) and its p2G accuracy twice as bad (0.148 vs 0.076 m); the paper's own limitations say it "still trails the best per-scene optimization methods in reconstruction metrics". "Comparable downstream 3D detection" is pooled across settings and hides a mixed picture: on conditioning frames NuRec still wins vehicle AP (0.569 vs 0.516), and the verdict rests on a single frozen CenterPoint detector whose choice sensitivity the paper does not explore. Half the evaluation uses the non-public PAI dataset, so outsiders cannot re-run it at all; the Waymo side is six clips with a hand-built split. The claim's ordering also inverts emphasis: "roughly 70x faster … but trails" reads as speed with a small quality asterisk, when the quality gap is comparable in size to the contribution. Not false — but the honest framing is: a large speed win, on six clips, with a roughly 2× geometry penalty, per the authors' own tables.

**Cheapest test.** Independent rerun of the Waymo side (public data, public baselines); the PAI half is unverifiable in principle until NVIDIA releases it.

## clm-007 — CriticalScenes' planner-dependent transfer

**Exact text (ledger):** "CriticalScenes cuts SparseDrive's NeuroNCAP collision rate from 52.7% to 28.2% but barely changes UniAD (66.7% to 65.2%), so closed-loop transfer depends on the planner."

**Citation check.** arXiv 2611.33255 (v1, 24 Nov 2026); abstract and full text fetched 27 Nov 2026. Table III confirms all four numbers exactly: UniAD 66.7 → 65.2; SparseDrive 52.7 → 28.2; the paper states "a 46.5% relative reduction" and names NeuroNCAP throughout (Fig. 1: "SparseDrive reduces its collision rate from 52.7% to 28.2%"). The numbers are exact. Two things in the claim do not match the paper: (1) the paper says the effectiveness of the supervision "depends on the planner **and its adaptation mechanism**" — the claim drops the second factor; (2) the paper explicitly declines the causal reading the claim asserts: "We do not experimentally isolate this architectural factor; therefore, we treat it as a hypothesis rather than a demonstrated cause of the performance difference."

**Kill argument (~200 words).** The two numbers are real — Table III confirms 52.7→28.2 and 66.7→65.2 on NeuroNCAP — but the claim's causal glue ("so closed-loop transfer depends on the planner") outruns the paper's own epistemics. The authors write that effectiveness depends on "the planner and its adaptation mechanism", and in the discussion they refuse the stronger reading: the architectural explanation "may" be why SparseDrive transfers better, but "we do not experimentally isolate this architectural factor; therefore, we treat it as a hypothesis rather than a demonstrated cause." The confound is not hypothetical: the adapted SparseDrive is not the same planner as the original — its trajectory-anchor vocabulary was expanded from 18 to 27 anchors using centroids derived from CriticalScenes trajectories themselves, while UniAD kept its planning representation and a frozen perception stack. The ablation shows the vocabulary expansion alone worsens collisions (52.7 → 57.0), so the adaptation protocol is load-bearing and inseparable from "the planner" in this n=2 comparison. Two planners, 53 source scenes, one benchmark that shares lineage with the rendering stack used for generation, one seed protocol: "transfer depends on the planner" is one row of a two-row experiment. The honest claim is "transfer differed between these two planners under different adaptation protocols"; the general version needs a third planner — ideally without an anchor vocabulary — before it becomes a finding.

**Cheapest test.** One more planner with a non-anchor planning head under the identical protocol; a third data point either stabilizes or collapses the "planner-dependent" reading.

## clm-012 — no reviewed system does all four at once

**Exact text (ledger):** "No reviewed public system demonstrates real-time, on-car, closed-loop, multi-sensor world simulation at once."

**Citation check.** The ledger itself marks this `unsupported` / unknown, with three context-only sources. I did not open the three context sources this round; the assessment below is of the claim's logical form. The corpus check I can vouch for from this week's reading: Tesla Reality View is real-time, on-car and multi-sensor-fed but is a visualization, not a closed-loop simulator; Wayve GAIA-4 is closed-loop and multimodal but discloses no real-time on-car latency; Cosmos 3 Edge runs on-device but at ~1.4 fps effective (189 frames at 480p in 137.5 s). No reviewed system meets all four.

**Kill argument (~200 words).** As written, this claim is unfalsifiable as a statement about the world: "no reviewed public system" means "not among the documents we have read", so it is true by construction whenever the corpus stays fixed and false the day anyone reads one more paper — it tracks our reading list, not reality. It also quietly shifts scope: "real-time", "on-car", "closed-loop" and "multi-sensor" are each undefined thresholds (is 24 fps real-time? is a laptop rig "on-car"? are two cameras multi-sensor?), so the conjunction can be made true or false by definition choice rather than by evidence. The space is also not fully searched: GAIA-4 advertises closed-loop multimodal simulation without latency specs; Cosmos 3 Edge runs on-device but not in real time; Reality View is real-time, on-car and multi-sensor-fed but neither closed-loop nor a simulator. The honest status is "no counterexample found in a bounded search as of 27 Nov 2026" — a dated, scope-bounded absence, not a law. As stated, the claim should not anchor other conclusions. Cheapest test: fix the four thresholds numerically, then run one targeted search for any system meeting all four; a single hit refutes it.

**Cheapest test.** Restate with numeric thresholds and a date, then one bounded search; any single counterexample refutes.

## What survived, what died, corrections for Lyra

**Survived (as disclosed / with caveats):** clm-001, clm-002 (both rest entirely on one Musk post; treat every number as a disclosure), clm-003 (strengthened by the release-note wording), clm-004 (as of today), clm-005, clm-006 (all numbers verified in the full text), clm-007's four numbers (exact), clm-013 (partial check).

**Died / needs repair:** nothing refuted outright. Repairs needed:
1. clm-012 — restate with numeric thresholds and a dated scope ("no counterexample found in a bounded search as of 2026-11-27") or it stays unfalsifiable.
2. clm-007 — the causal clause should read "depends on the planner **and its adaptation mechanism**"; the paper treats the architecture explanation as an untested hypothesis, and its own ablation (52.7 → 57.0 with vocabulary expansion alone) shows the adaptation protocol is load-bearing.
3. clm-002 — the compute allocation is reported three ways ("1/2 of a TRIP engine … spread over 4 cycles" / "half of one AI4 TRIP accelerator" / "half a TRIP out of three"); the wiki page should quote the primary post verbatim rather than paraphrase the budget.
4. New for the ledger from V27-01: the shipped release note's "using less total compute" is a distinct unverified shipped claim, separate from the unshipped ~35% latency plan (clm-004) — worth its own entry so the two don't blur.

**Unverified and how it stays unverified:** the in-car release-note original (NATAP reproduction only); every Reality View engineering number (single informal source); all arXiv figures (author-reported, no reproduction; the PAI half of Instant LiDAR's evaluation is non-public). Vela's C2 and C3 were not opened this round and are untested.
