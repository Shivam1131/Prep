# Java Interview Answers

**Category 32: Data Engineering & Analytics (20 Questions)**

# Questions

This set has **20 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic questions

**Q1.** How do batch processing and near-real-time processing differ, and how would you choose between them for an analytics requirement?

**Q2.** What is columnar storage, and why is it useful for analytical queries?

**Q3.** What is data freshness, and how would you define a freshness objective for a dataset or dashboard?

**Q4.** What are data contracts, and how do they define expectations between data producers and consumers?

**Q5.** What is data lineage, and how can it help investigate incorrect or delayed analytics results?

## Intermediate questions

**Q6.** How would you design a data warehouse for an online retailer, including the main facts, dimensions, and reporting needs?

**Q7.** As the first data engineer on a project, which data layers and schemas would you establish, and why?

**Q8.** How would you create a shared source of business metrics so individual dashboards do not duplicate or reinterpret business logic?

**Q9.** Write SQL to calculate D1, D7, and D30 user retention, explicitly defining cohorts and return windows and avoiding duplicate user counts.

**Q10.** How would you make analytical SQL results deterministic when values are tied and the input order is unstable?

**Q11.** How would you compute rolling order counts per minute, including window boundaries and late-arriving events?

**Q12.** Why do exact counts become expensive at scale, and when would approximate results be acceptable?

**Q13.** How would you implement and validate data contracts so upstream changes cannot silently break downstream pipelines?

## Advanced and scenario-based questions

**Q14.** A query becomes slower after adding a filter in a distributed query engine. How would you investigate changes in its execution plan and data movement?

**Q15.** A query over columnar data scans much more data than expected despite having predicates. What would you investigate about pruning, data layout, and filter execution?

**Q16.** What is write amplification in data lakes or warehouses, and how would you reduce it in tables with frequent merges?

**Q17.** Compaction improves read performance but delays fresh data availability. How would you balance these competing requirements?

**Q18.** How would you design a unified batch and near-real-time analytics system without duplicating business logic?

**Q19.** How would you build a replay-safe ingestion pipeline that handles duplicate records, watermarks, late arrivals, and historical reprocessing?

**Q20.** How would you design data observability covering freshness objectives, anomaly checks, lineage, and incident triage while controlling platform costs?

---

# Part 1: Basic Questions

Versions used in this file: **Apache Kafka 4.x**, **Apache Flink 2.x**, **Apache Spark 4.x** (including Structured Streaming), open table formats **Apache Iceberg 1.x** and **Delta Lake**, query engines **Trino** and cloud warehouses (**Snowflake**, **BigQuery**, **Redshift**), **dbt** for SQL transformations, **Airflow/Dagster** for orchestration, and **OpenLineage** for lineage. SQL examples use PostgreSQL/ANSI-style syntax unless stated. Running example: an online retailer (orders, payments, customers, products, web/app events).

## Q1. How do batch processing and near-real-time processing differ, and how would you choose between them for an analytics requirement?

### Meaning

- **Batch processing** collects data over a period and processes it **in chunks on a schedule** (hourly, nightly). Example: a nightly Spark/dbt job builds yesterday's sales tables.
- **Near-real-time (streaming) processing** processes events **continuously as they arrive**, with seconds-to-minutes delay. Example: Flink reads order events from Kafka and updates a "sales in the last 15 minutes" table.

| Aspect | Batch | Near-real-time |
|---|---|---|
| Latency | Minutes to hours (schedule + run time) | Seconds to minutes |
| Complexity | Lower: bounded data, simple reruns | Higher: state, event time, late data, exactly-once concerns |
| Correctness on late/corrected data | Naturally handled by reprocessing whole periods | Needs watermarks, allowed lateness, corrections |
| Cost | Efficient for large volumes (cluster runs then stops) | Always-on infrastructure |
| Reprocessing | Rerun the job for a date range | Replay from Kafka or a raw store; more care needed |
| Tooling | Spark, dbt, warehouse SQL, Airflow | Kafka, Flink, Spark Structured Streaming, Kafka Streams, streaming ingestion into warehouses |

### How to choose

Ask **what decision depends on the data and how quickly it must be made**:

| Requirement | Choice |
|---|---|
| Finance reports, monthly KPIs, model training | Batch |
| Daily marketing dashboards | Batch (maybe hourly micro-batch) |
| Fraud detection, stock availability, live operations dashboards during a sale | Near-real-time |
| "Real-time" asked but users look at it twice a day | Hourly batch; agree on a freshness objective (Q3) |

Also consider: cost, team skills, source system capabilities (CDC available?), and correctness requirements. A common pattern is near-real-time for **operational, approximate** views and batch for **final, reconciled** numbers, using the same business logic (Q18).

## Q2. What is columnar storage, and why is it useful for analytical queries?

### Meaning

**Row storage** keeps all columns of a row together (good for transactional systems that read/write whole records). **Columnar storage** keeps all values of **one column** together (Parquet, ORC, and the internal formats of Snowflake, BigQuery, Redshift, ClickHouse).

```text
Row storage:      [1, Alice, DE, 120.00] [2, Bob, FR, 35.50] [3, Chen, DE, 80.00]
Columnar storage: order_id: [1, 2, 3]
                  customer: [Alice, Bob, Chen]
                  country:  [DE, FR, DE]
                  amount:   [120.00, 35.50, 80.00]
```

### Why it suits analytics

| Benefit | Explanation |
|---|---|
| **Read only needed columns** | `SELECT country, SUM(amount)` reads 2 columns out of 60 → far less I/O |
| **Better compression** | Similar values together compress well (dictionary, run-length, delta encoding); often 5–10× smaller |
| **Data skipping** | Files/row groups store min/max statistics per column; queries skip blocks that can't match (`WHERE order_date = '2026-12-01'`) |
| **Vectorised execution** | Engines process batches of column values with CPU-efficient (SIMD) operations |
| **Aggregations** | Scans of a few columns over billions of rows are fast |

### Trade-offs

- Slow for single-row lookups and frequent small updates (rewriting column files; see write amplification Q16).
- Writes are best done in batches (many rows per file); streaming creates many small files that need compaction (Q17).
- Benefits depend on **data layout**: sorting/clustering by common filter columns makes statistics useful (Q15).

## Q3. What is data freshness, and how would you define a freshness objective for a dataset or dashboard?

### Meaning

**Data freshness** is how **up to date** a dataset is: the time between when something happened in the real world (or in the source system) and when it is available for use in the dataset.

```text
Order placed 10:00 -> in Kafka 10:00:02 -> in warehouse table 10:20
  -> dashboard refresh 10:30
Freshness lag at 10:30 for this order = 30 minutes
```

Common measurement: `now() - max(event_time or loaded_at)` of the dataset, or the time since the last successful pipeline run that included all data up to a certain point.

### Defining a freshness objective (like an SLO)

**Step 1: Start from the use.** Who uses the dataset, for which decision, and what happens if it's late?

**Step 2: Define it precisely.**

- What is measured: event time to availability, or source extract time to availability.
- The target and percentage: "99% of days, `sales_daily` for day D is complete and available by **06:00 CET** on D+1."
- For near-real-time: "Operations dashboard data is no more than **15 minutes** behind, 99% of the time during 08:00–22:00."

**Step 3: Define completeness**, not just recency: a table updated at 06:00 but missing one region's data is not "fresh".

**Step 4: Decide the response:** alert routing, who fixes it, communication to users (a "data delayed" banner on the dashboard).

**Step 5: Review** the objective with consumers periodically.

### Example

| Dataset | Freshness objective | Measured by |
|---|---|---|
| `fct_orders` (warehouse) | Data up to 1 hour ago available, 99% of hours | `max(order_created_at)` vs now, checked every 15 min |
| Finance daily revenue | Day D complete by 06:00 on D+1, 99.5% of days | Pipeline completion marker + row count checks |
| Live stock dashboard | ≤ 2 min lag during trading hours | Lag metric from the streaming job |

Tighter objectives cost more (more frequent runs, streaming infrastructure), so agree them with the business, not by default.

## Q4. What are data contracts, and how do they define expectations between data producers and consumers?

### Meaning

A **data contract** is an explicit, versioned **agreement** between the team that **produces** data (e.g. the order service team emitting events or owning a table) and the teams that **consume** it (analytics, ML, other services). It turns implicit assumptions into something written, reviewed and **automatically checked**.

### What a contract usually defines

| Element | Example |
|---|---|
| **Schema** | Fields, types, nullability: `order_id string not null`, `amount decimal(12,2) not null`, `currency ISO-4217` |
| **Semantics** | Meaning of fields and events: "`amount` includes VAT, excludes shipping"; "`ORDER_CANCELLED` is emitted only after payment reversal" |
| **Quality rules** | Unique `order_id`, no negative amounts, `status` in an allowed set, referential rules |
| **Service levels** | Freshness (events within 5 minutes), availability, completeness |
| **Ownership and support** | Owning team, contact, on-call, escalation |
| **Change policy** | Versioning, backward compatibility rules, deprecation notice period (e.g. 60 days) |
| **Access and privacy** | Classification (PII fields), allowed uses, retention |

### Example (YAML, in the spirit of the Open Data Contract Standard)

```yaml
dataContract: orders.order_events
version: 2.1.0
owner: team-checkout
schema:
  - { name: order_id, type: string, required: true, unique: true }
  - { name: customer_id, type: string, required: true, classification: pseudonymous }
  - { name: amount, type: "decimal(12,2)", required: true, description: incl. VAT }
  - { name: currency, type: string, required: true, pattern: "^[A-Z]{3}$" }
  - { name: status, type: string, enum: [CREATED, PAID, SHIPPED, CANCELLED] }
quality:
  - rule: amount >= 0
  - rule: freshness < 5 minutes
compatibility: BACKWARD
deprecationNoticeDays: 60
```

### Why they matter

Without contracts, a producer renames a column or changes the meaning of a status and downstream dashboards break silently. With contracts, such changes are caught in the producer's CI or at the schema registry, and consumers are notified in advance (Q13).

## Q5. What is data lineage, and how can it help investigate incorrect or delayed analytics results?

### Meaning

**Data lineage** describes **where data comes from and where it goes**: which sources, jobs and transformations produced a dataset, and which downstream datasets, dashboards and models depend on it. It can be tracked at table level or **column level**.

```text
orders DB (CDC) -> raw.orders   -> stg_orders   -> fct_orders -> mart_revenue_daily
payments API    -> raw.payments -> stg_payments ---------------^         |
fx_rates file   -> raw.fx_rates -> dim_fx_rate ----------------^         v
                                                           "Revenue" dashboard
```

Lineage is collected from orchestrators and engines (OpenLineage events from Airflow, Spark, Flink, dbt), from SQL parsing, or from data catalogs (DataHub, OpenMetadata, Unity Catalog, Dataplex, Purview).

### How it helps investigations

| Situation | How lineage helps |
|---|---|
| **Wrong numbers on a dashboard** | Trace upstream: which tables and jobs feed the metric; check each step's run status, row counts, quality checks, recent code changes; find the first point where values go wrong |
| **Delayed data** | Find which upstream job or source is late (critical path) instead of checking everything |
| **Impact analysis before a change** | "If we change `stg_orders.amount`, which dashboards and models are affected?" Notify their owners |
| **Incident blast radius** | A source delivered bad data: list all downstream datasets and consumers to warn or reprocess |
| **Compliance** | Show where personal data flows; support deletion requests and audits |
| **Root-cause with column lineage** | Only the `revenue_eur` column is wrong → it depends on `dim_fx_rate`; the FX file was loaded with yesterday's rates |

### Example

The revenue dashboard showed a 12% drop for Germany. Lineage showed `mart_revenue_daily` depends on `fct_orders`, `stg_payments` and `dim_fx_rate`. Run history showed `stg_payments` finished successfully but with 40% fewer rows for DE: the payments CDC connector had stopped for one partition. Fixing the connector and reprocessing two days restored the numbers; lineage also showed which other dashboards to annotate during the incident.

# Part 2: Intermediate Questions

## Q6. How would you design a data warehouse for an online retailer, including the main facts, dimensions, and reporting needs?

### Step 1: Clarify requirements

- **Business**: online retailer selling in 8 countries via web and mobile apps; marketplace sellers plus own stock.
- **Reporting needs**:
  - Sales and margin by day, product, category, country, channel, campaign.
  - Orders, average order value, conversion rate (sessions → orders), cart abandonment.
  - Returns and refunds rate by product and reason.
  - Customer metrics: new vs returning, cohorts and retention (Q9), lifetime value.
  - Inventory: stock levels, days of cover, out-of-stock rate.
  - Finance reconciliation: revenue recognised, payments, refunds per day.
- **Non-functional**: daily finance numbers final by 06:00; operational dashboards hourly; 5 years of history; GDPR (customer deletion, PII protection); self-service for analysts.

### Step 2: Estimate scale

- 300,000 orders/day × 2.5 lines → **750,000 order lines/day** → ~275 million/year, ~1.4 billion over 5 years.
- Web/app events: 50 million/day → ~18 billion/year (raw clickstream; aggregated sessions much smaller).
- Products: 2 million SKUs; customers: 15 million.
- **What this tells us:** order-line facts fit comfortably in a cloud warehouse or lakehouse with columnar storage when partitioned by date and clustered by common filters; clickstream is the largest dataset and should be kept as raw events plus aggregated session facts; dimensions are moderate but need history (SCD2) for correct reporting over time.

### Step 3: High-level design

```text
Sources: orders DB (CDC), payments PSP, returns system, product PIM, inventory/WMS,
         web/app events (Kafka), marketing platforms (API), FX rates
  -> raw/bronze (as received)  -> staging/silver (cleaned, deduped, typed)
  -> core dimensional model (star schemas)  -> marts + semantic layer -> BI tools

Star schemas (Kimball style):
                     dim_date
                        |
 dim_customer -- fct_order_line -- dim_product
                  |     |      \
          dim_channel  dim_country  dim_promotion
 Other facts: fct_payment, fct_return_line, fct_inventory_daily_snapshot,
              fct_web_session, fct_marketing_spend_daily
```

### Step 4: Deep dive

**Fact tables**

| Fact | Grain (one row per...) | Key measures | Type |
|---|---|---|---|
| `fct_order_line` | Order line | quantity, gross amount, discount, net amount, tax, cost, margin (in local currency and EUR) | Transaction |
| `fct_payment` | Payment transaction (authorise, capture, refund) | amount, fee | Transaction |
| `fct_return_line` | Returned item | quantity, refund amount, reason | Transaction |
| `fct_inventory_daily_snapshot` | Product × warehouse × day | on-hand, reserved, available | Periodic snapshot |
| `fct_web_session` | Session | page views, add-to-cart flag, order flag, duration | Transaction (aggregated from events) |
| `fct_order_fulfilment` | Order | timestamps of placed, paid, shipped, delivered; lags | Accumulating snapshot |
| `fct_marketing_spend_daily` | Campaign × day | spend, clicks, impressions | Periodic snapshot |

The **grain is defined first** and never mixed: order-line facts don't contain order-level shipping fees duplicated per line (allocate them or keep them in an order-level fact).

**Dimensions**

| Dimension | Notes |
|---|---|
| `dim_date` (and `dim_time` if needed) | Calendar, fiscal periods, holidays per country |
| `dim_customer` | **SCD type 2** for attributes used in analysis over time (segment, country); PII kept minimal or in a separate restricted table; surrogate keys |
| `dim_product` | SCD2 for category changes and price-related attributes; hierarchy (department > category > subcategory), brand, seller |
| `dim_channel` | Web, iOS, Android, marketplace |
| `dim_country` / `dim_geography` | Country, region, currency |
| `dim_promotion` / `dim_campaign` | Discount codes, campaigns |
| `dim_warehouse` | Fulfilment centres |

**Important modelling decisions**

- **Surrogate keys** in facts referencing dimension versions valid at the time of the event (SCD2 lookup by date).
- **Currency**: store local currency amounts plus EUR converted with the daily rate used by finance (`dim_fx_rate`), documented.
- **Late-arriving data**: returns months after orders; dimension rows arriving after facts ("unknown" member, later fixed).
- **Conformed dimensions** shared by all facts so reports can combine sales, returns and marketing.
- **Partitioning/clustering**: facts partitioned by date; clustered by country/product for common filters.
- **GDPR**: customer deletion handled by pseudonymous IDs in facts and deletion/anonymisation in `dim_customer`.
- **Metrics** defined once in a semantic layer (Q8): net revenue, margin, AOV, conversion, return rate.
- **Tests**: unique keys, not-null foreign keys, reconciliation of daily revenue against the payments system.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Star schema (dimensional) | Easy for analysts and BI, fast queries | Transformation effort; less flexible than raw data |
| SCD2 dimensions | Correct historical reporting | More complex joins and loads |
| Separate order-line and order-level facts | Correct grain, no double counting | More tables to understand |
| Pre-aggregated marts | Fast dashboards | Must stay consistent with base facts (generated from them) |
| One big wide table for BI | Simple to query | Duplication, harder maintenance; use only as a derived mart |

**Bottlenecks**: clickstream volume (aggregate early, keep raw in cheap storage), late returns and refunds affecting past periods (restate and communicate), consistent currency conversion, keeping metric definitions aligned with finance.

### Before/after: how an answer sounds

**Before**

> "I'd create an orders table and a customers table and build dashboards on them."

**After**

> "I'd model star schemas with clear grains: an order-line fact for sales and margin, separate facts for payments, returns, inventory snapshots and web sessions, all sharing conformed dimensions for date, customer, product, channel and country. Customer and product use SCD type 2 so history stays correct, amounts are stored in local currency and EUR with documented rates, and facts are partitioned by date and clustered by common filters. Metrics like net revenue, AOV and return rate are defined once in a semantic layer and reconciled daily with the payments system."

### Remember this

**Define the grain of every fact first, share conformed dimensions across facts, and define each business metric once.**

### Quick self-check

Why shouldn't an order-level shipping fee be stored on every order-line row?

*(Answer: Summing the fee across lines would multiply it by the number of lines, so revenue including shipping would be overstated; keep it at order grain or allocate it across lines.)*

## Q7. As the first data engineer on a project, which data layers and schemas would you establish, and why?

### Layers

| Layer (common names) | Purpose | Rules |
|---|---|---|
| **Raw / landing / bronze** | Data exactly as received from sources (CDC, files, APIs, events) | Append-only, immutable, with load metadata (`_loaded_at`, `_source_file`, `_batch_id`); keeps history for reprocessing and audit |
| **Staging / silver** | Cleaned, typed, deduplicated, renamed, one model per source table | No business logic beyond cleaning; consistent naming, time zones (UTC), currencies as delivered; PII tagged |
| **Intermediate** (optional) | Reusable joins and business logic steps | Not exposed to end users |
| **Core / marts / gold** | Business-oriented models: dimensional facts and dimensions, or domain marts (finance, marketing) | Documented, tested, owned; stable interfaces for consumers |
| **Semantic / metrics layer** | Certified metric definitions on top of marts (Q8) | Single source of truth for KPIs |
| **Sandbox / scratch** | Analyst experimentation | Not used by production dashboards; auto-cleanup |

### Schema and naming conventions

```text
raw_<source>        e.g. raw_shop_db.orders, raw_stripe.charges
stg_<source>__<entity>   stg_shop_db__orders
int_<description>   int_orders_with_payments
fct_<process>, dim_<entity> in marts: marts_core.fct_order_line, marts_core.dim_customer
mart_<domain>       mart_finance.revenue_daily
```

### Why this structure

- **Reproducibility**: raw data is kept, so any downstream model can be rebuilt after bugs or logic changes.
- **Separation of concerns**: source quirks are handled once in staging; business logic is in marts; consumers get stable models.
- **Debuggability**: compare layers to find where an error was introduced (with lineage, Q5).
- **Access control**: raw and staging layers restricted (may contain PII); marts with masked/pseudonymised data for broad use.
- **Scalability of the team**: conventions let new engineers and analysts find things.

### Also set up from day one

Version-controlled transformations (dbt), CI with tests on pull requests, an orchestrator (Airflow/Dagster), environments (dev/prod with separate schemas), data quality tests (unique, not null, relationships, freshness), documentation and lineage generation, cost monitoring, and ownership metadata.

## Q8. How would you create a shared source of business metrics so individual dashboards do not duplicate or reinterpret business logic?

### Problem

Each dashboard computes "revenue" differently (with or without VAT, cancelled orders, refunds, currency rates), so meetings argue about whose number is right.

### Solution: a governed semantic (metrics) layer

1. **Agree definitions** with business owners (finance for revenue, marketing for conversion): name, formula, filters, grain, time attribution (order date vs payment date), currency handling, owner.
2. **Implement once in code**, versioned and reviewed: dbt Semantic Layer (MetricFlow), Cube, LookML (Looker), Power BI shared semantic models, or certified warehouse views.
3. **Expose** metrics to all tools (BI dashboards, notebooks, spreadsheets, APIs) through the semantic layer's API/connectors, so tools query **metrics**, not raw tables.
4. **Certify and govern**: mark certified metrics and datasets; dashboards for official reporting must use them; changes go through review with owners.
5. **Test and reconcile**: unit tests on metric logic, reconciliation with finance systems, alerts on unexpected changes.

### Example (dbt MetricFlow-style definition)

```yaml
semantic_models:
  - name: order_lines
    model: ref('fct_order_line')
    defaults: { agg_time_dimension: order_date }
    entities:
      - { name: order_line, type: primary, expr: order_line_id }
      - { name: customer, type: foreign, expr: customer_id }
    dimensions:
      - { name: order_date, type: time, type_params: { time_granularity: day } }
      - { name: country, type: categorical }
    measures:
      - { name: net_revenue_eur, agg: sum, expr: net_amount_eur }
      - { name: orders, agg: count_distinct, expr: order_id }

metrics:
  - name: net_revenue
    label: Net revenue (EUR, excl. VAT, excl. cancelled)
    type: simple
    type_params: { measure: net_revenue_eur }
    filter: "{{ Dimension('order_line__status') }} != 'CANCELLED'"
  - name: average_order_value
    type: ratio
    type_params: { numerator: net_revenue, denominator: orders }
```

### Supporting practices

- A **metric catalogue** (business glossary) with plain-language definitions and owners.
- Dashboards show the metric definition/tooltips and a "certified" badge.
- Deprecate duplicate metrics; monitor usage of uncertified sources for official reports.
- Changes to definitions are communicated with effective dates and, if needed, restated history.

## Q9. Write SQL to calculate D1, D7, and D30 user retention, explicitly defining cohorts and return windows and avoiding duplicate user counts.

### Understand the problem

We have:

```text
users(user_id PK, signup_at TIMESTAMP)                 -- one row per user
events(event_id, user_id, event_at TIMESTAMP, event_type)  -- many rows per user per day
```

We need, for each cohort, the percentage of users who **came back** on day 1, day 7 and day 30.

**Definitions (state them explicitly in an interview):**

- **Cohort**: users grouped by **signup date** (UTC calendar day). Day 0 = signup day.
- **Active**: the user has at least one qualifying event (`app_open`, `login`, `purchase`) on that day.
- **DN retention (exact-day definition)**: the share of the cohort who were active on **calendar day signup_date + N**.
  - Alternative "within window" (unbounded or range) definitions exist, such as active on any day 1–7. Pick one and document it.
- **Eligibility**: a cohort is only measured for DN once day N has **fully ended**; otherwise the number would be artificially low.
- **No duplicate counts**: each user counts at most **once** per cohort and per DN, no matter how many events they have.

### Approach

**Step 1:** Build the cohort table: one row per user with `cohort_date`.

**Step 2:** Reduce events to **distinct (user, activity_date)** pairs: this removes duplicates from multiple events per day.

**Step 3:** For each user, compute flags `d1`, `d7`, `d30` (1 if active on cohort_date + N, else 0) using a `LEFT JOIN` and `MAX`, so each user has exactly one row.

**Step 4:** Aggregate per cohort: cohort size = number of users; DN retention = sum of flags / cohort size, but only if day N is complete.

### Picture

```text
users                      events (many per day)               distinct activity days
U1 signup 2026-11-01       U1 11-01 09:00, 11-01 18:00         U1: 11-01, 11-02, 11-08
U2 signup 2026-11-01       U1 11-02 08:00, U1 11-08 12:00      U2: 11-01
U3 signup 2026-11-01       U2 11-01 10:00                      U3: 11-01, 11-02, 12-01
                           U3 11-02 07:00 (x3), U3 12-01

Per-user flags (cohort 2026-11-01):
user  D1 (11-02)  D7 (11-08)  D30 (12-01)
U1        1           1           0
U2        0           0           0
U3        1           0           1        <- three events on 11-02 still count once

Cohort 2026-11-01: size 3, D1 = 2/3 = 66.7%, D7 = 1/3 = 33.3%, D30 = 1/3 = 33.3%
```

### Solution (PostgreSQL)

```sql
WITH cohort AS (                                   -- Step 1: one row per user
    SELECT user_id,
           (signup_at AT TIME ZONE 'UTC')::date AS cohort_date
    FROM users
),
activity AS (                                      -- Step 2: dedupe to user-day
    SELECT DISTINCT user_id,
           (event_at AT TIME ZONE 'UTC')::date AS activity_date
    FROM events
    WHERE event_type IN ('app_open', 'login', 'purchase')
),
user_flags AS (                                    -- Step 3: one row per user
    SELECT c.cohort_date,
           c.user_id,
           MAX(CASE WHEN a.activity_date = c.cohort_date + 1  THEN 1 ELSE 0 END) AS d1,
           MAX(CASE WHEN a.activity_date = c.cohort_date + 7  THEN 1 ELSE 0 END) AS d7,
           MAX(CASE WHEN a.activity_date = c.cohort_date + 30 THEN 1 ELSE 0 END) AS d30
    FROM cohort c
    LEFT JOIN activity a
           ON a.user_id = c.user_id
          AND a.activity_date IN (c.cohort_date + 1, c.cohort_date + 7, c.cohort_date + 30)
    GROUP BY c.cohort_date, c.user_id
)
SELECT cohort_date,                                -- Step 4: aggregate per cohort
       COUNT(*) AS cohort_size,
       CASE WHEN cohort_date + 1  < CURRENT_DATE
            THEN ROUND(100.0 * SUM(d1)  / COUNT(*), 2) END AS d1_retention_pct,
       CASE WHEN cohort_date + 7  < CURRENT_DATE
            THEN ROUND(100.0 * SUM(d7)  / COUNT(*), 2) END AS d7_retention_pct,
       CASE WHEN cohort_date + 30 < CURRENT_DATE
            THEN ROUND(100.0 * SUM(d30) / COUNT(*), 2) END AS d30_retention_pct
FROM user_flags
GROUP BY cohort_date
ORDER BY cohort_date;
```

`NULL` in a DN column means "not yet measurable" (day N hasn't finished), which is different from 0%.

### Variant: "returned within the first 7 days" (days 1–7)

```sql
MAX(CASE WHEN a.activity_date BETWEEN c.cohort_date + 1 AND c.cohort_date + 7
         THEN 1 ELSE 0 END) AS returned_w7
```

(The join condition must then include the whole range.)

### Edge cases

- **Users with no events at all** still belong to their cohort (that's why it's a `LEFT JOIN` from cohort).
- **Duplicate events / multiple events per day**: removed by `DISTINCT` in `activity` and `MAX` per user.
- **Users table not available**: derive the cohort from the first event: `MIN(event_at)` per user (then day 0 is first activity).
- **Time zones**: decide UTC vs user local time; a user active at 23:30 local may fall on a different UTC day.
- **Test/bot users and deleted accounts**: exclude consistently.
- **Incomplete current days**: handled by the `< CURRENT_DATE` eligibility check.

### Complexity

- Dominated by deduplicating events: roughly O(E) work to scan and group E events (distributed hash aggregation in a warehouse), then O(U) for U users.
- Filtering events by date range (only days needed for eligible cohorts) and partition pruning on `event_at` keep scans small.

## Q10. How would you make analytical SQL results deterministic when values are tied and the input order is unstable?

### The problem

In distributed engines (and even in single databases), **row order is not guaranteed** without `ORDER BY`, and ties in ordering columns are resolved arbitrarily. Results can differ between runs:

```sql
-- "Latest order per customer": two orders with the same created_at -> random pick
SELECT * FROM (
  SELECT o.*, ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY created_at DESC) AS rn
  FROM orders o) t
WHERE rn = 1;
```

### Fixes

| Situation | Deterministic approach |
|---|---|
| **ROW_NUMBER / "first/last per group"** | Add a **unique tie-breaker** to the ORDER BY: `ORDER BY created_at DESC, order_id DESC` |
| **Top-N with LIMIT** | `ORDER BY revenue DESC, product_id` (unique key last); otherwise rows at the boundary change |
| **Ranking with ties as ties** | Use `RANK()` or `DENSE_RANK()` if tied rows should share a position, instead of `ROW_NUMBER()` |
| **FIRST_VALUE / LAST_VALUE / LAG / LEAD** | Fully ordered window with unique keys; for LAST_VALUE specify the frame `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` |
| **Window frames** | `ROWS` frames with duplicate ORDER BY values behave differently from `RANGE` frames (RANGE includes all peers); choose explicitly |
| **ANY_VALUE / arbitrary aggregates** | Replace with deterministic choices: `MIN`, `MAX`, or `MAX_BY(value, ordering_key)`/`ARG_MAX` |
| **STRING_AGG / ARRAY_AGG** | Add `ORDER BY` inside the aggregate: `STRING_AGG(sku, ',' ORDER BY sku)` |
| **Deduplication** | Define which record wins (latest `updated_at`, then highest ingestion sequence/offset) |
| **Floating-point sums** | Aggregation order changes the last digits; use `DECIMAL` for money, round consistently |
| **Sampling / random** | Use deterministic hashing (`MOD(HASH(user_id), 100) < 10`) instead of `RANDOM()` |
| **Time-dependent queries** | Pass the "as of" date as a parameter instead of using `CURRENT_DATE` inside models |

### Example

```sql
SELECT customer_id, order_id, created_at
FROM (
  SELECT o.*,
         ROW_NUMBER() OVER (PARTITION BY customer_id
                            ORDER BY created_at DESC, order_id DESC) AS rn
  FROM orders o
) t
WHERE rn = 1;
```

### Why it matters

Non-deterministic results break **reproducibility** (reruns change numbers), cause noisy diffs in CI tests and data comparisons, and create "the number changed by itself" incidents in reports. Add tests that run models twice and compare results for critical tables.

## Q11. How would you compute rolling order counts per minute, including window boundaries and late-arriving events?

### Definitions first

- **Per-minute bucket**: orders with event time in `[hh:mm:00, hh:mm+1:00)` (half-open interval: start inclusive, end exclusive, so no order counts twice).
- **Rolling count**: e.g. "orders in the last 5 minutes" evaluated at each minute = sum of the current minute and the 4 previous minute buckets.
- **Event time** (when the order was placed) vs **processing time** (when we received it). Use event time for business meaning.

### Batch SQL (PostgreSQL), including empty minutes

```sql
WITH bounds AS (
    SELECT TIMESTAMP '2026-12-14 10:00' AS start_min,    -- first minute to report
           TIMESTAMP '2026-12-14 11:00' AS end_min       -- exclusive
),
minutes AS (            -- every minute, even with no orders, plus 4 minutes of history
    SELECT generate_series(start_min - INTERVAL '4 minutes',
                           end_min - INTERVAL '1 minute',
                           INTERVAL '1 minute') AS minute_start
    FROM bounds
),
per_minute AS (
    SELECT date_trunc('minute', created_at) AS minute_start,
           COUNT(DISTINCT order_id) AS orders
    FROM orders, bounds
    WHERE created_at >= start_min - INTERVAL '4 minutes'
      AND created_at <  end_min                          -- half-open range
    GROUP BY 1
),
rolling AS (
    SELECT m.minute_start,
           COALESCE(p.orders, 0) AS orders_this_minute,
           SUM(COALESCE(p.orders, 0)) OVER (ORDER BY m.minute_start
                                            ROWS BETWEEN 4 PRECEDING AND CURRENT ROW)
               AS orders_last_5_min
    FROM minutes m
    LEFT JOIN per_minute p USING (minute_start)
)
SELECT r.*
FROM rolling r, bounds b
WHERE r.minute_start >= b.start_min                      -- hide the history minutes
ORDER BY r.minute_start;
```

Notes:

- Filling empty minutes matters: without it, `ROWS BETWEEN 4 PRECEDING` would reach back further than 5 minutes when some minutes have no orders. Engines that support interval frames can use `RANGE BETWEEN INTERVAL '4 minutes' PRECEDING AND CURRENT ROW` instead.
- The 4 extra history minutes make the first reported windows (10:00 to 10:03) complete.
- `COUNT(DISTINCT order_id)` prevents retried or duplicated records from being counted twice.

### Picture: rolling 5-minute window

```text
minute   10:00 10:01 10:02 10:03 10:04 10:05 10:06
orders     3     0     5     2     4     1     0
window at 10:04 = [10:00..10:04] = 3+0+5+2+4 = 14
window at 10:05 = [10:01..10:05] = 0+5+2+4+1 = 12
window at 10:06 = [10:02..10:06] = 5+2+4+1+0 = 12
```

### Late-arriving events

An order placed at 10:03:50 may arrive at 10:07 (mobile offline, retries, CDC delays).

| Approach | How |
|---|---|
| **Streaming with watermarks** (Flink, Spark Structured Streaming) | Event-time tumbling windows of 1 minute (and sliding windows for 5 minutes); a **watermark** (e.g. max event time − 2 minutes) decides when a window is final; **allowed lateness** updates results for later events; events later than that go to a side output |
| **Upserting results** | Store counts keyed by `minute_start`; late events update the row (idempotent upsert), dashboards show revised numbers |
| **Batch correction** | Recompute the last N hours periodically (e.g. hourly job overwrites the last 3 hours of minute counts) |
| **Communicate finality** | Mark minutes as "provisional" until the watermark passes, "final" afterwards |

```sql
-- Flink SQL: 1-minute tumbling windows on event time with a 2-minute watermark
CREATE TABLE orders (
  order_id STRING, created_at TIMESTAMP(3),
  WATERMARK FOR created_at AS created_at - INTERVAL '2' MINUTE
) WITH ('connector' = 'kafka', ...);

SELECT window_start, window_end, COUNT(*) AS orders
FROM TABLE(TUMBLE(TABLE orders, DESCRIPTOR(created_at), INTERVAL '1' MINUTE))
GROUP BY window_start, window_end;
```

In streaming too, deduplicate by `order_id` before counting (retries can deliver the same order twice).

## Q12. Why do exact counts become expensive at scale, and when would approximate results be acceptable?

### Why exact counts are expensive

- **`COUNT(*)`** is cheap (counters, metadata), but **`COUNT(DISTINCT x)`** must remember **every distinct value** seen to avoid counting it twice.
- In distributed engines, distinct values must be **shuffled** across the network so all copies of the same value end up on one node, then deduplicated: high memory, network and time.
- Distinct counts **don't add up**: unique users per day can't be summed into unique users per month, so every time range needs a new full computation over raw data.
- Exact percentiles (median, p99) need sorting or keeping all values.

```text
Daily unique users:  Mon 1.0M, Tue 1.1M, Wed 1.0M
Weekly unique users  != 3.1M (same users appear on several days)
  -> must be recomputed from raw events
```

### Approximate algorithms

| Algorithm | Approximates | Properties |
|---|---|---|
| **HyperLogLog (HLL)** | Count distinct | Few KB of memory per counter, ~1–2% standard error, **mergeable** (store daily sketches, merge for any range) |
| **Theta / KLL sketches (Apache DataSketches)** | Distinct counts with set operations, quantiles | Mergeable, intersections/unions |
| **t-digest / KLL** | Percentiles | Accurate tails with small memory |
| **Count-Min sketch** | Frequencies of items (top-K) | Overestimates bounded |
| **Sampling** | Any aggregate | Simple; error depends on sample size |

Warehouse functions: `APPROX_COUNT_DISTINCT`, `HLL_*` functions (BigQuery `HLL_COUNT`, Snowflake `HLL`, Trino `approx_distinct`), `APPROX_PERCENTILE`.

```sql
-- store mergeable daily sketches (BigQuery style)
CREATE TABLE daily_user_sketch AS
SELECT DATE(event_ts) AS day, HLL_COUNT.INIT(user_id) AS users_sketch
FROM events GROUP BY day;

-- unique users for any date range without rescanning events
SELECT HLL_COUNT.MERGE(users_sketch) AS approx_unique_users
FROM daily_user_sketch WHERE day BETWEEN '2026-11-01' AND '2026-11-30';
```

### When approximate is acceptable

| Acceptable | Not acceptable |
|---|---|
| Product analytics dashboards (unique visitors, trends) | Billing, invoicing, payouts |
| Interactive exploration over huge data | Financial reporting, regulatory reports |
| Monitoring and anomaly detection | Inventory counts, balances |
| Capacity planning | Anything legally or contractually binding |
| Large-number metrics where ±1% doesn't change decisions | Small segments where the relative error becomes large |

Label approximate metrics clearly in dashboards ("≈"), document the error, and keep the exact computation available for official numbers.

## Q13. How would you implement and validate data contracts so upstream changes cannot silently break downstream pipelines?

### Implementation layers

**1. Contracts as code, owned by producers**

- Contract files (schema, semantics, quality rules, SLAs, owner, compatibility policy) live in the **producer's repository** (or a central contracts repo) and are reviewed like code.
- Consumers register as dependents (catalog/lineage), so producers know who is affected.

**2. Enforce at the producer (shift left)**

- **Event streams**: schemas (Avro/Protobuf/JSON Schema) in a **schema registry** with compatibility mode (`BACKWARD`/`FULL`); producer CI checks compatibility before merge; serializers reject non-conforming events at runtime.
- **Tables/CDC**: producer CI runs a contract check on database migrations (e.g. a dropped or renamed column used by the contract fails the build).
- **dbt models** that act as interfaces: **model contracts** (`contract: {enforced: true}` with column names and types) so a model build fails if its output shape changes.

```yaml
models:
  - name: fct_orders
    config:
      contract: { enforced: true }
    columns:
      - name: order_id
        data_type: varchar
        constraints: [{ type: not_null }, { type: unique }]
      - name: net_amount_eur
        data_type: numeric(14,2)
```

**3. Validate data at boundaries (runtime)**

- Quality checks on ingestion and after each layer: not null, uniqueness, accepted values, ranges, referential integrity, freshness, volume anomalies (dbt tests, Soda, Great Expectations, warehouse data quality features).
- **Fail or quarantine**: bad records go to a quarantine table/DLQ with reasons; critical failures stop downstream publishing ("circuit breaker") so dashboards don't show bad data.

**4. Change management**

- **Semantic versioning**: breaking changes (remove/rename/type change, meaning change) require a new major version and a migration period where both versions are published.
- Deprecation notices with dates; automated notification to registered consumers.
- **Consumer-driven contract tests**: consumers add the expectations they rely on; producer CI runs them.

**5. Monitoring and ownership**

- Contract violations become alerts routed to the **producer** team.
- Dashboard of contract health per dataset; incident review for violations that reached consumers.

### Example flow

The checkout team wants to rename `amount` to `gross_amount`. Their PR changes the Avro schema; the registry compatibility check fails in CI (`BACKWARD` violated). They add `gross_amount` as a new field while keeping `amount` (deprecated) for 60 days, publish v2 of the contract, and the analytics team migrates `stg_orders` before `amount` is removed in v3.

# Part 3: Advanced and Scenario-Based Questions

## Q14. A query becomes slower after adding a filter in a distributed query engine. How would you investigate changes in its execution plan and data movement?

### Why a filter can make things slower (counter-intuitive but common)

| Cause | Explanation |
|---|---|
| **Join strategy changed** | The optimiser's new cardinality estimate switches from a **broadcast join** (small table sent to all nodes) to a **shuffle/partitioned join** (both sides redistributed), or the reverse with a too-large broadcast that spills or runs out of memory |
| **Join order changed** | A different join order produces large intermediate results |
| **Wrong estimates** | Missing or stale statistics make the optimiser think the filter is very selective (or not) |
| **Filter not pushed down** | Expression on a column (`CAST`, function, UDF, type mismatch) prevents pushdown to the scan, partition pruning or dynamic filtering, so more data is read and the filter applies late |
| **Dynamic filtering lost** | Plan change disables runtime filters that previously pruned the fact table using the dimension side |
| **Data skew** | Filtering leaves most rows on few keys (e.g. one big customer), so one task does most of the work |
| **Parallelism reduced** | Fewer splits/partitions match; small number of tasks handle large files |
| **Expensive filter evaluation** | Regex/UDF on every row, or `OR`/`IN` lists with thousands of values |
| **Caching/materialisation differences** | Previously a cached result or materialised view matched; the new query doesn't |

### Investigation steps

**Step 1: Compare plans before and after.** Use `EXPLAIN` and especially `EXPLAIN ANALYZE` (Trino, Spark `explain("formatted")` and the Spark UI SQL tab, Snowflake Query Profile, BigQuery execution details).

```sql
EXPLAIN ANALYZE
SELECT c.segment, SUM(o.net_amount)
FROM fct_order_line o JOIN dim_customer c ON o.customer_key = c.customer_key
WHERE c.country = 'DE' AND o.order_date >= DATE '2026-11-01'
GROUP BY c.segment;
```

**Step 2: Look at data movement and work per stage.**

- Join distribution type (broadcast/replicated vs partitioned/hash), exchange (shuffle) sizes, bytes and rows read per table, rows after each operator.
- **Estimated vs actual rows**: big differences reveal bad statistics.
- Stage/task durations: skew shows as one task much slower than others; spills to disk show memory pressure.

**Step 3: Check pushdown and pruning.**

- Is the new predicate in the table scan (`dynamicFilter`, `PushedFilters` in Spark)? Are partitions/files pruned?
- Rewrite non-sargable filters: `WHERE CAST(order_ts AS DATE) = ...` → `WHERE order_ts >= ... AND order_ts < ...`; match types (string vs number).

**Step 4: Fix.**

- Update statistics (`ANALYZE`, `COMPUTE STATISTICS`); enable cost-based optimisation and adaptive query execution (Spark AQE handles skew and join switching at runtime).
- Hint or configure join distribution when the optimiser is wrong (broadcast threshold, `join_distribution_type`).
- Pre-filter in a subquery/CTE or materialise a small filtered dimension.
- Handle skew (salting, AQE skew join, separate processing for hot keys).
- Improve data layout so filters prune (partitioning, clustering, sorting, Q15).

### Example

Adding `WHERE c.country = 'DE'` made a Trino query go from 40 s to 4 minutes. The plan showed the join switched from broadcast to partitioned because stale statistics estimated 8 million German customers (actual: 900,000); the 3-billion-row fact table was now shuffled across the cluster. After `ANALYZE dim_customer`, the optimiser chose broadcast again and dynamic filtering pruned the fact scan: 25 s.

## Q15. A query over columnar data scans much more data than expected despite having predicates. What would you investigate about pruning, data layout, and filter execution?

### Levels where data can be skipped

```text
1 Partition pruning      -> skip whole partitions (directories / table partitions)
2 File pruning           -> skip files using table-format metadata (min/max per file)
3 Row-group/page pruning -> skip blocks inside Parquet/ORC (column stats, bloom filters)
4 Column pruning         -> read only referenced columns
5 Late materialisation   -> read other columns only for rows that pass filters
```

### What to investigate

| Area | Questions / typical problems |
|---|---|
| **Partition pruning** | Is the filter on the partition column? Is it wrapped in a function (`date(ts) = ...`, `CAST`) or compared with a different type, preventing pruning? Hidden partitioning (Iceberg transforms) matches only certain expressions. Time zone mismatches |
| **Partition design** | Partitioned by a column queries don't filter on; too many tiny partitions or too few huge ones |
| **Data layout / clustering** | Min/max statistics are useless if values are spread across all files (e.g. `customer_id` filter on data sorted by time): every file's range contains the value. Fix with sorting, clustering, **Z-ordering**/Hilbert curves, liquid clustering, Snowflake clustering keys |
| **Small files** | Thousands of small files: metadata overhead and poor statistics; compaction needed |
| **Large row groups** | Very large row groups reduce skipping granularity |
| **Statistics missing** | Columns without min/max stats (long strings truncated, statistics disabled for some columns); missing bloom filters for high-cardinality equality filters |
| **Filter pushdown** | Predicates with UDFs, complex expressions, `OR` across columns, `LIKE '%x%'`, nested/JSON fields, or casts aren't pushed to the scan; check the plan (`PushedFilters`, scan statistics) |
| **Column pruning** | `SELECT *` or views selecting all columns; wide structs read entirely |
| **Joins instead of filters** | Filters on a dimension that don't reach the fact table without dynamic filtering |
| **Table format metadata** | Iceberg/Delta manifests stale or not compacted; delete files/deletion vectors in merge-on-read tables adding reads |

### How to check

- Query profile: bytes scanned, partitions/files scanned vs total, rows read vs returned.
- `EXPLAIN` to see pushed predicates and partition filters.
- Table metadata: file counts and sizes per partition, column statistics (Iceberg `files` metadata table, Delta `DESCRIBE DETAIL`).

### Example

A query `WHERE customer_id = 'C-881'` on a 20 TB events table (partitioned by day) scanned 4 TB for a 30-day range. Files were written in arrival order, so every file contained a wide `customer_id` range and statistics couldn't skip anything. Rewriting with sorting by `customer_id` within each daily partition (Iceberg sort order + compaction) and adding a bloom filter cut the scan to 60 GB.

## Q16. What is write amplification in data lakes or warehouses, and how would you reduce it in tables with frequent merges?

### Meaning

**Write amplification** is when changing a small amount of data causes the system to **write much more data**. In columnar lakehouse tables with **copy-on-write** (the default in many Iceberg/Delta setups), updating one row means rewriting the **entire file** (e.g. 512 MB) that contains it.

```text
MERGE 10,000 updated rows into a 5 TB table
-> matched rows spread over 8,000 files
-> copy-on-write rewrites 8,000 files x 256 MB = 2 TB written for 10,000 rows
```

Consequences: slow and expensive merges, more storage (old snapshots until expiry), more small files and metadata, conflicts between concurrent writers, longer freshness lag.

### Ways to reduce it

| Technique | How it helps |
|---|---|
| **Merge-on-read** (Iceberg position/equality deletes, Delta deletion vectors, Hudi MOR) | Write small delete markers + new rows instead of rewriting files; readers merge at query time; compaction later rewrites in bulk |
| **Layout by merge key** | Partition/cluster/bucket the table so updated keys are concentrated in few files (e.g. bucket by `order_id`, sort by `customer_id`) |
| **Narrow the merge condition** | Add partition predicates to `MERGE ... ON` (e.g. only last 7 days of `order_date`) so the engine scans and touches fewer files |
| **Pre-filter the source** | Deduplicate the change batch and drop no-op updates (rows that didn't actually change, using hashes) |
| **Batch changes** | Merge every 15 minutes instead of every few seconds: fewer, larger rewrites |
| **Append-only + views** | Store changes as an append-only log and build the current state as a periodically compacted table or a view with `ROW_NUMBER()` dedupe |
| **Separate hot and cold data** | Frequently updated recent data in a small table/partition; old, stable data rarely touched |
| **Right file sizes** | Smaller target file size in frequently updated partitions reduces rewrite size per change |
| **Warehouse-specific features** | Micro-partition pruning with clustering (Snowflake), partitioned + clustered tables (BigQuery) |

### Example

```sql
MERGE INTO lake.orders t
USING (SELECT * FROM staged_order_changes WHERE change_hash <> prev_hash) s
ON t.order_id = s.order_id
   AND t.order_date >= DATE '2026-12-07'          -- prune to recent partitions
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;
```

With the table set to merge-on-read and bucketed by `order_id`, each 15-minute merge wrote ~2 GB instead of ~400 GB, and nightly compaction rewrote only partitions with many delete files.

## Q17. Compaction improves read performance but delays fresh data availability. How would you balance these competing requirements?

### The tension

- **Fresh data** arrives frequently in small files (streaming/micro-batches) or as delete files (merge-on-read).
- **Compaction** rewrites them into large, sorted files for fast reads, but it uses compute, can **conflict** with concurrent writes (optimistic concurrency → retries), and if done synchronously in the ingestion path it **delays** visibility of new data.

### Balancing strategies

| Strategy | Detail |
|---|---|
| **Decouple compaction from ingestion** | Ingestion commits small files immediately (data visible in seconds/minutes); compaction runs **asynchronously** as a separate job; snapshot isolation means readers see consistent data during compaction |
| **Compact older data, not the hot edge** | Compact partitions/files older than N minutes or hours; the latest partition stays write-optimised (reduces commit conflicts) |
| **Tiered compaction** | Light, frequent compaction (merge tiny files) for recent data; heavy compaction with sorting/clustering nightly for older partitions |
| **Trigger by thresholds** | Compact when a partition has > X small files or > Y% delete files, not on a fixed schedule |
| **Conflict avoidance** | Compaction targets partitions not being written; use table-format features to avoid conflicts (Iceberg rewrite with partial progress, Delta optimize on older partitions) |
| **Hybrid serving** | Real-time view for the last hour from a streaming store or the uncompacted table; historical queries on compacted data |
| **Define objectives explicitly** | Freshness SLO (e.g. 5 min) and read-performance SLO (p95 dashboard query < 5 s); tune compaction to meet both; measure file counts, query latency and data lag |
| **Writer tuning** | Larger commit intervals or writer-side buffering produce fewer small files (trade a few minutes of freshness for much less compaction) |
| **Cost control** | Schedule heavy compaction off-peak; compact only frequently queried tables |

### Example policy

```text
Ingestion (Flink -> Iceberg): commit every 2 minutes -> data visible in <= 3 minutes
Hourly job: compact partitions older than 1 hour with > 50 files (bin-pack only)
Nightly job: sort-compact yesterday's partition by customer_id; expire snapshots > 3 days
Monitor: avg file size per partition, delete-file ratio, p95 query time, ingestion lag
```

Result: freshness stays within 3 minutes, while queries over anything older than an hour read well-sized files, and the nightly sort gives good pruning for historical analysis.

## Q18. How would you design a unified batch and near-real-time analytics system without duplicating business logic?

### Step 1: Clarify requirements

- **Use cases**:
  - Near-real-time operations dashboard during sales events: orders, revenue, conversion, stock-outs per minute (≤ 2 minutes lag).
  - Batch: daily/monthly finance and management reporting, reconciled and final; historical analysis and ML features.
- **Key requirement**: the **same metric** (e.g. net revenue) must have the **same definition** in both; numbers should converge (real-time provisional, batch final).
- **Non-functional**: replay/reprocessing possible for bugs and logic changes; cost-efficient; one team of 6 data engineers to operate it.

### Step 2: Estimate scale

- Orders: 300,000/day average, peaks of 3,000/minute during promotions.
- Events: 50 million/day; peaks 20,000/s.
- History: 5 years in the lakehouse.
- **What this tells us:** volumes are moderate for modern streaming engines; the main challenge is **consistency of logic and correctness** (late data, deduplication, corrections), not raw throughput; a small team means fewer engines and one codebase for transformations are important.

### Step 3: High-level design

```text
Sources --CDC/events--> Kafka (raw topics, schema registry, data contracts)
   |                        |
   |                        +--> Flink/Spark streaming job (shared transformation library)
   |                               -> Iceberg tables (silver/gold) committed every 1-2 min
   |                               -> real-time aggregates (minute grain) -> serving store
   |                                  (or queried directly via Trino / warehouse)
   +--> raw landing in object storage (immutable, replayable)
                            |
   Batch: same transformation code run in batch mode over Iceberg/raw
          (backfills, daily final recompute of closed days) -> gold tables (final)
   Semantic layer: metric definitions used by both real-time and batch dashboards
```

### Step 4: Deep dive

**Option analysis**

| Architecture | Idea | Logic duplication |
|---|---|---|
| **Lambda** | Separate batch and speed layers merged at query time | High: two implementations of the same logic |
| **Kappa** | Everything is a stream; reprocessing = replay the log | Low, but long replays from Kafka can be costly; batch-style historical work is awkward |
| **Unified engine on a lakehouse** (chosen) | One transformation codebase executed in streaming and batch modes on open table formats | Low |

**Single source of business logic**

- Transformations written **once**, in a form both modes can run:
  - **Flink SQL / Table API** or **Spark Structured Streaming + DataFrame API**: the same SQL/DataFrame code runs as a streaming job or a bounded batch job.
  - Shared library of functions (currency conversion, status mapping, deduplication rules) with unit tests.
- **Metric definitions** in the semantic layer (Q8) are applied on the gold tables for both real-time and daily dashboards.
- Shared **dimension tables** (product, FX rates) read by both modes; in streaming, via temporal (versioned) joins on event time.

**Correctness and convergence**

- Event-time processing with watermarks; deduplication by event ID; late events update aggregates (upserts) within an allowed lateness (Q11, Q19).
- **Daily finalisation**: after a day closes and late data settles (e.g. D+1 03:00), a batch run of the same code recomputes day D from the lakehouse and overwrites the provisional results, marking them final.
- **Reconciliation checks**: real-time vs final totals per day; differences above a threshold trigger investigation (they reveal bugs or late-data problems).

**Reprocessing**

- Raw data retained in object storage (and Kafka for N days); logic changes are applied by running the batch mode over history and swapping tables (blue/green table versions or Iceberg branches/snapshots).

**Serving**

- Minute-level aggregates in a fast store (the lakehouse table queried by Trino, or a real-time OLAP store such as Druid/Pinot/ClickHouse) for sub-second dashboards; daily facts in the warehouse/lakehouse.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| One engine/codebase for both modes | No duplicated logic; consistent numbers | Engine limitations (some features differ between streaming and batch); careful testing in both modes |
| Provisional real-time + final batch | Fast and correct | Users must understand "provisional"; reconciliation effort |
| Lakehouse (Iceberg) as shared storage | One copy of data; time travel for audits/reprocessing | Compaction and small-file management (Q17) |
| Real-time OLAP serving store | Sub-second dashboards at high concurrency | Another system to operate |

**Bottlenecks**: state size in streaming jobs (deduplication windows, joins) → TTLs and RocksDB state backend; late data beyond allowed lateness → batch finalisation; small files from frequent commits → compaction.

### Before/after: how an answer sounds

**Before**

> "We'll have a Spark batch job for reports and a separate Kafka Streams app for the real-time dashboard."

**After**

> "I'd write the transformations once, in Flink or Spark SQL, and run the same code in streaming mode for minute-level provisional results and in batch mode to finalise closed days and reprocess history. Both write to Iceberg tables, metrics come from one semantic layer, and a daily reconciliation compares provisional and final totals. Event-time watermarks, deduplication and allowed lateness keep streaming numbers close to the final ones, and immutable raw data makes any reprocessing repeatable."

### Remember this

**Unify by sharing code and metric definitions, not by forcing everything into one mode: stream for speed, batch-finalise with the same logic for correctness.**

### Quick self-check

Why do real-time numbers often differ slightly from the final batch numbers?

*(Answer: Late-arriving or corrected events arrive after the streaming window closed, and duplicates or cancellations may be resolved later; the batch run sees the complete data for the day.)*

## Q19. How would you build a replay-safe ingestion pipeline that handles duplicate records, watermarks, late arrivals, and historical reprocessing?

### Step 1: Clarify requirements

- Ingest **order and payment events** from Kafka (produced by microservices via outbox/CDC) into lakehouse tables used by finance and analytics.
- Guarantees:
  - **No duplicates** in final tables even if producers retry or the pipeline restarts.
  - **No lost events**.
  - Late events (up to days late, e.g. offline mobile purchases, partner files) handled correctly.
  - **Replay** any period (bug fixes, logic changes) and get the **same results** (idempotent, deterministic).
- Freshness: ≤ 5 minutes for silver tables.

### Step 2: Estimate scale

- 1,500 events/s average, 15,000/s peak; ~130 million events/day.
- Duplicates: ~0.5% from retries; late events: ~1% more than 10 minutes late, ~0.05% more than a day late.
- Kafka retention 7 days; raw archive kept 2 years in object storage.
- **What this tells us:** deduplication state for a few hours of event IDs fits in a streaming engine with RocksDB, but day-late duplicates need a table-level check (merge on event ID); replays beyond 7 days must come from the raw archive, so the raw layer is the real source of truth.

### Step 3: High-level design

```text
Producers (outbox, idempotent producers, event_id UUID, event_time, schema registry)
  -> Kafka topics (keyed by order_id)
  -> Ingestion job A (Flink): write RAW exactly as received to Iceberg raw table
       (append-only, includes kafka partition/offset, ingestion_time) = immutable archive
  -> Processing job B (Flink): validate, dedupe, event-time watermarks
       -> MERGE/upsert into silver tables keyed by event_id / business key
       -> late events: update affected aggregates; very late -> correction path
       -> invalid records -> quarantine table (with reason)
  -> Gold aggregates (recomputed per affected partition)
Replay/backfill: batch job B' (same code) reads raw table for a time range
       -> writes to a new table version/branch -> validate -> swap
```

### Step 4: Deep dive

**Idempotency and duplicates**

- Every event carries a stable **`event_id`** generated by the producer (outbox row ID) and a **business key + version** (`order_id`, `order_version`).
- **Streaming dedupe** with keyed state: keep seen `event_id`s for a TTL (e.g. 24 hours) and drop repeats.
- **Table-level idempotency**: silver tables are written with `MERGE ... ON event_id` (or business key with "newer version wins"), so even duplicates outside the state TTL or during replays can't create double rows.

```sql
MERGE INTO silver.order_events t
USING batch_events s
ON t.event_id = s.event_id
WHEN NOT MATCHED THEN INSERT *;          -- duplicates are simply ignored

MERGE INTO silver.orders_current t
USING latest_per_order s                 -- ROW_NUMBER by order_version DESC, event_id
ON t.order_id = s.order_id
WHEN MATCHED AND s.order_version > t.order_version THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;
```

- Sink commits are tied to checkpoints (Flink two-phase commit with Iceberg), so a restart replays from the last checkpoint without duplicating committed data.

**Watermarks and late arrivals**

- Event-time processing with a watermark of `max(event_time) − 10 minutes` for minute-level aggregates.
- **Allowed lateness** (e.g. 2 hours): late events update already-emitted aggregates (upserts).
- **Very late** events (beyond allowed lateness): still stored in silver (they're facts); they're routed to a side output that marks the affected **partitions as dirty**; a correction job recomputes those gold partitions.
- Finance tables treat days as provisional until D+3, then final; later corrections are recorded as adjustments with audit trail.

**Historical reprocessing**

- The raw table is **immutable and complete** (append-only, never modified), with Kafka offsets for traceability.
- Transformations are **deterministic**: no `now()` inside logic (use event time or a run parameter), stable tie-breakers (Q10), versioned reference data (FX rates by date).
- Reprocessing writes to a separate table version (Iceberg branch or new table), runs data quality and reconciliation checks (counts and sums vs the current version), then atomically swaps. The old version stays for rollback.
- Replays are partition-scoped (`event_date BETWEEN ...`) and use partition overwrite to stay idempotent.

**Validation and quarantine**

- Schema validated against the registry; business validation (amount ≥ 0, valid currency); failures go to a quarantine table with reason, alerting and a reprocess-after-fix procedure.

**Monitoring**

Consumer lag, watermark delay, duplicate rate, late-event rate by source, quarantine counts, checkpoint duration, raw vs silver reconciliation counts per hour.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Raw immutable layer | Full replay beyond Kafka retention, audit | Storage cost |
| MERGE on event_id | Idempotent at the table level | Merge cost (write amplification, Q16) → partition-scoped merges |
| Streaming dedupe state with TTL | Cheap duplicate removal for recent events | State size; long-late duplicates need table-level check |
| Allowed lateness + correction path | Correct numbers without blocking freshness | Complexity; provisional numbers |
| Branch-and-swap reprocessing | Safe backfills, rollback | Double storage during backfill |

**Bottlenecks**: state size during traffic peaks, merge cost on large tables, backfill compute for long periods (parallelise by partition), clock problems at producers (bad event times → bounds checks).

### Before/after: how an answer sounds

**Before**

> "We read from Kafka with exactly-once enabled, so there are no duplicates."

**After**

> "Exactly-once in the engine only covers the pipeline itself; producers can still send duplicates. Every event has a producer-generated event ID, we deduplicate in streaming state for recent events and merge on event ID in the tables, so replays are idempotent. Event-time watermarks with allowed lateness keep aggregates current, and very late events mark partitions for recomputation. An immutable raw layer plus deterministic transformations lets us reprocess any period into a new table version, validate it, and swap atomically."

### Remember this

**Replay safety comes from immutable raw data, stable event IDs with idempotent writes, deterministic transformations, and explicit rules for late data.**

### Quick self-check

Why is `now()` inside a transformation dangerous for replays?

*(Answer: Re-running the same input at a different time produces different output, so reprocessed results can't be compared with or reproduce the originals; use event time or a fixed run parameter instead.)*

## Q20. How would you design data observability covering freshness objectives, anomaly checks, lineage, and incident triage while controlling platform costs?

### Step 1: Clarify requirements

- Platform: ~3,000 tables (raw, staging, marts), 400 pipelines (Airflow + dbt + Flink), 150 dashboards, several ML feature tables.
- Goals:
  - Detect late, missing, duplicated, or wrong data **before** business users do.
  - Freshness objectives for critical datasets with alerting to owners.
  - Fast root cause and impact analysis using lineage.
  - Clear incident process and communication to consumers.
- Constraint: observability must not cost more than ~5% of the data platform's compute budget.

### Step 2: Estimate scale

- 3,000 tables; if every table ran 10 full-scan checks hourly → 720,000 checks/day, many scanning large tables: **too expensive**.
- Only ~10% of tables (~300) feed critical reports or ML (tier 1); ~30% are tier 2; the rest are tier 3.
- **What this tells us:** checks must be **tiered** by importance and rely mostly on **cheap metadata** (row counts, last-modified times, partition statistics from table metadata, pipeline run events), with deep content checks only on critical tables and only on new partitions.

### Step 3: High-level design

```text
Metadata sources (cheap): orchestrator run events, OpenLineage events, warehouse
   information_schema / Iceberg metadata (row counts, file stats, last commit), query logs
Data checks (targeted): dbt tests, Soda/GX checks on new partitions of tier-1 tables
Streaming metrics: consumer lag, watermark delay

   -> observability service / tool (DataHub/OpenMetadata + checks, or a commercial platform)
        - catalog with owners, tiers, freshness SLOs
        - lineage graph (table + column)
        - anomaly detection on metrics time series (volume, nulls, distributions)
        - incident management: alert -> incident -> impact list -> status
   -> alerts routed to owning teams (Slack/PagerDuty), dashboard banners for consumers
```

### Step 4: Deep dive

**Freshness objectives**

- Every tier-1 dataset has an owner and an SLO (Q3): "`fct_orders` contains data up to 60 minutes ago, 99% of hours"; "finance daily mart complete by 06:00".
- Measured from metadata (last successful commit/partition and max event time) every 5–15 minutes, so checks cost almost nothing.
- Alerts fire based on the SLO with a **predicted miss** (e.g. upstream job still running at 05:30 with typical runtime 45 minutes) so teams act before the deadline.

**Anomaly checks (tiered)**

| Tier | Checks | Frequency |
|---|---|---|
| Tier 1 (critical) | Freshness, volume anomalies, schema changes, null rates, uniqueness, distribution drift on key columns, business rules (revenue ≥ 0, totals reconcile with source) | On each new partition/run |
| Tier 2 | Freshness, volume, schema, basic tests | Daily or per run |
| Tier 3 | Metadata-only freshness and schema changes | Daily |

- Anomaly detection uses seasonal baselines (day-of-week, holidays, promotions) to avoid alert floods; known events (sales campaigns) are annotated.
- **Circuit breakers**: if a tier-1 check fails, downstream publishing pauses (dashboards keep the last good data with a "delayed" banner) instead of showing wrong numbers.

**Lineage**

- OpenLineage emitted from Airflow, dbt, Spark and Flink; column-level lineage from dbt/SQL parsing.
- Used for: root cause (walk upstream to the first failed/anomalous node), impact (list downstream dashboards, models and owners), and alert grouping (one incident for the root, not 40 alerts for every downstream table).

**Incident triage process**

```text
1 Alert on dataset X (freshness/anomaly) -> owner on-call
2 Lineage: upstream status -> find root node (e.g. CDC connector for payments stalled)
3 Open incident: severity by tier and impacted consumers; post to #data-incidents
4 Mitigate: pause downstream publishing, banner on affected dashboards, rerun/backfill
5 Verify: checks green, reconciliation ok, banner removed
6 Post-incident: root cause, missing check added, contract/producer fixes
```

**Cost control**

- Prefer **metadata-based** checks (no table scans).
- Content checks only on **new partitions/incremental data**, with sampling for distribution checks on huge tables.
- Run checks inside existing pipeline runs (dbt tests after model builds) to reuse warm compute.
- Tiering and periodic review: remove checks that never fire or never lead to action; budget alerts on observability compute; dedicated small warehouse/cluster for checks with auto-suspend.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Tiered checks | Focus and cost control | Lower coverage for tier 3 (accepted risk) |
| Metadata-first checks | Very cheap, fast | Don't catch wrong values; need content checks for critical data |
| Anomaly detection | Finds unknown problems | False positives; needs tuning and seasonality |
| Circuit breakers | Prevent wrong numbers reaching users | Data may be delayed; needs clear communication |
| Lineage-based alert grouping | Less alert noise, faster root cause | Requires complete lineage instrumentation |

**Bottlenecks**: alert fatigue (grouping, tuning, ownership), lineage gaps from tools not emitting events (SQL parsing, manual registration), and keeping owners and SLOs up to date (part of the definition of done for new datasets).

### Before/after: how an answer sounds

**Before**

> "We'll add data quality tests to all tables and send alerts to a Slack channel."

**After**

> "I'd tier datasets by business importance, give tier-1 datasets owners and freshness SLOs measured cheaply from metadata, and run deeper anomaly and business-rule checks only on new partitions of critical tables. Lineage from OpenLineage groups alerts by root cause and lists affected dashboards and owners, circuit breakers stop bad data from being published, and incidents follow a clear triage process with banners for consumers. Metadata-first checks, incremental checking and regular pruning keep observability within a small part of the platform budget."

### Remember this

**Observe what matters most, cheaply first: metadata-based freshness and volume for everything important, deep checks for critical data, and lineage to turn many alerts into one root cause.**

### Quick self-check

Why are metadata-based checks preferred as the first layer?

*(Answer: They use information the platform already records (commit times, row counts, run events), so they detect late or missing data on thousands of tables without scanning them, keeping cost and latency low.)*
