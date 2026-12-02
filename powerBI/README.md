# Banking Credit Risk & Portfolio Analytics

## 1. Project Overview

This project focuses on analysing credit card customer behaviour, repayment patterns and portfolio risk using the UCI Default of Credit Card Clients dataset.

The analysis covers 30,000 customer records to identify patterns associated with payment defaults. An interactive Power BI dashboard was developed to present key performance indicators, customer segments and default rate trends.

The project demonstrates how data analytics can support credit risk monitoring and portfolio analysis in the banking and financial services sector.

## 2. Business Objective

The primary objective is to analyse customer repayment behaviour and identify customer segments associated with higher credit default rates.

The analysis focuses on the following business questions:

- What percentage of customers default on their credit card payments?
- How does payment history influence default rates?
- Which credit limit groups have higher default rates?
- How does credit utilization relate to payment defaults?
- Are there differences in default rates across age groups and gender?
- Which customer segments require closer credit risk monitoring?

## 3. Dataset Information

| Attribute | Description |
|---|---|
| Dataset Name | Default of Credit Card Clients |
| Data Source | UCI Machine Learning Repository |
| Total Records | 30,000 |
| Total Columns | 29 |
| Target Variable | `default payment next month` |
| File Format | CSV |

### Dataset Features

The dataset contains:

- Customer identification details
- Credit limits
- Demographic information
- Six months of repayment status
- Six months of bill amounts
- Six months of payment amounts
- Credit default indicator

### Data Preparation

The dataset was cleaned and prepared before loading it into Power BI.

The following steps were performed:

- Checked missing values and duplicate records.
- Verified unique customer IDs.
- Created age groups.
- Created credit limit groups.
- Calculated credit utilization.
- Categorised customers based on utilization.
- Prepared the dataset for dashboard development.

### Engineered Columns

- `AGE_GROUP`
- `CREDIT_LIMIT_GROUP`
- `CREDIT_UTILIZATION`
- `UTILIZATION_GROUP`

## 4. Key Performance Indicators (KPIs)

The dashboard includes four major KPI cards.

| KPI | Value |
|---|---:|
| Total Customers | 30,000 |
| Default Customers | 6,636 |
| Non-Default Customers | 23,364 |
| Default Rate | 22.12% |

These KPIs provide an overview of the credit portfolio and its default distribution.

## 5. Key Findings

### Overall Default Behaviour

- 6,636 customers defaulted on their payments.
- 23,364 customers did not default.
- The overall default rate was 22.12%.

### Payment History Analysis

Payment history showed a strong association with customer default rates.

| Payment Status (PAY_0) | Default Rate |
|---|---:|
| 0 | 12.81% |
| 1 | 33.95% |
| 2 | 69.14% |
| 3 | 75.78% |

### Credit Limit Analysis

| Credit Limit Group | Default Rate |
|---|---:|
| 0–50K | 31.79% |
| 50K–100K | 25.80% |
| 100K–200K | 19.48% |
| 200K–500K | 14.80% |
| 500K+ | 11.17% |

Customers with lower credit limits showed higher default rates.

### Credit Utilization Analysis

| Utilization Group | Default Rate |
|---|---:|
| 0–25% | 16.81% |
| Above 100% | 30.07% |

Higher credit utilization was associated with higher default rates.

### Age Group Analysis

| Age Group | Default Rate |
|---|---:|
| 21–30 | 22.44% |
| 31–40 | 20.43% |
| 41–50 | 23.30% |
| 51–60 | 25.24% |
| 61–79 | 26.84% |

Default rates varied across age groups, with higher rates observed among older customers.

### Gender Analysis

- Male customers: approximately 24.2% default rate.
- Female customers: approximately 20.8% default rate.

These figures represent descriptive differences and should not be interpreted as evidence of causation or used as standalone lending criteria.

## 6. Power BI Dashboard Features

The interactive dashboard contains the following visualisations:

### KPI Cards

- Total Customers
- Default Customers
- Non-Default Customers
- Default Rate

### Charts and Visualisations

- Customer Default Distribution – Donut Chart
- Default Rate by Age Group
- Default Rate by Credit Limit Group
- Default Rate by Gender
- Default Rate by Utilization Group
- Default Rate by Payment Status (PAY_0)

### Interactive Filters (Slicers)

- Age Group
- Gender
- Credit Limit Group

### Dashboard Design

- Dark-themed dashboard layout.
- Consistent KPI card formatting.
- Interactive slicers for customer segmentation.
- Visual highlighting of higher-risk segments.
- Overall portfolio default rate reference line.

## 7. Data Model and DAX Measures

The Power BI dashboard uses a single data table named `Credit_Risk_Data`.

### Calculated Columns

**Gender Label**

Maps gender codes to Male and Female.

**Default Status**

Categorises customers into Default and Non-Default groups.

**Utilization Sort Order**

Helps maintain the correct order of utilization categories.

### DAX Measures

**Total Customers**

```dax
Total Customers =
COUNT(Credit_Risk_Data[ID])
```

**Default Customers**

```dax
Default Customers =
CALCULATE(
    COUNT(Credit_Risk_Data[ID]),
    Credit_Risk_Data[default payment next month] = 1
)
```

**Default Rate**

```dax
Default Rate =
DIVIDE(
    [Default Customers],
    [Total Customers],
    0
)
```

## 8. Tools and Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard development and visualisation |
| DAX | Calculated measures and columns |
| Power Query | Data transformation and preparation |
| CSV | Cleaned dataset storage |

## 9. How to Open the Dashboard

1. Download or clone this GitHub repository.
2. Open the `powerBI` folder.
3. Open `Banking-Credit-Risk-Analytics.pbix` using Power BI Desktop.
4. If the data source cannot be found, open **Transform Data → Source**.
5. Update the CSV file path to your local cleaned dataset.
6. Select **Refresh** to load the data.

## 10. Limitations and Future Enhancements

### Limitations

- The analysis is based on historical credit card customer data.
- The dashboard presents descriptive analysis and does not establish causal relationships.
- Smaller customer segments may have less stable default rates.
- The utilization analysis includes zero and negative bill balances, which require careful interpretation.
- The payment status chart uses the original PAY_0 codes.

### Future Enhancements

- Develop a credit default prediction model using Machine Learning.
- Apply Logistic Regression and Gradient Boosting.
- Develop customer risk segmentation.
- Build an interactive credit risk monitoring report.
- Extend the analysis with additional customer and repayment data.

## 11. Conclusion

This project demonstrates how Power BI can be used to analyse credit card repayment behaviour and monitor portfolio risk.

The analysis identified important patterns associated with payment history, credit limits, credit utilization and customer demographics.

The interactive dashboard provides a consolidated view of customer default behaviour and helps highlight segments that may require closer monitoring.

## 12. Author

**Pratheevsanjay**

- LinkedIn: https://linkedin.com/in/pratheevsanjay-s/
- GitHub: https://github.com/Pratheevsanjay
