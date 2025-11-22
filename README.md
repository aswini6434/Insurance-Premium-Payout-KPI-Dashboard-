# Insurance-Premium-Payout-KPI-Dashboard- PowerBi
A complete end-to-end power BI dashboard designed to analysis the performance of insurance policies by tracking premium payable, ROI, maturity value customer segments and sales agent performance. 

📊 **Insurance Premium & Payout KPI Dashboard – Power BI Project**

📌 Project Overview

This Power BI dashboard provides a comprehensive analysis of insurance policy performance.
It helps visualize premium inflow, payout obligations, maturity values, ROI trends, and sales agent performance to support business decision-making.

🎯 Objectives

Track total premiums paid and payable

Analyze maturity value and investment performance

Evaluate year-wise ROI trends

Identify sales agent and regional performance

Understand customer segmentation by demographics

Provide management with actionable insights

🧩 Key Features
🔹 KPI Cards

Total Premium Paid

Total Premium Payable

Total Annual Premium

Total Maturity Amount

Average Annualized ROI (%)

Total Number of Policies

🔹 Premium & Payout Analysis

Premium Paid vs Premium Payable

Premium Trend Year-wise

Premium Breakdown by:

State

Gender

Occupation

Policy Type

Sales Agent

Region Manager

🔹 Maturity & ROI Insights

Maturity Amount vs Total Premium

Investment Value vs Maturity Value

ROI (%) trend across years

🔹 Sales & Agent Performance

Sales Agent contribution

Regional Manager performance

Tree Map of premium distribution

🔹 Dashboard Interactivity

Slicers for:

Policy Holder

Policy Type

Gender

State

Occupation

Sales Agent

Region Manager

Tenure Date Range

🛠️ Technical Implementation
✔️ Data Cleaning (Power Query)

Removed duplicates

Standardized date formats

Created calculated columns (Tenure, Age, ROI category)

✔️ Data Modeling

Star schema design with:

Fact Table: Insurance Policy Records

Dimension Tables: Customer, Agent, Region, Policy Type

✔️ DAX Measures Used
Total Premium Paid = SUM('Insurance'[Premium Paid])

Total Premium Payable = SUM('Insurance'[Premium Payable])

Total Annual Premium = SUM('Insurance'[Annual Premium])

Total Maturity Amount = SUM('Insurance'[Maturity Amount])

Average ROI % = AVERAGE('Insurance'[ROI %])

Total Policies = DISTINCTCOUNT('Insurance'[Policy Number])

📉 Visuals Used

Bar Chart

Column Chart

Combo Chart (Line + Bar)

Donut Chart

KPI Cards

Slicers

📎 Pages Included
🔸 Page 1 – Insurance Overview

KPI cards, premium distribution, agent comparison, customer demographics.

🔸 Page 2 – Investment value VS Maturity value 

Premium vs maturity, investment performance, ROI trends.

🔸 Page 3 - Annual Permium Vs Protection value 

annual permium vs coverage amount ROI Trends.

 🔸 Page 4 - Permium Analysis 

 Permium paid ,maturity amount,sales agent,payable amount.

 🔸 Page 5 - Sales Hierarchy performance

 Regional Manager ,Sales Manager,Sales Agent

📈 Outcome

This dashboard helps insurance companies:

Monitor revenue performance

Track profitability (ROI)

Identify policy and demographic trends

Evaluate sales team performance

Make data-driven decisions

<img width="896" height="501" alt="image" src="https://github.com/user-attachments/assets/7ee14ecc-3d54-44fb-a7bc-053f23e77b6d" />
<img width="894" height="501" alt="image" src="https://github.com/user-attachments/assets/7d08b520-6e57-4dfb-bd06-231c0c56cfd9" />
<img width="892" height="506" alt="image" src="https://github.com/user-attachments/assets/49d487c5-47b8-4136-941c-db43b0de38cf" />
<img width="894" height="503" alt="image" src="https://github.com/user-attachments/assets/a0d57f74-c436-4533-b994-65c982fba085" />

📊 Dashboard Screenshot

This visual represents the Premium & Payout KPI Dashboard built in Power BI.
It includes KPI cards, premium breakdowns, maturity analysis, premium analysis , and sales hierarchy performance using interactive slicers.


