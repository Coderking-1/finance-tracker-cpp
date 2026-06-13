# finance-tracker-cpp
C++ Personal Finance Tracker with budgeting and graphs
# Personal Finance Tracker and Spending Analysis

## Project Overview

Managing personal finances effectively is essential for achieving financial stability and long-term financial goals. This project was developed to analyze personal income, expenses, savings patterns, and spending behavior using data analytics techniques.

The Personal Finance Tracker enables users to record daily financial transactions, categorize expenditures, monitor monthly budgets, and identify opportunities to improve financial management. Through data analysis and visualization, the project transforms raw transaction data into meaningful insights that support better financial decision-making.

This project demonstrates practical applications of data analytics in personal finance and showcases skills in data collection, cleaning, analysis, reporting, and visualization.

---

## Business Problem

Many individuals struggle to understand where their money goes each month. Without proper tracking and analysis, it becomes difficult to identify unnecessary expenses, plan budgets, or increase savings.

This project addresses the following challenges:

- Lack of visibility into spending habits
- Difficulty identifying major expense categories
- Limited understanding of monthly cash flow
- Inability to monitor savings performance
- Poor budgeting and financial planning

The goal is to provide actionable insights that help users make informed financial decisions.

---

## Project Objectives

The primary objectives of this project include:

1. Track income and expenses over time.
2. Categorize spending activities.
3. Monitor monthly and annual budgets.
4. Analyze spending patterns.
5. Measure savings performance.
6. Identify opportunities for cost reduction.
7. Create dashboards and reports for financial monitoring.
8. Support evidence-based financial planning.

---

## Dataset Description

The dataset contains financial transaction records collected over a specified period.

### Variables Included

| Variable | Description |
|-----------|-------------|
| Transaction_ID | Unique transaction identifier |
| Date | Date of transaction |
| Category | Expense or income category |
| Description | Transaction details |
| Amount | Transaction value |
| Transaction_Type | Income or Expense |
| Payment_Method | Cash, Mobile Money, Bank, Card |
| Balance | Remaining account balance |

---

## Sample Dataset

| Date | Category | Description | Amount |
|--------|------------|-------------|---------|
| 2025-01-05 | Salary | Monthly Salary | 45000 |
| 2025-01-08 | Transport | Bus Fare | 200 |
| 2025-01-10 | Food | Groceries | 2500 |
| 2025-01-15 | Utilities | Electricity Bill | 1800 |
| 2025-01-20 | Entertainment | Movie Ticket | 1000 |

---

## Methodology

### 1. Data Collection

Financial transaction data was collected and organized into structured tables for analysis.

Sources included:

- Salary records
- Mobile money transactions
- Bank transactions
- Cash expenditures
- Utility payments

---

### 2. Data Cleaning

Data cleaning involved:

- Removing duplicate transactions
- Correcting date formats
- Handling missing values
- Standardizing category names
- Validating transaction amounts
- Identifying inconsistencies

The cleaned dataset improved the accuracy and reliability of subsequent analyses.

---

### 3. Exploratory Data Analysis (EDA)

The following analyses were performed:

#### Income Analysis

- Monthly income trends
- Income source comparison
- Revenue consistency assessment

#### Expense Analysis

- Monthly spending trends
- Category-wise expenditure
- High-cost activity identification

#### Savings Analysis

- Savings rate calculation
- Monthly savings growth
- Budget performance assessment

#### Cash Flow Analysis

- Net income determination
- Cash inflow and outflow comparison
- Financial stability assessment

---

## Key Performance Indicators (KPIs)

The following KPIs were developed:

### Financial KPIs

- Total Income
- Total Expenses
- Net Savings
- Savings Rate
- Average Monthly Spending
- Budget Utilization Rate
- Expense-to-Income Ratio

### Spending KPIs

- Food Spending Percentage
- Transport Spending Percentage
- Utility Spending Percentage
- Entertainment Spending Percentage
- Emergency Spending Percentage

---

## Data Visualization

Several visualizations were developed to communicate findings effectively:

### Charts Created

- Monthly Income Trend
- Monthly Expense Trend
- Spending by Category
- Budget vs Actual Spending
- Savings Growth Analysis
- Cash Flow Trend
- Expense Distribution Pie Chart

These visualizations help users understand their financial behavior at a glance.

---

## SQL Analysis

Example SQL queries used in the project include:

### Total Monthly Spending

```sql
SELECT
MONTH(Date) AS Month,
SUM(Amount) AS Total_Expenses
FROM transactions
WHERE Transaction_Type = 'Expense'
GROUP BY MONTH(Date);
```

### Top Expense Categories

```sql
SELECT
Category,
SUM(Amount) AS Total_Spent
FROM transactions
WHERE Transaction_Type = 'Expense'
GROUP BY Category
ORDER BY Total_Spent DESC;
```

### Monthly Savings

```sql
SELECT
MONTH(Date) AS Month,
SUM(CASE WHEN Transaction_Type='Income' THEN Amount ELSE 0 END) -
SUM(CASE WHEN Transaction_Type='Expense' THEN Amount ELSE 0 END) AS Savings
FROM transactions
GROUP BY MONTH(Date);
```

---

## Key Findings

The analysis revealed several important insights:

### Spending Patterns

- Food expenses accounted for the largest share of monthly spending.
- Transport costs remained relatively stable throughout the year.
- Entertainment spending increased during holiday periods.

### Savings Behavior

- Savings rates improved during months with lower discretionary spending.
- Budget adherence positively influenced savings growth.

### Cash Flow Performance

- Income remained consistent throughout the analysis period.
- Expense spikes were associated with major purchases and utility bills.

---

## Recommendations

Based on the analysis, the following recommendations were made:

### Short-Term Recommendations

- Reduce non-essential spending.
- Establish monthly spending limits.
- Monitor discretionary expenses closely.

### Long-Term Recommendations

- Increase emergency savings.
- Automate monthly savings contributions.
- Develop a comprehensive annual budget.
- Track financial performance using dashboards.

---

## Tools and Technologies

### Data Analysis

- Microsoft Excel
- SQL
- Python
- Pandas

### Visualization

- Power BI
- Excel Charts
- Matplotlib

### Version Control

- Git
- GitHub

---

## Skills Demonstrated

This project demonstrates proficiency in:

- Data Cleaning
- Data Validation
- SQL Querying
- Data Visualization
- Financial Analysis
- Dashboard Development
- Business Intelligence
- Statistical Analysis
- Problem Solving
- Technical Documentation

---

## Future Improvements

Future versions of the project may include:

- Automated expense categorization
- Interactive dashboards
- Mobile application integration
- Predictive spending models
- Budget forecasting using machine learning
- Financial goal tracking

---

## Author

Malack Bogonko

Bachelor of Science in Information Technology
Pwani University (Expected Graduation: November 2027)

ALX Africa Data Analytics Bootcamp Graduate

GitHub: https://github.com/Coderking-1
