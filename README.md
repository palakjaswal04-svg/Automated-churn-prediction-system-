# Automated Churn Prediction System

Built a system to analyze telecom customer churn using Python, SQL and Power BI.

## What this project does
This project helps telecom companies find which customers are leaving, so they can take action early. It analyzes churn patterns using Python, SQL and Power BI dashboard.

## Tools Used
- Python - Pandas, Matplotlib, Seaborn, mplcursors, PyQt5
- SQL - MySQL
- Power BI

## Steps Followed
1. Data Cleaning - Removed customerID, stripped spaces, converted TotalCharges to numeric, filled missing TotalCharges with MonthlyCharges * tenure, converted Churn and SeniorCitizen to True/False
2. Feature Engineering - Created tenure_group (0-12, 13-24, 25-48, 49-72, 72+ months) from tenure using pd.cut
3. EDA with Interactive Plots (PyQt5 + mplcursors) -
   - Churn Count
   - Monthly Charges by Churn (Boxplot)
   - Churn by Tenure Group (Stacked Bar)
   - TotalCharges vs MonthlyCharges (Scatter, Red=Churn)
   - Churn by Internet Service Type (Stacked Bar)
4. SQL Analysis -
   - Overall Churn Rate and Total Customers
   - Churn by Tenure Group
   - Churn by Contract Type
   - Churn by Internet Service
   - Revenue Loss from Churned Customers
   - High-Risk Customers (Month-to-month + Electronic check) for Retention Campaigns
5. Power BI Dashboard - Dashboard to monitor churn rate, total customers, lost revenue, churn by contract, internet service and tenure group

## Files
- churn_analysis.py - Python code for cleaning and interactive plots
- queries.sql - SQL queries for churn analysis
- churn_dashboard.pbix - Power BI dashboard file
- dashboard.png - Power BI dashboard screenshot
