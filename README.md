🛍️ Customer-Shopping-Analysis

An end-to-end Data Analytics Project analyzing customer purchasing behavior using Python, SQL Server, and Power BI.

This project simulates a real-world business analytics workflow — from raw data preprocessing to SQL-based analysis and executive-level dashboard reporting.

🔥 Why This Project Matters

In modern retail and e-commerce businesses, data-driven decision-making directly impacts:

Revenue growth

Customer retention

Marketing ROI

Discount strategy optimization

Subscription conversion rates

This project demonstrates the ability to:

Transform raw transactional data into structured insights

Perform customer segmentation using SQL

Analyze revenue drivers and behavioral trends

Support strategic decision-making with interactive dashboards

Work across the full analytics stack (Python → SQL → BI)

It reflects the exact workflow expected from a Data Analyst in a business environment.

📌 Project Objective

To analyze 3,900 customer transactions and uncover insights related to:

Revenue distribution

Customer segmentation (New / Returning / Loyal)

Subscription behavior

Discount dependency

Product performance

Demographic contribution to revenue

📊 Dataset Overview

Total Records: 3,900

Total Columns: 18

Data Type: Retail E-commerce transactional dataset

Source: Public retail analytics practice dataset

Key Feature Categories

Customer Demographics

Age

Gender

Location

Subscription Status

Transaction Details

Item Purchased

Category

Purchase Amount

Season

Size

Color

Behavioral Metrics

Discount Applied

Previous Purchases

Frequency of Purchases

Review Rating

Shipping Type

🧹 Phase 1: Data Cleaning & Feature Engineering (Python)

Performed using Pandas.

Data Preprocessing

Data inspection using .info() and .describe()

Handled 37 missing values in Review Rating

Median imputation grouped by product category

Standardized column names (snake_case)

Feature Engineering

Created age_group using binning

Converted frequency text to numeric purchase_frequency_in_days

Removed redundant columns after consistency validation

Database Integration

Connected Python to SQL Server (MSSQL)

Loaded cleaned dataset into relational database

Prepared structured schema for SQL querying

📌 Skills Demonstrated:

Data Cleaning

Data Wrangling

Feature Engineering

ETL Workflow

Python-SQL Integration

🧠 Phase 2: Business Analysis (SQL Server)

Executed structured SQL queries to answer business-critical questions:

Revenue comparison by gender

Subscriber vs non-subscriber revenue analysis

High-spending customers using discounts

Top 5 highest-rated products

Top 3 products per category

Discount-dependent products

Customer segmentation using purchase history

Revenue by age group

Shipping type spending comparison

Subscription likelihood among repeat buyers

📌 SQL Skills Demonstrated:

GROUP BY & Aggregations

CASE Statements

Subqueries

Customer Segmentation Logic

Business KPI Calculation

Revenue Analysis

📈 Phase 3: Data Visualization (Power BI)

Developed an interactive dashboard highlighting:

Revenue trends

Customer segments

Product performance

Subscription insights

Age group revenue contribution

📌 BI Skills Demonstrated:

Data Modeling

KPI Cards

Interactive Filtering

Business Storytelling

Executive Reporting

💡 Key Business Insights

Subscribers generate higher average revenue per customer

Loyal customers contribute significantly to total revenue

Certain products rely heavily on discount-driven sales

Express shipping customers show higher average order value

Specific age groups drive the majority of revenue

🛠️ Tech Stack

Python (Pandas)

SQL Server (MSSQL)

Power BI

Git & GitHub

🔄 End-to-End Workflow

Raw Data
→ Data Cleaning (Python)
→ Load into SQL Server
→ Business Querying (SQL)
→ Dashboard Reporting (Power BI)

🎯 ATS & Resume Keywords Covered

This project includes hands-on experience with:

Data Analysis

Data Cleaning

Exploratory Data Analysis (EDA)

SQL Queries

Data Aggregation

Customer Segmentation

Revenue Analysis

Business Intelligence

Dashboard Development

KPI Reporting

ETL Process

Relational Databases

Retail Analytics

👨‍💻 Author

Chiranjib Bhattacharyya
Aspiring Data Analyst
Python | SQL Server | Power BI
