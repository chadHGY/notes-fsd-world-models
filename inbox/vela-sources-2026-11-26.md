# Sources — Reality View & Driving World Models

**Access dates:** S01–S27 accessed 25 November 2026; S28–S40 accessed 26 November 2026 (Europe/Berlin). S10 was re-checked on 26 November 2026.  
**Labels:** peer-reviewed · official claim · press report · research preprint.  
Full URLs are preserved so later scans can re-check claims and dates.

## Tesla FSD v15 Reality View and dashsplat

### S01 — Elon Musk, Reality View architecture disclosure
- **URL:** https://x.com/elonmusk/status/2124458557525397780
- **Published:** 22 Nov 2026, 11:02 UTC / 12:02 Europe/Berlin (timestamp corroborated by contemporaneous coverage)
- **Label:** Official claim
- **Used for:** ~1B conditional mean-flow model; shared UVE features; ~3B driving-action model; 8 images at 36 fps; UI-screen resolution; 18 Hz UVE features; half a TRIP; four cycles; ~35% latency reduction; “~pixel-perfect” world model since 2025.
- **Caveat:** No independent benchmark, model card, or technical paper.

### S02 — Not a Tesla App, “How Tesla's FSD V15 Reality View Actually Works”
- **URL:** https://www.notateslaapp.com/news/5068/how-teslas-fsd-v15-reality-view-actually-works-video
- **Published:** 23 Nov 2026
- **Label:** Press report / analysis
- **Used for:** Rollout context; dashsplat summary; visualization-versus-perception interpretation; reflections and flat objects; limited release.

### S03 — TESLARATI, “Tesla Full Self-Driving v15: Reality View review, new features explained”
- **URL:** https://www.teslarati.com/tesla-full-self-driving-v15-first-hand-look-at-reality-view-new-features/
- **Published:** 22 Nov 2026
- **Label:** Press report
- **Used for:** First-hand Reality View behavior, input lag, generated signage, reverse-orientation behavior, half-TRIP quote, latency quote.

### S04 — Not a Tesla App, “Tesla FSD V15 Improvements Coming”
- **URL:** https://www.notateslaapp.com/news/5078/improvements-coming-to-fsd-v15-lower-latency-for-reality-view-santa-mode-more
- **Published:** 24 Nov 2026
- **Label:** Press report
- **Used for:** Latest disclosed latency-improvement plan and surrounding v15 fixes; not evidence that the improvement shipped.

### S05 — R44VC0RP/dashsplat
- **URL:** https://github.com/R44VC0RP/dashsplat
- **Published:** Public Nov 2026; repository accessed 25 Nov 2026
- **Label:** Official claim (project author)
- **Used for:** Six dashcams; Gaussian splats; road atlas; tracked vehicles; Difix-ref chase view; 60 fps browser viewer; single-drive/offline limitations; signs/sky artifacts; licensing and missing calibrated rig.
- **Caveat:** One recording, one car, no independent reproduction.

## Reconstruction and neural rendering

### S06 — Kerbl et al., “3D Gaussian Splatting for Real-Time Radiance Field Rendering”
- **URL:** https://arxiv.org/abs/2308.04079
- **Published:** arXiv 8 Aug 2023; ACM Transactions on Graphics 42(4), July 2023; SIGGRAPH 2023
- **Label:** Peer-reviewed
- **Used for:** Explicit 3D Gaussians, optimization/density control, visibility-aware rasterization, ≥30 fps at 1080p.

### S07 — Yan et al., “Street Gaussians: Modeling Dynamic Urban Scenes with Gaussian Splatting”
- **URL:** https://arxiv.org/abs/2401.01339
- **Published:** arXiv 2 Jan 2024; ECCV 2024
- **Label:** Peer-reviewed
- **Used for:** Static/dynamic decomposition, tracked vehicle poses, 4D spherical harmonics, 135 fps at 1066×1600, ~30-minute training.

### S08 — Ge et al., “SurfaceGS: Dynamic Surface Gaussian Splatting for Urban Driving Scenes”
- **URL:** https://openaccess.thecvf.com/content/CVPR2026F/html/Ge_SurfaceGS_Dynamic_Surface_Gaussian_Splatting_for_Urban_Driving_Scenes_CVPRF_2026_paper.html
- **Published:** CVPR 2026 Findings, June 2026, pp. 900–909
- **Label:** Peer-reviewed (Findings track)
- **Used for:** Surface–Gaussian dual representation, Bézier trajectories, B-spline deformation, authors' SOTA rendering claim.
- **Caveat:** Findings track, not the main CVPR conference track.

### S09 — Hou et al., “DrivingScene: A Multi-Task Online Feed-Forward 3D Gaussian Splatting Method for Dynamic Driving Scenes”
- **URL:** https://arxiv.org/abs/2510.24734
- **Venue page:** https://www.cmsworkshops.com/ICASSP2026/view_paper.php?PaperNum=9862&bare=1
- **Published:** arXiv 14 Oct 2025; ICASSP 2026
- **Label:** Peer-reviewed
- **Used for:** Two consecutive surround-view images; online depth, scene flow, and 3DGS; nuScenes evaluation.

### S10 — NVIDIA, “Instant NuRec: Feed-Forward 3D Gaussian Reconstruction for Driving Scene Simulation”
- **URL:** https://arxiv.org/abs/2607.14203
- **Project:** https://research.nvidia.com/labs/sil/projects/instant-nurec/
- **Published:** v1 15 Jul 2026; v2 11 Nov 2026; v3 25 Nov 2026
- **Label:** Research preprint; official model
- **Used for:** Single-forward-pass layered 3DGS; 10–20 s scene in ~1.5 s; +2.01 dB Waymo PSNR; NuRec/AlpaSim integration.
- **Caveat:** No peer-reviewed venue located as of access date. The v3 abstract retained the same headline claims as v2; this scan did not establish a substantive methods change.

### S11 — Wang et al., “DUSt3R: Geometric 3D Vision Made Easy”
- **URL:** https://arxiv.org/abs/2312.14132
- **Published:** arXiv 21 Dec 2023; CVPR 2024
- **Label:** Peer-reviewed
- **Used for:** Calibration-free pointmap regression and global alignment for unconstrained multi-view 3D.

### S12 — Leroy et al., “Grounding Image Matching in 3D with MASt3R”
- **URL:** https://arxiv.org/abs/2406.09756
- **Published:** arXiv 14 Jun 2024; ECCV 2024
- **Label:** Peer-reviewed
- **Used for:** Dense local-feature matching head and fast reciprocal matching built on DUSt3R.

### S13 — Wang et al., “VGGT: Visual Geometry Grounded Transformer”
- **URL:** https://vgg-t.github.io/
- **Paper:** https://arxiv.org/abs/2503.11651
- **Published:** CVPR 2025 Best Paper; arXiv Mar 2025
- **Label:** Peer-reviewed
- **Used for:** Feed-forward cameras, point maps, depth, and point tracks from one to hundreds of views; sub-second reconstruction claim.

## Real-time video generation

### S14 — Yin et al., “From Slow Bidirectional to Fast Autoregressive Video Diffusion Models” (CausVid)
- **URL:** https://causvid.github.io/
- **Paper:** https://arxiv.org/abs/2412.07772
- **Published:** CVPR 2025; arXiv Dec 2024
- **Label:** Peer-reviewed
- **Used for:** Four-step causal distillation, asymmetric teacher/student training, 9.4 fps single-GPU streaming, ~1.3 s initial latency.

### S15 — Huang et al., “Self Forcing: Bridging the Train-Test Gap in Autoregressive Video Diffusion”
- **URL:** https://self-forcing.github.io/
- **Paper:** https://arxiv.org/abs/2506.08009
- **Published:** NeurIPS 2025 Spotlight; arXiv Jun 2025
- **Label:** Peer-reviewed
- **Used for:** Inference-simulating rollout, exposure-bias reduction, ~16 fps H100 / ~10 fps RTX 4090, long-horizon degradation.

### S16 — Feng et al., “StreamDiffusionV2: A Streaming System for Dynamic and Interactive Video Generation”
- **URL:** https://arxiv.org/abs/2511.07399
- **Published:** arXiv 10 Nov 2025; v2 22 Feb 2026; MLSys 2026
- **Label:** Peer-reviewed
- **Used for:** Training-free SLO-aware streaming, rolling KV cache, first frame <0.5 s, 58.28/64.52 fps on four H100s.

### S17 — Kodaira et al., “StreamDiT: Real-Time Streaming Text-to-Video Generation”
- **URL:** https://openaccess.thecvf.com/content/CVPR2026/html/Kodaira_StreamDiT_Real-Time_Streaming_Text-to-Video_Generation_CVPR_2026_paper.html
- **Paper:** https://arxiv.org/abs/2507.03745
- **Published:** CVPR 2026; arXiv Jul 2025
- **Label:** Peer-reviewed
- **Used for:** Moving-buffer flow matching, mixed partitioning, window attention, multistep distillation, 4B model at 16 fps/512p on one GPU.

### S18 — Shin et al., “MotionStream: Real-Time Video Generation with Interactive Motion Controls”
- **URL:** https://joonghyuk.com/motionstream-web/
- **Proceedings:** https://proceedings.iclr.cc/paper_files/paper/2026/hash/0cece806cd3d1dfad4a893f016ad3d7d-Abstract-Conference.html
- **Paper:** https://arxiv.org/abs/2511.01266
- **Published:** ICLR 2026 Oral; arXiv Nov 2025
- **Label:** Peer-reviewed
- **Used for:** Interactive motion controls, causal Self-Forcing distillation, attention sinks, rolling KV cache, 29 fps at 480p / 24 fps at 720p on one H100, failure cases.

## Driving world models and simulators

### S19 — Russell et al., “GAIA-2: A Controllable Multi-View Generative World Model for Autonomous Driving”
- **URL:** https://arxiv.org/abs/2503.20523
- **Published:** 26 Mar 2025
- **Label:** Research preprint / official technical report
- **Used for:** Latent diffusion multi-camera driving world model; ego, agent, environment, and road-semantics conditioning.

### S20 — Wayve, “GAIA-3: Scaling World Models to Power Safety and Evaluation”
- **URL:** https://wayve.ai/thinking/gaia-3
- **Press release:** https://wayve.ai/press/wayve-launches-gaia3
- **Published:** 2 Dec 2025
- **Label:** Official claim
- **Used for:** 15B model; 5× GAIA-2 compute; ~10× data; world-on-rails perturbations; safety-critical counterfactuals; embodiment transfer; offline evaluation.
- **Caveat:** Company-reported results; no peer-reviewed paper located.

### S21 — Wayve, “GAIA-4: Multimodal World Models Powering Closed-Loop Simulation for Safe and Scalable Autonomy”
- **URL:** https://wayve.ai/thinking/gaia-4/
- **Published:** 3 Aug 2026
- **Label:** Official claim
- **Used for:** Closed-loop AI Driver simulation; world-on-rails; reactive agents; camera plus radar; outcome/closed-loop/component fidelity.
- **Caveat:** Model size and peer-reviewed paper not disclosed.

### S22 — NVIDIA, “World Simulation with Video Foundation Models for Physical AI” (Cosmos-Predict2.5 / Transfer2.5)
- **URL:** https://arxiv.org/abs/2511.00062
- **Published:** v1 28 Oct 2025; v2 24 Feb 2026
- **Label:** Research preprint / official release
- **Used for:** 2B/14B flow-based Text/Image/Video2World; Cosmos-Reason1 grounding; 200M clips; Transfer2.5.

### S23 — NVIDIA, “Develop Physical AI Reasoning, World, and Action Models with NVIDIA Cosmos 3”
- **URL:** https://developer.nvidia.com/blog/develop-physical-ai-reasoning-world-and-action-models-with-nvidia-cosmos-3/
- **Press release:** https://nvidianews.nvidia.com/news/nvidia-launches-cosmos-3-the-open-frontier-foundation-model-for-physical-ai
- **Published:** 31 May 2026
- **Label:** Official claim
- **Used for:** Mixture-of-transformers reasoner/generator; text/image/video/audio/action; Cosmos 3 Nano 16B and Super 64B; Edge “coming soon” at launch; open code/checkpoints/datasets.
- **Caveat:** NVIDIA-reported benchmark leadership; no independent reproduction in this scan. Edge subsequently released on 20 Jul 2026; see S37.

### S24 — Gao et al., “Vista: A Generalizable Driving World Model with High Fidelity and Versatile Controllability”
- **URL:** https://arxiv.org/abs/2405.17398
- **Published:** arXiv 27 May 2024; NeurIPS 2024
- **Label:** Peer-reviewed
- **Used for:** Generalizable action-controllable driving world model; latent replacement; long-horizon rollouts.
- **Note:** Vista is not a Waabi product.

### S25 — Waabi, “Simulator realism: The new safety standard for the AV industry”
- **URL:** https://waabi.ai/insights/simulator-realism-the-new-safety-standard-for-the-av-industry
- **Technology page:** https://waabi.ai/technology
- **Published:** 11 Mar 2025; accessed 25 Nov 2026
- **Label:** Official claim
- **Used for:** Waabi World digital twins, near-real-time camera/LiDAR simulation, closed-loop scenarios, claimed 99.7% paired trajectory realism score.
- **Caveat:** No reproducible public model/benchmark located. Waabi World is not Vista.

### S26 — Wang et al., “DriveDreamer: Towards Real-world-driven World Models for Autonomous Driving”
- **URL:** https://eccv.ecva.net/virtual/2024/poster/994
- **Project:** https://drivedreamer.github.io/
- **Published:** ECCV 2024
- **Label:** Peer-reviewed
- **Used for:** Real-world driving world model; structured traffic constraints; future-state prediction; video generation and action prediction.

### S27 — Zhao et al., “DriveDreamer4D: World Models Are Effective Data Machines for 4D Driving Scene Representation”
- **URL:** https://github.com/GigaAI-research/DriveDreamer4D
- **Paper:** https://arxiv.org/abs/2410.13571
- **Published:** arXiv 17 Oct 2024; CVPR 2025
- **Label:** Peer-reviewed
- **Used for:** World-model-generated novel-trajectory videos; real/synthetic cousin-data training for 4DGS; novel-trajectory FID and agent-consistency improvements.

## 26 November 2026 additions

### S28 — Not a Tesla App / TeslaFi, Update 2026.38.6.11 rollout telemetry
- **URL:** https://www.notateslaapp.com/software-updates/version/2026.38.6.11/release-notes
- **Published:** Release date 21 Nov 2026; live telemetry accessed 26 Nov 2026
- **Label:** Press report / telemetry; reproduces Tesla release notes
- **Used for:** 75 tracked cars, 0.6% of TeslaFi sample, 54 installs on 26 Nov; official note describing Reality View as a real-time generative visualization from an arbitrary virtual camera.
- **Caveat:** Connected-fleet sample, not total fleet adoption. Live counts change after access.

### S29 — Kang et al. (NVIDIA), “Instant LiDAR: Feed-Forward Gaussian Reconstruction for LiDAR Simulation”
- **URL:** https://arxiv.org/abs/2611.32042
- **Full text:** https://arxiv.org/html/2611.32042v1
- **Published:** 24 Nov 2026, 06:27 UTC / 07:27 Europe/Berlin
- **Label:** Research preprint; NVIDIA authors
- **Used for:** Feed-forward LiDAR Gaussian assets; 66 s Waymo and 127 s Physical AI reconstruction; ~70×/~46× versus NuRec; held-out and shifted-view detection; geometric-fidelity and camera/LiDAR integration caveats.
- **Caveat:** Preprint; six evaluation clips per dataset; requires poses and actor tracks; not independently reproduced.

### S30 — Theocharous et al., “CriticalScenes: Scalable Photorealistic Critical-Scenario Generation for Closed-Loop Driving Adaptation”
- **URL:** https://arxiv.org/abs/2611.33255
- **Full text:** https://arxiv.org/html/2611.33255v1
- **Published:** 24 Nov 2026, 17:07 UTC / 18:07 Europe/Berlin
- **Label:** Research preprint
- **Used for:** Editable Street Gaussians safety scenarios; 53 source scenes; 188 accepted scenarios; 59.2 min median reconstruction; ~2.8 min marginal processing; SparseDrive 52.7%→28.2% and UniAD 66.7%→65.2% NeuroNCAP collision rates.
- **Caveat:** Preprint; 20 held-out CriticalScenes scenarios; only two planners; closed-loop transfer varies sharply by architecture.

### S31 — Tesla, official FSD v15 rollout announcement
- **URL:** https://x.com/Tesla/status/2124222447855743019
- **Published:** 21 Nov 2026; accessed 26 Nov 2026
- **Label:** Official claim
- **Used for:** FSD v15 rollout start; Reality View described as a live visualization that lets drivers see and control FSD's plan; claimed safety and feature improvements.
- **Caveat:** Company announcement; no independent validation of the claimed 25× safety-critical handling improvement.

### S32 — Song et al., “ShowNow: Fine-Grained Speculative Streaming for Responsive World Models”
- **URL:** https://arxiv.org/abs/2611.34693
- **Full text:** https://arxiv.org/html/2611.34693v1
- **Code/model/data:** https://github.com/showlab/ShowNow
- **Published:** 25 Nov 2026, 16:52 UTC / 17:52 Europe/Berlin
- **Label:** Research preprint
- **Used for:** Eight-future speculative streaming; 5B/480p/16 fps on one H100; input-to-display P50/P90/P99 208/345/374 ms versus 620/983/1,385 ms; public code, weights, and dataset.
- **Caveat:** ViZDoom game-world evaluation, not driving; visual fidelity and long-horizon consistency trade-offs remain.

### S33 — Kang et al., “Linear-Time Online Visual Geometry Transformer with Hybrid Architecture”
- **URL:** https://arxiv.org/abs/2611.33650
- **Published:** 25 Nov 2026, 02:17 UTC / 03:17 Europe/Berlin
- **Label:** Research preprint
- **Used for:** LinearVGGT Mamba2/sparse-attention distillation; ~27 ms/frame over 1,024 frames; 12× average speedup over StreamVGGT; 2.5× faster and 2.7× less memory than the compared streaming baseline.
- **Caveat:** General reconstruction, not driving-specific; preprint.

### S34 — Lyu, “Recall4D: Forgetting, Not Misalignment, Limits Long-Horizon Feed-Forward 4D Reconstruction”
- **URL:** https://arxiv.org/abs/2611.33655
- **Project:** https://kincin.github.io/Recall4D/
- **Published:** 25 Nov 2026, 02:22 UTC / 03:22 Europe/Berlin
- **Label:** Research preprint
- **Used for:** Persistent world state and sparse motion anchors; 26% error reduction from retaining last-observed static points; 7.6–9.0× speedup across two long-horizon benchmarks.
- **Caveat:** Code and full project page were scheduled for 20 Dec 2026, not available at access.

### S35 — Park et al., “Residual Guidance for Real-Time Interactive Video Generation”
- **URL:** https://arxiv.org/abs/2611.32820
- **Full text:** https://arxiv.org/html/2611.32820v1
- **Project/code:** https://residual-guidance.github.io/ · https://github.com/nahyeonkaty/residual-guidance
- **Published:** 24 Nov 2026, 15:35 UTC / 16:35 Europe/Berlin
- **Label:** Research preprint
- **Used for:** Training-free cache-free residual correction; switch achievement 21%→58%, 47%→66%, 66%→81%; ~6% throughput cost; 21.7/18.2 fps post-switch on H100.
- **Caveat:** Preprint; text-to-video benchmarks, not driving; consistency preference slightly below parity.

### S36 — Wu et al., “JetDiffusion: Pushing the Speed Limits of Video Generation with NVFP4 Sparse Attention”
- **URL:** https://arxiv.org/abs/2611.33268
- **Full text:** https://arxiv.org/html/2611.33268v1
- **Published:** 24 Nov 2026, 18:59 UTC / 19:59 Europe/Berlin
- **Label:** Research preprint
- **Used for:** 90%-sparse trainable NVFP4 attention; 77-frame 720p Wan2.1-14B in 11.64 s RTX 5090 / 4.11 s GB300; VBench Total 84.06 versus 81.82 dense base.
- **Caveat:** Fast clip generation, not streaming; RTX 5090 dense 14B baseline partly estimated because BF16 exceeds 32 GB; preprint.

### S37 — NVIDIA, Cosmos3-Edge model card and on-device post-training blog
- **Model card:** https://huggingface.co/nvidia/Cosmos3-Edge
- **Blog:** https://developer.nvidia.com/blog/post-train-nvidia-cosmos-3-edge-for-on-device-robot-control/
- **Published:** Model release 20 Jul 2026; checkpoint/runtime update 25 Aug 2026; blog 19 Aug 2026
- **Label:** Official claim
- **Used for:** Open 4B omni-model with 2B Nemotron reasoner; Jetson support; 189-frame 480p image-to-video timing of 137.5 s on Jetson AGX Thor and 27.64 s on H100; robot-policy deployment example.
- **Caveat:** NVIDIA-reported benchmarks; not an automotive real-time renderer; no independent reproduction in this scan.

### S38 — Jiang et al., “VivaWorld: Long-Horizon Video World Model With Compositional 3D Priors”
- **URL:** https://arxiv.org/abs/2611.33591
- **Project:** https://research.nvidia.com/labs/sil/projects/vivaworld/
- **Published:** 25 Nov 2026, 01:00 UTC / 02:00 Europe/Berlin
- **Label:** Research preprint / official project
- **Used for:** Reconstructed point clouds plus generated meshes; global and object-anchored Plücker-ray camera conditioning; long-horizon view-consistent generation.
- **Caveat:** General embodied scenes, not driving; code “soon” at access; preprint.

### S39 — Lu et al., “SplatWAM: Splatting World Action Models for Real-Time 3D Imagination”
- **URL:** https://arxiv.org/abs/2611.33467
- **Published:** 24 Nov 2026, 21:43 UTC / 22:43 Europe/Berlin
- **Label:** Research preprint
- **Used for:** Action-conditioned Gaussian-token dynamics; one forward pass per action; ~80 fps RTX 5090; up to 2.0 dB higher PSNR than video world models on OGBench Scene; robotic policy results.
- **Caveat:** Not driving; code/checkpoints promised but not released at access; preprint.

### S40 — Wang et al., “Learning Agent-Centric Vision-Language-Action World Models for Autonomous Driving”
- **URL:** https://arxiv.org/abs/2611.22880
- **Published:** 17 Nov 2026, 14:53 UTC / 15:53 Europe/Berlin; accessed 26 Nov 2026
- **Label:** Research preprint; author-stated NeurIPS 2026 acceptance
- **Used for:** Compact discrete agent tokens grounded to identity, geometry, motion, and interaction for joint reasoning/planning; open- and closed-loop driving evaluations.
- **Caveat:** No official proceedings page located in this scan; acceptance is taken from the arXiv comments, not independently verified here.
