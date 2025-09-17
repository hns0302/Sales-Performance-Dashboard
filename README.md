
# Sales Performance Dashboard — Case Study

**Author:** Sunil Kumar HN  
**Role:** Data Science Consultant (Internship project)  
**Tools:** SQL, Power BI, Python (for preprocessing), Pandas

---

## 1. Project Overview
This project simulates a real-world **business intelligence (BI) consulting case**.  
Goal: design an **interactive sales performance dashboard** for a retail dataset, combining SQL data processing with **Power BI visualization**.  
The dashboard provides insights into revenue trends, top products, customer segmentation, and regional performance.

---

## 2. Business Problem
Retail management needed to answer:  
- How are sales trending month by month?  
- Which product categories and items contribute most to revenue?  
- Which regions/customers are most profitable?  
- What are repeat vs. new customer patterns?  

---

## 3. Dataset
- Synthetic retail dataset (~5,000 rows).  
- Columns: `OrderID`, `CustomerID`, `OrderDate`, `Region`, `ProductCategory`, `Quantity`, `UnitPrice`, `Sales`  
- A sample CSV is included in `data/raw/sales_sample.csv`.  

---

## 4. Repo Structure
```
sales-performance-dashboard/
├─ data/
│  ├─ raw/
│  │  └─ sales_sample.csv
│  └─ processed/
│     └─ sales_clean.csv
├─ notebooks/
│  ├─ 01_sql_queries.ipynb
│  ├─ 02_preprocessing.ipynb
│  └─ 03_dashboard_design.ipynb
├─ src/
│  ├─ sql_queries.sql
│  ├─ preprocess.py
│  └─ utils.py
├─ images/
│  └─ dashboard_overview.png
├─ dashboard/
│  └─ sales_dashboard.pbix
├─ requirements.txt
├─ README.md
└─ LICENSE
```

---

## 5. Workflow

### A. Data Preparation (SQL + Python)
- Wrote SQL queries to:  
  - Aggregate sales by region, product category, and month  
  - Identify repeat vs. new customers  
- Python (Pandas) used for preprocessing and export to CSV.

### B. Power BI Dashboard
- KPIs: Total Sales, Average Order Value, Repeat Customer %  
- Visuals:  
  - Line chart: monthly sales trends  
  - Bar chart: Top 10 products by sales  
  - Map: regional performance  
  - Pie chart: customer segmentation  

### C. Insights
- **Q4 seasonal spike** identified with ~40% higher revenue.  
- **Top 20% products** contributed ~65% of revenue (Pareto).  
- **North region** had highest sales and repeat customers.  

---

## 6. Example SQL Queries

```sql
SELECT strftime('%Y-%m', OrderDate) AS Month,
       SUM(Sales) AS TotalSales
FROM sales
GROUP BY Month
ORDER BY Month;
```

---

## 7. Example Python Preprocessing

```python
import pandas as pd
df = pd.read_csv("data/raw/sales_sample.csv")
df['OrderDate'] = pd.to_datetime(df['OrderDate'])
df['Month'] = df['OrderDate'].dt.to_period('M')
df.to_csv("data/processed/sales_clean.csv", index=False)
```

---

## 8. Business Recommendations
1. Allocate marketing budget to top-performing categories.  
2. Stock inventory ahead of Q4 demand surge.  
3. Expand loyalty programs in underperforming regions.  

---

## 9. Files & Notebooks
- `notebooks/01_sql_queries.ipynb` → example SQL scripts  
- `notebooks/02_preprocessing.ipynb` → Python preprocessing  
- `notebooks/03_dashboard_design.ipynb` → notes on Power BI visuals  
- `dashboard/sales_dashboard.pbix` → Power BI dashboard file  

---

## 10. Contact
Sunil Kumar HN — hnsunil03@gmail.com — [LinkedIn](https://www.linkedin.com/in/sunilkumarhn03/)
