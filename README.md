# 📊 NIFTY 50 Data Analytics Project

## 📌 Project Overview

This project focuses on cleaning, analysing, and visualising historical NIFTY 50 stock market data using Microsoft Excel and Python.

The objective is to transform raw historical stock market data into meaningful insights through data cleaning, exploratory data analysis (EDA), and an interactive Excel dashboard.

The project covers historical market observations from **January 2000 to April 2021**.

## 🎯 Project Objectives

- Clean and organise historical stock market data.
- Identify missing values and duplicate records.
- Analyse yearly and monthly trading trends.
- Compare historical stock price performance across symbols.
- Build an Excel dashboard to present key insights.
- Document the analysis workflow using Python and Jupyter Notebook.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data analysis and dashboard |
| Python | Data processing and analysis |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Jupyter Notebook | Exploratory Data Analysis |
| Git & GitHub | Version control and project hosting |

## 📂 Project Structure

```text
NIFTY-50-Data-Analytics/
│
├── data/
│   ├── NIFTY50_Cleaned.csv
│   └── NIFTY50_Cleaned.xlsx
│
├── dashboard/
│   ├── NIFTY50_Analytics_Dashboard.xlsx
│   └── NIFTY50_Animated_Dashboard.html
│
├── notebooks/
│   └── EDA.ipynb
│
├── reports/
│   └── NIFTY50_Project_Report.pdf
│
├── README.md
├── requirements.txt
└── .gitignore
```

## 📊 Dataset Information

The cleaned dataset contains:

- **Total Records:** 470,384
- **Distinct Stock Symbols:** 65
- **Date Range:** 03 January 2000 – 30 April 2021
- **Series:** EQ

### Important Dataset Columns

| Column | Description |
|---|---|
| Date | Trading date |
| Symbol | Stock symbol |
| Open | Opening price |
| High | Highest price |
| Low | Lowest price |
| Close | Closing price |
| Prev Close | Previous closing price |
| VWAP | Volume Weighted Average Price |
| Volume | Trading volume |
| Turnover | Trading turnover |
| Trades | Number of trades |
| Deliverable Volume | Deliverable quantity |
| % Deliverable | Deliverable percentage |

## 🧹 Data Cleaning

The following data-cleaning steps were performed:

1. Inspected the original dataset.
2. Removed one malformed record.
3. Checked for duplicate records.
4. Checked for fully blank rows.
5. Standardised column names.
6. Trimmed unnecessary text whitespace.
7. Checked missing values.
8. Preserved missing optional values instead of filling them with estimated data.

### Data Quality Summary

| Check | Result |
|---|---:|
| Malformed records removed | 1 |
| Exact duplicate records | 0 |
| Fully blank rows | 0 |
| Missing Trades | 229,697 |
| Missing Deliverable Volume | 32,155 |
| Missing % Deliverable | 32,155 |

## 📈 Excel Dashboard

The Excel dashboard presents key performance indicators and visualisations to make historical stock market data easier to understand.

### Dashboard Features

- Total observations
- Number of stock symbols
- Historical data coverage
- Year-wise positive-session share
- Monthly trading volume trends
- Top 10 indexed stock price performers
- Bottom 10 indexed stock price performers

**Main Dashboard File:** `dashboard/NIFTY50_Analytics_Dashboard.xlsx`

## 🔍 Key Findings

Based on simple first-to-last indexed closing-price comparisons:

| Stock Symbol | Indexed Price Change |
|---|---:|

