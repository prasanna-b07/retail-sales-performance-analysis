# Exploratory Data Analysis (EDA) Findings

## 1. Project Overview

This report summarises the data cleaning and exploratory data analysis performed on the retail sales dataset.

The objective was to understand sales performance, profitability, customer purchasing behaviour, product performance, geographic distribution, and operational patterns.

The dataset is used for portfolio analysis. The underlying business context and original currency have not been independently verified.

## 2. Dataset Overview

| Metric | Result |
|---|---:|
| Original records | 18,045 |
| Records after cleaning | 18,000 |
| Columns after feature creation | 44 |
| Unique transactions | 18,000 |
| Unique customers | 4,882 |
| Analysis period | January 2022 – December 2025 |

## 3. Data Cleaning Summary

The following steps were completed:

- Removed 45 exact duplicate records.
- Standardised column names and categorical text values.
- Corrected inconsistent labels in payment methods and customer gender.
- Created a combined order datetime field.
- Created review flags for questionable customer ages, quantities, discounts and return-status combinations.
- Calculated profit using sales amount minus cost amount for comparison with the source profit field.
- Retained questionable records for audit rather than making unsupported corrections.
- Exported and validated the cleaned dataset.

Some missing values were retained because they may be meaningful or because their correct values could not be established.

## 4. Overall Business Performance

| KPI | Result |
|---|---:|
| Total sales | 8,234,090.60 |
| Calculated profit | 1,643,702.41 |
| Total transactions | 18,000 |
| Unique customers | 4,882 |
| Average transaction value | 457.45 |
| Total units sold | 38,277 |
| Calculated profit margin | 19.96% |
| Return-flag rate | 10.41% |

*Financial values are shown without a currency symbol because the original currency has not been verified.*

## 5. Key Business Findings

### 5.1 Sales Trends

- 2025 recorded the highest annual sales at 2,298,886.50.
- Sales increased by 20.66% in 2025 compared with 2024.
- 2024 experienced a 5.75% decline compared with 2023.
- December 2025 recorded the highest monthly sales, at 269,347.75.
- October recorded the highest average transaction value.

### 5.2 Product Category Performance

- Electronics contributed 59.78% of total revenue.
- Furniture contributed 24.12%.
- Appliances recorded the highest calculated profit margin at 21.97%.
- Electronics had the lowest category margin at 19.32%.

Electronics is the largest revenue contributor, while Appliances demonstrates comparatively stronger margin performance.

### 5.3 Product Performance

- AeroBook 14 Laptop generated the highest sales among products.
- ProBook 16 Laptop generated the highest calculated profit among the top 10 products by sales.

This demonstrates that the product generating the most revenue is not necessarily the product generating the most profit.

### 5.4 Customer Behaviour

- Repeat customers represented 75.79% of unique customers.
- Repeat customers contributed approximately 93.87% of total sales.
- The top 20% of customers contributed 59.49% of sales.

These findings indicate a substantial contribution from repeat purchasers and high-value customers. Repeat purchasing alone does not establish customer loyalty.

### 5.5 Geographic Performance

- The United States contributed 42.55% of total sales.
- The United Kingdom contributed 16.11%.
- Canada contributed 14.57%.
- Together, these three countries contributed 73.23% of total sales.
- New York recorded the highest city-level sales.

### 5.6 Sales Channel Performance

- Online was the largest sales channel, contributing 3,112,092.21.
- Retail contributed 2,449,189.44.
- B2B contributed 2,121,499.06.
- Phone orders contributed 551,309.89.
- B2B recorded the highest average transaction value at 998.82.

### 5.7 Returns and Operations

- 1,873 transactions were marked as returned, representing 10.41% of transactions.
- Late delivery was the most frequently recorded return reason.
- Standard shipping recorded the highest sales contribution.
- Average delivery time was 2.26 days, including pickup transactions recorded as zero days.

Return flags and order statuses represent different fields and should not be treated as interchangeable.

## 6. Data Quality Observations

The analysis identified several records requiring attention:

- 216 missing customer ages.
- 3 questionable age records: two below 18 and one above 100.
- 8 records with zero or negative quantities.
- One discount value of 110%.
- 110 discrepancies between source profit and calculated profit.
- 276 records where return flags and order statuses did not align.

These records were retained and flagged rather than automatically corrected.

## 7. Limitations and Assumptions

- The original currency was not independently verified.
- The dataset's underlying business context has not been independently established.
- Calculated profit uses the assumption: Sales Amount − Cost Amount.
- Discount and profit-margin relationships indicate association, not proven causation.
- Return-flag values do not establish actual refund amounts or realised financial losses.
- Customer segments are transaction-level labels and may not represent mutually exclusive customer groups.
- Repeat purchasing does not independently prove customer loyalty.

## 8. Conclusion

The EDA revealed that sales are concentrated in Electronics, the United States, and repeat-purchasing customers. Online is the leading sales channel, while B2B has the highest average transaction value. Annual sales recovered strongly in 2025 after a decline in 2024.

The findings provide a foundation for SQL-based business analysis, Power BI reporting, and practical business recommendations.