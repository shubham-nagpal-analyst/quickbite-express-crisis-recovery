# QuickBite Express | Crisis Impact & Recovery Analytics

<p align="center">
  <strong>A Power BI case study in crisis diagnosis, operational performance and customer recovery strategy</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/Power%20Query-Data%20Preparation-217346" alt="Power Query">
  <img src="https://img.shields.io/badge/DAX-Analytics-1769AA" alt="DAX">
  <img src="https://img.shields.io/badge/Case%20Study-Food%20Delivery-123B63" alt="Case study">
</p>

---

## Project at a glance

**QuickBite Express** is a food-delivery business case from Codebasics RPC_18. The case describes a major disruption in June 2025 involving food-safety concerns at partner restaurants and a week-long delivery outage during the monsoon season.

I developed an interactive **Power BI report** to assess the impact on demand, delivery operations, customer experience and restaurant partners, then translate the findings into recovery priorities for management.

| | |
|---|---|
| **Business domain** | Food delivery / consumer analytics |
| **Primary tool** | Microsoft Power BI |
| **Data preparation** | Power Query |
| **Analytics** | DAX |
| **Analysis window** | January–September 2025 |
| **Comparison** | Pre-Crisis: Jan–May 2025 · Crisis: Jun–Sep 2025 |
| **Report pages** | Home, Executive Overview, Revenue & Orders, Operations & Delivery, Customer Experience & Ratings, Recovery Dashboard |

> **Scope clarification:** The supplied analysis period ends in September 2025. There is no separately observed post-crisis recovery period in the analysed data. This project measures the crisis impact and proposes data-backed recovery priorities; it does not claim to measure a completed recovery.

---

## 📊 Live Power BI Dashboard

Explore the interactive QuickBite Express Crisis Impact & Recovery Dashboard:

[**View Interactive Power BI Dashboard**](https://app.powerbi.com/view?r=eyJrIjoiMmNmZWYwYTktNjJhMi00NmI1LThlMjktOWYyYzVmMmYwM2QzIiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9)

*Note: This report is publicly accessible through Power BI Publish to web. The dataset and PBIX file are not included in this GitHub repository.*

---

## Executive summary

The analysis found a substantial drop in demand and customer experience during the crisis period:

- **Average monthly orders declined by 61.16%**, from approximately 23K to 8.84K.
- Five priority cities—**Bengaluru, Mumbai, Ahmedabad, Pune and Delhi**—showed approximately **62–63% order decline**.
- **SLA compliance fell from 43.61% to 12.29%**, a decline of 31.32 percentage points.
- The cancellation rate increased from approximately **6.06% to 11.93%**.
- Average customer rating fell sharply from **4.44 in May to 2.57 in June**; the Executive Overview screenshot shows a crisis average rating of 2.48 under its current filter context.
- **49 loyal customers** with at least five Pre-Crisis orders stopped ordering during the crisis; **17** of these had a historical average rating above 4.5.
- Orders from the top-5%-by-Pre-Crisis-spend customer cohort fell from approximately **11.5K to 0.7K**.

The findings point to a recovery strategy centred on delivery reliability, food safety, city-level prioritisation, restaurant partner engagement and targeted customer win-back.

---

## Explore the dashboard

The report is structured as a guided business story: start with the landing page, understand the scale of the crisis, investigate the operational and customer drivers, and finish with recovery priorities.

### 1. Home — report navigation

A landing page that introduces the report and provides navigation to the five analytical views.

![QuickBite Express Home dashboard](images/home.webp)

### 2. Executive Overview — what happened?

A leadership-level snapshot of crisis revenue, average monthly orders, cancellation rate, SLA compliance and customer ratings, supported by trend visuals and key insights.

![QuickBite Express Executive Overview](images/executive-overview.webp)

### 3. Revenue & Orders — how did demand change?

Compares monthly revenue and order trends across the two phases and highlights the cities contributing to the order decline.

![QuickBite Express Revenue and Orders dashboard](images/revenue-orders.webp)

### 4. Operations & Delivery — where did service reliability break down?

Examines cancellation-rate trends, SLA compliance by month and cancellation rate by city. The page highlights the deterioration in delivery performance during the crisis.

![QuickBite Express Operations and Delivery dashboard](images/operations-delivery.webp)

### 5. Customer Experience & Ratings — what happened to customer trust?

Tracks monthly ratings, high-value customer behaviour and loyal-customer churn. It also explains the customer cohort definitions used in the analysis.

![QuickBite Express Customer Experience and Ratings dashboard](images/customer-experience-ratings.webp)

### 6. Recovery Dashboard — what should management prioritise?

Answers secondary business questions and brings together findings on competitor context, CAC limitations, recovery strategies, restaurant partner types, lapsed customers, priority cities and operational focus.

![QuickBite Express Recovery Dashboard](images/recovery-dashboard.webp)

---

## Key business questions answered

| Business question | Analysis outcome |
|---|---|
| How severely did demand decline? | Average monthly orders fell by 61.16% between the Pre-Crisis and Crisis phases. |
| Which cities were most affected? | Bengaluru, Mumbai, Ahmedabad, Pune and Delhi each showed approximately 62–63% decline. |
| Did delivery reliability deteriorate? | SLA compliance fell by 31.32 percentage points, from 43.61% to 12.29%. |
| Did cancellations increase? | The cancellation rate rose from approximately 6.06% to 11.93%. |
| When did customer satisfaction drop? | Average rating fell from 4.44 in May to 2.57 in June. |
| Which loyal customers could be prioritised for win-back? | 49 loyal customers stopped ordering; 17 had previously rated their experience above 4.5 on average. |
| Were restaurant partner types affected? | The working analysis showed approximately 68.6% order decline for cloud kitchens and 69.1% for restaurants. |
| Can the analysis prove why CAC increased? | No. Marketing spend and acquisition-funnel data were not available, so the report treats service deterioration as a possible contributor, not a proven cause. |

---

## Analytical workflow

1. **Business understanding** — translated the case brief into primary and secondary questions for management.
2. **Data understanding** — reviewed the metadata, table purpose, keys and grain of the transactional and dimension tables.
3. **Data preparation** — used Power Query to inspect, clean, transform and prepare the data.
4. **Data modelling** — organised order, customer, restaurant, delivery, rating and date analysis through relationships.
5. **DAX analysis** — developed measures for order volume, phase comparisons, cancellations, SLA, ratings, customer segmentation and restaurant ranking.
6. **Dashboard development** — designed report pages around business questions, with consistent styling, navigation and relevant filters.
7. **Insight generation** — interpreted the findings and translated them into operational and customer recovery priorities.

### Dataset overview

| Table | Role in the analysis |
|---|---|
| `fact_orders` | Order-level transactions, timestamps, amounts and cancellation status |
| `fact_order_items` | Item-level quantity, price and discount information |
| `fact_ratings` | Customer ratings, review text and sentiment |
| `fact_delivery_performance` | Actual and expected delivery time, distance and SLA |
| `dim_customer` | Customer city, signup date and acquisition channel |
| `dim_restaurant` | Restaurant city, cuisine, partner type and active status |
| `dim_delivery_partner` | Delivery partner, vehicle and employment attributes |
| `dim_menu_item` | Menu item category, vegetarian flag and price |

**Modelling consideration:** `fact_order_items` can contain multiple rows for a single order. Order-level measures therefore need to respect the grain of `fact_orders` to avoid duplicate order counts or revenue.

---

## Recovery priorities derived from the analysis

| Priority | Recommended management action | Supporting evidence |
|---|---|---|
| **Delivery reliability** | Monitor SLA by city and delivery partner, investigate late-delivery hotspots and set service targets. | SLA compliance declined from 43.61% to 12.29%. |
| **Food safety and trust** | Strengthen restaurant audits, quality checks and packaging standards; monitor recurring review themes. | Ratings dropped sharply and negative feedback included quality and packaging themes. |
| **City-level recovery** | Prioritise service diagnosis and localised recovery plans in the five high-decline cities. | Approximately 62–63% order decline in the priority cities. |
| **Restaurant partner retention** | Engage high-volume partners, review fulfilment issues and reinforce service expectations. | Large order declines across restaurant partner types and top-volume restaurants. |
| **Customer win-back** | Test targeted re-engagement with the 17 high-rated churned loyal customers, then measure repeat ordering. | 49 loyal customers stopped ordering; 17 had historical average ratings above 4.5. |
| **Campaign measurement** | Track spend, reach, conversion, incremental orders, repeat rate and contribution margin before scaling campaigns. | The available data does not contain the marketing funnel needed to explain CAC. |

**Strategic takeaway:** Repair the customer experience before depending heavily on discounts. Incentives may prompt a trial order, but lasting recovery requires reliable delivery and customer trust.

---

## Tools and skills demonstrated

- **Power BI Desktop:** report development, interactive visuals, slicers, page navigation and business storytelling
- **Power Query:** data profiling, transformation and preparation
- **DAX:** measures, time/phase comparisons, ranking, segmentation and KPI calculations
- **Data modelling:** fact and dimension tables, table grain, relationships and filter context
- **Business analysis:** converting stakeholder questions into measurable analysis
- **Data storytelling:** presenting findings and recommendations for decision-makers

---

## Assumptions, limitations and analytical integrity

This project separates measured results from hypotheses and recommendations.

- The analysis window covers January–September 2025; it does not contain a separately measured recovery phase.
- Competitor figures shown in the case analysis are contextual and are not directly comparable to QuickBite order volume unless metric definitions, geography and time periods match.
- The dataset does not contain marketing spend or acquisition-funnel metrics. The reason for the CAC increase therefore cannot be proven from this dataset.
- The 49-customer win-back group is a prioritised segment, not a machine-learning probability-of-return model.
- The fall in high-value customer orders does not by itself prove a shift to lower-value baskets; average order value and basket composition would need to be compared.
- Monthly rating changes do not establish exact daily alignment with the delivery outage.
- Current restaurant `is_active` status does not establish historical churn without dated status snapshots.
- Revenue values and the percentage decline shown in draft report views need final reconciliation against the agreed revenue definition and filter context before being quoted as a validated headline.
- Customer age and gender are not present in the supplied metadata, so demographic conclusions are outside the scope of this analysis.

---

## Repository contents

```text
quickbite-express-crisis-recovery/
│
├── README.md
├── .gitignore
└── images/
    ├── home.webp
    ├── executive-overview.webp
    ├── revenue-orders.webp
    ├── operations-delivery.webp
    ├── customer-experience-ratings.webp
    └── recovery-dashboard.webp
```

The original `.pbix` file and source dataset are intentionally excluded from this public repository. A PBIX file can contain an embedded data model and imported source records, so it should only be shared after confirming permission and checking that its contents are safe to publish.

## How to explore

1. Open the [interactive Power BI dashboard](https://app.powerbi.com/view?r=eyJrIjoiMmNmZWYwYTktNjJhMi00NmI1LThlMjktOWYyYzVmMmYwM2QzIiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9).
2. Review the six dashboard screenshots in this README.
3. Start with the Executive Overview for the headline impact.
4. Explore Revenue & Orders, Operations & Delivery and Customer Experience & Ratings for supporting analysis.
5. Finish with the Recovery Dashboard for secondary analysis and management priorities.

## Project information

- **Case study:** Codebasics RPC_18 — QuickBite Express
- **Domain:** Food Delivery & Consumer Analytics
- **Tool:** Microsoft Power BI
- **Analysis period:** January–September 2025
- **Focus:** Crisis impact assessment, operational analytics, customer loyalty and recovery strategy

---

*This repository presents an analytical case study based on the supplied QuickBite Express business brief and dataset. Findings and recommendations should be interpreted within the scope and limitations described above.*
