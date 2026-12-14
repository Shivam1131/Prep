# Java Interview Answers

**Category 22: High-Level System Design (50 Questions)**

# Questions

This set has **50 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic questions

**Q1.** How would you clarify functional requirements, expected traffic, latency, and availability before designing a system?

**Q2.** How would you estimate request throughput, storage needs, and peak capacity?

**Q3.** How would you choose which components to cache, partition, or replicate?

**Q4.** How would you choose between SQL and NoSQL based on access patterns and consistency requirements?

**Q5.** How would you identify the first bottleneck in a design if traffic increased by 100 times?

**Q6.** How would you design a URL shortener, including short-code generation, collision handling, storage, and redirects?

**Q7.** How would you design a Pastebin-like service with text storage, shareable links, and expiration?

**Q8.** How would you design a library management system supporting catalog search, borrowing, returns, and reservations?

**Q9.** How would you design a voting or polling platform that prevents duplicate votes and displays results?

**Q10.** How would you design an online quiz platform supporting timed attempts, answer submission, and scoring?

**Q11.** How would you design an expense-sharing application that tracks expenses and calculates balances?

**Q12.** How would you design a hotel booking system supporting availability searches, reservations, and cancellations?

## Intermediate questions

**Q13.** How would you design a ticket-booking system with temporary seat reservations and protection against double booking?

**Q14.** How would you design an e-commerce checkout system coordinating orders, inventory, payments, and notifications?

**Q15.** How would you design an inventory service that handles concurrent purchases of limited-stock items?

**Q16.** How would you design an order-history service supporting millions of reads and writes per day?

**Q17.** How would you design a notification platform supporting email, SMS, push, and in-app messages?

**Q18.** How would you design a real-time chat application with message history, delivery status, and offline users?

**Q19.** How would you design a friend or connection-request system with concurrent requests and real-time updates?

**Q20.** How would you design a social-media news feed, including feed generation and pagination?

**Q21.** How would you design a news aggregator that collects, deduplicates, and serves articles from multiple sources?

**Q22.** How would you design an e-commerce search system supporting filters and faceted search?

**Q23.** How would you design a search autocomplete service with low latency and frequently updated suggestions?

**Q24.** How would you design a leaderboard supporting frequent score updates and top-K queries?

**Q25.** How would you design a food-delivery platform with live order and delivery tracking?

**Q26.** How would you design a ride-hailing platform with location updates, nearby-driver search, and ride matching?

**Q27.** How would you design a distributed task queue with scheduling, retries, and worker failure recovery?

**Q28.** How would you design a large-file upload service with resumable uploads and asynchronous processing?

**Q29.** How would you design an audit logging system that captures database changes and supports investigation?

**Q30.** How would you design a feature-flag and configuration service that distributes changes across applications?

**Q31.** How would you design a scalable authentication service supporting multiple applications and session revocation?

**Q32.** How would you design a multi-tenant application where tenants use separate databases?

## Advanced questions

**Q33.** How would you design a payment-processing platform handling 10,000 transactions per second while preventing duplicate financial effects?

**Q34.** How would you design a flash-sale platform serving 10 million users while preventing overselling and protecting downstream services?

**Q35.** How would you design a global rate limiter that enforces quotas across regions?

**Q36.** How would you design a distributed key-value store with partitioning, replication, failover, and configurable consistency?

**Q37.** How would you design a multi-region database architecture, including replication, conflict handling, and regional failover?

**Q38.** How would you design a distributed messaging platform with durable storage, ordering, replay, and consumer scaling?

**Q39.** How would you design a distributed coordination service supporting leader election and locking during failures?

**Q40.** How would you design a collaborative document editor supporting concurrent edits, reconnection, and conflict resolution?

**Q41.** How would you design a video-streaming platform covering uploads, transcoding, storage, and playback delivery?

**Q42.** How would you design distributed object storage supporting large files, metadata management, replication, and recovery?

**Q43.** How would you design a global CDN, including content placement, cache invalidation, and origin protection?

**Q44.** How would you design a web crawler and search-indexing pipeline that handles duplicate pages and changing content?

**Q45.** How would you design a recommendation platform that combines historical behavior with recent user activity?

**Q46.** How would you design a real-time fraud-detection system that evaluates transactions within a strict latency budget?

**Q47.** How would you design an ad-serving and bidding platform supporting high request volume and low-latency decisions?

**Q48.** How would you design a metrics and alerting platform for monitoring service-level objectives across thousands of services?

**Q49.** How would you design a transaction-feed service supporting high write volume, ordered history, and efficient pagination?

**Q50.** How would you evolve an application to handle one million requests per minute while maintaining availability during traffic spikes and dependency failures?

---

# Part 1: Basic Questions

How this file is written: Q1–Q5 cover the **method** (requirements, estimation, caching/partitioning/replication, data store choice, bottlenecks) in the usual question-and-answer style. Every design question from Q6 onward follows the same five-step structure (clarify requirements, estimate scale, high-level design, deep dive, trade-offs), followed by how a strong answer sounds, a one-line takeaway and a self-check. Numbers are rounded estimates meant to drive decisions, as in an interview. Technology examples use **Java 21/25, Spring Boot 3.5/4.0, PostgreSQL 17, Redis 7/8, Kafka 4.x** and common cloud services, but each design names the property it needs so other products can be substituted.

## Q1. How would you clarify functional requirements, expected traffic, latency, and availability before designing a system?

### Why it comes first

The same words ("design a chat app") can mean a 1,000-user internal tool or WhatsApp. Requirements decide whether you need one PostgreSQL instance or a global sharded system. Interviewers expect you to **ask, then state assumptions**, before drawing boxes.

### What to clarify

| Area | Questions to ask | Example answer to write down |
|---|---|---|
| **Users and actors** | Who uses it? End users, admins, other systems? | Customers, merchants, support agents |
| **Core use cases** | What must it do? What's explicitly out of scope? | Create short URL, redirect, basic analytics; no custom domains in v1 |
| **Scale** | Daily active users? Requests per second, average and peak? Data size and growth? | 50M DAU, 100k reads/s peak, 1k writes/s |
| **Read/write ratio** | Read-heavy or write-heavy? | 100:1 read-heavy |
| **Latency** | Which operations are latency-sensitive, and what percentile target? | Redirect p99 < 50 ms; analytics can lag minutes |
| **Availability** | Target (99.9%, 99.99%)? Which features can degrade? | Redirects 99.99%; creation 99.9% |
| **Consistency** | Can users see stale data? Where is strong consistency mandatory? | Balances strongly consistent; feed eventually consistent |
| **Durability** | Can any data be lost? Retention period? | No loss of payments; logs kept 30 days |
| **Geography** | Single region or global? Data residency? | EU + US, EU data stays in EU |
| **Security/compliance** | Authentication, PII, PCI, audit? | PCI scope minimised via tokenization |
| **Constraints** | Existing tech, budget, team size, time to market | Must run on AWS; team of 6 |

### Turn answers into explicit requirements

```text
Functional:      create short link, redirect, link expiry, click counts per day
Non-functional:  100k redirects/s peak, p99 redirect < 50 ms, 99.99% redirect availability,
                 links never lost, analytics eventual (< 5 min), global users
Out of scope:    user accounts beyond API keys, custom domains
```

### Interview tips

- Spend 3–5 minutes here; then confirm: "I'll design for these numbers; tell me if you'd like different ones."
- Separate **functional** from **non-functional** requirements.
- Identify the **one or two hardest requirements** (e.g. "no double booking", "p99 < 50 ms globally"): they shape the design.

## Q2. How would you estimate request throughput, storage needs, and peak capacity?

### Useful constants

```text
1 day = 86,400 s  (≈ 10^5 s for quick math)       1 million req/day ≈ 12 req/s
Peak factor: typically 2-5x average (10x+ for flash events)
Memory access ~100 ns; SSD random read ~100 us; same-DC round trip ~0.5 ms;
cross-continent round trip ~80-150 ms
A single well-tuned PostgreSQL primary: thousands to tens of thousands of simple writes/s
A Redis node: ~100k+ simple ops/s; a Kafka partition: ~10+ MB/s
```

### Throughput

```text
DAU 20M, each user does 10 reads and 1 write per day
reads:  20M x 10 / 86,400  ≈ 2,300/s average  -> peak x3 ≈ 7,000/s
writes: 20M x 1  / 86,400  ≈ 230/s average    -> peak x3 ≈ 700/s
```

### Storage

```text
Each write stores ~1 KB (row + indexes ~2 KB)
230 writes/s x 86,400 ≈ 20M rows/day x 2 KB ≈ 40 GB/day ≈ 15 TB/year
With replication factor 3: 45 TB/year raw
```

Also estimate: media/object storage separately (often dominates), index size, retention (how many years), growth rate.

### Bandwidth

```text
7,000 reads/s x 10 KB response = 70 MB/s ≈ 560 Mbit/s egress at peak
```

### Capacity / servers

```text
One app instance handles ~1,000 req/s (measure!) -> 7,000/s peak needs 7,
plus N+2 spares and headroom
-> 10-12 instances across 3 availability zones
Cache: hot 20% of 100M items x 1 KB ≈ 20 GB -> fits in a small Redis cluster
```

### How to use the numbers

Each estimate should lead to a **decision**: "15 TB/year means a single PostgreSQL instance is fine for 2 years with partitioning by month, then we archive"; "7,000 reads/s with 95% cache hits leaves 350/s for the DB: one primary plus a replica is enough."

## Q3. How would you choose which components to cache, partition, or replicate?

### Cache when

- Reads dominate and the same data is read repeatedly (hot keys, skewed access).
- Some staleness is acceptable (define how much).
- The source is slow or expensive (DB joins, external APIs, ML models).

Examples: product pages, user profiles, configuration, rendered feeds, session data, short-URL lookups.

Don't cache decision-critical data whose staleness causes harm (balances, seat availability at booking time): read it from the source of truth.

### Partition (shard) when

- **Data size** exceeds a single node's practical capacity (TBs).
- **Write throughput** exceeds a single node (reads alone can often be handled with replicas + cache).
- You need **isolation** (tenants, regions) or data residency.

How to choose a partition key:

| Goal | Key choice |
|---|---|
| Even distribution | High-cardinality key (userId, orderId) hashed |
| Queries hit one partition | Key matches the main access pattern (chat messages by conversationId) |
| Range scans | Range partitioning (time-based for logs and events) |
| Avoid hot partitions | Avoid low-cardinality or skewed keys (country, celebrity userId); salt hot keys |

### Replicate when

- **Availability**: survive node/zone failure (synchronous or semi-synchronous replicas, quorum systems).
- **Read scaling**: read replicas for read-heavy workloads (accept replica lag).
- **Latency**: copies close to users (multi-region read replicas, CDNs).
- **Durability**: multiple copies (object storage, Kafka RF=3).

### Decision summary

| Problem | First tool |
|---|---|
| Too many reads of the same data | Cache |
| Too many reads of diverse data | Read replicas, better indexes, search engine |
| Too much data or too many writes for one node | Partition |
| Node failure must not cause outage/loss | Replicate |
| Users far away | Replicate to regions + CDN |

Most systems combine all three: partitioned and replicated storage with caches in front.

## Q4. How would you choose between SQL and NoSQL based on access patterns and consistency requirements?

### Comparison

| Need | Relational (PostgreSQL, MySQL, Aurora, Spanner/CockroachDB for distributed SQL) | NoSQL |
|---|---|---|
| Complex relationships, joins, ad-hoc queries | Strong | Weak: model per query |
| Multi-row/multi-table ACID transactions | Strong | Limited (single item/partition, or limited multi-item transactions) |
| Constraints (unique, foreign keys, checks) | Built in | Mostly application-enforced |
| Schema evolution | Migrations needed | Flexible documents |
| Horizontal write scaling | Harder (sharding/Citus/distributed SQL) | Built in (Cassandra, DynamoDB, MongoDB sharding) |
| Predictable single-key latency at huge scale | Good with care | Excellent (DynamoDB, Cassandra) |
| Very high write throughput, time series | Possible with partitioning | Natural (Cassandra, time-series DBs) |
| Full-text search | Basic | Use a search engine (OpenSearch) |

### NoSQL families

| Type | Examples | Fits |
|---|---|---|
| Key-value | Redis, DynamoDB | Sessions, caches, lookups by key |
| Wide-column | Cassandra, ScyllaDB, Bigtable | Huge write volumes, time-ordered data per key (messages, events) |
| Document | MongoDB, Couchbase | Aggregates read/written as a whole, flexible attributes (product catalogs) |
| Graph | Neo4j, Neptune | Relationship traversal (social graphs, fraud rings) |
| Search | OpenSearch/Elasticsearch | Text search, facets |

### Decision process

1. List the **access patterns** (queries with frequency and latency targets) and the **write patterns**.
2. Identify **consistency needs**: which operations need transactions across entities?
3. Estimate **scale**: does it fit one well-sized relational node (often yes, for longer than expected)?
4. Choose the simplest store that satisfies them; use **polyglot persistence** where patterns differ (orders in PostgreSQL, messages in Cassandra, search in OpenSearch, sessions in Redis).

### Examples

- Payments, orders, inventory, bookings → **SQL** (transactions, constraints).
- Chat messages by conversation, IoT telemetry → **wide-column** (write-heavy, query by partition key and time).
- Product catalog with varying attributes → **document** store or PostgreSQL JSONB.
- User sessions → **key-value**.

## Q5. How would you identify the first bottleneck in a design if traffic increased by 100 times?

### Method

1. **Multiply every load estimate by 100** along the request path: requests/s at the edge, per service, DB queries/s, cache ops/s, messages/s, bytes/s, storage growth.
2. **Compare each with the component's capacity limit** (measured or known): the component whose limit is exceeded first (lowest headroom ratio) is the first bottleneck.
3. **Look for shared, non-horizontally-scalable components** first: single primary database, single Redis shard for hot keys, a lock or sequence generator, a single-partition queue, a third-party API quota, a NAT gateway or load balancer limit.
4. Check **amplification**: fan-out (one post → 1M feed inserts), retries, N+1 queries per request.

### Typical order of failure

```text
Stateless app servers  -> scale horizontally (rarely the first real limit)
Database writes        -> single primary write capacity, lock contention, connection limits
Database reads         -> mitigated by cache and replicas, but cache misses x100
Hot keys / hot partitions -> one shard overloaded even if total capacity exists
Connections            -> 100x pods x pool size exceeds DB max_connections
External dependencies  -> rate limits of payment/SMS providers
Network / bandwidth    -> egress costs, cross-zone traffic, load balancer limits
```

### Example

URL shortener at 1k redirects/s → 100k/s: app servers scale out; Redis cache at 95% hits sends 5k/s to the DB (fine), **but** one viral link generates 30k/s on a single Redis key (hot key) and the analytics write path (one DB insert per click) becomes 100k inserts/s → bottlenecks are the **click logging** and the **hot key**, fixed by streaming clicks through Kafka with aggregation and an L1 cache for hot links.

### Confirm with data

Load testing (Gatling, k6) at increasing multiples, USE metrics (utilisation, saturation, errors) per resource, and tracing to see where latency grows first.

## Q6. How would you design a URL shortener, including short-code generation, collision handling, storage, and redirects?

### Step 1: Clarify requirements

- **Functional**:
  - Create a short URL for a long URL (optional custom alias, optional expiry).
  - Redirect a short URL to the long URL.
  - Basic analytics: click counts per day, referrer, country.
  - Delete or disable a link (abuse handling).
- **Non-functional**:
  - Redirect latency p99 < 50 ms; 99.99% availability for redirects.
  - Short codes unguessable enough not to enumerate private links easily (optional requirement).
  - Links never lost; analytics may lag a few minutes.

### Step 2: Estimate scale

- 100 million new links/month ≈ 40 writes/s average, 200/s peak.
- Read/write ratio 100:1 → 4,000 redirects/s average, 40,000/s peak (viral links).
- Storage: 100M links/month × 12 × 5 years = 6 billion links × ~500 bytes ≈ 3 TB.
- Code length: base62 with 7 characters = 62⁷ ≈ 3.5 trillion codes: enough for decades.
- **What this tells us:** reads dominate, so redirects must be served from cache; storage is a few TB, suited to a key-value store or a partitioned relational table; writes are small.

### Step 3: High-level design

```text
Client --POST /links--> API (create) --> ID generator --> DB (code -> long URL, metadata)
Client --GET /aZ3kP9q--> CDN/edge (optional, for public links)
                        --> Redirect service --> Redis cache --> DB on miss
                        --> 301/302 Location: long URL
Redirect service --click event--> Kafka --> analytics aggregator --> analytics store
```

### Step 4: Deep dive

**Short-code generation options**

| Option | How | Pros | Cons |
|---|---|---|---|
| **Counter + base62** | Unique 64-bit ID (DB sequence, or ranges handed out to each app instance, or Snowflake-style IDs) → base62 encode | No collisions; short codes | Sequential codes are guessable → shuffle with a reversible bijection (e.g. multiply by a large prime mod 62⁷, or Feistel/XOR scramble) |
| **Random code** | 7–8 random base62 characters; insert with a unique constraint; retry on conflict | Unguessable | Collision probability grows with fill level; needs a check on insert |
| **Hash of URL** (MD5/SHA-256 truncated) | Same URL → same code (dedupe) | Idempotent | Collisions on truncation must be handled; different users may want different links/analytics for the same URL |

Choice: **range-allocated counter IDs, scrambled and base62-encoded** for default links (no collision handling needed, high throughput); custom aliases go through a uniqueness check.

**Range allocation**: an ID service hands each app instance a block of 10,000 IDs (stored in a DB row updated atomically); instances generate locally. Losing an instance wastes at most one block.

**Collision handling (random or custom aliases)**

```sql
INSERT INTO link (code, long_url, owner_id, expires_at)
VALUES (:code, :url, :owner, :exp)
ON CONFLICT (code) DO NOTHING;    -- 0 rows -> generate another code (or reject alias)
```

**Storage**

- Key-value access by code → DynamoDB/Cassandra (partition key = code) or PostgreSQL partitioned by hash of code.
- Table: `code (PK)`, `long_url`, `owner_id`, `created_at`, `expires_at`, `status`.
- Secondary access "links by owner" via an index or a separate table keyed by owner.

**Redirects**

- `GET /{code}` → Redis lookup (`link:{code}` → long URL, TTL 24 h) → DB on miss → cache fill.
- **301 vs 302**: 301 (permanent) lets browsers cache the redirect forever: fast, but you lose click analytics and can't change the target. Use **302/307** when analytics or editability matter.
- Expired or disabled links return 404/410; negative cache for unknown codes (short TTL) to resist enumeration traffic.
- Hot viral links: local L1 cache in redirect instances; CDN edge redirects for public links.

**Analytics**

Redirect service emits a click event asynchronously (fire-and-forget to a local buffer → Kafka); aggregator counts per code per day (stream processing) and writes to an analytics store (ClickHouse/Cassandra). The redirect never waits for analytics.

**Abuse and security**

URL validation and malware/phishing scanning (Safe Browsing API) on creation; rate limits per API key; ability to disable links instantly (evict cache).

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Counter IDs with scrambling | No collisions, fast | Needs an ID allocation service; scrambling is obscurity, not security |
| 302 instead of 301 | Analytics, editable targets | Every click reaches our servers |
| Async analytics | Fast redirects | Counts lag; events can be lost if not buffered durably |
| Cache-first redirects | Low latency, low DB load | Disabled link may still redirect until cache eviction (evict on disable) |

**Bottlenecks**: hot keys for viral links (L1 cache, CDN), analytics write volume (stream aggregation), ID allocation (block allocation removes it from the hot path).

### Before/after: how an answer sounds

**Before**

> "I'd hash the URL with MD5, take 7 characters, store it in a database and redirect."

**After**

> "Default links get a unique ID from range-allocated counters, scrambled and base62-encoded to 7 characters, so there are no collisions; custom aliases use an insert with a unique constraint. Links live in a key-value store keyed by code; redirects read through Redis with an L1 cache for viral links and return 302 so we keep analytics. Click events go asynchronously through Kafka to an aggregator, so redirects stay under 50 ms."

### Remember this

**A URL shortener is a read-heavy key-value lookup: make code generation collision-free and make redirects cache-first and analytics-asynchronous.**

### Quick self-check

Why might random 7-character codes become a problem after billions of links, and how does the counter approach avoid it?

*(Answer: With random codes, the chance that a new code already exists grows as the key space fills, so inserts need checks and retries. Counter-based IDs are unique by construction, and scrambling keeps them non-sequential.)*

## Q7. How would you design a Pastebin-like service with text storage, shareable links, and expiration?

### Step 1: Clarify requirements

- **Functional**:
  - Create a paste (text up to 10 MB), with optional title, syntax highlighting language and visibility (public, unlisted, private).
  - Get a shareable link; view raw or rendered.
  - Expiration: never, 10 min, 1 day, 1 week, or "burn after reading".
  - Delete own pastes.
- **Non-functional**:
  - Read p99 < 200 ms; high availability for reads.
  - Durable storage until expiry.
  - Abuse controls (spam, malware, leaked secrets).

### Step 2: Estimate scale

- 5 million new pastes/day ≈ 60/s average, 300/s peak.
- Reads 10:1 → 600 reads/s average, 5,000/s peak.
- Average paste 10 KB → 50 GB/day; with 30% expiring quickly, ~12 TB/year of content.
- Metadata ~500 bytes per paste → 2.5 GB/day.
- **What this tells us:** content belongs in **object storage** (cheap, durable), metadata in a database; reads are cacheable; expiration must be cheap at billions of objects.

### Step 3: High-level design

```text
Client --POST /pastes--> Paste API --> ID/key generator (as in Q6)
                               |--> object storage (S3): pastes/{key}  (content, compressed)
                               |--> metadata DB: key, owner, visibility, size, expires_at
Client --GET /{key}--> CDN (public/unlisted, cache by key) --> Paste API
                               --> Redis (metadata + small content) --> DB / S3 on miss
Expiry: DB TTL / cleanup job + S3 lifecycle rules
```

### Step 4: Deep dive

**Keys**

Same approach as the URL shortener: base62 of a scrambled unique ID; unlisted pastes use **longer random keys** (e.g. 10–12 characters) so they can't be guessed.

**Storage split**

| Data | Store | Why |
|---|---|---|
| Content (up to 10 MB) | S3/GCS, compressed (gzip/zstd), key = paste key | Cheap, durable (11 nines), unlimited |
| Metadata | DynamoDB (TTL attribute) or PostgreSQL partitioned by creation day | Fast lookup by key; cheap expiry |
| Hot content | Redis (only pastes < 100 KB) + CDN | Low latency |

**Upload flow**

Small pastes: API writes content to S3 then metadata (write metadata last so a paste is never visible without its content). Large pastes: API returns a **presigned upload URL**; the client uploads directly to S3; a completion call or S3 event creates the metadata.

**Read flow**

1. CDN cache hit for public/unlisted pastes (`Cache-Control` until expiry).
2. Otherwise the API checks metadata (visibility, expiry, burn-after-reading), authorises private pastes, and streams content from cache/S3.
3. Syntax highlighting rendered client-side (no server CPU) or cached rendered HTML.

**Expiration**

- Metadata: DynamoDB TTL deletes items automatically; with PostgreSQL, daily **partitions** dropped when all their pastes have expired, plus a filter `expires_at > now()` on reads (expired pastes are invisible immediately even before deletion).
- Content: S3 lifecycle rules by prefix (`ttl-1d/`, `ttl-7d/`) delete objects automatically; or a cleanup consumer deletes objects when metadata expires (DynamoDB Streams TTL events).
- CDN: `max-age` bounded by remaining lifetime; purge on delete.

**Burn after reading**

Atomic state change on first read: `UPDATE paste SET status='BURNED' WHERE key=? AND status='ACTIVE'` (one winner), then delete content; no CDN caching for these.

**Abuse handling**

Rate limits per IP/account, content scanning (malware, secrets detection: API keys/tokens → auto-unlist and notify), report button, takedown tooling.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Content in object storage | Cheap, durable, scales | Higher first-byte latency than a DB → cache/CDN |
| Metadata separate | Fast filtering, expiry | Two writes per paste (ordering matters) |
| CDN for public pastes | Massive read scaling | Purging on delete; private pastes can't use it |
| TTL-based deletion | No heavy delete jobs | Deletion is eventual: enforce expiry at read time |

**Bottlenecks**: viral pastes (CDN), large uploads (direct-to-S3), cleanup of billions of objects (lifecycle rules instead of per-object deletes).

### Before/after: how an answer sounds

**Before**

> "Store the text in a database table with an expiry column and a cron job deleting old rows."

**After**

> "Paste content goes to object storage, compressed, with metadata in a key-value store that has native TTL. Keys are collision-free IDs, longer and random for unlisted pastes. Reads go through a CDN and Redis; expiry is enforced at read time and cleaned up by TTL and S3 lifecycle rules, so no heavy delete jobs. Burn-after-reading uses an atomic status change so only one reader ever sees it."

### Remember this

**Separate large immutable content from small mutable metadata, and let storage-native TTLs do the expiring.**

### Quick self-check

A paste expired one minute ago, but its DynamoDB item hasn't been deleted yet. Can users still read it?

*(Answer: No. TTL deletion is eventual, so the read path checks `expires_at` and treats expired pastes as not found. The CDN max-age was also bounded by the expiry time.)*

## Q8. How would you design a library management system supporting catalog search, borrowing, returns, and reservations?

### Step 1: Clarify requirements

- **Functional**:
  - Catalog: books (title, authors, ISBN, subjects) and physical **copies** per branch.
  - Search by title/author/ISBN/subject, with availability per branch.
  - Borrow (checkout) a copy, return it, renew it.
  - Reserve (hold) a title when no copy is available; notify when ready; hold expires if not collected.
  - Fines for late returns; member limits (max 5 loans).
  - Librarian and member portals.
- **Non-functional**:
  - A copy can never be loaned to two members at once.
  - Holds served fairly (first come, first served per branch).
  - Moderate scale; high availability during opening hours.

### Step 2: Estimate scale

- City library network: 50 branches, 2 million copies, 800,000 titles, 500,000 members.
- 30,000 checkouts/returns per day (≈ 1/s average, 10/s peak at opening).
- Search: 200,000/day ≈ 3/s average, 30/s peak.
- **What this tells us:** small scale: a single relational database with a replica is plenty; the challenge is **correctness** (no double loans, fair holds), not throughput. Search benefits from a search engine for relevance and facets.

### Step 3: High-level design

```text
Member app / Librarian desk / Self-checkout kiosks
        |
     API (Spring Boot modular monolith: catalog, circulation, holds, members, fines)
        |-- PostgreSQL (source of truth)
        |-- OpenSearch (catalog search index, fed from catalog + availability changes)
        |-- Notification service (email/SMS/push) via outbox events
        |-- Scheduler (hold expiry, overdue notices, fines)
```

### Step 4: Deep dive

**Data model (core)**

```sql
title(id, isbn, title, authors, subjects, ...)
copy(id, title_id, branch_id, barcode UNIQUE, status)  -- AVAILABLE, ON_LOAN, ON_HOLD_SHELF,
                                                        -- IN_TRANSIT, LOST
loan(id, copy_id, member_id, checked_out_at, due_at, returned_at)
hold(id, title_id, member_id, pickup_branch_id, status, created_at, ready_at, expires_at,
     assigned_copy_id)   -- WAITING, READY, FULFILLED, EXPIRED, CANCELLED
member(id, status, max_loans, ...)   fine(id, member_id, loan_id, amount, status)
```

Partial unique index: `CREATE UNIQUE INDEX one_active_loan ON loan(copy_id) WHERE returned_at IS NULL;` → a copy can't have two open loans even with concurrent checkouts.

**Checkout transaction**

```sql
BEGIN;
UPDATE copy SET status = 'ON_LOAN'
 WHERE id = :copyId
   AND status IN ('AVAILABLE', 'ON_HOLD_SHELF');   -- 0 rows -> not loanable
-- if ON_HOLD_SHELF: verify the hold is for this member
INSERT INTO loan (copy_id, member_id, checked_out_at, due_at) VALUES (...);
-- check member's open loans count < max_loans and no blocking fines (row lock on member)
COMMIT;
```

**Return and hold allocation**

On return: close the loan, compute fines if late, then check the oldest `WAITING` hold for that title (preferring holds for this branch): `SELECT ... FOR UPDATE SKIP LOCKED ORDER BY created_at LIMIT 1`. If found, assign the copy (`ON_HOLD_SHELF` or `IN_TRANSIT` to the pickup branch), set the hold to `READY` with `expires_at = now() + 7 days`, publish `HoldReady` (outbox → notification). Otherwise the copy becomes `AVAILABLE`.

**Hold expiry**

A scheduled job finds `READY` holds past `expires_at`, marks them `EXPIRED`, and reassigns the copy to the next hold (same logic as a return).

**Search**

Catalog changes and copy status changes publish events; an indexer updates OpenSearch documents (title + per-branch availability counts). Search results show availability as "near real-time"; the checkout transaction remains the source of truth.

**Notifications and overdue**

Daily job: loans due in 2 days (reminder), overdue loans (notice, fines). Idempotent by `(loan_id, notice_type, date)`.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Modular monolith + PostgreSQL | Simple, transactional, cheap to run | Fewer independent scaling options (not needed) |
| DB constraints for loan uniqueness | Correct under concurrency | — |
| Search index for catalog | Relevance, facets, typo tolerance | Availability shown with seconds of lag |
| FIFO hold queue per title | Fair | Branch logistics (transit time) complicate assignment |

**Bottlenecks**: opening-time bursts at kiosks (small), popular new releases with hundreds of holds (queue logic, not load).

### Before/after: how an answer sounds

**Before**

> "Microservices for books, members and loans, each with its own database."

**After**

> "At this scale a modular monolith on PostgreSQL is the right call; the hard part is correctness. A partial unique index guarantees one open loan per copy, and checkout is a conditional status update in the same transaction as the loan insert. Returns allocate the copy to the oldest waiting hold with SKIP LOCKED, mark it ready with an expiry, and notify through an outbox. Search runs on OpenSearch fed by change events, with checkout as the source of truth."

### Remember this

**Small systems still need hard guarantees: put the invariants (one loan per copy, fair holds) into database constraints and transactions.**

### Quick self-check

Two librarians scan the same copy at two desks at the same moment for different members. What happens?

*(Answer: Both try the conditional `UPDATE copy ... WHERE status IN (...)`. Only one succeeds; the other updates 0 rows and fails the checkout. The partial unique index on open loans is a second safety net.)*

## Q9. How would you design a voting or polling platform that prevents duplicate votes and displays results?

### Step 1: Clarify requirements

- **Functional**:
  - Create polls (single or multiple choice, open/close times, visibility of results).
  - Vote once per eligible voter per poll; optionally change the vote until the poll closes.
  - Show live results (counts and percentages).
- **Who is a voter?** Authenticated users (account-based dedupe), or anonymous (best effort: device/IP/cookie, CAPTCHA).
- **Non-functional**:
  - Popular polls (live TV, sports) receive bursts: 50,000 votes/s for a few minutes.
  - No double-counting; results may lag 1–2 seconds; final results must be exact.

### Step 2: Estimate scale

- 1 million polls/day, mostly small; a few viral polls with 10 million votes each.
- Peak 50,000 votes/s on a single poll; result views 200,000 req/s on that poll.
- Vote record ~100 bytes → 10M votes = 1 GB per viral poll.
- **What this tells us:** writes to one poll are a **hot key**; we must avoid updating one counter row per vote; results reads must come from a cache.

### Step 3: High-level design

```text
Client --vote--> API (auth, rate limit, eligibility)
               --> Vote store (dedupe: unique poll + voter)
                                                    --> Kafka "votes" (key = pollId:shard)
                       Counter aggregator (stream) --> Redis counters / results snapshot
Client --results--> CDN/edge (1-2 s TTL) --> Results API --> Redis snapshot
Poll close --> final tally job from the vote store --> exact results persisted
```

### Step 4: Deep dive

**Duplicate prevention**

- Authenticated: primary key `(poll_id, voter_id)` in the vote store (DynamoDB/Cassandra/PostgreSQL partitioned by poll). `INSERT ... ON CONFLICT DO NOTHING` (or conditional put) → exactly one vote per voter, regardless of retries or concurrent requests.
- Changing a vote: conditional update storing old and new option; emit a "vote changed" event (−1 old, +1 new).
- Anonymous polls: combine signed device cookies, IP rate limits, bot detection/CAPTCHA, and accept imperfect dedupe (state this clearly).
- Idempotency: client sends a vote request ID; retries return the same result.

**Counting at high write rates**

- Don't `UPDATE poll_option SET count = count + 1` per vote: one hot row → lock contention.
- Votes are written once (deduped) and an event is published only when the insert succeeded (outbox or the store's change stream).
- A stream aggregator (Kafka Streams/Flink) sums counts per poll option in small windows (e.g. 500 ms) and updates Redis with `HINCRBY poll:42 optA 1834` once per window.
- For extremely hot polls, **shard counters** (`poll:42:shard:{0..15}`) and sum on read, or let the aggregator be the only writer.

**Results display**

- Results API reads a precomputed snapshot (`poll:42:results` with counts and percentages), cached at the edge for 1–2 s; WebSocket/SSE push of snapshots for live dashboards.
- If "hide results until voted/closed" is required, results endpoint checks eligibility (no CDN caching for those).

**Final results**

At close time, a job counts votes from the vote store (`SELECT option, count(*) ... GROUP BY option`) or reconciles stream counts with the stored votes; the exact final tally is stored and published. Live counts are "approximate in-flight, exact at close."

**Integrity and audit**

Vote store is append-only with timestamps; audit log of poll configuration changes; fraud detection on voting patterns (bursts from IP ranges).

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Unique key per (poll, voter) | Exact dedupe, simple | Write per vote to a partitioned store |
| Stream-aggregated counters | Handles 50k votes/s on one poll | Results lag ~1 s |
| Edge-cached results | Absorbs 200k reads/s | Slight staleness |
| Final recount at close | Exact results | Extra job |

**Bottlenecks**: hot partition in the vote store for a viral poll (partition key `poll_id` + voter hash bucket), Kafka partition for one poll (key by `pollId:bucket`).

### Before/after: how an answer sounds

**Before**

> "Each vote increments a counter in the poll table, and we check a votes table to avoid duplicates."

**After**

> "Votes are inserted with a unique (poll, voter) key, which is the dedupe guarantee. Only successful inserts emit events, which a stream aggregator turns into batched counter updates in Redis, so a viral poll doesn't hammer one row. Results come from a precomputed snapshot cached at the edge for a second or two, and final results are recounted exactly from the vote store at close."

### Remember this

**Deduplicate at write time with a unique key; count asynchronously in batches; serve results from snapshots.**

### Quick self-check

A user double-clicks "Vote" and two requests reach different servers. Why is the vote counted once?

*(Answer: Both try to insert `(poll_id, voter_id)`. The unique key lets only one succeed, and only the successful insert emits the event that the counters consume.)*

## Q10. How would you design an online quiz platform supporting timed attempts, answer submission, and scoring?

### Step 1: Clarify requirements

- **Functional**:
  - Authors create quizzes (questions, options, correct answers, time limit, attempts allowed).
  - Candidates start an attempt; questions are shown (possibly randomised); answers are saved; the attempt is submitted manually or automatically at the time limit.
  - Scoring (auto for objective questions; manual for free text), results and leaderboards.
- **Non-functional**:
  - Timers must be **server-authoritative** (no cheating by changing the client clock).
  - Answers must never be lost (save progressively).
  - Exam starts produce bursts: 100,000 candidates starting at 10:00:00.

### Step 2: Estimate scale

- 100,000 concurrent candidates in a scheduled exam; 50 questions each.
- Answer saves: every answer change + autosave every 30 s → ~100,000 × 1 per 20 s ≈ 5,000 writes/s.
- Start burst: 100,000 starts within 1–2 minutes ≈ 1,000–2,000/s.
- **What this tells us:** quiz content is read-only during an exam (cache it heavily); answer saves are the main write load and must be cheap upserts; the start burst needs pre-warming and admission control.

### Step 3: High-level design

```text
Author UI --> Quiz admin API --> PostgreSQL (quizzes, questions, versions)
Candidate --> CDN (static app) --> Attempt API (stateless pods)
                   |-- Redis: quiz content cache, attempt state/deadline cache
                   |-- Attempt store (PostgreSQL partitioned / DynamoDB): attempts, answers
                   |-- Kafka: AttemptSubmitted -> Scoring workers -> results store
Deadline scheduler: auto-submits attempts whose deadline passed
```

### Step 4: Deep dive

**Starting an attempt**

```text
POST /quizzes/{id}/attempts  ->
  check eligibility and attempts remaining (unique (quiz_id, user_id, attempt_no))
  attempt = {id, started_at = server now, deadline = started_at + time_limit,
             question_order = shuffled ids (seeded), status = IN_PROGRESS}
  return questions WITHOUT correct answers + server deadline
```

The client shows a countdown based on the **server deadline** (adjusting for clock offset returned by the server); the server enforces it.

**Saving answers**

`PUT /attempts/{id}/answers/{questionId}` → upsert `(attempt_id, question_id) → answer, saved_at`, accepted only if `now <= deadline + grace (e.g. 5 s for network delay)` and status is `IN_PROGRESS`. Idempotent; last write wins per question. Offline buffering in the client with retries.

**Submission and auto-submit**

- Manual submit: `UPDATE attempt SET status='SUBMITTED', submitted_at=now() WHERE id=? AND status='IN_PROGRESS'` (single winner); publish `AttemptSubmitted`.
- Auto-submit: a scheduler scans attempts with `deadline < now()` and `status='IN_PROGRESS'` (index on deadline, `SKIP LOCKED` batches) and submits them; or delayed messages per attempt. Answers saved after the deadline + grace are rejected.

**Scoring**

Scoring workers consume `AttemptSubmitted`, load the answer key (cached), compute scores per question and total, store results; idempotent by attempt ID. Free-text questions go to a manual grading queue. Leaderboards via Redis sorted sets for live competitions.

**Anti-cheating basics**

Answer keys never sent to the client; per-candidate question order; rate limits; tab-switch/focus events logged (proctoring signals); IP/device checks for high-stakes exams.

**Handling the start burst**

Pre-load quiz content into Redis and CDN before the exam; scale pods in advance (scheduled scaling); a virtual waiting room if admission must be smoothed; attempt creation is a single insert.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Server-authoritative deadline with grace | Fair and cheat-resistant | Candidates with bad networks may lose final seconds (grace mitigates) |
| Per-answer upserts | No lost answers | Many small writes (cheap) |
| Async scoring | Fast submission, scalable | Results appear seconds later |
| Scheduler-based auto-submit | No reliance on the client | Needs reliable scheduler with HA |

**Bottlenecks**: start burst (pre-scaling, caching), autosave write rate (batching per client, partitioned store).

### Before/after: how an answer sounds

**Before**

> "The browser runs a timer and submits all answers at the end."

**After**

> "The server creates the attempt with an authoritative deadline and sends questions without answer keys. Each answer is upserted as the candidate goes, accepted only before the deadline plus a small grace, so nothing is lost if the browser crashes. Submission is a conditional status change; a scheduler auto-submits expired attempts, and scoring runs asynchronously and idempotently from a Kafka event. Quiz content is pre-cached and pods pre-scaled for the 10:00 start burst."

### Remember this

**Never trust the client for time or answers: store progress continuously and enforce the deadline on the server.**

### Quick self-check

A candidate's laptop clock is 5 minutes behind. Do they get 5 extra minutes?

*(Answer: No. The deadline is stored on the server and every save is checked against server time; the client countdown is only a display, corrected by the clock offset.)*

## Q11. How would you design an expense-sharing application that tracks expenses and calculates balances?

### Step 1: Clarify requirements

- **Functional**:
  - Groups of users; add expenses (payer(s), amount, currency, split equally/exact/percentages/shares).
  - Balances: who owes whom, per group and overall; "simplify debts" suggestion.
  - Settle up (record payments); edit/delete expenses with history; multi-currency.
  - Activity feed and notifications.
- **Non-functional**:
  - Money must be exact (no floating-point drift; splits sum exactly to the total).
  - Concurrent edits by group members must not corrupt balances.
  - Mobile apps work offline and sync later.

### Step 2: Estimate scale

- 20 million users, 5 million active groups; 2 million expenses/day ≈ 25/s average, 200/s peak.
- Balance reads: 10× expense writes → ~2,000/s peak.
- Expense with splits ≈ 1 KB → 2 GB/day, < 1 TB/year.
- **What this tells us:** modest throughput; relational storage with transactions fits well; data is naturally partitioned by group.

### Step 3: High-level design

```text
Mobile/Web --> API --> Expense service --> PostgreSQL (sharded/partitioned by group_id)
                         |  tables: group, member, expense, expense_split, settlement,
                         |          balance (materialized per group pair)
                         |--> outbox -> Kafka -> notifications, activity feed, analytics
                         |--> FX rates service (cached daily rates)
```

### Step 4: Deep dive

**Money representation**

Amounts as integer **minor units** (`BIGINT` cents) plus currency code. Splitting €100.00 three ways: 3334 + 3333 + 3333 cents; distribute the remainder cent deterministically (e.g. to the payer or the first members by ID) so splits always sum to the total.

**Data model**

```sql
expense(id, group_id, created_by, description, total_minor, currency, version, deleted)
expense_payer(expense_id, user_id, paid_minor)
expense_split(expense_id, user_id, owed_minor)
settlement(id, group_id, from_user, to_user, amount_minor, currency)
balance(group_id, user_a, user_b, currency, net_minor)
        -- user_a < user_b; positive net means b owes a
```

**Updating balances**

Each expense creates net effects per pair (payer vs each participant). In one transaction: insert expense + splits, apply deltas to the affected `balance` rows (`UPDATE ... SET net_minor = net_minor + :delta`). Edits apply the **reverse** of the old version's deltas and the new deltas in the same transaction; optimistic locking on `expense.version` handles concurrent edits (the second editor gets a conflict and reloads).

Alternative: compute balances on read by summing the ledger (fine for small groups; the materialized table makes reads O(members)).

**Simplify debts**

Compute each member's net position (sum of what they're owed minus what they owe). Repeatedly match the largest creditor with the largest debtor (greedy): at most n − 1 transfers. Suggestions are computed on demand; they don't change stored expenses.

**Multi-currency**

Store expenses in their original currency; balances kept per currency; conversion for display uses a dated FX rate; "settle in EUR" creates conversion records with the rate used.

**Offline sync**

Clients create expenses with client-generated UUIDs (idempotent creates); edits send the base version; server detects conflicts and returns the current state for the user to resolve.

**History and audit**

Expense edits stored as versions (or an append-only change log); deletes are soft deletes reversing balances, visible in the activity feed.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Integer minor units + deterministic remainder | Exact money | Remainder rules to explain in the UI |
| Materialized pairwise balances | Fast reads | Must update atomically on every change |
| Optimistic locking for edits | No lost updates | Users occasionally see conflicts |
| Partition by group | Locality of all group operations | Cross-group "total balance" needs aggregation |

**Bottlenecks**: very large groups (hundreds of members: pairwise rows grow quadratically → store per-member net balances instead), FX rate dependency (cache daily rates).

### Before/after: how an answer sounds

**Before**

> "Store expenses with a double amount and compute balances by looping over all expenses."

**After**

> "Money is stored as integer minor units with a deterministic remainder rule so splits always add up. Each expense updates pairwise balances in the same transaction as the expense and its splits; edits reverse the old deltas and apply new ones, with optimistic locking for concurrent edits. Debt simplification is a greedy match on net positions computed on demand. Data is partitioned by group, and client-generated IDs make offline creates idempotent."

### Remember this

**For money, use exact integer amounts, keep balances changing only inside transactions, and make every change reversible.**

### Quick self-check

Why can't a €10 expense split three ways be stored as 3.3333 each?

*(Answer: The parts wouldn't add up to exactly €10.00, so balances drift. Use cents, 334 + 333 + 333, with a fixed rule for who gets the extra cent.)*

## Q12. How would you design a hotel booking system supporting availability searches, reservations, and cancellations?

### Step 1: Clarify requirements

- **Functional**:
  - Search hotels by location, dates and guests; show available room types and prices.
  - Reserve a room type for a date range; payment (pay now or at hotel); confirmation.
  - Cancel/modify according to policy (free until X days before).
  - Hotel managers update inventory, rates and restrictions.
- **Non-functional**:
  - **No overbooking** beyond what hotels allow.
  - Search p99 < 500 ms; booking p99 < 2 s.
  - Search can show slightly stale availability; booking must be exact.

### Step 2: Estimate scale

- 100,000 hotels, average 50 rooms, 10 room types each → 1 million room-type rows.
- Inventory rows: room type × date for 1 year = 365 million rows.
- Searches: 5,000/s peak; bookings 50/s peak (search:book ≈ 100:1).
- **What this tells us:** search is read-heavy and can be served from a denormalised index/cache; booking is low-volume but must be strongly consistent per (room type, date).

### Step 3: High-level design

```text
Client --> Search API --> Search index (OpenSearch: hotels, geo, amenities, min price)
                     --> Availability cache (Redis: roomType x date -> available, price)
Client --> Booking API --> Inventory DB (PostgreSQL, partitioned by hotel) -- strong
                      --> Payment service (authorise) --> confirmation (outbox -> email)
Hotel extranet --> Inventory/Rates API --> Inventory DB --> CDC/events --> cache + index
```

### Step 4: Deep dive

**Inventory model**

```sql
room_inventory(hotel_id, room_type_id, stay_date, total, booked, overbook_allowed,
               price_minor, PRIMARY KEY (room_type_id, stay_date))
booking(id, hotel_id, room_type_id, check_in, check_out, guest_id, status, amount_minor,
        idempotency_key UNIQUE, hold_expires_at)
```

**Reserving a stay (atomic across nights)**

```sql
BEGIN;
UPDATE room_inventory SET booked = booked + 1
WHERE room_type_id = :rt AND stay_date >= :in AND stay_date < :out
  AND booked < total + overbook_allowed;
-- rows updated must equal the number of nights; otherwise ROLLBACK (not available)
INSERT INTO booking (..., status = 'HELD', hold_expires_at = now() + interval '10 min');
COMMIT;
```

Updating rows in a consistent order (by date) avoids deadlocks; the conditional update prevents overbooking without long locks.

**Booking flow**

1. Search shows cached availability.
2. Guest selects → **hold** created (inventory decremented, `HELD` with 10-minute expiry).
3. Payment authorisation (idempotency key = booking ID).
4. Success → `CONFIRMED`; failure or expiry → release inventory (`booked - 1` for each night) and mark `EXPIRED`.

A sweeper releases expired holds (`hold_expires_at < now()`, `SKIP LOCKED` batches).

**Cancellation**

Policy check (dates, rate plan), refund via payment service (idempotent), inventory release in the same transaction as the status change, event to notify the hotel (channel manager integration).

**Search performance**

- OpenSearch index with hotel documents (location geo-point, amenities, rating) and **precomputed availability summaries** (e.g. min price per date window).
- Redis availability map per room type for the next 365 days updated from inventory change events (CDC).
- The final price/availability check happens at hold time against the DB.

**External channels**

Inventory is also sold via OTAs: hotel channel managers push/pull availability; allotments per channel or a shared pool with fast sync; slight overbooking allowance per hotel policy covers sync delays.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Per-night inventory rows with conditional updates | Exact, simple, no overbooking | Multi-night bookings touch several rows |
| Holds with expiry | Users can pay without losing the room | Inventory temporarily blocked; sweeper needed |
| Search from index/cache | Fast searches | Occasional "no longer available" at booking |
| Partition by hotel | Hotel-local transactions | Cross-hotel reports via a warehouse |

**Bottlenecks**: hot hotels during events (row contention on the same dates: short transactions), search load (index replicas, caching popular queries).

### Before/after: how an answer sounds

**Before**

> "We check availability with a SELECT, and if a room is free we insert a booking."

**After**

> "Inventory is stored per room type per night. A booking decrements every night in one transaction with a condition `booked < total`, so concurrent bookings can't oversell, and creates a 10-minute hold while payment is authorised. Expired holds are released by a sweeper. Search runs on OpenSearch and a Redis availability cache fed by change events, so it's fast but may be slightly stale; the hold transaction is the source of truth."

### Remember this

**Search can be eventually consistent; the reservation step must be an atomic, conditional decrement of inventory.**

### Quick self-check

Why is "SELECT availability, then INSERT booking" unsafe even inside a transaction at READ COMMITTED?

*(Answer: Two transactions can both read "1 room left" before either inserts, and then both book it. A conditional UPDATE, or locking the inventory rows, makes the check and the decrement atomic.)*

# Part 2: Intermediate Questions

## Q13. How would you design a ticket-booking system with temporary seat reservations and protection against double booking?

### Step 1: Clarify requirements

- **Functional**:
  - Browse events and seat maps (reserved seating) or ticket categories (general admission).
  - Select seats → temporary hold (e.g. 8 minutes) → pay → tickets issued.
  - Holds released on timeout, cancellation or payment failure.
- **Non-functional**:
  - A seat is **never sold twice**.
  - Popular on-sales: 1 million users arriving at 10:00 for 50,000 seats.
  - Seat map updates within seconds; fair access during on-sales.

### Step 2: Estimate scale

- Normal load: 500 bookings/min. On-sale: 1M users, ~200,000 seat-hold attempts in the first minutes ≈ 3,000–5,000/s.
- Seat map reads: every user refreshes → 50,000+/s.
- Seats per event up to 80,000 (stadium).
- **What this tells us:** the on-sale burst is the design driver: we need admission control (waiting room), seat state reads from a cache, and atomic per-seat holds that scale across one hot event.

### Step 3: High-level design

```text
Users --> CDN --> Virtual waiting room (queue tokens, admits N users/min)
     --> Booking API (stateless)
          |-- Seat hold store: Redis (per-event seat state, atomic Lua holds, TTL)
          |-- Booking DB: PostgreSQL (orders, tickets; unique (event_id, seat_id) for SOLD)
          |-- Payment service (authorise/capture, idempotency key = order id)
          |-- Kafka: SeatHeld/Released/Sold -> seat-map projector -> CDN/WebSocket updates
Hold expiry: Redis TTL + sweeper reconciling DB orders
```

### Step 4: Deep dive

**Seat holds**

Option A (very high contention): Redis per seat key with TTL.

```text
SET hold:event42:seat:A-12 <orderId> NX PX 480000     (8 minutes)
Multi-seat hold: Lua script checks all requested seats, holds all or none (atomic).
```

Option B (moderate scale): PostgreSQL row per seat with conditional update.

```sql
UPDATE seat SET status = 'HELD', hold_order = :order,
                hold_expires = now() + interval '8 min'
WHERE event_id = :e AND seat_id = ANY(:seats)
  AND (status = 'AVAILABLE' OR (status = 'HELD' AND hold_expires < now()));
-- updated rows must equal requested seats, else rollback
```

**Final sale is enforced by the database**

At payment success: in one transaction insert tickets with `UNIQUE (event_id, seat_id)` and mark the order `PAID`. Even if a Redis hold was lost (failover) and two orders both believe they hold a seat, only one ticket insert succeeds; the other order is refunded/voided automatically. **Redis gives speed; the DB constraint gives correctness.**

**Hold lifecycle**

```text
AVAILABLE --hold--> HELD (TTL 8 min) --payment ok--> SOLD
                        |--timeout / cancel / payment failed--> AVAILABLE
```

Payment authorisation must complete before the hold expires; if payment succeeds after expiry, the ticket insert may fail → automatic void/refund.

**Waiting room for on-sales**

Users get a signed queue token with a random or arrival-based position; the waiting room admits a controlled rate (e.g. 2,000 users/min) to the booking flow; tokens prevent bypass. This protects the booking system and makes access fair.

**Seat maps**

A projector consumes seat events and maintains a compact per-section availability bitmap in Redis; clients poll a CDN-cached endpoint (1–2 s TTL) or receive WebSocket deltas. Stale displays are acceptable; the hold step is authoritative.

**General admission**

Per category counter: `DECRBY` in Redis with a Lua check (`if remaining >= qty`) or a DB conditional update `remaining = remaining - :qty WHERE remaining >= :qty`.

**Abuse**

Per-account and per-card limits, bot detection, CAPTCHA at the waiting room, ticket transfer rules.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Redis holds with TTL | Handles thousands of holds/s on one event | Holds can be lost on failover → DB unique constraint as final guard |
| Waiting room | Protects backend, fair access | Users wait; extra component |
| Hold duration 8 min | Time to pay | Seats appear unavailable during holds ("sold out" then reappear) |
| Cached seat maps | Scales reads | Users pick seats that just got taken |

**Bottlenecks**: one hot event concentrates load on one Redis shard (split seat keys across slots by section; hash tags only for multi-seat atomic groups within a section), payment provider rate limits during on-sales.

### Before/after: how an answer sounds

**Before**

> "Lock the seat row with SELECT FOR UPDATE while the user pays."

**After**

> "During on-sales a waiting room admits users at a controlled rate. Selecting seats creates an all-or-nothing hold with a TTL in Redis via a Lua script; payment uses the order ID as idempotency key, and the sale is finalised by inserting tickets under a unique (event, seat) constraint, so even if a hold is lost the database prevents double booking and the losing order is refunded automatically. Seat maps are served from cached projections."

### Remember this

**Holds are temporary and can be fast and approximate; the sale must be protected by a durable uniqueness guarantee.**

### Quick self-check

Why shouldn't a database row lock be held while the user enters card details?

*(Answer: It would hold locks for minutes, block other transactions and exhaust connections. A hold is a status with an expiry, written in a short transaction, not an open lock.)*

## Q14. How would you design an e-commerce checkout system coordinating orders, inventory, payments, and notifications?

### Step 1: Clarify requirements

- **Functional**:
  - Cart → checkout: validate cart and prices, apply promotions, calculate tax and shipping, reserve stock, take payment, create order, send confirmation.
  - Support card payments (via PSP), wallets; order status visible to the customer.
- **Non-functional**:
  - No double charges, no orders without payment, no overselling.
  - Checkout p95 < 2 s for the synchronous part.
  - Peak 1,000 orders/s on sale days; 99.95% availability for checkout.

### Step 2: Estimate scale

- 1,000 orders/s peak; each order calls pricing, inventory, payment → several thousand internal calls/s.
- Payment PSP latency 300 ms–2 s; 3-D Secure adds user interaction (seconds to minutes).
- Order data ~5 KB → 86 million orders/day at peak rate (sale day) ≈ 430 GB/day.
- **What this tells us:** the synchronous path must be short (reserve + authorise); everything else (notifications, fulfilment, analytics) asynchronous; orders and inventory need partitioning by order/SKU for sale-day volumes.

### Step 3: High-level design

```text
Client --> API Gateway --> Checkout service (orchestrator)
   1. Cart + Pricing/Promotion service: authoritative prices, discounts, tax, shipping
   2. Inventory service: reserve stock (TTL reservation)
   3. Order service: create order PENDING_PAYMENT (idempotency key)
   4. Payment service --> PSP: authorise (3DS redirect if needed)
   5. Order CONFIRMED -> outbox -> Kafka OrderConfirmed
Consumers: Notification, Fulfilment/Warehouse, Loyalty, Analytics, Search (stock levels)
Compensation: payment failed/timeout -> release reservation, order CANCELLED
```

### Step 4: Deep dive

**Idempotent checkout**

Client sends `Idempotency-Key` per checkout attempt. The order is created with that key (unique); retries return the same order and status instead of creating another.

**Saga (orchestrated by Checkout/Order)**

| Step | Action | Compensation |
|---|---|---|
| Price | Recalculate from authoritative pricing; reject if changed beyond tolerance (ask user to confirm) | — |
| Reserve stock | Conditional decrement per SKU per warehouse, reservation with expiry (15 min) | Release reservation |
| Create order | `PENDING_PAYMENT` with price snapshot | Cancel order |
| Authorise payment | PSP auth with idempotency key = order ID | Void authorisation |
| Confirm | Order `CONFIRMED`, reservation → committed allocation | Refund if later cancelled |
| Capture | At shipment (authorise-then-capture) | Refund |

**Payment specifics**

- 3-D Secure: the checkout returns `REQUIRES_ACTION` with a redirect; the PSP **webhook** or the return callback completes the order. Order status is driven by PSP events (webhooks are idempotent and verified by signature).
- Timeouts: if the PSP call times out, the order stays `PAYMENT_PENDING`; a reconciler queries the PSP by idempotency key before retrying (never charge blindly twice).

**Inventory**

Stock per SKU per warehouse: `UPDATE stock SET reserved = reserved + :q WHERE sku = ? AND available - reserved >= :q`; reservations expire and are released by a sweeper if not confirmed. Hot SKUs during sales: see Q15.

**Asynchronous consequences**

OrderConfirmed event (outbox) → notification (email/SMS/push), warehouse allocation, loyalty points, analytics. Each consumer is idempotent by event ID.

**Order status and customer view**

Order service exposes `GET /orders/{id}`; status updates pushed via notifications; the client polls during 3DS flows.

**Resilience**

Timeouts and circuit breakers on pricing/inventory/payment; degrade non-critical features (recommendations, loyalty preview) but fail checkout clearly when critical dependencies are down; rate limiting and queueing at the gateway on sale days.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Reserve before payment | No paying for unavailable items | Reservations hold stock; expiry needed |
| Authorise then capture | Easy cancellation (void), capture on ship | Two PSP operations; auth expiry (7 days typical) |
| Orchestrated saga | Clear state and compensation | Orchestrator complexity |
| Async notifications/fulfilment | Fast checkout | Eventual consistency for downstream views |

**Bottlenecks**: PSP throughput/latency (connection pools, multiple PSPs), hot SKUs (Q15), order DB writes on sale days (partition by order ID).

### Before/after: how an answer sounds

**Before**

> "The checkout service calls inventory, payment and email synchronously, and rolls back if something fails."

**After**

> "Checkout is an idempotent, orchestrated saga: authoritative pricing, a stock reservation with expiry, an order in PENDING_PAYMENT, then a PSP authorisation using the order ID as idempotency key. 3-D Secure and webhooks complete the order asynchronously; timeouts are resolved by querying the PSP, never by charging again. Confirmation publishes an event through an outbox, and notifications, fulfilment and loyalty react asynchronously. Failures trigger compensations: release stock, void authorisation, cancel the order."

### Remember this

**Keep checkout's synchronous path to the decisions that need it (price, stock, payment) and push every consequence to idempotent, asynchronous consumers.**

### Quick self-check

The PSP authorises the payment, but the webhook and the redirect both fail to reach you. How does the order get confirmed?

*(Answer: A reconciliation job queries the PSP for orders stuck in PAYMENT_PENDING, using the idempotency key or order reference, and completes them. Without that, the reservation expires and the authorisation is voided.)*

## Q15. How would you design an inventory service that handles concurrent purchases of limited-stock items?

### Step 1: Clarify requirements

- **Functional**:
  - Track stock per SKU per warehouse; reserve on checkout, commit on order confirmation, release on cancellation/expiry.
  - Show availability to shoppers; receive stock updates from warehouses (receipts, adjustments).
- **Non-functional**:
  - **No overselling** (or bounded, deliberate overselling where the business allows backorders).
  - Hot items: 20,000 purchase attempts/s on one SKU during drops.
  - Reservation latency p99 < 50 ms.

### Step 2: Estimate scale

- 5 million SKUs × 20 warehouses; 2,000 reservations/s normal, 20,000/s on one SKU during a drop.
- Availability reads 50,000/s (product pages).
- **What this tells us:** normal load is easy for a relational DB; the hot-SKU case is the real problem: a single row can't take 20,000 updates/s, so we need sharded counters or an in-memory atomic store with a durable log.

### Step 3: High-level design

```text
Checkout --> Inventory API
   normal SKUs:  PostgreSQL conditional updates (stock row per SKU+warehouse)
   hot SKUs:     Redis atomic counters (Lua), sharded into N buckets,
                 plus a durable reservation log
   both:         reservation records with expiry; outbox events StockReserved/Released
Warehouse systems --> stock adjustments --> Inventory DB --> events --> availability cache
Product pages --> availability cache (Redis/CDN, approximate)
```

### Step 4: Deep dive

**Normal path (DB)**

```sql
UPDATE stock SET reserved = reserved + :qty
WHERE sku = :sku AND warehouse = :wh AND on_hand - reserved >= :qty;   -- 1 row = success
INSERT INTO reservation (id, sku, wh, qty, order_id UNIQUE, expires_at) VALUES (...);
```

Conditional update = atomic check-and-decrement; no `SELECT ... FOR UPDATE` round trips needed. `order_id UNIQUE` makes retries idempotent.

**Hot SKU path**

Approach A: **Redis counter with Lua** (single-threaded atomicity, ~100k ops/s per shard):

```lua
-- KEYS[1]=stock key, KEYS[2]=reservation key; ARGV[1]=qty, ARGV[2]=ttl seconds
if redis.call('EXISTS', KEYS[2]) == 1 then return 1 end          -- idempotent retry
local left = tonumber(redis.call('GET', KEYS[1]) or '0')
if left < tonumber(ARGV[1]) then return 0 end
redis.call('DECRBY', KEYS[1], ARGV[1])
redis.call('SET', KEYS[2], ARGV[1], 'EX', ARGV[2])
return 1
```

Durability: every successful reservation is also written to a durable log (Kafka/DB) asynchronously; on Redis failover, stock is rebuilt from the DB (on-hand minus durable reservations). Allocate slightly conservative stock to Redis to absorb any lost decrements.

Approach B: **Sharded counters (stock buckets)**: split 10,000 units into 50 bucket rows of 200; each request picks a random bucket with stock (`UPDATE ... WHERE bucket = ? AND remaining >= qty`); contention spreads across rows. When buckets run low, rebalance or fall back to scanning others.

Approach C: **Queue the requests**: purchase requests for the hot SKU go to a Kafka partition processed by one worker sequentially (very high throughput for simple decrements, perfect ordering/fairness); users get an async result.

**Reservations and expiry**

Reservations expire (e.g. 10–15 min); a sweeper releases expired ones (DB: `reserved - qty`; Redis: `INCRBY` back), idempotent by reservation ID. Confirmation converts the reservation into a commitment (`on_hand -= qty`, `reserved -= qty` at shipment).

**Availability display**

Availability cache updated from events, rounded ("In stock", "Only 3 left", "Sold out") and slightly stale; the reservation is authoritative.

**Stock adjustments**

Warehouse receipts and cycle counts adjust `on_hand` through the same service (single writer), with an audit log.

### Step 5: Trade-offs and bottlenecks

| Approach | Benefit | Cost |
|---|---|---|
| DB conditional update | Simple, durable, exact | Row contention at very high rates on one SKU |
| Redis Lua counters | Very high throughput, low latency | Durability gaps → reconciliation, conservative allocation |
| Sharded bucket rows | Durable and parallel | "Sold out" detection and rebalancing complexity |
| Single-partition queue | Exact ordering, simple worker | Async UX; one worker's speed is the limit |

**Bottlenecks**: one hot SKU, reservation expiry storms (spread with jitter), cache freshness for "sold out" display.

### Before/after: how an answer sounds

**Before**

> "Read the stock, check it's above zero, then decrement it, with a lock."

**After**

> "Normal SKUs use a single conditional update that checks and decrements atomically, plus an idempotent reservation row with an expiry. For drop-style hot SKUs a single row can't take 20,000 updates a second, so I'd move the counter into Redis with a Lua script, log every reservation durably and reconcile, or split stock into bucket rows. Availability on product pages comes from an event-fed cache; the reservation is the only authority."

### Remember this

**Make check-and-decrement a single atomic operation, and spread hot counters before contention makes them the bottleneck.**

### Quick self-check

Two requests for the last unit run `UPDATE stock SET reserved = reserved + 1 WHERE sku = ? AND on_hand - reserved >= 1` at the same time. What happens?

*(Answer: The row lock serialises them. The first succeeds; the second re-evaluates the condition after the first commits, finds no stock and updates 0 rows, so it fails cleanly.)*

## Q16. How would you design an order-history service supporting millions of reads and writes per day?

### Step 1: Clarify requirements

- **Functional**:
  - Store every order and its status changes (placed, paid, shipped, delivered, returned).
  - Customers list their orders (newest first, paginated, filter by status/date) and view order details.
  - Support agents search orders by order ID, email, phone.
- **Non-functional**:
  - 10 years of history; list p99 < 150 ms; details p99 < 100 ms.
  - Order history is a read model: updates may lag the order service by a few seconds.

### Step 2: Estimate scale

- 5 million orders/day + 4 status updates each → 25 million writes/day ≈ 300/s average, 3,000/s peak.
- Reads: 20 million list/detail views/day ≈ 250/s average, 2,500/s peak.
- 10 years × 1.8 billion orders × 5 KB ≈ 9 TB (plus indexes).
- **What this tells us:** data volume needs partitioning; the main query is "orders by customer, newest first", which maps perfectly to a partition key (customer) with a clustering key (time).

### Step 3: High-level design

```text
Order service --outbox--> Kafka orders.events
                               --> History projector
                                    |--> Cassandra/DynamoDB:
                                    |     orders_by_customer (pk customer_id,
                                    |       ck created_at DESC, order_id)
                                    |     order_by_id (pk order_id): full document
                                    |--> OpenSearch (agent search)
Client --> History API --> cache (recent pages) --> wide-column store
Old orders (> 2 years) --> cold tier (S3/Parquet) via a lifecycle job; served on demand
```

### Step 4: Deep dive

**Tables (query-first modelling)**

```text
orders_by_customer
  partition key: customer_id (+ year bucket to bound partition size for heavy buyers)
  clustering:    created_at DESC, order_id
  columns:       order summary (total, status, first item image, item count)

order_by_id
  partition key: order_id
  columns:       full order document (lines, addresses, payments, status history)
```

Writes go to both tables (the projector does both; idempotent upserts keyed by order ID and event version).

**Pagination**

Keyset (cursor) pagination: `WHERE customer_id = ? AND created_at < :cursorTime LIMIT 20`; the cursor is an opaque token encoding the last `(created_at, order_id)`. No offsets (they get slower with depth and skip/duplicate items when new orders arrive).

**Projector correctness**

- Consumes events keyed by order ID (ordered per order); applies only if `event.version > stored.version` (out-of-order safety).
- Idempotent upserts; DLT for bad events; replay to rebuild.

**Read-your-writes**

Right after checkout, the order may not be in history yet: the client shows the order returned by checkout, or the API falls back to the order service for orders newer than N seconds.

**Agent search**

OpenSearch index on order ID, email, phone, status, dates (PII protected with access control and audit logging).

**Tiering**

Orders older than 2 years move to an archive (S3 + Parquet, queryable with Athena/Trino); the history API fetches archived orders on demand (slower) or shows "older orders" via an export request.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Dedicated read model (CQRS) | Fast queries, independent scaling | Eventual consistency; projector to run |
| Wide-column store by customer | Single-partition reads, linear scaling | Query flexibility limited; extra tables per query |
| Year buckets in partition key | Bounded partitions for heavy buyers | Paging across buckets |
| Archive tier | Cheap long-term storage | Slow access to old orders |

**Bottlenecks**: very large B2B customers (bucketing), projector lag during peaks (partition count and scaling), agent search load (separate cluster).

### Before/after: how an answer sounds

**Before**

> "Query the orders table in the order service with OFFSET pagination."

**After**

> "Order history is a read model built from order events. It's stored in a wide-column store keyed by customer and time-bucket, clustered by creation time descending, with a second table keyed by order ID for details. Pagination uses cursors, the projector applies events idempotently with version checks, recent orders fall back to the order service for read-your-writes, agents search through OpenSearch, and old orders move to a cheaper archive tier."

### Remember this

**Model the read store around the dominant query, partition by the entity users browse, and paginate with cursors.**

### Quick self-check

Why does offset pagination break when a customer places a new order while browsing page 2?

*(Answer: The new order shifts every row by one position, so page 2 repeats an item from page 1. Cursor pagination anchors on the last seen (time, id) and isn't affected.)*

## Q17. How would you design a notification platform supporting email, SMS, push, and in-app messages?

### Step 1: Clarify requirements

- **Functional**:
  - Services send notification requests (event or API) with a template ID, recipient and data.
  - Channels: email, SMS, mobile push, in-app inbox; channel selection by user preferences and notification type.
  - Templates with localisation; scheduling; rate limits/quiet hours; delivery tracking (sent, delivered, opened, failed).
  - Marketing (bulk) and transactional (OTP, order confirmation) traffic.
- **Non-functional**:
  - Transactional notifications delivered within seconds (OTP < 5 s); bulk campaigns can take hours.
  - No duplicates where avoidable (idempotency); no lost transactional notifications.
  - Respect opt-outs and regulations (GDPR, TCPA, unsubscribe links).

### Step 2: Estimate scale

- 50 million notifications/day; peaks of 50,000/s during campaigns; transactional ~2,000/s.
- Provider limits: SMS providers e.g. 100–1,000 msg/s per account; email providers tens of thousands/s; APNs/FCM high.
- In-app inbox: 50 million users × 100 messages retained ≈ 5 billion rows.
- **What this tells us:** separate queues per priority and channel so campaigns never delay OTPs; rate limiting toward each provider; a scalable inbox store.

### Step 3: High-level design

```text
Producers (services, campaign tool) --> Notification API / Kafka notification.requests
   --> Notification service: dedupe (idempotency key), preferences, template rendering,
       channel routing, scheduling
   --> per channel and priority queues:
        email.high / email.bulk / sms.high / sms.bulk / push.high / push.bulk
   --> channel workers --> providers (SES/SendGrid, Twilio/Vonage, APNs/FCM)
                       --> in-app: inbox store (Cassandra/DynamoDB) + WebSocket/SSE push
Provider callbacks (delivery receipts, bounces) --> status store + suppression lists
```

### Step 4: Deep dive

**Request contract**

`{idempotencyKey, userId, type: "ORDER_SHIPPED", priority: "HIGH", data: {...}, channels?: [...], sendAt?}`. Dedupe table keyed by `idempotencyKey` (TTL 7 days).

**Routing and preferences**

User preferences per notification type and channel (opt-ins, quiet hours, language, time zone); suppression lists (bounced emails, unsubscribed, STOP replies for SMS). Transactional/critical notifications may bypass marketing opt-outs (legally allowed), never bypass hard bounces.

**Templates**

Versioned templates per channel and locale (Mustache/Thymeleaf/Handlebars); rendering in the notification service; preview and approval workflow for marketing.

**Channel workers**

- Consume their queues with concurrency tuned to provider limits; token-bucket rate limiting per provider account.
- Retries with exponential backoff for transient errors (5xx, throttling 429); permanent failures (invalid number) → mark failed, update suppression.
- Failover to a secondary provider for SMS/email on sustained errors (circuit breaker).
- Idempotency toward providers where supported; record provider message IDs.

**Priority isolation**

Separate topics/queues and worker pools for high vs bulk priority; bulk campaigns are throttled and paused automatically if high-priority latency rises.

**In-app inbox**

Store messages per user (`pk user_id, ck created_at DESC`); unread counts in Redis; real-time delivery to connected clients via a WebSocket gateway (Q18); fetch on app open for offline users.

**Tracking**

Delivery events (sent, delivered, bounced, opened, clicked) from provider webhooks, stored per notification; analytics in a warehouse; dashboards for delivery rates per provider.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Queues per channel and priority | OTPs never wait behind campaigns | More topics and worker pools |
| At-least-once with idempotency keys | No lost notifications | Rare duplicates (provider-side) still possible |
| Provider abstraction + failover | Resilience | Different features/receipts per provider |
| Central preferences/suppression | Compliance, consistent UX | A shared critical dependency (cache it) |

**Bottlenecks**: provider rate limits (spread campaigns, multiple accounts), template rendering CPU for huge campaigns (pre-render per segment), inbox write volume.

### Before/after: how an answer sounds

**Before**

> "Each service calls the email or SMS API directly when it needs to notify someone."

**After**

> "Services publish notification requests with an idempotency key; a central service applies preferences, suppression lists and templates, and routes to per-channel, per-priority queues. Channel workers send through providers with rate limiting, retries, and failover; delivery receipts update status and suppression. High-priority messages like OTPs have their own queues and workers so campaigns can't delay them, and the in-app inbox is a per-user store with real-time push."

### Remember this

**Separate notifications by priority and channel, centralise preferences and templates, and treat providers as rate-limited, failing dependencies.**

### Quick self-check

A 10-million-email campaign is running and OTP emails start taking 2 minutes. What design element was missing?

*(Answer: Priority isolation. OTPs need their own queue and worker pool, or at least provider capacity reserved for them, so bulk traffic can't consume the throughput.)*

## Q18. How would you design a real-time chat application with message history, delivery status, and offline users?

### Step 1: Clarify requirements

- **Functional**:
  - One-to-one and group chats (up to 500 members); text and media.
  - Real-time delivery; message history with scrolling back; delivery status (sent, delivered, read).
  - Offline users receive messages when they reconnect, plus push notifications.
  - Multiple devices per user.
- **Non-functional**:
  - Delivery latency p99 < 300 ms within a region.
  - Messages never lost; ordered within a conversation.
  - 50 million DAU.

### Step 2: Estimate scale

- 50M DAU × 40 messages/day = 2 billion messages/day ≈ 23,000/s average, 100,000/s peak.
- Concurrent connections: ~10 million WebSockets at peak.
- Storage: 2B × 200 bytes ≈ 400 GB/day ≈ 150 TB/year (before replication); media in object storage.
- **What this tells us:** connection handling must scale horizontally (~100k connections per gateway node → ~100+ nodes); message storage needs a write-optimised partitioned store; routing between gateways needs a presence/session registry.

### Step 3: High-level design

```text
Clients <--WebSocket--> Gateway nodes (connection mgmt, auth, heartbeats)
                            |  publish/consume
                            v
                     Chat service (validate, assign sequence, persist, fan-out)
                       |-- Message store: Cassandra/ScyllaDB (pk conversation_id+bucket,
                       |                  ck message_seq)
                       |-- Session registry: Redis (user/device -> gateway node)
                       |-- Fan-out: Kafka (key = conversation_id) -> delivery workers
                       |-- Push service (APNs/FCM) for offline devices
                       |-- Media: presigned upload to S3, CDN delivery
Receipts (delivered/read) --> receipt store + fan-out to sender devices
```

### Step 4: Deep dive

**Sending a message**

1. Client sends `{clientMsgId, conversationId, body}` over WebSocket.
2. Chat service checks membership, assigns a **per-conversation sequence number** (e.g. Redis `INCR conv:{id}:seq`, or a sequence owned by the partition leader), persists the message (idempotent on `clientMsgId`), and acks the sender with `{seq, serverTimestamp}` → status **sent**.
3. Message event published to Kafka keyed by conversation ID (order preserved per conversation).
4. Delivery workers look up each recipient's online devices in the session registry and forward to the right gateway nodes; offline devices get a push notification.

**Delivered and read receipts**

Recipient device acks `delivered(seq)`; the read receipt is a per-user "last read seq" per conversation (one value, not per message), stored and fanned out to the sender. Groups show aggregated counts.

**Offline and reconnect sync**

Each device stores its last synced sequence per conversation. On reconnect: `GET /sync?since=...` returns messages with `seq > lastSeq` per conversation (paged), plus a conversation list ordered by last activity. Server-side "inbox" per user (conversation → last seq, unread count) makes this cheap.

**Message storage**

Partition by `(conversation_id, time bucket)` to bound partition size for long-lived chats; clustering by `seq` descending for "load older messages" with cursor pagination. Retention/TTL per product rules; end-to-end encryption (if required) means the server stores only ciphertext.

**Gateways**

Stateless apart from connections; sticky only through the connection itself. Heartbeats detect dead connections; on gateway failure clients reconnect to another node and resync from their last sequence, so no messages are lost.

**Group fan-out**

Small groups: fan-out on write to each member's devices. Very large groups/channels: fan-out on read (members fetch from the conversation log), with push only for mentions.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Per-conversation sequence numbers | Ordering, simple sync, read receipts as one number | Sequence generation per conversation (hot for huge groups) |
| Persist before ack | No lost messages | Write latency in the send path |
| Kafka fan-out keyed by conversation | Ordered delivery, decoupling | Extra hop latency (~ms) |
| Session registry in Redis | Routing to the right gateway | Stale entries on crashes (TTL + heartbeats) |

**Bottlenecks**: connection count (more gateway nodes, efficient Netty/virtual threads), hot conversations (large groups → fan-out on read), storage growth (TTL/tiering).

### Before/after: how an answer sounds

**Before**

> "Clients poll the server every few seconds for new messages stored in MySQL."

**After**

> "Clients hold WebSockets to stateless gateways. The chat service persists each message idempotently with a per-conversation sequence before acknowledging, then fans it out through Kafka keyed by conversation, routing through a Redis session registry to online devices and sending pushes to offline ones. Devices resync from their last sequence on reconnect, read receipts are a 'last read sequence' per user, and messages live in Cassandra partitioned by conversation and time bucket."

### Remember this

**Per-conversation sequence numbers make ordering, sync after reconnect and read receipts simple.**

### Quick self-check

A user's phone was offline for 3 hours. How does it get exactly the messages it missed, without duplicates?

*(Answer: It sends its last synced sequence for each conversation, and the server returns messages with a higher sequence. Messages are idempotent by client and server IDs, so a retry can't duplicate them.)*

## Q19. How would you design a friend or connection-request system with concurrent requests and real-time updates?

### Step 1: Clarify requirements

- **Functional**:
  - Send, accept, decline and cancel connection requests; remove a connection; block a user.
  - List connections and pending requests (incoming/outgoing); mutual connections count.
  - Real-time updates: the other user sees a new request or acceptance immediately.
  - Limits: max 5,000 connections, max 100 pending outgoing requests/day.
- **Non-functional**:
  - Concurrent actions must leave a consistent state (A and B sending requests to each other at the same moment → connected, not two pending requests).
  - Connection checks (`areConnected(a, b)`) are on hot paths (privacy checks): p99 < 10 ms.

### Step 2: Estimate scale

- 300 million users, average 200 connections → 60 billion directed edges (30B undirected).
- Request actions: 20 million/day ≈ 230/s average, 2,000/s peak.
- `areConnected` checks: 200,000/s (feed and profile privacy).
- **What this tells us:** edge storage must be partitioned by user; connection checks must be cached; writes are low but need atomicity per user pair.

### Step 3: High-level design

```text
Client --> Connections API --> Connection service
             |-- Pair store (PostgreSQL sharded by pair key): one row per unordered pair
             |-- Adjacency store (Cassandra: pk user_id, ck friend_id) for listing
             |-- Redis: areConnected cache / bloom filters, counts
             |-- outbox --> Kafka connection.events --> notification, feed, recommendations,
                                                       real-time gateway (WebSocket)
```

### Step 4: Deep dive

**One row per unordered pair**

`pair_key = (min(a,b), max(a,b))`; row holds `status` (`PENDING`, `CONNECTED`, `DECLINED`, `BLOCKED`), `requested_by`, `version`, timestamps. Because both directions map to the **same row**, concurrent actions by A and B serialise on that row.

**State machine with conditional updates**

```text
none --A sends--> PENDING(by A)
PENDING(by A) --B accepts--> CONNECTED
PENDING(by A) --B sends (crossing request)--> CONNECTED   (auto-accept)
PENDING(by A) --A cancels / B declines--> NONE / DECLINED
CONNECTED --either removes--> NONE
any --block--> BLOCKED(by X)  (only X can unblock)
```

```sql
INSERT INTO connection_pair (low, high, status, requested_by)
VALUES (:low, :high, 'PENDING', :me)
ON CONFLICT (low, high) DO UPDATE
   SET status = 'CONNECTED', version = connection_pair.version + 1
 WHERE connection_pair.status = 'PENDING' AND connection_pair.requested_by <> :me;
```

Accept: `UPDATE ... SET status='CONNECTED' WHERE low=? AND high=? AND status='PENDING' AND requested_by <> :me` (only the recipient can accept; double accept is a no-op).

**Adjacency lists**

After a pair becomes `CONNECTED`, an event updates both users' adjacency partitions (`friends_by_user`), and counts. Idempotent upserts; removal deletes both entries. The pair row is the source of truth; adjacency is a read model (reconciled periodically).

**Fast connection checks**

Redis set per user for small lists, or cache `conn:{low}:{high}` results with short TTL; invalidated by connection events. For mutual friends: intersect adjacency lists (cached for popular users) or precompute via batch jobs.

**Real-time updates**

Connection events → notification service → WebSocket gateway pushes "new request"/"request accepted" to online devices; push notifications otherwise. Clients reconcile by fetching pending lists on reconnect.

**Abuse limits**

Rate limits on requests per day; blocked state prevents new requests; spam detection on bulk requests.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Single row per unordered pair | Natural serialisation of concurrent actions | Pair key mapping everywhere |
| Adjacency as read model | Fast listing per user | Eventual consistency with the pair store |
| Cached connection checks | 200k checks/s cheaply | Invalidation on change |
| Auto-accept crossing requests | Intuitive outcome | Must handle in the state machine |

**Bottlenecks**: celebrity users with millions of followers (use a separate follow model, not mutual connections), mutual-friend computation (precompute/cache).

### Before/after: how an answer sounds

**Before**

> "We store friend requests in a table with from_user and to_user, and insert a row in each direction when accepted."

**After**

> "Each unordered pair has exactly one row, so A-to-B and B-to-A actions serialise on the same row; a conditional upsert implements the state machine, including auto-accepting crossing requests. Accepted connections emit events that update per-user adjacency lists, cached connection checks and real-time notifications over WebSockets. The pair row is the source of truth; everything else is a read model."

### Remember this

**Model a relationship between two users as one record keyed by the unordered pair, and drive every change through a conditional state machine.**

### Quick self-check

A and B click "Add friend" on each other's profiles in the same second. What ends up stored?

*(Answer: Both writes target the same pair row. The first inserts PENDING; the second finds PENDING requested by the other user and turns it into CONNECTED. They end up with one connection, not two pending requests.)*

## Q20. How would you design a social-media news feed, including feed generation and pagination?

### Step 1: Clarify requirements

- **Functional**:
  - Users follow others; the home feed shows posts from followed accounts, ranked (recency + relevance).
  - Infinite scroll pagination; new posts appear on refresh.
  - Posts include text, images and videos (media served from CDN).
- **Non-functional**:
  - Feed load p99 < 300 ms.
  - Posting visible to followers within seconds (eventual).
  - 200 million DAU; some accounts have 100 million followers.

### Step 2: Estimate scale

- 200M DAU × 10 feed loads/day = 2 billion loads/day ≈ 23,000/s, peak 70,000/s.
- 50 million posts/day ≈ 600/s; average 300 followers → 15 billion feed insertions/day with full fan-out (≈ 170,000/s).
- Feed cache: 200M users × 500 post IDs × 16 bytes ≈ 1.6 TB in memory (clustered).
- **What this tells us:** reads dominate, so precompute feeds (fan-out on write), but celebrity posts would cause millions of writes each → hybrid model.

### Step 3: High-level design

```text
Post service --> posts store (Cassandra, pk post_id) + media to S3/CDN
            --> Kafka posts.created --> Fan-out workers
                     normal authors: push post_id into each follower's feed list (Redis/
                                     Cassandra feed timeline, capped at ~800 entries)
                     celebrities:    no fan-out; stored in author's timeline only
Feed service (read):
   1. read precomputed timeline (post IDs)
   2. merge recent posts from followed celebrities (pull)
   3. rank (features + ML model), filter (blocked, deleted, seen)
   4. hydrate posts (post cache), return page + cursor
```

### Step 4: Deep dive

**Fan-out on write vs read**

| | Fan-out on write (push) | Fan-out on read (pull) |
|---|---|---|
| Write cost | O(followers) per post | O(1) |
| Read cost | O(1): read precomputed list | O(followees): merge many timelines |
| Good for | Most users (few hundred followers) | Celebrities (millions of followers) and inactive followers |

Hybrid: push for authors below a threshold (e.g. 100k followers); pull for celebrities at read time (few per user, cached heavily). Also skip pushing to users inactive for 30 days (build their feed on demand when they return).

**Timeline storage**

Redis sorted sets per user (`feed:{userId}` with score = timestamp or ranking score, capped with `ZREMRANGEBYRANK`) for active users; Cassandra as a durable backing store. Entries are post IDs plus author ID, not full posts.

**Ranking**

Candidate generation (timeline + celebrity posts + optional recommended posts) → feature fetch (engagement, affinity, recency) → ranking model → diversity rules. Ranking makes pure time-based pagination impossible, so the feed session needs a stable cursor.

**Pagination**

- On the first page, the server ranks a candidate set (e.g. 500 items), stores the ranked list in a short-lived **feed session** (Redis, 30 min), returns page 1 with a cursor `{sessionId, offset}`.
- Next pages read from the session (stable order, no duplicates even if new posts arrive).
- Pull-to-refresh creates a new session including items newer than the last seen.
- For purely chronological feeds: cursor = `(timestamp, postId)` of the last item.

**Hydration**

Post objects from a post cache (Redis/Memcached) with batch `MGET`; counters (likes/comments) from a counter service; media URLs on the CDN.

**Deletes and privacy**

Deleted or hidden posts filtered at read time (tombstones checked during hydration); unfollow removes future items and filters existing ones lazily.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Hybrid push/pull | Bounded write amplification, fast reads | Two code paths |
| IDs in timelines, hydrate later | Small timelines, edits/deletes reflected | Hydration calls per page |
| Feed sessions for ranked pagination | Stable pages | Memory per active session |
| Skip fan-out to inactive users | Saves large write volume | Slower first load for returning users |

**Bottlenecks**: fan-out workers during viral events (autoscaling, Kafka partitions), hot celebrity posts (heavy caching), ranking latency (precomputed features, model serving budgets).

### Before/after: how an answer sounds

**Before**

> "When a user opens the app, query the posts of everyone they follow, sorted by time."

**After**

> "Feeds are mostly precomputed: when an author posts, fan-out workers push the post ID into followers' capped timelines, except for celebrities, whose posts are pulled and merged at read time. The feed service merges candidates, ranks them, filters deleted or blocked content, and hydrates posts from a cache. Ranked results go into a short-lived feed session, so cursor pagination stays stable while new posts arrive."

### Remember this

**Fan-out on write for the many, fan-out on read for the few with huge audiences, and paginate ranked feeds from a stable snapshot.**

### Quick self-check

Why not push a celebrity's post into 100 million timelines?

*(Answer: It would mean 100 million writes for one post, with minutes of lag and a huge load spike. Pulling the celebrity's recent posts at read time costs a few cached lookups per feed load.)*

## Q21. How would you design a news aggregator that collects, deduplicates, and serves articles from multiple sources?

### Step 1: Clarify requirements

- **Functional**:
  - Ingest articles from thousands of publishers (RSS/Atom feeds, APIs, sitemaps, partner pushes).
  - Deduplicate identical and near-identical stories; cluster articles about the same event ("story clusters").
  - Categorise (topic, region, language), rank, and serve personalised and top-news feeds; search.
- **Non-functional**:
  - Breaking news visible within 1–2 minutes of publication.
  - Respect publishers' robots.txt, rate limits and licensing.
  - 10 million readers/day.

### Step 2: Estimate scale

- 20,000 sources; polling every 1–10 minutes → ~100 fetches/s.
- 1 million new articles/day ≈ 12/s (bursts during big events).
- Reads: 10M users × 20 page views ≈ 200M/day ≈ 2,300/s, peak 10,000/s.
- Article storage: 1M × 10 KB metadata + text ≈ 10 GB/day.
- **What this tells us:** ingestion is moderate but bursty and I/O bound; dedup/clustering is compute-heavy NLP; reads are cacheable (top stories are shared by many users).

### Step 3: High-level design

```text
Source registry --> Fetch scheduler --> Fetchers (HTTP, conditional GET, politeness)
   --> raw.articles (Kafka) --> Parser/normaliser (extract title, body, canonical URL,
       publish time, images, language)
   --> Dedup: exact (URL canonical + content hash) and near-dup (SimHash/MinHash LSH)
   --> Enrichment: classification, entities, embeddings --> Story clustering
   --> Article store (PostgreSQL/Cassandra) + Search index (OpenSearch)
   --> Ranking/feeds service --> Cache/CDN --> Readers
```

### Step 4: Deep dive

**Fetching**

- Per-source schedule adapted to publishing frequency (busy sources every minute, quiet ones hourly); conditional requests (`ETag`, `If-Modified-Since`) to save bandwidth; WebSub/push where publishers support it.
- Politeness: per-domain concurrency and rate limits; robots.txt cache; backoff on errors.

**Normalisation**

Canonical URL (strip tracking parameters, follow `rel=canonical`), language detection, boilerplate removal, publish time normalised to UTC.

**Deduplication**

| Level | Technique |
|---|---|
| Exact duplicate URL | Unique index on canonical URL hash |
| Same content, different URLs (syndication) | Content hash of normalised text |
| Near-duplicates (minor edits, wire stories rewritten) | **SimHash** (Hamming distance ≤ 3 on 64-bit fingerprints) or **MinHash + LSH** on shingles |

Duplicates are linked to the canonical article (earliest or most authoritative source) rather than discarded, so attribution is kept.

**Story clustering**

Articles about the same event are grouped by embedding similarity + named entities + time window (incremental clustering: assign to an existing cluster if similarity > threshold within 48 h, else create a new cluster). Each cluster has a representative headline and a set of sources.

**Ranking and serving**

- Top stories: cluster score = freshness decay × number of sources × source authority × engagement.
- Personalised feed: user interests (topics, followed sources) blended with top stories.
- Precompute top-story lists per region/language/topic every minute; cache in Redis and at the CDN (30–60 s TTL); personalised feeds assembled from these cached lists.

**Updates and corrections**

Articles can change (updated headlines, corrections): re-fetch recent articles periodically; versioned content; clusters updated.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Polling with adaptive frequency | Works with any source | Latency vs load trade-off; push preferred when offered |
| SimHash/MinHash near-dup detection | Scales to millions of articles | Tuning thresholds; false merges/splits |
| Incremental clustering | Real-time story grouping | Cluster drift; periodic re-clustering |
| Precomputed cached lists | Cheap reads | Up to a minute of staleness |

**Bottlenecks**: breaking-news bursts (scale parsers/enrichment via Kafka partitions), NLP cost (batch embeddings, GPU inference), publisher rate limits.

### Before/after: how an answer sounds

**Before**

> "A cron job reads RSS feeds into a database, and we show the newest articles."

**After**

> "An adaptive scheduler fetches sources politely with conditional requests, publishing raw articles to Kafka. A pipeline normalises them, removes exact duplicates by canonical URL and content hash, and links near-duplicates using SimHash. It then classifies articles and clusters them into stories by embeddings and entities. Rankings per region and topic are precomputed every minute and served from cache and CDN, with personalised feeds blended on top."

### Remember this

**Ingest as a stream, deduplicate at several levels (URL, content hash, near-duplicate fingerprint), and serve precomputed rankings.**

### Quick self-check

Two publishers run the same wire story with different headlines and a changed first paragraph. Which technique catches it?

*(Answer: Near-duplicate detection such as SimHash or MinHash on the body text. The URLs and exact content hashes differ, but the fingerprints are close.)*

## Q22. How would you design an e-commerce search system supporting filters and faceted search?

### Step 1: Clarify requirements

- **Functional**:
  - Full-text search over products (title, description, brand, attributes) with typo tolerance and synonyms.
  - Filters (category, brand, price range, size, colour, rating, in-stock) and **facets** with counts.
  - Sorting (relevance, price, newest, popularity); pagination; merchandising rules (boost/bury, pinned products).
- **Non-functional**:
  - Search p99 < 200 ms; 10,000 queries/s peak.
  - Price/stock changes reflected within ~1 minute.
  - 50 million products, multiple locales.

### Step 2: Estimate scale

- 50M products × 5 KB indexed document ≈ 250 GB primary index (+ replicas).
- Updates: 20 million price/stock changes/day ≈ 230/s, bursts of 5,000/s (bulk repricing).
- Queries: 10,000/s peak, each with 5–10 facet aggregations.
- **What this tells us:** an inverted-index search engine (OpenSearch/Elasticsearch/Solr) sharded and replicated; partial updates must be efficient; facet aggregations are the expensive part of queries.

### Step 3: High-level design

```text
Catalog service, Pricing, Inventory --events (CDC/Kafka)--> Indexer
   (joins into denormalised product documents, batches bulk updates)
   --> OpenSearch cluster (index per locale, shards x replicas;
       alias for zero-downtime reindex)
Client --> Search API --> query understanding (spell-check, synonyms, category prediction)
                     --> OpenSearch query + aggregations
                     --> post-processing (merchandising rules, personalisation re-rank)
                     --> cache (popular queries, 30-60 s)
```

### Step 4: Deep dive

**Document model**

Denormalised per product (or per variant with parent grouping): text fields with analysers (stemming, synonyms, n-grams for partial matches), keyword fields for filters (brand, category path, colour), numeric fields (price, rating), boolean `in_stock`, popularity signals. Variants (size/colour): nested documents or one document per variant with collapse on product ID.

**Query**

```json
{ "query": { "bool": {
      "must":   [ { "multi_match": { "query": "running shoes",
                    "fields": ["title^3", "brand^2", "description"],
                    "fuzziness": "AUTO" } } ],
      "filter": [ { "term": { "category_path": "shoes/running" } },
                  { "range": { "price": { "lte": 120 } } },
                  { "term": { "in_stock": true } } ] } },
  "aggs": { "brand": { "terms": { "field": "brand", "size": 20 } },
            "price": { "range": { "field": "price",
                       "ranges": [{"to": 50}, {"from": 50, "to": 100}, {"from": 100}] } } },
  "post_filter": { "terms": { "brand": ["nike"] } },
  "sort": ["_score", { "popularity": "desc" }], "size": 24 }
```

Using `post_filter` for the selected brand keeps the **brand facet counts** computed without that filter (users see counts for other brands), while results are filtered.

**Relevance**

BM25 text relevance + business signals (conversion rate, popularity, margin, availability) via function score or a learning-to-rank model; query understanding maps "nike running shoes men" into filters (brand, category, gender).

**Indexing pipeline**

- Product changes from catalog, price and stock arrive as events; the indexer builds full documents (or partial updates for price/stock) and sends **bulk** requests (batches of 1,000).
- Index refresh interval ~1 s (near real-time); bulk repricing throttled.
- **Full reindex** (schema/analyser change): build a new index from the catalog snapshot + replay events, then switch the alias atomically.

**Pagination**

`from/size` for the first pages (limit to e.g. 1,000 results), `search_after` for deeper scrolling.

**Performance**

Filter clauses cached by the engine; facets limited in size; caching of popular query results; shard count sized so each shard is 20–50 GB; replicas for read throughput.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Denormalised documents | Fast queries | Reindexing when shared data changes (brand rename) |
| Near-real-time refresh | Fresh results | Indexing overhead; 1 s visibility delay |
| Facets with post_filter | Correct UX counts | More aggregation work |
| Alias-based reindexing | Zero downtime schema changes | Double storage during reindex |

**Bottlenecks**: heavy aggregations (limit facet sizes, cache), bulk price updates during sales (throttle, partial updates), hot queries (cache).

### Before/after: how an answer sounds

**Before**

> "Use SQL LIKE queries with filters and GROUP BY for facet counts."

**After**

> "Products are indexed as denormalised documents in OpenSearch, fed by catalog, price and stock events with bulk partial updates. Queries combine text relevance with filter clauses and aggregations for facets, using post_filter so selected facets still show counts for alternatives. Query understanding turns phrases into filters, ranking blends BM25 with business signals, and schema changes reindex into a new index behind an alias with no downtime."

### Remember this

**Search is a denormalised, near-real-time read model: index from change events, filter with cached clauses, and compute facets with aggregations.**

### Quick self-check

A shopper selects the brand "Nike". Why should the brand facet still show counts for Adidas and Puma?

*(Answer: So the shopper can switch or add brands. Applying the brand filter as a post_filter keeps the brand aggregation computed over results without that filter.)*

## Q23. How would you design a search autocomplete service with low latency and frequently updated suggestions?

### Step 1: Clarify requirements

- **Functional**:
  - As the user types, return the top 5–10 suggestions for the prefix (queries, products, categories).
  - Rank by popularity, recency/trends and personal history; filter offensive suggestions.
  - Suggestions update with trends (new popular queries appear within minutes to an hour).
- **Non-functional**:
  - p99 < 50 ms end to end (the user is typing).
  - Very high QPS: every keystroke (debounced) is a request.

### Step 2: Estimate scale

- 50 million searches/day, average 6 keystrokes → 300M suggestion requests/day ≈ 3,500/s, peak 20,000/s.
- Unique queries in the last 30 days: ~100 million; keep the top 10 million for suggestions.
- **What this tells us:** responses must come from memory; precompute top-K per prefix; reads hugely outnumber updates.

### Step 3: High-level design

```text
Search logs --> Kafka --> Aggregation (Flink/Spark): counts per normalised query with decay,
                          filter (blocklist, min frequency) --> top queries
              --> Builder job: prefix -> top-K suggestions (trie or prefix table)
              --> versioned snapshot --> loaded by Suggest servers (in-memory) / Redis
Client (debounce 100 ms) --> CDN/edge cache (prefix responses, 1-5 min)
                         --> Suggest service (in-memory trie) --> merge personal history
```

### Step 4: Deep dive

**Data structure**

A **trie** where each node stores the precomputed **top-K** completions for that prefix (so a lookup is O(prefix length), no subtree traversal at query time). Memory: limit prefix depth (e.g. 20 characters) and K (10); compress with a radix tree or store as a sorted prefix table (`prefix → [suggestions]`) in a key-value store.

```text
prefix "ip" -> ["iphone 16", "ipad", "iphone case", "ipad pro", ...]
prefix "iph" -> ["iphone 16", "iphone case", "iphone 16 pro", ...]
```

**Building suggestions**

- Normalise queries (lowercase, trim, collapse spaces, remove punctuation), aggregate counts with **time decay** (e.g. exponentially weighted over 7 days), drop queries below a threshold, remove blocked terms and PII-like queries (emails, phone numbers).
- Batch rebuild hourly for the full set; a **streaming** layer computes trending queries over the last 5–15 minutes and injects them (merged at query time with a boost).

**Serving**

- Suggest servers load the snapshot into memory (blue/green swap when a new version arrives); stateless replicas behind a load balancer.
- Responses for short prefixes (1–3 characters) are identical for everyone → cached at CDN/edge.
- Personalisation: merge the user's recent searches (Redis list per user) at query time, then re-rank.

**Client behaviour**

Debounce (~100 ms), cancel in-flight requests when the user types more, cache prefix results client-side, prefetch the next likely prefix.

**Multi-language and fuzzy matching**

Separate tries per locale; typo tolerance via edit-distance on short tails or a fallback to the search engine's completion suggester.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Precomputed top-K per prefix | O(length) lookups, tiny latency | Memory; rebuild jobs |
| Batch + streaming trends | Stable base, fresh trends | Two pipelines to merge |
| Edge caching of short prefixes | Removes most load | Personalisation applied after (or client-side) |
| In-memory snapshots | Fast, simple scaling | Snapshot size limits; reload orchestration |

**Bottlenecks**: snapshot size (prune long tail), rebuild time (incremental updates), keystroke QPS (debounce, edge caching).

### Before/after: how an answer sounds

**Before**

> "For each keystroke, run a LIKE 'prefix%' query on the search logs table ordered by count."

**After**

> "Query logs are aggregated with time decay, cleaned and filtered, then a builder precomputes the top-K completions for every prefix into a trie snapshot that suggest servers load into memory. A streaming job injects trending queries within minutes. Short prefixes are cached at the edge, the client debounces and cancels requests, and personal history is merged at query time. Each lookup is O(prefix length) from memory."

### Remember this

**Autocomplete is a precomputation problem: store the top-K answers at each prefix so query time does almost no work.**

### Quick self-check

Why store top-K at each trie node instead of traversing the subtree under the prefix?

*(Answer: A short prefix like "a" can have millions of completions under it. Traversing and sorting them per keystroke would be far too slow; the precomputed list makes the lookup constant-sized.)*

## Q24. How would you design a leaderboard supporting frequent score updates and top-K queries?

### Step 1: Clarify requirements

- **Functional**:
  - Players' scores update frequently (game events).
  - Queries: global top 100, a player's rank and nearby players (±5), friends leaderboard, per-period boards (daily, weekly, all-time), per region.
- **Non-functional**:
  - Rank queries p99 < 50 ms; updates visible within a second.
  - 50 million players; ties broken by who reached the score first.

### Step 2: Estimate scale

- 5 million daily active players; score updates 50,000/s peak.
- Rank queries 20,000/s peak.
- Sorted set memory: 50M members × ~100 bytes ≈ 5 GB per board (all-time global).
- **What this tells us:** Redis sorted sets fit (O(log N) updates and rank queries); a single board of 50M entries fits on one node, but write throughput and HA need planning; daily boards are much smaller.

### Step 3: High-level design

```text
Game servers --score events--> Kafka (key = playerId)
   --> Score service: validates, computes new best/total score
       --> Redis sorted sets: lb:global:alltime, lb:global:2026-12-11, lb:region:eu:week-50
       --> durable store (DynamoDB/Cassandra/PostgreSQL): player scores (source of truth)
Clients --> Leaderboard API --> Redis (ZREVRANGE, ZREVRANK) --> player profiles cache
Period end --> snapshot job archives final boards, rewards distributed
```

### Step 4: Deep dive

**Redis sorted set operations**

```text
ZADD lb:global:alltime GT 15200 player:981      (GT: only increase best score)
ZINCRBY lb:daily:2026-12-11 50 player:981       (cumulative boards)
ZREVRANGE lb:global:alltime 0 99 WITHSCORES      (top 100)
ZREVRANK lb:global:alltime player:981            (player's rank, 0-based)
ZREVRANGE lb:global:alltime rank-5 rank+5        (neighbours)
```

All O(log N) (+ M for ranges).

**Tie-breaking**

Encode a composite score: `score * 10^10 + (MAX_TS - achievedAtSeconds)` (fits in a double's 53-bit integer precision for reasonable ranges), so for equal points the earlier achievement ranks higher.

**Periods**

Separate keys per period with TTL after the period ends + archival; for rolling windows, rebuild from the event log.

**Friends leaderboards**

Small sets: fetch friends' scores with `ZMSCORE` and sort in the app; or maintain per-user friend boards only for highly active users.

**Scaling**

- One very large board: Redis Cluster doesn't split a single key; a 50M-member sorted set on one primary handles tens of thousands of updates/s; use replicas for read scaling.
- Beyond that: **shard by score range** or by player hash with a two-level approach: each shard keeps its own sorted set; top-K = merge of shard top-Ks; global rank = sum of counts above the score in each shard (`ZCOUNT`): O(shards × log N).
- Approximate ranks for the long tail ("top 12%") via score histograms, exact ranks only for the top N.

**Durability and anti-cheat**

Scores validated server-side (game servers, not clients); the durable store is the source of truth; Redis boards can be rebuilt from it. Suspicious jumps flagged and removed (`ZREM`).

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Redis sorted sets | O(log N) updates/ranks, simple | Memory-bound; one key per node |
| Composite score for ties | Deterministic ordering | Encoding/decoding care |
| Durable store + rebuildable boards | Safety | Two writes per update |
| Sharded boards at extreme scale | Write scalability | Rank queries fan out to shards |

**Bottlenecks**: hot global board (replicas, batching updates per player per second), reward computation at period end (snapshot then process offline).

### Before/after: how an answer sounds

**Before**

> "Store scores in a SQL table and run ORDER BY score DESC LIMIT 100 and COUNT(*) for ranks."

**After**

> "Each board is a Redis sorted set: ZADD GT for best scores, ZINCRBY for cumulative ones, ZREVRANGE for the top 100, and ZREVRANK for a player's position, all O(log N). Ties are broken by encoding the achievement time into the score. Score events arrive through Kafka from trusted game servers and are written to a durable store, so boards can be rebuilt. Daily and weekly boards are separate keys archived at period end, and an extreme board can be sharded by score range."

### Remember this

**A leaderboard is a sorted set: keep it in memory for O(log N) ranks and keep a durable source to rebuild it.**

### Quick self-check

How do you compute a player's global rank if the board is sharded across 4 sorted sets by player hash?

*(Answer: Count members with a higher score in each shard (ZCOUNT from the player's score to +inf) and add the counts together. That's four O(log N) operations.)*

## Q25. How would you design a food-delivery platform with live order and delivery tracking?

### Step 1: Clarify requirements

- **Functional**:
  - Customers browse restaurants near them, order, pay.
  - Restaurants accept and prepare orders.
  - Couriers are assigned, pick up and deliver.
  - Live tracking: order status and the courier's position on a map with ETA.
- **Non-functional**:
  - Tracking updates every 3–5 s with < 2 s end-to-end delay.
  - Order placement highly available (dinner peaks).
  - Assignment must not give one order to two couriers or two orders to an unavailable courier.

### Step 2: Estimate scale

- 3 million orders/day, dinner peak 5× average ≈ 170 orders/s.
- 300,000 active couriers at peak sending GPS every 4 s ≈ 75,000 location updates/s.
- 500,000 customers watching tracking at peak.
- **What this tells us:** location ingestion is the heaviest write path and must avoid the transactional DB; tracking fan-out needs push connections; orders themselves are moderate volume.

### Step 3: High-level design

```text
Customer app --> API gateway --> Restaurant/Menu service (search by geo, cache)
                             --> Order service (PostgreSQL, saga with Payment)
                             --> Payment service
Restaurant tablet <--> Order service (accept, ready)
Courier app --GPS--> Location ingest (stateless) --> Kafka courier.locations (key courierId)
     --> Location service: latest position in Redis (GEO + hash), trail to time-series store
Dispatch service: candidates via Redis GEOSEARCH, scoring, offers, atomic assignment
Tracking: Order events + location stream --> Tracking service
          --> WebSocket gateway --> customers
ETA service: routing engine + prep-time model
```

### Step 4: Deep dive

**Order lifecycle (state machine)**

`PLACED → PAID → ACCEPTED (restaurant) → PREPARING → READY → PICKED_UP → DELIVERED` (+ `CANCELLED`, `REFUNDED`). Each transition is a conditional update with an event (outbox) consumed by tracking, notifications and analytics.

**Location ingestion**

- Couriers send batched positions (with timestamps) over HTTP/2 or MQTT; ingest validates and writes to Kafka (key = courier ID).
- Location service keeps only the **latest** position in Redis (`GEOADD couriers:city42 lon lat courier:77`, plus a hash with heading, speed, timestamp, status) and appends trails to a time-series store (for disputes and analytics).
- Stale positions (no update for 60 s) mark couriers as offline.

**Dispatch (assignment)**

1. When an order is accepted (or slightly before it's ready, based on prep time), find candidate couriers within radius: `GEOSEARCH ... BYRADIUS 3 km` filtered by status `AVAILABLE`.
2. Score by distance/ETA to restaurant, current load (batching two orders on the same route), rating, fairness.
3. Offer to the best courier with a timeout (15 s); on accept, **atomically assign**:

```sql
UPDATE courier_state SET status = 'ASSIGNED', order_id = :order, version = version + 1
WHERE courier_id = :c AND status = 'AVAILABLE';             -- 0 rows -> try next courier
UPDATE delivery SET courier_id = :c WHERE order_id = :order AND courier_id IS NULL;
```

Both in one transaction (or a Redis Lua script over both keys) prevent double assignment.

**Live tracking**

Tracking service subscribes to location updates for couriers with active deliveries and pushes positions to the customer's WebSocket connection (via a gateway with a session registry), throttled to one update per 3–5 s; ETA recomputed periodically. Clients smooth movement between points.

**Restaurant discovery**

Restaurant index by geohash/H3 cells with delivery zones; menus and availability cached; search in OpenSearch with geo filters.

**Failure handling**

Courier app offline → reassign after timeout; restaurant doesn't accept within N minutes → cancel and refund; payment authorisation captured on delivery.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Latest location in Redis, trail elsewhere | Fast geo queries, cheap writes | Redis memory per city; durability via Kafka replay |
| Kafka for location stream | Absorbs 75k updates/s, multiple consumers | Slight delay |
| Offer-and-accept dispatch with atomic assignment | No double assignment | Offer timeouts add delay |
| WebSocket push for tracking | Real-time UX | Connection infrastructure |

**Bottlenecks**: dinner peaks in dense cities (partition by city/region), dispatch optimisation cost (batching windows of a few seconds), GPS noise (map matching).

### Before/after: how an answer sounds

**Before**

> "Couriers update their location in the orders table every few seconds, and customers poll the order endpoint."

**After**

> "Courier GPS updates flow through a stateless ingest into Kafka; the location service keeps only the latest position per courier in Redis GEO and the trail in a time-series store. Dispatch finds nearby available couriers with GEOSEARCH, scores them, sends an offer and assigns atomically with a conditional update, so no courier gets two orders. Order transitions are a state machine emitting events, and a tracking service pushes throttled positions and ETAs to customers over WebSockets."

### Remember this

**Separate the high-volume location stream from transactional order state, and make courier assignment an atomic conditional update.**

### Quick self-check

Why not store every GPS point in the orders PostgreSQL database?

*(Answer: At 75,000 writes a second, mostly read once, it would overload the transactional database. The latest position belongs in Redis and the history in a time-series or log store.)*

## Q26. How would you design a ride-hailing platform with location updates, nearby-driver search, and ride matching?

### Step 1: Clarify requirements

- **Functional**:
  - Riders request rides (pickup, destination, ride type); see fare estimate and ETA.
  - Drivers stream locations; nearby available drivers are found and matched.
  - Trip lifecycle with live tracking, payment at the end, ratings.
  - Surge pricing based on supply and demand per area.
- **Non-functional**:
  - Matching within a few seconds; location freshness ~4 s.
  - A driver is never matched to two riders; a rider never gets two drivers.
  - Global, multi-city; each city mostly independent.

### Step 2: Estimate scale

- 5 million drivers online at peak globally; location every 4 s → 1.25 million updates/s.
- 50,000 ride requests/minute at peak ≈ 800/s; each triggers nearby-driver searches.
- **What this tells us:** location updates dominate and must be handled in memory, partitioned geographically; matching is a per-city problem, which allows sharding by city/region.

### Step 3: High-level design

```text
Driver app --location--> Edge/ingest --> Kafka (partition by city/cell)
     --> Location service (per city shard): in-memory geo index of available drivers
         (H3 cells / geohash -> driver set), latest state in Redis
Rider app --request--> Ride service --> Matching service (per city)
     1. find candidates in nearby cells (expanding rings)
     2. ETA via routing service, rank
     3. offer to driver (lock driver), wait accept (10 s), fallback to next
     4. trip created (Trip DB, state machine)
Pricing service: supply/demand per cell -> surge multiplier
Trip tracking: WebSockets for rider and driver; Payment at trip end
```

### Step 4: Deep dive

**Geospatial index**

Divide the map into hexagonal **H3 cells** (or geohash/S2). Each location update moves the driver between cell sets (`cell → {driverIds}`) in the city shard's memory (or Redis GEO per city). Nearby search: look up the rider's cell and k-rings around it until enough candidates are found; then filter by status, vehicle type, and compute road ETA (not straight-line distance).

**Matching and locking**

```text
Matching picks driver D for ride R
  -> atomic reserve: driver_state[D] AVAILABLE -> OFFERED(R)  (CAS in Redis/Lua or DB)
  -> push offer to D; timeout 10 s
  -> accept: OFFERED(R) -> ON_TRIP(R); ride R -> MATCHED(D) (same atomic step)
  -> decline/timeout: back to AVAILABLE; try next candidate
```

Each driver can be in only one offer at a time, so concurrent matchers in the same city can't double-book. Batched matching (collect requests for 1–2 s and solve an assignment problem) improves global efficiency in dense areas.

**Trip lifecycle**

`REQUESTED → MATCHED → DRIVER_ARRIVING → IN_PROGRESS → COMPLETED → PAID` (+ cancellations with fees). Stored in a strongly consistent DB per region; events to billing, notifications, analytics.

**Surge pricing**

Stream processing over requests and available drivers per cell per minute computes a demand/supply ratio → multiplier; smoothed to avoid oscillation; the quoted fare is locked for a few minutes with an ID.

**Location data handling**

Latest location in memory/Redis; full trails written asynchronously to a time-series/cold store (trip receipts, disputes, safety). Locations during a trip are pushed to the rider via WebSocket, throttled.

**Sharding and resilience**

Shard by city/region; each shard's location state can be rebuilt from the Kafka stream within seconds. Cross-region independence keeps failures local.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| H3 cells in memory per city | Fast nearby search at 1M+ updates/s | Shard management; rebuild on failover |
| Driver-level atomic offer state | No double matching | Offer timeouts slow matching when drivers decline |
| Batched matching | Better global assignments | 1–2 s added latency |
| Per-city sharding | Locality, isolation | Cities near borders, airports with cross-city trips |

**Bottlenecks**: big events (concerts) creating hot cells (finer cells, more shards), ETA computation cost (cached routing, precomputed road graph partitions).

### Before/after: how an answer sounds

**Before**

> "Store driver locations in a database and query drivers within 2 km using latitude/longitude ranges."

**After**

> "Driver updates arrive at over a million a second, so each city shard keeps an in-memory H3 cell index of available drivers fed from Kafka. Matching searches expanding rings of cells, ranks candidates by road ETA, and reserves a driver with an atomic AVAILABLE-to-OFFERED transition before sending the offer, so two riders can't get the same driver. Trips are a state machine in a regional database, surge pricing comes from streaming supply and demand per cell, and shards rebuild their state from the stream."

### Remember this

**Ride matching is geo-indexed state per city plus an atomic reservation on the driver.**

### Quick self-check

Two matchers pick the same driver for two riders at the same instant. What prevents a double booking?

*(Answer: The driver's state changes from AVAILABLE to OFFERED with a compare-and-set. Only one matcher succeeds; the other sees the driver is no longer available and moves to its next candidate.)*

## Q27. How would you design a distributed task queue with scheduling, retries, and worker failure recovery?

### Step 1: Clarify requirements

- **Functional**:
  - Producers enqueue tasks (type, payload, priority, optional run-at time, idempotency key).
  - Workers pull tasks of the types they handle; report success/failure.
  - Delayed/scheduled tasks; retries with backoff; dead-letter after N attempts.
  - Task status queries; cancellation.
- **Non-functional**:
  - At-least-once execution; no task lost if a worker crashes mid-task.
  - 10,000 tasks/s; tasks run from milliseconds to hours.
  - Fairness between tenants; priorities.

### Step 2: Estimate scale

- 10,000 enqueues/s peak → 860 million tasks/day.
- Task metadata ~1 KB → ~860 GB/day if all kept; retain 7 days then archive.
- Delayed tasks: up to 100 million scheduled in the future.
- **What this tells us:** the ready queue needs high-throughput claiming; scheduled tasks need a time index; state must be partitioned.

### Step 3: High-level design

```text
Producers --> Task API --> Task store
                           (partitioned: PostgreSQL by task_id hash, or Cassandra)
                 |--> ready queues per type/priority (Kafka/Redis streams/DB queue table)
Scheduler (leader per partition): moves due delayed tasks -> ready queues
                                  (time-bucketed index)
Workers --> claim task (lease with visibility timeout) --> heartbeat --> ack / fail
Reaper: expired leases -> re-queue (attempt+1) or dead-letter
Status API, DLQ console, metrics
```

### Step 4: Deep dive

**Task states**

`SCHEDULED → READY → RUNNING (leased) → SUCCEEDED` / `FAILED_RETRYABLE → READY (after backoff)` / `DEAD` (max attempts) / `CANCELLED`.

**Claiming with leases (visibility timeout)**

Database-backed variant:

```sql
WITH next AS (
  SELECT id FROM task
  WHERE queue = :q AND status = 'READY' AND run_at <= now()
  ORDER BY priority DESC, run_at
  LIMIT 10
  FOR UPDATE SKIP LOCKED)
UPDATE task t SET status = 'RUNNING', lease_owner = :worker,
       lease_until = now() + interval '60 seconds', attempts = attempts + 1
FROM next WHERE t.id = next.id
RETURNING t.*;
```

Workers **heartbeat** to extend the lease for long tasks; if a worker dies, the lease expires and the reaper returns the task to `READY` (or the next claim query includes `status='RUNNING' AND lease_until < now()`). The same pattern is what SQS visibility timeouts provide.

**Fencing**

Completion updates check the lease: `UPDATE task SET status='SUCCEEDED' WHERE id=? AND lease_owner=:me AND attempts=:attempt`; a zombie worker whose lease expired can't overwrite the newer attempt's result. Side effects of tasks use the task ID as an idempotency key.

**Scheduling delayed tasks**

Index on `(run_at)` for scheduled tasks; the scheduler moves due tasks in batches; for very large volumes use **time buckets** (e.g. per-minute buckets) so the scheduler reads only the current bucket; hierarchical timing wheels for in-memory precision.

**Retries**

Exponential backoff with jitter: `run_at = now() + base * 2^attempts + random`; per-task-type max attempts and non-retryable error classes; DLQ with payload, error, attempt history; replay tooling.

**Priorities and fairness**

Separate queues per priority with weighted polling; per-tenant quotas (round-robin across tenant sub-queues) so one tenant's flood doesn't starve others.

**Kafka-based alternative**

Kafka gives throughput and ordering per key, but not per-message acks or delays; implement delays with retry topics and pause/resume, or use share groups (queue semantics, newer Kafka) or a broker with per-message acks (RabbitMQ, SQS).

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Leases + heartbeats | Recovery from worker crashes | Duplicate execution possible (at-least-once) → idempotent tasks |
| DB queue with SKIP LOCKED | Transactional, simple, observable | Throughput limits per partition; vacuum churn |
| Time-bucketed scheduling | Scales to 100M future tasks | Bucket granularity bounds precision |
| Per-tenant fairness | No starvation | More complex polling |

**Bottlenecks**: hot queue table (partition by queue/hash), heartbeat write load for long tasks (longer leases), DLQ growth (alerting).

### Before/after: how an answer sounds

**Before**

> "Put tasks in a table, have workers select pending rows and update them to done."

**After**

> "Tasks live in a partitioned store with a state machine. Workers claim batches with SKIP LOCKED, which gives them a lease with a visibility timeout that they extend by heartbeat. Expired leases are reclaimed, and completions are fenced by lease owner and attempt so zombie workers can't overwrite results. Delayed tasks sit in a time-bucketed index that a scheduler promotes, retries use exponential backoff with jitter up to a dead-letter queue, and tasks are idempotent because execution is at-least-once."

### Remember this

**A reliable task queue is leases plus idempotent tasks: claim with a timeout, heartbeat while working, reclaim on expiry, fence late completions.**

### Quick self-check

A worker freezes in a long GC pause, its lease expires, another worker runs the task, then the first worker wakes up and tries to mark it done. What happens?

*(Answer: Its completion update includes its lease owner and attempt number, which no longer match, so it updates nothing. The task's side effects are protected by the task-ID idempotency key.)*

## Q28. How would you design a large-file upload service with resumable uploads and asynchronous processing?

### Step 1: Clarify requirements

- **Functional**:
  - Users upload files up to 50 GB (videos, datasets, backups) from web and mobile.
  - Uploads resume after network failures or app restarts, without re-sending completed parts.
  - After upload: virus scan, checksum verification, metadata extraction, thumbnails/transcoding, then the file becomes available.
  - Upload progress and processing status visible to the user.
- **Non-functional**:
  - Application servers must not proxy file bytes (cost, scalability).
  - Files are stored durably and encrypted; access controlled.

### Step 2: Estimate scale

- 1 million uploads/day, average 200 MB → 200 TB/day of ingress.
- Concurrent uploads: ~20,000; parts of 16 MB → many parallel part uploads.
- Processing: scanning and thumbnails at ~10 uploads/s average, bursts of 100/s.
- **What this tells us:** bytes must go **directly to object storage** (multipart uploads with presigned URLs); the service only coordinates metadata; processing is an asynchronous, scalable pipeline.

### Step 3: High-level design

```text
Client --1. POST /uploads (name, size, checksum)--> Upload API
        <- uploadId, partSize, presigned URLs for parts (S3 multipart upload)
Client --2. PUT parts directly--> S3 (parallel, retry failed parts)
Client --3. POST /uploads/{id}/complete (part ETags)--> Upload API
                                     --> S3 CompleteMultipartUpload
S3 event --> queue (SQS/Kafka) --> Processing pipeline:
        verify checksum -> virus scan -> metadata extraction -> thumbnails/transcode
        -> status READY (metadata DB) -> notify user
Upload metadata DB: upload(id, user, status, size, parts_done, s3_key, checksum, ...)
```

### Step 4: Deep dive

**Resumability**

- The upload session (`uploadId`, S3 multipart `UploadId`, part size, expected parts) is stored server-side; the client stores the `uploadId` locally.
- On resume, the client calls `GET /uploads/{id}` → the server lists already uploaded parts (`ListParts`) and returns presigned URLs for the missing ones.
- Presigned URLs are short-lived (e.g. 1 hour) and per part; the client requests fresh ones when they expire.
- Alternative protocol: **tus** (open resumable upload protocol) with a tus server in front of object storage.

**Integrity**

Per-part checksums (`Content-MD5` or `x-amz-checksum-sha256`) verified by S3; a whole-file checksum provided by the client is verified during processing.

**Abandoned uploads**

S3 lifecycle rule `AbortIncompleteMultipartUpload` after 7 days; the session record marked `EXPIRED`. Quotas per user limit concurrent sessions and total size.

**Processing pipeline**

- Triggered by the object-created event (or by the complete call) via a durable queue.
- Steps as idempotent workers keyed by upload ID; state machine `UPLOADED → SCANNING → PROCESSING → READY` (or `REJECTED` for malware, `FAILED` with retry/DLQ).
- Heavy jobs (transcoding) on autoscaled worker pools or a managed service (MediaConvert); outputs stored under derived keys.
- Quarantine bucket for new uploads; files move (or become accessible) only after a clean scan.

**Access and security**

Server-side encryption (SSE-KMS), private buckets, downloads via short-lived presigned GET URLs or CDN signed URLs; content-type validation; size limits enforced by presigned URL conditions.

**Progress and status**

Client computes upload progress locally; processing status via polling `GET /uploads/{id}` or push notifications/WebSocket.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Direct-to-S3 multipart with presigned URLs | No app bandwidth; parallel and resumable | Client logic more complex |
| Server-side session tracking | Resume across devices/restarts | Session state to manage and expire |
| Async processing via events | Scales independently; upload finishes fast | File not usable immediately |
| Quarantine until scanned | Security | Delay before availability |

**Bottlenecks**: client bandwidth (parallel parts, part size tuning), processing bursts (queue + autoscaling), S3 request rates per prefix (spread keys).

### Before/after: how an answer sounds

**Before**

> "The client posts the file to our Spring Boot endpoint, which saves it to disk and then to S3."

**After**

> "The API creates an upload session and hands out presigned URLs for S3 multipart parts, so bytes go straight to object storage in parallel. Resuming means asking the server which parts exist and getting fresh URLs for the rest; abandoned uploads are cleaned up by a lifecycle rule. Completion triggers an event-driven, idempotent pipeline: checksum, virus scan in a quarantine bucket, metadata, thumbnails. Only then is the file marked READY and the user notified."

### Remember this

**Coordinate uploads in the service, move the bytes directly between client and object storage, and process asynchronously.**

### Quick self-check

The mobile app is killed at 70% of a 10 GB upload. What does the user lose?

*(Answer: Only the part that was in flight. On restart, the app asks for the session's uploaded parts and uploads the remaining ones with fresh presigned URLs.)*

## Q29. How would you design an audit logging system that captures database changes and supports investigation?

### Step 1: Clarify requirements

- **Functional**:
  - Capture who changed what, when, from where, and why: before/after values for business entities (customers, accounts, limits, permissions).
  - Capture both application actions (user X approved payment Y) and raw data changes (including direct DB edits).
  - Search and investigate: all changes to an entity, all actions by a user, changes in a time range; export for auditors.
- **Non-functional**:
  - **Tamper-evident**, append-only; retention 7–10 years (regulatory).
  - No impact on application latency; no lost audit events.
  - Access to audit data itself is restricted and audited.

### Step 2: Estimate scale

- 50 million business changes/day ≈ 600/s average, 5,000/s peak.
- Audit record ~1 KB (before/after diff + context) → 50 GB/day ≈ 18 TB/year; 10 years ≈ 180 TB.
- Queries: low volume (investigations), but must return in seconds over years of data.
- **What this tells us:** write-optimised, append-only storage with tiering (hot searchable store for months, cheap immutable archive for years); capture must be asynchronous and reliable.

### Step 3: High-level design

```text
Application --> business tx + audit context (user, request id, reason),
                written in the same transaction
             (audit_context table or session variables picked up by CDC)
Database WAL --> Debezium CDC --> Kafka audit.raw (row-level before/after)
Application domain events (outbox) --> Kafka audit.actions (who did what, why)
   --> Audit processor: correlate, enrich (actor, IP, tenant), compute diffs,
       hash-chain, redact/encrypt sensitive fields
   --> Hot store: OpenSearch/ClickHouse (12-24 months, searchable)
   --> Archive: S3 with Object Lock (WORM, compliance mode), Parquet, 10 years
Investigation UI --> query API (RBAC, every query audited)
```

### Step 4: Deep dive

**Capturing changes**

- **CDC (Debezium)** captures every committed row change from the WAL, including changes made outside the application (scripts, admin SQL), with before/after images (`REPLICA IDENTITY FULL` in PostgreSQL for full before images).
- **Actor context**: CDC alone doesn't know *who*. The application writes `transaction_context(tx_id, user_id, request_id, reason)` in the same transaction (Debezium captures it; the processor joins by transaction ID), or sets session variables written by triggers.
- **Semantic actions**: application-level audit events via outbox ("LIMIT_INCREASED by user 17, approved by 22"), which are more meaningful for investigators than row diffs.

**Record format**

```json
{ "auditId": "...", "occurredAt": "2026-12-11T10:02:03.120Z", "txId": 99812731,
  "actor": {"userId": "u-17", "ip": "10.2.3.4", "channel": "backoffice"},
  "entity": {"type": "Account", "id": "ACC-77"}, "action": "UPDATE",
  "changes": [{"field": "dailyLimit", "old": 5000, "new": 20000}],
  "reason": "Customer request #4411", "prevHash": "ab12...", "hash": "f09c..." }
```

**Tamper evidence**

- Hash chain per partition (each record includes the previous record's hash); periodic anchoring of the chain head (signed digest stored separately or with a timestamping service).
- Archive in S3 **Object Lock (compliance mode)** so nobody, including admins, can delete or modify within retention.
- Separate account/permissions for audit storage; application services can write only via the pipeline.

**Search**

Hot index with fields: entity type/ID, actor, action, time, tenant; queries like "all changes to ACC-77 in 2026" or "all actions by u-17 last week". Older data via Athena/Trino over Parquet partitioned by date and entity type.

**Privacy**

Sensitive fields (card numbers, passwords) never stored in clear: masked or encrypted with keys that allow crypto-shredding where regulations require deletion of personal data.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| CDC for row changes | Captures every change, no app code per entity | Needs actor context join; schema changes affect parsing |
| App-level action events | Business meaning ("why") | Developers must emit them |
| Hash chains + WORM archive | Tamper evidence for auditors | Complexity in verification tooling |
| Hot + cold tiers | Cost-effective 10-year retention | Slower queries on old data |

**Bottlenecks**: CDC lag during bulk updates (monitor, scale connectors), large before/after images (diffs only, compress), investigation queries over years (partitioning by date/entity).

### Before/after: how an answer sounds

**Before**

> "Add an audit table and insert into it from the service whenever something changes."

**After**

> "Debezium captures every committed row change from the WAL, so nothing is missed, even direct SQL. The application adds actor and reason context in the same transaction plus semantic action events through an outbox. A processor correlates them by transaction ID, computes diffs, masks sensitive fields and hash-chains the records. Recent data is searchable in OpenSearch; everything is archived to S3 with Object Lock for ten years, and access to the audit data is itself audited."

### Remember this

**Capture changes at the database log for completeness, add business context from the application for meaning, and store immutably for trust.**

### Quick self-check

A DBA fixes a row with a manual UPDATE in production. Does the audit system see it?

*(Answer: Yes. CDC reads the database log, so the change is captured with before and after values. It shows up without application context, which itself flags it for review.)*

## Q30. How would you design a feature-flag and configuration service that distributes changes across applications?

### Step 1: Clarify requirements

- **Functional**:
  - Define flags (boolean, multivariate) and configuration values; targeting rules (user attributes, tenant, region, percentage rollouts).
  - Evaluate flags in services (Java, Node, mobile, web) with low latency.
  - Change propagation to all applications within seconds; audit trail, approvals, scheduled changes, kill switches.
- **Non-functional**:
  - Flag evaluation must not depend on a network call per request (p99 < 1 ms).
  - Applications must keep working if the flag service is down (last known config).
  - Consistency: a user should get the same variant across requests (sticky bucketing).

### Step 2: Estimate scale

- 2,000 services/instances × average 50 instances = 100,000 SDK clients; 10,000 flags.
- Flag evaluations: millions/s (in-process), not hitting the service.
- Changes: a few hundred per day; must propagate to 100,000 clients within 5 s.
- **What this tells us:** this is a **distribution** problem, not a query problem: push compact rule sets to clients and evaluate locally.

### Step 3: High-level design

```text
Admin UI/API --> Flag service (PostgreSQL: flags, rules, versions, audit, approvals)
   --> on change: new versioned snapshot per environment/project
   --> Distribution: streaming endpoint (SSE/gRPC stream) via edge relays/CDN
       + snapshot files in object storage/CDN (polling fallback)
SDKs in services: load snapshot at startup, keep a streaming connection for updates,
   evaluate locally, cache to local disk (last known good)
Evaluation events (sampled) --> analytics (exposures for experiments)
```

### Step 4: Deep dive

**Flag definition**

```json
{ "key": "new-checkout", "version": 42, "enabled": true,
  "variants": {"on": true, "off": false},
  "rules": [ {"if": {"attr": "tenant", "in": ["acme", "globex"]}, "serve": "on"},
             {"if": {"attr": "country", "eq": "DE"},
              "rollout": {"on": 20, "off": 80}, "bucketBy": "userId"} ],
  "default": "off" }
```

**Local evaluation and sticky bucketing**

`bucket = hash(flagKey + salt + userId) % 100`; the same user always lands in the same bucket, so a 20% rollout is stable and can grow to 50% without flipping users who already had it.

**Propagation**

- Clients hold a streaming connection (SSE) to relay nodes; on change, the service publishes a version number/delta; clients apply it or fetch the new snapshot.
- Relays fan out to thousands of clients and cache snapshots; CDN hosts full snapshots for polling clients (mobile, serverless).
- Versions are monotonic; clients ignore older versions; periodic full sync corrects missed deltas.

**Resilience**

SDKs start from a local cached snapshot if the service is unreachable; defaults in code for every flag; streaming reconnect with backoff; no network call in the request path.

**Governance**

Change audit (who, what, when, why), approvals for production, scheduled changes, gradual rollouts with automatic rollback on error-rate increase (integration with monitoring), flag lifecycle (stale flag cleanup reminders).

**Config vs flags**

Same distribution mechanism for dynamic configuration values (timeouts, limits) with schema validation and type checks; secrets never stored here.

**Standards**

OpenFeature SDK interface in applications so the provider can be swapped (LaunchDarkly, Unleash, Flagd, in-house).

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Local evaluation | Sub-microsecond evaluation, resilience | Rules (and targeting attributes) visible to clients: no secrets in rules; client-side flags need server-side evaluation for sensitive rules |
| Streaming + snapshot fallback | Fast propagation, robust | Relay infrastructure |
| Hash-based bucketing | Sticky, stateless | Re-bucketing if salt changes |
| Versioned snapshots | Consistent state per client | Snapshot size grows with flags (prune stale flags) |

**Bottlenecks**: reconnection storms after relay restarts (jittered backoff), huge snapshots (per-project segmentation), mobile clients (polling CDN).

### Before/after: how an answer sounds

**Before**

> "Every request calls the flag service's REST API to check whether a feature is enabled."

**After**

> "SDKs load versioned rule snapshots and evaluate flags locally, with deterministic hash bucketing for sticky percentage rollouts. Changes are pushed over streaming connections through relay nodes, with CDN-hosted snapshots as a fallback, so 100,000 clients update within seconds. Clients keep the last known good snapshot on disk and code defaults, so an outage of the flag service changes nothing. Every change is versioned, audited, approvable and can roll back automatically."

### Remember this

**Feature flags are evaluated locally and distributed by push; the central service manages rules, not requests.**

### Quick self-check

Why does a 20% rollout increased to 30% not flip anyone from "on" to "off"?

*(Answer: Users are bucketed by a stable hash into 0–99. The 20% group (buckets 0–19) is a subset of the 30% group (buckets 0–29).)*

## Q31. How would you design a scalable authentication service supporting multiple applications and session revocation?

### Step 1: Clarify requirements

- **Functional**:
  - Single sign-on across web, mobile and partner applications (OAuth 2.1 / OpenID Connect).
  - Login with password + MFA, social/enterprise identity providers (SAML/OIDC federation), passkeys.
  - Issue tokens to applications; refresh; logout from one app or all devices; admin-forced revocation (compromised account, employee offboarding).
  - Service-to-service authentication (client credentials).
- **Non-functional**:
  - Token validation on every API request must be fast (no central call per request ideally).
  - Revocation effective within seconds to a few minutes.
  - 99.99% availability: if auth is down, nobody can log in.

### Step 2: Estimate scale

- 50 million users; 5 million logins/day ≈ 60/s, peak 1,000/s (morning).
- API requests carrying tokens: 200,000/s across all services.
- Token refreshes: access tokens of 10 minutes → active sessions refresh ~6 times/hour → 2 million sessions × 6 / 3600 ≈ 3,300/s.
- **What this tells us:** validation must be local (signed JWTs), the auth server handles logins and refreshes (thousands/s), and revocation must work despite local validation → short-lived access tokens + server-side refresh/session state.

### Step 3: High-level design

```text
Apps (web/mobile/SPA) --OIDC auth code + PKCE--> Authorization server (Keycloak/Spring
                                                 Authorization Server/managed IdP)
   |-- user store (PostgreSQL), credentials (argon2/bcrypt), MFA, passkeys
   |-- session store (Redis): SSO sessions, refresh token families
   |-- signing keys (KMS/HSM), JWKS endpoint (cached by resource servers)
   |-- revocation events --> Kafka/pub-sub --> gateways & services (deny-list cache)
APIs / Gateway: validate JWT locally (signature, exp, aud, iss) using cached JWKS;
                check deny-list for high-risk revocations
```

### Step 4: Deep dive

**Tokens**

| Token | Lifetime | Validation |
|---|---|---|
| Access token (JWT, signed with ES256/RS256) | 5–15 min | Locally by every API via JWKS |
| Refresh token (opaque, rotated on each use) | Days (sliding), bound to the session | Only by the auth server (stored hashed) |
| ID token | Short | By the client app |

Refresh token **rotation with reuse detection**: each refresh issues a new refresh token and invalidates the old; reuse of an old one indicates theft → revoke the whole token family/session.

**Session revocation**

- Logout or admin revocation deletes the server-side session and refresh tokens: **no new access tokens** can be obtained.
- Existing access tokens remain valid until expiry (≤ 10 min). For faster effect:
  - publish revocation events (session ID `sid`, user ID, "tokens issued before T") to gateways, which keep a small **deny-list** in memory/Redis checked on each request;
  - or use **token introspection** (opaque tokens) for high-risk APIs, accepting a network call.
- OIDC back-channel logout notifies applications to drop their local sessions.

**Key management**

Signing keys in KMS/HSM; rotation with overlapping validity (`kid` in the JWT header; JWKS publishes old + new keys); resource servers cache JWKS and refresh on unknown `kid`.

**Scaling and availability**

Stateless auth server nodes behind load balancers across zones/regions; session store replicated (Redis with replicas, or a multi-region DB); user store with read replicas; rate limiting and bot protection on login endpoints; credential stuffing defences (breached-password checks, adaptive MFA, account lockout with care).

**Multiple applications**

Each app is an OAuth client with its own redirect URIs, scopes, audiences; consent screens for third parties; per-app token audiences so a token for app A can't be replayed at app B.

**Service-to-service**

Client credentials grant with short-lived tokens, or mTLS workload identities (SPIFFE) in a service mesh.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Local JWT validation | Scales to 200k req/s with no central calls | Revocation not instant → short TTL + deny-list |
| Opaque refresh tokens with rotation | Revocable, theft detection | Server-side state |
| Deny-list for urgent revocation | Seconds-level effect | Distribution infrastructure |
| Managed IdP vs self-hosted | Less ops vs more control | Cost/vendor limits vs operational burden |

**Bottlenecks**: login peaks (password hashing is CPU-heavy by design: scale nodes), session store availability, JWKS fetch storms at key rotation (caching with jitter).

### Before/after: how an answer sounds

**Before**

> "We issue a JWT valid for 24 hours and validate it in each service."

**After**

> "Apps use OIDC with authorization code and PKCE. Services validate short-lived signed access tokens locally against a cached JWKS. Refresh tokens are opaque, stored hashed, rotated on every use, and tied to a server-side session, so revoking the session stops new tokens immediately, with reuse detection to catch theft. For urgent revocations, events update a deny-list at the gateways so existing access tokens die within seconds. Keys live in KMS and rotate with overlapping kids."

### Remember this

**Validate access tokens locally for scale, keep sessions and refresh tokens on the server for control, and keep access tokens short-lived.**

### Quick self-check

An employee is terminated at 10:00. Their access token expires at 10:08. How can access stop at 10:00?

*(Answer: Revoke the session so no refresh is possible, and publish a revocation event. Gateways add the user or session to a deny-list and reject the remaining access token right away.)*

## Q32. How would you design a multi-tenant application where tenants use separate databases?

### Step 1: Clarify requirements

- **Functional**:
  - A B2B SaaS application; each tenant (customer company) has its own database (or schema) for isolation.
  - Tenant onboarding (create DB, run migrations, seed data), offboarding (export, delete), tier changes.
  - Every request routed to the correct tenant database.
- **Non-functional**:
  - Strong data isolation (compliance, enterprise contracts, data residency per tenant).
  - Thousands of tenants; noisy neighbours must not affect others.
  - Schema migrations across all tenants safely.

### Step 2: Estimate scale

- 5,000 tenants; sizes from 10 MB to 2 TB; top 1% of tenants generate 40% of load.
- 20,000 requests/s total.
- Connections: 5,000 databases × even 5 connections per app instance × 50 instances = 1.25 million connections: impossible.
- **What this tells us:** connection management is the central technical problem; tenants must be placed on database **servers/clusters** (many tenant DBs per server, big tenants on dedicated servers), with pooling and routing per tenant.

### Step 3: High-level design

```text
Client --> Gateway (resolve tenant from subdomain/JWT claim) --> App services (stateless)
   App: TenantContext (per request) --> routing DataSource --> per-server connection pool
        --> PgBouncer per DB server (transaction pooling) --> tenant database
Tenant catalog (control-plane DB): tenant_id -> server, db name, region, tier, status,
                                   schema version, encryption key id
Provisioning service: create DB, run Flyway migrations, register in catalog
Migration orchestrator: rolls schema changes across tenants in waves
```

### Step 4: Deep dive

**Tenant resolution**

From the authenticated token (`tenant_id` claim) or the subdomain, validated against the user's memberships; stored in a request-scoped `TenantContext` (careful with async/virtual threads: propagate explicitly, clear after request).

**Routing data source**

Spring `AbstractRoutingDataSource` keyed by **database server** (not by tenant, to keep pools few); the tenant's database is selected by connecting to the server-level pool and using the tenant DB via PgBouncer's per-database pools, or by schema-per-tenant with `SET search_path` per transaction. Hibernate supports multi-tenancy via `MultiTenantConnectionProvider` + `CurrentTenantIdentifierResolver` (DATABASE or SCHEMA strategies).

**Placement**

- Small tenants: many databases per shared server (pool of servers).
- Large/regulated tenants: dedicated servers or clusters, region-specific.
- Catalog records the placement; moving a tenant = replicate DB to a new server (logical replication/dump-restore), brief write freeze, update catalog, flush routing caches.

**Migrations**

Expand/contract migrations (backward compatible with both app versions); orchestrator applies them per tenant in waves (canary tenants first), tracks `schema_version` per tenant in the catalog, retries failures, and blocks deployments that need a version not yet applied everywhere.

**Isolation and noisy neighbours**

Per-tenant rate limits and quotas at the gateway; per-server connection limits; heavy tenants moved to dedicated servers; separate worker pools for tenant batch jobs.

**Cross-tenant operations**

Analytics and billing via data pipelines (CDC from each tenant DB into a warehouse with tenant ID columns), not by querying all tenant DBs live.

**Security**

Per-tenant credentials (or a server-level user with access limited per DB), encryption keys per tenant (BYOK for enterprise), audit of cross-tenant admin access.

### Step 5: Trade-offs and bottlenecks

| Model | Isolation | Cost/ops | Fit |
|---|---|---|---|
| Separate DB per tenant | Strong; easy per-tenant backup/restore/residency | Many DBs, migrations at scale, connection management | Enterprise, regulated |
| Schema per tenant | Good | Fewer servers; catalog of schemas can get huge | Mid-size SaaS |
| Shared tables with `tenant_id` + row-level security | Weakest (relies on code/RLS) | Cheapest, simplest ops | Many small tenants |

Many SaaS platforms use a **hybrid**: shared tables for small tenants, dedicated databases for large/regulated ones.

**Bottlenecks**: connections (PgBouncer, server-level pools), migration duration across thousands of DBs, catalog availability (cache it; it's on every request's path).

### Before/after: how an answer sounds

**Before**

> "Create a DataSource per tenant and pick it with a ThreadLocal."

**After**

> "Tenants are resolved from the token and validated, then routed through a tenant catalog that maps each tenant to a database server. Pools are per server rather than per tenant, with PgBouncer in front, so thousands of databases don't explode connection counts. A provisioning service creates and migrates tenant databases, and a migration orchestrator rolls expand-and-contract changes in waves, tracking schema versions per tenant. Big or regulated tenants get dedicated servers, and cross-tenant analytics come from CDC into a warehouse."

### Remember this

**Database-per-tenant buys isolation; pay for it with a tenant catalog, server-level connection pooling and orchestrated migrations.**

### Quick self-check

Why not create one HikariCP pool per tenant database in every app instance?

*(Answer: 5,000 tenants × even a few connections × 50 instances is hundreds of thousands of connections. That would exhaust database servers and memory, so pool per server and multiplex.)*

# Part 3: Advanced Questions

## Q33. How would you design a payment-processing platform handling 10,000 transactions per second while preventing duplicate financial effects?

### Step 1: Clarify requirements

- **Functional**:
  - Merchants submit payments (authorise, capture, refund, void) via API; card and alternative methods via acquirers/PSPs.
  - Double-entry ledger of all money movements; merchant balances; settlement and payouts.
  - Webhooks to merchants; reconciliation with acquirer settlement files.
- **Non-functional**:
  - 10,000 TPS sustained peak; authorisation p99 < 1.5 s (dominated by external networks).
  - **No duplicate financial effects**: a retried request must never charge twice or post twice to the ledger.
  - Durability of every accepted payment; strong consistency for ledger and balances; full audit; PCI DSS scope minimised.

### Step 2: Estimate scale

- 10,000 TPS × 86,400 ≈ 860 million payment operations/day (peak sustained); realistic daily ~300 million.
- Each payment: ~4 ledger entries (authorisation hold, capture, fees) → 40,000 ledger rows/s at peak.
- Storage: payment ~2 KB + ledger entries ~4 × 300 bytes → ~3 KB × 300M ≈ 1 TB/day; 7-year retention → hot/cold tiering.
- External acquirer latency 200 ms–1 s → ~10,000 concurrent in-flight external calls.
- **What this tells us:** the write path must be **partitioned** (no single DB primary handles 40k ledger inserts/s with strong guarantees comfortably), idempotency must be enforced in the same partition as the payment, and outbound calls must be asynchronous/non-blocking with high concurrency.

### Step 3: High-level design

```text
Merchant --HTTPS + Idempotency-Key--> API gateway (auth, rate limits per merchant)
   --> Payment API (stateless) --> Idempotency + Payment store
                                   (sharded by merchant/payment id)
   --> Payment orchestrator (state machine per payment)
         --> Risk/fraud service (real-time score, < 50 ms)
         --> Tokenization vault (PCI zone: PAN -> token)
         --> Acquirer/PSP connectors (per network; idempotent request references)
   --> Ledger service (double-entry, sharded by account) via outbox events
   --> Kafka: payment.events --> webhooks, notifications, analytics, reconciliation
Reconciliation: acquirer settlement files vs internal records -> breaks queue
```

### Step 4: Deep dive

**Idempotency (the core requirement)**

1. Merchant sends `Idempotency-Key` per logical operation; key scoped by merchant.
2. In the payment shard, one transaction inserts `idempotency(merchant_id, key, request_hash, status=IN_PROGRESS)` and the `payment` row (`PENDING`). Unique constraint → concurrent duplicates fail the insert and receive the existing result or `409 in progress`.
3. Different payload with the same key → `422`.
4. The response (status code + body) is stored on completion and replayed for retries (24 h+ retention), with business uniqueness (`payment_id`) protecting beyond the key's TTL.

**External calls without double charging**

- Each acquirer request carries our **unique reference** (payment ID + attempt) that the acquirer uses for its own duplicate detection.
- State is persisted **before** the call (`AUTHORISING`); on timeout the orchestrator **queries the acquirer by reference** (or relies on reversal/void flows defined by the network) instead of re-sending blindly.
- Unknown outcomes are resolved by status inquiry, webhooks and settlement reconciliation; automatic reversal if an authorisation is found that we didn't record as successful.

**Payment state machine**

`CREATED → RISK_CHECKED → AUTHORISING → AUTHORISED → CAPTURING → CAPTURED → SETTLED` (+ `DECLINED`, `VOIDED`, `REFUNDED`, `FAILED_UNKNOWN → RESOLVED`). Transitions are conditional updates (`WHERE state = :expected AND version = :v`), so duplicate events or concurrent workers can't apply a transition twice.

**Ledger**

- Double-entry: every movement is a balanced set of entries (debits = credits) in one atomic transaction **within an account's shard**; immutable, append-only; balances derived (with materialised running balances updated in the same transaction).
- Ledger postings are triggered by payment events through an outbox; each posting is idempotent with `UNIQUE(source_event_id, entry_type)`.
- Cross-shard movements (merchant account on shard A, platform fee account on shard B) use **clearing accounts** and two idempotent postings linked by a transfer ID, with reconciliation ensuring both sides exist.

**Sharding and throughput**

- Payment store sharded by `merchant_id` hash (keeps idempotency, payment and merchant limits local); very large merchants split by payment ID.
- 32–64 shards on PostgreSQL (or a distributed SQL database such as CockroachDB/YugabyteDB/Spanner with serialisable transactions); each shard handles a few hundred to a few thousand TPS comfortably.
- Non-blocking I/O for acquirer calls (WebClient/virtual threads), connection pools per acquirer, bulkheads per acquirer, circuit breakers and routing to alternative acquirers.

**Security and compliance**

Card numbers only inside the tokenization vault (HSM-backed encryption, strict network segmentation); the rest of the platform handles tokens (reduced PCI scope). Full audit trail; signed webhooks.

**Reconciliation**

Daily (and intraday) matching of acquirer settlement files against captured payments and ledger entries; discrepancies (missing, duplicate, amount mismatch) go to an operations queue with automated fixes where safe.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Idempotency record in the payment shard, same transaction | Exactly-once effects under retries | Shard-local design constraints |
| Persist-before-call + inquiry on timeout | No double charges | Extra state handling for unknown outcomes |
| Sharded double-entry ledger | Throughput with strong consistency per account | Cross-shard transfers need clearing accounts and reconciliation |
| Async ledger posting via outbox | Fast API responses | Balances lag the payment by milliseconds to seconds |
| Tokenization vault | Minimal PCI scope | Vault is critical: HA and latency budget |

**Bottlenecks**: hot merchant accounts in the ledger (sub-accounts, batched postings), acquirer rate limits and outages (multi-acquirer routing), reconciliation volume (stream-based matching).

### Before/after: how an answer sounds

**Before**

> "We use a microservice with a database and retries, and we check whether the payment already exists before charging."

**After**

> "Every operation carries a merchant-scoped idempotency key that's inserted in the same transaction and shard as the payment, so concurrent retries collapse to one. The payment is a versioned state machine; we persist the AUTHORISING state before calling the acquirer with our unique reference, and resolve timeouts by inquiry rather than re-sending. Money movements are posted to a sharded, append-only double-entry ledger through an outbox, each posting idempotent by source event. Reconciliation against acquirer settlement files catches anything left."

### Remember this

**Exactly-once money movement comes from idempotency keys, persisted intent, conditional state transitions and an append-only ledger, verified by reconciliation.**

### Quick self-check

The acquirer times out after 30 s. The orchestrator restarts and sees the payment in AUTHORISING. What does it do?

*(Answer: It doesn't send a new authorisation. It queries the acquirer using the stored reference and records the real outcome; if the result stays unknown, it follows the network's reversal flow and flags the payment for reconciliation.)*

## Q34. How would you design a flash-sale platform serving 10 million users while preventing overselling and protecting downstream services?

### Step 1: Clarify requirements

- **Functional**:
  - Limited stock (e.g. 100,000 units across 50 products) released at a fixed time; users buy max 1–2 units each.
  - Users see the product page, a countdown, "buy" button, payment within a time window, order confirmation.
- **Non-functional**:
  - 10 million users arrive in the first minutes; most will fail to buy (demand ≫ supply).
  - **No overselling**; fairness; bots limited.
  - Downstream services (order, payment, inventory DB, notifications) must not be overloaded; the rest of the store must keep working.

### Step 2: Estimate scale

- 10M users, page loads around T0: 1–2 million requests/s for static content and countdown polling.
- "Buy" attempts: up to 500,000/s in the first seconds.
- Successful purchases: 100,000 total → payment/order throughput needed ~1,000–2,000/s if spread over a few minutes.
- **What this tells us:** we must reject >99% of attempts cheaply and early (at the edge or in memory), and admit only as many buyers as there is stock, at a rate downstream systems can handle.

### Step 3: High-level design

```text
Users --> CDN (static pages, product data, countdown from edge time) 
      --> Edge/WAF: bot protection, rate limits per IP/device/account
      --> Waiting room / admission service: queue tokens, admits N users/s, signed tokens
      --> Flash-sale service (stateless, scaled out): token check + stock decrement
            in Redis (Lua, per product shards)
            -> purchase "ticket" (reservation id, TTL 10 min)
      --> Kafka: reservations --> Order service (consumes at controlled rate)
            --> Payment --> confirm; failures/timeouts --> release stock back
Rest of the store: isolated deployments and capacity
```

### Step 4: Deep dive

**Pre-sale preparation**

Static product pages and images pre-pushed to the CDN; stock counts preloaded into Redis; services pre-scaled; feature flags to disable heavy features (recommendations) during the event; load tested at expected peak.

**Admission control**

- Waiting room assigns a random position (fair lottery) or arrival order; admits users at a rate matching stock and downstream capacity; issues **signed, short-lived tokens** bound to the user; requests without a valid token are rejected at the edge.
- Once stock is gone, the waiting room immediately shows "sold out" to everyone still waiting (no more admissions).

**Atomic stock decrement**

```lua
-- KEYS[1]=stock:{p42}, KEYS[2]=buyers:{p42}; ARGV[1]=userId, ARGV[2]=qty
if redis.call('SISMEMBER', KEYS[2], ARGV[1]) == 1 then return -2 end     -- already bought
local left = tonumber(redis.call('GET', KEYS[1]) or '0')
if left < tonumber(ARGV[2]) then return -1 end                     -- sold out
redis.call('DECRBY', KEYS[1], ARGV[2])
redis.call('SADD', KEYS[2], ARGV[1])
return left - tonumber(ARGV[2])
```

Hash tags `{p42}` keep both keys on the same Redis Cluster slot. For extreme rates on one product, split stock into N sub-counters on different shards (`stock:{p42:0..7}`), each with a share of units.

**From reservation to order**

- A successful decrement creates a reservation record (Redis + durable Kafka event) and returns a "you got it, pay within 10 minutes" response.
- The order service consumes reservations from Kafka at its own pace (queue-based load levelling), creates orders, and the user pays (payment service rate-limited too).
- Unpaid reservations expire; stock is returned (`INCRBY`) and can be offered to the next users in the waiting room.

**Correctness backstop**

Durable source of truth: reservation events and orders in the DB; reconciliation ensures `sold + reserved ≤ stock` at the end; the order DB has a per-product unique allocation table if exactness must be guaranteed even across Redis failover (Redis replicas with `WAIT` for acknowledgement, or conservative stock in Redis).

**Protecting the rest**

Separate deployment and Redis cluster for the flash sale; strict bulkheads; normal store traffic unaffected.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Waiting room with admission rate | Protects everything, fair | Users wait; perception management |
| Redis Lua atomic decrement | Hundreds of thousands of attempts/s | Durability handled separately (events, reconciliation) |
| Async order creation via Kafka | Downstream protected | Confirmation slightly delayed |
| Reservation TTL and re-release | Stock not lost to non-payers | Some users see "sold out" then a later chance |

**Bottlenecks**: Redis shard of the hottest product (sub-counters), payment provider limits (pace via queue), bots (edge protection, tokens).

### Before/after: how an answer sounds

**Before**

> "Scale the order service to many instances and use a database transaction to decrement stock."

**After**

> "Everything static is on the CDN, and bots are filtered at the edge. A waiting room admits users at a rate that matches stock and downstream capacity, using signed tokens. Admitted buyers hit a Lua script in Redis that checks the per-user limit and decrements stock atomically, rejecting the rest in microseconds. Reservations flow through Kafka to the order and payment services at a controlled pace, unpaid reservations expire back into stock, and reconciliation checks sold plus reserved never exceeds stock."

### Remember this

**In a flash sale, most requests must fail fast and cheaply; admit only as many buyers as there is stock and feed downstream systems through a queue.**

### Quick self-check

Why not let 500,000 buy requests per second reach the order database and rely on row locking?

*(Answer: Lock contention on a few rows would serialise everything; the database would saturate, slow the whole store, and most requests would time out instead of getting a fast "sold out".)*

## Q35. How would you design a global rate limiter that enforces quotas across regions?

### Step 1: Clarify requirements

- **Functional**:
  - Enforce limits per API key/customer: e.g. 1,000 requests/minute globally and 100 req/s burst, plus monthly quotas (10 million calls) for billing plans.
  - Requests arrive at gateways in 5 regions; a customer may send traffic to several regions.
  - Return `429` with `Retry-After` and rate-limit headers.
- **Non-functional**:
  - Added latency < 1–2 ms per request (no cross-region call on the request path).
  - Global accuracy within a small tolerance (e.g. ±5%); monthly quotas exact enough for billing.
  - Must keep working during inter-region network problems (fail open or degrade gracefully).

### Step 2: Estimate scale

- 2 million requests/s globally; 500,000 API keys, of which 50,000 active per minute.
- Cross-region RTT 70–200 ms (can't be on the request path).
- **What this tells us:** decisions must be local; regions need to share usage asynchronously and divide budgets; strict global precision per request is impossible without paying cross-region latency.

### Step 3: High-level design

```text
Region A gateway --> local limiter (in-memory token buckets + regional Redis cluster)
Region B gateway --> local limiter ...
Regional usage aggregator --> publishes per-key usage deltas every 1 s
        --> global coordination (Kafka MirrorMaker / pub-sub / CRDT counters)
        --> each region recomputes its share of each key's budget
Quota service (monthly): durable counters, billing system, plan config
```

### Step 4: Deep dive

**Local enforcement**

- Per-key token bucket in the regional Redis (Lua script, atomic) or in gateway memory with periodic sync to Redis for consistency across gateway nodes in the region.
- Gateway caches the decision for hot keys briefly (local pre-limiting) to avoid a Redis round trip per request when far below limits.

**Global coordination approaches**

| Approach | How | Accuracy | Cost |
|---|---|---|---|
| **Static split** | Each region gets limit / N | Poor if traffic is uneven | Simple |
| **Dynamic quota allocation** | A coordinator reallocates each key's global budget across regions every few seconds based on recent demand (regions request leases of tokens) | Good | Coordinator service |
| **Gossip/CRDT counters** | Each region increments its own G-counter per key per window; regions exchange counters every ~1 s; each region enforces `sum(all regions) <= limit` | Overshoot bounded by sync interval × rate | Replication traffic |
| **Central global store** | Every request checks one global Redis | Exact | Cross-region latency: unacceptable |

Practical choice: **token leasing**: a region holds a lease of tokens for a key (e.g. 20% of the minute budget); when it runs low it asks the global allocator for more; unused leases return. Most requests never leave the region.

**Windows and algorithms**

Token bucket for bursts + sliding-window counter for per-minute limits. Clocks: use window IDs derived from synchronised time (NTP), tolerate small skew.

**Monthly quotas**

Accuracy matters for billing but not per millisecond: count usage asynchronously from gateway logs/events (Kafka → aggregator → durable counters), enforce with a soft limit near the end (e.g. at 95% switch to tighter real-time checking) and bill from the durable count.

**Failure modes**

- Region isolated from coordination: continue with current leases, then fall back to a conservative static share (limit/N) until reconnection.
- Regional Redis down: fail open with in-memory local buckets (protect backends with separate overload protection), or fail closed for strict security limits.

**Responses**

`429 Too Many Requests`, `Retry-After`, and `RateLimit-Limit`/`RateLimit-Remaining`/`RateLimit-Reset` headers.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Local decisions + async sync | ~1 ms overhead | Small temporary overshoot |
| Token leasing | Adapts to uneven traffic | Allocator service; lease tuning |
| Async monthly quota counting | Cheap, accurate for billing | Enforcement lags by seconds |
| Fail-open policy | Availability | Possible abuse during outages |

**Bottlenecks**: hot keys (local pre-limiting), allocator availability (leases keep working), Redis per region (cluster sharding by key).

### Before/after: how an answer sounds

**Before**

> "Use a single Redis with INCR per API key and check it from all regions."

**After**

> "Every region decides locally with token buckets in memory and regional Redis, so the overhead is about a millisecond. Global limits are enforced by leasing token budgets to regions from an allocator, or by exchanging per-region counters every second, which bounds overshoot to roughly one sync interval of traffic. Monthly quotas are counted asynchronously from usage events for billing and tightened near the limit. If coordination is lost, regions fall back to a conservative static share."

### Remember this

**Global rate limiting is local enforcement with asynchronously shared budgets; exactness costs cross-region latency, so choose a bounded error instead.**

### Quick self-check

With per-second counter exchange and a customer sending 10,000 req/s split across 2 regions, how large can the overshoot be?

*(Answer: About one sync interval of traffic beyond the remaining budget, so up to a few thousand requests. That's why limits are expressed with a tolerance and leases are sized to shrink near the limit.)*

## Q36. How would you design a distributed key-value store with partitioning, replication, failover, and configurable consistency?

### Step 1: Clarify requirements

- **Functional**:
  - `put(key, value)`, `get(key)`, `delete(key)`; values up to 1 MB; optional TTL.
  - Per-request consistency level (e.g. ONE, QUORUM, ALL) chosen by the client.
- **Non-functional**:
  - Petabyte scale; millions of operations/s; p99 < 10 ms in a region.
  - No single point of failure; survive node and zone failures; add/remove nodes without downtime.

### Step 2: Estimate scale

- 10 PB of data, RF=3 → 30 PB raw; 2,000 nodes × 15 TB.
- 5 million ops/s (70% reads) → 2,500 ops/s per node average.
- **What this tells us:** data must be spread automatically (consistent hashing with virtual nodes), membership and failure detection must be decentralised or highly available, and rebalancing must stream data in the background.

### Step 3: High-level design

```text
Client --> any node (coordinator) or token-aware client
   coordinator: hash(key) -> token ring -> replica set (N=3 nodes in different zones)
   write: send to N replicas, wait for W acks;  read: query R replicas, return newest
Each node: commit log (WAL) + memtable -> SSTables (LSM tree), compaction, bloom filters
Membership: gossip + phi-accrual failure detector (or a consensus-based metadata service)
Repair: hinted handoff, read repair, anti-entropy with Merkle trees
```

### Step 4: Deep dive

**Partitioning**

Consistent hashing on a ring; each physical node owns many **virtual nodes** (e.g. 256 tokens) for even distribution and smoother rebalancing. Adding a node takes over token ranges from many nodes (streaming data in parallel); removing a node redistributes its ranges.

**Replication and consistency**

- Replicas for a key: next N distinct nodes clockwise, placed in different racks/zones.
- Tunable quorum: with N=3, `W=2, R=2` gives `R + W > N` → reads see the latest acknowledged write (absent concurrent conflicts); `W=1, R=1` → fastest, eventually consistent; `ALL` for strongest durability with lower availability.
- Conflict resolution: last-write-wins with timestamps (simple; clock skew risk) or **vector clocks / version vectors** with application-level merge (Dynamo-style), or CRDT values.

**Write path**

Append to commit log (durable), insert into memtable, ack; memtables flush to immutable SSTables; background compaction merges SSTables (size-tiered or leveled); tombstones mark deletes until compaction (with `gc_grace` to avoid resurrection).

**Read path**

Check memtable, then SSTables (bloom filters skip files that can't contain the key; index + cache); with R > 1 the coordinator compares versions and triggers **read repair** for stale replicas.

**Failure handling**

- **Failure detection**: gossip heartbeats with phi-accrual suspicion.
- **Hinted handoff**: if a replica is down, the coordinator stores a hint and replays it when the node returns ("sloppy quorum" option for availability).
- **Anti-entropy**: periodic Merkle-tree comparison between replicas to fix divergence.
- **Permanent failure**: replace the node; it streams its ranges from replicas.

**Strongly consistent variant**

Instead of leaderless quorums, partition into ranges each managed by a **Raft group** (leader + followers), as in TiKV/CockroachDB/etcd at larger scale: linearizable reads/writes per range, automatic leader failover, range splitting/merging by size/load; metadata (range → nodes) in a highly available placement service.

### Step 5: Trade-offs and bottlenecks

| Choice | Benefit | Cost |
|---|---|---|
| Leaderless quorum (Dynamo) | High availability, tunable latency | Conflicts, repair complexity, weaker guarantees |
| Raft per range | Linearizability, simpler semantics | Leader bottleneck per range, unavailability on minority side |
| LSM storage | Fast writes | Read amplification, compaction I/O |
| Virtual nodes | Even balance, smooth scaling | More metadata |

**Bottlenecks**: hot keys (caching, key splitting), compaction storms (throttling), large partitions, cross-zone bandwidth for replication.

### Before/after: how an answer sounds

**Before**

> "Shard keys by hash modulo the number of servers and keep a backup server for each."

**After**

> "Keys are placed on a consistent-hash ring with virtual nodes and replicated to three nodes in different zones. Clients choose R and W per request: quorum for read-your-latest, one for speed. Nodes store data in LSM trees with a commit log, bloom filters and compaction. Failures are handled by gossip-based detection, hinted handoff, read repair and Merkle-tree anti-entropy. If linearizability is required, I'd switch to Raft groups per key range."

### Remember this

**Consistent hashing spreads the data, replication with R + W > N gives tunable consistency, and repair mechanisms make replicas converge.**

### Quick self-check

With N=3, W=1 and R=1, can a read miss a write that was acknowledged a moment ago?

*(Answer: Yes. The write may have reached only one replica, and the read may hit a different one. R + W = 2 is not greater than N = 3, so the read and write sets aren't guaranteed to overlap.)*

## Q37. How would you design a multi-region database architecture, including replication, conflict handling, and regional failover?

### Step 1: Clarify requirements

- **Functional**:
  - Application serves users in EU, US and APAC; data must be readable with low latency in each region.
  - Writes from all regions (decide: per-user home region, or any region).
  - Survive a full region outage.
- **Non-functional**:
  - Read p99 < 50 ms locally; write latency target per data type.
  - RPO/RTO per data type: payments RPO 0, RTO 5 min; profiles RPO < 5 s.
  - Data residency: EU personal data stays in the EU.

### Step 2: Estimate scale

- 20,000 writes/s globally, 200,000 reads/s; 50 TB data.
- Inter-region RTT: EU–US ~80 ms, US–APAC ~150 ms, EU–APAC ~200 ms.
- **What this tells us:** synchronous cross-region commits cost 80–200 ms per write, acceptable only for a few critical operations; most data should be homed in one region with asynchronous replication, or use a geo-partitioned design.

### Step 3: High-level design

```text
Pattern chosen per data domain:
 A. Single-writer (home region) + async read replicas in other regions
    (PostgreSQL/Aurora Global Database): reads local, writes go to the home region
 B. Geo-partitioned: each user's rows live in their home region (EU users in EU), replicated
    for DR to a paired region (CockroachDB/Spanner REGIONAL BY ROW, or app-level sharding)
 C. Multi-leader / active-active for conflict-tolerant data (carts, presence, counters)
    with CRDTs or last-writer-wins (DynamoDB Global Tables, Cassandra multi-DC)
 D. Global strongly consistent data (unique usernames, ledger) -> consensus across regions
    (Spanner/CockroachDB with majority quorums; higher write latency)
Global router: sends users to their home region; failover control plane
```

### Step 4: Deep dive

**Choosing per domain**

| Data | Pattern | Why |
|---|---|---|
| User profiles, orders | B (geo-partitioned by user home region) | Local reads/writes, residency compliance |
| Product catalog | A (single writer, global read replicas) | Written rarely, read everywhere |
| Shopping carts, sessions | C (multi-region active-active) | Availability matters, conflicts mergeable |
| Payment ledger | Single home region per account with synchronous replication to a nearby zone/region | RPO 0 |
| Unique handles, global inventory caps | D (consensus) | Correctness over latency |

**Conflict handling (active-active)**

- **Avoid conflicts**: route all writes for an entity to its home region (single writer per key).
- **Last-writer-wins** with hybrid logical clocks: simple, but can lose concurrent updates.
- **CRDTs**: counters, sets (add-wins), maps merge automatically (carts as OR-sets).
- **Application merge**: keep both versions (siblings) and resolve on read or via business rules.
- Unique constraints can't be enforced across asynchronous regions → use a consensus-backed uniqueness service.

**Replication lag and read-your-writes**

Users read from their home region (where they write). Cross-region readers accept lag; version tokens can force a read from the home region when freshness matters.

**Regional failover**

- Async replication → failover may lose the last seconds of writes (RPO > 0). Decide per domain; for RPO 0, use synchronous/quorum replication across at least two regions (higher latency).
- Failover process: detect (health checks, multiple signals), fence the old primary (avoid split brain: revoke its write access, DNS/router change, epoch numbers), promote the replica, redirect traffic, and later **reconcile** writes that existed only in the failed region when it returns.
- Practise with game days; automate but keep a human decision for full-region failover of the system of record when signals are ambiguous.

**Data residency**

Geo-partitioning ensures EU rows are stored only in EU regions; DR replicas stay within the same jurisdiction (EU-West ↔ EU-Central).

### Step 5: Trade-offs and bottlenecks

| Pattern | Benefit | Cost |
|---|---|---|
| Single writer + async replicas | Simple, consistent writes | Remote write latency; RPO > 0 on failover |
| Geo-partitioning | Local reads/writes, residency | Cross-region queries are expensive; user relocation |
| Multi-leader | Writes anywhere, highly available | Conflicts; limited constraints |
| Global consensus | Strong consistency everywhere | Write latency = cross-region quorum RTT |

**Bottlenecks**: cross-region bandwidth/cost, replication lag spikes during bulk writes, split brain risk during partitions.

### Before/after: how an answer sounds

**Before**

> "Use multi-master replication across all regions so every region can write everything."

**After**

> "I'd choose per data domain. User-owned data is geo-partitioned to the user's home region for local writes and residency, with DR replicas in a paired region. The catalog has one writer and global read replicas. Carts and presence are active-active with CRDT merges. Uniqueness and ledger-like data use consensus or a single home with synchronous replication for RPO 0. Failover fences the old primary, promotes a replica, and reconciles the writes that were in flight, and each domain's RPO/RTO is stated explicitly."

### Remember this

**There is no single multi-region database strategy: choose per data domain between local latency, consistency and availability, and plan failover with fencing.**

### Quick self-check

Why can't a unique username constraint be enforced with asynchronous multi-leader replication?

*(Answer: Two regions can each accept the same username before either sees the other's write. The conflict is only discovered later, so uniqueness needs a consensus-backed or single-home check.)*

## Q38. How would you design a distributed messaging platform with durable storage, ordering, replay, and consumer scaling?

### Step 1: Clarify requirements

- **Functional**:
  - Producers publish messages to topics; consumers subscribe in groups; each group gets all messages; within a group, messages are load-shared.
  - Ordering per key; replay from an offset or timestamp; retention by time/size; compaction by key.
- **Non-functional**:
  - Durable after acknowledgement (survives broker failures); 10 GB/s ingest per cluster; low latency (< 10 ms p99 produce in-region).
  - Consumer scaling without losing order guarantees per key.

### Step 2: Estimate scale

- 10 GB/s in, 30 GB/s out (3 consumer groups on average); messages ~1 KB → 10 million msg/s.
- Retention 7 days → 6 PB raw with RF=3.
- **What this tells us:** sequential append-only logs, batching and zero-copy are mandatory; partitions as the unit of parallelism and ordering; tiered storage to keep retention affordable.

### Step 3: High-level design

```text
Producers --> brokers (partition leaders) --> append to partition log (segments on disk)
                 followers replicate (ISR) --> ack after min in-sync replicas
Metadata/controller quorum (Raft): topics, partitions, leaders, ISR, configs
Consumers (groups) --> fetch from leader/nearest replica by offset --> commit offsets
Tiered storage: old segments offloaded to object storage, fetched on replay
```

### Step 4: Deep dive

**Log and partitions**

Each topic is split into partitions: ordered, append-only logs with monotonically increasing offsets, stored as segment files with sparse indexes (offset → file position, timestamp → offset). Keyed messages go to `hash(key) % partitions` → per-key ordering.

**Durability and replication**

Leader-based replication: followers fetch from the leader; the leader tracks the **in-sync replica set**; producers with `acks=all` get an ack only after all ISR members have the batch; a configurable **minimum ISR** (e.g. 2 of 3) blocks writes rather than risking loss. The **high watermark** limits what consumers can read to fully replicated data. Leader epochs ensure correct truncation after failover.

**Controller and failover**

A Raft-based metadata quorum stores cluster state; on broker failure, the controller elects new leaders from the ISR; clients refresh metadata and continue. Clean election only (no out-of-sync leaders) for durable topics.

**Performance**

Producer batching and compression; brokers write batches as-is to the page cache (sequential I/O); consumers read sequentially, served with `sendfile` zero-copy; long-polling fetches.

**Consumer groups and scaling**

A group coordinator assigns partitions to group members (one consumer per partition per group); members commit offsets to an internal compacted log. Scaling consumers up to the partition count; cooperative/incremental rebalancing to avoid stop-the-world pauses. Per-key ordering is preserved because a partition has one consumer at a time.

**Replay and retention**

Consumers seek to offsets or timestamps; retention by time/size deletes whole segments; compacted topics keep the latest value per key. **Tiered storage** moves older segments to object storage, so brokers keep only hot data locally while long retention stays cheap.

**Delivery semantics**

At-least-once by default; idempotent producers (producer ID + sequence numbers per partition) remove duplicate writes from retries; transactions for atomic multi-partition writes and consume-transform-produce exactly-once within the platform.

**Multi-region**

Asynchronous cluster replication (mirroring) for DR and geo-distribution, with offset translation for consumer failover.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Partitioned log | Parallelism, ordering per key, replay | Partition count fixed-ish; rebalancing data on expansion |
| ISR + min ISR | Durability with availability control | Writes blocked when too few replicas |
| Pull consumers | Backpressure, batching | Consumers must manage offsets |
| Tiered storage | Cheap long retention | Slower historical reads |

**Bottlenecks**: hot partitions (key choice), broker disk/network (rack-aware placement, balancing), rebalancing storms (static membership, incremental protocols).

### Before/after: how an answer sounds

**Before**

> "Use a queue table in a database and have consumers delete messages after reading."

**After**

> "Topics are partitioned, append-only logs stored in segments; keys hash to partitions for per-key ordering. Leaders replicate to followers, and acknowledgements wait for a minimum in-sync replica count, with a high watermark so consumers only see durable data. A Raft metadata quorum handles leader election. Consumers pull by offset in groups, one consumer per partition, so scaling preserves order, and replay is just seeking. Tiered storage keeps long retention affordable, and idempotent producers and transactions handle duplicates."

### Remember this

**A durable messaging platform is a replicated, partitioned, append-only log where consumers own their position.**

### Quick self-check

Why can't a consumer group have more active consumers than partitions?

*(Answer: Each partition is assigned to exactly one consumer in the group to preserve order. Extra consumers have nothing assigned and sit idle.)*

## Q39. How would you design a distributed coordination service supporting leader election and locking during failures?

### Step 1: Clarify requirements

- **Functional**:
  - Small, strongly consistent key-value store for coordination data (configuration, service membership).
  - Leader election for client services ("exactly one active scheduler").
  - Distributed locks with leases; watches/notifications on changes.
- **Non-functional**:
  - Linearizable operations; correctness during node failures and network partitions.
  - Availability as long as a majority of coordination nodes is up.
  - Low write volume (thousands/s), modest data size (GBs).

### Step 2: Estimate scale

- 5 coordination nodes; 50,000 client sessions; 5,000 writes/s, 50,000 reads/s; data < 8 GB.
- **What this tells us:** a single consensus group (Raft) is sufficient; all data fits in memory; the challenge is correctness, not throughput.

### Step 3: High-level design

```text
Clients (SDK) --> any node --> forwarded to the Raft leader for writes
Raft group of 5 nodes: replicated log -> state machine (in-memory KV + revision counter)
                       snapshots + log compaction; persistent WAL on each node
Sessions/leases: clients keep sessions alive with heartbeats; leases expire on silence
Watches: clients subscribe to key prefixes; notified with revisions
```

### Step 4: Deep dive

**Consensus**

Raft: leader election with randomised timeouts and terms; the leader appends entries and commits once a **majority** has persisted them; any committed entry survives failures of a minority. 5 nodes tolerate 2 failures; the minority side of a partition can't commit (CP behaviour).

**Linearizable reads**

Served by the leader after confirming it's still leader (read index / heartbeat round with a majority) or via leader leases (relies on bounded clock drift). Followers can serve stale reads if the client allows.

**Leases and sessions**

A client creates a lease with a TTL (e.g. 10 s) and keeps it alive with heartbeats; keys attached to the lease are deleted when it expires (client crash or partition). Lease expiry is decided by the leader's clock, replicated through the log.

**Leader election for client services**

Candidates try to create the key `/election/scheduler` attached to their lease (create-if-absent, or the lowest sequence number in a prefix wins); others **watch** the key and take over when it's deleted. The winner's **revision number** acts as a fencing token.

**Locks with fencing**

```text
acquire: put /locks/job42 = owner (if absent, with lease) -> returns revision 1873
work:    every write to the protected resource includes token 1873
         resource rejects any token lower than the highest seen
expiry:  lease lost (GC pause/partition) -> key deleted -> next owner gets revision 1901
         old owner's late writes (token 1873) are rejected
```

Without fencing, a paused owner can wake up after expiry and corrupt data (File 19, Q43).

**Watches**

Clients watch keys/prefixes from a revision; the service streams changes in order; if a client falls behind compaction, it must re-read the current state then resume watching.

**Operations**

Odd number of nodes across 3 zones; snapshots and log compaction; membership changes one node at a time (joint consensus); monitoring leader changes, commit latency, fsync latency (slow disks cause leader flapping).

Real systems: **etcd**, **ZooKeeper**, **Consul**: usually adopt one rather than build one.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Single Raft group | Simple, linearizable | Write throughput limited by the leader and fsync latency |
| Leases with heartbeats | Automatic cleanup on failures | False expiry under long pauses → fencing required |
| CP behaviour | Correctness in partitions | Minority side unavailable |
| Watches | Reactive clients | Watch storms on hot keys |

**Bottlenecks**: fsync latency, large values (keep data small), too many watchers on one key.

### Before/after: how an answer sounds

**Before**

> "Use a Redis SETNX lock with a TTL for leader election."

**After**

> "I'd use a Raft group of five nodes, or etcd or ZooKeeper which implement it, so commits need a majority and the minority side of a partition can't act. Clients hold sessions with leases kept alive by heartbeats. Leader election is creating a key attached to the lease while others watch it, and locks return a revision number used as a fencing token, so a client that loses its lease during a pause can't overwrite data. Linearizable reads go through the leader with a read index."

### Remember this

**Coordination needs consensus for agreement, leases for failure detection, and fencing tokens because leases can expire while a client still believes it's the owner.**

### Quick self-check

Why does a 4-node consensus cluster tolerate no more failures than a 3-node cluster?

*(Answer: A majority of 4 is 3, so it tolerates only 1 failure, the same as 3 nodes, and it adds one more machine that can fail.)*

## Q40. How would you design a collaborative document editor supporting concurrent edits, reconnection, and conflict resolution?

### Step 1: Clarify requirements

- **Functional**:
  - Multiple users edit the same rich-text document simultaneously; changes appear for others within ~100–300 ms.
  - Presence (cursors, selections), comments, version history and restore.
  - Offline editing with merge on reconnect.
- **Non-functional**:
  - All users converge to the same document (no lost edits).
  - Documents up to tens of MB; up to 100 concurrent editors per document.
  - Millions of documents; most idle.

### Step 2: Estimate scale

- 10 million DAU, 1 million concurrently open documents, average 2 active editors.
- Operations: 1–5 per second per active editor while typing → ~5 million ops/s overall at peak.
- **What this tells us:** each document is an independent unit: route all editors of a document to one session server (shard by document), keep the active document in memory, persist operations in batches.

### Step 3: High-level design

```text
Clients <--WebSocket--> Collaboration gateway --> Document session server
                                                  (owner of doc X, chosen by consistent
                                                   hashing / lease in a registry)
   session server: in-memory doc state, apply/transform ops, broadcast, presence
   --> operation log (append-only, e.g. Cassandra/Kafka, key = docId)
   --> periodic snapshots (S3)
Document service (metadata, permissions, history) --> PostgreSQL
Offline client: local op queue -> sync on reconnect
```

### Step 4: Deep dive

**Concurrency control: OT vs CRDT**

| | Operational Transformation (OT) | CRDT (e.g. Yjs, Automerge) |
|---|---|---|
| Idea | Server orders operations; concurrent ops are transformed against each other (insert at 5 vs delete at 3 → shift) | Each character/element has a unique ID and ordering metadata; merges are commutative and converge automatically |
| Server role | Central authority, sequence numbers | Relay/storage; peers can merge without a server |
| Offline | Harder (long divergence → many transforms) | Natural |
| Overhead | Small ops | Metadata per element (tombstones), needs garbage collection |
| Used by | Google Docs (OT) | Figma-like and many modern editors (CRDT variants) |

Either works; with a central session server, OT with a single ordering authority is proven; CRDTs simplify offline and multi-server sync.

**OT flow with a central server**

1. Client sends op with the **base revision** it was made on.
2. Server transforms it against ops applied since that revision, applies it, assigns revision N+1, appends to the log, broadcasts.
3. Clients transform their own pending ops against incoming ones; acknowledgement advances their base revision.

**Reconnection**

Client reconnects with its last acknowledged revision + pending local ops; the server sends missing ops since that revision (from memory or log) and transforms/merges the pending ones. Long offline periods: CRDT merge, or rebase pending ops on a fresh snapshot.

**Persistence**

Ops appended to a durable log in small batches (every ~100 ms) before acknowledging (or ack after the log write); snapshots every N ops or minutes; loading a document = latest snapshot + ops since. History = snapshots + ops (named versions on demand).

**Document ownership**

A registry (etcd/Redis with leases) maps document → session server; if the server dies, another acquires the lease, loads snapshot + log, and clients reconnect. Fencing by lease epoch prevents two servers accepting ops for the same doc.

**Presence**

Cursor positions broadcast via the session server (ephemeral, not persisted), throttled.

**Permissions**

Checked at connection time and on permission change (server kicks/limits sessions); comments and suggestions as separate entities anchored to positions that are transformed like text.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| One session server per document | Simple ordering, low latency | Hot documents (1,000+ viewers) need read-only fan-out tiers |
| OT with server authority | Compact ops, mature | Complex transform functions for rich text |
| CRDT | Offline-first, peer merges | Metadata overhead, GC |
| Op log + snapshots | Durability, history | Storage growth; compaction |

**Bottlenecks**: viral documents with many viewers (separate broadcast tier), large documents loading slowly (snapshots, lazy loading by section).

### Before/after: how an answer sounds

**Before**

> "Each client sends the whole document on save, and the last save wins."

**After**

> "Each document is owned by one session server, found through a lease-based registry. Clients send operations tagged with their base revision; the server transforms them against concurrent ops, assigns the next revision, logs them durably and broadcasts. Clients rebase their pending ops the same way, so everyone converges. On reconnect, a client sends its last acknowledged revision and pending ops, and receives what it missed. Documents load from snapshots plus the op log, and a CRDT model is the alternative when offline editing is central."

### Remember this

**Collaborative editing works on operations, not documents: order or merge them deterministically so every replica converges.**

### Quick self-check

User A inserts "x" at position 5 while user B deletes the character at position 2, both on revision 10. Where should A's insert land after B's delete is applied first?

*(Answer: At position 4. The delete before position 5 shifts A's position left by one, which is exactly what the transform does.)*

## Q41. How would you design a video-streaming platform covering uploads, transcoding, storage, and playback delivery?

### Step 1: Clarify requirements

- **Functional**:
  - Creators upload videos (up to 50 GB); videos are processed into multiple resolutions/bitrates; thumbnails; metadata and search.
  - Viewers watch with adaptive bitrate on web, mobile and TV; seek; resume position; view counts.
- **Non-functional**:
  - Playback start < 2 s; minimal rebuffering; global audience.
  - Processing within minutes for short videos; cost efficiency (storage and egress dominate costs).

### Step 2: Estimate scale

- 500,000 uploads/day, average 10 minutes → 5 million minutes/day of new video.
- Transcoding into ~6 renditions; source + renditions ≈ 2 GB per 10-min video → 1 PB/day stored.
- Viewing: 100 million hours/day; average 3 Mbit/s → ~35 Tbit/s average egress, peaks higher.
- **What this tells us:** delivery must be CDN-based (no origin can serve tens of Tbit/s); transcoding needs a massively parallel, elastic pipeline; storage needs tiering (hot vs long-tail).

### Step 3: High-level design

```text
Creator --resumable upload (presigned, multipart)--> object storage (raw)
   --> event --> Processing orchestrator (workflow per video)
        split into chunks -> parallel transcode workers (GPU/CPU, spot instances)
        -> renditions (H.264/H.265/AV1, 240p..4K) packaged as HLS/DASH segments (2-6 s)
        -> thumbnails, captions (speech-to-text), content moderation
        -> manifests -> object storage (origin) -> status READY
Viewer --> API (metadata, entitlement, signed URLs)
       --> CDN edges --> origin shield --> storage
Player: adaptive bitrate (chooses rendition per segment by bandwidth/buffer)
Telemetry (QoE, views, watch time) --> Kafka --> analytics, recommendations
```

### Step 4: Deep dive

**Upload**

Resumable multipart uploads directly to object storage (Q28), checksum verification, quarantine until moderation passes.

**Transcoding pipeline**

- Orchestrated workflow (Step Functions/Temporal/custom state machine): probe → split source into GOP-aligned chunks → transcode chunks in parallel → stitch/packaging → quality checks → publish.
- Per-title encoding (bitrate ladder adapted to content complexity) saves bandwidth.
- Workers are stateless containers on autoscaled (often spot) capacity; tasks are idempotent and retried; priority queues for popular creators.

**Packaging and storage**

HLS/DASH with CMAF segments; one set of segments serves both protocols; DRM (Widevine/FairPlay/PlayReady) via encryption keys from a license service for premium content. Storage tiers: hot (recent/popular) in standard storage, long tail in infrequent-access tiers; originals in archive storage.

**Delivery**

- Multi-CDN with edge caching of segments; **origin shield** layer to protect storage from cache-miss storms.
- Signed URLs/cookies with expiry for access control; geo-restrictions.
- Popular videos prewarmed to edges; long-tail served via shield.

**Playback**

Player fetches the manifest, starts with a low/medium rendition for fast start, then adapts per segment based on throughput and buffer (ABR algorithms). Resume position stored per user/video (periodic heartbeats). Low-latency live streaming would use LL-HLS/chunked CMAF (different requirements).

**Views and analytics**

Player heartbeats → Kafka → stream aggregation for view counts (deduped per session, anti-fraud) and QoE metrics (startup time, rebuffer ratio, bitrate) per CDN/region to steer traffic.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Chunked parallel transcoding | Fast processing | Orchestration complexity |
| Per-title encoding | Lower egress | More compute per upload |
| Multi-CDN | Resilience, cost leverage | Steering and monitoring complexity |
| Storage tiering | Lower storage cost | Slower first access for cold content (shield caching helps) |

**Bottlenecks**: egress cost (efficient codecs like AV1, caching), transcoding backlog during spikes (elastic capacity, priorities), origin load on viral new videos (prewarming, shield).

### Before/after: how an answer sounds

**Before**

> "Upload the video to a server, convert it with FFmpeg, and stream the MP4 file to users."

**After**

> "Uploads go directly to object storage with resumable multipart uploads. An orchestrated workflow splits each video into chunks and transcodes them in parallel on elastic workers into a per-title bitrate ladder, packaged as CMAF segments for HLS and DASH with DRM where needed. Playback uses adaptive bitrate through a multi-CDN with an origin shield and signed URLs, and player telemetry flows through Kafka for view counts and quality-of-experience steering."

### Remember this

**Video platforms are pipelines plus CDNs: process once into adaptive segments, then let the edge serve almost every byte.**

### Quick self-check

Why split a 2-hour video into chunks before transcoding?

*(Answer: Chunks can be transcoded in parallel on many workers, which turns hours of processing into minutes, and a failed chunk can be retried without redoing the whole video.)*

## Q42. How would you design an object-storage system covering metadata, durability, replication, and large-object handling?

### Step 1: Clarify requirements

- **Functional**:
  - Buckets and objects; `PUT`, `GET` (including byte ranges), `DELETE`, `LIST` by prefix; objects from bytes to 5 TB.
  - Multipart upload for large objects; versioning; lifecycle rules (expire, move to cold tier).
  - Access control (bucket policies, signed URLs).
- **Non-functional**:
  - Durability of eleven nines (99.999999999%); availability 99.99%.
  - Exabyte scale; high aggregate throughput; strong read-after-write consistency for new and overwritten objects.

### Step 2: Estimate scale

- 100 PB of user data, 100 billion objects (average 1 MB, heavy long tail of small objects).
- 1 million requests/s (70% GET); aggregate bandwidth hundreds of GB/s.
- Metadata: 100B objects × ~500 bytes ≈ 50 TB of metadata.
- **What this tells us:** metadata and data must be separated (metadata is a huge, strongly consistent, sorted index; data is bulk bytes on cheap disks); durability at this scale requires erasure coding, not just 3× replication.

### Step 3: High-level design

```text
Client --> Front-end API nodes (auth, request routing, signing checks)
   --> Metadata service: sharded, replicated, sorted KV (bucket, key, version)
                         -> {size, etag, chunk locations, ACL, storage class}
   --> Data placement service: chooses storage nodes/placement groups
   --> Storage nodes: chunks (e.g. 64 MB) stored as erasure-coded fragments across
       disks, racks and zones
Background: repair (re-create lost fragments), scrubbing (checksums), garbage
            collection, lifecycle transitions, rebalancing
```

### Step 4: Deep dive

**Data path (PUT)**

1. Front end authenticates, streams the object, splits it into chunks.
2. Each chunk is erasure-coded (e.g. **Reed-Solomon 8+4**: 8 data fragments + 4 parity, any 8 of 12 rebuild the chunk) and fragments are written to 12 different disks across 3 zones.
3. When enough fragments are durable, the metadata entry is committed (atomically pointing the key to the new chunk list); only then is `200 OK` returned. This commit order gives read-after-write consistency and avoids half-written objects being visible.

**Durability**

- Erasure coding 8+4 costs 1.5× storage (vs 3× for replication) and tolerates the loss of any 4 fragments, including a full zone.
- Checksums on every fragment; background **scrubbing** reads and verifies; **repair** rebuilds missing or corrupt fragments quickly (fast repair is what really keeps durability high).
- Small objects: erasure coding per tiny object is inefficient → pack small objects into larger chunks, or replicate small objects 3× and convert later.

**Metadata**

- Sorted, range-partitioned KV store (by bucket + key) so `LIST prefix` is a range scan; partitions split when hot or large; each partition replicated with consensus (Raft/Paxos) for strong consistency.
- Hot-prefix problem: many writes to keys with the same prefix (timestamps) hit one partition → automatic splitting; key naming guidance.

**Large objects**

Multipart upload: parts uploaded independently and in parallel, each stored as its own chunks; `CompleteMultipartUpload` commits a manifest listing parts in order. Range GETs map to the relevant chunks only.

**Versioning and deletes**

Each PUT creates a new version entry; DELETE writes a delete marker; garbage collection removes unreferenced chunks after a delay (safe against in-flight reads).

**Storage tiers**

Hot (SSD/HDD, fast), infrequent access, archive (dense HDDs or tape, hours to restore); lifecycle jobs move chunks and update metadata.

**Security**

Encryption at rest per object with envelope encryption (data key encrypted by KMS key); TLS; bucket policies; presigned URLs with expiry.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Separate metadata and data planes | Each scales independently | Two systems to keep consistent (commit order) |
| Erasure coding | High durability at 1.5× storage | CPU for coding; slower small-object writes; repair reads many fragments |
| Range-partitioned metadata | Efficient LIST | Hot prefixes need splitting |
| Commit metadata after data is durable | Strong consistency, no partial objects | Garbage from abandoned writes needs GC |

**Bottlenecks**: metadata hot partitions, repair bandwidth after disk/rack loss, small-object overhead.

### Before/after: how an answer sounds

**Before**

> "Store files on a big file server with RAID and keep paths in a database."

**After**

> "The front end splits objects into chunks and erasure-codes each chunk 8+4 across disks in three zones, so any four fragments can be lost, at 1.5 times storage. Only after the fragments are durable does it commit the key in a range-partitioned, consensus-replicated metadata store, which gives read-after-write consistency and efficient prefix listing. Multipart uploads commit a manifest of parts. Scrubbing and fast repair keep durability at eleven nines, and lifecycle jobs move cold data to cheaper tiers."

### Remember this

**Object storage = a strongly consistent metadata index pointing to erasure-coded chunks, kept durable by continuous verification and repair.**

### Quick self-check

Why commit the metadata entry only after the data fragments are written?

*(Answer: So a reader never finds a key pointing to data that doesn't exist yet. If the write fails midway, the orphaned fragments are garbage-collected and the old version stays visible.)*

## Q43. How would you design a content delivery network (CDN) that caches content close to users?

### Step 1: Clarify requirements

- **Functional**:
  - Serve customers' static and cacheable content (images, JS/CSS, video segments, API responses with cache headers) from edge locations.
  - Cache control (TTLs, `Cache-Control`, purge/invalidate by URL, tag or prefix); TLS for customer domains.
  - Origin shielding, request routing to the nearest healthy edge.
- **Non-functional**:
  - Low latency (< 30 ms to edge for most users); high cache hit ratio (> 95% for static).
  - Survive edge and network failures; absorb traffic spikes and DDoS.

### Step 2: Estimate scale

- 300 points of presence (PoPs), 100 Tbit/s peak egress, 50 million requests/s.
- Working set per PoP: hot content tens of TB (SSD + RAM), long tail from parent tiers.
- **What this tells us:** most bytes must be served from edge caches; misses must be collapsed so origins aren't overwhelmed; routing must react to failures within seconds.

### Step 3: High-level design

```text
User --DNS (GeoDNS/latency-based) or Anycast IP--> nearest PoP
PoP: L4 load balancers --> edge servers (TLS termination, cache: RAM + SSD,
     consistent hashing of URLs across servers in the PoP)
  miss --> regional parent tier / origin shield --> customer origin
Control plane: config distribution (rules, certificates), purge propagation,
               health monitoring, traffic steering, logs/analytics pipeline
```

### Step 4: Deep dive

**Request routing**

- **Anycast**: the same IP announced from all PoPs; BGP routes users to a nearby PoP; withdrawing the announcement removes a failing PoP.
- **DNS-based**: authoritative DNS answers with the best PoP for the resolver's location (latency/health/capacity aware); short TTLs for quick changes.

**Inside a PoP**

Consistent hashing of the cache key (host + path + selected query params + `Vary` headers) to a server, so each object is cached once per PoP rather than on every server; very hot objects replicated to several servers.

**Cache hierarchy and miss handling**

- Edge → regional parent (origin shield) → origin. The shield ensures each object is fetched from the origin roughly once per region.
- **Request collapsing**: concurrent misses for the same key wait for a single origin fetch.
- **Stale-while-revalidate / stale-if-error**: serve stale content while refreshing in the background, or when the origin is down.

**Cache eviction**

LRU/segmented LRU or admission policies (only cache objects requested more than once, e.g. TinyLFU) to avoid one-hit-wonders polluting SSDs.

**Purge and invalidation**

Purge by URL, cache tag (surrogate keys) or prefix; the control plane fans out purge messages to all PoPs within seconds; versioned asset URLs (`app.3f9a.js`) avoid most purges.

**TLS and security**

Certificates for customer domains stored securely and distributed to edges (keyless SSL option); WAF, bot management and DDoS absorption at the edge (anycast spreads attack traffic).

**Dynamic content**

Edge compute for personalisation and auth checks; connection reuse and optimised routes to origins for uncached API calls.

**Observability**

Real-time logs to an analytics pipeline: hit ratio, latency, errors per customer and PoP; feeds traffic steering.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Anycast routing | Simple, fast failover | Less precise steering; route flaps |
| Tiered caching with shield | Protects origins, higher overall hit ratio | Extra hop on misses |
| Long TTL + versioned URLs | High hit ratio, no purges | Requires build pipeline support |
| Serve stale on error | Availability during origin outages | Users may see outdated content |

**Bottlenecks**: cache misses for long-tail content (shield tier), purge storms, origin capacity during cold starts (prewarming).

### Before/after: how an answer sounds

**Before**

> "Put copies of the files on servers in different countries."

**After**

> "Users reach the nearest PoP through anycast or latency-based DNS. Inside a PoP, URLs are consistent-hashed to servers so each object is cached once, in RAM and SSD with admission control. Misses go through a regional shield with request collapsing, so the origin sees roughly one fetch per object per region, and stale-while-revalidate keeps serving during refreshes or origin failures. The control plane distributes config, certificates and tag-based purges within seconds."

### Remember this

**A CDN is routing plus a cache hierarchy: get users to a nearby edge, and make sure the origin sees as few requests as possible.**

### Quick self-check

A popular object expires at the same moment in one PoP while 10,000 users request it. How many origin requests should there be?

*(Answer: About one. Request collapsing at the edge and the shield turns the concurrent misses into a single fetch, and stale-while-revalidate can avoid making users wait at all.)*

## Q44. How would you design a distributed web crawler that respects robots.txt and avoids duplicate work?

### Step 1: Clarify requirements

- **Functional**:
  - Crawl billions of pages starting from seed URLs; discover links; recrawl pages based on change frequency.
  - Store fetched content for indexing; extract links and metadata.
- **Non-functional**:
  - **Politeness**: obey robots.txt, crawl-delay, per-host rate limits; identify the bot.
  - Avoid duplicate fetching (same URL) and duplicate content (mirrors).
  - Robust against traps (infinite calendars, session IDs in URLs), slow servers and malformed pages.
  - Throughput: 1 billion pages/day.

### Step 2: Estimate scale

- 1B pages/day ≈ 11,600 pages/s; average page 100 KB → 1.2 GB/s download, ~100 TB/day raw (compressed ~25 TB).
- URL frontier: tens of billions of known URLs.
- Seen-URL set: 20B URLs × 8-byte hash ≈ 160 GB (fits a distributed set; a bloom filter is smaller).
- **What this tells us:** crawling must be partitioned (by host) across many workers; the frontier must be disk-backed with per-host queues; deduplication must be cheap at billions of URLs.

### Step 3: High-level design

```text
Seeds --> URL frontier (partitioned by host hash across crawler nodes)
           front queues: priority (page importance, freshness need)
           back queues: one per host, with next-allowed-fetch time (politeness)
Fetcher workers (async I/O) --> DNS cache --> robots.txt cache --> HTTP fetch
   --> content store (WARC files in object storage)
   --> parser: extract links, canonicalise, filter (traps, robots, scope)
   --> URL dedup (seen set / bloom filter) --> new URLs routed to the owning partition
   --> content dedup (SimHash) --> indexer pipeline (Kafka)
Recrawl scheduler: per-URL change history -> next crawl time
```

### Step 4: Deep dive

**Partitioning by host**

`partition = hash(host) % N`: all URLs of a host are handled by one node, so politeness (one connection or N requests/s per host) is enforced locally without coordination; discovered URLs for other hosts are sent to their owning partitions (batched).

**Frontier**

- Front queues prioritise by importance (PageRank-like score, domain authority) and freshness.
- Back queues: one per host; a min-heap keyed by the host's next allowed fetch time; a worker takes the host whose time has come, fetches one URL, and reschedules the host (`now + crawl-delay`).
- Disk-backed (RocksDB) with in-memory buffers.

**robots.txt**

Fetched and cached per host (refresh daily); rules applied before enqueuing and before fetching; respect `Crawl-delay`; honour `noindex`/`nofollow` meta tags.

**Duplicate avoidance**

- **URL normalisation**: lowercase host, remove default ports, fragments, tracking params, sort query params, resolve relative paths.
- **Seen set**: distributed key-value set of URL fingerprints per partition, with a bloom filter in front for fast negatives.
- **Content dedup**: exact hash + SimHash for near-duplicates; mirrors are marked and their links deprioritised.

**Trap and robustness handling**

URL length and depth limits, per-host page budgets, pattern detection (repeating path segments, calendar URLs), timeouts and maximum download size, content-type filtering.

**Recrawl**

Adaptive revisit interval per URL based on observed change rate (news pages every minutes, static pages monthly); conditional GET with `ETag`/`If-Modified-Since`; sitemaps with `lastmod` hints.

**Fault tolerance**

Frontier checkpoints; partition reassignment through a coordination service when a node fails; fetch tasks idempotent (re-fetch at worst).

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Host-based partitioning | Local politeness, DNS/robots caching | Uneven load (huge hosts) → sub-partitioning |
| Bloom filter for seen URLs | Memory-efficient | False positives skip a few new URLs |
| Priority + per-host queues | Important pages first, polite | Complex frontier |
| Adaptive recrawl | Freshness where it matters | Change-rate estimation |

**Bottlenecks**: DNS resolution (local caching resolvers), slow hosts holding connections (async I/O, timeouts), frontier disk I/O, storage volume.

### Before/after: how an answer sounds

**Before**

> "Start from a URL, download it, add all links to a queue and keep going with many threads."

**After**

> "URLs are partitioned by host so each node enforces politeness locally, with per-host back queues ordered by next allowed fetch time and front queues by priority. Fetchers use async I/O with cached DNS and robots.txt. Discovered URLs are normalised, checked against a bloom filter and seen set, and routed to their owning partition. Content is deduplicated with SimHash and streamed to indexing, and traps are limited by depth and per-host budgets. Revisit intervals adapt to each page's change rate."

### Remember this

**A crawler's core is its frontier: partition by host for politeness, prioritise by importance, and normalise and deduplicate URLs before they enter it.**

### Quick self-check

Why partition the crawl by host rather than by URL hash?

*(Answer: Politeness limits are per host. If one host's URLs were spread across many nodes, they would have to coordinate to avoid hammering it; with host partitioning, one node controls the host's rate.)*

## Q45. How would you design a recommendation system with offline training, online serving, and feedback loops?

### Step 1: Clarify requirements

- **Functional**:
  - Recommend products (or content) on the home page, product pages ("similar items"), and email.
  - Personalised by user behaviour (views, clicks, purchases), context (device, time) and item attributes.
  - Learn continuously from feedback; support A/B testing of models.
- **Non-functional**:
  - Serving p99 < 100 ms; 50,000 requests/s.
  - Fresh signals: a user's actions in the session should influence recommendations within seconds to minutes.
  - Cold start for new users and new items.

### Step 2: Estimate scale

- 100 million users, 10 million items; 5 billion interaction events/day ≈ 58,000/s.
- Item embeddings 10M × 128 floats ≈ 5 GB (fits in memory per serving node or ANN service).
- **What this tells us:** scoring all items per request is impossible → **multi-stage** pipeline (candidate generation → ranking → re-ranking); heavy training offline, light inference online with precomputed embeddings and features.

### Step 3: High-level design

```text
Events (views, clicks, purchases) --> Kafka --> (1) data lake (training data)
                                           --> (2) streaming features (Flink): recent
                                               activity, counters -> online feature store
Offline: training pipelines (daily/hourly) -> two-tower embedding model, ranking model
         -> model registry -> item embeddings into ANN index; batch candidates
Online request:
   Recommendation service
     1. candidate generation (~1,000): ANN on user embedding, co-visitation,
        trending, recently viewed similar items
     2. feature fetch (online feature store: user, item, context)
     3. ranking model (GBDT/neural) scores candidates
     4. re-ranking: diversity, business rules, filters (in stock, already bought)
   --> response + impression logging (request id, model version, positions)
```

### Step 4: Deep dive

**Candidate generation**

- **Two-tower model**: user tower and item tower produce embeddings; candidates = nearest items to the user embedding via ANN (HNSW/FAISS/ScaNN).
- **Item-to-item** co-visitation/co-purchase (precomputed "people who bought X also bought Y").
- Heuristic sources: trending, new arrivals, recently viewed categories.
- Merge and deduplicate candidate sets.

**Ranking**

A model predicting P(click), P(purchase) with rich features (user history aggregates, item popularity, price, user-item affinity, context); multi-objective score (e.g. expected revenue with constraints). Served with a model server (Triton/TF Serving/ONNX Runtime in Java), batched scoring of candidates.

**Feature store**

Same feature definitions offline (training) and online (serving) to avoid **training/serving skew**; point-in-time correct joins for training data; online store in Redis/DynamoDB with low-latency reads.

**Feedback loop**

- Impressions and outcomes logged with request IDs → training labels (clicked/purchased within N minutes).
- Retrain on schedules; streaming updates for real-time features (session behaviour).
- Bias handling: position bias (log positions, use exploration), popularity feedback loops (exploration slots, diversity constraints).

**Cold start**

New users: popular/trending by context, onboarding preferences, session-based recommendations. New items: content-based embeddings from attributes/text/images; exploration boosts.

**Experimentation**

Model versions served side by side; A/B tests on business metrics (conversion, revenue per session), guardrails (latency, diversity).

**Fallbacks**

Precomputed recommendations per user (batch) and popular lists if online services fail or time out.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Multi-stage (retrieve then rank) | Scalable to millions of items | Candidate recall limits final quality |
| Two-tower + ANN | Fast personalised retrieval | Approximate; embeddings need refresh |
| Online feature store | Fresh features, consistent definitions | Infrastructure and sync |
| Batch fallback lists | Resilience | Less personalised during failures |

**Bottlenecks**: feature fetch latency (batch reads, co-located caches), model inference cost (CPU/GPU budgets), training data volume.

### Before/after: how an answer sounds

**Before**

> "Train a model and call it for each user to score all products."

**After**

> "Serving is multi-stage: candidate generation pulls about a thousand items from ANN search over two-tower embeddings, co-purchase graphs and trending lists; a ranking model scores them with features from an online feature store; and re-ranking applies diversity and business rules. Impressions are logged with request IDs to build training labels, streaming features capture in-session behaviour, models retrain on a schedule and are compared by A/B tests. Cold start uses content-based embeddings and exploration, with batch lists as a fallback."

### Remember this

**Recommendations are retrieval then ranking, powered by shared features online and offline, and improved by logging what was shown and what happened.**

### Quick self-check

What is training/serving skew, and how does a feature store help?

*(Answer: It's when a feature is computed differently at training time than at serving time, so the model sees different inputs in production. A feature store uses one definition for both, with point-in-time correct training data.)*

## Q46. How would you design a real-time fraud-detection system for payment transactions?

### Step 1: Clarify requirements

- **Functional**:
  - Score every payment before authorisation: approve, decline, or step-up (3-D Secure/OTP) or send to manual review.
  - Combine rules (velocity limits, blocklists, geography) and ML models; analysts manage rules and review cases.
  - Learn from outcomes (chargebacks, confirmed fraud, false positives).
- **Non-functional**:
  - Decision latency p99 < 50 ms (inside the authorisation budget).
  - 10,000 TPS; never block payments entirely if the fraud system degrades (defined fallback).
  - Explainability and audit of every decision (regulators, disputes).

### Step 2: Estimate scale

- 10,000 TPS; each decision needs ~200 features (counts over windows per card, device, IP, merchant).
- Feature updates: every transaction updates dozens of counters → ~500,000 counter updates/s.
- Decisions logged: 860M/day × 2 KB ≈ 1.7 TB/day.
- **What this tells us:** features must be precomputed and updated by streaming, read from a low-latency store in one batch; model inference must be in-process or very close; the scoring path must have a strict timeout with a fallback.

### Step 3: High-level design

```text
Payment orchestrator --score(txn)--> Fraud decision service (timeout 50 ms)
   1. fetch features: online store (Redis/Aerospike) by card, device, IP, merchant, user
   2. rules engine (fast deterministic rules, lists)
   3. ML model inference (GBDT/neural, in-process ONNX or nearby model server)
   4. decision policy: thresholds per segment -> APPROVE / CHALLENGE / REVIEW / DECLINE
   --> decision log (Kafka) with features, scores, rule hits, model version
Transaction events --> Kafka --> stream processor (Flink): velocity counters, aggregates,
                                 graph links (shared devices/cards) -> online store
Labels: chargebacks, analyst outcomes --> training pipeline --> model registry
Case management UI for analysts; rule management with simulation on historical data
```

### Step 4: Deep dive

**Features**

- Velocity: transactions per card in the last 1 min/1 h/24 h, amount sums, distinct merchants/countries.
- Behaviour: deviation from the user's usual amount, time, location, device.
- Entity links: number of cards per device, accounts sharing an IP or shipping address (graph features).
- Merchant risk, BIN country vs IP country, email age.
- Stream processing updates sliding-window counters per entity with event-time semantics; the scoring service also adds the current transaction itself in-request (the stream can lag by a second).

**Rules + ML**

Rules for known patterns and hard policy (sanctioned countries, blocked cards, > 5 attempts in 1 minute); ML for subtle patterns; the decision policy combines both. Rules are versioned and can be tested ("shadow mode") against historical traffic before activation.

**Latency engineering**

One batched feature read (multi-get) with a 10–15 ms budget; model in-process; precomputed heavy features; strict timeout. On timeout or failure: **fallback** policy (rules-only decision, or approve low-risk amounts and challenge others).

**Feedback and labels**

Chargebacks arrive weeks later → labels are delayed; analyst reviews give faster labels; training uses point-in-time features (as they were at decision time, from the decision log) to avoid leakage. Models retrained regularly; monitored for drift (score distribution, approval rate, fraud rate by segment).

**Explainability and audit**

Decision log stores features, rule hits, model score and top contributing features (e.g. SHAP values) for analysts and disputes; immutable storage for audit.

**Challenge flows**

Medium risk → step-up authentication (3-D Secure, OTP) instead of declining, which reduces false-positive cost.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Precomputed streaming features | Fast scoring | Slight staleness → add current txn in-request |
| Rules + ML | Control + detection power | Two systems to manage and explain |
| Strict timeout with fallback | Payments never blocked | Lower protection during degradation |
| Step-up instead of decline | Fewer lost good customers | Friction for some users |

**Bottlenecks**: feature store latency and hot keys (popular merchants), delayed labels, model drift as fraudsters adapt.

### Before/after: how an answer sounds

**Before**

> "Check each payment against some rules in the database and block suspicious ones."

**After**

> "The payment orchestrator calls the fraud service with a 50 ms budget. It reads about 200 precomputed features in one batch from an online store kept current by a Flink job over transaction events, runs deterministic rules and an in-process ML model, and a policy maps the result to approve, challenge, review or decline. Every decision is logged with features, rule hits and model version for explainability and training. Labels from chargebacks and analysts feed retraining, and timeouts fall back to a rules-only policy so payments never stall."

### Remember this

**Real-time fraud detection is precomputed features, fast rules plus models within a strict time budget, a safe fallback, and logged decisions that become training data.**

### Quick self-check

The velocity counter updated by Flink lags by 2 seconds. A fraudster fires 10 payments in one second. How do you still catch it?

*(Answer: The scoring service adds the in-flight transaction itself, and a fast in-memory or Redis counter incremented synchronously at decision time covers the most critical velocity checks.)*

## Q47. How would you design an ad-serving platform with targeting, budgeting, low-latency decisions, and event tracking?

### Step 1: Clarify requirements

- **Functional**:
  - Advertisers create campaigns with targeting (geo, demographics, interests, keywords, placements), bids, daily/total budgets, schedules, frequency caps.
  - For each ad request (page view/app slot), choose the best ad(s) via an auction; record impressions, clicks and conversions; report to advertisers; bill.
- **Non-functional**:
  - Decision latency p99 < 50 ms (often inside a larger 100 ms auction).
  - 1 million ad requests/s; budgets must not be overspent significantly; accurate, deduplicated billing events; fraud (invalid traffic) filtering.

### Step 2: Estimate scale

- 1M requests/s; 500,000 active campaigns; 10 million ads (creatives).
- Events: impressions ~1M/s, clicks ~10,000/s, conversions fewer.
- **What this tells us:** campaign selection must use in-memory indexes; budgets can't be checked against a central DB per request; event pipelines must handle millions/s with exactly-once-ish billing counts.

### Step 3: High-level design

```text
Ad request --> Ad server (stateless, in-memory campaign index snapshot)
   1. user/context lookup (profile store: segments, frequency counts)
   2. candidate retrieval: inverted index on targeting attributes -> eligible ads
   3. filters: budget pacing gate, frequency caps, brand safety
   4. scoring: predicted CTR/CVR model x bid -> expected value; auction (second-price/
      first-price with reserve)
   5. response with ad markup + signed tracking URLs
Tracking endpoints --> Kafka --> dedup + invalid-traffic filter --> aggregations
   --> budget service (spend counters) --> pacing updates to ad servers
   --> reporting store (ClickHouse/Druid), billing ledger
Campaign management (PostgreSQL) --> index builder --> snapshots to ad servers
```

### Step 4: Deep dive

**Targeting index**

An inverted index from targeting values to ads (`geo:DE → {ads}`, `segment:runners → {ads}`), with boolean expressions evaluated per request (e.g. conjunctive normal form indexing); rebuilt continuously from campaign changes and pushed as snapshots/deltas to ad servers within seconds.

**Auction and ranking**

`eCPM = bid × pCTR (× pCVR)` for CPC/CPA campaigns; quality factors; pick the top ad(s); price via second-price or first-price with reserve prices. pCTR from an ML model served in-process with precomputed features.

**Budgets and pacing**

- Central budget service aggregates spend from the event stream (seconds of delay).
- Ad servers don't call it per request; they receive **pacing parameters**: each campaign's allowed serving probability/throttle rate, recomputed every few seconds to spread spend evenly through the day.
- Near the budget cap, the budget service allocates small **spend quotas** to ad servers (like token leases); when a campaign hits its cap, a "stop" signal is broadcast. Small overspend is tolerated and not billed (or capped in billing).

**Frequency caps**

Per user-campaign impression counts in a low-latency store (Redis/Aerospike) with TTL windows; checked during filtering and incremented on impression events (approximate is acceptable).

**Event tracking**

- Impression/click URLs carry a signed token (request ID, ad ID, price, timestamp) to prevent tampering.
- Events deduplicated by request ID + event type (Flink keyed state with TTL); invalid traffic filtering (bots, click spam) before billing.
- Aggregations per campaign/minute into an OLAP store for reports; billing from a reconciled ledger (exactly-once aggregation with transactional sinks).

**Data privacy**

Consent signals respected (no personalised targeting without consent), user identifiers pseudonymised, retention limits.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| In-memory index snapshots on ad servers | Microsecond retrieval | Seconds of staleness after campaign edits |
| Pacing instead of per-request budget checks | Scales to 1M req/s | Small overspend near caps |
| Stream dedup before billing | Accurate charges | State size for dedup windows |
| ML pCTR in auction | Better revenue and relevance | Model freshness and calibration |

**Bottlenecks**: profile/frequency lookups (local caching), event ingestion spikes, index rebuild time for large campaign sets.

### Before/after: how an answer sounds

**Before**

> "For each request, query the campaigns table for matching ads, check remaining budget, and pick the highest bid."

**After**

> "Ad servers hold an in-memory inverted index of targeting rules, built from campaign changes and refreshed in seconds. Each request retrieves eligible ads, filters by frequency caps and pacing throttles, ranks by bid times predicted CTR, and runs an auction within about 20 ms. Budgets are enforced by a pacing service fed from the event stream, with spend quotas near the cap rather than per-request DB checks. Tracking events are signed, deduplicated and filtered for invalid traffic before they reach reporting and the billing ledger."

### Remember this

**Ad serving keeps decisions in memory and moves budget control to asynchronous pacing; billing accuracy comes from deduplicated, validated event streams.**

### Quick self-check

Why not decrement each campaign's budget in a central database on every impression?

*(Answer: At a million requests a second, popular campaigns would become hot rows and add a network round trip to every decision. Pacing with periodic spend aggregation controls budgets with bounded overspend instead.)*

## Q48. How would you design a metrics and alerting platform for thousands of services?

### Step 1: Clarify requirements

- **Functional**:
  - Collect metrics (counters, gauges, histograms) from thousands of services and infrastructure.
  - Query and visualise (dashboards, ad-hoc queries); alert rules (thresholds, rates, SLO burn rates) with routing, deduplication, silencing, escalation.
  - Retention: high resolution for 15 days, downsampled for 13 months.
- **Non-functional**:
  - Ingest tens of millions of samples/s; dashboards load in < 2 s; alert evaluation every 15–60 s.
  - The monitoring system must be **more reliable** than what it monitors (alerting must work during incidents).

### Step 2: Estimate scale

- 5,000 services × 100 instances × 2,000 series per instance = 1 billion active series? Too many → realistic target with cardinality limits: 200 million active series.
- Scrape every 15 s → 13 million samples/s.
- Compressed sample ~1.5 bytes (Gorilla-style compression) → ~20 MB/s → 1.7 TB/day before replication.
- **What this tells us:** a sharded time-series database with compression; **cardinality** is the main cost driver and must be governed; alerting must be isolated from heavy query load.

### Step 3: High-level design

```text
Services (Micrometer/OpenTelemetry) --> agents/collectors per node (scrape or push OTLP)
   --> ingestion gateways (validation, cardinality limits per tenant, relabeling)
   --> distributor (hash series -> ingester shards, replication factor 3)
   --> ingesters (in-memory head blocks, WAL) --> blocks flushed to object storage
Query layer: query frontend (split/cache) --> queriers (ingesters + store gateways)
Compactor: merges blocks, downsampling (5m, 1h)
Alerting: rule evaluators (sharded) --> Alertmanager cluster (dedup, group, route,
          silence, inhibit) --> PagerDuty/Slack/email
Meta-monitoring: separate small stack + external dead-man's switch
```

(Shape similar to Prometheus + Mimir/Thanos/Cortex or VictoriaMetrics.)

### Step 4: Deep dive

**Data model**

Series = metric name + labels (`http_server_requests_seconds_count{service="orders", method="POST", status="500"}`); samples (timestamp, value). High-cardinality labels (user ID, order ID, raw URL) are forbidden; enforced by limits and lint rules at ingestion.

**Histograms**

Latency percentiles computed from histogram buckets (or native/exponential histograms) aggregated across instances; client-side percentiles can't be averaged.

**Storage**

Head block in memory with WAL for durability; blocks of 2 h compressed (delta-of-delta timestamps, XOR values) uploaded to object storage; index per block (label → postings lists); compaction and downsampling for long ranges.

**Query performance**

Query frontend splits long ranges by day and caches results; recording rules precompute expensive aggregations used by dashboards and alerts; per-tenant query limits.

**Alerting**

- Rules evaluated close to the data (sharded evaluators) every 30 s; `for: 5m` to avoid flapping.
- **SLO burn-rate alerts** (multi-window: e.g. 2% budget in 1 h and 5% in 6 h) instead of raw thresholds; page on user-facing symptoms, ticket on causes.
- Alertmanager groups related alerts (one page for 200 pods failing), deduplicates across replicas, inhibits downstream alerts when an upstream one fires, supports silences during maintenance; HA via gossip.
- Each alert links a runbook and a dashboard.

**Reliability of monitoring**

Run alerting independent from the main query path; replicate ingestion (RF 3); a **dead-man's switch** (an always-firing alert sent to an external service that pages if it stops arriving); meta-monitoring cluster.

**Multi-tenancy**

Per-team tenants with quotas on series and ingestion rate; cost attribution.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Pull (scrape) vs push (OTLP) | Pull: health visibility, simple targets; push: short-lived jobs, firewalls | Mixed modes to support |
| Object storage for blocks | Cheap long retention | Slower historical queries (caching) |
| Cardinality limits | Predictable cost and performance | Teams must design labels carefully |
| Recording rules | Fast dashboards and alerts | Extra series |

**Bottlenecks**: cardinality explosions (a deploy adds a user-ID label), heavy ad-hoc queries (limits, frontend caching), alert storms (grouping, inhibition).

### Before/after: how an answer sounds

**Before**

> "Each service writes metrics to a database and we set threshold alerts on CPU."

**After**

> "Services expose metrics through Micrometer or OpenTelemetry; collectors forward them to ingestion gateways that enforce cardinality limits. Series are hashed to replicated ingesters that compress them into blocks in object storage, with compaction and downsampling for 13-month retention. Queries are split and cached, and recording rules precompute heavy aggregations. Alerting runs on separate sharded evaluators, uses SLO burn rates rather than CPU thresholds, and Alertmanager groups, deduplicates and routes pages, with a dead-man's switch proving that alerting itself works."

### Remember this

**A metrics platform lives or dies on cardinality control, compressed time-series storage, and alerting that stays independent and alive during incidents.**

### Quick self-check

A team adds `userId` as a label on a request counter with 5 million users. What happens?

*(Answer: The counter becomes millions of series, memory and storage explode, and queries slow down for everyone. Ingestion limits should reject it; user-level detail belongs in logs or traces.)*

## Q49. How would you design a banking transaction feed that remains consistent with the ledger and supports real-time updates?

### Step 1: Clarify requirements

- **Functional**:
  - Customers see their account transactions (pending and booked) in mobile/web apps, newest first, with search and filters (date, amount, merchant, category).
  - Real-time updates: a card payment appears within seconds; pending items later become booked (or disappear if reversed).
  - Balance shown alongside must match the ledger.
- **Non-functional**:
  - **Consistency**: no missing or duplicated transactions; the feed is never "ahead" of the balance in a contradictory way.
  - Read-heavy: 20 million customers, app opens many times a day; p99 < 300 ms.
  - Seven years of history; regulatory audit.

### Step 2: Estimate scale

- 20M customers; 50 million ledger postings/day ≈ 600/s average, 5,000/s peak (salary days, batch postings).
- Feed reads: 40 million app opens/day ≈ 460/s average, peaks 10,000/s.
- History: 50M/day × 365 × 7 ≈ 128 billion entries; ~500 bytes each → 64 TB.
- **What this tells us:** the core ledger must not serve app reads; a read-optimised projection fed by change events is needed; the projection must be provably complete (sequence numbers per account).

### Step 3: High-level design

```text
Core ledger (system of record, per-account sequence numbers)
   --CDC/outbox (ordered per account)--> Kafka ledger.postings (key = accountId)
Card authorisations (pending) --> Kafka card.authorisations (key = accountId)
   --> Feed projector (idempotent, per-account ordering, gap detection)
       --> Feed store: Cassandra/DynamoDB (pk accountId, ck bookingDate DESC, txId)
           + balances table (accountId -> balance, lastSeq)
       --> Search index (OpenSearch) for merchant/text search
       --> Notification + WebSocket gateway (real-time push)
App --> Feed API --> feed store (cursor pagination) + balance (same projection, lastSeq)
Reconciliation job: ledger vs projection counts/sums per account per day
```

### Step 4: Deep dive

**Ordering and completeness**

- Every ledger posting has a **per-account sequence number** assigned in the ledger transaction.
- Events are keyed by account ID, so per-account order is preserved in Kafka partitions.
- The projector stores `lastSeq` per account; it applies event `seq = lastSeq + 1` only; a gap (seq jumps) pauses that account's updates and triggers a re-fetch from the ledger API (backfill) rather than showing a feed with holes.
- Idempotency: `UNIQUE(accountId, seq)` or conditional write `lastSeq = seq - 1` → duplicates ignored.

**Balance and feed consistency**

The projector updates the feed entry and the balance (with `lastSeq`) in the same partition write (Cassandra batch on the same partition key / DynamoDB transaction). The API returns both with `asOfSeq`, so the balance always reflects exactly the transactions shown.

**Pending vs booked**

Card authorisations create **pending** entries (with authorisation ID). When the posting arrives, the projector matches it (authorisation ID/clearing reference) and replaces the pending entry with the booked one; expired or reversed authorisations remove pending items after the hold expiry. Available balance = ledger balance − pending holds.

**Real-time updates**

After the projection commits, an event pushes to the user's connected devices (WebSocket/push notification) with the new `seq`; the app fetches the delta since its last `seq` (no reliance on push content alone).

**Pagination and search**

Cursor = `(bookingDate, txId)`; consistent across new arrivals. Text search and merchant filters via OpenSearch (eventually consistent; results re-validated from the feed store).

**Enrichment**

Merchant names, logos and categories added asynchronously (enrichment service); enrichment updates don't change financial fields.

**Reconciliation**

Daily (and intraday) comparison of ledger and projection per account (count, sum, last seq); differences trigger rebuild of that account's projection from the ledger. Full rebuild possible by replaying from Kafka (long retention/tiered storage) or ledger snapshots.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Projection separate from ledger | Fast reads, ledger protected | Eventual consistency (seconds) |
| Per-account sequence + gap detection | Provable completeness | Backfill path needed |
| Balance and feed updated together with asOfSeq | Consistent view | Same-partition design constraint |
| Push notification + delta fetch | Real-time without trusting push payloads | Extra fetch |

**Bottlenecks**: salary-day bursts (projector scaling by partitions), very active accounts (corporate accounts with millions of entries: time-bucketed partitions), search index lag.

### Before/after: how an answer sounds

**Before**

> "The app queries the ledger tables directly to show transactions."

**After**

> "The ledger assigns a per-account sequence number to every posting and publishes it through an outbox keyed by account. A projector applies postings strictly in sequence, idempotently, updating the feed entry and the balance with its lastSeq in one partition write. A gap pauses the account and triggers a backfill instead of showing holes. Pending card authorisations are matched to their postings when they book. After each commit, devices get a push and fetch the delta since their last sequence, and daily reconciliation compares counts and sums against the ledger."

### Remember this

**A financial feed is a projection that proves its completeness: per-account sequence numbers, gap detection, and balance and transactions updated together.**

### Quick self-check

The projector receives seq 1043 for an account whose lastSeq is 1041. What should it do?

*(Answer: It must not apply 1043. It pauses that account, fetches 1042 from the ledger or waits for it, applies it, then applies 1043, so the feed and balance never skip a transaction.)*

## Q50. How would you design a system that scales from thousands to one million requests per minute?

### Step 1: Clarify requirements

- **Context** (state assumptions): a Spring Boot order/catalogue API currently handling ~5,000 requests/min on 3 instances with one PostgreSQL primary; business expects 1M requests/min (~16,700/s, peaks 3× ≈ 50,000/s) within a year.
- **Functional**: same features; read-heavy (85% reads: product/catalogue, order status), writes (orders, cart updates).
- **Non-functional**:
  - p99 < 300 ms; 99.95% availability; no data loss for orders.
  - Cost grows sub-linearly where possible.

### Step 2: Estimate scale

- Peak 50,000 req/s: 42,500 reads/s, 7,500 writes/s (of which orders ~500/s, cart updates the rest).
- Current DB handles ~2,000 queries/s comfortably; each request makes ~3 queries today → 150,000 queries/s needed without changes: **75×** the current DB load.
- App instance capacity ~1,000 req/s each (measured) → ~50–70 instances with headroom.
- **What this tells us:** app servers scale horizontally easily; the **database** and other shared state are the real wall; most reads must be served by caches, and writes need partitioning and asynchronous work.

### Step 3: High-level design

```text
Users --> CDN (static assets, cacheable GET responses, 30-60 s for catalogue)
      --> Global/regional load balancer --> API gateway (rate limits, auth)
      --> Stateless Spring Boot services (autoscaled, multi-AZ), split by domain:
            catalogue (read-heavy) | cart | orders | payments
      --> caches: Caffeine (L1, per instance) + Redis Cluster (L2)
      --> databases: catalogue -> read replicas / search index
                     cart -> Redis/DynamoDB (high write, TTL)
                     orders -> PostgreSQL sharded by customer_id (or distributed SQL)
      --> Kafka for async work (emails, analytics, inventory projections)
Observability: metrics, traces, load tests in CI; capacity model per service
```

### Step 4: Deep dive

**Step-by-step path (do the cheapest effective things first)**

**Stage 1: Measure.** Load test to find the first bottleneck (usually DB queries, connection pools, N+1 queries, chatty downstream calls). Establish per-instance capacity and SLO dashboards.

**Stage 2: Fix the code paths.** Remove N+1 queries, add indexes, reduce payloads, batch calls, set timeouts, tune pools; often 2–5× improvement at little cost.

**Stage 3: Stateless horizontal scaling.** Sessions moved out of instances (tokens or Redis), autoscaling on CPU/RPS/latency, multiple AZs, graceful shutdown and readiness probes.

**Stage 4: Caching layers.**

| Layer | What | Effect |
|---|---|---|
| CDN | Catalogue pages, images, public GETs | Removes a large share of reads entirely |
| Redis (L2) | Product details, prices, order status | Shared hot data, 95%+ hit ratio |
| Caffeine (L1) | Reference data, config | Microsecond hits, protects Redis |

Stampede protection, TTL jitter, event-driven invalidation (File 21).

**Stage 5: Database scaling.**

- Read replicas for remaining reads (with read-your-writes routing for order status right after checkout).
- Move workloads to fit-for-purpose stores: search to OpenSearch, carts to Redis/DynamoDB, analytics to a warehouse via CDC.
- Shard order data by `customer_id` (or adopt distributed SQL) when the write primary approaches its limit; connection pooling with PgBouncer.

**Stage 6: Asynchronous processing.** Order placement does only the essential synchronous work (validate, reserve, persist, publish via outbox); emails, loyalty points, analytics and search indexing are consumed from Kafka. Queue-based load levelling for spikes.

**Stage 7: Resilience at scale.** Timeouts, circuit breakers, bulkheads, retries with backoff and budgets, load shedding (return 429/503 early when saturated), rate limiting per client, graceful degradation (hide recommendations, serve cached catalogue).

**Stage 8: Capacity and cost management.** Capacity model per service (requests/s per instance, DB QPS per request), autoscaling limits, regular load tests at 2× expected peak, right-sizing, spot instances for async workers.

**Possible multi-region step** if latency or availability targets demand it (Q37).

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Caching heavily | Removes most DB reads | Staleness, invalidation logic |
| Read replicas | Cheap read scaling | Replication lag handling |
| Sharding orders | Write scalability | Cross-shard queries, operational complexity |
| Async via Kafka | Fast responses, spike absorption | Eventual consistency, more moving parts |
| Splitting services by domain | Independent scaling | Distributed-system overhead |

**Bottlenecks** (in typical order of appearance): DB connections and slow queries → DB CPU on reads → write primary → hot keys in cache → downstream third-party limits (payment providers) → cross-service call chains (latency amplification).

### Before/after: how an answer sounds

**Before**

> "Add more servers behind the load balancer and a bigger database."

**After**

> "1M requests a minute is about 17,000 a second, so I'd plan for 50,000 at peak. I'd first measure to find the real bottleneck and fix query inefficiencies, then make services stateless and autoscaled across zones. Most reads would be served from the CDN, Redis and Caffeine, and the remaining read and write load split across read replicas, purpose-built stores and, when the order primary nears its limit, sharding by customer. Non-essential work moves to Kafka, and timeouts, circuit breakers and load shedding keep the system up at the edge of capacity, with a capacity model and regular load tests to stay ahead of growth."

### Remember this

**Scaling is a sequence: measure, fix inefficiency, scale stateless tiers, cache reads, partition writes, move work off the request path, and shed load gracefully.**

### Quick self-check

App instances autoscale from 10 to 60 during a spike, and the database starts timing out. Why?

*(Answer: Each new instance opens its own connection pool and sends queries, so scaling the app multiplied load on the shared database. Caching, connection limits via a pooler, and read replicas or sharding must grow with the app tier.)*
