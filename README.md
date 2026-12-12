Supply Chain & Logistics Efficiency Analytics (Python + Power BI)


📌 Project Overview

An end-to-end Business Intelligence and data engineering project analyzing 96,478 delivered e-commerce orders (R$ 15.42M in revenue) to evaluate On-Time Delivery (OTIF) performance, order-to-delivery lead times, and regional freight bottlenecks across Brazil.
Using Python (Pandas) for multi-table ETL and data cleaning alongside Microsoft Power BI for relational data modeling and executive visualization, this solution uncovers how regional shipping costs correlate with delivery delays and seasonal demand spikes.

🛠️ Tech Stack & Architecture

• Data Cleaning & ETL: Python (Pandas, NumPy) — merged relational datasets (olist_customers_dataset, order items, products, payments, and sellers), handled missing delivery timestamps, standardized date formats, and engineered delivery SLA flags (is_delayed, lead time in days).
• Data Modeling & BI: Microsoft Power BI — Star Schema dimensional modeling (fEntregas fact table + dimension tables) and custom DAX measures.
• Key Metrics Engineered:
	• Total Delivered Orders: 96,478
	• Total Revenue: R$ 15.42M
	• On-Time Delivery Rate (OTIF): 93.23%
	• Late Deliveries: ~6,530 orders (6.77%)
	• Average Lead Time: 12.01 days
	• Average Freight Value: R$ 19.94 (~14.23% Freight-to-Order Ratio)

📊 Dashboard Highlights


Page 1: Executive Supply Chain & Logistics Performance

• KPI Summary: Instant visibility into total order volume (96,478), gross revenue (R$ 15.42M), overall OTIF SLA (93.23%), and average delivery lead time (12.01 days).
• Monthly Delivered Orders Trend: Tracks order growth from 2016 to 2018, highlighting the November 2017 Black Friday volume surge.
• Top States by Avg. Lead Time (Days): Pinpoints northern states (RR, AP, AM, AL, PA) experiencing average delivery times exceeding 23–28 days.
• Top Product Categories by Volume: Identifies high-turnover categories driving warehouse and fulfillment capacity.

Page 2: Delivery Bottlenecks & Freight Efficiency

• On-Time vs. Late Delivery Rate by Month: Combo chart revealing how holiday order spikes (Nov 2017 – Mar 2018) compressed on-time delivery performance.
• Lowest On-Time Delivery Rate by State: Ranks underperforming states (AL, MA, SE, PI, CE) requiring carrier SLA renegotiation.
• Avg. Freight Cost vs. Lead Time by State (Scatter Plot): Demonstrates an inverse efficiency gap—southeastern hubs (SP, MG) enjoy low shipping fees (~R$ 15–18) and fast delivery (8–11 days), whereas northern states pay the highest freight (R$ 35–45+) while waiting nearly 3x longer.

💡 Business Recommendations

1. Regional Distribution Hubs: Establish forward fulfillment centers in the Northeast/North (BA or PE) to cut 20+ day transit times and reduce high cross-country freight costs.
2. Peak-Season Carrier Scaling: Pre-allocate backup 3PL carrier capacity ahead of Q4 (November) to prevent the recurring drop in OTIF rates during promotional spikes.
3. Freight Rate Renegotiation: Review carrier contracts for high-freight, low-speed corridors (RR, AP, AM) where customers currently absorb high shipping fees without express delivery.

📂 Repository Files

• 01_supply_chain_etl.ipynb — Python (Pandas) Jupyter Notebook for data cleaning, merging, and feature engineering.
• Supply_Chain_Analytics.pbix — Interactive Microsoft Power BI report file with DAX measures and Star Schema model.
• 01_Supply_Chain_Overview.png — Executive overview dashboard screenshot (Page 1).
• 02_Delivery_Bottlenecks_&_Freight_Efficiency.png — Regional bottlenecks and freight efficiency screenshot (Page 2).
• olist_customers_dataset.csv — Customer regional dataset used for geographic enrichment.
• olist_customers_dataset.png, olist_order_payments_dataset.png, supply_chain_clean.png — Data pipeline and cleaned dataset verification snapshots.
