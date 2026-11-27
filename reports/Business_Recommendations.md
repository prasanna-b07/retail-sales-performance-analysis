# Business Recommendations

## 1. Overview

This report translates the findings from Python EDA and PostgreSQL analysis into practical business recommendations.

The recommendations focus on improving profitability, strengthening sales performance, understanding customer behaviour, and monitoring operational risks.

These are proposed actions based on observed dataset patterns, not verified outcomes from an actual business.

## 2. Key Recommendations

### 2.1 Review Discounting Strategies

**Observation:**
Profit margins declined significantly in November and December 2025, while average discounts increased. Higher discount bands were also associated with lower calculated profit margins.

**Recommendation:**
- Review discount approval policies.
- Evaluate profitability before applying large discounts.
- Monitor profit margins across discount categories.
- Introduce minimum margin thresholds for promotional campaigns.
- Compare promotional sales growth against the profit generated.

**Expected business value:**
Better control over discounting and reduced risk of sacrificing profitability for revenue growth.

### 2.2 Improve Product Portfolio Profitability

**Observation:**
Electronics contributed 59.78% of revenue but had the lowest category margin. Appliances had the highest margin at 21.97%.

**Recommendation:**
- Review the pricing and cost structure of Electronics products.
- Identify high-margin products with potential for increased sales.
- Evaluate product-level profitability rather than relying only on revenue rankings.
- Consider complementary product bundles where commercially appropriate.

**Expected business value:**
A more balanced product portfolio and improved profitability.

### 2.3 Strengthen Customer Retention

**Observation:**
Repeat customers represented 75.79% of unique customers and contributed approximately 93.87% of sales.

**Recommendation:**
- Monitor repeat purchase frequency.
- Identify customers whose purchasing activity has declined.
- Develop targeted retention campaigns.
- Evaluate customer lifetime value when sufficient historical data is available.
- Avoid relying excessively on a small group of high-value customers.

**Expected business value:**
Improved customer retention and reduced dependence on a limited group of purchasers.

### 2.4 Evaluate Geographic Market Opportunities

**Observation:**
The United States, United Kingdom, and Canada together contributed 73.23% of total sales.

**Recommendation:**
- Maintain a strong focus on the largest revenue markets.
- Evaluate opportunities in markets with comparatively lower sales.
- Compare market-level profitability before expanding.
- Monitor geographic concentration risks.

**Expected business value:**
More informed geographic expansion and better market diversification decisions.

### 2.5 Optimise Sales Channel Strategy

**Observation:**
Online generated the highest revenue, while B2B recorded the highest average transaction value of 998.82.

**Recommendation:**
- Continue evaluating online channel performance.
- Investigate opportunities to expand B2B customer acquisition.
- Compare customer acquisition costs and channel-level margins.
- Develop channel-specific promotional strategies.

**Expected business value:**
Better allocation of sales and marketing resources across channels.

### 2.6 Investigate Returns and Delivery Issues

**Observation:**
The return-flag rate was 10.41%, and late delivery was the most frequently recorded return reason.

**Recommendation:**
- Investigate delivery-related complaints and returns.
- Monitor return rates by product, country, and shipping method.
- Review delivery-time performance.
- Distinguish genuine product-related returns from delivery-related issues.

**Expected business value:**
Better identification of operational problems and potential opportunities to reduce returns.

### 2.7 Strengthen Data Quality Monitoring

**Observation:**
The dataset contained profit discrepancies, questionable ages, invalid quantity values, and an anomalous discount value.

**Recommendation:**
- Introduce automated data validation checks.
- Flag unusual discounts and quantities at the point of entry.
- Reconcile source profit with the agreed profit calculation.
- Standardise return-status definitions.
- Monitor missing values in important business fields.

**Expected business value:**
More reliable reporting and improved confidence in business decisions.

## 3. Recommended Business KPIs to Monitor

| Business Area | Suggested KPI |
|---|---|
| Sales | Monthly Revenue Growth |
| Profitability | Profit Margin % |
| Discounting | Average Discount % |
| Products | Product-Level Profit Contribution |
| Customers | Repeat Purchase Rate |
| Customers | Customer Lifetime Value |
| Geography | Country-Level Revenue Contribution |
| Sales Channels | Channel-Level Profit Margin |
| Operations | Return Rate |
| Delivery | Average Delivery Time |
| Data Quality | Data Validation Failure Rate |

Some suggested KPIs, such as Customer Lifetime Value and customer acquisition cost, require additional data not available in the current dataset.

## 4. Prioritisation

The following actions are recommended for initial investigation:

1. **High priority:** Investigate the November–December 2025 profitability decline and discounting patterns.
2. **High priority:** Review product-level profitability, especially within Electronics.
3. **Medium priority:** Investigate late-delivery-related returns.
4. **Medium priority:** Evaluate opportunities to expand B2B sales.
5. **Medium priority:** Develop customer retention monitoring.
6. **Ongoing:** Strengthen data validation and reporting practices.

## 5. Conclusion

The analysis suggests several opportunities to improve profitability, customer retention, product performance, and operational monitoring.

The most immediate area for investigation is the decline in profit margins during November and December 2025, alongside increased discounting.

By combining revenue analysis with profitability and operational indicators, businesses can make more informed decisions rather than focusing exclusively on sales growth.

These recommendations are proposed analytical actions and should be validated against actual business context before implementation.