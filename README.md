# 🪙 Cryptocurrency Clustering & PCA Analysis

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![hvPlot](https://img.shields.io/badge/hvPlot-8B5CF6?style=for-the-badge&logo=plotly&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-0C1021?style=for-the-badge&logo=github&logoColor=white)

> **🚀 Live Interactive Dashboard:** [https://p4rastoo.github.io/crypto_clustering_analysis/](https://p4rastoo.github.io/crypto_clustering_analysis/)

---

## 👋 What I Did (In Simple Terms)

I used unsupervised machine learning to group 41 cryptocurrencies by how their prices changed across different time windows (`24h` up to `1y`), then tested whether compressing the features with PCA produces similar clusters:

1. **📊 Explored Crypto Price Changes:** Loaded `crypto_market_data.csv` with `coin_id` as the index and reviewed summary statistics across 41 coins.
2. **⚖️ Standardized Features:** Used `StandardScaler` so every price-change timeframe sits on a balanced scale before clustering.
3. **📐 Found Optimal Clusters (`k = 4`):** Ran the Elbow method (`k = 1` to `10`) and clustered the coins with `KMeans`.
4. **📉 Applied PCA (`3` Components):** Reduced the scaled features into `PC1`, `PC2`, and `PC3` (capturing ~89.5% of total variance) and re-checked the Elbow curve (`k = 4` again).
5. **🌐 Published a Live Web App:** Built an interactive dashboard hosted on GitHub Pages to compare clusters and Elbow inertia.

---

## 📋 Quick Results Snapshot

| Step / Metric | Details | Outcome |
| :--- | :--- | :--- |
| 🪙 **Dataset Scope** | `41` coins across `24h`, `7d`, `14d`, `30d`, `60d`, `200d` & `1y` | Normalized with `StandardScaler` |
| 🎯 **Elbow Method (Original)** | Inertia evaluated across `k = 1` to `10` | Optimal **`k = 4`** |
| 🧠 **PCA Explained Variance** | `PC1` (`37.2%`) + `PC2` (`34.7%`) + `PC3` (`17.6%`) | **~89.5%** total variance retained |
| 🔄 **Elbow Method (PCA)** | `KMeans` on `PC1`, `PC2`, `PC3` (`k = 1` to `10`) | Optimal **`k = 4`** (matches original) |
| 🧩 **Feature Reduction Impact** | Fewer features (`3` PCs vs. original scaled columns) | **Comparable 4-cluster structure** |

---

## 🗂️ Project Structure

```text
crypto_clustering_analysis/
├── 📂 .github/
│   └── 📂 workflows/
│       └── ⚙️ static.yml                      # Auto-deploys GitHub Pages on push to main
├── 📂 data/
│   └── 📂 raw/
│       └── 📊 crypto_market_data.csv          # Cryptocurrency percentage price changes
├── 📂 reports/
│   └── 📄 crypto_clustering_summary.txt       # Plain-text summary of k, PCA & clustering results
├── 📓 crypto_investments.ipynb                # K-Means, Elbow curve, PCA & hvPlot notebook
├── 🌐 index.html                              # Interactive Crypto Clustering & PCA dashboard
└── 📖 README.md                               # Project guide & live dashboard link
