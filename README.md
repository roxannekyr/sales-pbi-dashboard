# AdventureWorks Sales Performance Dashboard (Power BI)

An executive sales dashboard for a multinational bike and outdoor-gear retailer. It tracks revenue, profit, orders and returns against month-over-month targets, and lets users drill from the executive view down to products, customers and countries.

**Stack:** Power BI Desktop · Power Query (M) · DAX · star schema modeling 

![Executive Dashboard](docs/images/01_executive_dashboard.png)

---

## Business questions

| # | Question | Where it's answered |
|---|----------|---------------------|
| 1 | Are we hitting this month's revenue, profit and order targets? | Executive Dashboard, Product Detail (gauges) |
| 2 | Which categories and products drive revenue, and which drive returns? | Executive Dashboard, Product Detail |
| 3 | Who are our most valuable customers, and what is their profile? | Customer Detail |
| 4 | Where are orders coming from geographically? | Map |

## Key findings

Data covers **Jan 2020 – Jun 2022**: 56,046 order lines, 25,164 orders, 17,416 customers, 1,809 return records.

- **Revenue concentration:** Bikes produce **94.9%** of the $24.9M revenue while being only ~17% of units sold. Accessories and clothing are volume drivers, not revenue drivers.
- **Returns risk sits in the highest-value category:** Bikes have the highest return rate (**3.1%** vs 2.2% overall, 2.0% for accessories). A one-point reduction in bike returns protects more revenue than eliminating accessory returns entirely.
- **Business-model shift in Aug 2021:** Monthly orders jumped ~5x (≈300 → ≈1,550) while average order value fell from ~$1.7k to ~$0.8k as accessories and clothing entered the basket. Revenue growth after this point is volume-led, not price-led.
- **Two markets carry the business:** United States (31.9%) and Australia (29.8%) account for ~62% of revenue.
- **Healthy unit economics:** 42% gross margin overall.

> These numbers are calculated from the model. Revenue = quantity × current list price (see [Assumptions](#assumptions--limitations)).

## Report pages

| Page | Purpose | Highlights |
|------|---------|-----------|
| **Executive Dashboard** | One-screen health check | KPI cards (Revenue, Profit, Orders, Return Rate), MoM KPI visuals, revenue trend with date drill-down, top-products table |
| **Customer Detail** | Customer value and segmentation | Unique customers, avg revenue per customer, tie-aware "top customer" card, orders by income level and occupation |
| **Product Detail** | Product-level target tracking | Gauges vs monthly target (auto-scoped to latest month), profit/returns trends, product slicer |
| **Map** | Geographic distribution | Orders by country with continent slicer |

<details>
<summary>📸 More screenshots</summary>

![Customer Detail](docs/images/02_customer_detail.png)
![Product Detail](docs/images/03_product_detail.png)
![Map](docs/images/04_map.png)

</details>

## Data model

Star schema with two fact tables sharing conformed dimensions. The product dimension is snowflaked (product → subcategory → category) to keep the source lookups intact. All relationships are single-direction, many-to-one.

```mermaid
erDiagram
    fact_sales }o--|| dim_rolling_calendar : OrderDate
    fact_sales }o--|| dim_customers : CustomerKey
    fact_sales }o--|| dim_products : ProductKey
    fact_sales }o--|| dim_territory : TerritoryKey
    fact_returns }o--|| dim_rolling_calendar : ReturnDate
    fact_returns }o--|| dim_products : ProductKey
    fact_returns }o--|| dim_territory : TerritoryKey
    dim_products }o--|| dim_product_subcategories : SubcategoryKey
    dim_product_subcategories }o--|| dim_product_categories : CategoryKey
```

![Model view](docs/images/05_model_view.png)

| Table | Rows | Grain |
|-------|-----:|-------|
| fact_sales | 56,046 | One row per order line |
| fact_returns | 1,809 | One row per return event (date × product × territory) |
| dim_customers | 18,148 | One row per customer |
| dim_products | 293 | One row per product SKU |
| dim_rolling_calendar | 1,096 | One row per day, generated in Power Query from the min/max order date |

## Engineering decisions

- **Calendar generated, not imported.** `dim_rolling_calendar` is built in Power Query from `List.Min/List.Max(fact_sales[OrderDate])`, so it extends automatically when new sales files land. A report-level filter on `DatesWithSales` hides future dates from trend visuals.
- **Folder-based ingestion.** `fact_sales` combines every CSV in a folder, so a new monthly extract needs no model changes.
- **Explicit measure layer.** 50 measures live in a dedicated `measures_` table; visuals reference measures, not raw columns.
- **Self-adjusting targets.** Monthly targets are prior month × 1.1. Gauges use a visual-level Top-N filter so they always evaluate the latest month without a date slicer.
- **Built-in data quality checks.** `Unpriced Rows` flags sales lines with no matching price; `Date Range Check` compares calendar coverage with the latest order date.

## Assumptions & limitations

- **Revenue uses current list price** (`OrderQuantity × dim_products[Price]`). The source has no transactional price, so historical price changes and discounts are not reflected.
- **Returns cannot be attributed to customers:** `fact_returns` has no customer or order key. Customer-level return analysis would need an order-line link in the source.
- **The ×1.1 growth target is a placeholder.** In production this would come from a budget table or a What-if parameter.
- **Data is synthetic** (Maven Analytics AdventureWorks training dataset). Customer names and emails are fictitious.
