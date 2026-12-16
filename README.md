#  Power BI Project: Inventory & Supply Chain Management Analysis | End-to-End Dashboard

Optimizing inventory flow and warehouse capacity is vital to cutting holding costs and preventing stockouts. In this end-to-end Power BI project, I transformed raw supply chain data into an executive decision-making dashboard — uncovering insights across warehouse utilization, inventory turnover, backorder fulfillment, and regional cost performance to mirror real-world logistics operations.

<img width="1493" height="839" alt="dashboard_overview png" src="https://github.com/user-attachments/assets/4131bf11-127b-45f8-b656-b8eb757b2a77" />


## 📊 Dashboard Overview

* **Executive KPI Cards:** Displays real-time **Warehouse Utilization (34.08%)**, **Days Sales of Inventory (15.56 Days)**, and **Inventory Turnover Ratio (23.47)** at a glance.
* **Warehouse Utilization Gauge:** Compares current warehouse capacity usage (**34.08%**) against the target benchmark (**75.00%**) to highlight available storage headroom.
* **Cost of Goods Sold (COGS) by Zone & Category:** Breaks down regional cost performance across **North, West, East, and South** zones for *Accessories, Clothing, Electronics, and Furniture*.
* **Average Lead Time by Category:** Donut chart tracking delivery consistency across categories, averaging **15.74 days** overall (*15.29 to 16.60 days* per category).
* **Backorder Status Breakdown:** Column chart tracking **1,200 total backorders** across **Fulfilled (838)**, **Pending (248)**, and **Canceled (114)** orders.
* **Inventory Level by Category & Zone:** Clustered bar chart comparing stock volume across all four zones and product categories.
* **Sales Trend (2020–2024):** Area chart illustrating unit sales growth from 2020 through a strong post-2021 recovery sustaining **~200K annual units**.
* **Interactive Slicers:** Dynamic **Region** dropdown and **Category** button slicers allowing instant cross-filtering across every visual.

## 🛠️ Tools & Technologies Used

* **Microsoft Power BI Desktop:** End-to-end data modeling, custom visual formatting, and interactive dashboard design.
* **Power Query (ETL):** Data cleaning, column transformation, and structuring raw supply chain records for analysis.
* **DAX (Data Analysis Expressions):** Custom measures for Inventory Turnover Ratio, Days Sales of Inventory, Warehouse Utilization %, Total COGS, and Average Lead Time.
* **Excel / CSV:** Raw supply chain dataset storage and initial data validation.

## 🚀 Project Highlights

In this project, I focused on:

* 🧹 **Data Cleaning & Transformation:** Used Power Query to clean, structure, and model the supply chain dataset for reliable multi-year analysis.
* 📦 **Inventory Metrics:** Tracked stock levels across product categories, warehouse utilization, days sales of inventory, and inventory turnover ratio.
* 🚚 **Supply Chain KPIs:** Analyzed supplier lead times and backorder fulfillment statuses to identify operational bottlenecks.
* 🔢 **Advanced DAX Calculations:** Built dynamic measures for Cost of Goods Sold (COGS), turnover ratios, utilization benchmarks, and multi-year unit sales.
* 📊 **Professional Dashboard Design:** Created an executive-level dashboard with custom themes, card visuals, and intuitive slicers.
* 📖 **Real-World Storytelling Techniques:** Presented regional cost distribution and multi-year sales trends clearly for business stakeholders.

## 📂 Repository Structure

* **inventory_supply_chain_analysis.pbix** — Complete Power BI Desktop report file
* **data/** — Raw supply chain dataset used for modeling
* **images/** — High-resolution dashboard preview screenshot
