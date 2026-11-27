# SQL Analysis Findings

## 1. Overview

SQL analysis was performed using PostgreSQL to investigate retail business performance and answer key business questions.

The analysis covered revenue, profitability, sales trends, products, customers, geographic performance, sales channels, discounts, shipping, and returns.

**Database table:** `retail_sales`

**Records analysed:** 18,000

## 2. Overall Business Performance

| KPI | Result |
|---|---:|
| Total Sales | 8,234,090.60 |
| Calculated Profit | 1,643,702.41 |
| Transactions | 18,000 |
| Unique Customers | 4,882 |
| Average Transaction Value | 457.45 |
| Total Units Sold | 38,277 |
| Calculated Profit Margin | 19.96% |

## 3. Key SQL Findings

### 3.1 Annual and Monthly Performance

- 2025 generated the highest annual sales of 2,298,886.50.
- Sales increased by 20.66% in 2025 compared with 2024.
- 2024 recorded a 5.75% decline compared with 2023.
- December 2025 was the strongest month by sales and transaction count.
- Profit margins declined significantly in November and December 2025, reaching 12.35% and 12.78%, respectively.

### 3.2 Product and Category Analysis

- Electronics generated 59.78% of total revenue but had the lowest category profit margin at 19.32%.
- Appliances had the highest category profit margin at 21.97%, despite contributing only 7.09% of revenue.
- AeroBook 14 Laptop was the highest-revenue product.
- ProBook 16 Laptop generated the highest calculated profit among the top 10 products by sales.

Revenue leadership and profitability leadership are not necessarily the same.

### 3.3 Customer and Segment Analysis

- Consumer was the largest customer segment, contributing 44.53% of sales.
- Premium customers recorded the highest segment margin at 20.81%.
- Corporate customers recorded the lowest segment margin at 18.55%.
- Repeat customers represented 75.79% of unique customers and contributed approximately 93.87% of sales.
- The top 20% of customers contributed 59.49% of total sales.

These findings show substantial dependence on repeat purchasers and high-value customers. They do not independently establish customer loyalty.

### 3.4 Geographic Analysis

- The United States was the largest market, contributing 42.55% of total sales.
- The United Kingdom and Canada contributed 16.11% and 14.57%, respectively.
- Together, the United States, United Kingdom, and Canada accounted for 73.23% of sales.
- The United Kingdom recorded the highest country-level profit margin at 20.27%.
- New York generated the highest city-level sales and profit.
- Vancouver recorded the highest city-level margin at 20.40%.

### 3.5 Sales Channel Analysis

- Online was the largest channel by revenue at 3,112,092.21.
- Retail contributed 2,449,189.44.
- B2B contributed 2,121,499.06.
- Phone orders contributed 551,309.89.
- B2B recorded the highest average transaction value at 998.82.
- Online recorded the highest channel profit margin at 20.20%.

### 3.6 Order Status and Returns

- Completed orders represented the largest order-status group.
- 1,873 transactions were marked as returned, representing 10.41% of transactions.
- Returned-flag transactions accounted for approximately 10.06% of recorded sales.
- Late delivery was the most frequently recorded return reason.
- Return reasons were otherwise relatively evenly distributed.

Return flags and order statuses are different indicators. Recorded sales associated with returned transactions should not be interpreted as actual refund amounts or realised losses.

### 3.7 Shipping and Delivery

- Standard shipping generated the highest sales contribution.
- Pickup transactions had zero recorded delivery days.
- Average delivery time was 2.26 days across records with available delivery information.
- Shipping methods showed different delivery-time patterns.

These results describe recorded delivery patterns, not necessarily shipping efficiency or service quality.

### 3.8 Discount and Profitability Analysis

- Transactions with no discount had a calculated profit margin of 25.03%.
- The 1–10% discount group recorded an 18.93% margin.
- The 11–20% group recorded a 10.19% margin.
- The 21–30% group recorded a 0.28% margin.
- One transaction contained an anomalous discount value of 110%.

Higher discount bands were associated with lower calculated profit margins. This relationship does not establish that discounts alone caused the decline.

## 4. Additional Investigation: November–December 2025

The decline in profit margins during November and December 2025 was investigated further.

| Month | Profit Margin | Average Discount |
|---|---:|---:|
| October 2025 | Approximately 20% | Approximately 3.1% |
| November 2025 | 12.35% | 14.19% |
| December 2025 | 12.78% | 13.71% |

The simultaneous increase in average discounting and decline in margins suggests that heavier discounting may have contributed to reduced profitability.

However, this is an observed association, not a confirmed causal explanation.

## 5. Data Quality Validation

Final SQL validation confirmed:

| Validation | Result |
|---|---:|
| Total records | 18,000 |
| Unique transaction IDs | 18,000 |
| Missing transaction IDs | 0 |
| Profit review flags | 110 |
| Age review flags | 3 |
| Quantity review flags | 8 |
| Discount review flags | 1 |

The database table retained all 18,000 cleaned records, with identified anomalies preserved through review flags.

## 6. Important Assumptions and Limitations

- Calculated profit was derived using Sales Amount − Cost Amount.
- The original source profit field was retained separately.
- Source profit exceeded calculated profit by 1,736.99 in aggregate.
- The original currency was not independently verified.
- The dataset's underlying business context has not been independently established.
- Discount and profitability relationships are observational.
- Return flags do not establish actual refunds or financial losses.
- Customer segment labels may overlap across customers.
- Recorded order status does not independently establish successful fulfilment.

## 7. Conclusion

SQL analysis identified important patterns in sales growth, product profitability, customer contribution, geographic concentration, channel performance, discounting, and returns.

The findings highlight opportunities to review discounting practices, evaluate category-level profitability, understand dependence on major markets and repeat purchasers, and investigate the late-2025 margin decline further.

These insights form the analytical foundation for the project's business recommendations.