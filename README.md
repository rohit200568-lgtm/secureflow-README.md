# 🕵️ SecureFlow — Real-Time Transactional Risk Intelligence

> A Graph Neural Network pipeline that models accounts and transactions as a network to surface anomalous, fraud-like behaviour in real time.

![Status](https://img.shields.io/badge/status-complete-success)
![Domain](https://img.shields.io/badge/domain-risk%20%26%20fraud%20analytics-orange)

## 📌 Overview

Traditional rule-based fraud detection struggles with novel attack patterns. SecureFlow instead represents accounts and transactions as a **graph**, letting a GNN learn structural and relational anomalies — flagging fraud-like behaviour that isolated transaction features would miss. The end-to-end pipeline covers everything from raw data ingestion to a real-time, decision-maker-facing dashboard.

## ✨ Key Features

- **Graph-based risk scoring** — accounts and transactions modelled as nodes/edges in a network
- **Full-lifecycle ownership** — ingestion, cleaning, feature engineering, training, and interpretation
- **Real-time dashboard** — surfaces fraud risk scores and transaction networks visually, designed for non-technical decision-makers
- **Model benchmarking** — multiple GNN variants compared on accuracy and inference speed to support deployment decisions

## 🏗️ Pipeline

```
Raw Transaction Data
      |
      v
Data Cleaning & Feature Engineering
      |
      v
Graph Construction (accounts + transactions as nodes/edges)
      |
      v
GNN Training (PyTorch Geometric) --> Model Benchmarking (3 variants)
      |
      v
Real-Time Risk Dashboard
```

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Modelling | PyTorch Geometric (Graph Neural Networks) |
| Data Processing | Python, Pandas, NumPy |
| Dashboard | Real-time web frontend |

## 📈 Impact

Delivered three model variants with a documented comparative performance analysis, reducing manual fraud-review effort via a single executable pipeline.

## 📅 Timeline

Jan 2025 – Mar 2025 | SRMIST Kattankulathur | Academic Project

## 🚀 Getting Started

```bash
git clone https://github.com/<your-username>/secureflow.git
cd secureflow

pip install -r requirements.txt

# Train and benchmark models
python train.py --config configs/gnn_variant_1.yaml

# Launch dashboard
python dashboard/app.py
```

## 📄 License

MIT
