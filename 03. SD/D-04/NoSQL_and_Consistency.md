# System Design Study Notes

**Day 4: Databases II (NoSQL and Consistency)**

## Syllabus for Day 4: Databases II (NoSQL and Consistency)

Each day follows the same 2-hour split: 45 min learn, 45 min practice, 30 min notes.

### Topics

- The main NoSQL families: key-value (Redis, DynamoDB), document (MongoDB), wide-column (Cassandra), graph (Neo4j), plus time-series
- CAP theorem and PACELC, without the myths
- Consistency models: strong, eventual, read-your-writes, causal
- SQL vs NoSQL: a decision checklist
- Polyglot persistence: using more than one database in one system

### Practice

- Pick the right database for: user profiles, a shopping cart, chat history, a social graph, and metrics.
- Write a one-line justification for each pick.

### You're done when

You can defend a database choice by access pattern, not by hype.

## Concept 1 (Part 1 of 3): Why NoSQL Exists, and Key-Value Stores

### The idea in one line

**NoSQL** means "not only SQL." These are databases built for **specific access patterns and huge scale**, usually by giving up some SQL features (like joins and strict schemas).

### Why NoSQL appeared

SQL databases are great, but at very large scale they run into limits:

| SQL pain point | What NoSQL offers |
|---|---|
| Hard to scale writes across many machines | Built to spread data across many nodes |
| Fixed schema, so every change needs a migration | Flexible structure per record |
| Joins get slow across huge tables | Data stored the way it is read (no joins) |
| One database shape for every problem | A different shape for each problem |

**Important:** NoSQL is **not better** than SQL. It is a different set of trade-offs. You usually give up joins, rich queries, or strong transactions to gain scale and speed.

### The main families

There are 5 you need to know:

| Family | Idea | Examples |
|---|---|---|
| **Key-value** | Look up a value by its key | Redis, DynamoDB |
| **Document** | Store JSON-like documents | MongoDB |
| **Wide-column** | Huge tables, rows spread across nodes | Cassandra |
| **Graph** | Store things and their relationships | Neo4j |
| **Time-series** | Data that arrives with timestamps | InfluxDB, Prometheus |

We'll look at them one by one. First up: **key-value**.

### Key-value stores

The simplest database of all. It's a giant **dictionary** (a Java `HashMap`) that lives on the server.

```
key             →  value
"session:abc123" →  {"userId": 42, "cart": [7, 9]}
"user:42:name"   →  "Ravi"
```

You only have three basic operations:

- `SET key value`
- `GET key`
- `DELETE key`

### Simple example: user sessions

**Before (SQL):** every request queries a `sessions` table.

```
SELECT * FROM sessions WHERE token = 'abc123';   -- disk-backed, ~5 ms
```

**After (key-value, Redis):** the session sits in memory.

```
GET session:abc123          -- sub-millisecond
```

With the key, the lookup is **one hop**, with no scanning and no joins.

### Why they are so fast and scalable

- Data is found by **hashing the key**, so any node knows exactly where it lives.
- Many (like Redis) keep data **in memory**.
- No joins and no complex queries, so very little work per request.
- Easy to **spread across nodes**: the key decides which node holds it (consistent hashing from Week 1).

### Two popular ones

#### Redis

- **In-memory**, extremely fast (microseconds to sub-millisecond).
- Not just strings. It has **data structures**:

| Structure | Use |
|---|---|
| String | Cache a value, a counter |
| Hash | Store an object's fields (like a user profile) |
| List | Queues, recent activity |
| Set | Unique items (like tags, or "who liked this") |
| Sorted set | **Leaderboards**, ranking by score |

- Can save data to disk, but is mostly used as a **cache or fast store**.

```
INCR page:views:home         -- atomic counter
ZADD leaderboard 950 "ravi"  -- add a score
ZREVRANGE leaderboard 0 9    -- top 10 players
```

#### DynamoDB (AWS)

- A **fully managed**, disk-backed key-value (and document-like) store.
- Predictable, single-digit millisecond reads at almost any scale.
- You choose a **partition key** (and optionally a sort key), and AWS handles the scaling.
- Great for huge, simple-access workloads, but you must **design tables around your queries**.

### Where key-value fits well

| Use case | Why |
|---|---|
| **Caching** | Fast lookup by key |
| **Sessions and tokens** | Short-lived data, read by token |
| **Shopping carts** | One cart per user, read and written whole |
| **Rate limiting counters** | Atomic increments |
| **Leaderboards** (Redis sorted sets) | Ranking built in |
| **Feature flags, config** | Small values read very often |

### Where it does not fit

- **Searching by value:** "find all users in Pune" is hard. You can only look up by key.
- **Joins and relationships** between records.
- **Complex queries, reports, filters, and sorting** across many keys.
- **Multi-record transactions** (limited or absent in many stores).

**Rule:** if you always know the key you want, key-value is perfect. If you need to search, it is the wrong tool.

### Java example (Spring Data Redis)

```
// Save a session
redisTemplate.opsForValue()
    .set("session:" + token, userJson, Duration.ofMinutes(30));

// Read it back
String userJson = redisTemplate.opsForValue().get("session:" + token);
```

Notice the **expiry (TTL)** of 30 minutes. The store deletes old sessions for you, which would take a scheduled job in SQL.

### Before/after: how an answer sounds

**Before**

> "We'll store sessions in the main database."

**After**

> "Sessions are looked up only by token, are short-lived, and read on every request, so a key-value store like Redis fits. It gives sub-millisecond reads and automatic expiry, and it keeps that load off the main database."

### Remember this

- **NoSQL = different trade-offs, not "better SQL."**
- **Key-value** = a giant dictionary: fast, simple, scales easily.
- Great when you **know the key**. Poor when you need to **search or join**.
- **Redis** = in-memory, with handy data structures. **DynamoDB** = managed, huge scale.

### Quick self-check

You need to store **a leaderboard of the top 100 players by score** for a game. Which store and structure fit?

*(Answer: **Redis with a sorted set.** It keeps members ranked by score and returns the top N quickly.)*

## Concept 1 (Part 2 of 3): Document Stores and Wide-Column Stores

### The idea in one line

- **Document store:** keeps each record as a **self-contained JSON-like document**, so one read returns everything about it.
- **Wide-column store:** keeps **huge amounts of data spread across many nodes**, built for **very fast writes** and queries you plan ahead.

### Part A: Document stores (MongoDB)

#### How it works

Instead of splitting an order across 4 tables, you store it as **one document**:

```
{
  "_id": "order_101",
  "customer": { "id": 42, "name": "Ravi" },
  "status": "SHIPPED",
  "items": [
    { "product": "Shoes", "price": 2000, "qty": 1 },
    { "product": "Cap",   "price": 500,  "qty": 2 }
  ],
  "createdAt": "2026-10-09"
}
```

This is the **denormalisation** idea from Day 3, built into the database. One read, no joins.

#### Flexible schema

Different documents in the same collection can have **different fields**.

**Before (SQL):** adding a `giftMessage` field means an `ALTER TABLE` migration on every row.

**After (document):** new orders just include `giftMessage`. Old orders don't have it, and nothing breaks.

#### What you can do

Unlike plain key-value, you can **query inside the document** and **index fields**:

```
db.orders.find({ "customer.id": 42, "status": "SHIPPED" })
db.orders.createIndex({ "customer.id": 1, "createdAt": -1 })
```

#### Where it fits well

| Use case | Why |
|---|---|
| **Product catalogs** | Each product has different attributes (a phone vs a shirt) |
| **User profiles** | One document holds everything about the user |
| **Content, blogs, CMS** | Nested, varied structure |
| **Orders (read as a whole)** | Order and items fetched together |
| **Fast-changing app data** | Schema changes often |

#### Where it does not fit

- **Many-to-many relationships** and heavy **joins** (like "all students in all courses"). MongoDB has `$lookup`, but it is slower and clumsier than SQL joins.
- **Strict multi-record transactions** across many collections (supported in modern MongoDB, but costly).
- **Data duplicated everywhere:** if Ravi's name is copied into a million orders, a rename means updating all of them.

#### Design rule: embed or reference?

| Embed (put inside the document) | Reference (store an ID, look up separately) |
|---|---|
| Data **read together** and **owned by** the parent (order items) | Data **shared** by many documents (a customer) |
| Small, bounded size | Can **grow without limit** (a user's millions of posts) |
| Rarely changes independently | Changes often on its own |

**Watch out:** a single document has a size limit (16 MB in MongoDB). Never embed something that grows forever, like all comments on a viral post.

### Part B: Wide-column stores (Cassandra)

#### The picture

Don't think "columns like a spreadsheet." Think of a **giant map of maps**:

```
partition key → ( sorted rows inside that partition )
```

Data is **split by partition key across many nodes**, and inside each partition, rows are **stored sorted** by a clustering key.

#### Example: a user's messages

```
CREATE TABLE messages (
  user_id    uuid,
  sent_at    timestamp,
  message    text,
  PRIMARY KEY ((user_id), sent_at)
) WITH CLUSTERING ORDER BY (sent_at DESC);
```

- **Partition key (`user_id`):** decides **which node** stores the data.
- **Clustering key (`sent_at`):** decides the **sort order inside** the partition.

**Fast query (matches the design):**

```
-- latest 20 messages
SELECT * FROM messages WHERE user_id = 42 LIMIT 20;
```

It goes to one node and reads one sorted slice.

#### Why it is so good at writes

- Writes go to an **in-memory table and an append-only log**, then are flushed to disk in sorted files (the **LSM tree** idea from Week 3).
- Writing is **sequential**, so it is very fast.
- There is **no single leader**. Any node can accept a write, so there is **no single point of failure**.
- You can add nodes to scale **almost linearly**.

#### The big rule: design tables around your queries

In SQL, you design tables first, then write any query you like.

In Cassandra, you list your **queries first**, then create **one table per query**.

**Example:**

- Query 1: "messages of a user, newest first" → table `messages_by_user`
- Query 2: "messages in a chat room" → table `messages_by_room`

The same message is **stored twice**, once in each table. Duplication is normal here.

#### Where it fits well

| Use case | Why |
|---|---|
| **Chat message history** | Huge write volume, read by conversation, newest first |
| **Activity feeds and event logs** | Append-heavy, read by user and time |
| **IoT and sensor data** | Millions of writes per second |
| **Always-on global systems** | Multi-region, no single point of failure |

#### Where it does not fit

- **Ad-hoc queries** and filters you didn't plan for (it refuses or runs very slowly).
- **Joins** (none).
- **Strong consistency and complex transactions** (it favours availability and speed).
- **Frequent updates and deletes** of the same rows (can create extra work called tombstones).
- **Small data.** The operational effort is not worth it.

#### Common trap: hot partitions

If one partition key gets too much traffic or grows too large (for example, `user_id` of a celebrity), one node is overloaded.

**Fix:** split the key, such as `(user_id, month)`, so data spreads across more partitions.

### Document vs wide-column

|   | Document (MongoDB) | Wide-column (Cassandra) |
|---|---|---|
| Shape | Nested JSON documents | Partitioned, sorted rows |
| Queries | Flexible, can filter on many fields | Must match the planned partition and sort |
| Writes | Good | Excellent, built for heavy writes |
| Scale | Scales out, but has a leader per shard | Scales out, with no leader at all |
| Joins | Limited | None |
| Best for | Varied, nested, read-as-a-whole data | Massive write-heavy, time-ordered data |

### Before/after: how an answer sounds

**Before**

> "We'll use MongoDB for chat messages because it's NoSQL and scales."

**After**

> "Chat history is write-heavy, grows without limit, and is always read by conversation, newest first. That fits a wide-column store like Cassandra, with the conversation ID as the partition key and the timestamp as the clustering key. For the product catalog, where items have varied attributes and are read whole, a document store fits better."

### Remember this

- **Document store** = JSON documents, flexible schema, one read gets everything. Watch the embed vs reference choice.
- **Wide-column store** = partitioned, sorted rows, built for massive writes. **Design one table per query.**
- Neither handles **joins** well, so plan your access patterns first.

### Quick self-check

You are storing **IoT sensor readings**: millions of writes per second, always read by device and time range. Document store or wide-column?

*(Answer: **Wide-column** (like Cassandra). The write volume is huge, and the access pattern is fixed: partition by device, sort by time.)*

## Concept 1 (Part 3 of 3): Graph and Time-Series Databases

### The idea in one line

- **Graph database:** stores **things and the relationships between them**, so following connections is fast.
- **Time-series database:** stores **measurements that arrive with a timestamp**, so writing and querying by time is fast.

### Part A: Graph databases (Neo4j)

#### The problem they solve

Imagine a social network and you ask: **"Who are the friends of my friends who also like cricket?"**

**In SQL, this needs joins on joins:**

```
SELECT DISTINCT f2.friend_id
FROM friendships f1
JOIN friendships f2 ON f1.friend_id = f2.user_id
JOIN likes l ON l.user_id = f2.friend_id
WHERE f1.user_id = 42 AND l.topic = 'cricket';
```

Each extra hop ("friends of friends of friends") adds another join, and the query **slows down sharply** as the data grows.

#### How a graph database stores data

Two building blocks:

- **Nodes** = the things (people, products, accounts)
- **Edges** = the relationships (FRIEND_OF, BOUGHT, FOLLOWS)

```
(Ravi) --FRIEND_OF--> (Asha) --LIKES--> (Cricket)
(Ravi) --BOUGHT-----> (Shoes)
```

Each node holds **direct pointers** to its neighbours. Following a relationship is just **jumping along a pointer**, not searching a big table.

#### The same question in a graph query (Cypher)

```
MATCH (me:User {id: 42})-[:FRIEND_OF]->()-[:FRIEND_OF]->(fof)
      -[:LIKES]->(:Topic {name: 'cricket'})
RETURN DISTINCT fof
```

It reads almost like the sentence you'd say out loud.

#### Why it is fast for connections

- The work depends on **how many connections you walk**, not on the **total size** of the data.
- Going 3 or 4 hops deep stays fast, while SQL joins would crawl.

#### Where it fits well

| Use case | Why |
|---|---|
| **Social networks** | Friends, followers, "people you may know" |
| **Recommendations** | "People who bought this also bought..." |
| **Fraud detection** | Find rings of accounts sharing a device or address |
| **Knowledge graphs** | Connected facts (people, places, events) |
| **Network and dependency maps** | Which services depend on which |
| **Shortest path or routing** | Find the closest connection between two nodes |

#### Where it does not fit

- **Simple lookups or plain records.** A normal database does this better and cheaper.
- **Heavy aggregation and reports** (sums, averages across everything).
- **Huge scale across many machines.** Splitting a graph across nodes is hard, because relationships cross partitions.
- **Small teams without the skills.** It adds another system to run.

**Rule:** use a graph database only when **relationships are the main question**, not just a side detail.

### Part B: Time-series databases (InfluxDB, Prometheus, TimescaleDB)

#### The shape of the data

Each record is a **measurement with a timestamp**, and new data **keeps arriving**:

```
time                 server    cpu_usage
2026-10-09 10:00:00  web-1     42.5
2026-10-09 10:00:10  web-1     44.1
2026-10-09 10:00:10  web-2     31.0
```

Examples: server metrics, stock prices, sensor readings, app events.

#### What is special about this data

- Almost always **append-only** (you rarely change old points).
- Read **by time range** ("last 15 minutes").
- Often **aggregated** ("average CPU per minute for the last day").
- **Old data matters less.** Last week at full detail is useful, last year only as a summary.

#### What these databases do for you

| Feature | What it means |
|---|---|
| **Fast ingestion** | Handles hundreds of thousands of points per second |
| **Time-based partitioning** | Data is split by time chunks, so recent queries touch only recent chunks |
| **Compression** | Timestamps and similar values compress very well |
| **Downsampling** | Roll up old data (per-second data becomes hourly averages) |
| **Retention rules** | Automatically delete data older than 30 or 90 days |
| **Time functions** | Built-in "average per 5 minutes", "rate of change" |

#### Example query (InfluxDB-style)

```
SELECT MEAN(cpu_usage)
FROM server_metrics
WHERE time > now() - 1h
GROUP BY time(5m), server
```

#### Where it fits well

| Use case | Why |
|---|---|
| **Monitoring and metrics** (Prometheus, Grafana) | The classic fit |
| **IoT and sensor data** | Constant timestamped writes |
| **Financial tick data** | Time-ordered, huge volume |
| **Application and user activity analytics** | Time-based trends |

#### Where it does not fit

- **General business data** (users, orders, products).
- **Frequent updates to old records.**
- **Rich relationships and joins.**

### All five families side by side

| Family | Shape | Best at | Weak at | Example use |
|---|---|---|---|---|
| **Key-value** | Key → value | Lookup by key, speed | Search, joins | Sessions, cache, carts |
| **Document** | JSON documents | Varied, nested data read as a whole | Many-to-many joins | Catalogs, profiles |
| **Wide-column** | Partitioned sorted rows | Massive writes, time-ordered data | Ad-hoc queries | Chat history, event logs |
| **Graph** | Nodes and edges | Relationships and multi-hop queries | Bulk aggregation, scale-out | Social graph, fraud, recommendations |
| **Time-series** | Timestamped points | Ingestion, time-range queries, rollups | General-purpose data | Metrics, IoT |

### Quick picker: "what is my main question?"

| If the main question is... | Think... |
|---|---|
| "Give me the value for this key, fast." | Key-value |
| "Give me this whole thing in one read." | Document |
| "Absorb huge writes, read by key and time." | Wide-column |
| "How are these things connected?" | Graph |
| "How did this number change over time?" | Time-series |
| "Strong rules, joins, transactions." | SQL (still the default) |

### Before/after: how an answer sounds

**Before**

> "We'll use MongoDB for everything because it's flexible."

**After**

> "Orders and payments stay in a relational database for transactions. Sessions go in Redis. The 'people you may know' feature depends on multi-hop relationships, so a graph database fits there. Service metrics go to a time-series database, such as Prometheus."

### Remember this

- **Graph** = nodes and edges, great for multi-hop relationship questions.
- **Time-series** = timestamped, append-only data with rollups and retention.
- Each family is **strong at one access pattern** and **weak elsewhere**.
- Pick by the **main question you need to answer**, not by hype.

### Quick self-check

You want to detect **fraud rings**, groups of accounts that share the same phone number, device, or address. Which family fits best?

*(Answer: **Graph.** The question is about connections between accounts, and following shared links several hops deep is exactly what graph databases do well.)*

### Concept 1 recap: The NoSQL Families (all 3 parts)

| Part | Key point |
|---|---|
| 1. Why NoSQL, key-value | Different trade-offs, not "better." Key-value = fast dictionary for known keys |
| 2. Document and wide-column | Document = whole record in one read. Wide-column = massive writes, one table per query |
| 3. Graph and time-series | Graph = relationships. Time-series = timestamped data with rollups |

## Concept 2 (Part 1 of 2): The CAP Theorem

### The idea in one line

When data is copied across several machines and the **network between them breaks**, you must choose: **stay correct (Consistency)** or **stay responsive (Availability)**. You can't have both during the break.

### Simple example: one balance, two copies

A bank keeps your balance on two servers, **Node A (Mumbai)** and **Node B (Delhi)**, so one failure doesn't lose data.

```
Client → Node A (Mumbai) ←— network —→ Node B (Delhi)
         balance = 1000                balance = 1000
```

Normally, any change on A is quickly copied to B, and everyone is happy.

### The 3 letters

#### C: Consistency

Every read returns the **latest write**, whichever node you ask. All nodes look like **one single copy** of the data.

#### A: Availability

Every request to a **working** node gets a **real answer** (not an error or a timeout), even if the answer might not be the latest.

#### P: Partition tolerance

The system **keeps working** even when the network between nodes **drops or delays messages**, so the nodes can't talk to each other.

### What goes wrong: a partition

The link between Mumbai and Delhi breaks. Both nodes are alive, but **can't hear each other**.

```
Client 1 → Node A (Mumbai)   ✂ broken link ✂   Node B (Delhi) ← Client 2
```

Now this happens:

1. Client 1 withdraws ₹100 on **Node A**. A now says **900**.
2. A tries to tell B, but **the link is broken**. B still says **1000**.
3. Client 2 asks **Node B** for the balance.

**B must choose:**

| Choice | What B does | Result |
|---|---|---|
| **Consistency first (CP)** | Refuses to answer (error or wait) because it can't be sure it's up to date | Correct, but **unavailable** |
| **Availability first (AP)** | Answers with **1000** (its old copy) | Always responds, but **stale** |

There's **no third option** where B is both always answering and always correct, because it can't know what happened on A.

### Why "P" is not really a choice

People say "pick 2 out of 3," but that is misleading.

- In a distributed system, **network failures will happen**: cables break, switches fail, data centers lose links.
- So you **can't opt out of partitions**. You must tolerate them.
- The real choice is: **when a partition happens, do you pick C or A?**

**Simple way to remember:** CAP isn't a menu of 3. It's a **forced choice between C and A**, at the moment the network breaks.

### CP vs AP systems

|   | CP (consistency first) | AP (availability first) |
|---|---|---|
| During a partition | Some requests are **rejected or wait** | Every node **keeps answering**, maybe with stale data |
| After it heals | Nothing to repair | Copies must be **reconciled** (merged) |
| Leans this way | ZooKeeper, etcd, HBase, MongoDB (with majority reads and writes) | Cassandra, DynamoDB (default reads), CouchDB, Riak |

**Note:** many databases are **tunable**. Cassandra and DynamoDB can behave more like CP if you ask for stronger consistency per request. So treat these labels as **tendencies**, not fixed boxes.

### How to choose

| Choose** CP **when wrong data is worse than no data | Choose** AP **when no answer is worse than slightly old data |
|---|---|
| Bank balances and money transfers | Social media likes and view counts |
| Inventory for the last item | News feeds and timelines |
| Seat or ticket booking | Product recommendations |
| Locks and leader election | Shopping cart contents |
| Unique usernames | Search results, profile photos |

**Ask yourself:** "If a user sees stale data for a few seconds, what's the damage?"

- Tiny (an old like count) → **AP**.
- Serious (double spending, double booking) → **CP**.

### Before/after: how an answer sounds

**Before**

> "We'll use Cassandra because it's AP and scales."

**After**

> "For the feed and like counts, a brief stale view is fine, so I'd favour availability with an AP store like Cassandra. For the payments ledger, a wrong balance is unacceptable, so that stays on a strongly consistent store and rejects requests during a partition."

### Remember this

- **CAP:** during a network partition, choose **Consistency or Availability**.
- **Partitions are unavoidable** in distributed systems, so P is not optional.
- **CP** = correct but may refuse. **AP** = always answers but may be stale.
- Decide by asking **how bad stale data would be** for that feature.

### Quick self-check

During a network partition, a **ticket booking** system must decide whether to keep selling seats from both sides. Should it be CP or AP, and why?

*(Answer: **CP.** If both sides keep selling, the same seat can be sold twice. It is better to reject or delay some requests than to double-book.)*

## Concept 2 (Part 2 of 2): PACELC and the Common CAP Myths

### The idea in one line

CAP only talks about what happens **during a network partition**. PACELC adds the missing part: **what you trade off the rest of the time**, when everything is healthy.

### Why CAP alone isn't enough

- Partitions are **rare**. Most of the day, your system is running normally.
- But even then, you still face a choice every time you copy data between nodes:
    - **Wait** for the copies to confirm (correct, but **slower**).
    - **Answer fast** and copy in the background (quick, but copies may be **briefly stale**).

CAP says nothing about this everyday trade-off. PACELC does.

### How to read PACELC

> If there is a **P**artition, choose **A**vailability or **C**onsistency.

> **E**lse (normal operation), choose **L**atency or **C**onsistency.

```
PAC  →  during a Partition: Availability or Consistency?
ELC  →  Else (no partition): Latency or Consistency?
```

### Simple example: writing to two data centers

Your data lives in **Mumbai** (main) and is copied to **Delhi**. A user saves a profile change in Mumbai.

**Option 1: Synchronous copy (consistency first)**

```
Write in Mumbai → wait for Delhi to confirm → reply "done"
```

- Delhi always has the latest data.
- But the user waits for a **Mumbai to Delhi round trip** (tens of milliseconds more).

**Option 2: Asynchronous copy (latency first)**

```
Write in Mumbai → reply "done" immediately
                → copy to Delhi in the background
```

- Very fast reply.
- But for a short time, **Delhi has old data**. A read from Delhi may be stale.

No network failure is involved at all, and you still have to choose. That is the **ELC** part.

### Real-life example: Cassandra consistency levels

| Setting | What it does | Trade-off |
|---|---|---|
| `ONE` | Reply after **one** replica confirms | Fastest, may read stale data |
| `QUORUM` | Reply after a **majority** confirm | Slower, much stronger consistency |
| `ALL` | Reply after **every** replica confirms | Slowest, strongest, and fails if any replica is down |

You can pick the level **per query**, so the same database can lean either way.

### How databases classify

| Label | Meaning | Typical examples |
|---|---|---|
| **PA/EL** | Available in a partition, fast otherwise | Cassandra, DynamoDB (default), Riak |
| **PC/EC** | Consistent in a partition, consistent otherwise (pays in latency) | Google Spanner, HBase, VoltDB |
| **PA/EC** | Available in a partition, consistent otherwise | MongoDB (in its default setup) |

These are **tendencies**. Most modern databases let you tune them with settings, so don't treat the labels as fixed.

### The 6 common CAP myths

**Myth 1: "Pick any 2 out of 3."**

Partitions will happen, so P is not optional. The real choice is **C or A during a partition**.

**Myth 2: "A database is either CP or AP, forever."**

Many are **tunable**, even **per request**. The same store can behave both ways.

**Myth 3: "CAP's C is the same as ACID's C."**

They are different.

- **ACID consistency:** your rules and constraints always hold (balance never negative).
- **CAP consistency:** every read sees the **latest write**, as if there were one copy.

**Myth 4: "CAP availability means 99.99% uptime."**

In CAP, availability means **every working node answers every request**. It is not the same as an SLA percentage.

**Myth 5: "SQL is CP and NoSQL is AP."**

Not that simple. A single-node SQL database has no partition problem at all. Distributed SQL systems (Spanner, CockroachDB) are consistency-first. Some NoSQL stores are CP.

**Myth 6: "CAP describes how the system behaves all the time."**

It only describes behaviour **during a partition**. For normal operation, use **PACELC**.

### A useful extra: slow networks count as partitions

If a message takes so long that your timeout fires, the node **can't tell** the difference between "the other side is dead" and "the network is slow." So timeouts and long delays force the same C vs A decision.

### Before/after: how an answer sounds

**Before**

> "Cassandra is AP, so it's always available."

**After**

> "During a partition, Cassandra favours availability. In normal operation I can still tune the trade-off per query: `ONE` for low latency on non-critical reads, and `QUORUM` where fresher data matters. For the payments ledger, I'd use a store that favours consistency, accepting higher latency."

### Remember this

- **CAP = behaviour during a partition. PACELC = adds the everyday latency vs consistency trade-off.**
- **Else, Latency or Consistency:** waiting for replicas is safer but slower.
- Most systems are **tunable**, so avoid labelling a database as simply "CP" or "AP."
- **CAP's C is not ACID's C.**

### Quick self-check

A system copies every write to a second region and waits for confirmation before replying, so reads are always up to date. There is no network failure. What does this cost?

*(Answer: **Higher latency.** Each write waits for a cross-region round trip. In PACELC terms, it chose Consistency over Latency in the "Else" case.)*

### Concept 2 recap: CAP and PACELC (both parts)

| Part | Key point |
|---|---|
| 1. CAP | During a partition you must choose consistency or availability. P isn't optional |
| 2. PACELC and myths | Without a partition, you still trade latency for consistency. Most systems are tunable |

## Concept 3 (Part 1 of 2): Consistency Models, Strong and Eventual

### The idea in one line

A **consistency model** is a **promise about what a reader will see** after someone writes data, when that data has **several copies**.

### The setup

Your data lives on 3 copies (replicas). A write goes to one copy first, then spreads to the others. That spreading takes a little time, called **replication lag**.

```
Write → Node A  ──(copying, takes a few ms)──→  Node B, Node C
```

If someone reads from Node B **during that gap**, what should they see? The old value or the new one? Each consistency model gives a different answer.

### Model 1: Strong consistency

#### The promise

Once a write is **finished**, **every read, from any node, sees it**. The system behaves as if there were **only one copy**.

#### Example: a bank balance

```
You withdraw ₹100 → balance becomes 900 → the write is confirmed
Anyone reading the balance, anywhere, now sees 900. Never 1000.
```

#### How it is done

- Read from the **leader** only, or
- Wait until a **majority (quorum)** of replicas confirm the write, and read from a majority too.

**Quorum rule:** with N copies, if writes wait for **W** nodes and reads ask **R** nodes, and **R + W > N**, the read and write groups always overlap, so a read always meets at least one up-to-date copy.

Example: N = 3, W = 2, R = 2. Since 2 + 2 > 3, it works.

#### The cost

- **Slower**, because writes wait for confirmation from other nodes.
- **Less available** during a network partition (it may refuse requests rather than risk wrong answers).
- Harder to spread across far-apart regions, since every write pays a cross-region round trip.

#### Where it fits

- Bank balances and payments
- Inventory for the last item, seat booking
- Unique usernames, locks, leader election
- Configuration that all servers must agree on

#### Examples

Single-node SQL, Google Spanner, etcd, ZooKeeper, DynamoDB (strongly consistent reads), Cassandra at `QUORUM`.

### Model 2: Eventual consistency

#### The promise

If **no new writes** happen, **all copies will eventually become the same**. In between, a reader might see **old data**.

It says nothing about how long it takes. In practice, it is usually **milliseconds to a few seconds**.

#### Example: a like count

```
Time 0:   You press Like. Node A says 101.
Time 1ms: User on Node B still sees 100.   ← stale, but nobody is hurt
Time 5ms: Node B catches up, and says 101.
```

#### Everyday examples

- **Social media:** likes, view counts, follower counts, feeds
- **DNS:** a changed address takes time to reach every resolver
- **Shopping cart** across devices
- **Product reviews and ratings**

#### The benefits

- **Fast:** reply right after one node writes, with no waiting.
- **Highly available:** works even when some nodes can't talk to each other.
- **Scales easily** across regions.

#### The cost: stale reads

A user can read data that is slightly out of date. For many features, that is fine. For some, it is not.

#### The harder cost: conflicts

What if **two nodes accept different writes to the same item** at the same time, during a partition or lag?

**Example:** two devices edit the same cart.

```
Phone adds "Shoes"       → Node A:  [Shoes]
Laptop adds "Cap"        → Node B:  [Cap]
Nodes sync later → which one wins?
```

The system needs a **conflict resolution** rule.

| Strategy | How it works | Risk |
|---|---|---|
| **Last write wins (LWW)** | The newest timestamp survives | **Silently loses** the other change (and clocks can be wrong) |
| **Merge** | Combine both (cart becomes [Shoes, Cap]) | Needs a sensible merge rule per data type |
| **CRDTs** | Data types designed so merges always work (counters, sets) | Limited to certain data shapes |
| **Versioning (vector clocks)** | Detect that both changed, then ask the app or the user to resolve | More complex to build |

**Rule:** if you pick eventual consistency, decide **up front** how conflicts will be resolved.

### Strong vs eventual side by side

|   | Strong | Eventual |
|---|---|---|
| Reads see | Always the latest write | Maybe an older value for a short time |
| Speed | Slower | Faster |
| Availability in a partition | Lower | Higher |
| Conflicts | Avoided | Must be resolved |
| Scales across regions | Harder | Easier |
| Best for | Money, inventory, locks | Likes, feeds, counters, carts |

### In code: choosing per request

Many databases let you choose **for each read**. Example with DynamoDB:

**Before (default, eventually consistent, faster and cheaper):**

```
GetItemRequest.builder()
    .tableName("accounts")
    .key(key)
    .build();
```

**After (strongly consistent for this read only):**

```
GetItemRequest.builder()
    .tableName("accounts")
    .key(key)
    .consistentRead(true)
    .build();
```

So one system can use **strong reads for the balance** and **eventual reads for the profile photo**.

### Before/after: how an answer sounds

**Before**

> "We'll use an eventually consistent database because it scales."

**After**

> "Likes and feed data can be eventually consistent, since a few seconds of staleness is harmless and it gives us speed and availability. The payment balance needs strong consistency, so those reads go to the leader, or use quorum reads. For the cart, we'll merge items from different devices rather than use last-write-wins, so no item is silently lost."

### Remember this

- **Strong** = every read sees the latest write. Safe, but slower and less available.
- **Eventual** = copies catch up over time. Fast and available, but reads can be stale.
- Eventual consistency needs a **conflict resolution** plan (merge, not just last-write-wins, when data matters).
- Pick **per feature**, and even **per read**, depending on how bad stale data would be.

### Quick self-check

Two devices edit the same note at the same moment, and the system keeps only the one with the newest timestamp. What's the risk, and what would you consider instead?

*(Answer: **Last write wins silently loses** the other device's edit. Consider **merging** the changes, or detecting the conflict with versions and letting the app or user resolve it.)*

## Concept 3 (Part 2 of 2): Read-Your-Writes and Causal Consistency

### The idea in one line

Strong consistency is safe but slow, and eventual consistency is fast but can confuse users. These two **in-between models** give just enough guarantees to fix the most annoying problems, at a much lower cost than going fully strong.

### Model 3: Read-your-writes consistency

#### The promise

After **you** write something, **you always see your own write**. Other people may still see the old value for a short time.

#### The problem it solves

```
You post a comment      → written to the leader (Node A)
You refresh the page    → read goes to a replica (Node B),
                          which hasn't caught up
Your comment is missing!
```

You think your post failed, so you post it again. The data wasn't lost, only late.

This is the most common complaint with eventual consistency, because it feels like a **bug** to the user.

#### How to do it

| Technique | How it works |
|---|---|
| **Read from the leader after a write** | For a short window (say 5 to 10 seconds) after a user writes, send that user's reads to the leader |
| **Read your own data from the leader** | Anything the user owns (their profile, their posts) goes to the leader. Other people's data comes from replicas |
| **Version token** | The write returns a version or timestamp. The client sends it on later reads, and a replica answers only if it has caught up to that version |
| **Sticky routing** | Send the user to the same replica, which receives their writes first |

**Before (always read from a replica):**

```
saveComment(comment);             // goes to the leader
return replicaRepo.findComments(); // may not include it yet
```

**After (recent writers read from the leader):**

```
saveComment(comment);
markRecentWrite(userId);          // remember for ~10 seconds

if (hasRecentWrite(userId)) {
    return leaderRepo.findComments();
}
return replicaRepo.findComments();
```

#### Watch out

- It covers **your own** writes only. Your friend may still not see the comment for a moment, and that is usually fine.
- If you use several devices, the guarantee should follow **the user**, not just one device.

### A close cousin: Monotonic reads

**Promise:** you never see data **go backwards in time**.

**Problem:**

```
Read 1 → Replica B (up to date): you see 3 comments
Read 2 → Replica C (lagging):    you see 2 comments
                                 ← a comment vanished!
```

**Fix:** keep a user on **the same replica**, or track the version they have already seen.

### Model 4: Causal consistency

#### The promise

If one event **caused** another, everyone sees them **in that order**. Events that are **unrelated** can appear in any order.

#### The problem it solves

A comment thread:

```
Asha:  "Where are you?"            (event 1)
Ravi:  "I'm at home"               (event 2, a reply to event 1)
```

On a system with only eventual consistency, a reader's replica might receive the reply first:

```
Ravi:  "I'm at home"
Asha:  "Where are you?"
```

The conversation makes no sense. The reply **depended on** the question, so the question must appear first.

#### Cause and effect, or not?

| Events | Related? | Order matters? |
|---|---|---|
| A question and its reply | Yes (the reply was caused by the question) | **Yes**, question first |
| A comment and a like on that comment | Yes | **Yes**, comment first |
| Asha's post and Meera's unrelated post | No | No, any order is fine |

#### How it works (simple idea)

Each write carries a note of **what it depends on**.

- A replica **holds back** an event until the events it depends on have arrived.
- Tools used: **version vectors**, **vector clocks**, or **hybrid logical clocks**.

#### Why it is useful

- It gives users a **sensible story**, with no replies before questions.
- It is **cheaper than strong consistency**, because unrelated events need no coordination. Only related ones are ordered.
- It keeps good **availability** and low latency.

#### Where it fits

- Comment threads and chat messages
- Collaborative apps
- Social feeds (a reply never shows without its parent)
- Any workflow where "B happened because of A"

#### Examples

MongoDB offers causally consistent sessions, and some systems like COPS and CockroachDB-style hybrid clocks use similar ideas.

### The four models together

```
Weakest, fastest ────────────────────────────── Strongest, slowest
Eventual → Read-your-writes → Causal → Strong
```

| Model | The promise | Example it fixes | Cost |
|---|---|---|---|
| **Eventual** | Copies agree "someday" | Nothing, just fast | Lowest |
| **Read-your-writes** | You see your own writes | My comment disappears after posting | Low |
| **Causal** | Cause comes before effect | Reply appears before the question | Medium |
| **Strong** | Everyone sees the latest write | Double spending, double booking | Highest |

Each step to the right **adds a guarantee** and **adds cost** (more waiting, less availability).

### How to choose per feature

| Feature | Model | Why |
|---|---|---|
| Like count, view count | Eventual | Slightly old numbers harm nobody |
| "My profile" page after editing | Read-your-writes | The user must see their own change |
| Comment and reply threads, chat | Causal | Replies must follow their questions |
| Account balance, payments | Strong | Wrong data causes real loss |
| Last-seat booking, inventory | Strong | No double selling |
| Unique username check | Strong | Two people can't hold the same name |

**Rule of thumb:** use the **weakest model that still gives users a sensible experience**. Stronger guarantees cost speed and availability.

### Before/after: how an answer sounds

**Before**

> "Replicas can be a bit behind, but that's just how it works."

**After**

> "The feed reads from replicas with eventual consistency, but users always read their own posts from the leader for a short window, so a new post never seems to vanish. Comment threads need causal ordering so replies never appear before their parent. Payments use strong consistency."

### Remember this

- **Read-your-writes:** you always see your own changes.
- **Monotonic reads:** you never see data go backwards.
- **Causal:** causes appear before effects.
- Choose the **weakest model that keeps the user experience sensible**, and use strong consistency only where wrong data hurts.

### Quick self-check

A user updates their profile photo, refreshes the page, and sees the **old photo** because the read hit a lagging replica. Which guarantee fixes this, and how?

*(Answer: **Read-your-writes.** For a short time after the update, send that user's reads to the leader, or use a version token so a replica answers only when it has caught up.)*

### Concept 3 recap: Consistency Models (both parts)

| Part | Key point |
|---|---|
| 1. Strong and eventual | Strong = always the latest, but slower. Eventual = fast and available, but stale reads and conflicts to handle |
| 2. Read-your-writes and causal | In-between guarantees: see your own writes, and cause before effect |

## Concept 4: SQL vs NoSQL, a Decision Checklist

### The idea in one line

Don't pick a database because it is popular. Pick it by **what your data looks like and how you read and write it**.

### First, the honest default

> **Start with a relational (SQL) database unless you have a clear reason not to.**

Why:

- Strong transactions (ACID), joins, and flexible queries.
- Your access patterns will **change**, and SQL handles unplanned queries well.
- Mature tools, and most engineers know it.
- Modern SQL (PostgreSQL, MySQL) handles **millions of rows and thousands of requests per second** on a single well-tuned machine, with replicas for reads.

Most apps never outgrow a well-run SQL database. Choose NoSQL when SQL **can't meet a specific need**, not just because "it scales."

### Side by side

|   | SQL (relational) | NoSQL |
|---|---|---|
| Data shape | Tables, rows, fixed schema | Key-value, documents, wide-column, graph, time-series |
| Relationships | Joins, foreign keys | Few or none, so data is often copied (denormalised) |
| Queries | Flexible, any filter or join | Limited to the planned access patterns |
| Transactions | Strong ACID across many rows and tables | Often limited to one record, or weaker |
| Consistency | Strong by default | Often tunable, eventual by default in many |
| Scaling | Vertical first, then replicas, then sharding (harder) | Built to scale out horizontally |
| Schema changes | Migrations needed | Flexible per record |
| Best for | Correctness, relationships, varied queries | Huge scale, specific patterns, flexible data |

### The decision checklist

Answer these questions in order.

#### 1. Do I need strong transactions across several records?

Money transfers, orders with inventory, bookings.

- **Yes** → **SQL** (or a distributed SQL database).

#### 2. Is my data highly relational, with many joins?

Customers, orders, items, products, payments, all linked.

- **Yes** → **SQL**.

#### 3. Do I know all my queries upfront, or will they change a lot?

- **Change often, or exploring and reporting** → **SQL**.
- **Fixed and predictable** (always "get X by key") → NoSQL is possible.

#### 4. How big is the scale, really?

Be honest with numbers (Day 1 estimation):

| Scale | Usually fine with |
|---|---|
| Up to a few thousand writes/sec, up to a few TB | Single SQL database plus read replicas |
| Tens of thousands of writes/sec, or tens of TB, growing fast | Sharded SQL or a NoSQL store |
| Hundreds of thousands of writes/sec, or global multi-region writes | NoSQL (Cassandra, DynamoDB) or distributed SQL |

- **Small or medium** → **SQL**.
- **Truly huge writes or data** → consider **NoSQL**.

#### 5. Is the data shape flexible or varied?

Product catalogs where each type has different attributes, or content with nested structure.

- **Yes** → **Document store**, or SQL with a JSON column.

#### 6. Is it one dominant simple access pattern?

- "Get by key, very fast" → **Key-value**.
- "Append timestamped data, read by time range" → **Time-series or wide-column**.
- "Walk relationships many hops deep" → **Graph**.

#### 7. How bad is stale data?

- **Serious damage** (money, stock) → strong consistency (**SQL** or a CP store).
- **Harmless for seconds** (likes, feeds) → eventual consistency is fine (**AP NoSQL**).

#### 8. Can the team run it?

A new database means new skills, monitoring, backups, and on-call.

- A small team should **prefer fewer systems** and the technology they know.

### Quick decision table

| If you need... | Lean toward |
|---|---|
| ACID transactions, joins, reports | **SQL** |
| Fast lookup by one key, caching, sessions | **Key-value (Redis, DynamoDB)** |
| Varied, nested records read as a whole | **Document (MongoDB)** |
| Massive write volume, time-ordered, multi-region | **Wide-column (Cassandra)** |
| Multi-hop relationship queries | **Graph (Neo4j)** |
| Metrics and sensor data | **Time-series (Prometheus, InfluxDB)** |

### Common wrong reasons to choose NoSQL

| Wrong reason | The reality |
|---|---|
| "NoSQL scales, SQL doesn't." | SQL scales a long way. Many large companies run on sharded MySQL or PostgreSQL |
| "We don't want to design a schema." | The schema just moves into your code, and bugs appear later. Flexible is not the same as free |
| "It's faster." | Faster for **one specific access pattern**, but slower or impossible for others |
| "Everyone is using it." | Choose by your access pattern, not by trends |
| "Joins are slow." | Joins are fine with good indexes at normal scale |

### Common wrong reasons to stay on SQL

| Wrong reason | The reality |
|---|---|
| "We always used it." | Real limits exist (huge write volume, global writes, flexible nested data) |
| "One database for everything." | Some workloads (cache, search, metrics) do fit specialised stores better |

### Worked examples

**1. E-commerce orders and payments**

- Transactions, relationships, and reports → **SQL**.

**2. Product catalog with very different attributes (phones, shirts, books)**

- Varied shape, read as a whole → **Document store**, or SQL with a JSON column.

**3. Session store and rate limiter**

- Lookup by key, short-lived, very fast → **Redis**.

**4. Chat history for 100 million users**

- Huge writes, read by conversation and time → **Cassandra**.

**5. "People you may know"**

- Multi-hop relationships → **Graph database**.

**6. Server and application metrics**

- Timestamped, append-only, rolled up → **Time-series database**.

### Before/after: how an answer sounds

**Before**

> "We'll use MongoDB because our data might change and it scales better."

**After**

> "The core data is orders, payments, and inventory. It needs transactions and joins, and the scale is a few thousand writes per second, so PostgreSQL with read replicas is enough. I'd add Redis for sessions and caching, and revisit NoSQL only if the write volume or data shape outgrows the relational setup."

### Remember this

- **Default to SQL**, then switch only for a **clear, named reason**.
- Decide by: **transactions, relationships, query flexibility, scale (with real numbers), data shape, consistency needs, and team skills.**
- NoSQL means **trade-offs**, not "better."
- Say the **access pattern** out loud, because that is what the interviewer wants to hear.

### Quick self-check

A startup is building an expense-tracking app with 50,000 users, with reports, categories, and shared budgets between family members. SQL or NoSQL?

*(Answer: **SQL.** The data is relational, queries and reports will keep changing, and the scale is small. A single PostgreSQL database handles it easily.)*

## Concept 5: Polyglot Persistence

### The idea in one line

**Polyglot persistence** means using **more than one type of database in the same system**, each one chosen for the job it does best.

"Polyglot" means "speaking many languages." Here, your system speaks several database languages.

### Why one database isn't always enough

Different features need different things:

| Feature | What it needs |
|---|---|
| Orders and payments | Transactions and joins |
| Sessions and cache | Sub-millisecond lookups by key |
| Product search | Full-text search, filters, ranking |
| Recommendations | Multi-hop relationships |
| Metrics | Timestamped writes and rollups |

Forcing all of these into one database means some of them run **badly**. Picking the right store for each means every one runs **well**.

### Example: an e-commerce system

```
                  ┌─ PostgreSQL ── orders, payments,
                  │                inventory (source of truth)
                  │
App / Services ───┼─ Redis ─────── sessions, carts, cache
                  │
                  ├─ Elasticsearch  product search
                  │
                  ├─ Neo4j ─────── "customers also bought"
                  │
                  └─ Prometheus ── system metrics
```

| Store | Job | Why this one |
|---|---|---|
| **PostgreSQL** | Orders, payments, inventory | ACID transactions, joins |
| **Redis** | Sessions, carts, caching | Fast key lookups, auto-expiry |
| **Elasticsearch** | Product search | Inverted index, typo tolerance, ranking |
| **Neo4j** | Recommendations | Fast multi-hop relationships |
| **Prometheus** | Metrics | Time-series ingestion and rollups |

### The most important idea: one source of truth

When the same data lives in several stores, **one of them must be the master copy**.

| Role | Meaning | Example |
|---|---|---|
| **Source of truth** | The official, correct copy. All changes go here first | PostgreSQL holds the real product and order data |
| **Derived store** | A copy built from the source, for a specific use | Elasticsearch index, Redis cache, recommendation graph |

**Rules:**

- **Write** to the source of truth first.
- **Derived stores** can be rebuilt from the source if they are lost or wrong.
- **Never** treat a search index or a cache as the only copy of important data.

### How the stores stay in sync

#### Option 1: Dual writes (avoid this)

**Before (risky):**

```
save to PostgreSQL;
save to Elasticsearch;   // what if this fails or the app crashes?
```

One write can succeed while the other fails, and the two stores **disagree** with no easy way to notice. (This is the dual-write problem from Week 2.)

#### Option 2: Events or CDC (the better way)

**After (safe):**

```
App writes to PostgreSQL only
     ↓
Change is published as an event
(outbox pattern or CDC, e.g. Debezium → Kafka)
     ↓
Consumers update Elasticsearch, Redis, and the graph
```

- If a consumer is down, events **wait in Kafka** and are processed later.
- Each consumer can be **replayed** to rebuild its store from scratch.
- The cost: the derived stores are **eventually consistent**, with a small delay.

#### Option 3: Cache-aside (for caches)

```
Read:  check Redis → if missing, read PostgreSQL
       → store in Redis (with a TTL)
Write: update PostgreSQL → delete the cache entry
```

Simple and safe, because the cache holds only a **copy** that can expire.

### The costs of polyglot persistence

More databases means more of everything:

| Cost | What it means |
|---|---|
| **Operations** | Each store needs setup, monitoring, backups, upgrades, and on-call knowledge |
| **Skills** | The team must learn several systems |
| **Consistency** | Copies are delayed or can drift apart |
| **Complexity** | More pipelines, more failure points, harder debugging |
| **Cost** | More servers and licences |
| **Cross-store queries** | You can't join across databases, so answers are stitched together in code |
| **Transactions** | No single transaction across stores, so you need Sagas or outbox patterns |

**Warning:** each database you add is something that can break at 3 a.m. A new store must **earn its place**.

### When to add another database

**Good reasons**

- A real need the current database can't meet (full-text search, caching, multi-hop graph queries).
- Measured performance problems, not guesses.
- The feature is important enough to justify the extra operations.

**Poor reasons**

- "It's trendy."
- "We might need it someday."
- "A blog said Company X uses it."

**Practical path:**

1. Start with **one relational database**.
2. Add **Redis** for caching and sessions when reads get heavy.
3. Add **search** when users need real search.
4. Add **others** only when a clear need appears.

### Middle ground: let one database do more

Modern databases cover a lot, which can avoid adding a new system:

| Need | Try this first |
|---|---|
| Flexible JSON data | PostgreSQL `JSONB` column |
| Basic full-text search | PostgreSQL full-text search |
| Simple time-series | TimescaleDB (a PostgreSQL extension) |
| Simple queue or pub/sub | PostgreSQL `LISTEN/NOTIFY` or a jobs table |
| Light caching | In-process cache (like Caffeine) |

Move to a **dedicated store** only when this stops being enough.

### Before/after: how an answer sounds

**Before**

> "We'll use PostgreSQL for everything, and Redis, Elasticsearch, Neo4j, and Cassandra too, to be safe."

Too many systems with no reason attached.

**After**

> "PostgreSQL is the source of truth for orders and inventory. Redis handles sessions and caching. Search needs full-text queries, so product changes flow through Kafka via CDC into Elasticsearch, which we can rebuild any time. We accept a short delay in search results. I'd add a graph store for recommendations only if SQL queries can't meet our latency target."

### Remember this

- **Polyglot persistence = the right database for each job**, in one system.
- Always name the **source of truth**. Others are **derived** and rebuildable.
- Sync with **events or CDC**, not with dual writes.
- Every extra database adds **operations, skills, and consistency problems**, so it must earn its place.
- **Start simple.** Add stores only for a clear, measured need.

### Quick self-check

Your app writes a new product to PostgreSQL and then to Elasticsearch. The app crashes between the two writes. What goes wrong, and what is a safer design?

*(Answer: The product exists in PostgreSQL but **not** in search, and nothing tells you. Safer: write only to PostgreSQL, and publish the change through the **outbox pattern or CDC** so a consumer updates Elasticsearch, and can retry or replay if it fails.)*

## Day 4 Wrap-up

### Day 4 is complete

You've covered all 5 concepts:

1. The NoSQL families (key-value, document, wide-column, graph, time-series)
2. CAP theorem and PACELC
3. Consistency models (strong, eventual, read-your-writes, causal)
4. SQL vs NoSQL decision checklist
5. Polyglot persistence

### Practice for the rest of today (about 45 min)

- Pick the right database for each of these, and write **one line of justification** based on the access pattern:
1. User profiles
2. A shopping cart
3. Chat history
4. A social graph
5. Metrics
- For a **payments ledger** and a **like counter**, say which consistency model each needs and why.
- Write your one-page notes, one line per concept.

### You're done with Day 4 when

You can defend a database choice by access pattern, not by hype.
