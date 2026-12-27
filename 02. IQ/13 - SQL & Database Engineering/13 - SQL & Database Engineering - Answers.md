# Java Interview Answers

**Category 13: SQL & Database Engineering (50 Questions)**

# Questions

This set has **50 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

For SQL exercises, specify your database dialect and clarify how you handle **duplicates, ties, nulls, and ordering**.

## Basic — SQL and database fundamentals

**Q1.** How do relational and NoSQL databases differ? What kinds of requirements influence the choice?

**Q2.** What is the difference between a primary key and a unique constraint?

**Q3.** What are DDL, DML, DQL, TCL, and DCL? Give examples.

**Q4.** How do `DELETE` and `TRUNCATE` differ? Which behaviors depend on the database?

**Q5.** Explain normalization through First, Second, and Third Normal Form.

**Q6.** When would you deliberately denormalize a database? What trade-offs does this introduce?

**Q7.** How do `INNER JOIN`, `LEFT JOIN`, and `RIGHT JOIN` differ?

**Q8.** What is a self-join, and when would you use one?

**Q9.** What is the difference between `WHERE` and `HAVING`?

**Q10.** How does SQL treat `NULL` in comparisons, filtering, and aggregation?

**Q11.** How do `UNION` and `UNION ALL` differ?

**Q12.** What is a subquery, and when would you use one?

**Q13.** What is a database index? How can it help reads and affect writes?

**Q14.** How do OLTP and OLAP workloads differ?

**Q15.** What is connection pooling, and why do applications use it?

## Intermediate — query writing, indexing, and schema design

**Q16.** Write a query to inspect the tables and columns available in a database schema.

**Q17.** Write an `INNER JOIN` query combining related information from two tables.

**Q18.** Find records in one table that have no matching record in another table.

**Q19.** Use a self-join to return employees alongside their managers.

**Q20.** Count employees in each department and return only departments exceeding a specified employee count.

**Q21.** Find employees who share the same salary with at least one other employee.

**Q22.** Find the highest salary in each department and return the corresponding employees, including ties.

**Q23.** Find employees earning more than their own department’s average salary.

**Q24.** Find the nth-highest distinct salary, including a solution that does not use `LIMIT` or `TOP`.

**Q25.** Detect duplicate rows based on a specified set of business columns.

**Q26.** Remove duplicate rows while retaining one clearly defined record from each duplicate group.

**Q27.** Use conditional expressions to map values such as `A → Apple` and `B → Banana`, with explicit handling for null and unknown values.

**Q28.** Retrieve 20 users starting from the fifth row, returning only their first and last names. Ensure deterministic ordering.

**Q29.** Use `RANK()` to rank employees by salary. Explain how ties affect subsequent ranks.

**Q30.** How does HikariCP manage the borrowing and returning of database connections?

**Q31.** Would indexing every column improve performance? How would you decide which indexes are justified?

**Q32.** How does column order in a composite index affect its usefulness for different queries?

**Q33.** How would you read a query execution plan to identify expensive operations?

**Q34.** Design a relational schema for an order-management system, explaining relationships, constraints, and expected access patterns.

**Q35.** Design a database schema for a ride-sharing application, including riders, drivers, trips, and payments.

## Advanced — optimization, scaling, and production changes

**Q36.** A query takes three seconds, and the target is under 100 milliseconds. How would you investigate and optimize it?

**Q37.** A query runs quickly in development but takes ten seconds in production. What differences would you examine?

**Q38.** A query becomes slower after an index is added. What explanations would you investigate?

**Q39.** Database CPU reaches 100% after an application deployment. How would you identify the responsible workload?

**Q40.** One slow query starts degrading the entire application. How could its effects spread through database and application resources?

**Q41.** HikariCP reports that connections are unavailable even though the database is reachable. How would you investigate leaks, long-held connections, and demand?

**Q42.** How would you size and tune a connection pool? Why might increasing its size reduce overall performance?

**Q43.** A table contains millions of rows and receives frequent reads and writes. How would you evaluate its schema, indexes, and growth strategy?

**Q44.** How do table partitioning, sharding, and replication differ? What problem does each address?

**Q45.** An application writes to the primary database but immediately reads stale data from a replica. How would you address this behavior?

**Q46.** How would you implement efficient database pagination over a very large table? Compare offset-based and keyset approaches.

**Q47.** Add a new column to a table containing 300 million rows without an unacceptable interruption to service. What database-specific behavior would you verify first?

**Q48.** How would you backfill a large table while new writes continue, controlling load and supporting safe resumption after failure?

**Q49.** An application moves from MySQL or SQL Server to Oracle. What SQL, data-type, schema, and application assumptions would you review?

**Q50.** Explain a database schema and optimization decision from your project. What alternatives did you consider, and what evidence showed the chosen approach worked?

---

# Part 1: Basic — SQL and Database Fundamentals

Dialect used in this file: **PostgreSQL 16+** for the main examples, with notes for **MySQL 8**, **Oracle 19c+/23ai** and **SQL Server** where behaviour differs. For every query exercise, the answer states how it treats **duplicates, ties, NULLs and ordering**.

Sample tables used in the exercises:

```sql
CREATE TABLE department (
    id    INT PRIMARY KEY,
    name  VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE employee (
    id          INT PRIMARY KEY,
    first_name  VARCHAR(50) NOT NULL,
    last_name   VARCHAR(50) NOT NULL,
    dept_id     INT REFERENCES department(id),     -- may be NULL (not assigned yet)
    manager_id  INT REFERENCES employee(id),       -- NULL for the CEO
    salary      NUMERIC(12,2),                     -- may be NULL (not set yet)
    city        VARCHAR(50)
);
```

## Q1. How do relational and NoSQL databases differ? What kinds of requirements influence the choice?

### Comparison

| Point | Relational (PostgreSQL, MySQL, Oracle, SQL Server) | NoSQL |
|---|---|---|
| Data model | **Tables** with rows and columns, relationships through foreign keys | **Document** (MongoDB), **key-value** (Redis, DynamoDB), **wide-column** (Cassandra), **graph** (Neo4j) |
| Schema | Defined up front, enforced by the database | Flexible; often enforced by the application |
| Query language | **SQL**: joins, aggregations, ad-hoc queries | Product-specific APIs; queries designed around access patterns |
| Transactions | **ACID** across many rows and tables | Varies: often single-item/document atomicity; some offer multi-document transactions |
| Consistency | Strong by default | Often tunable; many default to eventual consistency across replicas |
| Scaling | Vertical first; reads with replicas; writes need sharding (harder) | Designed for **horizontal scaling** and partitioning |
| Strengths | Complex queries, integrity, reporting, mature tooling | Huge scale, flexible structures, very low latency key lookups, specific data shapes |

### Requirements that influence the choice

| Requirement | Points towards |
|---|---|
| Money, orders, inventory: correctness and multi-row transactions | **Relational** |
| Many relationships and ad-hoc reporting | Relational |
| Unknown or fast-changing structure per record (product catalogue attributes, CMS content) | Document DB, or PostgreSQL **JSONB** |
| Very high write volume, time-series, append-heavy, multi-region writes | Wide-column (Cassandra), time-series DBs |
| Simple key lookups at extreme scale with predictable latency | Key-value (DynamoDB, Redis) |
| Relationship traversal (social graph, fraud rings) | Graph DB |
| Team skills, operational maturity, cloud managed services | Often decides in practice |

### Lead-level view

- **Default to a relational database** unless a clear requirement says otherwise; PostgreSQL covers JSON, full-text search and geospatial needs well.
- Many systems use **polyglot persistence**: PostgreSQL as the system of record, Redis for caching, Elasticsearch for search, a data warehouse for analytics.

## Q2. What is the difference between a primary key and a unique constraint?

| Point | Primary key | Unique constraint |
|---|---|---|
| Purpose | **The** identity of a row | Prevent duplicates in an **alternate key** (business key) |
| Number per table | **One** (may span several columns) | Many |
| NULLs | **Not allowed** | Allowed. Most databases allow **multiple NULLs** (NULL ≠ NULL); **SQL Server** allows only **one NULL** in a unique constraint; PostgreSQL 15+ can say `UNIQUE NULLS NOT DISTINCT` |
| Index | Creates a unique index (clustered by default in SQL Server and MySQL InnoDB) | Creates a unique index (non-clustered) |
| Referenced by foreign keys | Usually | Can be (FKs may reference any unique key) |

### Example

```sql
CREATE TABLE customer (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,   -- surrogate identity
    email       VARCHAR(255) NOT NULL,
    national_id VARCHAR(20),
    CONSTRAINT uq_customer_email UNIQUE (email),                    -- business rule
    CONSTRAINT uq_customer_national_id UNIQUE (national_id)  -- NULL allowed
);
```

### Practical notes

- A common design: **surrogate primary key** (numeric/UUID, never changes) + **unique constraints** for natural keys (email, order number). Natural keys can change (email); surrogate keys don't.
- **Case-insensitive** uniqueness (emails): PostgreSQL `UNIQUE (lower(email))` as a unique index on an expression, or `citext`.
- Unique constraints are the database's **guarantee** against races that application checks miss (Category 14, Q45).

## Q3. What are DDL, DML, DQL, TCL, and DCL? Give examples.

| Group | Meaning | Commands | Example |
|---|---|---|---|
| **DDL** | Data **Definition**: structure | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME`, `COMMENT` | `ALTER TABLE employee ADD COLUMN email VARCHAR(255);` |
| **DML** | Data **Manipulation**: change rows | `INSERT`, `UPDATE`, `DELETE`, `MERGE` | `UPDATE employee SET salary = salary * 1.05 WHERE dept_id = 2;` |
| **DQL** | Data **Query** | `SELECT` | `SELECT first_name FROM employee WHERE city = 'Pune';` |
| **TCL** | **Transaction** Control | `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT` | `BEGIN; ... COMMIT;` |
| **DCL** | Data **Control**: permissions | `GRANT`, `REVOKE` | `GRANT SELECT ON employee TO reporting_role;` |

(Some books count `SELECT` as DML; many interviews use the five-group split above.)

### Behaviour difference worth knowing

- In **Oracle** and **MySQL**, DDL statements cause an **implicit commit**: you cannot roll back a `CREATE TABLE` or `ALTER TABLE`, and any open transaction is committed first.
- **PostgreSQL** and **SQL Server** support **transactional DDL**: `BEGIN; ALTER TABLE ...; ROLLBACK;` undoes the change. This makes migrations safer.

## Q4. How do `DELETE` and `TRUNCATE` differ? Which behaviors depend on the database?

| Point | `DELETE` | `TRUNCATE` |
|---|---|---|
| Category | DML | DDL (in most databases) |
| Removes | Rows matching an optional `WHERE` | **All rows** (no `WHERE`) |
| How | Row by row, each logged | Deallocates data pages; minimal logging |
| Speed on big tables | Slow, generates undo/redo | Very fast |
| Triggers | `ON DELETE` triggers fire | Row triggers **don't fire** |
| Foreign keys | Checked per row (cascades apply) | Usually **not allowed** if other tables reference it (PostgreSQL: `TRUNCATE ... CASCADE`) |
| Identity / auto-increment | Not reset | **Reset** in MySQL and SQL Server; PostgreSQL only with `RESTART IDENTITY`; Oracle no |
| Space | Space reused later, not released | Space released |
| Locking | Row locks | Table-level exclusive lock |

### Database-dependent behaviours

| Database | `TRUNCATE` rollback? |
|---|---|
| **PostgreSQL** | **Yes**, inside a transaction |
| **SQL Server** | **Yes**, inside an explicit transaction |
| **Oracle** | **No**: DDL, implicit commit |
| **MySQL** | **No**: implicit commit |

### Example

```sql
DELETE FROM audit_log WHERE created_at < now() - INTERVAL '90 days';   -- selective cleanup

TRUNCATE TABLE staging_import RESTART IDENTITY;   -- empty a staging table
```

For very large selective deletes, delete in **batches** (or drop old **partitions**) to avoid huge transactions and lock contention (Q44, Q48).

## Q5. Explain normalization through First, Second, and Third Normal Form.

### Starting point: an unnormalised order table

```text
order_id | customer_name | customer_city | products              | product_prices
---------+---------------+---------------+-----------------------+---------------
1        | Asha          | Pune          | Mug, Tea              | 250, 400
2        | Ravi          | Delhi         | Mug                   | 250
```

### 1NF: atomic values, no repeating groups

Each cell holds **one value**; each row is unique (has a key).

```text
order_item: order_id | product | price | customer_name | customer_city
            1        | Mug     | 250   | Asha          | Pune
            1        | Tea     | 400   | Asha          | Pune
            2        | Mug     | 250   | Ravi          | Delhi
Key: (order_id, product)
```

### 2NF: no partial dependency on part of a composite key

Every non-key column must depend on the **whole** key. Here `customer_name` depends only on `order_id`, and `price` depends only on `product`. Split:

```text
orders(order_id PK, customer_name, customer_city)
product(product PK, price)
order_item(order_id, product, quantity)   PK (order_id, product)
```

### 3NF: no transitive dependency

Non-key columns must depend **only on the key**, not on other non-key columns. `customer_city` depends on the customer, not the order. Split again:

```text
customer(customer_id PK, name, city)
orders(order_id PK, customer_id FK, order_date)
product(product_id PK, name, price)
order_item(order_id FK, product_id FK, quantity, unit_price)   PK (order_id, product_id)
```

(`unit_price` on `order_item` is **not** a 3NF violation: it records the price **at the time of purchase**, a different fact from the product's current price.)

### Why normalise

| Anomaly avoided | Example |
|---|---|
| **Update anomaly** | Asha moves city: in the flat table, many rows must be changed |
| **Insert anomaly** | Can't add a product that hasn't been ordered yet |
| **Delete anomaly** | Deleting Ravi's only order loses the fact that "Mug costs 250" |

Memory aid: every non-key column depends on "**the key (1NF), the whole key (2NF), and nothing but the key (3NF)**". BCNF tightens 3NF further for tables with overlapping candidate keys.

## Q6. When would you deliberately denormalize a database? What trade-offs does this introduce?

### When

| Situation | Denormalisation |
|---|---|
| **Read-heavy** screens that join many tables on every request | Store `customer_name` on `orders` for the order list |
| **Expensive aggregates** read often | `orders_count`, `total_spent` on `customer`; `like_count` on posts |
| **Historical accuracy** | Snapshot shipping address and prices on the order (also correct modelling) |
| **Reporting / analytics** (OLAP) | Star schema: fact table + wide dimension tables |
| **Search / read models** | Separate denormalised projection (CQRS), Elasticsearch documents |
| Sharded systems where joins across shards are impossible | Duplicate reference data into each shard |

### Trade-offs

| Benefit | Cost |
|---|---|
| Faster reads, fewer joins | **Data duplication**: more storage |
| Simpler queries | **Consistency risk**: copies can drift |
| Predictable latency | More complex **writes** (update several places) |
| | Must decide **how** copies stay in sync: same transaction, triggers, events (eventual), or scheduled rebuilds |

### How to do it safely

1. Measure first: prove the join/aggregate is the bottleneck (execution plans, latency).
2. Keep the **normalised source of truth**; treat denormalised data as **derived**.
3. Update derived data in the **same transaction** where possible, or via events with a **rebuild/reconciliation job**.
4. Consider **materialized views** (PostgreSQL `REFRESH MATERIALIZED VIEW CONCURRENTLY`, Oracle fast refresh) or indexed views (SQL Server).

## Q7. How do `INNER JOIN`, `LEFT JOIN`, and `RIGHT JOIN` differ?

### Sample data

```text
employee                                   department
id | first_name | dept_id                  id | name
1  | Asha       | 10                       10 | Engineering
2  | Ravi       | 20                       20 | Sales
3  | Meera      | NULL                     30 | Legal
```

### Results

```text
INNER JOIN (matching)     LEFT JOIN (all employees)   RIGHT JOIN (all departments)
Asha  | Engineering        Asha  | Engineering         Asha | Engineering
Ravi  | Sales              Ravi  | Sales               Ravi | Sales
                           Meera | NULL                NULL | Legal
```

```sql
SELECT e.first_name, d.name
FROM employee e
INNER JOIN department d ON d.id = e.dept_id;      -- 2 rows

SELECT e.first_name, d.name
FROM employee e
LEFT JOIN department d ON d.id = e.dept_id;       -- 3 rows; Meera with NULL

SELECT e.first_name, d.name
FROM employee e
RIGHT JOIN department d ON d.id = e.dept_id;      -- 3 rows; Legal with NULL
```

### Notes

- `RIGHT JOIN` = `LEFT JOIN` with tables swapped; most teams write only `LEFT JOIN` for readability.
- `FULL OUTER JOIN` returns both unmatched sides (not supported directly in MySQL: emulate with `UNION`).
- **Trap**: a condition on the right table in `WHERE` turns a `LEFT JOIN` into an inner join:

```sql
-- WRONG: drops employees without a department
SELECT e.first_name, d.name FROM employee e
LEFT JOIN department d ON d.id = e.dept_id
WHERE d.name <> 'Legal';

-- RIGHT: filter inside ON keeps all employees
SELECT e.first_name, d.name FROM employee e
LEFT JOIN department d ON d.id = e.dept_id AND d.name <> 'Legal';
```

- Joining on non-unique columns **multiplies rows** (one-to-many): watch totals and counts.

## Q8. What is a self-join, and when would you use one?

### Meaning

Joining a table **to itself**, using two **aliases**, to compare or relate rows within the same table.

### Typical uses

| Use | Example |
|---|---|
| **Hierarchies** | Employee and their manager (both in `employee`) — Q19 |
| **Comparing rows** | Employees earning more than their manager; products cheaper than another product in the same category |
| **Finding pairs/duplicates** | Two customers with the same email (Q21, Q25) |
| **Sequential rows** | Previous day's price vs today's (often better with `LAG()` today) |

### Example

```sql
-- Employees who earn more than their manager
SELECT e.first_name AS employee, e.salary,
       m.first_name AS manager,  m.salary AS manager_salary
FROM employee e
JOIN employee m ON m.id = e.manager_id
WHERE e.salary > m.salary;
```

```text
employee (alias e)              employee (alias m)
id | name  | mgr | salary       id | name  | salary
2  | Ravi  | 1   | 95000   -->  1  | Asha  | 90000     Ravi earns more -> returned
```

### Notes

- For **multi-level** hierarchies (all reports under a VP), use a **recursive CTE** (`WITH RECURSIVE`, Oracle `CONNECT BY` or recursive `WITH`).
- Window functions (`LAG`, `LEAD`, `AVG() OVER`) replace many old self-join patterns and are usually faster.

## Q9. What is the difference between `WHERE` and `HAVING`?

| | `WHERE` | `HAVING` |
|---|---|---|
| Filters | **Individual rows** | **Groups** (after `GROUP BY`) |
| Runs | **Before** grouping and aggregation | **After** aggregation |
| Can use aggregates (`COUNT`, `SUM`) | **No** | **Yes** |
| Effect on performance | Reduces rows early (can use indexes) | Works on already-aggregated data |

### Logical order of a query

```text
FROM / JOIN -> WHERE -> GROUP BY -> HAVING -> SELECT -> DISTINCT -> ORDER BY -> LIMIT/OFFSET
```

### Example

"Departments in Pune with more than 5 employees earning above 50,000":

```sql
SELECT dept_id, COUNT(*) AS headcount
FROM employee
WHERE city = 'Pune'               -- row filter, before grouping
  AND salary > 50000
GROUP BY dept_id
HAVING COUNT(*) > 5               -- group filter, after counting
ORDER BY headcount DESC;
```

### Common mistakes

- `WHERE COUNT(*) > 5` → error: aggregates are not allowed in `WHERE`.
- Putting row conditions in `HAVING` (`HAVING city = 'Pune'`) works in some databases only if `city` is grouped, and it filters later, so it is slower. Filter rows in `WHERE`.

## Q10. How does SQL treat `NULL` in comparisons, filtering, and aggregation?

`NULL` means **unknown / missing**, not zero and not empty string. SQL uses **three-valued logic**: TRUE, FALSE, **UNKNOWN**.

### Comparisons

| Expression | Result |
|---|---|
| `NULL = NULL` | UNKNOWN (not TRUE) |
| `salary = NULL` | UNKNOWN for every row → **returns nothing** |
| `salary IS NULL` | TRUE/FALSE: correct way |
| `NULL <> 5` | UNKNOWN |
| `NULL + 100` | NULL |
| Concatenating `'a'` with NULL (the double-pipe operator) | NULL in PostgreSQL/standard (**Oracle treats `''` as NULL** and ignores NULL when concatenating) |
| `a IS DISTINCT FROM b` | NULL-safe comparison (PostgreSQL, SQL Server 2022, standard); MySQL: `a <=> b` |

### Filtering

`WHERE` keeps rows only when the condition is **TRUE**; UNKNOWN rows are dropped.

```sql
SELECT * FROM employee WHERE city <> 'Pune';
-- Rows with city NULL are NOT returned (NULL <> 'Pune' is UNKNOWN)
SELECT * FROM employee WHERE city <> 'Pune' OR city IS NULL;   -- includes them
```

**`NOT IN` trap**:

```sql
SELECT * FROM employee WHERE dept_id NOT IN (SELECT dept_id FROM closed_dept);
-- If the subquery returns ANY NULL, the result is EMPTY.
-- Use NOT EXISTS instead (Q18).
```

### Aggregation

| Function | NULL handling |
|---|---|
| `COUNT(*)` | Counts all rows |
| `COUNT(salary)` | Counts only **non-NULL** salaries |
| `SUM`, `AVG`, `MIN`, `MAX` | **Ignore NULLs**; return NULL if all values are NULL |
| `AVG(salary)` | Average of known salaries (not dividing by all rows) |
| `GROUP BY city` | All NULLs form **one group** |

```sql
SELECT COUNT(*), COUNT(salary), AVG(salary), AVG(COALESCE(salary, 0))
FROM employee;
-- Part 2 sample data: 8 rows, 7 salaries
-- COUNT(*)=8, COUNT(salary)=7, AVG over 7 rows, AVG(COALESCE) over 8 rows
```

### Sorting

NULLs sort **last** in ascending order in PostgreSQL and Oracle, **first** in MySQL and SQL Server. Be explicit: `ORDER BY salary DESC NULLS LAST` (PostgreSQL/Oracle); in MySQL/SQL Server use `ORDER BY salary IS NULL, salary DESC` or a `CASE`.

### Unique constraints

Most databases allow multiple NULLs in a unique column; SQL Server allows one (Q2).

## Q11. How do `UNION` and `UNION ALL` differ?

| | `UNION` | `UNION ALL` |
|---|---|---|
| Duplicates | **Removed** (like `DISTINCT` over the combined result) | **Kept** |
| Cost | Extra sort or hash step to remove duplicates | Cheaper: just appends |
| Use when | You need distinct rows | Sets don't overlap, or duplicates are meaningful |

```sql
-- All cities where we have customers or suppliers (each once)
SELECT city FROM customer
UNION
SELECT city FROM supplier;

-- Combine this year's and archived orders (no overlap by design) - faster
SELECT id, total, created_at FROM orders
UNION ALL
SELECT id, total, created_at FROM orders_archive;
```

### Rules

- Same **number of columns**, compatible **types**, matched **by position** (names come from the first query).
- `ORDER BY` applies to the **whole** result and goes at the end.
- NULLs are treated as equal for duplicate removal in `UNION` (unlike `=`).
- Related: `INTERSECT` (rows in both), `EXCEPT` (Oracle before 21c: `MINUS`).

Default to `UNION ALL` unless you specifically need de-duplication.

## Q12. What is a subquery, and when would you use one?

### Meaning

A query **inside** another query. Kinds:

| Kind | Example | Notes |
|---|---|---|
| **Scalar** (one value) | `WHERE salary > (SELECT AVG(salary) FROM employee)` | Must return at most one row |
| **List / IN** | `WHERE dept_id IN (SELECT id FROM department WHERE name LIKE 'Eng%')` | Watch NULLs with `NOT IN` |
| **EXISTS** | `WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id)` | Stops at the first match |
| **Correlated** | References the outer row: `WHERE e.salary > (SELECT AVG(salary) FROM employee x WHERE x.dept_id = e.dept_id)` | Logically runs per outer row (optimisers often rewrite it as a join) |
| **Derived table** (in `FROM`) | `FROM (SELECT dept_id, AVG(salary) avg_sal FROM employee GROUP BY dept_id) d` | Like a temporary view |
| **CTE** (`WITH`) | `WITH dept_avg AS (...) SELECT ...` | Named subquery; more readable; can be recursive |

### When to use

- Filtering by an aggregate or existence check that reads naturally ("customers who have ordered").
- Breaking a complex query into readable steps (CTEs).
- Computing a value once and comparing against it.

### Subquery vs join vs window function

- **`EXISTS`** is usually the clearest and fastest for "has a related row".
- For "compare with group average", a **window function** (`AVG(salary) OVER (PARTITION BY dept_id)`) reads the table once (Q23).
- Modern optimisers transform many subqueries into joins; check the **execution plan** rather than following old rules of thumb.

## Q13. What is a database index? How can it help reads and affect writes?

### Meaning

An index is a separate, **sorted data structure** (usually a **B-tree**) that maps column values to row locations, like the index at the back of a book.

```text
Without an index on email:  read every row of 10 million (full table scan)
With a B-tree index on email:

                 [ m... ]
               /          \
        [ d... | h... ]   [ r... | w... ]
         /   |    \          ...
   leaf pages: (asha@x.com -> row 7712) (dev@x.com -> row 12) ...

  Lookup = about 3-4 page reads (log of n), then fetch the row
```

### How indexes help reads

| Query | Benefit |
|---|---|
| `WHERE email = ?` | Direct lookup instead of scan |
| `WHERE created_at BETWEEN ? AND ?` | **Range scan** over sorted entries |
| `ORDER BY created_at DESC LIMIT 20` | Read already-sorted entries; no sort |
| `JOIN ... ON o.customer_id = c.id` | Fast lookups for nested-loop joins |
| **Covering index**: all needed columns in the index | **Index-only scan**, no table access (`INCLUDE` columns in PostgreSQL/SQL Server) |

### How indexes affect writes

- Every `INSERT`, `DELETE`, and `UPDATE` of an indexed column must also **update each index**: more I/O, more WAL/redo, more locking.
- Indexes take **disk and memory** (they compete for buffer cache).
- **Page splits** and fragmentation on random keys (random UUIDv4 primary keys spread inserts across the index; time-ordered UUIDv7 avoids this).

### Other index types

| Type | Use |
|---|---|
| Hash | Equality only (PostgreSQL) |
| **GIN** | JSONB, arrays, full text (PostgreSQL) |
| GiST / SP-GiST / BRIN | Geospatial, ranges; BRIN for huge append-only tables (time order) |
| Bitmap | Low-cardinality columns in Oracle data warehouses |
| **Partial / filtered** | `WHERE status = 'PENDING'` only |
| **Expression / function-based** | `lower(email)` |

## Q14. How do OLTP and OLAP workloads differ?

| Point | OLTP (Online Transaction Processing) | OLAP (Online Analytical Processing) |
|---|---|---|
| Purpose | Run the business: place orders, transfer money | Analyse the business: sales trends, KPIs |
| Queries | **Many short** reads/writes touching few rows by key | **Few long** queries scanning **millions/billions** of rows with aggregations |
| Users | Applications, many concurrent users | Analysts, dashboards, data scientists |
| Data | Current, detailed | Historical, often aggregated |
| Schema | **Normalised** (3NF) | **Denormalised**: star/snowflake schemas, wide tables |
| Storage | **Row-oriented** | **Column-oriented**, compressed |
| Optimised for | Low latency, high concurrency, integrity (ACID) | Throughput of large scans, parallel processing |
| Examples | PostgreSQL, MySQL, Oracle, SQL Server | Snowflake, BigQuery, Redshift, ClickHouse, Databricks |

### Why separate them

Running a heavy analytical query on the OLTP database can **slow down customer transactions** (CPU, I/O, locks, buffer cache pollution). Typical architecture:

```text
OLTP DB --(CDC/ETL/ELT: Debezium, Kafka, Fivetran, batch)--> Warehouse / lakehouse
                                                            --> BI dashboards
```

Smaller systems may use a **read replica** for reporting. **HTAP** databases (TiDB, SingleStore, Oracle In-Memory, AlloyDB columnar engine) try to serve both.

## Q15. What is connection pooling, and why do applications use it?

### Problem

Opening a database connection is **expensive**: TCP + TLS handshake, authentication, server-side process/thread and memory allocation (a PostgreSQL connection is a separate OS process). That costs milliseconds to tens of milliseconds, and databases support only a **limited** number of connections.

### Solution

A **connection pool** keeps a set of **open connections** and lends them out:

```text
Request thread -> pool.getConnection()  (borrow, ~microseconds)
               -> run SQL
               -> connection.close()    (returns it to the pool, does NOT close the socket)
```

### Benefits

| Benefit | Explanation |
|---|---|
| **Speed** | No connection setup per request |
| **Protects the database** | Caps concurrent connections (e.g. 20 per app instance) |
| **Back-pressure** | When all connections are busy, callers wait (with a timeout) instead of overloading the DB |
| **Health management** | Validates connections, replaces broken ones, retires old ones (`maxLifetime`) |
| **Metrics** | Active, idle, pending connections; wait times |

### In Spring Boot

**HikariCP** is the default pool (details in Q30, Q41, Q42):

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20
      minimum-idle: 20               # fixed-size pool recommended by HikariCP
      connection-timeout: 3s         # max wait to borrow
      max-lifetime: 30m              # below DB/firewall idle limits
```

### At scale

Many app instances × pool size can exceed the database's limits (50 pods × 20 = 1,000 connections). Use **server-side poolers** (PgBouncer, RDS Proxy) and size pools deliberately (Q42).

# Part 2: Intermediate — Query Writing, Indexing, and Schema Design

### Sample data for the query exercises

Each exercise below follows the same pattern: **understand the problem → approach (steps) → picture of each step on sample data → SQL → edge cases (duplicates, ties, NULLs, ordering)**.

```text
department
id | name
10 | Engineering
20 | Sales
30 | Finance
40 | Legal

employee
id | first_name | last_name | dept_id | manager_id | salary | city
1  | Asha       | Rao       | 10      | NULL       | 150000 | Pune
2  | Ravi       | Kumar     | 10      | 1          | 95000  | Pune
3  | Meera      | Iyer      | 10      | 1          | 95000  | Mumbai
4  | John       | Dsouza    | 20      | 1          | 70000  | Delhi
5  | Sara       | Khan      | 20      | 4          | 70000  | Delhi
6  | Vikram     | Shah      | 20      | 4          | 60000  | NULL
7  | Nisha      | Patel     | NULL    | 1          | NULL   | Pune
8  | Arun       | Das       | 30      | 4          | 82000  | Kolkata
```

Note the deliberate traps: department 40 has no employees, Nisha has no department and no salary, Vikram has no city, and there are salary ties (95000 twice, 70000 twice).

## Q16. Write a query to inspect the tables and columns available in a database schema.

### Understand the problem

We want metadata: which tables exist in a schema, and each column's name, type, nullability and default. Metadata lives in the **data dictionary**.

### Approach

1. Use the **standard `INFORMATION_SCHEMA`** views where available (PostgreSQL, MySQL, SQL Server).
2. Filter to our schema and **exclude system schemas**.
3. Order by table name and column position, so the output is deterministic.
4. For Oracle, use its dictionary views (`USER_TAB_COLUMNS` / `ALL_TAB_COLUMNS`).

### Picture

```text
information_schema.tables          information_schema.columns
table_schema | table_name          table_name | column_name | position | data_type
public       | department   --->   department | id          | 1        | integer
public       | employee            department | name        | 2        | varchar
                                   employee   | id          | 1        | integer
                                   employee   | first_name  | 2        | varchar ...
```

### Solution

```sql
-- PostgreSQL / MySQL 8 / SQL Server (standard INFORMATION_SCHEMA)
SELECT t.table_name,
       c.column_name,
       c.ordinal_position,
       c.data_type,
       c.character_maximum_length,
       c.is_nullable,
       c.column_default
FROM information_schema.tables t
JOIN information_schema.columns c
  ON c.table_schema = t.table_schema
 AND c.table_name   = t.table_name
WHERE t.table_schema = 'public'           -- MySQL: = DATABASE();  SQL Server: = 'dbo'
  AND t.table_type   = 'BASE TABLE'       -- exclude views
ORDER BY t.table_name, c.ordinal_position;
```

```sql
-- Oracle: tables and columns owned by the current user
SELECT table_name, column_name, column_id, data_type, data_length, nullable, data_default
FROM user_tab_columns
ORDER BY table_name, column_id;
-- other schema: ALL_TAB_COLUMNS WHERE owner = 'SHOP'
```

### Useful extras

```sql
-- Constraints (PostgreSQL / MySQL / SQL Server)
SELECT tc.table_name, tc.constraint_name, tc.constraint_type, kcu.column_name
FROM information_schema.table_constraints tc
JOIN information_schema.key_column_usage kcu
  ON kcu.constraint_name = tc.constraint_name
 AND kcu.table_schema    = tc.table_schema
WHERE tc.table_schema = 'public'
ORDER BY tc.table_name, tc.constraint_type;

-- Indexes (PostgreSQL)
SELECT tablename, indexname, indexdef FROM pg_indexes WHERE schemaname = 'public';
```

Interactive shortcuts: `\d employee` (psql), `DESCRIBE employee` (MySQL, Oracle SQL*Plus), `sp_help 'employee'` (SQL Server).

### Edge cases

- **Case sensitivity**: PostgreSQL stores unquoted names in **lower case**, Oracle in **UPPER case**; filter with the right case.
- **Permissions**: `INFORMATION_SCHEMA` shows only objects you can access.
- **Ordering**: without `ORDER BY ordinal_position`, columns may appear in any order.

## Q17. Write an `INNER JOIN` query combining related information from two tables.

### Understand the problem

Show each employee with their department name. Only employees **that have** a department should appear (that is what "inner" means).

### Approach

1. Start from `employee` (the rows we want to list).
2. Join `department` where `department.id = employee.dept_id`.
3. Select readable columns, order deterministically.

### Picture

```text
employee (dept_id)          department (id)          result
Asha   10   ---------->     10 Engineering   ==>     Asha   Engineering
Ravi   10   ---------->     10 Engineering   ==>     Ravi   Engineering
Meera  10   ---------->     10 Engineering   ==>     Meera  Engineering
John   20   ---------->     20 Sales         ==>     John   Sales
Sara   20   ---------->     20 Sales         ==>     Sara   Sales
Vikram 20   ---------->     20 Sales         ==>     Vikram Sales
Nisha  NULL     X  (NULL matches nothing)            (dropped)
Arun   30   ---------->     30 Finance       ==>     Arun   Finance
                            40 Legal  (no employee)  (dropped)
```

### Solution

```sql
SELECT e.id,
       e.first_name,
       e.last_name,
       d.name AS department
FROM employee e
INNER JOIN department d ON d.id = e.dept_id
ORDER BY d.name, e.last_name, e.id;
```

Result: 7 rows (Nisha and Legal excluded).

### Edge cases

- **NULL foreign key** (Nisha) never matches in an inner join. Use `LEFT JOIN` if every employee must appear.
- **Duplicates**: if `department.id` were not unique, an employee would appear once per matching department row. Joining on a **primary key** avoids this.
- **Ordering**: `e.id` at the end is a **tie-breaker**, so the order is fully deterministic.
- Always use explicit `JOIN ... ON` syntax, not comma joins with conditions in `WHERE` (easy to forget a condition and create a Cartesian product).

## Q18. Find records in one table that have no matching record in another table.

### Understand the problem

Example: **departments with no employees** (an "anti-join").

### Approach

1. For each department, check whether **any** employee references it.
2. Keep departments where **no** such employee exists.
3. Prefer `NOT EXISTS` (NULL-safe) or `LEFT JOIN ... IS NULL`; avoid `NOT IN` with nullable columns.

### Picture

```text
department   EXISTS (employee with dept_id = d.id)?    keep?
10 Engineering   yes (Asha, Ravi, Meera)                no
20 Sales         yes (John, Sara, Vikram)               no
30 Finance       yes (Arun)                             no
40 Legal         no                                     YES  -> result
```

### Solution 1: `NOT EXISTS` (recommended)

```sql
SELECT d.id, d.name
FROM department d
WHERE NOT EXISTS (
    SELECT 1
    FROM employee e
    WHERE e.dept_id = d.id
)
ORDER BY d.id;
```

### Solution 2: `LEFT JOIN` + `IS NULL`

```sql
SELECT d.id, d.name
FROM department d
LEFT JOIN employee e ON e.dept_id = d.id
WHERE e.id IS NULL              -- test a NOT NULL column of the right table (its PK)
ORDER BY d.id;
```

### Why not `NOT IN`

```sql
SELECT id, name FROM department
WHERE id NOT IN (SELECT dept_id FROM employee);   -- returns NOTHING here!
```

```text
NOT IN (10, 10, 10, 20, 20, 20, NULL, 30)
40 <> 10 AND ... AND 40 <> NULL
  -> the last comparison is UNKNOWN -> the whole condition is UNKNOWN
```

Nisha's `NULL` dept_id makes `NOT IN` return no rows. Fix: `WHERE dept_id IS NOT NULL` in the subquery, or use `NOT EXISTS`.

### Edge cases and dialects

- Both recommended solutions return each department **once**, even when it would match many employees.
- Oracle and PostgreSQL also support `EXCEPT`/`MINUS` on key columns: `SELECT id FROM department EXCEPT SELECT dept_id FROM employee` (removes duplicates; NULL in the second set doesn't break it).
- Performance: an index on `employee(dept_id)` makes the existence check fast; the optimiser executes both forms as an **anti-join**.

## Q19. Use a self-join to return employees alongside their managers.

### Understand the problem

`employee.manager_id` points to another row of `employee`. Show each employee with their manager's name. The CEO (no manager) **must still appear**.

### Approach

1. Use the table twice: alias `e` for the employee, `m` for the manager.
2. Join `m.id = e.manager_id`.
3. Use a **LEFT JOIN** so employees without a manager are kept.
4. Show a readable label for the missing manager.

### Picture

```text
e (employee)                       m (manager)                 result
1 Asha    manager_id NULL   ---X   (no match, LEFT keeps row)  Asha    | (none)
2 Ravi    manager_id 1      --->   1 Asha                      Ravi    | Asha
3 Meera   manager_id 1      --->   1 Asha                      Meera   | Asha
4 John    manager_id 1      --->   1 Asha                      John    | Asha
5 Sara    manager_id 4      --->   4 John                      Sara    | John
6 Vikram  manager_id 4      --->   4 John                      Vikram  | John
7 Nisha   manager_id 1      --->   1 Asha                      Nisha   | Asha
8 Arun    manager_id 4      --->   4 John                      Arun    | John
```

### Solution

```sql
SELECT e.id,
       e.first_name || ' ' || e.last_name                 AS employee,
       COALESCE(m.first_name || ' ' || m.last_name, '(none)') AS manager
FROM employee e
LEFT JOIN employee m ON m.id = e.manager_id
ORDER BY manager NULLS FIRST, e.id;
```

Dialect notes: MySQL uses `CONCAT(e.first_name, ' ', e.last_name)` (and `||` is logical OR unless `PIPES_AS_CONCAT` is set); SQL Server uses `+` or `CONCAT`. MySQL/SQL Server don't support `NULLS FIRST`; here `COALESCE` already removed NULLs, so plain `ORDER BY manager, e.id` works.

### Extension: the full chain of command (recursive CTE)

```sql
WITH RECURSIVE chain AS (
    SELECT id, first_name, manager_id, 0 AS level
    FROM employee
    WHERE manager_id IS NULL                     -- start at the top
    UNION ALL
    SELECT e.id, e.first_name, e.manager_id, c.level + 1
    FROM employee e
    JOIN chain c ON e.manager_id = c.id
)
SELECT level, first_name FROM chain ORDER BY level, id;
-- Oracle: same CTE without the RECURSIVE keyword, or CONNECT BY PRIOR id = manager_id
```

### Edge cases

- **Inner join** would silently drop the CEO.
- **Cycles** in bad data (A manages B, B manages A) make recursive queries loop: PostgreSQL 14+ `CYCLE` clause or a depth limit.
- Name columns that are NULL would make the concatenation NULL; `CONCAT` in MySQL/SQL Server treats NULL as empty (`CONCAT_WS` too), PostgreSQL `||` does not.

## Q20. Count employees in each department and return only departments exceeding a specified employee count.

### Understand the problem

"Exceeding" means **strictly greater than** the threshold, say 2. Two decisions to state: departments with **zero** employees can never exceed a positive threshold (but they matter for "fewer than" questions), and employees **without a department** are not counted for any department.

### Approach

1. Group employees by `dept_id`.
2. Count rows per group.
3. Filter groups with `HAVING COUNT(*) > :threshold`.
4. Join department names for readability; ignore employees without a department (state this).

### Picture (threshold = 2)

```text
Step 1-2: group and count              Step 3: HAVING count > 2
dept_id | count                        dept_id | count
10      | 3   (Asha, Ravi, Meera)      10      | 3     keep
20      | 3   (John, Sara, Vikram)     20      | 3     keep
30      | 1   (Arun)                   30      | 1     drop
NULL    | 1   (Nisha)                  NULL    | 1     drop (and excluded by WHERE anyway)
```

### Solution

```sql
SELECT d.id, d.name, COUNT(*) AS employee_count
FROM employee e
JOIN department d ON d.id = e.dept_id          -- excludes employees with no department
GROUP BY d.id, d.name
HAVING COUNT(*) > :min_count                   -- e.g. 2
ORDER BY employee_count DESC, d.id;
```

Result: Engineering 3, Sales 3.

### Variant: include departments with zero employees (for thresholds like "fewer than")

```sql
SELECT d.id, d.name, COUNT(e.id) AS employee_count      -- COUNT(e.id), not COUNT(*)
FROM department d
LEFT JOIN employee e ON e.dept_id = d.id
GROUP BY d.id, d.name
HAVING COUNT(e.id) < 2
ORDER BY employee_count, d.id;
-- Finance 1, Legal 0
```

### Edge cases

- With `LEFT JOIN`, `COUNT(*)` would count Legal as **1** (the row of NULLs); `COUNT(e.id)` counts **0**.
- **Ties** in the ordering: `d.id` as tie-breaker.
- `:min_count` is a bind parameter (avoid string concatenation: SQL injection and plan cache pollution).

## Q21. Find employees who share the same salary with at least one other employee.

### Understand the problem

Return the **employee rows** (not just the salary values) whose salary appears **two or more times**. NULL salaries are "unknown", so two NULLs do **not** count as the same salary.

### Approach (window function)

1. For each employee, count how many employees have the same salary: `COUNT(*) OVER (PARTITION BY salary)`.
2. Keep rows where that count is greater than 1.
3. Exclude NULL salaries explicitly.
4. Order by salary, then id.

### Picture

```text
Step 1: count per salary partition          Step 2-3: keep count > 1, salary not NULL
id | name   | salary | same_salary_count    id | name   | salary
1  | Asha   | 150000 | 1                    2  | Ravi   | 95000
2  | Ravi   | 95000  | 2                    3  | Meera  | 95000
3  | Meera  | 95000  | 2                    4  | John   | 70000
4  | John   | 70000  | 2                    5  | Sara   | 70000
5  | Sara   | 70000  | 2
6  | Vikram | 60000  | 1
7  | Nisha  | NULL   | 1  (NULL partition)
8  | Arun   | 82000  | 1
```

### Solution 1: window function (one pass over the table)

```sql
SELECT id, first_name, last_name, salary
FROM (
    SELECT e.*,
           COUNT(*) OVER (PARTITION BY salary) AS same_salary_count
    FROM employee e
    WHERE salary IS NOT NULL
) x
WHERE same_salary_count > 1
ORDER BY salary DESC, id;
```

### Solution 2: `EXISTS` (works everywhere, also older MySQL 5.7)

```sql
SELECT e.id, e.first_name, e.last_name, e.salary
FROM employee e
WHERE EXISTS (
    SELECT 1 FROM employee o
    WHERE o.salary = e.salary          -- NULL = NULL is UNKNOWN: NULLs never match
      AND o.id <> e.id
)
ORDER BY e.salary DESC, e.id;
```

### Solution 3: grouping first

```sql
SELECT e.id, e.first_name, e.last_name, e.salary
FROM employee e
JOIN (SELECT salary FROM employee
      WHERE salary IS NOT NULL
      GROUP BY salary HAVING COUNT(*) > 1) dup
  ON dup.salary = e.salary
ORDER BY e.salary DESC, e.id;
```

### Edge cases

- **NULLs**: `PARTITION BY salary` puts NULLs together, so without the `WHERE salary IS NOT NULL` filter, two NULL salaries **would** be reported as "the same". Decide and state the rule.
- **Duplicates in the output**: each employee appears once in all three solutions (the self-join version `JOIN employee o ON o.salary = e.salary AND o.id <> e.id` would repeat employees when three share a salary; use `DISTINCT` or `EXISTS`).
- `NUMERIC` comparisons are exact; with floating types (`FLOAT`), "equal" salaries may differ slightly, another reason to store money as `NUMERIC`/`DECIMAL`.

## Q22. Find the highest salary in each department and return the corresponding employees, including ties.

### Understand the problem

For every department, return **all** employees whose salary equals that department's maximum. If two people share the top salary, **both** appear. Employees with no department or NULL salary can't be "highest".

### Approach

1. Rank employees **within each department** by salary, highest first.
2. Use `RANK()` (or `DENSE_RANK()`): tied salaries get the **same** rank 1.
3. Keep rows with rank 1.
4. Exclude NULL departments and NULL salaries.

### Picture

```text
Step 1-2: rank within department (salary DESC)
dept | name   | salary  | rnk
10   | Asha   | 150000  | 1   <- keep
10   | Ravi   | 95000   | 2
10   | Meera  | 95000   | 2
20   | John   | 70000   | 1   <- keep (tie)
20   | Sara   | 70000   | 1   <- keep (tie)
20   | Vikram | 60000   | 3
30   | Arun   | 82000   | 1   <- keep
(Nisha: dept NULL, salary NULL -> filtered out before ranking)
```

### Solution 1: window function

```sql
SELECT dept_id, department, id, first_name, last_name, salary
FROM (
    SELECT e.dept_id, d.name AS department, e.id, e.first_name, e.last_name, e.salary,
           RANK() OVER (PARTITION BY e.dept_id ORDER BY e.salary DESC) AS rnk
    FROM employee e
    JOIN department d ON d.id = e.dept_id
    WHERE e.salary IS NOT NULL
) ranked
WHERE rnk = 1
ORDER BY dept_id, id;
```

### Solution 2: compare with the group maximum

```sql
SELECT e.dept_id, e.id, e.first_name, e.last_name, e.salary
FROM employee e
JOIN (SELECT dept_id, MAX(salary) AS max_salary
      FROM employee
      WHERE dept_id IS NOT NULL
      GROUP BY dept_id) m
  ON m.dept_id = e.dept_id
 AND m.max_salary = e.salary
ORDER BY e.dept_id, e.id;
```

### Why not `ROW_NUMBER()`

`ROW_NUMBER()` gives **unique** numbers (1, 2) even for ties, so only one of John/Sara would be returned, chosen arbitrarily. Use it only when you deliberately want exactly one row per group (with a tie-breaker in `ORDER BY`).

### Edge cases

- Departments where **all** salaries are NULL: no rows (MAX is NULL; `NULL = NULL` never matches). Use a `LEFT JOIN` from `department` if every department must appear.
- **Ordering** of the output: `dept_id, id` for determinism.
- Oracle alternative: `MAX(salary) KEEP (DENSE_RANK FIRST ORDER BY ...)` for compact aggregates; PostgreSQL `DISTINCT ON (dept_id)` returns **one** row per group (not ties).

## Q23. Find employees earning more than their own department's average salary.

### Understand the problem

Compare each employee with the **average of their own department**. "More than" = strictly greater. NULL salaries are excluded from the average (SQL's `AVG` ignores them) and can't be compared.

### Approach

1. Compute the department average **next to each row** with `AVG(salary) OVER (PARTITION BY dept_id)`.
2. Keep rows where `salary > dept_avg`.
3. Show the average for clarity (rounded).

### Picture

```text
Step 1: department average per row
dept | name   | salary  | dept_avg
10   | Asha   | 150000  | 113333.33   150000 > 113333.33  -> keep
10   | Ravi   | 95000   | 113333.33
10   | Meera  | 95000   | 113333.33
20   | John   | 70000   | 66666.67    70000 > 66666.67    -> keep
20   | Sara   | 70000   | 66666.67    -> keep
20   | Vikram | 60000   | 66666.67
30   | Arun   | 82000   | 82000.00    82000 = 82000 (not more)
NULL | Nisha  | NULL    | NULL        excluded
```

### Solution 1: window function (reads the table once)

```sql
SELECT id, first_name, last_name, dept_id, salary, ROUND(dept_avg, 2) AS dept_avg
FROM (
    SELECT e.*, AVG(salary) OVER (PARTITION BY dept_id) AS dept_avg
    FROM employee e
    WHERE dept_id IS NOT NULL
) x
WHERE salary > dept_avg
ORDER BY dept_id, salary DESC, id;
```

### Solution 2: correlated subquery

```sql
SELECT e.id, e.first_name, e.last_name, e.dept_id, e.salary
FROM employee e
WHERE e.salary > (SELECT AVG(x.salary)
                  FROM employee x
                  WHERE x.dept_id = e.dept_id)
ORDER BY e.dept_id, e.salary DESC, e.id;
```

### Edge cases

- **Integer division**: if `salary` were an `INT`, some databases (SQL Server) compute `AVG` as an integer. Use `AVG(salary * 1.0)` or `CAST(... AS DECIMAL)`.
- Departments with one employee: nobody is above the average (equal).
- Treating NULL salary as 0 would change the average; only do it if the business says so (`AVG(COALESCE(salary,0))`).

## Q24. Find the nth-highest distinct salary, including a solution that does not use `LIMIT` or `TOP`.

### Understand the problem

"Distinct" means ties count once: distinct salaries are 150000, 95000, 82000, 70000, 60000, so the 2nd highest is **95000** and the 4th is **70000**. If `n` is larger than the number of distinct salaries, return **NULL** (one row) rather than an error. NULL salaries are ignored.

### Approach

1. Reduce to distinct, non-NULL salaries.
2. Order them descending and pick position `n`.
3. Without `LIMIT`: count how many distinct salaries are **greater** than each candidate; the nth highest has exactly `n - 1` above it.

### Picture (n = 3)

```text
distinct salaries DESC     DENSE_RANK     distinct salaries greater than it
150000                     1              0
95000                      2              1
82000                      3   <- n=3     2  = n-1  <- answer
70000                      4              3
60000                      5              4
```

### Solution 1: `DENSE_RANK()` (clear, standard)

```sql
SELECT MAX(salary) AS nth_highest          -- MAX: returns one row, NULL if none
FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employee
    WHERE salary IS NOT NULL
) r
WHERE rnk = :n;
```

### Solution 2: without `LIMIT`/`TOP`/window functions (correlated count)

```sql
SELECT MAX(e1.salary) AS nth_highest
FROM employee e1
WHERE e1.salary IS NOT NULL
  AND :n - 1 = (SELECT COUNT(DISTINCT e2.salary)
                FROM employee e2
                WHERE e2.salary > e1.salary);
```

For each candidate salary, the subquery counts distinct salaries above it. Simple and portable, but **O(n²)**: fine for small tables only.

### Solution 3: with `LIMIT`/`OFFSET` (for comparison)

```sql
SELECT DISTINCT salary
FROM employee
WHERE salary IS NOT NULL
ORDER BY salary DESC
-- standard: PostgreSQL, Oracle 12c+, SQL Server
OFFSET :n - 1 ROWS FETCH NEXT 1 ROW ONLY;
-- MySQL / PostgreSQL: ... ORDER BY salary DESC LIMIT 1 OFFSET :n - 1
```

Returns **no row** (not NULL) when n is too large; wrap it in a scalar subquery `SELECT (...) AS nth_highest` to get NULL.

### Special case: second highest

```sql
SELECT MAX(salary) FROM employee
WHERE salary < (SELECT MAX(salary) FROM employee);
```

### Edge cases

- `RANK()` instead of `DENSE_RANK()` would **skip** numbers after ties (1, 2, 2, 4): the "3rd" would not exist. Use `DENSE_RANK` for distinct values.
- Validate `n >= 1`.
- An index on `salary` helps solutions 1 and 3; solution 2 benefits too but stays quadratic.

## Q25. Detect duplicate rows based on a specified set of business columns.

### Understand the problem

A `customer_import` table has a technical `id`, but the **business identity** is `(email, phone)`. Emails may differ only in case or spaces. Decide whether NULL phones should count as "the same" (for de-duplication, usually **yes**: two records with the same email and no phone are duplicates).

```text
customer_import
id | email          | phone | full_name | created_at
1  | asha@x.com     | 999   | Asha Rao  | 2026-01-05
2  | ASHA@x.com     | 999   | Asha Rao  | 2026-02-10
3  | ravi@x.com     | 888   | Ravi K    | 2026-01-07
4  | asha@x.com     | 999   | Asha Rao  | 2026-03-01
5  | meera@x.com    | NULL  | Meera     | 2026-01-09
6  | meera@x.com    | NULL  | Meera I   | 2026-01-10
```

### Approach

1. **Normalise** the business columns: `lower(trim(email))`, phone as is.
2. Group by the normalised key and count.
3. To see the **actual rows**, attach the group count with a window function.

### Picture

```text
normalised key        rows      count
asha@x.com | 999      1, 2, 4   3    duplicate group
ravi@x.com | 888      3         1
meera@x.com| NULL     5, 6      2    duplicate group (GROUP BY treats NULLs as one group)
```

### Solution 1: duplicate groups

```sql
SELECT lower(trim(email)) AS email_key, phone, COUNT(*) AS copies,
       MIN(id) AS first_id, MAX(id) AS last_id
FROM customer_import
GROUP BY lower(trim(email)), phone
HAVING COUNT(*) > 1
ORDER BY copies DESC, email_key;
```

### Solution 2: every duplicate row, with its group size

```sql
SELECT *
FROM (
    SELECT c.*,
           COUNT(*) OVER (PARTITION BY lower(trim(email)), phone) AS copies
    FROM customer_import c
) x
WHERE copies > 1
ORDER BY lower(trim(email)), phone, created_at, id;
```

### Edge cases

- **NULL handling differs by construct**: `GROUP BY` and `PARTITION BY` treat NULLs as equal (one group); a self-join on `a.phone = b.phone` would **not** match NULLs. To match NULLs in joins use `IS NOT DISTINCT FROM` (PostgreSQL) / `<=>` (MySQL).
- **Normalisation rules** are business decisions: trim, case, phone formatting (`+91-999` vs `999`), Unicode normalisation.
- Prevention: once clean, add a **unique index on the normalised key** (`CREATE UNIQUE INDEX ... ON customer (lower(email), phone)`; for NULL-equal semantics PostgreSQL 15+ `NULLS NOT DISTINCT`).

## Q26. Remove duplicate rows while retaining one clearly defined record from each duplicate group.

### Understand the problem

Using the duplicates from Q25, keep **one** row per business key. The rule must be explicit; here: **keep the earliest `created_at`**, and if two have the same timestamp, the **lowest `id`**.

### Approach

1. Number rows inside each duplicate group with `ROW_NUMBER()`, ordered by the keep-rule.
2. Row number 1 is the keeper; delete rows with number > 1.
3. Run inside a transaction, check counts before committing, then add a unique constraint to stop new duplicates.

### Picture

```text
key               id | created_at  | rn   action
asha@x.com|999    1  | 2026-01-05  | 1    keep
                  2  | 2026-02-10  | 2    delete
                  4  | 2026-03-01  | 3    delete
ravi@x.com|888    3  | 2026-01-07  | 1    keep
meera@x.com|NULL  5  | 2026-01-09  | 1    keep
                  6  | 2026-01-10  | 2    delete
Result: ids 1, 3, 5 remain (3 rows deleted)
```

### Solution (PostgreSQL)

```sql
BEGIN;

WITH ranked AS (
    SELECT id,
           ROW_NUMBER() OVER (
               PARTITION BY lower(trim(email)), phone
               ORDER BY created_at, id) AS rn
    FROM customer_import
)
DELETE FROM customer_import c
USING ranked r
WHERE c.id = r.id
  AND r.rn > 1;
-- check: "DELETE 3" expected; verify with the Q25 query that no duplicates remain

COMMIT;
```

### Other dialects

```sql
-- SQL Server: delete directly through the CTE
WITH ranked AS (
    SELECT ROW_NUMBER() OVER (PARTITION BY LOWER(LTRIM(RTRIM(email))), phone
                              ORDER BY created_at, id) AS rn
    FROM customer_import)
DELETE FROM ranked WHERE rn > 1;

-- MySQL 8: join to a derived table
DELETE c FROM customer_import c
JOIN (SELECT id, ROW_NUMBER() OVER (PARTITION BY LOWER(TRIM(email)), phone
                                    ORDER BY created_at, id) AS rn
      FROM customer_import) r ON r.id = c.id
WHERE r.rn > 1;

-- Oracle
DELETE FROM customer_import
WHERE ROWID IN (
    SELECT rid FROM (
        SELECT ROWID AS rid,
               ROW_NUMBER() OVER (PARTITION BY LOWER(TRIM(email)), phone
                                  ORDER BY created_at, id) AS rn
        FROM customer_import)
    WHERE rn > 1);
```

### Before deleting in production

- **Back up** or copy the rows to be deleted (`INSERT INTO customer_dupes_backup SELECT ...`).
- If other tables **reference** the duplicate IDs, **re-point** those foreign keys to the keeper first (merge), then delete.
- On large tables, delete in **batches** (e.g. 10,000 rows per transaction) to limit locks and log growth.
- Afterwards add the **unique index** (Q25) so duplicates can't return.
- If no technical `id` exists (full-row duplicates), use `ctid` (PostgreSQL) or `ROWID` (Oracle), or rebuild: `CREATE TABLE new AS SELECT DISTINCT ...`.

## Q27. Use conditional expressions to map values such as `A → Apple` and `B → Banana`, with explicit handling for null and unknown values.

### Understand the problem

A `fruit_order` table has a `code` column. Map known codes to names, show a clear label for **missing** (NULL) codes, and a different label for **unrecognised** codes. Decide on case/space handling: `' a '` should count as `A`.

```text
fruit_order
id | code
1  | A
2  | B
3  | a
4  | NULL
5  | X
6  | ' B '
```

### Approach

1. Check `NULL` **first** with `IS NULL` (a simple `CASE code WHEN NULL` never matches).
2. Normalise with `UPPER(TRIM(code))`.
3. Map known values; `ELSE` catches everything unknown.

### Picture

```text
id | code   | UPPER(TRIM(code)) | fruit
1  | A      | A                 | Apple
2  | B      | B                 | Banana
3  | a      | A                 | Apple
4  | NULL   | NULL              | Not provided   (IS NULL branch)
5  | X      | X                 | Unknown (X)    (ELSE branch)
6  | ' B '  | B                 | Banana
```

### Solution 1: searched `CASE`

```sql
SELECT id,
       code,
       CASE
           WHEN code IS NULL OR TRIM(code) = ''   THEN 'Not provided'
           WHEN UPPER(TRIM(code)) = 'A'           THEN 'Apple'
           WHEN UPPER(TRIM(code)) = 'B'           THEN 'Banana'
           ELSE 'Unknown (' || code || ')'
       END AS fruit
FROM fruit_order
ORDER BY id;
```

(MySQL/SQL Server: use `CONCAT('Unknown (', code, ')')`. In **Oracle**, `''` is NULL, so `TRIM(code) = ''` is never true; the `IS NULL` check already covers blank strings because `TRIM('   ')` returns NULL.)

### Why not the simple `CASE` form

```sql
CASE code WHEN 'A' THEN 'Apple' WHEN NULL THEN 'Not provided' END
-- "WHEN NULL" compares code = NULL -> UNKNOWN -> never matches;
-- NULL codes fall through to ELSE (or NULL)
```

Oracle's `DECODE(code, 'A', 'Apple', NULL, 'Not provided', 'Unknown')` is an exception: it **does** treat NULL as equal to NULL.

### Solution 2 (better for real systems): a mapping table

```sql
CREATE TABLE fruit_code (code CHAR(1) PRIMARY KEY, name VARCHAR(30) NOT NULL);
INSERT INTO fruit_code VALUES ('A', 'Apple'), ('B', 'Banana');

SELECT o.id, o.code,
       CASE WHEN o.code IS NULL THEN 'Not provided'
            ELSE COALESCE(f.name, 'Unknown') END AS fruit
FROM fruit_order o
LEFT JOIN fruit_code f ON f.code = UPPER(TRIM(o.code))
ORDER BY o.id;
```

New fruits are added as data, not by editing queries.

### Edge cases

- `ELSE` omitted → unknown codes become NULL silently. Always include `ELSE`.
- `CASE` branches must return compatible types.
- Order of `WHEN` branches matters: first true branch wins.

## Q28. Return 20 users starting from the 5th row, selecting only first and last names, with a deterministic order.

### Understand the problem

"Starting from the 5th row" means **skip 4 rows**, then take 20 (rows 5 to 24). Without `ORDER BY`, a database may return rows in **any** order, and that order can change between runs (after updates, vacuum, parallel scans). So we must order by something **unique**; ordering by `last_name` alone is not enough because many users share a last name.

```text
app_user(id PK, first_name, last_name, created_at, ...)
```

### Approach

1. Choose a business order: `last_name, first_name`.
2. Add a **unique tie-breaker** (`id`) so the order is total.
3. Skip 4 rows, fetch 20.
4. Select only the two required columns (less data, and a covering index becomes possible).

### Picture

```text
Step 1-2: sorted by (last_name, first_name, id)
row | id  | first_name | last_name
1   | 17  | Arun       | Das
2   | 3   | Meera      | Iyer
3   | 25  | Meera      | Iyer       <- same name, id 25 after id 3: stable
4   | 5   | Sara       | Khan
5   | 2   | Ravi       | Kumar      <- Step 3: start here (OFFSET 4)
...
24  | ... |            |            <- last row returned (20 rows: 5..24)
```

### Solution (standard SQL: PostgreSQL, Oracle 12c+, SQL Server 2012+)

```sql
SELECT first_name, last_name
FROM app_user
ORDER BY last_name, first_name, id
OFFSET 4 ROWS FETCH NEXT 20 ROWS ONLY;
```

(SQL Server requires `ORDER BY` for `OFFSET/FETCH`, which is good.)

### Dialect variants

```sql
-- PostgreSQL / MySQL
SELECT first_name, last_name
FROM app_user
ORDER BY last_name, first_name, id
LIMIT 20 OFFSET 4;

-- Oracle 11g and earlier (no OFFSET): ROW_NUMBER
SELECT first_name, last_name
FROM (SELECT first_name, last_name,
             ROW_NUMBER() OVER (ORDER BY last_name, first_name, id) AS rn
      FROM app_user)
WHERE rn BETWEEN 5 AND 24
ORDER BY rn;
```

### Edge cases

- `id` is used for ordering but not selected; that's allowed.
- NULL names: sort position differs by DB (Q10); add `NULLS LAST` if needed.
- Collation: `'asha'` vs `'Asha'` ordering depends on the column collation.
- For **deep pages** (OFFSET 1,000,000) the database still reads and discards all skipped rows; use **keyset pagination** instead (Q46).
- An index on `(last_name, first_name, id)` lets the DB read rows already sorted and stop after 24.

## Q29. Use `RANK()` to rank rows and explain how ties affect later rank values.

### Understand the problem

Rank employees by salary (highest first), overall and per department, and show how `RANK`, `DENSE_RANK` and `ROW_NUMBER` differ when salaries tie.

### Approach

1. Order the window by `salary DESC`.
2. Compute all three functions side by side to see the difference.
3. Add `PARTITION BY dept_id` for per-department ranks.

### Picture (overall ranking, sample data)

```text
name    | salary  | ROW_NUMBER | RANK | DENSE_RANK
Asha    | 150000  | 1          | 1    | 1
Ravi    | 95000   | 2          | 2    | 2
Meera   | 95000   | 3          | 2    | 2     <- tie
Arun    | 82000   | 4          | 4    | 3     <- RANK skips 3; DENSE_RANK doesn't
John    | 70000   | 5          | 5    | 4
Sara    | 70000   | 6          | 5    | 4     <- tie
Vikram  | 60000   | 7          | 7    | 5     <- RANK skips 6
Nisha   | NULL    | 8          | 8    | 6     (PostgreSQL/Oracle: NULLs first in DESC
                                               unless NULLS LAST; shown with NULLS LAST)
```

### Solution

```sql
SELECT first_name, salary,
       ROW_NUMBER() OVER (ORDER BY salary DESC NULLS LAST, id) AS row_num,
       RANK()       OVER (ORDER BY salary DESC NULLS LAST)     AS rnk,
       DENSE_RANK() OVER (ORDER BY salary DESC NULLS LAST)     AS dense_rnk
FROM employee
ORDER BY rnk, id;

-- Per department
SELECT dept_id, first_name, salary,
       RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS dept_rank
FROM employee
WHERE dept_id IS NOT NULL
ORDER BY dept_id, dept_rank, id;
```

(MySQL/SQL Server have no `NULLS LAST`; use `ORDER BY salary IS NULL, salary DESC` in MySQL or `CASE WHEN salary IS NULL THEN 1 ELSE 0 END, salary DESC`.)

### How ties affect later ranks

| Function | Ties | Next value after a tie of 2 at rank 2 | Use for |
|---|---|---|---|
| `ROW_NUMBER()` | Different numbers (arbitrary unless tie-breaker) | 4 (no gaps at all) | Pagination, "exactly one per group", de-duplication |
| `RANK()` | Same number | **4** (gap: "Olympic" ranking) | Competition standings: "two people tied for 2nd, next is 4th" |
| `DENSE_RANK()` | Same number | **3** (no gap) | Nth distinct value (Q24), salary bands |

Rule: `RANK()` = 1 + number of rows strictly ahead. That is why it jumps after a tie.

### Edge cases

- Ties are decided by the `ORDER BY` inside `OVER`; adding more columns there (e.g. `hire_date`) breaks ties.
- You cannot use a window function in `WHERE`; wrap it in a subquery/CTE (`WHERE rnk <= 3`). (Snowflake/BigQuery/DuckDB support `QUALIFY`.)
- `PERCENT_RANK()`, `NTILE(n)` are related functions for percentiles and buckets.

## Q30. How does HikariCP borrow and return database connections?

HikariCP is Spring Boot's default JDBC connection pool. It is known for being fast and small because of a few careful design choices.

### Main parts

```text
HikariDataSource
   |
   v
HikariPool
   |-- ConcurrentBag<PoolEntry>        all pooled connections
   |      |-- sharedList (CopyOnWriteArrayList)  every PoolEntry
   |      |-- threadList (ThreadLocal)           entries this thread used recently
   |      |-- handoffQueue (SynchronousQueue)    direct hand-over to waiting threads
   |-- housekeeper (every 30 s)        retire idle/old connections, refill minimumIdle
   |-- addConnectionExecutor                     creates new physical connections
PoolEntry = physical Connection + state (NOT_IN_USE / IN_USE / REMOVED / RESERVED)
```

### Borrow: `dataSource.getConnection()`

1. **Thread-local check**: look in the current thread's recently used entries; try to flip one from `NOT_IN_USE` to `IN_USE` with a **CAS** (compare-and-set, no lock). Hit → fastest path.
2. **Shared scan**: scan `sharedList` for any `NOT_IN_USE` entry and CAS it.
3. **Wait**: if none is free, ask the pool to add a connection (if below `maximumPoolSize`) and **wait on the hand-off queue** up to `connectionTimeout` (default 30 s).
4. **Validate**: if the connection was idle for more than ~500 ms, check it's alive (`Connection.isValid()`, or `connectionTestQuery` for old drivers). Dead → close and retry.
5. Return a **`ProxyConnection`** wrapper (generated with Javassist) that tracks statements and state.
6. Timeout → `SQLTransientConnectionException: Connection is not available, request timed out after 30000ms` (Q41).

### Return: `connection.close()`

1. The proxy's `close()` does **not** close the socket.
2. It **resets** state the caller changed: auto-commit, isolation, read-only, catalog/schema, network timeout; rolls back an open transaction if auto-commit was off; closes open statements.
3. Entry state goes back to `NOT_IN_USE`.
4. If a thread is **waiting**, the entry is **handed directly** to it through the hand-off queue.
5. The entry is added to the returning thread's **thread-local list** for fast reuse.

### Housekeeping

| Setting | Behaviour |
|---|---|
| `maxLifetime` (30 min) | Connections retired when idle after this age (with small random variation so they don't all expire together). Keep it a few seconds **below** DB/firewall/load-balancer timeouts. |
| `idleTimeout` (10 min) | Idle connections above `minimumIdle` are closed. Ignored when `minimumIdle = maximumPoolSize` (fixed pool, recommended). |
| `keepaliveTime` | Pings idle connections to stop network devices killing them. |
| `leakDetectionThreshold` | Logs a stack trace if a connection is held longer than this (e.g. 20 s): finds code that forgets to close or holds connections during slow calls. |

### Why it matters for Java code

- In Spring, `@Transactional` (or `JdbcTemplate`) borrows at the start and returns at commit/rollback. **Long transactions = long-held connections.**
- Always close connections (try-with-resources); leaks exhaust the pool.
- Metrics (`hikaricp_connections_active`, `_pending`, `_acquire_seconds`, `_usage_seconds`) via Micrometer show pool health.

## Q31. Does indexing every column in a table improve performance? Explain why or why not.

**No.** Indexes are a trade-off: they speed up specific reads and slow down every write.

### Why not

| Cost | Explanation |
|---|---|
| **Slower writes** | Each `INSERT`/`DELETE` updates every index; in PostgreSQL an `UPDATE` adds an entry to **every** index unless it qualifies as a HOT update (no indexed column changed and free space on the page); other databases update the indexes on changed columns. 15 indexes ≈ 15 extra B-tree writes per insert, plus WAL/redo. |
| **Storage and memory** | Indexes compete with table data for the buffer cache; more cache misses everywhere. |
| **Single-column indexes rarely help multi-column queries** | `WHERE status = ? AND created_at > ? ORDER BY created_at` needs **one composite** index, not two separate ones (bitmap-AND of two indexes is usually slower). |
| **Low selectivity** | An index on `gender` or `is_active` (few distinct values) is usually ignored: reading 50% of a table via an index is slower than a full scan. |
| **Planner overhead and mistakes** | More choices to evaluate; occasionally a worse plan is chosen. |
| **Maintenance** | Bloat, rebuilds, longer backups, slower bulk loads and migrations. |
| **Locking** | Creating/dropping indexes on large tables takes time and locks (`CREATE INDEX CONCURRENTLY` in PostgreSQL, `ONLINE` in Oracle/SQL Server Enterprise). |

### What to do instead

1. Index for **actual query patterns** (from slow query logs, `pg_stat_statements`, AWR, Query Store).
2. Prefer **composite** and **covering** indexes designed for the top queries (Q32).
3. Always index **foreign key** columns used in joins and deletes.
4. Use **partial** indexes for hot subsets (`WHERE status = 'PENDING'`).
5. **Remove unused** indexes (`pg_stat_user_indexes.idx_scan = 0`, `sys.dm_db_index_usage_stats`).

Example: an `orders` table with 12 single-column indexes, 5,000 inserts/s. Replacing them with 4 composite indexes based on the real queries cut insert latency and made the main listing query an index-only scan.

## Q32. How should you choose the column order in a composite index?

A composite index on `(a, b, c)` is sorted by `a`, then `b` within equal `a`, then `c`, like a phone book sorted by last name, then first name. It can be used efficiently for a **left-most prefix**: `(a)`, `(a, b)`, `(a, b, c)`.

### Rules of thumb

1. **Equality columns first**, then **range** or **sort** columns. After the first range condition, later columns can't narrow the B-tree search (they can only be filtered within the range).
2. Columns used in **`ORDER BY`** can follow the equality columns so results come out already sorted (no sort step, early stop with `LIMIT`).
3. Among equality columns, choose the order that lets the **most queries share** the index (left-most prefix reuse). Selectivity matters less than often claimed when all are equalities, but put the column that appears in the most queries first.
4. Add extra columns as **`INCLUDE`** (PostgreSQL 11+, SQL Server) or trailing columns to make the index **covering**.

### Example

Query (very frequent):

```sql
SELECT id, total, created_at
FROM orders
WHERE customer_id = ? AND status = 'SHIPPED'
  AND created_at >= now() - interval '90 days'
ORDER BY created_at DESC
LIMIT 20;
```

| Index | Result |
|---|---|
| `(created_at, customer_id, status)` | Range first: scans all orders in 90 days, filters customer: **poor** |
| `(customer_id, created_at)` | Finds customer, range on date, filters status: OK |
| **`(customer_id, status, created_at DESC) INCLUDE (total)`** | Equality, equality, range+sort: jumps straight to the 20 rows, already ordered, index-only: **best** |

### Picture

```text
Index (customer_id, status, created_at DESC)
(42, CANCELLED, 2026-11-30) ...
(42, SHIPPED,   2026-12-07)  <- seek here: customer 42, SHIPPED, newest first
(42, SHIPPED,   2026-12-01)
(42, SHIPPED,   2026-11-02)  ... read 20 entries, stop
(43, ...)
```

### Things to check

- Would `(customer_id, status)` queries also use it? Yes (prefix). Would `WHERE status = ?` alone? Generally **no** (not the left-most column), except Oracle/MySQL 8 **skip scan** in some cases.
- Mixed sort directions (`ORDER BY a ASC, b DESC`) need an index with matching directions.
- Verify with `EXPLAIN` (Q33).

## Q33. How do you read an execution plan and identify why a query is slow?

### Get the plan

| Database | Estimated plan | Actual plan (runs the query) |
|---|---|---|
| PostgreSQL | `EXPLAIN` | `EXPLAIN (ANALYZE, BUFFERS)` |
| MySQL 8 | `EXPLAIN` / `EXPLAIN FORMAT=TREE` | `EXPLAIN ANALYZE` (8.0.18+) |
| Oracle | `EXPLAIN PLAN FOR ...` + `DBMS_XPLAN.DISPLAY` | `DBMS_XPLAN.DISPLAY_CURSOR(format => 'ALLSTATS LAST')` |
| SQL Server | Estimated execution plan | Actual execution plan, `SET STATISTICS IO, TIME ON` |

Careful: `ANALYZE` really executes the statement; wrap DML in a transaction and roll back.

### How to read it (PostgreSQL example)

```text
Limit  (cost=0.43..1250.10 rows=20) (actual time=0.05..2875.3 rows=20 loops=1)
  -> Nested Loop  (rows=20) (actual rows=20 loops=1)
       -> Seq Scan on orders o  (cost=0..980000 rows=500 width=40)
                                (actual time=0.02..2870.1 rows=1890000 loops=1)
             Filter: (status = 'NEW' AND region = 'WEST')
             Rows Removed by Filter: 8110000
             Buffers: shared hit=1200 read=180000
       -> Index Scan using customer_pkey on customer c  (actual rows=1 loops=20)
             Index Cond: (id = o.customer_id)
Planning Time: 0.3 ms
Execution Time: 2875.6 ms
```

1. Read **inside-out, bottom-up**: indented nodes feed their parent.
2. Find the node where **actual time** jumps: here the `Seq Scan` (2,870 ms of 2,875).
3. Compare **estimated rows vs actual rows**: 500 estimated vs 1,890,000 actual. A big mismatch means **stale or missing statistics** or correlated columns: the planner chose a plan for the wrong size.
4. Look at **"Rows Removed by Filter"**: 8.1 million rows read and thrown away → missing index.
5. **Buffers read** (from disk) vs **hit** (cache): 180,000 pages read ≈ 1.4 GB of I/O.
6. Multiply per-loop numbers by **loops** for nested loops.

### Common slow patterns

| Plan symptom | Likely cause | Fix |
|---|---|---|
| Seq/Full Scan with large "rows removed" | No usable index | Composite index (Q32) |
| Index not used even though it exists | Function on column (`WHERE lower(email)=`), type mismatch (`varchar` vs `int`), leading wildcard `LIKE '%x'`, low selectivity | Expression index, fix types, full-text/trigram index |
| Estimated ≪ actual rows | Stale statistics, correlated columns | `ANALYZE`, extended statistics (`CREATE STATISTICS`), histograms |
| Nested Loop with huge loop count | Wrong estimate made NL look cheap | Fix stats; index on inner join key |
| Sort with "external merge Disk" | Sort doesn't fit `work_mem` | Index providing order, more `work_mem` for that query |
| Hash join spilling to disk (batches > 1) | Not enough memory | Reduce rows earlier, tune memory |
| Key lookup / heap fetches for many rows | Non-covering index | `INCLUDE` columns, covering index |

### After the fix

Re-run `EXPLAIN ANALYZE`, check the new plan, measure with realistic data volumes and parameter values (a plan for a small customer can differ from a big one), and watch production metrics (`pg_stat_statements`, Query Store) to confirm.

## Q34. Design a relational schema for an order-management system, explaining relationships, constraints, and expected access patterns.

### Step 1: Clarify requirements

- **Scope:** customers place orders containing products; we track addresses, payments, shipments, returns and order status history. Catalogue management, pricing engines and warehouse internals are out of scope (we reference them).
- **Core rules:**
  - An order belongs to one customer and has one or more lines.
  - The **price at the time of purchase** is frozen in the order; later catalogue price changes must not change old orders.
  - The shipping address is also a **snapshot** (the customer may edit or delete their address later).
  - Status moves through a defined lifecycle: `PENDING → CONFIRMED → PAID → SHIPPED → DELIVERED`, or `CANCELLED`/`RETURNED`.
  - Stock must not go negative.
  - Payments can be partial, failed and retried; refunds exist.
- **Access patterns** (these drive indexes):
  1. Customer: "my orders", newest first, paginated.
  2. Order detail page: order + lines + payments + shipments in one view.
  3. Operations: orders in status `PAID` not yet shipped, oldest first.
  4. Support: find an order by order number or customer email.
  5. Finance: daily revenue by date range (reporting; ideally off a replica/warehouse).
- **Non-functional:** strong consistency for orders, payments and stock; full audit trail; 99.95% availability.

### Step 2: Estimate scale

- 2 million customers, 50,000 orders/day on average, 10× peak during sales (≈ 6 orders/s average, 60/s peak).
- 3 lines per order on average → 150,000 order lines/day.
- 5 years retention: 50,000 × 365 × 5 ≈ **91 million orders**, ≈ 275 million lines, plus status history (~5 rows/order) ≈ 450 million rows.
- Row sizes: order ≈ 400 bytes, line ≈ 200 bytes → orders ≈ 36 GB, lines ≈ 55 GB, plus indexes (roughly the same again).
- Reads ≫ writes: "my orders" and order detail are ~20× the write rate.
- **What this tells us:** a single well-indexed **PostgreSQL** primary with read replicas handles this comfortably; no sharding needed. The large, append-only tables (status history, lines of old orders) benefit from **time partitioning** for retention and archive. Reporting must not run on the primary.

### Step 3: High-level design

```text
customer 1---* customer_address
customer 1---* orders 1---* order_line *---1 product
                  |  1---* payment 1---* refund
                  |  1---* shipment 1---* shipment_line *---1 order_line
                  |  1---* order_status_history
product 1---1 inventory (stock per warehouse: product 1---* inventory)
orders  1---* outbox_event   (events for other services, same transaction)
```

| Table | Purpose |
|---|---|
| `customer` | Identity, contact |
| `customer_address` | Address book (editable) |
| `product` | Catalogue reference: SKU, name, current price |
| `inventory` | Stock per product and warehouse |
| `orders` | Header: customer, status, totals, currency, snapshot of shipping address |
| `order_line` | Product, quantity, **unit price snapshot** |
| `payment` / `refund` | Attempts and results from the payment provider |
| `shipment` / `shipment_line` | Partial shipments: which lines and quantities went in which parcel |
| `order_status_history` | Every status change, who and why (audit) |
| `outbox_event` | Reliable event publishing (transactional outbox) |

### Step 4: Deep dive

**DDL (PostgreSQL 16)**

```sql
CREATE TABLE customer (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email       VARCHAR(320) NOT NULL,
    full_name   VARCHAR(200) NOT NULL,
    phone       VARCHAR(20),
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX ux_customer_email ON customer (lower(email));

CREATE TABLE product (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku         VARCHAR(40)   NOT NULL UNIQUE,
    name        VARCHAR(200)  NOT NULL,
    price       NUMERIC(12,2) NOT NULL CHECK (price >= 0),
    active      BOOLEAN       NOT NULL DEFAULT true
);

CREATE TABLE inventory (
    product_id    BIGINT  NOT NULL REFERENCES product(id),
    warehouse_id  INT     NOT NULL,
    on_hand       INT     NOT NULL CHECK (on_hand >= 0),
    reserved      INT     NOT NULL DEFAULT 0 CHECK (reserved >= 0),
    version       INT     NOT NULL DEFAULT 0,
    PRIMARY KEY (product_id, warehouse_id),
    CHECK (reserved <= on_hand)
);

CREATE TABLE orders (
    id              BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_number    VARCHAR(20)   NOT NULL UNIQUE,         -- shown to customers
    customer_id     BIGINT        NOT NULL REFERENCES customer(id),
    status          VARCHAR(20)   NOT NULL
        CHECK (status IN ('PENDING','CONFIRMED','PAID','SHIPPED',
                          'DELIVERED','CANCELLED','RETURNED')),
    currency        CHAR(3)       NOT NULL,
    subtotal        NUMERIC(12,2) NOT NULL CHECK (subtotal >= 0),
    tax             NUMERIC(12,2) NOT NULL DEFAULT 0,
    shipping_fee    NUMERIC(12,2) NOT NULL DEFAULT 0,
    total           NUMERIC(12,2) NOT NULL,
    ship_name       VARCHAR(200)  NOT NULL,                -- address snapshot
    ship_line1      VARCHAR(200)  NOT NULL,
    ship_city       VARCHAR(100)  NOT NULL,
    ship_postcode   VARCHAR(20)   NOT NULL,
    ship_country    CHAR(2)       NOT NULL,
    idempotency_key VARCHAR(64),
    version         INT           NOT NULL DEFAULT 0,      -- optimistic locking
    created_at      TIMESTAMPTZ   NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ   NOT NULL DEFAULT now(),
    CHECK (total = subtotal + tax + shipping_fee),
    UNIQUE (customer_id, idempotency_key)                  -- no duplicate checkout
);

CREATE TABLE order_line (
    order_id     BIGINT        NOT NULL REFERENCES orders(id),
    line_no      SMALLINT      NOT NULL,
    product_id   BIGINT        NOT NULL REFERENCES product(id),
    sku          VARCHAR(40)   NOT NULL,                   -- snapshot
    product_name VARCHAR(200)  NOT NULL,                   -- snapshot
    unit_price   NUMERIC(12,2) NOT NULL CHECK (unit_price >= 0),
    quantity     INT           NOT NULL CHECK (quantity > 0),
    line_total   NUMERIC(12,2) GENERATED ALWAYS AS (unit_price * quantity) STORED,
    PRIMARY KEY (order_id, line_no)
);

CREATE TABLE payment (
    id            BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id      BIGINT        NOT NULL REFERENCES orders(id),
    provider      VARCHAR(30)   NOT NULL,
    provider_ref  VARCHAR(100),
    amount        NUMERIC(12,2) NOT NULL CHECK (amount > 0),
    status        VARCHAR(20)   NOT NULL
        CHECK (status IN ('INITIATED','AUTHORIZED','CAPTURED','FAILED','REFUNDED')),
    created_at    TIMESTAMPTZ   NOT NULL DEFAULT now(),
    UNIQUE (provider, provider_ref)                        -- webhook de-duplication
);

CREATE TABLE order_status_history (
    order_id    BIGINT       NOT NULL REFERENCES orders(id),
    from_status VARCHAR(20),
    to_status   VARCHAR(20)  NOT NULL,
    changed_by  VARCHAR(100) NOT NULL,
    reason      VARCHAR(500),
    changed_at  TIMESTAMPTZ  NOT NULL DEFAULT now()
);
```

(`shipment`, `shipment_line`, `refund`, `customer_address` and `outbox_event` follow the same pattern and are omitted for space.)

**Indexes from the access patterns**

| Access pattern | Index |
|---|---|
| 1. My orders, newest first | `(customer_id, created_at DESC, id DESC)` and keyset pagination (Q46) |
| 2. Order detail | PKs: `orders(id)`, `order_line(order_id, line_no)`; `payment(order_id)`; `shipment(order_id)` |
| 3. Paid, not shipped, oldest first | Partial: `CREATE INDEX ON orders (created_at) WHERE status = 'PAID'` |
| 4. Support lookup | `orders(order_number)` unique; `customer(lower(email))` |
| Audit per order | `order_status_history(order_id, changed_at)` |
| FK deletes/joins | Index every FK column (`order_line.product_id` too, for "orders containing product X") |

**Key decisions explained**

- **Snapshots, not references, for price and address.** `order_line.unit_price` and the `ship_*` columns copy values at checkout. This is deliberate **denormalisation** for historical correctness.
- **Money as `NUMERIC(12,2)` with an explicit currency**, never `FLOAT`. Totals are checked by a constraint so a bug can't write an inconsistent order.
- **Composite PK for lines** `(order_id, line_no)`: lines are always read by order and are physically clustered (in SQL Server/MySQL InnoDB the PK is the clustered index, so one order's lines sit together).
- **Status as `VARCHAR` + `CHECK`** (or a PostgreSQL enum / lookup table). Allowed transitions are enforced in the domain service and recorded in history; a guarded update prevents illegal jumps:

```sql
UPDATE orders
SET status = 'SHIPPED', version = version + 1, updated_at = now()
WHERE id = :id AND status = 'PAID' AND version = :expectedVersion;
-- 0 rows updated -> concurrent change or illegal transition
```

- **Stock reservation without overselling**: a conditional update is atomic and needs no read-then-write:

```sql
UPDATE inventory
SET reserved = reserved + :qty
WHERE product_id = :pid AND warehouse_id = :wh
  AND on_hand - reserved >= :qty;
-- 1 row = reserved; 0 rows = not enough stock
```

- **Idempotent checkout**: `UNIQUE (customer_id, idempotency_key)` makes double-clicks and client retries create one order.
- **Payment webhooks** de-duplicated by `UNIQUE (provider, provider_ref)`.
- **Soft vs hard delete**: orders are never deleted (legal/financial records); customers can be **anonymised** (GDPR) while orders remain.
- **Partitioning**: `order_status_history` and an `orders_archive` partitioned by month; orders older than 2 years move to archive or the warehouse.
- **Events**: in the same transaction as the status change, insert into `outbox_event`; a relay (Debezium or poller) publishes to Kafka for shipping, email and analytics services.

**Order placement transaction**

1. Insert `orders` (status `PENDING`) with the idempotency key; a duplicate key returns the existing order.
2. Insert `order_line` rows with price snapshots.
3. Reserve stock with the conditional updates, locking `inventory` rows in **product id order** to avoid deadlocks.
4. Insert `order_status_history` and `outbox_event`.
5. Commit; payment happens afterwards (no external call inside the transaction).

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost / risk |
|---|---|---|
| Snapshots in order tables | Correct history, simple reads | Duplicated data, larger rows |
| Constraints in DB (CHECK, FK, UNIQUE) | Last line of defence against bugs, concurrent races | Slightly slower writes; migrations must respect them |
| Status column + history table | Fast filtering, full audit | Two writes per transition |
| `BIGINT` identity keys | Small, fast, ordered | Predictable IDs: expose `order_number` or a UUID publicly instead |
| Single primary DB | Simple, strongly consistent | Vertical limit; mitigated with replicas, partitioning, archiving |
| FKs on very large tables | Integrity | FK checks on insert, locks on parent deletes: index FK columns |

**Bottlenecks to watch**

- **Hot products** during flash sales: many transactions updating the same `inventory` row. Mitigations: split stock into buckets, reserve in Redis with DB reconciliation, or queue reservations.
- **"My orders" for very active B2B customers** with millions of orders: keyset pagination, not OFFSET.
- **Reporting queries** on the primary: route to a replica or warehouse via CDC.
- **Status history growth**: partition and archive.

### Before/after: how an answer sounds

**Before**

> "I'd have a customers table, an orders table and an order items table with foreign keys."

**After**

> "I start from the access patterns: my-orders by customer and date, order detail, ops queues by status, support lookup. Orders freeze price and address as snapshots, money is NUMERIC with a currency, and totals, quantities and statuses are protected by CHECK, UNIQUE and FK constraints. Checkout is idempotent through a unique key; stock is reserved with a conditional update so it can't oversell; status changes are guarded updates with a version, recorded in history and published through an outbox. Indexes map one-to-one to the access patterns, including a partial index for the PAID queue, and history is partitioned by month."

### Remember this

**Design the schema from the access patterns and the invariants; let the database enforce the invariants.**

### Quick self-check

Why does `order_line` store `unit_price` when `product.price` already exists?

*(Answer: The product price changes over time. The order must show and charge the price at checkout, so it stores a snapshot. Joining to `product.price` would silently change old invoices and refunds.)*

## Q35. Design a database schema for a ride-sharing application, including riders, drivers, trips, and payments.

### Step 1: Clarify requirements

- **Actors:** riders, drivers (with vehicles), the platform.
- **Flow:** rider requests a ride → system finds nearby drivers → a driver accepts → pickup → trip in progress → completed → fare calculated → payment captured → both rate each other. Cancellations by either side, with fees.
- **Rules:**
  - A driver can be on **at most one active trip**.
  - A rider can have **at most one active request/trip**.
  - Fare is computed from a **pricing snapshot** (base fare, per-km, per-minute, surge multiplier) stored with the trip.
  - Payments are idempotent; driver payouts are calculated from completed trips.
- **Access patterns:**
  1. Find available drivers near a location (very high frequency).
  2. Driver location updates every 4 seconds while online.
  3. Trip state changes (request, accept, start, complete).
  4. Rider/driver trip history, newest first.
  5. Payment status and receipts; daily driver earnings.
- **Out of scope:** routing/maps, ETA models, fraud scoring internals.

### Step 2: Estimate scale

- 20 million riders, 1 million drivers; at peak **200,000 drivers online**.
- Location updates: 200,000 / 4 s = **50,000 writes/s**: far beyond what we should send to the relational trip database.
- Trips: 5 million/day ≈ 60/s average, ~300/s peak; each trip ≈ 6 state changes → ~2,000 transactional writes/s at peak.
- Trip storage: 5M × 365 ≈ 1.8 billion trips/year × ~1 KB ≈ 1.8 TB/year (plus route points if stored: much more).
- **What this tells us:** split the data by its nature.
  - **Live locations** are hot, ephemeral and high-write: keep them in an in-memory geospatial store (Redis GEO / H3 cells), not in the relational DB.
  - **Trips, payments, accounts** need ACID: relational DB (PostgreSQL), **partitioned by time** and possibly **sharded by city/region** as the business grows.
  - **Route GPS traces** go to cheap object/columnar storage.

### Step 3: High-level design

```text
Driver app --location every 4s--> Location service --> Redis GEO / H3 index (TTL 30 s)
Rider app  --request ride--> Trip service --> PostgreSQL (trip, rider, driver, payment)
                                 |  matching reads nearby drivers from Redis
                                 |--outbox--> Kafka --> payments, notifications, analytics
GPS traces --> Kafka --> object storage / warehouse (not the OLTP DB)
```

```text
rider 1---* trip *---1 driver 1---* vehicle
                |  *---1 vehicle (the vehicle used on this trip)
trip 1---* trip_event         (state history)
trip 1---* payment 1---* refund
trip 1---0..2 rating          (rider->driver, driver->rider)
rider 1---* payment_method    (tokenised; no card numbers)
driver 1---* payout_line *---1 payout
city 1---* fare_rule          (pricing configuration, versioned)
```

### Step 4: Deep dive

**Core tables (PostgreSQL 16)**

```sql
CREATE TABLE rider (
    id           BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    phone        VARCHAR(20)  NOT NULL UNIQUE,
    full_name    VARCHAR(200) NOT NULL,
    rating_avg   NUMERIC(3,2),
    created_at   TIMESTAMPTZ  NOT NULL DEFAULT now()
);

CREATE TABLE driver (
    id            BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    phone         VARCHAR(20)  NOT NULL UNIQUE,
    full_name     VARCHAR(200) NOT NULL,
    license_no    VARCHAR(40)  NOT NULL UNIQUE,
    status        VARCHAR(20)  NOT NULL DEFAULT 'PENDING_VERIFICATION'
        CHECK (status IN ('PENDING_VERIFICATION','ACTIVE','SUSPENDED')),
    home_city_id  INT          NOT NULL,
    rating_avg    NUMERIC(3,2)
);

CREATE TABLE vehicle (
    id            BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    driver_id     BIGINT      NOT NULL REFERENCES driver(id),
    plate_no      VARCHAR(20) NOT NULL UNIQUE,
    category      VARCHAR(20) NOT NULL
        CHECK (category IN ('BIKE','AUTO','MINI','SEDAN','SUV')),
    seats         SMALLINT    NOT NULL CHECK (seats > 0),
    active        BOOLEAN     NOT NULL DEFAULT true
);

CREATE TABLE trip (
    id                 BIGINT GENERATED ALWAYS AS IDENTITY,
    city_id            INT          NOT NULL,
    rider_id           BIGINT       NOT NULL,
    driver_id          BIGINT,                        -- NULL until accepted
    vehicle_id         BIGINT,
    status             VARCHAR(20)  NOT NULL
        CHECK (status IN ('REQUESTED','ACCEPTED','ARRIVED','IN_PROGRESS',
                          'COMPLETED','CANCELLED_RIDER','CANCELLED_DRIVER','NO_DRIVER')),
    pickup_lat         NUMERIC(9,6) NOT NULL,
    pickup_lng         NUMERIC(9,6) NOT NULL,
    drop_lat           NUMERIC(9,6) NOT NULL,
    drop_lng           NUMERIC(9,6) NOT NULL,
    fare_rule_id       INT          NOT NULL,         -- pricing version used
    surge_multiplier   NUMERIC(4,2) NOT NULL DEFAULT 1.00,
    estimated_fare     NUMERIC(10,2) NOT NULL,
    distance_km        NUMERIC(8,2),
    duration_sec       INT,
    final_fare         NUMERIC(10,2),
    currency           CHAR(3)      NOT NULL,
    requested_at       TIMESTAMPTZ  NOT NULL DEFAULT now(),
    accepted_at        TIMESTAMPTZ,
    started_at         TIMESTAMPTZ,
    completed_at       TIMESTAMPTZ,
    version            INT          NOT NULL DEFAULT 0,
    PRIMARY KEY (id, requested_at),
    CHECK (status <> 'COMPLETED' OR (final_fare IS NOT NULL AND driver_id IS NOT NULL))
) PARTITION BY RANGE (requested_at);
-- monthly partitions: trip_2026_12, trip_2027_01, ...
```

Add FKs from `trip` to `rider`, `driver` and `vehicle`: FKs **from** a partitioned table are supported in PostgreSQL. FKs **to** a partitioned table must include the partition key, so `trip_event` and `payment` carry `trip_requested_at` too, or rely on application-level integrity.

**One active trip per driver and per rider: enforced by the database**

```sql
-- PostgreSQL unique indexes on a partitioned table must include the partition key,
-- so active trips are tracked in a small, non-partitioned table.
CREATE TABLE active_trip (
    trip_id    BIGINT PRIMARY KEY,
    rider_id   BIGINT NOT NULL UNIQUE,     -- one active trip per rider
    driver_id  BIGINT UNIQUE               -- one active trip per driver (NULLs allowed)
);
```

- Request: insert `(trip_id, rider_id, NULL)`; a second request from the same rider fails on the unique constraint.
- Accept: `UPDATE active_trip SET driver_id = :d WHERE trip_id = :t AND driver_id IS NULL`. If two drivers accept at once, only one update affects a row; if the driver is already busy, the unique index on `driver_id` rejects it.
- Complete/cancel: delete the row in the same transaction as the trip status change.

**State transitions as guarded updates**

```sql
UPDATE trip
SET status = 'IN_PROGRESS', started_at = now(), version = version + 1
WHERE id = :tripId AND requested_at = :requestedAt
  AND status = 'ARRIVED' AND driver_id = :driverId;
-- plus INSERT INTO trip_event (...) and an outbox row in the same transaction
```

**Payments**

```sql
CREATE TABLE payment (
    id               BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    trip_id          BIGINT        NOT NULL,
    trip_requested_at TIMESTAMPTZ  NOT NULL,
    rider_id         BIGINT        NOT NULL REFERENCES rider(id),
    method_id        BIGINT,                          -- tokenised card/wallet; NULL = cash
    amount           NUMERIC(10,2) NOT NULL CHECK (amount >= 0),
    currency         CHAR(3)       NOT NULL,
    status           VARCHAR(20)   NOT NULL
        CHECK (status IN ('PENDING','AUTHORIZED','CAPTURED','FAILED','REFUNDED')),
    idempotency_key  VARCHAR(64)   NOT NULL UNIQUE,   -- e.g. 'trip:{id}:capture'
    provider_ref     VARCHAR(100),
    created_at       TIMESTAMPTZ   NOT NULL DEFAULT now(),
    FOREIGN KEY (trip_id, trip_requested_at) REFERENCES trip (id, requested_at)
);
```

- Authorise an **estimated amount** at request time, **capture the final fare** on completion (common card-network pattern).
- The idempotency key per trip and action guarantees one capture even with retries.
- **Never store card numbers**: only provider tokens (PCI DSS scope stays with the provider).
- Driver earnings: `payout_line(driver_id, trip_id, gross, commission, net)` aggregated into weekly `payout` rows; computed from captured payments, not from trip fares directly.

**Locations (outside the relational DB)**

```text
GEOADD drivers:city:7:MINI 73.8567 18.5204 driver:991   (every 4 s, plus a TTL heartbeat)
GEOSEARCH drivers:city:7:MINI FROMLONLAT 73.85 18.52 BYRADIUS 3 km ASC COUNT 20
```

Alternative: H3 hexagon cells as keys (`cell:8a2a1072b59ffff → set of drivers`), which makes surge pricing per cell easy. Only **trip start/end coordinates** and a compressed route summary go to PostgreSQL; full traces go to object storage via Kafka.

**Indexes**

| Access pattern | Index |
|---|---|
| Rider history | `trip (rider_id, requested_at DESC)` (per partition, created on parent) |
| Driver history and earnings | `trip (driver_id, requested_at DESC)` |
| Ops: stuck trips | Partial `trip (requested_at) WHERE status IN ('REQUESTED','ACCEPTED')` |
| Payment by trip | `payment (trip_id)` |
| Webhook reconciliation | `payment (provider_ref)` unique per provider |

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost / risk |
|---|---|---|
| Locations in Redis, not SQL | Handles 50k writes/s, fast radius queries | Ephemeral; rebuilt from heartbeats after failure |
| Monthly partitions for `trip` | Fast pruning by date, cheap archive (detach old partitions) | PK/unique must include partition key; cross-partition queries by rider still touch many partitions (limit by date) |
| `active_trip` table | DB-enforced "one active trip" invariant | Extra write; must be cleaned up on every terminal state (and a sweeper for stuck rows) |
| Fare rule snapshot on trip | Reproducible, disputable fares | Duplicated configuration data |
| Shard by city/region (later) | Scale writes, data residency | Cross-city queries (rider travelling) need a routing layer; global reporting via warehouse |
| Authorize-then-capture payments | Lower failed payments | Expired authorisations, partial captures to handle |

**Bottlenecks to watch**

- Matching storms during peak (many riders, same area): cache nearby-driver queries per H3 cell for a second.
- Hot driver rows: avoid updating `driver` on every location ping.
- Rating averages: update asynchronously from rating events, not inside the trip transaction.
- History queries across years: require a date range; old data served from the warehouse.

### Before/after: how an answer sounds

**Before**

> "Tables for riders, drivers, trips and payments, with the trip having rider_id and driver_id, and a location column on the driver."

**After**

> "I split data by behaviour. Driver locations are 50,000 writes per second and ephemeral, so they live in Redis GEO or H3 cells, not in SQL. Trips, payments and accounts are relational in PostgreSQL: trips are partitioned by month, store a pricing snapshot, and change state through guarded updates with a history table and an outbox. A small active_trip table with unique constraints on rider and driver lets the database guarantee one active trip each, even when two drivers accept at once. Payments authorise the estimate, capture the final fare with an idempotency key, and only store provider tokens."

### Remember this

**Put each kind of data where its access pattern fits: hot ephemeral data in memory, money and state in ACID tables, history in partitions and the warehouse.**

### Quick self-check

Two drivers tap "Accept" on the same request within 10 ms. How does the schema guarantee only one gets the trip?

*(Answer: Both run `UPDATE active_trip SET driver_id = :d WHERE trip_id = :t AND driver_id IS NULL`. The row lock makes the second update wait; after the first commits, the condition `driver_id IS NULL` is false, so the second updates 0 rows and that driver is told the trip is taken.)*

# Part 3: Advanced — Optimization, Scaling, and Production Changes

## Q36. A query takes three seconds, and the target is under 100 milliseconds. How would you investigate and optimize it?

A 30× improvement rarely comes from small tuning. It usually comes from **reading far fewer rows** (a better index or query shape), **doing less work per request** (fewer columns, pre-computed data, caching), or **removing waiting** (locks, pool waits). I work through it in a fixed order.

### 1. Confirm where the 3 seconds go

- Is it really the database? Compare application trace spans (OpenTelemetry/Micrometer) with database time. Time can be spent in **waiting for a pool connection**, in **network round-trips** (N+1 queries), or in **mapping a huge result** in Java.
- Get the exact SQL with **real parameter values** (`pg_stat_statements`, slow query log, Hibernate SQL logging with bind parameters).
- Check whether it's slow **every time** or only for some parameters (a big customer) or some times (lock waits, cold cache).

### 2. Read the actual plan

```sql
EXPLAIN (ANALYZE, BUFFERS, SETTINGS)
SELECT o.id, o.order_number, o.total, o.created_at, c.full_name
FROM orders o
JOIN customer c ON c.id = o.customer_id
WHERE o.status = 'PAID' AND o.region = 'WEST'
ORDER BY o.created_at DESC
LIMIT 50;
```

Look for (Q33): full scans with many "rows removed by filter", estimated vs actual row mismatches, sorts spilling to disk, nested loops with huge loop counts, heavy buffer reads.

### 3. Apply the fix that matches the cause

| Finding | Fix | Typical gain |
|---|---|---|
| Seq scan over 10M rows to return 50 | Composite index matching filter + sort: `(status, region, created_at DESC)` | 3 s → 2 ms |
| Sort of 1M rows then `LIMIT 50` | Index providing the order, so the DB stops after 50 rows | Large |
| `SELECT *` with wide JSON/text columns | Select only needed columns; covering index with `INCLUDE` | I/O and network |
| Function on indexed column (`DATE(created_at) = ?`) | Rewrite as a range: `created_at >= ? AND created_at < ?` | Index becomes usable |
| Implicit type cast (`varchar` column compared with a number) | Fix parameter types in JDBC/JPA | Index becomes usable |
| `OR` across columns | Rewrite as `UNION ALL` of two indexed queries | Large |
| Deep `OFFSET` pagination | Keyset pagination (Q46) | Constant time |
| Stale statistics / bad estimates | `ANALYZE`, extended statistics | Plan changes |
| Aggregation over millions of rows per request | **Pre-aggregate** (summary table, materialised view refreshed incrementally) | Seconds → ms |
| N+1 queries from ORM | Single join/fetch or batch query | Many round-trips removed |
| Lock waits | Shorten the blocking transactions (Q40) | Variable |

### 4. Re-measure realistically

- Test with **production-like data volume and distribution** (Q37), warm and cold cache, and the slowest parameter values.
- Check that the new index doesn't hurt writes too much.
- Deploy, then confirm with **p95/p99 latency** in production metrics and the query's statistics.

### 5. If the query is still too heavy

- **Cache** the result (Redis) if staleness is acceptable.
- Move the workload to a **read replica** or a **search/analytics store** (Elasticsearch/OpenSearch, ClickHouse).
- Change the product requirement: "exact total count" → "more than 10,000 results".

**Example:** an admin order search took 3.2 s. The plan showed a sequential scan of 12 million rows, filtering by status and region, then sorting. Adding `CREATE INDEX CONCURRENTLY ix_orders_status_region_created ON orders (status, region, created_at DESC) INCLUDE (total, order_number)` and removing `SELECT *` gave an index-only scan reading 50 entries: **4 ms**.

## Q37. A query runs quickly in development but takes ten seconds in production. What differences would you examine?

The query text is the same; **everything around it** is different. I compare these systematically:

| Area | What differs | How to check |
|---|---|---|
| **Data volume** | Dev: 10,000 rows; prod: 50 million. A full scan is invisible in dev. | Row counts, table sizes |
| **Data distribution / skew** | One customer owns 40% of prod orders; dev data is uniform | Histograms (`pg_stats`), counts per key |
| **Execution plan** | Different plan due to size, stats, settings | `EXPLAIN ANALYZE` in prod (or a prod-sized copy) |
| **Statistics** | Prod stats stale after a big load | `last_analyze`, `n_mod_since_analyze` |
| **Indexes** | An index exists in dev (created manually) but not in prod, or is **invalid** (failed `CREATE INDEX CONCURRENTLY`) | Compare schemas with migration tool history (Flyway/Liquibase), `pg_index.indisvalid` |
| **Parameter values** | Dev tests one ID; prod calls with a "big" value | Slow query log with binds |
| **Plan caching / parameter sniffing** | Prepared statement plan built for a small value reused for a large one (SQL Server parameter sniffing, PostgreSQL generic plan after 5 executions, Oracle bind peeking) | Compare plans for different parameters; `plan_cache_mode`, `OPTION (RECOMPILE)` |
| **Concurrency** | Prod has 500 concurrent sessions: **lock waits**, I/O contention, CPU saturation | Wait events (`pg_stat_activity.wait_event`), AWR, Query Store waits |
| **Cache** | Dev data fits in memory; prod working set doesn't → disk reads | Buffer hit ratio, `BUFFERS` in plan |
| **Configuration** | `work_mem`, `shared_buffers`, parallelism, optimizer version/flags, compatibility level | `SHOW ALL`, parameter diffs |
| **Hardware / network** | Remote DB across zones, slower disks, network latency × many round-trips | Latency between app and DB, IOPS limits (cloud volume burst credits) |
| **Bloat / fragmentation** | Prod table has years of updates and deletes; dead tuples | `pg_stat_user_tables.n_dead_tup`, index bloat |
| **Application settings** | Different JDBC fetch size, Hibernate batch settings, pool size, transaction isolation | Compare config profiles |
| **Database version** | Dev on PostgreSQL 16 locally, prod on 13 | `SELECT version()` |

### My approach

1. Get the real SQL and bind values from prod.
2. Get the **actual plan in prod** (or on a **restored prod snapshot** with masked data). Compare with the dev plan.
3. If the plans are the same, the problem is **waiting** (locks, I/O, CPU). If different, the problem is **data/statistics/parameters/indexes**.
4. Fix, then make dev and test **representative**: seed realistic volumes, run performance tests against prod-sized data, and keep schemas in sync via migrations only.

## Q38. A query becomes slower after an index is added. What explanations would you investigate?

### Possible explanations

1. **The planner chose the new index, and it's the wrong choice.** The index looks cheaper because of **bad estimates**: for a non-selective value (`status = 'COMPLETED'`, 80% of rows), an index scan with random I/O for millions of rows is slower than a sequential scan.
2. **Index used for ordering instead of filtering.** With `ORDER BY created_at LIMIT 10` and a new index on `created_at`, the planner walks the index in order hoping to find 10 matching rows quickly. If matching rows are rare or all at the other end, it reads millions of entries. A classic "LIMIT trap".
3. **Join order or join method changed.** The new index makes a nested-loop plan look cheap; actual rows are far more than estimated.
4. **Parameter sniffing / plan caching.** The cached plan built for one parameter value is bad for others (SQL Server, Oracle bind peeking, PostgreSQL generic plans).
5. **Write overhead.** If the "slow query" is an `INSERT`/`UPDATE`, every extra index adds maintenance work, WAL and locking; in PostgreSQL an update to an indexed column also disables **HOT** updates.
6. **Memory pressure.** The new index is large; it pushes hot data out of the buffer cache, so other queries read from disk.
7. **Statistics not yet collected.** Expression indexes have their own statistics, which exist only after `ANALYZE`.
8. **Index created but invalid / bloated**, or created with wrong column order or collation (e.g. `LIKE 'abc%'` needs `text_pattern_ops` in PostgreSQL with a non-C collation).
9. **Locking during creation.** A plain `CREATE INDEX` blocks writes on the table for the whole build; queries queue behind it.

### How to investigate

- Compare `EXPLAIN ANALYZE` **with and without** the index. In PostgreSQL, test inside a transaction: `BEGIN; DROP INDEX ...; EXPLAIN ANALYZE ...; ROLLBACK;` (note: `DROP INDEX` takes a lock; do this on a copy, not on a busy production table). Or use `pg_hint_plan` / SQL Server index hints / Oracle invisible indexes (`ALTER INDEX ... INVISIBLE`) to compare plans safely.
- Check estimated vs actual rows.
- Check whether the slowdown is in reads or writes, and which queries changed (Query Store regression report, `pg_stat_statements` before/after).

### Fixes

- Refresh statistics; add extended statistics for correlated columns.
- Replace the index with a **better composite** that serves both filter and order (`(status, created_at)`).
- Make it **partial** (`WHERE status = 'PENDING'`).
- For plan caching problems: recompile hints, `plan_cache_mode = force_custom_plan` for that query, or Query Store plan forcing.
- If the index has no net value: **drop it**. Indexes are not free.

## Q39. Database CPU reaches 100% after an application deployment. How would you identify the responsible workload?

### Stabilise first

- If customers are affected and the deployment is the obvious trigger: **roll back** (or turn off the feature flag) first, investigate second.
- If rollback is not possible: rate-limit the offending endpoint, scale read replicas, or kill runaway queries (`pg_cancel_backend`).

### Find the responsible queries

**Step 1: Top SQL by total CPU/time, before vs after the deployment**

```sql
-- PostgreSQL: pg_stat_statements (reset or snapshot before/after deployments)
SELECT queryid, calls, round(total_exec_time) AS total_ms,
       round(mean_exec_time, 2) AS mean_ms, rows,
       shared_blks_hit + shared_blks_read AS blocks, left(query, 80) AS query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 15;
```

Equivalents: Oracle **AWR/ASH** reports and `V$SQL` ordered by CPU; SQL Server **Query Store** "Regressed queries" and `sys.dm_exec_query_stats`; MySQL `performance_schema.events_statements_summary_by_digest`; cloud tools such as **RDS Performance Insights**, Cloud SQL Query Insights.

**Step 2: What's running now**

```sql
SELECT pid, state, now() - query_start AS running_for, wait_event_type,
       application_name, left(query, 80)
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY running_for DESC;
```

**Step 3: Look at two shapes of problem**

- **A new or changed query that is expensive** (high mean time): missing index, bad plan, new full scan.
- **A cheap query called far more often** (high `calls`): N+1 from a new ORM mapping, a cache that stopped working, a retry loop, a polling job with a too-short interval.

### Link it to the code

- Set `application_name` per service in the JDBC URL and use SQL comments (Hibernate `hibernate.use_sql_comments`, or tagging tools like sqlcommenter) to see **which service/endpoint** issues the query.
- Compare the deployment diff: new queries, changed JPA mappings (`FetchType.EAGER`), removed caching annotations, changed batch sizes, new scheduled jobs.
- Correlate with APM traces: the endpoint whose DB time per request jumped.

### Also consider

- A migration in the deployment ran **`ANALYZE`-less bulk updates** or dropped/recreated an index.
- **Plan regressions** from changed parameter types (e.g. `setString` on a numeric column → implicit cast → index unused).
- Connection storms: many new pods each opening `minimumIdle` connections; authentication CPU.

**Example:** after a release, CPU went to 100%. `pg_stat_statements` showed a `SELECT ... FROM product WHERE id = $1` with calls up from 2,000/min to 900,000/min. A new `@ManyToOne(fetch = EAGER)` on `order_line.product` caused N+1 loading. Switching to LAZY with a fetch join brought CPU back to 35%.

## Q40. One slow query starts degrading the entire application. How could its effects spread through database and application resources?

### The chain reaction

```text
Slow query (5 s instead of 50 ms)
  -> each request holds a DB connection 100x longer
  -> Hikari pool (20 connections) fully borrowed
  -> other requests, even fast ones, WAIT for a connection (connectionTimeout 30 s)
  -> Tomcat request threads (200) all blocked waiting
  -> new HTTP requests queue, then time out at the load balancer
  -> clients and upstream services RETRY -> even more load
  -> health checks fail -> pods restarted -> cold caches, connection storms
  -> whole application "down" because of one query
```

### Spread inside the database

| Resource | How it's consumed |
|---|---|
| **CPU / I/O** | Many parallel copies of a heavy scan saturate disk and CPU; every other query slows |
| **Buffer cache** | Large scans evict hot pages; other queries now read from disk |
| **Locks** | A slow `UPDATE` or a long transaction holds row locks; others block behind it. A DDL waiting for a lock blocks **all** later queries on that table (lock queue) |
| **Connections** | DB `max_connections` reached; new connections refused |
| **MVCC / undo** | Long-running transactions stop vacuum cleanup (PostgreSQL) or grow undo (Oracle "snapshot too old"); bloat slows everything |
| **Replication** | Heavy writes increase replica lag |
| **Temp space / memory** | Big sorts/hashes spill to temp files and fill disks |

### Spread inside the application

- **Connection pool exhaustion** (the most common): all endpoints share one pool.
- **Thread pool exhaustion**: synchronous code blocks Tomcat threads; virtual threads remove the thread limit but then the **pool** becomes the bottleneck.
- **Memory**: queued requests and large result sets increase heap use and GC.
- **Retries and timeouts misaligned**: client timeout 10 s, DB query 30 s → the DB keeps working on requests nobody waits for.
- **Upstream cascade**: services calling this one hit their own timeouts and pools.

### How to contain it

1. **Statement timeouts**: `SET statement_timeout = '2s'` per role/transaction (PostgreSQL), `spring.jpa.properties.jakarta.persistence.query.timeout`, `@Transactional(timeout = 3)`, Oracle Resource Manager, SQL Server Resource Governor.
2. **Short pool `connectionTimeout`** (e.g. 2–3 s): fail fast instead of piling up.
3. **Bulkheads**: separate pools (or a semaphore) for heavy reports vs critical traffic; run reports on a replica.
4. **Circuit breakers and rate limits** (Resilience4j) on the slow endpoint.
5. **Lock timeouts** for DDL: `SET lock_timeout = '3s'` before `ALTER TABLE`.
6. Retry with **backoff and jitter**, limited attempts.
7. **Monitor** pool pending threads, DB active sessions, wait events; alert early.
8. Fix the root cause (Q36).

## Q41. HikariCP reports that connections are unavailable even though the database is reachable. How would you investigate leaks, long-held connections, and demand?

The error:

```text
HikariPool-1 - Connection is not available, request timed out after 30000ms
(total=20, active=20, idle=0, waiting=37)
```

This means all connections in **this application's pool** are borrowed, and no connection was returned within `connectionTimeout`. The DB being reachable proves nothing; the problem is how connections are **used**. There are three causes to separate.

### 1. Leaks: connections never returned

- **Symptoms:** `active` climbs and never drops, even when traffic is low; restart "fixes" it temporarily.
- **Causes:** manual JDBC code without try-with-resources; `EntityManager` created manually and not closed; streams (`Stream<Entity>` from Spring Data) not closed; exceptions skipping `close()`.
- **Detect:** set `spring.datasource.hikari.leak-detection-threshold=20000`. Hikari logs `Apparent connection leak detected` with the **stack trace of the borrower**.

### 2. Long-held connections: returned, but too late

- **Symptoms:** `active` = max during peaks, drops afterwards; usage time (`hikaricp_connections_usage_seconds`) is high.
- **Causes:**
  - `@Transactional` methods doing **remote HTTP calls, file I/O, or Kafka sends** while holding the connection.
  - Slow queries or lock waits (Q40).
  - **Open Session in View** (`spring.jpa.open-in-view=true`, the default) keeps the connection until the HTTP response is rendered once lazy loading occurs.
  - Large batch jobs in one transaction.
- **Detect:** leak detection threshold also catches these (stack trace shows the holder); APM traces show external calls inside DB spans; `pg_stat_activity` shows `idle in transaction` sessions from the app.

```sql
SELECT pid, application_name, state, now() - xact_start AS tx_age, left(query, 60)
FROM pg_stat_activity
WHERE state = 'idle in transaction'
ORDER BY tx_age DESC;
```

### 3. Demand exceeds capacity

- **Symptoms:** active = max and many waiting only at traffic peaks; queries themselves are fast; usage time per borrow is normal.
- **Causes:** more concurrent requests than connections (e.g. 200 Tomcat threads or unlimited virtual threads vs 10 connections), a new batch job sharing the pool, N+1 making each request borrow repeatedly.
- **Check:** `hikaricp_connections_pending`, acquire time, requests per second vs average DB time per request. Little's law: connections needed ≈ requests/s × DB time per request (s). 400 req/s × 0.05 s = 20 connections busy on average.

### Investigation steps

1. Enable Hikari metrics (Micrometer: `active`, `idle`, `pending`, `acquire`, `usage`, `timeout`) and logging (`com.zaxxer.hikari` DEBUG shows pool stats).
2. Set `leak-detection-threshold` temporarily to find long holders.
3. Thread dump during the incident: many threads in `HikariPool.getConnection` (waiting) vs threads in `SocketInputStream.read` (running SQL) vs threads in HTTP client calls inside transactions.
4. Database side: sessions by `application_name` and state; locks; slow queries.
5. Correlate with deployments and traffic.

### Fixes

| Cause | Fix |
|---|---|
| Leak | try-with-resources; close streams; never manage `EntityManager` manually without closing |
| Long transactions | Move remote calls **outside** `@Transactional`; split work; `spring.jpa.open-in-view=false`; statement and transaction timeouts |
| Slow queries | Index/rewrite (Q36) |
| Real demand | Increase pool **only if the DB has capacity** (Q42); cap concurrency (bulkhead) so excess requests fail fast; cache; read replicas |

## Q42. How would you size and tune a connection pool? Why might increasing its size reduce overall performance?

### Why bigger is not better

A database can only do as much **parallel work** as it has **CPU cores and disk throughput**. With 8 cores, 200 active queries don't run 25× faster than 8: they **compete** for CPU, cache and locks.

- **Context switching** and CPU scheduling overhead.
- **Lock and latch contention** on hot rows, indexes and internal structures.
- **Buffer cache thrashing**: more concurrent queries touch more pages.
- **Memory**: each PostgreSQL connection is a process with its own memory (`work_mem` per sort/hash, per query node); 1,000 connections can exhaust RAM.
- **Total connections across instances**: 30 pods × 50 = 1,500 connections; the database may refuse connections, or performance collapses.

A **smaller pool with a short queue in front** often gives **higher throughput and lower latency**: requests wait briefly in the app (cheap) instead of fighting inside the database (expensive).

### Sizing method

1. **Start from the database's capacity**, not the app's thread count. A common starting formula from the PostgreSQL community, quoted by HikariCP: `connections = (core_count × 2) + effective_spindle_count`. For a modern 16-vCPU database with SSDs: about **20–40 active connections in total**, across all application instances.
2. **Divide among instances**: 40 total ÷ 4 pods = 10 per pod. Leave headroom for migrations, admin, batch jobs and replicas.
3. **Check demand with Little's law**: concurrent connections = throughput × DB time per request. 800 req/s × 10 ms = 8 connections busy on average; add peak headroom.
4. **Load test** at expected peak: increase the pool step by step and watch throughput and p99. Stop when throughput stops rising or latency rises.
5. With many app instances or serverless: put **PgBouncer** (transaction pooling) or **RDS Proxy** in front of the database.

### Tuning HikariCP

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 10
      minimum-idle: 10                 # fixed size: no churn under bursts
      connection-timeout: 2000         # ms; fail fast, don't queue for 30 s
      max-lifetime: 1740000            # 29 min; below DB/firewall/proxy limits
      keepalive-time: 300000           # 5 min ping for idle connections
      leak-detection-threshold: 20000  # find long holders (can stay on in prod)
      pool-name: orders-db
      data-source-properties:
        reWriteBatchedInserts: true    # PostgreSQL driver batching
```

### Related tuning

- **Shorten connection hold time** (biggest win): no remote calls inside transactions, `open-in-view=false`, efficient queries. Halving hold time doubles effective capacity.
- **Separate pools** for different workloads (OLTP vs reporting vs batch) so one cannot starve another.
- **Virtual threads (Java 21+)**: thousands of concurrent requests can now reach the pool; the pool becomes the deliberate concurrency limit, so keep it sized to the DB, and consider a semaphore/bulkhead in front.
- **Monitor**: pending > 0 for long periods, acquire time p99, usage time p99, DB active sessions and CPU.

**Example:** a service had 100 connections × 12 pods against a 16-core PostgreSQL. Under load, DB CPU was 100% with heavy lock waits and p99 was 4 s. Reducing to 15 per pod and adding PgBouncer (transaction pooling, 40 server connections) brought p99 to 300 ms with **higher** throughput.

## Q43. A table contains millions of rows and receives frequent reads and writes. How would you evaluate its schema, indexes, and growth strategy?

I evaluate it in four passes: **workload → schema → indexes → growth**, using evidence from the database rather than guesses. Example table: `payment_txn`, 80 million rows, 1,500 inserts/s, 6,000 reads/s, growing 3 million rows/day.

### 1. Understand the workload

- Top queries by total time and calls (`pg_stat_statements`, AWR, Query Store), and their shapes: point lookups, ranges by date, aggregations.
- Read/write ratio and the **hot** part of the data (usually recent rows).
- Update patterns: append-only? frequent status updates? deletes?
- Table statistics: `n_tup_ins/upd/del`, `n_dead_tup`, sequential vs index scans (`seq_scan`, `idx_scan` in `pg_stat_user_tables`).

### 2. Review the schema

| Check | Why |
|---|---|
| **Data types** right-sized (`INT` vs `BIGINT`, `NUMERIC` for money, `TIMESTAMPTZ`, no `VARCHAR(4000)` everywhere) | Smaller rows = more rows per page = less I/O and memory |
| **Primary key** choice | `BIGINT` identity or time-ordered UUID (v7) keeps inserts at the end of the index; random UUIDv4 causes page splits and cache misses |
| **Wide or rarely used columns** (JSON payloads, blobs) | Move to a side table; keeps the hot table narrow |
| **Frequently updated columns** next to large rows | In PostgreSQL every update writes a new row version; consider splitting hot counters/status into a separate table, set `fillfactor` (e.g. 90) to allow HOT updates |
| **Constraints** (NOT NULL, FK, CHECK, UNIQUE) | Correctness; also help the planner |
| **Normalisation level** | Denormalise only for proven read paths |

### 3. Review the indexes

- List indexes with **size and usage**; drop unused and duplicate ones (an index on `(a)` is redundant when `(a, b)` exists).
- Make sure each top query has a matching index (Q32); look for **covering** opportunities.
- Check **bloat** and fragmentation; rebuild with `REINDEX CONCURRENTLY` (PostgreSQL 12+) or online rebuilds.
- Check **write amplification**: number of indexes × insert rate.
- Ensure FK columns are indexed.

```sql
SELECT s.indexrelname, pg_size_pretty(pg_relation_size(s.indexrelid)) AS size,
       s.idx_scan
FROM pg_stat_user_indexes s
WHERE s.relname = 'payment_txn'
ORDER BY s.idx_scan;
```

### 4. Plan for growth

- **Projection:** 3M rows/day ≈ 1.1 billion/year. Will indexes still fit in memory? Will vacuum keep up?
- **Retention policy:** how long must data stay online? Archive or delete older data.
- **Partitioning by time** (monthly): queries filtered by date touch only recent partitions; dropping a month is instant (`DETACH`/`DROP PARTITION` instead of a huge `DELETE`).
- **Autovacuum tuning** for large tables: lower `autovacuum_vacuum_scale_factor` (e.g. 0.01) so cleanup runs often enough.
- **Read scaling:** replicas for reports and read-heavy endpoints (Q45), caching for hot lookups.
- **Write scaling:** batching inserts, larger instance, then sharding only when one primary truly can't keep up (Q44).
- **Operational:** backups and restore time grow with size; test restore time; plan online schema changes (Q47).

### Outcome for the example

Dropped 3 unused indexes (write latency −25%), replaced two single-column indexes with one composite, moved the 4 KB JSON `provider_response` to a side table (table size −60%), and partitioned by month with 13 months online and older data archived to object storage.

## Q44. How do table partitioning, sharding, and replication differ? What problem does each address?

| | **Partitioning** | **Sharding** | **Replication** |
|---|---|---|---|
| What | Split **one table** into pieces **inside one database server** | Split data **across multiple database servers**, each holding a subset | **Copy the same data** to multiple servers |
| Problem solved | Very large tables: maintenance, retention, query pruning | **Write throughput and data size** beyond one server | **Read scaling, high availability**, disaster recovery |
| Scales writes? | No (same server) | **Yes** | No (all writes still go to the primary) |
| Scales reads? | Somewhat (pruning) | Yes | **Yes** |
| Complexity | Low to medium | **High** | Medium |
| Transparent to app? | Mostly yes | Usually no (routing, cross-shard queries) | Mostly (read/write routing, lag) |

### Partitioning

```sql
CREATE TABLE event_log (
    id         BIGINT GENERATED ALWAYS AS IDENTITY,
    created_at TIMESTAMPTZ NOT NULL,
    payload    JSONB,
    PRIMARY KEY (id, created_at)
) PARTITION BY RANGE (created_at);

CREATE TABLE event_log_2026_12 PARTITION OF event_log
    FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');
```

- Types: **range** (dates), **list** (region, tenant type), **hash** (spread evenly).
- Benefits: **partition pruning** (`WHERE created_at >= '2026-12-01'` reads one partition), smaller indexes per partition, **instant retention** (`DROP` a partition instead of deleting 100 million rows), per-partition maintenance.
- Watch: queries **without** the partition key scan all partitions; unique constraints must include the partition key; too many partitions (thousands) slow planning.

### Sharding

```text
             Router / application (shard key = customer_id)
         hash(customer_id) % 4
       /          |           |          \
  shard 0      shard 1     shard 2     shard 3     (separate DB servers)
```

- Choose a **shard key** that spreads load evenly and keeps most queries **within one shard** (tenant_id, customer_id).
- Problems introduced: cross-shard joins and transactions, global unique IDs, **re-sharding** when adding nodes (use consistent hashing or many logical shards mapped to fewer physical nodes), hot shards (one big tenant), operational overhead.
- Tools: Citus (PostgreSQL), Vitess (MySQL), MongoDB/Cassandra native sharding, distributed SQL (CockroachDB, YugabyteDB, Spanner) that hide sharding.
- **Last resort** for relational OLTP: first exhaust indexes, vertical scaling, replicas, caching, partitioning and archiving.

### Replication

```text
App writes -> Primary --WAL/redo/binlog stream--> Replica 1 (reads, reports)
                                               -> Replica 2 (standby in another zone)
```

- **Asynchronous** (fast writes, possible data loss on failover, **replica lag**) vs **synchronous** (no data loss, slower writes).
- Uses: read scaling, failover (RDS Multi-AZ, Patroni, Oracle Data Guard, SQL Server Always On), backups taken from replicas, reports.
- Watch: stale reads (Q45), failover handling in the app (retry, DNS change).

### Combined in real systems

A large system often uses **all three**: each shard is partitioned by month and replicated to a standby and read replicas.

## Q45. An application writes to the primary database but immediately reads stale data from a replica. How would you address this behavior?

### Why it happens

Replication is usually **asynchronous**: the primary commits and returns; the change reaches the replica milliseconds to seconds later (more under heavy load, long queries on the replica, or network issues). A read routed to the replica in that window sees old data: the user updates a profile, refreshes, and sees the old name ("**read-your-writes**" violation).

```text
t=0 ms   POST /profile  -> primary  UPDATE name='Asha R'   COMMIT
t=5 ms   GET  /profile  -> replica  SELECT name -> 'Asha'  (change arrives at t=40 ms)
```

### Options (from simplest to most complete)

| Option | How | Trade-off |
|---|---|---|
| **Route reads after writes to the primary** | Within the same request/transaction, read from primary. In Spring, `@Transactional(readOnly = true)` routes to replica via `AbstractRoutingDataSource`; write transactions use the primary | Simple; only covers the same request |
| **Sticky primary for a time window** | After a user writes, mark the session (cookie/Redis key) to read from primary for N seconds (greater than typical lag) | Easy and effective; more primary load |
| **Return the written data** | API responds with the updated resource; UI doesn't re-read immediately | No extra DB load; covers the common case |
| **Lag-aware routing** | Monitor lag (`pg_stat_replication.replay_lag`, `Seconds_Behind_Source`); route to primary if lag exceeds a threshold | Needs monitoring integration |
| **Causal consistency with positions** | Store the primary's commit position after a write (PostgreSQL LSN `pg_current_wal_lsn()`, MySQL GTID). Before reading on a replica, check `pg_last_wal_replay_lsn() >= LSN` (or MySQL `WAIT_FOR_EXECUTED_GTID_SET`), else wait briefly or use primary | Precise; more complex |
| **Synchronous replication** | `synchronous_commit = remote_apply` (PostgreSQL) so commits wait until the replica applied the change | Strong; higher write latency, availability risk if the replica is down |
| **Use a database with built-in read-your-writes** | Aurora/AlloyDB readers have low lag; distributed SQL databases offer consistent reads | Platform change |

### Spring routing example

```java
public class ReadWriteRoutingDataSource extends AbstractRoutingDataSource {
    @Override
    protected Object determineCurrentLookupKey() {
        boolean readOnly = TransactionSynchronizationManager.isCurrentTransactionReadOnly();
        boolean stickyPrimary = PrimaryStickiness.isActiveForCurrentUser();
        return (readOnly && !stickyPrimary) ? "replica" : "primary";
    }
}
// Wrap it in LazyConnectionDataSourceProxy so the routing decision happens
// when the first statement runs, after the transaction's readOnly flag is set.
```

### Decide per use case

- **Must be fresh**: balances, payment status, a user's own just-saved data → primary or position-aware reads.
- **Can be slightly stale**: product listings, reports, other users' public content → replica.

## Q46. How would you implement efficient database pagination over a very large table? Compare offset-based and keyset approaches.

### Offset pagination

```sql
SELECT id, created_at, total
FROM orders
WHERE customer_id = :cid
ORDER BY created_at DESC, id DESC
LIMIT 20 OFFSET 100000;
```

- The database must **find and discard 100,000 rows** before returning 20: cost grows linearly with page number. Page 1: 1 ms; page 5,000: seconds.
- **Unstable under writes**: if a new order arrives while the user is reading, everything shifts by one: the user sees a **duplicate** or **misses** a row on the next page.
- Advantage: jump to any page number; simple; works with Spring Data `Pageable`.

### Keyset (seek / cursor) pagination

Remember the **last row's sort key** and continue **after** it:

```sql
-- first page
SELECT id, created_at, total
FROM orders
WHERE customer_id = :cid
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- next page: last row was (created_at = '2026-11-02 10:15:00', id = 98765)
SELECT id, created_at, total
FROM orders
WHERE customer_id = :cid
  AND (created_at, id) < (:lastCreatedAt, :lastId)     -- row-value comparison
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

With an index on `(customer_id, created_at DESC, id DESC)`, every page is an index **seek + 20 rows**: constant time on page 1 or page 1,000,000.

```text
Index (customer_id=42, created_at DESC, id DESC)
... (2026-11-03, 99001) (2026-11-02, 98765) | (2026-11-02, 98760) (2026-11-01, 97000) ...
                         ^ last row of page   ^ seek starts here for the next page
```

- Row-value comparison `(a, b) < (x, y)` works in PostgreSQL, MySQL 8 and Oracle 23ai; in SQL Server/older Oracle write it out: `created_at < :x OR (created_at = :x AND id < :y)`.
- The sort must be **unique** (tie-breaker `id`), else rows with equal timestamps are skipped or repeated.
- Expose an **opaque cursor** in the API: Base64 of `{"createdAt": "...", "id": 98765}` (optionally signed), returned as `nextCursor`.
- Spring Data supports it: `Window<T>` with `ScrollPosition.keyset()` (Spring Data 3.1+).

### Comparison

| | Offset | Keyset |
|---|---|---|
| Deep page performance | Degrades linearly | **Constant** |
| Consistency with concurrent inserts/deletes | Duplicates/missed rows | **Stable** |
| Jump to page N | **Yes** | No (only next/previous) |
| Total count / page numbers | Easy (but `COUNT(*)` over millions is itself slow) | Usually omitted |
| Sort by any column | Easy | Needs an index matching the sort and a unique tie-breaker |
| Best for | Small datasets, admin screens with page numbers | Infinite scroll, APIs, exports, batch processing |

### Practical tips

- Avoid exact total counts on huge tables: show "more than 10,000" or an estimate (`pg_class.reltuples`).
- For batch jobs that process a whole table, use keyset by primary key (`WHERE id > :last ORDER BY id LIMIT 5000`).
- Limit the maximum page size (e.g. 100).

## Q47. Add a new column to a table containing 300 million rows without an unacceptable interruption to service. What database-specific behavior would you verify first?

### What to verify first: does `ADD COLUMN` rewrite the table, and what lock does it take?

| Database | Behaviour |
|---|---|
| **PostgreSQL 11+** | `ADD COLUMN` nullable, or with a **constant default** (`DEFAULT 'NEW'`, even `NOT NULL DEFAULT 0`): **metadata-only**, instant. A **volatile** default (`DEFAULT gen_random_uuid()`, `clock_timestamp()`) **rewrites the whole table**. Changing a column type usually rewrites. Every `ALTER TABLE` takes an **ACCESS EXCLUSIVE** lock, even if only briefly |
| **MySQL 8.0.12+ (InnoDB)** | `ALGORITHM=INSTANT` for adding columns (at any position from 8.0.29); otherwise `INPLACE`/`COPY` may rebuild the table. Specify `ALGORITHM=INSTANT, LOCK=NONE` so it **fails instead of silently copying**. Large tables are often changed with **gh-ost** or **pt-online-schema-change** |
| **Oracle 11g+** | `ADD COLUMN ... DEFAULT x NOT NULL` is metadata-only (12c extended this to nullable columns with defaults). Online redefinition (`DBMS_REDEFINITION`) for bigger changes |
| **SQL Server 2012+ Enterprise** | Adding a `NOT NULL` column with a runtime-constant default is metadata-only; otherwise size-of-data operation |

### The hidden danger: the lock queue

Even an instant `ALTER` needs a brief exclusive lock. If a **long-running query or transaction** is using the table, the `ALTER` waits, and **every new query queues behind the `ALTER`**. The application freezes although the change itself is instant.

```sql
SET lock_timeout = '3s';            -- give up quickly instead of blocking everyone
SET statement_timeout = '15s';
ALTER TABLE orders ADD COLUMN channel VARCHAR(20);   -- retry if lock_timeout hits
```

Check for long transactions before running (`pg_stat_activity`), and retry with backoff.

### Safe multi-step pattern (expand → migrate → contract)

**Step 1 (expand):** add the column as **nullable** without a volatile default. Instant.

**Step 2 (deploy code):** the application writes the new column for new and updated rows, and tolerates NULL when reading.

**Step 3 (backfill):** fill old rows in batches with throttling (Q48).

**Step 4 (constrain):** add `NOT NULL` safely. In PostgreSQL, a plain `SET NOT NULL` scans the table under an exclusive lock, so first add a `CHECK (channel IS NOT NULL) NOT VALID` constraint (instant), then `VALIDATE CONSTRAINT` (scans without blocking writes), then `SET NOT NULL` (PostgreSQL 12+ uses the validated check and skips the scan), then drop the check.

**Step 5 (index if needed):** `CREATE INDEX CONCURRENTLY` (PostgreSQL), `ONLINE = ON` (SQL Server Enterprise), `ONLINE` (Oracle Enterprise), `ALGORITHM=INPLACE, LOCK=NONE` (MySQL).

### Also verify

- **Replication** impact: a table rewrite generates huge WAL/binlog; replicas lag; MySQL replicas apply DDL single-threaded.
- **ORM/application compatibility**: old app versions must work with the new schema during rolling deploys (Hibernate `ddl-auto=validate` will fail if entities don't match; `SELECT *` mappings).
- **Disk space** if a rewrite happens (needs room for a full copy).
- **Rehearse** on a production-sized copy and measure lock and duration.
- **Migration tooling**: Flyway/Liquibase scripts, with `CREATE INDEX CONCURRENTLY` outside a transaction (Flyway: non-transactional migration).

## Q48. How would you backfill a large table while new writes continue, controlling load and supporting safe resumption after failure?

Example: fill `orders.channel` for 300 million existing rows, while the app keeps inserting and updating orders.

### Principles

1. **Small batches**, each in its **own short transaction** (e.g. 5,000 rows): short locks, small undo/WAL, no long transaction blocking vacuum.
2. **Keyset iteration by primary key**, not `OFFSET`.
3. **Idempotent updates**: running a batch twice is harmless (`WHERE channel IS NULL`).
4. **Checkpointing**: store progress so a restart continues where it stopped.
5. **Throttling**: pause between batches; slow down automatically when replica lag, CPU or latency rises.
6. **Don't overwrite new writes**: the application already writes the column for new/updated rows (Q47 step 2); the backfill only touches rows still NULL.

### Progress table

```sql
CREATE TABLE backfill_job (
    job_name     VARCHAR(100) PRIMARY KEY,
    last_id      BIGINT       NOT NULL,
    max_id       BIGINT       NOT NULL,     -- snapshot of max(id) at start
    rows_done    BIGINT       NOT NULL DEFAULT 0,
    status       VARCHAR(20)  NOT NULL,     -- RUNNING / PAUSED / DONE / FAILED
    updated_at   TIMESTAMPTZ  NOT NULL DEFAULT now()
);
```

### One batch (PostgreSQL)

```sql
WITH batch AS (
    SELECT id FROM orders
    WHERE id > :lastId AND id <= :maxId
    ORDER BY id
    LIMIT 5000
),
upd AS (
    UPDATE orders o
    SET channel = CASE WHEN o.source_app LIKE 'ios%' OR o.source_app LIKE 'android%'
                       THEN 'MOBILE' ELSE 'WEB' END
    FROM batch b
    WHERE o.id = b.id AND o.channel IS NULL
    RETURNING o.id
)
SELECT (SELECT max(id) FROM batch) AS new_last_id,
       (SELECT count(*) FROM upd)   AS updated;
-- same transaction:
-- UPDATE backfill_job SET last_id = :newLastId, rows_done = rows_done + :updated
```

### Driver loop (Java, simplified)

```java
while (true) {
    BatchResult r = tx.execute(s -> backfillDao.runBatch(job.lastId(), job.maxId(), 5_000));
    if (r.newLastId() == null) { jobDao.markDone(JOB); break; }   // no rows left
    job = job.withLastId(r.newLastId());
    if (health.replicaLagSeconds() > 5 || health.dbCpu() > 0.7) {
        Thread.sleep(Duration.ofSeconds(30));        // back off under pressure
    } else {
        Thread.sleep(Duration.ofMillis(100));        // steady pacing
    }
    if (jobDao.isPauseRequested(JOB)) break;         // operator kill switch
}
```

Rows inserted after the job started (id > max_id) were written with `channel` already set by the new code, so they don't need the backfill.

### Safety and operations

- Run as a **single controlled worker** (or partitioned ID ranges across workers with care); use a lock (`ShedLock`, advisory lock) so two instances don't run the same job.
- **Rate**: start low (1,000 rows/s), watch, then increase.
- **Monitoring**: progress percentage, rows/s, ETA, DB CPU, replica lag, application p99.
- **Vacuum/bloat**: each updated row creates a dead version in PostgreSQL; let autovacuum keep up (or run `VACUUM` between phases).
- **Triggers and CDC**: updates fire triggers and produce CDC events (Debezium); consumers may see 300 million change events. Consider disabling the CDC capture for that column/session or warn consumers.
- **Verification**: `SELECT count(*) FROM orders WHERE channel IS NULL` = 0 at the end, plus sampling checks.
- **Rollback plan**: the old column/logic still exists; the new column can be ignored.

## Q49. An application moves from MySQL or SQL Server to Oracle. What SQL, data-type, schema, and application assumptions would you review?

### SQL differences

| Area | MySQL / SQL Server | Oracle |
|---|---|---|
| Row limiting | `LIMIT n OFFSET m` / `TOP n`, `OFFSET...FETCH` | `OFFSET m ROWS FETCH NEXT n ROWS ONLY` (12c+); older: `ROWNUM` |
| Empty string | `''` is a value, different from NULL | **`''` is NULL**: `WHERE name = ''` never matches; NOT NULL columns reject `''` |
| String concat | `CONCAT()`; SQL Server `+` | Double-pipe operator or `CONCAT` (two args) |
| Identifiers | Backticks / `[brackets]`; case-insensitive in many setups | Double quotes; unquoted names **uppercased**; max 128 bytes (12.2+), 30 in older versions |
| Dates | `NOW()`, `GETDATE()`, `DATEADD` | `SYSDATE`, `SYSTIMESTAMP`, `ADD_MONTHS`, interval arithmetic; `DATE` **includes time** |
| Boolean | `BOOLEAN`/`BIT` | No SQL `BOOLEAN` column before **23ai**: use `NUMBER(1)` or `CHAR(1)` with a CHECK |
| `SELECT` without table | `SELECT 1` | `SELECT 1 FROM dual` (23ai allows omitting `FROM dual`) |
| Upsert | `INSERT ... ON DUPLICATE KEY UPDATE` / `MERGE` | `MERGE` |
| Auto-increment | `AUTO_INCREMENT` / `IDENTITY` | `GENERATED ... AS IDENTITY` (12c+) or sequences |
| Case-sensitive comparison | Often case-insensitive collation by default | **Case-sensitive** by default |
| Group by | MySQL allows non-aggregated columns not in `GROUP BY` (if `ONLY_FULL_GROUP_BY` off) | Strict |
| Transactions and DDL | SQL Server DDL is transactional | **DDL auto-commits** (implicit commit before and after) |
| Isolation/locking | SQL Server default READ COMMITTED with locking reads (unless RCSI) | Read Committed with **multi-version reads**: readers never block writers |

### Data types

| From | Oracle | Check |
|---|---|---|
| `VARCHAR(n)` | `VARCHAR2(n CHAR)` | Byte vs **character** semantics for multi-byte text; max 4000 bytes (32767 with `MAX_STRING_SIZE=EXTENDED`) |
| `TEXT` / `NVARCHAR(MAX)` | `CLOB` / `NCLOB` | CLOBs can't be used in some comparisons, `DISTINCT`, `GROUP BY` |
| `INT`, `BIGINT`, `DECIMAL` | `NUMBER(p,s)` | JDBC returns `BigDecimal` for `NUMBER` unless mapped; map to `Long`/`Integer` explicitly |
| `DATETIME`, `DATETIME2` | `DATE` (seconds) / `TIMESTAMP` (fractional) | Precision and time zones (`TIMESTAMP WITH TIME ZONE`) |
| `BIT`/`BOOLEAN` | `NUMBER(1)` / `BOOLEAN` (23ai) | JPA `@Convert` or Hibernate dialect mapping |
| `UNIQUEIDENTIFIER` | `RAW(16)` or `VARCHAR2(36)` | Conversion and index size |
| `JSON` | `JSON` (21c+), or `CLOB` with `IS JSON` check | Query syntax differs (`JSON_VALUE`) |

### Schema and objects

- **Stored procedures, triggers, functions**: T-SQL / MySQL routines must be rewritten in **PL/SQL**; error handling and temp tables differ (Oracle global temporary tables, or private temporary tables in 18c+).
- Sequences/identity: set start values above migrated max IDs.
- Index differences: function-based indexes, no filtered indexes (use function-based tricks), different collation behaviour for case-insensitive search (`NLS_SORT`, `NLS_COMP` or `UPPER()` indexes).
- **Character set**: `AL32UTF8` recommended; check length semantics.
- Reserved words that are valid names elsewhere (`LEVEL`, `COMMENT`, `SIZE`, `UID`).

### Application assumptions

- **Hibernate dialect** and Spring Boot properties (`OracleDialect`), ID generation strategy (`SEQUENCE` with `allocationSize` matching the sequence `INCREMENT BY`).
- Native queries and `@Query(nativeQuery = true)`: syntax differences above.
- Code that relies on `''` vs NULL, case-insensitive matching, implicit commits, or `LIMIT`.
- **Batch inserts** and `getGeneratedKeys` behaviour with the Oracle JDBC driver.
- Connection pool validation (`isValid`), Oracle-specific features (UCP, FAN for RAC/Data Guard failover).
- **Performance**: different optimizer; collect statistics, check plans of top queries, bind variables (Oracle relies heavily on shared cursors; literals cause hard parses).
- Licensing and features: partitioning, online index rebuild and some features are **Enterprise Edition options**.

### Migration approach

Inventory schema and SQL (tools: **Oracle SQL Developer Migration Workbench**, **AWS SCT** for the reverse direction), convert schema, migrate data with validation (row counts, checksums), run the full automated test suite against Oracle, run performance tests on production-sized data, then cut over with CDC (GoldenGate, DMS) to keep downtime low.

## Q50. Explain a database schema and optimization decision from your project. What alternatives did you consider, and what evidence showed the chosen approach worked?

Use a structure the interviewer can follow: **context → problem with numbers → options → decision → evidence → what I'd do differently**. Below is an example answer you can adapt to your own project (replace numbers and names with yours).

### Context

> "In our payments platform (Spring Boot 3, PostgreSQL 15 on RDS, about 1,200 TPS at peak), the `payment_txn` table held 900 million rows and grew by 4 million a day. The merchant portal's transaction search, filtered by merchant and date range and sorted by newest first, had a p99 of **6.5 seconds**. Nightly retention deletes ran for 5 hours, caused replica lag up to 20 minutes, and created heavy bloat."

### Problem with evidence

> "`pg_stat_statements` showed the search query was 38% of total DB time. `EXPLAIN (ANALYZE, BUFFERS)` showed a bitmap scan across two single-column indexes (`merchant_id`, `created_at`) reading about 400,000 heap pages per query, then sorting. The table and its 11 indexes were 2.1 TB."

### Options considered

| Option | Pros | Cons | Decision |
|---|---|---|---|
| Bigger instance | Quick | Cost ×2, doesn't fix the scan pattern or retention | Rejected |
| Move search to Elasticsearch | Flexible search | New system, sync lag, operational cost; most queries were simple | Deferred |
| **Composite covering index + keyset pagination** | Targets the actual access pattern | Index build time on a huge table | **Chosen** |
| **Monthly range partitioning on `created_at`** | Pruning, instant retention via `DROP PARTITION` | PK must include `created_at`; migration effort | **Chosen** |
| Sharding by merchant | Scales writes | Overkill at 1,200 TPS; cross-merchant reporting harder | Rejected |

### What we did

1. Created the new partitioned table `payment_txn_p` (monthly partitions), with PK `(id, created_at)` and index `(merchant_id, created_at DESC, id DESC) INCLUDE (amount, status, currency)`.
2. **Dual-write** from the application for new rows, and **backfilled** history month by month in batches with throttling on replica lag (Q48).
3. Verified with row counts and checksums per month, switched reads behind a feature flag, then swapped table names in a short maintenance window.
4. Replaced the portal's OFFSET paging with **keyset cursors** (Q46).
5. Dropped 5 unused indexes (identified with `idx_scan = 0` over 30 days).
6. Retention became `DETACH PARTITION` + archive to S3 (Parquet) + `DROP`.

### Evidence it worked

| Metric | Before | After |
|---|---|---|
| Search p99 | 6.5 s | **45 ms** |
| Buffers per search | ~400,000 pages | ~60 pages |
| Share of total DB time | 38% | 2% |
| Retention job | 5 h, 20 min replica lag | **seconds**, no lag |
| Table + index size online | 2.1 TB | 0.9 TB (13 months online) |
| Insert latency p99 | 9 ms | 6 ms (fewer indexes) |

Measured with `pg_stat_statements` before/after, RDS Performance Insights, and the portal's p99 from Micrometer/Grafana over two weeks, including month-end peaks.

### Lessons

> "I would add partitioning earlier, when the table was 100 million rows, because migrating at 900 million needed six weeks of careful backfill. I'd also add a query-review step for new endpoints so access patterns are matched to indexes before release."

### Tips for your own answer

- Use **real numbers** (before and after) and name the **tools** that produced them.
- Show **alternatives and why they lost**; that's what makes it a lead-level answer.
- Mention **risk management**: rollout plan, verification, rollback.
- Be honest about **trade-offs** you accepted (e.g. partition key in the PK, dual-write complexity).
