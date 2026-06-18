# Ecommerce-Customer-Retention-PowerBI
as a practice
# E-commerce Customer Lifetime Value & Churn Dashboard

## 📊 Project Overview
This Power BI dashboard provides actionable insights into customer retention, profitability, and acquisition channels for an online retail business. It helps stakeholders identify at-risk customers and evaluate marketing campaign efficiency.

## 🛠️ Dashboard Preview
![Dashboard Executive View](https://github.com)

## 🔑 Key Metrics & Insights Developed
* **Total Revenue:** ₹24,700 generated across 6 core transactions.
* **Profit Margin:** 32.4% net efficiency achieved.
* **Active Customers:** 4 unique purchasers tracked.
* **Churn Risk:** Low (50% repeat buyer rate).

## 🧠 Advanced DAX Formulas Used
### 1. Profit Margin %
```dax
Profit Margin % = DIVIDE(SUM(Fact_Sales[Sales_Amount]) - SUM(Fact_Sales[Product_Cost]), SUM(Fact_Sales[Sales_Amount]), 0)
```

### 2. Repeat Buyers Count
```dax
Repeat Buyers = COUNTROWS(FILTER(VALUES(Fact_Sales[Customer_ID]), CALCULATE(DISTINCTCOUNT(Fact_Sales[Order_ID])) > 1))
```

## 📂 Repository Structure
* `/Data`: Contains the raw e-commerce sample datasets used.
* `/Project File`: The interactive `.pbix` file.

