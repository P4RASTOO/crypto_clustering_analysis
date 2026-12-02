# Digital Asset Market Segmentation & Dimensionality Reduction Engine

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![hvPlot](https://img.shields.io/badge/hvPlot-8B5CF6?style=for-the-badge&logo=plotly&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-0C1021?style=for-the-badge&logo=github&logoColor=white)

**Interactive Analytics Portal:** [https://p4rastoo.github.io/crypto_clustering_analysis/](https://p4rastoo.github.io/crypto_clustering_analysis/)

---

## Business Problem & Objective

Institutional crypto desks and multi-asset portfolio managers frequently track dozens of tokens simultaneously across short-, medium-, and long-term return horizons. Manually grouping assets by raw price behavior introduces scale distortion (high-volatility annual outliers dwarfing 24-hour moves) and high-dimensional noise.

This repository delivers an end-to-end **unsupervised market segmentation pipeline** that normalizes multi-horizon return profiles across 41 digital assets, isolates distinct behavioral regimes via K-Means clustering, and validates a compressed 3-factor Principal Component Analysis (PCA) representation for faster downstream portfolio screening.

---

## Analytical Methodology

1. **Multi-Horizon Ingestion & Profiling:** Ingested cross-sectional percentage price changes across seven lookback windows (`24h`, `7d`, `14d`, `30d`, `60d`, `200d`, and `1y`) indexed by `coin_id` to audit dispersion, skew, and tail behavior.
2. **Z-Score Feature Standardization:** Applied `StandardScaler` across all seven return horizons so short-term intraday momentum and multi-month secular trends contribute equally to Euclidean distance calculations.
3. **Baseline Regime Discovery (K-Means + Elbow Optimization):** Evaluated within-cluster sum of squares (inertia) across $k \in [1, 10]$ to identify the structural inflection point ($k = 4$), segmenting the 41 assets into four distinct volatility/momentum regimes.
4. **Dimensionality Reduction via PCA:** Compressed the 7-dimensional standardized return matrix into three orthogonal principal components (`PC1`, `PC2`, `PC3`), preserving **~89.5%** of total cross-asset variance while removing collinearity across overlapping time windows.
5. **Model Stability Validation & Executive Reporting:** Re-ran Elbow optimization and K-Means segmentation in the 3D PCA space, confirming identical cluster cardinality ($k = 4$) and consistent asset regime assignments, then published the findings to an interactive browser dashboard.

---

## Key Analytical Deliverables & Findings

| Modeling Stage | Technical Specification | Production Finding |
| :--- | :--- | :--- |
| **Universe & Feature Space** | `41` digital assets × `7` return horizons (`24h`–`1y`) | Standardized to zero mean and unit variance (`StandardScaler`) |
| **Baseline Segmentation** | `KMeans` (`random_state=1`, `n_init=10`) over $k = 1\dots10$ | Optimal regime count identified at **`k = 4`** (inertia drops from `287.0` at $k=1$ to `79.0` at $k=4$) |
| **Variance Compression (PCA)** | `PCA(n_components=3)` on standardized return matrix | Retains **~89.5%** cumulative variance (`PC1`: `37.2%`, `PC2`: `34.7%`, `PC3`: `17.6%`) |
| **Compressed Segmentation** | `KMeans` on `[PC1, PC2, PC3]` over $k = 1\dots10$ | Converges on the exact same **`k = 4`** regime structure |
| **Portfolio Engineering Impact** | 57% feature reduction (`7` raw features $\rightarrow$ `3` latent factors) | Preserves regime separation with lower computational overhead and reduced noise sensitivity |

---

## Repository Architecture

```text
crypto_clustering_analysis/
├── .github/
│   └── workflows/
│       └── static.yml                      # CI/CD workflow deploying static assets to GitHub Pages
├── data/
│   └── raw/
│       └── crypto_market_data.csv          # Cross-sectional digital asset return dataset (41 tokens)
├── reports/
│   └── crypto_clustering_summary.txt       # Quantitative summary of inertia, variance & cluster metrics
├── crypto_investments.ipynb                # Reproducible Python pipeline (scaling, K-Means, PCA, hvPlot)
├── index.html                              # Client-side interactive regime & Elbow curve explorer
└── README.md                               # Executive documentation & architecture overview
