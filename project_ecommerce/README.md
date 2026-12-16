%md
# E-Commerce Data Engineering Project
## Overview

An end-to-end data engineering pipeline that ingests, transforms, and serves e-commerce data (customers, orders, products, and order items) for analytics and reporting. The project follows a **Medallion Architecture** (Bronze → Silver → Gold) built on Databricks with Delta Lake.

## Architecture

```
Source Systems (APIs / CSV / CDC)
        │
        ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Bronze     │───▶│   Silver    │───▶│    Gold     │
│ (Raw ingest) │    │ (Cleaned &  │    │ (Aggregated │
│             │    │  conformed) │    │  marts)     │
└─────────────┘    └─────────────┘    └─────────────┘
        │                 │                  │
        └──────── Databricks Delta Lake ─────┘
                          │
                          ▼
              Dashboards / BI / ML Models
```

## Data Layers

| Layer | Purpose | Example Tables |
|-------|---------|-----------------|
| **Bronze** | Raw, immutable ingestion of source data as-is | `ecommerce.bronze.brz_brands`, `brz_calender`, `brz_category`, `brz_customers`, `brz_order_items`, `brz_products` |
| **Silver** | Deduplicated, validated, and conformed data | `ecommerce.silver.slv_brands`, `slv_calender`, `slv_category`, `slv_customers`, `slv_order_items`, `slv_products` |
| **Gold** | Business-level aggregates for analytics | `ecommerce.gold.gld_fact_order_items`, `gld_dim_customers`, `gld_dim_date`, `gld_dim_products`, `fact_transactions_denorm` (view) |

## Key Features

- **Data quality checks** with expectations on streaming tables
- **Incremental processing** with Delta Lake Change Data Feed by using jobs 
- **Orchestration** with Databricks Workflows (scheduled + triggered jobs)
- **Unity Catalog** governance for table-level ACLs and lineage

## Project Structure

```
Data-Engineering-Projects/
├── README.md
├── Dashboard using AI.lvdash.json     # AI/BI dashboard for the gold layer
└── project_ecommerce/
    ├── 1_setup/
    │   └── New Notebook 2026-11-06 05:40:24.ipynb   # Create ecommerce catalog + bronze/silver/gold schemas
    ├── 2_medallion_processing_dim/
    │   ├── 1_dim_bronze.ipynb        # Ingest dimensions (brands, category, products, customers, date) into bronze
    │   ├── 2_dim_silver.ipynb       # Clean & conform dimensions into silver
    │   └── 3_dim_gold.ipynb         # Build gold dimension marts
    ├── 3_medallion_processing_fact/
    │   ├── 1_fact_bronze.ipynb      # Ingest order_items fact data into bronze
    │   ├── 2_fact_silver.ipynb      # Clean & conform facts into silver
    │   └── 3_fact_gold.ipynb        # Build gold fact marts
    ├── Dashboard Using AI.png       # Dashboard screenshot
    └── Jobs Image.png              # Job orchestration screenshot
```

### Core Entities

- **customers**: customer_id, phone, city, state, region, country, country_code
- **products**: product_id, sku, category_name, brand_name, color, size, material, rating_count
- **order_items** (fact): order_id, order_ts, customer_id, item_seq, product_id, quantity, unit_price, discount_pct, tax_amount, channel, coupon_code
- **brands / category**: brand_code, brand_name / category_code, category_name
- **calendar**: date_id, date, year, month_name, day_name, quarter, is_weekend 

> Note: there is no separate `orders` table — order-level fields (`order_id`, `order_ts`) live on `order_items` and surface in the gold layer as `transaction_id` / `transaction_date`.

### Sample Gold Queries

```sql
-- Daily revenue trend (view has date, order id, and amounts denormalized)
SELECT transaction_date,
       SUM(net_amount) AS revenue,
       COUNT(DISTINCT transaction_id) AS orders
FROM ecommerce.gold.fact_transactions_denorm
GROUP BY transaction_date
ORDER BY transaction_date DESC;

-- Top 10 products by revenue (join fact to product dim for names)
SELECT p.sku, p.category_name, p.brand_name,
       SUM(f.quantity * f.unit_price) AS revenue
FROM ecommerce.gold.gld_fact_order_items f
JOIN ecommerce.gold.gld_dim_products p ON f.product_id = p.product_id
GROUP BY p.sku, p.category_name, p.brand_name
ORDER BY revenue DESC
LIMIT 10;
```

## Requirements

- Databricks Runtime 15.x+ (with Unity Catalog enabled)
- Delta Lake 3.x
- Python 3.10+

