images/<img width="659" height="380" alt="image" src="https://github.com/user-attachments/assets/4265279f-9208-47f6-b755-c4ddda795aa1" />


# Customer Retention and Churn Analysis Dashboard

This project analyzes customer retention and churn using the IBM Telco Customer Churn dataset. The objective is to identify the factors that contribute to customer churn and provide business recommendations to improve customer retention.


# Project Objective

The main objectives of this project were to:

- Analyze customer churn patterns.
- Identify customers most likely to churn.
- Measure customer retention performance.
- Explore the relationship between customer contracts, payment methods, internet services, and churn.
- Develop an interactive Power BI dashboard.
- Provide business recommendations based on the analysis.


# Dataset

IBM Telco Customer Churn Dataset

The dataset contains information about customer demographics, subscriptions, billing, internet services, payment methods, customer tenure, and churn status.

# Tools Used

- Microsoft Power BI
- Power Query
- DAX
- Microsoft Word
- GitHub

# Project Workflow

# Step 1 – Import Dataset

- Loaded the IBM Telco Customer Churn dataset into Power BI.

# Step 2 – Data Cleaning (Power Query)

Performed the following cleaning tasks:

- Checked data types.
- Replaced null values in the "Total Charges" column.
- Verified there were no duplicate records.
- Renamed columns where necessary.
- Applied appropriate data types.

# Step 3 – Feature Engineering

Created additional columns to support the analysis.

Examples include:

- Tenure Group
- Churn Status

These columns made the dashboard easier to understand.

# Step 4 – Created DAX Measures

Created measures for the key performance indicators (KPIs), including:

- Total Customers
- Active Customers
- Churned Customers
- Churn Rate
- Retention Rate
- Total Revenue
- Average Monthly Charges
- Average Customer Tenure


# Step 5 – Dashboard Development

Built an interactive Power BI dashboard containing:

- KPI Cards
- Customer Churn Donut Chart
- Churn by Contract Type
- Churn by Internet Service
- Churn by Payment Method
- Churn by Tenure Group

Added slicers for:

- Gender
- Contract Type
- Internet Service
- Senior Citizen
- Payment Method

# Step 6 – Dashboard Formatting

Improved the dashboard by:

- Applying a consistent color theme.
- Using rounded KPI cards.
- Adding icons to KPI cards.
- Grouping tenure into meaningful ranges.
- Formatting charts for better readability.
- Aligning visuals consistently.
- Creating a clean executive-style layout.

# Step 7 – Business Analysis

The dashboard was used to identify customer retention trends and generate actionable business insights.

# Key Findings

The analysis revealed that:

- Approximately 26.58% of customers have churned.
- Month-to-month contracts experience the highest churn.
- Fiber Optic customers are more likely to churn than DSL customers.
- Customers paying through Electronic Check have the highest churn.
- Most churn occurs during the first 12 months of service.

# Business Recommendations

Based on the findings, the following recommendations are proposed:

1. Encourage customers to move to longer-term contracts.
2. Improve the customer experience for Fiber Optic subscribers.
3. Promote automatic payment methods.
4. Improve onboarding during the first year.
5. Develop targeted retention campaigns for high-risk customers.

# Repository Structure

FUTURE_DS_02
│
├── Dashboard
│   ├── Customer_Churn_Analysis.pbix
│   └── Dashboard.png
│
├── Dataset
│   └── Telco-Customer-Churn.csv
│
├── Report
│   └── Customer_Retention_and_Churn_Analysis_Report.pdf
│
└── README.md

# Skills Demonstrated

- Data Cleaning
- Data Transformation
- DAX
- Power BI
- Data Visualization
- Dashboard Design
- Customer Retention Analysis
- Churn Analysis
- Business Intelligence
- Data Storytelling
