# MarketPulse – Power BI Dashboard Setup & Usage Guide

The 4-page MarketPulse dashboard is stored in Power BI Project (`.pbip` + PBIR + TMDL) format under `powerbi/`:
- **Project Entry Point:** `powerbi/MarketPulse_Dashboard.pbip`
- **Report Definition (PBIR):** `powerbi/MarketPulse_Dashboard.Report/`
- **Semantic Model (TMDL):** `powerbi/MarketPulse_Dashboard.SemanticModel/`
- **Theme:** `powerbi/MarketPulse_Theme.json`
- **DAX Reference:** [docs/DAX_MEASURES.md](DAX_MEASURES.md)

---

## 1. Open & Refresh the Existing PBIP Project

1. Ensure your local PostgreSQL `marketpulse` database is loaded (`python scripts/load_to_postgres.py`).
2. Open **Power BI Desktop** (with PBIR preview enabled if prompted, or modern Power BI Desktop release) and open `powerbi/MarketPulse_Dashboard.pbip`.
3. Click **Home -> Refresh** and authenticate to PostgreSQL (`localhost:5432`, database `marketpulse`) to populate all 8 tables/views:
   - `public calendar`
   - `public vw_order_facts`
   - `public vw_delivery_items`
   - `public customer_list`
   - `public customer_segments`
   - `public products`
   - `public sellers_list`
   - `public geolocations`
4. Verify the unfiltered KPI cards on all 4 pages against the PostgreSQL validation targets in [docs/DAX_MEASURES.md](DAX_MEASURES.md).

---

## 2. Dashboard Pages Overview

### Page 1: Sales Performance
- **Slicers:** `public calendar[year]`, `public calendar[month_name]`, `public geolocations[geo_country]`
- **KPI Cards:** `Total Revenue`, `Total Orders`, `Average Order Value (AOV)`, `Revenue YoY Growth %`, `Cancellation Rate %`
- **Visuals:**
  1. *Monthly Revenue & Order Volume Trend* (`lineClusteredColumnComboChart`, sorted chronologically by `year_month` Ascending)
  2. *Order Status Breakdown (All Orders)* (`donutChart`, using `All Orders` so `canceled` is accurately included)
  3. *Revenue by Primary Payment Type* (`clusteredBarChart`)
  4. *Top Customer Countries by Revenue* (`clusteredBarChart`)
  5. *Monthly Revenue & YoY Growth Breakdown* (`tableEx`: `month_name`, `Total Revenue`, `Revenue PY`, `Revenue YoY Growth %`, `Total Orders`, `Average Order Value (AOV)`)

### Page 2: Customer Analytics
- **Slicers:** `public customer_segments[customer_segment]`, `public calendar[year]`, `public geolocations[geo_country]`
- **KPI Cards:** `Unique Buyers`, `Repeat Buyer Rate %`, `Orders per Customer (APC)`, `Avg Customer Monetary`, `Avg Customer Recency (Days)`
- **Visuals:**
  1. *Customer & Revenue Share by RFM Segment* (`clusteredBarChart`)
  2. *RFM Segment Map (Recency vs Avg Monetary)* (`scatterChart`)
  3. *Revenue by Customer Age Group & Gender* (`clusteredColumnChart`)
  4. *RFM Segment & Repeat Buyer Summary* (`tableEx`)
  5. *Repeat Buyer Rate % by RFM Segment* (`clusteredBarChart`)
  6. *Customer Geography: Top Countries* (`tableEx`)

### Page 3: Product & Seller Analytics
- **Slicers:** `public calendar[year]`, `public products[product_category_name]`, `public vw_delivery_items[seller_country]`
- **KPI Cards:** `Item Sales Revenue`, `Units Sold`, `Active Sellers`, `Active Categories`, `Avg Product Review Score`
- **Visuals:**
  1. *Category Performance by Item Sales Revenue* (`treemap`)
  2. *Top Products by Revenue* (`tableEx` with compact `product_id` column width, `product_category_name`, `Item Sales Revenue`, `Units Sold`, `Avg Item Price`, `Avg Product Review Score`)
  3. *Product Review Score Distribution (Units Sold)* (`clusteredColumnChart`)
  4. *Category Performance Summary* (`tableEx`)
  5. *Seller Performance Summary* (`tableEx`)
  6. *Payment Type Analysis (Total Revenue)* (`clusteredBarChart`)

### Page 4: Delivery Performance
- **Slicers:** `public calendar[year]`, `public vw_delivery_items[seller_country]`, `public geolocations[geo_country]`
- **KPI Cards:** `Delivered Orders`, `On-Time Delivery Rate (ODR) %`, `Late Delivery Rate (LDR) %`, `Avg Delivery Days`, `Median Delivery Days`
- **Visuals:**
  1. *Monthly Avg Delivery Days & Late Delivery Rate %* (`lineClusteredColumnComboChart`, sorted chronologically by `year_month` Ascending)
  2. *Order Volume by Delivery Status (All Orders)* (`donutChart`, using `All Orders`)
  3. *Avg Review Score by Delivery Status* (`clusteredBarChart`)
  4. *Top Delivery Routes (Seller Country to Customer Country)* (`tableEx` using `'public vw_delivery_items'` route measures)
  5. *Seller Shipping Performance (Late Shipment Rate)* (`tableEx`)

---

## 3. Exporting Dashboard Screenshots

After refreshing `powerbi/MarketPulse_Dashboard.pbip` in Power BI Desktop, export screenshots of each page into `powerbi/screenshots/` using these exact filenames:
- `powerbi/screenshots/01_sales_performance.png`
- `powerbi/screenshots/02_customer_analytics.png`
- `powerbi/screenshots/03_product_seller.png`
- `powerbi/screenshots/04_delivery_performance.png`
