# MarketPulse – E-Commerce Business Analytics

**End-to-end e-commerce analytics platform transforming 99,441 marketplace orders into a 3NF PostgreSQL warehouse, RFM + K-Means customer segments, and a 4-page Power BI executive dashboard.**

MarketPulse analyzes sales performance, customer retention, product and seller operations, and cross-border delivery efficiency (2022–2024). It turns fragmented CSV exports into reproducible Python pipelines, SQL business queries, and interactive BI reporting.

[GitHub Repository](https://github.com/Sanjuu887/MarketPulse) · [Power BI Report](https://app.powerbi.com/groups/me/reports/753e2d50-605e-4d5b-8168-c9d78203ee4b/93c5608420eaf3d2ddb3?experience=power-bi) *(requires Power BI sign-in / workspace permissions)*

---

## Project Highlights

| Orders Analyzed | Non-Canceled Revenue | Customers Segmented | RFM Segments | SQL Queries | Power BI Pages | DAX Measures |
|---:|---:|---:|---:|---:|---:|---:|
| **99,441** | **€15.87M** | **95,560** | **6** | **10** | **4** | **31** |

---

## Business Problem & Objectives

Dispersed transactional, payment, review, and logistics tables made it difficult to diagnose why revenue growth plateaued in 2024, why repeat buying remained low, and where fulfillment delays lowered customer satisfaction.

MarketPulse solves these problems by:

- Tracking net revenue, AOV, seasonality, cancellation rate, and payment mix.
- Quantifying repeat-purchase behavior and segmenting active buyers via RFM + K-Means.
- Identifying top product categories, review distributions, and seller late-shipment risk.
- Measuring on-time vs. late delivery SLAs, cross-border bottlenecks, and review impact.

---

## Technologies Used

- **Python:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn (`StandardScaler`, `KMeans`)
- **Database & SQL:** PostgreSQL, 3NF DDL, CTEs, Window Functions, Analytical Views
- **Business Intelligence:** Power BI Desktop (`PBIP` / `PBIR` / `TMDL`), 9 Star-Schema Relationships, 31 DAX Measures
- **Tooling:** Jupyter Notebook, Git, GitHub

---

## Project Workflow

```text
  Raw E-Commerce Data (8 CSV Tables)
         │
         ▼
  Data Cleaning & Validation (Python — 0 Orphan Foreign Keys)
         │
         ├──▶ Exploratory Data Analysis (9 Figures)
         ├──▶ RFM + K-Means Segmentation (6 Segments, 95,560 Buyers)
         │
         ▼
  PostgreSQL 3NF Warehouse + BI Views (10 Business SQL Queries)
         │
         ▼
  Power BI 4-Page Dashboard (31 DAX Measures) ──▶ Business Insights
```

---

## Key Results & Business Insights

- **Revenue Performance:** Generated **€15,865,616.52** (`€15.87M`) in non-canceled revenue across **98,816** orders (**€160.56** AOV, **0.63%** cancellation rate), peaking in November 2023 (**€1.19M**). Credit cards account for **78.44%** of revenue.
- **Customer Retention:** **96.94%** (**92,636**) of active buyers placed only one order (**3.06%** repeat buyer rate, **1.03** orders per customer).
- **RFM Segmentation:** **Recent High Spenders** (**26,116** buyers) drive **38.76%** of revenue, while **VIP Spenders** (**0.50%** of buyers) generate **6.53%** (**€2,168.20** avg spend).
- **Category & Geography Leaders:** **Germany** (**37.47%**), **France** (**13.40%**), and **Netherlands** (**11.70%**) generate **62.57%** of revenue; `Health_Beauty` (**€1.26M**) leads **72** categories.
- **Delivery Impact:** Overall delivery averages **12.53 days** (median **10.0 days**) with **93.23%** on-time and **6.77%** late delivery. On-time orders earn **4.29 / 5.0** reviews compared to **2.27 / 5.0** for late deliveries (`Germany -> France`: **14.07%** late).

---

## Power BI Dashboard

Interactive report link: [Open MarketPulse in Power BI](https://app.powerbi.com/groups/me/reports/753e2d50-605e-4d5b-8168-c9d78203ee4b/93c5608420eaf3d2ddb3?experience=power-bi) *(Power BI sign-in or workspace permissions may be required)*.

### 1. Sales Performance
Tracks revenue, non-canceled orders, AOV, YoY growth, cancellation rate, chronological monthly revenue and order trends, all-order status mix, payment methods, and top customer countries.

![Sales Performance](powerbi/screenshots/01_sales_performance.png)

### 2. Customer Analytics
Analyzes unique buyers, repeat buyer rate, orders per customer, average monetary value and recency, RFM segment shares, recency-vs-monetary positioning, age/gender revenue split, and country breakdown.

![Customer Analytics](powerbi/screenshots/02_customer_analytics.png)

### 3. Product & Seller Analytics
Evaluates item sales revenue, units sold, active sellers and categories, product review scores, category revenue treemap, top products, seller late-shipment performance, and payment method mix.

![Product & Seller Analytics](powerbi/screenshots/03_product_seller.png)

### 4. Delivery Performance
Monitors delivered orders, on-time vs. late delivery rates, average and median transit days, monthly delivery trends, review score impact by delivery status, cross-border routes, and seller shipping SLAs.

![Delivery Performance](powerbi/screenshots/04_delivery_performance.png)

---

## Project Documentation & Links

| Resource | Link |
|---|---|
| **GitHub Repository** | [Sanjuu887/MarketPulse](https://github.com/Sanjuu887/MarketPulse) |
| **Power BI Report** | [Power BI Service Link](https://app.powerbi.com/groups/me/reports/753e2d50-605e-4d5b-8168-c9d78203ee4b/93c5608420eaf3d2ddb3?experience=power-bi) *(sign-in / permissions may be required)* |
| **Business Insights Report** | [reports/BUSINESS_INSIGHTS_REPORT.md](reports/BUSINESS_INSIGHTS_REPORT.md) |
| **SQL Analysis Results** | [reports/sql_analysis_results.md](reports/sql_analysis_results.md) |
| **DAX Measures Reference (31 Measures)** | [docs/DAX_MEASURES.md](docs/DAX_MEASURES.md) |
| **Power BI Setup Guide** | [docs/POWERBI_SETUP_GUIDE.md](docs/POWERBI_SETUP_GUIDE.md) |
| **Dataset & Download Guide** | [data/README.md](data/README.md) |

---

## How to Run Locally

```powershell
# 1. Clone and set up environment
git clone https://github.com/Sanjuu887/MarketPulse.git
cd MarketPulse
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

1. Place the 8 raw Fecom Inc. CSV files into `data/raw/` per [data/README.md](data/README.md).
2. Run Python cleaning, EDA, and RFM segmentation:
   ```powershell
   .venv\Scripts\python.exe scripts\data_cleaning.py
   .venv\Scripts\python.exe scripts\eda_analysis.py
   .venv\Scripts\python.exe scripts\rfm_segmentation.py
   ```
3. Copy [config.example.py](config.example.py) to `config.py` with your local PostgreSQL credentials, then load and validate:
   ```powershell
   .venv\Scripts\python.exe scripts\load_to_postgres.py
   .venv\Scripts\python.exe scripts\run_sql_analysis.py
   .venv\Scripts\python.exe scripts\validate_project.py
   ```
4. Open [powerbi/MarketPulse_Dashboard.pbip](powerbi/MarketPulse_Dashboard.pbip) in Power BI Desktop following [docs/POWERBI_SETUP_GUIDE.md](docs/POWERBI_SETUP_GUIDE.md).

---

## Future Improvements

- Automated ETL pipeline scheduling and Power BI dataset refresh.
- Customer retention and cohort analysis dashboards powered by `vw_customer_cohorts`.
- Predictive delivery-delay risk scoring using seller dispatch history and cross-border routes.

