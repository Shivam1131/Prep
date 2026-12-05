# System Design Study Notes

**Day 20: Concurrency-Focused Design**

## Syllabus for Day 20: Concurrency-Focused Design

Day 19 was about making Java services **fast**. Today is about keeping them **correct** when many requests touch the **same data at the same moment**: the last concert seat, the last item in stock, a wallet balance. These are among the most common senior interview questions ("design ticket booking," "design a flash sale"), and the interviewer is really asking: **how do you stop two people getting the same thing?**

Each day follows the same 2-hour split: 45 min learn, 45 min practice, 30 min notes.

### Topics

- Race conditions in business logic: double booking, overselling, double spending
- Optimistic locking (version column) vs pessimistic locking (`SELECT ... FOR UPDATE`)
- Atomic operations in the DB and in Redis
- Distributed locks: Redis-based locks, their risks, and fencing tokens
- Seat hold with expiry: reserve, pay, confirm, release
- Idempotent consumers and de-duplication
- Queue-based serialization of writes for hot items

### Practice

- Design seat booking where 10,000 users hit the same 100 seats. Show the hold, payment, and release flow.
- Compare three approaches (pessimistic, optimistic, queue) and pick one with reasons.

### You're done when

You can explain which locking method you'd choose for low contention vs high contention.

## Concept 1: Race Conditions in Business Logic

### The idea in one line

A **race condition** happens when the result depends on the **timing** of concurrent operations. The classic pattern is **check-then-act**: two requests both **check** ("is the seat free?", "is there stock?", "is the balance enough?"), both see "yes," and both **act**, so a seat is **double-booked**, stock **oversold**, or money **spent twice**. The fix is always to make the **check and the update one atomic step**, or to make sure only **one writer** touches the item at a time.

### Simple example: the last slice of cake

Two flatmates both open the fridge at 9 p.m.:

1. Asha looks: "**One slice left.** I'll have it."
2. Ben looks at the same moment: "**One slice left.** I'll have it."
3. Asha takes the plate to the table.
4. Ben reaches in, and the slice is gone. Or worse, in software, **both** get "their" slice: the system recorded two successful takes from a stock of one.

The problem isn't that either of them did something wrong. It's that **looking** and **taking** were two separate steps, and someone else acted **in between**.

### The check-then-act race, in code

```
// Inventory: "reserve one if available"
@Transactional
public void reserve(String sku) {
    Stock s = stockRepo.findBySku(sku);        // 1. CHECK: quantity = 1
    if (s.getQuantity() < 1) throw new OutOfStock();
    s.setQuantity(s.getQuantity() - 1);       // 2. ACT
    stockRepo.save(s);                        //    UPDATE stock SET quantity = 0
}
```

```
Time   Request A                         Request B
t1     SELECT quantity → 1
t2                                       SELECT quantity → 1
t3     1 ≥ 1 OK, set to 0, COMMIT
t4                                       1 ≥ 1 OK, set to 0, COMMIT
Result: two reservations, stock 0. One item sold twice.
```

**`@Transactional`** **alone does not prevent this.** Under PostgreSQL's and MySQL's default isolation (READ COMMITTED / REPEATABLE READ with plain reads), both transactions can read the same value and both write. (Day 3 covered isolation levels: this is a **lost update**.)

### Where it shows up

| Race | Example | Damage |
|---|---|---|
| **Double booking** | Two users book the same seat, hotel room, or appointment slot | Angry customers, refunds, staff handling it manually |
| **Overselling** | 100 units in stock, 103 orders confirmed during a flash sale | Cancellations, reputation damage |
| **Double spending** | Two withdrawals from a wallet with £50, each of £40, both approved | Real money lost |
| **Lost update** | Two admins edit a product; the second save silently overwrites the first | Data loss |
| **Duplicate creation** | Double-click creates two orders; two sign-ups claim the same username | Duplicates, broken uniqueness |
| **Counter drift** | `likes = likes + 1` done as read-then-write in the app | Wrong counts |
| **Coupon reuse** | A single-use coupon applied to two orders at the same time | Revenue loss |
| **Concurrent state transitions** | An order is **cancelled** and **shipped** at the same moment | Inconsistent state |

### Why it's easy to miss

| Reason | Detail |
|---|---|
| **Works in testing** | One user at a time never hits the window |
| **The window is tiny** | Milliseconds, until a **flash sale** or **bot** sends thousands of requests at once |
| **Multiple instances** | Java `synchronized` only protects **one JVM**. With 10 pods, it does nothing |
| **Retries and duplicates** | The same request can arrive twice (Day 11), racing with itself |
| **Caches** | Checking availability in a **cache** and writing to the DB: the cache can be stale |

### The family of fixes (the rest of today)

| Approach | Idea | Concept |
|---|---|---|
| **Atomic conditional update** | Check and change in **one** statement: `UPDATE ... SET qty = qty - 1 WHERE qty >= 1` | 3 |
| **Unique constraint** | Let the **database** reject duplicates (`UNIQUE(event_id, seat_id)`) | 3 |
| **Optimistic locking** | Read with a **version**; update only if the version hasn't changed; retry if it has | 2 |
| **Pessimistic locking** | **Lock the row** (`SELECT ... FOR UPDATE`) so others wait | 2 |
| **Atomic operations in Redis** | `DECR`, Lua scripts: single-threaded execution | 3 |
| **Distributed lock** (with fencing) | Only one process works on a resource at a time | 4 |
| **Holds with expiry** | Reserve first, pay, confirm, or release automatically | 5 |
| **Idempotency / dedup** | The **same** request processed twice has one effect | 6 |
| **Single writer per item (queue)** | Serialize all writes for a hot item through one consumer | 7 |

**The key rule:** never let correctness depend on a **read in the application followed by a separate write**. Push the check into the **write itself**, the **database constraints**, or a **single writer**.

### Before/after: how an answer sounds

**Before**

> "We check whether the seat is available, and if it is, we book it, inside a transaction."

The interviewer will ask, "Two users click at the same millisecond. Both checks pass. What stops a double booking?"

**After**

> "Check-then-act in the application is a race, even inside a transaction at the default isolation level, and synchronized doesn't help across pods. So the check is part of the write: booking is an UPDATE of the seat row from AVAILABLE to HELD with a WHERE clause on the status, and if it affects zero rows, someone else got it. A unique constraint on event and seat in the bookings table is a second line of defence. For the hottest events, where contention is extreme, I'd add a queue in front so the seat inventory has a single writer."

### Remember this

- A **race condition** = the result depends on timing. The classic pattern is **check-then-act**.
- Shows up as **double booking, overselling, double spending, lost updates, duplicates, counter drift, coupon reuse**.
- **`@Transactional`** **alone doesn't fix it** at default isolation. **`synchronized`** **doesn't work across pods.**
- Fixes: **atomic conditional updates, unique constraints, optimistic/pessimistic locks, Redis atomics, distributed locks with fencing, holds with expiry, idempotency, a single writer per item**.
- Rule: **make the check part of the write**, or have **one writer**.

### Quick self-check

A wallet service runs on 6 pods. Its `withdraw` method is `synchronized` and `@Transactional`: it reads the balance, checks it covers the amount, then saves the new balance. Customers occasionally go negative. Why, and what would you change?

*(Answer: `synchronized` only serialises calls **within one JVM**; two withdrawals handled by **different pods** run at the same time. Both read the same balance, both pass the check, and both save, so it's a **lost update / double spend**; `@Transactional` at the default isolation doesn't stop it. Fix: make the check part of the write, `UPDATE wallets SET balance = balance - :amt WHERE id = :id AND balance >= :amt` and treat **0 rows updated** as "insufficient funds"; or use **optimistic locking** (version column) or **`SELECT ... FOR UPDATE`**; record each withdrawal with an **idempotency key** so retries don't withdraw twice, and keep a **ledger** of entries.)*

## Concept 2: Optimistic Locking vs Pessimistic Locking

### The idea in one line

**Optimistic locking** assumes conflicts are **rare**: read freely, then update **only if nobody changed the row** since you read it (checked with a **version column**), and **retry** if they did. **Pessimistic locking** assumes conflicts are **likely**: **lock the row** when you read it (`SELECT ... FOR UPDATE`), so others **wait** until you're done. Today's "done when": choose **optimistic for low contention**, **pessimistic (or atomic updates) for moderate contention**, and **queues / single writers for very high contention**.

### Simple example: editing a shared document

- **Optimistic:** everyone edits their own copy. When you save, the system checks: "Has anyone saved since you opened it?" If not, your save goes through. If yes, you're told "**someone changed this, please review and try again**." Great when people rarely edit the same paragraph.
- **Pessimistic:** you **check out** the document. While you have it, nobody else can edit; they **wait** until you check it in. Safe when lots of people want the same document, but others queue, and if you go to lunch with it checked out, everyone's stuck.

### Optimistic locking

```
products
id     | price  | version
p-1    | 49.99  | 7
```

```
1. Read:   SELECT id, price, version FROM products WHERE id = 'p-1'   → version 7
2. Update: UPDATE products SET price = 44.99, version = 8
           WHERE id = 'p-1' AND version = 7
3. Rows updated = 1 → success
   Rows updated = 0 → someone else changed it (version is now 8)
                    → reload and retry, or report
```

In JPA, it's one annotation:

```
@Entity
public class Product {
    @Id String id;
    BigDecimal price;
    @Version long version;     // Hibernate adds "AND version = ?" and increments it
}

// On conflict, Hibernate throws OptimisticLockException
// (Spring: ObjectOptimisticLockingFailureException)
@Retryable(retryFor = ObjectOptimisticLockingFailureException.class, maxAttempts = 3,
           backoff = @Backoff(delay = 20, multiplier = 2, random = true))
@Transactional
public void changePrice(String id, BigDecimal price) { ... }
```

| Strengths | Weaknesses |
|---|---|
| **No locks held** while reading or thinking: high concurrency when conflicts are rare | **Retries** under contention: wasted work, and with many contenders, most attempts fail ("retry storms") |
| No deadlocks | Not good for **hot rows** with many concurrent writers |
| Works across **long user interactions** (edit form open for 5 minutes) and even **HTTP** (ETag + `If-Match`) | Every writer must use the version check |
| Simple with JPA `@Version` | The user may need to **resolve** the conflict (for edits) |

**Optimistic locking over HTTP:** return the version as an **ETag**; the client sends `If-Match: "7"` on PUT; the server returns **412 Precondition Failed** if it changed. This stops two admins silently overwriting each other's edits.

### Pessimistic locking

```
BEGIN;
SELECT quantity FROM stock WHERE sku = 'A1' FOR UPDATE;   -- row locked
-- other transactions doing FOR UPDATE / UPDATE on this row now WAIT
UPDATE stock SET quantity = quantity - 1 WHERE sku = 'A1';
COMMIT;                                                     -- lock released
```

```
// Spring Data JPA
@Lock(LockModeType.PESSIMISTIC_WRITE)
@QueryHints(@QueryHint(name = "jakarta.persistence.lock.timeout", value = "2000"))
@Query("select s from Stock s where s.sku = :sku")
Stock lockBySku(@Param("sku") String sku);
```

| Variant | Behaviour | Use |
|---|---|---|
| `FOR UPDATE` | Wait for the lock | Normal pessimistic locking |
| `FOR UPDATE NOWAIT` | **Fail immediately** if locked | "Someone else is on it": tell the user or try another item |
| `FOR UPDATE SKIP LOCKED` | **Skip** locked rows, take the next free ones | **Job queues** and **picking any free seat/item** from a pool: many workers without blocking each other |
| `FOR SHARE` | Shared lock: others can read-lock but not update | Protect a row you depend on from changing |

| Strengths | Weaknesses |
|---|---|
| **No retries**: conflicting requests wait their turn | **Blocking**: waiting transactions hold threads and DB connections (Day 19) |
| Correct under moderate contention | **Deadlocks** if rows are locked in different orders (the DB detects and kills one) |
| Simple mental model | **Lock held for the whole transaction**: never do slow work or remote calls while holding it |
|   | Hot rows become a **serial bottleneck**: throughput ≈ 1 ÷ transaction time |

**Rules:** keep the locked transaction **tiny**, lock rows in a **consistent order** (e.g. by ID) to avoid deadlocks, set a **lock timeout**, and never call other services while holding the lock.

### Atomic conditional updates: often the best of both

Many cases don't need a separate read at all:

```
UPDATE stock SET quantity = quantity - 1
WHERE sku = 'A1' AND quantity >= 1;
-- 1 row → reserved;  0 rows → out of stock
```

This takes a row lock **only for the instant of the update**, needs **no retries** and **no read**. It's the go-to answer for counters, stock, balances and simple status transitions (Concept 3).

### Choosing by contention (today's "done when")

| Contention | Example | Choose | Why |
|---|---|---|---|
| **Low**: conflicts rare | Users editing **their own** profile; admins editing products; most order updates | **Optimistic locking** (`@Version`, ETags) | No waiting, no locks held; the rare conflict is a cheap retry or a "please reload" |
| **Moderate**: some concurrent writers to the same row | Stock for a popular product; a shared account balance | **Atomic conditional update**, or **pessimistic** **`FOR UPDATE`** with short transactions | Optimistic would retry too often. Short row locks serialise writers efficiently |
| **High**: many writers to the **same** row or small set (hot item) | Flash sale on one product, 10,000 users on 100 seats, a viral item | **Avoid fighting over one row**: **Redis atomic counters/Lua** as a gate, **queue / single writer** per item, **pre-split** inventory (shards of stock), `SKIP LOCKED` to spread over many rows | Both optimistic (retry storms) and pessimistic (long lock queues, pool exhaustion) **break down** on a single hot row |
| **Long user "think time"** | Editing a document, filling a checkout form | **Optimistic**, or **holds with expiry** (Concept 5) | Never hold a DB lock while a human thinks |

#### What goes wrong if you choose badly

| Mistake | Result |
|---|---|
| **Optimistic under high contention** | 1,000 requests read version 7; one succeeds, 999 fail and retry; then 998 fail... **Wasted work, latency spikes, retry storms** |
| **Pessimistic under high contention** | 1,000 transactions **queue** on one row lock, each holding a DB connection; the pool (and Tomcat threads) fill, **everything else stalls** |
| **Pessimistic with slow work inside** | Locks held for seconds; throughput collapses; deadlocks |
| **Optimistic with no retry/handling** | Users see errors for normal conflicts |

#### How to say it in an interview

> "It depends on contention. When conflicts are rare, like users editing their own data or admins editing products, I'd use optimistic locking with a version column, JPA's @Version, and ETags over HTTP: no locks held, and the occasional conflict is a cheap retry or a 'please reload.' When several requests regularly hit the same row, like stock for a popular item, optimistic locking turns into a retry storm, so I'd use an atomic conditional update or a short SELECT FOR UPDATE, keeping the transaction tiny and lock order consistent. When contention is extreme, like a flash sale on one item, no row-level lock survives thousands of writers per second, so I'd take the contention off the database: an atomic Redis counter or Lua script as the gate, a queue with a single writer per item, or inventory split into several rows."

### Before/after: how an answer sounds

**Before**

> "We'll use transactions so it's safe."

The interviewer will ask, "Which locking? And what happens when 5,000 people try to buy the same item in the same second?"

**After**

> "Profile edits use optimistic locking with @Version and If-Match ETags, because conflicts are rare. Stock uses an atomic conditional decrement, which locks the row only for the instant of the update. For the flash-sale item, I'd move the hot counter to Redis with an atomic Lua decrement as the gate and serialise confirmed orders through a partitioned queue, because neither optimistic retries nor row locks hold up with thousands of writers on one row."

### Remember this

- **Optimistic:** read freely, update `WHERE version = ?`, **retry on conflict**. JPA **`@Version`**, HTTP **ETag/If-Match (412)**. Best for **low contention** and long think time.
- **Pessimistic:** **`SELECT ... FOR UPDATE`** locks the row; others **wait**. Variants **`NOWAIT`**, **`SKIP LOCKED`**. Best for **moderate contention**, short transactions. Watch **deadlocks**, held connections.
- **Atomic conditional update** (`... WHERE qty >= 1`): often simplest and best for counters and status changes.
- **High contention on one item:** take it **off the single row**: Redis atomics, **queue/single writer**, split inventory, `SKIP LOCKED` across many rows.
- Bad choices: optimistic → **retry storms**; pessimistic → **lock queues and pool exhaustion**.

### Quick self-check

An event platform uses optimistic locking on a single `available_tickets` counter row per event. For normal events it works well, but when a popular concert goes on sale, most purchase attempts fail with `OptimisticLockException` even though tickets remain, and the database CPU spikes. Explain and fix.

*(Answer: A single counter row is a **hot spot** under **high contention**: thousands of requests read the same version, only **one** update per version succeeds, and the rest fail and **retry**, so most attempts fail and retries add even more load: a **retry storm**. Fixes: replace read-modify-write with an **atomic conditional update** (`UPDATE ... SET available = available - :n WHERE event_id = ? AND available >= :n`), which needs no retries; for very hot sales, move the gate to **Redis** (atomic `DECRBY`/Lua) or a **queue with one writer per event**; or model **individual seats/tickets as rows** and claim them with **`SKIP LOCKED`** or conditional updates, spreading contention across many rows. Add a **waiting room** to meter traffic (Concept 7).)*

## Concept 3: Atomic Operations in the Database and in Redis

### The idea in one line

An **atomic operation** happens **all at once** from everyone else's point of view: nobody can slip in between the check and the change. Databases give you atomic **conditional updates**, **unique constraints**, **upserts** and `RETURNING`; Redis gives you single-threaded commands like **`INCR`/`DECR`**, **`SET NX`**, and **Lua scripts** that run as one step. Using these, most race conditions disappear **without explicit locks**.

### Simple example: a ticket machine at the deli counter

Instead of customers arguing about who was first, the deli has a **ticket machine**. Pulling a ticket is **one action**: you can't both get number 42. The machine does the "check and take" for you, atomically.

Atomic operations are ticket machines for your data: the **database or Redis** guarantees that two requests can't both "get number 42."

### Atomic operations in the database

#### 1. Conditional update (compare-and-set in SQL)

```
-- Reserve stock only if enough is left
UPDATE stock SET quantity = quantity - :n
WHERE sku = :sku AND quantity >= :n;
-- rows affected: 1 = reserved, 0 = not enough stock

-- Move a seat from AVAILABLE to HELD only if it's still available
UPDATE seats SET status = 'HELD', held_by = :user,
                 hold_expires_at = now() + interval '10 minutes'
WHERE event_id = :e AND seat_id = :s AND status = 'AVAILABLE';

-- Debit a wallet only if the balance covers it
UPDATE wallets SET balance = balance - :amt WHERE id = :id AND balance >= :amt;
```

The row is locked only for the instant of the update. Two concurrent requests are **serialised by the database**, and the second sees the **updated** value in its `WHERE` check.

#### 2. State machines in the WHERE clause

```
UPDATE orders SET status = 'SHIPPED'
WHERE id = :id AND status = 'PAID';        -- can't ship a CANCELLED order

UPDATE orders SET status = 'CANCELLED'
WHERE id = :id AND status IN ('PENDING', 'PAID');   -- can't cancel a SHIPPED one
```

Whichever runs first wins; the other affects **0 rows** and can report "order already shipped/cancelled." No double transitions.

#### 3. Unique constraints

```
CREATE UNIQUE INDEX one_booking_per_seat ON bookings (event_id, seat_id)
  WHERE status IN ('HELD', 'CONFIRMED');                -- partial unique index (PostgreSQL)

CREATE UNIQUE INDEX one_use_per_coupon ON coupon_redemptions (coupon_code);
CREATE UNIQUE INDEX usernames ON users (lower(username));
```

The database rejects the second insert with a **unique violation**, which the app turns into "seat already taken" / "coupon already used." It's the **last line of defence**: even if application logic has a bug, the data can't become wrong.

#### 4. Upserts

```
INSERT INTO page_views (page_id, day, views) VALUES (:p, :d, 1)
ON CONFLICT (page_id, day) DO UPDATE SET views = page_views.views + 1;
```

Atomic "create or increment," with no read-then-insert race. (MySQL: `INSERT ... ON DUPLICATE KEY UPDATE`.)

#### 5. RETURNING to get the result in the same step

```
UPDATE stock SET quantity = quantity - 1 WHERE sku = :sku AND quantity >= 1
RETURNING quantity;                          -- the new value, atomically
```

#### 6. Isolation level SERIALIZABLE

PostgreSQL's **SERIALIZABLE** isolation detects conflicting transactions and **aborts** one (you must **retry**). It makes complex multi-row checks safe, at the cost of retries under contention. Use it for **complex invariants** ("no more than 3 bookings per user per day") that a single conditional update can't express.

### Atomic operations in Redis

Redis executes commands **one at a time** (single-threaded command execution), so each command is atomic.

| Command | Use |
|---|---|
| **`INCR`** **/** **`DECR`** **/** **`INCRBY`** **/** **`DECRBY`** | Counters, rate limits (Day 13), stock gates |
| **`SET key value NX PX 10000`** | Set **only if not exists**, with expiry: claim a seat hold, simple lock, dedup marker |
| **`SETNX`**, `HSETNX` | Older "set if not exists" forms |
| **`GETDEL`**, `GETSET` | Read and change in one step |
| **`ZADD`** **with** **`NX`/`GT`** | Sorted-set updates with conditions |
| **`LPUSH`/`RPOP`**, `BLMOVE` | Simple queues |
| **`MULTI`/`EXEC`** | A batch of commands executed together (but **no** conditional logic inside, and no rollback on errors) |
| **`WATCH`** **+** **`MULTI`** | Optimistic check-and-set on keys (transaction aborts if a watched key changed) |
| **Lua scripts** (`EVAL`, `EVALSHA`, or **Functions** in Redis 7) | **Arbitrary check-then-act logic as one atomic step** |

#### The flash-sale gate with DECR

```
Before the sale:  SET stock:sku-1 100

Each purchase attempt:
  n = DECR stock:sku-1
  if n >= 0 → you got one (continue to create the order)
  if n <  0 → sold out (INCR back to keep it at 0, or just ignore negatives)
```

Redis can handle **very high** request rates on one key, so it absorbs the stampede instead of the database.

#### Check-then-act with a Lua script

```
-- KEYS[1] = stock key, KEYS[2] = per-user purchases key; ARGV[1] = user, ARGV[2] = limit
local stock = tonumber(redis.call('GET', KEYS[1]) or '0')
if stock <= 0 then return -1 end                           -- sold out
local bought = tonumber(redis.call('HGET', KEYS[2], ARGV[1]) or '0')
if bought >= tonumber(ARGV[2]) then return -2 end          -- per-user limit reached
redis.call('DECR', KEYS[1])
redis.call('HINCRBY', KEYS[2], ARGV[1], 1)
return stock - 1                                           -- remaining stock
```

Both keys must be in the **same hash slot** in Redis Cluster (use a hash tag like `{sku-1}`).

#### Redis atomics: what to watch

| Concern | Detail |
|---|---|
| **Durability** | Redis is in memory; with async replication, a **failover can lose** the latest writes. A stock counter could "come back" (Day 10) |
| **Source of truth** | Use Redis as the **fast gate**, and record the real order/booking in the **database** (with its own constraints) |
| **Reconciliation** | Periodically compare Redis counters with the database and correct drift |
| **Long Lua scripts** | Block Redis for everyone. Keep them short |
| **Compensation** | If the later DB step fails, **give the unit back** (`INCR`) or let a hold expire |

### Choosing between DB and Redis atomics

|   | Database atomics | Redis atomics |
|---|---|---|
| Durability | **Strong** (committed, replicated) | Weaker (in memory, async replicas) |
| Throughput on one hot key | Limited by row locking and the DB (hundreds to a few thousand updates/s on one row) | **Very high** (tens of thousands+ ops/s on one key) |
| Rich constraints | **Yes** (unique, foreign keys, transactions) | Limited to what you script |
| Best as | **Source of truth** | **Fast gate / counter / hold** in front of the DB |

**Common pattern for hot items:** Redis decides **quickly** who gets a chance (gate), the database records the result **durably** with conditional updates and unique constraints, and reconciliation fixes any drift.

### Before/after: how an answer sounds

**Before**

> "We read the stock, check it's above zero, and then write the new value."

The interviewer will ask, "What if two requests read 1 at the same time?"

**After**

> "The check is part of the write: UPDATE stock SET quantity = quantity minus one WHERE sku matches AND quantity is at least one, and zero rows affected means sold out. Bookings have a partial unique index on event and seat for active statuses, so even a bug can't double-book, and coupon redemptions have a unique index on the code. Order state changes include the expected current status in the WHERE clause. For the flash-sale item, Redis does an atomic DECR as a gate first, so only as many requests as there is stock reach the database, which remains the source of truth."

### Remember this

- **Atomic** = no one can act between your check and your change.
- DB: **conditional updates** (`WHERE qty >= n`, `WHERE status = 'X'`), **unique constraints** (including **partial**), **upserts**, **`RETURNING`**, **SERIALIZABLE** for complex invariants (with retries).
- Redis: **`INCR/DECR`**, **`SET NX PX`**, **`WATCH/MULTI`**, **Lua scripts** for check-then-act. Same **hash slot** in Cluster.
- Redis is a **fast gate**, the DB is the **source of truth**. Plan for **failover loss** and **reconciliation**.
- **Unique constraints** are the last line of defence.

### Quick self-check

A coupon service checks `SELECT count(*) FROM redemptions WHERE coupon = 'WELCOME10' AND user_id = ?` and inserts a redemption if the count is 0. Some users manage to use the single-use coupon twice by double-clicking. Fix it with an atomic approach.

*(Answer: The count-then-insert is a **check-then-act race**: two requests both see 0 and both insert. Add a **unique constraint** on `(coupon_code, user_id)` (or on `coupon_code` alone for globally single-use coupons) and simply **insert**; the second insert fails with a **unique violation**, which the app reports as "coupon already used." Alternatively use `INSERT ... ON CONFLICT DO NOTHING` and check whether a row was inserted. Also send an **idempotency key** with the order so a double-click doesn't create two orders (Concept 6).)*

## Concept 4: Distributed Locks (Redis-Based Locks, Their Risks, and Fencing Tokens)

### The idea in one line

A **distributed lock** lets only **one process across many machines** work on a resource at a time. Redis locks (`SET key token NX PX`) are **fast and convenient**, but they **expire**, so a paused or slow lock holder can **lose the lock without knowing** and keep writing, while another process takes it. A lock is therefore fine for **efficiency** (avoiding duplicate work), but for **correctness** the resource itself must reject stale writers using a **fencing token**, or you should avoid the lock entirely with **atomic operations** (Concept 3). Day 10 covered the theory; today is the practical view.

### Simple example: the meeting room booking sheet

A meeting room has a sign on the door: "**Booked by Priya until 11:00.**"

- Priya's meeting overruns to 11:20, but the sign **expired** at 11:00, so Arjun's team walks in at 11:00 and starts their meeting. Now **two meetings** are in the same room, both believing they have it.
- The fix: the room has a **ticket number** on the door that **increases** with each booking ("current booking: #42"). Anyone presenting an **older** ticket (#41) is turned away. That's a **fencing token**: the **room** checks it, not the people.

### When you actually need a distributed lock

| Use case | Need for correctness? | Better alternative |
|---|---|---|
| Only one instance runs a **scheduled job** (nightly report) | Usually **efficiency** (running twice is wasteful but harmless if idempotent) | Leader election (Day 10), ShedLock, Kubernetes CronJob with `concurrencyPolicy: Forbid` |
| Avoid two workers **processing the same file** | Efficiency | Partitioned queue, `SKIP LOCKED` job table |
| Prevent **double booking** of a seat | **Correctness** | **Atomic conditional update + unique constraint** (Concept 3) |
| Serialise updates to an **account balance** | **Correctness** | Atomic DB update, or single writer per account (Concept 7) |
| Protect a **non-transactional external resource** (a file, a third-party API that can't dedupe) | Correctness | Lock **plus fencing token**, or idempotency keys at the resource |

**Rule of thumb:** if a database or the resource itself can enforce the rule **atomically**, prefer that over a lock.

### The basic Redis lock

```
Acquire:  SET lock:seat:A12 <random-token> NX PX 10000
          → OK  = acquired for 10 s
          → nil = someone else holds it

Release (only if WE still hold it), as one atomic Lua script:
  if redis.call('GET', KEYS[1]) == ARGV[1] then
      return redis.call('DEL', KEYS[1])
  else
      return 0
  end
```

| Detail | Why |
|---|---|
| **`NX`** | Only one client can create the key |
| **`PX`** **expiry** | If the holder **crashes**, the lock frees itself, otherwise it would be stuck forever |
| **Random token** per holder | So a client only deletes **its own** lock, never someone else's after expiry |
| **Atomic check-and-delete** (Lua) | Prevents deleting a lock that expired and was taken by another client in between |

In Java, **Redisson** provides `RLock` with **lease renewal** (a "watchdog" that extends the expiry while the holder is alive), **fair locks**, and more:

```
RLock lock = redisson.getLock("lock:report:daily");
if (lock.tryLock(0, TimeUnit.SECONDS)) {       // watchdog renews while we're alive
    try { generateReport(); }
    finally { lock.unlock(); }
}
```

### The risks

| Risk | What happens |
|---|---|
| **Process pause** (GC pause, VM freeze, CPU throttling, Day 10) | Holder pauses for longer than the expiry. Lock expires, another client acquires it. The first wakes up, **still thinks it holds the lock**, and writes. **Two writers** |
| **Slow work** | The task takes longer than the lease. Renewal (watchdog) helps, but a long pause can still stop renewal |
| **Network delays** | A write sent before expiry **arrives after** another holder has started |
| **Redis failover** | The lock key was on the primary; it fails before replicating; the new primary **has no lock**; a second client acquires it |
| **Clock problems** | Expiry depends on time. Redis uses its own clock, but clock jumps on Redis nodes affect TTLs |
| **Forgetting to release / releasing the wrong lock** | Stuck work, or deleting someone else's lock (fixed by tokens + Lua) |

#### Redlock

**Redlock** acquires the lock on a **majority of independent Redis nodes** (e.g. 3 of 5) to survive a single node failure. It's **debated** (Martin Kleppmann's critique vs Antirez's response, Day 10): it still relies on timing assumptions and **doesn't solve the pause problem**. For correctness, you still need **fencing**.

### Fencing tokens

```
1. Client A acquires the lock and gets token 33 (an increasing number)
2. A pauses (GC) for 15 s. The lock expires.
3. Client B acquires the lock and gets token 34. B writes to storage with token 34.
   Storage records: highest token seen = 34
4. A wakes up and writes with token 33 → storage REJECTS it (33 < 34)
```

| Requirement | How |
|---|---|
| **Monotonically increasing tokens** | A Redis `INCR` counter issued with each acquisition, ZooKeeper's zxid / sequence nodes, **etcd's revision**, a database sequence |
| **The resource checks the token** | Store `last_token` with the resource and reject writes with a lower token: `UPDATE accounts SET ..., last_token = :t WHERE id = :id AND last_token < :t` |
| **Every write carries the token** | Not just the first one |

**If the resource can't check tokens** (a third-party API, a plain file), a lock **can't** guarantee correctness. Use **idempotency keys** at the resource, or design so duplicates are harmless.

#### Better options for correctness

| Option | Why |
|---|---|
| **etcd / ZooKeeper** (consensus-based, Day 10) | Leases tied to sessions, **revisions** usable as fencing tokens, no async-replication loss |
| **Database row locks or conditional updates** | The data and the lock live in the **same** transactional system |
| **Single writer** (partitioned queue, Concept 7) | No lock needed: only one consumer touches each key |

### A lock decision table

| Need | Use |
|---|---|
| Avoid **duplicate work** (efficiency), occasional overlap is harmless | **Redis lock** (Redisson, ShedLock) with expiry |
| **Correctness** on data in your database | **Atomic conditional update**, unique constraint, `FOR UPDATE` |
| **Correctness** on an external resource that supports tokens/versions | Lock (etcd/ZooKeeper preferred) **+ fencing token** checked by the resource |
| **Correctness** at high throughput on hot keys | **Single writer per key** via a partitioned queue |
| Scheduled job on one instance | Leader election / ShedLock / Kubernetes CronJob |

### Before/after: how an answer sounds

**Before**

> "We'll use a Redis lock on the seat so only one user can book it."

The interviewer will ask, "What if the lock holder pauses for longer than the lock's expiry?"

**After**

> "For the seat itself I wouldn't rely on a lock: the hold is an atomic conditional update from AVAILABLE to HELD plus a partial unique index, so the database can't double-book even if two requests race. I'd use a Redis lock only for efficiency, like making sure one instance runs the hold-expiry sweeper, with Redisson's watchdog and a random token so we never release someone else's lock. If a lock ever protected correctness, such as writes to an external system, it would need a fencing token: an increasing number from etcd that the resource checks, rejecting writes from a holder whose lock expired during a GC pause or a Redis failover."

### Remember this

- Redis lock: **`SET key token NX PX`**, release with an atomic **check-token-then-delete** (Lua). **Redisson** adds lease renewal.
- Risks: **pauses past expiry, slow work, network delays, Redis failover losing the lock**, clock issues. **Redlock doesn't fix pauses.**
- Locks are fine for **efficiency**. For **correctness**, the **resource must check a fencing token** (increasing number), or don't use a lock.
- Prefer **atomic DB operations, unique constraints, consensus-backed leases (etcd/ZooKeeper), or single writers**.

### Quick self-check

A payout worker takes a Redis lock (30 s expiry) per merchant, calculates the payout, and calls the bank's API to send money. Occasionally a merchant is paid twice. How can that happen, and how would you fix it?

*(Answer: If the worker **pauses** (GC, slow bank call, network delay) for **longer than 30 s**, the lock **expires**, another worker acquires it and starts a payout, and the first worker then **resumes and also pays**; a Redis **failover** can lose the lock too. The bank API can't check fencing tokens, so the lock can't guarantee correctness. Fix: make the payout **idempotent**: record each payout in the database with a **unique key** (merchant + payout period) **before** calling the bank (status PENDING, via a conditional insert), send that key to the bank as an **idempotency key**, and **reconcile** unknown outcomes (Day 11's safe payment retry). Keep the lock only as an efficiency measure, or replace it with a **single writer per merchant** via a partitioned queue.)*

## Concept 5: Seat Hold with Expiry (Reserve, Pay, Confirm, Release)

### The idea in one line

When buying something scarce takes time (choosing, entering card details, 3-D Secure), you don't lock the database while the user thinks. Instead, **hold** the item for a **short time** with an **expiry**: **reserve** it atomically, let the user **pay**, then **confirm** it if payment succeeds, or **release** it if payment fails, the user gives up, or the hold **times out**. Today's practice: **10,000 users competing for 100 seats**.

### Simple example: trying on clothes

In a busy shop, you take a jacket to the **changing room**. While you're in there, nobody else can buy **that** jacket: it's **held** for you. If you buy it, it's yours. If you leave it on the rail, it goes back on sale. And if you've been in there for **an hour**, a member of staff eventually knocks and **puts it back** (expiry).

Nobody **locks the shop doors** while you decide. Only the one item is set aside, for a limited time.

### The seat lifecycle

```
          hold (atomic)               payment succeeds
AVAILABLE ─────────────→ HELD ─────────────────────────→ BOOKED (confirmed)
    ↑                     │
    │   release: payment fails / user cancels / hold expires
    └─────────────────────┘
```

| State | Meaning |
|---|---|
| **AVAILABLE** | Can be held by anyone |
| **HELD** | Reserved for **one** user until `hold_expires_at` (e.g. 10 minutes). Others see it as unavailable |
| **BOOKED** | Paid and confirmed. Permanent |
| (optional) **BLOCKED** | Not for sale (house seats, broken seats) |

### The data model

```
seats
event_id | seat_id | status     | held_by  | hold_id  | hold_expires_at      | version
e-1      | A12     | AVAILABLE  | null     | null     | null                 | 3
e-1      | A13     | HELD       | u-42     | h-9f3    | 2026-11-29 10:24:00  | 4
e-1      | A14     | BOOKED     | u-17     | h-77a    | null                 | 6

holds
hold_id | user_id | event_id | seats        | status   | expires_at | payment_id
h-9f3   | u-42    | e-1      | [A13]        | ACTIVE   | 10:24:00   | p-551
```

### The four steps

#### 1. Reserve (hold) atomically

```
UPDATE seats
SET status = 'HELD', held_by = :user, hold_id = :holdId,
    hold_expires_at = now() + interval '10 minutes'
WHERE event_id = :e AND seat_id IN (:seats)
  AND (status = 'AVAILABLE' OR (status = 'HELD' AND hold_expires_at < now()));
-- rows updated must equal the number of seats requested; otherwise ROLLBACK
-- (someone else got at least one of them → ask the user to pick again)
```

| Detail | Why |
|---|---|
| **Atomic conditional update** | No double holds, no explicit lock (Concept 3) |
| **All-or-nothing for multiple seats** | A group booking of 4 must get all 4 or none: one transaction, check the row count |
| **Lock seats in a consistent order** (e.g. sorted seat IDs) | Avoids **deadlocks** between two multi-seat holds |
| **Treat expired holds as available** | Even if the cleanup job hasn't run yet, an expired hold can be taken |
| **One active hold per user per event** (optional) | Stops one user (or bot) holding hundreds of seats: a unique index or a check |
| **Return** **`hold_id`** **and** **`expires_at`** | The client shows a **countdown timer** |

#### 2. Pay

```
Client → Checkout: pay for hold h-9f3 (Idempotency-Key: h-9f3:pay)
Checkout:
  - verify the hold is ACTIVE, belongs to this user, and has time left
    (add a margin: refuse to start payment if < 60 s remain)
  - create payment PENDING; authorise the card with the provider (Day 11's safe retry)
```

| Detail | Why |
|---|---|
| **Idempotency key per hold** | Double-click or retry doesn't charge twice |
| **Authorise, then capture after confirming** (Day 11) | If the seat can't be confirmed, **void** the authorisation instead of refunding |
| **Time margin** | Don't start a payment that will finish after the hold expires |

#### 3. Confirm

```
UPDATE seats SET status = 'BOOKED', hold_expires_at = NULL
WHERE event_id = :e AND hold_id = :holdId AND status = 'HELD';
-- rows updated must equal the hold's seat count
-- (also accepts slightly-expired holds if nobody else took them:
--  there is deliberately no "AND hold_expires_at > now()")
```

Then **capture** the payment, mark the hold **CONFIRMED**, and publish `BookingConfirmed` via the **outbox** (tickets, email).

**The race to handle:** payment succeeds **just after** the hold expired and **someone else** took the seat:

| Situation | Handling |
|---|---|
| Hold expired, seat **still free** | The conditional update above still succeeds (condition is on `hold_id`, and nobody replaced it). Confirm |
| Hold expired, seat **taken by another user** | Update affects 0 rows → **void/refund** the payment, tell the user, offer nearby seats |
| Payment result **unknown** (timeout) | Keep the hold in **PAYMENT_PENDING** a little longer; **reconcile** with the provider before releasing (Day 11) |

#### 4. Release

| Trigger | Action |
|---|---|
| **Payment fails** / user cancels | Release immediately: `UPDATE seats SET status='AVAILABLE', held_by=NULL, hold_id=NULL WHERE hold_id = :h AND status = 'HELD'` |
| **Hold expires** | **Lazily**: treated as available by the hold query. **Actively**: a sweeper job releases expired holds every few seconds (using `FOR UPDATE SKIP LOCKED` in batches), and publishes `SeatsReleased` so caches and waiting users update |
| **Redis TTL** (if holds live in Redis) | Key expiry frees the seat automatically; a keyspace notification or sweeper updates the DB |

**Never release a hold whose payment is still in progress.** Check payment status first.

### Practice: 10,000 users hit the same 100 seats

#### The problem

```
10:00:00  sale opens. 10,000 users click "Buy" within a few seconds.
Only 100 seats. 9,900 users will be disappointed no matter what.
Goals: never double-book, never oversell, stay up, be fair,
       and fail fast for those who miss out.
```

#### The design

```
Users ──→ CDN (static event page, seat map snapshot)
      ──→ WAITING ROOM / virtual queue (admits users in batches, e.g. 500 per minute,
          random or first-come order, issues signed "admission tokens")
      ──→ API gateway (rate limit per user/IP, bot protection, admission token required)
      ──→ Booking Service
             │ 1. HOLD: atomic conditional UPDATE on seat rows (or Redis gate, below)
             │          10-minute hold, max 4 seats per user, 1 active hold per user
             │ 2. PAY:  Payment Service (authorise, idempotency key = hold ID)
             │ 3. CONFIRM: conditional UPDATE HELD→BOOKED by hold_id, capture payment
             │ 4. RELEASE: on failure/cancel; sweeper for expired holds
             ▼
        PostgreSQL (seats = source of truth, partial unique index)
        Redis (seat-map cache, availability counts, optional hold gate)
        Outbox → Kafka → tickets, email, seat-map updates to clients (SSE/WebSocket)
```

#### Why each part is there

| Part | Purpose |
|---|---|
| **Waiting room** | Turns a spike of 10,000 into a **steady trickle**. Protects everything behind it. Fairness (random order or FIFO) and a clear "you're #3,412 in line" experience (Queue-it, Cloudflare Waiting Room, or home-built with Redis) |
| **Rate limits and bot protection** | Stops scripts grabbing seats (Day 13) |
| **Seat map from a cache** | Reads (who sees which seats) don't hit the database. Slightly stale is fine: the **hold** is the real check |
| **Atomic holds on individual seat rows** | 100 rows, not one counter: contention is **spread** across seats, and each hold is a quick conditional update |
| **Per-user limits** | Max 4 seats, 1 active hold: fairness and anti-hoarding |
| **Short holds with countdown** | Seats come back quickly if users don't pay |
| **Idempotent payment + authorise/capture** | No double charges; easy void if confirmation fails |
| **Sweeper + lazy expiry** | Seats are never stuck in HELD |
| **Live seat-map updates** | Users stop choosing seats that just went |

#### Handling the "everyone wants the best seats" hot spot

| Option | Detail |
|---|---|
| **Seat selection with retries** | If a hold fails (0 rows), return **instantly** with "seat just taken" and suggest the next best seats |
| **"Best available" allocation** | User asks for "2 seats, best available"; the server picks free seats with **`FOR UPDATE SKIP LOCKED`** ordered by quality, so concurrent requests take **different** seats instead of fighting over the same ones |
| **Redis gate first** | `DECR available:e-1` (Concept 3): once it hits zero, return "sold out" **without touching the database**. 9,900 requests are answered by Redis |
| **Queue per event** (Concept 7) | All hold requests for this event processed by **one** consumer in order: no contention at all, at the cost of a bit of latency |

#### Numbers

```
10,000 attempts in ~10 s = ~1,000 req/s at the Booking Service
(much less after the waiting room)
Each hold: 1 conditional UPDATE on ≤ 4 rows, ~2 to 5 ms
100 seats sell in seconds; the remaining ~9,900 requests are answered by the Redis gate:
"sold out" in under a millisecond, no DB work
```

#### The flow, as a timeline for one user

```
10:00:03  admitted from the waiting room
10:00:05  POST /holds {seats: [A12, A13]}  → UPDATE … 2 rows → HELD, expires 10:10:05
10:00:40  POST /holds/h-9f3/pay  (Idempotency-Key: h-9f3:pay) → authorise OK
10:00:41  confirm: UPDATE seats … WHERE hold_id = h-9f3 AND status='HELD' → 2 rows → BOOKED
          capture payment, outbox: BookingConfirmed → tickets emailed
Alternative: card declined → release hold → seats back to AVAILABLE → seat map updated
Alternative: user closes the tab → 10:10:05 hold expires → sweeper releases at 10:10:08
```

### Before/after: how an answer sounds

**Before**

> "When a user selects a seat, we lock it until they pay."

The interviewer will ask, "Lock it how, for how long, and what happens to 10,000 users arriving in the same second?"

**After**

> "A waiting room admits users in batches, so the booking service sees a steady flow, with rate limits and bot checks at the gateway. Holding a seat is an atomic conditional update from AVAILABLE, or an expired HELD, to HELD with the user, a hold ID and a ten-minute expiry, all-or-nothing for group bookings, with seats locked in a fixed order and a limit of four seats and one hold per user. Payment is authorised with the hold ID as the idempotency key; confirmation moves HELD to BOOKED by hold ID, then captures. If the seat was lost after expiry, we void the authorisation. Declined payments release immediately, and a sweeper using SKIP LOCKED releases expired holds. A Redis counter answers 'sold out' for everyone after the hundredth seat without touching the database, and a partial unique index guarantees no double booking."

### Remember this

- **Hold, don't lock:** reserve with an **expiry**, let the user pay, then **confirm** or **release**.
- **Hold** = atomic conditional update (`AVAILABLE` or expired `HELD` → `HELD`), **all-or-nothing**, **consistent lock order**, per-user limits.
- **Pay** with an **idempotency key per hold**; **authorise then capture**; leave a **time margin**.
- **Confirm** by `hold_id` (`HELD → BOOKED`); if the seat was lost, **void** the payment.
- **Release** on failure, cancel, or **expiry** (lazy + **sweeper** with `SKIP LOCKED`). Never release while payment is unknown.
- **10,000 vs 100:** **waiting room**, rate limits, cached seat map, holds on **individual seat rows**, **Redis "sold out" gate**, `SKIP LOCKED` for best-available, live seat-map updates, **unique index** as the final guard.

### Quick self-check

A user's payment succeeds 30 seconds after their 10-minute hold expired. In those 30 seconds, another user held and paid for the same seat. What should happen, and how does your design make sure of it?

*(Answer: The **second** user's booking is valid: they got the seat legitimately after the hold expired. When the first user's confirmation runs `UPDATE ... WHERE hold_id = :h1 AND status = 'HELD'`, it affects **0 rows** (the seat now has the second user's hold or is BOOKED), so the system must **not** book it. Instead it **voids** the first user's card **authorisation** (no money moves, since we authorise before capture), tells them the hold expired, and offers **alternative seats**. The conditional update by `hold_id` and the **partial unique index** on active bookings guarantee no double booking; a **time margin** before starting payment makes this case rarer.)*

## Concept 6: Idempotent Consumers and De-duplication

### The idea in one line

In concurrent systems the **same request or message often arrives more than once**: double-clicks, client retries, at-least-once delivery, and concurrent duplicates racing **each other**. Day 11 introduced **idempotency keys** and **dedup tables**; today focuses on the **concurrency** side: making sure two copies arriving **at the same moment** can't both get through, handling **out-of-order** messages with **versions**, and choosing **where** dedup happens.

### Simple example: a parcel delivered twice

A courier's system glitches and sends **two drivers** with the same parcel to your door at the same time.

- If the doorman just asks "**has a parcel with this tracking number already been signed for?**" and both drivers ask at **the same moment**, he might say "no" to both.
- What works: a **single signature book** where each tracking number can appear **only once**. The second driver's signature **can't be written**, because the line is already taken.

That's the difference between **checking** for a duplicate and **atomically claiming** the ID.

### Where duplicates come from

| Source | Example |
|---|---|
| **User actions** | Double-click "Pay," refresh on the confirmation page |
| **Client and gateway retries** | Timeout, retry, but the first request succeeded (Day 11) |
| **At-least-once messaging** | Kafka redelivers after a consumer crash before committing the offset (Day 8) |
| **Outbox relays** | Re-publishing after a crash (Day 9) |
| **Concurrent consumers** | A rebalance gives the same partition to a new consumer while the old one is still finishing |
| **Webhooks** | Providers send the same event several times |

### Concurrency-safe de-duplication

#### The wrong way: check, then act

```
if (!processedRepo.existsById(eventId)) {    // both copies see "not processed"
    handle(event);                           // both handle it
    processedRepo.save(new Processed(eventId));
}
```

#### The right way: claim atomically, in the same transaction as the work

```
@Transactional
public void on(PaymentCaptured e) {
    int claimed = jdbc.update(
        "INSERT INTO processed_events(consumer, event_id) VALUES (?, ?) " +
        "ON CONFLICT DO NOTHING",
        "order-service", e.eventId());
    if (claimed == 0) return;              // a copy already claimed it (or is claiming it)
    orders.markPaid(e.orderId());          // same transaction as the claim
}
```

| Why it works | Detail |
|---|---|
| **Primary key / unique constraint** | Only one insert of `(consumer, event_id)` can succeed; the second **waits** for the first transaction, then sees the conflict |
| **Same transaction as the work** | If the work fails, the claim rolls back, so the retry can do it again |
| **Commit before acknowledging** | Ack the Kafka offset after commit |

#### Idempotency keys for APIs under concurrency (Day 11 recap)

The idempotency table's **primary key** on the key, inserted as **IN_PROGRESS** **before** doing the work, makes two simultaneous identical requests race on that insert: one wins and does the work, the other gets **409 "in progress"** or waits and returns the saved result.

#### Natural idempotency through the state machine

Often the business rule **is** the dedup:

```
UPDATE orders SET status = 'PAID', paid_at = now()
WHERE id = :id AND status = 'PENDING';     -- second copy: 0 rows, harmless
```

```
INSERT INTO bookings (event_id, seat_id, hold_id, ...) VALUES (...)
-- unique (event_id, seat_id) for active bookings: second copy fails cleanly
```

### Out-of-order messages: use versions

Duplicates are one problem; **old messages arriving late** are another:

```
Events for product p-1:   PriceChanged(v=7, £49)  then  PriceChanged(v=8, £44)
Delivered:                v=8 first, then v=7 (retry, different partition, replay)
Naive consumer:           price ends at £49 (WRONG: the older value overwrote the newer)
```

| Fix | How |
|---|---|
| **Version or sequence number in every event** | The producer's entity version, or a per-key sequence |
| **Conditional apply** | `UPDATE product_view SET price = :p, version = :v WHERE id = :id AND version < :v` |
| **Partition by key** (Day 8) | All events for one entity in one Kafka partition keep their order in normal operation |
| **External versioning** in search indexes | Day 16 (`version_type=external`) |

**Last-writer-wins by timestamp** is risky because clocks drift (Day 10). Prefer **versions from the source of truth**.

### Where to de-duplicate

| Layer | Technique | Catches |
|---|---|---|
| **Client** | Disable the button after click, generate an idempotency key per action | Most double-clicks (not reliable alone) |
| **API** | **Idempotency key table** (Day 11) | Retries and double submissions |
| **Business rules** | **Conditional state transitions**, **unique constraints** | Everything that reaches the data, even bugs |
| **Consumers** | **Processed-events table** in the same transaction, or naturally idempotent updates | Redelivery, relay duplicates |
| **External calls** | Pass idempotency keys to providers (payments, email, SMS) | Duplicate side effects outside your system |

**Defence in depth:** the client and API layers reduce duplicates; **constraints and state machines** guarantee correctness.

### Housekeeping

| Concern | Practice |
|---|---|
| **Table growth** | Keep dedup records longer than the maximum redelivery/retry window (e.g. 7 days), then delete in batches or partition by day and drop old partitions |
| **Performance** | Primary key on `(consumer, event_id)`; keep rows small |
| **Redis for dedup** | `SET dedup:{id} 1 NX EX 86400` is fast, but can be lost on failover; fine for **cheap** effects (notifications), not for money |
| **Visibility** | Count duplicates detected: a sudden rise reveals a producer or relay bug |

### Before/after: how an answer sounds

**Before**

> "Before processing, the consumer checks whether it has already handled the event."

The interviewer will ask, "What if two copies arrive at the same moment on two consumers during a rebalance?"

**After**

> "The consumer claims the event by inserting its ID into a processed-events table with a primary key, with ON CONFLICT DO NOTHING, in the same transaction as the work, so of two concurrent copies only one insert succeeds and the other does nothing; the offset is committed after the transaction. The work itself is also a conditional state transition, PENDING to PAID, so even without the table a duplicate would be harmless. Events carry the entity's version, and read models apply them only if the version is newer, so a late, older event can't overwrite fresh data."

### Remember this

- Duplicates come from **users, retries, at-least-once delivery, relays, rebalances, webhooks**, and can arrive **at the same moment**.
- **Never check-then-act** for dedup. **Claim atomically** with a **unique insert** in the **same transaction** as the work; commit, then ack.
- **State-machine updates** and **unique constraints** make operations naturally idempotent.
- **Out-of-order:** carry **versions**, apply only if **newer**, partition by key. Avoid timestamp last-writer-wins.
- Dedup at several layers; **constraints are the guarantee**. Clean up dedup tables after the retry window.

### Quick self-check

A loyalty consumer awards points on `OrderPaid` events. It checks `processed_events` for the event ID, awards points, then inserts the event ID, all in one transaction. During a Kafka rebalance, some customers get double points anyway. Why, and what's the fix?

*(Answer: The **check** (SELECT) and the **insert** are separate steps. During a rebalance, **two consumers** can process the same event **concurrently**: both SELECT, both see "not processed" (neither has committed yet), both award points, and the second insert of the event ID may even fail **after** the points were already added in a separate effect, or succeed if there's no unique key. Fix: **claim first** with `INSERT ... ON CONFLICT DO NOTHING` on a **primary key** `(consumer, event_id)`, and only award points if the insert **affected a row**, **in the same transaction**; or record points as **ledger rows** with a **unique key on the event ID**, so a duplicate insert fails. Commit the offset after the transaction.)*

## Concept 7: Queue-Based Serialization of Writes for Hot Items

### The idea in one line

When thousands of requests per second want to change the **same item** (one product in a flash sale, one popular event, one big account), locks and retries fight over a single row. Instead, send every write for that item through a **queue partitioned by item ID**, so **exactly one consumer** applies them **in order**: no contention, no locks, no retries. The cost is **asynchronous** responses and the need to handle **backlogs**.

### Simple example: one person at the till

At a busy market stall selling the last 50 limited-edition mugs:

- **Chaos (locks/retries):** 300 people all grab at the same box of mugs; there's pushing and arguments, and the stallholder keeps recounting.
- **A queue:** everyone takes a **numbered ticket** and **one assistant** serves them in order: "Number 1, here's your mug. Number 2..." When the 50th mug goes, everyone else is told "**sold out**" straight away. Calm, fair, and nobody gets the same mug twice.

The queue doesn't make the assistant faster, but it removes all the fighting.

### How it works

```
Requests for item X ──→ Kafka topic "purchase-requests" (key = itemId → same partition)
                              │ partition 7 holds ALL requests for item X, in order
                              ▼
                       ONE consumer for partition 7 (single writer for item X)
                         - keeps item X's remaining stock in memory (or reads it once)
                         - processes requests one by one:
                           enough stock? → accept, else reject
                         - writes results in batches to the DB (+ outbox for confirmations)
                              │
                              ▼
       Client learns the result: 202 Accepted + status URL / WebSocket / push notification
```

| Property | Detail |
|---|---|
| **Single writer per key** | Kafka assigns each partition to **one** consumer in a group, so all writes for one item go through one thread (Day 8) |
| **Ordering** | Requests for an item are processed in **arrival order**: fair |
| **No contention** | No row locks, no optimistic retries, no distributed locks |
| **Batching** | The consumer can apply many decisions in **one** DB transaction: far higher throughput than per-request transactions |
| **Back-pressure** | The queue absorbs spikes; the consumer works at its own pace |
| **Different items in parallel** | Other partitions (other items) are processed by other consumers simultaneously |

#### The single writer must still be safe

| Risk | Protection |
|---|---|
| **Consumer crash** after processing, before committing offset | Requests are **redelivered** → **idempotent** processing (request ID dedup, Concept 6) |
| **Rebalance**: briefly two consumers on one partition | Dedup + **fencing** via conditional DB writes (`WHERE version = ?`) or Kafka transactions |
| **In-memory state lost on crash** | Rebuild from the DB (source of truth) or from a compacted state topic on startup |
| **Poison request** | Dead letter after N attempts, so the item's queue isn't blocked |

#### The response to the user is asynchronous

```
POST /flash-sale/item-X/purchase   → 202 Accepted { requestId: r-123, status: "QUEUED" }
Client polls GET /purchase-requests/r-123, or receives a WebSocket/SSE/push message:
   → ACCEPTED (go to payment, hold for 10 min) / SOLD_OUT / LIMIT_REACHED
```

Most users wait **under a second or two**. During the peak, show "**You're in the queue**" rather than a spinner.

### Other ways to reduce hot-item contention

| Technique | Idea | Trade-off |
|---|---|---|
| **Redis atomic gate** (Concept 3) | `DECR` decides the winners in memory | Durability on failover; needs reconciliation with the DB |
| **Split inventory (sharded counters)** | 1,000 units stored as 10 rows of 100; each request picks a random shard with stock | Spreads contention; "sold out" means checking all shards; small leftovers per shard |
| **Pre-allocated tokens / tickets as rows** | Each sellable unit is a row; claim one with `FOR UPDATE SKIP LOCKED` | Many writers succeed in parallel on different rows |
| **Batching / group commit** | Collect requests for 10 ms and apply them together | Slight latency added, big throughput gain |
| **Waiting room** (Concept 5) | Meter users before they hit the system | Experience depends on fairness and transparency |
| **Actor model / per-key in-process queues** | One actor (Akka) or one in-memory queue per hot key, routed by key across instances | Similar to Kafka partitions, but in-memory; needs routing and recovery |

### Practice: compare pessimistic, optimistic and queue approaches

**Scenario (from Concept 5):** 10,000 users, 100 seats for one event, within a few seconds.

|   | Pessimistic locking (`SELECT ... FOR UPDATE`** **on seats or a counter) | Optimistic locking (version column, retry) | Queue / single writer (partitioned by event) |
|---|---|---|---|
| How it decides | Requests **wait in line** for the row lock | Everyone reads, **one** update per version wins, others **retry** | One consumer processes requests **in order** |
| Correctness | Yes | Yes | Yes (with idempotency) |
| Behaviour at 10,000 concurrent | Long **lock queues**; each waiter holds a **DB connection and thread** → pools exhausted, other features stall (Day 19) | **Retry storm**: thousands of failed updates and retries per seat; DB CPU spikes; most users see errors | **Smooth**: the queue absorbs the spike; each request processed in ~ms; sold out answered quickly |
| Latency for the user | Unpredictable: waits on locks, timeouts | Unpredictable: several retries, then failure | Small, predictable **queue delay**; result returned asynchronously |
| Fairness | Roughly by lock acquisition order (not guaranteed) | **Unfair**: luck of the race | **First come, first served** (by arrival at the queue) |
| Database load | High (many waiting transactions) | Very high (wasted updates) | **Low** (one writer, can batch) |
| Complexity | **Low** | Low | **Higher**: async flow, consumer, idempotency, status updates |
| Best at | **Moderate** contention, short transactions | **Low** contention | **High** contention on a few hot items |

#### The pick, with reasons

> "For a 10,000-users-for-100-seats sale, I'd pick the **queue / single-writer** approach, combined with a waiting room in front. All hold requests for the event go to a Kafka topic keyed by event ID, so one consumer applies them in order: it holds seats with conditional updates in batches, rejects the rest instantly once the 100 are held, and pushes results to clients over WebSocket. It's fair (first come, first served), puts almost no lock pressure on the database, and absorbs the spike. **Optimistic locking** would turn into a retry storm where most users fail randomly, and **pessimistic locking** would queue thousands of transactions on the same rows, exhausting connection pools and stalling the whole service. For normal events with low contention, the simple atomic conditional update on seat rows is enough, and I'd keep the unique index as the last line of defence in every case."

**A simpler alternative worth mentioning:** atomic conditional updates on **individual seat rows** (not one counter), plus a **Redis sold-out gate** and a **waiting room**, handles most real events well without a queue. Choose the queue when contention on a few items is **extreme** or fairness ordering matters.

### Today's "done when", in one table

| Contention | Choose | Why |
|---|---|---|
| **Low** (rare conflicts) | **Optimistic locking** (`@Version`, ETags) | No locks held; occasional cheap retry |
| **Moderate** (some concurrent writers per row) | **Atomic conditional update** or **pessimistic** **`FOR UPDATE`** (short transactions, fixed lock order, lock timeout) | Serialises writers without retry storms |
| **High** (many writers on a few hot items) | **Move contention off one row**: **queue / single writer per key**, **Redis atomic gate**, **split inventory**, **`SKIP LOCKED`** across many rows, **waiting room** | Both optimistic and pessimistic break down |
| **Always** | **Unique constraints, state-machine updates, idempotency** | The guarantee underneath |

### Before/after: how an answer sounds

**Before**

> "We'll lock the inventory row so only one purchase happens at a time."

The interviewer will ask, "With 20,000 requests per second for this one item?"

**After**

> "One row lock would serialise 20,000 requests a second behind a single database row, holding connections and threads until everything stalls. For hot items I'd make writes single-writer: purchase requests go to a Kafka topic keyed by item ID, one consumer per partition decides in order, keeping the remaining stock in memory and writing results in batches, with request IDs for idempotency. Users get 202 and a status update by WebSocket within a second or so. A Redis counter answers 'sold out' immediately once stock is gone. For ordinary items, a conditional decrement on the stock row is enough."

### Remember this

- **Hot item** = many writers on one row. Locks queue up, optimistic retries storm.
- **Queue-based serialization:** partition by **item ID** → **one consumer** per item applies writes **in order**. **No contention**, **batching**, **fairness**, back-pressure.
- Costs: **async responses** (202 + status/WebSocket), **idempotency**, recovery of in-memory state, poison handling.
- Alternatives: **Redis gate**, **split inventory**, **unit rows +** **`SKIP LOCKED`**, **batching**, **waiting room**, **actors**.
- **Low contention → optimistic. Moderate → atomic/pessimistic. High → single writer / off the hot row.** Constraints and idempotency always.

### Quick self-check

A crypto exchange processes orders for each trading pair (e.g. BTC/USD). Matching must be strictly ordered, and thousands of orders per second arrive for the most popular pair. Why do exchanges typically use a single-threaded matching engine per pair, and what makes it safe and fast?

*(Answer: Matching is **inherently sequential** per pair: each order's result depends on the order book after the previous one, and **fairness requires strict ordering**. Locks or optimistic retries across many threads would add **contention** and non-determinism. So orders for one pair are **serialised** (a sequencer / partitioned log), and **one thread** holds the order book **in memory** and processes orders one by one: no locks, very fast (millions of operations per second are possible, as in the LMAX Disruptor design). Safety comes from an **append-only input log** (replay to rebuild state after a crash), **snapshots**, **idempotent** order IDs, and **replicated** standby engines that process the same log. Different pairs run on **different** engines in parallel.)*

## Day 20 Wrap-up

### Day 20 is complete

You've covered all 7 concepts:

1. Race conditions in business logic (check-then-act, double booking, overselling, double spending)
2. Optimistic vs pessimistic locking (version columns, `FOR UPDATE`, `SKIP LOCKED`, choosing by contention)
3. Atomic operations (conditional updates, unique and partial indexes, upserts, Redis `DECR`, `SET NX`, Lua)
4. Distributed locks (Redis locks, Redisson, their risks, Redlock, fencing tokens, better alternatives)
5. Seat hold with expiry (reserve, pay, confirm, release, and 10,000 users for 100 seats)
6. Idempotent consumers and de-duplication (atomic claims, state machines, versions for out-of-order events)
7. Queue-based serialization for hot items (single writer per key, alternatives, comparing three approaches)

### Practice for the rest of today (about 45 minutes)

- **Design seat booking where 10,000 users hit the same 100 seats.** Without looking at Concept 5, draw and write:
    - The components in front of the booking service, and why each is there
    - The exact **hold** update, and how you make group holds all-or-nothing and deadlock-free
    - The **payment** and **confirm** steps, including what happens if the hold expired just before payment succeeded
    - How holds are **released** (failure, cancel, expiry), and what you must never release
    - How you answer "sold out" to thousands of users without hitting the database
- **Compare three approaches (pessimistic, optimistic, queue)** for this scenario in a table, and **pick one** with reasons, then say what you'd use for a **normal** event with low contention.
- **Explain, in under a minute, which locking method you'd choose for low contention vs high contention.** Say it out loud.
- Write your one-page notes, one line per concept.

### You're done with Day 20 when

You can explain which locking method you'd choose for low contention vs high contention.
