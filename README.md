# Churn_Data_analysis-_Dashboard
Developing an end-to-end Customer Churn Analysis project to identify customer retention patterns and understand the key factors responsible for customer churn.
# Customer Churn Analysis | Python, MySQL & Power BI

## Project Overview

Customer Churn Analysis is an end-to-end data analytics project designed to analyze customer behavior, identify churn patterns, and understand the factors associated with customer retention and churn.

The project uses Python for data cleaning and exploration, MySQL for data storage and SQL-based analysis, and Power BI for interactive dashboard development.

The main objective is to convert raw customer data into meaningful business insights that can help understand customer churn and identify customer segments that may need attention.

> **Note:** This project uses a synthetic dataset of 500 customer records for learning and portfolio demonstration. It does not represent actual company or customer data.

## Project Objectives

- Analyze total customers and customer churn.
- Calculate overall customer churn rate.
- Compare churn rates across contract types.
- Analyze city-wise customer churn.
- Understand churn patterns across different age groups.
- Examine the relationship between monthly charges and churn.
- Identify potential high-risk customer segments using rule-based criteria.
- Build an interactive Power BI dashboard.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning and exploration |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Jupyter Notebook | Python analysis |
| MySQL | Data storage and SQL queries |
| SQL | Data analysis and business queries |
| Power BI | Interactive dashboard and visualization |
| DAX | Calculated columns and measures |
| GitHub | Project documentation and portfolio |

## Dataset Description

The dataset contains 500 synthetic customer records.

### Dataset Columns

| Column | Description |
|---|---|
| Customer_ID | Unique customer identifier |
| Age | Customer age |
| Gender | Customer gender |
| City | Customer city |
| Tenure_Months | Customer relationship duration |
| Contract_Type | Monthly, Quarterly or Annual |
| Internet_Type | Customer internet service type |
| Monthly_Charges | Monthly customer charges |
| Support_Tickets | Number of support tickets |
| Late_Payments_6M | Late payments in the last six months |
| Payment_Method | Customer payment method |
| Auto_Pay | Whether automatic payment is enabled |
| Churn | Customer churn status (Yes/No) |

## Project Workflow

### 1. Data Loading and Exploration – Python

- Imported the CSV dataset using Pandas.
- Checked dataset shape and column names.
- Reviewed data types and basic statistics.
- Checked missing values.
- Checked duplicate records.
- Explored customer churn distribution.

### 2. Data Cleaning – Python

- Checked for missing values.
- Checked duplicate customer records.
- Reviewed column data types.
- Checked text values for extra spaces and inconsistent formatting.
- Prepared the dataset for further analysis.

### 3. Database Creation – MySQL

Created a database named `churn_analysis` and stored the customer dataset in a table named `customer_churn`.

Used Python and SQLAlchemy to connect Python with MySQL and transfer the dataset.

### 4. SQL Analysis – MySQL

Performed SQL-based analysis using:

- SELECT and WHERE
- GROUP BY and ORDER BY
- Aggregate functions
- CASE WHEN
- Subqueries
- Common Table Expressions (CTEs)
- Window functions
- RANK() and ROW_NUMBER()

### 5. Power BI Dashboard

Developed an interactive dashboard to present customer churn insights.

**Key dashboard analysis:**

- Total Customers
- Churned Customers
- Retained Customers
- Overall Churn Rate
- Contract-wise Churn Rate
- City-wise Churn Rate
- Age Group vs Churn
- High Monthly Charges Customers
- Potential High-Risk Customer Segments

## Key Business Questions

1. How many customers are present in the dataset?
2. What percentage of customers have churned?
3. Which contract type has the highest churn rate?
4. Which cities have higher customer churn rates?
5. How does customer age relate to churn?
6. Are customers with higher monthly charges more likely to churn?
7. Do customers with shorter tenure show different churn patterns?
8. Is there an association between support tickets and customer churn?
9. How do late payments relate to customer churn?
10. Which customer segments may need additional retention attention?

## High-Risk Customer Segmentation

Created a rule-based customer segmentation approach using selected customer attributes:

- Customer tenure
- Number of support tickets
- Late payment history

Customers meeting the selected criteria are categorized into potential risk segments.

**Important:** This is a rule-based analytical classification, not a machine learning prediction model. It is intended to support exploratory analysis and does not guarantee that a customer will churn.

## DAX Measures

Some of the important Power BI measures used in this project:

**Total Customers**
```dax
Total Customers =
COUNTROWS(customer_churn)
```

**Churned Customers**
```dax
Churned Customers =
CALCULATE(
    COUNTROWS(customer_churn),
    customer_churn[Churn] = "Yes"
)
```

**Churn Rate**
```dax
Churn Rate =
DIVIDE(
    [Churned Customers],
    [Total Customers],
    0
)
```

Format the Churn Rate measure as Percentage in Power BI.

## Project Insights

The project is designed to investigate:

- Customer churn distribution.
- Differences in churn rates across contract types.
- City-wise customer retention patterns.
- Customer tenure and support-related patterns.
- Monthly charges and payment behavior.
- Potential customer segments requiring retention attention.

Actual findings should be added here after validating the SQL query results and Power BI dashboard.

## Project Status

**Currently In Progress**

The Python data exploration, MySQL database setup, SQL analysis, and Power BI dashboard development are part of this project workflow.

Further improvements and dashboard refinements are ongoing.

## Future Improvements

- Add more customer records and additional business attributes.
- Improve data validation and cleaning.
- Add more advanced SQL analysis.
- Improve dashboard interactivity.
- Explore statistical analysis of churn-related factors.
- Develop and evaluate a machine learning churn prediction model as a separate future phase.

## Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Python Programming
- Pandas and NumPy
- SQL Query Writing
- MySQL Database Management
- Data Visualization
- Power BI Dashboard Development
- DAX Measures
- Business Analysis

## Author

**Shivam Tomar**

Aspiring Data Analyst

Skills: Python | SQL | Excel | Power BI | Pandas | NumPy

---

**Thank you for visiting this project!**
