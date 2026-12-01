#Banking Credit Risk & Portfolio Analytics

An interactive Power BI dashboard analysing default behaviour across 30,000 credit card customers to identify customer segments with higher credit risk.

## Business Question

Which customers are more likely to default on their next credit card payment, and which factors, such as credit limit, age, credit utilization and payment history, are associated with higher default rates?

## Key Findings

| Finding | Result |
|---|---|
| Overall default rate | **22.12%** (6,636 out of 30,000 customers) |
| Payment history is a strong risk indicator | Default rate: 12.81% for PAY_0 = 0, 33.95% for PAY_0 = 1 and 69.14% for PAY_0 = 2 |
| Lower credit limits carry higher default rates | 0–50K limit: **31.79%** vs. 500K+ limit: **11.17%** |
| Higher credit utilization is associated with higher risk | 0–25% utilization: **16.81%** vs. above 100% utilization: **30.07%** |
| Default rates vary across age groups | 31–40: **20.43%**; 51–60: **25.24%** |
| Gender differences are relatively small | Male: **24.2%** vs. Female: **20.8%** (descriptive comparison only) |

> Note: Smaller customer segments, including the 61–79 age group and 500K+ credit limit group, should be interpreted cautiously because their default rates may be less stable.

## Dashboard Contents

The Power BI dashboard includes:

- **KPI Cards:** Total Customers, Default Customers, Non-Default Customers and Default Rate.
- **Customer Default Distribution:** Donut chart showing the distribution of default and non-default customers.
- **Default Rate Analysis:** Default rates by age group, credit limit group, gender, utilization group and payment status (PAY_0).
- **Interactive Slicers:** Age Group, Gender and Credit Limit Group.
- **Dashboard Design:** Dark-themed layout with highlighted risk segments and a reference line indicating the overall default rate.

## Dataset

- **Total Records:** 30,000 customers.
- **Total Columns:** 29.
- **Dataset Includes:** Credit limits, demographic information, six months of payment status, bill amounts, payment amounts and the target variable `default payment next month`.
- **Cleaned Dataset:** `dataset/cleaned_credit_risk_data.csv`
- **Source:** UCI Machine Learning Repository – Default of Credit Card Clients dataset.

### Data Preparation and Validation

- Verified 30,000 unique customer IDs.
- Checked for missing values and duplicate records.
- Created `CREDIT_UTILIZATION` using `BILL_AMT1 / LIMIT_BAL × 100`.
- Engineered additional columns:
  - `AGE_GROUP`
  - `CREDIT_LIMIT_GROUP`
  - `CREDIT_UTILIZATION`
  - `UTILIZATION_GROUP`
- Identified undocumented codes in `EDUCATION` (0, 5 and 6) and `MARRIAGE` (0). These fields are not used in the dashboard.

## Data Model

The Power BI report uses a single table named `Credit_Risk_Data`.

### Calculated Columns

- `Gender Label`: Maps SEX values 1 and 2 to Male and Female.
- `Default Status`: Categorises customers as Default or Non-Default.
- `Utilization Sort Order`: Supports the correct ordering of utilization groups.

### DAX Measures

```DAX
Total Customers =
COUNT(Credit_Risk_Data[ID])

Default Customers =
CALCULATE(
    COUNT(Credit_Risk_Data[ID]),
    Credit_Risk_Data[default payment next month] = 1
)

Default Rate =
DIVIDE(
    [Default Customers],
    [Total Customers],
    0
)
```

## How to Open the Dashboard

1. Open `Banking_Credit_Risk_Analytics_Dark.pbix` using Power BI Desktop.
2. If the data refresh fails, select **Transform Data → Source**.
3. Update the CSV file path to your local `cleaned_credit_risk_data.csv` location.
4. Select **Refresh** to load the updated data.

## Limitations and Future Enhancements

- The payment status chart uses the original `PAY_0` codes, ranging from -2 to 8. These could be grouped into meaningful categories for easier interpretation.
- The non-positive utilization category includes customers with zero bill balances as well as customers with negative balances. These groups should be interpreted separately where possible.
- Default rates are descriptive statistics and do not establish causation.
- Future enhancement: Develop a predictive credit risk model using Logistic Regression or Gradient Boosting.
- Future enhancement: Build a customer risk-segment scorecard to support portfolio monitoring.

## Tools and Technologies

- Power BI Desktop
- DAX
- Power Query

## Author

**Pratheevsanjay**

- LinkedIn: https://linkedin.com/in/pratheevsanjay-s/
- GitHub: https://github.com/Pratheevsanjay
