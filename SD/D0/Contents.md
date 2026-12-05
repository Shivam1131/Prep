# System Design Study Notes

**Course Contents: 30-Day System Design Plan**

## How to Use This Document

This is the **contents page for the whole course**: every week, every day, the syllabus for each day (topics, practice and "you're done when"), and the **concepts covered in each day's document**, with the folder and file name to open. Use it to plan your study, to find where a topic is explained, and to revise before an interview.

### The daily rhythm (2 hours)

| Weeks | Rhythm |
|---|---|
| **Weeks 1 to 3** (Days 1 to 21) | **45 min learn** (read the day's document), **45 min practice** (on paper: how would I use this in a real design?), **30 min notes** (a one-page summary in your own words, with the trade-offs) |
| **Week 4** (Days 22 to 30) | **15 min** read the problem and write down requirements and numbers, **45 min** design it on your own with no references, **30 min** compare with a reference solution and note what you missed, **30 min** write a one-page summary with the key trade-offs |

### The four weeks at a glance

| Week | Days | Theme |
|---|---|---|
| **Week 1** | 1 to 7 | Foundations |
| **Week 2** | 8 to 14 | Distributed Building Blocks |
| **Week 3** | 15 to 21 | Storage, Operations, Security, and Java Depth |
| **Week 4** | 22 to 30 | Case Studies and Mocks |

### All 30 days

| Day | Topic | Week |
|---|---|---|
| **1** | How to Approach a Design Interview | Week 1 |
| **2** | Networking and APIs | Week 1 |
| **3** | Databases I (SQL) | Week 1 |
| **4** | Databases II (NoSQL and Consistency) | Week 1 |
| **5** | Scaling Data | Week 1 |
| **6** | Caching | Week 1 |
| **7** | Review and First Mock | Week 1 |
| **8** | Messaging and Kafka | Week 2 |
| **9** | Event-Driven Patterns | Week 2 |
| **10** | Distributed Systems Theory | Week 2 |
| **11** | Distributed Transactions | Week 2 |
| **12** | Microservices Architecture | Week 2 |
| **13** | Reliability Patterns | Week 2 |
| **14** | Review and Mock | Week 2 |
| **15** | Storage Engines | Week 3 |
| **16** | Search and Data Processing | Week 3 |
| **17** | Observability and Deployment | Week 3 |
| **18** | Security | Week 3 |
| **19** | Java Performance at Scale | Week 3 |
| **20** | Concurrency-Focused Design | Week 3 |
| **21** | Review and Mock | Week 3 |
| **22** | News Feed (Twitter/Instagram) | Week 4 |
| **23** | Ride Sharing (Uber) | Week 4 |
| **24** | Payments and Wallet | Week 4 |
| **25** | Video Streaming (YouTube/Netflix) | Week 4 |
| **26** | Distributed Cache, Key-Value Store, and Unique ID Generator | Week 4 |
| **27** | Typeahead and Web Crawler | Week 4 |
| **28** | Ticket Booking and Flash Sale | Week 4 |
| **29** | File Storage (Drive/Dropbox) and Job Scheduler | Week 4 |
| **30** | Final Mocks | Week 4 |

Every day has its own folder, **D1** to **D30** (this contents document is in **D0**). Each folder holds the same document three ways: Word (**.docx**), **PDF** and Markdown (**.md**). Each day's section below gives the folder and file name.

## Week 1: Foundations (Days 1 to 7)

The building blocks of any design: the interview framework, estimation, networking and APIs, SQL and NoSQL databases, scaling data, caching, and the first full mock design.

### Day 1: How to Approach a Design Interview

**Document:** `D1\Interview_Approach_and_Estimation.docx`

**Topics**

- Functional vs non-functional requirements (scalability, availability, latency, consistency, durability)
- The 5-step framework: clarify requirements, estimate scale, high-level design, deep dive, trade-offs and bottlenecks
- Back-of-envelope math: QPS, peak vs average, storage per year, bandwidth, read/write ratio
- Latency numbers every engineer should know (memory vs SSD vs network vs cross-region)
- SLA vs SLO vs SLI, and what "99.9% vs 99.99%" means in downtime per year

**Practice**

- Estimate QPS and storage for Twitter, WhatsApp, and a URL shortener.
- Write the 5-step framework from memory.

**You're done when** you can do a full estimation in 5 minutes without a calculator.

**Concepts in the document**

- Concept 1: Functional vs Non-Functional Requirements
- Concept 2: The 5-Step Framework
- Concept 3: Back-of-Envelope Estimation
- Concept 4: Latency Numbers Every Engineer Should Know
- Concept 5: SLI, SLO, SLA and "the Nines"

### Day 2: Networking and APIs

**Document:** `D2\Networking_and_API_Design.docx`

**Topics**

- What happens when you type a URL: DNS, TCP handshake, TLS, HTTP
- HTTP/1.1 vs HTTP/2 vs HTTP/3, and TCP vs UDP
- Load balancers: L4 vs L7, algorithms (round robin, least connections, consistent hashing), health checks
- Reverse proxy vs forward proxy vs API gateway
- REST vs gRPC vs GraphQL: when to pick which
- Real-time options: polling, long polling, SSE, WebSockets
- API design: pagination (offset vs cursor), idempotency keys, versioning, error handling, PUT vs PATCH

**Practice**

- Design the API for a "create order" endpoint that is safe to retry.
- Decide the protocol for a chat app, a stock ticker, and a file upload.

**You're done when** you can explain why cursor pagination beats offset pagination at scale.

**Concepts in the document**

- Concept 1: What Happens When You Type a URL
- Concept 2: HTTP/1.1 vs HTTP/2 vs HTTP/3, and TCP vs UDP
- Concept 3: Load Balancers
- Concept 4: Reverse Proxy vs Forward Proxy vs API Gateway
- Concept 5: REST vs gRPC vs GraphQL
- Concept 6: Real-Time Options (Polling, Long Polling, SSE, WebSockets)
- Concept 7 (Part 1 of 5): API Design, Pagination
- Concept 7 (Part 2 of 5): API Design, Idempotency
- Concept 7 (Part 3 of 5): API Design, Versioning
- Concept 7 (Part 4 of 5): API Design, Error Handling
- Concept 7 (Part 5 of 5): API Design, PUT vs PATCH

### Day 3: Databases I (SQL)

**Document:** `D3\SQL_Databases_and_Transactions.docx`

**Topics**

- ACID in plain English
- How indexes work (B-tree), composite indexes, covering indexes, and why indexes on low-cardinality or long columns can hurt
- Query tuning basics: reading an EXPLAIN plan, avoiding N+1 queries
- Transaction isolation levels: read committed, repeatable read, serializable, and the problems each prevents (dirty read, non-repeatable read, phantom)
- Normalisation vs denormalisation: when to break the rules
- Soft delete vs hard delete

**Practice**

- Design the schema and indexes for an e-commerce orders table.
- Take a slow query and explain how you'd speed it up.

**You're done when** you can explain what happens inside the DB when two users update the same row at once.

**Concepts in the document**

- Concept 1: ACID in Plain English
- Concept 2 (Part 1 of 4): Indexes, What They Are and How a B-Tree Works
- Concept 2 (Part 2 of 4): Composite and Covering Indexes
- Concept 2 (Part 3 of 4): When Indexes Hurt
- Concept 2 (Part 4 of 4): Clustered vs Non-Clustered Indexes
- Concept 3 (Part 1 of 2): Query Tuning, Reading an EXPLAIN Plan
- Concept 3 (Part 2 of 2): The N+1 Query Problem
- Concept 4 (Part 1 of 3): Isolation Problems (Dirty, Non-Repeatable, Phantom Reads)
- Concept 4 (Part 2 of 3): The Four Isolation Levels
- Concept 4 (Part 3 of 3): Locks, MVCC, and Two Users Updating the Same Row
- Concept 5 (Part 1 of 2): Normalisation
- Concept 5 (Part 2 of 2): Denormalisation
- Concept 6: Soft Delete vs Hard Delete

### Day 4: Databases II (NoSQL and Consistency)

**Document:** `D4\NoSQL_and_Consistency.docx`

**Topics**

- The four main NoSQL families: key-value (Redis, DynamoDB), document (MongoDB), wide-column (Cassandra), graph (Neo4j), plus time-series
- CAP theorem and PACELC, without the myths
- Consistency models: strong, eventual, read-your-writes, causal
- SQL vs NoSQL: a decision checklist
- Polyglot persistence: using more than one database in one system

**Practice**

- Pick the right database for: user profiles, a shopping cart, chat history, a social graph, and metrics.
- Write a one-line justification for each pick.

**You're done when** you can defend a database choice by access pattern, not by hype.

**Concepts in the document**

- Concept 1 (Part 1 of 3): Why NoSQL Exists, and Key-Value Stores
- Concept 1 (Part 2 of 3): Document Stores and Wide-Column Stores
- Concept 1 (Part 3 of 3): Graph and Time-Series Databases
- Concept 2 (Part 1 of 2): The CAP Theorem
- Concept 2 (Part 2 of 2): PACELC and the Common CAP Myths
- Concept 3 (Part 1 of 2): Consistency Models, Strong and Eventual
- Concept 3 (Part 2 of 2): Read-Your-Writes and Causal Consistency
- Concept 4: SQL vs NoSQL, a Decision Checklist
- Concept 5: Polyglot Persistence

### Day 5: Scaling Data

**Document:** `D5\Scaling_Data.docx`

**Topics**

- Vertical vs horizontal scaling
- Replication: leader-follower, multi-leader, leaderless, replication lag and its side effects
- Partitioning vs sharding: range, hash, directory-based
- Consistent hashing and virtual nodes
- Hot keys, hot partitions, and rebalancing
- Cross-shard queries and joins, and why they hurt

**Practice**

- Shard a users table for 500 million users. Choose the shard key and explain the downside of your choice.
- Draw what happens when a node is added to a consistent-hash ring.

**You're done when** you can explain why a bad shard key can ruin a design.

**Concepts in the document**

- Concept 1: Vertical vs Horizontal Scaling
- Concept 2 (Part 1 of 3): Replication and the Leader-Follower Model
- Concept 2 (Part 2 of 3): Replication Lag, Sync vs Async, and Failover
- Concept 2 (Part 3 of 3): Multi-Leader and Leaderless Replication
- Concept 3 (Part 1 of 2): Partitioning vs Sharding, and Range Partitioning
- Concept 3 (Part 2 of 2): Hash-Based and Directory-Based Partitioning, and Choosing a Shard Key
- Concept 4 (Part 1 of 2): Consistent Hashing, the Ring
- Concept 4 (Part 2 of 2): Virtual Nodes and Where Consistent Hashing Is Used
- Concept 5 (Part 1 of 2): Hot Keys and Hot Partitions
- Concept 5 (Part 2 of 2): Rebalancing
- Concept 6: Cross-Shard Queries and Joins, and Why They Hurt

### Day 6: Caching

**Document:** `D6\Caching.docx`

**Topics**

- Where to cache: client, CDN, API gateway, application, database
- Patterns: cache-aside, read-through, write-through, write-back, write-around
- Eviction: LRU, LFU, TTL
- Redis basics: data structures, persistence, clustering
- Problems: cache stampede, cache penetration, cache avalanche, stale data
- Cache invalidation strategies
- CDN: push vs pull, what to put on it

**Practice**

- Add caching to your Day 3 e-commerce design: what do you cache, for how long, and how do you invalidate it?
- Handle a "viral product" that suddenly gets 100x traffic.

**You're done when** you can name three ways a cache can break a system and fix each one.

**Concepts in the document**

- Concept 1: Where to Cache
- Concept 2 (Part 1 of 3): Cache-Aside and Read-Through
- Concept 2 (Part 2 of 3): Write Patterns (Write-Through, Write-Back, Write-Around)
- Concept 2 (Part 3 of 3): Keeping the Cache and Database Consistent
- Concept 3: Eviction Policies (LRU, LFU, TTL)
- Concept 4 (Part 1 of 3): Redis and Its Data Structures
- Concept 4 (Part 2 of 3): Redis Persistence (RDB, AOF, and What Survives a Restart)
- Concept 4 (Part 3 of 3): Redis Scaling (Replication, Sentinel, and Cluster)
- Concept 5 (Part 1 of 3): Cache Stampede
- Concept 5 (Part 2 of 3): Cache Penetration and Cache Avalanche
- Concept 5 (Part 3 of 3): Stale Data, and a Checklist for Cache Problems
- Concept 6: Cache Invalidation Strategies
- Concept 7 (Part 1 of 2): CDN Basics, and Push vs Pull
- Concept 7 (Part 2 of 2): What to Put on a CDN, Cache Headers, and Invalidation

### Day 7: Review and First Mock

**Document:** `D7\URL_Shortener_Review.docx`

**Plan**

- 30 min: re-read your notes from Days 1-6 and rewrite them as a single-page cheat sheet.
- 60 min: design a URL shortener on paper using the 5-step framework. Cover:
    - Requirements and estimation
    - API design
    - ID generation (hash vs counter vs Base62)
    - Database choice and schema
    - Caching and read-heavy scaling
    - Handling expiry, analytics, and custom aliases
- 30 min: self-review. What did you skip? What was vague? Fix it.

**You're done when** you can present the URL shortener in 35-40 minutes, clearly, from a blank page.

**Concepts in the document**

- Concept 1: The Week 1 Cheat Sheet
- Concept 2: Requirements and Estimation (Steps 1 and 2)
- Concept 3: API Design for the URL Shortener
- Concept 4 (Part 1 of 2): Generating Short Codes, Base62, Hashing, and Counters
- Concept 4 (Part 2 of 2): Random Codes, a Key Generation Service, Snowflake IDs, Custom Aliases, and the Final Choice
- Concept 5 (Part 1 of 2): Database Choice and Schema
- Concept 5 (Part 2 of 2): Replication, Sharding, and How the Data Layer Grows
- Concept 6 (Part 1 of 2): The Redirect Path and Its Cache Design
- Concept 6 (Part 2 of 2): Hot Links, the CDN, and Failure Modes on the Redirect Path
- Concept 7 (Part 1 of 2): Expiry, Deletion, and Custom Alias Lifecycle
- Concept 7 (Part 2 of 2): Click Analytics and Abuse Protection
- Concept 8: Failure Modes and Trade-offs for the Whole Design
- Concept 9: The Full 40-Minute Answer, Pacing, and Self-Review

### Week 1 checklist

- [ ] Can do estimation quickly
- [ ] Can choose and justify a database
- [ ] Can explain replication vs sharding
- [ ] Can design a caching layer and its failure modes
- [ ] One complete mock design done

## Week 2: Distributed Building Blocks (Days 8 to 14)

What changes when a system is made of many services: messaging, event-driven patterns, distributed systems theory, distributed transactions, microservices and reliability patterns, ending with two mock designs.

### Day 8: Messaging and Kafka

**Document:** `D8\Messaging_and_Kafka.docx`

**Topics**

- Why use messaging: decoupling, buffering spikes, async work
- Queue vs log: RabbitMQ/SQS style vs Kafka style
- Kafka internals in plain English: topics, partitions, offsets, consumer groups, replication, leader and followers
- Delivery guarantees: at-most-once, at-least-once, exactly-once (and what it really means)
- Ordering: why it only holds within a partition, and how to choose a partition key
- Failure handling: retries, dead letter queues, poison messages
- Backpressure and consumer lag

**Practice**

- Design an order-processing pipeline using Kafka. Choose the topic, partition key, and consumer group setup.
- Explain what happens when a consumer crashes halfway through processing a message.

**You're done when** you can explain why at-least-once delivery forces you to make consumers idempotent.

**Concepts in the document**

- Concept 1: Why Use Messaging
- Concept 2: Queue vs Log (RabbitMQ and SQS Style vs Kafka Style)
- Concept 3 (Part 1 of 4): Kafka Basics, Topics, Partitions, and Offsets
- Concept 3 (Part 2 of 4): Consumer Groups and Offset Commits
- Concept 3 (Part 3 of 4): Replication in Kafka (Leaders, Followers, ISR, and acks)
- Concept 3 (Part 4 of 4): The Kafka Picture, Why It Is Fast, and the Producer Side
- Concept 4 (Part 1 of 2): Delivery Guarantees, At-Most-Once, At-Least-Once, and Exactly-Once
- Concept 4 (Part 2 of 2): Making Consumers Idempotent, the Outbox Pattern, and Kafka Transactions
- Concept 5: Ordering (Why It Only Holds Within a Partition, and How to Choose a Partition Key)
- Concept 6 (Part 1 of 2): Failure Handling, Types of Failure and Retries
- Concept 6 (Part 2 of 2): Dead Letter Queues and Poison Messages
- Concept 7: Backpressure and Consumer Lag

### Day 9: Event-Driven Patterns

**Document:** `D9\Event_Driven_Patterns.docx`

**Topics**

- Dual-write problem: why "save to DB, then publish to Kafka" can lose or duplicate data
- Outbox pattern and how it fixes the dual-write problem
- Change Data Capture (CDC) with tools like Debezium
- Event sourcing: storing events instead of current state
- CQRS: separate read and write models, and when it's worth the complexity
- Event design: event vs command, schema evolution, versioning

**Practice**

- Take your Day 8 order pipeline and add an outbox table. Draw the flow step by step.
- Design a read model for an "order history" screen fed by events.

**You're done when** you can explain the outbox pattern to a colleague in under 2 minutes.

**Concepts in the document**

- Concept 1: The Dual-Write Problem
- Concept 2 (Part 1 of 2): The Outbox Pattern, How It Works
- Concept 2 (Part 2 of 2): The Outbox Pattern in Production
- Concept 3: Change Data Capture (CDC) with Debezium
- Concept 4 (Part 1 of 2): Event Sourcing, Storing Events Instead of Current State
- Concept 4 (Part 2 of 2): Event Sourcing, the Costs and When to Use It
- Concept 5 (Part 1 of 2): CQRS, Separate Read and Write Models
- Concept 5 (Part 2 of 2): CQRS in Practice
- Concept 6 (Part 1 of 2): Event Design, Event vs Command, Naming, and What to Put in an Event
- Concept 6 (Part 2 of 2): Schema Evolution and Versioning

### Day 10: Distributed Systems Theory

**Document:** `D10\Distributed_Systems_Theory.docx`

**Topics**

- Why distributed systems are hard: partial failure, unreliable networks, no shared clock
- Time and ordering: physical vs logical clocks, Lamport clocks, vector clocks (concept level)
- Consensus in plain English: what Raft does (leader election, log replication)
- Leader election and split brain
- Quorum reads and writes (R + W > N)
- Gossip protocols and failure detection
- Fencing tokens and why distributed locks are tricky

**Practice**

- Walk through a 5-node cluster where the leader dies. What happens next?
- Given N=3, choose R and W for a read-heavy system, then for a write-heavy one.

**You're done when** you can explain why two nodes might both think they're the leader, and how to prevent damage.

**Concepts in the document**

- Concept 1: Why Distributed Systems Are Hard
- Concept 2 (Part 1 of 2): Time and Ordering, Happened-Before and Lamport Clocks
- Concept 2 (Part 2 of 2): Vector Clocks, Detecting Conflicts, and What Real Systems Use
- Concept 3 (Part 1 of 2): Consensus with Raft, Leader Election and Terms
- Concept 3 (Part 2 of 2): Raft Log Replication, Commits, and Safe Reads
- Concept 4: Leader Election and Split Brain
- Concept 5: Quorum Reads and Writes (R + W > N)
- Concept 6: Gossip Protocols and Failure Detection
- Concept 7: Fencing Tokens and Why Distributed Locks Are Tricky

### Day 11: Distributed Transactions

**Document:** `D11\Distributed_Transactions.docx`

**Topics**

- Why a normal DB transaction can't span services
- Two-phase commit (2PC): how it works and why it's rarely used between microservices
- Saga pattern: choreography vs orchestration, compensating actions
- Idempotency keys and deduplication tables
- Retries with backoff, and why retries without idempotency are dangerous
- Eventual consistency in practice: how to explain it to the business

**Practice**

- Design a booking flow across Order, Payment, and Inventory services as a Saga. Write the compensating action for each step.
- Handle the case where the payment succeeds but the response is lost.

**You're done when** you can design a safe retry for a payment call.

**Concepts in the document**

- Concept 1: Why a Normal DB Transaction Can't Span Services
- Concept 2: Two-Phase Commit (2PC)
- Concept 3 (Part 1 of 2): The Saga Pattern, Choreography vs Orchestration
- Concept 3 (Part 2 of 2): Compensating Actions and the Booking Saga
- Concept 4: Idempotency Keys and Deduplication Tables
- Concept 5: Retries with Backoff, and Why Retries Without Idempotency Are Dangerous
- Concept 6: Eventual Consistency in Practice, and How to Explain It to the Business

### Day 12: Microservices Architecture

**Document:** `D12\Microservices_Architecture.docx`

**Topics**

- Finding service boundaries: domain-driven design basics, bounded contexts
- Monolith vs modular monolith vs microservices, and when not to split
- API gateway, BFF (backend for frontend)
- Service discovery and client-side vs server-side load balancing
- Service mesh in plain English (sidecar, mTLS, traffic control)
- Sync vs async communication between services
- Data ownership: database per service, and how to handle reports and joins
- Configuration management and feature flags

**Practice**

- Split a monolithic e-commerce app into services. Justify each boundary and name one thing you'd keep together.
- Decide which calls should be sync and which async.

**You're done when** you can argue both for and against microservices for a team of 8 engineers.

**Concepts in the document**

- Concept 1: Finding Service Boundaries with Domain-Driven Design
- Concept 2: Monolith vs Modular Monolith vs Microservices, and When Not to Split
- Concept 3: API Gateway and BFF (Backend for Frontend)
- Concept 4: Service Discovery and Client-side vs Server-side Load Balancing
- Concept 5: Service Mesh in Plain English
- Concept 6: Sync vs Async Communication Between Services
- Concept 7: Data Ownership, Database per Service, Reports and Joins
- Concept 8: Configuration Management and Feature Flags

### Day 13: Reliability Patterns

**Document:** `D13\Reliability_Patterns.docx`

**Topics**

- Rate limiting algorithms: token bucket, leaky bucket, fixed window, sliding window
- Where to rate limit: gateway, service, per user, per IP
- Circuit breaker: closed, open, half-open
- Bulkhead: isolating resources so one failure doesn't sink everything
- Timeouts, retries, exponential backoff with jitter
- Load shedding and graceful degradation
- Health checks, readiness vs liveness
- Redundancy and failover: active-active vs active-passive

**Practice**

- Design a distributed rate limiter backed by Redis. Handle race conditions.
- Describe what should happen when a downstream service is slow (not down).

**You're done when** you can explain why retries can make an outage worse, and how to prevent that.

**Concepts in the document**

- Concept 1: Rate Limiting Algorithms
- Concept 2: Where to Rate Limit, and a Distributed Rate Limiter on Redis
- Concept 3: Circuit Breaker (Closed, Open, Half-Open)
- Concept 4: Bulkhead (Isolating Resources So One Failure Doesn't Sink Everything)
- Concept 5: Timeouts, Retries, and Exponential Backoff with Jitter
- Concept 6: Load Shedding and Graceful Degradation
- Concept 7: Health Checks, Readiness vs Liveness
- Concept 8: Redundancy and Failover, Active-Active vs Active-Passive

### Day 14: Review and Mock

**Document:** `D14\Week2_Review_and_Mock.docx`

**Plan**

- 30 min: rewrite Days 8-13 as a one-page cheat sheet. Add a "when to use / when not to use" line for each pattern.
- 60 min: design one of these from a blank page, using the 5-step framework:
    - Rate limiter (algorithm, storage, distributed behaviour, failure cases)
    - Notification service (push, SMS, email, retries, priority, deduplication, user preferences)
- 30 min: self-review. Where did you hand-wave? Fix those parts.

**Stretch:** do the second design the next day in place of review time.

**You're done when** you can do either design in 35-40 minutes and name its top three failure scenarios.

**Concepts in the document**

- Concept 1: The Week 2 Cheat Sheet
- Concept 2: Mock Design 1, a Distributed Rate Limiter
- Concept 3: Mock Design 2, a Notification Service
- Concept 4: Self-Review, Where People Hand-Wave and How to Fix It

### Week 2 checklist

- [ ] Can explain Kafka partitions, ordering, and consumer groups
- [ ] Can explain the outbox pattern and why it exists
- [ ] Can describe quorum and leader election in plain terms
- [ ] Can design a Saga with compensations
- [ ] Can pick the right reliability pattern for a given failure
- [ ] Two mock designs completed (rate limiter, notification service)

## Week 3: Storage, Operations, Security, and Java Depth (Days 15 to 21)

One level deeper: how storage engines and search work, data processing, running systems in production, security, Java performance and concurrency, ending with a chat system mock.

### Day 15: Storage Engines

**Document:** `D15\Storage_Engines.docx`

**Topics**

- How databases store data on disk: B-tree vs LSM tree, and the read/write trade-off of each
- Write-ahead log (WAL), memtable, SSTables, compaction (concept level)
- Bloom filters: what they answer, and why a "maybe" is still useful
- Block vs file vs object storage, and when to use each
- Object storage (S3-style): buckets, keys, durability, pre-signed URLs, multipart upload
- Data compression, serialization formats (JSON vs Avro vs Protobuf), and schema evolution
- Hot, warm, and cold storage tiers

**Practice**

- Explain why Cassandra is fast at writes and Postgres is strong at reads.
- Design file upload for a 2 GB video: chunking, resume on failure, and where the bytes are stored.

**You're done when** you can explain why an LSM tree turns random writes into sequential ones.

**Concepts in the document**

- Concept 1: B-Tree vs LSM Tree, the Read/Write Trade-off
- Concept 2: WAL, Memtable, SSTables and Compaction
- Concept 3: Bloom Filters, and Why a "Maybe" Is Still Useful
- Concept 4: Block vs File vs Object Storage
- Concept 5: Object Storage in Practice (Buckets, Keys, Pre-signed URLs, Multipart Upload)
- Concept 6: Compression, Serialization Formats (JSON vs Avro vs Protobuf), and Schema Evolution
- Concept 7: Hot, Warm, and Cold Storage Tiers

### Day 16: Search and Data Processing

**Document:** `D16\Search_and_Data_Processing.docx`

**Topics**

- Inverted index in plain English, tokenization, ranking basics (TF-IDF idea)
- Elasticsearch/OpenSearch: shards, replicas, near-real-time search
- Keeping a search index in sync with your main database (CDC or outbox)
- Batch vs stream processing
- Lambda vs Kappa architecture
- Spark and Flink at concept level: windows, watermarks, stateful processing
- Data pipelines: ingestion, transformation, warehouse vs data lake

**Practice**

- Add search to your e-commerce design: how does a product update reach the index?
- Design a real-time "top 10 trending products in the last hour" feature.

**You're done when** you can explain why you never use the search index as your source of truth.

**Concepts in the document**

- Concept 1: The Inverted Index, Tokenization, and Ranking
- Concept 2: Elasticsearch / OpenSearch, Shards, Replicas, Near-Real-Time Search
- Concept 3: Keeping a Search Index in Sync with Your Main Database
- Concept 4: Batch vs Stream Processing
- Concept 5: Lambda vs Kappa Architecture
- Concept 6: Spark and Flink, Windows, Watermarks, and Stateful Processing
- Concept 7: Data Pipelines, Ingestion, Transformation, Warehouse vs Data Lake

### Day 17: Observability and Deployment

**Document:** `D17\Observability_and_Deployment.docx`

**Topics**

- The three pillars: metrics, logs, traces
- Golden signals: latency, traffic, errors, saturation
- Alerting on SLOs and error budgets instead of noisy thresholds
- Distributed tracing: trace IDs, correlation across services
- Deployment strategies: rolling, blue-green, canary, feature flags
- Kubernetes basics: pods, deployments, services, autoscaling
- Multi-region design: active-active vs active-passive, RPO and RTO
- Disaster recovery and backups

**Practice**

- Design the monitoring for a payment service: what metrics, what alerts, what dashboards?
- Plan a zero-downtime release with a database schema change.

**You're done when** you can explain how you'd find the root cause of a slow request spread across five services.

**Concepts in the document**

- Concept 1: The Three Pillars, Metrics, Logs, and Traces
- Concept 2: The Golden Signals (Latency, Traffic, Errors, Saturation)
- Concept 3: Alerting on SLOs and Error Budgets Instead of Noisy Thresholds
- Concept 4: Distributed Tracing, Trace IDs and Correlation Across Services
- Concept 5: Deployment Strategies (Rolling, Blue-Green, Canary, Feature Flags)
- Concept 6: Kubernetes Basics (Pods, Deployments, Services, Autoscaling)
- Concept 7: Multi-Region Design (Active-Active vs Active-Passive, RPO and RTO)
- Concept 8: Disaster Recovery and Backups

### Day 18: Security

**Document:** `D18\Security.docx`

**Topics**

- Authentication vs authorization
- Sessions vs tokens, JWT strengths and weaknesses, refresh tokens
- OAuth2 and OpenID Connect flows (authorization code in particular)
- RBAC vs ABAC
- mTLS and service-to-service security
- Secrets management and key rotation
- Encryption at rest and in transit
- Common attacks and defences: injection, XSS, CSRF, SSRF, DDoS
- Sensitive data: PII handling, tokenization, audit logs, compliance basics (PCI-DSS idea)

**Practice**

- Design the login and token flow for a web app, a mobile app, and a backend service calling another backend service.
- Decide how to store and protect card data, or why you'd avoid storing it at all.

**You're done when** you can explain why long-lived JWTs are risky and how you'd handle logout and revocation.

**Concepts in the document**

- Concept 1: Authentication vs Authorization
- Concept 2: Sessions vs Tokens, JWT Strengths and Weaknesses, Refresh Tokens
- Concept 3: OAuth2 and OpenID Connect (Authorization Code Flow in Particular)
- Concept 4: RBAC vs ABAC
- Concept 5: mTLS and Service-to-Service Security
- Concept 6: Secrets Management and Key Rotation
- Concept 7: Encryption at Rest and in Transit
- Concept 8: Common Attacks and Defences (Injection, XSS, CSRF, SSRF, DDoS)
- Concept 9: Sensitive Data (PII, Tokenization, Audit Logs, PCI-DSS Basics)

### Day 19: Java Performance at Scale

**Document:** `D19\Java_Performance_at_Scale.docx`

**Topics**

- Where Java systems actually bottleneck: CPU, memory, GC, threads, connection pools, slow downstream calls
- JVM memory layout and GC basics (G1, ZGC): pauses and throughput
- Thread pool sizing: CPU-bound vs IO-bound
- Connection pool sizing (HikariCP) and why bigger isn't better
- Virtual threads (Java 21): what they fix and what they don't
- Blocking vs non-blocking IO, reactive vs virtual threads trade-off
- Profiling approach: metrics first, then thread dumps, heap dumps, flame graphs
- Common pitfalls: N+1 queries, unbounded queues, large payloads, synchronous chains

**Practice**

- A service handles 200 RPS fine but collapses at 1,000 RPS. List your investigation steps in order.
- Size the thread pool and DB pool for a service that makes one DB call and one HTTP call per request.

**You're done when** you can tell a CPU-bound problem from an IO-bound one and fix each differently.

**Concepts in the document**

- Concept 1: Where Java Systems Actually Bottleneck
- Concept 2: JVM Memory Layout and GC Basics (G1, ZGC)
- Concept 3: Thread Pool Sizing, CPU-Bound vs IO-Bound
- Concept 4: Connection Pool Sizing (HikariCP), and Why Bigger Isn't Better
- Concept 5: Virtual Threads (Java 21), What They Fix and What They Don't
- Concept 6: Blocking vs Non-Blocking IO, Reactive vs Virtual Threads
- Concept 7: Profiling Approach (Metrics First, Then Thread Dumps, Heap Dumps, Flame Graphs)
- Concept 8: Common Pitfalls (N+1 Queries, Unbounded Queues, Large Payloads, Synchronous Chains)

### Day 20: Concurrency-Focused Design

**Document:** `D20\Concurrency_Focused_Design.docx`

**Topics**

- Race conditions in business logic: double booking, overselling, double spending
- Optimistic locking (version column) vs pessimistic locking (`SELECT ... FOR UPDATE`)
- Atomic operations in the DB and in Redis
- Distributed locks: Redis-based locks, their risks, and fencing tokens
- Seat hold with expiry: reserve, pay, confirm, release
- Idempotent consumers and de-duplication
- Queue-based serialization of writes for hot items

**Practice**

- Design seat booking where 10,000 users hit the same 100 seats. Show the hold, payment, and release flow.
- Compare three approaches (pessimistic, optimistic, queue) and pick one with reasons.

**You're done when** you can explain which locking method you'd choose for low contention vs high contention.

**Concepts in the document**

- Concept 1: Race Conditions in Business Logic
- Concept 2: Optimistic Locking vs Pessimistic Locking
- Concept 3: Atomic Operations in the Database and in Redis
- Concept 4: Distributed Locks (Redis-Based Locks, Their Risks, and Fencing Tokens)
- Concept 5: Seat Hold with Expiry (Reserve, Pay, Confirm, Release)
- Concept 6: Idempotent Consumers and De-duplication
- Concept 7: Queue-Based Serialization of Writes for Hot Items

### Day 21: Review and Mock

**Document:** `D21\Week3_Review_and_Chat_Mock.docx`

**Plan**

- 30 min: rewrite Days 15-20 as a one-page cheat sheet, with a "when to use / when not to use" line for each.
- 60 min: design a chat system from a blank page using the 5-step framework. Cover:
    - 1:1 and group messaging
    - Connection handling (WebSockets) and routing a message to the right server
    - Message storage and ordering
    - Delivery and read receipts
    - Online/offline presence
    - Offline delivery and push notifications
    - Media sharing
- 30 min: self-review. Fix the vague parts.

**You're done when** you can present the chat design in 35-40 minutes and name its three biggest scaling challenges.

**Concepts in the document**

- Concept 1: The Week 3 Cheat Sheet
- Concept 2 (Part 1 of 2): Mock Design, a Chat System (Requirements, Estimates, Connections, Routing)
- Concept 2 (Part 2 of 2): Storage, Ordering, Receipts, Presence, Offline Delivery, Media, and the Biggest Scaling Challenges
- Concept 3: The 40-Minute Chat Answer, Pacing, and Self-Review

### Week 3 checklist

- [ ] Can compare B-tree and LSM storage
- [ ] Can explain how search indexes stay in sync with the database
- [ ] Can describe a monitoring and alerting setup for a service
- [ ] Can explain a safe login and token flow
- [ ] Can diagnose a Java service that slows under load
- [ ] Can prevent double booking with two different techniques
- [ ] Chat system mock completed

## Week 4: Case Studies and Mocks (Days 22 to 30)

Applying everything to classic interview problems, one case study a day, ending with two final timed mocks and a one-page cheat sheet.

### Day 22: News Feed (Twitter/Instagram)

**Document:** `D22\Case_Study_News_Feed.docx`

**Focus**

- Fan-out on write (push) vs fan-out on read (pull), and the hybrid approach
- The celebrity problem: one user with 50 million followers
- Feed storage, ranking basics, pagination (cursor-based)
- Follow graph storage, tweet/post storage, media handling
- Cache design for timelines

**Key trade-off to explain:** why pure push breaks for celebrities and pure pull breaks for read latency.

**Concepts in the document**

- Concept 1 (Part 1 of 3): Requirements, Estimates, and the High-Level Design
- Concept 1 (Part 2 of 3): Fan-out on Write vs Fan-out on Read, the Hybrid, and the Celebrity Problem
- Concept 1 (Part 3 of 3): Storage, Timeline Cache, Ranking, and Pagination
- Concept 2: The 40-Minute News Feed Answer, Comparing with References, and the One-Page Summary

### Day 23: Ride Sharing (Uber)

**Document:** `D23\Case_Study_Ride_Sharing.docx`

**Focus**

- Geospatial indexing: geohash, quadtree, S2 cells
- Real-time driver location updates (high write rate, short-lived data)
- Matching riders to nearby drivers, and handling two riders claiming one driver
- Trip state machine: requested, matched, started, completed, paid
- ETA and pricing at a high level, surge pricing idea

**Key trade-off to explain:** what to store in memory/Redis vs a durable database for location data.

**Concepts in the document**

- Concept 1 (Part 1 of 3): Requirements, Estimates, and the High-Level Design
- Concept 1 (Part 2 of 3): Geospatial Indexing and Real-Time Location Updates
- Concept 1 (Part 3 of 3): Matching, Two Riders and One Driver, the Trip State Machine, ETA and Pricing
- Concept 2: The 40-Minute Ride-Sharing Answer, Comparing with References, and the One-Page Summary

### Day 24: Payments and Wallet

**Document:** `D24\Case_Study_Payments_and_Wallet.docx`

**Focus**

- Double-entry ledger: every debit has a matching credit, and the ledger is append-only
- Idempotency keys end to end, including safe retries when a response is lost
- Payment state machine and webhooks from payment providers
- Reconciliation: comparing your records with the provider's
- Consistency over availability: why this is where you choose correctness
- Preventing negative balances and double spending
- Audit trail and security

**Key trade-off to explain:** why you never update a balance in place without a ledger entry behind it.

**Concepts in the document**

- Concept 1 (Part 1 of 3): Requirements, Estimates, and the High-Level Design
- Concept 1 (Part 2 of 3): The Double-Entry Ledger, Preventing Negative Balances and Double Spending, and Choosing Consistency
- Concept 1 (Part 3 of 3): Idempotency End to End, the Payment State Machine, Webhooks, Reconciliation, Audit and Security
- Concept 2: The 40-Minute Payments Answer, Comparing with References, and the One-Page Summary

### Day 25: Video Streaming (YouTube/Netflix)

**Document:** `D25\Case_Study_Video_Streaming.docx`

**Focus**

- Upload pipeline: chunked upload, object storage, queue, transcoding workers
- Multiple resolutions and formats, adaptive bitrate streaming (HLS/DASH idea)
- CDN strategy: popular vs long-tail content, edge caching
- Metadata store, search, and recommendations at a high level
- View counts at scale: batching and approximate counting

**Key trade-off to explain:** cost vs latency when deciding what content lives on the CDN.

**Concepts in the document**

- Concept 1 (Part 1 of 3): Requirements, Estimates, and the High-Level Design
- Concept 1 (Part 2 of 3): The Upload Pipeline, Transcoding, and Adaptive Bitrate Streaming
- Concept 1 (Part 3 of 3): CDN Strategy, Metadata, Search, Recommendations, and View Counts at Scale
- Concept 2: The 40-Minute Video Streaming Answer, Comparing with References, and the One-Page Summary

### Day 26: Distributed Cache, Key-Value Store, and Unique ID Generator

**Document:** `D26\Case_Study_Cache_KV_Store_ID_Generator.docx`

**Focus**

- Design a distributed cache: partitioning with consistent hashing, replication, eviction, hot keys
- Design a key-value store: quorum reads/writes, versioning, conflict resolution, anti-entropy (concept level)
- Unique ID generation: UUID vs DB auto-increment vs Snowflake-style IDs, clock issues, sortability

**Key trade-off to explain:** availability vs consistency in the KV store, and what R and W you'd choose.

**Concepts in the document**

- Concept 1: Designing a Distributed Cache
- Concept 2 (Part 1 of 2): Designing a Key-Value Store, Partitioning, Replication, and Quorums
- Concept 2 (Part 2 of 2): Versioning, Conflict Resolution, and Anti-Entropy
- Concept 3: Designing a Unique ID Generator
- Concept 4: Presenting These Designs, Comparing with References, and One-Page Summaries

### Day 27: Typeahead and Web Crawler

**Document:** `D27\Case_Study_Typeahead_and_Web_Crawler.docx`

**Focus**

- Typeahead: trie vs inverted index, top-K suggestions, ranking by frequency, offline aggregation vs real-time updates, caching popular prefixes
- Web crawler: URL frontier, politeness (robots.txt, rate per domain), deduplication (hashing, bloom filter), handling traps, distributed crawling, priority and freshness

**Key trade-off to explain:** freshness of suggestions vs the cost of updating them in real time.

**Concepts in the document**

- Concept 1 (Part 1 of 2): Typeahead, Requirements, Data Structures, and Serving
- Concept 1 (Part 2 of 2): Typeahead Data Pipeline, Ranking, and the Freshness vs Cost Trade-off
- Concept 2: Designing a Web Crawler
- Concept 3: Presenting These Designs, Comparing with References, and One-Page Summaries

### Day 28: Ticket Booking and Flash Sale

**Document:** `D28\Case_Study_Ticket_Booking_and_Flash_Sale.docx`

**Focus**

- Inventory control under extreme contention
- Hold-and-confirm flow with expiry (this builds on Day 20)
- Virtual waiting room and queueing to protect the system
- Preventing overselling, bots, and duplicate orders
- Pre-warming caches, rate limiting, and graceful degradation
- Handling payment failure and releasing held inventory

**Key trade-off to explain:** fairness and correctness vs throughput during a spike.

**Concepts in the document**

- Concept 1 (Part 1 of 3): Requirements, Estimates, and the High-Level Design
- Concept 1 (Part 2 of 3): Inventory Under Extreme Contention, Hold-and-Confirm, and Payment Failures
- Concept 1 (Part 3 of 3): The Waiting Room, Bots, Pre-Warming, Rate Limiting, Graceful Degradation, and the Key Trade-off
- Concept 2: The 40-Minute Ticket Booking Answer, Comparing with References, and the One-Page Summary

### Day 29: File Storage (Drive/Dropbox) and Job Scheduler

**Document:** `D29\Case_Study_File_Storage_and_Job_Scheduler.docx`

**Focus**

- File storage: chunking, deduplication, sync across devices, conflict handling, metadata vs blob storage, sharing and permissions, versioning
- Job scheduler: one-time vs recurring jobs, delayed execution, storing and polling jobs efficiently, avoiding double execution, retries, worker failure, scaling to millions of jobs

**Key trade-off to explain:** at-least-once vs at-most-once execution for jobs, and how you'd make jobs safe to run twice.

**Concepts in the document**

- Concept 1 (Part 1 of 2): File Storage, Requirements, Chunking, Deduplication, and Metadata vs Blob Storage
- Concept 1 (Part 2 of 2): Sync Across Devices, Conflict Handling, Versioning, Sharing and Permissions
- Concept 2: Designing a Distributed Job Scheduler
- Concept 3: Presenting These Designs, Comparing with References, and One-Page Summaries

### Day 30: Final Mocks

**Document:** `D30\Final_Mocks_and_Cheat_Sheet.docx`

**Plan**

- Mock 1 (45 min): pick a design you haven't done yet, or one you found hardest. Use a timer. Speak out loud as if in a real interview.
- Break (10 min): quick self-review of what went well and what didn't.
- Mock 2 (45 min): pick a different type of problem (for example, if Mock 1 was data-heavy, pick one that's real-time or transaction-heavy).
- Final 20 min: build your one-page cheat sheet covering:
    - The 5-step framework
    - Numbers to remember
    - Pattern to problem map (for example, "double booking → locks/holds", "reliable events → outbox")
    - Your top 10 trade-off statements

**You're done when** you've completed two timed mocks, reviewed them honestly, and written your final one-page cheat sheet.

**Concepts in the document**

- Concept 1: How to Run the Final Mocks
- Concept 2: Worked Mock 1, a Metrics and Monitoring System (Data-Heavy)
- Concept 3: Worked Mock 2, an Online Auction (Real-Time and Transaction-Heavy)
- Concept 4: The Final One-Page Cheat Sheet
- Concept 5: After Day 30, Keeping It Sharp and Bringing Your Own Experience

### Week 4 checklist

- [ ] Can explain fan-out trade-offs for a feed
- [ ] Can design location-based matching
- [ ] Can design a ledger-based payment flow with idempotency
- [ ] Can design upload and streaming pipelines
- [ ] Can handle flash-sale contention
- [ ] Two timed mocks completed
- [ ] Final cheat sheet written

## After Day 30

- Repeat your weakest two designs in the following week.
- Do 2-3 mock interviews with a friend or colleague, since explaining out loud is a different skill from designing on paper.
- Prepare 3-4 stories from your own production experience (a migration, a scaling issue, an incident) that you can fit into design discussions.

## Resources and Tips for Senior-Level Interviews

### Resources (pick a few, don't hoard)

- **Designing Data-Intensive Applications** by Martin Kleppmann: the best book for the "why" behind everything. Read selected chapters alongside Weeks 1 and 2.
- **System Design Interview Vol. 1 and 2** by Alex Xu, for the case studies in Week 4.
- The **System Design Primer** repository on GitHub, for quick revision.
- **Hello Interview**, **ByteByteGo**, and **Gaurav Sen** on YouTube for walkthroughs.

### Tips

- Always state trade-offs: "I choose X because of Y, the cost is Z."
- Start from requirements and numbers, not from technology names.
- Be ready to go deep on one or two components (the database, the queue) instead of covering everything shallowly.
- Tie answers to real systems you've built. Your own production stories are your strongest material.
