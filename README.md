# 🪙 Crypto Market Grouping & Trend Analysis

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![hvPlot](https://img.shields.io/badge/hvPlot-8B5CF6?style=for-the-badge&logo=plotly&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-0C1021?style=for-the-badge&logo=github&logoColor=white)

> **🌐 Live Interactive App:** [https://p4rastoo.github.io/crypto_clustering_analysis/](https://p4rastoo.github.io/crypto_clustering_analysis/)

---

## 💡 What This Project Does 

Imagine looking at **41 different cryptocurrencies** and trying to figure out which ones move alike—some are steady, some jump fast in a week, and others soar over a whole year. Instead of guessing by hand, I built a Python tool and live web dashboard that automatically sorts coins into **4 clear groups** based on how their prices changed over time (`24 hours` up to `1 year`).

---

## 📖 Simple Definitions of the Tools Used

| Term | What It Means (No Jargon!) |
| :--- | :--- |
| ⚖️ **Scaling (`StandardScaler`)** | Putting big yearly price jumps and small daily price changes on the **same fair scale** so one huge number doesn't drown out the rest. |
| 🧩 **Clustering (`K-Means`)** | Automatically sorting the 41 coins into **groups (clusters)** of coins that behave similarly. |
| 📉 **Elbow Method** | A simple line chart shaped like a bent arm—the "elbow" bend shows the sweet spot for how many groups to make (**4 groups**). |
| 🗜️ **PCA (Data Compression)** | Shrinking 7 columns of price data down into **3 summary columns** while keeping almost all (**~89.5%**) of the important information. |

---

## 🛠️ How It Works (Step-by-Step)

1. **📥 Loaded the Data:** Opened `crypto_market_data.csv` with `41` cryptocurrencies and their price changes across `24h`, `7d`, `14d`, `30d`, `60d`, `200d`, and `1y`.
2. **⚖️ Leveled the Playing Field:** Standardized all numbers so short-term and long-term price swings are compared fairly.
3. **🎯 Found the Magic Number (`4` Groups):** Used the Elbow chart to see that **4 clusters** is the best way to group these coins.
4. **🗜️ Simplified the Data with PCA:** Compressed the 7 timeframes into 3 main trends (`PC1`, `PC2`, `PC3`) and confirmed it still forms the **exact same 4 groups**.
5. **🚀 Built a Live Web Dashboard:** Turned the results into an interactive webpage hosted on GitHub Pages.

---

## 📊 Quick Results Snapshot

| What We Checked | Result | Why It Matters |
| :--- | :--- | :--- |
| 🪙 **Coins Analyzed** | **41 Cryptocurrencies** | Covers major coins (`Bitcoin`, `Ethereum`, `Tether`, `Cardano`, etc.) |
| 🎯 **Best Number of Groups** | **4 Clusters (`k = 4`)** | Cleanly separates stable coins, steady growers, and high-volatility movers |
| 🗜️ **Information Kept After PCA** | **~89.5% Variance** | Keeps nearly all key patterns using fewer than half the columns |
| ✅ **Before vs. After Compression** | **Same 4 Groups** | Proves we can simplify the data without losing accuracy |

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
├── 📓 crypto_investments.ipynb                # Python notebook with charts & clustering code
├── 🌐 index.html                              # Interactive web dashboard
└── 📖 README.md                               # Project guide & live website link
