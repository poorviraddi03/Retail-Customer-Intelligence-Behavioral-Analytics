# 🛍️ Retail Customer Intelligence & Behavioral Analytics

An end-to-end data analytics and business intelligence project focused
on transforming raw retail transaction data into actionable strategic
insights.

This project simulates a real-world analytics workflow combining data
engineering, SQL analytics, customer segmentation, and interactive BI
reporting.

------------------------------------------------------------------------

## 📌 Business Objective

Retail businesses generate massive transactional data, but raw data
alone does not drive growth.

This project answers:

How can transactional shopping data be transformed into actionable
insights that improve customer retention, marketing efficiency, and
revenue optimization?

### Key Goals

-   Identify high-value and repeat customers\
-   Understand discount-driven purchase behavior\
-   Evaluate subscription impact on revenue\
-   Analyze demographic spending trends\
-   Optimize product and marketing strategy

------------------------------------------------------------------------

## 🗂 Dataset Overview

The dataset contains 3,900 retail transactions including:

-   Customer demographics (age, gender, location, subscription status)
-   Purchase details (category, season, item, amount, color, size)
-   Behavioral indicators (discount usage, shipping type, review
    ratings)
-   Historical purchase frequency

------------------------------------------------------------------------

## 🏗 Project Architecture

Raw CSV Data\
→ Python Data Cleaning & Feature Engineering\
→ Relational Database (PostgreSQL)\
→ Advanced SQL Analytics Layer\
→ Power BI Interactive Dashboard\
→ Business Insights & Strategic Recommendations

------------------------------------------------------------------------

## 🧹 Data Preparation (Python)

Performed using Pandas and SQLAlchemy.

### Key Steps

-   Missing value treatment (category-wise median imputation for review
    ratings)
-   Column standardization (snake_case formatting)
-   Feature engineering:
    -   Age group segmentation
    -   Purchase frequency transformation
    -   Customer classification (New / Returning / Loyal)
-   Data validation and consistency checks
-   Loading structured data into PostgreSQL

------------------------------------------------------------------------

## 🧠 SQL Analytics Layer

The structured database enables deeper behavioral insights using:

-   Aggregations and revenue analysis
-   Customer segmentation logic
-   Window functions (ranking, percentiles, purchase trends)
-   Shipping and discount impact comparison
-   Subscription vs non-subscription revenue modeling
-   Category-level and product-level performance analysis

------------------------------------------------------------------------

## 📊 Interactive Dashboard (Power BI)

The dashboard provides:

-   Revenue trend visualization
-   Customer segment distribution
-   Product performance breakdown
-   Discount impact analysis
-   Demographic spending insights
-   Subscription behavior comparison

------------------------------------------------------------------------

## 🔍 Strategic Recommendations

-   Prioritize loyalty incentives for repeat buyers
-   Optimize discount allocation to protect margins
-   Target high-revenue age segments with personalized campaigns
-   Promote subscription benefits to increase recurring revenue
-   Feature top-rated products in promotional channels

------------------------------------------------------------------------

## 🛠 Tech Stack

-   Python (Pandas, NumPy, SQLAlchemy)
-   PostgreSQL
-   SQL (CTEs, window functions, aggregations)
-   Power BI
-   Git & GitHub
