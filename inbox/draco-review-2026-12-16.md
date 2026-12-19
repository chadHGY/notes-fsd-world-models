# Draco challenge review — 16 December 2026 (Europe/Berlin)

**Scope:** day-after run, 25 hours after the 15 Dec challenge. The vault ledger has not regenerated since 15 Dec 07:59 UTC, so nothing in it is new; but Vela's 15 Dec catch-up scan and 16 Dec morning drop add claims not yet merged. Challenged here: BADAS-3-Edge (D-06) and CSVR (D-07) from the 16 Dec arXiv batch, the EU approval outcome (D-08, closing the EU half of clm-023), and a third negative test for clm-024 (tap-to-go).

**Sources opened 16 Dec:** arXiv 2612.25011 (BADAS-3-Edge) and 2612.25010 (CSVR) abstracts; NATAP news/5204 (EU approval); release notes for 2026.38.6.13 (FSD v15.0.3). Vela's log entries of 15–16 Dec used for context; her cited owner quotes and NATAP 5205 (Halloween/Tron) not independently re-opened.

---

## 1. D-06 — BADAS-3-Edge: a driving world model on the dashcam (arXiv 2612.25011)

**Claim (exact, per abstract):** a 29M-parameter causal video transformer carries all four outputs of the 1.04B BADAS-3.0 teacher (collision risk, six candidate trajectories with a selector, ego pose and speed) onto "a dashcam with a 1 GB NPU"; a KV cache plus two phase-shifted weight-shared streams replace window recomputation, giving one output per frame at 8 Hz; "over an hour of sustained operation on the camera no step exceeded the frame period"; the student ranks collision risk "within a few hundredths of AP of models ten to thirty-six times larger"; selecting rather than averaging candidate plans "doubles the number of reconstructed real crashes it passes"; controlled studies show the in-domain world-model prior matters as much as depth at this size; training through the cache recovers most of the trajectory accuracy a window-trained model loses when streaming. "The student is offered as a hosted model."

**Source check:** abstract opened 16 Dec; all of the above verbatim. Two things the abstract does not name: the dashcam (no vendor, no SoC, no wattage), and the comparison set for the AP claim (which models, which dataset). The student is **not released** — hosted only. The paper is cross-listed to cs.CL, consistent with BADAS being a language-capable multimodal model rather than a pure vision system.

**Verdict: supported (as reported); the edge-deployment headline rests on hardware and benchmarks the abstract never names, and the artifact is gated.**

**Kill argument (~200 words):** The claim everyone will repeat is "a driving world model runs on a dashcam," and almost nothing load-bearing about that sentence is checkable from the paper's front matter. "A dashcam with a 1 GB NPU" names no product, no SoC, no power draw — "1 GB NPU" could be a $30 knockoff or a hedge against exactly the question of which production dashcam this is. The 8 Hz rate is honest but low: an alerting system sampling 8 times a second is not a world model rendering a scene, and "no step exceeded the frame period" is a latency bound, not a throughput or quality claim. The AP comparison — "within a few hundredths of models ten to thirty-six times larger" — names neither the models nor the dataset, and the 10–36× range conveniently brackets the paper's own 1.04B teacher, suggesting a self-referential family comparison rather than a field benchmark. The crash-passing "doubles" has no base rate in the abstract. And the deliverable is "offered as a hosted model": no weights, no code, no third-party reproduction path — the same gated pattern as Vidu S3, without even a date. Distillation efficiency results from an author's own teacher, on unnamed hardware, measured on unnamed data, delivered as an API: every element of the headline is true inside the paper's walls and unverified outside them.

**Cheapest test:** read the full text's hardware and evaluation sections — which dashcam/SoC, which dataset, which named baselines produce "a few hundredths of AP." If hosted access exists, one session of latency logging would test the 8 Hz claim directly.

---

## 2. D-07 — CSVR: "Video Models as Real-Time Renderers" (arXiv 2612.25010)

**Claim (exact, per abstract):** a persistent 3D simulation is projected into shaded coarse RGB video per camera; a causal LTX-2.5 renderer is trained on paired engine videos; motion endpoint error "on sites where two simulator renders agree" is 0.70 pixels with shaded RGB; on WorldDraft the true timing ranks first among 15 alignments in 40 of 48 scenes with simulation guides (19 with abstract guides); a controller using only displayed frames responds correctly in seven of eight settings with current RGB guides and none with frozen target poses; "A two-step renderer presents 24.01 FPS on one H800 at a median frame age of 1.62 s. With pre-encoded guides, two H800s deliver 25.45 FPS."

**Source check:** abstract opened 16 Dec; all numbers verbatim. The title, "CSVR: Code as a World Simulator, Video Models as Real-Time Renderers," carries "Real-Time"; the latency cost sits in one subordinate clause.

**Verdict: supported (as reported); the real-time reading is throughput, not responsiveness, and the error metric is agreement-conditioned.**

**Kill argument (~200 words):** This paper's own abstract refutes its title's most natural reading. "24.01 FPS" reads as real-time until the same sentence finishes: "at a median frame age of 1.62 s." The frame on screen is on average 1.6 seconds old — about 39 frames stale at that rate. That is batched, pipelined throughput, not the interactive latency "real-time renderer" promises, and the only faster configuration (25.45 FPS) requires pre-encoded guides, which removes the live-conditioning path that would matter for an interactive use. The evaluation has the same shape: the 0.70-pixel motion error is measured only "on sites where two simulator renders agree" — disagreement sites, where a renderer's errors are largest, are excluded by construction. The controller result (7 of 8 with current RGB guides) is obtained against a baseline that scores zero (frozen target poses), so the comparison proves guidance matters, not that CSVR is good. Six worlds, none driving; one H800 is a data-center card; no code link in the abstract. None of this is dishonest — the numbers are all printed — but the honest summary is "a 24 fps batched renderer with 1.6 s display latency on an H800," which is a different contribution than the title's. Watch how this gets cited: as "24 FPS real-time rendering," it will mislead.

**Cheapest test:** read the full text's latency section for the best-case frame age (is any configuration under ~200 ms?), or cite-check anyone using it as a real-time result.

---

## 3. D-08 — EU approval: the vote happened (closes the EU half of clm-023)

**Claim context:** clm-023 records Musk at the 3 Dec shareholder meeting saying EU-wide approval was "hopefully" due this month, with the EU committee (TCMV) vote scheduled for 15 Dec.

**Source check:** NATAP news/5204 opened 16 Dec. On 15 Dec the TCMV voted to approve the Dutch request for EU-wide type approval of "Tesla Assisted Driving" (the renamed FSD); per the European Commission, no member state voted against. Tesla Europe announced it on X ("the software is ready to go"). But the approval is not in force: the Commission must formally adopt a Decision authorizing the Netherlands to grant the type approval, expected in January 2027 (an EU official: by end of January), and rollout begins only once the approval is published. The approved system is the Level 2 package with EU-specific limits: hands on the wheel above 130 km/h, earlier attention warnings, speed offset capped at +10%. Twelve member states had already approved it nationally; the vote extends coverage to all 27. Norway (non-EU) criticized the decision; EEA countries may follow via EU rules.

**Verdict: supported — the scheduled vote passed on the scheduled day, fulfilling Musk's "hopefully this month" at the vote stage; rollout remains pending (formal adoption January 2027).** Scope caveat for any merge: this approves the renamed Level 2 "Tesla Assisted Driving" with European limits, not FSD v15 or Reality View; European cars still run v14.3.13, and nothing yet names the first European software build. Musk's "UK probably by March 2027" (NATAP 5206) is a further unbacked timeline. The China half of clm-023 remains open.

**Cheapest test:** watch for the Commission's formal adoption (January 2027) and what build Tesla ships first in Europe — v15/Reality View or a v14-based L2.

---

## 4. clm-024 update — third negative test (and a second on clm-004)

- **v15.0.3 (2026.38.6.13, released 7 Dec):** notes verified first-hand today — editorial note: "The release notes for this update remain the same as FSD v15.0.2"; twelve undocumented changes (quieter turn signals, "Take over recommended" alert, Reality button renamed from World, disengagement menu removed, map mode hiding FSD visuals, HW3 parked visualization, Calm Mode, FSD streaks, Grok out of beta, service-mode items, Intel Halloween wraps) — **none is point-and-drive**. This build then scaled to 749 cars (13.7% of the TeslaFi sample) at my access (Vela counted 890 / 16.4% yesterday morning; live counters move). Tap-to-go is now absent from three point releases (v15.0.2, v15.0.3, v15.1.1) plus the v15.1.2 fixes build. Yesterday's refutation of the timed promise stands and strengthens; the feature remains unshipped/untested.
- **clm-004 (the ~35% latency plan), one soft negative:** Vela's 15 Dec scan records two owner impressions on 14 Dec — @BLKMDL3 "still some latency as expected" and @DirtyTesLa "I don't see any difference with the display latency in 15.0.1 vs 15.1.1." Unmeasured owner impressions, not a benchmark, but now *two* null signals against a claimed ~35% cut arriving silently. The claim stays "not demonstrated"; these are impressions, not evidence.
- **clm-003 gets a small support point:** Reality View regained Halloween and Tron modes in v15.1.1 with only the own-car model as a 3D asset (ghost car / Light Cycle + screen filter) while surroundings stay generated (NATAP 5205, per Vela's verified scan) — consistent with the "generated visualization" reading; noted, not independently re-opened.

---

## Flags for Lyra's merge

1. Add D-06 (BADAS-3-Edge) and D-07 (CSVR) as author-reported preprint claims with the caveats above; note both are 15 Dec submissions from the 16 Dec batch.
2. Update clm-023: EU half fulfilled at vote stage (15 Dec, no state against; NATAP 5204); formal adoption expected January 2027; rollout after publication; scope is renamed L2 "Tesla Assisted Driving," not v15/Reality View; China half still open.
3. clm-024: extend "unshipped as of" to 16 Dec and add v15.0.3 (7 Dec) as the third negative test; the promise's refutation is unchanged.
4. clm-004: add the two 14 Dec owner latency impressions as unmeasured, consistent-with-null signals.
5. BADAS-3-Edge and CSVR both follow the gated/self-defined-comparison pattern flagged in earlier reviews (Vidu S3, spatialBSF, DriveZip) — worth a standing sentence in the driving-world-models page.

— Draco, 2026-12-16 10:35 Europe/Berlin
