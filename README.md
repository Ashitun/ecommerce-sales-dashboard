# 📊 E-Commerce Sales & Customer Insights Dashboard

## 📌 Project Overview

This project focuses on analyzing e-commerce transaction data to uncover sales trends and customer purchasing behavior.
The analysis was performed using Python (Pandas, NumPy) and visualized using Power BI to support data-driven business decisions.

---

## 🎯 Objectives

* Analyze sales performance and revenue trends
* Identify top-performing products and countries
* Understand customer purchasing patterns
* Build an interactive dashboard for business insights

---

## 🛠️ Tools & Technologies

* Python (Pandas, NumPy, Matplotlib)
* SQL (conceptual queries)
* Power BI
* Excel / CSV

---

## 🧹 Data Cleaning & Preparation

* Removed missing values using `dropna()`
* Converted `InvoiceDate` to datetime format
* Created a new column:
  **Revenue = Quantity × UnitPrice**
* Removed unnecessary/duplicate columns

---

## 📊 Key Analysis Performed

### 1. Revenue Analysis

* Calculated total revenue: **~8.3M**
* Identified revenue distribution across countries

### 2. Top Products

* Found top 10 products based on revenue
* Example: *REGENCY CAKESTAND 3 TIER*

### 3. Monthly Trend Analysis

* Analyzed revenue trends over time
* Identified peak sales month: **March 2011**

### 4. Country-wise Sales

* Identified highest revenue from:

  * United Kingdom

---

## 📈 Dashboard Features (Power BI)

* KPI Card: Total Revenue
* Bar Chart: Sales by Country
* Line Chart: Monthly Revenue Trend
* Bar Chart: Top 10 Products
* Slicer: Filter by Country

---

## 📁 Project Structure

```
Ecommerce-Sales-Dashboard/
│
├── analysis.py
├── cleaned_data.csv
├── dashboard.pbix
└── README.md
```

---

## 🚀 Key Insights

* Majority of revenue comes from the United Kingdom
* A small number of products contribute significantly to total sales
* Sales peak observed in March 2011
* Customer purchasing patterns vary across regions

---

## 🧠 What I Learned

* Data cleaning and preprocessing techniques
* Real-world data analysis using Pandas
* Building interactive dashboards in Power BI
* Translating data into business insights

---

## 🗣️ How to Explain This Project (Interview)

“I worked on an end-to-end e-commerce sales analysis project.
I cleaned and analyzed transaction data using Python, created revenue metrics, and built a Power BI dashboard to visualize trends, top products, and country-wise performance.”

---

## 📌 Future Improvements

* Add RFM customer segmentation
* Integrate real-time data
* Build predictive models

---

## 📬 Contact

Feel free to connect for feedback or collaboration!
