# E-Commerce Churn Prediction & Revenue Analysis

## 📌 Project Overview
This project provides a deep-dive analytical framework to understand customer behavior and revenue health for a large-scale e-commerce platform. With a total revenue of **$19.77M** but a low **repeat purchase rate of 3%**, the primary goal of this repository is to identify the drivers of customer churn and provide data-driven strategies for retention.

---

## 📂 Repository Structure
* **`e_commerce_churn_prediction.ipynb`**: The primary Python notebook containing data cleaning, RFM modeling, and Holt-Winters forecasting.
* **`queries.sql`**: The Data Definition Language (DDL) scripts for building the relational database schema.
* **`query2.sql`**: Advanced analytical SQL queries used to extract KPIs, revenue trends, and customer segments.

---

## 📖 Detailed Heading Analysis

### 1. Executive Summary
The high-level "Pulse" of the business. This section summarizes the core financial wins ($19.7M revenue) against the core retention failures (97% churn). It serves as a quick-read for stakeholders to understand the "Leaky Bucket" problem.

### 2. Technical Data Infrastructure
Explains the underlying architecture. It details how **SQL relational tables** (Customers, Orders, Items, Payments) are linked. A key technical highlight here is the distinction between `customer_id` and `customer_unique_id`, which is the foundation for tracking repeat users.

### 3. Key Performance Indicator (KPI) Analysis
A breakdown of the "Big Numbers."
* **AOV (Average Order Value):** $171.91.
* **Pareto Distribution:** The discovery that the top 20% of users drive ~62% of revenue.
* **Retention Rate:** The baseline 3% metric that this project seeks to improve.

### 4. Customer Segmentation (RFM Modeling)
The behavioral science portion of the report. We group customers into scores from 1-5 based on:
* **Recency:** Time since last purchase.
* **Frequency:** Number of total purchases.
* **Monetary:** Total dollars spent.
* **Usage:** This allows for targeted marketing (e.g., "Champions" vs. "At-Risk" segments).

### 5. Logistics and Fulfillment Diagnostics
An analysis of the "Post-Purchase Experience." This heading examines the **Delivery Delta**—the gap between promised and actual delivery dates. It identifies late deliveries as a primary statistical driver for negative reviews and churn.

### 6. Predictive Sales Forecasting
Future-proofing the business. Using the **Holt-Winters Exponential Smoothing** model, this section forecasts revenue for the next 3 months by analyzing levels, trends, and 12-month seasonality patterns.

### 7. Strategic Recommendations
The "So What?" of the data. This provides a four-step action plan:
1. Automated re-engagement for one-time buyers.
2. VIP programs for the top 20% (Pareto segment).
3. Logistics optimization to reduce the delivery delta.
4. Inventory scaling based on the Holt-Winters forecast.

### 8. Customer Sentiment and Review Correlation
Deep-links qualitative feedback (1-5 star reviews) with quantitative metrics. It explains how customer satisfaction directly influences the lifetime value of a user.

### 9. Product Performance and Revenue Contribution
Analyzes the "What." It identifies top-performing categories like `health_beauty` and `watches_gifts`, helping the business understand which products are "Hero Products" and which are underperforming.

### 10. Payment Behavior and Financial Risk
An analysis of "How" people pay. It explores the relationship between credit card installments and purchase frequency, providing insights into the financial flexibility of the customer base.

### 11. Geographic Market Distribution
A spatial analysis of the business. It maps out where the most valuable customers live and where logistics costs (freight) are eating into the profit margins.

---

## 🛠️ Technologies Used
* **SQL:** Data extraction, joining, and aggregation.
* **Python (Pandas/NumPy):** Data manipulation and cleaning.
* **Statsmodels:** Time-series forecasting (Holt-Winters).
* **Matplotlib/Seaborn:** Data visualization.

## 🚀 How to Use
1.  **Database Setup:** Run `queries.sql` to create the environment.
2.  **Analysis:** Execute `query2.sql` to generate the raw KPI tables.
3.  **Modeling:** Open the `.ipynb` file in Jupyter or Google Colab to run the predictive models and RFM scoring.

---
**Prepared by:** [Twarit Nigam]
**Status:** Completed - Ready for Strategic Implementation
