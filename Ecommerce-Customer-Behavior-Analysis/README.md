# E-Commerce Customer Behavior Analysis

A medium-level Python data analytics project exploring e-commerce sales, customer purchasing patterns, product performance, and operational indicators.

> **Dataset disclosure:** The included dataset is synthetic and generated for this portfolio project. It contains no real customer or company records. All results are illustrative.

## Project objectives
- Clean and prepare transactional data.
- Analyze revenue, orders, products, and customer behavior.
- Compare one-time and repeat customers.
- Segment customers using purchase frequency and spending.
- Explore numerical relationships and potential outliers.
- Communicate findings with clear visualizations.

## Tools and libraries
- Python 3
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn

## Repository structure
```text
Ecommerce-Customer-Behavior-Analysis/
├── data/
│   └── ecommerce_orders_raw.csv
├── notebooks/
│   └── Ecommerce_Customer_Behavior_Analysis.ipynb
├── visualizations/
│   └── (charts generated when the notebook is run)
├── reports/
├── requirements.txt
├── .gitignore
└── README.md
```

## Analysis workflow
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

## Key questions explored
- How does recognized revenue change month by month?
- Which product categories contribute the most revenue?
- Which payment methods and devices are associated with orders and revenue?
- How do repeat and one-time customers differ?
- Which customer segments contribute the most spend?
- What relationships appear among discount, delivery time, rating, and revenue?

## How to run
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

## Metric definition
Recognized revenue is calculated for delivered orders only:
`quantity × unit_price × (1 − discount_pct / 100)`

Cancelled and returned orders are not counted as recognized revenue in this educational analysis.

## Limitations
- Data is synthetic, not sourced from an actual retailer.
- Customer segmentation is rule-based and intended for exploratory analysis, not a validated marketing model.
- Correlation does not establish causation.
- High-value orders are flagged for investigation and are not automatically removed.

## Skills demonstrated
Python fundamentals, user-defined functions, NumPy arrays and statistics, Pandas cleaning and aggregation, EDA, feature engineering, customer segmentation, data visualization, and analytical communication.
