# Kernel Artifact — 0523-AM Window (2026-05-23)

## Window Summary

- **Date:** 2026-05-23 00:30–05:00 UTC
- **Scout:** ~350+ papers scanned, 2 confirmed GitHub + 8 project-page-only
- **Scalpel:** 5 Include, 3 Consider, 2 Reject
- **Model:** MiniMax-M2.7 (Copilot blocked in subagent mode)

## New Standouts This Window (5 Include)

| Paper | arXiv | GitHub | Stars | Venue | Scalpel Verdict |
|-------|-------|--------|-------|-------|-----------------|
| Claw AI Lab | 2605.22662 | — | 1391 | NeurIPS/ICML | Include |
| Gated DeltaNet-2 | 2605.22791 | — | 92 | NeurIPS/ICML | Include |
| SegCompass | 2605.22658 | ZhenyuLU-Heliodore/SegCompass | 6 | CVPR 2026 | Include |
| MuKV | 2605.22269 | — | 0 | CVPR 2026 | Include |
| DeltaDirect | 2605.22823 | — | 7 | CVPR/ICCV | Consider→Include |

## 60-Day Standout List Update

- **Previous count:** ~33 confirmed GitHub papers (from checkpoint #14)
- **New additions this window:** 5 papers (Claw AI Lab, Gated DeltaNet-2, SegCompass, MuKV, DeltaDirect)
- **Updated count:** ~34 confirmed GitHub papers (accounting for overlaps with prior windows)

## Standout List Additions

1. **Claw AI Lab** — Multi-agent autonomous research team, 1391⭐, systems-level work for PhD portfolio
2. **Gated DeltaNet-2** — Long-context linear attention (channel-wise erase/write gates), 92⭐, core infra for video generation/world models
3. **SegCompass** — SAE interpretability + reasoning segmentation, CVPR 2026, multimodal perception
4. **MuKV** — Multi-grained KV cache compression for long streaming VideoQA, CVPR 2026, practical impact
5. **DeltaDirect** — Diagnostic insight on Video-LLM directional motion blindness, 7⭐

## Rejected (2)

- **CAME-Grad** (2605.22634): Fake ICML 2026 venue claim; abstract mismatch (GovernSpec vs optimizer)
- **AMEL** (2605.22714): Empirical characterization only, no new capability

## Notable Flags

| Flag | Paper | Issue |
|------|-------|-------|
| ⚠️ CVPR 2026 unverified | SegCompass, MuKV | Conference not happened; could be accepted or under review |
| 🔴 Fake venue | CAME-Grad | ICML 2026 doesn't exist yet; reject |
| ⚠️ 0 stars | MuKV, The Matching Principle | No public code yet |
| ⚠️ Promotional framing | Claw AI Lab | "AI judges prefer it" — verify benchmarks |