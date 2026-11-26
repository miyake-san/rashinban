# Rashinban (羅針盤)

> *Rashinban* means "compass" in Japanese: data that points leadership toward better decisions.

Analytics engineering project for **Adventure Works**, a bicycle manufacturer. It turns the raw transactional data (`adventure_works` schema) into a dimensional model focused on sales, ready for reliable analysis in Power BI.

## Objective

Give Adventure Works a trusted data foundation to answer its sales questions:

- Orders, quantity and total transaction value by product, card type, sales reason, date, customer, status, city, state and country.
- Products with the highest average order value by month, year and location.
- Top 10 customers and top 5 cities by total transaction value.
- Monthly and yearly time series of orders, quantity and revenue.
- Best-selling product for the "Promotion" sales reason.

## Stack

| Layer | Tool |
|---|---|
| Storage and compute | Databricks |
| Transformation and tests | dbt |
| Version control | Git / GitHub |
| BI | Power BI |

## Project structure

```
models/
├── staging/     # 1:1 with source tables: renaming, casting, light cleaning
├── intermediate/ # joins and business logic shared by marts
└── marts/       # dimension and fact tables for the BI layer
```

## Data model

Star schema centered on a sales fact table.

- **Fact:** `fct_sales` (order line grain)
- **Dimensions:** `dim_customer`, `dim_product`, `dim_date`, `dim_geography`, `dim_credit_card`, `dim_sales_reason`

The conceptual diagram, with the source tables of each model, is in `docs/`.

## Data quality

Accuracy is a requirement, not an afterthought:

- **Source tests:** `not_null`, `unique`, `relationships` and freshness checks on raw tables.
- **Model tests:** primary key tests (`unique` + `not_null`) on every dimension and fact table.
- **Business reconciliation test:** gross sales in 2011 must equal **$12,646,112.16**, matching the accounting audit figure.

```bash
dbt test --select source:*   # source tests
dbt test                     # all tests
```

## How to run

```bash
dbt deps
dbt run
dbt test
dbt docs generate && dbt docs serve
```

Requires a configured `profiles.yml` pointing to your Databricks workspace. Credentials are never committed to this repository.

## Business rules

Metric definitions (gross revenue, discounts, average order value, etc.) are documented in `docs/business_rules.md`.

## Deliverables

- Conceptual model (PDF)
- EDA notebook
- Dashboard mockup (Figma)
- Power BI dashboard (PBIX, DAX measures documented)
- Presentation and video walkthrough

*Links: add here after publishing.*

## Author

Diogo Miyake, Indicium AI
