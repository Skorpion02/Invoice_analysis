# 📊 Invoice Analysis

[![Issues](https://img.shields.io/github/issues/Skorpion02/Invoice_analysis?style=flat-square)](https://github.com/Skorpion02/Invoice_analysis/issues)
[![Forks](https://img.shields.io/github/forks/Skorpion02/Invoice_analysis?style=flat-square)](https://github.com/Skorpion02/Invoice_analysis/network/members)
[![Stars](https://img.shields.io/github/stars/Skorpion02/Invoice_analysis?style=flat-square)](https://github.com/Skorpion02/Invoice_analysis/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/Skorpion02/Invoice_analysis?style=flat-square)](https://github.com/Skorpion02/Invoice_analysis/commits/main)
[![License](https://img.shields.io/github/license/Skorpion02/Invoice_analysis?style=flat-square)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.8+-blue?logo=python&style=flat-square)](https://www.python.org/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square&logo=github)](https://github.com/Skorpion02/Invoice_analysis/pulls)

---

> **Comprehensive invoice dataset analysis using Python and pandas: cleaning, transformation, aggregation, and business insights.**

---

## 🚀 Project Overview

- **Goal:** Perform deep-dive analytics on invoice data to extract trends, customer segments, and actionable business insights.
- **Stack:** Python (≥3.8), pandas, unidecode
- **Focus:** Data cleaning, feature engineering, aggregation, temporal and customer segmentation.

---

## ✨ Key Features

- 🧹 **Data Cleaning & Transformation:** Handle missing values, type conversions, and special characters.
- 🏷️ **Feature Engineering:** Create synthetic columns (year, month, day, time slot, etc.) for richer analysis.
- 📈 **Segmentation & Aggregation:** Group and filter by customer, country, and time using advanced pandas operations.
- ⏱️ **Temporal Analysis:** Examine trends by semester, month, and time slot.
- 🏅 **VIP & Quartile Segmentation:** Identify top customers and segment by spending.
- 📦 **Exercise script:** Sections are meant to be run step by step in an IDE (e.g. Spyder).

---

## 🗂️ Repository Structure

```
Invoice_analysis/
├── Invoice_analysis.py
├── ventas-por-factura.csv
└── README.md
```

---

## ⚡ Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/Skorpion02/Invoice_analysis.git
cd Invoice_analysis

# 2. Install dependencies
pip install pandas unidecode
```

3. Edit the `pd.read_csv(...)` path in `Invoice_analysis.py` so it points to `ventas-por-factura.csv`.
4. Run it section by section in Spyder or Jupyter and inspect the resulting DataFrames.

> Note: some later sections reference columns that are not created or are named differently (e.g. `franja_horaria`, `dia_semana`, `Total_pais`) and need fixing before a full run.

---

## 🔍 Analysis Outline

1. **Initial Exploration:** Load, inspect, and format the data.
2. **Feature Engineering:** Add columns for year/month/day, time slots, etc.
3. **Customer & Country Analysis:** Group by customer/country, identify VIPs.
4. **Temporal Trends:** Compare sales by semester and time slot.
5. **Advanced Segmentation:** Quartiles, top customers, and correlation analysis.

---

## 🤝 Contributing

Contributions, ideas, and feature requests are welcome!

- Check [issues](https://github.com/Skorpion02/Invoice_analysis/issues)
- Open a [pull request](https://github.com/Skorpion02/Invoice_analysis/pulls)
- ⭐ Star this repo to support the project!

---

## 📬 Contact

- **Author:** [Skorpion02](https://github.com/Skorpion02)
- **Repository:** [Invoice_analysis](https://github.com/Skorpion02/Invoice_analysis)

---

## 📝 License

This project is licensed under the [MIT License](LICENSE).

---

⭐️ **If you found this project helpful, please give it a star!**

---

<div align="center">
  <b>Made with ❤️ by Skorpion02</b>
</div>
