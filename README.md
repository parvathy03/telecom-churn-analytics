# Telecom Customer Churn Analytics

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-C90019?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge)
![Data Analytics](https://img.shields.io/badge/Data%20Analytics-0078D4?style=for-the-badge)

## Project Overview

An interactive Power BI dashboard designed to analyse telecom customer churn, identify high-risk customer segments, understand retention challenges and evaluate revenue exposure.

The project analyses 7,043 customer records to uncover customer behaviour patterns and deliver meaningful business insights that support data-driven decision-making.

## Dashboard Preview

![Telecom Customer Churn Analytics Dashboard](Dashboard.png)

## Business Objectives

- Identify key factors associated with customer churn.
- Analyse customer retention across contracts, tenure and service categories.
- Identify high-risk customer segments for retention prioritisation.
- Evaluate the financial exposure associated with customer churn.
- Explore potential revenue retention through what-if scenario analysis.

## Dataset

The project uses the IBM Telco Customer Churn sample dataset, containing 7,043 customer records.

The dataset includes:

- Customer demographics
- Contract and tenure information
- Internet and additional service subscriptions
- Payment methods
- Monthly and total charges
- Customer churn status

## Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Overall Churn Rate | 26.54% |
| Churned Monthly Charges | 139.13K |
| Revenue Exposure | 30.5% |

## Analytical Methodology

### Data Cleaning & Transformation

- Data preparation using Power Query.
- Data type standardisation.
- Customer segmentation using tenure groups and monthly charge ranges.
- Unpivoting service adoption and customer profile attributes.

### Data Modelling & DAX

- Establishing relationships between analytical tables.
- Creating calculated columns and DAX measures.
- Developing churn and revenue-related KPIs.
- Implementing rule-based customer risk classification.
- Creating a dynamic what-if parameter.

### Data Visualisation

- Interactive KPI cards and slicers.
- Comparative bar and column charts.
- Conditional formatting and analytical matrices.
- Customer retention priority table.
- Interactive scenario analysis.

## Dashboard Features

| Analysis | Business Purpose |
|---|---|
| Contract Analysis | Identify high-churn contract categories |
| Tenure Analysis | Understand customer lifecycle patterns |
| Internet Service Analysis | Compare churn across service types |
| Service Adoption Analysis | Explore churn patterns associated with additional services |
| Monthly Charge Analysis | Evaluate churn across pricing segments |
| Contract and Tenure Matrix | Identify high-risk customer segments |
| Payment Method Analysis | Understand payment-related churn patterns |
| Customer Profile Analysis | Explore demographic churn patterns |
| Retention Priority List | Prioritise high-risk customers |
| What-If Analysis | Estimate potential monthly charges retained |

## Key Business Insights

- **Early-stage retention:** Month-to-month customers within their first 12 months exhibit a churn rate of 51.35%, highlighting early-stage retention challenges.

- **Payment behaviour:** Electronic check users record the highest payment-method churn rate of 45.29%.

- **Internet service:** Fiber optic customers experience more than twice the churn rate of DSL customers (41.9% vs 19.0%).

- **Service adoption:** Customers without online security exhibit considerably higher churn than those with the service (41.8% vs 14.6%).

- **Financial impact:** Churned customers account for 30.5% of total monthly charges, highlighting substantial revenue exposure.

## What-If Scenario Analysis

The dashboard incorporates a dynamic churn reduction parameter to evaluate the potential financial impact of improved customer retention.

| Scenario | Result |
|---|---:|
| Churn Reduction | 10% |
| Potential Monthly Charges Retained | 13.91K |

This scenario assumes proportional retention of churned monthly charges and represents a hypothetical estimate rather than a predictive forecast.

## Customer Retention Prioritisation

A rule-based risk classification approach identifies high-risk customers and prioritises the top five customers based on monthly charges.

This feature supports targeted retention analysis and is not a machine learning prediction model.

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Data Modelling
- Exploratory Data Analysis
- Business Intelligence
- Data Visualisation

## Repository Contents

| File | Description |
|---|---|
| [Telco_Customer_Churn_Analysis.pbix](Telco_Customer_Churn_Analysis.pbix) | Interactive Power BI report |
| [Dashboard.png](Dashboard.png) | Dashboard preview |
| [WA_Fn-UseC_-Telco-Customer-Churn.csv](WA_Fn-UseC_-Telco-Customer-Churn.csv) | Source dataset |
| README.md | Project documentation |


## Acknowledgement

Developed as part of my Data Analytics internship .
