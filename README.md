# FinSight-Financial-Performance-Analysis
An interactive financial performance analysis project using Power BI to evaluate revenue, profitability, operating expenses and business performance.
FinSight Financial Performance Analysis | Power BI

## Project Overview

FinSight Financial Performance Analysis is a business intelligence project developed using Microsoft Power BI to evaluate the financial performance of FinSight Distribution & Consumer Products Ltd., a Nigerian FMCG distribution company.

The project analyses financial records for 2024 and 2025 to investigate why significant revenue growth did not translate into improved profitability.

The objective was to transform financial transaction data into interactive dashboards that provide management with insights into revenue performance, operating expenses, profitability, branch performance and departmental expenditure.

## Business Problem

Despite experiencing significant revenue growth between 2024 and 2025, FinSight recorded declining profit margins and continued losses.

The company needed better visibility into its financial performance to identify major expense drivers, monitor profitability and support informed business decisions.

This project addresses the central business question:

Why hasn't profit increased at the same rate as revenue?

## Project Objectives

- Analyse monthly revenue, cost of sales, gross profit and operating expenses.
- Evaluate operating profit and profit before tax.
- Compare financial performance between 2024 and 2025.
- Identify the major contributors to operating expenses.
- Evaluate financial performance across branches and regions.
- Analyse departmental and cost centre expenditure.
- Provide data-driven recommendations for improving profitability and cost management.

## Tools and Technologies

- Microsoft Power BI – Dashboard development and data visualization.
- Power Query – Data cleaning and preparation.
- DAX (Data Analysis Expressions) – Financial calculations, KPIs and time intelligence.
- Microsoft Excel – Source data and financial records.

## Data Preparation and Modelling

The financial dataset contained approximately 4,500 transaction records.

The preparation process involved:

- Identifying missing values and incomplete classifications.
- Retaining transaction records with missing department and cost centre allocations, classifying them as Unknown.
- Removing unnecessary duplication between account tables by selecting DimAccount.
- Creating a star schema data model.
- Developing a separate date table in Power BI using DAX.
- Establishing one-to-many relationships between the fact and dimension tables.

The data model consisted of:

- FactFinancialTransactions
- DimAccount
- DimDepartment
- DimBranch
- DimCostCentre
- DimDate (created in Power BI)

## Dashboard Development

Six interactive dashboards were developed:

1. Executive Financial Overview

Provides an overall summary of financial performance, including revenue, cost of sales, expenses, gross profit and profit before tax.

2. Monthly Profit and Loss Analysis

Examines monthly revenue, cost of sales, profitability and financial margin trends.

3. Year-over-Year Financial Performance

Compares financial performance between 2024 and 2025, highlighting revenue growth, expense changes and profitability.

4. Expense Drivers Analysis

Identifies the major expense categories and individual accounts contributing to operating costs.

5. Branch Performance Analysis

Evaluates revenue, operating expenses and profitability across branches and regions.

6. Department and Cost Centre Analysis

Examines departmental expenditure and identifies cost centres contributing significantly to operating expenses.

## Key Findings

The analysis revealed the following:

- Total revenue amounted to approximately ₦3.56 billion.
- Total expenses reached approximately ₦2.57 billion.
- Gross profit was approximately ₦490 million.
- Profit before tax recorded a loss of approximately ₦2.07 billion.
- Revenue increased by 152.63% between 2024 and 2025.
- Total expenses increased by 175.89%, growing faster than revenue.
- Wholesale Product Sales contributed the largest share of revenue at 63.03%.
- Occupancy Costs and Personnel Costs were among the largest operating expense groups.
- Operating profit was negative across the displayed regions.

## Business Recommendations

Based on the findings, the following recommendations were proposed:

1. Strengthen Operating Expense Management: Review major expense categories, particularly occupancy, personnel, selling and distribution costs.

2. Improve Branch-Level Profitability: Investigate branches recording negative operating profit and develop branch-specific improvement plans.

3. Diversify Revenue Sources: Strengthen institutional, corporate, retail and e-commerce sales to reduce dependence on wholesale revenue.

## Project Deliverables

- Interactive Power BI financial performance dashboards.
- Financial data model using a star schema.
- DAX financial measures and calculations.
- Monthly Profit and Loss analysis.
- Year-over-Year financial performance analysis.
- Management report containing findings and strategic recommendations.

## Repository Contents

- "FinSight_Financial_Performance_Dashboards.pbix" – Power BI project file.
- "images/" – Dashboard screenshots and data model visualization.
- "FinSight_Project_Report.pdf" – Detailed project documentation.
- "README.md" – Project overview and documentation.

## Conclusion

This project demonstrates how Power BI can transform financial transaction data into meaningful business insights. The analysis highlights that revenue growth alone does not guarantee profitability, particularly when expenses increase at a faster rate.

The dashboards provide management with improved visibility into financial performance and support data-driven decisions relating to cost control, operational efficiency and profitability.


Durojaiye Tosin Eniola

Data Analyst | Power BI | SQL | Excel | Python

GitHub: https://github.com/edurojaiye-source
