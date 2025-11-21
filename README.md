# 📊 Task 6 – Sales Trend Analysis Using SQL

## 📌 Overview
This task analyzes monthly revenue and monthly order volume using SQL. The main goal is to understand sales trends by grouping data using SQL date and aggregation functions.

---

## 🛠 Tools Used
- MySQL / PostgreSQL / SQLite
- SQL Aggregations (SUM, COUNT)
- Date Functions (YEAR, MONTH)

---

## 📂 Dataset Description
**Table:** online_sales

| Column     | Description                     |
|------------|---------------------------------|
| order_id   | Unique ID for each order        |
| order_date | Date when order was placed      |
| product_id | ID of product purchased         |
| amount     | Revenue from the order          |

---

## 🎯 Objectives
- Calculate **monthly revenue**
- Calculate **monthly order volume**
- Extract **year** and **month**
- Identify **top 3 revenue months**
- Practice `GROUP BY`, `ORDER BY`, `SUM()`, `COUNT()`

---

## 🧠 Approach
1. Extracted the year and month from order_date  
2. Calculated monthly revenue using SUM(amount)  
3. Counted unique orders using COUNT(DISTINCT order_id)  
4. Grouped results by YEAR and MONTH  
5. Sorted the results chronologically  
6. Found top 3 months with highest revenue  

---

## 🧾 SQL QUERIES USED

### 1️⃣ Monthly Revenue and Order Volume
```sql
SELECT
    YEAR(order_date) AS year,
    MONTH(order_date) AS month,
    SUM(amount) AS monthly_revenue,
    COUNT(DISTINCT order_id) AS order_volume
FROM online_sales
GROUP BY YEAR(order_date), MONTH(order_date)
ORDER BY YEAR(order_date), MONTH(order_date);
```

### 2️⃣ Top 3 Months by Revenue
```sql
SELECT
    YEAR(order_date) AS year,
    MONTH(order_date) AS month,
    SUM(amount) AS revenue
FROM online_sales
GROUP BY YEAR(order_date), MONTH(order_date)
ORDER BY revenue DESC
LIMIT 3;
```

---

## 📈 Insights (Fill after running queries)
- Highest revenue month: ______  
- Lowest revenue month: ______  
- Most orders in month: ______  
- Trend observed: Increasing / Stable / Declining  

---

## 📁 Folder Structure
```
task6-sales-analysis/
│── task6.sql
│── README.md
│── screenshots/
      │── monthly_results.png
      │── top3_results.png
```

---

## 📝 Author
**Bishal Kumar Mishra**  
Data Analyst
