# 🛒 Retail Sales Analysis & Customer Revenue Segmentation (2009–2011)

## 📌 Project Overview
This project analyzes historical transactional data from an online retail company to uncover **sales trends**, **customer value distribution**, and **product pricing behavior**.  
The objective is to transform raw Excel-based sales data into **structured, queryable insights** that support business decision-making.

The project follows an **end-to-end analytics workflow**:
- Raw data ingestion  
- Data cleaning & transformation  
- Relational database storage  
- SQL-driven analysis  
- Business-focused insights & visualizations  

---

## 🎯 Business Problem
Despite having rich transactional data, the business lacked visibility into:
- Revenue consistency over time  
- High-value vs low-value customers  
- Revenue concentration across customer segments  
- Product price sensitivity  
- Country-level and weekday-level performance  

This project addresses these gaps using data-driven analysis.

---

## 🗂️ Dataset Description
- **Source**: Online Retail Transaction Data  
- **Format**: Excel (multiple sheets: 2009–2010, 2010–2011)  
- **Granularity**: Invoice-level & line-item-level transactions  
- **Key Columns**:
  - InvoiceNo  
  - StockCode  
  - Description  
  - Quantity  
  - InvoiceDate  
  - UnitPrice  
  - CustomerID  
  - Country  

---

## ⚙️ Tech Stack
- **Programming Language**: Python  
- **Libraries**:
  - pandas  
  - numpy  
  - matplotlib / seaborn  
  - sqlite3  
- **Database**: SQLite (Relational Database)  
- **File Format**: Excel → DataFrame → SQLite  

---

## 🧹 Data Processing & Cleaning
The following steps were performed to ensure data quality:
- Converted Excel sheets into pandas DataFrames  
- Removed duplicate invoices  
- Handled missing Customer IDs  
- Filtered invalid quantities and prices  
- Corrected data types (dates, numeric fields)  
- Created derived features:
  - InvoiceYear  
  - InvoiceMonth  
  - InvoiceWeekday  
  - TotalAmount (`Quantity × UnitPrice`)  

Cleaned data was stored in a **SQLite relational database** for structured querying.

---

## 🗄️ Database Design
Data was stored in SQLite using a relational structure to support analytical queries.

- **Fact Table**:
  - Sales (invoice line-item level)
- **Dimension-like Attributes**:
  - Customers  
  - Products  
  - Time (derived from InvoiceDate)  

This design enables scalable analysis and future BI integration.

---

## 📊 Key Analyses & Insights

### 1️⃣ Overall Sales Trend (Year / Month Wise)
![Overall Sales Trend](images/monthly-revenue-trend.png)

- Analyzed revenue trends over time  
- Identified seasonal patterns and peak months  

📈 *Insight*: Revenue shows noticeable seasonality with strong year-end performance.

---

### 2️⃣ Top 10 Products by Revenue
- Ranked products based on total revenue contribution  

📈 *Insight*: A small subset of products contributes a disproportionately high share of total revenue.

---

### 3️⃣ Country-Wise Revenue Analysis
- Compared international sales performance  

🌍 *Insight*: Revenue is heavily concentrated in a few countries, highlighting key core markets.

---

### 4️⃣ Customer RFM Analysis (Recency, Frequency, Monetary)
![RFM Analysis](images/rfm-table.png)


**RFM Metrics Calculated**:
- Recency: Days since last purchase  
- Frequency: Number of invoices  
- Monetary: Total revenue per customer  

Customers were segmented into:
- **High Value Customers**
- **Other Customers**

📈 *Insight*:  
- ~20% of customers are classified as High Value  
- These customers show higher engagement and spending consistency

---

### 5️⃣ Revenue Concentration (Pareto 80/20 Validation)
![Revenue Concentration](images/pareto-rule.png)

- Customers ranked by revenue contribution  
- Top 25% vs Bottom 75% revenue comparison  

📊 *Result*:
- Top 25% customers contribute ~82% of total revenue  
- Bottom 75% contribute only ~18%  

➡️ Confirms strong **Pareto (80/20) behavior**, emphasizing the importance of retention strategies.

---

### 6️⃣ Weekday vs Weekend Performance
- Analyzed revenue distribution across weekdays  

📅 *Insight*: Certain weekdays consistently outperform others, enabling targeted promotions and staffing optimization.

---

### 7️⃣ Product Price Sensitivity / Bucket Analysis
Products were grouped into price buckets:
- ≤ 2  
- 2–5  
- 5–10  
- 10–20  
- 20–50  
- 50+  

For each bucket:
- Number of products  
- Quantity sold  
- Revenue contribution  

📈 *Insight*: Mid-priced products generate the highest overall revenue, indicating optimal pricing zones.

---

## 🏆 Business Outcomes
This project enables the business to:
- Identify high-value customers for focused retention  
- Understand revenue seasonality and demand patterns  
- Optimize product pricing strategies  
- Focus marketing efforts on high-ROI customer segments  
- Validate revenue concentration risks  
- Build a scalable analytics foundation  

---

## 🚀 Future Enhancements
- Cohort analysis for customer retention tracking  
- Churn risk identification using RFM metrics  
- Interactive BI dashboards (Power BI / Tableau)  
- Migration to cloud data warehouse  

---

## 📌 Conclusion
This project demonstrates an **industry-aligned data analytics workflow**, combining data engineering fundamentals with business-focused analysis.  
It transforms raw transactional data into **actionable insights** that directly support strategic decision-making.

---

## 👤 Author
**Abhiram Choudhary**  
Aspiring Data Analyst | SQL | Python | Business Analytics
