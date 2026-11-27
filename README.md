# Retail Sales Performance Analysis

## Project Overview

This project presents an end-to-end retail sales analytics solution using Python, PostgreSQL, and Power BI.

The objective is to analyse retail transaction data, identify business trends, evaluate profitability, understand customer purchasing behaviour, and translate findings into actionable business recommendations.

The project covers the complete analytical workflow, from data cleaning and exploratory analysis to SQL-based business analysis and interactive dashboard development.

## Business Objectives

- Evaluate overall sales and profitability.
- Identify monthly and annual sales trends.
- Analyse product and category performance.
- Understand customer purchasing behaviour.
- Evaluate geographic and sales channel performance.
- Investigate discounting, returns, and delivery patterns.
- Develop data-driven business recommendations.

## Technology Stack

| Tool | Purpose |
|---|---|
| Python | Data cleaning and exploratory data analysis |
| Pandas, NumPy | Data manipulation and analysis |
| Matplotlib, Seaborn | Exploratory data visualisation |
| Jupyter Notebook | Analytical workflow |
| PostgreSQL | Database storage and SQL analysis |
| SQLAlchemy | Python–PostgreSQL connectivity |
| Power BI | Interactive dashboard development |
| Git and GitHub | Version control and project publishing |

## Project Structure

```text
Retail_Sales_Analytics/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── Retail_Sales_Analysis.ipynb
│
├── powerbi/
│   └── Retail_Sales_Performance_Dashboard.pbix
│
├── reports/
│   ├── EDA_Findings.md
│   ├── SQL_Analysis_Findings.md
│   └── Business_Recommendations.md
│
├── .env
├── .gitignore
└── README.md
```

## Dataset Overview

The dataset contains retail transaction records covering January 2022 to December 2025.

| Metric | Value |
|---|---:|
| Original records | 18,045 |
| Cleaned records | 18,000 |
| Original columns | 36 |
| Final columns | 44 |
| Unique transactions | 18,000 |
| Unique customers | 4,882 |
| Analysis period | 2022–2025 |

The original dataset was obtained from Kaggle. The underlying business context and original currency have not been independently verified.

## Analytical Workflow

### 1. Data Cleaning and Preparation — Python

- Inspected dataset structure and data types.
- Removed exact duplicate records.
- Standardised column names and categorical values.
- Investigated missing values and unusual observations.
- Created a combined order datetime field.
- Created data-quality review flags.
- Calculated profit for comparison with source profit.
- Exported the cleaned dataset for database analysis.

### 2. Exploratory Data Analysis — Python

Performed exploratory analysis covering:

- Overall business performance.
- Monthly and annual sales trends.
- Product and category performance.
- Customer purchasing behaviour.
- Geographic distribution.
- Sales channel performance.
- Returns and operational patterns.

### 3. Database Analysis — PostgreSQL

Loaded the cleaned dataset into PostgreSQL and performed SQL-based business analysis.

Key analytical areas included:

- Revenue and profitability analysis.
- Monthly and annual performance comparisons.
- Product and category rankings.
- Customer and segment analysis.
- Country, region, and city performance.
- Sales channel comparisons.
- Discount and profitability relationships.
- Shipping, returns, and order-status analysis.
- Final data-quality validation.

### 4. Dashboard Development — Power BI

Developed an interactive retail sales performance dashboard featuring:

- Total Sales
- Total Profit
- Total Transactions
- Unique Customers
- Average Transaction Value
- Profit Margin
- Monthly Sales Trend
- Sales by Product Category
- Top 10 Products by Revenue
- Sales Contribution by Channel
- Sales by Country

Interactive slicers allow users to filter the dashboard by year, country, and product category.

## Key Business Insights

### Sales Performance

- Total sales: 8,234,090.60
- Calculated profit: 1,643,702.41
- Calculated profit margin: 19.96%
- Average transaction value: 457.45
- Sales increased by 20.66% in 2025 compared with 2024.

### Product Performance

- Electronics contributed 59.78% of total revenue.
- Appliances recorded the highest category profit margin at 21.97%.
- AeroBook 14 Laptop was the highest-revenue product.

### Customer Analysis

- Repeat customers represented 75.79% of unique customers.
- Repeat customers contributed approximately 93.87% of sales.

### Geographic Performance

- The United States contributed 42.55% of total sales.
- The United States, United Kingdom, and Canada together contributed 73.23%.

### Sales Channels

- Online was the largest sales channel by revenue.
- B2B recorded the highest average transaction value at 998.82.

### Profitability Observation

Profit margins declined significantly in November and December 2025, alongside increased average discounting. This relationship warrants further investigation but does not establish causation.

## Business Recommendations

The analysis suggests several opportunities:

- Review discounting policies to protect profit margins.
- Evaluate product-level profitability rather than relying solely on revenue.
- Strengthen customer retention monitoring.
- Evaluate geographic market concentration and expansion opportunities.
- Investigate B2B growth opportunities.
- Monitor delivery-related returns.
- Improve data validation and reporting processes.

Detailed findings and recommendations are available in the `reports/` directory.

## Data Quality and Limitations

- 45 exact duplicate records were removed.
- Questionable ages, quantities, and discount values were retained and flagged.
- 110 discrepancies were identified between source profit and calculated profit.
- Calculated profit uses the assumption: Sales Amount − Cost Amount.
- Original currency has not been independently verified.
- The dataset's underlying business context has not been independently established.
- Observational relationships should not be interpreted as proof of causation.
- Return flags do not establish actual refunds or realised losses.

## Project Deliverables

- Jupyter Notebook containing Python