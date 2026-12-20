# DLC Assignment 1 — Data preparation and MLP-based intrusion detection

Authors: Kussanov Nurislam (241855), Serikov Erkhat

Binary intrusion detection on CIC-IDS2017 (BENIGN vs attack): leakage-free chronological 70/15/15 split,
Logistic Regression and HistGradientBoosting baselines, residual PyTorch MLP, 3-seed benchmark, shift test, error analysis.

- `DLC_Assignment1_CICIDS2017.ipynb` — full pipeline (Parts A–D). Run in Google Colab: Runtime → Run all.
- `results/` — all tables (EDA audit, splits, tuning, multi-seed results, shift test, error cases).
- `figures/` — plots used in the report.

Test set, mean ± std over seeds 42 / 1024 / 2026:

| Model | PR-AUC | Recall | FPR | Shifted PR-AUC |
| --- | --- | --- | --- | --- |
| Logistic Regression | 0.9174 ± 0.0000 | 0.6926 | 0.0096 | 0.8833 |
| HistGradientBoosting | 0.9957 ± 0.0002 | 0.9908 | 0.0095 | 0.8332 |
| MLP | 0.9716 ± 0.0034 | 0.9314 | 0.0107 | 0.8939 |

Dataset: CIC-IDS2017, Canadian Institute for Cybersecurity (UNB). Not included in the repo.
AI use: Claude (Anthropic) helped correct the notebook code.
