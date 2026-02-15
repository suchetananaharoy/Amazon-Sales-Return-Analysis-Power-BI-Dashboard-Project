# 📊 Amazon Sales & Return Analysis Dashboard (Power BI)

## 📌 Project Overview

This project is an end-to-end Business Intelligence solution developed using **Power BI** on the Amazon Sales (Superstore-style) dataset.

The dashboard provides deep insights into:

- 📈 Sales Performance  
- 💰 Profitability Analysis  
- 🔁 Return Impact Analysis  
- 🌍 Regional & Category Trends  

The objective of this project is to demonstrate strong **data modeling, DAX calculations, KPI development, and business storytelling skills** for Data Analyst / Power BI Developer roles.

---

## 📂 Dataset Information

**Dataset:** Amazon Sales Data (CSV)

### Tables Used:

### 1️⃣ Orders (Fact Table)
Contains:
- order_id
- order_date
- ship_date
- ship_mode
- customer_name
- segment
- country
- city
- state
- region
- product_name
- category
- sub_category
- sales
- quantity
- discount
- profit

### 2️⃣ Returns
- order_id
- returned (Yes/No)

### 3️⃣ People
- region
- regional_manager

---

## 🏗 Data Modeling

A **Star Schema** data model was implemented for optimized performance.

### Relationships:

- Orders[order_id] → Returns[order_id]
- Orders[region] → People[region]

### Model Structure:

People (Dimension)
        |
        |
Orders (Fact Table) —— Returns (Return Dimension)

This modeling approach improves performance and ensures clean analytical reporting.

---

## 📊 Dashboard Structure

The dashboard contains 3 major analytical pages:

---

# 1️⃣ Executive Overview

### KPI Cards:
- Total Sales
- Total Profit
- Profit Margin %
- Total Orders
- Return Rate %

### Visuals:
- Sales by Category
- Sales by Segment
- Monthly Sales Trend
- Top 10 Products by Sales

---

# 2️⃣ Sales & Profit Analysis

### Visuals:

- Sales vs Profit by Category (Clustered Column Chart)
- Monthly Sales & Profit Trend (Line Chart)
- Top 10 Sub-Categories by Profit (Bar Chart)
- Discount vs Profit Analysis (Scatter Plot)
- Sales & Profit by State (Map Visual)

### Business Insights:
- High sales do not always indicate high profitability.
- Heavy discounts negatively impact profit margins.
- Certain sub-categories generate consistent losses.

---

# 3️⃣ Return Analysis

### KPI Section:
- Returned Orders
- Return Rate %
- Returned Sales
- Profit Loss due to Returns

### Visuals:
- Return Rate by Category
- Returned Sales by Sub-Category
- Returns by State (Map)
- Monthly Return Trend
- Return Rate by Customer Segment

### Insights:
- Certain categories have significantly higher return rates.
- Consumer segment shows higher return behavior.
- Returns directly reduce overall profit margin.

---

## 📐 Key DAX Measures

### 🔹 Total Sales
```DAX
Total Sales = SUM(Orders[sales])
