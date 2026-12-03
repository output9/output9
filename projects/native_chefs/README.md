# Native Chefs | Business Data Analytics and Revenue Intelligence

**Author:** Siddharth Ranjeet Umathe  
**Academic context:** Business Data Management, BS in Data Science and Applications, IIT Madras  
**Analysis period:** January to March 2024  
**Tools:** Python, Pandas, Matplotlib, exploratory data analysis, descriptive statistics and pivot summaries.

## Overview

Native Chefs is a home cooked food delivery business connecting customers with home chefs. This project examined real business transactions to identify unpaid orders, understand dish performance, evaluate customer ordering behaviour and develop actionable operational recommendations.

The focus was diagnostic and descriptive data science: translating commercial questions into measurable indicators and using transactional evidence to support decisions. This is an archival case study of the original academic project, not a newly trained predictive model.

## Business questions

1. How can outstanding payments be identified and reconciled?
2. Which payment channels are most frequently used, and where are unpaid orders concentrated?
3. Which dishes attract the most demand, and which generate the most revenue?
4. How does ordering activity vary across months and occasions?
5. Which customers exhibit repeat purchasing behaviour and high commercial value?

## Data and methodology

The historical dataset covered January through March 2024. The original schema, as recorded in project discussions, included:

| Field | Analytical purpose |
| --- | --- |
| Order Number | Order identification and aggregation |
| Order Date | Time based demand analysis |
| Customer | Customer level aggregation |
| Delivery Date, Pickup Time | Operational context |
| Dish, Qty | Product demand and quantities |
| Additional Cost, Total Amount, Revenue | Transaction economics |
| Payment Status, Payment Mode | Payment reconciliation |
| Order Source | Channel analysis |

The original workflow involved selecting and structuring relevant fields, data cleaning, preprocessing, descriptive analysis, pivot summaries and visualisation. Historical report wording indicates that missing values were not imputed. Missing payment method information should not be treated as proof of nonpayment.

The analytical grain matters: an order can contain multiple dish records. Before reproducing the calculations, verify whether monetary values are recorded at order or line item level and whether Order Number uniquely identifies the relevant unit. Avoid double counting repeated order totals.

## Historical findings

The following results are reconstructed from contemporary project discussions and portfolio documentation. Original notebooks and source data are not currently available in this repository, so the numerical results are historical reported observations rather than independently reproduced benchmarks.

### Demand across time

| Month | Reported order count |
| --- | ---: |
| January | 144 |
| February | 118 |
| March | 146 |
| Total | 408 |

February order volume was approximately 18.1% lower than January. March recovered by approximately 23.7% compared with February. The original report also noted a demand peak around the Holi period. Three months alone are insufficient to establish recurring annual seasonality.

### Payment behaviour and revenue

Historical analysis identified UPI as the most common recorded payment mode, followed by Cash on Delivery and Razorpay. Cash on Delivery was noted as prominently associated with outstanding payments in the original report discussion.

The project identified a gap between potential revenue and recorded paid revenue. Exact financial amounts are withheld here pending source reconciliation and permission to disclose commercially sensitive figures.

A sound reconstruction would calculate:
 
* Potential revenue: eligible billed amounts, deduplicated at the correct transaction grain.
* Realised revenue: eligible amounts with verified paid status.
* Outstanding amount: eligible unpaid balances, accounting for cancellations, refunds and partial payments where available.
* Outstanding percentage: outstanding amount divided by potential revenue.
 
An unpaid balance is not necessarily a permanent loss. Missing payment status and missing payment mode must be distinguished from explicitly unpaid transactions.

### Dish performance

Historical summaries reported that the ten most popular dishes accounted for 168 orders, with individual counts ranging from 11 to 36. Approximately 81 dishes appeared only once in the reported demand summary. The original report distinguished popular dishes from high revenue dishes.

These results suggest an opportunity to compare demand, revenue contribution, availability and profitability before making menu decisions. Profitability cannot be inferred from revenue alone.

### Customer behaviour

The earlier analysis reported a selected group of customers with order counts ranging from 7 to 21, averaging approximately 10. The group definition and calculation denominator require verification. The original report identified loyal and high value customers as important for retention opportunities.

No customer names, contact details, individual transaction histories or raw business records are published.

## Recommendations

| Area | Proposed action |
| --- | --- |
| Payment reconciliation | Establish regular reconciliation of order and payment records, track outstanding balances, and separate missing information from unpaid status. |
| Data quality | Use consistent customer and order identifiers, explicit payment states, and reliable recording of transaction amounts. |
| Menu planning | Compare demand and revenue by dish; add cost and availability information before making profitability decisions. |
| Customer retention | Examine repeat purchase frequency and spending to identify relevant retention opportunities. |
| Demand planning | Monitor daily and monthly activity and test whether occasion based demand patterns recur over longer periods. |
| Reporting | Build a recurring dashboard for order counts, payment status, revenue, product performance and customer metrics. |

These are recommendations, not claims of implementation or measured business impact.

## Reproducibility and limitations

* The original raw data, cleaned data, final report and notebooks are not included.
* Historical results have not been rerun or independently validated.
* Three months of data constrain seasonal inference.
* Missing payment information and potentially mixed transaction grain require careful handling.
* The project is descriptive and diagnostic; forecasting, clustering and causal inference were not established as completed work.
* The original data must not be redistributed without business permission and suitable anonymisation.

## Future extensions

Potential extensions include an anonymised reproducible analysis notebook, a Streamlit dashboard, RFM customer segmentation, demand forecasting with time based validation, payment anomaly detection and menu profitability analysis. These are proposed future work rather than completed components.

## Skills demonstrated

Business problem formulation, exploratory data analysis, data preprocessing, descriptive statistics, data aggregation, payment and revenue analysis, product performance analysis, customer analytics, data visualisation and business decision support.

[Back to portfolio](https://github.com/output9) | [Professional portfolio](https://siddharthumathe.com/work)
