# Learning Interactive Analytics in Snowflake with Cortex Code

I kept hearing about Snowflake's interactive tables and warehouses but hadn't used them. So I sat down with Cortex Code in Plan mode, asked it to walk me through the setup, and ran the queries myself.

Here's what I found, with numbers from my account.

## What are interactive tables?

Interactive tables require a `CLUSTER BY` clause. You tell Snowflake up front which columns your queries filter on, and in return you get sub-second reads on an interactive warehouse that keeps those tables cached locally.

Two flavors:
- **Static** — populated once from a query
- **Dynamic** — auto-refreshes with a `TARGET_LAG` (fresh data, fast reads)

Interactive warehouses also work with standard tables (public preview), so you can try this without migrating anything.

## Setup

```sql
CREATE DATABASE interactive_quickstart_db;
CREATE SCHEMA interactive_quickstart_db.data;
CREATE WAREHOUSE interactive_quickstart_wh WAREHOUSE_SIZE = XSMALL AUTO_SUSPEND = 300 AUTO_RESUME = TRUE;
```

I loaded a simple orders table and a customers dimension as source data.

## Creating interactive tables

Static interactive table, clustered by `customer_id` (the column my dashboard filters on):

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

Dynamic interactive table that refreshes every 10 minutes:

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

You declare which tables it caches:

```sql
CREATE INTERACTIVE WAREHOUSE interactive_quickstart_iwh
  TABLES (
    interactive_quickstart_db.data.orders_by_customer,
    interactive_quickstart_db.data.daily_revenue_by_region
  )
  WAREHOUSE_SIZE = 'XSMALL';
```

Unlike standard warehouses, you explicitly attach tables. The warehouse keeps their data in a local cache.

## Querying

```sql
USE WAREHOUSE interactive_quickstart_iwh;

SELECT * FROM orders_by_customer WHERE customer_id = 1 ORDER BY order_date;
```

3 rows, ~20ms execution. Same query on a standard warehouse: ~200ms.

## Scaling up: 5 million rows

I generated 5M orders across 100K customers to see if the advantage holds at scale:

```sql
CREATE INTERACTIVE TABLE orders_by_customer_large
    (...)
    CLUSTER BY (customer_id)
    AS SELECT ... FROM raw_orders_large WHERE order_status != 'returned';
```

Interactive warehouse (warmed) vs standard warehouse, same XS size:

| Query | Interactive WH | Standard WH | Speedup |
|---|--:|--:|--:|
| Point lookup (`customer_id = 42`) | **73ms** | 228ms | 3.1x |
| Range scan (100 customers) | **83ms** | 193ms | 2.3x |
| Full aggregation (5M rows) | **47ms** | 183ms | 3.9x |

2-4x faster across the board. But the cache needs warming first.

## Warming matters

The first query after attaching a table hits remote storage. The second one reads from the local cache:

| Query | Cold (first run) | Warm (second run) |
|---|--:|--:|
| Point lookup | 552ms | 73ms |
| Range scan | 86ms | 83ms |
| Full aggregation | 133ms | 47ms |

The point lookup went from 552ms to 73ms. That's the cache working. In a real dashboard, warming happens naturally as users query the data. In a benchmark, you need warm-up passes or your numbers tell the wrong story.

## The real-world pattern: serving a live dashboard

I built this pattern in a separate project ([ad-streams](https://github.com/mars137/ad-streams-blog)): a Next.js dashboard querying an interactive table for sub-100ms user lookups.

```sql
SELECT * FROM propensity_dashboard WHERE user_id = 'U0001';
```

The architecture looks like:
```
[Streaming data] --> [Dynamic Tables] --> [Interactive Table (CLUSTER BY score_bucket, user_id)]
                                                       |
                                        [Interactive Warehouse] <-- [Next.js Dashboard]
```

Point lookups on the cluster key, many users hitting it at once. That's what interactive warehouses are built for.

## Picking the right clustering key

The `CLUSTER BY` choice determines what's fast. I tested four strategies on the same 5M rows:

| Query pattern | Best cluster key | Why |
|---|---|---|
| Point lookup (`customer_id = X`) | `customer_id` | All rows for one customer sit in the same partitions |
| Date range (last 7 days) | `order_date` | Temporal data co-located for range scans |
| Product filter | `product_name` | Same-product rows grouped together |
| Customer + date together | `(customer_id, order_date)` | Both predicates satisfied in one scan |
| Full table aggregation | doesn't matter | Reads everything regardless |

The wrong key doesn't break anything. It just makes your fast path slow. A point lookup by `customer_id` against a table clustered by `order_date` reads every partition instead of one.

For composite keys, the first column dominates. If most queries filter by customer, put that first.

## You can use standard tables too

Interactive warehouses support standard tables (public preview). No need to migrate:

```sql
ALTER WAREHOUSE my_iwh ADD TABLES (my_db.my_schema.my_standard_table);
```

The numbers above show the effect: standard tables on an interactive warehouse were 2-4x faster than the same tables on a standard warehouse. The interactive table format adds maybe 10-15% on top through tighter storage layout. The warehouse type is the bigger win.

## Three things worth knowing

1. **The clustering key matters more than the table type.** A well-clustered standard table on an interactive warehouse gets you most of the benefit.

2. **Warming is real.** First query after attach can be 5-7x slower. Dashboards warm naturally; benchmarks need explicit passes.

3. **Dynamic interactive tables do both.** `TARGET_LAG = '10 minutes'` means your data is at most 10 minutes stale and still served at sub-100ms.

---

*Code: [github.com/mars137/learning-interactive-analytics](https://github.com/mars137/learning-interactive-analytics). Snowflake Notebook included. XS interactive warehouse, 5M rows, result cache disabled.*
