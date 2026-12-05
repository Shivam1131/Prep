# System Design Study Notes

**Day 3: Databases I (SQL)**

## Syllabus for Day 3: Databases I (SQL)

Each day follows the same 2-hour split: 45 min learn, 45 min practice, 30 min notes.

### Topics

- ACID in plain English
- How indexes work (B-tree), composite indexes, covering indexes, clustered vs non-clustered indexes, and why indexes on low-cardinality or long columns can hurt
- Query tuning basics: reading an EXPLAIN plan, avoiding N+1 queries
- Transaction isolation levels: read committed, repeatable read, serializable, and the problems each prevents (dirty read, non-repeatable read, phantom)
- Normalisation vs denormalisation: when to break the rules
- Soft delete vs hard delete

### Practice

- Design the schema and indexes for an e-commerce orders table.
- Take a slow query and explain how you'd speed it up.

### You're done when

You can explain what happens inside the database when two users update the same row at once.

## Concept 1: ACID in Plain English

### The idea in one line

ACID is a set of **4 promises** a database makes so that your data stays correct, even when things crash or many people use it at once.

### Simple example: a bank transfer

You send ₹1,000 from Account A to Account B. Two steps happen:

1. Subtract ₹1,000 from A
2. Add ₹1,000 to B

Together, these two steps are called a **transaction**. ACID makes sure that transaction is safe.

### The 4 letters

#### A: Atomicity ("all or nothing")

Either **every step** of the transaction happens, or **none** of it does.

**Before (no atomicity):** the server crashes after step 1. A lost ₹1,000, B got nothing. Money vanished.

**After (with atomicity):** the database sees the transaction didn't finish and **rolls back** step 1. A still has the ₹1,000.

#### C: Consistency ("rules are never broken")

The database moves from one **valid state** to another. Your rules (constraints) always hold.

**Example rules:**

- Balance can't go negative
- Every order must belong to a real customer
- Email must be unique

If a transaction would break a rule, it's **rejected**.

#### I: Isolation ("transactions don't step on each other")

When many transactions run at the same time, each behaves **as if it were running alone**.

**Example:** two people book the last seat at the same moment. Isolation makes sure they don't both succeed. One goes first, and the other sees the seat is gone.

*(We'll go deeper on isolation levels later today.)*

#### D: Durability ("once saved, it stays saved")

After the database says "committed," the data **survives crashes and power cuts**.

**How:** the database first writes the change to a **log on disk** (the write-ahead log), so it can recover after a crash.

### Quick summary

| Letter | Promise | One-line example |
|---|---|---|
| **Atomicity** | All or nothing | Transfer never leaves half the money moved |
| **Consistency** | Rules always hold | Balance never goes negative |
| **Isolation** | Parallel transactions don't clash | Two buyers can't take the same last item |
| **Durability** | Committed data is never lost | Data survives a crash |

### What it looks like in code (Java and SQL)

**Before (no transaction):** each statement is saved on its own.

```
UPDATE accounts SET balance = balance - 1000 WHERE id = 'A';
-- crash here = money lost
UPDATE accounts SET balance = balance + 1000 WHERE id = 'B';
```

**After (with a transaction):** both steps succeed together or fail together.

```
BEGIN;
UPDATE accounts SET balance = balance - 1000 WHERE id = 'A';
UPDATE accounts SET balance = balance + 1000 WHERE id = 'B';
COMMIT;   -- or ROLLBACK if anything failed
```

In Spring, the same idea is just an annotation:

```
@Transactional
public void transfer(String from, String to, long amount) {
    accountRepo.debit(from, amount);
    accountRepo.credit(to, amount);
}
```

If either call throws a runtime exception, Spring rolls back both.

### Why this matters in system design

- Use a **relational (SQL) database** when you need strong guarantees, like payments, orders, and inventory.
- Many NoSQL databases relax some of these promises for speed and scale (we'll see this on Day 4).
- ACID works **inside one database**. Once your data spans multiple services, you need other patterns like Saga (Week 2).

### Before/after: how an answer sounds

**Before**

> "We'll store payments in a database."

**After**

> "Payments go in a relational database with ACID transactions, so a debit and credit either both happen or neither does, and committed data survives a crash."

### Remember this

- **A**tomicity = all or nothing.
- **C**onsistency = rules always hold.
- **I**solation = parallel transactions don't clash.
- **D**urability = committed means saved forever.

### Quick self-check

A server crashes **after** subtracting from Account A but **before** adding to Account B. Which ACID property saves you, and how?

*(Answer: **Atomicity.** The database rolls back the incomplete transaction, so A's money is restored.)*

## Concept 2 (Part 1 of 4): Indexes, What They Are and How a B-Tree Works

### The idea in one line

An index is like the **index at the back of a book**. Instead of reading every page to find a topic, you look it up and jump straight to the right page.

### The problem: searching without an index

You have an `orders` table with **10 million rows**, and you run:

```
SELECT * FROM orders WHERE user_id = 42;
```

Without an index, the database has to check **every single row**, from the first to the last. This is called a **full table scan**.

- 10 million rows checked to find maybe 20 matches.
- It gets slower as the table grows.

### The fix: create an index

```
CREATE INDEX idx_orders_user_id ON orders(user_id);
```

Now the database keeps a **separate, sorted structure** of `user_id` values, each pointing to its row. To find user 42, it looks in the index and jumps directly to those rows.

**Before (no index):** 10 million rows scanned, takes seconds.

**After (with index):** about 3-4 steps in the index, takes milliseconds.

### How it works: the B-tree

Most SQL indexes are stored as a **B-tree**, a sorted tree where each level narrows down the search.

```
                [ 100 | 200 ]                 <- top (root)
               /      |      \
      [ 30 | 60 ]  [ 130 | 160 ]  [ 230 | 260 ]   <- middle
        /  |  \       /  |  \        /  |  \
     leaf leaf leaf  leaf leaf leaf  leaf leaf leaf  <- leaves (rows)
```

**Finding the value 160:**

1. At the top: 160 is between 100 and 200, so go to the middle child.
2. In the middle: 160 matches the second slot, so go down.
3. At the leaf: found it, and it points to the row.

Each step **throws away most of the remaining data**, like a number guessing game ("higher or lower?").

### Why it's so fast

Each node holds **hundreds** of keys, not just 2 or 3 like the picture. So the tree stays very **shallow**.

| Rows in table | Tree levels (approx.) |
|---|---|
| 1 thousand | 2 |
| 1 million | 3 |
| 100 million | 4 |

So even for 100 million rows, the database needs only about **4 lookups**. That's why indexes make such a huge difference.

### What a B-tree index is good at

Because the keys are **sorted**, it handles more than exact matches:

| Query | Helped? |
|---|---|
| `WHERE user_id = 42` (exact match) | Yes |
| `WHERE price BETWEEN 100 AND 500` (range) | Yes |
| `WHERE created_at > '2026-01-01'` | Yes |
| `ORDER BY created_at` (sorting) | Yes, rows are already in order |
| `WHERE name LIKE 'Ravi%'` (starts with) | Yes |

### Good to know

- The **primary key** is indexed automatically.
- A **UNIQUE** constraint creates an index too (that's how the database checks for duplicates quickly).
- An index is **extra data on disk**, kept in sync with the table. (This has a cost, which we'll cover in Part 3.)

### Before/after: how an answer sounds

**Before**

> "The query is slow, so we'll add more servers."

**After**

> "The query scans the whole orders table. Adding a B-tree index on `user_id` turns it into about 4 lookups, so it should drop from seconds to milliseconds."

### Remember this

- **Index = sorted lookup structure** that avoids scanning the whole table.
- **B-tree** = shallow sorted tree, so even 100 million rows need about 4 steps.
- It helps with **exact matches, ranges, and sorting**.

### Quick self-check

A table has 50 million rows, and a query filters by `email`. There's no index on `email`. What does the database do, and what would you do about it?

*(Answer: It does a **full table scan**, checking all 50 million rows. Create an index on `email`, ideally a unique one, so lookups take about 4 steps.)*

## Concept 2 (Part 2 of 4): Composite and Covering Indexes

### The idea in one line

A **composite index** covers **more than one column**. A **covering index** contains **everything the query needs**, so the database never has to look at the table at all.

### Composite index (one index, several columns)

You often filter on two columns together:

```
SELECT * FROM orders
WHERE user_id = 42 AND status = 'SHIPPED';
```

Instead of two separate indexes, create one on both:

```
CREATE INDEX idx_orders_user_status ON orders(user_id, status);
```

### Think of it like a phone book

A phone book is sorted by **last name, then first name**.

- Find "Sharma, Ravi": very fast (both parts used).
- Find all "Sharma": very fast (first part only).
- Find everyone named "Ravi" (any last name): **slow**. The book isn't sorted by first name, so you'd read the whole thing.

A composite index works the same way.

### The leftmost prefix rule

An index on `(user_id, status, created_at)` is sorted by `user_id` first, then `status`, then `created_at`.

| Query filters on | Uses the index? |
|---|---|
| `user_id` | Yes |
| `user_id` + `status` | Yes |
| `user_id` + `status` + `created_at` | Yes (best) |
| `status` only | **No** (skips the first column) |
| `created_at` only | **No** |
| `user_id` + `created_at` (skipping `status`) | Partly (only the `user_id` part helps) |

**Rule:** the index helps only if your query uses the columns **from the left, without skipping**.

### Column order matters

Which column goes first?

1. Put columns used with **equals (`=`)** first.
2. Put the **range column** (`>`, `<`, `BETWEEN`) **last**.
3. Among equals columns, put the more selective one first (the one that narrows down the most rows).

**Example:** `WHERE user_id = 42 AND created_at > '2026-01-01'`

**Before (wrong order):** `(created_at, user_id)`. The database narrows by date range first, which still leaves many rows, and then checks each user.

**After (right order):** `(user_id, created_at)`. It jumps to user 42, and the dates are already sorted inside that user's entries.

### Covering index (no trip to the table)

Normally the database does two steps:

1. Find the match in the index.
2. Go to the table to fetch the other columns (an extra lookup per row).

If the index **already contains every column the query asks for**, step 2 is skipped. This is called an **index-only scan**, and it's much faster.

**Example query:**

```
SELECT status, total FROM orders WHERE user_id = 42;
```

**Before:** index on `(user_id)`. The database finds the rows, then visits the table for `status` and `total`.

**After:** a covering index:

```
CREATE INDEX idx_orders_cover ON orders(user_id, status, total);
```

Everything needed (`user_id`, `status`, `total`) is already in the index, so **no table visit**.

**Catch:** `SELECT *` usually can't be covered, because it asks for every column. Select only the columns you need.

### Quick comparison

|   | Single-column | Composite | Covering |
|---|---|---|---|
| Columns | 1 | 2 or more | Everything the query needs |
| Helps with | One filter | Several filters together | Skipping the table lookup |
| Main rule | None | Leftmost prefix, equals first, range last | Select only needed columns |

### Before/after: how an answer sounds

**Before**

> "We'll add an index on every column that's used in a query."

**After**

> "The query filters by user and status and sorts by date, so I'll add a composite index on `(user_id, status, created_at)`, with the equality columns first and the range column last. For the order list screen, I can make it covering by including `total`, which avoids table lookups."

### Remember this

- **Composite** = one index on several columns, and **order matters**.
- **Leftmost prefix rule:** you can't skip the first column.
- **Equals columns first, range column last.**
- **Covering** = the index has everything the query needs, so no table visit.

### Quick self-check

You have an index on `(user_id, status)`. A query filters **only by** **`status`**. Will it use the index well?

*(Answer: **No.** It skips the first column, `user_id`, so the leftmost prefix rule isn't met. You'd need an index that starts with `status`, or add `user_id` to the query.)*

## Concept 2 (Part 3 of 4): When Indexes Hurt

### The idea in one line

An index is **not free**. It speeds up reads but slows down writes and uses space, so add indexes **on purpose**, not everywhere.

### Cost 1: Writes get slower

Every time you `INSERT`, `UPDATE`, or `DELETE`, the database must update the table **and every index** on it.

**Example:** an `orders` table with 6 indexes.

- One `INSERT` = 1 table write + 6 index updates = **7 writes**.

**Before (1 index):** fast inserts, but some reads are slow.

**After (10 indexes):** reads are fast, but inserts and updates crawl.

This matters most for **write-heavy tables** like logs, events, and payments.

### Cost 2: Extra storage

Each index is a separate structure on disk (and often in memory). On a big table, indexes can be as large as the table itself.

More indexes mean:

- More disk space
- Less memory left to cache the data that really matters
- Slower backups and replication

### Problem: Low-cardinality columns

**Cardinality** = how many different values a column has.

- `user_id`: millions of different values (**high cardinality**)
- `is_active`: only true or false (**low cardinality**)
- `gender`, `status` with 3 values: low cardinality

**Why it's a poor index:** if half the table is `is_active = true`, the index points to 5 million rows. The database would jump back and forth between the index and the table 5 million times, which is **slower** than just scanning the table. So the database usually **ignores** such an index.

**Fix:**

- Don't index it alone.
- Put it **inside a composite index** after a high-cardinality column, like `(user_id, status)`.
- For rare values (like `status = 'FAILED'` being 0.1% of rows), a **partial index** helps, because it indexes only those rows:

```
CREATE INDEX idx_failed ON orders(created_at) WHERE status = 'FAILED';
```

### Problem: Long columns

Indexing a long `VARCHAR(1000)` or a big text column makes each index entry large.

- Fewer entries fit per page, so the tree gets **taller and bigger**.
- More memory, slower lookups, slower writes.

**Fix:**

- Index a **short prefix** or a **hash** of the value instead.
- Use full-text search (like Elasticsearch) for searching inside long text.
- Prefer short, fixed-size keys, like numbers or UUIDs stored in compact form.

### Problem: Queries that can't use the index

Even with the right index, some queries **skip** it.

| Query | Why it fails | Fix |
|---|---|---|
| `WHERE LOWER(email) = 'a@x.com'` | A function on the column hides it from the index | Store lowercase, or create a function-based index |
| `WHERE name LIKE '%kumar'` | Leading wildcard, so the sorted order doesn't help | Use full-text search, or avoid the leading `%` |
| `WHERE user_id = '42'` when `user_id` is a number | Type mismatch can force conversion | Match the column type |
| `WHERE price + 10 > 100` | Math on the column | Write `price > 90` |

**Simple rule:** keep the **indexed column bare** on one side of the comparison.

### Problem: Unused and duplicate indexes

- An index on `(user_id)` is **redundant** if you already have `(user_id, status)`, because the second one covers the first.
- Some indexes are added once and **never used again**.

Check usage statistics and **drop** indexes nobody uses.

### When to add an index (quick checklist)

- Columns used often in `WHERE`, `JOIN`, and `ORDER BY`
- The table is **read-heavy** and large
- The column has **high cardinality**
- The query is slow and the plan shows a full table scan

### When to be careful

- Write-heavy tables
- Small tables (a few thousand rows scan fast anyway)
- Low-cardinality columns
- Very wide columns

### Before/after: how an answer sounds

**Before**

> "I'll index every column so all queries are fast."

**After**

> "I'll index only columns used in filters and joins. This table is write-heavy, so I'll keep it to two well-chosen composite indexes, avoid indexing the low-cardinality status column alone, and drop any index that the usage stats show is unused."

### Remember this

- Indexes **speed up reads but slow down writes** and use space.
- **Low-cardinality** and **long** columns make poor indexes.
- Don't wrap the indexed column in a function.
- Index **on purpose**, and remove unused ones.

### Quick self-check

A table has a column `is_deleted` (true or false, with 99% false). Is a plain index on `is_deleted` a good idea?

*(Answer: **No.** It has only two values, so the index barely narrows anything and the database would likely ignore it. A **partial index** on the rare value, or a composite index with a high-cardinality column first, works better.)*

## Concept 2 (Part 4 of 4): Clustered vs Non-Clustered Indexes

### The idea in one line

- A **clustered index** decides **how the table's rows are physically stored**. The rows themselves are kept in the index's order.
- A **non-clustered index** (also called a **secondary index**) is a **separate structure** that points to where the rows are.

### Two everyday pictures

**A phone book (clustered):** the entries are the book, and they are sorted by last name. Find "Sharma" and you are already looking at the full entry. There is no second step.

**The index at the back of a textbook (non-clustered):** it lists topics and page numbers. You look up "caching," get a page number, and then **flip to that page**. That is two steps.

A table can be sorted in only **one** way, so you can have only **one** clustered index. You can have **many** non-clustered ones.

### Clustered index

#### How it works

The B-tree from Part 1 is built on the clustered key, and the **leaf level holds the full rows**, not just pointers.

```
Clustered index on id (the table IS this tree)

            [ 100 | 200 ]
           /      |      \
   [ id 1..99 ] [ id 100..199 ] [ id 200..299 ]   <- leaves
     full rows     full rows        full rows
   (1, Ravi, Pune, ...)
```

Rows with nearby key values sit **next to each other on disk**.

#### What it is good at

| Benefit | Why |
|---|---|
| **Fast lookup by the clustered key** | One tree search, and the full row is right there |
| **Fast range scans** | `WHERE id BETWEEN 1000 AND 2000` reads **neighbouring pages** in order |
| **Fast ordering** | `ORDER BY id` needs no sort, because the rows are already in that order |
| **No extra lookup** | The index leaf is the data |

#### What it costs

| Cost | Why |
|---|---|
| **Only one per table** | Rows can be physically ordered only one way |
| **Inserts in the middle are costly** | A new row must go in its sorted place. If that page is full, it **splits** (a page split moves rows around) |
| **A changing key is expensive** | Updating the clustered key means **moving the row** |
| **A wide key bloats everything** | In some engines, every other index stores a copy of it (see below) |

### Non-clustered (secondary) index

#### How it works

A separate B-tree on another column. Its leaves hold the **indexed value plus a pointer** to the row.

```
Index on email                          The table
 asha@x.com  → pointer  ─────────→     row for Asha
 meera@x.com → pointer  ─────────→     row for Meera
 ravi@x.com  → pointer  ─────────→     row for Ravi
```

#### The extra step: the lookup back to the table

```
SELECT * FROM users WHERE email = 'ravi@x.com';

Step 1: search the email index         → finds the pointer
Step 2: follow the pointer to the row  → fetches the full row
```

That second step is called a **key lookup** (SQL Server), a **bookmark lookup**, or a **heap fetch**. It costs an extra random read **per matching row**.

**Example:** a query matching 10,000 rows through a non-clustered index can mean **10,000 extra lookups**. At some point, scanning the whole table is cheaper, so the database may **ignore** your index.

### What the pointer is: this differs by database

| Database | How the table is stored | What a secondary index points to |
|---|---|---|
| **MySQL (InnoDB)** | **Always clustered on the primary key.** (If there is no primary key, it uses a unique non-null index, or a hidden row ID) | The **primary key value** |
| **SQL Server** | **Clustered** if you create a clustered index (by default, the primary key), otherwise a **heap** | The **clustering key**, or a row ID if it is a heap |
| **PostgreSQL** | **Always a heap.** There is no maintained clustered index | A **physical row location** (the tuple ID, `ctid`) |
| **Oracle** | A **heap** by default. **Index-organized tables** (IOT) are the clustered option | A **row ID** (or the primary key for an IOT) |

**Heap** means rows are stored in no particular order (wherever there is space).

#### InnoDB in detail: two trees for one lookup

Because a secondary index stores the **primary key** (not a physical address), a lookup by email takes **two tree searches**:

```
email index  →  finds id = 42   →   clustered index on id  →  full row
```

Why it was designed this way: rows can **move** (page splits) without every secondary index needing an update, because the primary key does not change.

#### The consequence: the primary key is copied into every secondary index

In InnoDB, each secondary index entry is **(indexed columns + primary key)**.

| Primary key | Size per entry | Effect on 5 secondary indexes with 100 million rows |
|---|---|---|
| `BIGINT` (8 bytes) | +8 bytes | About 4 GB extra in total |
| `UUID` stored as `CHAR(36)` | +36 bytes | About **18 GB** extra in total |

**A wide primary key makes every secondary index bigger, which means more memory, slower scans, and slower writes.**

#### PostgreSQL: always non-clustered

- The primary key index is **just another index** pointing into the heap.
- The `CLUSTER` command **reorders the table once** to match an index, but it is a **one-time** job. New and updated rows are **not kept in order**, and it **locks the table** while it runs.

```
-- one-time physical reorder
CLUSTER orders USING idx_orders_created_at;
```

- PostgreSQL's planner tracks how well the physical order matches the index (the **correlation** statistic), and uses it to decide between index and sequential scans.

### Choosing the clustered key (the key decision)

In MySQL InnoDB, this means **choosing your primary key**. In SQL Server, you can pick any column.

A good clustered key is:

| Quality | Why |
|---|---|
| **Narrow** (small) | It is copied into every secondary index |
| **Unique** | Otherwise the engine adds a hidden extra value to make it unique |
| **Ever-increasing** | New rows go at the **end**, so there are few page splits and good use of space |
| **Static** (rarely changes) | Changing it moves the row and updates all secondary indexes |
| **Used in range scans or joins** | Those benefit most from physical ordering |

**Good picks:** an auto-increment `BIGINT`, or a time-ordered ID.

**Poor picks:** a random UUID, a long string (like an email), or a column that changes.

#### The random UUID problem

**Before (random UUID v4 as the clustered primary key):**

```
New row's key = 9f3c...  → lands in the MIDDLE of the tree
                         → page is full → PAGE SPLIT
                         → rows move, pages end up half empty,
                           and the cache goes cold
```

Every insert goes to a **random place**, so inserts get slower, the table gets **fragmented**, and more memory is wasted.

**After (a sequential or time-ordered key):**

```
New row's key = 1000043  → lands at the END of the tree
                         → fills pages neatly, with no splits
```

**Options:**

- **Auto-increment** **`BIGINT`** (simple, and compact).
- **Time-ordered IDs** such as **UUID v7**, **ULID**, or **Snowflake-style IDs** (Day 1 and Day 5). They are globally unique **and** mostly increasing.
- If you must keep a random UUID for outside use, store it as a **non-clustered unique column** (as `BINARY(16)`, not text), and cluster on a compact `BIGINT`.

#### A catch with ever-increasing keys

All inserts hit the **last page**, which can become a **hot spot** under extreme write load (the same idea as the hot partition from Day 5). At normal scale, this is a good trade-off. At very high write rates, consider spreading writes (for example, a hash prefix or sharding).

### Making non-clustered indexes fast: avoid the lookup

The extra lookup is the main cost of a secondary index. You avoid it by making the index **covering** (Part 2): include every column the query needs.

**SQL Server:** use `INCLUDE` for extra columns that aren't part of the search key.

```
CREATE NONCLUSTERED INDEX ix_orders_user
ON orders(user_id)
INCLUDE (status, total);
```

Now `SELECT status, total FROM orders WHERE user_id = 42` is answered **from the index alone**, with no key lookup.

**MySQL InnoDB:** a secondary index **already contains the primary key**, so a query that needs only the indexed columns plus the primary key is covered automatically. Add other needed columns to the index.

```
CREATE INDEX idx_orders_user ON orders(user_id, status, total);
```

**PostgreSQL:** it has `INCLUDE` too, and uses **index-only scans** when the needed columns are in the index (and the table's visibility map is up to date after vacuuming).

```
CREATE INDEX idx_orders_user ON orders(user_id) INCLUDE (status, total);
```

### Side by side

|   | Clustered index | Non-clustered index |
|---|---|---|
| What it is | The table's rows, stored in key order | A separate structure with pointers |
| How many per table | **One** | **Many** |
| Leaf level holds | **The full rows** | The indexed value plus a pointer |
| Lookup by its key | One tree search | Search, **then** a lookup to the row |
| Range scans on its key | **Very fast** (neighbouring pages) | Slower (random lookups), unless covering |
| Insert cost | Can cause page splits | Extra index to update on every write |
| Extra storage | None (it **is** the table) | Yes, a separate structure |
| Best for | Primary key, range and ordering queries | Other filters, joins, and lookups |

### How to decide

| Question | Answer |
|---|---|
| What should be the clustered key? | The primary key: **narrow, unique, increasing, and stable** |
| A query filters on another column often? | Add a **non-clustered index** on it |
| That query returns many rows? | Make the index **covering** (`INCLUDE`), or the lookups will hurt |
| Most queries scan a **date range**? | Consider clustering on the date (SQL Server), or **partition by date** (Day 5) |
| Using MySQL InnoDB? | **Design the primary key carefully.** It affects every index |
| Using PostgreSQL? | Everything is non-clustered. Use covering indexes, and `CLUSTER` only for read-mostly tables |

### Common mistakes

| Mistake | What goes wrong |
|---|---|
| **Random UUID as the clustered primary key** | Page splits, fragmentation, slow inserts, and large indexes |
| **A long string as the primary key (InnoDB)** | Every secondary index becomes much larger |
| **Using** **`SELECT *`** **on a secondary index** | Forces a lookup for every row, so the index may be ignored |
| **Many non-clustered indexes on a write-heavy table** | Every write updates all of them (Part 3) |
| **Updating the clustered key** | Moves the row, and touches every secondary index |
| **Assuming PostgreSQL keeps rows in primary key order** | It does not. `CLUSTER` is a one-time job |

### Before/after: how an answer sounds

**Before**

> "We'll use a UUID primary key and add indexes on the columns we search."

**After**

> "In MySQL InnoDB the primary key is the clustered index, and every secondary index stores a copy of it. So I'll use a compact, time-ordered `BIGINT` ID as the clustered key to avoid page splits and keep the secondary indexes small. Lookups by user or email use non-clustered indexes, and for the order-list screen I'll make the index covering with the status and total columns, so there is no second lookup into the clustered index. The public UUID is stored as a separate unique column."

### Remember this

- **Clustered index** = the table's rows stored in key order. **One per table.** Fast for key lookups and range scans.
- **Non-clustered index** = a separate structure with pointers. **Many per table.** Needs an **extra lookup** to fetch the row, unless it is **covering**.
- **InnoDB** clusters on the primary key, and secondary indexes store the primary key. **PostgreSQL** is always a heap, and `CLUSTER` is a one-time reorder. **SQL Server** lets you choose.
- A good clustered key is **narrow, unique, increasing, and stable**. Avoid **random UUIDs** as clustered keys.
- Use **covering indexes (`INCLUDE`)** to avoid the lookup back to the table.

### Quick self-check

A MySQL InnoDB table uses a **random UUID stored as text** as its primary key, and has five secondary indexes. Inserts are slow and the indexes are huge. What two changes would you make?

*(Answer: Use a **compact, increasing primary key** (an auto-increment `BIGINT`, or a time-ordered ID like UUID v7), which avoids page splits and shrinks every secondary index, because each one stores a copy of the primary key. Keep the UUID, if needed, as a **separate unique column** stored as `BINARY(16)`.)*

### Concept 2 recap: Indexes (all 4 parts)

| Part | Key point |
|---|---|
| 1. B-tree basics | A sorted, shallow tree: about 4 lookups even for 100 million rows |
| 2. Composite and covering | Leftmost prefix rule, equals first, range last, covering skips the table |
| 3. When indexes hurt | Slower writes, extra space, poor on low-cardinality or long columns |
| 4. Clustered vs non-clustered | A clustered index stores the rows in key order (one per table). Non-clustered indexes point to rows and need a lookup unless covering. Choose a narrow, increasing, stable clustered key |

## Concept 3 (Part 1 of 2): Query Tuning, Reading an EXPLAIN Plan

### The idea in one line

`EXPLAIN` shows **how the database plans to run your query**. It's like asking a GPS for the route before you start driving, so you can spot a bad route.

### Why we need it

When a query is slow, guessing wastes time. `EXPLAIN` tells you **exactly** what the database does: scans the whole table, uses an index, or sorts a million rows.

### How to use it

```
EXPLAIN SELECT * FROM orders WHERE user_id = 42;
```

To also **run** the query and see real timings (PostgreSQL):

```
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 42;
```

**Careful:** `EXPLAIN ANALYZE` really executes the query. For `INSERT`, `UPDATE`, or `DELETE`, wrap it in a transaction and roll back, or you'll change real data.

### Example: before and after an index

**Before (no index):**

```
Seq Scan on orders  (cost=0.00..250000.00 rows=20)
                    (actual time=0.02..1450.30 rows=18)
  Filter: (user_id = 42)
  Rows Removed by Filter: 9999982
Execution Time: 1450 ms
```

**How to read it:**

- **Seq Scan** = full table scan. The database read every row.
- **Rows Removed by Filter: 9,999,982** = it looked at 10 million rows to keep just 18. Very wasteful.
- **Execution Time: 1450 ms** = too slow.

**After (index on** **`user_id`):**

```
Index Scan using idx_orders_user_id on orders
                    (cost=0.43..85.20 rows=20)
                    (actual time=0.03..0.15 rows=18)
  Index Cond: (user_id = 42)
Execution Time: 0.2 ms
```

**How to read it:**

- **Index Scan** = it used the index.
- **Index Cond** = the filter was applied inside the index, not by reading every row.
- **0.2 ms** instead of 1450 ms.

### The scan types to recognise

| Scan type | Plain meaning | Good or bad? |
|---|---|---|
| **Seq Scan** (MySQL: `type = ALL`) | Reads the whole table | Bad on big tables, fine on tiny ones |
| **Index Scan** | Finds rows via the index, then fetches from the table | Good |
| **Index Only Scan** | Everything is in the index, no table visit | Best (a covering index) |
| **Bitmap Heap Scan** | Collects many index matches first, then reads the table in order | Fine for medium result sizes |

### What to look at in the plan

**1. The scan type.** Is it a Seq Scan on a big table? That's usually your first suspect.

**2. Estimated rows vs actual rows.**

```
(cost=... rows=20) (actual ... rows=18)     <- close, healthy
(cost=... rows=20) (actual ... rows=500000) <- far apart, a problem
```

If they differ hugely, the database's **statistics are stale**, and it may pick a bad plan. Refresh them with `ANALYZE`.

**3. Rows removed by filter.** A huge number means you're reading far more than you keep. An index would help.

**4. Actual time and loops.** Find the step that takes most of the time. That's where to focus.

**5. Expensive extras:**

- **Sort** on millions of rows, especially if it spills to disk. An index in the right order avoids the sort.
- **Nested Loop** over two big tables, which can be very slow. Check that the join columns are indexed.
- **Hash Join** is fine for large joins without an index, but it needs memory.

### Common fixes

| What you see | Likely fix |
|---|---|
| Seq Scan on a big table with a filter | Add an index on the filtered column |
| Index exists but isn't used | Function on the column, type mismatch, or leading `%` (see last concept) |
| Estimated rows far from actual | Run `ANALYZE` to refresh statistics |
| Sort taking long | Add an index that matches the `ORDER BY` |
| Fetching too many columns | Select only what you need, and consider a covering index |
| Joining on unindexed columns | Index the join columns |

### A simple tuning routine

1. Find the slow query (slow query log or monitoring).
2. Run `EXPLAIN ANALYZE`.
3. Find the **slowest step**.
4. Fix it (index, rewrite, or update statistics).
5. Run `EXPLAIN ANALYZE` **again** and compare.

### Before/after: how an answer sounds

**Before**

> "The query is slow, so I'll add some indexes and see."

**After**

> "I'd run EXPLAIN ANALYZE first. If it shows a sequential scan removing millions of rows, I'd add a composite index matching the filter, then re-run the plan to confirm it switches to an index scan and the time drops."

### Remember this

- **EXPLAIN shows the plan. EXPLAIN ANALYZE runs it and shows real time.**
- **Seq Scan on a big table** is the first thing to look for.
- Compare **estimated vs actual rows** to catch stale statistics.
- Always **re-check the plan** after a fix.

### Quick self-check

Your plan shows `Index Scan`, but the actual rows are **500,000** while the estimate was **20**. What's the likely problem?

*(Answer: The database's **statistics are out of date**, so it made its choice on wrong assumptions. Run `ANALYZE` on the table, then check the plan again.)*

## Concept 3 (Part 2 of 2): The N+1 Query Problem

### The idea in one line

You run **1 query** to get a list, then **N more queries** (one per item) to get related data. That's N+1 queries when 1 or 2 would do.

### Simple example

You want to show **10 orders**, each with its customer name.

**What happens (the bad way):**

```
Query 1:   SELECT * FROM orders LIMIT 10;                -- gets 10 orders
Query 2:   SELECT * FROM customers WHERE id = 5;         -- for order 1
Query 3:   SELECT * FROM customers WHERE id = 8;         -- for order 2
...
Query 11:  SELECT * FROM customers WHERE id = 3;         -- for order 10
```

That's **1 + 10 = 11 queries**. With 1,000 orders, it's **1,001 queries**.

### Why it hurts

- Each query has a network round trip (about 0.5 ms or more) plus database work.
- 1,001 queries x 1 ms = **about 1 second** just in waiting.
- It looks fine in development (5 rows) and **collapses in production** (5,000 rows).
- It floods the database with tiny queries and wastes connections from the pool.

### How it sneaks in (Java and JPA/Hibernate)

You write innocent-looking code:

```
List<Order> orders = orderRepository.findAll();   // 1 query

for (Order order : orders) {
    System.out.println(order.getCustomer().getName());  // 1 query PER order
}
```

The `customer` field is **lazy-loaded**. Each `getCustomer()` call quietly fires another query. Nothing in the code looks like a loop of queries, which is why it's so easy to miss.

### How to spot it

- **SQL logs** showing the same query pattern repeated many times with different IDs.
- A page that gets **slower as the list grows**.
- In Hibernate: set `spring.jpa.show-sql=true` (or use a tool like a query counter in tests) and count the queries per request.

### The fixes

#### Fix 1: JOIN FETCH (get it all in one query)

**Before:** 1 + N queries.

**After:** 1 query.

```
@Query("SELECT o FROM Order o JOIN FETCH o.customer")
List<Order> findAllWithCustomer();
```

The SQL becomes one query joining `orders` and `customers`.

#### Fix 2: EntityGraph (same idea, cleaner)

```
@EntityGraph(attributePaths = {"customer"})
List<Order> findAll();
```

#### Fix 3: Batch fetching (1 + 1 queries)

Instead of one query per customer, the database fetches many at once:

```
SELECT * FROM customers WHERE id IN (5, 8, 3, 12, ...);
```

In Hibernate, enable it with:

```
spring.jpa.properties.hibernate.default_batch_fetch_size=50
```

**Before:** 1,001 queries.

**After:** about 1 + 20 queries (batches of 50).

#### Fix 4: Fetch only what the screen needs (projection)

If you only need the customer's **name**, don't load whole objects:

```
SELECT o.id, o.total, c.name
FROM orders o JOIN customers c ON c.id = o.customer_id;
```

This is the lightest option, and it can also use a covering index.

### Which fix to pick

| Situation | Best fix |
|---|---|
| Always need the related data | `JOIN FETCH` or `EntityGraph` |
| Sometimes need it, many related items | Batch fetching |
| Only need a few columns (read-only screens, lists) | Projection / DTO query |

### A warning about JOIN FETCH

- Fetching a **collection** (like an order's list of items) with `JOIN FETCH` can **duplicate rows** and break pagination.
- For collections, prefer **batch fetching**, or do two queries: first fetch the page of orders, then fetch their items with `IN (...)`.

### Beyond Java: the same problem everywhere

- **GraphQL:** resolvers can trigger N+1 for each item. Fix with batching tools (like a DataLoader).
- **Microservices:** calling another service once per item in a loop is **N+1 over the network**, which is much worse. Fix by adding a **bulk endpoint** (`GET /customers?ids=5,8,3`).

### Before/after: how an answer sounds

**Before**

> "The orders page is slow, so let's scale the database."

**After**

> "The page fires one query per order to load the customer, which is an N+1 problem. I'd fetch customers with a join or batch them with an IN query, which turns about 1,000 queries into 1 or 2, with no extra hardware."

### Remember this

- **N+1 = 1 query for the list + 1 query per item.**
- It hides behind **lazy loading** and looks fine on small data.
- Fix it with **JOIN FETCH, EntityGraph, batch fetching, or projections**.
- The same pattern appears in **GraphQL and service-to-service calls**.

### Quick self-check

Your API returns **200 orders**, each loading its customer lazily. How many queries run, and what's a quick fix?

*(Answer: **201 queries** (1 for orders + 200 for customers). A quick fix is `JOIN FETCH` or an `EntityGraph` on the customer, which makes it **1 query**.)*

### Concept 3 recap: Query Tuning (both parts)

| Part | Key point |
|---|---|
| 1. EXPLAIN plan | Read the scan type, estimated vs actual rows, and the slowest step, then re-check after fixing |
| 2. N+1 problem | One query per item is a hidden killer, so fetch related data in bulk |

## Concept 4 (Part 1 of 3): Isolation Problems (Dirty, Non-Repeatable, Phantom Reads)

### The idea in one line

When many transactions run at the same time, they can **see each other's half-finished or changing data**. Isolation levels control how much of this is allowed. First, let's understand the **3 problems** they prevent.

### Why we need it

Remember "I" in ACID: each transaction should behave **as if it runs alone**. But running them truly one at a time would be very slow. So databases let them overlap, and the isolation level decides **how much overlap is safe**.

### Problem 1: Dirty read

You read data that another transaction has **not committed yet**. If that transaction rolls back, you acted on data that **never really existed**.

**Example: a bank balance**

```
Account A has ₹1,000

T1: UPDATE balance = 0 WHERE id = A     (not committed yet)
T2: SELECT balance FROM A  → sees 0     (dirty read!)
T1: ROLLBACK                            (balance is back to ₹1,000)
```

T2 saw ₹0 and might have rejected a payment, even though the money was never gone.

### Problem 2: Non-repeatable read

You read the **same row twice** in one transaction and get **different values**, because someone else changed it and committed in between.

**Example: a product price**

```
T1: SELECT price FROM products WHERE id = 7   → 100
T2: UPDATE price = 120 WHERE id = 7; COMMIT
T1: SELECT price FROM products WHERE id = 7   → 120   (changed!)
```

Inside one transaction, T1 saw two different prices for the same product. A report or calculation built on both reads would be inconsistent.

### Problem 3: Phantom read

You run the **same query twice** and the **set of rows changes**, because someone inserted or deleted rows that match your filter.

**Example: counting orders**

```
T1: SELECT COUNT(*) FROM orders WHERE user_id = 42   → 5
T2: INSERT a new order for user 42; COMMIT
T1: SELECT COUNT(*) FROM orders WHERE user_id = 42   → 6   (a "phantom" row appeared)
```

**Difference from non-repeatable read:**

- Non-repeatable read: an **existing row's value** changed.
- Phantom read: **new or removed rows** appear in your results.

### Side-by-side

| Problem | What happens | Simple picture |
|---|---|---|
| **Dirty read** | Read someone's **uncommitted** change | Reading a draft that gets thrown away |
| **Non-repeatable read** | Same row, **different value** on re-read | Price changed mid-way |
| **Phantom read** | Same query, **different set of rows** | New row appeared mid-way |

### Easy way to remember

Ask: what changed under me?

- An **uncommitted** change → **dirty**.
- A **committed update** to a row I already read → **non-repeatable**.
- A **committed insert or delete** that changes my result set → **phantom**.

### Why this matters in real systems

- **Dirty reads:** wrong decisions (rejecting a valid payment).
- **Non-repeatable reads:** inconsistent reports and calculations within one request.
- **Phantom reads:** wrong counts, double booking, and broken "check, then insert" logic (for example, "if no booking exists for this seat, create one").

### Before/after: how an answer sounds

**Before**

> "The database handles concurrent users automatically."

**After**

> "Concurrent transactions can cause dirty reads, non-repeatable reads, and phantoms. I'd pick an isolation level that prevents the ones that matter for this feature, and use locks or constraints for the rest."

### Remember this

- **Dirty read** = reading uncommitted data.
- **Non-repeatable read** = same row, value changed.
- **Phantom read** = same query, new or missing rows.

### Quick self-check

A transaction counts the seats booked for a show (**100**), and a moment later, counts again and gets **101** because another user just booked and committed. Which problem is this?

*(Answer: A **phantom read.** A new matching row appeared between the two queries. If it were an existing row's value changing, it would be a non-repeatable read.)*

## Concept 4 (Part 2 of 3): The Four Isolation Levels

### The idea in one line

An isolation level is a **dial between safety and speed**. Higher levels block more problems, but they cost more performance.

### The four levels (weakest to strongest)

#### 1. Read Uncommitted

You can see other transactions' **uncommitted** changes.

- Allows dirty reads, non-repeatable reads, and phantoms.
- Almost nobody uses it. Many databases (like PostgreSQL) don't even offer it, and quietly give you Read Committed instead.

#### 2. Read Committed

You only see data that has been **committed**.

- Blocks dirty reads.
- Still allows non-repeatable reads and phantoms.
- **Each query** inside your transaction sees the **latest committed data** at that moment.

**Example:**

```
T1: SELECT price → 100
T2: UPDATE price = 120; COMMIT
T1: SELECT price → 120   (allowed at this level)
```

#### 3. Repeatable Read

Once you read a row, **it won't change for you** during your transaction.

- Blocks dirty reads and non-repeatable reads.
- In the SQL standard, phantoms are still possible. (In practice, PostgreSQL and MySQL InnoDB also block most phantoms at this level.)
- Your transaction works from a **snapshot** taken when it started.

**Example:**

```
T1: SELECT price → 100
T2: UPDATE price = 120; COMMIT
T1: SELECT price → 100   (still sees its snapshot)
```

#### 4. Serializable

The strongest level. The result is **as if transactions ran one after another**, never overlapping.

- Blocks all three problems.
- Slowest, because the database must detect or prevent any conflict.
- Some transactions may be **aborted** with a "could not serialize" error, and your code must **retry** them.

### The big table

| Level | Dirty read | Non-repeatable read | Phantom read | Speed |
|---|---|---|---|---|
| **Read Uncommitted** | Possible | Possible | Possible | Fastest |
| **Read Committed** | Blocked | Possible | Possible | Fast |
| **Repeatable Read** | Blocked | Blocked | Possible (standard)* | Medium |
| **Serializable** | Blocked | Blocked | Blocked | Slowest |

*In PostgreSQL and MySQL InnoDB, Repeatable Read also prevents most phantoms, but don't rely on it for tricky "check, then insert" logic. Use a constraint, a lock, or Serializable.

### The defaults you should know

| Database | Default level |
|---|---|
| PostgreSQL | Read Committed |
| Oracle | Read Committed |
| SQL Server | Read Committed |
| MySQL (InnoDB) | Repeatable Read |

So most apps already run at **Read Committed** without anyone choosing it.

### How to choose

| Situation | Suggested level |
|---|---|
| Normal web app: reads and simple updates | **Read Committed** (the default is usually fine) |
| A report or calculation that reads the same data several times and needs a stable view | **Repeatable Read** |
| Money transfers, booking the last seat, strict "check then insert" rules | **Serializable**, or Read Committed plus a lock or unique constraint |
| Rough analytics where small errors are acceptable | Read Committed (or even lower) |

**Rule of thumb:** start with the default, and raise the level only for the specific transactions that need it.

### Setting it in Java (Spring)

**Before (default):**

```
@Transactional
public void generateReport() { ... }
```

**After (stronger level for this method only):**

```
@Transactional(isolation = Isolation.REPEATABLE_READ)
public void generateReport() { ... }
```

For serializable, add **retry logic**, because the database may reject a transaction when it detects a conflict:

```
@Transactional(isolation = Isolation.SERIALIZABLE)
public void bookSeat(long seatId, long userId) { ... }
// catch the serialization failure and retry a few times
```

### The trade-off in one picture

```
Safety   :  Read Uncommitted < Read Committed < Repeatable Read < Serializable
Speed    :  Read Uncommitted > Read Committed > Repeatable Read > Serializable
```

Stronger isolation means more waiting, more conflicts, and more retries when many users hit the same data.

### Before/after: how an answer sounds

**Before**

> "We'll use the strictest isolation level to be safe."

That makes everything slow, and it isn't needed for most features.

**After**

> "Most of the app runs at the default Read Committed. For the seat booking transaction, I'll use Serializable, or a unique constraint on seat and show, and retry on conflict, since a double booking is unacceptable."

### Remember this

- **Read Committed** = no dirty reads (the common default).
- **Repeatable Read** = also stable re-reads of the same row.
- **Serializable** = as if one at a time, safest and slowest, and needs retries.
- **Raise the level only where it matters.**

### Quick self-check

A monthly report reads the same account balances several times during its calculation and must see consistent numbers throughout. Which isolation level fits?

*(Answer: **Repeatable Read.** It gives the transaction a stable snapshot, so the same row can't change between reads. Read Committed would allow the values to shift mid-report.)*

## Concept 4 (Part 3 of 3): Locks, MVCC, and Two Users Updating the Same Row

### The idea in one line

The database avoids clashes in two ways: **locks** (make others wait) and **MVCC** (give each reader its own snapshot). Together they decide what happens when two users touch the same row.

### How the database keeps transactions apart

#### Locks (make others wait)

- A **write lock** on a row means "I'm changing this, wait for me."
- Other transactions that want to change the same row **wait** until the first one commits or rolls back.

#### MVCC (readers get a snapshot)

MVCC means **Multi-Version Concurrency Control**. The database keeps **old versions** of a row while a change is in progress.

**Example:**

```
T1: UPDATE price = 120 WHERE id = 7   (not committed yet)
T2: SELECT price WHERE id = 7         → 100 (reads the old version)
```

T2 isn't blocked and doesn't see uncommitted data. It reads the **last committed version**.

**Why this is great:**

- **Readers don't block writers**, and **writers don't block readers**.
- Only **writers on the same row** wait for each other.
- PostgreSQL and MySQL InnoDB both work this way.

### The main question: two users update the same row

#### Case 1: Atomic update (safe)

Two users each take ₹100 from an account with ₹1,000.

```
UPDATE accounts SET balance = balance - 100 WHERE id = 'A';
```

**What happens:**

1. T1 gets the row lock and subtracts 100 (balance 900).
2. T2 **waits** for the lock.
3. T1 commits.
4. T2 gets the lock, sees the **new** balance of 900, and subtracts 100 (balance 800).

The final balance is **800**, which is correct.

#### Case 2: Read, then write in your app (the lost update)

The risky pattern is to read the value in Java, change it, and write it back:

```
Account acc = repo.findById("A");        // reads 1000
acc.setBalance(acc.getBalance() - 100);  // computes 900
repo.save(acc);                          // writes 900
```

**What happens with two users at the same time:**

```
T1 reads 1000
T2 reads 1000
T1 writes 900
T2 writes 900     ← overwrites T1's work
```

Final balance is **900**, but it should be **800**. One update was **lost**. This is called a **lost update**.

### Three ways to prevent lost updates

#### Fix 1: Atomic update in SQL (best when possible)

**Before:** read in Java, change, write back.

**After:**

```
UPDATE accounts SET balance = balance - 100 WHERE id = 'A';
```

The database does the math under a row lock, so nothing is lost.

#### Fix 2: Pessimistic locking (lock first)

"I expect a clash, so I'll lock the row while I work."

```
SELECT * FROM accounts WHERE id = 'A' FOR UPDATE;
-- other transactions wanting this row now wait
UPDATE accounts SET balance = 900 WHERE id = 'A';
COMMIT;
```

In Spring/JPA:

```
@Lock(LockModeType.PESSIMISTIC_WRITE)
Optional<Account> findById(String id);
```

- **Pros:** simple, and always correct.
- **Cons:** others wait, so throughput drops, and long transactions can cause pile-ups.
- **Best when:** clashes are **common** (a hot item, like the last seat).

#### Fix 3: Optimistic locking (check at the end)

"I expect clashes to be rare, so I won't lock. I'll check whether anyone changed it before I save."

Add a **version column**:

```
UPDATE accounts
SET balance = 900, version = 6
WHERE id = 'A' AND version = 5;
```

- If someone else changed the row, its version is no longer 5, so **0 rows are updated**, and you know there was a clash.
- Then you **retry** (read again, recalculate, save).

In JPA, add one field:

```
@Version
private long version;
```

JPA does the check for you, and throws `OptimisticLockException` on a clash.

- **Pros:** no waiting, and great for read-heavy systems.
- **Cons:** you must handle retries, and it wastes work when clashes are frequent.
- **Best when:** clashes are **rare** (editing a profile, a user's own settings).

### Pessimistic vs optimistic

|   | Pessimistic (lock) | Optimistic (version check) |
|---|---|---|
| Assumes | Clashes are likely | Clashes are rare |
| How | Lock the row first (`FOR UPDATE`) | Compare a version at save time |
| Others | Wait | Keep working, one may fail and retry |
| Best for | Hot rows (last seat, inventory, balances) | Normal edits, low contention |
| Risk | Waiting, deadlocks | Retries when clashes are frequent |

### What isolation levels do in this situation

- **Read Committed:** the waiting transaction re-reads the latest committed row after the lock is released, then continues. This works fine for atomic updates.
- **Repeatable Read** (in PostgreSQL): the second transaction gets an **error** ("could not serialize access due to concurrent update") instead of waiting and continuing. Your code must **retry**.
- **Serializable:** the database may also abort one transaction on any detected conflict, so retries are needed.

### One more trap: deadlock

Two transactions each hold a lock the other needs, so both wait forever.

```
T1: locks row A, then wants row B
T2: locks row B, then wants row A    ← deadlock
```

The database detects this and **kills one transaction** with an error.

**How to prevent it:**

- Always lock rows in the **same order** (for example, lowest account ID first).
- Keep transactions **short**.
- **Retry** the transaction that was killed.

### Before/after: how an answer sounds

**Before**

> "Two users updating the same row? The database will sort it out."

**After**

> "For the balance update I'd use an atomic SQL update so the row lock handles the clash. For editing a profile, I'd use optimistic locking with a version column and retry on conflict. For the last-seat booking, where clashes are likely, I'd lock the row with SELECT FOR UPDATE or use a unique constraint."

### Remember this

- **MVCC:** readers see a snapshot and don't block writers.
- **Writers on the same row wait for each other.**
- **Read in the app, then write back = lost update danger.**
- Fix with an **atomic update**, **pessimistic lock** (clashes likely), or **optimistic lock** (clashes rare).
- Lock in a **consistent order** to avoid deadlocks.

### Quick self-check

A user edits their own profile, and clashes are very rare. Which locking style is a good fit?

*(Answer: **Optimistic locking** with a version column. Nobody waits, and in the rare clash the save fails and the user (or code) retries.)*

### Concept 4 recap: Transaction Isolation (all 3 parts)

| Part | Key point |
|---|---|
| 1. Problems | Dirty read, non-repeatable read, phantom read |
| 2. Levels | Read Committed (default) → Repeatable Read → Serializable: safer but slower |
| 3. Same-row updates | Writers wait, readers use snapshots, and prevent lost updates with atomic updates, pessimistic locks, or optimistic locks |

You can now explain what happens inside the database when two users update the same row, which is the goal for Day 3.

## Concept 5 (Part 1 of 2): Normalisation

### The idea in one line

Normalisation means **storing each fact in only one place**. You split big messy tables into smaller clean ones and link them with IDs.

### The problem: one big table

Imagine you store everything in a single `orders` table:

| order_id | customer_name | customer_city | product_name | product_price | qty |
|---|---|---|---|---|---|
| 1 | Ravi | Pune | Shoes | 2000 | 1 |
| 2 | Ravi | Pune | Cap | 500 | 2 |
| 3 | Asha | Mumbai | Shoes | 2000 | 1 |

Ravi's name and city are **repeated** on every row. The price of Shoes is repeated too. This causes 3 kinds of trouble, called **anomalies**.

### The 3 anomalies

**1. Update anomaly:** Ravi moves to Delhi. You must change **every** one of his rows. Miss one, and the data now disagrees with itself.

**2. Insert anomaly:** You want to add a new product, but you can't, because a row needs an order. (Or you add a customer with no order, and the order columns are empty.)

**3. Delete anomaly:** Asha's only order is deleted. Now you've also **lost** the fact that Asha exists and lives in Mumbai.

### The fix: split into separate tables

```
customers(id, name, city)
products(id, name, price)
orders(id, customer_id, created_at)
order_items(order_id, product_id, qty)
```

Now:

- Ravi's city is stored **once**. Change it in one place.
- You can add a product or customer without needing an order.
- Deleting an order doesn't erase the customer.

### The normal forms in plain English

The formal steps are called normal forms. You mostly need the first three.

**1NF: one value per cell, no repeating groups**

**Before (bad):**

| order_id | products |
|---|---|
| 1 | Shoes, Cap, Shirt |

**After (good):** one row per product, as in `order_items`.

**2NF: every column depends on the whole key**

This matters when the key has two parts, like `(order_id, product_id)`.

- `qty` depends on **both** (how many of this product in this order). Good.
- `product_name` depends **only on product_id**. Bad. Move it to the `products` table.

**3NF: no column depends on a non-key column**

- `customer_city` depends on the **customer**, not on the order. Move it to `customers`.
- Another example: if you store `zip_code` and `city` together, `city` depends on `zip_code`, not on the row's key. Split them out.

### The one-line memory trick

> Every column should depend on **the key, the whole key, and nothing but the key.**

- **The key** → 1NF
- **The whole key** → 2NF
- **Nothing but the key** → 3NF

### Benefits of normalising

- **No duplicate data**, so less storage.
- **One place to update**, so no disagreeing copies.
- **Strong consistency**, since foreign keys enforce the links.
- **Smaller, faster writes**: you change one small row.

### The cost: joins

To show an order with the customer name and product names, you now need **joins**:

```
SELECT o.id, c.name, p.name, i.qty
FROM orders o
JOIN customers c   ON c.id = o.customer_id
JOIN order_items i ON i.order_id = o.id
JOIN products p    ON p.id = i.product_id;
```

Joins are fine on one database with good indexes. But they get **expensive at large scale**, and they're **hard across shards or services**. That's where denormalisation comes in (Part 2).

### Before/after: how an answer sounds

**Before**

> "We'll put everything about the order in one table."

**After**

> "I'll normalise to third normal form: customers, products, orders, and order items, linked by foreign keys, so every fact lives in one place and updates can't leave inconsistent copies."

### Remember this

- **Normalise = one fact, one place.**
- It prevents **update, insert, and delete anomalies**.
- **Key, whole key, nothing but the key** = 3NF.
- The price you pay is **more joins**.

### Quick self-check

A table stores `employee_id, employee_name, department_name, department_head`. Ravi's department head changes. How many rows might you need to update, and what's the fix?

*(Answer: **Every row of every employee in that department**, and you could miss some. The fix is to move `department_name` and `department_head` into a separate `departments` table and store only `department_id` on the employee.)*

## Concept 5 (Part 2 of 2): Denormalisation

### The idea in one line

Denormalisation means **deliberately storing the same data in more than one place** to make reads faster. You trade some cleanliness for speed.

### Why break the rules?

In Part 1, normalising gave us clean tables, but reading data needs **joins**. At large scale:

- Joins on huge tables are **slow**.
- Joins **across shards or microservices** are very hard or impossible.
- A screen that is opened a million times a day pays for those joins **every time**.

If a table is **read far more than it is written**, it's often cheaper to do the work **once at write time** than on every read.

### Simple example: the order history screen

**Normalised (3 joins on every read):**

```
SELECT o.id, c.name, p.name, i.qty
FROM orders o
JOIN customers c   ON c.id = o.customer_id
JOIN order_items i ON i.order_id = o.id
JOIN products p    ON p.id = i.product_id
WHERE o.customer_id = 42;
```

**Denormalised (no joins):**

```
SELECT order_id, customer_name, product_name, qty
FROM order_summary
WHERE customer_id = 42;
```

The `order_summary` table already holds the customer name and product name copied in. It's one table, one index lookup.

### Common ways to denormalise

#### 1. Copy a column into another table

Store `customer_name` directly on `orders`, so you don't need to join `customers` just to show a name.

#### 2. Store a pre-computed value

Keep a `total` on the order instead of summing its items on every read. Keep a `like_count` on a post instead of counting millions of like rows each time.

**Before:**

```
SELECT COUNT(*) FROM likes WHERE post_id = 7;   -- scans many rows
```

**After:**

```
SELECT like_count FROM posts WHERE id = 7;      -- one row
```

#### 3. Summary table or materialized view

A separate table (or database feature) holding **ready-made results**, like daily sales per product, refreshed on a schedule or by events.

#### 4. Embed related data (NoSQL style)

In a document database, store the order with its items **inside one document**, so one read returns everything.

```
{
  "orderId": 1,
  "customer": { "id": 42, "name": "Ravi" },
  "items": [
    { "product": "Shoes", "price": 2000, "qty": 1 }
  ]
}
```

### A special case: snapshots are correct, not just fast

Store the **price at the time of purchase** on the order item, even though the product table has a price.

Why? Next month the shoes cost ₹2,500. The old order must still show ₹2,000. Here, copying the data is the **right design**, not just a speed trick.

The same applies to the **shipping address** on an order. It shouldn't change if the customer later edits their profile.

### The cost: keeping copies in sync

Now Ravi's name lives in two places. If he changes it, both must change, or the data will disagree.

| Problem | Impact |
|---|---|
| **Slower, more complex writes** | One change updates several places |
| **Risk of inconsistency** | A copy gets missed or lags behind |
| **More storage** | Duplicate data |
| **More code to maintain** | Every writer must know about every copy |

### How to keep copies in sync

| Approach | How it works | Good for |
|---|---|---|
| **Same transaction** | Update the main row and the copy together | Copies in the same database, must be exact |
| **Events or CDC** | A change publishes an event, and a consumer updates the copies | Copies in other services or stores, small delay is OK |
| **Periodic rebuild** | A scheduled job recalculates summaries | Reports and dashboards |

**Example (events):**

```
Customer renames → publish "CustomerRenamed" → order_summary consumer updates its copy
```

This is **eventual consistency**: the copy catches up after a short delay.

### Normalise or denormalise?

|   | Normalised | Denormalised |
|---|---|---|
| Reads | Slower (joins) | Faster |
| Writes | Faster, simple | Slower, more places to update |
| Data consistency | Strong, one source of truth | Needs extra care |
| Storage | Smaller | Larger |
| Best for | Write-heavy, correctness-critical data (payments, inventory) | Read-heavy, large-scale screens, reports, NoSQL, sharded data |

### The golden rule

> **Normalise first. Denormalise only when you have a measured reason.**

Steps:

1. Design clean, normalised tables.
2. Find the slow, frequent reads (with `EXPLAIN` and monitoring).
3. Try indexes and query fixes first.
4. If still too slow, denormalise **that one spot**, and decide how the copy stays in sync.

### Before/after: how an answer sounds

**Before**

> "Joins are slow, so we'll put everything in one table."

**After**

> "The core data stays normalised for correctness. The order history screen is read-heavy, so I'll keep a denormalised summary table updated through events, accepting a short delay. The order item also stores the price at purchase time as a snapshot."

### Remember this

- **Denormalise = copy data on purpose** to avoid joins and speed up reads.
- Ways: **copied columns, pre-computed counts and totals, summary tables, embedded documents.**
- Cost: **slower writes and a risk of mismatched copies**, so decide how to keep them in sync.
- **Normalise first, denormalise with evidence.**
- **Snapshots** (price at purchase) are denormalisation done for correctness.

### Quick self-check

A social app shows a **like count** on every post, millions of times a day, while likes themselves are added far less often. What would you do?

*(Answer: Store a **`like_count`** **column on the post** and update it when a like is added or removed (or through events). Reads become a single-row lookup instead of counting millions of like rows.)*

### Concept 5 recap: Normalisation vs Denormalisation (both parts)

| Part | Key point |
|---|---|
| 1. Normalisation | One fact, one place. Key, whole key, nothing but the key. Prevents anomalies, but needs joins |
| 2. Denormalisation | Copy data on purpose for faster reads, and plan how copies stay in sync |

## Concept 6: Soft Delete vs Hard Delete

### The idea in one line

- **Hard delete** = the row is **actually removed** from the table.
- **Soft delete** = the row **stays**, but is **marked as deleted** and hidden from normal queries.

### Hard delete

```
DELETE FROM orders WHERE id = 101;
```

The row is gone. (It can only be recovered from a backup.)

**Pros**

- Simple and clean.
- Table stays small, and queries stay fast.
- Really removes the data, which matters for privacy rules.

**Cons**

- **No undo.** A mistake or a wrongly-clicked "delete" is permanent.
- You lose history (who bought what, what was removed, when).
- Can break links: other tables pointing to that row may fail or cascade-delete.

### Soft delete

Add a column, and update it instead of deleting:

```
ALTER TABLE orders ADD COLUMN deleted_at TIMESTAMP NULL;

UPDATE orders SET deleted_at = NOW() WHERE id = 101;
```

Every normal read then filters it out:

```
SELECT * FROM orders WHERE deleted_at IS NULL;
```

**Why** **`deleted_at`** **is better than** **`is_deleted = true`:** it also tells you **when** it was deleted, and you can add **who** deleted it too.

**Pros**

- **Easy undo:** set `deleted_at` back to NULL.
- Keeps **history and audit trail**.
- Other tables that point to the row **don't break**.
- Good for "trash" or "recycle bin" features.

**Cons**

- **Every query must remember the filter**, and one forgotten `WHERE deleted_at IS NULL` shows deleted data to users.
- **Table keeps growing**, so queries and indexes get slower over time.
- **Unique rules get tricky** (see below).
- **Not real deletion.** The data is still there, which can conflict with privacy laws.

### Trap 1: Unique constraints

A user deletes their account (soft), then signs up again with the same email.

```
email has a UNIQUE constraint → the old soft-deleted row still holds it → sign-up fails
```

**Fix:** a **partial unique index** that only counts live rows:

```
CREATE UNIQUE INDEX uq_users_email_live
ON users(email) WHERE deleted_at IS NULL;
```

Now a deleted user's email can be used again, but two live users can't share it.

### Trap 2: Indexes get bloated

Deleted rows still sit inside your indexes.

**Fix:** use **partial indexes** that cover only live rows, which keeps them smaller and faster:

```
CREATE INDEX idx_orders_user_live
ON orders(user_id) WHERE deleted_at IS NULL;
```

### Trap 3: Forgetting the filter

**Before (risky):** every developer must remember `deleted_at IS NULL` in every query.

**After (safer in Java and Hibernate):** put the rule in the entity once.

```
@Entity
@SQLDelete(sql = "UPDATE orders SET deleted_at = NOW() WHERE id = ?")
@SQLRestriction("deleted_at IS NULL")
public class Order { ... }
```

- `repository.delete(order)` now runs the **update**, not a real delete.
- Every normal query automatically adds `deleted_at IS NULL`.
- (In older Hibernate versions, `@Where` is used instead of `@SQLRestriction`.)

Another option is a **database view** that exposes only live rows, and the app reads from the view.

### Trap 4: Privacy and "right to be forgotten"

Laws like GDPR can require you to **truly erase** a person's data on request.

- Soft delete alone is **not enough** for personal data.
- Use a **purge job** that permanently removes (or anonymises) soft-deleted rows after a set time, like 30 or 90 days.

### A third option: archive table

Move old or deleted rows to a **separate table or storage**:

```
INSERT INTO orders_archive SELECT * FROM orders WHERE id = 101;
DELETE FROM orders WHERE id = 101;   -- both in one transaction
```

- The main table stays **small and fast**.
- History is kept **elsewhere** (cheaper storage, or a data warehouse).

### Comparison

|   | Hard delete | Soft delete | Archive |
|---|---|---|---|
| Row removed from main table | Yes | No | Yes |
| Undo possible | No (backup only) | Easy | Possible |
| Keeps history | No | Yes | Yes |
| Table size | Stays small | Keeps growing | Stays small |
| Query risk | None | Must filter every time | None |
| Privacy-safe | Yes | Not by itself | Depends on the archive |
| Complexity | Low | Medium | Medium |

### How to choose

| Situation | Suggested approach |
|---|---|
| Temporary or low-value data (sessions, cache rows, logs) | **Hard delete** |
| Users might want to restore it (documents, orders, accounts) | **Soft delete** |
| Financial or legal records that must be kept for audits | **Soft delete or archive**, never hard delete early |
| Very large tables with lots of old data | **Archive** |
| Personal data that must be erased on request | **Hard delete, or purge/anonymise after a delay** |

### Before/after: how an answer sounds

**Before**

> "When a user deletes an order, we delete the row."

**After**

> "Orders use soft delete with a deleted_at column, since we need an audit trail and the ability to restore. Unique and lookup indexes are partial, covering only live rows. The filter is built into the entity, and a scheduled job permanently purges or archives rows after 90 days to keep the table small and meet privacy rules."

### Remember this

- **Hard delete** = gone for good. **Soft delete** = hidden but kept.
- Use **`deleted_at`** (not just a true/false flag).
- Watch for the 4 traps: **unique constraints, bloated indexes, forgotten filters, and privacy rules.**
- Consider an **archive table** for big, old data.

### Quick self-check

A user deletes their account (soft delete), then tries to register again with the same email, but gets a "duplicate email" error. What's the fix?

*(Answer: Replace the plain unique index with a **partial unique index** on `email WHERE deleted_at IS NULL`, so only live accounts must have unique emails.)*

## Day 3 Wrap-up

### Day 3 is complete

You've covered all 6 concepts:

1. ACID in plain English
2. Indexes (B-tree basics, composite and covering, when indexes hurt, clustered vs non-clustered)
3. Query tuning (EXPLAIN plans, the N+1 problem)
4. Transaction isolation (problems, levels, locks and same-row updates)
5. Normalisation vs denormalisation
6. Soft delete vs hard delete

### Practice for the rest of today (about 45 min)

- Design the **schema and indexes** for an e-commerce `orders` table. Include the tables, keys, one composite index with the reason for its column order, soft delete, and a price snapshot on order items.
- Take this slow query and explain how you'd fix it: `SELECT * FROM orders WHERE LOWER(status) = 'shipped' ORDER BY created_at DESC LIMIT 20;` on a table of 20 million rows.
- Write your one-page notes, one line per concept.

### You're done with Day 3 when

You can explain what happens inside the database when two users update the same row.
