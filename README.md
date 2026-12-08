# Customer Shopping Behavior Analysis

An end-to-end data analytics project examining 3,900 retail customer transactions to uncover revenue drivers, customer loyalty segments, shipping preferences, discount sensitivity, and subscription conversion opportunities.

## Business Problem

Retail leadership observed shifting purchasing behavior across customer demographics, product categories, and delivery preferences. The goal of this project is to build a structured analytics pipeline—from raw data cleaning to relational querying and executive dashboarding—to answer how the business can:

Increase overall revenue and average order value (AOV).

Convert repeat shoppers into long-term subscribers.

Optimize promotional discounting and shipping incentives.

Focus marketing spend on high-performing customer segments.

## Tech Stack

Data Cleaning & Feature Engineering: Python (pandas, numpy, sqlalchemy, pymysql / mysql-connector-python)

Relational Database & Analysis: MySQL 

Business Intelligence & Visualization: Power BI (Interactive Slicers, KPI Cards, DAX)

## Workflow

### 1. Data Cleaning & Feature Engineering (Python)

Missing Value Imputation: Identified 37 missing values in review_rating and imputed them using the median rating per product category rather than a global mean/median to prevent cross-category skew.

Schema Standardization: Converted all column names to lowercase snake_case and renamed purchase_amount_(usd) to purchase_amount for clean SQL querying.

Redundancy Removal: Verified that promo_code_used was 100% identical to discount_applied across all records and dropped the duplicate column.

Feature Engineering:

age_group: Categorized customer ages into quartiles (Young Adult, Adult, Middle-aged, Senior) via pd.qcut().

purchase_frequency_days: Mapped categorical text frequencies (Weekly, Fortnightly, Monthly, Quarterly, Annually) into numeric day intervals.

### 2. SQL Business Analysis (MySQL)

Loaded the cleaned dataset into a MySQL database (customer_behavior) and answered 10 strategic business questions:

Revenue by Gender: Total revenue comparison between male and female shoppers.

High-Spending Discount Users: Customers who used a discount yet still spent above the overall average purchase amount.

Top-Rated Products: Top 5 products with the highest average review ratings.

Shipping Type Comparison: Average purchase amount across Standard vs. Express shipping.

Subscriber vs. Non-Subscriber Spend: Comparison of average spend and total revenue by subscription status.

Discount-Dependent Products: Top 5 products with the highest percentage of discounted purchases.

Customer Segmentation: Classified customers via CTE into New (1 purchase), Returning (2–10 purchases), and Loyal (>10 purchases).

Top 3 Products per Category: Ranked top-selling items within each category using ROW_NUMBER() OVER (PARTITION BY category ...).

Repeat Buyers & Subscriptions: Checked subscription adoption among repeat buyers (previous_purchases > 5).

Revenue by Age Group: Ranked age brackets by total revenue contribution.

### 3. Interactive Dashboard (Power BI)

Connected Power BI directly to MySQL to build a stakeholder-ready report featuring:

KPI Cards: Total Customers (3.9K), Average Purchase Amount ($59.76), and Average Review Rating (3.75).

Visualizations: Subscription status breakdown (Donut Chart), Revenue & Sales by Category (Clustered Column Charts), and Revenue & Sales by Age Group (Clustered Bar Charts).

Dynamic Slicers: Filter across Subscription Status, Gender, Category, and Shipping Type.
