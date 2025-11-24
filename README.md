
📊 **Insurance Premium & Payout KPI Dashboard – Power BI Project**

This project presents a complete Insurance Premium & Payout KPI Dashboard built using Power BI, designed to help insurance organizations analyze their premium trends, payouts, agent performance, and risk insights.
It provides a comprehensive view of the insurance business by combining multiple KPIs, demographic breakdowns, and year-wise financial patterns.

🚀 Project Overview

The dashboard enables users to explore insurance performance through:

- Policy-level premium distribution

- Total Premium Paid vs Total Premium Payable

- Policy Type & Policy Name analysis

- Sales Agent contribution analytics

- Regional Manager & Zonal Manager performance

- State-wise premium contribution

- Occupation-wise customer premium trends

- Year-wise premium, coverage amount & ROI patterns

- Maturity amount calculations

- Interactive slicers for multi-level filtering

This dashboard supports data-driven decision-making by providing a complete 360° view of insurance premium flows.

📈 Key Features

✔ KPI Summary Cards

- Total Premium Amount

- Total Annual Premium

- Total Premium Paid

- Total Premium Payable

- No. of Policies

- Underwriting Expenses

- % Premium Payable

✔ Visual Insights

- Pie charts for Policy Type & Policy Name

- Tree Map of Sales Agent performance

- Bar charts for Occupation & State-wise premium

- Line & Combo charts for Year-wise:

- Total Premium

- Maturity Amount

- Sum Assured / Coverage Amount

- Annualized ROI (%)

✔ Filters & Parameters

- Policy Type

- Policy Name

- Sales Agent

- Regional Manager

- Zonal Manager

- Occupation

- State

- Tenure Date

- Visual Parameter Selection (dynamic measure switching)

🛠 Tools & Technologies

Tool	                              Purpose
Power BI	                 Dashboard design, data modelling, DAX
DAX                      	KPI calculations, ROI logic, dynamic measures
Power Query              	Data cleaning & transformation
Excel	                    Data source
Power BI                  Slicers	Interactive filtering

✔️ DAX Measures Used

Total Premium Paid = SUM('Insurance'[Premium Paid])

Total Premium Payable = SUM('Insurance'[Premium Payable])

Total Annual Premium = SUM('Insurance'[Annual Premium])

Total Maturity Amount = SUM('Insurance'[Maturity Amount])

Average ROI % = AVERAGE('Insurance'[ROI %])

Total Policies = DISTINCTCOUNT('Insurance'[Policy Number])

🧮 Core DAX Measures Used

- Total Premium Paid

- Total Premium Payable

- Average Annualized ROI (%)

- Maturity Amount

- % Premium Payable

- Dynamic KPI switching using SELECTEDVALUE()

🖼 Dashboard Preview:

<img width="896" height="501" alt="image" src="https://github.com/user-attachments/assets/7ee14ecc-3d54-44fb-a7bc-053f23e77b6d" />
<img width="894" height="501" alt="image" src="https://github.com/user-attachments/assets/7d08b520-6e57-4dfb-bd06-231c0c56cfd9" />
<img width="892" height="506" alt="image" src="https://github.com/user-attachments/assets/49d487c5-47b8-4136-941c-db43b0de38cf" />
<img width="894" height="503" alt="image" src="https://github.com/user-attachments/assets/a0d57f74-c436-4533-b994-65c982fba085" />

📊 Dashboard Screenshot

This visual represents the Premium & Payout KPI Dashboard built in Power BI.
It includes KPI cards, premium breakdowns, maturity analysis, premium analysis , and sales hierarchy performance using interactive slicers.

🎯 Goal of the Dashboard

To support insurance analysts and decision-makers with:

- Premium growth tracking

- Agent performance optimization

- Product-wise revenue analysis

- Year-wise financial projections

- Customer demographic understanding

- ROI & maturity forecasting

  This project helped me explore premium trends, policy behavior, and ROI patterns using Power BI.  

  📬 Feedback & Suggestions
If you have any feedback or suggestions, feel free to reach out. Thanks for viewing this project! 

  


