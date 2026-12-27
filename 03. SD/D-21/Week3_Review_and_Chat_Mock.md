# System Design Study Notes

**Day 21: Review and Mock Design (Week 3)**

## Syllabus for Day 21: Review and Mock Design (Week 3)

Today is a review day again. There's no new theory. You pull Days 15 to 20 together into a **one-page cheat sheet**, then use everything from Weeks 1 to 3 to design one of the most popular interview questions from a blank page: a **chat system** (think of a messaging app like the ones on your phone). It touches nearly everything: persistent connections, routing, storage, ordering, fan-out, presence, push notifications, media, and scale.

Today's 2-hour split: 30 min cheat sheet, 60 min design, 30 min self-review.

### Topics

- The Week 3 cheat sheet: Days 15 to 20, with "use when / don't use when" for each pattern
- Mock design: a chat system
    - 1:1 and group messaging
    - Connection handling (WebSockets) and routing a message to the right server
    - Message storage and ordering
    - Delivery and read receipts
    - Online/offline presence
    - Offline delivery and push notifications
    - Media sharing
- Self-review: the vague parts people usually skip in chat designs, and how to fix them

### Practice

- **30 min:** rewrite Days 15 to 20 as a one-page cheat sheet, with a "when to use / when not to use" line for each.
- **60 min:** design a chat system from a blank page using the 5-step framework.
- **30 min:** self-review. Fix the vague parts.

### You're done when

You can present the chat design in 35 to 40 minutes and name its three biggest scaling challenges.

## Concept 1: The Week 3 Cheat Sheet

### The idea in one line

Week 3 went **one level deeper**: inside storage engines and search, into data pipelines, into running systems (observability, deployment, security), into the JVM, and into concurrency. This sheet is the smallest set of facts and "use when / don't use when" rules you must recall **without looking**.

### Day 15: Storage engines

| Pattern | Remember | Use when | Don't use when |
|---|---|---|---|
| **B-tree** | Sorted pages **updated in place**, 3 to 4 levels. Fast, predictable reads and ranges | Read-heavy, transactional, rich queries (PostgreSQL, MySQL) | Extreme write volumes of append-like data |
| **LSM tree** | **WAL + memtable → immutable SSTables → compaction**. Random writes become **sequential** | Write-heavy: events, logs, time series, messages (Cassandra, RocksDB) | You need flexible ad hoc queries and multi-row transactions |
| **Compaction** | Size-tiered (writes), leveled (reads), **time-window (TTL data)** | Tuning LSM stores | Heavy deletes without TTL (tombstones pile up) |
| **Bloom filter** | "**Definitely not**" or "maybe". ~10 bits/item ≈ 1% false positives | In front of an expensive lookup where most answers are "not present" | You need exact answers with no follow-up check |
| **Block storage** | Raw disk for one server, lowest latency | Databases, VM disks | Shared files, user uploads |
| **File storage** | Shared POSIX file system (NFS) | Legacy apps needing shared paths | Massive scale, cheap storage |
| **Object storage** | HTTP key-value for whole objects, **11 nines**, cheapest | Uploads, media, backups, data lakes | Low-latency in-place updates |
| **Pre-signed URLs + multipart** | Clients upload directly, in resumable parts | Large files, mobile uploads | Tiny payloads that fit in an API call |
| **Avro / Protobuf** | Binary, schemas, compatibility rules | Kafka events (Avro + registry), gRPC (Protobuf) | Public browser APIs (use JSON) |
| **Storage tiers** | Hot → warm → cold → archive, lifecycle rules | Data that cools with age | Data read constantly (retrieval fees) |

### Day 16: Search and data processing

| Pattern | Remember | Use when | Don't use when |
|---|---|---|---|
| **Inverted index** | Term → documents. Analyzers, **BM25** ranking | Full-text search, relevance, facets | Exact lookups by ID (use the DB) |
| **Elasticsearch / OpenSearch** | Shards (fixed), replicas, **~1 s refresh**, aliases for reindexing | Product search, log search | As a **source of truth**, for transactions or joins |
| **Index sync** | **Outbox/CDC → Kafka → idempotent, versioned indexer** | Any derived store | Dual writes |
| **Batch processing** | Bounded data, hours of latency, easy reruns | Reports, ML training, backfills | Results whose value decays in minutes |
| **Stream processing** | Event time, **windows, watermarks, state, checkpoints** | Fraud, trending, alerts, live dashboards | Simple nightly reports |
| **Lambda / Kappa** | Two pipelines vs one replayable stream | Kappa for most real-time; batch for official numbers | Two codebases for the same logic |
| **Warehouse / lake / lakehouse** | Modelled SQL vs raw cheap files vs ACID tables on files (Iceberg, Delta) | Analytics, reporting | Analytics on production OLTP databases |

### Day 17: Observability and deployment

| Pattern | Remember | Use when | Don't use when |
|---|---|---|---|
| **Metrics / logs / traces** | Alert on metrics, find the span with traces, read details in logs | Every service | High-cardinality labels in metrics |
| **Golden signals** | Latency (p95/p99), traffic, errors, **saturation** | Every user-facing service | Relying on averages or CPU alone |
| **SLOs + burn-rate alerts** | Error budget; page on **14.4× (1 h + 5 min)**, **6× (6 h + 30 min)** | Paging decisions | Static thresholds on CPU |
| **Distributed tracing** | W3C `traceparent`, tail-based sampling, trace ID in logs | Microservices debugging | Without propagation through async hops |
| **Canary / blue-green / flags** | Small blast radius / instant switch / deploy ≠ release | Risky changes | Without compatibility between versions |
| **Expand and contract** | Add → dual write → backfill → switch reads → contract | Schema changes with zero downtime | Renaming in one step |
| **Kubernetes autoscaling** | HPA (pods), Karpenter (nodes), **KEDA** (lag) | Variable load | Scaling past what the database can take |
| **Backups** | Replication ≠ backup. **PITR**, immutable copies, **tested restores** | Always | Untested, same-account backups |

### Day 18: Security

| Pattern | Remember | Use when | Don't use when |
|---|---|---|---|
| **AuthN vs AuthZ** | 401 vs 403. **Object-level checks** on every request | Every API | Hiding buttons as "authorization" |
| **Sessions** | Opaque ID, server state, **instant revocation** | Classic web apps, BFFs | Many services needing local verification |
| **JWT access tokens** | Signed, local verification, **short-lived** (5 to 15 min) | APIs, microservices | Long-lived tokens (can't revoke) |
| **Refresh tokens** | Opaque, server-side, **rotated**, reuse detection | Staying logged in safely | Stored in localStorage |
| **OAuth2 + OIDC** | **Auth Code + PKCE** (web/mobile), **Client Credentials** (services) | All logins via an identity provider | Implicit or password grants |
| **RBAC / ABAC / ReBAC** | Roles / attributes / relationships | Coarse permissions / context rules / sharing | One model forced to do everything |
| **mTLS + workload identity** | Zero trust between services | Service-to-service | Trusting "inside the network" |
| **Secrets** | Vault or cloud manager, **dynamic credentials**, rotation with overlap | Always | Secrets in Git, images, env dumps |
| **Encryption** | TLS everywhere; **envelope encryption** (KMS); field-level for sensitive data | Always | Believing disk encryption stops SQL access |
| **Card data** | **Provider tokens**, never store CVV | Payments | Storing PANs yourself without need |

### Day 19: Java performance

| Pattern | Remember | Use when | Don't use when |
|---|---|---|---|
| **CPU-bound vs IO-bound** | High CPU + RUNNABLE vs low CPU + WAITING | First step of any slowdown | Guessing without metrics |
| **G1 / ZGC** | Balanced default / **sub-ms pauses** | Most services / latency-sensitive, large heaps | Over-tuning without measurement |
| **Little's law** | Concurrency = **throughput × latency** | Sizing threads and pools |   |
| **Thread pools** | CPU-bound ≈ cores; IO-bound ≈ cores × (1 + wait/compute), capped by downstream | Sizing executors | Blocking IO on the common pool |
| **HikariCP** | Small, fixed pools; **hold time** is the lever; DB budget ≈ cores × 2 | Every DB-backed service | "Just make it 100" |
| **Virtual threads** | Cheap threads for **IO-bound** work; still need **semaphores and pools** | Request/response services on Java 21+ | CPU-bound work; ignoring pinning |
| **Reactive** | Non-blocking, backpressure, streaming | Gateways, streaming, SSE/WebSockets at scale | Ordinary CRUD with JPA |
| **Profiling** | Metrics → traces → thread dumps / heap dumps / flame graphs | Every investigation | Changing several things at once |
| **Pitfalls** | **N+1**, unbounded queues, large payloads, long sync chains | Code reviews |   |

### Day 20: Concurrency

| Pattern | Remember | Use when | Don't use when |
|---|---|---|---|
| **Optimistic locking** | `@Version`, retry on conflict, ETags | **Low contention**, long think time | Hot rows (retry storms) |
| **Pessimistic locking** | `FOR UPDATE` (`NOWAIT`, **`SKIP LOCKED`**) | **Moderate contention**, short transactions | Slow work or remote calls inside |
| **Atomic conditional updates** | `UPDATE ... WHERE qty >= 1` / `WHERE status = 'X'` | Counters, stock, balances, state machines | Complex multi-row invariants (use SERIALIZABLE) |
| **Unique constraints** | The **last line of defence** | Bookings, coupons, usernames, dedup |   |
| **Redis atomics** | `DECR`, `SET NX PX`, **Lua** | Fast gates, holds, counters | As the only source of truth for money |
| **Distributed locks** | Expire; need **fencing** for correctness | Efficiency (one job runner) | Correctness without fencing |
| **Holds with expiry** | Reserve → pay → confirm → release | Tickets, seats, limited stock | Holding DB locks while users think |
| **Single writer per key** | Partitioned queue, one consumer per item | **High contention** on hot items | Low-contention CRUD (overkill) |

### The numbers worth remembering from Week 3

| Number | Meaning |
|---|---|
| **3 to 4 levels** | B-tree depth for billions of rows |
| **~10 bits per item ≈ 1%** | Bloom filter false positives |
| **11 nines** | S3 designed durability |
| **5 MB to 5 GB, ≤ 10,000 parts** | S3 multipart part sizes and count |
| **~1 s** | Elasticsearch default refresh (near-real-time) |
| **10 to 50 GB** | Typical Elasticsearch shard size |
| **99.9% = ~43 min/month** | Error budget |
| **14.4× / 6×** | Burn-rate paging thresholds |
| **5 to 15 min** | Access token lifetime |
| **(DB cores × 2) + disks** | Healthy total active DB connections |
| **~75%** | `MaxRAMPercentage` for the heap in a container |

### Before/after: how an answer sounds

**Before**

> "We'll use Cassandra and Elasticsearch, with JWTs and Kubernetes, and add monitoring."

The interviewer will ask, "Why each one, and what does each cost you?"

**After**

> "Messages go to Cassandra because the workload is write-heavy and append-only, which suits an LSM tree, partitioned by conversation so reads are single-partition. Search is a derived Elasticsearch index fed from Kafka, never the source of truth. Logins use OIDC with short access tokens and rotating refresh tokens. We alert on SLO burn rates, not CPU. Each choice is tied to a workload property and a cost I can name."

### Remember this

- Week 3 = **inside the boxes**: storage engines, search, pipelines, operations, security, the JVM, concurrency.
- For each pattern: **what it is, when to use, when not to, and its cost**.
- Tie choices to **workload properties** (write-heavy, read-heavy, contention level, latency needs).

### Quick self-check

Without looking, give the "use when / don't use when" for: an LSM-tree store, Elasticsearch, long-lived JWTs, virtual threads, and optimistic locking.

*(Answer: **LSM store:** use for write-heavy, append-like data (events, messages, time series); avoid when you need flexible queries and multi-row transactions. **Elasticsearch:** use for full-text search, relevance and facets; never as the source of truth or for transactions. **Long-lived JWTs:** don't; use short-lived access tokens with revocable, rotating refresh tokens. **Virtual threads:** use for IO-bound request/response services on Java 21+, with semaphores and pools still protecting downstream systems; they don't help CPU-bound work. **Optimistic locking:** use under low contention and long user think time; avoid on hot rows, where it causes retry storms.)*

## Concept 2 (Part 1 of 2): Mock Design, a Chat System (Requirements, Estimates, Connections, Routing)

### The idea in one line

A chat system keeps **millions of devices permanently connected**, so a message from Asha reaches Ben's phone **within a fraction of a second**, in the **right order**, **exactly once from the user's point of view**, even when Ben is offline, on several devices, or in a 500-person group. Part 1 covers **requirements, estimates, the high-level design**, and the first hard problem: **holding connections and routing each message to the right server**.

### Simple example: a postal service with live couriers

Imagine a city where every person has a **personal courier standing by** (a WebSocket connection to a gateway server). When Asha writes to Ben:

1. Asha hands the letter to **her** courier, who takes it to the **sorting office** (chat service).
2. The sorting office **files a copy** in the archive (message store) and stamps it with a **sequence number**.
3. It looks up **which courier is standing by for Ben right now** (connection registry), and sends the letter to him.
4. If Ben has no courier on duty (offline), the office leaves it in his **mailbox** and sends a **text alert** to his phone (push notification).
5. When Ben reads it, a small note goes back to Asha: "**delivered**," then "**read**."

### Step 1: Clarify requirements (0 to 5 minutes)

**Questions to ask:**

| Question | Why it matters |
|---|---|
| "1:1 only, or **groups** too? How big can a group be?" | Fan-out cost: 10 members vs 100,000 (a broadcast channel is a different design) |
| "How many **daily active users**, messages per user?" | Connections and write rate |
| "**Multiple devices** per user (phone, laptop, web)?" | Per-device sync and delivery state |
| "**Delivery and read receipts**? Typing indicators? **Presence** (online/last seen)?" | Extra event volume, especially presence |
| "**Message history**: kept forever? Searchable?" | Storage size, search index |
| "**Media**: images, video, voice notes, files? Size limits?" | Object storage, CDN |
| "**End-to-end encryption**?" | The server can't read content: affects search, moderation, multi-device |
| "Latency target? Ordering guarantees?" | Design of IDs and routing |

**Requirements to state:**

| Functional | Non-functional |
|---|---|
| **1:1 and group chat** (groups up to **500** members) | **Low latency**: delivery to online users **< 500 ms** p99 within a region |
| **Message history**, synced across a user's **devices** | **Highly available**: sending must work even if some components are degraded |
| **Sent / delivered / read** receipts | **Durable**: an acknowledged message is never lost |
| **Presence**: online and last seen | **Ordered** within each conversation; **no duplicates** shown |
| **Offline delivery** + **push notifications** | Scales to **tens of millions** of concurrent connections |
| **Media sharing** (images, video, files) | **Secure**: TLS, authentication, (optional) end-to-end encryption |

**Out of scope (say it):** voice/video calls, message search (mention as an extension), large broadcast channels, moderation details.

### Step 2: Estimates (5 to 10 minutes)

| Item | Estimate |
|---|---|
| **Daily active users** | **50 million** |
| **Messages per user per day** | 40 sent → **2 billion messages/day** |
| **Average write rate** | 2 × 10⁹ ÷ 86,400 ≈ **23,000 messages/s** |
| **Peak** (×3) | **~70,000 messages/s** |
| **Deliveries** (fan-out) | 1:1 = 1 recipient; groups average ~20 recipients. If 20% of messages are group messages: 0.8 × 1 + 0.2 × 20 = **~5 deliveries per message** → **~350,000 deliveries/s** at peak |
| **Concurrent connections** | ~30% of DAU online at peak = **15 million**; with multiple devices, ~**20 million** WebSockets |
| **Connections per gateway server** | ~**50,000 to 100,000** (memory-bound; tuned servers can do more) → **200 to 400** gateway servers |
| **Message size** | ~**200 bytes** text + metadata → 2 × 10⁹ × 200 B = **400 GB/day** → **~150 TB/year** (before replication) |
| **Media** | 10% of messages with media, ~200 KB average → **~40 TB/day** to object storage |

**Conclusions to say out loud:**

- The **connection layer** is huge and **stateful**: hundreds of servers, each holding tens of thousands of open sockets.
- Messages are **write-heavy and append-only** → an **LSM-based store** (Cassandra/ScyllaDB) fits (Day 15).
- **Fan-out**, receipts and presence multiply the traffic far beyond the raw message rate.
- **Media** dwarfs text: it must go to **object storage + CDN**, never through the chat servers.

### Step 3: High-level design (10 to 20 minutes)

#### APIs

| Channel | Operation |
|---|---|
| **WebSocket** (persistent, bidirectional) | `send {clientMsgId, conversationId, body/mediaRef}` → server `ack {clientMsgId, messageId, seq, ts}`; server pushes `message`, `receipt`, `presence`, `typing` events; client sends `delivered` / `read` acks |
| **REST** (request/response) | `GET /conversations?cursor=` (list), `GET /conversations/{id}/messages?beforeSeq=` (history), `POST /media/uploads` (pre-signed URL), group management, device registration for push |

#### The diagram

```
Clients (phone, web, laptop)
   │ WebSocket (TLS)            │ HTTPS
   ▼                            ▼
[ L4 load balancer ]        [ API gateway ] ──→ REST services (history, groups, media)
   ▼
[ WS Gateway servers ] ×300   (stateful: hold connections, auth, heartbeats)
   │  registers userId/deviceId → gatewayId in ──→ [ Connection registry (Redis) ]
   │  forwards sends ──→ [ Chat Service ] ──→ assign seq, store ──→ [ Message store
   │                          │                                      (Cassandra) ]
   │                          └──→ Kafka "deliveries" (key = conversationId)
   │                                     ▼
   │                          [ Delivery workers ]: look up recipients' gateways
   │ ←──── deliver to the right gateway ─┘    │ offline? ──→ [ Push service ] ──→ APNs / FCM
   ▼                                          ▼
[ Presence service (Redis) ]           [ Group service (members) ]
[ Media service ] ── pre-signed URLs ──→ [ S3 ] ──→ [ CDN ]
```

#### The main flow: Asha sends "Hi" to Ben

```
1. Asha's app → her gateway (G7): send {clientMsgId: c-81, conv: asha-ben, body: "Hi"}
2. G7 → Chat Service: validate membership, dedup on clientMsgId,
   assign seq = 1,042 for conversation asha-ben, write to the message store
3. Chat Service → G7 → Asha: ACK {messageId, seq 1,042}       (single grey tick: "sent")
4. Chat Service → Kafka "deliveries" (key = asha-ben)
5. Delivery worker: who's in asha-ben? → Ben. Where is Ben connected?
   Registry: ben/phone → G12, ben/laptop → G40
6. Worker → G12 and G40 → Ben's devices receive the message
7. Ben's phone → "delivered seq 1,042" → ... → Asha sees two ticks
8. Ben opens the chat → "read up to seq 1,042" → Asha sees blue ticks
   If Ben has no live connection: push notification via APNs/FCM; he syncs on reconnect
```

### Deep dive 1: connection handling with WebSockets

#### Why WebSockets

| Option | Fit for chat |
|---|---|
| **Short polling** ("any new messages?" every few seconds) | Wasteful, slow, battery-hungry |
| **Long polling** | Works, but each message needs a new request; awkward at scale |
| **Server-Sent Events** | Server → client only; sending still needs HTTP |
| **WebSockets** | **Full duplex**, one long-lived TCP connection, low overhead per message. **The usual choice** (Day 2) |
| (Mobile) **MQTT** | Lightweight pub/sub protocol, good on poor networks; used by some messaging apps |

#### The gateway servers

| Concern | Approach |
|---|---|
| **Stateful by nature** | Each gateway holds tens of thousands of sockets. Keep **all other state elsewhere** (registry, store), so a gateway can die and clients simply **reconnect** to another |
| **Authentication** | Validate the access token on connect (Day 18); re-check periodically; close on revocation |
| **Heartbeats** | Ping/pong every ~30 s detects dead connections (mobile networks drop silently) and keeps NAT/load-balancer mappings alive |
| **Load balancing** | **L4** load balancer (TCP), **least connections**; WebSockets are long-lived, so new connections must be steered to emptier servers |
| **Efficiency** | Non-blocking IO (**Netty**, Spring WebFlux, or virtual threads; Day 19). Memory per connection (buffers) is the main limit |
| **Deploys and draining** | Stop accepting new connections, ask clients to reconnect **gradually** (with jitter) to avoid **reconnect storms** |
| **Reconnect storms** | If a gateway (or a region) dies, 100,000 clients reconnect at once. Clients use **exponential backoff + jitter** (Day 13); gateways **admission-control** new connections |

### Deep dive 2: routing a message to the right server

The key question: **Ben is connected to gateway G12. How does the system know?**

#### Option A: connection registry (the usual answer)

```
On connect:     HSET conn:ben  phone G12  laptop G40
                (with a TTL refreshed by heartbeats)
On disconnect:  HDEL conn:ben phone
To deliver:     HGETALL conn:ben → {phone: G12, laptop: G40}
                → send to G12 and G40 directly (gRPC), or to their personal queues
```

| Detail | Why |
|---|---|
| **Redis Cluster**, sharded by user ID | Millions of lookups per second; small entries |
| **TTL refreshed by heartbeats** | A crashed gateway's entries **expire** instead of pointing to a dead server |
| **Gateway-to-gateway path** | Delivery workers call the gateway via **gRPC**, or publish to a **per-gateway topic/queue** that each gateway consumes |
| **Stale entry** (gateway just died) | Delivery fails → message stays unread in the store → client **syncs on reconnect**; push notification as backup |

#### Option B: pub/sub channels per user

Each gateway **subscribes** to a channel for each connected user (`user:ben`), e.g. in Redis Pub/Sub or NATS. Delivery workers simply publish to `user:ben`.

| Pros | Cons |
|---|---|
| No explicit registry lookups | Millions of channels and subscriptions; Redis Pub/Sub is **fire-and-forget** (messages lost if nobody's subscribed: fine, because the store is the source of truth) |

#### Option C: consistent hashing of users to gateways

Route each user to a **fixed** gateway by hashing their ID (Day 5). Lookups become a calculation, but rebalancing when gateways change is disruptive, and multi-device users still need care. Less common.

**Say in the interview:** "I'd use a connection registry in Redis with TTLs, and deliver through a per-gateway queue or gRPC. The message store is the source of truth, so a lost real-time delivery is repaired when the client syncs."

### What to put on the board so far

```
┌ Requirements ────────────────────┐  ┌ Numbers ─────────────────────────────┐
│ 1:1 + groups (≤500), multi-device│  │ 50M DAU, 2B msgs/day                 │
│ receipts, presence, push, media  │  │ 23k msgs/s avg, ~70k peak            │
│ <500 ms delivery, durable,       │  │ ~350k deliveries/s peak (fan-out)    │
│ ordered per conversation         │  │ ~20M WebSockets → ~300 gateways      │
│ out: calls, search, channels     │  │ 400 GB/day text, ~40 TB/day media    │
└──────────────────────────────────┘  └──────────────────────────────────────┘
Clients ⇄ WS gateways ⇄ Chat svc → Cassandra (by conversation)
                 ↑           └→ Kafka (key=conv) → delivery workers → registry → gateways
      Redis registry / presence              offline → push (APNs/FCM)
      Media: pre-signed S3 upload → CDN
```

### Before/after: how an answer sounds

**Before**

> "Clients connect to the server with WebSockets, and the server sends messages to the other user."

The interviewer will ask, "Which of your 300 servers is the other user connected to? And what happens when that server crashes?"

**After**

> "Clients hold a WebSocket to one of about 300 stateful gateway servers behind an L4 load balancer, each holding around 70,000 connections, with heartbeats every 30 seconds and token checks on connect. When a device connects, the gateway records user, device and gateway ID in a Redis registry with a TTL refreshed by heartbeats. To deliver, a worker looks up the recipient's devices and sends to their gateways over gRPC or a per-gateway queue. Gateways keep no other state, so if one dies, its clients reconnect with backoff and jitter to another, the registry entries expire, and anything they missed is fetched from the message store when they sync."

### Remember this

- Clarify: **groups and size, DAU, devices, receipts, presence, history, media, E2EE, latency**.
- Estimates: **~70k msgs/s peak**, **~350k deliveries/s** with fan-out, **~20M connections → ~300 gateways**, **~150 TB/year** text, media far larger.
- **WebSockets** to **stateful gateways** that hold **no other state**: heartbeats, auth, L4 least-connections LB, graceful draining, **backoff + jitter** to avoid reconnect storms.
- **Routing:** a **connection registry** (Redis, TTL via heartbeats) maps user/device → gateway; deliver via gRPC or per-gateway queues. The **store is the source of truth**; missed real-time deliveries are fixed by **sync**.

### Quick self-check

A gateway server holding 80,000 connections crashes. Walk through what happens to those users' messages and connections.

*(Answer: The 80,000 clients notice the dropped connection (socket error or missed heartbeat) and **reconnect with exponential backoff and jitter** to other gateways via the load balancer, which spreads them out and avoids a reconnect storm; gateways may admission-control the surge. Their **registry entries** pointing to the dead gateway **expire** (TTL) or are overwritten on reconnect. Messages sent to them in the meantime were **already stored** in the message store; deliveries to the dead gateway fail (or go nowhere), and some trigger **push notifications**. On reconnect, each client **syncs** from its last known sequence per conversation and receives everything it missed, with **no loss** and duplicates filtered by message ID.)*

## Concept 2 (Part 2 of 2): Storage, Ordering, Receipts, Presence, Offline Delivery, Media, and the Biggest Scaling Challenges

### The idea in one line

Part 1 got the message to the right server. Part 2 makes it **durable, ordered and complete**: store messages **by conversation** in a write-friendly database with a **per-conversation sequence number**, track **delivered and read** as **cursors**, handle **presence** without flooding the system, **sync** offline devices and wake them with **push**, move **media** through object storage, and finish with the **three biggest scaling challenges** (today's "done when") and the trade-offs.

### Simple example: a shared notebook per conversation

Each conversation has its own **numbered notebook**. Every new message is written on the **next numbered line** (ordering). Each person keeps a **bookmark** showing the last line they've received and the last line they've read (receipts). When someone comes back from holiday, they simply read **from their bookmark onwards** (offline sync). Photos aren't glued into the notebook; there's a **reference number** pointing to the photo album in the library (media in object storage).

### Deep dive 3: message storage

#### Access patterns (Day 4 skill)

| Pattern | Frequency |
|---|---|
| Append a message to a conversation | **Very high** (~70k/s peak) |
| Read the **latest N** messages of a conversation | High (opening a chat) |
| Read messages **after sequence X** (sync) | High (reconnects) |
| Read older pages (scroll up) | Medium |
| List a user's conversations, ordered by latest activity | High |
| Delete/edit a message | Low |

#### Choice: a wide-column, LSM-based store (Cassandra / ScyllaDB)

```
messages
  PRIMARY KEY ((conversation_id, bucket), seq)     -- clustering by seq, DESC
  columns: message_id, sender_id, body (or media_ref), type, created_at, edited, deleted
  bucket = time or seq range (e.g. per month or per 100k messages) to cap partition size

user_conversations        -- the inbox list
  PRIMARY KEY (user_id, last_activity DESC, conversation_id)   (or maintained in Redis)
  columns: last_message_preview, unread_count, last_read_seq
```

| Why | Detail |
|---|---|
| **Write-heavy, append-only** | LSM tree: sequential writes, very high throughput (Day 15) |
| **Partition by conversation** | A chat's messages are **together and sorted**: "latest 50" and "after seq X" are single-partition range reads |
| **Buckets** | Stop very long-lived busy conversations from creating huge partitions |
| **Linear scaling** | Add nodes as data grows (~150 TB/year × replication 3) |
| **Tunable consistency** | `LOCAL_QUORUM` writes and reads within a region (Day 10) |

**Alternatives:** HBase / Bigtable (similar model, used by large messengers), DynamoDB (partition key = conversation, sort key = seq), or **sharded MySQL/PostgreSQL** by conversation ID for smaller scale. **Cold history** can move to cheaper storage tiers (Day 15).

### Deep dive 4: message ordering and IDs

| Requirement | Approach |
|---|---|
| **Order within a conversation** | A **per-conversation sequence number** (`seq`), assigned **by the server**, strictly increasing |
| **How to assign** **`seq`** **safely** | **Single writer per conversation**: route sends through Kafka **partitioned by conversation ID** (or a chat-service shard that owns the conversation), so one consumer increments the counter (Day 20); or an atomic counter (`INCR conv:{id}:seq` in Redis, or a conditional update in a DB row) |
| **Globally unique message IDs** | **Snowflake-style** IDs (timestamp + machine + sequence) or UUIDv7: unique, roughly time-ordered |
| **No duplicates from retries** | The client generates a **`clientMsgId`** per message; the server **dedups** on `(senderDevice, clientMsgId)` and returns the **same** `messageId`/`seq` (Day 11, Day 20) |
| **Client display** | Show by `seq`. Messages sent locally show as "pending" until the ACK assigns their `seq` |
| **Ordering across conversations** | Not needed. Only **per-conversation** order matters (avoid global ordering: it doesn't scale) |

**Don't order by client timestamps**: phone clocks are wrong (Day 10). Server-assigned `seq` is the truth.

### Deep dive 5: delivery and read receipts

| Tick | Meaning | Trigger |
|---|---|---|
| **Sent** (one tick) | The server has **durably stored** the message | Chat service ACK after the write |
| **Delivered** (two ticks) | **At least one** of the recipient's devices received it | Device sends `delivered up to seq X` |
| **Read** (blue ticks) | The recipient **opened** the conversation | Device sends `read up to seq X` |

**Store cursors, not per-message flags:**

```
receipts   PRIMARY KEY (conversation_id, user_id)
           columns: delivered_seq, read_seq, updated_at
"Ben has read up to seq 1,042" → every message ≤ 1,042 is read.
One row per member, not per message.
```

| Why cursors | Detail |
|---|---|
| **Far fewer writes** | One update covers many messages |
| **Natural for sync** | "Unread count" = latest seq − read_seq |
| **Groups** | For a 500-member group, keep each member's cursor; show "read by 37" by counting cursors ≥ seq (compute on demand, or only show for small groups) |
| **Batching** | Devices send receipts **batched/debounced** (e.g. once per second), not per message |
| **Privacy settings** | Users can turn off read receipts: then don't send them |

Receipts flow back to the **sender** through the same delivery path (registry → gateway).

### Deep dive 6: online/offline presence

Presence looks simple but can generate **more traffic than messages**: every user going online or offline could notify hundreds of contacts.

| Technique | Detail |
|---|---|
| **Heartbeats set presence** | Gateway updates `presence:{user} = online` in **Redis with a TTL** (e.g. 60 s), refreshed on heartbeats. No heartbeat → TTL expires → **offline** automatically |
| **Last seen** | On disconnect (or expiry), store `last_seen` timestamp |
| **Debounce flapping** | Mobile users drop and reconnect constantly. Only publish "offline" after ~30 to 60 s without reconnecting |
| **Push only to interested users** | Don't broadcast to all contacts. Send presence updates only for **conversations currently open** on someone's screen (subscribe on open, unsubscribe on close) |
| **Pull for lists** | For the conversation list, **fetch** presence in a batch when the screen opens, rather than pushing every change |
| **Coarse for large groups** | Don't show live presence of 500 members; show "12 online" or nothing |
| **Privacy** | Users can hide last seen and online status |

### Deep dive 7: offline delivery and push notifications

#### Sync on reconnect

```
Client keeps, per conversation, the last seq it has stored locally.
On reconnect (or app open):
  1. GET /sync?since=<user-level change cursor>  → conversations with new activity
  2. For each: GET /conversations/{id}/messages?afterSeq=<local last seq>&limit=200
  3. Send "delivered up to seq X" for what it received
```

| Detail | Why |
|---|---|
| **The message store is the source of truth** | Real-time delivery is an optimisation; sync guarantees completeness |
| **Per-device cursors** | Each device catches up independently (multi-device) |
| **User-level change feed** | A small per-user "inbox" of `(conversationId, latestSeq)` updates avoids scanning every conversation |
| **Dedup by messageId** | Messages that arrive both by push and by sync are shown once |
| **Paging and limits** | A user back after a month syncs recent messages first, older ones lazily |

#### Push notifications

```
Delivery worker: recipient has NO live connection (registry empty, or all deliveries failed)
  → Push Service: look up device tokens → APNs (iOS) / FCM (Android, web)
     payload: conversation, sender name, short preview (or "New message" if E2EE / privacy)
  → user taps it → app opens, connects, syncs
```

| Concern | Practice |
|---|---|
| **Batching and collapsing** | 30 messages from a busy group → **one** notification ("30 new messages"), using collapse keys |
| **Respect settings** | Muted chats, do-not-disturb, per-conversation preferences (Day 14's notification service) |
| **Priority** | Messages high priority; presence/typing never pushed |
| **Token hygiene** | Remove tokens APNs/FCM report as invalid |
| **Privacy / E2EE** | Payload may carry only an ID; the app fetches and decrypts the content |

### Deep dive 8: group messaging

| Topic | Approach |
|---|---|
| **Membership** | Group service stores members (cached in Redis). Checked on send |
| **Storage** | **Write once** to the conversation's partition (not one copy per member): **fan-out on read** for storage |
| **Delivery fan-out** | For each message, look up members' connections and deliver to online devices: **fan-out on write** for delivery. ~20 recipients on average, up to 500 |
| **Large groups** | Process fan-out **asynchronously** in batches (Kafka), skip offline members (they sync later), rate limit very busy groups |
| **Ordering** | Same per-conversation `seq` (single writer per group via Kafka partition by group ID) |
| **Very large groups / channels** (100k+) | A different model: **pull-based** (members fetch on open), no per-member receipts. Mention as out of scope |

### Deep dive 9: media sharing

```
1. App → Media service: POST /media/uploads {type: image/jpeg, size: 2.1 MB}
   ← pre-signed PUT URL (S3), mediaId m-77
2. App uploads directly to S3 (multipart for large videos; Day 15)
3. Media pipeline (async): virus scan, thumbnails, transcoding,
   strip metadata (e.g. location)
4. App sends a normal chat message: {type: image, mediaRef: m-77, thumbnail (tiny, inline)}
5. Recipients download via CDN with signed URLs (expiring), only if they're members
```

| Why | Detail |
|---|---|
| **Bytes never pass through chat servers** | Gateways and the chat service handle only small messages |
| **Pre-signed URLs and CDN** | Scales to ~40 TB/day; fast downloads worldwide |
| **Access control** | Signed, short-lived download URLs; check membership when issuing them |
| **Tiers and retention** | Old media moved to cheaper storage classes (Day 15) |
| **Dedup** | Content hashing can avoid storing the same forwarded video many times |
| **E2EE** | Client encrypts media before upload; the key travels inside the (encrypted) message |

### Security notes (one minute in the interview)

| Point | Detail |
|---|---|
| **TLS** on all connections; **token auth** on WebSocket connect (Day 18) | Baseline |
| **Membership checks** on every send, history read and media URL | Object-level authorization |
| **End-to-end encryption** (Signal protocol idea): keys on devices, server stores ciphertext | Server can't read messages; limits server-side search and moderation; multi-device needs per-device keys |
| **Rate limits and spam detection** | Per user and per conversation (Day 13) |

### Today's "done when": the three biggest scaling challenges

| # | Challenge | Why it's hard | How the design handles it |
|---|---|---|---|
| **1** | **Millions of persistent connections, and routing to them** | ~20M long-lived WebSockets on hundreds of **stateful** gateways; users move between servers; a gateway or region failure causes **reconnect storms**; every delivery needs to find the right server | **Stateless-except-sockets gateways**, L4 least-connections balancing, **Redis connection registry** with heartbeat TTLs, gRPC/per-gateway queues, **client backoff + jitter**, admission control, graceful draining on deploys, **sync from the store** as the safety net |
| **2** | **Fan-out: groups, receipts and presence multiply the traffic** | One group message → up to 500 deliveries; every delivery generates receipts; presence changes can notify hundreds of contacts; hot groups create hot partitions | **Write once, deliver to online devices only**, async fan-out via Kafka in batches, **receipts as cursors** with batched updates, **presence only for open conversations** with debouncing and TTLs, collapsed push notifications, limits on very large or very busy groups |
| **3** | **Storing billions of messages per day with correct ordering** | ~70k writes/s peak, ~150 TB/year, ordering per conversation, no duplicates, hot conversations, growing partitions | **LSM store partitioned by conversation (+ buckets)**, **per-conversation** **`seq`** **from a single writer** (Kafka partition by conversation), **client message IDs for dedup**, tiered storage for old history, multi-region replication with conversations homed in one region |

**Honourable mentions:** multi-region (users in different regions talking to each other: home region per conversation, cross-region delivery), multi-device sync and E2EE key management, and media volume.

#### How to say it in an interview

> "The three biggest scaling challenges are, first, connections: about 20 million WebSockets on hundreds of stateful gateways, so gateways keep only sockets, a Redis registry with heartbeat TTLs maps each device to its gateway, and clients reconnect with backoff and jitter while sync from the store repairs anything missed. Second, fan-out: groups, receipts and presence multiply traffic many times over, so messages are stored once and delivered only to online devices through Kafka-driven workers, receipts are per-member read cursors updated in batches, and presence is only pushed for open conversations, with debouncing. Third, storage and ordering: billions of writes a day, which suits Cassandra partitioned by conversation with time buckets, with a per-conversation sequence assigned by a single writer per conversation and client message IDs so retries never create duplicates."

### Step 5: trade-offs to mention

| Decision | Because | Cost | Would change if |
|---|---|---|---|
| WebSockets to stateful gateways | Low-latency, bidirectional | Connection management, reconnect storms | Mobile networks are very poor → consider MQTT |
| Cassandra partitioned by conversation | Write-heavy, single-partition reads | Limited ad hoc queries; needs buckets | Small scale → sharded PostgreSQL is simpler |
| Per-conversation seq via single writer | Correct order, simple clients | Hot conversations limited by one writer's throughput | Huge channels → different, pull-based model |
| Store once, fan out deliveries | Storage efficient | Delivery work per member | Tiny groups only → could fan out on write to inboxes |
| Receipts as cursors | Few writes | No per-message "read by" detail for big groups | Small groups can afford per-message detail |
| Push via APNs/FCM | Reaches offline devices | Provider limits, privacy of previews | E2EE → minimal payloads |

### Before/after: how an answer sounds

**Before**

> "Messages are stored in a database and sent to users when they come online."

The interviewer will ask, "Which database, how are messages ordered, and how do 'delivered' and 'read' work in a 500-person group?"

**After**

> "Messages live in Cassandra, partitioned by conversation and a time bucket, clustered by a per-conversation sequence number assigned by a single writer per conversation through Kafka, with the client's message ID used for dedup on retries. Receipts are cursors per member: delivered-up-to and read-up-to sequence numbers, updated in batches, so a 500-person group means 500 small rows, not 500 per message. Offline devices sync from their last sequence on reconnect and are woken by collapsed APNs and FCM notifications. Media goes straight to S3 with pre-signed URLs and is served through a CDN with signed URLs, and only a reference travels in the message."

### Remember this

- **Store** in an **LSM wide-column store partitioned by conversation (+ buckets)**, sorted by **seq**.
- **Order** by a **server-assigned per-conversation seq** from a **single writer**; **dedup** on **clientMsgId**; never trust client clocks.
- **Receipts:** sent (stored), delivered, read, as **per-member cursors**, batched.
- **Presence:** heartbeats + **Redis TTL**, debounce flapping, push only for **open conversations**.
- **Offline:** **sync from per-device cursors**; **push** via APNs/FCM, collapsed and respecting settings.
- **Groups:** store once, **deliver to online members**, async fan-out, limits for huge groups.
- **Media:** **pre-signed upload → async processing → CDN**, reference in the message.
- **Three biggest scaling challenges:** **connections and routing**, **fan-out (groups, receipts, presence)**, **storage and ordering at write scale**.

### Quick self-check

A 500-member group is extremely active (20 messages per second during a live sports match). What problems does this cause, and how would you handle them?

*(Answer: Each message fans out to up to **500 deliveries** (10,000 deliveries per second for one group), plus a flood of **delivered/read receipts**, push notifications for offline members, and a **hot partition** for that conversation in Kafka and the message store; the single writer assigning `seq` must keep up. Handling: deliver only to **online** members, **batch** deliveries per gateway (one call carrying many messages), **collapse push notifications** ("50 new messages"), **batch and debounce receipts** (per-member cursors, updated every few seconds; maybe hide "read by" for large groups), use **time buckets** so the partition doesn't grow unbounded, **rate limit** senders in very busy groups, and if needed switch such groups to a **pull-based** mode where clients fetch new messages on a short interval while the chat is open.)*

## Concept 3: The 40-Minute Chat Answer, Pacing, and Self-Review

### The idea in one line

You now have every piece of the chat design. This last concept is about **delivery**: fitting it into **40 minutes**, telling it as a clear story, and checking yourself honestly against the places where chat answers usually go **vague**.

### Simple example: a tour guide

A good tour guide in a big museum doesn't try to show every painting. They **say the plan** at the start ("three rooms, then questions"), keep moving, spend extra time at the **two or three masterpieces**, and finish **on time** with a short summary. A chat design is the same: plan, keep moving, go deep where it matters, summarise.

### The pacing plan (45-minute interview)

| Time | Step | What you do | Output on the board |
|---|---|---|---|
| **0 to 5 min** | 1. Clarify | Groups and size, DAU, devices, receipts, presence, history, media, E2EE, latency. State in/out of scope | Requirements box |
| **5 to 10 min** | 2. Estimate | Messages/s with peak, **deliveries/s with fan-out**, concurrent connections → gateway count, storage per year, media volume. Then **conclusions** | Numbers box |
| **10 to 20 min** | 3. High-level design | WebSocket + REST APIs, the diagram, the **send flow** (send → ack → store → fan-out → deliver → receipts) | Main diagram |
| **20 to 35 min** | 4. Deep dives | Let the interviewer choose; otherwise: **routing/registry**, **storage + ordering**, **receipts/presence/offline sync** (media and groups if time) | Details on 2 or 3 areas |
| **35 to 45 min** | 5. Trade-offs | **Three biggest scaling challenges**, failures (gateway crash, region issue), alternatives, monitoring | Notes on the diagram |

### The model answer, in short

**Minutes 0 to 5:**

> "I'll clarify, estimate, sketch the design, go deeper where you'd like, then cover scaling challenges and trade-offs. I'll assume 1:1 and groups up to 500, 50 million daily users sending about 40 messages each, multiple devices per user, sent, delivered and read receipts, online and last-seen presence, offline push, and image and video sharing. Delivery to online users should take under half a second, acknowledged messages must never be lost, and order matters within each conversation. Calls, search and big broadcast channels are out of scope. Does that sound right?"

**Minutes 5 to 10:**

> "That's 2 billion messages a day, about 23,000 a second, peaking around 70,000. With groups, each message reaches about five devices on average, so around 350,000 deliveries a second at peak. About 20 million WebSockets at peak, at roughly 70,000 per server, is around 300 gateway servers. Text is about 400 GB a day, around 150 TB a year before replication; media is around 40 TB a day. So: a huge stateful connection tier, a write-heavy append-only message store, fan-out that multiplies traffic, and media that must bypass the chat servers."

**Minutes 10 to 20:** draw the diagram from Part 1 and walk the send flow: client → gateway → chat service (dedup on client message ID, assign per-conversation seq, store) → ACK → Kafka keyed by conversation → delivery workers → registry → recipients' gateways → delivered and read cursors back to the sender; offline → push.

**Minutes 20 to 35:** routing with the Redis registry and heartbeat TTLs; Cassandra partitioned by conversation and bucket with seq from a single writer; receipts as cursors; presence with TTLs, debouncing and subscriptions for open chats; sync from per-device cursors; media via pre-signed URLs and a CDN.

**Minutes 35 to 45:** the three scaling challenges (connections and routing, fan-out, storage and ordering), a gateway crash walkthrough, trade-offs, and what you'd monitor: delivery latency p99, connection counts per gateway, reconnect rate, Kafka lag on deliveries, push success rate, Cassandra write latency.

### What to put on the board (final)

```
┌ Requirements ────────────────────┐ ┌ Numbers ──────────────────────────────┐
│ 1:1 + groups ≤500, multi-device  │ │ 70k msgs/s peak, ~350k deliveries/s   │
│ receipts, presence, push, media  │ │ ~20M sockets → ~300 gateways          │
│ <500 ms, durable, ordered/conv   │ │ ~150 TB/yr text, ~40 TB/day media     │
└──────────────────────────────────┘ └───────────────────────────────────────┘
Client ⇄ WS gateway ─→ Chat svc (dedup clientMsgId, seq per conv) ─→ Cassandra
   ↑         │                 └→ Kafka(key=conv) → delivery workers
   │   Redis registry ←────────────────────────────┘   │ offline → APNs/FCM
   └──── deliver / receipts (cursors) ←─────────────────┘
Presence: Redis TTL + heartbeats    Media: pre-signed S3 → pipeline → CDN
Scaling challenges: 1 connections+routing  2 fan-out  3 storage+ordering
```

### Common mistakes (and the fix)

| Mistake | Fix |
|---|---|
| "Use WebSockets" with **no routing story** | Explain the **connection registry**, how a message finds the recipient's gateway, and what happens on gateway failure |
| Ordering by **timestamps** | **Server-assigned per-conversation sequence**, single writer, client message IDs for dedup |
| One global sequence or global ordering | Order only **within a conversation** |
| Storing receipts **per message per user** | **Cursors** (delivered_seq, read_seq) per member |
| Broadcasting presence to **all contacts** | TTL-based presence, debounce, push only for **open** conversations |
| No **offline** story | Store first, **sync from cursors**, push notifications |
| Media sent **through the chat servers** | **Pre-signed uploads**, CDN, reference in the message |
| Forgetting **multi-device** | Per-device registry entries and cursors |
| Ignoring **fan-out** in estimates | Compute **deliveries/s**, not just messages/s |
| Relational DB with no partitioning plan at this scale | LSM store partitioned by conversation, or sharded SQL by conversation ID, **with reasons** |

### Self-review checklist

Score yourself honestly after a timed run (1 point each).

**Step 1: Clarify (4)**

- [ ] Asked about groups (and size), devices, receipts, presence, media, history
- [ ] Stated scale assumptions (DAU, messages per user)
- [ ] Stated latency, durability and ordering requirements
- [ ] Said what's out of scope (calls, search, channels)

**Step 2: Estimate (5)**

- [ ] Messages/s average and peak
- [ ] **Deliveries/s** including fan-out
- [ ] Concurrent connections → number of gateway servers
- [ ] Storage per day/year, and media volume
- [ ] Conclusions that shape the design

**Step 3: High-level design (5)**

- [ ] WebSocket + REST APIs, with client message IDs and ACKs
- [ ] A clear diagram: gateways, chat service, store, queue, delivery, registry, presence, push, media
- [ ] The full send flow from tap to blue ticks
- [ ] Source of truth named (message store)
- [ ] Gateways hold only sockets (stateless otherwise)

**Step 4: Deep dives (6)**

- [ ] Routing: registry with TTLs, how deliveries reach the right gateway
- [ ] Storage model: partition key, clustering, buckets, and why that database
- [ ] Ordering: per-conversation seq, single writer, dedup
- [ ] Receipts as cursors
- [ ] Presence without flooding (TTL, debounce, subscriptions)
- [ ] Offline sync + push, and media via object storage

**Step 5: Trade-offs (5)**

- [ ] **Three biggest scaling challenges**, each with the solution
- [ ] Gateway crash / reconnect storm walkthrough
- [ ] Large or very active groups
- [ ] At least three "X because Y, cost Z" trade-offs
- [ ] Metrics and alerts named

**Delivery (5)**

- [ ] Finished within 40 minutes
- [ ] Said the plan at the start
- [ ] Checked in with the interviewer
- [ ] Explained reasons, not just names
- [ ] Clean, readable diagram

**Scoring (30 points)**

| Score | Meaning |
|---|---|
| 26 to 30 | Strong. Ready for Week 4's case studies |
| 20 to 25 | Good. Redo the weakest step |
| Below 20 | Re-read Concept 2, then redo the whole run |

### How to practise

1. **Timer on: 45 minutes, blank page, speak out loud.**
2. **Record yourself** (audio is enough).
3. Listen for the **common mistakes** above and for silences or vague phrases.
4. Score with the checklist; write your **three weakest spots**.
5. Fix them by re-reading the matching part, then run again in two days.

### Before/after: how an answer sounds

**Before**

> "It's a chat app, so WebSockets, a database and some caching. It should scale horizontally."

The interviewer will ask, "What are the three hardest scaling problems in this design?"

**After**

> "The three hardest are holding and routing about 20 million persistent connections, which I handle with stateless-except-sockets gateways, a Redis registry with heartbeat TTLs and client backoff with jitter; fan-out, because groups, receipts and presence multiply traffic, which I handle by storing each message once, delivering only to online devices through Kafka-driven workers, keeping receipts as cursors and pushing presence only for open chats; and storing billions of ordered messages a day, which I handle with Cassandra partitioned by conversation and bucket, plus a per-conversation sequence from a single writer and client message IDs for dedup."

### Remember this

- Pace it: **5, 5, 10, 15, 10 minutes**. Say the plan first.
- Estimate **deliveries and connections**, not just messages.
- Go deep on **routing**, **storage + ordering**, and **receipts/presence/offline**.
- Always name the **three biggest scaling challenges**: **connections and routing, fan-out, storage and ordering**.
- Score yourself with the **30-point checklist** and fix the three weakest spots.

### Quick self-check

You're at minute 30 and have covered requirements, estimates, the diagram and routing. The interviewer hasn't asked anything specific. What do you cover in the last 15 minutes?

*(Answer: One more deep dive that matters most, **storage and ordering** (partitioning by conversation, per-conversation seq from a single writer, client message IDs for dedup, receipts as cursors) in about 5 minutes, then at least **5 to 10 minutes on trade-offs**: the **three biggest scaling challenges** and how the design handles each, a **gateway crash / reconnect storm** walkthrough, large groups, and what you'd **monitor**. Mention presence, media and push in a sentence each if there's no time to go deeper.)*

## Day 21 Wrap-up

### Day 21 is complete, and so is Week 3

#### What you did this week

| Day | You learned |
|---|---|
| **15** | Storage engines: B-tree vs LSM, WAL/SSTables/compaction, Bloom filters, block/file/object storage, uploads, formats, tiers |
| **16** | Search and data processing: inverted indexes, Elasticsearch, index sync, batch vs stream, Lambda/Kappa, Flink, pipelines |
| **17** | Observability and deployment: pillars, golden signals, SLOs, tracing, release strategies, Kubernetes, multi-region, DR |
| **18** | Security: AuthN/AuthZ, sessions vs JWTs, OAuth2/OIDC, RBAC/ABAC, mTLS, secrets, encryption, attacks, sensitive data |
| **19** | Java performance: bottlenecks, GC, thread and connection pools, virtual threads, reactive, profiling, pitfalls |
| **20** | Concurrency: races, optimistic vs pessimistic locks, atomics, distributed locks, seat holds, dedup, single writers |
| **21** | A Week 3 cheat sheet and a full chat system mock design |

### Practice for the rest of today (about 45 minutes)

- Run the **chat system** design from a blank page in **35 to 40 minutes**, speaking out loud, covering:
    - 1:1 and group messaging
    - Connection handling (WebSockets) and routing a message to the right server
    - Message storage and ordering
    - Delivery and read receipts
    - Online/offline presence
    - Offline delivery and push notifications
    - Media sharing
- Name the **three biggest scaling challenges** and how your design handles each.
- Score yourself with the **30-point checklist**, and fix your **three weakest spots**.
- Finish your one-page **Week 3 cheat sheet** in your own words.

### Week 3 checklist

- [ ] Can compare B-tree and LSM storage
- [ ] Can explain how search indexes stay in sync with the database
- [ ] Can describe a monitoring and alerting setup for a service
- [ ] Can explain a safe login and token flow
- [ ] Can diagnose a Java service that slows under load
- [ ] Can prevent double booking with two different techniques
- [ ] Chat system mock completed

### You're done with Day 21 when

You can present the chat design in 35 to 40 minutes and name its three biggest scaling challenges.
