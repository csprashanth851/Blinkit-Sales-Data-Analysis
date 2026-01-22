📊 Blinkit Marketing & Customer Feedback Analysis

Power BI Dynamic Dashboard Project

📌 Project Overview

This project presents an end-to-end data analytics solution for analyzing Blinkit’s marketing performance and customer behavior using Power BI.
The dashboard integrates marketing campaign data, customer transactions, product details, and customer feedback to deliver actionable business insights through interactive visualizations.

The solution is designed to help stakeholders:

Evaluate marketing campaign effectiveness

Understand customer engagement and satisfaction

Identify regional and category-level performance trends

Support data-driven decision-making

🧩 Datasets Used

The analysis is built using multiple structured datasets:

blinkit_orders.csv – Order-level transaction data

blinkit_order_items.csv – Item-wise order details

blinkit_customers.csv – Customer demographic information

blinkit_products.csv – Product and category data

blinkit_marketing_performance.csv – Campaign spend, impressions, clicks, and revenue

blinkit_customer_feedback.csv – Customer ratings and feedback

All datasets are cleaned, modeled, and related within Power BI.

🛠 Tools & Technologies

Power BI Desktop

DAX (Data Analysis Expressions)

Power Query (ETL)

CSV Data Sources

Data Modeling (Star Schema concepts)

📈 Dashboard Features
🔹 Marketing Performance Analysis

Campaign-wise Spend vs Revenue

Return on Ad Spend (ROAS)

Channel-level spend distribution (App, Email, SMS, Social Media)

KPIs: Impressions, Clicks, Conversions, Number of Campaigns

Interactive slicers for:

Campaign Name

Campaign Channel

Date Range

Spend Range

🔹 Customer & Sales Analysis

Total number of orders

Payment mode analysis (Card, Cash, UPI, Wallet)

City-wise order distribution using map visualization

Category-level sales insights

Customer engagement by rating (1–5)

🔹 Customer Feedback Insights

Rating distribution

Engagement percentage by rating level

Identification of high and low satisfaction segments

🧠 Key Insights Derived

Certain campaigns deliver high ROAS with optimized spend

App-based campaigns outperform traditional channels

Metro and Tier-2 cities contribute significantly to order volume

Majority of customers provide ratings of 3–5, indicating moderate to high satisfaction

Grocery & daily essentials categories dominate order volume

🔄 Data Modeling

Proper relationships established between:

Orders ↔ Customers

Orders ↔ Order Items

Products ↔ Categories

Marketing Campaigns ↔ Revenue

Calculated measures created using DAX for KPIs and ratios

📂 Repository Structure
📁 Blinkit-Marketing-Customer-Analysis
│── 📄 README.md
│── 📊 blinkit.pbix
│── 📄 blinkit.pdf
│── 📁 datasets
│   ├── blinkit_orders.csv
│   ├── blinkit_order_items.csv
│   ├── blinkit_customers.csv
│   ├── blinkit_products.csv
│   ├── blinkit_marketing_performance.csv
│   └── blinkit_customer_feedback.csv

🚀 How to Use

Download or clone the repository

Open blinkit.pbix using Power BI Desktop

Refresh data if required

Use slicers and filters to explore insights interactively

🎯 Use Case

This project is suitable for:

Data Analyst / Business Analyst portfolios

Interview demonstrations

Marketing analytics case studies

Power BI hands-on practice

📌 Future Enhancements

Add customer lifetime value (CLV) analysis

Predictive analytics for campaign performance

Real-time dashboard using streaming datasets

Integration with SQL or cloud data sources

👤 Author

Prashanth C.S
Aspiring Data Analyst | Power BI | SQL | Business Intelligence# Blinkit-Sales-Data-Analysis
