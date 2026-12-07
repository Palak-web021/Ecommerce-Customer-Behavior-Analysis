<h1 align="center">🛒 E-Commerce Customer Behavior Analysis</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/NumPy-Statistics-013243?logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Matplotlib-Visualization-11557C" alt="Matplotlib">
  <img src="https://img.shields.io/badge/Seaborn-Visualization-4C72B0" alt="Seaborn">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
</p>

<p align="center">
  An end-to-end exploratory data analysis of e-commerce orders: cleaning, revenue trends, product performance, repeat vs one-time customers, and customer segmentation.
</p>

> **Dataset disclosure:** The included dataset is synthetic and generated for this portfolio project. It contains no real customer or company records. All results are illustrative.

---

## 📌 Overview
This project cleans messy transactional records, calculates recognized revenue for delivered orders, explores sales across product categories, payment methods and devices, compares repeat and one-time customers, and segments customers by spending and purchase frequency to show which groups drive the most value.

## 🎯 Project objectives
- Clean and prepare transactional data.
- Analyze revenue, orders, products, and customer behavior.
- Compare one-time and repeat customers.
- Segment customers using purchase frequency and spending.
- Explore numerical relationships and potential outliers.
- Communicate findings with clear visualizations.

## 📊 Visual results

### Monthly revenue trend
How recognized revenue changes month by month.

![Monthly revenue trend](visualizations/monthly_revenue_trend.png)

### Revenue by product category
Which categories contribute the most revenue.

![Revenue by category](visualizations/revenue_by_category.png)

### Payment methods and devices
Revenue by payment method and orders by device type.

![Payment and device analysis](visualizations/payment_and_device_analysis.png)

### Repeat vs one-time customers
How the two customer groups compare.

![Repeat vs one-time customers](visualizations/repeat_vs_one_time_customers.png)

### Customer segments
Customers grouped by spending and purchase frequency.

![Customer segments](visualizations/customer_segments.png)

### Correlation heatmap
Relationships among age, quantity, price, discount, shipping days, rating and revenue.

![Correlation heatmap](visualizations/correlation_heatmap.png)

## 🔄 Analysis workflow
1. Load and inspect the data.
2. Identify missing values and duplicate records.
3. Clean fields, validate numeric values, and parse dates.
4. Engineer gross sales, discounts, net sales, and recognized revenue.
5. Perform EDA on monthly revenue, product categories, payment methods, and devices.
6. Build customer-level summaries.
7. Compare repeat and one-time customers.
8. Segment customers using spending and purchase frequency ranks.
9. Calculate NumPy-based statistics and investigate high-value orders using the IQR rule.
10. Explore correlations and export summary tables.

## ❓ Key questions explored
- How does recognized revenue change month by month?
- Which product categories contribute the most revenue?
- Which payment methods and devices are associated with orders and revenue?
- How do repeat and one-time customers differ?
- Which customer segments contribute the most spend?
- What relationships appear among discount, delivery time, rating, and revenue?

## 🛠️ Tools and libraries
| Tool | Used for |
|---|---|
| Python 3 | Core language and user-defined functions |
| Jupyter Notebook | Interactive analysis and documentation |
| NumPy | Arrays and statistics |
| Pandas | Cleaning, filtering, grouping and aggregation |
| Matplotlib | Base charts |
| Seaborn | Statistical visualizations |

## 📁 Repository structure
```text
Ecommerce-Customer-Behavior-Analysis/
├── data/
│   ├── ecommerce_orders_raw.csv
│   └── DATA_DICTIONARY.md
├── notebooks/
│   └── Ecommerce_Customer_Behavior_Analysis.ipynb
├── visualizations/
│   └── (charts and summary tables exported by the notebook)
├── requirements.txt
├── .gitignore
└── README.md
```

## ▶️ How to run
1. Download or clone this repository.
2. Create and activate a Python virtual environment (recommended).
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
5. Open `notebooks/Ecommerce_Customer_Behavior_Analysis.ipynb`.
6. Run all cells from top to bottom.

The notebook expects the working directory to be the repository root. If you launch Jupyter from another directory, update `PROJECT_DIR` and `DATA_PATH` in the setup cell.

## 📐 Metric definition
Recognized revenue is calculated for delivered orders only:

`quantity × unit_price × (1 − discount_pct / 100)`

Cancelled and returned orders are not counted as recognized revenue in this educational analysis.

## ⚠️ Limitations
- Data is synthetic, not sourced from an actual retailer.
- Customer segmentation is rule-based and intended for exploratory analysis, not a validated marketing model.
- Correlation does not establish causation.
- High-value orders are flagged for investigation and are not automatically removed.

## 💡 Skills demonstrated
Python fundamentals, user-defined functions, NumPy arrays and statistics, Pandas cleaning and aggregation, EDA, feature engineering, customer segmentation, data visualization, and analytical communication.
