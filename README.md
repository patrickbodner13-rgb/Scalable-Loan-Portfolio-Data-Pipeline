💼 Scalable Loan Portfolio Data Pipeline

End-to-end data pipeline to analyze loan portfolio performance, assess credit risk, and generate actionable business insights using Power BI and Power Query.

💡 Business Value

This project demonstrates how financial institutions can:
Improve credit risk assessment
Identify high-value, low-risk customers
Optimize portfolio growth strategies
Support data-driven lending decisions

🛠 Tech Stack

Power BI (Dashboarding)
Power Query (ETL / Data Pipeline)
DAX (KPIs & Metrics)
CSV / Excel (Data Sources)

🎯 Objective

Design and implement a scalable data pipeline to support business decision-making by analyzing loan portfolio performance and identifying high-value, low-risk customers.
The analysis is driven by four key business dimensions:
Risk Score
Portfolio Size
Portfolio Quality
Growth

⚙️ Data Pipeline Architecture

🔹 Data Ingestion
Built a reusable Power Query function (fn_Loans) to standardize ingestion of multiple CSV files
Enabled scalable, automated batch processing from a folder-based source

🔹 Extract Layer
Consolidated multiple datasets into a unified raw data layer using a folder connector
🔹 Data Cleaning & Standardization
Removed and renamed columns
Standardized data types
Prepared data for parameter-driven calculations
Ensured consistency across all downstream processes
🔹 Transformation Layer
Created an analytics-ready dataset with derived fields for reporting and dashboarding


🧠 Analytical Framework

🔸 Risk Scoring Model

Weighted model to segment customers by risk:
Credit Score (35%)
Loan Size (25%)
Income (20%)
Interest Rate (20%)
🔸 Portfolio Quality Model

Payment Status (70%)
Days Past Due (30%)
This enables monitoring of delinquency risk and overall credit performance.

🔍 Key Insights & Business Actions

Seasonality Risk: Loan volumes declined by 60% in August
→ Adjust lending strategy during low-demand periods
Strong Repayment Rate (~80%)
→ Opportunity to safely expand lending volume
Underrepresentation of Business Loans (~22%)
→ Target SME segment with tailored loan products

📊 Dashboard (Power BI) 

Link: https://app.powerbi.com/groups/me/reports/11261581-22b6-4266-99d1-530cec901477/a35e0ada0185deaa45ec?experience=power-bi

The dashboard includes:
Key KPIs (Total Loan Amount, Avg Loan Amount, Total Customers, Avg Risk Score, Avg Income)
Customer and portfolio segmentation (growth trends, risk distribution)
Geographic and payment behavior analysis



📁 Project Structure

/data
  └── raw loan datasets
/power-query
  └── fn_Loans.m
/dashboard
  └── Loan_Portfolio.pbix
README.md


⚙️ How to Run
Load CSV files into the /data folder
Open the Power BI file (.pbix)
Refresh data to execute the pipeline
Explore the dashboard and insights
