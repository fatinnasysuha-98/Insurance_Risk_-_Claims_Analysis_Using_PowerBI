# 📊 Insurance Risk & Claims Analysis Dashboard

## 📌 Overview

This project focuses on analyzing insurance policy and claims data using **Power BI** to help stakeholders understand customer demographics, claim behavior, and risk patterns.

The goal was to transform raw insurance data into an interactive dashboard that provides actionable insights into policy performance, claim trends, and customer segmentation. Through data modeling, DAX calculations, and visualization design, the dashboard enables data-driven decision-making for insurance risk assessment and business strategy.

---

## 🎯 Business Problem

Insurance companies often manage large volumes of policyholder and claims data across multiple sources, making it difficult to monitor performance and identify trends efficiently.

This project addresses that challenge by developing a centralized Power BI dashboard that allows stakeholders to:

* Monitor insurance KPIs
* Analyze claim patterns
* Identify high-risk customer segments
* Understand policyholder demographics
* Support risk management and business decisions

---

## 📂 Dataset

The dataset contains insurance policyholder information, vehicle details, and claims history.

---

## 🛠 Tools & Technologies

### Data Visualization

* Power BI Desktop

### Data Preparation

* Power Query

### Data Modeling

* Star Schema Modeling
* Data Relationships

### DAX Measures

* Total Policies
* Total Claim Amount
* Average Claim Amount
* Claim Frequency
* Gender-Based Policy Analysis

---

## 🔄 Data Preparation Process

### Data Loading

* Imported insurance dataset into Power BI.
* Reviewed column names and data types.
* Validated dataset structure and data quality.

### Data Cleaning

* Checked for missing values.
* Verified data consistency.
* Corrected data types.
* Removed unnecessary fields where required.

### Data Modeling

* Created relationships between tables.
* Structured data for efficient reporting and analysis.

---

## 📐 DAX Measures Created

### Total Policies

```DAX
Total Policies = COUNT(insurance_data_car[ID])
```

### Total Claim Amount

```DAX
Total Claim Amount = SUM(insurance_data_car[Claim Amount])
```

### Average Claim Amount

```DAX
Avg Claim Amount = AVERAGE(insurance_data_car[Claim Amount])
```

### Dynamic Measure Selection

Implemented a slicer-driven measure selection allowing users to switch between:

* Total Policies
* Total Claim Amount

for all dashboard visuals.

---

## 📊 Dashboard Features

### KPI Cards

* Total Policies
* Total Claim Amount
* Average Claim Frequency
* Average Claim Amount

### Customer Segmentation

* Gender-wise Policy Distribution
* Age Group Analysis
* Education Analysis
* Education vs Marital Status Matrix

### Vehicle Risk Analysis

* Claims by Car Make
* Claims by Car Use
* Claims by Car Year

### Geographic Analysis

* Claims by Coverage Zone

### Household Risk Analysis

* Claims by Kids Driving

---

## 📊 Dashboard Preview

<img width="5150" height="3117" alt="Insurance Risk   Claims Analysis Dashboard_page-0001" src="https://github.com/user-attachments/assets/66795151-a0c1-4f8c-9f48-636d683d6f7e" />

The dashboard provides interactive filtering and drill-down capabilities, enabling users to analyze claims and policy data from multiple perspectives.

### Portfolio Overview

* Total Policies: **37,542**
* Total Claim Amount: **$187.8M**
* Average Claim Frequency: **0.5**
* Average Claim Amount: **$5.0K**

### Customer Insights

* Policy distribution is balanced between male and female customers.
* Customers with Bachelor's degrees contribute the highest claim amount.
* Single customers generate higher overall claim amounts compared to other marital groups.

### Vehicle Insights

* Private-use vehicles account for the majority of claim amounts.
* Ford and Chevrolet show the highest total claim values among vehicle brands.
* Newer vehicle models generally contribute to higher claim values.

### Risk Insights

* Households with no young drivers represent the largest share of total claims.
* Claim activity is distributed relatively evenly across coverage zones.
* Middle-aged policyholders contribute the highest claim amounts.

---

## 🚀 Business Impact

This dashboard helps stakeholders:

* Monitor insurance portfolio performance
* Identify high-risk customer segments
* Understand claim trends and severity
* Improve underwriting decisions
* Support pricing and risk management strategies
* Enhance customer segmentation efforts
