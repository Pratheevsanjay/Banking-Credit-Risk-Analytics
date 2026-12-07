# Banking Credit Risk, Repayment Behaviour & Portfolio Analytics

## Project Overview

This project focuses on analysing credit card customer data to understand repayment behaviour, evaluate portfolio performance and identify patterns associated with credit default.

The project uses the UCI Default of Credit Card Clients dataset, containing 30,000 customer records.

Python, SQL, Microsoft Excel and Power BI are used to perform data cleaning, exploratory data analysis, database querying, statistical analysis and interactive dashboard development.

The primary objective is to identify customer segments with higher default rates, understand repayment patterns and generate meaningful business insights to support credit risk monitoring.

## Project Objectives

1. Understand the credit card customer dataset and its structure.
2. Clean and prepare the dataset for analysis.
3. Perform exploratory data analysis (EDA).
4. Analyse customer repayment behaviour and credit default patterns.
5. Identify customer segments with higher default rates.
6. Examine the relationship between credit utilization and default.
7. Use SQL to perform customer-level and portfolio-level analysis.
8. Create Excel PivotTables, PivotCharts and an interactive dashboard.
9. Develop an interactive Power BI dashboard.
10. Generate business insights and data-driven recommendations.

## Dataset Description

**Dataset Name:** Default of Credit Card Clients

**Source:** UCI Machine Learning Repository

**Dataset Link:** https://archive.ics.uci.edu/dataset/350/default

### Dataset Details

- Total Records: 30,000
- Original Columns: 25
- Cleaned Dataset Columns: 29
- Data Type: Structured tabular data
- Data Domain: Banking and Credit Risk
- Target Variable: `default payment next month`

### Target Variable

- 0 – No Default
- 1 – Default

### Main Data Categories

1. Customer Information – Age, Gender, Education and Marriage.
2. Credit Information – Credit Limit.
3. Repayment Status – Monthly repayment status.
4. Bill Amounts – Monthly bill amounts.
5. Payment Amounts – Monthly payment amounts.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning, EDA and analysis |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| MySQL | Database management and SQL analysis |
| Microsoft Excel | PivotTables, PivotCharts and dashboard |
| Power BI | Interactive dashboard development |
| DAX | Measures and calculated columns |
| Power Query | Data transformation |
| Visual Studio Code | Python development and Jupyter Notebook |
| GitHub | Project documentation and version control |

## Project Workflow

### 1. Data Cleaning and Preparation – Python

- Loaded and explored the original dataset.
- Checked missing values and duplicate records.
- Examined data types and column structures.
- Performed data cleaning and preprocessing.
- Created additional analytical features.
- Exported the cleaned dataset for further analysis.

### 2. Exploratory Data Analysis – Python

- Analysed customer demographics.
- Examined credit limit distributions.
- Studied monthly repayment patterns.
- Analysed bill amounts and payment amounts.
- Investigated relationships between customer attributes and default behaviour.
- Identified patterns associated with higher default rates.

### 3. SQL Analysis – MySQL

- Created the `banking_credit_risk` database.
- Imported 30,000 cleaned customer records.
- Performed customer-level and portfolio-level analysis.
- Analysed default rates across different customer segments.
- Used aggregations, filtering, grouping and SQL functions to extract insights.

### 4. Excel Analysis

- Imported the cleaned dataset into Microsoft Excel.
- Created PivotTables for customer segmentation.
- Developed PivotCharts to analyse repayment and default patterns.
- Used Excel-based analysis to summarise portfolio performance.
- Developed an analytical dashboard.

### 5. Power BI Dashboard

Developed an interactive Power BI dashboard to analyse credit card customer default behaviour and portfolio risk.

**Dashboard Highlights:**

- Total Customers
- Default Customers
- Non-Default Customers
- Default Rate
- Customer Default Distribution
- Default Rate by Age Group
- Default Rate by Credit Limit Group
- Default Rate by Gender
- Default Rate by Utilization Group
- Default Rate by Payment Status

**Interactive Slicers:**

- Age Group
- Gender
- Credit Limit Group

**Dashboard File:** `powerBI/powerBI/Banking-Credit-Risk-Analytics.pbix`

**Dashboard Documentation:** `powerBI/README.md`

## Key Business Findings

The analysis of 30,000 customer records identified the following patterns:

| Metric | Result |
|---|---:|
| Total Customers | 30,000 |
| Default Customers | 6,636 |
| Non-Default Customers | 23,364 |
| Overall Default Rate | 22.12% |

### 1. Payment History Analysis

Customers with delayed repayment patterns showed higher default rates.

- PAY_0 = 0: 12.81%
- PAY_0 = 1: 33.95%
- PAY_0 = 2: 69.14%

### 2. Credit Limit Analysis

Customers in lower credit limit groups showed higher default rates.

- 0–50K: 31.79%
- 50K–100K: 25.80%
- 100K–200K: 19.48%
- 200K–500K: 14.80%
- 500K+: 11.17%

### 3. Credit Utilization Analysis

Higher credit utilization was associated with higher default rates.

- 0–25% utilization: 16.81%
- Above 100% utilization: 30.07%

### 4. Age Group Analysis

Default rates varied across different age groups.

- 31–40 years: 20.43%
- 41–50 years: 23.30%
- 51–60 years: 25.24%

### 5. Gender Analysis

- Male customers: Approximately 24.2%
- Female customers: Approximately 20.8%

These findings represent descriptive patterns in the dataset and do not establish causal relationships.

## Business Recommendations

Based on the analysis:

1. Monitor customers with repeated delayed repayment patterns.
2. Pay closer attention to customers with high credit utilization.
3. Monitor higher-risk credit limit segments.
4. Use repayment behaviour and portfolio trends to support credit risk monitoring.
5. Regularly track default rates across customer segments.

## Project Structure

The repository is organised into separate folders for datasets, documentation, Python notebooks, SQL scripts, Excel analysis, Power BI reports and analytical outputs.

- `dataset/` – Cleaned datasets.
- `documentation/` – Project documentation.
- `notebooks/` – Python analysis notebooks.
- `reports/` – Analytical reports and outputs.
- `sql/` – SQL queries and analysis scripts.
- `excel/` – Excel analysis and dashboard.
- `powerBI/` – Power BI dashboard and documentation.

## Limitations and Future Enhancements

### Limitations

- The analysis is based on historical credit card customer data.
- The findings describe statistical relationships and do not establish causation.
- Smaller customer segments may have less stable default rates.
- Credit utilization values require careful interpretation, particularly for zero and negative bill balances.

### Future Enhancements

- Develop a credit default prediction model using Machine Learning.
- Experiment with Logistic Regression and Gradient Boosting.
- Build customer risk segmentation models.
- Develop an interactive credit risk monitoring solution.
- Explore additional customer and repayment behaviour data.

## Conclusion

This project demonstrates the application of data analytics techniques to banking credit risk and portfolio analysis.

By combining Python, SQL, Excel and Power BI, the project explores customer repayment behaviour, identifies patterns associated with credit default and presents findings through analytical reports and interactive dashboards.

The insights provide a foundation for understanding credit portfolio performance and supporting data-driven credit risk monitoring.

## Author

**Pratheevsanjay**

- LinkedIn: https://linkedin.com/in/pratheevsanjay-s/
- GitHub: https://github.com/Pratheevsanjay
