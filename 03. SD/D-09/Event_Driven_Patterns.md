# System Design Study Notes

**Day 9: Event-Driven Patterns**

## Syllabus for Day 9: Event-Driven Patterns

Day 8 showed you how messages move through a broker. Today covers the harder question: **how do you publish those messages reliably**, without losing or inventing events, and how do you build systems **around** events?

Each day follows the same 2-hour split: 45 min learn, 45 min practice, 30 min notes.

### Topics

- Dual-write problem: why "save to DB, then publish to Kafka" can lose or duplicate data
- Outbox pattern and how it fixes the dual-write problem
- Change Data Capture (CDC) with tools like Debezium
- Event sourcing: storing events instead of current state
- CQRS: separate read and write models, and when it's worth the complexity
- Event design: event vs command, schema evolution, versioning

### Practice

- Take your Day 8 order pipeline and add an outbox table. Draw the flow step by step.
- Design a read model for an "order history" screen fed by events.

### You're done when

You can explain the outbox pattern to a colleague in under 2 minutes.

## Concept 1: The Dual-Write Problem

### The idea in one line

When one piece of code writes to **two different systems** (for example the database **and** Kafka), there is no way to make both writes succeed or fail **together**. Sooner or later, one succeeds and the other doesn't.

### Simple example: a shop and a courier

A shopkeeper takes an order. They must do two things:

- **Write the order in the order book**
- **Phone the courier** to collect the parcel

Now picture what can go wrong:

- They write the order, then the phone line is dead. **The order exists, but no courier comes.** The customer waits forever.
- They phone the courier first, then spill coffee on the book and the order is never written. **A courier arrives for an order that doesn't exist.**
- The phone call drops halfway. They don't know if the courier heard them, so they call again. **Two couriers arrive.**

The order book is your **database**. The phone call is **publishing to Kafka**. The shopkeeper can't make "write" and "call" one single action, and neither can your code.

### The code that looks fine but isn't

This is the most common version, and you've probably seen it in production:

```
@Transactional
public Order placeOrder(OrderRequest req) {
    Order order = orderRepo.save(new Order(req));          // write 1: database
    kafkaTemplate.send("order-events",
                       order.getId(),
                       new OrderPlaced(order));            // write 2: Kafka
    return order;
}
```

It reads well. The trouble is that `@Transactional` only covers the **database**. Kafka is a separate system with its own idea of success. There is no single "commit" that covers both.

### The four ways it breaks

| Case | What happens | Result |
|---|---|---|
| **1. Kafka is down** | The DB commit succeeds, the Kafka send fails | **Lost event.** The order exists, but email, inventory, and analytics never hear about it |
| **2. DB commit fails after the send** | The send happens inside the method, then the commit fails (constraint violation, deadlock, timeout) | **Ghost event.** Consumers act on an order that doesn't exist |
| **3. The app crashes in between** | The DB commits, then the pod is killed before the send | **Lost event,** with nothing in the logs to show it |
| **4. Send times out, but actually worked** | Kafka stored the message, but the reply was lost. The code retries | **Duplicate event** (this one consumers can handle, as on Day 8) |

Cases 1, 2 and 3 are the dangerous ones. Case 4 only means the consumers must be idempotent, which you already make them.

### What each failure looks like on a timeline

**Case 1: lost event**

```
App:     save order ── COMMIT ✓ ── send to Kafka ✗ (broker unreachable)
DB:      order 1001 exists
Kafka:   nothing
Result:  customer charged, no confirmation email, stock never reserved
```

**Case 2: ghost event**

```
App:     save order ── send to Kafka ✓ ── COMMIT ✗ (deadlock, rolled back)
DB:      no order 1001
Kafka:   OrderPlaced(1001)
Result:  warehouse ships an order that was never placed
```

**Case 3: crash in between**

```
App:     save order ── COMMIT ✓ ── CRASH: pod killed (deploy, OOM, node failure)
DB:      order 1001 exists
Kafka:   nothing
Result:  the same as Case 1, and nothing even logged an error
```

### "But it almost never happens"

That's true per request, and it's why the bug lives in production for years. Do the math:

```
1 million orders per day
Failure window: about 1 in 100,000 requests
(broker blips, deploys, pod restarts, network timeouts)

→ about 10 broken orders every day
→ about 3,600 a year, each one a support ticket, a refund, or a stock mismatch
```

At scale, **rare is not the same as never**. Deploys alone kill pods mid-request every day.

### Tempting fixes that don't work

| Tempting fix | Why it fails |
|---|---|
| **Send to Kafka first, then save** | You've only swapped the problem: now a failed save leaves a **ghost event** |
| **Wrap the send in try/catch and retry** | It doesn't help if the **app crashes**. The retry lives in memory and dies with the pod |
| **Send after the commit** (`@TransactionalEventListener(AFTER_COMMIT)`) | Removes ghost events, but a crash or Kafka outage after the commit still **loses** the event |
| **Roll back the DB if the send fails** | The send may have **actually succeeded** (Case 4), so now you have a ghost event. And you can't roll back after the commit |
| **Use a distributed transaction (2PC/XA)** | Kafka **doesn't support XA**. Even where 2PC works, it's slow, and a stuck coordinator blocks everyone (Day 11) |
| **Log the failure and fix it by hand** | Works at 10 orders a day. Not at 1 million |

The pattern is the same every time: as long as there are **two separate writes**, there is a gap between them, and something can fall into it.

### What we actually need

The fix is to **stop doing two writes**. Instead:

1. Do **one atomic write**, to the database only. The order **and** a record of "this event must be published" are saved in **the same transaction**.
2. **Something else** reads that record and publishes it to Kafka, retrying until it succeeds.

```
Before:   App ──→ DB
          App ──→ Kafka        (two writes, a gap between them)

After:    App ──→ DB (order + event, ONE transaction)
                   │
                   └──→ relay / CDC ──→ Kafka   (retried until it works)
```

Now there are only two outcomes, and both are safe:

- The transaction commits: the order **and** the event exist, and the event **will** be published (maybe more than once, so consumers stay idempotent).
- The transaction rolls back: **neither** exists. No ghost event.

There are two common ways to do step 2:

- **The outbox pattern:** you write events into an `outbox` table, and a relay publishes them (Concept 2).
- **Change Data Capture (CDC):** a tool like Debezium reads the database's own change log and publishes from it (Concept 3).

### Dual-writes hide in more places than Kafka

Once you know the shape, you'll see it everywhere:

| Two writes | What goes wrong |
|---|---|
| **DB + Kafka** | Lost or ghost events |
| **DB + cache** (update the DB, then the Redis key) | The cache holds a stale value until its TTL (Day 6) |
| **DB + search index** (save the product, then index it in Elasticsearch) | Search shows the old price, or a deleted product |
| **DB + email or SMS** | The customer gets a "your order is confirmed" email for a rolled-back order |
| **DB + another service's API** | Your side says "paid," and their side has no record |
| **Two databases** (orders DB + billing DB) | The two sides disagree, and nobody notices until reconciliation |

The fix is always the same idea: **make one system the source of truth, write to it atomically, and let the other systems catch up from it**.

### Before/after: how an answer sounds

**Before**

> "The order service saves the order to Postgres, then publishes OrderPlaced to Kafka."

That's a dual-write, and an interviewer at senior level will ask, "What if Kafka is down?"

**After**

> "Saving the order and publishing to Kafka is a dual-write. There's no transaction across both, so a crash or broker outage between them can lose the event, and a failed commit after the send creates a ghost event. So I'll write the order and the event into the same database transaction, using an outbox table, and have a relay or Debezium publish it to Kafka. That gives at-least-once publishing, and the consumers are idempotent to handle the duplicates."

You've named the problem, the failure cases, the fix, and the cost.

### Remember this

- A **dual-write** is one action writing to **two systems** with no shared transaction.
- It fails in three dangerous ways: **lost event** (DB yes, Kafka no), **ghost event** (Kafka yes, DB no), and **crash in between**.
- `@Transactional` covers **only the database**, not Kafka.
- Reordering, try/catch, and after-commit hooks **move the gap**. They don't remove it.
- The fix: **one atomic write** to the database, then **publish from the database** (outbox or CDC).
- The same problem shows up with **cache, search, email, and other services**.

### Quick self-check

A product service updates a product's price in MySQL, then updates the same product in Elasticsearch. Sometimes search shows the old price for hours. What is going on, and how would you fix it?

*(Answer: It's a **dual-write**. When the Elasticsearch update fails or the app crashes after the MySQL commit, the index is never corrected. Fix: make **MySQL the source of truth** and feed the index from it, either by writing a `ProductUpdated` row to an **outbox table** in the same transaction or by using **CDC (Debezium)** on the products table. A consumer then updates Elasticsearch and retries until it succeeds.)*

## Concept 2 (Part 1 of 2): The Outbox Pattern, How It Works

### The idea in one line

Instead of sending the event to Kafka yourself, you **save it in an** **`outbox`** **table in the same database transaction** as your business data. A separate **relay** then reads the table and publishes the events to Kafka, retrying until each one succeeds.

### Simple example: the shopkeeper's fix

Back to the shopkeeper from Concept 1. Instead of phoning the courier, they now do this:

- On the **same page** of the order book, they write the order **and** a line at the bottom: "**Courier: not yet called.**"
- A **runner** checks the book every few minutes. For every "not yet called" line, the runner phones the courier, then ticks it: "**Courier: called ✓.**"

Now look at what can go wrong:

- If the page is never written (coffee spill), there's **no order and no courier line**. Nothing is called. That's correct.
- If the page is written, the courier line is **on paper**. Even if the phone is dead for an hour, the runner keeps trying until it works. **Nothing is lost.**
- If the runner calls the courier but gets distracted before ticking the line, they may call **again**. The courier sees the same order number twice and ignores the second call. **A duplicate, but harmless.**

The order book is your **database**. The courier line is the **outbox row**. The runner is the **relay**.

### Why this works

The database can do **one thing** atomically: commit a transaction. So we put **both** facts inside that one transaction:

```
ONE database transaction:
   INSERT INTO orders  (...)     ← the business data
   INSERT INTO outbox  (...)     ← "this event must be published"
COMMIT
```

Now there are only two possible outcomes:

| Outcome | Orders table | Outbox table | Is it safe? |
|---|---|---|---|
| **Commit succeeds** | Order exists | Event exists | **Yes.** The relay will publish it |
| **Commit fails** | No order | No event | **Yes.** Nothing to publish, no ghost event |

There is **no in-between state**. The gap from Concept 1 is gone, because we no longer write to two systems in the request. We write to **one**.

### The flow, step by step

```
 ┌─────────────┐  1. one transaction     ┌──────────────────────────┐
 │ Order       │ ──────────────────────→ │ Database                 │
 │ service     │   INSERT orders         │  ┌────────┐ ┌──────────┐ │
 └─────────────┘   INSERT outbox         │  │ orders │ │ outbox   │ │
                   COMMIT                │  └────────┘ └──────────┘ │
                                         └────────────────┬─────────┘
                                                          │ 2. relay reads
                                                          │    unpublished rows
                                                  ┌───────▼───────┐
                                                  │ Outbox relay  │
                                                  └───────┬───────┘
                                                          │ 3. publish, wait for ack
                                                  ┌───────▼───────┐
                                                  │ Kafka         │ ──→ email, inventory,
                                                  └───────────────┘     analytics ...
                                                          │
                                   4. relay marks the row as published
```

1. The order service writes the order **and** the outbox row in **one transaction**, then replies to the customer.
2. The relay **reads** outbox rows that haven't been published yet.
3. It **publishes** each one to Kafka and **waits for Kafka's acknowledgement**.
4. Only then does it **mark the row as published** (or delete it).

### The outbox table

```
CREATE TABLE outbox (
    id              UUID          PRIMARY KEY,     -- the event ID (used for dedupe)
    aggregate_type  VARCHAR(50)   NOT NULL,        -- "Order"
    aggregate_id    VARCHAR(50)   NOT NULL,        -- "1001" (becomes the Kafka key)
    event_type      VARCHAR(100)  NOT NULL,        -- "OrderPlaced"
    payload         JSONB         NOT NULL,        -- the event body
    created_at      TIMESTAMP     NOT NULL DEFAULT now(),
    published_at    TIMESTAMP     NULL             -- NULL = not yet published
);

-- Find unpublished rows quickly, oldest first
CREATE INDEX idx_outbox_pending
    ON outbox (created_at)
    WHERE published_at IS NULL;
```

| Column | Why it's there |
|---|---|
| `id` | A **unique event ID**. Consumers use it to spot duplicates |
| `aggregate_type` | Tells the relay **which topic** to publish to (`Order` → `order-events`) |
| `aggregate_id` | Becomes the **Kafka message key**, so all events for one order go to the **same partition** and stay in order (Day 8) |
| `event_type` | What happened: `OrderPlaced`, `OrderCancelled` |
| `payload` | The **event body**, written exactly as consumers will receive it |
| `created_at` | So the relay can publish **oldest first** |
| `published_at` | `NULL` means "still to send." The partial index keeps the relay's query fast |

The word **aggregate** comes from domain-driven design. It means "the main thing this event is about," here an order.

### Step 1: writing the order and the event together

This replaces the broken code from Concept 1:

```
@Transactional
public Order placeOrder(OrderRequest req) {
    Order order = orderRepo.save(new Order(req));

    OrderPlaced event = new OrderPlaced(order.getId(),
                                        order.getCustomerId(),
                                        order.getTotal());

    outboxRepo.save(new OutboxEvent(
        UUID.randomUUID(),                 // event ID
        "Order",                           // aggregate type
        order.getId().toString(),          // aggregate ID → Kafka key
        "OrderPlaced",                     // event type
        json.write(event)                  // payload
    ));

    return order;                          // no Kafka call anywhere here
}
```

Notice three things:

- **There is no Kafka call** in the request. The customer's response doesn't depend on Kafka being up.
- Both saves are in **one** **`@Transactional`** **method**, so they commit or roll back together.
- The outbox row costs one extra **insert**, about 1 ms, in a transaction you were already running.

### Step 2: the relay (a polling publisher)

The simplest relay is a scheduled job that **polls** the table:

```
@Scheduled(fixedDelay = 500)                       // every 500 ms
@Transactional
public void publishPending() {
    List<OutboxEvent> batch = outboxRepo.findPending(100);
    // SELECT * FROM outbox
    //  WHERE published_at IS NULL
    //  ORDER BY created_at
    //  LIMIT 100
    //  FOR UPDATE SKIP LOCKED

    for (OutboxEvent e : batch) {
        ProducerRecord<String, String> record = new ProducerRecord<>(
            topicFor(e.getAggregateType()),        // "order-events"
            e.getAggregateId(),                    // key → partition
            e.getPayload());
        record.headers().add("eventId",   e.getId().toString().getBytes());
        record.headers().add("eventType", e.getEventType().getBytes());

        kafkaTemplate.send(record).get();          // WAIT for Kafka's ack
        e.setPublishedAt(Instant.now());           // only then mark as sent
    }
}
```

The important details:

| Detail | Why it matters |
|---|---|
| **`.get()`** **waits for the ack** | You only mark a row as published once Kafka has **confirmed** it. Without this, a failed send could be marked "done" and **lost** |
| **`FOR UPDATE SKIP LOCKED`** | If you run **several relay instances**, each one locks its own rows and **skips** rows another instance is working on. No double work, no blocking |
| **`ORDER BY created_at`** | Publishes **oldest first**, so events go out roughly in the order they happened |
| **`LIMIT 100`** | Small batches keep each relay transaction **short** |
| **`eventId`** **header** | Consumers use it to **drop duplicates** |
| **Key = aggregate ID** | All events for one order land on the **same partition**, in order |

Use **producer idempotence** (`enable.idempotence=true`, the default in recent Kafka clients) and `acks=all` on the relay's producer, as covered on Day 8. That way Kafka's own retries don't add more duplicates.

### What happens when things fail

This is the part interviewers care about. Walk through every crash point:

| Where it fails | What you see afterwards | Safe? |
|---|---|---|
| **Before the business transaction commits** | No order, no outbox row | **Yes.** Nothing happened |
| **After the commit, before the relay picks it up** | The row waits in the outbox. The relay picks it up next round | **Yes.** It's only **delayed** |
| **Kafka is down for 10 minutes** | Rows **pile up** in the outbox. The relay keeps retrying. When Kafka returns, the backlog drains | **Yes.** Delayed, **not lost** |
| **The relay sends, then crashes before marking the row** | The row is still `published_at IS NULL`, so it's **sent again** | **Yes,** but it's a **duplicate**. Consumers dedupe by `eventId` |
| **The relay's DB update fails after a successful send** | The same as above: **sent again** | **Yes,** a duplicate |
| **The relay itself is down** | Orders keep working. Events wait until the relay is back | **Yes.** Only **delayed** |

So the outbox gives you this guarantee:

> **Every committed event is published at least once. No event is published for a rolled-back transaction.**

That is **at-least-once publishing**. Exactly-once publishing isn't possible here, for the same reason as Day 8: the relay can always crash between "sent" and "marked." So **consumers must be idempotent**. You already know how: a processed-events table, or an upsert keyed by the event ID.

### The consumer side (a reminder from Day 8)

```
@KafkaListener(topics = "order-events", groupId = "email-service")
@Transactional
public void onEvent(ConsumerRecord<String, String> rec) {
    String eventId = new String(rec.headers().lastHeader("eventId").value());

    // INSERT ... ON CONFLICT DO NOTHING returns 0 if we've seen it before
    if (processedRepo.insertIfAbsent(eventId) == 0) {
        return;                                    // duplicate, skip it
    }
    emailService.sendConfirmation(json.read(rec.value(), OrderPlaced.class));
}
```

The outbox and the idempotent consumer are a **pair**. The outbox makes sure nothing is **lost**. The idempotent consumer makes sure duplicates are **harmless**.

### What it costs

| Cost | What it means |
|---|---|
| **A little latency** | Events go out after the next poll, so up to about the polling interval (here 500 ms) |
| **Extra database load** | One extra insert per business write, plus the relay's polling query and updates |
| **A table that grows** | Published rows must be **cleaned up** (Part 2) |
| **A new component to run and monitor** | If the relay silently stops, events stop flowing. You need an alert on **outbox backlog** |
| **Duplicates** | At-least-once, so consumers must dedupe |
| **The event must live in the same database** | The outbox table must be in the **same database** as the business data, or the transaction can't cover both |

### What to monitor

| Metric | Why |
|---|---|
| **Number of unpublished rows** | A growing count means the relay is stuck or Kafka is down |
| **Age of the oldest unpublished row** | The best single alert. "Oldest pending event > 60 seconds" means something is wrong |
| **Relay publish rate and error rate** | Spots slow or failing sends |
| **Outbox table size** | Tells you if cleanup is working |

### Before/after: how an answer sounds

**Before**

> "We'll use the outbox pattern so events are reliable."

It names the pattern but doesn't show you understand it.

**After**

> "The order service writes the order and an OrderPlaced row into an outbox table in the same transaction, so both commit or neither does. A relay polls the outbox with SELECT FOR UPDATE SKIP LOCKED, publishes each row to Kafka keyed by order ID, waits for the ack with acks=all, and only then marks it published. If the relay crashes after sending, the row is sent again, so delivery is at-least-once, and consumers dedupe by the event ID. If Kafka is down, events wait in the outbox, which delays them but doesn't lose them. I'd alert on the age of the oldest unpublished row."

You've covered the atomic write, the relay, the failure cases, the guarantee, and monitoring.

### Remember this

- **Outbox = save the event in the same transaction as the data, then publish it later.**
- There's **no Kafka call** in the request path, so a Kafka outage doesn't fail the request.
- The relay **publishes, waits for the ack, then marks the row** as published, in that order.
- `FOR UPDATE SKIP LOCKED` lets **several relays** share the work safely.
- The guarantee is **at-least-once**: nothing lost, no ghost events, duplicates possible.
- **Outbox + idempotent consumer** always go together.
- Alert on the **age of the oldest unpublished row**.

### Quick self-check

The relay publishes an event to Kafka, Kafka acknowledges it, and then the relay's pod is killed before it updates `published_at`. What happens next, and does anything break?

*(Answer: The row is still `published_at IS NULL`, so the **next relay run publishes it again**. Kafka now holds the event **twice**. Nothing breaks, because each consumer checks the **`eventId`** against its processed-events table and **skips the duplicate**. This is exactly why the outbox is at-least-once and consumers must be idempotent.)*

## Concept 2 (Part 2 of 2): The Outbox Pattern in Production

### The idea in one line

The basic outbox is simple. Running it at scale raises five practical questions: **how to keep events in order, how to stop the table growing forever, how the relay reads the table, how to scale it, and when not to use it at all.**

### Problem 1: ordering with several relays

#### The problem

In Part 1, `FOR UPDATE SKIP LOCKED` let several relay instances share the work. That's good for throughput, but it can **break ordering** for one order:

```
Outbox (oldest first):
   row 1: Order 1001  OrderPlaced
   row 2: Order 1001  OrderPaid

Relay A locks row 1 ... and pauses (GC pause, slow network)
Relay B skips row 1 (locked), takes row 2, publishes OrderPaid
Relay A wakes up and publishes OrderPlaced

Kafka partition for 1001:   OrderPaid, OrderPlaced     ← wrong order
```

The Kafka key is right and both events land on the same partition. But they **arrived** in the wrong order, so the partition stores them in the wrong order.

#### The fixes

| Fix | How it works | Trade-off |
|---|---|---|
| **One active relay** | Run several instances, but only **one** publishes at a time, using a lock (ShedLock, a DB advisory lock, or leader election). The others stand by | Simple and **strictly ordered**. Throughput is limited to one relay (often thousands of events per second, which is plenty) |
| **Split the outbox by key** | Relay number i handles only rows where `hash(aggregate_id) % N = i`. Each order always goes through the **same** relay | Ordered per order, and scales out. More setup, and changing N needs care |
| **Consumers tolerate disorder** | Each event carries a **version** number (1, 2, 3...). Consumers ignore an event older than what they already have | Most robust. Every consumer must implement it |

**What most teams do:** start with **one active relay**. It's simpler than it sounds, and one relay sending in batches handles a lot of traffic. Add a **version** field to events anyway, since it also protects you against retries and replays.

#### A trap: reading by "last ID seen"

Some relays track progress like a Kafka offset: "I've published up to ID 500, now give me `WHERE id > 500`." With database sequences this **loses events**:

```
Tx A gets id 501, starts, is slow ...
Tx B gets id 502, COMMITS
Relay reads WHERE id > 500   → sees only 502, publishes it, saves "last = 502"
Tx A COMMITS 501
Relay reads WHERE id > 502   → never sees 501. LOST.
```

Sequence numbers are handed out **when the insert runs**, not when the transaction **commits**. So a lower ID can appear **after** a higher one.

**The fix:** query by state (`WHERE published_at IS NULL`), as in Part 1, not by "IDs greater than the last one." A row that commits late is still unpublished, so the next poll finds it.

### Problem 2: the table grows forever

At 1 million orders a day, the outbox gains **1 million rows a day**. If you only mark them published, the table and its indexes keep growing, and the relay's query slowly gets worse.

| Approach | How it works | Good for |
|---|---|---|
| **Delete right after publishing** | The relay deletes the row instead of setting `published_at` | Simplest. You lose the history, but Kafka already has it |
| **Delete in batches later** | A nightly job: `DELETE FROM outbox WHERE published_at < now() - interval '7 days'` | Keeps a few days of history for debugging |
| **Partition by day and drop old partitions** | Make the outbox a **partitioned table** (one partition per day). Dropping a partition is instant | **High volume.** No slow deletes, and no table bloat |

**A Postgres detail worth knowing:** a table with constant inserts and deletes builds up **dead rows** (bloat) until VACUUM cleans them. For a busy outbox, make autovacuum more aggressive for that table, or use daily partitions.

### Problem 3: how the relay reads the outbox

There are two ways to find new outbox rows:

|   | Polling (Part 1) | Transaction log tailing (CDC) |
|---|---|---|
| How | Query `WHERE published_at IS NULL` every N ms | Read the database's own **change log** (Postgres WAL, MySQL binlog), and react to each new outbox insert |
| Latency | Up to the polling interval (100 ms to 1 s) | **Very low** (tens of milliseconds) |
| DB load | A query every interval, plus the updates or deletes | **Almost none** on the tables. It reads the log the DB writes anyway |
| Ordering | Needs care (Problem 1) | **Commit order**, naturally |
| Extra infrastructure | **None.** It's just code in your service | A CDC tool (Debezium) and usually Kafka Connect |
| Best for | Small to medium volume, and teams that want fewer moving parts | High volume, low latency, many services |

Debezium even has a ready-made **Outbox Event Router**: you write rows to the outbox table, and it publishes them to the right topic with the right key. Concept 3 covers CDC properly.

**Rule of thumb:** start with **polling**, because it's easy to build and reason about. Move to **log tailing** when the polling load, the latency, or the number of services makes it worth running Debezium.

### Problem 4: scaling the relay

Part 1's relay sends one message at a time and waits for each ack. That's correct, but slow (one round trip to Kafka per event). A faster version:

```
List<OutboxEvent> batch = outboxRepo.findPending(500);

List<CompletableFuture<?>> futures = new ArrayList<>();
for (OutboxEvent e : batch) {
    futures.add(kafkaTemplate.send(toRecord(e)));      // send without waiting
}
CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();
                                                       // wait for ALL acks

outboxRepo.markPublished(ids(batch));                  // ONE update for the batch
// UPDATE outbox SET published_at = now() WHERE id IN (...)
```

| Change | Effect |
|---|---|
| Send the whole batch, **then** wait for all acks | Many messages per round trip, often **10x or more** throughput |
| **One** UPDATE (or DELETE) for the batch | Far fewer DB writes |
| `enable.idempotence=true` | Kafka keeps **order within a partition**, even with several messages in flight |
| If any send fails, mark **nothing** | The whole batch is retried, which means duplicates but no loss. Consumers dedupe |

With this, a single relay usually handles **thousands to tens of thousands of events per second**, so "one active relay" (Problem 1) is often enough.

### Problem 5: where does the outbox live?

- **Each service has its own outbox**, in **its own database**, because it must be in the same transaction as that service's data. There's no shared, company-wide outbox table.
- The relay can run **inside the service** (a scheduled job, as in Part 1) or as a **separate process** (Debezium). Both are fine.
- **NoSQL databases** can do the same thing in their own way:

| Database | Outbox-style approach |
|---|---|
| **DynamoDB** | Write the item and the event in one `TransactWriteItems` call, or simply use **DynamoDB Streams**, which publish every change |
| **MongoDB** | A multi-document **transaction** writing to an `outbox` collection, read by **change streams** |
| **Cassandra** | No multi-table transactions. Put the event in the **same partition** with a batch, or use CDC |

### When not to use an outbox

| Situation | Better choice |
|---|---|
| **Losing an occasional event is fine** (click tracking, view counts) | Send to Kafka directly. It's simpler |
| **The service has no database**, and Kafka is its only store | Kafka **is** the source of truth, so there's no dual-write |
| **"Listen to yourself"**: publish to Kafka first, then the same service consumes its own event and updates its DB | Avoids the outbox, but the service can't read its own write right away. Rarely worth it |
| **Event sourcing**, where the events **are** the data (Concept 4) | The event store is the only write, so there's nothing to keep in sync |
| **You already use CDC** on the business tables, and the raw table changes are good enough as events | Skip the outbox table (Concept 3 explains the downside) |

### Worked example: adding an outbox to the Day 8 order pipeline

This is today's first practice task, done once so you can check your own version.

**Day 8 design (before):**

```
Order service ──→ Postgres (orders)
Order service ──→ Kafka "order-events" (key = orderId)   ← dual-write
                    ├─→ email-service group
                    ├─→ inventory-service group
                    └─→ analytics-service group
```

**With the outbox (after):**

```
1. POST /orders
2. Order service, ONE transaction:
      INSERT INTO orders (id=1001, ...)
      INSERT INTO outbox (id=evt-77, aggregate_id='1001',
                          event_type='OrderPlaced', payload={...})
      COMMIT  → reply 201 Created to the customer
3. Outbox relay (one active instance, ShedLock):
      SELECT ... WHERE published_at IS NULL ORDER BY created_at LIMIT 500
4. Relay publishes to "order-events", key = '1001', header eventId = evt-77
      acks=all, enable.idempotence=true, waits for all acks
5. Relay: DELETE FROM outbox WHERE id IN (...)
6. Each consumer group:
      INSERT INTO processed_events (event_id) ON CONFLICT DO NOTHING
      → if new: do the work. If duplicate: skip
7. Monitoring: alert if the oldest outbox row is older than 60 s
```

**Decisions to say out loud:**

| Decision | Choice | Why |
|---|---|---|
| Relay type | Polling, one active instance | Simple, and keeps strict order per order |
| Kafka key | `orderId` | All events for one order stay in order |
| Cleanup | Delete after publishing | Kafka keeps the history |
| Delivery | At-least-once | Consumers dedupe by `eventId` |
| Upgrade path | Debezium Outbox Event Router | When volume or latency demands it |

### Before/after: how an answer sounds

**Before**

> "We'll run several outbox relays for scale."

The interviewer will ask, "What about ordering?"

**After**

> "I'll run one active relay with a lock, sending in batches with idempotence on, which handles thousands of events a second and keeps per-order ordering. If we outgrow that, I'd split relays by hash of the order ID, or switch to Debezium tailing the WAL, which gives commit order and removes the polling load. The relay queries by published state, not by last ID, because sequence IDs can commit out of order. Rows are deleted after publishing, or kept in daily partitions if we want history. Events also carry a version number, so consumers can ignore anything older than what they've seen."

### Remember this

- **Several relays plus SKIP LOCKED can reorder events** for the same key. Use **one active relay**, **split by key**, or **version numbers**.
- **Never read the outbox by "ID greater than last seen".** Late commits get skipped and lost. Query by **unpublished state**.
- **Clean up:** delete after publishing, batch-delete old rows, or **drop daily partitions**.
- **Polling** is simple. **Log tailing (Debezium)** is faster, lighter on the DB, and in commit order, but it's more infrastructure.
- **Batch the sends and wait for all acks** for much higher throughput.
- Each service has **its own** outbox, in **its own** database.
- Skip the outbox when **loss is acceptable**, or when there's **no second write**.

### Quick self-check

Your relay reads `SELECT * FROM outbox WHERE id > :lastId ORDER BY id LIMIT 100` and saves the highest ID it published. Once a week, an event is never published. Why?

*(Answer: **Sequence IDs are assigned at insert time, not at commit time.** A slow transaction can take ID 501 and commit **after** ID 502 is already published. The relay has moved its marker to 502, so `id > 502` **never sees 501**. Fix: query by **`published_at IS NULL`** (or delete published rows), so a late-committing row is still found on the next poll, or use log tailing, which reads in commit order.)*

### Concept 2 recap: The Outbox Pattern (both parts)

- **Part 1:** write the business data **and** the event in **one transaction**. A relay **publishes, waits for the ack, then marks** the row. The result is **at-least-once**, with no lost or ghost events, so consumers stay idempotent.
- **Part 2:** protect **ordering** (one active relay or split by key), avoid the **last-ID trap**, **clean up** the table, choose **polling vs log tailing**, **batch** for speed, and know **when not to use it**.

## Concept 3: Change Data Capture (CDC) with Debezium

### The idea in one line

Every database already keeps a **log of every change** it makes. **Change Data Capture (CDC)** reads that log and turns each insert, update, and delete into an **event**, without your application code doing anything extra.

### Simple example: the shop's carbon-copy diary

Imagine the shopkeeper's order book has **carbon paper** under every page. Whatever they write, add, or cross out is copied, in order, into a **diary** they never think about.

A clerk sits in the back room reading that diary. Every time a new line appears, the clerk announces it: "Order 1001 created." "Order 1001 changed from PLACED to SHIPPED."

- The shopkeeper **doesn't change how they work**. They just write in the book.
- Nothing can be **missed**, because the diary is a byproduct of writing itself.
- The clerk can **fall behind** and catch up later, because the diary keeps everything in order.

The order book is your **tables**. The carbon-copy diary is the database's **transaction log**. The clerk is **Debezium**.

### The log the database already keeps

Databases write every change to a log **before** changing the tables, for two reasons you met earlier:

- **Crash recovery:** after a crash, the database replays the log to rebuild its state (Day 3, durability).
- **Replication:** followers copy the leader's log to stay in sync (Day 5).

| Database | Name of its log |
|---|---|
| PostgreSQL | **WAL** (write-ahead log), read through **logical replication** |
| MySQL / MariaDB | **binlog** (binary log), in row format |
| MongoDB | **oplog**, read through **change streams** |
| SQL Server | **transaction log**, with built-in CDC tables |
| Oracle | **redo log** (via LogMiner or XStream) |

CDC simply **pretends to be another replica**. It reads the same log the followers read and turns it into events.

### How Debezium works

```
 ┌──────────────┐   app writes as normal   ┌──────────────────────────┐
 │ Order service│ ───────────────────────→ │ Postgres                 │
 └──────────────┘                          │   tables ← WAL (the log) │
                                           └─────────────┬────────────┘
                                                         │ logical replication
                                                         │ (Debezium acts like a replica)
                                           ┌─────────────▼────────────┐
                                           │ Debezium connector       │
                                           │ (runs in Kafka Connect)  │
                                           └─────────────┬────────────┘
                                                         │ one event per row change
                                           ┌─────────────▼────────────┐
                                           │ Kafka                    │
                                           │  ordersdb.public.orders  │ ──→ search, cache,
                                           └──────────────────────────┘     warehouse ...
```

1. Your app writes to the database **as it always has**.
2. The database records each change in its log.
3. The **Debezium connector** reads the log through the database's replication interface.
4. It turns each **row change** into an event and writes it to Kafka.
5. It **saves its position** in the log (the Postgres **LSN** or MySQL **binlog position**), so after a restart it carries on where it left off.

Debezium usually runs inside **Kafka Connect**, a framework for moving data in and out of Kafka. It also has a standalone mode (Debezium Server) that can publish to other brokers.

### What a change event looks like

An update to order 1001 produces something like this:

```
Topic: ordersdb.public.orders          Key: { "id": 1001 }

{
  "before": { "id": 1001, "status": "PLACED",  "total": 499.0 },
  "after":  { "id": 1001, "status": "SHIPPED", "total": 499.0 },
  "source": { "db": "orders", "table": "orders", "lsn": 2459871, ... },
  "op": "u",
  "ts_ms": 1764400000000
}
```

| Field | Meaning |
|---|---|
| `before` | The row **before** the change (empty for inserts) |
| `after` | The row **after** the change (empty for deletes) |
| `op` | `c` = create, `u` = update, `d` = delete, `r` = read (from a snapshot) |
| `source` | Where it came from: the database, table, and log position |
| `ts_ms` | When the change happened |
| **Key** | The row's **primary key**, so all changes to one row go to the **same partition**, in order |

**Two details worth knowing:**

- In Postgres, `before` holds the **full old row** only if the table has `REPLICA IDENTITY FULL`. By default, it only carries the primary key.
- After a delete, Debezium also sends a **tombstone** (a message with the key and an empty value). On a **compacted** topic, this tells Kafka it can drop all older messages for that key.

### Snapshots: what about data that already exists?

The log only covers changes **from now on**, and it doesn't keep years of history. So when a connector starts for the first time, Debezium takes a **snapshot**:

```
1. Note the current log position (for example LSN 2,000,000)
2. Read every existing row in the table → emit each as op = "r"
3. Start streaming the log from LSN 2,000,000 → op = c / u / d
```

Consumers see **every existing row**, then **every change after it**, with nothing missing in between.

| Snapshot type | How it works | Good for |
|---|---|---|
| **Initial snapshot** | Reads all rows when the connector first starts | Small to medium tables |
| **Incremental snapshot** | Reads the table **in chunks**, while streaming carries on at the same time | **Large tables**, and re-snapshotting one table later without stopping |

### Two ways to use CDC

#### Option A: CDC on your business tables (raw CDC)

Debezium watches `orders`, `customers`, and `products` directly. Every row change becomes an event.

#### Option B: CDC on the outbox table

Your app writes to an **outbox** (Concept 2), and Debezium watches **only** the outbox table. Its **Outbox Event Router** turns each outbox row into a clean event on the right topic, with the right key.

```
App, one transaction:  INSERT orders ... ; INSERT outbox ('OrderPlaced', payload) ; COMMIT
Debezium:              reads the outbox insert from the WAL
                       → publishes to the "Order" topic, key = aggregate ID, value = payload
```

By default the router expects outbox columns named `id`, `aggregatetype`, `aggregateid`, `type`, and `payload`. You can map other column names in its config.

**A neat trick:** because Debezium reads the **log**, the app can insert the outbox row **and delete it in the same transaction**. The insert is still in the WAL, so Debezium publishes it, and the outbox table **stays empty**. No cleanup job, no bloat.

#### Which is better?

|   | Raw CDC (business tables) | CDC on the outbox |
|---|---|---|
| App code changes | **None** | Must write outbox rows |
| What the event means | "A **row** changed" | "**OrderPlaced**", a real business event |
| Coupling | Consumers depend on your **table schema**. Rename a column and you break them | Consumers depend on an **event contract** you control |
| Internal details leak? | **Yes.** Every column, even internal ones | **No.** You choose what goes in the payload |
| One business action, many tables | Comes out as **several row events** that consumers must stitch together | **One** event with everything in it |
| Works with legacy apps you can't change | **Yes** | No |
| Best for | Syncing data: search indexes, caches, warehouses, migrations | Events between **services** |

**Rule of thumb:**

- Use **raw CDC** to **copy data** somewhere else (the same data, in another shape or store).
- Use **CDC on the outbox** to **tell other services something happened**.

### Where CDC shines

| Use case | How CDC helps |
|---|---|
| **Keeping a search index in sync** | Every product change flows to Elasticsearch. That fixes Concept 1's self-check without touching the product service |
| **Cache invalidation** | A consumer deletes the Redis key whenever the row changes (Day 6) |
| **Feeding a data warehouse or lake** | Stream changes to Snowflake, BigQuery, or S3 instead of a nightly batch export |
| **Breaking up a monolith** | The new service builds its own copy of the monolith's data from CDC events, without changing the monolith |
| **Database migration** | Snapshot the old DB, stream changes to the new one, then switch over with almost no downtime |
| **Audit trail** | Every change, with before and after values, kept in Kafka or a store |
| **Reliable events between services** | Via the outbox (Option B) |

### Setting it up (Postgres, at a glance)

**On the database:**

```
-- postgresql.conf
wal_level = logical                 -- WAL must hold row-level detail

-- A user with replication rights, and a publication for the tables to watch
CREATE ROLE debezium WITH LOGIN REPLICATION PASSWORD '...';
CREATE PUBLICATION dbz_publication FOR TABLE public.outbox;
```

**The connector (sent to Kafka Connect as JSON):**

```
{
  "name": "orders-outbox-connector",
  "config": {
    "connector.class":    "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname":  "orders-db",
    "database.dbname":    "orders",
    "database.user":      "debezium",
    "database.password":  "${file:/secrets/db.properties:password}",
    "plugin.name":        "pgoutput",
    "topic.prefix":       "ordersdb",
    "table.include.list": "public.outbox",
    "transforms":         "outbox",
    "transforms.outbox.type": "io.debezium.transforms.outbox.EventRouter"
  }
}
```

Note that the password is read from a **secrets file**, not written into the config (Day 18 covers secrets).

### What can go wrong (the operational side)

| Problem | What happens | How to handle it |
|---|---|---|
| **The connector is down for a long time (Postgres)** | The **replication slot** stops Postgres deleting old WAL, so WAL **piles up** and can **fill the disk** and take the database down | Alert on **slot lag** and WAL size. Set `max_slot_wal_keep_size` as a safety limit |
| **The connector is down longer than log retention (MySQL)** | The binlog it needs has been **deleted**. It can't resume | Keep the binlog long enough (for example 3-7 days), and plan for a **re-snapshot** |
| **The database fails over to a replica** | The replication slot may not exist on the new primary, so the connector loses its place | Use **failover slots** (Postgres 17+) or managed CDC, and test failover |
| **A table's schema changes** | Raw CDC events change shape, and consumers may break | Use a **schema registry** with compatibility checks (Concept 6), or use the outbox |
| **A huge transaction** (updating 10 million rows) | 10 million events arrive at once, and consumers fall behind | Batch big updates. Watch consumer lag (Day 8) |
| **Restarts and replays** | After a crash, the connector may re-send events since its last saved position | **At-least-once again,** so consumers stay idempotent |
| **A quiet table** | With no changes, the connector's saved position doesn't move, and WAL can still build up | Turn on Debezium **heartbeats** |

The most important one to remember is the first: **a stopped CDC connector can fill your database's disk.** Always monitor it.

### CDC compared with the other options

|   | Dual-write (Concept 1) | Outbox + polling (Concept 2) | CDC (raw or outbox) |
|---|---|---|---|
| Lost or ghost events | **Yes** | No | No |
| App changes | None | Write outbox rows, and run a relay | **None** (raw), or write outbox rows |
| Latency | Lowest | Polling interval | **Very low** |
| Extra DB load | None | Polling queries and updates | **Very little** (reads the log) |
| Ordering | Fragile | Needs care | **Commit order**, per key |
| Extra infrastructure | None | None | **Kafka Connect + Debezium** |
| Delivery | Unreliable | At-least-once | At-least-once |

### Before/after: how an answer sounds

**Before**

> "We'll update Elasticsearch whenever a product is saved."

That's a dual-write, and search will drift out of sync.

**After**

> "Postgres is the source of truth for products. I'll use Debezium to stream changes from the products table into Kafka, and an indexer consumer will upsert each change into Elasticsearch, keyed by product ID, so it's idempotent and per-product ordered. The initial snapshot loads existing products, and then the WAL keeps it current within about a second. For events to other services, I'd use Debezium on an outbox table instead, so they get stable business events rather than our internal table layout. Operationally, I'd alert on replication slot lag, because a stopped connector makes Postgres keep WAL and can fill the disk."

### Remember this

- **CDC reads the database's own change log** (WAL, binlog, oplog) and turns row changes into events.
- **Debezium** acts like a **replica**, runs in **Kafka Connect**, and saves its **log position** so it can resume.
- Events have **before, after, op, and source**. The key is the **primary key**, so changes to one row stay in order.
- A **snapshot** loads existing rows first. **Incremental snapshots** handle big tables.
- **Raw CDC** is for **copying data** (search, cache, warehouse, migration). **CDC on the outbox** is for **business events between services**.
- With CDC on the outbox, you can **insert and delete the outbox row in the same transaction**, so the table stays empty.
- Delivery is **at-least-once**. Consumers stay idempotent.
- Watch the **replication slot**: a stopped connector can **fill the database's disk**.

### Quick self-check

A team uses raw CDC on their `orders` table to publish events to five other services. They rename the column `total` to `total_amount`, and three services break that night. What went wrong, and what would you change?

*(Answer: With **raw CDC**, consumers are coupled to the **internal table schema**. Renaming a column changed every event's shape. Fix: publish **business events through an outbox** (with Debezium's **Outbox Event Router**), so the payload is a **contract you control** and the table can change freely. Also add a **schema registry** with compatibility checks, so a breaking change is caught **before** it ships.)*

## Concept 4 (Part 1 of 2): Event Sourcing, Storing Events Instead of Current State

### The idea in one line

Instead of saving **what something looks like now** (balance = 350), you save **every change that ever happened to it** (opened, deposited 500, withdrew 150). The current state is **worked out** by replaying those changes.

### Simple example: a bank passbook

Think of an old-fashioned bank **passbook**:

```
Date      Description        Amount
01 Mar    Account opened          0
02 Mar    Salary deposit      + 500
05 Mar    ATM withdrawal      − 150
                             ───────
          Balance               350
```

The bank never writes "balance = 350" and rubs out the old number. It writes **each transaction as a new line**, and the balance is simply the **sum of the lines**.

- You can see **how** you got to 350, not only **that** you have 350.
- You can work out your balance **on any past date**.
- If a line is wrong, the bank doesn't erase it. It adds a **correcting line** ("reversal of 05 Mar, + 150").

That's event sourcing. The lines are **events**. The passbook is the **event store**. The balance is **derived state**.

Chess works the same way. You can record the **board** (where every piece is now), or record the **moves** (e4, e5, Nf3...). From the moves you can rebuild the board at **any point** in the game. From the board alone, you can't tell how it got there.

### State-based vs event-sourced: the same account, two ways

**State-based (what you usually build):**

```
accounts table
┌────────────┬─────────┬────────┐
│ account_id │ balance │ status │
├────────────┼─────────┼────────┤
│ 42         │ 350     │ OPEN   │      ← each update OVERWRITES the row
└────────────┴─────────┴────────┘
```

**Event-sourced:**

```
events table (append only)
┌──────────────┬─────────┬────────────────┬──────────────────┐
│ stream_id    │ version │ event_type     │ payload          │
├──────────────┼─────────┼────────────────┼──────────────────┤
│ account-42   │ 1       │ AccountOpened  │ {owner: "Asha"}  │
│ account-42   │ 2       │ MoneyDeposited │ {amount: 500}    │
│ account-42   │ 3       │ MoneyWithdrawn │ {amount: 150}    │
└──────────────┴─────────┴────────────────┴──────────────────┘
                 → replay: 0 + 500 − 150 = balance 350
```

|   | State-based | Event-sourced |
|---|---|---|
| What is stored | The **latest** version of each thing | **Every change**, in order |
| An update does | `UPDATE` (overwrites the old value) | `INSERT` a new event (nothing is ever changed) |
| History | **Lost**, unless you add audit tables | **Built in.** History **is** the data |
| Current state | Read the row | **Replay** the events (or read a projection, covered in Concept 5) |
| "Why is the balance 350?" | Can't tell | Read the events |
| "What was it on 3 March?" | Can't tell | Replay events up to 3 March |

### How it works: command in, events out

Every change follows the same four steps:

```
 1. Command arrives          "Withdraw 150 from account 42"
          │
 2. Load the events          AccountOpened, MoneyDeposited(500)
    and rebuild state        → balance = 500, status = OPEN
          │
 3. Check the rules          Is the account open? Is 150 ≤ 500?   ✓
    (decide)
          │
 4. Append new event(s)      MoneyWithdrawn(150)  as version 3
```

Two words you'll hear:

- A **command** is a **request** that may be **rejected**: "Withdraw 150." It's in the imperative.
- An **event** is a **fact** that **already happened** and can't be rejected: "MoneyWithdrawn." It's in the past tense.

The rules (business logic) sit **between** them: commands are checked against the current state, and only valid ones produce events.

### The event store

The **event store** is just an **append-only** list of events, grouped into **streams** (one stream per thing, such as `account-42` or `order-1001`).

A simple version in Postgres:

```
CREATE TABLE events (
    global_position  BIGSERIAL     PRIMARY KEY,   -- order across ALL streams
    stream_id        VARCHAR(100)  NOT NULL,      -- "account-42"
    version          INT           NOT NULL,      -- 1, 2, 3 ... within the stream
    event_type       VARCHAR(100)  NOT NULL,      -- "MoneyWithdrawn"
    payload          JSONB         NOT NULL,      -- { "amount": 150 }
    metadata         JSONB,                       -- who, why, correlation ID
    created_at       TIMESTAMP     NOT NULL DEFAULT now(),

    UNIQUE (stream_id, version)                   -- the concurrency guard
);
```

| Column | Why it's there |
|---|---|
| `stream_id` | Which **thing** the event belongs to. Load one account by reading its stream |
| `version` | The event's **position within its stream**. It also protects against two writers at once (below) |
| `global_position` | An order across **all** streams, so other components can read "everything after position N" |
| `payload` | The **facts** of the event |
| `metadata` | **Who** did it (user ID), **why** (correlation ID, causation ID), and from where |
| `UNIQUE (stream_id, version)` | Two writers can't both add **version 4** to the same stream |

**The rules of the event store:**

- **Append only.** No `UPDATE`. No `DELETE` (with one exception, privacy, covered in Part 2).
- **Load a stream in version order** to rebuild one thing.
- **Read everything after a position** to feed other components.

You can build this on Postgres, or use a purpose-built store such as **EventStoreDB** (now **KurrentDB**). Java teams often use the **Axon Framework**, which provides the aggregate and event-store plumbing.

**Why not Kafka as the event store?** Kafka is a great way to **distribute** events, but a poor place to **source** them. It can't efficiently load "all events for account 42" (they're mixed in with millions of others on the partition), and it has no "only write version 4 if the current version is 3" check. So the usual setup is: **event store as the source of truth, and Kafka to publish events to other services.**

### A bank account in Java

**The events** (Java 21 records and a sealed interface):

```
public sealed interface AccountEvent
        permits AccountOpened, MoneyDeposited, MoneyWithdrawn, AccountClosed {}

public record AccountOpened(String accountId, String owner) implements AccountEvent {}
public record MoneyDeposited(String accountId, long amount)  implements AccountEvent {}
public record MoneyWithdrawn(String accountId, long amount)  implements AccountEvent {}
public record AccountClosed(String accountId)                implements AccountEvent {}
```

**The aggregate** (rebuilds state, checks rules, raises events):

```
public class BankAccount {
    private String id;
    private long balance;
    private boolean closed;
    private int version;                                   // last version loaded
    private final List<AccountEvent> pending = new ArrayList<>();

    // Rebuild from history
    public static BankAccount fromHistory(List<AccountEvent> history) {
        BankAccount acc = new BankAccount();
        history.forEach(acc::apply);
        acc.version = history.size();
        return acc;
    }

    // Command: check the rules, then raise an event
    public void withdraw(long amount) {
        if (closed)           throw new IllegalStateException("Account is closed");
        if (amount <= 0)      throw new IllegalArgumentException("Amount must be positive");
        if (amount > balance) throw new InsufficientFundsException(id, balance, amount);
        raise(new MoneyWithdrawn(id, amount));
    }

    private void raise(AccountEvent e) {
        apply(e);              // update in-memory state
        pending.add(e);        // remember it, so it can be saved
    }

    // The ONLY place state changes. No rules here, just facts.
    private void apply(AccountEvent e) {
        switch (e) {
            case AccountOpened o  -> this.id = o.accountId();
            case MoneyDeposited d -> this.balance += d.amount();
            case MoneyWithdrawn w -> this.balance -= w.amount();
            case AccountClosed c  -> this.closed = true;
        }
    }

    public int getVersion()                      { return version; }
    public List<AccountEvent> getPendingEvents() { return pending; }
}
```

**The service** (load, decide, append):

```
public void withdraw(String accountId, long amount) {
    String stream = "account-" + accountId;

    List<AccountEvent> history = eventStore.load(stream);       // 1. load
    BankAccount account = BankAccount.fromHistory(history);     // 2. rebuild

    account.withdraw(amount);                                   // 3. decide

    eventStore.append(stream,
                      account.getVersion(),                     // expected version
                      account.getPendingEvents());              // 4. append
}
```

Notice the split:

- **`withdraw()`** has the **rules**. It may **throw** (reject the command).
- **`apply()`** has **no rules**. It just updates state from a fact. It must **never** throw for a valid event, because those events are already history, and replay must always work.

### Two writers at once: optimistic concurrency

Event sourcing gives you a clean, built-in way to stop **double spending**.

```
Account 42: balance 100, current version 3

Request A: withdraw 80            Request B: withdraw 80
  load → balance 100, v3            load → balance 100, v3
  check 80 ≤ 100 ✓                  check 80 ≤ 100 ✓
  append version 4 → OK ✓
                                    append version 4 → ✗ UNIQUE violation
                                    (someone already wrote v4)
                                    → reload: balance 20, v4
                                    → check 80 ≤ 20 ✗ → InsufficientFunds
```

The `UNIQUE (stream_id, version)` constraint means **only one** writer can add version 4. The loser **reloads and re-checks**, and now correctly sees there isn't enough money.

```
// Inside eventStore.append(...)
// INSERT INTO events (stream_id, version, ...) VALUES ('account-42', 4, ...)
// → if it fails with a unique violation, throw ConcurrencyException

@Retryable(retryFor = ConcurrencyException.class, maxAttempts = 3)
public void withdraw(String accountId, long amount) { ... }
```

This is **optimistic locking** (a preview of Day 20). There's no lock while you think. You only find out about a clash **at write time**, and then you retry.

### Snapshots: when a stream gets long

An account with **10 years of daily transactions** has thousands of events. Replaying all of them on every request is slow.

**Fix: save a snapshot every N events.**

```
Snapshot at version 1,000:  { balance: 12,400, status: OPEN }
Then load only events 1,001 to 1,037 and apply them
→ 37 events to replay instead of 1,037
```

```
snapshots table
┌────────────┬─────────┬───────────────────────────────────┐
│ stream_id  │ version │ state                             │
├────────────┼─────────┼───────────────────────────────────┤
│ account-42 │ 1000    │ { balance: 12400, closed: false } │
└────────────┴─────────┴───────────────────────────────────┘
```

| Point | Detail |
|---|---|
| A snapshot is a **cache** | The events stay the truth. You can delete every snapshot and rebuild them |
| How often | Every 100 to 1,000 events is common, or when load time passes a limit |
| Many streams never need one | An order with 8 events is already fast to replay. Add snapshots only for **long-lived** streams |
| Watch out | If you change how `apply()` works, **old snapshots are wrong**. Delete them and rebuild |

### What you gain

| Benefit | What it means in practice |
|---|---|
| **A complete audit trail, for free** | Every change, who made it, and when. Valuable for banking, healthcare, and compliance |
| **Time travel** | "What was this account's balance on 3 March?" Replay events up to that date |
| **Easier debugging** | Replay the exact events that led to a bug, on your laptop |
| **New views from old data** | Need a new report next year? Replay **all history** into it, as if it had always existed |
| **Business intent is kept** | `AddressCorrected` and `CustomerMoved` both change an address, but they mean different things. A state table can't tell them apart |
| **No dual-write** | The event store is the **only** write. Publish events onward through a subscription or CDC (Concept 3), with nothing to keep in sync |
| **Natural fit with event-driven systems** | The events other services need **already exist** |

### Where you've already seen it

- **Accounting ledgers.** Accountants have done this for centuries (Day 24, payments, relies on it).
- **Git.** It stores commits (changes), and the working tree is rebuilt from them.
- **Database transaction logs.** The WAL from Concept 3 is event sourcing inside the database.
- **Kafka itself.** A log of facts, with consumers building their own state.

### Before/after: how an answer sounds

**Before**

> "We'll store account balances in a table and update them on each transaction. We'll add an audit table for history."

It works, but the audit table is a second write that can drift from the real data, and history is an afterthought.

**After**

> "For the wallet, I'd use event sourcing. Each account is a stream of events such as MoneyDeposited and MoneyWithdrawn in an append-only store. To handle a withdrawal, we load the stream, rebuild the balance, check the rules, and append a new event with an expected version, so a unique constraint on stream and version stops two concurrent withdrawals both succeeding. The audit trail is the data itself, we can answer 'what was the balance on any date', and snapshots keep loads fast for long-lived accounts. The read side, like the transaction history screen, comes from projections, which I'll cover next."

### Remember this

- **Event sourcing = store every change as an event, and derive the current state by replaying them.**
- A **command** may be **rejected** ("Withdraw"). An **event** is a **fact** ("MoneyWithdrawn").
- The event store is **append only**, organised into **streams** (one per thing), each with a **version**.
- **Load → rebuild → decide → append.** Rules go in the command method. `apply()` has **no rules**.
- `UNIQUE (stream_id, version)` gives **optimistic concurrency**: the loser reloads and retries.
- **Snapshots** speed up long streams. They're a **cache**, not the truth.
- Gains: **audit trail, time travel, debugging, new views from history, and no dual-write.**
- Use a real **event store** as the source of truth, and **Kafka to distribute** events.

### Quick self-check

A customer disputes a charge and asks, "What was my balance at 9 a.m. on 3 March, and which transactions changed it after that?" How would a state-based system answer, and how would an event-sourced one?

*(Answer: A **state-based** system only has the **current balance**. Unless someone built separate audit tables, and kept them correct, it **can't answer**. An **event-sourced** system loads the account's stream, **replays events up to 9 a.m. on 3 March** to get the balance at that moment, then **lists every event after it**, each with who made it and when. The history **is** the data, so the answer is exact.)*

## Concept 4 (Part 2 of 2): Event Sourcing, the Costs and When to Use It

### The idea in one line

Event sourcing gives you history, audit, and time travel, but you pay for it in **harder queries, events you can never change, awkward data deletion, and a lot more complexity**. Use it where history really matters, and nowhere else.

### Simple example: the passbook's downsides

Back to the bank passbook from Part 1. It's perfect for "how did I get to this balance?" Now try these:

- "**Which customers have more than 10,000 in their account?**" You'd have to add up **every passbook** in the bank. There's no list of balances to look at.
- The bank **changes the passbook layout** and adds a currency column. The old pages don't have it, but you still have to read them.
- A customer leaves and asks the bank to **erase their name**. You can't tear pages out of an append-only record.
- A clerk writes a **wrong line**. You can't rub it out. You add a correcting line, and both stay forever.

Each of these is a real cost of event sourcing. Here they are one by one, with the fixes.

### Cost 1: querying is hard, so you need projections

#### The problem

The event store is great for **"load one stream"** (account 42). It's terrible for questions **across** streams:

```
"Show all accounts with balance > 10,000"
"Top 10 customers by deposits this month"
"How many orders are in SHIPPED status?"

→ the event store has no balance column and no status column.
  You'd have to replay EVERY stream to answer any of these.
```

#### The fix: projections (read models)

A **projection** is a separate component that **reads events as they're appended** and keeps an ordinary, query-friendly table up to date:

```
 Event store (truth)                Projector            Read model (for queries)
 ─────────────────────────          ─────────            ─────────────────────────
 account-42 v2 MoneyDeposited 500 ─→ balance += 500  ─→  account_balances
 account-42 v3 MoneyWithdrawn 150 ─→ balance -= 150  ─→  ┌────────────┬─────────┐
 account-77 v1 AccountOpened      ─→ insert row      ─→  │ account_id │ balance │
                                                         │ 42         │ 350     │
                                                         │ 77         │ 0       │
                                                         └────────────┴─────────┘
          SELECT * FROM account_balances WHERE balance > 10000   ✓
```

A simple projector in Java:

```
@Scheduled(fixedDelay = 200)
@Transactional
public void project() {
    long from = checkpoints.get("account-balances");            // last position done
    List<StoredEvent> batch = eventStore.readAllAfter(from, 500);

    for (StoredEvent e : batch) {
        switch (e.event()) {
            case AccountOpened o  -> jdbc.update(
                "INSERT INTO account_balances (account_id, balance) VALUES (?, 0) " +
                "ON CONFLICT DO NOTHING", o.accountId());
            case MoneyDeposited d -> jdbc.update(
                "UPDATE account_balances SET balance = balance + ? WHERE account_id = ?",
                d.amount(), d.accountId());
            case MoneyWithdrawn w -> jdbc.update(
                "UPDATE account_balances SET balance = balance - ? WHERE account_id = ?",
                w.amount(), w.accountId());
            case AccountClosed c  -> { /* mark closed, or ignore */ }
        }
    }
    if (!batch.isEmpty()) {
        checkpoints.save("account-balances", last(batch).globalPosition());
    }
}
```

| Detail | Why it matters |
|---|---|
| The **checkpoint** is saved in the **same transaction** as the read-model update | If the projector crashes, both roll back together. No event is applied twice, and none is skipped |
| A read model is **disposable** | Drop the table, reset the checkpoint to 0, and replay. It rebuilds itself |
| You can have **many** projections | Balances for one screen, monthly totals for a report, a search index. Each one reads the same events |
| **The Concept 2 trap is back** | Reading by `global_position > checkpoint` with a database sequence can skip an event that **commits late**. Purpose-built stores (EventStoreDB) assign the position **at commit**. On Postgres, serialise appends, read only events older than a short safety margin, or feed projections by CDC (commit order) |

This split, **writes go to the event store and reads come from projections**, is called **CQRS**. It's Concept 5. In practice, **event sourcing almost always comes with CQRS**.

### Cost 2: events are forever, so changing their shape is hard

#### The problem

In a normal table, you change the schema with a migration (`ALTER TABLE`, update the old rows). With event sourcing, the **old events are history**. You don't rewrite them. But your code still has to **read** them, possibly years later.

```
2024 events:  MoneyDeposited { "amount": 500 }
2026 events:  MoneyDeposited { "amount": 500, "currency": "INR" }

Your 2026 code must still replay the 2024 events correctly.
```

#### The options

| Strategy | How it works | When to use it |
|---|---|---|
| **Tolerant reader (sensible defaults)** | New fields are **optional**. Missing `currency` means "INR" | **Most changes.** Adding a field |
| **Upcasting** | When an old event is **loaded**, a small function converts it to the new shape **in memory**. The stored event is untouched | A field is **renamed or split**, or its meaning changes |
| **A new event type** | Keep `MoneyDeposited`, and add `MoneyDepositedV2` (or a better-named new event) | The meaning has **really** changed |
| **Copy and transform** (stream migration) | Write a **new** event store with converted events, then switch over | **Last resort.** A big redesign. It's risky and slow |

An upcaster in Java:

```
public class MoneyDepositedUpcaster implements Upcaster {

    public boolean canUpcast(String type, int schemaVersion) {
        return type.equals("MoneyDeposited") && schemaVersion == 1;
    }

    public ObjectNode upcast(ObjectNode v1) {
        v1.put("currency", "INR");     // v1 events were all INR
        return v1;                     // now it's a v2 event, in memory only
    }
}
```

Store a **schema version** in each event's metadata, so the loader knows which upcasters to run.

**The rule:** design events carefully, because **you live with them forever**. Concept 6 covers schema evolution for events **shared with other services**, where the same ideas apply with even more care.

### Cost 3: mistakes can't be erased

#### The problem

A bug deposits **5,000** instead of **500**. In a state table you'd fix the row. In an event store, `MoneyDeposited(5000)` is **history**.

#### The fix: compensating events

You **don't edit** the wrong event. You **add** a new one that corrects it:

```
v4  MoneyDeposited   { amount: 5000 }               ← the mistake
v5  DepositCorrected { amount: -4500, reason: "BUG-1234", correctsVersion: 4 }
                                                    → balance is right again
```

This is exactly what accountants do (a reversal entry), and it's a **feature**: the audit trail shows **that** a mistake happened, **when** it was fixed, and **why**.

| Kind of bug | Fix |
|---|---|
| A bug in **`apply()`** (state was calculated wrongly, but the events are correct) | Fix the code and **rebuild** state and projections by replaying. The events were right all along |
| A bug that **wrote wrong events** | Add **compensating events** |
| A bug in a **projection** | Fix it, drop the read model, and **replay**. This is one of event sourcing's best features |

### Cost 4: deleting personal data

#### The problem

Privacy laws like **GDPR** give people the **right to erasure**: "delete my personal data." But your event store is **append only**, and the customer's name and address are inside years of events. Kafka topics and backups may hold copies too.

#### The options

| Approach | How it works | Trade-off |
|---|---|---|
| **Keep personal data out of events** | Events hold only a **customer ID**. Name, email, and address live in a normal, **deletable** table | **Simplest.** Recommended by default. Events are less self-contained |
| **Crypto-shredding** | Encrypt personal fields in each event with a **per-customer key**. To "delete," **destroy the key**. The data is still there, but unreadable forever | Works everywhere, **including Kafka and backups**. You need key management |
| **Delete or rewrite the stream** | Some stores allow deleting a whole stream | Breaks the "append only" promise. Copies elsewhere (Kafka, backups) remain |

Crypto-shredding, in a picture:

```
Event:   CustomerRegistered { customerId: 42, name: ENC(key-42, "Asha Rao"),
                              email: ENC(key-42, "asha@...") }

Key store:   key-42 = 9f3a...

"Delete me" → delete key-42 from the key store
            → every copy of the event, everywhere, now holds unreadable bytes
```

**In an interview:** mention GDPR when you propose event sourcing for anything holding personal data. It shows senior-level thinking.

### Cost 5: the read side lags behind

#### The problem

Projections update **asynchronously**, usually within milliseconds to a second. So this can happen:

```
User deposits 500   → event appended ✓ → "Deposit successful"
User opens the "My balance" screen right away
   → reads from the projection, which hasn't caught up yet
   → shows the OLD balance   ("Where's my money?")
```

This is the **read-your-writes** problem from Day 4.

#### The fixes

| Fix | How it works |
|---|---|
| **Return the new state from the command** | The deposit response includes the new balance. The screen shows that |
| **Wait for the projection** | The command returns the event's position. The read waits (briefly) until the projection has passed that position |
| **Read the user's own data from the aggregate** | "My balance" loads the stream directly (strongly consistent). Lists and reports use projections |
| **Optimistic UI** | The app shows the expected result straight away and confirms it later |

### Cost 6: drawing stream boundaries is hard

A stream is also a **consistency boundary**. You can only check rules **inside one stream** atomically, because the version check covers one stream.

| Stream too big | Stream too small |
|---|---|
| Example: one stream for **all orders in a store** | Example: a separate stream per **order line** |
| Every order competes for the **same version**, so writers clash constantly | A rule like "the order total must not exceed the credit limit" **spans streams**, and can't be checked atomically |
| **Fix:** one stream per **order** | **Fix:** put things that must be consistent **in the same stream** |

**The classic trap: unique usernames.** "No two users may have the same username" spans **every** user stream. Events alone can't enforce it. The usual fix is a small **normal table with a unique constraint** (`usernames`), written before the `UserRegistered` event. Rules that cross aggregates are handled by **Sagas** (Day 11).

### Cost 7: complexity, and the time it takes to replay

- **A new way of thinking.** Many developers find it unfamiliar at first, and onboarding takes longer.
- **More moving parts:** an event store, projectors, checkpoints, upcasters, snapshots.
- **Replays take time.** Rebuilding a projection from **500 million** events can take **hours**. Plan for it: build the new projection **next to** the old one, then switch over when it has caught up (blue-green for read models).
- **Debugging is different.** "Why is this value wrong?" means tracing events and projections, not reading one row.

### When to use event sourcing, and when not to

| Use it when... | Avoid it when... |
|---|---|
| **History is the business**: ledgers, wallets, payments, trading | It's a **CRUD app**: profiles, settings, a CMS |
| **Audit is required** by law or regulation (finance, healthcare, insurance) | **Nobody** will ever ask about past states |
| You need **time travel**: "what did it look like on date X?" | The write side needs **ad-hoc queries** all the time |
| The domain has **rich behaviour**, where **why** something changed matters (order lifecycle, insurance claims, inventory movements) | The team is **new to it** and the deadline is **tight** |
| You expect **new views of old data** later (analytics, ML features) | Data must be **easy to delete** and is full of personal details |
| You already think in **events** across services | **Simple state + outbox** already gives you what you need |

#### The middle ground most systems choose

You rarely need event sourcing **everywhere**:

- **Event-source only the core** (the wallet ledger), and keep the rest (user profiles, product catalogue) as **normal tables**.
- Or use **state + outbox**: keep normal tables, but publish **business events** through an outbox (Concept 2). You get events for other services **without** making events your source of truth.

|   | State + outbox | Full event sourcing |
|---|---|---|
| Source of truth | Tables | Events |
| Events for other services | **Yes** | **Yes** |
| Full history and time travel | No (only what you choose to log) | **Yes** |
| Querying the write side | **Easy (SQL)** | Needs projections |
| Changing the schema | **Normal migrations** | Upcasters and versioning |
| Deleting data | **Easy** | Hard (crypto-shredding) |
| Complexity | **Low to medium** | **High** |
| Best for | **Most services** | Ledgers, audit-heavy and history-heavy domains |

### Before/after: how an answer sounds

**Before**

> "We'll use event sourcing for the whole platform, so we have every event."

That's a red flag at senior level. It ignores the costs.

**After**

> "I'd event-source only the wallet ledger, where history and audit really are the product. Everything else, like profiles and the catalogue, stays as normal tables with an outbox for events. Queries come from projections, so balance screens read a projection, and the user's own balance reads the aggregate after a deposit to avoid read-your-writes surprises. Event schemas evolve with optional fields and upcasters, mistakes are fixed with compensating events, and personal data stays out of events, or is crypto-shredded, so we can meet GDPR erasure. The cost is complexity, and replaying projections at scale, which we'd rebuild side by side and switch over."

### Remember this

- **Querying across streams needs projections** (read models), which leads to **CQRS**.
- Projections are **disposable**: drop, reset the checkpoint, and replay. Save the **checkpoint in the same transaction**.
- **Events are forever.** Evolve them with **optional fields, upcasters, or new event types**. Rewriting is a last resort.
- **Fix mistakes with compensating events**, never by editing history.
- **Personal data:** keep it out of events, or use **crypto-shredding**.
- **Projections lag**, so handle **read-your-writes** (return new state, wait for position, or read the aggregate).
- A **stream is a consistency boundary**. Rules across streams need a **unique table** or a **Saga**.
- **Event-source the core, not everything.** For most services, **state + outbox** is enough.

### Quick self-check

Your team wants to event-source the **user profile** service (name, email, avatar, notification settings). Nobody needs profile history, the support team runs ad-hoc SQL on it daily, and it holds lots of personal data. Is event sourcing a good fit?

*(Answer: **No.** Each signal points away from it: **no need for history**, constant **ad-hoc queries** (which would need projections for everything), and lots of **personal data** that must be **deletable** (which would need crypto-shredding). Use **normal tables**, and if other services need to know about changes, publish `ProfileUpdated` events through an **outbox**. Save event sourcing for domains like the **wallet ledger**, where history is the point.)*

### Concept 4 recap: Event Sourcing (both parts)

- **Part 1:** store **every change as an event** in append-only **streams**. **Load → rebuild → decide → append.** Use a version check for **optimistic concurrency**, and **snapshots** for long streams. You gain **audit, time travel, debugging, replay, and no dual-write**.
- **Part 2:** the costs are **projections for queries**, **events that live forever** (upcasting), **compensating events** for mistakes, **GDPR** (crypto-shredding), **read-side lag**, **stream boundaries**, and **complexity**. Event-source **the core only**, and use **state + outbox** elsewhere.

## Concept 5 (Part 1 of 2): CQRS, Separate Read and Write Models

### The idea in one line

**CQRS (Command Query Responsibility Segregation)** means using **one model to change data** (commands) and **a different model, shaped for the screens, to read data** (queries), instead of forcing one set of tables to do both jobs.

### Simple example: a library

A library stores its books on **shelves**, arranged to make **storing and lending** easy (by section and shelf number). That's the **write side**: adding a book, lending it, returning it.

But readers don't search by shelf number. They search by **author**, **title**, or **subject**. So the library also keeps **catalogues**, one sorted each way. That's the **read side**.

- The shelves are organised for **looking after books**. The catalogues are organised for **finding them**.
- There can be **several** catalogues, each built for a different kind of search.
- When a new book arrives, it goes on the shelf first, and the catalogues are updated **a little later**. For a few minutes, the catalogue doesn't know about it.

The shelves are the **write model**. The catalogues are the **read models**. The short delay is **eventual consistency**.

### The problem: one model serving two masters

Take the e-commerce schema from Day 3. It's **normalised**, which is right for writing:

```
customers ── orders ── order_items ── products
                │
                ├── payments
                └── shipments
```

Now the **"My orders" screen** needs, for each order: the date, the status, the total, the first product's name and image, the item count, the payment method, and the tracking number.

```
SELECT o.id, o.created_at, o.status, o.total,
       COUNT(oi.id)               AS item_count,
       MIN(p.name)                AS first_product,
       MIN(p.image_url)           AS first_image,
       pay.method, s.tracking_no
FROM orders o
JOIN order_items oi    ON oi.order_id = o.id
JOIN products p        ON p.id = oi.product_id
LEFT JOIN payments pay ON pay.order_id = o.id
LEFT JOIN shipments s  ON s.order_id = o.id
WHERE o.customer_id = ?
GROUP BY o.id, pay.method, s.tracking_no
ORDER BY o.created_at DESC
LIMIT 20;
```

That's **five tables joined and grouped** on every page view. It's fine at 10 requests per second, and painful at 10,000.

The real issue is that the two sides **want opposite things**:

|   | Write side (placing and changing orders) | Read side (screens and reports) |
|---|---|---|
| Shape | **Normalised**: each fact in one place | **Denormalised**: everything a screen needs, in one row |
| Main job | Enforce **rules** (stock, limits, valid status changes) | Return data **fast** |
| Indexes | **Few** (every index slows writes) | **Many** (one per filter and sort) |
| Traffic | Lower (say 100 writes per second) | Much higher (often **10x to 100x** more reads) |
| Consistency | **Strong**: must be correct right now | Usually fine to be **a second behind** |
| Best store | A relational DB with transactions | Whatever suits the query: a flat table, Elasticsearch, Redis, a document store |
| Scales by | Careful tuning, sharding (Day 5) | **Replicas, caches, more copies** |

When one model tries to serve both, you get **compromises everywhere**: extra indexes that slow writes, denormalised columns that break rules, and complex queries that slow reads.

### The CQRS answer: split them

```
                 ┌────────────────── WRITE SIDE ──────────────────┐
 POST /orders ──→│ Command handler → domain rules → orders DB     │
 (commands)      │                      (normalised, strong)      │
                 └──────────────────────────┬─────────────────────┘
                                            │ events
                                            │ (outbox, CDC, or event store)
                                            ▼
                 ┌────────────────── READ SIDE ───────────────────┐
                 │ Projector → order_history_view                 │
 GET /orders ───→│             (one flat row per order,           │
 (queries)       │              indexed for this screen)          │
                 └────────────────────────────────────────────────┘
```

- **Commands** ("place order," "cancel order") go to the **write model**. It checks rules and saves changes. It returns **little or nothing** (an ID, or OK).
- **Queries** ("show my orders") go to the **read model**. It **never changes anything**, and it's built so each screen needs **one simple lookup**.
- **Events** carry changes from the write side to the read side.

The query from earlier becomes:

```
SELECT * FROM order_history_view
WHERE customer_id = ?
ORDER BY created_at DESC
LIMIT 20;
-- one table, one index (customer_id, created_at), no joins
```

### In Java: two services, two jobs

**The command side:**

```
@Service
public class OrderCommandService {

    @Transactional
    public UUID placeOrder(PlaceOrderCommand cmd) {
        Order order = Order.create(cmd);               // checks stock and rules
        orderRepo.save(order);
        outbox.save(OrderPlaced.from(order));          // Concept 2
        return order.getId();                          // returns only an ID
    }

    @Transactional
    public void cancelOrder(CancelOrderCommand cmd) {
        Order order = orderRepo.findById(cmd.orderId()).orElseThrow();
        order.cancel(cmd.reason());                    // throws if already shipped
        outbox.save(OrderCancelled.from(order));
    }
}
```

**The query side:**

```
@Service
public class OrderHistoryQueryService {

    @Transactional(readOnly = true)
    public List<OrderSummary> myOrders(UUID customerId, String cursor) {
        return viewRepo.findPage(customerId, cursor, 20);   // one flat table
    }
}
```

**The controller keeps them apart:**

```
@PostMapping("/orders")
public ResponseEntity<Void> place(@RequestBody PlaceOrderCommand cmd) {
    UUID id = commands.placeOrder(cmd);
    return ResponseEntity.created(URI.create("/orders/" + id)).build();
}

@GetMapping("/orders")
public List<OrderSummary> list(@RequestParam UUID customerId,
                               @RequestParam(required = false) String cursor) {
    return queries.myOrders(customerId, cursor);
}
```

Notice the rule: **commands change state and return almost nothing. Queries return data and change nothing.**

### CQRS comes in levels

CQRS isn't all or nothing. Most teams need only the **first two levels**.

| Level | What it looks like | Consistency | Complexity | Good for |
|---|---|---|---|---|
| **0. Separate code only** | Command and query **classes** are split, but share the **same tables** | Strong | **Very low** | A clean start for any service |
| **1. Same database, separate read tables** | Read tables (or **materialised views**) in the **same DB**, updated in the **same transaction** or refreshed often | Strong (same transaction) or slightly stale (refreshed) | **Low** | Slow joins on a busy screen |
| **2. Separate read store** | Read models in **another store** (Elasticsearch, Redis, MongoDB), fed by **events or CDC** | **Eventual** | **Medium** | High read traffic, search, very different query shapes |
| **3. CQRS + event sourcing** | The write side **is an event store** (Concept 4). Read models are **projections** | **Eventual** | **High** | Ledgers, audit-heavy domains |

#### A detail about Level 1

If the read table is in the **same database**, you can update it **in the same transaction** as the write:

```
@Transactional
public UUID placeOrder(PlaceOrderCommand cmd) {
    Order order = Order.create(cmd);
    orderRepo.save(order);
    orderHistoryViewRepo.upsert(OrderSummary.from(order));   // same DB, same tx
    return order.getId();
}
```

This is **not** a dual-write (Concept 1), because it's **one database and one transaction**. The read model is **strongly consistent**. The cost is that the write path does a little more work, and the read model is tied to the same database.

Another Level 1 option is a **materialised view** in Postgres:

```
CREATE MATERIALIZED VIEW order_history_mv AS
  SELECT ... (the 5-table join from earlier) ...;

CREATE UNIQUE INDEX ON order_history_mv (order_id);

-- Refresh every minute, without blocking readers
REFRESH MATERIALIZED VIEW CONCURRENTLY order_history_mv;
```

It's simple, but it **rebuilds the whole view** each time, and data can be up to a minute old. That's good for reports and dashboards, not for "I just placed an order."

### How a read model is kept up to date (Level 2 and 3)

A **projector** (sometimes called a **denormaliser**) listens to events and updates the read model:

```
@KafkaListener(topics = "order-events", groupId = "order-history-projector")
@Transactional
public void on(ConsumerRecord<String, String> rec) {
    OrderEvent e = json.read(rec.value(), OrderEvent.class);

    switch (e) {
        case OrderPlaced p -> viewRepo.insertIfAbsent(OrderSummary.from(p));

        case OrderShipped s -> jdbc.update("""
            UPDATE order_history_view
               SET status = 'SHIPPED', tracking_no = ?, version = ?
             WHERE order_id = ? AND version < ?""",
            s.trackingNo(), s.version(), s.orderId(), s.version());

        case OrderCancelled c -> jdbc.update("""
            UPDATE order_history_view
               SET status = 'CANCELLED', version = ?
             WHERE order_id = ? AND version < ?""",
            c.version(), c.orderId(), c.version());
    }
}
```

Three habits that make projectors safe:

| Habit | Why |
|---|---|
| **Upserts** (`insertIfAbsent`, `ON CONFLICT`) | Delivery is **at-least-once**, so the same event may arrive twice |
| **Version check** (`WHERE version < ?`) | An **old or duplicate** event can't overwrite newer data |
| **Key events by the entity ID** (order ID) | All events for one order are on **one partition**, so they arrive **in order** (Day 8) |

Where the events come from:

| Source | When |
|---|---|
| **Outbox → Kafka** (Concept 2) | The write side uses normal tables, and you want business events |
| **CDC on the write tables** (Concept 3) | You can't change the write side, or you only need to copy data |
| **Event store subscription** (Concept 4) | The write side is event-sourced |

### One write model, many read models

A real strength of CQRS: each screen or use case gets **its own read model**, in the store that suits it best.

| Read need | Read model | Store |
|---|---|---|
| "My orders" list, by customer, newest first | One flat row per order | **Postgres** table, index on `(customer_id, created_at)` |
| Search orders by product name or address (support team) | A document per order | **Elasticsearch** |
| Order status badge on every page, very hot | `order:1001 → SHIPPED` | **Redis** |
| Sales dashboard: revenue per day per category | Pre-aggregated totals | **ClickHouse** or a data warehouse |
| A mobile app wanting the whole order as one object | One JSON document per order | **MongoDB** or **DynamoDB** |

All five are fed by the **same events**. Need a sixth next year? Add a new projector and **replay** the events into it.

### Before/after: how an answer sounds

**Before**

> "The order history page queries the orders, order_items, products, payments, and shipments tables."

The interviewer will ask, "What happens at 10,000 reads per second?"

**After**

> "Reads outnumber writes by about 100 to 1, and the history screen needs a five-table join, so I'll separate reads from writes. Commands go to the normalised orders database, which enforces the rules and writes events through an outbox. A projector consumes those events and maintains an order_history_view, one flat row per order, indexed on customer ID and created time, so each page is a single indexed query with cursor pagination. Projector updates are upserts with a version check, so duplicates and old events are harmless. The read model is eventually consistent, typically under a second behind. If that were a problem, I could start at Level 1 and update the view in the same transaction."

### Remember this

- **CQRS = one model for changing data (commands), a different model for reading it (queries).**
- The two sides want **opposite things**: normalised vs denormalised, rules vs speed, few indexes vs many.
- **Commands change state and return little. Queries return data and change nothing.**
- It comes in **levels**: separate code → separate tables in the same DB → separate read store → with event sourcing. **Start low.**
- A read table updated **in the same DB transaction** is **not** a dual-write, and it's strongly consistent.
- **Projectors** keep read models current. Use **upserts, version checks, and entity-ID keys**.
- **One write model can feed many read models**, each in the store that suits its query.

### Quick self-check

A product page shows the product's details, its average rating, its review count, and the stock level. It's read 50,000 times a second and changes a few times an hour. Reviews are written by a separate Review service. How would CQRS help?

*(Answer: Build a **product page read model**: one document per product holding the **details, average rating, review count, and stock**. Keep it in **Redis** or a document store. A **projector** updates it from **ProductUpdated**, **ReviewAdded**, and **StockChanged** events coming from the Product, Review, and Inventory services. Each page view becomes **one key lookup** with no joins or cross-service calls. The cost is **eventual consistency**: a new review may take a second to show, which is fine for this page.)*

## Concept 5 (Part 2 of 2): CQRS in Practice

### The idea in one line

Building a read model takes more than a projector. You also need to handle **events from several services, stale screens, rebuilding when things change, and failures**, and you need to decide whether CQRS is **worth it at all**.

### Worked example: an "Order history" read model

This is today's second practice task, done step by step.

#### Step 1: what does the screen show?

Always start from the **screen**, not the tables:

```
┌─────────────────────────── My orders ───────────────────────────┐
│ [All] [In progress] [Delivered] [Cancelled]                     │
│                                                                 │
│ 28 Nov 2026   Order #1001   ₹2,499   SHIPPED                    │
│ [img] Running shoes + 2 more items    Tracking: DLV-88231       │
│                                                                 │
│ 21 Nov 2026   Order #0987   ₹  799   DELIVERED                  │
│ [img] Phone case                                                │
│                                                                 │
│                        [ Load more ]                            │
└─────────────────────────────────────────────────────────────────┘
Click an order → detail page: every item, price paid, address, payment
method, status timeline (placed → paid → shipped → delivered)
```

#### Step 2: list the queries

| Query | Frequency | Shape |
|---|---|---|
| A customer's orders, **newest first**, 20 at a time | Very high | List, cursor pagination (Day 2) |
| The same, **filtered by status** | High | List with a filter |
| **One order's details** | High | Single lookup by order ID |
| Support: find orders by customer email or tracking number | Low | Search (a **separate** read model, in Elasticsearch) |

#### Step 3: design the read model

```
CREATE TABLE order_history_view (
    order_id        UUID          PRIMARY KEY,
    customer_id     UUID          NOT NULL,
    placed_at       TIMESTAMP     NOT NULL,
    status          VARCHAR(20)   NOT NULL,   -- PLACED, PAID, SHIPPED, DELIVERED, CANCELLED
    status_group    VARCHAR(20)   NOT NULL,   -- IN_PROGRESS, DELIVERED, CANCELLED (tabs)
    total_amount    NUMERIC(12,2) NOT NULL,
    currency        CHAR(3)       NOT NULL,
    item_count      INT           NOT NULL,
    first_item_name VARCHAR(200)  NOT NULL,
    first_item_img  VARCHAR(500),
    payment_method  VARCHAR(30),               -- filled in by a payment event
    tracking_no     VARCHAR(50),               -- filled in by a shipping event
    items           JSONB         NOT NULL,    -- every line, for the detail page
    timeline        JSONB         NOT NULL,    -- [{status, at}, ...]
    version         BIGINT        NOT NULL,    -- for idempotent, ordered updates
    updated_at      TIMESTAMP     NOT NULL
);

-- The main list: a customer's orders, newest first
CREATE INDEX idx_ohv_customer
    ON order_history_view (customer_id, placed_at DESC, order_id);

-- The tabs: filter by status group
CREATE INDEX idx_ohv_customer_status
    ON order_history_view (customer_id, status_group, placed_at DESC, order_id);
```

| Design choice | Why |
|---|---|
| **One row per order**, with everything the list needs | The list is **one indexed query**, with no joins |
| `first_item_name`, `item_count` **pre-computed** | The list never opens the `items` JSON |
| `items` and `timeline` as **JSONB** | The detail page is **one row read**. Nobody filters on them, so no separate tables are needed |
| `status_group` | The tabs map to **one indexed column**, not a list of statuses |
| `(customer_id, placed_at DESC, order_id)` index | Supports **cursor pagination**. `order_id` breaks ties when two orders have the same time |

#### Step 4: map each event to an update

| Event (from which service) | Update to the read model |
|---|---|
| `OrderPlaced` (Order) | **Insert** the row: items, totals, first item, status PLACED, timeline [PLACED] |
| `PaymentCaptured` (Payment) | Set `payment_method`, status **PAID**, add to the timeline |
| `OrderShipped` (Shipping) | Set `tracking_no`, status **SHIPPED**, add to the timeline |
| `OrderDelivered` (Shipping) | Status **DELIVERED**, `status_group` DELIVERED, add to the timeline |
| `OrderCancelled` (Order) | Status **CANCELLED**, `status_group` CANCELLED, add to the timeline |
| `ProductRenamed` (Catalogue) | **No change.** See the note below |

**A design decision worth saying out loud:** if a product is renamed next month, should old orders show the **new** name? Usually **no**. An order history should show what the customer **actually bought, at the price they paid**. So `OrderPlaced` carries the product name, image, and price **at the time of the order**, and the read model keeps them. This is a **business question**, so ask the interviewer. It also means the projector doesn't need to listen to catalogue events at all.

#### Step 5: events from several services arrive in any order

The Order, Payment, and Shipping services publish on **different topics**. Kafka orders messages **within a partition**, but **not across topics**. So this can happen:

```
Expected:   OrderPlaced → PaymentCaptured → OrderShipped
Arrived:    PaymentCaptured → OrderPlaced → OrderShipped
            (the payment topic's consumer was faster)
```

The `PaymentCaptured` event arrives for an order row that **doesn't exist yet**.

| Fix | How it works | Trade-off |
|---|---|---|
| **Upsert a partial row** | Create the row with what you know (`payment_method`, PAID). `OrderPlaced` fills in the rest later | Every column must allow "not yet known." The status logic needs care (below) |
| **Park and retry** | Can't apply it yet? Send it to a **retry topic** and try again in a few seconds (Day 8) | Simple. Adds delay, and needs a limit before the DLQ |
| **Status only moves forward** | Give each status a **rank** (PLACED 1, PAID 2, SHIPPED 3, DELIVERED 4). An update applies only if its rank is **higher**. CANCELLED is a special case, allowed from PLACED or PAID | Late or duplicate events can't move the status backwards |

```
UPDATE order_history_view
   SET status = 'SHIPPED', status_group = 'IN_PROGRESS',
       tracking_no = :trackingNo,
       timeline = timeline || :entry::jsonb,
       updated_at = now()
 WHERE order_id = :orderId
   AND status_rank(status) < status_rank('SHIPPED')
   AND status <> 'CANCELLED';
-- 0 rows updated → the row is missing (park and retry)
--                  or it's already past this status (ignore)
```

**What most teams do:** **park and retry** for a missing row, plus **status only moves forward** for everything else.

#### Step 6: the query

```
-- First page
SELECT order_id, placed_at, status, total_amount, currency,
       item_count, first_item_name, first_item_img, tracking_no
  FROM order_history_view
 WHERE customer_id = :customerId
 ORDER BY placed_at DESC, order_id DESC
 LIMIT 20;

-- Next page (cursor = the last row's placed_at and order_id)
SELECT ... FROM order_history_view
 WHERE customer_id = :customerId
   AND (placed_at, order_id) < (:cursorTime, :cursorId)
 ORDER BY placed_at DESC, order_id DESC
 LIMIT 20;
```

One index, one range scan, the same speed on page 1 or page 500 (Day 2, cursor pagination).

#### Step 7: the whole flow

```
 Order service ── outbox ──┐
 Payment service ─ outbox ─┼──→ Kafka topics (key = orderId)
 Shipping service ─ outbox ┘           │
                                       ▼
                       order-history-projector (consumer group)
                         • upsert with version and status rank
                         • missing row → retry topic → DLQ
                                       │
                                       ▼
                         order_history_view (Postgres, own DB)
                                       │
           GET /orders?cursor=... ─────┘   (one indexed query)
```

### Handling stale reads in the UI

The classic moment: the customer places an order and is sent to **"My orders"**, and the new order **isn't there yet** because the projector is a few hundred milliseconds behind.

| Fix | How it works | Trade-off |
|---|---|---|
| **Return the summary from the command** | `POST /orders` returns the new order's summary. The app **adds it to the top of the list** itself | Simple and fast. The **recommended default** |
| **Consistency token** | The command returns a **version** or position. The query asks for "at least version X," and waits briefly (say up to 1 s) until the projector catches up | Accurate. Adds a little latency and complexity |
| **Read your own recent writes from the write model** | For a few seconds after a write, that user's reads go to the write side | Strong for that user. Puts more load on the write DB |
| **Show a "processing" state** | "Your order is being confirmed..." until it appears | Honest and easy. Fine when users expect a delay |

**Measure the lag** so you know how big the problem is:

```
projection_lag_seconds = now() − timestamp of the last event applied

Alert if p99 lag > 5 seconds for 5 minutes
```

Also watch the Kafka **consumer lag** for the projector's group (Day 8).

### Rebuilding a read model

You **will** need to rebuild a read model. Common reasons:

- A **bug** in the projector wrote wrong data.
- You **add a column** (for example, "estimated delivery date") and need it on **old** orders too.
- You need a **brand-new** read model for a new screen.

#### The safe way: build the new one beside the old one

```
1. Create order_history_view_v2 (the new schema)
2. Start a NEW projector (new consumer group) that reads events from the BEGINNING
   into v2. The old projector keeps v1 up to date, so users see no change
3. Wait until v2 has caught up (its lag is near zero)
4. Switch reads to v2 (a feature flag, or a config change)
5. Watch for a while, then stop the old projector and drop v1
```

This is **blue-green for read models** (Day 17 covers blue-green deploys). Users never see a half-built table.

#### The catch: you need the full history

A rebuild only works if the **events are still available**. Kafka's default retention is **7 days**. Where do 3 years of order events come from?

| Source of full history | Notes |
|---|---|
| **Event store** (Concept 4) | Has everything, by design |
| **Kafka with long retention** or **tiered storage** | Keep the topic for years, with old data moved to cheap storage |
| **Compacted topic** | Keeps the **latest** event per key. Fine if the read model only needs the latest state |
| **A fresh snapshot of the write database** | A CDC snapshot or a batch backfill from the source tables, then switch to live events |

**In an interview:** say **how** you'd rebuild. "We'd replay from the start" only works if the start is still there.

### What happens when things fail

| Failure | What users see | What to do |
|---|---|---|
| **The projector crashes** | Reads still work, just **slightly stale** | It resumes from its last committed offset. Upserts and version checks make replays harmless |
| **A poison event** can't be applied | That order's view stops updating | **Retry topic, then a DLQ** (Day 8). Alert, fix, and replay from the DLQ |
| **The read store is down** | The **list page** fails | The projector **pauses**, and lag grows. Return a friendly error, or fall back to a cache. Writes keep working |
| **The write side is down** | Users **can still browse** their orders | A real CQRS benefit: **reads and writes fail separately** |
| **Events arrive late or out of order** | Briefly wrong status | **Version checks** and **status only moves forward** |
| **Projector bug writes wrong data** | Wrong data on screen | Fix the code, then **rebuild** (above) |

### When CQRS is worth it

| Worth it | Not worth it |
|---|---|
| Reads **far outnumber** writes, and read queries are **expensive** (joins, aggregates) | A simple **CRUD** screen where reads and writes look the same |
| **Different screens** need data in **very different shapes** | One screen, one shape, low traffic |
| Data from **several services** must appear **together** on one screen | All the data already lives in one service and one table |
| Reads and writes must **scale separately** | One database copes easily with both |
| You need **search, analytics, or caching** shaped differently from the write tables | Normal indexes already make the queries fast |
| You already use **event sourcing** | A small team, and nobody has run a projection pipeline before |

**Start at the lowest level that solves the problem:** separate classes first, then read tables in the same DB, then a separate read store. Only go further when the numbers say so.

### Common mistakes

| Mistake | Why it hurts |
|---|---|
| **Using CQRS everywhere** | Every service gains projectors, lag, and rebuilds, for no benefit |
| **Assuming CQRS means event sourcing** | They work well together, but CQRS **doesn't need** an event store. State + outbox + projector is plenty |
| **Checking business rules against the read model** | The read model is **stale**. Checking stock in a projection and then selling it causes **overselling**. Rules belong on the **write side** |
| **Putting business logic in projectors** | Projectors should **copy and reshape** facts, not decide things. Decisions belong to the write side |
| **No lag monitoring** | Users notice stale data before you do |
| **No rebuild plan** | The first projector bug becomes a crisis, because the history is gone |
| **One giant read model for everything** | It becomes a second, badly shaped database. Build **one read model per use case** |

### Before/after: how an answer sounds

**Before**

> "We'll use CQRS with a read database for the order history."

The interviewer will ask, "How does it stay in sync, and what if it's behind?"

**After**

> "The order history is a read model owned by its own projector. Order, Payment, and Shipping each publish events through an outbox, keyed by order ID. The projector upserts one flat row per order, with the items and prices as they were when the order was placed, indexed on customer and placed time for cursor pagination. Events across services can arrive in any order, so status only moves forward, and an event for a missing row goes to a retry topic. Right after checkout, the client adds the summary returned by the POST to the top of the list, so the user never sees it missing. I'd alert on projection lag above 5 seconds, and rebuild by running a v2 projector from the start beside v1, which needs the topics kept with long retention or tiered storage. Business rules stay on the write side, never against the read model."

### Remember this

- **Design the read model from the screen**: list the queries first, then shape **one row or document per use case**.
- **Store facts as they were** (price and name at purchase time) when that's what the business means.
- Events from **different services** arrive **in any order**: use **status only moves forward**, **version checks**, and **park and retry**.
- **Stale reads:** return the summary from the command, use a **consistency token**, or read your own writes from the write side.
- **Monitor projection lag.**
- **Rebuild beside the old model, then switch.** Make sure the **full history** still exists.
- **Never check business rules against a read model.** It's stale by design.
- **Start with the lowest level of CQRS** that solves the problem.

### Quick self-check

A flash-sale service checks stock by reading a Redis read model (`stock:sku-1 → 3`) that's updated by events from the Inventory service. During the sale, it sells **40 units** of an item that only had **3** left. What went wrong, and how do you fix it?

*(Answer: It **checked a business rule against a read model**. The Redis value was **stale**: hundreds of orders passed the "stock > 0" check before any `StockReserved` events reached the projector. Fix: **reserve stock on the write side**, atomically. For example, `UPDATE inventory SET available = available - 1 WHERE sku = ? AND available >= 1` (zero rows updated means sold out), or an atomic Redis `DECR` on the **source-of-truth** stock key. Keep the read model only for **showing** "only 3 left." Day 20 and Day 28 go deeper on this.)*

### Concept 5 recap: CQRS (both parts)

- **Part 1:** **commands** go to a **write model** shaped for rules, and **queries** go to **read models** shaped for screens. It comes in **levels** (separate code → separate tables → separate store → with event sourcing). **Projectors** keep read models current with **upserts, version checks, and entity-ID keys**.
- **Part 2:** design from the **screen**, handle **events from several services out of order**, deal with **stale reads** in the UI, **monitor lag**, **rebuild side by side**, keep **rules off the read side**, and use CQRS **only where it pays**.

## Concept 6 (Part 1 of 2): Event Design, Event vs Command, Naming, and What to Put in an Event

### The idea in one line

An event is a **contract** between your service and every service that will ever read it, so **what you call it, what you put in it, and how you wrap it** matter as much as designing a public API.

### Simple example: a station announcement vs a note to a friend

At a railway station you hear: "**Train 12 to Pune has been delayed by 20 minutes.**"

- It's a **fact** about something that **already happened**.
- It's for **anyone** who cares. Passengers rebook, the café prepares for a crowd, taxi drivers wait longer.
- The announcer **doesn't know or care** who is listening, or what they'll do.

Now picture a **note to a friend**: "**Please book me a taxi for 6 p.m.**"

- It's a **request** for **one** person to **do** something.
- Your friend **can refuse** ("No taxis available").
- You **depend on** your friend doing it.

The announcement is an **event**. The note is a **command**. Mixing them up is one of the most common mistakes in event-driven design.

### Event vs command, in depth

Day 8 introduced the difference. Here's the full picture:

|   | Event | Command |
|---|---|---|
| Meaning | "**This happened**" (a fact) | "**Please do this**" (a request) |
| Tense | **Past**: `OrderPlaced`, `PaymentFailed` | **Imperative**: `SendEmail`, `ChargeCard` |
| Can it be rejected? | **No.** It already happened | **Yes.** The receiver may refuse or fail |
| Receivers | **Zero, one, or many**. The sender doesn't know | **Exactly one**, the one it's addressed to |
| Who owns the schema? | The **producer** | The **receiver** (it defines what it accepts) |
| Coupling | **Low.** The producer doesn't know the consumers | **Higher.** The sender depends on the receiver |
| Typical transport | A **topic** (pub/sub) | A **queue**, or a direct call (REST, gRPC) |
| Example | `OrderPlaced` → email, inventory, analytics each decide what to do | `ReserveStock(order 1001)` → only Inventory, which may reply "out of stock" |

#### The same flow, designed both ways

**With commands (orchestration):**

```
Order service ──SendConfirmationEmail──→ Email service
              ──ReserveStock──────────→ Inventory service
              ──TrackPurchase─────────→ Analytics service

The Order service knows every step, and every receiver.
Adding a Fraud check means changing the Order service.
```

**With an event (choreography):**

```
Order service ──OrderPlaced──→ topic ──→ Email (decides to send an email)
                                     ──→ Inventory (decides to reserve stock)
                                     ──→ Analytics (decides to record it)
                                     ──→ Fraud (added later, Order service unchanged)
```

Neither is always right. **Commands** are clearer when one service must **control a sequence** and know the result (Day 11 covers Sagas with orchestration). **Events** are better when you want services to **react independently**.

#### The trap: commands dressed up as events

```
✗  OrderNeedsConfirmationEmail       ← really a command to the Email service
✗  InventoryShouldBeReserved         ← really a command to Inventory
✓  OrderPlaced                       ← a fact. Each consumer decides what it means
```

If an event's name only makes sense to **one** consumer, it's probably a **command in disguise**. The producer is still deciding what others should do, so you have all the coupling of a command without its clarity.

### Naming events well

| Name | Problem | Better |
|---|---|---|
| `OrderUpdated` | **Too vague.** Updated how? Consumers must diff fields to guess | `OrderShipped`, `OrderAddressChanged`, `OrderCancelled` |
| `OrderStatusChanged` | Better, but consumers still have to check the new status and branch on it | Separate events per meaningful change, or keep it **with** the old and new status in the payload |
| `OrderRowModified` | **Database language**, not business language (often what raw CDC gives you) | A business event through the outbox |
| `SendInvoice` | **A command**, not an event | `InvoiceRequested` (if it's a fact), or keep it a command on a queue |
| `ProcessPayment` | **A command** | `PaymentCaptured`, `PaymentFailed` |
| `CustomerEvent` | Says nothing | `CustomerRegistered`, `CustomerEmailVerified` |

**Rules of thumb:**

- **Past tense:** something **happened**.
- **Business language:** the words your product managers use (`OrderShipped`, not `ShipmentRecordInserted`).
- **Specific:** one event per **meaningful** change. `AddressCorrected` (a typo fix) and `CustomerMoved` (a real move) both change an address, but a tax service cares only about the second.
- **Noun + verb:** `<Thing><WhatHappened>`, such as `PaymentRefunded` or `SeatReserved`.

### What to put in an event: thin, fat, or delta

This is the most important event design decision.

#### Option 1: thin event (event notification)

```
{ "eventType": "OrderPlaced", "orderId": "1001" }
```

The event only says **something happened**. Consumers **call back** to the producer for details.

#### Option 2: fat event (event-carried state transfer)

```
{
  "eventType": "OrderPlaced",
  "orderId": "1001",
  "customerId": "42",
  "items": [ { "sku": "SHOE-9", "name": "Running shoes", "qty": 1,
               "unitPrice": "2499.00" } ],
  "total": "2499.00",
  "currency": "INR",
  "shippingAddress": { "city": "Pune", "pincode": "411001" }
}
```

The event carries **everything consumers need**, so nobody calls back.

#### Option 3: delta event

```
{ "eventType": "OrderAddressChanged", "orderId": "1001",
  "changed": { "pincode": { "from": "411001", "to": "411014" } } }
```

The event carries **only what changed**.

#### How they compare

|   | Thin | Fat | Delta |
|---|---|---|---|
| Size | Tiny | Larger | Small |
| Consumers call back? | **Yes, every time** | **No** | Sometimes (they need the previous state) |
| Load on the producer | **High**: one API call per consumer per event | **None** | Low |
| Works if the producer is down | **No** | **Yes** | Usually |
| Race conditions | **Yes**: by the time you call back, the order may have changed again | No. The event shows the state **at that moment** | Needs correct **ordering** |
| Exposes data | Little | **More**: be careful with personal and sensitive data | Little |
| Consumer independence | Low | **High** | Medium |
| Good for | Very large or very sensitive data, or "go and look" signals | **Most integration events** | Audit trails, and event sourcing internally |

**The callback race, in a picture:**

```
t=0   OrderPlaced { orderId: 1001 }            (thin)
t=1   Order 1001 is cancelled
t=2   Email consumer receives OrderPlaced, calls GET /orders/1001
      → gets status CANCELLED. Was the order placed or not? Confusing.
```

**What most teams do:** use **fat events** that carry the state **consumers need**, as it was **when the event happened**, and leave out sensitive data they don't need.

#### When the payload is very large: the claim-check pattern

Kafka's default maximum message size is about **1 MB**, and big messages slow everything down. For a large payload (a PDF, an image, a 50,000-line order export):

```
1. Producer uploads the file to object storage (S3)        → s3://exports/1001.json
2. Event carries only a pointer:
   { "eventType": "ExportReady", "exportId": "1001",
     "location": "s3://exports/1001.json", "sizeBytes": 48211337 }
3. Consumers download the file only if they need it
```

This is called the **claim-check pattern**: like leaving your coat and getting a ticket.

### The envelope: metadata every event should carry

Separate **what happened** (the payload) from **information about the event** (the envelope):

```
{
  "eventId":          "7f3c9a2e-41b8-4d6f-9e1a-0c2b5d8e7f10",
  "eventType":        "OrderPlaced",
  "schemaVersion":    2,
  "occurredAt":       "2026-11-29T10:15:30.123Z",
  "source":           "order-service",
  "aggregateId":      "1001",
  "aggregateVersion": 1,
  "correlationId":    "c-55a1",
  "causationId":      "cmd-91f0",
  "traceparent":      "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01",

  "data": { "orderId": "1001", "customerId": "42", "total": "2499.00", ... }
}
```

| Field | Why it's there |
|---|---|
| `eventId` | A **unique ID**, so consumers can **drop duplicates** (Concept 2) |
| `eventType` | What happened, so consumers can **route** without reading the payload |
| `schemaVersion` | Which **version** of the payload shape this is (Part 2) |
| `occurredAt` | When it **happened** (in UTC), not when it was published or received |
| `source` | Which service produced it |
| `aggregateId` | Which **thing** it's about. Usually also the **Kafka key** |
| `aggregateVersion` | The event's **sequence number** for that thing, so consumers can **ignore old or duplicate** events (Concept 5) |
| `correlationId` | Ties together **every** message from **one** user action, across all services |
| `causationId` | The ID of the message that **directly caused** this one |
| `traceparent` | Links the event to **distributed tracing** (Day 17) |

**Correlation vs causation:**

```
User clicks "Buy"            correlationId = c-55a1 (on everything below)
  └─ PlaceOrder command      id = cmd-91f0
       └─ OrderPlaced        id = evt-01,  causationId = cmd-91f0
            ├─ StockReserved id = evt-02,  causationId = evt-01
            └─ EmailSent     id = evt-03,  causationId = evt-01

"Show me everything from this purchase" → search by correlationId
"What triggered EmailSent?"             → follow causationId
```

There's also a standard envelope called **CloudEvents** (fields such as `id`, `source`, `type`, `time`, `subject`). It's worth using if many teams or platforms will share events. In Kafka, envelope fields often go into **message headers**, with the payload as the value.

### Data types that cause trouble later

| Data | Do | Don't |
|---|---|---|
| **Money** | Minor units as an integer (`249900` paise), or a decimal **string** (`"2499.00"`), **plus a currency** | Floats (`2499.0`). They lose precision |
| **Timestamps** | **UTC**, ISO-8601 (`2026-11-29T10:15:30.123Z`) | Local time without a zone, or ambiguous formats |
| **IDs** | **Strings** | Numbers that some languages (JavaScript) can't hold exactly past 2^53 |
| **Enums** (status) | Consumers must **accept unknown values** gracefully | Assuming the list will never grow |
| **Optional fields** | Leave them out, or use `null`, consistently | Mixing empty string, `null`, and missing to mean different things |
| **Personal data** | Include only what consumers **need** | Putting full names, emails, or card data in every event "just in case" |

### Private events vs public events

Not every event should leave your service:

|   | Private (domain) events | Public (integration) events |
|---|---|---|
| Who reads them | Only **your own service** (internal projections, your event store) | **Other teams and services** |
| Shape | Fine-grained, can change freely | **Stable**, carefully designed, versioned |
| Example | `OrderLineQuantityAdjusted`, `DiscountRecalculated` | `OrderPlaced`, `OrderCancelled` |
| Change process | Change with your code | **Treat it like a public API** (Part 2) |

A common setup: your service uses detailed private events internally, and a **translator** publishes a smaller set of public events. That way your internal changes don't break other teams.

### Before/after: how an answer sounds

**Before**

> "The order service publishes an OrderUpdated event with the order ID, and other services fetch what they need."

That's vague, thin, and every consumer calls back to the order service.

**After**

> "The order service publishes specific, past-tense business events, like OrderPlaced, OrderShipped, and OrderCancelled, rather than a generic OrderUpdated. They're fat enough that consumers don't need to call back: they include the items, prices, total with currency as a decimal string, and the shipping city, as they were at that moment, but no card data or full addresses unless a consumer really needs them. Every event has an envelope with an eventId for dedupe, the order ID as key, an aggregate version for ordering, occurredAt in UTC, a schema version, and correlation and trace IDs so we can follow one purchase end to end. Large attachments go to S3 with a pointer in the event."

### Remember this

- An **event** is a **fact** for anyone. A **command** is a **request** to one receiver that can be **refused**.
- Watch for **commands disguised as events**: if only one consumer could care, it's probably a command.
- Name events in the **past tense**, in **business language**, and **specifically** (not `OrderUpdated`).
- **Fat events** (state as it was at that moment) are the usual default. **Thin events** cause callbacks and races. Use **claim-check** for big payloads.
- Every event needs an **envelope**: `eventId`, `eventType`, `schemaVersion`, `occurredAt`, `aggregateId`, `aggregateVersion`, `correlationId`, `causationId`, and the trace ID.
- **Money** as integer minor units or a decimal string plus currency. **Time** in UTC. **IDs** as strings. Consumers must **accept unknown enum values**.
- Keep **private** events inside the service, and publish a stable set of **public** events.

### Quick self-check

A Payment service publishes `PaymentUpdated { "paymentId": "p-88" }` whenever anything changes. Five consumers each call `GET /payments/p-88` on every event. During a sale, the Payment service slows down, and consumers see confusing states. What's wrong with this design, and how would you redesign it?

*(Answer: It's a **vague** and **thin** event. **`PaymentUpdated`** doesn't say what happened, so every consumer must fetch and guess. The **callbacks** multiply load on the Payment service exactly when it's busiest (5 calls per event), and they create **races**, because by the time a consumer fetches, the payment may have changed again. Redesign: publish **specific** events such as **`PaymentAuthorised`**, **`PaymentCaptured`**, **`PaymentFailed`**, and **`PaymentRefunded`**, each **fat** enough to act on (amount, currency, order ID, reason), with an **`aggregateVersion`** so consumers can ignore stale updates. Consumers then **never call back**.)*

## Concept 6 (Part 2 of 2): Schema Evolution and Versioning

### The idea in one line

Events **change shape** over time, but producers and consumers upgrade at **different times**, and old events stay in the topic. So every change must be **compatible**, or it must be rolled out **step by step** so no consumer breaks.

### Simple example: a paper form at a government office

An office uses a printed form that clerks in **many branches** process.

- The head office **adds an optional box**: "Alternate phone (optional)." Old clerks ignore it. New clerks use it. **Nobody breaks.**
- The head office **removes the "Pincode" box** that clerks rely on for sorting. Old clerks reach for it and find nothing. **Branches break.**
- The head office **renames "Amount" to "Total"** and changes it from rupees to paise. Some clerks read the new box, and some still read the old one. Others read the right box and **misread the number by 100x**. **This is the worst kind of break: nobody notices at first.**

And branches **don't all get the new forms on the same day**, while old forms already filed (**old events**) still get re-read during audits (**replays**).

That's schema evolution: producers are head office, consumers are branches, and the filing cabinet is the topic.

### Why this is harder than changing an API

With a REST API, you can at least version the URL and see who calls it. With events:

| Problem | Why it hurts |
|---|---|
| **You don't know every consumer** | Any team can subscribe to a topic, and some you've never heard of |
| **Deploys don't happen together** | The producer ships on Tuesday, and consumers upgrade over the next three weeks |
| **Old events stay in the topic** | A consumer reading from the start sees **v1, v2, and v3 events mixed together** |
| **Replays read history** | A rebuild (Concept 5) reads events from **years ago**. Event sourcing reads them **forever** |
| **Failures are delayed** | A consumer breaks when it **reads** the event, maybe hours later, not when the producer deploys |

```
Mon        Tue                    Wed ... 3 weeks later
           Producer → v2
Topic:  [v1 v1 v1 | v2 v2 v2 v2 v2 v2 v2 v2 v2 v2 v2 ...]
Consumer A (upgraded Wed):  must read v1 AND v2
Consumer B (upgrades in 3 weeks): still on v1 code, reading v2 events
```

### The four kinds of compatibility

These terms come from schema registries, and interviewers expect you to know them.

| Compatibility | Meaning | Who can upgrade first? |
|---|---|---|
| **Backward** | **New** consumers can read **old** events | **Consumers** first, then producers |
| **Forward** | **Old** consumers can read **new** events | **Producers** first, then consumers |
| **Full** | Both: old and new read each other | **Either, in any order** |
| **None** | No checks | Breaks are likely |

Each one also has a **transitive** version, which checks against **all** previous versions, not only the last one:

|   | Checks against | Matters when |
|---|---|---|
| **Backward** | The previous version | Consumers only read recent data |
| **Backward transitive** | **Every** previous version | Consumers **replay old history**, as in rebuilds and **event sourcing** |

**A good default for shared events:** **full** (or **full transitive** if you replay). Then nobody has to coordinate deploy order.

### Safe changes and breaking changes

| Change | Old consumer reads new events | New consumer reads old events | Verdict |
|---|---|---|---|
| **Add an optional field, with a default** | ✓ It ignores the field | ✓ It uses the default | **Safe (full)** |
| **Remove an optional field that had a default** | ✓ It uses the default | ✓ It ignores the old field | **Usually safe.** Check that nobody depends on it |
| **Add a required field, no default** | ✓ | ✗ Old events don't have it | **Breaks backward** |
| **Remove a required field** | ✗ The field it expects is gone | ✓ | **Breaks forward** |
| **Rename a field** | ✗ | ✗ | **Breaking** (it's a remove plus an add) |
| **Change a type** (`int` → `string`) | ✗ | ✗ | **Breaking** (except a few widenings, like Avro's `int` → `long`) |
| **Add an enum value** (new status `ON_HOLD`) | ✗ if it fails on unknown values | ✓ | **Breaking**, unless consumers **tolerate unknown values** |
| **Change a field's meaning** (amount in rupees → paise) | ✗ **Silently wrong** | ✗ **Silently wrong** | **The worst kind. No tool will catch it** |
| **Reorder fields** | ✓ in JSON and Avro | ✓ | **Safe.** In Protobuf, the **field numbers** matter, not the order |

**The golden rules:**

- **Add, don't change.** New fields are optional with defaults.
- **Never rename.** Add the new field, and retire the old one later.
- **Never change what a field means.** Make a new field instead (`amountMinorUnits`).
- **Consumers ignore what they don't know**, including unknown fields and enum values.

### JSON, Avro, or Protobuf?

|   | JSON (+ JSON Schema) | Avro | Protobuf |
|---|---|---|---|
| Human-readable | **Yes** | No (binary) | No (binary) |
| Size on the wire | Largest (field names repeated in every message) | **Small** | **Small** |
| Schema required to read | No (but you should still have one) | **Yes** (from a registry) | **Yes** (generated code) |
| How evolution works | **Convention**: tolerant readers, and JSON Schema checks if you add them | **Defaults** and reader/writer schema resolution | **Field numbers**: never reuse one |
| Schema registry support | Yes | **Yes** (the most common with Kafka) | Yes |
| Typical use | Simple systems, teams that value readability | **Kafka-heavy data platforms** | **gRPC shops**, polyglot services |
| Java support | Jackson | Generated classes, or `GenericRecord` | Generated classes |

**Avro example**, with evolution-friendly defaults:

```
{
  "type": "record",
  "name": "OrderPlaced",
  "namespace": "com.shop.orders",
  "fields": [
    { "name": "orderId",  "type": "string" },
    { "name": "total",    "type": "string" },
    { "name": "currency", "type": "string", "default": "INR" },
    { "name": "giftWrap", "type": ["null", "boolean"], "default": null }
  ]
}
```

`currency` and `giftWrap` were added later. Because they have **defaults**, new consumers can still read old events that don't have them.

**Protobuf example**, removing a field safely:

```
message OrderPlaced {
  string order_id = 1;
  string total    = 2;
  string currency = 3;
  reserved 4;                    // was customer_email. Removed. Never reuse 4
  reserved "customer_email";
  optional bool gift_wrap = 5;   // added later
}
```

In Protobuf, the **number** identifies the field on the wire. If you **reuse** number 4 for something new, old messages will be read as the wrong field. `reserved` stops anyone doing that by accident.

### Schema registries

A **schema registry** is a central service that **stores every version of every event schema** and **rejects incompatible changes**. Common ones are **Confluent Schema Registry**, **Apicurio**, and **AWS Glue Schema Registry**.

```
 ┌──────────┐ 1. register schema v3       ┌─────────────────┐
 │ CI build │ ──────────────────────────→ │ Schema registry │ checks v3 against v1, v2
 └──────────┘ ←── 2. OK (id 17) or REJECT └────────┬────────┘ (compatibility = FULL)
                                                   │
 ┌──────────┐ 3. message = [schema id 17][payload] │ 4. consumer fetches
 │ Producer │ ────────→ Kafka ────────→ Consumer ──┘    schema 17 by ID (cached)
 └──────────┘
```

| What it gives you | Why it matters |
|---|---|
| **A compatibility check before deploying** | A breaking change **fails the build** instead of breaking consumers at 2 a.m. |
| **Small messages** | Each message carries a **schema ID**, not the whole schema |
| **One place to find every event's shape** | New teams can discover what exists |
| **A full history of versions** | Consumers can read **any** past version during replays |

**Java producer setup (Avro):**

```
props.put("key.serializer",   StringSerializer.class);
props.put("value.serializer", KafkaAvroSerializer.class);
props.put("schema.registry.url", "http://schema-registry:8081");
props.put("auto.register.schemas", false);   // CI registers schemas, not the running app
props.put("use.latest.version", true);
```

Set `auto.register.schemas = false` in production. Otherwise any deploy can quietly register a new schema, and the review step is skipped.

**Set the compatibility mode per topic** (for example `FULL_TRANSITIVE` on `order-events`), and run the compatibility check in **CI** on every pull request that touches a schema.

### The tolerant reader (for JSON consumers)

If you use JSON without a registry, the consumer must protect itself:

```
ObjectMapper mapper = JsonMapper.builder()
    // ignore fields we don't know about
    .configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false)
    // map unknown enum values to the @JsonEnumDefaultValue constant
    .configure(DeserializationFeature.READ_UNKNOWN_ENUM_VALUES_USING_DEFAULT_VALUE, true)
    .build();

public enum OrderStatus {
    PLACED, PAID, SHIPPED, DELIVERED, CANCELLED,
    @JsonEnumDefaultValue UNKNOWN                 // a new status won't crash us
}
```

| Tolerant reader habit | Protects against |
|---|---|
| Ignore unknown fields | The producer **adding** fields |
| A default for unknown enum values | The producer **adding** a status |
| Read only the fields you **need** | Changes to fields you don't use |
| Treat missing optional fields as "not provided" | Old events from before a field existed |

This is also called **Postel's law**: be strict in what you send, and generous in what you accept.

### When you really must make a breaking change

Sometimes a change can't be made compatible, like a redesigned payload or a field whose meaning was wrong. You have four options:

| Strategy | How it works | Good for | Cost |
|---|---|---|---|
| **1. Compatible evolution** | Add new fields alongside the old ones (expand and contract, below) | **Most changes.** Always try this first | A little time and discipline |
| **2. New event type, same topic** | Publish `OrderPlacedV2` next to `OrderPlaced` | One event changes, and the others stay the same | Consumers must handle both while migrating |
| **3. New topic** | Publish to `order-events.v2`, **dual-publish** to v1 and v2 during the migration, then retire v1 | A **big redesign** of many events | Two topics to run, and ordering between them is lost |
| **4. Translate at the edge** | Keep the internal event as it is, and a translator publishes the **old shape** for old consumers (or upcasts, as in Concept 4) | Consumers that **can't upgrade** soon | One more component |

### Expand and contract (the safe way to make a breaking change)

Say `total` was a rupee **number** (`2499.0`), and you want **minor units** in a new integer field, `totalMinor` (`249900`):

```
Step 1  EXPAND     Add totalMinor (optional). Producer writes BOTH fields.
                   { "total": 2499.0, "totalMinor": 249900, "currency": "INR" }

Step 2  MIGRATE    Consumers switch to reading totalMinor, one team at a time.
                   Track who has moved (consumer groups, a checklist, or metrics).

Step 3  DEPRECATE  Mark total as deprecated in the schema and the event catalogue.
                   Announce a removal date.

Step 4  CONTRACT   Stop writing total, once EVERY consumer has moved
                   AND old events with only "total" are past retention
                   (or your replay code handles both).
                   { "totalMinor": 249900, "currency": "INR" }
```

Each step is **compatible** on its own, so nothing breaks at any moment. It's the same idea as a zero-downtime database migration (Day 17), applied to events.

### Keeping track: contracts and catalogues

| Tool | What it does |
|---|---|
| **Schema registry compatibility checks in CI** | Blocks incompatible schemas before they ship |
| **Consumer-driven contract tests** (for example **Pact**) | Each consumer states the fields it relies on. The producer's build fails if it would break one |
| **An event catalogue** (for example **AsyncAPI** docs) | Lists every topic, event, schema, owner, and consumer, so people know what exists and who to warn |
| **Deprecation notices with dates** | Consumers get time to migrate |

### Before/after: how an answer sounds

**Before**

> "If we need to change the event, we'll bump the version and update the consumers."

That ignores the fact that consumers upgrade at different times, and old events stay in the topic.

**After**

> "Events are a public contract, so I'd use Avro with a schema registry set to full transitive compatibility on the order-events topic, and check it in CI on every schema change. Producers don't auto-register schemas in production. Changes are additive: new fields are optional with defaults, we never rename or change a field's meaning, and Protobuf field numbers would never be reused. Consumers are tolerant readers that ignore unknown fields and map unknown enum values to UNKNOWN. For a truly breaking change, like moving money to minor units, I'd use expand and contract: write both fields, migrate consumers one by one, deprecate with a date, and only remove the old field once every consumer has moved and old events are past retention. A big redesign would go to a v2 topic with dual-publishing during the migration."

### Remember this

- Events evolve while **producers and consumers upgrade at different times**, and **old events stay** in the topic.
- **Backward** = new consumers read old events. **Forward** = old consumers read new events. **Full** = both. **Transitive** = against **all** versions (needed for replays).
- **Safe:** add optional fields with defaults. **Breaking:** rename, change type, remove required fields, and new enum values unless consumers tolerate them.
- **Changing a field's meaning** is the worst break, because **no tool catches it**. Add a new field instead.
- **Avro** uses defaults, **Protobuf** uses field numbers (never reuse them), and **JSON** relies on tolerant readers.
- A **schema registry** stores versions and **rejects incompatible changes**. Check it in **CI**, and turn off auto-registering in production.
- For a breaking change, use **expand and contract**, a **new event type**, or a **new topic with dual-publishing**.

### Quick self-check

The Payment team changes `amount` in `PaymentCaptured` from rupees (`2499.0`) to paise (`249900`), keeping the same field name and type. The schema registry accepts it, and every consumer keeps running, but finance reports show revenue up by 100x. Why didn't anything catch it, and how should it have been done?

*(Answer: The **name and type didn't change**, so the schema registry saw a **compatible** schema. It checks **shape, not meaning**. Consumers read the field without errors and got **silently wrong numbers**. The right way is **expand and contract**: add a **new field**, such as `amountMinor` (integer paise), alongside `amount`, migrate consumers to it one by one, deprecate `amount` with a date, and remove it only after everyone has moved and old events are past retention. **Never reuse a field name for a new meaning.**)*

### Concept 6 recap: Event Design (both parts)

- **Part 1:** **events are facts, commands are requests**. Watch for commands in disguise. Use **specific, past-tense, business names**, **fat events** with state as it was at that moment, the **claim-check** pattern for big payloads, a full **envelope** (`eventId`, versions, correlation and trace IDs), and safe data types. Keep **private** events separate from **public** ones.
- **Part 2:** know **backward, forward, full, and transitive** compatibility. **Add, don't change.** Never rename or change meaning. Use **Avro or Protobuf with a schema registry** checked in CI, and **tolerant readers** for JSON. Roll out breaking changes with **expand and contract** or a **new topic**.

## Day 9 Wrap-up

### Day 9 is complete

You've covered all 6 concepts:

1. The dual-write problem (lost events, ghost events, and why "save then publish" breaks)
2. The outbox pattern (the atomic write, the relay, ordering, cleanup, polling vs log tailing)
3. Change Data Capture with Debezium (reading the WAL, snapshots, raw CDC vs CDC on the outbox, replication slot risks)
4. Event sourcing (streams, rebuild and decide, optimistic concurrency, snapshots, projections, upcasting, GDPR, and when to use it)
5. CQRS (levels, projectors, the order history read model, stale reads, rebuilds, and when it's worth it)
6. Event design (event vs command, naming, fat vs thin, envelopes, compatibility, schema registries, expand and contract)

### Practice for the rest of today (about 45 minutes)

- **Add an outbox to your Day 8 order pipeline.** Draw the flow step by step, and decide:
    - The **outbox table** columns and index
    - The **relay**: polling or Debezium, how many instances, and how you keep **per-order ordering**
    - The **Kafka key** and the **event envelope** fields
    - How consumers **dedupe** (processed-events table, or upsert with a version)
    - How you **clean up** the outbox, and the **alert** you'd set (oldest unpublished row)
    - What happens if **Kafka is down for 10 minutes**, and if the **relay crashes** after sending
- **Design a read model for an "Order history" screen fed by events.** Decide:
    - The **screen** and its **queries** (list, filter, detail)
    - The **read model schema** and **indexes** (with cursor pagination)
    - Which **events** from which **services** update it, and how
    - How you handle **out-of-order events**, **duplicates**, and **stale reads** right after checkout
    - How you would **rebuild** it, and where the **full history** comes from
- Write your one-page notes, one line per concept.

### You're done with Day 9 when

You can explain the outbox pattern to a colleague in under 2 minutes.
