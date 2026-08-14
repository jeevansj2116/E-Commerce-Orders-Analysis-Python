# 🛒 E-Commerce Orders Analysis | Python

## 📌 Project Overview

An end-to-end e-commerce data analysis project using Python to analyze **sales performance, product revenue, customer behavior, order status, payment methods, coupon usage, and referral sources**.

The project starts with a raw dataset of **1,200 orders and 14 columns**, followed by data cleaning, feature engineering, exploratory data analysis, and business-focused visualizations.

## 🛠️ Tech Stack

**Python | Pandas | NumPy | Matplotlib | Seaborn | Jupyter Notebook**

## 🔍 Analysis Performed

- Monthly revenue trend analysis
- Product-wise revenue comparison
- Customer purchasing analysis
- Order status distribution
- Referral source performance
- Payment method analysis
- Coupon vs. non-coupon orders
- Order value segmentation
- Product × payment method analysis
- Day-wise order trends
- Correlation analysis

## 🧹 Data Preparation

The raw dataset was cleaned and transformed using Pandas.

Key steps include:

- Handling missing values
- Creating Year, Month, Month Name, Weekday and Quarter
- Calculating Average Item Price
- Creating Coupon Usage indicators
- Creating Successful Order indicators
- Handling extreme Unit Price values

The cleaned dataset contains **23 analytical columns** after feature engineering.

## 📊 Key Results

| Metric | Result |
|---|---:|
| Total Revenue | £1,264,761.96 |
| Total Orders | 1,200 |
| Average Order Value | £1,053.97 |
| Top Product | Chair |
| Top Referral Source | Instagram |
| Coupon Usage Rate | 74.2% |

The analysis also identified revenue trends over time, product-level performance, order-status patterns, and differences in average order value across payment methods.

## 📈 Visualizations

The project includes:

- Monthly Revenue Trend
- Revenue by Product
- Order Status Distribution
- Mean Order Value by Product & Payment Method
- Order Value Tier Distribution

## 📁 Project Structure

```text
E-Commerce-Orders-Analysis/
│
├── data/
│   ├── ecommerce_orders_raw.csv
│   └── ecommerce_orders_cleaned.csv
│
├── notebook/
│   └── E-Commerce Analysis.ipynb

💡 Business Value
This project demonstrates how raw e-commerce transaction data can be transformed into actionable business insights using Python-based data cleaning, feature engineering, exploratory analysis, and visualization.

👤 Author
Jeevan S J
Data Analyst | Data Science |Python | SQL | Power BI | Excel | Tableau | Machine Learning | AI-ML | Business Intelligence

│
└── README.md
