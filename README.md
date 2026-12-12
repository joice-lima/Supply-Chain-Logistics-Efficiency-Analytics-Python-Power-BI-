# Supply Chain & Logistics Efficiency Analytics (Python + Power BI)

## 📌 Project Overview
An end-to-end Business Intelligence and data engineering project analyzing **96,478 delivered e-commerce orders** (`R$ 15.42M` in revenue) to evaluate **On-Time Delivery (OTIF) performance**, **order-to-delivery lead times**, and **regional freight bottlenecks** across Brazil.

Using **Python (Pandas)** for multi-table ETL and data cleaning alongside **Microsoft Power BI** for relational data modeling and executive visualization, this solution transforms raw transactional tables into an analytical Star Schema that uncovers how regional shipping costs correlate with delivery delays and seasonal demand spikes.

---

## 🗄️ 1. Raw Data Sources & Input Structure
The project started with multiple relational e-commerce datasets containing customer locations, order timestamps, product categories, freight costs, and payment records:

* **`olist_customers_dataset.csv` / Customer Data:** Unique customer identifiers (`customer_id`, `customer_unique_id`), zip code prefixes, cities, and Brazilian states (`customer_state`) used to map regional delivery performance.
* **Order Payments Dataset:** Transaction payment types, installment counts, and payment values (`payment_value`) used to validate total order revenue (`R$ 15.42M`).
* **Orders, Items & Products Tables:** Order purchase timestamps, carrier handoff dates, actual customer delivery dates, estimated delivery dates, item prices, and freight charges (`freight_value`).

### Raw Input Data Snapshots

**Customer Dataset (`olist_customers_dataset.png`):**
![Customer Dataset](olist_customers_dataset.png)

**Order Payments Dataset (`olist_order_payments_dataset.png`):**
![Order Payments Dataset](olist_order_payments_dataset.png)

---

## 🧹 2. Data Cleaning & ETL Transformation (Python / Pandas)
In `01_supply_chain_etl.ipynb`, raw CSV files were cleaned, merged, and enriched before loading into Power BI:

1. **Filtering & Deduplication:** Filtered orders strictly to `order_status == 'delivered'` (`96,478` valid orders) and removed incomplete timestamp records.
2. **Datetime Standardization:** Converted raw string timestamps into proper datetime objects to calculate exact transit durations.
3. **Feature Engineering:**
   * Calculated **Lead Time (Days)** (`order_delivered_customer_date - order_purchase_timestamp`), averaging **12.01 days**.
   * Created the boolean SLA flag **`is_delayed`** (`actual_delivery > estimated_delivery`), identifying **~6,530 late deliveries** (`6.77%`) vs. **93.23% On-Time**.
4. **Relational Schema Export:** Exported clean fact and dimension tables (`fEntregas` + dimensions) ready for Star Schema modeling.

### Cleaned Analytical Dataset (`supply_chain_clean.png`)
![Cleaned Supply Chain Dataset](supply_chain_clean.png)

---

## 📊 3. Executive Power BI Dashboards & Key Insights

### Page 1: Supply Chain & Logistics Performance
![Supply Chain Overview](01_Supply_Chain_Overview.png)

* **KPI Summary:** Instant visibility into total order volume (`96,478`), gross revenue (`R$ 15.42M`), overall OTIF SLA (`93.23%`), and average delivery lead time (`12.01 days`).
* **Monthly Delivered Orders Trend:** Tracks order growth from 2016 to 2018, highlighting the November 2017 Black Friday volume surge.
* **Top States by Avg. Lead Time (Days):** Pinpoints northern states (`RR`, `AP`, `AM`, `AL`, `PA`) experiencing average delivery times exceeding **23–28 days**.
* **Top Product Categories by Volume:** Identifies high-turnover categories driving warehouse and fulfillment capacity.

### Page 2: Delivery Bottlenecks & Freight Efficiency
![Delivery Bottlenecks & Freight Efficiency](02_Delivery_Bottlenecks_%26_Freight_Efficiency.png)

* **On-Time vs. Late Delivery Rate by Month:** Combo chart revealing how holiday order spikes (Nov 2017 – Mar 2018) compressed on-time delivery performance.
* **Lowest On-Time Delivery Rate by State:** Ranks underperforming states (`AL`, `MA`, `SE`, `PI`, `CE`) requiring carrier SLA renegotiation.
* **Avg. Freight Cost vs. Lead Time by State (Scatter Plot):** Demonstrates an inverse efficiency gap—southeastern hubs (`SP`, `MG`) enjoy low shipping fees (`~R$ 15–18`) and fast delivery (`8–11 days`), whereas northern states pay the highest freight (`R$ 35–45+`) while waiting nearly 3x longer.

---

## 💡 4. Business Recommendations
1. **Regional Distribution Hubs:** Establish forward fulfillment centers in the Northeast/North (`BA` or `PE`) to cut 20+ day transit times and reduce high cross-country freight costs.
2. **Peak-Season Carrier Scaling:** Pre-allocate backup 3PL carrier capacity ahead of Q4 (November) to prevent the recurring drop in OTIF rates during promotional spikes.
3. **Freight Rate Renegotiation:** Review carrier contracts for high-freight, low-speed corridors (`RR`, `AP`, `AM`) where customers currently absorb high shipping fees without express delivery.

---

## 📂 5. Repository Files
* `01_supply_chain_etl.ipynb` — Python (Pandas) Jupyter Notebook for data cleaning, merging, and feature engineering.
* `Supply_Chain_Analytics.pbix` — Interactive Microsoft Power BI report file with DAX measures and Star Schema model.
* `01_Supply_Chain_Overview.png` & `02_Delivery_Bottlenecks_&_Freight_Efficiency.png` — Final Power BI dashboard pages.
* `olist_customers_dataset.csv`, `olist_customers_dataset.png`, `olist_order_payments_dataset.png`, `supply_chain_clean.png` — Raw datasets and cleaned pipeline verification snapshots.
