# 📊 Retail Sales & Customer Insights — Power BI Dashboard

An end-to-end Power BI project analyzing retail sales performance, product profitability, store/region comparisons, and customer behavior using a star-schema data model with 5,000+ transactions.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/status-complete-brightgreen)

---

## 🎯 Project Overview

This project simulates a retail business environment to practice and demonstrate skills in:
- Data modeling (star schema)
- DAX calculations (measures & calculated columns)
- Interactive dashboard design
- Business insight generation

**Business Questions Answered:**
1. Which products and categories drive the most sales and profit?
2. What is the trend of sales over time (monthly/quarterly/yearly)?
3. Which stores or regions perform best?
4. How do customer demographics (age, gender, city) influence sales?
5. What is the average order value (AOV)?
6. How do discounts affect revenue?

---

## 🗂️ Dataset

The dataset follows a **star schema** with one fact table and three dimension tables:

| Table | Rows | Description |
|---|---|---|
| `Transactions`  | 5,000+ | TransactionID, Date, CustomerID, ProductID, StoreID, Quantity, Discount, PaymentMethod |
| `Customers` | 200 | CustomerID, FirstName, LastName, Gender, BirthDate, City, JoinDate |
| `Products` | 50 | ProductID, ProductName, Category, SubCategory, UnitPrice, CostPrice |
| `Stores` | 5 | StoreID, StoreName, City, Region |


---

## 🧮 Key DAX Measures

A selection of core measures built for this project:

DAX

```
Line Revenue = RELATED(Products[UnitPrice])*Transactions[Quantity]*(1-Transactions[Discount])

Line Profit = (RELATED(Products[UnitPrice])*(1-Transactions[Discount])-RELATED(Products[CostPrice]))*Transactions[Quantity]

Total Sales = SUM(Transactions[Line Revenue])

Total Profit = SUM(Transactions[Line Profit])

Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)

Avg Order Val = DIVIDE([Total Sales],[Total Transections],0)

Sales PY = CALCULATE([Total Sales],SAMEPERIODLASTYEAR('Calender'[Date]))

YoY Growth % = DIVIDE([Total Sales] - [Sales PY],[Sales PY],0)
```

## 📑 Dashboard Pages

### 1. Executive Overview
KPI summary (Sales, Profit, Transactions, Margin), sales trend over time, top products, category/sub-category breakdown, and monthly performance vs. goals.

![Executive Overview](Screenshots/Executive-Overview.png)

### 2. Product Profitability
Category and sub-category profit breakdown, top/bottom 10 products by profit, and a margin-vs-volume scatter analysis to identify high-value vs. underperforming products.

![Product Profitability](Screenshots/Product-Profitability.png)

### 3. Store & Region Performance
Store and regional sales comparison, city-level performance table with YoY comparison, and a geographic map view.

![Store & Region Performance](Screenshots/Store-%26-Region-Performance.png)

### 4. Customer Insights
Demographic breakdown (age, gender), top cities by sales, repeat customer rate, and a customer loyalty table ranked by sales.

![Customer Insights](Screenshots/Customer-Insights.png)

---

## 🔍 Final Project Insights

### Overall Business Performance
- The business generated total sales of **$14.30M** across **5,000 transactions**, with a healthy **27% profit margin**, indicating a stable pricing and cost structure across categories.
- Monthly performance is tracking ahead of targets: Monthly Sales beat goal by **+14.3%** and Monthly Profit beat goal by **+19.77%** — a positive growth trajectory.

### Product & Category Insights
- **Electronics** is the single largest contributor, driving **44.17% ($6.32M)** of total sales — closely matched by Fashion (43.58%), making these two the core revenue engines.
- **Groceries** contributes only **12.26%** — the smallest segment, but still valuable for portfolio diversification.
- **"Book Television"** and **"And Footwear"** are the standout performers — leading in both revenue and profit, making them priority items for inventory and marketing focus.
- The Margin Analysis scatter chart shows most products cluster in the **20–35% margin band**, with no extreme outliers — a sign of consistent pricing strategy.
- The Bottom 10 products range from just **$1,699 to $28,971** in profit — these are candidates for repricing, bundling, or discontinuation review.

### Store & Region Performance
- **MegaMart Miami** is the best-performing store. Average sales per store sit at **$2.86M**, and all 5 stores perform within a tight range ($2.75M–$2.92M) — no single store is significantly underperforming.
- The **North region** leads with **40.04% ($5.73M)** of total sales, while East, South, and West are roughly even at ~20% each.
- Profit margins are consistent across all cities (**26–28% range**), suggesting a uniform pricing/discount strategy across geographies.

### Customer Insights
- Out of **200 total customers**, the average order value is **$2.86K**, and **85% are repeat customers** — a strong signal of customer loyalty and retention, rather than reliance on one-time buyers.
- **Male customers** contribute slightly more to sales (**56.43%, $8.07M**) compared to female customers (43.57%).
- The **55+ age group** generates the highest sales (**$4.85M**) — a notable insight, since many retail businesses assume younger demographics drive the most revenue, yet here senior customers are the most valuable segment.
- Top loyal customer **Brittany Green** — 5 years tenure, 50 transactions, **$143K** in total sales. The top 10 loyal customers together generate **$1.09M**, a meaningful share of total business.

### Key Recommendations
1. Maintain marketing focus on Electronics and Fashion — they remain the top revenue drivers.
2. Review and reprice underperforming products (especially "How Vegetables," "National Watches") or consider bundling them.
3. Build targeted loyalty programs around the 55+ segment, since it's already the highest-value customer group.
4. Study what's driving the North region's success and look at replicating those factors in other regions.

---

## 🛠️ Tools Used

- **Power BI Desktop** — data modeling, DAX, dashboard design
- **Power Query** — data cleaning and transformation
- **DAX** — calculated columns and measures for KPIs

---

## 📁 Repository Structure

```
├── README.md
├── MegaStore_Retail_Sales.pbix
├── retail_sales_dataset.xlsx
├── Logo-image.png
└── screenshots/
    ├── Executive-Overview.png
    ├── Product-Profitability.png
    ├── Store-&-Region-Performance.png
    └── Customer-Insights.png
```


## 🚀 Getting Started

Download the **Power BI** project file and open it in **Power BI Desktop** to explore the dashboard.

📊 **[Power BI Dashboard (MegaStore_Retail_Sales.pbix)](MegaStore_Retail_Sales.pbix)**

---

## 👤 Author

**Afaq** — Data Analytics enthusiast, transitioning career focus into Excel & Power BI.
Connect on [LinkedIn](https://www.linkedin.com/in/iamafaqali)

---

## 📄 License

This project is shared for learning and portfolio purposes. Feel free to use the structure and ideas as inspiration for your own Power BI projects.
