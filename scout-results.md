## arXiv Scan May 22-23

**Note:** arXiv API returned 0 results for date-filtered queries. Used web_fetch of arXiv HTML listings + GitHub API for verification. ~350+ papers scanned across cs.CV, cs.LG, cs.AI, cs.CL.

---

### Confirmed GitHub

| Paper | arXiv | GitHub | Stars | Venue | Notes |
|-------|-------|--------|-------|-------|-------|
| DecQ: Detail-Condensing Queries for Enhanced Reconstruction and Generation in Representation Autoencoders | 2605.22777 | Tianhang-Wang/DecQ | 4 | — | RAE improvement: extracts fine-grained VFM features via condenser modules, jointly generates with patch tokens. MIT license. |
| SegCompass: Exploring Interpretable Alignment with Sparse Autoencoders for Enhanced Reasoning Segmentation | 2605.22658 | ZhenyuLU-Heliodore/SegCompass | 6 | CVPR 2026 | SAE-based interpretable pathway for reasoning segmentation with CoT trace. Apache 2.0. Project page confirmed. |

---

### Project Page Only (no confirmed GH)

| Paper | arXiv | Project Page | Notes |
|-------|-------|-------------|-------|
| WorldKV: Efficient World Memory with World Retrieval and Compression | 2605.22718 | — | Training-free KV-cache management for autoregressive video diffusion. Matches full-KV fidelity at 2x throughput on Matrix-Game-2.0 & LingBot-World-Fast. No GH found. |
| ConvexTok: Tokenisation via Convex Relaxations | 2605.22821 | — | LP-based tokenizer (convex optimization). Improves BpB, intrinsic metrics. cs.CL. No GH found. |
| STAL: Spectral Tail Auxiliary Learning for AI-Generated Image Detection | 2605.22751 | — | Novel spectral tail uplift phenomenon for AI image detection. Frequency-domain method. No GH found. |
| AnyMo: Geometry-Aware Setup-Agnostic Modeling of Human Motion | 2605.22715 | — | Physics-grounded IMU simulation, graph encoder, LLM for motion-language. Zero-shot cross-device activity recognition. No GH found. |
| CEDAR: Conceptual Embedding Disentanglement via Adaptive Rotation | 2605.22679 | — | Post-hoc VLM interpretability via invertible transform + sparsity. Competitive reconstruction-sparsity trade-off. No GH found. |
| SceneAligner: 3D-Grounded Floorplan Localization | 2605.22581 | — | 3D scene reconstruction as floorplan proxy for localization. 2D foundation model adaptation. No GH found. |
| H-Flow: Self-supervised Human Scene Flow via Physics-inspired Joint Multi-modal Learning | 2605.22629 | — | Dense human scene flow (skeletal + surface deformation) from monocular video. Physics anchoring instead of labels. No GH found. |
| SEGA: Spectral-Energy Guided Attention for Resolution Extrapolation in DiTs | 2605.22668 | — | Training-free resolution extrapolation for diffusion transformers via content-aware per-frequency scaling. No GH found. |

---

### High Priority to Verify

| Paper | arXiv | Reason | Next Step |
|-------|-------|--------|-----------|
| WorldKV (2605.22718) | 2605.22718 | World models + video diffusion + KV-cache efficiency — strong alignment with existing Matrix-Game/LingBot benchmarks from prior work | Search GitHub by paper title directly; check project page links on arXiv |
| STAL (2605.22751) | 2605.22751 | Novel spectral tail uplift for AI image detection — practical and timely given generative AI landscape | Search by paper title; check if authors have separate code repo |
| ConvexTok (2605.22821) | 2605.22821 | Strong theoretical contribution (certifiable near-optimal tokenization) with NLP downstream improvements | Search by paper title; may be under different name |

---

### Rejected / Not Standout

| Paper | arXiv | Reason |
|-------|-------|--------|
| MOSS (2605.22794) | 2605.22794 | Self-evolving agents — interesting but highly specialized agent harness focus, marginal for PhD-level research interest |
| CM3D-AD (2605.05372) | 2605.05372 | Already known from prior scan; submitted earlier (not in May 22-23 window) |
| ICML 2026 search | — | No results via `gh api` for "ICML 2026" + "2605" |

---

### stderr / Rate Limit Notes
- arXiv API date-filtered queries (`submittedDate:[20260522 TO 20260523]`) returned 0 results — likely the filter syntax changed or arXiv API limitation
- GitHub API rate limit: hit soft limits on search queries; spread lookups with varied terms
- Tavily: quota exhausted per recall, not attempted