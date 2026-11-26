# 📊 Superstore Sales & Product Performance Dashboard (Power BI)

An interactive, executive-grade Power BI dashboard built on the Global Superstore dataset (2011–2015) to analyze overall sales performance, regional profitability, customer segments, and product-level unit volume.

## 🖼️ Dashboard Preview

### 1. Superstore Sales Overview
![Superstore Sales Overview](Screenshot%202026-11-27%20030849.png)

### 2. Product Performance
![Product Performance](Screenshot%202026-11-27%20030929.png)

---

## 🎯 Project Objectives
* Design a clean **Star Schema** data model from raw retail transaction records.
* Build dynamic KPIs and business metrics using **DAX**.
* Create a multi-page interactive report with cross-filtering and **Year**, **Region**, and **Category** slicers.
* Translate raw sales data into clear, actionable business insights for stakeholders.

---

## 🗂️ Data Model & Architecture
* **Star Schema Design:** Structured around a central fact table (`Fact_Orders`) connected via one-to-many relationships to four dimension tables:
  * `Dim_Product` (Category, Sub-Category, Product Name, Product ID)
  * `Dim_Customer` (Customer Name, Customer ID, Segment)
  * `Dim_Geography` (Region, Country, City)
  * `Dim_Date` (Order Date, Year, Month)
* **Data Cleaning (Power Query):** Standardized data types, removed duplicate/redundant fields, and structured clean lookup dimensions.
* **Measures Table:** Centralized all custom DAX calculations inside a dedicated `_measures` folder for clean report organization.

---

## 📐 Key DAX Measures
* **Total Sales:** `SUM(Fact_Orders[Sales])` — **$12.64M**
* **Total Profit:** `SUM(Fact_Orders[Profit])` — **$1.47M**
* **Total Orders:** `DISTINCTCOUNT(Fact_Orders[Order ID])` — **25K**
* **Total Customers:** `DISTINCTCOUNT(Fact_Orders[Customer ID])` — **2K**
* **Total Quantity:** `SUM(Fact_Orders[Quantity])`
* **Profit Margin %:** `DIVIDE([Total Profit], [Total Sales], 0)`
* **Avg Discount %:** `AVERAGE(Fact_Orders[Discount])`

---

## 🖥️ Dashboard Pages & Features
1. **Superstore Sales Overview:**
   * Executive KPI cards for **Total Sales ($12.64M)**, **Total Profit ($1.47M)**, **Total Orders (25K)**, and **Total Customers (2K)**.
   * **Monthly Sales Trend** line chart tracking multi-year growth.
   * **Profit by Region** horizontal bar chart comparing regional profitability.
   * **Sales by Customer Segment** donut chart (Consumer, Corporate, Home Office) and **Sales by Category** bar chart.
2. **Product Performance:**
   * Top-1 filtered tables highlighting the **Most Selling Product** (*Apple Smart Phone, Full Size*) and **Least Selling Product** by revenue.
   * **Top 10 Products by Units Sold** stacked bar chart showing annual volume breakdown.
   * **Units Sold by Category** donut chart alongside SKU count KPIs (**10.29K** products, **17** sub-categories, **3** categories) and an executive **Key Insights** summary card.

---

## 💡 Key Business Insights
* **Revenue vs. Volume Drivers:** **Technology** leads overall revenue through high-value items like smartphones and copiers, whereas **Office Supplies** (led by *Staples* at 876 units and *Cardinal Index Tabs*) drive the highest unit volume.
* **Consistent Growth:** Monthly sales demonstrate steady year-over-year upward momentum from 2011 to 2015, with the **Consumer** segment contributing the largest share of total revenue.
* **Catalog Breadth:** Demand spans 10.29K unique product SKUs across 3 categories and 17 sub-categories.

---

## 📁 Repository Contents
* `powerbi_project_superstore.pbix` — Complete interactive Power BI Desktop report and data model
* `powerbi_project_superstore.pdf` — Static PDF export of both report pages
* `Screenshot 2026-11-27 030849.png` — Superstore Sales Overview screenshot
* `Screenshot 2026-11-27 030929.png` — Product Performance screenshot
