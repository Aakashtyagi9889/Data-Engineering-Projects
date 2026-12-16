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
| **Bronze** | Raw, immutable ingestion of source data as-is | `bronze.orders_raw`, `bronze.customers_raw`, `bronze.products_raw` |
| **Silver** | Deduplicated, validated, and conformed data with SCD Type 2 history | `silver.orders`, `silver.customers`, `silver.order_items` |
| **Gold** | Business-level aggregates for analytics | `gold.daily_revenue`, `gold.customer_lifetime_value`, `gold.top_products` |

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

- **customers**: customer_id, name, email, address, signup_date
- **products**: product_id, name, category, price, stock_qty
- **orders**: order_id, customer_id, order_date, status, total_amount
- **order_items**: order_item_id, order_id, product_id, quantity, unit_price

### Sample Gold Queries

```sql
-- Daily revenue trend
SELECT order_date, SUM(total_amount) AS revenue, COUNT(DISTINCT order_id) AS orders
FROM gold.daily_revenue
GROUP BY order_date
ORDER BY order_date DESC;

-- Top 10 products by revenue
SELECT product_name, SUM(quantity * unit_price) AS revenue
FROM gold.top_products
GROUP BY product_name
ORDER BY revenue DESC
LIMIT 10;

## Requirements

- Databricks Runtime 15.x+ (with Unity Catalog enabled)
- Delta Lake 3.x
- Python 3.10+

