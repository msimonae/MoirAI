# MoirAI
This repository is intended for academic and scientific research purposes.

A Robust Multimodal Recommendation Framework for TV 3.0, Streaming Platforms, and Social Media Ecosystems
MoirAI is a research framework for multimodal recommendation systems designed to operate in modern digital ecosystems, including TV 3.0, streaming services, and social media platforms.
The framework integrates:

- BLIP-based multimodal feature extraction and denoising
- Dual-Graph Neural Networks (DualGNN)
- Contextual Mixture-of-Experts (MoE)
- Sharpness-Aware Mirror Gradient (SAM-MG) optimization
The objective is to provide robust recommendations under sparse interactions, multimodal noise, preference drift, and distribution shifts.


Repository Structure
MoirAI/
│
├── MoirAI.ipynb
├── README.md
├── LICENSE
└── CITATION.cff
This repository was intentionally designed around a single executable notebook to maximize reproducibility and simplify experimental validation.


Google Colab Notebook
The entire workflow is contained in:
MoirAI.ipynb
The notebook includes:

1. Environment Setup
2. Dependency Installation
3. Dataset Preparation
4. BLIP Feature Extraction
5. Multimodal Fusion
6. Dual-Graph Construction
7. Contextual MoE Module
8. SAM-MG Optimization
9. Model Training
10. Ranking Evaluation
11. Robustness Analysis
12. Reproduction of Experimental Results


Research Overview
MoirAI addresses several challenges commonly found in recommendation systems:

- Sparse user interactions
- Household profile conflicts
- Multimodal data noise
- Temporal preference drift
- Continuous catalog evolution
The framework combines multimodal representation learning with graph-based recommendation and robust optimization strategies to improve recommendation quality and resilience.


Architecture
The framework follows a six-stage multimodal recommendation pipeline:

1. Extraction
2. Filtration
3. Bridging
4. Fusion
5. Augmentation
6. Optimization


Experimental Results
The notebook reproduces the experimental protocol described in the paper and evaluates:

- Recall@K
- Precision@K
- NDCG@K
- Corruption Sensitivity
Results are compared against ablated baseline architectures derived from DualGNN and SLMRec under identical evaluation settings.


Running the Notebook
Open the notebook directly in Google Colab and execute all cells sequentially.
Runtime → Run all
No additional project structure is required.


Reproducibility
All experiments, metrics, figures, and analyses reported in the paper can be reproduced from the single notebook:
MoirAI.ipynb
The notebook was designed as a self-contained artifact for academic evaluation, peer review, and future extensions.


Citation
If you use this repository in your research, please cite:
@article{simonae2026moirai,
  title={Moirai: A Robust Multimodal Recommendation Framework for TV 3.0, Streaming Platforms, and Social Media Ecosystems},
  author={Simonae, Marcelo Massashi and Gomede, Everton},
  year={2026}
}


Authors
Marcelo Massashi Simonae
Graduate Program in Informatics (PPGI)
Federal University of Technology – Paraná (UTFPR)
Cornélio Procópio, Brazil
Everton Gomede
Federal University of Technology – Paraná (UTFPR)


License
This repository is intended for academic and scientific research purposes.
