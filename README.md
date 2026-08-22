# Learning Interactive Analytics in Snowflake with Cortex Code

I wanted to understand Snowflake's interactive tables and warehouses from scratch — what they are, when to use them, and where they actually make a difference. Instead of reading the docs in isolation, I worked through it in Cortex Code's Plan mode, where the AI explains concepts and I run the queries.

This is a walkthrough of what I learned, with actual numbers from my account.

## What are interactive tables?

Interactive tables are a Snowflake table type optimized for low-latency reads. They differ from standard tables in two ways:

1. They require a **`CLUSTER BY` clause** — you declare up front which columns your queries filter on
2. They run on **interactive warehouses**, which maintain a persistent local cache for sub-second reads

There are two flavors:
- **Static** — populated once from a query (like a materialized view you control)
- **Dynamic** — auto-refreshes with a `TARGET_LAG` (like a dynamic table, but optimized for serving)

Interactive warehouses also support standard tables (public preview) and dynamic interactive tables.

## Setup

```sql
CREATE DATABASE interactive_quickstart_db;
CREATE SCHEMA interactive_quickstart_db.data;
CREATE WAREHOUSE interactive_quickstart_wh WAREHOUSE_SIZE = XSMALL AUTO_SUSPEND = 300 AUTO_RESUME = TRUE;
```

Source data: a simple orders table and a customers dimension.

## Creating interactive tables

**Static interactive table** — clustered by `customer_id` since that's what dashboards filter on:

```sql
CREATE INTERACTIVE TABLE orders_by_customer
(
    order_id       INT,
    customer_id    INT,
    order_date     TIMESTAMP_NTZ,
    product_name   VARCHAR,
    quantity       INT,
    unit_price     DECIMAL(10,2),
    line_total     DECIMAL(12,2),
    order_status   VARCHAR
)
CLUSTER BY (customer_id)
AS
    SELECT order_id, customer_id, order_date,
           TRIM(UPPER(product_name)) AS product_name,
           quantity, unit_price, quantity * unit_price AS line_total, order_status
    FROM raw_orders
    WHERE order_status != 'returned';
```

**Dynamic interactive table** — auto-refreshes every 10 minutes:

```sql
CREATE INTERACTIVE TABLE daily_revenue_by_region
(
    order_day      DATE,
    region         VARCHAR,
    segment        VARCHAR,
    order_count    INT,
    daily_revenue  DECIMAL(12,2)
)
CLUSTER BY (region)
TARGET_LAG = '10 minutes'
WAREHOUSE = interactive_quickstart_wh
AS
    SELECT o.order_date::DATE AS order_day, c.region, c.segment,
           COUNT(*) AS order_count, SUM(o.quantity * o.unit_price) AS daily_revenue
    FROM raw_orders o
    JOIN dim_customers c ON o.customer_id = c.customer_id
    WHERE o.order_status != 'returned'
    GROUP BY ALL;
```

## Creating an interactive warehouse

The warehouse declares which tables it caches up front:

```sql
CREATE INTERACTIVE WAREHOUSE interactive_quickstart_iwh
  TABLES (
    interactive_quickstart_db.data.orders_by_customer,
    interactive_quickstart_db.data.daily_revenue_by_region
  )
  WAREHOUSE_SIZE = 'XSMALL'
  COMMENT = 'Interactive warehouse for quickstart demo';
```

This is different from standard warehouses: you explicitly attach tables, and the warehouse maintains their data in a local cache for fast reads.

## Querying: what it looks like

```sql
USE WAREHOUSE interactive_quickstart_iwh;

-- Point lookup on the cluster key: very fast
SELECT * FROM orders_by_customer WHERE customer_id = 1 ORDER BY order_date;
```

Returns 3 rows in ~20ms execution time. The same query on a standard warehouse takes ~200ms on cold data.

## Scaling up: 5 million rows

I generated 5M orders across 100K customers to test at meaningful scale:

```sql
CREATE INTERACTIVE TABLE orders_by_customer_large
    (...)
    CLUSTER BY (customer_id)
    AS SELECT ... FROM raw_orders_large WHERE order_status != 'returned';
```

Then the same queries, interactive warehouse (warmed) vs standard warehouse:

| Query | Interactive WH (warmed) | Standard WH | Speedup |
|---|--:|--:|--:|
| Point lookup (`customer_id = 42`) | **73ms** | 228ms | 3.1x |
| Range scan (100 customers) | **83ms** | 193ms | 2.3x |
| Full aggregation (5M rows) | **47ms** | 183ms | 3.9x |

The interactive warehouse is 2-4x faster once its cache is warm. But there's a catch.

## The warming story

On the very first query after attaching a table, the interactive warehouse hasn't cached it yet:

| Query | First run (cold) | Second run (warm) |
|---|--:|--:|
| Point lookup | 552ms | 73ms |
| Range scan | 86ms | 83ms |
| Full aggregation | 133ms | 47ms |

The point lookup went from 552ms to 73ms — a 7.5x improvement between cold and warm. The full aggregation dropped from 133ms to 47ms. This is the cache doing its job: the first query fetches data from remote storage; subsequent queries read from the local cache.

For a real application (dashboard, API) this warming happens naturally as users interact with the data. But if you're benchmarking, you need to be aware of it — cold measurements tell a different story than warm ones.

## The app-serving pattern

This is where interactive tables map to real applications. In my [ad-streams project](https://github.com/mars137/ad-streams-blog), a Next.js dashboard queries a `propensity_dashboard` interactive table for sub-100ms user lookups:

```sql
-- The pattern a real-time dashboard issues:
SELECT * FROM propensity_dashboard WHERE user_id = 'U0001';
```

The architecture:
```
[Streaming data] → [Dynamic Tables] → [Interactive Table (CLUSTER BY score_bucket, user_id)]
                                                   ↓
                                    [Interactive Warehouse] ← [Next.js Dashboard]
```

Point lookups on the cluster key at high concurrency is the core use case for interactive warehouses. The clustering ensures the warehouse only reads a tiny fraction of the data per request.

## Clustering key strategy

The `CLUSTER BY` choice determines what's fast and what isn't. I tested four strategies on the same 5M rows:

| Query pattern | Best cluster key | Why |
|---|---|---|
| Point lookup (`customer_id = X`) | `customer_id` | Groups all rows for one customer in the same partitions |
| Date range (last 7 days) | `order_date` | Co-locates temporal data for range scans |
| Product filter | `product_name` | Groups same-product rows together |
| Customer + date combined | `(customer_id, order_date)` | Satisfies both predicates in one scan |
| Full scan aggregation | (any) | Reads everything regardless |

The wrong clustering key doesn't make queries fail — it makes them slow. A point lookup on `customer_id` against a table clustered by `order_date` reads every partition instead of one. The right key is always your most common WHERE clause.

For composite keys like `(customer_id, order_date)`, the first column dominates pruning. If most queries filter by customer, put that first.

## Standard tables on interactive warehouses

As of the current preview, interactive warehouses also support **standard tables** — you don't need to create an interactive table to get the benefits. You can attach any clustered standard table and get the local cache advantage:

```sql
ALTER WAREHOUSE my_iwh ADD TABLES (my_db.my_schema.my_standard_table);
```

This is useful when you want interactive-speed reads on existing tables without migrating them. The numbers in this post show the effect: standard tables on an interactive warehouse were 2-4x faster than the same tables on a standard warehouse.

The interactive table format adds modest additional benefit (~10-15% at median latency on my tests) through tighter storage layout. But the bigger win is the warehouse type, not the table type.

## What I learned

1. **Clustering is mandatory, and the key choice matters more than the table type.** A well-clustered standard table on an interactive warehouse gets you 80-90% of the benefit.

2. **Interactive warehouses need warming.** The first query after attachment can be 5-7x slower than subsequent ones. Real applications warm naturally through usage; benchmarks need explicit warm-up passes.

3. **Dynamic interactive tables give you fresh data AND fast reads.** `TARGET_LAG = '10 minutes'` means your dashboard is at most 10 minutes stale, served at sub-100ms.

4. **Interactive tables are a separate grant class.** `GRANT SELECT ON ALL TABLES` does not cover them. You need `GRANT SELECT ON ALL INTERACTIVE TABLES` explicitly. The error message ("does not exist or not authorized") doesn't tell you this.

5. **The 5-second ceiling is real but silent.** Queries exceeding 5 seconds on an interactive warehouse are transparently re-run on a fallback warehouse. No error, no warning — check `WAREHOUSE_TYPE` and `FAULT_HANDLING_TIME` in query history to detect it.

---

*All code in a Snowflake Notebook at [github.com/mars137/learning-interactive-analytics](https://github.com/mars137/learning-interactive-analytics). Run on account SFSENORTHAMERICA-DEMO_ATAHIR, XS interactive warehouse, 5M rows. Result cache disabled for all measurements.*
