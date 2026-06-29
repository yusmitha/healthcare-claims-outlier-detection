# 🏥Healthcare Claims Outlier Detection

[![Live App](https://img.shields.io/badge/Live%20App-Streamlit-red)](https://healthcare-payment-analytics.hub.zerve.cloud/)
[![Live Report](https://img.shields.io/badge/Live%20Report-Zerve-blue)](https://app.zerve.ai/report/96180093-1dce-467a-a36a-e8e44c372e87)
[![Notebook](https://img.shields.io/badge/Notebook-Zerve-purple)](https://app.zerve.ai/notebook/9387ea61-9870-4315-b288-9c0593a3d852)
[![Data Source](https://img.shields.io/badge/Data-CMS%20Medicare%202022-green)](https://data.cms.gov)
---

## 📌 Project Overview

An end-to-end Medicare claims analytics project analyzing **1.3M+ real providers** across **113 specialties** and **$120.1B in total Medicare payments** using the CMS public API.

Built on **Zerve AI** — the full pipeline from data ingestion to interactive report was automated using a single prompt, demonstrating AI-augmented analytics at scale.

---

## 🔑 Key Findings

| Metric | Value |
|---|---|
| Total Providers Analyzed | 1,296,739 |
| Total Medicare Payments | $120.1 Billion |
| Specialties Covered | 113 |
| Outlier Providers Detected | 21,350 (1.65%) |
| Outlier Share of Payments | $33.5B (27.9%) |

- **Internal Medicine** leads all specialties at **$10.15B** total payments
- **Clinical Laboratory** has the highest average payment per provider at **$2.5M**
- Top 20 specialties account for **$89.4B (74.4%)** of all Medicare payments
- Most extreme outlier: single provider in CA billed **$123M** (z-score = 248.8)

---

## 📊 Visualizations

### Chart 1 — Top 20 Specialties by Total Medicare Payment
Horizontal bar chart ranking all specialties by total payment volume. Top 5 specialties account for 33.4% of all payments.

### Chart 2 — Outlier Scatter Plot
Scatter plot of total services vs. average Medicare payment per provider (log scale). Outliers highlighted in coral — spanning wide ranges of volume and payment intensity.

### Chart 3 — Payment Distribution by Specialty
Comparison of 25th percentile, median, mean, and 90th percentile across top 10 specialties. Right-skewed distributions visible across most specialties.

---

## 🔗 Live Links

- 📄 **Interactive Report:** https://app.zerve.ai/report/96180093-1dce-467a-a36a-e8e44c372e87
- 💻 **Zerve Notebook:** https://app.zerve.ai/notebook/9387ea61-9870-4315-b288-9c0593a3d852

---

## 🛠️ Tech Stack & Workflow

```
CMS Public API (data.cms.gov)
        ↓
Paginated Data Fetch (1.3M rows, parquet chunks)
        ↓
Data Cleaning & Standardization
        ↓
Specialty Aggregation (113 specialties)
        ↓
Z-Score Outlier Detection (z > 2.0 within specialty)
        ↓
3 Visualizations (Bar, Scatter, Distribution)
        ↓
Interactive Zerve Report
```

**Tools:** Python, Pandas, Requests, CMS REST API, Zerve AI, Matplotlib

---

## 📁 Data Source

- **Dataset:** CMS Medicare Physician & Other Practitioners — By Provider (2022)
- **Source:** [data.cms.gov](https://data.cms.gov)
- **Records:** 1,296,739 providers
- **Key Variables:** NPI, Provider Name, Specialty, State, Total Medicare Payment, Average Medicare Payment, Total Services, Total Beneficiaries

---

## ⚠️ Methodology Notes

- **Outlier Detection:** Z-score standardization within each specialty (z > 2.0)
- **Limitation:** Z-scores assume near-normal distributions; many specialties are right-skewed
- **Note:** High payment does not indicate fraud — flags anomalies for further review
- **Scope:** 2022 CMS data snapshot; does not reflect seasonal variation or recent policy changes
