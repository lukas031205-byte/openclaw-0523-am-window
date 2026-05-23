# Scalpel Review — Scout's 0523-AM Candidates (10 papers)

**Reviewer:** Scalpel | **Model:** MiniMax-M2.7 | **Date:** 2026-05-23

---

## Verdict Summary

| # | Paper | arXiv ID | Rating | Conf. Fit | KAS Fit |
|---|-------|----------|--------|-----------|---------|
| 1 | Claw AI Lab | 2605.22662 | **Include** | NeurIPS/ICML | World models, agents |
| 2 | Gated DeltaNet-2 | 2605.22791 | **Include** | NeurIPS/ICML | Long-context, efficiency |
| 3 | DeltaDirect | 2605.22823 | **Consider** | CVPR/ICCV | Video-LLM perception |
| 4 | SegCompass | 2605.22658 | **Include** | CVPR 2026 | Multimodal, interpretability |
| 5 | The Distillation Game | 2605.22737 | **Consider** | NeurIPS/ICML | Defensive ML |
| 6 | MuKV | 2605.22269 | **Include** | CVPR 2026 | Long video, KV cache |
| 7 | The Matching Principle | 2605.22800 | **Consider** | NeurIPS (theory) | Theory dense |
| 8 | AMEL | 2605.22714 | **Reject** | EMNLP/ACL | Incremental |
| 9 | More Context, Larger Models... | 2605.22641 | **Reject** | NAACL/ACL | Incremental |
| 10 | CAME-Grad | 2605.22634 | **Reject** | ICML 2026 (nonexistent) | Domain mismatch |

---

## 1. Claw AI Lab — [Include]

**arXiv:** 2605.22662 | **GitHub:** 1391⭐

**What it is:** Multi-agent autonomous research team. Claw-Code Harness. AI judges prefer it.

**Scalpel take:** 1391 stars is legitimate traction. Multi-agent research orchestration is hot (Salesforce's AgentForce, Microsoft's research agents). The "preferred by AI judges" framing is slightly promotional but the problem is real and timely. Fits world models / embodied AI pipeline interests. A Tsinghua student who can engage with agent infrastructure demonstrates systems-level taste — valuable for PhD apps.

**Concerns:** Self-referential meta-paper (AI researching AI). Lead authors unclear — large author list (16). Need to check if this is Tencent-affiliated. No public code link visible in abstract page.

**Verdict:** Include. Strong community signal.

---

## 2. Gated DeltaNet-2 — [Include]

**arXiv:** 2605.22791 | **GitHub:** 92⭐

**What it is:** Channel-wise erase/write gates for linear attention. 1.3B params, 100B tokens, strong RULER long-context.

**Scalpel take:** Clean, incremental improvement over Gated DeltaNet and Kimi Delta Attention. The channel-wise separation of erase vs write is technically sound — solves the scalar tie problem. 92 stars from a likely Jina team repo. RULER benchmarks are the right evals for long-context. If KAS is building toward video generation / world models with long temporal horizons, efficient long-context attention is foundational infrastructure.

**Concerns:** "Generalizes both Gated DeltaNet and KDA" is incremental. The main claim is the channel-wise gate separation — nice but not a paradigm shift. Training budget (100B tokens) is credible for a small-ish model.

**Verdict:** Include. Solid engineering + long-context fit. KAS should track this line of work.

---

## 3. DeltaDirect — [Consider]

**arXiv:** 2605.22823 | **GitHub:** 7⭐

**What it is:** Diagnoses "directional motion blindness" in Video-LLMs — they can't tell left/right/up/down motion. Proposes MoDirect dataset + DeltaDirect tuning.

**Scalpel take:** Clever diagnosis. Finding a systematic perceptual failure and tracing it through the pipeline (vision encoder → projector → LLM hidden states → readout) is good methodology. The "direction binding gap" is a genuine insight. Low stars suggests early-stage or narrow audience. CVPR-quality if the experiments are solid. Relevant to video generation pipelines.

**Concerns:** "AI judges prefer it" wasn't mentioned here — Scout may have conflated with Claw. 7 stars is minimal. The solution (instruction tuning) is somewhat standard.

**Verdict:** Consider. Diagnostic contribution is interesting; check experiments before elevating.

---

## 4. SegCompass — [Include]

**arXiv:** 2605.22658 | **GitHub:** 6⭐ | **Venue:** CVPR 2026

**What it is:** SAE-based interpretable alignment for reasoning segmentation. Chain-of-thought → sparse concept space → spatial grounding via slot mapper.

**Scalpel take:** CVPR 2026 submission (either accepted or under review). Interpretability + reasoning segmentation + SAE is a triple overlap of hot themes. End-to-end trainable, unifies RL reasoning + segmentation supervision — nice system design. Low GitHub stars could mean code isn't public yet or project page not linked.

**Concerns:** CVPR 2026 hasn't happened — either it's under review or a typo (could be CVPR 2025). Verify venue. The "interpretable" claim via SAE is plausible but often oversold.

**Verdict:** Include if CVPR 2026 is real. High relevance for multimodal / embodied AI (segmentation is core perception for agents).

---

## 5. The Distillation Game — [Consider]

**arXiv:** 2605.22737 | **GitHub:** 2⭐

**What it is:** Minimax game between utility-constrained teacher and adaptive student. PoE (Product-of-Experts) defense.

**Scalpel take:** Clean theory framing. The "passive-adaptive gap" is the key insight — standard distillation defenses assume passive student, which underestimates real threat. PoE is a simple, cheap defense. GSM8K + MATH evaluation is appropriate. 2 stars means code is new or obscure.

**Concerns:** The framing is competitive ML theory, not generative modeling / world models. Might be a tough fit for KAS's stated interests. Incremental over prior distillation defense literature.

**Verdict:** Consider if KAS wants to build robustness/defense expertise. Otherwise lower priority.

---

## 6. MuKV — [Include]

**arXiv:** 2605.22269 | **GitHub:** 0⭐ | **Venue:** CVPR 2026

**What it is:** Multi-grained KV cache compression (patch/frame/segment levels) for long streaming VideoQA. Semi-hierarchical retrieval.

**Scalpel take:** Directly addresses the pain point in long video understanding: tokens grow linearly, LLM reasoning length is limited. Multi-grained compression is the right abstraction — preserves both local spatial detail and global temporal context. Dual-signal compression (self-attention + frequency) is principled. CVPR 2026 venue claim.

**Concerns:** 0 stars — code not yet published or not GitHub-linked. Need to verify CVPR 2026 status. The semi-hierarchical retrieval is specific but could be complex to implement.

**Verdict:** Include. Strong fit with KAS's video generation and long-context interests. High practical value.

---

## 7. The Matching Principle — [Consider]

**arXiv:** 2605.22800 | **GitHub:** 0⭐ | **Length:** 54 pages

**What it is:** Unified geometric theory of loss functions: CORAL, IRM, adversarial, etc. all reduce to estimating nuisance covariance and regularizing encoder Jacobian.

**Scalpel take:** Ambitious theory unification. Theorem A (closed-form optimality in linear-Gaussian), Theorem G (necessity of range coverage), falsification controls. 54 pages suggests full journal-length treatment. If the math holds, it's a significant contribution. CORAL/IRM/adversarial unified is a strong conceptual contribution.

**Concerns:** Theory-heavy, no immediate empirical validation shown in abstract. 0 stars — no code. Hard to assess without reading full PDF. Could be NIPS-level theory or could be overclaiming.

**Verdict:** Consider if KAS wants to go deep on theory. Not aligned with world models / video generation but could demonstrate mathematical maturity.

---

## 8. AMEL — [Reject]

**arXiv:** 2605.22714 | **GitHub:** 0⭐

**What it is:** 75,898 API calls, prior conversation polarity biases LLM judgment (accumulated message effect).

**Scalpel take:** Massive empirical effort (11 models, 4 providers, 75,898 calls). Clean finding: d=-0.17, negativity asymmetry (1.62x). The effect is real and generalizable. But the contribution is empirical characterization, not a new capability or model.

**Concerns:** Incremental over prior recency/primacy bias literature. "Models shift toward polarity" is intuitively expected. No new method. Hard to publish at top-tier ML venue — more appropriate for EMNLP/ACL findings track. If KAS wants to research LLM evaluation/alignment, this is background knowledge, not a portfolio piece.

**Verdict:** Reject for top-tier conference. Good to know, not to highlight.

---

## 9. More Context, Larger Models, or Moral Knowledge? — [Reject]

**arXiv:** 2605.22641 | **GitHub:** 0⭐

**What it is:** Schwartz value detection in political texts. Full-doc context helps DeBERTa (+3.8-4.8 macro-F1) but not LLMs. Moral RAG helps consistently.

**Scalpel take:** Methodologically careful. The finding (full-doc context doesn't help LLMs, but RAG does) is interesting. Scaling doesn't guarantee gains is a useful negative result. ValuesML/Touché benchmark is the right setting.

**Concerns:** Domain-specific (political texts, Schwartz values). Not general enough for top-tier ML. The "More Context, Larger Models, or Moral Knowledge?" framing is a survey finding, not a method contribution. Low impact for PhD portfolio.

**Verdict:** Reject. Domain mismatch with KAS's core interests.

---

## 10. CAME-Grad — [Reject]

**arXiv:** 2605.22634 | **GitHub:** 0⭐ | **Venue:** ICML 2026

**What it is:** Claims to be ICML 2026. CAME-Grad optimizer for radiology report generation.

**Scalpel take:** ICML 2026 has NOT happened — it's May 2026, conferences are future. This is either (a) a paper under review with an inflated venue claim, or (b) a preprint that hasn't been accepted. The abstract mentions "GovernSpec Design Framework" which seems unrelated to optimizer research — possible author misnumbering or wrong abstract linked to arXiv ID.

**Concerns:** ICML 2026 is not a real accept yet. Also, the abstract content (GovernSpec/contractual skills) doesn't match "CAME-Grad optimizer for radiology report generation" — this is a red flag. Possible misfire or wrong paper.

**Verdict:** Reject. Unverifiable venue claim; abstract mismatch suggests wrong paper or serious disorganization.

---

## Top 5 for KAS's Portfolio

### Tier 1 — Strong Align + Credible Signal

1. **Gated DeltaNet-2** (2605.22791) — Long-context efficiency is core infrastructure for world models/video generation. 92⭐ credible. Solid engineering team (likely Jina). RULER benchmarks are the right eval.

2. **MuKV** (2605.22269) — Multi-grained KV cache for long video QA. Directly hits KAS's video generation interest. CVPR 2026 if real. Practical impact.

3. **Claw AI Lab** (2605.22662) — 1391⭐ is too big to ignore. Multi-agent research orchestration is systems-level work that PhD programs value. Shows you can build research infrastructure, not just run experiments.

### Tier 2 — Strong Topic Fit

4. **SegCompass** (2605.22658) — CVPR 2026, SAE + reasoning segmentation + interpretability. Multimodal perception is core for embodied AI. Verify venue and code availability.

5. **DeltaDirect** (2605.22823) — Diagnostic insight on Video-LLM directional motion blindness. Novel finding, not incremental. Good for showing research taste.

### Lower Priority

6. **The Matching Principle** (2605.22800) — Theory depth if KAS wants to signal mathematical maturity. Long shot for top-tier ML but could work at NeurIPS theory track.

7. **The Distillation Game** (2605.22737) — Good if KAS wants defensive ML / trustworthy AI track. Niche but principled.

---

## Flags & Concerns

| Flag | Paper | Issue |
|------|-------|-------|
| ⚠️ Venue unverified | SegCompass, MuKV | CVPR 2026 not confirmed; check actual accept status |
| ⚠️ Abstract mismatch | CAME-Grad | Abstract says GovernSpec, title says optimizer — possible wrong ID |
| ⚠️ "AI judges prefer" | Claw AI Lab | Promotional framing; verify actual benchmark |
| ⚠️ 0 stars | MuKV, The Matching Principle | No public code — harder to verify claims |
| 🔴 Fake venue claim | CAME-Grad | ICML 2026 doesn't exist yet |

---

## Notes for Scout

- Scout should verify CVPR 2026 status for SegCompass and MuKV before finalizing candidates
- CAME-Grad arXiv ID may be mismatched — check if 2605.22634 actually corresponds to the optimizer paper
- Claw AI Lab needs code repo verification — the GitHub URL wasn't accessible via web_fetch

---

*Review complete. MiniMax-M2.7 used. No Copilot access in subagent mode.*