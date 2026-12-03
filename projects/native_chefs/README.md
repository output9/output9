<p align="center">
  <img src="./assets/hero.svg" width="100%" alt="Native Chefs business data analytics and revenue intelligence"/>
</p>

<p align="center">
  <a href="https://github.com/output9"><img src="https://img.shields.io/badge/Author%20Profile-091713?style=for-the-badge&logo=github&logoColor=5EEAD4" alt="Author Profile"/></a>
  <img src="https://img.shields.io/badge/IIT%20Madras-Business%20Data%20Management-122923?style=for-the-badge&labelColor=091713" alt="IIT Madras Business Data Management"/>
</p>

## What this project is

An applied data science project using real transactional data from Native Chefs, a home cooked food delivery business. The analysis connects payment reconciliation, revenue visibility, menu demand and customer behaviour with practical business decisions.

Completed as part of Business Data Management coursework at IIT Madras in 2024.

<table>
<tr>
<td width="25%" align="center"><b>3 months</b><br/><sub>Analysis window</sub></td>
<td width="25%" align="center"><b>408</b><br/><sub>Reported orders</sub></td>
<td width="25%" align="center"><b>168</b><br/><sub>Orders for top ten dishes</sub></td>
<td width="25%" align="center"><b>4 dimensions</b><br/><sub>Revenue, demand, menu, customers</sub></td>
</tr>
</table>

## Business problem

Native Chefs needed clearer visibility into outstanding payments, customer preferences and operational demand. The project translated these commercial questions into measurable indicators.

<table>
<tr>
<td width="50%" valign="top">

### Revenue intelligence

Identify unpaid transactions, reconcile recorded payments and quantify outstanding balances without treating them as permanent losses.

</td>
<td width="50%" valign="top">

### Product intelligence

Compare popular dishes with revenue generating dishes and identify opportunities for menu optimisation.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Customer intelligence

Analyse repeat purchase behaviour, ordering frequency and opportunities for retention.

</td>
<td width="50%" valign="top">

### Demand intelligence

Understand monthly order activity and investigate festival related demand.

</td>
</tr>
</table>

## Analytical workflow

```text
Transactional records
  to data cleaning and preprocessing
  to order, dish and customer aggregation
  to descriptive statistics and exploratory visualisation
  to business interpretation and recommendations
```

The analysis used Python, Pandas, Matplotlib, descriptive summaries and pivot based analysis. The distinction between order level and dish level records is important: aggregating repeated order totals can overstate revenue.

## Results

<p align="center">
  <img src="./assets/monthly_orders.svg" width="100%" alt="Monthly order volume: January 144, February 118, March 146"/>
</p>

<table>
<tr>
<td width="50%" valign="top">

### Demand across time

February volume declined by approximately 18.1% compared with January. March recovered by approximately 23.7%. The historical analysis noted a demand peak around Holi, although three months cannot establish recurring seasonality.

</td>
<td width="50%" valign="top">

### Dish performance

The ten most popular dishes accounted for 168 reported orders, ranging from 11 to 36 per dish. Approximately 81 dishes appeared only once in the historical summary.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Payment behaviour

UPI was the most common recorded payment channel, followed by Cash on Delivery and Razorpay. The analysis identified outstanding balances and gaps in payment visibility.

</td>
<td width="50%" valign="top">

### Customer behaviour

A selected customer group reportedly ordered between 7 and 21 times, with an average near 10. The original group definition requires verification before broader conclusions are drawn.

</td>
</tr>
</table>

These are reported historical findings. The chart is a new visualisation of the recorded monthly counts, not an original project output or independently reproduced result.

## Data and methodology

| Data dimension | Recorded fields |
|---|---|
| Order identity | Order Number, Order Date |
| Customer | Customer |
| Operations | Delivery Date, Pickup Time, Order Source |
| Product | Dish, Qty |
| Financial | Additional Cost, Total Amount, Revenue |
| Payments | Payment Status, Payment Mode |

The workflow involved cleaning and selecting relevant attributes, preparing analytical summaries, grouping records by date, customer, dish and payment status, and interpreting the findings against the business questions.

Missing payment information must be distinguished from explicit nonpayment. Historical report wording indicates that missing values were not imputed.

## Revenue reconciliation

The analytical framework distinguishes four financial measures:

| Metric | Definition |
|---|---|
| Potential revenue | Eligible billed amounts at the correct transaction grain |
| Realised revenue | Amounts with verified paid status |
| Outstanding balance | Eligible unpaid amounts, adjusted for cancellations, refunds and partial payments where available |
| Outstanding percentage | Outstanding balance divided by potential revenue |

The original project identified a gap between potential and recorded paid revenue. Exact commercial amounts are not published pending source verification and permission to disclose them.

## Business recommendations

| Finding | Recommended response |
|---|---|
| Outstanding payments | Regular reconciliation and collection tracking |
| Incomplete payment information | Standardised payment states and consistent transaction recording |
| Concentrated dish demand | Evaluate menu demand, revenue, cost and availability together |
| Repeat purchasing | Identify retention opportunities using frequency and spend |
| Monthly demand variation | Monitor demand across a longer time window |
| Reporting gaps | Consolidate recurring financial and operational metrics |

These are analytical recommendations, not verified claims of implementation or financial impact.

## Project structure

```text
native_chefs/
  README.md
  assets/
    hero.svg
    monthly_orders.svg
```

This is an archival case study. Original notebooks, raw and cleaned datasets and academic reports are not currently included. No customer identifiers or individual transactions are published. All reported metrics require original data verification before reproduction.

## Future extensions

An anonymised reproducible analysis notebook, interactive business dashboard, RFM segmentation, demand forecasting with time based validation, payment anomaly detection and menu profitability analysis would extend the project. These are proposed extensions, not completed components.

## Technology

**Python | Pandas | Matplotlib | Exploratory Data Analysis | Descriptive Statistics | Business Intelligence**

<p align="center">
  <a href="https://github.com/output9"><b>More Applied AI and Data Science projects</b></a>
</p>
