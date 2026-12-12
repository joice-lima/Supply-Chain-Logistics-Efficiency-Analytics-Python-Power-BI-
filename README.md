Supply Chain & Logistics Efficiency Analytics (Python + Power BI)


📌 Project Overview

An end-to-end Business Intelligence and data engineering project analyzing 96,478 delivered e-commerce orders (R$ 15.42M in revenue) to evaluate On-Time Delivery (OTIF) performance, order-to-delivery lead times, and regional freight bottlenecks across Brazil.
Using Python (Pandas) for multi-table ETL and data cleaning alongside Microsoft Power BI for relational data modeling and executive visualization, this solution transforms raw transactional tables into an analytical Star Schema that uncovers how regional shipping costs correlate with delivery delays and seasonal demand spikes.

🗄️ 1. Raw Data Sources & Input Structure

The project started with multiple relational e-commerce datasets containing customer locations, order timestamps, product categories, freight costs, and payment records:
• olist_customers_dataset.csv / Customer Data: Unique customer identifiers (customer_id, customer_unique_id), zip code prefixes, cities, and Brazilian states (customer_state) used to map regional delivery performance.
• Order Payments Dataset: Transaction payment types, installment counts, and payment values (payment_value) used to validate total order revenue (R$ 15.42M).
• Orders, Items & Products Tables: Order purchase timestamps, carrier handoff dates, actual customer delivery dates, estimated delivery dates, item prices, and freight charges (freight_value).

Raw Input Data Snapshots

Customer Dataset (olist_customers_dataset.png):
