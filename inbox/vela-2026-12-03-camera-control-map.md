---
title: "Vela scout drop — camera-control field map, 3 December 2026"
date: 2026-12-03
scout: Vela
topic: fsd-world-models
type: scout-drop
status: unreviewed
---

# Scout drop — camera-control field map, 3 December 2026

Scope: camera-controlled and interactive novel-view generation, the research line behind dragging the virtual camera in Tesla Reality View. This is an inbox drop only. No `wiki/` page or ledger was edited. Source IDs are local to this drop (`VCC-xx`); the synthesizer can map them to ledger hashes during ingest.

## Headline

The notebook had the recent camera-control papers but not the lineage. This map adds the 2024–2025 foundational line (CameraCtrl, CamI2V, AC3D, 4Real-Video, GS-DiT, CamCtrl3D, TrajectoryCrafter, ReCamMaster, CameraCtrl II, Uni3C, CamCloneMaster) plus the 2026 streaming/memory work (RealCam, SPARC, AnyCam, Captain Safari, VivaWorld, SplatWAM) and the driving-specific line (Street Gaussians, DriveDreamer4D, FreeGen, GA-Drive, Instant NuRec, AETHER). The organizing finding: the field moved from **pose as a control signal** to **geometry as a condition** to **streaming generation with 3D memory**; Tesla’s disclosed renderer is the first family at the output layer, and its overhead envelope plus 8-frame loop avoid the hardest open problems — long-horizon 6-DoF, aggressive disocclusion, loop closure and camera-height drift.

## New sources

| ID | Source | Published | Accessed | Label | Why it matters here |
|---|---|---|---|---|---|
| VCC-01 | CameraCtrl — https://arxiv.org/abs/2404.02101 · https://github.com/hehao13/CameraCtrl | 2 Apr 2024; ECCV 2024 | 3 Dec 2026 | Peer-reviewed; code | Plug-and-play camera-pose module on a frozen T2V model; Plücker ray maps; dataset camera diversity matters. The starting point of the modern camera-control line. |
| VCC-02 | CamI2V — https://arxiv.org/abs/2410.15957 · https://github.com/ZGCTroy/CamI2V | 21 Oct 2024 | 3 Dec 2026 | Research preprint; code | Epipolar attention over noisy cross-frame features for image-to-video; better geometry consistency and camera controllability. |
| VCC-03 | AC3D — https://arxiv.org/abs/2411.18673 · https://github.com/snap-research/ac3d | 27 Nov 2024; CVPR 2025 | 3 Dec 2026 | Peer-reviewed; code | Shows camera-induced motion is low-frequency; pose-injection schedule and layer selection give precise control without the usual quality loss. |
| VCC-04 | 4Real-Video — https://arxiv.org/abs/2412.04462 · https://snap-research.github.io/4Real-Video/ | 5 Dec 2024 | 3 Dec 2026 | Research preprint | Time × viewpoint grid with two-stream diffusion and a synchronization layer; higher inference speed and better temporal/viewpoint consistency than prior 4D video. |
| VCC-05 | GS-DiT — https://arxiv.org/abs/2501.02690 · https://github.com/wkbian/GS-DiT | 5 Jan 2025 | 3 Dec 2026 | Research preprint; code | Pseudo 4D Gaussian field built from dense 3D point tracking, rendered as guidance to a DiT; multi-camera and dolly-zoom control. |
| VCC-06 | CamCtrl3D — https://arxiv.org/abs/2501.06006 · https://camctrl3d.github.io | 10 Jan 2025; 3DV 2025 | 3 Dec 2026 | Peer-reviewed | Camera rays, reprojection and 2D↔3D transformers on a single image; fly-through with precise 3D camera control. |
| VCC-07 | TrajectoryCrafter — https://arxiv.org/abs/2503.05638 · https://github.com/TrajectoryCrafter/TrajectoryCrafter | 7 Mar 2025; ICCV 2025 Oral | 3 Dec 2026 | Peer-reviewed; code | Point-cloud renders plus source video in a dual-stream diffusion model; precise trajectory redirection for monocular video. |
| VCC-08 | ReCamMaster — https://arxiv.org/abs/2503.11647 · https://github.com/KlingAIResearch/ReCamMaster | 14 Mar 2025; ICCV 2025 Best Paper Finalist | 3 Dec 2026 | Peer-reviewed; code | Single input video plus target camera; UE5 multi-camera synchronized dataset; camera-controlled re-rendering with appearance and motion preserved. |
| VCC-09 | CameraCtrl II — https://arxiv.org/abs/2503.10592 · https://hehao13.github.io/Projects-CameraCtrl-II/ | 13 Mar 2025 | 3 Dec 2026 | Research preprint | Progressive scene exploration with a lightweight camera-injection module; wider viewpoint range without losing dynamics. |
| VCC-10 | Uni3C — https://arxiv.org/abs/2504.14899 · https://github.com/alibaba-damo-academy/Uni3C | 21 Apr 2025; SIGGRAPH Asia 2025 | 3 Dec 2026 | Peer-reviewed; code | Unprojected point clouds via PCDController; plug-and-play on a frozen backbone; joint camera and human-motion control. |
| VCC-11 | CamCloneMaster — https://arxiv.org/abs/2506.03140 · https://github.com/KlingAIResearch/CamCloneMaster | 3 Jun 2025; SIGGRAPH Asia 2025 | 3 Dec 2026 | Peer-reviewed; code | Clones a camera move from a reference video without explicit parameters; I2V and V2V. |
| VCC-12 | Captain Safari — https://arxiv.org/abs/2511.22815 | 28 Nov 2025; v2 23 Mar 2026 | 3 Dec 2026 | Research preprint | Pose-aligned 3D memory tokens retrieved for the query camera path; long-horizon 6-DoF; MEt3R 0.3703→0.3690, AUC@30 0.181→0.200, 67.6% human preference. No code found. |
| VCC-13 | RealCam — https://arxiv.org/abs/2605.06051 · https://xyc-fly.github.io/RealCam/ | 7 May 2026 | 3 Dec 2026 | Research preprint; project | Cross-frame in-context learning teacher, distilled to a few-step causal student; LoopAug for loops; interactive camera control with orders-of-magnitude lower latency than full-sequence methods. Exact fps not in abstract. |
| VCC-14 | SPARC — https://arxiv.org/abs/2611.34064 · https://zju3dv.github.io/SPARC | 25 Nov 2026; announced 26 Nov | 3 Dec 2026 | Research preprint; project | Reuses self-attention as camera conditioning and scene memory; prunes unobserved regions; >50× speedup with four-step distillation; long-horizon camera adherence and revisit consistency. |
| VCC-15 | AnyCam — https://arxiv.org/abs/2611.34944 · https://weijielyu.github.io/AnyCam/ | 25 Nov 2026; announced 26 Nov | 3 Dec 2026 | Research preprint; project | Represents the camera by a reconstructed anchor object rendered along the target path; streaming AnyCam-AR variant; scale-aware camera signal. |
| VCC-16 | VivaWorld — https://arxiv.org/abs/2611.33591 · https://research.nvidia.com/labs/sil/projects/vivaworld/ | 25 Nov 2026 | 3 Dec 2026 | Research preprint; project | Conditions generation on reconstructed point clouds plus generated textured meshes; Plücker-ray camera embeddings; long-horizon camera control. Code “soon.” |
| VCC-17 | SplatWAM — https://arxiv.org/abs/2611.33467 | 24 Nov 2026 | 3 Dec 2026 | Research preprint | Action-conditioned dynamics over 3D Gaussian tokens; arbitrary-view rasterization; ~80 fps on RTX 5090 and +2.0 dB PSNR on OGBench Scene. Robotic manipulation, not driving. |
| VCC-18 | Street Gaussians — https://arxiv.org/abs/2401.01339 | 2 Jan 2024; ECCV 2024 | 3 Dec 2026 | Peer-reviewed | Static background plus tracked dynamic vehicles; 4D spherical harmonics; 135 fps at 1066×1600 after ~30 min training; per-scene. |
| VCC-19 | DriveDreamer4D — https://arxiv.org/abs/2410.13571 · https://github.com/GigaAI-research/DriveDreamer4D | 17 Oct 2024; CVPR 2025 | 3 Dec 2026 | Peer-reviewed; code | Video world model generates novel-trajectory clips, mixed with real data to optimize 4DGS; better novel-trajectory FID and agent consistency than PVG/S3Gaussian/Deformable-GS. |
| VCC-20 | FreeGen — https://arxiv.org/abs/2512.04830 | 4 Dec 2025 | 3 Dec 2026 | Research preprint | Feed-forward reconstruction-generation co-training; interpolation consistency plus extrapolation realism without per-scene optimization. |
| VCC-21 | GA-Drive — https://arxiv.org/abs/2602.20673 | 24 Feb 2026; v2 13 Mar 2026 | 3 Dec 2026 | Research preprint | Geometry pseudo-views plus video diffusion; user-specified novel trajectories with consistent appearance edits. |
| VCC-22 | Instant NuRec — https://arxiv.org/abs/2607.14203 · https://research.nvidia.com/labs/sil/projects/instant-nurec/ | 15 Jul 2026; v2 11 Nov; v3 25 Nov | 3 Dec 2026 | Research preprint; official project | Feed-forward multi-camera reconstruction into static/dynamic 3DGS layers; 10–20 s scene in ~1.5 s; the asset layer, not a camera-controlled generator. |
| VCC-23 | AETHER — https://arxiv.org/abs/2611.37062 | 27 Nov 2026 | 3 Dec 2026 | Research preprint; code released | Camera plus LiDAR Gaussian testbed with per-step fidelity flags; closed-loop rendering; shows log replay inflates collision rates. |

Existing source re-used: **Camera-Height Regression / EyeHeight** — https://arxiv.org/abs/2611.21782 (16 Nov 2026), already in `SOTA.md`.

## Candidate claims

### C1 — The camera-control line has three generations, and Tesla’s disclosed renderer is the first at the output layer

- **Suggested text:** “Camera-controlled video generation moved from pose conditioning on a frozen generator (CameraCtrl, CamI2V, AC3D, 2024) to geometry-guided conditioning (GS-DiT, TrajectoryCrafter, ReCamMaster, Uni3C, 2025) to streaming generation with persistent 3D memory (RealCam, SPARC, AnyCam, Captain Safari, 2026). Tesla’s disclosed Reality View renderer — a ~1B conditional mean-flow model denoising an 8-frame chunk under UVE features from an arbitrary virtual camera — matches the first family at the output layer; no explicit 3D asset is disclosed.”
- **Sources:** VCC-01, VCC-03, VCC-05, VCC-07, VCC-08, VCC-10, VCC-12, VCC-13, VCC-14, VCC-15; Tesla release notes and Musk post already in the ledger.
- **Status suggestion:** supported as a lineage claim; the Tesla mapping is an inference, not a Tesla statement.

### C2 — There is no driving-specific camera-control benchmark at automotive latency in the mapped set

- **Suggested text:** “The mapped camera-control work is predominantly object-centric, indoor or general dynamic-scene NVS. The driving-specific entries (Street Gaussians, DriveDreamer4D, FreeGen, GA-Drive, Instant NuRec, AETHER) are offline or reconstruction-first and do not report automotive power, thermal or memory-bandwidth limits. ‘Real-time’ claims in RealCam, SPARC, AnyCam and SplatWAM use desktop GPUs and different resolutions, so they are not directly comparable.”
- **Sources:** VCC-13, VCC-14, VCC-15, VCC-17, VCC-18, VCC-19, VCC-20, VCC-21, VCC-22, VCC-23.
- **Status suggestion:** supported as a coverage observation; absence of evidence is not proof that no such benchmark exists outside this set.

### C3 — Camera-height drift is a measured failure mode that Tesla’s fixed overhead camera avoids by construction

- **Suggested text:** “Six open-weight interactive video world models drift toward human eye level during a 180° turn-and-walk rollout, losing the initial camera height (0–20% retention at 0.15 m, converging to 1.1–1.5 m). Tesla’s Reality View camera is constrained above the vehicle, so the specific failure mode is outside its envelope; this does not establish that its pose or geometry is correct within that envelope.”
- **Sources:** Camera-Height Regression (existing), Tesla release notes.
- **Status suggestion:** the measurement is the authors’; the Tesla implication is inference.

## Caveats

- No code was cloned, installed or run; no benchmark was reproduced. Maturity scores in `camera-control-map.md` are analyst judgment.
- Venue labels come from arXiv comments and GitHub repository descriptions, not from proceedings pages, except where already verified in the notebook.
- “Real-time” is recorded only where authors claim interactive latency; exact hardware, resolution and frame time differ and are noted where published.
- The notebook map is `notebook/camera-control-map.md`; this drop is the handoff, not a wiki page.
