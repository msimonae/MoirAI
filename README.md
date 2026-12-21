# MoirAI

**Moirai: A Robust Multimodal Recommendation Framework for TV 3.0, Streaming Platforms, and Social Media Ecosystems**

[![Python](https://img.shields.io/badge/Python-3.13.18-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.14.1%2Bcu130-ee4c2c.svg)](https://pytorch.org/)
[![PyG](https://img.shields.io/badge/PyG-2.8.1-3C2179.svg)](https://pyg.org/)
[![Reproducibility](https://img.shields.io/badge/GPU%20Determinism-Bit--Exact%20(0.0e%2B00)-brightgreen.svg)](#reproducibility--strict-determinism)

> **Academic Research Artifact:** This repository provides the self-contained, 100% bit-exact reproducible Google Colab experimental suite accompanying the paper *"Moirai: A Robust Multimodal Recommendation Framework for TV 3.0, Streaming Platforms, and Social Media Ecosystems"* (PPGI–UTFPR).

---

## Overview

**Moirai** is a modular Early-Fusion Dual-Graph recommendation framework aligned with the six-stage multimodal recommender systems (MMRS) taxonomy (*extraction, filtration, bridging, fusion, augmentation, and optimization*). It integrates:

- **Explicit Vision–Language Manifold Alignment:** Projects 768-dimensional visual and textual embeddings into a shared latent space ($d = 64$) via LeakyReLU cross-modal fusion.
- **Zero-Leakage Dual-Graph Neural Networks ($\mathcal{G}_{UI}$ and $\mathcal{G}_{II}$):** Two-layer GCN message passing over the user–item bipartite graph and the top-$M$ ($M=10$) item–item co-occurrence graph built **exclusively from training interactions**.
- **Sparse Contextual Mixture-of-Experts (MoE):** $E = 4$ experts with noisy Top-$k_e$ ($k_e = 2$) gating conditioned on viewing time slot ($t \in \{0,\dots,23\}$) and household region ($l \in \{0,\dots,9\}$).
- **Comparative Optimization Audit (SAM-MG vs. Standard AdamW):** Evaluates Sharpness-Aware Mirror Gradient ($\rho = 0.05$, $\lambda_{\mathrm{mg}} = 0.005$) against standard AdamW ($\text{weight\_decay} = 10^{-4}$) across all architectural combinations and controlled visual noise intensities.

All experiments are conducted on a **100% synthetically generated controlled TV 3.0 proxy benchmark (0% observed audience logs)** to isolate architectural mechanics without data leakage. All conclusions are strictly scoped to this controlled simulation; longitudinal evaluation on real-world audience logs and comparisons against official external baselines (e.g., DualGNN, SLMRec, SGBD, LightGCN) remain future work.

---

## Repository Structure

```text
MoirAI/
├── MoirAI.ipynb                  # Self-contained, bit-exact reproducible Colab notebook (Cells 1–8)
├── README.md                     # Project documentation and reproduction guide
├── LICENSE                       # Academic & scientific research license
├── CITATION.bib                  # Citation metadata
└── artifacts/                    # Exported directly by Cell 8 of MoirAI.ipynb
    ├── config.json               # Full configuration, dataset stats, paired & factorial test JSON
    ├── results_summary.json      # Complete summary of ablation, robustness & scalability
    ├── per_seed_results.csv      # Raw K=5 metrics for all 8 variants × 5 seeds (40 runs)
    ├── ablation_summary.csv      # Mean ± std across 5 seeds for the 2×2×2 ablation
    ├── paired_tests.csv          # All paired t-tests, 95% CIs, and Cohen's dz
    ├── factorial_effects.csv     # Within-optimizer 2×2 and full 2×2×2 factorial effects
    ├── robustness_results.csv    # Visual Gaussian noise robustness (c ∈ [0.00, 1.00])
    ├── scalability_results.csv   # Sparse PyG GCNConv latency, throughput & peak VRAM
    ├── fig_ablation.png          # 300-DPI 2×2×2 ablation figure (Figure 4)
    ├── fig_robustness.png        # 300-DPI noise robustness curve (Figure 5)
    ├── fig_scalability.png       # 300-DPI Tesla T4 scalability profile (Figure 6)
    ├── moirai_dual_graph_3d.html # INTERACTIVE 3D DUAL-GRAPH VISUALIZATION (ALL G_UI & G_II EDGES)  
    └── latex_tables.tex          # Auto-generated LaTeX tables matching exact runtime outputs
    
