# 🪙 Crypto Market Grouping & Trend Analysis

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![hvPlot](https://img.shields.io/badge/hvPlot-8B5CF6?style=for-the-badge&logo=plotly&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-0C1021?style=for-the-badge&logo=github&logoColor=white)

> **🌐 Live Interactive App:** [https://p4rastoo.github.io/crypto_clustering_analysis/](https://p4rastoo.github.io/crypto_clustering_analysis/)

---

## 💡 What This Project Does (In Plain English)

In the Python analysis, I took price-change data across **41 cryptocurrencies** (from `24 hours` to `1 year`) and used machine learning to group coins with similar price movement into **4 clusters**, then tested if shrinking the data with PCA still gives **4 groups**.

The **live web app** lets you explore those results visually—switching chart views (`Original vs. PCA`, `24h vs. 7d Scaled`, `PC1 vs. PC2`), filtering sample coins by cluster, and checking the `k = 1–10` Elbow curve and summary cards.

---

## 📖 Simple Definitions of the Tools Used

| Term | What It Means (No Jargon!) |
| :--- | :--- |
| ⚖️ **Scaling (`StandardScaler`)** | Putting big yearly price jumps and small daily price changes on the **same fair scale** so one huge number doesn't drown out the rest. |
| 🧩 **Clustering (`K-Means`)** | Automatically sorting coins into **groups (clusters)** based on similar price-change patterns. |
| 📉 **Elbow Method** | A line chart across `k = 1` to `10` where the bend ("elbow") points to **4 groups** as a clean fit. |
| 🗜️ **PCA (Data Compression)** | Shrinking the scaled features into **3 main components (`PC1`, `PC2`, `PC3`)** while keeping **~89.5%** of the variance. |

---

## 🛠️ How It Works (Notebook + Live App)

1. **📥 Loaded the Data:** Opened `crypto_market_data.csv` with `41` coins and their price changes across `24h`, `7d`, `14d`, `30d`, `60d`, `200d`, and `1y`.
2. **⚖️ Leveled the Scale:** Standardized the columns in Python so different timeframes compare fairly.
3. **🎯 Checked Group Counts (`k = 4`):** Plotted the Elbow curve and ran `KMeans` to group the coins into `4` clusters.
4. **🗜️ Tested PCA Compression:** Reduced the data to `3` principal components (`~89.5%` variance) and saw the same `k = 4` elbow pattern and comparable clusters.
5. **🌐 Published the Web Explorer:** Built an interactive webpage on GitHub Pages to view the charts, Elbow curve, and sample coin table.

---

## 📊 Quick Results Snapshot

| What Was Checked | Result | What It Shows |
| :--- | :--- | :--- |
| 🪙 **Dataset Size** | **41 Cryptocurrencies** | Multi-timeframe percentage price changes (`24h` to `1y`) |
| 🎯 **Elbow Curve Choice** | **4 Clusters (`k = 4`)** | Used for clustering on both the scaled data and PCA data |
| 🗜️ **PCA Variance Kept** | **~89.5% Total** | `PC1` (`37.2%`), `PC2` (`34.7%`), and `PC3` (`17.6%`) |
| 🖥️ **Live Web Dashboard** | **Interactive Charts & Table** | Lets you toggle chart views, filter sample coins, and view the Elbow curve |

---

## 🗂️ Project Structure

```text
crypto_clustering_analysis/
├── 📂 .github/
│   └── 📂 workflows/
│       └── ⚙️ static.yml                      # Auto-publishes the website when files update
├── 📂 data/
│   └── 📂 raw/
│       └── 📊 crypto_market_data.csv          # Price-change data for 41 cryptocurrencies
├── 📂 reports/
│   └── 📄 crypto_clustering_summary.txt       # Short text summary of the findings
├── 📓 crypto_investments.ipynb                # Python notebook with clustering & PCA code
├── 🌐 index.html                              # Interactive web dashboard
└── 📖 README.md                               # Project guide & live website link
