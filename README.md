# ☕ Coffee Bean Sales Analysis

An end-to-end exploratory data analysis (EDA) project examining coffee bean sales performance — covering data cleaning, feature engineering, descriptive statistics, and visualization — culminating in a business performance report with actionable recommendations.

## 📊 Project Overview

This project analyzes 1,000 coffee bean orders to understand revenue trends, seasonality, product performance, customer behavior, and geographic distribution. Raw transactional data (orders, customers, products) is cleaned and merged into a single analytical dataset, then explored to surface business insights and growth opportunities.

**Key headline findings:**
- Total revenue: **$45,134** across 1,000 orders
- Revenue peaked in **2021 ($13,766)** and dropped **49%** in **2022 ($7,063)**
- **March** and **June** are the strongest months; **August** is the weakest
- **Excelsa, Liberica,** and **Arabica** lead product performance; **Robusta** lags
- The **United States** dominates revenue contribution
- Revenue is skewed, driven by a small group of high-value customers

See [`coffee_bean_report.pdf`](coffee_bean_report.pdf) for the full write-up, including methodology, findings, and recommendations.

## 🗂️ Repository Structure

```
.
├── raw_data/
│   ├── customers.csv
│   ├── orders.csv
│   ├── products.csv
│   └── Raw Data.xlsx                  # Original multi-sheet source data
├── cleaned_data/
│   └── Coffee_Bean_Sales.csv          # Cleaned, merged, feature-engineered dataset
├── notebooks/
│   └── coffee_bean_sales.ipynb        # Full analysis notebook
├── outputs/                            # Exported charts (PNG)
│   ├── revenue over time.png
│   ├── Revenue Comparison Across Coffee Types.png
│   ├── Geographic Distribution of Sales.png
│   ├── Relationship between Revenue and Profit.png
│   ├── Loyalty vs Non-Loyalty Customers.png
│   ├── categorical_distributions.png
│   ├── correlation_heatmap.png
│   ├── Quantity_analysis.png
│   ├── Unit Price_analysis.png
│   ├── Price per 100g_analysis.png
│   └── Profit_analysis.png
├── coffee_bean_report.pdf              # Final business performance report
├── Coffee Sales Analytics Report — interactive dashboard.html
└── requirements.txt
```

## 🔍 Methodology

1. **Data Extraction** – Read raw `orders`, `customers`, and `products` sheets from `Raw Data.xlsx` and export them as standalone CSVs.
2. **Data Understanding** – Inspect shapes, dtypes, and join keys (`Customer ID`, `Product ID`) across the three tables.
3. **Data Quality Assessment** – Check for missing values, duplicate records, inconsistent text formatting, and outliers/invalid values.
4. **Data Cleaning & Preparation**
   - Drop redundant/duplicate columns before merging
   - Merge orders → customers → products into a single table
   - Convert `Order Date` to datetime
   - Impute missing `Email` / `Phone Number` fields
   - Engineer a `revenue` feature (`Quantity × Unit Price`)
   - Extract time features: `year`, `month`, `day`, `day_of_week`
   - Export the cleaned dataset to `cleaned_data/Coffee_Bean_Sales.csv`
5. **Exploratory Data Analysis** – Aggregate revenue by year, month, coffee type, country, loyalty status, and day of week; compute descriptive statistics (mean, median, quartiles).
6. **Visualization** – Generate charts for revenue trends, product comparisons, geographic distribution, revenue/profit relationships, loyalty segmentation, distributions, and a correlation heatmap.

## 💡 Key Recommendations

From the [full report](coffee_bean_report.pdf):

1. **Investigate the 2022 revenue drop** — a 49% single-year decline needs root-cause analysis (supply, pricing, market exit, or demand loss) before setting future targets.
2. **Revamp the loyalty programme** — cardholders currently spend less per order; redesign incentives around basket size (e.g., tiered rewards above $60/order).
3. **Run targeted campaigns in August and Q4** — August is the weakest month ($2.3K vs. a $4.8K peak); seasonal promotions could lift the trough by 20–30%.
4. **Expand into Ireland and the UK** — these markets together account for only 21% of revenue; investigate pricing and local preferences.
5. **Build a VIP tier** — a small cohort of top spenders drives outsized revenue; a personalized VIP programme for the top 5% of customers could protect and grow this segment.

## 🛠️ Tech Stack

- **Python** — pandas, numpy
- **Visualization** — matplotlib, seaborn
- **Data source** — Excel (`openpyxl`) and CSV
- **Environment** — Jupyter Notebook

## 🚀 Getting Started

### Prerequisites
- Python 3.x
- pip

### Installation

```bash
git clone <repository-url>
cd coffee
pip install -r requirements.txt
```

### Running the Analysis

```bash
jupyter notebook notebooks/coffee_bean_sales.ipynb
```

Run all cells in order — the notebook reads from `raw_data/`, writes the cleaned dataset to `cleaned_data/`, and saves all chart exports to `outputs/`.

## 📈 Dashboard

An interactive companion dashboard is available at [`Coffee Sales Analytics Report — interactive dashboard.html`](<Coffee Sales Analytics Report — interactive dashboard.html>) — open it directly in a browser to explore the data visually.

## 📄 Report

The full business performance report, including executive summary, methodology, findings, and recommendations, is available in [`coffee_bean_report.pdf`](coffee_bean_report.pdf).
