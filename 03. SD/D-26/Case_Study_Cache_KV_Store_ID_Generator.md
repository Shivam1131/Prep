# System Design Study Notes

**Day 26: Case Study, Distributed Cache, Key-Value Store, and Unique ID Generator**

## Syllabus for Day 26: Case Study, Distributed Cache, Key-Value Store, and Unique ID Generator

Today is three classic "build the infrastructure itself" problems. Instead of designing a product, you design the **building blocks** you've used all month: a **distributed cache** (like Redis Cluster or Memcached at scale), a **key-value store** (like Amazon's Dynamo or Cassandra), and a **unique ID generator** (like Twitter's Snowflake). They're smaller problems than a news feed or a video platform, so interviewers expect **more depth**: consistent hashing, replication, quorums, versioning, clocks. You've met each idea before (Days 5, 6, 10, 15); today you assemble them into complete designs.

Week 4 rhythm:

- **15 min:** read the problem and write down requirements and numbers.
- **45 min:** design it on your own, on paper, with no references.
- **30 min:** compare with a reference solution (Alex Xu, Hello Interview, or ByteByteGo) and note what you missed.
- **30 min:** write a one-page summary with the key trade-offs.

### Focus

- Design a distributed cache: partitioning with consistent hashing, replication, eviction, hot keys
- Design a key-value store: quorum reads/writes, versioning, conflict resolution, anti-entropy (concept level)
- Unique ID generation: UUID vs DB auto-increment vs Snowflake-style IDs, clock issues, sortability

### You're done when

You can explain availability vs consistency in the key-value store, and what R and W you'd choose (the key trade-off).

## Concept 1: Designing a Distributed Cache

### The idea in one line

A distributed cache spreads **key-value data held in memory** across many servers so applications get **sub-millisecond** reads at huge scale. The design questions are: **which server holds each key** (consistent hashing), **what happens when a server dies** (replication and failover), **what to throw away when memory is full** (eviction), and **how to survive a few extremely popular keys** (hot keys).

### Simple example: lockers at a big train station

A station has **thousands of luggage lockers** spread across many **locker banks**.

- To find your bag quickly, the locker number is worked out **from your ticket number** (hashing): no need to search every bank.
- When a **new bank** is added, only a **few** bags should need to move, not all of them (consistent hashing).
- Each important bag has a **copy** in a second bank, in case one bank's door jams (replication).
- When all lockers are full, the **bags left longest without being collected** are moved to storage (eviction, LRU).
- If a celebrity's bag is visited by **thousands of fans** a minute, one locker can't cope: you put **copies in several lockers** (hot keys).

### Step 1: Requirements

| Functional | Non-functional |
|---|---|
| `GET key`, `SET key value [TTL]`, `DELETE key` | **Latency:** p99 **< 1 ms** inside a data centre |
| TTL-based expiry | **Throughput:** millions of operations per second in total |
| Values from bytes to ~1 MB | **Scalable:** add nodes without downtime and with minimal data movement |
| Optional: atomic increments, data structures | **Highly available:** losing a node must not take the cache down |
|   | **Eventual consistency is acceptable** (it's a cache: the database is the source of truth) |

**Clarify early:** "Is this a **pure cache** (data can be lost and reloaded) or a **primary store**?" For a cache, availability and speed beat durability.

### Step 2: Estimates

| Item | Estimate |
|---|---|
| Data to cache | **10 TB** of hot data (keys + values + overhead) |
| Memory per node | ~**64 GB usable** (out of 128 GB, leaving headroom) |
| Nodes for data | 10 TB ÷ 64 GB ≈ **160 nodes** (×2 with one replica each ≈ **320**) |
| Traffic | **10 million ops/s** total → ~**60,000 ops/s per primary**: comfortable (a single Redis process handles ~100k+ simple ops/s) |
| Network | 10M ops/s × ~1 KB average ≈ **10 GB/s** across the cluster |

**Conclusion:** memory decides the node count; per-node throughput is fine **unless** traffic concentrates on a few keys (hot keys).

### Step 3: High-level design

```
App servers ──(cache client library: knows the hash ring)──→ cache nodes
                                                    or
App servers ──→ proxy layer (twemproxy / Envoy / mcrouter) ──→ cache nodes

Cluster config (which nodes, which ranges/slots) kept in a coordinator
(ZooKeeper/etcd, or gossip among nodes, as in Redis Cluster)

Node: in-memory hash table + eviction structure (LRU/LFU) + TTL index
      + replica(s) on other nodes / racks / zones
```

| Routing option | How | Trade-off |
|---|---|---|
| **Client-side routing** (smart client) | Client library hashes the key and talks to the right node directly | Fastest (no extra hop); every client must know the topology |
| **Proxy** | Clients talk to a proxy that routes | Simple clients, central control; extra hop |
| **Server-side redirect** (Redis Cluster) | Any node accepts; if wrong, replies `MOVED` to the right one; clients cache the slot map | Self-correcting topology |

### Deep dive 1: partitioning with consistent hashing (Day 5)

```
Naive:  node = hash(key) % N  → add 1 node, almost EVERY key moves → mass cache misses

Consistent hashing:
  - hash nodes onto a ring (0 .. 2^32), each node with many VIRTUAL NODES (e.g. 100 to 200)
  - a key belongs to the first node clockwise from hash(key)
  - add/remove a node → only ~1/N of keys move
```

| Detail | Why |
|---|---|
| **Virtual nodes** | Spread each server's ownership in many small arcs: even load, and when a node leaves, its keys spread over **all** others, not one neighbour |
| **Weighted vnodes** | Bigger servers get more vnodes |
| **Alternative: hash slots** (Redis Cluster: **16,384 slots**) | `slot = CRC16(key) mod 16384`; slots assigned to nodes; resharding moves **whole slots**. Same goal, simpler bookkeeping |
| **Hash tags** (`{user:42}:profile`) | Force related keys into the same slot for multi-key operations |

### Deep dive 2: replication and failover

| Topic | Approach |
|---|---|
| **Replicas** | Each primary has **1 or 2 replicas** on **different racks/zones** |
| **Replication** | **Asynchronous** (fast writes): a failover may lose the last few writes. Acceptable for a cache |
| **Failure detection** | Heartbeats/gossip; a **majority** of primaries (or sentinels) must agree a node is down before failover (Day 10: avoid split brain) |
| **Failover** | Promote a replica; clients refresh the topology (`MOVED`, or the coordinator pushes a new map) |
| **Reads from replicas** | Optional, for read-heavy keys; may return slightly stale data |
| **Warm-up after failure** | A new empty node causes a burst of misses: **gradual** traffic shift, or warm it from the replica |

### Deep dive 3: eviction and expiry (Day 6)

| Policy | Evicts | Good for |
|---|---|---|
| **LRU** (least recently used) | Keys not accessed for the longest time | General purpose: the usual default |
| **LFU** (least frequently used) | Keys accessed least often (with decay) | Workloads with stable popular keys; resists one-off scans |
| **TTL-based** (`volatile-*` in Redis) | Only keys with an expiry | Mixed caches where some keys must never be evicted |
| **Random** | Random keys | Cheap; surprisingly decent |
| **FIFO** | Oldest inserted | Rarely the best choice |

| Implementation detail | Detail |
|---|---|
| **Approximate LRU** | Exact LRU needs a linked list update on every read; Redis **samples** a few keys and evicts the oldest of the sample: nearly as good, far cheaper |
| **Expiry** | **Lazy** (check TTL on access) + **active** (background job samples expiring keys) |
| **Memory limit** | `maxmemory` with headroom for fragmentation and replication buffers |
| **TTL jitter** | Avoid many keys expiring at the same moment (cache stampede, Day 6) |

### Deep dive 4: hot keys

A single key (a celebrity's profile, a flash-sale product) getting **hundreds of thousands of reads per second** overloads **one** node, no matter how many nodes you have.

| Technique | How |
|---|---|
| **Detect** | Per-key access sampling, Count-Min Sketch, Redis `--hotkeys` (LFU), client-side metrics |
| **Local (near) cache** in app servers | Keep hot keys in process memory for a few seconds (Caffeine): most reads never leave the app |
| **Replicate the hot key** | Store copies under `key#1 ... key#N` on different nodes; readers pick one at random; writers update all |
| **Read from replicas** | Spread reads of hot keys across the primary and its replicas |
| **Request coalescing** (single-flight) | When a hot key expires, only **one** request reloads it; others wait for that result (Day 6) |
| **Hot writes** (counters) | Shard the counter into sub-keys, sum on read (Day 20) |

**Hot big values** (a 1 MB value read 50,000 times a second = 50 GB/s) also saturate a node's **network**: split large values, compress, or move them to a CDN.

### Before/after: how an answer sounds

**Before**

> "We'll use a cache cluster with hash(key) mod N to find the server."

The interviewer will ask, "What happens to your hit ratio when you add one server to 100?"

**After**

> "Keys map to nodes through consistent hashing with about 150 virtual nodes per server, or Redis-style hash slots, so adding a server moves only about 1% of keys and its load spreads evenly. With 10 TB of hot data at 64 GB usable per node, that's about 160 primaries, each with an asynchronous replica in another zone; failure detection needs a majority, and clients refresh the slot map on failover. Eviction is sampled LRU with TTL jitter, and hot keys are handled with a short-lived local cache in app servers, replicated copies of the hottest keys, and single-flight reloads. It's a cache, so I accept losing the last few writes on failover in exchange for speed."

### Remember this

- Requirements: **sub-ms latency, millions of ops/s, scale out, available; durability not required**.
- **Memory** decides node count; **hot keys** decide whether one node melts.
- **Consistent hashing with virtual nodes** (or **hash slots**): adding a node moves ~**1/N** keys.
- Routing: **smart client**, **proxy**, or **server redirect** (`MOVED`).
- **Async replicas** in other zones, **majority-based failover**, gradual warm-up.
- Eviction: **sampled LRU/LFU**, lazy + active expiry, **TTL jitter**.
- **Hot keys:** detect, **local cache**, **replicated copies**, replica reads, **single-flight**, sharded counters.

### Quick self-check

A cache cluster of 100 nodes uses `hash(key) % 100`. During a traffic peak, one node fails and the routing is changed to `% 99`. The database is immediately overwhelmed. Why, and what should the design use instead?

*(Answer: Changing the modulus from 100 to 99 **remaps almost every key** to a different node, so nearly the **entire cache becomes cold at once**: every request misses and falls through to the **database** at peak load (a cache stampede across the whole cluster). Use **consistent hashing with virtual nodes** (or fixed **hash slots** reassigned to other nodes), so only the failed node's ~1% of keys move; better still, **promote that node's replica**, so even those keys stay warm. Add **request coalescing** and **rate limiting** in front of the database to survive the remaining misses.)*

## Concept 2 (Part 1 of 2): Designing a Key-Value Store, Partitioning, Replication, and Quorums

### The idea in one line

A distributed **key-value store** keeps data **durably** across many machines and serves `get(key)` and `put(key, value)` at scale. In the **Dynamo** design (Amazon's 2007 paper, the basis of Cassandra, Riak and others), data is **partitioned** with consistent hashing, **replicated** to **N** nodes, and every read and write goes to **R** and **W** of those replicas. Choosing **R and W** is choosing your place between **availability** and **consistency**: today's key trade-off.

### Simple example: a family recipe kept in three notebooks

A family keeps its precious recipes in **three notebooks** in three houses (N = 3).

- When someone updates a recipe, they phone **at least two** houses to update their notebooks before saying "done" (W = 2).
- When someone needs a recipe, they phone **two** houses and use the **newer** version (R = 2).
- Because 2 + 2 > 3, at least one house they ask **must** have the latest update (Day 10).
- If they'd rather never be told "sorry, can't save it right now" even when two houses are unreachable, they could update just **one** notebook (W = 1), but then a later reader might find an **old** recipe.

### Step 1: Requirements

| Functional | Non-functional |
|---|---|
| `put(key, value)`, `get(key)`, `delete(key)` | **Scalable** to petabytes and millions of ops/s by adding nodes |
| Values up to ~1 MB (bigger objects go to object storage) | **Highly available**: keep accepting writes during node failures (and partitions, if chosen) |
| Optional: TTL, conditional writes | **Tunable consistency** per request |
|   | **Durable**: acknowledged writes survive failures |
|   | Low latency: single-digit milliseconds |

**Clarify the consistency need:** "Shopping carts and sessions can tolerate conflicts; balances can't." The same store can serve both if consistency is **tunable**.

### Step 2: Estimates

| Item | Estimate |
|---|---|
| Data | **100 TB** of logical data × replication **N = 3** = **300 TB** on disk |
| Per node | ~**4 TB** usable SSD → **~75 nodes** (plus headroom → ~100) |
| Traffic | **1 million ops/s** (70% reads) → ~10k ops/s per node, and each op touches R or W replicas → ~30k replica ops/s per node: fine for SSD + LSM storage |
| Key/value size | ~100 B keys, ~1 KB values |

### Step 3: High-level design

```
Client ──→ any node (or a partition-aware client) = COORDINATOR for that request
             │ hash(key) on the ring → preference list: the N nodes clockwise
             ├──→ replica A ┐
             ├──→ replica B ├── write: wait for W acks; read: wait for R replies
             └──→ replica C ┘
Each node: commit log (WAL) + memtable + SSTables (LSM tree, Day 15) + Bloom filters
Cluster membership & failure detection: gossip (Day 10)
Background: hinted handoff, read repair, Merkle-tree anti-entropy (Part 2)
```

| Component | Role |
|---|---|
| **Partitioning** | Consistent hashing with **virtual nodes** (Concept 1, Day 5) |
| **Replication** | Each key stored on the **N** next distinct physical nodes on the ring, spread across **racks/zones** (the **preference list**) |
| **Coordinator** | The node that receives the request (or the first in the preference list) sends it to the replicas and gathers responses |
| **Storage engine** | **LSM tree**: fast writes, compaction, Bloom filters (Day 15) |
| **Membership** | **Gossip** spreads who's alive and who owns what (Day 10); no single master |
| **Leaderless** | Any replica can accept a write: no failover pause, high availability |

### Quorum reads and writes (Day 10 recap, applied)

```
N = number of replicas per key
W = replicas that must acknowledge a write before success
R = replicas that must answer a read

R + W > N  → every read overlaps the latest successful write (on at least one replica)
```

| Setting (N = 3) | Behaviour |
|---|---|
| **W = 2, R = 2** | Read-your-latest-write in normal operation; tolerates **1** replica down for both reads and writes. **The common default** |
| **W = 3, R = 1** | Fast reads; a write fails if **any** replica is down |
| **W = 1, R = 3** | Fast writes; a read fails if any replica is down |
| **W = 1, R = 1** | **Maximum availability and speed**, but reads can be **stale**; conflicts more likely |
| **W = 3, R = 3** | Strongest overlap, lowest availability: rarely sensible |

#### Sloppy quorum and hinted handoff

If some of the key's **home** replicas are down, a **sloppy quorum** accepts writes on **other healthy nodes** (the next ones on the ring), which keep a **hint** ("this belongs to node C") and hand it over when C returns. This keeps writes **available** during failures, at the cost of the R + W > N **overlap guarantee** (the read set may not include the temporary node).

### The key trade-off: availability vs consistency, and which R and W to choose

#### Where the trade-off comes from

During a **network partition** or several node failures (Day 4: CAP; Day 10: partial failure), the replicas you need may be unreachable. The store must either:

| Choice | Behaviour | Example settings |
|---|---|---|
| **Favour consistency** | **Refuse** reads/writes that can't reach enough replicas | Strict quorum **W = 2, R = 2** (no sloppy quorum), or **W = N** for writes |
| **Favour availability** | **Accept** them on whatever replicas (or stand-ins) are reachable, and **resolve conflicts later** | **W = 1, R = 1**, **sloppy quorums** with hinted handoff |

Even **without** partitions, the choice shows up as **latency vs freshness** (PACELC): waiting for more replicas is slower but fresher.

#### What I'd choose, and why

| Use case | N, W, R | Reasoning |
|---|---|---|
| **General purpose default** | **N = 3, W = 2, R = 2** (strict, **LOCAL_QUORUM** per region) | R + W > N gives read-your-writes in normal operation; survives **1** replica failure for both reads and writes; balanced latency |
| **Shopping cart, session data, "likes"** (must always accept writes; merging is acceptable) | **N = 3, W = 1 (sloppy), R = 2** | Never reject "add to cart"; conflicts merged (union of items); stale reads are tolerable |
| **Read-heavy, rarely changing data** (product catalogue) | **N = 3, W = 3, R = 1** | Fastest reads; writes are rare and can retry if a node is down |
| **Write-heavy telemetry / logs** | **N = 3, W = 1, R = 1** | Throughput first; occasional staleness irrelevant |
| **Anything that must never be wrong** (balances, uniqueness, inventory) | Don't rely on quorums alone | Use **lightweight transactions** (Paxos-based compare-and-set, like Cassandra's LWT) or a **consensus/strongly consistent** store (Day 20, Day 24) |
| **Multi-region** | **N = 3 per region**, **LOCAL_QUORUM** for both | Fast, consistent within a region; other regions catch up asynchronously |

#### How to say it in an interview

> "This is the availability versus consistency trade-off. With three replicas, I'd default to W = 2 and R = 2 within a region: every read overlaps the latest successful write, and both reads and writes survive one replica failing. If a use case must accept writes no matter what, like a shopping cart, I'd use W = 1 with sloppy quorums and hinted handoff, and accept that concurrent writes create conflicts that are merged later and that reads may be briefly stale. For read-heavy, rarely updated data, W = 3 and R = 1. And I'd be clear that quorums aren't linearizable: concurrent writes, partial failures and sloppy quorums can still surprise you, so anything like a balance or a unique username needs a compare-and-set with consensus behind it, not just a quorum."

### Before/after: how an answer sounds

**Before**

> "We'll replicate each key three times so it's consistent and available."

The interviewer will ask, "Consistent and available during a partition? Which reads and writes wait for which replicas?"

**After**

> "Each key lives on three replicas chosen from the consistent-hash ring across three zones. The coordinator sends writes to all three and waits for two acknowledgements, and reads ask all three and wait for two, so R + W > N and reads see the latest successful write in normal operation while tolerating one replica down. For the cart we deliberately relax this to W = 1 with sloppy quorums, so adding to a cart never fails, and resolve conflicts on read. During a partition, strict-quorum requests on the minority side fail rather than return possibly wrong data: that's choosing consistency for those keys."

### Remember this

- KV store (Dynamo-style): **consistent hashing + vnodes**, **N replicas** across racks/zones, **any node coordinates**, **LSM storage**, **gossip** membership, **leaderless**.
- **Quorums:** W acks for writes, R replies for reads; **R + W > N** → overlap.
- **Sloppy quorum + hinted handoff**: writes stay available when home replicas are down, but overlap isn't guaranteed.
- **Key trade-off:** favour **consistency** (strict quorums, refuse when not enough replicas) or **availability** (small W/R, sloppy quorums, resolve conflicts later).
- Default **N = 3, W = 2, R = 2 (LOCAL_QUORUM)**; carts **W = 1, R = 2**; read-heavy **W = 3, R = 1**; telemetry **W = 1, R = 1**; balances need **consensus / CAS**, not just quorums.

### Quick self-check

With N = 3, W = 2, R = 2, a client writes `x = 5`. The write succeeds on replicas A and B, but C is down. Then A fails, and C comes back without having received the write. A read now goes to B and C. What does it return, and how does the store make C correct?

*(Answer: The read contacts **B (x = 5, newer version)** and **C (old value)**. The coordinator compares **versions** and returns the **newer** value, **5** (R + W > N guaranteed B overlaps the write). It then performs **read repair**: writes the newer value back to C. Separately, if a **hint** was stored for C while it was down (hinted handoff), it's delivered when C returns, and periodic **Merkle-tree anti-entropy** would also find and fix the difference (Part 2).)*

## Concept 2 (Part 2 of 2): Versioning, Conflict Resolution, and Anti-Entropy

### The idea in one line

Because a leaderless store lets **several replicas accept writes**, two clients can update the same key **concurrently**, and replicas can **drift apart** after failures. The store needs **versioning** to tell "newer" from "concurrent," a **conflict resolution** rule (last-writer-wins, merge, or ask the application), and **anti-entropy** mechanisms (read repair, hinted handoff, Merkle-tree comparison) that bring replicas back in line in the background.

### Simple example: two people editing a shared shopping list offline

Asha and Ben share a shopping list on their phones. Both are offline on the Underground.

- Asha adds "milk." Ben adds "bread." Neither saw the other's change.
- When they come back online, the app sees **two versions that don't descend from each other** (concurrent).
- A naive app keeps whichever **arrived last**: one item is lost (last-writer-wins).
- A smart app knows it's a **list** and **merges**: "milk, bread" (application-level merge / CRDT).
- Later, the app quietly checks that both phones' lists match, and fixes any difference (anti-entropy).

### Versioning: knowing what's newer

| Method | How | Detects concurrency? | Notes |
|---|---|---|---|
| **Timestamps** (last-writer-wins) | Each write carries a timestamp; highest wins | **No**: concurrent writes look ordered | Simple; **clock skew** can make an older write "win"; **silently loses** concurrent updates (Day 10). Cassandra's default |
| **Version numbers** per key (single writer) | Increment on each write | Only with a single writer | Works with a leader, not leaderless writes |
| **Vector clocks / version vectors** | A list of counters, one per replica (or client) that coordinated writes: `{A:3, B:1}` | **Yes** | Dynamo and Riak. Can compare: newer, older, or **concurrent** (Day 10) |
| **Dotted version vectors** | A refinement that avoids false conflicts | Yes | Riak |
| **Hybrid logical clocks** | Physical time + logical counter | Partly | Used by distributed SQL (Day 10) |

#### Vector clocks in a key-value store

```
1. Client writes cart = [milk] via node A            → version {A:1}
2. Client reads {A:1}, writes [milk, eggs] via A     → {A:2}           (descends from {A:1})
3. Partition. Client X writes [milk, eggs, bread] via B, based on {A:2} → {A:2, B:1}
              Client Y writes [milk, eggs, tea]   via C, based on {A:2} → {A:2, C:1}
4. Read sees {A:2, B:1} and {A:2, C:1}: neither ≥ the other → CONCURRENT siblings
   → return BOTH to the client (or merge) → client writes [milk, eggs, bread, tea]
     with context {A:2, B:1, C:1} → new version supersedes both
```

| Practical detail | Why |
|---|---|
| **Read returns the version context**; the client sends it back on write | So the store knows which versions the new write replaces |
| **Prune** old entries in large vectors | Vectors grow with the number of coordinators |
| **Siblings** | Concurrent versions kept until resolved |

### Conflict resolution strategies

| Strategy | How | Good for | Risk |
|---|---|---|---|
| **Last-writer-wins (LWW)** | Highest timestamp wins | Data where losing a concurrent update is acceptable (profile photo, "last seen") | **Silent data loss**; clock skew |
| **Application merge on read** | Store returns siblings; the app merges with domain logic | Shopping carts (union), documents | More client complexity; deleted items can "come back" without tombstones |
| **CRDTs** (conflict-free replicated data types) | Data types whose merges are mathematically guaranteed to converge: counters (G-Counter, PN-Counter), sets (OR-Set), registers, maps | Counters, likes, sets, collaborative editing | Only works for data that fits these types |
| **Avoid conflicts** | Route all writes for a key to one replica/region (home region, Day 17), or use **compare-and-set** with consensus (LWT) | Money, inventory, uniqueness | Lower availability for those keys |

**In an interview:** "Default to LWW only where losing a concurrent update is harmless. For carts, keep siblings and merge with a union (with tombstones for removals) or use an OR-Set CRDT. For counters, use CRDT counters. For anything where conflicts are unacceptable, avoid them with a single writer or compare-and-set."

### Anti-entropy: bringing replicas back in sync

Replicas diverge when writes miss a node (down, slow, partitioned). Three mechanisms repair them (Day 10):

| Mechanism | When it runs | How | Covers |
|---|---|---|---|
| **Read repair** | During reads | Coordinator sees replicas with different versions, returns the newest, and **writes it back** to stale replicas | Keys that are **read** |
| **Hinted handoff** | When a down node returns | A stand-in node stored writes with a **hint**; it delivers them to the owner | Short outages |
| **Merkle-tree anti-entropy** | Periodically in the background | Replicas build **hash trees** over key ranges, compare roots, then descend only into differing branches, and exchange just the differing keys | **Everything else**: keys never read, long outages, lost hints |

```
Merkle tree over a key range:
            root = H(H12 + H34)
           /                  \
     H12 = H(H1+H2)       H34 = H(H3+H4)
     /        \            /        \
   H1          H2        H3          H4      ← hashes of small key ranges (buckets)
Two replicas compare roots: equal → in sync. Different → compare children,
recurse only into mismatching subtrees → transfer only the few differing keys.
```

| Practical point | Detail |
|---|---|
| **Cost** | Building trees means reading data: run **incrementally**, throttled, off-peak |
| **Granularity** | Per vnode/key range, so trees are small and repairs are local |
| **Tombstones** | Deletes are tombstones; they must reach every replica **before** they're purged (`gc_grace_seconds`), otherwise deleted data **resurrects** (Day 15). Regular repair is essential |

### Failure detection and membership

| Piece | Approach |
|---|---|
| **Membership** | **Gossip**: nodes exchange membership and ring ownership every second (Day 10) |
| **Failure detection** | **Phi accrual** or **SWIM**-style suspicion, not a single fixed timeout (Day 10) |
| **Temporary vs permanent failure** | Temporary: hinted handoff, keep ownership. Permanent: an operator (or automation) **removes** the node, ranges are **re-replicated** to others |
| **Adding nodes** | New node takes over vnodes; data streams from existing replicas; ring updated via gossip |

### The storage engine on each node (Day 15)

```
write → commit log (fsync, sequential) → memtable → flushed to SSTables
read  → memtable → Bloom filters → SSTables (newest first) → merge versions
compaction merges SSTables, drops overwritten values and expired tombstones
```

An **LSM tree** fits a KV store's write-heavy, append-friendly workload; **Bloom filters** keep point reads to about one disk read.

### Putting the KV store together

```
put(k, v, context):
  coordinator = first healthy node in k's preference list
  new version = increment coordinator's entry in the vector clock (from context)
  send to N replicas (sloppy: substitutes with hints if some are down)
  success after W acks

get(k):
  ask N replicas (or R + a few for speed), wait for R replies
  compare versions: one newest → return it; concurrent → return siblings (or merge/LWW)
  read repair stale replicas in the background

background: hinted handoff on recovery, Merkle-tree repair, compaction, gossip
```

### Before/after: how an answer sounds

**Before**

> "If two writes conflict, we keep the latest one."

The interviewer will ask, "Latest by whose clock? And what happens to the other customer's item in the cart?"

**After**

> "Each value carries a version vector, so the store can tell whether one version descends from another or whether they're concurrent. For the cart, concurrent versions are kept as siblings and merged on read with a union, with tombstones so removed items don't reappear, or modelled directly as an OR-Set CRDT; for 'last seen' fields, last-writer-wins is fine. Replicas converge through read repair on every read, hinted handoff when a node returns, and periodic Merkle-tree comparisons per key range that transfer only differing keys, which also spreads tombstones before they're purged."

### Remember this

- **Versioning:** timestamps (LWW, can't detect concurrency, clock skew) vs **vector clocks** (detect **concurrent** writes; siblings).
- **Conflict resolution:** **LWW** where loss is harmless; **application merge** (carts); **CRDTs** (counters, sets); **avoid conflicts** with a single writer or **compare-and-set** for money and uniqueness.
- **Anti-entropy:** **read repair** (on reads), **hinted handoff** (after short outages), **Merkle trees** (background, only differing ranges). Repair before **tombstones** are purged.
- **Gossip** membership, **phi accrual/SWIM** detection; temporary vs permanent failure.
- Node storage: **LSM tree + Bloom filters**.

### Quick self-check

A store uses last-writer-wins with server timestamps. Node B's clock is 3 seconds fast. A user removes an item from their cart via node A at 10:00:01 (real time), just after adding it via node B at 10:00:00 (real time). What does the user see, and how would you fix it?

*(Answer: B stamps the "add" as **10:00:03** (its fast clock), and A stamps the later "remove" as **10:00:01**. LWW keeps the **higher timestamp**, the "add," so the removed item **reappears**: the user's latest action is silently lost because of **clock skew**. Fixes: use **version vectors** so the store sees the remove **descends from** the add (the client sent the add's version context with the remove), not a concurrent write; model the cart as an **OR-Set CRDT** (removes win over the adds they observed); or route a user's cart writes to a **single home replica** so ordering comes from one place. Also keep clocks tightly synchronised, but never rely on that alone.)*

## Concept 3: Designing a Unique ID Generator

### The idea in one line

Large systems need **unique IDs** for orders, posts, messages and events, generated by **many servers at once**, very fast, without collisions, and ideally **sortable by time**. The options trade **coordination** against **size** and **ordering**: **DB auto-increment** (simple, but a bottleneck and guessable), **UUIDs** (no coordination, but large and random), and **Snowflake-style IDs** (64-bit, time-ordered, no coordination per ID, but dependent on **clocks** and **worker IDs**).

### Simple example: numbering tickets at a festival

A festival needs to number tickets sold at **many booths**.

- **One central counter** (DB auto-increment): every booth phones the office for the next number. Numbers are neat and in order, but the phone line is a bottleneck, and if the office is closed, nobody can sell.
- **Random codes** (UUID): each booth prints a long random code. No phone calls, practically no duplicates, but codes are long and say nothing about **when** the ticket was sold.
- **Booth + time + counter** (Snowflake): each ticket number is "**time of sale** + **booth number** + **a counter within that second**." No phone calls, numbers roughly in time order, and short. But if a booth's **clock** is wrong, or two booths use the **same booth number**, you get trouble.

### Requirements

| Requirement | Why |
|---|---|
| **Unique** across all generators, forever | The whole point |
| **High throughput**: e.g. **100,000+ IDs/s** in total | Every event needs one |
| **Low latency**, no network call per ID ideally | IDs are on the hot path |
| **Highly available**: generating IDs must not depend on one server |   |
| **Roughly time-sortable** (often) | Pagination by ID, time-ordered storage, debugging |
| **Compact**: fits in **64 bits** (often) | Smaller indexes, faster joins, fits a `BIGINT` |
| **Not guessable** (sometimes) | Public IDs in URLs shouldn't leak counts or allow enumeration |

### Option 1: database auto-increment

```
INSERT INTO orders (...) VALUES (...) RETURNING id;   -- 1, 2, 3, ...
```

| Pros | Cons |
|---|---|
| **Simple**, compact, strictly increasing | **Single point of contention**: one database issues every ID |
| Human-friendly | Doesn't work across **shards** without coordination |
|   | **Guessable** and leaks business volume (`/orders/104233`) |
|   | ID only known **after** the insert |

**Scaling tricks:**

| Trick | How | Trade-off |
|---|---|---|
| **Multiple DBs with offsets** (Flickr's "ticket servers") | Server 1 issues odd numbers, server 2 even (`auto_increment_increment = 2`) | No longer globally ordered; adding servers is awkward |
| **Range / block allocation** (Hi/Lo, segment) | Each app server **leases a block** (e.g. 10,000 IDs) from a counter table, then hands them out from memory | Very fast, few DB calls; IDs not strictly time-ordered across servers; a crash wastes part of a block (fine). Used by Day 7's URL shortener |

### Option 2: UUIDs

| Version | What it is | Notes |
|---|---|---|
| **UUIDv4** | **122 random bits** | No coordination at all; collisions practically impossible; **random order** hurts B-tree indexes (inserts land everywhere: page splits, cache misses, Day 15) |
| **UUIDv1** | Timestamp + MAC address | Leaks the machine identity; awkward byte order for sorting |
| **UUIDv7** (RFC 9562, 2024) | **48-bit Unix millisecond timestamp** + random bits | **Time-ordered** and still coordination-free: inserts are mostly sequential, good for indexes. A strong modern default when 128 bits is acceptable |
| **ULID** | 48-bit time + 80-bit randomness, base32 text | Similar idea to UUIDv7, popular before it |

| Pros | Cons |
|---|---|
| **No coordination**, generated anywhere (even on clients/offline) | **128 bits**: twice a `BIGINT`, bigger indexes and foreign keys |
| Unguessable (v4) | **v4 is unordered**: poor index locality, no time sorting |
| v7: time-ordered too | Strings (36 chars) if stored as text: store as binary |

### Option 3: Snowflake-style IDs (Twitter, 2010)

```
64-bit ID:
┌─┬──────────────────────────────────────────┬────────────┬──────────────┐
│0│ 41 bits: milliseconds since custom epoch │ 10 bits:   │ 12 bits:     │
│ │ (~69 years of range)                     │ worker ID  │ sequence     │
│ │                                          │ (1,024)    │ (4,096/ms)   │
└─┴──────────────────────────────────────────┴────────────┴──────────────┘
sign bit unused (keeps IDs positive)
```

| Part | Meaning |
|---|---|
| **Timestamp (41 bits)** | Milliseconds since a **custom epoch** (e.g. the company's launch date), so it lasts ~69 years |
| **Worker ID (10 bits)** | Up to **1,024** generators (often split into 5 bits datacentre + 5 bits machine) |
| **Sequence (12 bits)** | Up to **4,096 IDs per millisecond per worker** → ~4 million IDs/s per worker |

```
// Simplified generator (per process; synchronized for clarity)
long nextId() {
    long now = currentMillis();
    if (now < lastTs) throw new ClockMovedBackwardsException(lastTs - now);
    if (now == lastTs) {
        seq = (seq + 1) & 4095;
        if (seq == 0) now = waitUntilNextMillis(lastTs);   // 4,096 used this ms
    } else {
        seq = 0;
    }
    lastTs = now;
    return ((now - EPOCH) << 22) | (workerId << 12) | seq;
}
```

| Pros | Cons |
|---|---|
| **64-bit**: fits `BIGINT`, compact indexes | Depends on **clocks** (below) |
| **Roughly time-sortable** (k-sorted): good for B-trees, pagination by ID, time ranges | Needs **unique worker IDs** (coordination at startup) |
| **No network call per ID**: generated locally, millions/s | Reveals creation time and rough volume |
| Extract the creation time from the ID | Ordering is only **roughly** global (clock differences between workers) |

**Used widely:** Twitter (Snowflake), Discord, Instagram (a variant generated inside PostgreSQL per shard: timestamp + shard ID + sequence), Sony's Sonyflake, Baidu's UidGenerator, and many Java libraries.

#### Clock issues

| Problem | Effect | Mitigation |
|---|---|---|
| **Clock moves backwards** (NTP correction, VM migration, leap second smearing) | Could generate an ID **smaller** than earlier ones, or a **duplicate** (same ms, same worker, same sequence) | Detect `now < lastTs`: **wait** if small, otherwise **refuse** and alert (take the worker out of rotation); use **monotonic** time sources with care; some implementations borrow "future" milliseconds briefly |
| **Clock skew between workers** | IDs from different machines aren't strictly ordered | Accept **k-sortedness** (sorted within a few ms); don't use IDs for strict global ordering (Day 10) |
| **NTP step changes** | Sudden jumps | Configure NTP to **slew** (adjust gradually) instead of step; use chrony; monitor offset |
| **Restart within the same millisecond** | Sequence resets → possible duplicate | Persist last timestamp, or wait a few ms after startup |

#### Assigning worker IDs

| Method | Notes |
|---|---|
| **Static config** | Simple, error-prone at scale (two pods with the same ID = duplicates) |
| **ZooKeeper / etcd** sequential or leased nodes | Each instance gets a **unique, leased** worker ID at startup; released when it dies (with a delay before reuse) |
| **Kubernetes StatefulSet ordinal** | `pod-0`, `pod-1`... unique per StatefulSet |
| **Database table** of leases | Claim a free ID with a conditional update and a heartbeat (Day 20) |

### Comparing the options

|   | DB auto-increment | Block allocation | UUIDv4 | UUIDv7 / ULID | Snowflake |
|---|---|---|---|---|---|
| Size | 64-bit | 64-bit | 128-bit | 128-bit | **64-bit** |
| Coordination per ID | **Yes** (DB) | Rare (per block) | **None** | **None** | **None** (worker ID at startup) |
| Time-sortable | Yes (single DB) | Roughly | **No** | **Yes** | **Roughly (k-sorted)** |
| Index friendliness | Excellent | Good | **Poor** | Good | **Good** |
| Clock dependence | No | No | No | Mild (ms timestamp) | **Yes** |
| Guessable | **Yes** | Yes | No | Partly (time visible) | Partly (time visible) |
| Throughput | Limited by one DB | High | Unlimited | Unlimited | ~4M/s per worker |
| Best for | Small systems, single DB | Simple scaling (URL shortener) | Opaque public tokens, idempotency keys | Modern default when 128 bits is OK | **High-scale internal IDs** (posts, messages, orders) |

**A good interview answer:** "For internal IDs at scale I'd use Snowflake-style 64-bit IDs: time-sortable, compact, generated locally at millions per second, with worker IDs leased from etcd and protection against clocks moving backwards. If 128 bits is fine and I want zero coordination, UUIDv7. For anything public and guessable-sensitive, an opaque random token mapped to the internal ID."

### Before/after: how an answer sounds

**Before**

> "We'll use auto-increment IDs from the database."

The interviewer will ask, "With 64 shards and 200,000 inserts a second? And customers can guess other order numbers?"

**After**

> "A single auto-increment sequence would be a bottleneck across 64 shards and leaks order volume. I'd use Snowflake-style 64-bit IDs: 41 bits of milliseconds since our epoch, 10 bits of worker ID leased from etcd at startup, and a 12-bit sequence, giving up to 4,096 IDs per millisecond per worker with no network call. They're roughly time-ordered, so B-tree inserts stay sequential and we can paginate by ID. If the clock goes backwards, the generator waits for small drifts and refuses for larger ones, taking itself out of rotation, and NTP is set to slew rather than step. Public URLs use a separate random token, so IDs can't be enumerated."

### Remember this

- Requirements: **unique, fast, available, often time-sortable, compact, sometimes unguessable**.
- **Auto-increment:** simple and ordered, but a **bottleneck**, shard-unfriendly, **guessable**. Scale with **offsets** or **block allocation**.
- **UUIDv4:** no coordination, **128-bit, random order** (index-unfriendly). **UUIDv7/ULID:** time-ordered UUIDs, a strong modern default.
- **Snowflake:** **41-bit time + 10-bit worker + 12-bit sequence** = 64-bit, **k-sorted**, local generation, **4,096/ms per worker**.
- **Clock issues:** backwards clocks (wait or refuse), skew (only roughly ordered), NTP slewing, restart safety.
- **Worker IDs:** leased from **etcd/ZooKeeper**, StatefulSet ordinals, or a DB lease table; never duplicated.

### Quick self-check

Two pods of your ID service accidentally start with the same worker ID. What can go wrong, and how do you prevent it?

*(Answer: Both pods generate IDs with the **same worker bits**, so whenever they issue an ID in the **same millisecond** with the **same sequence number**, they produce **identical IDs**: duplicate primary keys, overwritten records, or failed inserts. Prevent it by **leasing** worker IDs from a coordinator (etcd/ZooKeeper lease or sequential node, or a DB row claimed with a conditional update and heartbeat) so each live instance holds a **unique** ID, releasing it only when the lease expires (and waiting before reuse); or deriving it from a **StatefulSet ordinal**. Add a safety net: **unique constraints** on primary keys and an alert on duplicate-key errors.)*

## Concept 4: Presenting These Designs, Comparing with References, and One-Page Summaries

### The idea in one line

These three problems are **smaller** than a news feed or a video platform, so the interviewer expects you to go **deeper into mechanisms**: how the ring works, what exactly happens on a quorum read, how a vector clock detects a conflict, what bits are in an ID. Present each as a short, structured story, and always land the **key trade-off**: availability vs consistency, and your choice of **R and W**.

### Simple example: explaining how a watch works

If someone asks you to "design a car," you talk about the engine, wheels, brakes and seats. If they ask you to "design a watch mechanism," they expect you to talk about **gears, springs and the escapement**: the smaller the object, the closer they look at the parts. Today's problems are watches.

### Pacing (45 minutes, one of the three)

| Time | Distributed cache | Key-value store | Unique ID generator |
|---|---|---|---|
| **0 to 5** | Ops, latency, size, cache vs store, durability | Ops, scale, consistency needs per use case, value sizes | Uniqueness, throughput, sortability, size, guessability |
| **5 to 10** | Memory → node count; ops/s per node; hot keys | Data × N → nodes; ops/s per replica | IDs/s total and per generator; bits needed for time/worker/sequence |
| **10 to 20** | Routing (client/proxy/redirect), ring/slots, node internals | Ring, preference lists, coordinator, quorums, storage engine | Options table: auto-increment, blocks, UUIDv4/v7, Snowflake |
| **20 to 35** | Consistent hashing + vnodes, replication and failover, eviction, **hot keys** | **R/W choices (key trade-off)**, sloppy quorum, **vector clocks**, conflict resolution, **anti-entropy** | Snowflake layout, **clock issues**, worker ID leasing, sortability |
| **35 to 45** | Failures (node loss, stampede), monitoring | Failures (partitions, node loss), tombstones, monitoring | Failures (clock jumps, duplicate workers), migration from auto-increment |

**In a combined interview** ("design a distributed KV store" often includes caching and IDs), spend most time on the **KV store** and mention the other two briefly.

### What reference solutions usually emphasise

| Topic | Emphasis |
|---|---|
| **Cache** | Consistent hashing with virtual nodes, replication, eviction (LRU), write policies (cache-aside, write-through, write-back: Day 6), hot keys, cache stampede |
| **KV store** | CAP and the choice for this system, **data partitioning** (consistent hashing), **replication** across data centres, **quorum consensus (N, W, R)**, **vector clocks**, **failure handling** (gossip, sloppy quorum, hinted handoff, Merkle trees), write path (commit log, memtable, SSTable), read path (Bloom filters) |
| **ID generator** | Comparison of approaches, **Snowflake bit layout**, clock synchronisation, section length tuning, high availability |

**Commonly missed:** virtual nodes (not just "consistent hashing"), **what sloppy quorums break**, **siblings** and how clients resolve them, **tombstones and** **`gc_grace`**, Merkle trees comparing **only differing ranges**, **clock-backwards handling**, and **worker ID uniqueness**.

### The key trade-off, in one breath

> "With three replicas, R + W greater than N means every read overlaps the latest successful write. I'd default to W = 2 and R = 2 within a region, which tolerates one replica down for reads and writes. If a use case must always accept writes, like a shopping cart, I'd lower to W = 1 with sloppy quorums and hinted handoff and accept stale reads and merged conflicts; read-heavy data can use W = 3 and R = 1. During a partition, strict quorums refuse requests on the minority side, choosing consistency; sloppy quorums keep accepting them, choosing availability. Quorums aren't linearizable either, so balances and uniqueness need compare-and-set backed by consensus."

### Failures to discuss

| System | Failure | Handling |
|---|---|---|
| Cache | Node dies | Replica promoted; consistent hashing limits remapping; single-flight + DB rate limits for misses |
| Cache | Cache stampede on a hot key expiry | Single-flight, TTL jitter, stale-while-revalidate (Day 6) |
| KV store | Replica down | Sloppy quorum + hinted handoff (if allowed), or strict quorum still met with 2 of 3 |
| KV store | Network partition | Minority side: strict quorum requests fail; sloppy ones succeed and reconcile later |
| KV store | Node permanently lost | Remove from ring; stream its ranges from other replicas; repair |
| KV store | Deleted data resurrects | Run repair within `gc_grace_seconds`; tombstones must reach all replicas |
| ID generator | Clock jumps backwards | Wait or refuse; alert; NTP slewing |
| ID generator | Duplicate worker IDs | Leased worker IDs; unique key constraints as a safety net |

### What to monitor

| System | Metrics |
|---|---|
| Cache | Hit ratio, evictions, memory, p99 latency, **per-key hotness**, replication lag, failovers |
| KV store | p99 read/write latency per consistency level, **unavailable/timeout errors** (quorum not met), hints pending, repair progress, **read repair rate**, tombstone counts, compaction backlog, disk usage |
| ID generator | IDs/s per worker, **sequence exhaustion waits**, **clock offset**, clock-backwards events, worker lease health |

### Self-review checklist (for the KV store, the most common of the three)

Score yourself (1 point each).

**Clarify and estimate (5)**

- [ ] Operations and value sizes
- [ ] Consistency needs per use case (carts vs balances)
- [ ] Data size × N → node count
- [ ] Ops/s per node including replication
- [ ] Availability target and multi-region needs

**Design (9)**

- [ ] Consistent hashing **with virtual nodes**
- [ ] Preference lists across racks/zones
- [ ] Coordinator role
- [ ] Quorum write and read paths
- [ ] Storage engine (commit log, memtable, SSTables, Bloom filters)
- [ ] Gossip membership and failure detection
- [ ] Versioning with vector clocks
- [ ] Conflict resolution strategy per data type
- [ ] Anti-entropy: read repair, hinted handoff, Merkle trees

**Key trade-off (8)**

- [ ] R + W > N explained
- [ ] Default N, W, R with reasons
- [ ] Alternative settings for carts, read-heavy, telemetry
- [ ] Sloppy quorum: what it gains and what it breaks
- [ ] Behaviour during a partition (CP vs AP per request)
- [ ] Quorums aren't linearizable; CAS/consensus for strict needs
- [ ] Multi-region (LOCAL_QUORUM)
- [ ] Tombstones and repair timing

**Delivery (8)**

- [ ] Finished within 40 minutes
- [ ] Said the plan first
- [ ] Checked in with the interviewer
- [ ] Diagram of ring + replicas + coordinator
- [ ] Failures discussed
- [ ] Monitoring named
- [ ] Mentioned the cache and ID generator where relevant
- [ ] Reasons and costs, not just names

**Scoring (30 points):** 26 to 30 strong; 20 to 25 redo the weakest section; below 20 re-read Concept 2 and redo the run.

### One-page summaries (model)

```
DISTRIBUTED CACHE
Scale:    10 TB hot data / 64 GB per node ≈ 160 primaries (+ replicas); 10M ops/s
Routing:  consistent hashing + ~150 vnodes/server (or 16,384 hash slots); smart client,
          proxy, or MOVED redirects
Replicas: async, other zone; majority-based failover; gradual warm-up
Eviction: sampled LRU/LFU, lazy + active expiry, TTL jitter
Hot keys: detect (sampling/CMS), local near-cache, replicated copies, replica reads,
          single-flight reloads, sharded counters
Trade-off: speed and availability over durability (it's a cache; DB is the truth)
```

```
KEY-VALUE STORE (Dynamo-style)
Scale:    100 TB × N=3 = 300 TB → ~75-100 nodes; 1M ops/s
Design:   ring + vnodes; preference list of N across zones; any node coordinates;
          LSM storage + Bloom filters; gossip + phi-accrual failure detection
Quorums:  write waits for W acks, read waits for R replies; R + W > N → overlap
KEY TRADE-OFF: default N=3, W=2, R=2 (LOCAL_QUORUM): fresh reads, tolerates 1 down;
          carts W=1 + sloppy quorum/hinted handoff (always writable, merge later);
          read-heavy W=3, R=1; telemetry W=1, R=1; balances/uniqueness → CAS/consensus
Versions: vector clocks → newer vs concurrent (siblings); LWW only where loss is OK;
          CRDTs for counters/sets; avoid conflicts with single writer for critical data
Repair:   read repair, hinted handoff, Merkle-tree anti-entropy; repair within gc_grace
```

```
UNIQUE ID GENERATOR
Options:  auto-increment (simple, bottleneck, guessable)
          block allocation (fast, rough order)
          UUIDv4 (no coordination, 128-bit, random) · UUIDv7/ULID (128-bit, time-ordered)
          Snowflake 64-bit: 41 b ms since epoch | 10 b worker | 12 b sequence (4,096/ms)
Choice:   Snowflake for internal high-scale IDs; UUIDv7 if 128 bits OK; opaque random
          tokens for public URLs
Clocks:   backwards → wait (small) or refuse + alert (large); NTP slew; k-sorted only
Workers:  leased IDs (etcd/ZooKeeper/StatefulSet ordinal); unique constraints as backstop
```

### Before/after: how an answer sounds

**Before**

> "It's like DynamoDB: it replicates data and is eventually consistent."

The interviewer will ask, "What N, W and R would you pick, and what happens to a write during a partition?"

**After**

> "Three replicas per key across zones, with W = 2 and R = 2 as the default, so reads overlap the latest write and one replica can be down; carts use W = 1 with sloppy quorums so they're always writable, and conflicts are detected with vector clocks and merged. During a partition, strict-quorum requests on the minority side fail, which is the consistency choice; sloppy ones succeed and reconcile later through hinted handoff, read repair and Merkle-tree repair."

### Remember this

- Small problems → **deeper mechanisms**: rings and vnodes, quorum paths, vector clocks, bit layouts.
- Pace each: **clarify, estimate, design, deep dive, trade-offs** in **5, 5, 10, 15, 10** minutes.
- Commonly missed: **vnodes, sloppy quorum limits, siblings, tombstones, Merkle ranges, clock-backwards, worker ID uniqueness**.
- Keep the **R/W key trade-off** as one memorised paragraph.

### Quick self-check

An interviewer asks: "Can't you just use your key-value store with W = N and R = 1 to get strong consistency?" How do you answer?

*(Answer: W = N, R = 1 satisfies **R + W > N**, so in the **normal case** every read overlaps the latest successful write, and reads are fast. But it's **not** fully strong (linearizable): a write that reaches only **some** replicas before failing can still be read from those replicas (a "failed" write becomes visible); **concurrent writes** to the same key still need conflict resolution; and **availability** suffers badly: **any** single replica down makes **all writes fail**. For true strong consistency (balances, uniqueness), use a **consensus-based** approach: a Raft/Paxos-replicated store, or **compare-and-set** via lightweight transactions, accepting extra latency. So W = N, R = 1 is a reasonable choice for read-heavy, rarely written data, not a general route to strong consistency.)*

## Day 26 Wrap-up

### Day 26 is complete

You've covered three infrastructure case studies:

1. A distributed cache (consistent hashing with virtual nodes, replication and failover, eviction, hot keys)
2. A key-value store, Part 1 (partitioning, replication, quorums, and the key trade-off: availability vs consistency and choosing R and W)
3. A key-value store, Part 2 (versioning with vector clocks, conflict resolution, anti-entropy, failure detection, storage engine)
4. A unique ID generator (auto-increment, block allocation, UUIDv4/v7, Snowflake, clock issues, worker IDs)
5. Presenting the designs, references, a self-review checklist, and model one-page summaries

### Practice for today (the Week 4 rhythm, 2 hours)

- **15 min:** read the three problems and write down requirements and numbers for each.
- **45 min:** design them **on paper, without looking**, spending most of the time on the **key-value store**:
    - Distributed cache: partitioning with consistent hashing, replication, eviction, hot keys
    - Key-value store: quorum reads/writes, versioning, conflict resolution, anti-entropy
    - Unique IDs: UUID vs DB auto-increment vs Snowflake-style IDs, clock issues, sortability
- **30 min:** compare with a reference solution (Alex Xu, Hello Interview, or ByteByteGo) and with Concepts 1 to 4 here. List what you **missed**.
- **30 min:** write your own **one-page summaries** with the key trade-offs.

### You're done with Day 26 when

You can explain availability vs consistency in the key-value store, and what R and W you'd choose, and why.
