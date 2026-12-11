# HR Analytics Dashboard | Workforce & Employee Attrition Analysis

An interactive two-page HR analytics dashboard developed using Microsoft Power BI to analyse workforce demographics, employee distribution, compensation and attrition patterns across 1,470 employee records.

## Project Overview

The objective of this project is to transform employee-level HR data into meaningful insights that can support workforce monitoring and help identify employee groups with higher attrition rates.

The dashboard consists of two pages:

### 1. Workforce Overview

Provides an overview of the organisation’s workforce, including:

* Total and active employee count
* Average employee age
* Average monthly income
* Employee distribution by department
* Employee distribution by age group
* Employee distribution by job role
* Average monthly income by department

### 2. Attrition Analysis

Examines employee departures and attrition patterns across:

* Age groups
* Job roles
* Departments
* Job satisfaction levels
* Overtime status

The report includes interactive slicers for Department, Gender and Job Role, allowing users to explore the data from different perspectives.

## Dashboard Preview

### Workforce Overview
![Workforce Overview](screenshots/workforce_overview.png)

### Attrition Analysis
![Attrition Analysis](screenshots/attrition_analysis.png)

## Tools & Technologies

* ##### Microsoft Power BI – Dashboard development and visualisation
* ##### Power Query – Data cleaning, transformation and preparation
* ##### DAX – Measures and calculated columns

## Dataset

#### IBM HR Analytics Employee Attrition & Performance

Source: Kaggle – IBM HR Analytics Employee Attrition & Performance
https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset

* Original records: 1,470 employees
* Original columns: 35
* Data type: Public synthetic HR sample dataset

The dataset is used for portfolio analysis and does not represent actual employee records from a live organisation.

## Data Preparation

Data preparation was performed using Power Query.

Key steps included:

* Examining column quality, distribution and completeness.
* Checking for errors and missing values.
* Removing three redundant columns: EmployeeCount, Over18 and StandardHours.
* Retaining EmployeeNumber as an employee identifier.
* Renaming the final query to Employees.
* Creating age-group categories for demographic analysis.

## DAX Measures

Key measures developed for the analysis include:

- Total Employees
- Active Employees
- Attrition Count
- Attrition Rate
- Average Age
- Average Monthly Income
- Average Tenure
- Overtime Rate

These measures were used to calculate workforce KPIs and analyse employee attrition patterns.


## Key Performance Indicators

| Metric | Result |
|:---|---:|
| Total Employees | 1,470 |
| Active Employees | 1,233 |
| Employees Who Left | 237 |
| Overall Attrition Rate | 16.12% |
| Average Age | 36.9 years |
| Average Monthly Income | 6,503 |

Note: The original dataset does not clearly specify the currency for MonthlyIncome. Values are presented as provided in the dataset.


## Key Business Findings

The dashboard’s attrition visuals primarily display departure counts. The following findings additionally examine proportional attrition rates to identify groups with higher relative turnover.

### 1. Departmental Attrition

* Sales has the highest attrition rate at 20.63%.
* Human Resources follows at 19.05%.
* Research & Development has the lowest rate at 13.84%.
* Research & Development records the highest number of departures (133), reflecting its larger workforce.

### 2. Age Group Attrition

* Employees under 25 have the highest attrition rate at 39.18%.
* The 25–34 age group follows at 20.22%.
* Employees aged 35–44 have the lowest rate at 10.10%.

### 3. Job Role Attrition

* Sales Representatives have the highest attrition rate at 39.76%.
* Laboratory Technicians follow at 23.94%.
* Human Resources roles have an attrition rate of 23.08%.
* Research Directors have the lowest rate at 2.50%.

### 4. Overtime and Attrition

* Employees working overtime have an attrition rate of 30.53%.
* Employees not working overtime have an attrition rate of 10.44%.

This indicates a notable association between overtime status and employee attrition.

### 5. Job Satisfaction and Attrition

* Employees reporting the lowest job satisfaction score (1) have the highest attrition rate at 22.84%.
* Employees reporting the highest satisfaction score (4) have the lowest rate at 11.33%.

## Recommendations

Based on the observed patterns, the following areas could be investigated further:

### 1. Sales Retention: 
Examine retention challenges, role expectations and working conditions in Sales, particularly among Sales Representatives.
### 2. Early-Career Support: 
Review onboarding, training, career development and employee support for younger employees.
### 3. Workload Management: 
Investigate overtime patterns and workload distribution across employee groups.
### 4. Employee Engagement: 
Explore factors associated with lower job satisfaction through employee feedback and engagement initiatives.
### 5. Department-Level Review: 
Examine the factors associated with higher attrition rates in Sales and Human Resources.

These recommendations are based on descriptive findings and should be investigated further before implementing organisational changes.

## Analytical Limitations

* #### Synthetic Dataset:
        The analysis uses a public synthetic HR dataset and does not represent real-time organisational workforce data.
* #### Correlation vs. Causation:
        Observed patterns indicate associations, not proof that any particular factor directly causes employee attrition.
* #### Sample Size:
        Attrition rates in smaller employee groups should be interpreted alongside their corresponding headcounts.
* #### Currency Information:
        The original dataset does not clearly establish the currency used for monthly income values.

## Repository Contents

* HR_Analytics_Dashboard.pbix – Power BI dashboard file
* README.md – Project documentation
* screenshots/ – Dashboard screenshots

## Author

Nasrin R H

GitHub: Nasrin-RH
