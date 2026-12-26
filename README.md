# Network Intrusion Detection Using Machine Learning (NSL-KDD)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yihzhetan-alt/NSL-KDD-Intrusion-Detection/blob/main/notebooks/NSL_KDD_Full_Pipeline.ipynb)

**Course:** DBS1214 / BIS2216 — Data Mining and Knowledge Discovery Fundamentals (Final Assessment)  
**Problem Type:** Binary Classification (`0 = Normal` vs `1 = Attack`)  
**Dataset:** Official NSL-KDD Benchmark (UNB Canadian Institute for Cybersecurity)  
- **Training Set:** `data/KDDTrain+_20Percent.txt` — **25,192** rows, 43 raw columns (41 original features + `label` + `difficulty_level`)  
- **Official Testing Set:** `data/KDDTest+.txt` — **22,544** rows, 43 raw columns (used directly as the hold-out test set without an artificial 80/20 split; contains **18 unseen zero-day attack subtypes** across 3,752 rows)

---

## Key Experimental Results (`KDDTest+`, n = 22,544)

All preprocessing (`41 -> 39 cleaned -> 33 selected features -> 110 post-OHE dimensions`) and 5-fold Stratified `GridSearchCV` hyperparameter tuning were fitted strictly on `KDDTrain+_20Percent.txt` to prevent data leakage.

| Model | Best Hyperparameters | 5-Fold CV F1 | Test Acc | Test Prec | Test Rec | Test F1 | Test ROC-AUC | Zero-Day Recall |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Decision Tree** | `max_depth=16, min_samples_split=2` | 0.9967 | **81.96%** | 96.31% | **71.04%** | **0.8177** | 0.7721 | **46.35%** |
| **Gradient Boosting** | `lr=0.1, max_depth=5, max_iter=200` | **0.9977** | 79.63% | **96.99%** | 66.27% | 0.7874 | 0.9503 | 35.23% |
| **Random Forest** | `n_estimators=200, max_depth=None` | 0.9972 | 77.89% | 96.87% | 63.20% | 0.7650 | **0.9617** | 28.86% |
| **k-Nearest Neighbors** | `n_neighbors=3, weights='distance'` | 0.9962 | 76.74% | 96.86% | 61.12% | 0.7495 | 0.8061 | 26.41% |
| **Logistic Regression** | `C=10.0, solver='lbfgs'` | 0.9701 | 73.82% | 91.05% | 59.90% | 0.7226 | 0.7697 | 33.45% |

- **Headline Takeaway:** At the default `0.50` threshold, **Decision Tree** achieves the highest Test Accuracy (**81.96%**) and F1-Score (**0.8177**), while **Random Forest (`0.9617`)** and **Gradient Boosting (`0.9503`)** achieve superior threshold-independent discrimination (**ROC-AUC**). Decomposing `KDDTest+` shows strong Normal specificity (**92.2%–97.4%**) and Known-Attack recall (**70.8%–81.2%**), proving that the Train-to-Test gap is driven primarily by the **18 novel zero-day attack subtypes**.

---

## Repository Structure

```text
NSL-KDD-Intrusion-Detection/
├── data/
│   ├── README.md                                 # Official NSL-KDD dataset documentation
│   ├── KDDTrain+_20Percent.txt                   # Official 20% training set (25,192 rows)
│   └── KDDTest+.txt                              # Official hold-out testing set (22,544 rows)
├── notebooks/
│   └── NSL_KDD_Full_Pipeline.ipynb               # Executed Colab pipeline (EDA, Preprocessing, FS, 5 Models, Evaluation)
├── figures/
│   ├── 00_pipeline_architecture_flowchart.png    # End-to-end leakage-free architecture diagram (300 DPI)
│   ├── 01_class_distribution.png                 # Train vs Official Test class balance
│   ├── 02_protocol_vs_target.png                 # Attack proportion by protocol type
│   ├── 03_skewness_boxplots.png                  # Log-scaled boxplots of skewed features
│   ├── 04_test_seen_vs_unseen_distribution.png   # Normal vs Known vs Unseen Zero-Day breakdown
│   ├── 05_correlation_heatmap.png                # Top-15 feature-target correlation matrix
│   ├── 06_model_comparison_and_gap.png           # Official Test metrics & Train/CV/Test F1 gap
│   ├── 07_roc_curves.png                         # Combined ROC curves on KDDTest+
│   ├── 08_confusion_matrices.png                 # Confusion matrices for all 5 models
│   ├── 09_feature_importance.png                 # Top-15 Random Forest Gini feature importances
│   ├── 10_hyperparameter_sensitivity.png         # GridSearchCV hyperparameter sensitivity sweeps
│   ├── 11_seen_vs_unseen_attacks.png             # Detection rate: Normal vs Known vs Zero-Day
│   └── *.csv                                     # 7 summary CSV tables (features, collinear pairs, train/test metrics, zero-day)
└── README.md
```

---

## Team Division of Work

| Role | Responsibility | Contribution |
| :--- | :--- | :---: |
| **Group Leader (Code, Modeling & Integration Lead)** | Complete ML code pipeline (EDA, preprocessing, multicollinearity feature selection, 5-model `GridSearchCV`, evaluation, zero-day analysis), GitHub repository & 300-DPI figures, 4 literature papers, Sections 6–8, final Word compilation (A4, <=20 pages, 12pt, single spacing), Turnitin (<20%) & submission | **34%** |
| **Teammate A (Literature & Framing Lead)** | Literature survey (8 papers + compiling 20-paper survey table & comparative analysis, Sec 3), Title & Abstract (Sec 1), Introduction (Sec 2), Future Work (Sec 9), Conclusion (Sec 10), unified References (Sec 11) | **33%** |
| **Teammate B (Data & Methodology Lead)** | Literature survey (8 papers), Dataset Description (41-feature table, EDA, preprocessing, feature selection, flowchart explanation, train/test split table, Sec 4), Methodology (5 algorithms justification & inner workings, Sec 5) | **33%** |

---

## Quick Start in Google Colab

1. Click the **Open in Colab** badge above (or open `notebooks/NSL_KDD_Full_Pipeline.ipynb` directly in Google Colab).
2. Click **Runtime -> Run all**. The notebook automatically downloads both `KDDTrain+_20Percent.txt` and `KDDTest+.txt` from this repository and reproduces all 300-DPI figures and CSV evaluation tables.

---

## Verified Environment & Dependencies

- **Platform:** Google Colab
- **Python:** `3.13.18`
- **Libraries:** `scikit-learn 1.6.1`, `pandas 2.2.3`, `numpy 2.4.6`, `matplotlib 3.10.0`, `seaborn 0.13.2`
- **Random Seed:** `RANDOM_STATE = 42`
