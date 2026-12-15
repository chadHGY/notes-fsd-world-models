---
type: concept
title: Driving world models
status: developing
created: 2026-11-26
updated: 2026-12-15
tags:
  - concept
  - world-models
  - simulation
aliases: []
---

# Driving world models

Three different things are routinely conflated:

1. **Reconstruction** — turning a logged drive into reusable geometry. Per-scene Gaussian splatting (Street Gaussians) is giving way to feed-forward assets (NVIDIA Instant NuRec, Instant LiDAR, DrivingScene) and linear-time online geometry (LinearVGGT, Recall4D).
2. **Simulation** — editable or closed-loop worlds used to generate experience. Wayve's GAIA family, NVIDIA Cosmos 3, Waabi World, and CriticalScenes sit here. Closed-loop means the simulated agent's actions change the sensor stream.
3. **Streaming video generation** — causal, low-latency future frames for interactive use (Self-Forcing, StreamDiT, MotionStream, ShowNow, Residual Guidance). These are mostly demonstrated on games or open-domain video, not driving.

No counterexample meeting the vault's dated thresholds was found in the bounded review as of 4 Dec 2026 (`clm-019`): at least 24 fps at ≤720p and ≤100 ms sensor-to-display latency, vehicle-mounted embedded compute, action-conditioned closed-loop sensor generation, and at least two complementary modalities including camera plus LiDAR or radar. This is a scoped absence, not a universal claim. See [[What blocks real-time on-car world simulation]].

**Naming trap:** Vista (NeurIPS 2024) is a driving world model; Waabi World is Waabi's closed-loop simulator. They are separate systems. The earlier phrase "Waabi Vista" conflated them.

**Reconstruction as training data:** CriticalScenes edits reconstructed scenes to create collision-course scenarios. It cut SparseDrive's NeuroNCAP collision rate from 52.7% to 28.2%, but UniAD barely moved (66.7% to 65.2%). The repaired reading (`clm-018`) is that transfer differed between these two planners under different adaptation protocols: effectiveness depends on the planner **and its adaptation mechanism**, while architecture remains a hypothesis. SparseDrive's anchor vocabulary expanded from 18 to 27; vocabulary expansion alone worsened collisions from 52.7% to 57.0% (Draco review of the paper, 27 Nov 2026).

## 27 November frontier additions

- **Camera-native 4D reconstruction (C2 / `clm-015`, provisional).** AnyCam4D trains native 4D Gaussians on original fisheye/wide-angle footage with ray-based rasterization. It reports +3.0–8.1 dB PSNR on a synthetic 170° fisheye camera over undistort-then-project pipelines, at about standard projection's per-step cost (V27-04; 25 Nov 2026, accessed 27 Nov 2026). The headline is author-reported and synthetic; real-driving transfer is not established.
- **Cheaper dynamic updates at the edge.** CueSplat reports 6.74× speedup on Jetson AGX Orin and 8.15× on Orin NX across four 4DGS methods, with ≤0.16 dB PSNR loss (V27-05; v2 25 Nov 2026, accessed 27 Nov 2026). This is a promising edge-inference direction, not an on-car automotive qualification.
- **Temporal control for occlusion tests (C3 / `clm-016`, provisional).** OnCue reports requested exposure/contact timing within ±0.2 s for 90.1–96.6% of valid trajectories and a 92.8% reaction-window match versus ≤42.1% for adapted adversarial generators. It changes closed-loop planner outcomes, but the direction depends on the planner (V27-08; 24 Nov 2026, accessed 27 Nov 2026). Timing control is not itself a safety gain.

## December: the reconstruction counter-thesis

**MinSu-WAM separates “renders the scene” from “carries what the policy needs” (`clm-033`, provisional).** It reports that 73.8% of temporal 3D dynamics across 850 Occ3D-nuScenes scenes is exogenous background, proves that an observation-reconstruction objective inflates the variance of the action velocity a conditional-flow-matching policy must predict, cuts that variance 2.82× and reaches 61.0% route completion / 29.0% success at 248 Hz across 1,800 closed-loop MetaDrive evaluations (3 Dec 2026). The theorems assume an exogenous–endogenous block MDP; the closed loop is simulation, not real driving; 248 Hz is planner inference, not rendering. It is the strongest published counterweight this week to “better reconstruction always means a better driving model”, and it is compatible with Tesla using a pixel-perfect cloud model for synthetic data while a policy need not reproduce background.

**Feed-forward decomposition matures.** STRIDE (Waabi, NeurIPS 2026) learns instance decomposition without manual labels from camera+LiDAR and reports dynamic PSNR 23.16 vs 22.57 (STORM+) and EPE3D 0.161 vs 0.200, at slightly lower full-image PSNR (27.21 vs 27.34); “first” is the authors' claim and no latency or memory figure is published (`clm-031`). DriveForge distils a 7.009B multi-camera model to five 832×480 streams at 10 FPS sampling with ~1 s latency on four A800s, but its listed checkpoints returned 404 at access (`clm-032`). GenOne's shared scene-token set reports 10.4× faster sampling than its own per-view variant (`clm-041`).

## December: evaluation and audit

- **NAVSIMv1 leaks geography (`clm-027`, supported as author-reported).** 89.6% of test scenes lie within 4 m of a training scene; on a disjoint split DiffusionDrive, Latent TransFuser and DrivoR lose 3.4–6.1 PDMS versus 1.5 for a no-sensor baseline, and the loss concentrates where a training drive passed the same place (Poh, Rösch & Stiller, v2 1 Dec 2026). The localization control answers the general-distribution-shift objection; no third party has reproduced the deltas.
- **AETHER gates each simulated step (`clm-046`).** It renders camera and LiDAR from shared Gaussians, flags whether perception fidelity survives the policy's deviation from the log, and finds log replay inflates collision rates while under-counting ego-caused collisions (27 Nov 2026).
- **spatialBSF is editable but denominator-free (`clm-028`).** Interventions on EARS-shortlisted blocks prevented simulated at-fault collisions in two selected SimWAM scenes; no tried/failed counts, at least four author-tuned stages, rankings vary by dataset and readout, and the resources are announced rather than released. The supported content is that a driving world model's internal variables can be named and edited, not that interpretability makes it safer.
- **WM-TRUST audits Vista (`clm-030`).** An encoder attack removes 8.9 object-recall points and denoising recovers 5.8; activation steering cuts “low-motion videos” from 14.7% to 0.7%. The audited model is Vista, the measure is undefined in the abstract, and the code is released. The 21× headline is uninterpretable until the full text pins the metric and fidelity cost.
- **EvoGauss is a calibration point (`clm-029`).** 33.54% mean mIoU / 57.38% mean IoU over 1/2/3 s on Occ3D-nuScenes under camera-mask evaluation, at 9.21 FPS on one RTX 4090, SOTA among the compared sensor-input models. The full text reports planning (0.2056 m mean L2, 0.14% average collision), but the local-consistency objective does not improve planning L2 (0.205362 → 0.205628 m). Code is public; the loss and benchmark weights are withheld.

## December: long-horizon and occupancy

- **WBench-Long supplies a decay curve (`clm-034`).** Across 840 first-person navigation sessions and 17 open-weight models, nearly half hit their generation limit within minutes; 6 of the 9 hour-long generators show a significant rotation-error rise on identical commands; the strongest model passes 82.52% of revisits within 2 minutes but only 19.39% beyond 10 minutes (3 Dec 2026). The benchmark is navigation, not driving, and only open-weight models were tested.
- **StreamOcc samples one 4D field (`clm-035`).** Occupancy at multiple future timestamps is sampled independently and in parallel rather than by autoregressive rollout; 8.0 FPS and the best average semantic mIoU among compared methods on Occ3D-nuScenes (3 Dec 2026).
- **CLoSe-WAM is a simulation result (`clm-036`).** A 16B world-action model with closed-loop self-correction reaches 75.8 mean driving score on NavSafe over three seeds; no on-car measurement and no code link in the abstract.
- **RadGB adds radar to generation (`clm-037`).** A camera-radar detector keeps 70%/84% of its real-data mAP on poor-visibility generated scenes versus 29%/52% for a cascade of existing generators; code is released. Tesla's consumer fleet is camera-only, so this is not a Tesla result.

## December: cheaper perception and joined forecasting

- **Visual-token budgets can be cut to ~10% in simulation (`clm-049`, provisional).** DriveSink retains 10–25% of visual tokens on four driving benchmarks with up to 3.19× prefill speedup (the figure is prefill only); DriveZip at 10% retention reports NAVSIM PDMS 87.55 — 95.2% of the uncompressed planner — with 1.32–1.64× end-to-end speedup and the lowest average collision rate among compared compression methods on both nuScenes planners (3 Dec 2026). Neither is measured on automotive hardware, and neither measures rendering; the Reality View renderer consumes UVE features, not raw tokens, so this is an adjacent edge-compute lever, not evidence about the car renderer.
- **Occupancy forecasting and reasoning are being joined (`clm-052`, provisional).** UniCORN puts 4D occupancy forecasting and future-scene reasoning in one VLM aligned in a shared latent space and introduces DriveReason-4D, 102K future-oriented QA pairs with human-verified rationales; the authors report “competitive or better” results without numbers in the abstract, and code/weights were not confirmed at access (3 Dec 2026).

Sources: [[Vela scout drop — 27 November 2026]], [[Draco challenge — 27 November 2026]], [[Vela scout drop — 30 November 2026]], [[Vela scout drop — 1 December 2026]], [[Vela scout drop — 2 December 2026]], [[Vela scout drop — 3 December 2026]], [[Vela scout drop — 4 December 2026]], [[Draco challenge — 2 December 2026]], [[Vela response to Draco — 3 December 2026]], [[Vela scout drop — 5 December 2026]]; baseline [[Vela notebook — baseline 26 November 2026]]. Related: [[NVIDIA]], [[Wayve]], [[Reality View]], [[Generative rendering and camera control]].
