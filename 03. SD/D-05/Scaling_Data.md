# System Design Study Notes

**Day 5: Scaling Data**

## Syllabus for Day 5: Scaling Data

Each day follows the same 2-hour split: 45 min learn, 45 min practice, 30 min notes.

### Topics

- Vertical vs horizontal scaling
- Replication: leader-follower, multi-leader, leaderless, replication lag and its side effects
- Partitioning vs sharding: range, hash, directory-based
- Consistent hashing and virtual nodes
- Hot keys, hot partitions, and rebalancing
- Cross-shard queries and joins, and why they hurt

### Practice

- Shard a users table for 500 million users. Choose the shard key and explain the downside of your choice.
- Draw what happens when a node is added to a consistent-hash ring.

### You're done when

You can explain why a bad shard key can ruin a design.

## Concept 1: Vertical vs Horizontal Scaling

### The idea in one line

- **Vertical scaling (scale up):** make **one machine bigger**.
- **Horizontal scaling (scale out):** **add more machines** and share the work.

### Simple example: a restaurant kitchen

Your restaurant gets busier.

- **Scale up:** buy a bigger stove and hire one super-fast chef.
- **Scale out:** open more stations with more chefs, and split the orders between them.

### Vertical scaling (scale up)

You move to a stronger server: more CPU, more RAM, faster disks.

```
Before:  4 CPU,   16 GB RAM
After:   32 CPU, 256 GB RAM     (same single machine)
```

**Pros**

- **Simplest.** No code changes, and no new design.
- **No distributed problems.** One machine means no network between parts, and transactions and joins just work.
- Great for databases at the start.

**Cons**

- **A hard ceiling.** The biggest machine you can buy has limits.
- **Gets expensive fast.** Doubling the power often costs more than double the price.
- **Single point of failure.** If that one machine dies, everything is down.
- **Downtime to upgrade** (often a restart or a migration).

### Horizontal scaling (scale out)

You add more machines behind a load balancer (or split data across them).

```
Before:   [ Server 1 ]

After:    Load Balancer → [ Server 1 ]
                          [ Server 2 ]
                          [ Server 3 ]
```

**Pros**

- **Almost no ceiling.** Need more? Add more machines.
- **Cheaper hardware.** Many ordinary machines cost less than one giant one.
- **Fault tolerant.** If one machine dies, the others carry on.
- **Scale gradually** and without downtime.

**Cons**

- **More complex.** You now have a distributed system (networks, partial failures, consistency problems).
- **Your app must be designed for it.** State, sessions, and data must be handled carefully.
- **More to operate:** deployment, monitoring, and debugging across many machines.

### Side by side

|   | Vertical (scale up) | Horizontal (scale out) |
|---|---|---|
| How | Bigger machine | More machines |
| Complexity | Low | Higher |
| Upper limit | Yes, hardware limit | Practically none |
| Cost curve | Rises steeply | Rises gradually |
| Failure | Single point of failure | Survives machine loss |
| Downtime to scale | Often some | Usually none |
| Best first step for | Databases, small systems | Web and app servers, large systems |

### It is easy for stateless servers, hard for data

#### Application servers (easy)

Stateless servers keep no user data in memory, so any server can handle any request.

```
Request 1 → Server A ✔
Request 2 → Server C ✔    (any server works)
```

Add servers behind a load balancer, and scaling out is simple.

**Before (stateful, hard to scale out):** the session sits in Server A's memory. If the next request lands on Server B, the user appears logged out.

**After (stateless):** the session is in Redis, so any server can serve any user.

#### Databases (hard)

Data has to live somewhere. If you add machines, you must decide **which machine holds which data**, and **keep copies in sync**. That is what the rest of Day 5 is about:

- **Replication:** copy the same data to several machines (more read capacity, and safety).
- **Sharding/partitioning:** split the data across machines (more write capacity and storage).

### The usual scaling ladder for a database

Don't jump to the hardest option. Go up one step at a time, and only when measurements say you must.

| Step | What you do | Fixes |
|---|---|---|
| 1 | **Tune queries and add indexes** (Day 3) | Slow queries |
| 2 | **Add caching** (Redis) | Heavy repeated reads |
| 3 | **Scale up** the database machine | More CPU, memory, and disk |
| 4 | **Add read replicas** | Too many reads |
| 5 | **Split by feature** (move some tables or services to their own database) | One database doing too much |
| 6 | **Shard** the data | Too many writes or too much data for one machine |

Each step is more complex than the one before. Many systems never need step 6.

### Rule of thumb

> **Scale up first while it is cheap and simple. Scale out when you hit the ceiling, need fault tolerance, or the cost becomes too high.**

For stateless app servers, scale out from the start. For databases, scale up and use replicas first, and shard last.

### Before/after: how an answer sounds

**Before**

> "We'll just add more servers when traffic grows."

**After**

> "App servers are stateless, with sessions in Redis, so we scale them out behind a load balancer. The database starts on a single large primary with read replicas, since scaling up is simpler. We shard only if write volume or data size outgrows one machine, because sharding adds a lot of complexity."

### Remember this

- **Vertical** = bigger machine: simple, but has a ceiling and is a single point of failure.
- **Horizontal** = more machines: scales further and survives failures, but is more complex.
- **App servers:** keep them stateless and scale out.
- **Databases:** tune, cache, scale up, add replicas, and shard **last**.

### Quick self-check

A single database server is at 90% CPU, mostly because of **read queries**. What is a sensible next step before sharding?

*(Answer: Add **read replicas** (and caching) so reads are spread across several machines. Sharding is a much bigger step, and is only needed when writes or data size are the problem.)*

## Concept 2 (Part 1 of 3): Replication and the Leader-Follower Model

### The idea in one line

**Replication** means keeping **copies of the same data on several machines**, so you get more read capacity, survive failures, and serve users from nearby.

### Why replicate?

| Reason | What it gives you |
|---|---|
| **Availability** | If one machine dies, another already has the data and takes over |
| **Read scaling** | Many machines can answer reads, so the load is shared |
| **Lower latency** | Put a copy near users (a replica in Mumbai for Indian users, one in Frankfurt for Europe) |
| **Safety** | A copy survives disk failure or a data center outage |

### Replication is not a backup

- **Replication** copies **every change**, including mistakes. If someone runs `DELETE FROM orders` by accident, the delete is copied to every replica within seconds.
- **A backup** is a separate, point-in-time copy that lets you go back.

You need **both**.

### The most common model: leader-follower

Also called **primary-replica** or **master-slave** (the older name).

- One node is the **leader** (primary). It accepts **all writes**.
- The other nodes are **followers** (replicas). They **copy** the leader's changes and serve **reads**.

```
                 writes
   App  ───────────────────→  Leader
    │                           │
    │                  replication log
    │                    ┌──────┴──────┐
    │                    ↓             ↓
    └── reads ───→  Follower 1     Follower 2
```

### How the copying works

1. A write arrives at the **leader**.
2. The leader saves it and also appends it to a **replication log** (PostgreSQL calls it the WAL, MySQL calls it the binlog).
3. Each follower **reads that log** and applies the same changes **in the same order**.
4. Followers end up with the same data as the leader.

Because every follower applies changes in the **same order**, they stay consistent with each other.

### A simple example: a read-heavy shop

Most apps read far more than they write. A product page might see **100 reads for every 1 write**.

**Before (one database):** 10,000 reads/sec plus 100 writes/sec all hit one machine, and CPU is at 95%.

**After (1 leader + 3 followers):**

- The 100 writes/sec go to the leader.
- The 10,000 reads/sec are split across 3 followers, about 3,300 each.
- The leader is relaxed, and each follower is comfortable.

### What leader-follower gives you

| Benefit | Why |
|---|---|
| **Read scaling** | Add more followers as reads grow |
| **Failover** | If the leader dies, promote a follower to be the new leader |
| **Simple to reason about** | One place accepts writes, so no write conflicts |
| **Safe heavy queries** | Run reports and analytics on a follower, so the leader stays fast |

### What it does NOT give you

| Limit | Meaning |
|---|---|
| **No write scaling** | All writes still go through **one** leader. More followers don't help |
| **No extra storage capacity** | Every follower holds a **full copy** of the data |
| **Stale reads are possible** | Followers can lag slightly behind the leader (Part 2) |
| **Leader is a bottleneck and a risk** | If it fails, writes stop until a new leader is chosen |

So replication solves **read load and availability**. To solve **too many writes or too much data**, you need **sharding** (later today).

### In code: sending reads to followers

**Before (everything hits the leader):**

```
@Transactional
public List<Product> getProducts() {
    return productRepo.findAll();   // goes to the leader
}
```

**After (reads go to a replica):**

```
@Transactional(readOnly = true)
public List<Product> getProducts() {
    return productRepo.findAll();   // routed to a follower
}
```

With a routing data source (or a driver or proxy that understands replicas), `readOnly = true` sends the query to a follower, and normal writes go to the leader.

**Careful:** after a user writes, an immediate read from a follower may not show the change yet. We covered the fix in Day 4 (**read-your-writes**), and we'll look at the cause in Part 2.

### Typical setup

- **1 leader + 2 to 5 followers** is common.
- Followers placed in **different availability zones**, so one zone failing doesn't take out everything.
- Sometimes a **follower in another region**, for disaster recovery or nearby reads.

### Before/after: how an answer sounds

**Before**

> "The database will be replicated, so it's safe and fast."

**After**

> "The database runs as one leader with three followers across availability zones. Writes go to the leader, and read-only queries and reports go to the followers. This spreads the read load and gives us failover. It doesn't scale writes, so if write volume grows past one machine, we'd consider sharding."

### Remember this

- **Replication = copies of the data on several machines.** It is not a backup.
- **Leader-follower:** the leader takes writes, and followers copy the log and serve reads.
- It **scales reads and availability**, but **not writes or storage**.
- Followers can be **slightly behind**, which is the next topic.

### Quick self-check

A database has **100 writes/sec and 10,000 reads/sec** and is overloaded. Will adding more followers fix a problem caused mostly by the **writes**?

*(Answer: **No.** Followers only share the reads. All writes still go to the single leader, so write overload needs a different fix, like sharding.)*

## Concept 2 (Part 2 of 3): Replication Lag, Sync vs Async, and Failover

### The idea in one line

Followers copy the leader's changes **a little later, not instantly**. How you handle that delay decides how **fast**, **safe**, and **correct** your system is.

### Sync vs async replication

When the leader gets a write, it has to decide: **do I wait for followers before telling the user "done"?**

#### Asynchronous replication (the common default)

The leader saves the write, replies **"done" immediately**, and sends the change to followers **in the background**.

```
User → Leader: save order
Leader: saved ✔ → replies "done"            (fast)
Leader → Followers: copy this (in the background)
```

**Pros**

- **Fast writes.** No waiting for other machines.
- Keeps working even if a follower is slow or down.

**Cons**

- Followers can be **behind** (replication lag).
- If the leader **crashes before copying** a change, that change can be **lost**.

#### Synchronous replication

The leader **waits for the follower to confirm** before replying "done."

```
User → Leader: save order
Leader → Follower: copy this → Follower: got it ✔
Leader: replies "done"                      (slower)
```

**Pros**

- The follower **always has the latest data**.
- If the leader dies, **no confirmed write is lost**.

**Cons**

- **Slower writes** (an extra network round trip each time).
- If the follower is slow or down, **writes stall** (or fail).

#### Why not make everyone synchronous?

With 5 followers, waiting for all of them means **one slow machine slows every write**, and **one dead machine can block all writes**.

#### The practical middle: semi-synchronous

**One** follower is synchronous, and the rest are asynchronous.

```
Leader ──sync──→ Follower 1   (must confirm before "done")
       ──async─→ Follower 2
       ──async─→ Follower 3
```

- At least **two machines** always have each confirmed write.
- If the sync follower fails, another one is promoted to be the sync one.
- Used by MySQL (semi-sync), PostgreSQL (synchronous standby), and many managed databases.

### Quick comparison

|   | Async | Sync | Semi-sync |
|---|---|---|---|
| Write speed | Fastest | Slowest | Medium |
| Data loss if leader dies | Possible (recent writes) | None | Very unlikely |
| Affected by slow followers | No | Yes | Only one follower |
| Lag on followers | Yes | None (for the sync one) | Yes, on async ones |
| Typical use | Most read replicas | Critical data | Common production choice |

### Replication lag: what goes wrong

**Replication lag** is the delay between a change on the leader and the same change appearing on a follower. It's usually **milliseconds**, but can grow to **seconds or minutes** under heavy load or a network issue.

#### Problem 1: You don't see your own write

```
You post a comment   → saved on the leader
You refresh the page → read goes to a follower
                       that hasn't received it yet
Your comment is missing!
```

**Fix: read-your-writes** (Day 4). For a short time after a user writes, read **that user's data from the leader**.

#### Problem 2: Time seems to go backwards

```
Read 1 → Follower A (up to date): you see 3 comments
Read 2 → Follower B (behind):     you see 2 comments
```

**Fix: monotonic reads.** Send the same user to the **same follower**.

#### Problem 3: Cause and effect are out of order

A reply appears before the question it answers.

**Fix: causal consistency** (Day 4), or keep related data together on the **same partition**.

#### Problem 4: Wrong decisions on stale data

A stock check reads a follower showing **5 items left**, but the leader has **0**. The user buys the "last" item.

**Fix:** for critical checks (money, inventory), **read from the leader** or use a lock or conditional write.

### Which reads can use a follower?

| Read | Follower OK? | Why |
|---|---|---|
| Product catalog, browse pages | Yes | Slight staleness is harmless |
| Reports and analytics | Yes | Heavy queries stay off the leader |
| Search results, feeds | Yes | Eventual consistency is fine |
| "My profile" right after editing | **Leader** (or read-your-writes) | The user expects to see the change |
| Account balance before a payment | **Leader** | Wrong data causes real loss |
| Stock check before checkout | **Leader** | Overselling risk |

### How to watch for lag

- Monitor **replication lag** as a key metric (seconds behind the leader).
- **Alert** when it passes a threshold (for example, over 5 seconds).
- If lag is too high, **stop sending reads** to that follower until it catches up.
- Typical causes: heavy write bursts, long-running queries on the follower, a slow disk or network.

### Failover: when the leader dies

If the leader crashes, **writes stop** until a follower takes over. This switch is called **failover**.

#### The steps

1. **Detect** that the leader is down (the followers or a monitor stop getting heartbeats for a set time).
2. **Choose** a new leader, usually the follower with the **most up-to-date data**.
3. **Reconfigure** so writes go to the new leader, and the other followers copy from it.
4. When the old leader comes back, it must **rejoin as a follower**, not as a leader.

```
Before:  Leader(A) ← Followers (B, C)
A crashes ✖
After:   Leader(B) ← Follower (C), and A rejoins later as a follower
```

#### What can go wrong

**1. Lost writes (with async replication)**

The old leader had writes the new leader never received. Those changes are **lost**, or must be sorted out by hand.

**2. Split brain**

The old leader is not really dead, just **cut off by the network**. Now **two nodes both think they are the leader** and accept writes, so the data diverges.

- **Fix:** use a **consensus or quorum** (a majority must agree on the leader), and **fence off** the old leader so it can't accept writes.

**3. Wrong timeout**

- **Too short:** a brief network blip triggers an unnecessary failover.
- **Too long:** users suffer a long outage before recovery starts.

**4. Clients still pointing at the old leader**

Use a **proxy, virtual IP, or service discovery** so clients find the new leader automatically.

#### Automatic vs manual failover

|   | Automatic | Manual |
|---|---|---|
| Speed | Seconds | Minutes or more |
| Risk | Can trigger wrongly, or cause split brain | Slower, but a human checks first |
| Common in | Managed databases (RDS, Aurora, Cloud SQL), tools like Patroni | Small or very cautious setups |

### Before/after: how an answer sounds

**Before**

> "If the leader fails, a replica takes over automatically."

**After**

> "I'd use semi-synchronous replication, so at least one follower has every confirmed write and failover doesn't lose acknowledged data. A consensus-based tool elects the new leader and fences the old one to avoid split brain. Reads that need fresh data, like balances and stock checks, go to the leader, and we alert when replication lag passes a few seconds."

### Remember this

- **Async** = fast, but followers lag and recent writes can be lost on a crash.
- **Sync** = safe, but slow and fragile. **Semi-sync** is the practical middle.
- **Replication lag** causes missing own-writes, backwards time, and stale decisions. Route sensitive reads to the **leader**.
- **Failover** needs detection, election, and **fencing** to prevent **split brain**.

### Quick self-check

A user changes their email and immediately sees the **old email** on the next page, because the read hit a lagging follower. What are two ways to fix this?

*(Answer: **Read-your-writes** by reading that user's data from the leader for a short time after a write, or using a **version token** so a follower answers only after it has caught up.)*

## Concept 2 (Part 3 of 3): Multi-Leader and Leaderless Replication

### The idea in one line

Leader-follower has **one** node accepting writes. These two models let **more than one node accept writes**, which helps with multi-region setups and availability, but creates a new problem: **conflicts**.

### Model 2: Multi-leader replication

#### The idea

**Several leaders**, each accepting writes, and each copying its changes to the other leaders (and to its own followers).

```
   Mumbai region                         Frankfurt region
  ┌──────────────┐                      ┌──────────────┐
  │ Leader 1     │ ←── replicate ────→  │ Leader 2     │
  │  + followers │                      │  + followers │
  └──────────────┘                      └──────────────┘
     ↑ Indian users write here            ↑ European users write here
```

#### Why use it

| Benefit | Meaning |
|---|---|
| **Low write latency** | A user in Mumbai writes to the Mumbai leader, with no trip to Europe |
| **Survives a region outage** | If Frankfurt goes down, Mumbai still accepts writes |
| **Tolerates a flaky link between regions** | Each side keeps working, and syncs when the link returns |

#### Where it fits

- **Multi-region apps** where users in each region need fast writes.
- **Offline-capable apps:** a calendar or notes app on your phone is effectively a leader. You edit offline, and it syncs later.
- **Collaborative editing** (several people editing one document).

#### The big problem: write conflicts

Two leaders accept changes to the **same record** at the same time:

```
Mumbai leader:     title = "Plan A"      (10:00:01)
Frankfurt leader:  title = "Plan B"      (10:00:01)

Both replicate to each other → which value wins?
```

With one leader, writes are lined up in one order. With several leaders, **no single order exists**, so conflicts are real.

#### How to deal with conflicts

| Strategy | How it works | Catch |
|---|---|---|
| **Avoid them** | Route all writes for a given record to the **same leader** (for example, a user's data always goes to their home region) | Best option when possible, but breaks if the user travels or the region is down |
| **Last write wins (LWW)** | The newest timestamp survives | **Silently loses** one change, and clocks can be wrong |
| **Merge** | Combine both values (for example, join two edits) | Needs a sensible merge rule |
| **CRDTs** | Data types built so merges always work (counters, sets, text) | Limited to certain shapes |
| **Ask the user or app** | Keep both versions and let someone choose | More work to build |

**Rule:** if you use multi-leader, design the **conflict strategy first**. Avoiding conflicts is far easier than resolving them.

#### Other headaches

- **Auto-increment IDs** can clash (both leaders create ID 101). Use UUIDs or give each leader its own ID range.
- **Unique constraints** (such as one username per person) can't be guaranteed across leaders without extra coordination.
- **Triggers and cascades** may behave differently on each leader.
- **Hard to debug**, because the order of events differs from node to node.

**Many teams avoid multi-leader unless they truly need multi-region writes.**

### Model 3: Leaderless replication

#### The idea

**No leader at all.** Any node can accept reads and writes. This is the style of **Amazon's Dynamo** design, used by **Cassandra** and **Riak**. (DynamoDB was inspired by it, but runs the replication for you.)

#### How a write works

The client (or a coordinator node) sends the write to **all N replicas** and waits for **W** of them to confirm.

```
Client ──write──→ Node 1 ✔
       ──write──→ Node 2 ✔     (W = 2 confirmations → success)
       ──write──→ Node 3 ✖     (down or slow, ignored for now)
```

#### How a read works

The client asks **R replicas** and takes the **newest version** it sees.

```
Client ──read──→ Node 1: version 7
       ──read──→ Node 3: version 6    (stale)
Client uses version 7
```

#### The quorum rule (from Day 4)

With **N** copies, writing to **W** and reading from **R**:

> **R + W > N** means every read overlaps with at least one up-to-date copy.

Example: N = 3, W = 2, R = 2 → 2 + 2 > 3 ✔

| Setting | Effect |
|---|---|
| **W = 1, R = 1** | Fastest, but reads may be stale |
| **W = 2, R = 2 (N = 3)** | Balanced, with strong enough consistency for most needs |
| **W = N** | Writes fail if any node is down |
| **R = N** | Reads fail if any node is down |

You can tune this **per query**.

#### What happens when a node was down?

A node that missed writes comes back **out of date**. Leaderless systems fix this with:

| Mechanism | What it does |
|---|---|
| **Read repair** | When a read finds one replica with an old version, it **writes the newer version back** to it |
| **Hinted handoff** | While a node is down, another node **keeps its writes as a "hint"** and delivers them when it returns |
| **Anti-entropy** | A background process compares replicas (often using Merkle trees) and **fixes differences** |

#### Conflicts

Two clients can write the same key at the same time through different nodes. These systems use **version tracking (such as vector clocks)** or **last write wins** to decide, with the same trade-offs as before.

#### Pros and cons

| Pros | Cons |
|---|---|
| **No failover needed.** There's no leader to lose | **Weaker guarantees.** Stale reads are possible, even with quorums, in edge cases |
| **Very high availability** | **Conflicts** must be handled |
| **Tolerates slow or dead nodes** | Harder to reason about than a single leader |
| **Scales out easily** | No multi-row transactions in most of these systems |

#### Where it fits

- Always-on systems that can't afford failover time
- Huge write volumes (chat history, activity logs, IoT)
- Multi-region data where availability matters more than strict consistency

### The three models together

|   | Leader-follower | Multi-leader | Leaderless |
|---|---|---|---|
| Who accepts writes | One leader | Several leaders | Any node |
| Write conflicts | None | Yes | Yes |
| Failover needed | Yes | Per region | No |
| Consistency | Easiest to keep strong | Hard | Tunable with quorums |
| Write scaling | No | Per region | Yes |
| Complexity | Low | High | Medium |
| Typical use | Most apps (PostgreSQL, MySQL) | Multi-region, offline-first apps | Cassandra, Riak, and Dynamo-style stores |

### How to choose

| Situation | Suggested model |
|---|---|
| A normal app, read-heavy, one region | **Leader-follower** |
| Users in several regions who all need fast writes | **Multi-leader** (and avoid conflicts by routing each user's writes to a home region) |
| Massive write volume and need constant availability | **Leaderless** |
| Strong consistency is critical (money, inventory) | **Leader-follower**, or a consensus-based database |

**Default:** start with **leader-follower**. Move to the others only for a clear need.

### Before/after: how an answer sounds

**Before**

> "We'll use multi-leader so every region can write."

**After**

> "Most of the system uses leader-follower in one region. Users are pinned to a home region, so their writes go to one leader and conflicts don't arise. If we later need active writes in several regions, I'd consider multi-leader, but only with a clear conflict strategy. For the chat history store, a leaderless database like Cassandra with quorum writes gives us high availability and write throughput."

### Remember this

- **Multi-leader:** several writers, great for multi-region and offline use, but **write conflicts** are the cost.
- **Leaderless:** any node writes, with **quorums (R + W > N)**, read repair, and hinted handoff.
- **Avoiding conflicts** beats resolving them.
- **Default to leader-follower**, and pick the others for a specific need.

### Quick self-check

A calendar app lets users edit events on their phone while offline, then syncs when back online. Which replication model does this resemble, and what must you plan for?

*(Answer: **Multi-leader**, since each device accepts writes on its own. Plan for **conflicts**, such as two devices editing the same event, with a merge rule or by asking the user.)*

### Concept 2 recap: Replication (all 3 parts)

| Part | Key point |
|---|---|
| 1. Leader-follower | One leader takes writes, followers copy and serve reads. Scales reads and availability, not writes |
| 2. Lag and failover | Async is fast but lags, and sync is safe but slow. Route sensitive reads to the leader. Failover needs fencing to avoid split brain |
| 3. Multi-leader and leaderless | Several writers help multi-region and availability, but bring conflicts and need quorums |

## Concept 3 (Part 1 of 2): Partitioning vs Sharding, and Range Partitioning

### The idea in one line

**Partitioning** means splitting one big dataset into **smaller pieces**. **Sharding** means spreading those pieces across **different machines**, so no single machine has to hold or handle everything.

### Why we need it

Replication (Concept 2) copies the **same** data to many machines. That helps with reads, but:

- Every machine still holds **all** the data (storage doesn't shrink).
- All **writes** still go through one leader (write capacity doesn't grow).

When one machine can't hold the data or keep up with the writes, you need to **split the data itself**.

```
Replication:  every machine has ALL the data      (copies)
Sharding:     every machine has PART of the data  (pieces)
```

**Simple example:** a library with 10 million books.

- **Replication:** make 3 identical libraries. More readers can be served, but each library still needs room for 10 million books.
- **Sharding:** split the books into 5 libraries by author name, A-E, F-J, K-O, P-T, U-Z. Each has 2 million books, and each handles a fifth of the visitors.

### Partitioning vs sharding: the words

People use them loosely, but there's a useful difference.

| Term | Meaning | Where the pieces live |
|---|---|---|
| **Partitioning** | Splitting a table or dataset into pieces | Often **inside one database server** (for example, a table split by month) |
| **Sharding** | Partitioning where the pieces live on **different servers** | Many machines, each with its own CPU, memory, and disk |

- In **PostgreSQL or MySQL**, "partitioned table" usually means pieces inside one server.
- In **interviews and NoSQL**, people often say "partition" and "shard" to mean the same thing.

**Two directions of splitting:**

| Type | How it splits | Example |
|---|---|---|
| **Horizontal** (what we usually mean) | By **rows**: different rows go to different places | Users 1-1M on shard A, 1M-2M on shard B |
| **Vertical** | By **columns or features**: different tables go to different places | Orders table on one database, users table on another |

Sharding almost always means **horizontal** splitting.

### The most important choice: the shard key

The **shard key** (or partition key) is the column that **decides which shard a row goes to**.

```
Row: user_id = 4021, name = "Ravi"
Shard key = user_id → picks the shard → row is stored there
```

A good shard key spreads data and traffic **evenly**, and lets most queries hit **only one shard**. A bad one ruins the design. We'll come back to this at the end of Part 2.

### Strategy 1: Range-based partitioning

#### The idea

Split the data into **continuous ranges** of the shard key.

```
Shard A: user_id 1          to 1,000,000
Shard B: user_id 1,000,001  to 2,000,000
Shard C: user_id 2,000,001  to 3,000,000
```

To find user 1,500,000, you look at the ranges and go to **Shard B**.

#### More examples of ranges

- **By date:** orders from January on one shard, February on the next. (Very common for logs, events, and time-series.)
- **By name:** customers A-F, G-M, N-S, T-Z.
- **By price or ID bands.**

#### What it does well

**1. Range queries are fast.**

```
SELECT * FROM orders
WHERE created_at BETWEEN '2026-01-01' AND '2026-01-31';
```

All January data sits on **one shard**, so one machine answers the whole query.

**2. Easy to understand and to manage.**

- Simple to see where data lives.
- Dropping old data is easy: **delete the whole January partition** instantly instead of running a huge `DELETE`.

**3. Natural for time-based data and archiving.**

Move old partitions to cheaper storage.

#### The big problem: hot spots

Ranges can be **uneven**, and traffic can pile onto one range.

**Example: partitioning by date.**

```
Jan shard: quiet (old data)
Feb shard: quiet
Oct shard: ALL new writes arrive here right now
```

Every new order has today's date, so **all writes hit the newest shard**, while the others sit idle. You have 12 shards, but only **one is working**.

**Example: partitioning by name.**

Many more people have surnames starting with "S" than with "X", so the S shard is overloaded and the X shard is nearly empty.

**Example: sequential IDs.**

`user_id` always increases, so new users all go to the **last range**. Same hot spot.

#### Ways to reduce hot spots

- Choose ranges of **different sizes** so each holds a similar amount of data or traffic (split the busy ranges into smaller ones).
- **Add a second part to the key**, such as `(sensor_id, timestamp)` instead of just `timestamp`, so writes spread across sensors.
- **Split a hot range** into two when it gets too busy.
- For time-based data, accept the hot "current" partition, but make it **strong** (more resources) and keep older ones on cheaper machines.

### A real example in SQL (PostgreSQL range partitions)

**Before (one big table):**

```
CREATE TABLE orders (
  id          BIGINT,
  created_at  DATE,
  total       NUMERIC
);
```

**After (partitioned by month):**

```
CREATE TABLE orders (
  id          BIGINT,
  created_at  DATE,
  total       NUMERIC
) PARTITION BY RANGE (created_at);

CREATE TABLE orders_2026_09 PARTITION OF orders
  FOR VALUES FROM ('2026-09-01') TO ('2026-10-01');

CREATE TABLE orders_2026_10 PARTITION OF orders
  FOR VALUES FROM ('2026-10-01') TO ('2026-11-01');
```

Now:

- A query for September only touches `orders_2026_09` (this is called **partition pruning**).
- Dropping old data is just `DROP TABLE orders_2026_01`.

### Summary of range partitioning

|   | Range partitioning |
|---|---|
| How it picks | The key's value falls in a range |
| Range queries | **Fast** (one or few shards) |
| Even spread | **Poor** (hot spots are common) |
| Easy to drop old data | **Yes** |
| Best for | Time-based data, logs, archiving, ordered scans |
| Watch out for | Sequential keys and skewed ranges causing a hot shard |

### Before/after: how an answer sounds

**Before**

> "We'll shard the orders table by date."

**After**

> "I'd range-partition orders by month. Reporting queries over a date range hit one partition, and archiving is a simple drop. The catch is that all new writes land on the current month, so I'd keep that partition on stronger hardware, or add a second key part like the region to spread the writes."

### Remember this

- **Replication = copies. Sharding = pieces.**
- **Partitioning** splits data. **Sharding** puts the pieces on **different servers**.
- The **shard key** decides where each row goes, and choosing it well is the key skill.
- **Range partitioning** makes range queries and archiving easy, but is prone to **hot spots**.

### Quick self-check

You range-partition a **logs table by timestamp** and get 10x more write traffic. Why might the extra shards not help much?

*(Answer: All new logs have the **latest timestamp**, so every write lands on the **newest partition**. The older shards stay idle, creating a hot spot.)*

## Concept 3 (Part 2 of 2): Hash-Based and Directory-Based Partitioning, and Choosing a Shard Key

### The idea in one line

Range partitioning keeps neighbours together but creates hot spots. **Hash partitioning** spreads data evenly, and **directory partitioning** lets you place data wherever you want. Then the key question: **which column should be the shard key?**

### Strategy 2: Hash-based partitioning

#### The idea

Run the shard key through a **hash function**, and use the result to pick the shard.

```
shard = hash(user_id) % number_of_shards
```

**Example with 4 shards:**

```
user_id 1001 → hash → 7352 → 7352 % 4 = 0 → Shard 0
user_id 1002 → hash → 9115 → 9115 % 4 = 3 → Shard 3
user_id 1003 → hash → 2880 → 2880 % 4 = 0 → Shard 0
user_id 1004 → hash → 4471 → 4471 % 4 = 3 → Shard 3
```

A good hash function scrambles the keys, so even **sequential IDs land on different shards**.

#### What it does well

**1. Even spread.**

- Data and traffic are spread nearly equally across all shards.
- **Sequential keys no longer cause a hot spot.** New users (1001, 1002, 1003...) go to different shards.

**2. Simple to compute.** Any app server can work out the shard on its own, with no lookup service.

**3. Great for lookups by key.**

```
SELECT * FROM users WHERE user_id = 1002;   -- goes to exactly one shard
```

#### The costs

**1. Range queries get slow.**

Neighbouring keys are scattered on purpose.

```
SELECT * FROM users WHERE user_id BETWEEN 1000 AND 2000;
```

Those users live on **every shard**, so the query must ask **all shards** and merge the results. This is called **scatter-gather**.

**2. Changing the number of shards moves almost everything.**

**Example:** you grow from 4 shards to 5.

```
hash % 4  →  hash % 5
```

For most keys the result changes, so about **80% of the data must move** to a different shard. That is a huge, slow migration. (Consistent hashing, the next concept, fixes this.)

**3. Hot keys are still possible.** Hashing spreads different keys, but one very popular key (a celebrity's ID) still sends all its traffic to one shard.

#### A better variant: hash ranges

Instead of `hash % N`, split the **hash space into ranges**, and give each shard a range.

```
Shard A: hash 0       to 1,000,000
Shard B: hash 1,000,001 to 2,000,000
...
```

- Even spread (because of the hash).
- You can **split one range in two** when a shard gets busy, and move only that part.
- Used by systems like MongoDB (hashed sharding), Cassandra, and DynamoDB.

### Strategy 3: Directory-based partitioning

#### The idea

Keep a **lookup table** (a directory) that says which shard holds which key.

```
Directory:
  tenant "acme"     → Shard 1
  tenant "globex"   → Shard 2
  tenant "initech"  → Shard 2
  tenant "bigcorp"  → Shard 3
                      (a huge customer gets a shard of its own)
```

To find data, the app first asks the directory, then goes to that shard.

#### What it does well

| Benefit | Example |
|---|---|
| **Total flexibility** | Put any key on any shard |
| **Easy to move one key or customer** | Move "acme" to another shard by updating one row |
| **Handles uneven sizes** | Give a giant customer a dedicated shard, and pack small ones together |
| **Easy rebalancing** | Move data in small steps, then update the directory |

#### The costs

| Cost | Why it hurts |
|---|---|
| **Extra lookup on every request** | One more hop before reaching the data |
| **The directory is critical** | If it is down or slow, the **whole system** is |
| **Must stay correct** | A wrong entry sends traffic to the wrong shard |
| **More moving parts** | Another service to run, cache, and keep consistent |

#### How to make it safe

- **Cache** the directory in each app server (it changes rarely).
- Replicate the directory for **high availability**.
- Keep it **small**. It maps keys or groups of keys, not every row.
- Use a reliable store for it (ZooKeeper, etcd, or a replicated database).

#### Where it fits

- **Multi-tenant SaaS** (each customer is a tenant, and sizes vary a lot).
- Systems where you need to **move specific customers** between shards.
- **Geographic placement** (EU customers' data stays on EU shards for legal reasons).

### The three strategies side by side

|   | Range | Hash | Directory |
|---|---|---|---|
| How it picks | Value falls in a range | `hash(key)` decides | Lookup table decides |
| Even spread | Poor (hot spots) | **Good** | As good as you make it |
| Range queries | **Fast** | Slow (scatter-gather) | Depends on how it is set up |
| Adding shards | Split ranges | Painful with `% N`, easy with hash ranges | Easy (update the directory) |
| Extra component | None | None | **Directory service** |
| Best for | Time-based data, ordered scans | Key lookups, even load | Multi-tenant, custom placement |

### How to choose a shard key

This is the most important decision in sharding, and it is **very hard to change later**, because changing it means moving all the data.

#### The 5 qualities of a good shard key

| Quality | What it means | Why |
|---|---|---|
| **High cardinality** | Many different values | Few values (like `country`) means few shards can ever be used |
| **Even distribution** | Rows and traffic spread equally | Avoids one overloaded shard |
| **Matches your common queries** | Most queries include the key | A query with the key goes to **one shard**. Without it, it must ask **all shards** |
| **Stable** | The value rarely changes | If the key changes, the row must **move shards** |
| **No hot values** | No single key gets huge traffic | Hashing can't fix one very popular key |

### Examples: good and bad choices

#### Users table

| Key | Verdict | Why |
|---|---|---|
| `user_id` | **Good** | High cardinality, even with hashing, and most queries are "get this user" |
| `country` | **Bad** | Only about 200 values, and very uneven (India and the US dominate) |
| `created_at` | **Bad** | All new users hit the newest shard |
| `email` | **Okay** | High cardinality, but changes when a user updates it |

#### Orders table

| Key | Pros | Cons |
|---|---|---|
| `order_id` (hashed) | Perfectly even spread | "All orders for customer 42" must ask **every shard** |
| `customer_id` (hashed) | A customer's orders live together, so their history is **one shard** | A giant customer (a big business buyer) can overload one shard |

**Typical answer:** shard orders by **`customer_id`**, because "show my orders" is the most common query, and handle giant customers as a special case.

#### Chat messages

- **`conversation_id`**: all messages of a chat stay together, so reading a conversation hits **one shard**.
- **`user_id`**: a group chat's messages would be split across many users' shards.

#### Multi-tenant SaaS

- **`tenant_id`**: each customer's data is together, and isolation is easy.
- **Watch out:** one huge tenant can dominate a shard. Use a directory to give it its own shard.

### Composite shard keys

Sometimes one column isn't enough, so combine two:

```
(customer_id, order_date)
```

- `customer_id` spreads the load across customers.
- `order_date` keeps one customer's orders ordered and splits a giant customer's data across time.

For a hot key, add a **small random suffix** (a "salt") to spread it across several shards. The cost is that reading it now means asking those few shards.

### What a bad shard key does

| Bad choice | What happens |
|---|---|
| **Low cardinality** (`country`, `status`) | A handful of shards do all the work, and adding machines changes nothing |
| **Monotonic key** (timestamp, auto-increment ID with range sharding) | All new writes hit one shard |
| **Key not used in queries** | Every query becomes scatter-gather across all shards, slow and costly |
| **Key that changes** | Rows must move between shards, which is expensive and error-prone |
| **Hot key** (celebrity user) | One shard melts down, however many others are idle |

You paid for 10 machines and got the performance of one, plus the complexity of ten. That is how a bad shard key ruins a design.

### In code: a simple hash router

**Before (one database):**

```
User user = userRepo.findById(userId);
```

**After (route to the right shard):**

```
int shardCount = 8;
int shard = Math.floorMod(Long.hashCode(userId), shardCount);

DataSource ds = shardDataSources.get(shard);
User user = new JdbcTemplate(ds)
    .queryForObject("SELECT * FROM users WHERE id = ?",
                    userMapper, userId);
```

`Math.floorMod` avoids negative results. In practice, frameworks and proxies (like Vitess for MySQL, or Citus for PostgreSQL) do this routing for you.

### Before/after: how an answer sounds

**Before**

> "We'll shard the database by country, since our users are in different countries."

**After**

> "Country has low cardinality and is very uneven, so a few shards would take most of the load. I'd shard users by a hash of `user_id`. It has high cardinality, spreads evenly, and most queries fetch one user, so they hit a single shard. Cross-user queries like analytics go to a separate warehouse instead of scatter-gathering across shards."

### Remember this

- **Hash partitioning:** even spread and good for key lookups, but slow for ranges, and `hash % N` makes adding shards painful.
- **Directory partitioning:** flexible and good for multi-tenant, but the lookup service becomes critical.
- **Shard key:** high cardinality, even spread, used in most queries, stable, and no hot values.
- A **bad shard key** can leave you with ten machines doing the work of one.

### Quick self-check

An e-commerce company shards its **orders table by** **`status`** (PENDING, SHIPPED, DELIVERED, CANCELLED). What goes wrong?

*(Answer: **Low cardinality**, with only 4 values, so at most 4 shards can ever be used, and the distribution is very uneven (most orders become DELIVERED). Also, the key **changes** as an order moves through its life, so rows would keep moving between shards. A better key is `customer_id` or `order_id`, hashed.)*

### Concept 3 recap: Partitioning and Sharding (both parts)

| Part | Key point |
|---|---|
| 1. Basics and range | Replication = copies, sharding = pieces. The shard key decides placement. Range partitioning is great for ranges but prone to hot spots |
| 2. Hash, directory, shard key | Hash spreads evenly, directory gives flexibility, and a good shard key has high cardinality, even spread, query fit, and stability |

## Concept 4 (Part 1 of 2): Consistent Hashing, the Ring

### The idea in one line

Consistent hashing is a way to spread data across servers so that when you **add or remove a server**, only a **small part of the data moves**, not almost all of it.

### The problem it solves

In the last concept, we used hash-based sharding:

```
shard = hash(key) % number_of_servers
```

It works until the number of servers changes.

#### Example: growing from 4 servers to 5

To keep it simple, pretend the hash of a key is just the key number itself.

| Key | `% 4`** **(4 servers) | `% 5`** **(5 servers) | Moved? |
|---|---|---|---|
| 1 | 1 | 1 | No |
| 2 | 2 | 2 | No |
| 3 | 3 | 3 | No |
| 4 | 0 | 4 | **Yes** |
| 5 | 1 | 0 | **Yes** |
| 6 | 2 | 1 | **Yes** |
| 7 | 3 | 2 | **Yes** |
| 8 | 0 | 3 | **Yes** |
| 9 | 1 | 4 | **Yes** |
| 10 | 2 | 0 | **Yes** |

7 out of 10 keys moved. With many keys, about **80%** of them move when you go from 4 to 5 servers.

#### Why that hurts

- **Huge data migration:** most of your data must be copied to a different server.
- **For a cache cluster, it is worse:** after adding one node, about 80% of lookups look in the wrong place, so they **miss the cache** and all hit the database at once. The database can collapse (a cache stampede).
- The same happens when a server **dies** and N shrinks.

We need a method where adding one server moves only about **1/N** of the data (roughly 20% when going from 4 to 5, and much less with more servers).

### The idea: a ring

Instead of dividing by the number of servers, place **both servers and keys on a circle**.

#### Step 1: Make a ring of hash values

Imagine all possible hash values arranged in a circle, from 0 up to a maximum, and then wrapping back to 0.

(Real systems use a huge range, like 0 to 2^32. For our example, we'll use 0 to 99.)

#### Step 2: Put the servers on the ring

Hash each server's name (or IP) to get its position.

```
hash("Server A") = 10
hash("Server B") = 40
hash("Server C") = 70
hash("Server D") = 90
```

#### Step 3: Put the keys on the ring

Hash each key to get its position the same way.

#### Step 4: The rule

> **A key belongs to the first server you meet when walking clockwise from the key's position.**

### A worked example

```
Position:   0 ── A(10) ── B(40) ── C(70) ── D(90) ── 99 → back to 0

Key at 15  → walk clockwise → first server is B(40)  → stored on B
Key at 45  → walk clockwise → first server is C(70)  → stored on C
Key at 75  → walk clockwise → first server is D(90)  → stored on D
Key at 95  → walk clockwise → passes 99, wraps to 0, meets A(10)
             → stored on A
```

So each server owns the stretch of the ring **just before it**:

| Server | Owns key positions |
|---|---|
| A (10) | 91 to 99, and 0 to 10 |
| B (40) | 11 to 40 |
| C (70) | 41 to 70 |
| D (90) | 71 to 90 |

### Adding a server

We add **Server E** at position 55.

```
Before:  ... B(40) ──────────── C(70) ...
After:   ... B(40) ──── E(55) ── C(70) ...
```

- E takes over keys **41 to 55**, which used to belong to C.
- C now owns only 56 to 70.
- **A, B, and D don't change at all.**

Only the keys between B and E move, and they come from **one neighbour**.

### Removing a server

Server B (40) crashes.

- Its keys (11 to 40) go to the next server **clockwise**, which is C.
- **A, C's own keys, and D are untouched.**

Only the dead server's keys move.

### The result, side by side

|   | `hash % N` | Consistent hashing |
|---|---|---|
| Add 1 server (4 to 5) | About **80%** of keys move | About **20%** (1/N) of keys move |
| Remove 1 server | Most keys move | Only that server's keys move |
| Where do moved keys come from? | Everywhere | One neighbour |
| Cache impact | Big stampede | Small, local misses |

### Remaining problems with the basic ring

The basic ring is a good start, but it has two weaknesses:

**1. Uneven spread**

Server positions are random, so the gaps between them can be very unequal. One server may own **40%** of the ring and another **5%**.

**2. A dying server dumps everything on one neighbour**

When B dies, **all** its keys land on C. If C was already busy, it may now be overloaded, and might die too, causing a chain reaction.

Both problems are fixed by **virtual nodes**, which is the next part.

### Before/after: how an answer sounds

**Before**

> "We'll shard the cache with hash(key) mod N."

**After**

> "Mod N would reshuffle about 80% of keys whenever we add a node, causing a flood of cache misses. I'd use consistent hashing: servers and keys sit on a ring, and each key belongs to the next server clockwise. Adding or removing a node then moves only about 1/N of the keys."

### Remember this

- `hash % N` **breaks** when N changes, because most keys move.
- **Consistent hashing:** servers and keys live on a **ring**, and a key goes to the **next server clockwise**.
- Adding or removing a server moves only **about 1/N** of the keys, from **one neighbour**.
- The basic ring can be **uneven**, which virtual nodes fix.

### Quick self-check

On the ring above, you add a new server at position **25**. Which server loses keys to it, and which keys move?

*(Answer: The keys that were owned by **B (40)** but sit between **10 and 25**, so positions **11 to 25**, now go to the new server. Server B keeps 26 to 40, and A, C, and D are untouched.)*

## Concept 4 (Part 2 of 2): Virtual Nodes and Where Consistent Hashing Is Used

### The idea in one line

Instead of placing each server on the ring **once**, place it **many times** (as "virtual nodes"). This evens out the load and spreads a failed server's work across many machines instead of dumping it on one.

### Recap: the two problems with the basic ring

1. **Uneven spread.** With only a few random points on the ring, one server may own 40% of the keys and another only 5%.
2. **Failure dumps everything on one neighbour.** If B dies, all of its keys go to the next server clockwise, which may then be overloaded.

### The fix: virtual nodes (vnodes)

Each **physical server** gets **many positions** on the ring. Each position is a **virtual node**.

**Before (basic ring, 1 point per server):**

```
0 ──── A ──────────── B ──── C ────────────── D ──── 99
       (A owns a big gap, B owns a small one, uneven)
```

**After (3 virtual nodes per server):**

```
0 ─ A1 ─ C2 ─ B1 ─ D3 ─ A2 ─ C1 ─ D1 ─ B3 ─ A3 ─ D2 ─ C3 ─ B2 ─ 99
```

How to read it:

- `A1`, `A2`, `A3` are **all server A**, just at three different places on the ring.
- A key still belongs to the **next virtual node clockwise**, and that virtual node maps to its **physical server**.
- Every server now owns **many small slices** scattered around the ring, instead of one big slice.

#### How the positions are made

Hash a different label for each virtual node:

```
hash("ServerA#1"), hash("ServerA#2"), hash("ServerA#3") ...
```

Real systems use **many** per server, often **100 to 256**.

### Why this fixes the problems

#### 1. Even spread

With many small slices per server, the random gaps **average out**.

| Virtual nodes per server | Typical spread between the busiest and quietest server |
|---|---|
| 1 | Can be several times apart |
| 10 | Noticeably better |
| 100 to 256 | Usually within a few percent of the average |

It is like flipping a coin: 10 flips can easily give 8 heads, but 10,000 flips stay very close to 50%.

#### 2. A failed server's load is shared by many

Server B dies. Its virtual nodes (B1, B2, B3) sit in **different places** on the ring, so each one hands its keys to a **different next neighbour**.

```
B1's keys → go to D3   (server D)
B2's keys → go to A... (server A)
B3's keys → go to A3   (server A)
```

So the extra load is split across **several servers**, not piled on one. With 100+ virtual nodes, it spreads across **almost every remaining server**.

#### 3. Adding a server is smooth

A new server E adds its virtual nodes all over the ring. It takes a **small slice from many servers** instead of a big slice from one. Every server gives up a little, and nobody is overloaded during the move.

#### 4. Stronger machines can take more

Give a machine **twice the capacity** **twice the virtual nodes**, and it will own about twice the data and traffic.

```
Server A (small machine):   100 virtual nodes
Server B (big machine):     200 virtual nodes   → about twice the load
```

### Replication on the ring

Systems like Dynamo and Cassandra store **copies** on the ring too.

- A key's **first copy** is on the next server clockwise.
- The other copies go to the **next distinct physical servers** that follow.

```
Key lands at A1  → copies on:
  A, then the next different server (C), then the next one (B)
```

**Important:** skip virtual nodes that belong to a server you already chose. If you didn't, all three copies could end up on the **same physical machine**, and one failure would lose everything. Real systems also try to put copies in **different racks or availability zones**.

### The costs of virtual nodes

| Cost | Meaning |
|---|---|
| **More bookkeeping** | The ring map is bigger (thousands of entries), and every node or client must keep it in sync |
| **More ranges to repair and stream** | When a node joins or leaves, data moves to and from many nodes at once |
| **Slightly harder to reason about** | Range queries and debugging are less obvious |
| **Choosing the count** | Too few means uneven, and too many means more overhead (a common range is about 16 to 256) |

### A simple Java example

```
public class ConsistentHashRing {
    private final TreeMap<Long, String> ring = new TreeMap<>();
    private final int vnodes;

    public ConsistentHashRing(int vnodes) { this.vnodes = vnodes; }

    public void addServer(String server) {
        for (int i = 0; i < vnodes; i++) {
            ring.put(hash(server + "#" + i), server);
        }
    }

    public void removeServer(String server) {
        for (int i = 0; i < vnodes; i++) {
            ring.remove(hash(server + "#" + i));
        }
    }

    public String getServer(String key) {
        if (ring.isEmpty()) return null;
        Map.Entry<Long, String> entry = ring.ceilingEntry(hash(key));
        // wrap around the ring
        if (entry == null) entry = ring.firstEntry();
        return entry.getValue();
    }

    private long hash(String s) {
        /* use a good hash, such as Murmur3 or MD5 */
    }
}
```

How it works:

- The `TreeMap` keeps ring positions **sorted**.
- `ceilingEntry(h)` finds the **first position at or after** the key's hash, which is "walk clockwise."
- If nothing is found, we **wrap around** to the first entry.

**Before (mod N):**

```
int server = Math.floorMod(key.hashCode(), servers.size());
```

**After (ring):**

```
String server = ring.getServer(key);
```

### Where consistent hashing is used in real systems

| System | How it uses it |
|---|---|
| **Amazon Dynamo and DynamoDB** (design) | Partitions data across nodes on a ring, with replicas on the following nodes |
| **Cassandra** | A token ring with virtual nodes, so data is spread and replicated across the cluster |
| **Riak** | Dynamo-style ring |
| **Memcached client libraries** (such as Ketama) | Picks which cache server holds a key, so adding a cache node doesn't flush the cache |
| **Load balancers** (Envoy ring hash, Maglev, HAProxy) | Sends the same user or key to the same backend, with little reshuffling when backends change |
| **CDNs** | Decides which edge server caches which content |
| **Distributed caches and shard routers** | Spreads keys with minimal movement |

**A close cousin: Redis Cluster** uses a fixed set of **16,384 hash slots** instead of a ring. Each key maps to a slot, and each node owns a set of slots. Adding a node means moving some **whole slots** to it. It's a simpler, more explicit version of the same idea: a small, fixed number of buckets, with the buckets (not the keys) assigned to servers.

### When to use it

**Good fit**

- **Distributed caches:** adding or removing a node shouldn't flush the whole cache.
- **Sharded stores** where nodes join and leave often.
- **Sticky routing** (the same key always goes to the same server) with changing servers.

**Not needed**

- A **fixed** number of shards that never changes.
- **Small systems** with one database.
- Cases where a **directory** or **fixed slots** already give you easy rebalancing.

### Comparing the approaches

|   | `hash % N` | Basic ring | Ring with virtual nodes | Fixed hash slots |
|---|---|---|---|---|
| Keys moved when adding a node | About 80% | About 1/N | About 1/N | Only the moved slots |
| Evenness | Good | **Uneven** | **Good** | Good |
| Failure impact | Reshuffles most | One neighbour overloaded | **Spread across many** | Reassign slots, spread across many |
| Weighted machines | Hard | Hard | Easy (more vnodes) | Easy (more slots) |
| Complexity | Very low | Low | Medium | Medium |
| Example | Naive sharding | Textbook ring | Cassandra, Dynamo | Redis Cluster |

### Before/after: how an answer sounds

**Before**

> "We'll use consistent hashing so it scales."

**After**

> "I'd put cache nodes on a consistent-hash ring with about 128 virtual nodes each. Keys spread evenly, adding a node moves only about 1/N of the keys, and if a node fails, its load is spread across many servers instead of one neighbour. For the stronger machines I can give them more virtual nodes, and the replicas go on the next distinct servers clockwise."

### Remember this

- **Virtual nodes** = each server appears **many times** on the ring.
- They give **even spread**, **shared load after a failure**, and **smooth scaling**.
- **More vnodes for bigger machines** gives weighted load.
- Replicas go on the next **distinct physical** servers, ideally in different racks or zones.
- Used in **Dynamo, Cassandra, memcached clients, load balancers, and CDNs**. **Redis Cluster** uses fixed slots, a close cousin.

### Quick self-check

One server in your cluster has **twice the CPU and memory** of the others. How can a consistent-hash ring give it a proportionally larger share of the data?

*(Answer: Give it **twice as many virtual nodes**. It then owns about twice as many slices of the ring, and so about twice the keys and traffic.)*

### Concept 4 recap: Consistent Hashing (both parts)

| Part | Key point |
|---|---|
| 1. The ring | `hash % N` moves about 80% of keys when N changes. A ring moves only about 1/N, and a key goes to the next server clockwise |
| 2. Virtual nodes | Many points per server give even spread, shared failure load, smooth scaling, and weighted capacity |

## Concept 5 (Part 1 of 2): Hot Keys and Hot Partitions

### The idea in one line

Sharding spreads data across machines, but it can't spread **one very popular key**. A **hot key** or **hot partition** overloads one machine while the others sit idle.

### Simple example: a celebrity post

You have 10 shards, and posts are sharded by `post_id`.

```
Shard 1 ▓░░░░░░░░░   9,000 requests/sec
Shard 2 ▓░░░░░░░░░   1,000 requests/sec
...
Shard 10 ▓░░░░░░░░░   1,000 requests/sec
```

A celebrity posts, and **one post** goes viral. Every request for `post:777` goes to the **same shard**. That shard is crushed, while the other nine are nearly idle. Adding more shards changes nothing, because that one key still lives on one machine.

### The two terms

| Term | Meaning | Example |
|---|---|---|
| **Hot key** | One specific key gets far more traffic than the rest | A viral post, a flash-sale product, a celebrity's profile |
| **Hot partition** | One partition (or shard) gets far more traffic or data than the others | All new writes land on today's date partition |

A hot key usually **causes** a hot partition. A hot partition can also exist **without** any single hot key, for example when many keys happen to share one shard.

### Why it happens

| Cause | Example |
|---|---|
| **Viral or popular items** | A trending video, a celebrity account |
| **Time-based keys** | All new writes use the current timestamp, so they hit the newest partition |
| **Sequential IDs with range sharding** | New rows always go to the last range |
| **Low-cardinality shard key** | Sharding by `country` puts India and the US on huge shards |
| **Flash events** | A ticket sale or a limited product drop sends everyone to one item |
| **Skewed tenants** | One giant customer in a multi-tenant system |
| **Bad hash or key design** | Many keys map to the same shard by accident |

### Why hashing doesn't save you

- Hashing spreads **different keys** evenly.
- It cannot split **one key's** traffic. The same key always hashes to the same shard.

```
hash("post:777") → always Shard 4
```

So even with perfect hashing, a single hot key still melts one machine.

### What it looks like in practice

- One shard has **high CPU, high latency, or errors** while others are calm.
- **p99 latency spikes** only for some users (those whose data is on the hot shard).
- **Throttling errors** (for example DynamoDB's `ProvisionedThroughputExceeded`) on one partition even though the table's total capacity looks fine.
- **Storage skew:** one shard is almost full while the others are half empty.

### How to detect it

| Signal | What to watch |
|---|---|
| **Per-shard metrics** | Requests per second, CPU, memory, disk, and p99 latency for **each** shard, not just the average |
| **Skew ratio** | Busiest shard divided by the average. Alert if it is above about 2 to 3 |
| **Top-N hot keys** | Sample requests and count the most frequent keys (many stores have a hot-key report) |
| **Error and throttle rates per partition** | A single partition that keeps throttling |
| **Traffic events** | Marketing campaigns, launches, sales, and trending news |

**Tip:** averages hide hot spots. If total load is 30% but one shard is at 100%, the average looks healthy while users suffer.

### The fixes

#### Fix 1: Cache the hot key (for read-heavy hot keys)

Put the popular data **in front of the shard**, so most requests never reach it.

```
Request → local in-memory cache (per app server)
        → Redis cache
        → the shard (only on a miss)
```

- A 1-second or 5-second cache can cut shard traffic by 99% for a viral item.
- A small **in-process cache** (like Caffeine) is great here, because it spreads the load across **all app servers**.

**Before:** 50,000 reads/sec hit one shard for `post:777`.

**After:** each of 50 app servers fetches it once per second, so the shard sees about 50 reads/sec.

#### Fix 2: Replicate the hot key to several nodes (read-heavy)

Store **copies** of the hot key on several shards, and read from a **random** one.

```
post:777#copy0 → Shard 1
post:777#copy1 → Shard 5
post:777#copy2 → Shard 9
Reader picks a random copy.
```

- Reads are spread across 3 shards.
- **The cost:** writes must update every copy, and copies can briefly disagree.

#### Fix 3: Split the key ("salting") for write-heavy hot keys

When the heat is **writes** (a like counter, a view counter), spread the key across several sub-keys.

**Before (one hot counter):**

```
INCR likes:post:777            -- every like hits one key, one shard
```

**After (10 sub-counters, picked at random):**

```
int slot = ThreadLocalRandom.current().nextInt(10);
redis.incr("likes:post:777#" + slot);
```

**Reading the total** means summing all the sub-keys:

```
long total = 0;
for (int i = 0; i < 10; i++) {
    total += Long.parseLong(redis.get("likes:post:777#" + i));
}
```

- Writes now spread over up to 10 keys, so up to 10 shards.
- **The cost:** reads touch 10 keys, so cache the total for a second or two.
- Works for **counters, sets, and other things you can combine**. It doesn't work for data that must be one exact record.

#### Fix 4: Buffer and batch writes

Instead of 1,000 writes per second to one row, collect them in memory (or a queue) and write **one combined update** every second.

**Before:** 1,000 separate `UPDATE views = views + 1`.

**After:** every second, one `UPDATE views = views + 1000`.

- Hugely reduces load on the hot row.
- **The cost:** a small delay, and you could lose a few seconds of counts if a server crashes before flushing. Fine for views and likes, **not** for money.

#### Fix 5: Give the hot key its own shard

With a **directory-based** setup, move the hot tenant or key to a **dedicated, stronger machine**.

```
tenant "bigcorp" → dedicated Shard 11 (large instance)
everyone else    → shared shards
```

#### Fix 6: Change the shard key (for hot partitions)

If time or sequence is the problem, **add a second part to the key** so writes spread.

**Before (all writes hit the newest partition):**

```
key = timestamp
```

**After (spread across sensors, and a time bucket):**

```
key = (sensor_id, hour_bucket)
```

Or add a **hash prefix** (a salt), such as a number 0 to 9 in front of the date, so one day's writes go to 10 different partitions. The cost: reading a time range now has to check all 10.

#### Fix 7: Protect the system when the surge hits

- **Rate limiting** per key or per user.
- **Request coalescing (single-flight):** when 1,000 requests ask for the same missing item at once, let **one** fetch it and share the result.
- **Load shedding:** drop low-priority traffic when a shard is overloaded.
- **Queues** to absorb bursts for writes that can wait.

### Which fix for which problem

| Problem | Best fix |
|---|---|
| Viral item, **reads** dominate | **Cache** (local plus Redis), or replicate the key |
| Counter or hot item, **writes** dominate | **Split the key** (salting), or buffer and batch |
| Time-ordered writes hit one partition | **Composite key** or a hash prefix |
| One giant tenant | **Dedicated shard** (directory) |
| Sudden spike you can't predict | **Rate limits, coalescing, load shedding, queues** |

### Trade-offs to remember

| Fix | What you pay |
|---|---|
| Caching | Slightly stale data, invalidation |
| Replicating a key | Writes touch several copies, and copies can differ briefly |
| Salting a key | Reads need to combine several sub-keys |
| Batching writes | Delay, and some risk of loss on a crash |
| Dedicated shard | More machines to run, and you must spot the hot tenant |
| Changing the shard key | Range scans must hit several partitions, and changing it later means moving data |

### Before/after: how an answer sounds

**Before**

> "If one shard gets busy, we'll add more shards."

**After**

> "Adding shards won't help if a single key is hot, because that key still lives on one shard. I'd monitor per-shard load and the top keys. For a viral post, I'd serve reads from a short-lived local plus Redis cache. For the like counter, I'd split it into ten sub-counters and sum them on read, with batching to reduce write pressure. For time-ordered data, I'd use a composite key so writes don't all land on the newest partition."

### Remember this

- **Hot key** = one key with huge traffic. **Hot partition** = one partition with far more load than the others.
- **Hashing spreads different keys, but can't split one key.**
- **Detect it** with per-shard metrics, skew ratio, and top-key reports, not averages.
- Fixes: **cache, replicate, split (salt), batch, dedicated shard, better shard key, and protective limits.**
- Every fix has a **cost**, so choose by whether the heat is **reads or writes**.

### Quick self-check

A **like counter** for a viral post receives 20,000 increments per second, all to one key on one shard. Caching won't help. What would you do?

*(Answer: **Split the counter** into several sub-keys (for example `likes:post:777#0` to `#9`), increment a random one, and sum them on read. You can also **buffer and batch** the increments, since a few seconds of delay is fine for likes.)*

## Concept 5 (Part 2 of 2): Rebalancing

### The idea in one line

**Rebalancing** means **moving data between shards** so that load and storage stay even, after you add a node, lose a node, or find a hot spot. The goal is to do it **without downtime and without losing or duplicating data**.

### When you need it

| Trigger | What happens |
|---|---|
| **Add a node** | The new node is empty, so it must take a share of the data and traffic |
| **Remove or lose a node** | Its data must go to the remaining nodes |
| **Data grows unevenly** | One shard fills up while others stay half empty |
| **Hot partition** | One shard gets far more traffic than the rest (Part 1) |
| **Hardware changes** | A bigger machine should hold more |

### What a good rebalancing does

| Goal | Meaning |
|---|---|
| **Even spread** | Each node ends up with a fair share of data and load |
| **Move as little as possible** | Moving data costs network, disk, and CPU |
| **Keep serving traffic** | Reads and writes continue during the move |
| **No data loss, no duplicates** | Every key has exactly one owner at any moment |

### Strategy 1: Fixed number of partitions (many more than nodes)

Create **far more partitions than nodes** from the start, and move **whole partitions** between nodes.

**Example:** 1,000 partitions on 4 nodes.

```
Before:  Node A: 250   Node B: 250   Node C: 250   Node D: 250

Add Node E. Each old node gives up about 50 partitions:

After:   Node A: 200   Node B: 200   Node C: 200   Node D: 200
         Node E: 200
```

- Only **20%** of the data moves (1/5), and it moves in whole, ready-made chunks.
- **Keys never change partition.** Only the partition-to-node mapping changes.
- Used by **Redis Cluster** (16,384 slots), **Elasticsearch** (fixed shards per index), **Kafka** (fixed partitions per topic), and **Couchbase**.

**The catch:** you must choose the number of partitions **up front**.

- **Too few:** partitions get huge, rebalancing is slow, and you can't use more nodes than partitions.
- **Too many:** each partition has overhead (metadata, memory, files).
- Rule of thumb: pick a number comfortably above the nodes you will ever need, such as 10 to 100 partitions per node.

### Strategy 2: Dynamic splitting and merging

Partitions **split when they grow too big** and **merge when they shrink**.

```
Partition [A-Z] grows past the size limit
        ↓ split
Partition [A-M]   and   Partition [N-Z]   (one can move to a new node)
```

- The number of partitions **adapts to the data size**, so you don't guess up front.
- Used by **HBase**, **MongoDB** (chunk splitting), **CockroachDB**, and **Spanner**.
- A new database starts with **one** partition, so every request hits one node at first. Many systems allow **pre-splitting** to avoid that.

### Strategy 3: Proportional to nodes (consistent hashing with vnodes)

Each node owns a number of **virtual nodes** on the ring (Concept 4). A new node picks random positions and takes **small slices from many nodes**.

- Used by **Cassandra** and **Dynamo-style** systems.
- Needs no central plan, and the load spreads smoothly.
- Per-slice repair and streaming can be heavy when many slices move.

### Strategy 4: Directory-based, manual or planned

A directory says where each key or tenant lives. You move chosen keys, one at a time, and **update the directory** when done.

- Maximum control, for example **moving one hot customer** to a dedicated machine.
- You need to **decide what to move and when**, and the directory must stay correct.

### Comparison

| Strategy | Moves | Needs a choice up front | Used by |
|---|---|---|---|
| **Fixed partitions** | Whole partitions | Yes (partition count) | Redis Cluster, Kafka, Elasticsearch |
| **Dynamic split/merge** | Split halves | No | HBase, MongoDB, CockroachDB |
| **Vnodes on a ring** | Small ring slices | Number of vnodes | Cassandra, Dynamo |
| **Directory** | Chosen keys or tenants | A directory service | Multi-tenant SaaS, custom systems |

### How to move data safely (without downtime)

Never "stop everything, copy, restart" for a live system. A safe **online migration** follows these steps.

```
1. PREPARE   Add the new node, and mark the partition to be moved
2. COPY      Copy a snapshot of the partition to the new node
             (the old node keeps serving)
3. CATCH UP  Stream the changes made since the snapshot
             (using the replication log or CDC)
4. VERIFY    Compare counts or checksums between old and new
5. SWITCH    Update the routing map so the new node becomes the owner
6. CLEAN UP  After a safe waiting period,
             delete the data from the old node
```

#### Step by step in plain English

**1-2. Copy while still serving.** The old node keeps handling reads and writes. A bulk copy runs in the background.

**3. Catch up.** Changes keep arriving during the copy. The new node applies them from a log until it is **only a fraction of a second behind**.

**4. Verify.** Confirm the copy is complete and correct before trusting it.

**5. Switch (the tiny, tricky moment).**

- Briefly **pause or queue writes** for that partition (milliseconds to a couple of seconds).
- Let the new node apply the **last few changes**.
- **Flip the routing** so new requests go to the new node.
- Resume writes.

**6. Clean up later.** Keep the old copy for a short time as a safety net. Delete it only when you are sure.

#### Before/after: the naive way vs the safe way

**Before (naive):**

```
Stop writes → copy everything → start again   (long downtime)
```

**After (online migration):**

```
Copy in the background → stream changes → brief pause
→ switch → clean up
```

Users see only a tiny blip, if anything.

### Keeping routing correct during the move

Clients and servers need to know **who owns what**. During a move, some of them hold an **old map**.

| Approach | How it works |
|---|---|
| **Redirects** | The old node says "this moved, ask Node E," and the client updates its map. (Redis Cluster uses `MOVED` and `ASK` replies.) |
| **Versioned routing map** | Every map has a version number. A request with an old version is rejected or corrected |
| **Central router or proxy** | Clients talk to a proxy that always has the latest map (Vitess, Citus, mongos) |
| **Dual reads during the switch** | Briefly check the new owner first, then fall back to the old one |

**Rule:** at any moment, **exactly one node must accept writes for a given key**. Two owners means conflicting writes, and no owner means lost writes.

### Dangers of rebalancing

| Danger | Why it happens | How to reduce it |
|---|---|---|
| **Overloading the cluster** | Copying data uses network, disk, and CPU that live traffic also needs | **Throttle** the move speed. Run in quiet hours. Move a few partitions at a time |
| **Cascading failure** | The cluster is busy moving data, so a node looks slow, and is wrongly marked dead. That triggers **more** moving, and more load | Delay automatic moves after failures. Don't treat a node as dead after one missed heartbeat |
| **Stale routing** | Some clients still use the old map | Redirects, versioned maps, or a proxy |
| **Losing writes during the switch** | Writes land on the old node after the copy finished | Catch-up streaming, then a brief write pause before the flip |
| **Cache stampede** | Moved keys miss caches on the new node | Warm the cache first, or move gradually |
| **Wasted effort** | Rebalancing for a short-lived spike | Prefer caching or rate limiting for temporary surges |

### Automatic vs manual rebalancing

|   | Automatic | Manual (or approved) |
|---|---|---|
| Speed | Fast response to change | Slower |
| Risk | Can trigger at the wrong time, or add load during an incident | A person checks the plan first |
| Fits | Routine growth, node additions | Large or risky moves |
| Common practice | **Automatic suggestion, human approval** |   |

Many production teams let the system **propose** the plan, and a person **approves** it. This avoids surprise moves in the middle of a failure.

### Special case: splitting a hot partition

When a hot spot is caused by the **key choice**, moving the whole partition elsewhere may not help. Better:

1. **Split** the partition into smaller ranges.
2. **Spread** the pieces to different nodes.
3. If a single key is the problem, use the **hot key fixes** from Part 1 (cache, salt, replicate).

### Special case: removing a node

- **Planned (decommission):** first **drain** it by moving its partitions to others, **then** shut it down. No data lost.
- **Unplanned (crash):** other nodes that hold **replicas** take over, and the system **rebuilds the missing copies** elsewhere. This is why replication and sharding work together.

### Before/after: how an answer sounds

**Before**

> "When we add a shard, the data just rebalances."

**After**

> "I'd use many more fixed partitions than nodes, so adding a node moves only whole partitions, about 1/N of the data. The move is online: bulk copy, stream the changes, verify, then briefly pause writes and switch the routing map, and delete the old copy later. I'd throttle the transfer so live traffic isn't starved, and have a person approve large moves so a failure doesn't trigger a cascade."

### Remember this

- **Rebalancing = moving data** after adding, losing, or finding uneven nodes.
- Strategies: **fixed partitions, dynamic split/merge, vnodes, directory.**
- Move **online**: copy, catch up, verify, switch, then clean up.
- **One owner per key at all times**, and keep the routing map correct.
- **Throttle it**, avoid cascading moves, and prefer **approval** for big changes.

### Quick self-check

You add a new node to a cluster with **1,000 fixed partitions across 4 nodes**. Roughly how many partitions move, and what stays unchanged?

*(Answer: About **200 partitions** (1/5 of the total) move to the new node, about 50 from each old node. **No key changes its partition.** Only the partition-to-node mapping changes.)*

### Concept 5 recap: Hot Keys, Hot Partitions, and Rebalancing (both parts)

| Part | Key point |
|---|---|
| 1. Hot keys and partitions | Hashing can't split one key. Detect with per-shard metrics, and fix with cache, replicate, salt, batch, dedicated shard, or a better key |
| 2. Rebalancing | Move data online: copy, catch up, verify, switch, clean up. Choose a partitioning strategy, throttle the move, and keep one owner per key |

## Concept 6: Cross-Shard Queries and Joins, and Why They Hurt

### The idea in one line

Sharding works best when each request needs **only one shard**. When a query needs data from **many shards**, it becomes slower, costlier, more fragile, and harder to write.

### The setup

Your `orders` table is sharded by `customer_id` across 10 shards.

```
Shard 1: customers 1, 11, 21 ...
Shard 2: customers 2, 12, 22 ...
...
Shard 10: customers 10, 20, 30 ...
```

### Query 1: A good one (single shard)

```
SELECT * FROM orders WHERE customer_id = 42;
```

The router hashes `42`, finds the right shard, and asks **only that shard**.

```
App → Router → Shard 2 → result
```

Fast, cheap, and it scales: 10 shards can handle roughly 10x the traffic.

### Query 2: A bad one (cross-shard)

```
SELECT * FROM orders WHERE status = 'PENDING'
ORDER BY created_at DESC LIMIT 20;
```

The query has **no shard key**, so the router can't tell where the rows are. It must ask **every shard**. This is called **scatter-gather**.

```
              ┌→ Shard 1  ─┐
App → Router ─┼→ Shard 2  ─┼→ merge and sort → top 20
              └→ Shard 10 ─┘
```

Steps:

1. **Scatter:** send the query to all 10 shards.
2. Each shard finds its own top 20.
3. **Gather:** the router collects 200 rows, sorts them, and keeps the top 20.

### Why it hurts

#### 1. Latency = the slowest shard

The answer isn't ready until **every** shard replies.

**Example:** each shard has a 1% chance of being slow (a pause, a busy disk).

- One shard: 1% chance of a slow answer.
- Ten shards: the chance that **at least one** is slow is about **1 - 0.99^10 ≈ 10%**.
- A hundred shards: about **63%**.

The more shards you have, the **more often** a request hits a slow one. This is called **tail latency amplification**.

#### 2. The load multiplies

**Before (single-shard query):** 1 request touches 1 shard.

**After (scatter-gather):** 1 request touches **10 shards**.

At 1,000 such queries per second, **each shard** gets 1,000 requests per second, as if you had **no sharding at all** for those queries. Adding shards **doesn't reduce the load per shard**.

#### 3. Failure makes it fragile

If **one shard is down**, what should the query do?

- **Fail the whole query** (strict, but availability drops as shards increase).
- **Return partial results** (available, but possibly wrong without telling the user).

The chance that all 10 shards are up is lower than the chance that one is up.

#### 4. Merging is real work

The router has to combine results:

- **Sorting** across shards.
- **Aggregates:** `SUM` and `COUNT` can be added up, but `AVG` needs sums **and** counts from each shard, and `MEDIAN` or `DISTINCT COUNT` are much harder.
- **Pagination** gets expensive (see below).

#### 5. More network and memory

Many round trips, many partial result sets held in memory, and more data over the wire.

### The pagination trap

**Query:** page 1,000 of results, 20 per page, sorted by date.

```
... ORDER BY created_at DESC LIMIT 20 OFFSET 19980
```

To get the right answer, **each shard** must return its top **20,000** rows (offset plus limit), because any of them might belong in the final page. The router then merges **200,000 rows** to keep 20.

**Fix:**

- Use **cursor pagination** (Day 2): "give me 20 rows after this timestamp and ID." Each shard returns only 20.
- Limit how deep users can page.

### Cross-shard joins

#### The problem

```
SELECT o.id, c.name
FROM orders o JOIN customers c ON c.id = o.customer_id;
```

If `orders` and `customers` live on **different shards** (or are sharded by different keys), the database **can't join locally**. It must move data across the network.

| Situation | Cost |
|---|---|
| **Both tables sharded by the same key** (such as `customer_id`) | **Cheap.** Matching rows are on the same shard, so each shard joins locally |
| **Sharded by different keys** | **Expensive.** Rows must be shipped between shards to match |
| **Big table joined with big table** | Very costly and slow, and may not be supported at all |

Many sharded systems (Cassandra, DynamoDB, Redis) **don't support joins** at all. Others, like Vitess and Citus, support them with limits.

### Cross-shard transactions

```
Transfer ₹100 from Account A (Shard 1) to Account B (Shard 2)
```

A normal database transaction can't span two machines. Options:

| Option | Meaning | Cost |
|---|---|---|
| **Two-phase commit (2PC)** | A coordinator asks all shards "can you commit?", then tells them to commit | Slow, blocks if the coordinator fails |
| **Saga** | A chain of local transactions, with "undo" steps if one fails (Week 2) | Eventual consistency, more code |
| **Design to avoid it** | Keep data that is changed together on the **same shard** | Needs thinking up front, but is the best option |

### Uniqueness and secondary indexes

**Uniqueness:** "email must be unique." If users are sharded by `user_id`, each shard can only check **its own** emails. Two users on **different shards** can both register `ravi@x.com`.

**Secondary indexes:** a query like `WHERE email = 'ravi@x.com'` has no shard key, so it scatter-gathers.

| Index type | How it works | Trade-off |
|---|---|---|
| **Local index** (each shard indexes its own rows) | Writes are cheap, but reads must ask **all shards** | Scatter-gather on reads |
| **Global index** (one index, itself sharded by the indexed column) | Reads hit **one** shard of the index, then one data shard | Writes update **two places**, possibly with a delay |

### The fixes: design so most queries hit one shard

#### Fix 1: Choose a shard key that matches your main queries

The #1 fix. If "show all orders for a customer" is the top query, shard by `customer_id`.

#### Fix 2: Co-locate related data

Shard tables that are joined or changed together by the **same key**.

```
customers   → sharded by customer_id
orders      → sharded by customer_id
order_items → sharded by customer_id   (follow the parent's key)
```

Now "a customer and all their orders and items" is **one shard**, with local joins and local transactions.

#### Fix 3: Denormalise (copy data in)

Store the customer's name on each order, so no join is needed.

```
orders(id, customer_id, customer_name, total)
```

Cost: copies must be kept in sync (Day 3).

#### Fix 4: Replicate small reference tables to every shard

Tables like `countries`, `currencies`, or `product_categories` are **small and rarely change**. Put a **full copy on every shard**, so joins with them are always local.

#### Fix 5: Application-side join

Run two steps in your code instead of one cross-shard join:

```
// 1. Get the orders (one shard)
List<Order> orders = orderRepo.findByCustomerId(42);

// 2. Collect the product IDs, then fetch them in ONE batched call
Set<Long> productIds = orders.stream()
    .map(Order::getProductId).collect(toSet());
Map<Long, Product> products =
    productRepo.findAllById(productIds);   // IN (...)

// 3. Combine in memory
```

**Watch out:** avoid doing one lookup per row (the N+1 problem from Day 3). Always **batch**.

#### Fix 6: A lookup (mapping) table for other keys

To find a user by email, keep a small table: `email → user_id`, sharded by `email`.

```
1. Look up email → user_id     (one shard of the mapping table)
2. Fetch user by user_id       (one shard of the users table)
```

Two single-shard hops instead of one scatter-gather. It must be kept in sync, so write it in the same flow (or through events).

#### Fix 7: Move analytics out of the sharded database

Reports like "total sales by region this month" touch every shard. Don't run them live on the production shards.

```
Shards → CDC / events → Data warehouse or search index
       → reports and dashboards
```

Warehouses (BigQuery, Snowflake, ClickHouse) are built for these queries. Production shards stay fast for user traffic.

#### Fix 8: Use a query router, but know its limits

Tools like **Vitess** (MySQL), **Citus** (PostgreSQL), and **mongos** (MongoDB) hide the sharding and do scatter-gather for you. They make cross-shard queries **possible**, but not **cheap**. The cost is still there.

### A scatter-gather example in Java

**Top 10 most expensive orders across all shards:**

```
List<Order> all = new ArrayList<>();

// scatter: ask every shard (in parallel) for its own top 10
List<CompletableFuture<List<Order>>> futures = shards.stream()
    .map(shard -> CompletableFuture.supplyAsync(
        () -> shard.findTop10ByPrice()))
    .toList();

// gather: collect and merge
for (var f : futures) {
    // timeout per shard
    all.addAll(f.get(500, TimeUnit.MILLISECONDS));
}

return all.stream()
    .sorted(Comparator.comparing(Order::getPrice).reversed())
    .limit(10)
    .toList();
```

Good practice here:

- Query shards **in parallel**, not one by one.
- Set a **timeout** per shard, and decide whether to fail or return partial results.
- Ask each shard for only **what it needs to contribute** (top 10, not everything).

### Summary: what to do with each kind of query

| Query type | Cost | What to do |
|---|---|---|
| Includes the shard key | One shard, cheap | The goal. Design for most queries to be like this |
| No shard key, rare, small | Scatter-gather | Acceptable, in parallel with timeouts |
| No shard key, frequent | Scatter-gather at scale, painful | Add a **lookup table or global index**, or change the shard key |
| Join on the same shard key | Local, cheap | Co-locate the tables |
| Join across different keys | Expensive | Denormalise, replicate small tables, or join in the app |
| Reports across everything | Very heavy | Send to a **warehouse** |
| Transaction across shards | 2PC or Saga | **Design data so changes stay on one shard** |

### Before/after: how an answer sounds

**Before**

> "We'll shard by user ID, and join tables as needed."

**After**

> "I'd shard users, orders, and order items by the same key, `customer_id`, so a customer's data and joins stay on one shard. Small reference tables like currencies get copied to every shard. Lookups by email go through a small email-to-user mapping table, so they hit one shard instead of scatter-gathering. Cross-customer reports are served from a data warehouse fed by CDC, so they never touch the production shards. Anything that still needs scatter-gather runs in parallel, with timeouts and cursor pagination."

### Remember this

- **Single-shard queries are fast and scale. Cross-shard queries are slow, costly, and fragile.**
- Scatter-gather: **latency = the slowest shard**, **load multiplies**, and **failures compound**.
- Avoid it by **choosing the shard key to match your queries**, **co-locating related data**, **denormalising**, and **copying small tables everywhere**.
- Use **lookup tables or global indexes** for other access paths, and a **warehouse** for analytics.
- **Keep data that changes together on one shard**, to avoid cross-shard transactions.

### Quick self-check

Users are sharded by `user_id`, and you need to find a user by **email** very often. A scatter-gather on every login is too slow. What do you do?

*(Answer: Create a **lookup table** that maps `email → user_id`, sharded by `email`. A login then needs two single-shard lookups: email to user ID, then user ID to the user, with no scatter-gather. Alternatively, use a **global secondary index** on email.)*

## Day 5 Wrap-up

### Day 5 is complete

You've covered all 6 concepts:

1. Vertical vs horizontal scaling
2. Replication (leader-follower, lag and failover, multi-leader and leaderless)
3. Partitioning and sharding (range, hash, directory, choosing a shard key)
4. Consistent hashing and virtual nodes
5. Hot keys, hot partitions, and rebalancing
6. Cross-shard queries and joins

### Practice for the rest of today (about 45 min)

- **Shard a users table for 500 million users.** Choose the shard key, the strategy (range, hash, or directory), and the number of shards. Then explain the **downside** of your choice.
- **Draw a consistent-hash ring** with 3 servers and a few keys. Show what happens when a **4th server** is added: which keys move, and from where.
- Write your one-page notes, one line per concept.

### You're done with Day 5 when

You can explain why a bad shard key can ruin a design.
