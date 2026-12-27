# System Design Study Notes

**Day 30: Final Mocks and Cheat Sheet**

## Syllabus for Day 30: Final Mocks

This is the last day. There's no new theory: today you **perform**. You'll run **two full, timed mock interviews** on problems you haven't designed yet (or found hardest), speaking out loud as if an interviewer were in the room, then build the **one-page cheat sheet** you'll carry into real interviews. This document gives you the plan, two worked model mocks to compare against, the final cheat sheet, and what to do after Day 30.

### Plan

- **Mock 1 (45 min):** pick a design you haven't done yet, or the one you found hardest. Use a timer. Speak out loud as if in a real interview.
- **Break (10 min):** quick self-review of what went well and what didn't.
- **Mock 2 (45 min):** pick a different type of problem (for example, if Mock 1 was data-heavy, pick one that's real-time or transaction-heavy).
- **Final 20 min:** build your one-page cheat sheet covering:
    - The 5-step framework
    - Numbers to remember
    - Pattern to problem map (for example, "double booking → locks/holds", "reliable events → outbox")
    - Your top 10 trade-off statements

### You're done when

You've completed two timed mocks, reviewed them honestly, and written your final one-page cheat sheet.

## Concept 1: How to Run the Final Mocks

### The idea in one line

A mock only helps if it feels like the real thing: **a problem you haven't rehearsed**, a **strict 45-minute timer**, **speaking out loud** the whole time, **no notes**, and an **honest review** afterwards against a checklist. The goal isn't a perfect design; it's practising the **process**: clarify, estimate, draw, go deep, discuss trade-offs, and finish on time.

### Simple example: a driving test rehearsal

Before a driving test, you don't just re-drive the route you know by heart. You ask a friend to sit in the passenger seat, **pick a route you haven't practised**, stay **silent** unless asked, and **mark** every mistake. Afterwards, you go through the list together. That's exactly what today's mocks are.

### Choosing the two problems

| Mock | Choose | Why |
|---|---|---|
| **Mock 1** | A problem you **haven't designed** this month, or your **weakest** one from Week 4 | Tests whether the **framework** works on something new |
| **Mock 2** | A **different shape** of problem from Mock 1 | Exercises different muscles |

#### Problem shapes

| Shape | Examples | Core challenges |
|---|---|---|
| **Data-heavy / analytics** | Metrics and monitoring system, ad click aggregation, logging platform, leaderboard | Ingestion at scale, time-series storage, aggregation, retention |
| **Real-time / interactive** | Online auction, multiplayer game backend, live comments, collaborative editor | Low latency, ordering, push to clients, concurrency |
| **Transaction-heavy** | Payments, stock exchange, hotel booking, inventory | Correctness, idempotency, consistency, contention |
| **Read-heavy content** | URL shortener, news feed, video streaming, search | Caching, CDN, precomputation |
| **Infrastructure** | KV store, rate limiter, scheduler, message queue | Mechanisms, distribution, failure handling |

**This document's worked mocks:** Mock 1 is a **metrics and monitoring system** (data-heavy); Mock 2 is an **online auction** (real-time and transaction-heavy). **Do your own attempt first**, then compare with the worked versions in Concepts 2 and 3.

#### Other good unseen problems

| Problem | Shape |
|---|---|
| Ad click aggregator (real-time counts, dedup, billing accuracy) | Data-heavy |
| Gaming leaderboard (top-K, real-time ranks) | Real-time / data |
| Hotel or Airbnb booking (search + availability + reservations) | Transaction-heavy |
| Collaborative document editor (operational transforms / CRDTs) | Real-time |
| Distributed message queue (like Kafka) | Infrastructure |
| Proximity service ("restaurants near me") | Read-heavy / geospatial |
| Email service (send, receive, search, spam) | Mixed |
| Stock exchange (matching engine, order book) | Transaction-heavy / real-time |

### The rules

| Rule | Why |
|---|---|
| **45-minute timer**, visible | Real interviews are timed; pacing is a skill |
| **Speak out loud** the whole time | Interviews test communication as much as design |
| **Blank page**, no notes, no references | Tests what you actually know |
| **Record yourself** (audio is enough) | You'll hear silences, rambling and vague phrases you didn't notice |
| **Use the 5 steps** explicitly, and say the plan first | Structure keeps you on track |
| **Pretend the interviewer asks follow-ups**: after each step, ask yourself "why?" and "what if it fails?" | Simulates real pressure |
| **Stop at 45 minutes**, wherever you are | Learn where your time actually goes |

### The 45-minute shape (from Day 7, used all month)

| Minutes | Step | Output |
|---|---|---|
| **0 to 5** | 1. Clarify | Functional, non-functional, out of scope |
| **5 to 10** | 2. Estimate | Numbers box + **conclusions** |
| **10 to 20** | 3. High-level design | APIs, diagram, main flows |
| **20 to 35** | 4. Deep dive | 2 or 3 hard parts in detail |
| **35 to 45** | 5. Trade-offs | Key trade-off, failures, scaling, monitoring, summary |

### The 10-minute break: quick self-review

Answer these **in writing**, briefly, straight after Mock 1:

| Question | What it reveals |
|---|---|
| Where did my time actually go? (compare with the plan) | Pacing problems |
| Did I state assumptions and numbers, and **draw conclusions** from them? | Estimation habits |
| Was there a moment I **went silent** or said "it depends" without finishing the sentence? | Communication |
| Which component did I **name without explaining** (hand-waving, Day 14)? | Depth gaps |
| Did I name the **key trade-off** and the **top failure scenarios**? | Senior-level signals |
| One thing to do **differently** in Mock 2 | Immediate improvement |

### Scoring a mock (30 points, 5 per area)

| Area | 5 points means... |
|---|---|
| **Clarify** | Asked the questions that change the design; stated assumptions, scope and non-functional requirements |
| **Estimate** | Correct orders of magnitude; conclusions that shaped the design |
| **High-level design** | Clear APIs and diagram; main flows walked through; source of truth named |
| **Deep dive** | Two or three hard parts explained mechanically (not just named), with alternatives |
| **Trade-offs** | Key trade-off stated with a choice; failures; what breaks at 10×; monitoring |
| **Delivery** | On time; plan stated; thought aloud; checked in; summarised at the end |

| Total | Meaning |
|---|---|
| **26 to 30** | Interview-ready for this kind of problem |
| **20 to 25** | Good; fix the two weakest areas and redo next week |
| **Below 20** | Re-read the related days, then redo the problem from scratch in a few days |

### Before/after: how a mock opening sounds

**Before**

> "OK, so... I think we need a load balancer, some servers, and a database. Let me draw that."

**After**

> "Let me make sure I understand the problem, then I'll estimate the scale, sketch the high-level design, go deeper into the two or three hardest parts, and finish with trade-offs and failure handling. First, a few questions..."

### Remember this

- Pick **unseen** problems of **different shapes** for the two mocks.
- **45 minutes, out loud, blank page, recorded**, using the **5 steps**.
- Use the **break** to write a quick, honest self-review and pick **one** change for Mock 2.
- Score with the **30-point rubric**; aim for **26+** before real interviews.

### Quick self-check

You finish Mock 1 and realise you spent 18 minutes on requirements and estimates and never reached trade-offs. What do you change in Mock 2?

*(Answer: Keep clarifying to **about 5 minutes** (ask only the questions that **change the design**, then **state assumptions** and move on) and estimates to **about 5 minutes** (round numbers, quick arithmetic, and **conclusions**, not precision). Say the **plan** at the start and **check the clock** at each step boundary: if you're behind at minute 20, compress the deep dive to the **one** most important part, and **always** reserve the last **8 to 10 minutes** for trade-offs, failures and a summary, because those are the strongest senior signals.)*

## Concept 2: Worked Mock 1, a Metrics and Monitoring System (Data-Heavy)

### The idea in one line

Design a system like **Prometheus + Grafana** or **Datadog**: thousands of services send **metrics** (numbers over time, Day 17); the system **ingests** millions of data points per second, **stores** them efficiently as **time series**, answers **queries** for dashboards quickly, and fires **alerts**. The heart of the problem is **write-heavy time-series storage**, **downsampling and retention**, and **cardinality**.

**Do your own 45-minute attempt before reading on.** Then compare.

### Simple example: weather stations

A country has **10,000 weather stations**, each recording temperature, wind and rain **every 10 seconds**. A central office must store all the readings, draw charts ("temperature in Leeds this week"), and raise warnings ("wind above 70 mph"). Old readings are kept in less detail: last week every 10 seconds, last year as **hourly averages**, ten years ago as **daily summaries**.

### Step 1: Clarify (0 to 5 minutes)

> "Is this for our own infrastructure, or a multi-tenant SaaS? I'll assume an internal platform for a large company. Metrics are numeric time series with labels, like Prometheus. Do we need logs and traces too? I'll keep those out of scope. Is it push or pull? I'll support both. Alerts are in scope. How long do we keep data? I'll assume raw for 15 days, downsampled for a year."

| Functional | Non-functional |
|---|---|
| Ingest metrics: name, labels, timestamp, value | **Write-heavy**: millions of points per second |
| Query: range queries, aggregations (sum, rate, percentiles) by labels | **Dashboard queries** in < 1 to 2 s, even over days of data |
| Dashboards | **Alerting** latency < 1 minute |
| Alert rules with notifications | **Highly available** ingestion (monitoring must work during outages) |
| Retention: raw 15 days, downsampled 1 year | Cost-efficient storage; **eventual consistency** is fine |

**Out of scope:** logs, traces, anomaly-detection ML.

### Step 2: Estimate (5 to 10 minutes)

| Item | Estimate |
|---|---|
| Hosts/containers | **100,000** |
| Time series per host | **~1,000** (CPU, memory, request counts by route, etc.) → **100 million active series** |
| Scrape/send interval | **10 s** |
| Ingestion rate | 100M ÷ 10 = **10 million points/s** |
| Point size | Raw 16 bytes (timestamp + value) → **~1.5 bytes** with Gorilla-style compression (Facebook's published technique) |
| Storage per day (raw) | 10M × 86,400 × 1.5 B ≈ **1.3 TB/day** → 15 days ≈ **~20 TB** (× replication) |
| Downsampled | 1-minute and 1-hour rollups: a small fraction of raw |
| Queries | Thousands of dashboards refreshing every 30 s + alert rules every 30 to 60 s → **~10,000s of queries/s**, many over the same recent data |

> "So: writes dominate, at ten million points a second. Compression makes raw storage manageable, around 20 TB for 15 days. The real risks are **cardinality**, the number of distinct series, which drives memory and index size, and **expensive queries** over long ranges, which need downsampling."

### Step 3: High-level design (10 to 20 minutes)

```
Services ──(push: OTLP / remote-write)──┐
Exporters ←─(pull: scrapers)────────────┤
                                        ▼
                         [ Ingestion gateways ] (validate, rate-limit per tenant,
                                        │         drop high-cardinality labels)
                                        ▼
                         [ Kafka "metrics" ] (partition by series hash) ← buffer
                                        ▼
                         [ Ingesters ] in-memory head block per series (last ~2 h),
                                        │   WAL for crash safety, compress (Gorilla)
                                        ▼  flush 2-hour blocks
                         [ Long-term storage: object store (S3) blocks + index ]
                                        │
               [ Compactor / Downsampler ] → 1 min, 1 h rollups; retention deletes
                                        │
[ Query service ] ← dashboards (Grafana), API  ── reads head (ingesters) + blocks
        │            query cache, results cache per time range
[ Alerting / rule evaluator ] → evaluates rules every 30 s → [ Alertmanager ] → pager,
                                                              Slack (dedup, grouping)
```

> "This mirrors open-source designs like Thanos, Cortex/Mimir and VictoriaMetrics: recent data in memory on ingesters, older data as compressed blocks in object storage, and a query layer that merges both."

### Step 4: Deep dives (20 to 35 minutes)

#### 4.1 Time-series data model and storage

```
series = metric name + sorted labels, e.g.
  http_requests_total{service="checkout", route="/pay", status="500", pod="checkout-7f"}
series_id = hash(name + labels)
samples = [(t1, v1), (t2, v2), ...]  stored per series, in time order
```

| Technique | Why |
|---|---|
| **Append-only, time-ordered writes** | Perfect for an LSM-style or block-based store (Day 15) |
| **Gorilla compression**: delta-of-delta timestamps, XOR of consecutive float values | Regular intervals and slowly changing values compress to **~1.3 to 1.5 bytes per point** |
| **Blocks by time** (e.g. 2 hours), each with its own **inverted index** label → series IDs | Queries touch only blocks in the time range; old blocks are immutable |
| **Inverted index on labels** (Day 16) | "All series where `service="checkout"` and `status="500"`" = intersect posting lists |
| **Object storage for blocks** | Cheap, durable long-term storage; ingesters keep only recent data in memory |

#### 4.2 Cardinality: the number-one risk

```
A developer adds label userId to http_requests_total.
10 million users × 20 routes × 5 status codes = 1 billion new series → ingesters run out
of memory, the index explodes, queries slow to a crawl. (Day 17's warning.)
```

| Defence | Detail |
|---|---|
| **Per-tenant/per-metric series limits** at ingestion | Reject or drop beyond a cap, with clear errors |
| **Label allow/deny lists** | Strip known high-cardinality labels (user IDs, request IDs, raw URLs) |
| **Cardinality dashboards** | Show top metrics by series count; alert on sudden growth |
| **Guidance** | Use logs/traces for per-user detail; use metrics for aggregates |

#### 4.3 Downsampling and retention

| Tier | Resolution | Kept for | Used by |
|---|---|---|---|
| Raw | 10 s | 15 days | Incident debugging, recent dashboards |
| 1-minute rollups (min, max, sum, count per series) | 1 min | 90 days | Week/month dashboards |
| 1-hour rollups | 1 h | 1 to 2 years | Capacity planning, trends |

The **query layer chooses the resolution** automatically from the time range ("last 6 months" reads hourly rollups), so long-range queries stay fast. Keep **sum and count** (not just averages) so rollups can be combined correctly; percentiles need **histogram buckets** (Day 17), which can be summed across series and time.

#### 4.4 Queries and alerting

| Concern | Approach |
|---|---|
| **Fan-out queries** across ingesters and blocks | Query service splits by time and shard, runs in parallel, merges |
| **Repeated dashboard queries** | **Results cache** keyed by query + aligned time range; only fetch the newest interval |
| **Expensive queries** | Limits on series touched and time range; query timeouts; per-tenant query quotas |
| **Alert evaluation** | Rule evaluators run every 30 to 60 s against recent data (mostly ingesters' memory) |
| **Alert delivery** | Alertmanager-style **grouping, deduplication, silencing, routing**, so one outage doesn't send 10,000 pages |
| **SLO burn-rate alerts** | Built on the same rules (Day 17) |
| **Monitoring the monitor** | A separate, small "watchdog" alert that fires if the alerting pipeline stops (dead man's switch) |

### Step 5: Trade-offs, failures, summary (35 to 45 minutes)

**Key trade-off: resolution and retention vs cost.**

> "Keeping every 10-second point forever would be simplest to query but costly in storage and slow for long-range queries; aggressive downsampling is cheap and fast but loses detail for old incidents. I keep raw data for 15 days, when most debugging happens, then 1-minute and 1-hour rollups that preserve sum, count, min, max and histogram buckets so they can still be combined correctly."

**Second trade-off: availability vs completeness during ingestion.** Monitoring must keep working during incidents, so ingestion favours **availability**: accept writes even if some ingesters are down (replicate each series to 2 or 3 ingesters, Kafka buffer), and tolerate small gaps rather than blocking producers.

| Failure | Handling |
|---|---|
| Ingester crash | WAL replay; series replicated to other ingesters; Kafka retains data to rebuild |
| Ingestion spike (incident causes metric storms) | Kafka buffer, per-tenant rate limits, shed low-priority metrics |
| Cardinality explosion | Series limits per tenant/metric, alerts on growth |
| Object store slow | Recent queries served from ingesters; caches for blocks |
| Alerting pipeline down | Dead man's switch alert from an independent system |

| What breaks at 10× | Fix |
|---|---|
| Ingester memory (1B series) | More ingesters, stricter cardinality limits, shorter in-memory head |
| Query fan-out | Pre-aggregated recording rules, more query shards, caching |

**Summary:**

> "Metrics flow through gateways that enforce limits, into Kafka, then ingesters that hold two hours in memory with a WAL and Gorilla compression, flushing blocks with label indexes to object storage, where a compactor builds rollups and enforces retention. Queries pick the right resolution, fan out in parallel and use result caches; rule evaluators feed a grouping, deduplicating alert manager, watched by a dead man's switch. The main risks are cardinality and expensive long-range queries, handled by limits and downsampling."

### Compare your attempt

Did you...

- [ ] Estimate **points per second** and **series count**
- [ ] Mention **compression** (Gorilla) and **time-based blocks**
- [ ] Explain the **label index** (inverted index)
- [ ] Treat **cardinality** as a first-class risk
- [ ] Design **downsampling + retention** with correct aggregates
- [ ] Cover **alert grouping/dedup** and **monitoring the monitor**
- [ ] State the **key trade-off** and a choice

### Remember this

- **Write-heavy time series**: append-only, **Gorilla compression (~1.5 B/point)**, **time blocks** with **label inverted indexes**, recent data in memory, old in **object storage**.
- **Cardinality** is the top risk: limits, label rules, dashboards.
- **Downsampling + retention** tiers; keep **sum/count/min/max/histograms** for correct rollups.
- Queries: parallel fan-out, **resolution by range**, results cache, query limits.
- Alerts: periodic rules, **grouping/dedup/silencing**, **dead man's switch**.

### Quick self-check

Why must rollups store sum and count (and histogram buckets) rather than just the average?

*(Answer: **Averages can't be combined correctly**: the average of two hourly averages is wrong if the hours had different numbers of samples, and averaging across many series ignores their weights. With **sum and count** you can compute a correct average at **any** level (sum of sums ÷ sum of counts), across time **and** across series. **Percentiles** can't be averaged at all; storing **histogram bucket counts** lets you add buckets across series and time and then compute p95/p99 from the combined histogram (Day 17).)*

## Concept 3: Worked Mock 2, an Online Auction (Real-Time and Transaction-Heavy)

### The idea in one line

Design an **online auction** like eBay: sellers list items with an end time; bidders place bids; everyone watching sees the **current highest bid update live**; at the end, the **highest valid bid wins**, exactly once, and payment follows. The hard parts are **correct bid ordering under concurrency** (many bids in the final seconds), **real-time fan-out** to watchers, **ending the auction precisely**, and **fairness** (no lost or late-accepted bids).

**Do your own 45-minute attempt before reading on.** Then compare.

### Simple example: a live auction room

An auctioneer stands at the front. Bidders raise paddles; the auctioneer announces "**£120 from the lady at the back!**" Everyone in the room hears the new price instantly. Two paddles raised at the same moment: the auctioneer picks **one** clearly, so there's never confusion about the current price. When the hammer falls, **no more bids** count, and the winner pays at the desk.

The online version needs a **single, fair auctioneer per item** (ordering), a **loudspeaker** to every watcher (real-time push), and a **hammer that falls at exactly the right time** (precise ending).

### Step 1: Clarify (0 to 5 minutes)

> "I'll assume English auctions: ascending bids, highest wins, with a fixed end time. Do we support **proxy bidding**, where users set a maximum and the system bids for them in increments? I'll include it, since eBay does. Is there **anti-sniping**, extending the end time when a bid arrives in the last minute? I'll make it configurable. Payments happen after the auction. Search and listing creation are in scope but light."

| Functional | Non-functional |
|---|---|
| Create listings (start price, increment, end time, reserve price) | **Correct ordering**: the winning bid must truly be the highest valid bid received before the end |
| Place bids; **proxy (max) bids** | **No lost bids**; a bid accepted by the system is durable |
| **Live updates** of current price and bid count to watchers | **Low latency**: bid response < 200 ms; live updates < 1 s |
| Auction **ends at its end time** (optionally extended by anti-sniping) | **Highly available**, especially near popular auctions' ends |
| Winner determination, notification, **payment** | **Scales** to hot auctions with thousands of bids in the final seconds |
| Search and browse listings | **Auditable** bid history |

### Step 2: Estimate (5 to 10 minutes)

| Item | Estimate |
|---|---|
| Active auctions | **50 million** |
| Bids per day | **20 million** → ~**230/s** average |
| **Final-minute spikes** | A popular auction can get **hundreds to thousands of bids** in its last 30 s; overall peaks ~**5,000 bids/s** |
| Watchers | ~**10 million** concurrent users viewing items; a hot item can have **100,000** watchers |
| Live update fan-out | Each bid on a hot item → 100k pushes; throttled to ~1 update/s per item per viewer |
| Auctions ending per second | 50M auctions over ~7 days ≈ **~80 endings/s**, with clustering at popular end times |
| Bid storage | 20M × ~200 B = **4 GB/day**: small |

> "Bids are modest in total, but **concentrated** on a few hot items in their final seconds: that's a contention and ordering problem per item. Watchers are far more numerous than bidders, so live updates are a fan-out problem, like chat (Day 21). Auction endings must be precise and exactly-once, which is a scheduling problem (Day 29)."

### Step 3: High-level design (10 to 20 minutes)

```
Bidders/watchers ──HTTPS──→ API gateway ──→ [ Bid Service ]
        │                                     │ route by auction_id → owning partition
        │                                     ▼
        │                       [ Auction engine: single writer per auction ]
        │                         (Kafka partition by auction_id, or an in-memory
        │                          actor per auction with durable log)
        │                         validates bid vs current state, proxy logic,
        │                         assigns sequence, persists, emits BidAccepted
        │                                     │
        │                     ┌───────────────┼──────────────────────┐
        │                     ▼               ▼                      ▼
        │               Bids DB +        Kafka "auction-events"   Auction state cache
        │               auction state      │                      (Redis: price, leader)
        │               (PostgreSQL by     ▼
        │               auction_id)    [ Live update service ] ── WebSocket/SSE ──→ watchers
        │                              (fan-out, throttled per item)
        ▼
[ Listing/Search Service ] (Elasticsearch, derived index)   [ Scheduler: auction endings ]
[ Notifications ]   [ Payment Service (Day 24) ]   [ Fraud / shill-bid detection ]
```

#### Bid flow

```
1. User bids £120 on auction A (Idempotency-Key)
2. Bid Service → append to the auction's partition (key = A)
3. Auction engine (the ONLY writer for A) processes bids IN ORDER:
     auction still open? bid ≥ current price + increment? bidder not the seller?
     apply proxy bidding rules → new price, new leader
     persist: INSERT bid (seq), UPDATE auction SET price, leader, version
       WHERE auction_id = A AND version = :v    (conditional, defence in depth)
4. Respond "accepted, you're the highest bidder at £120" (or "outbid by a proxy bid")
5. Emit BidAccepted → live updates to watchers, outbid notification to the previous leader
```

### Step 4: Deep dives (20 to 35 minutes)

#### 4.1 Ordering and concurrency on hot auctions

| Option | How | Verdict |
|---|---|---|
| **Optimistic locking** on the auction row | Read version, update if unchanged | **Retry storms** in the final seconds (Day 20) |
| **Pessimistic** **`FOR UPDATE`** on the auction row | Bids queue on the row lock | Works for moderate load; lock queues and pool exhaustion on hot items |
| **Atomic conditional update** (`SET price = :bid WHERE price + increment <= :bid AND ends_at > now()`) | One statement decides | Simple and correct for plain bids; proxy logic is harder in one statement |
| **Single writer per auction** (partition by auction_id, Day 20 Concept 7) | All bids for A processed **in order** by one consumer | **Chosen**: no contention, strict fair ordering, easy proxy logic, batchable |

> "Each auction is owned by exactly one engine partition, so its bids are serialised in arrival order. That's fair, contention-free and makes proxy bidding easy. Different auctions run in parallel across partitions. The database write is still conditional on the version as defence in depth."

**Latency of the single writer:** the bid is acknowledged after it's processed and persisted (synchronous request/response over the partition, or a short wait for the result), typically tens of milliseconds.

#### 4.2 Proxy bidding

```
Current: price £100, leader Asha with max £150, increment £5
Ben bids max £130 →  engine: Asha's max (150) > Ben's (130)
                     → price = 130 + 5 = £135, leader stays Asha, Ben told "outbid"
Chen bids max £200 → price = 150 + 5 = £155, leader Chen
```

| Detail | Why |
|---|---|
| **Store each bidder's max privately** | Only the visible price is public |
| **Ties**: equal maxima → the **earlier** bid wins | Needs strict ordering: another reason for a single writer |
| **All proxy steps happen inside the engine** | One atomic decision per incoming bid |

#### 4.3 Ending auctions precisely (and anti-sniping)

| Concern | Approach |
|---|---|
| **The end time is the cut-off** | The engine **rejects** bids whose **server receive time** is after `ends_at` (use the engine's clock, not the client's) |
| **Closing exactly once** | A scheduler (Day 29) fires `CloseAuction(A)` at `ends_at`; the close is a message **into the same partition**, so it's ordered after every bid received before it; the engine marks the auction CLOSED (conditional transition, idempotent if delivered twice) |
| **Anti-sniping** (optional) | If a bid arrives in the last N minutes, extend `ends_at` by N minutes; the scheduler's close message checks the **current** `ends_at` and reschedules if it moved |
| **After close** | Emit `AuctionWon` → notify winner and seller → payment flow (Day 24) with an idempotency key per auction; if unpaid, offer to the second-highest bidder per policy |
| **Clock** | One authoritative clock per partition; NTP slewing; never trust client time (Day 10) |

#### 4.4 Real-time updates to watchers

| Technique | Detail |
|---|---|
| **WebSocket or SSE** connections to a live update tier (Day 21's gateway pattern) | Watchers subscribe to `auction:A` |
| **Pub/sub fan-out** (Kafka → update service → per-gateway topics/Redis pub/sub) | One event per bid, fanned out to all gateways with watchers of A |
| **Throttle and coalesce** | Send at most ~1 to 2 updates per second per auction per viewer, always the **latest** price (intermediate prices can be skipped) |
| **Clients reconcile** | On reconnect, fetch current state from the auction state cache |
| **The bid response is authoritative** for the bidder | Live updates are for watchers; a bidder never relies on a pushed message to know their own result |
| **Countdown** | Clients show a countdown from the server's `ends_at` (refreshed if extended), with a server-time offset |

### Step 5: Trade-offs, failures, summary (35 to 45 minutes)

**Key trade-off: strict fairness and correctness vs latency and throughput on hot auctions.**

> "I chose a single writer per auction: bids are processed strictly in arrival order, so the highest valid bid before the cut-off always wins, ties go to the earlier bid, and proxy logic is simple. The cost is that one auction's throughput is limited to one consumer, and bids wait in that partition's queue in the final seconds, adding some milliseconds. That's the right trade for an auction, where fairness and an indisputable winner matter more than raw throughput. Live updates are the opposite: eventually consistent, throttled and coalesced, because watchers only need the latest price within a second."

| Failure | Handling |
|---|---|
| Engine node crashes | Partition reassigned; state rebuilt from the DB/log; in-flight bids redelivered and deduplicated by idempotency key |
| Bid accepted but response lost | Client retries with the same idempotency key → same result |
| Close message delayed | Bids after `ends_at` are rejected by the engine's clock regardless; close processed when it arrives |
| Live update tier overloaded | Coalesce harder; watchers fall back to polling the state cache |
| Hot auction partition | It's one auction per key; if extreme, the partition holds few other auctions (rebalance) |
| Shill bidding / fraud | Detection on bid patterns; account verification; seller-bidder relationship checks |

**Summary:**

> "Bids are routed by auction ID to a single-writer engine that processes them in order, applies proxy bidding, persists bids and the auction state conditionally, and emits events. Watchers get throttled, coalesced live updates over WebSockets. Auctions close via a scheduled message delivered into the same partition, so it's ordered after every earlier bid, with optional anti-sniping extensions; the winner pays through an idempotent payment flow. Fairness and correctness come from per-auction ordering; scale comes from partitioning across auctions and from the separate, eventually consistent update fan-out."

### Compare your attempt

Did you...

- [ ] Spot that load concentrates on **hot auctions in their final seconds**
- [ ] Choose a **concurrency strategy** with reasons (single writer, or atomic update)
- [ ] Handle **proxy bidding** and **ties**
- [ ] End auctions **precisely and exactly once** (server clock, close ordered after bids)
- [ ] Separate **authoritative bid results** from **eventually consistent live updates**
- [ ] Use **idempotency keys** for bids and payment
- [ ] State the **key trade-off** and a choice

### Remember this

- Load concentrates on **hot auctions near their end**: a **per-item contention and ordering** problem.
- **Single writer per auction** (partition by auction_id) gives **strict fair ordering**, easy **proxy bidding** and **tie-breaking**; conditional DB writes as defence in depth.
- **End precisely:** reject bids after `ends_at` by the **engine's clock**; **close message into the same partition**; optional **anti-sniping** extension; idempotent close.
- **Live updates:** WebSocket/SSE fan-out, **throttled and coalesced**, eventually consistent; the **bid response** is authoritative.
- **Payment** after close with idempotency (Day 24).
- **Key trade-off:** fairness/correctness (single writer) vs per-auction throughput/latency.

### Quick self-check

Two bidders submit £200 at almost the same moment, 50 ms before the auction ends. One request reaches the engine 10 ms after `ends_at` because of a slow network. Who wins, and why is that the fair outcome?

*(Answer: The bid that reached the engine **before** `ends_at` is accepted and processed first in the partition's order; with equal amounts, **the earlier bid wins** under the tie rule. The other bid arrived **after** the cut-off by the **engine's authoritative clock**, so it's **rejected** as "auction ended," even though the user clicked in time. That's fair because the system applies **one clock and one order** for everyone, rather than trusting client timestamps (which can be wrong or manipulated, Day 10). Anti-sniping extensions reduce how often this edge case matters, and clear messaging ("bids must be received before the end time") sets expectations.)*

## Concept 4: The Final One-Page Cheat Sheet

### The idea in one line

Your final cheat sheet is the **smallest set of things you must recall instantly** in any design interview: the **5-step framework**, the **numbers** that make estimates quick, a **pattern-to-problem map** that tells you which tool fits which requirement, and your **top 10 trade-off statements**, phrased the way you'll say them. Write your own version in your own words; this one is a model to compare against.

### Simple example: a pilot's checklist

Experienced pilots still use a **one-page checklist** before take-off. Not because they don't know how to fly, but because under pressure, a short list makes sure **nothing important is forgotten**. Your cheat sheet is the pre-flight checklist for a 45-minute interview.

### Part 1: The 5-step framework

| Step | Minutes | Do | Say |
|---|---|---|---|
| **1. Clarify** | 0 to 5 | Functional + non-functional requirements, scale, out of scope | "Let me confirm what we're building and how big it is..." |
| **2. Estimate** | 5 to 10 | Requests/s (avg, peak), storage, bandwidth, key ratios, **conclusions** | "...so it's read-heavy and the cache will do most of the work" |
| **3. High-level design** | 10 to 20 | APIs, diagram, main flows, **source of truth** | "Let me walk a request through the system" |
| **4. Deep dive** | 20 to 35 | 2 or 3 hard parts, mechanically, with alternatives | "The hardest part here is X; here's how it works" |
| **5. Trade-offs** | 35 to 45 | Key trade-off + choice, failures, 10× growth, monitoring, **summary** | "I chose X because Y; it costs Z; I'd switch if W" |

**Habits:** say the plan first; check in after each step; think aloud; reasons before names; protect the last 8 to 10 minutes.

### Part 2: Numbers to remember

#### Time and latency (rough orders of magnitude)

| Operation | Time |
|---|---|
| L1 cache / RAM reference | ~1 ns / ~100 ns |
| Read 1 MB sequentially from RAM | ~10 to 50 µs |
| SSD random read | ~100 µs |
| Round trip within a data centre | ~0.5 ms |
| Read 1 MB sequentially from SSD | ~1 ms |
| Redis GET (same zone) | ~0.2 to 1 ms |
| Disk seek (HDD) | ~10 ms |
| Round trip Europe ↔ US | ~70 to 150 ms |

#### Throughput rules of thumb

| Item | Rough capacity |
|---|---|
| 1 day | **~100,000 s** (86,400): requests/day ÷ 100,000 ≈ requests/s |
| Peak | **2 to 3×** average (10× for spiky events) |
| Single Redis node | ~**100,000+** simple ops/s |
| Single PostgreSQL/MySQL primary | ~**thousands to ~10,000+** simple writes/s (hardware dependent) |
| Kafka partition | ~**10 MB/s** or thousands of messages/s each (scale with partitions) |
| WebSocket connections per server | ~**50,000 to 100,000+** |
| Healthy DB connections | **(cores × 2) + disks** in total |

#### Availability, sizes, storage

| Number | Meaning |
|---|---|
| **99.9% / 99.99% / 99.999%** | ~**43 min / 4.3 min / 26 s** downtime per month |
| **R + W > N** | Quorum overlap (N = 3 → W = 2, R = 2) |
| **3 or 5** | Raft/etcd/ZooKeeper cluster sizes |
| **~10 bits/item ≈ 1%** | Bloom filter false positives |
| **4,096 per ms per worker** | Snowflake sequence (41 b time, 10 b worker, 12 b sequence) |
| **11 nines** | S3 durability |
| **5 to 15 min** | Access token lifetime |
| **2 to 6 s** | Video segment length (HLS/DASH) |
| **~1 s** | Elasticsearch refresh (near-real-time) |
| **1 KB × 1 billion = 1 TB** | Quick storage maths |
| Text post ~1 KB, image ~200 to 500 KB, minute of HD video ~10 to 50 MB | Payload sizes |

### Part 3: Pattern-to-problem map

| When you hear... | Reach for... | Day |
|---|---|---|
| "Read-heavy, same data again and again" | **Cache-aside**, CDN, read replicas | 5, 6 |
| "Write-heavy, append-only events/time series" | **LSM store** (Cassandra), Kafka, time-based partitions | 8, 15 |
| "Reliable events after a DB write" | **Transactional outbox** / CDC | 9 |
| "Several services must all succeed or roll back" | **Saga** with compensations (not 2PC) | 11 |
| "Retries / lost responses / double clicks" | **Idempotency keys**, dedup tables | 11 |
| "Double booking / overselling" | **Atomic conditional updates**, holds with expiry, unique constraints | 20, 28 |
| "Hot item, thousands of writers" | **Single writer per key** (partitioned queue), Redis gate, sharded counters | 20, 28 |
| "Low contention edits" | **Optimistic locking** (`@Version`, ETags) | 20 |
| "Money, balances" | **Double-entry ledger**, consistency over availability | 24 |
| "Full-text search" | **Inverted index** (Elasticsearch), synced by CDC, never source of truth | 16 |
| "Autocomplete" | **Trie with top-K per node**, cached prefixes | 27 |
| "Nearby X" | **Geohash / S2 / H3**, Redis GEO, shard by region | 23 |
| "Feed from people I follow" | **Fan-out hybrid** (push normal, pull celebrities) | 22 |
| "Live updates to users" | **WebSockets / SSE**, connection registry, pub/sub fan-out | 21 |
| "Large files / media" | **Object storage**, pre-signed + multipart, CDN | 15, 25 |
| "Spike at a known time" | **Waiting room**, pre-warm, admission tokens | 28 |
| "Protect a service from overload" | **Rate limiting, circuit breaker, bulkhead, load shedding** | 13 |
| "Unique IDs at scale" | **Snowflake** / UUIDv7 | 26 |
| "Highly available KV with tunable consistency" | **Dynamo-style quorums**, vector clocks, anti-entropy | 10, 26 |
| "Leader / single active process" | **Raft-based election** (etcd), leases + **fencing tokens** | 10 |
| "Real-time aggregation / trending" | **Stream processing** (Flink), windows, watermarks | 16 |
| "Run jobs on schedule" | **Index by next run, SKIP LOCKED claims, leases, at-least-once + idempotent** | 29 |
| "Find slow requests across services" | **Distributed tracing**, golden signals, SLO burn alerts | 17 |
| "Login for web/mobile/services" | **OIDC + PKCE**, short JWTs + refresh tokens, mTLS + client credentials | 18 |
| "Zero-downtime schema change" | **Expand and contract** | 17 |

### Part 4: My top 10 trade-off statements

Each one follows the pattern: **"I chose X because Y; it costs Z; I'd switch to W if..."**

1. **Consistency vs availability:** "For balances and inventory I choose consistency: a single home per record and fail closed, because a wrong balance costs more than a 'please retry.' For feeds, likes and presence I choose availability and eventual consistency, because a few seconds of staleness is invisible."
2. **Push vs pull (fan-out):** "I push to precompute reads for normal users and pull for celebrities: push breaks on huge fan-out, pull breaks on read latency, so the hybrid keeps both paths bounded."
3. **SQL vs NoSQL:** "I default to PostgreSQL for transactional, relational data with constraints; I'd move a specific workload to Cassandra or DynamoDB when it's write-heavy, key-based and outgrows a sharded relational setup."
4. **Sync vs async:** "Calls on the user's critical path are synchronous with timeouts; everything that reacts to an event is asynchronous via Kafka, because it decouples failures and absorbs spikes, at the cost of eventual consistency."
5. **Cache freshness vs load:** "I cache with TTLs plus event-driven invalidation; it costs occasional staleness, which I accept everywhere except money and stock, which always read the source of truth."
6. **At-least-once vs at-most-once:** "I choose at-least-once and make handlers idempotent, because losing a job or event is worse than running it twice; exactly-once across systems isn't realistic."
7. **Optimistic vs pessimistic vs single writer:** "Optimistic for low contention, atomic or pessimistic updates for moderate, a single writer per key for hot items: each breaks in the next regime up."
8. **Monolith vs microservices:** "For a small team I start with a modular monolith with enforced boundaries; I split services where there's a concrete reason, like independent scaling, compliance isolation or many teams."
9. **Cost vs latency (CDN/tiering):** "I push popular content close to users and pull the long tail on demand, and tier old data to cold storage, so I pay for speed where it serves the most requests."
10. **Freshness vs cost of real-time:** "I build most derived data in batch and add a small streaming layer only where freshness really matters, like trending, because real-time everywhere multiplies cost and risk."

**Plus one sentence for every design:** "The ledger / database is the source of truth; caches, indexes and read models are derived and rebuildable."

### Remember this

- The cheat sheet = **framework + numbers + pattern map + top 10 trade-offs**.
- Write it **in your own words**, on **one page**, and read it before every interview.
- Every trade-off statement: **"X because Y; costs Z; switch to W if..."**

### Quick self-check

Without looking, give the pattern you'd reach for when you hear: "double booking," "reliable events after a DB write," "a celebrity posts," "thousands of buyers on one item," and "retries after a timeout."

*(Answer: **Double booking** → atomic conditional updates / holds with expiry / unique constraints (Day 20, 28). **Reliable events after a DB write** → transactional outbox or CDC (Day 9). **A celebrity posts** → fan-out hybrid: don't push, pull celebrity posts at read time (Day 22). **Thousands of buyers on one item** → single writer per key, Redis atomic gate, pre-allocated tokens or sharded counters, plus a waiting room (Day 20, 28). **Retries after a timeout** → idempotency keys, same key on every retry, dedup tables, and reconciliation for unknown outcomes (Day 11, 24).)*

## Concept 5: After Day 30, Keeping It Sharp and Bringing Your Own Experience

### The idea in one line

Finishing the plan isn't the end of preparation. The next week is about **repeating your weakest designs**, practising **out loud with real people** (a different skill from designing on paper), and preparing **3 to 4 stories from your own production experience** that make your answers sound like someone who has **built and run** systems, not just read about them. With 11 years of experience, those stories are your biggest advantage.

### Simple example: after the driving lessons

Passing your last driving lesson doesn't make you test-ready. You practise the **manoeuvres you're weakest at**, drive with **someone new in the passenger seat** who asks questions, and remember **real situations** you've handled ("the time the car skidded on ice") so you stay calm when something unexpected happens.

### 1. Repeat your weakest two designs

| Step | Detail |
|---|---|
| **Pick two** | From your mock scores and Week 4 self-reviews: the lowest scores, or the ones where you felt least sure |
| **Wait 2 to 3 days** | So you're recalling, not repeating from memory |
| **Redo from a blank page**, 45 minutes, out loud, recorded | Same rules as today |
| **Score again** with the 30-point rubric | Aim for **26+** |
| **Fix the specific gaps** | Re-read the matching day; rewrite vague sentences as specific ones (Day 14's hand-wave table) |

### 2. Mock interviews with people

Explaining to a person who **interrupts, disagrees and changes requirements** is different from talking to yourself.

| Practice | How |
|---|---|
| **2 to 3 mocks** with a friend or colleague | Ideally someone who has interviewed candidates |
| **Give them a prompt list** | "Ask 'why?' often, add a requirement at minute 20, ask what happens if X fails" |
| **Peer platforms** | Interview practice sites with peer or paid mock interviewers |
| **Swap roles** | Interviewing someone else shows you what good and weak answers sound like |
| **Ask for blunt feedback** | On structure, clarity, depth, handling pushback, time management |

#### Handling interviewer pushback

| Situation | Good response |
|---|---|
| "Why not just use X?" | Compare honestly: "X would work for A; I chose Y because of B; if C mattered more, X would be better." |
| New requirement mid-design | "Let me see what that changes": adjust the affected part, don't restart |
| You don't know something | "I haven't used that directly; here's how I'd reason about it..." Never bluff |
| They steer you elsewhere | Follow: they're telling you what they want to evaluate |
| You realise a mistake | Say so and fix it: "Actually, that would double-count; let me use an idempotency key here" |

### 3. Prepare 3 to 4 stories from your own experience

Interviewers love designs grounded in **reality**. Prepare short stories you can **weave into** design discussions ("We hit exactly this problem when...").

#### Story types to prepare

| Story | Example themes |
|---|---|
| **A migration** | Monolith to services, on-prem to cloud, database migration with zero downtime (expand and contract, Day 17), moving to Kafka |
| **A scaling issue** | A service that collapsed under load and how you found and fixed the bottleneck (Day 19: pools, GC, N+1, caching) |
| **An incident** | An outage: detection, mitigation, root cause, what changed afterwards (retry storms, cache stampedes, split brain) |
| **A trade-off you made** | Consistency vs speed of delivery, buy vs build, a technology choice and what you'd do differently |

#### A simple structure for each story (about 2 minutes)

| Part | Content |
|---|---|
| **Context** | The system, scale, team (one or two sentences) |
| **Problem** | What went wrong or what needed to change, with a **number** ("p99 went from 200 ms to 8 s at 3× traffic") |
| **What you did** | Your actions and **reasoning**: the options you considered and why you chose one |
| **Result** | Measurable outcome ("handled 5× load, p99 back to 180 ms, zero double charges since") |
| **Lesson** | What you'd do again or differently, and how it shapes your designs now |

#### Example (structure only, fill in your own)

> "**Context:** a Spring Boot order service on Kubernetes handling about 300 requests a second. **Problem:** during a sale it collapsed at around 900 a second; CPU was only 35%. **What I did:** thread dumps showed most threads waiting on HikariCP connections; traces showed a payment call inside a transaction holding connections for 400 ms. We moved the call outside the transaction, sized the pool from Little's law, and added a bulkhead and circuit breaker around payments. **Result:** it handled 1,500 a second with p99 under 250 ms. **Lesson:** I now check hold time before pool size, which is why I keep remote calls out of transactions in every design."

That one story covers Days 13, 17 and 19, and shows judgement. Map each of your stories to the **days and patterns** it illustrates so you can bring it up at the right moment.

### 4. Keep a short daily routine until your interviews

| Time | Activity |
|---|---|
| 10 min | Read your one-page cheat sheet |
| 20 min | One estimate drill (pick a product, estimate QPS, storage, bandwidth) |
| 30 to 45 min | One design (alternating shapes), or a deep dive on one topic |
| 5 min | Note one improvement for tomorrow |

### Before/after: how an answer sounds

**Before**

> "We'd use a circuit breaker so failures don't cascade."

**After**

> "We'd use a circuit breaker so failures don't cascade. I've seen the alternative: at my last company a slow fraud service tied up every checkout thread during a sale and took the whole site down for twenty minutes. After that we added timeouts, a bulkhead and a breaker with a fallback that approved low-risk orders, and the next time the fraud service slowed down, checkout carried on."

### Remember this

- **Repeat your two weakest designs** after a short gap; score them again.
- Do **2 to 3 mocks with people**; practise handling **pushback** and **new requirements**.
- Prepare **3 to 4 stories** (migration, scaling issue, incident, trade-off) in **context, problem, action, result, lesson** form, each mapped to patterns.
- Keep a **short daily routine**: cheat sheet, estimate drill, one design.

### Quick self-check

Pick one incident from your own career. In two minutes, can you tell it with a number in the problem, your reasoning in the action, a number in the result, and a lesson that connects to a pattern from this course?

*(Answer: There's no single right answer: this is your own story. A strong version has **context** in one or two sentences, a **measurable problem** (latency, errors, cost, downtime), **your actions with alternatives considered**, a **measurable result**, and a **lesson** that links to a named pattern, for example "that's why I always put an idempotency key on payment calls" (Day 11) or "that's why liveness probes never check the database" (Day 13). Practise it out loud until it fits in two minutes.)*

## Day 30 Wrap-up

### Day 30 is complete, and so is the 30-day plan

#### Week 4: what you did

| Day | Case study |
|---|---|
| **22** | News feed: fan-out on write vs read, the hybrid, the celebrity problem |
| **23** | Ride sharing: geospatial indexing, location data in memory vs durable, matching |
| **24** | Payments and wallet: double-entry ledger, idempotency end to end, reconciliation |
| **25** | Video streaming: transcoding pipeline, adaptive bitrate, CDN cost vs latency |
| **26** | Distributed cache, key-value store (R and W), unique ID generator |
| **27** | Typeahead (freshness vs cost) and web crawler |
| **28** | Ticket booking and flash sale: waiting room, contention, fairness vs throughput |
| **29** | File storage and sync, job scheduler (at-least-once + idempotent jobs) |
| **30** | Two final timed mocks and the one-page cheat sheet |

#### The whole plan, in one table

| Week | Theme |
|---|---|
| **Week 1** (Days 1 to 7) | Foundations: framework, estimation, networking, SQL and NoSQL, scaling data, caching, first full mock (URL shortener) |
| **Week 2** (Days 8 to 14) | Distributed systems: messaging, event-driven patterns, distributed theory, transactions, microservices, reliability, review mocks |
| **Week 3** (Days 15 to 21) | Going deeper: storage engines, search and data processing, observability and deployment, security, Java performance, concurrency, chat mock |
| **Week 4** (Days 22 to 30) | Case studies and final mocks |

### Practice for today (2 hours)

- **Mock 1 (45 min):** a design you haven't done yet, or your hardest one. Timer on, out loud, recorded. Then compare with **Concept 2** (metrics and monitoring) if you chose a data-heavy problem.
- **Break (10 min):** write the quick self-review (where your time went, hand-waves, trade-offs named, one change for Mock 2).
- **Mock 2 (45 min):** a different shape (real-time or transaction-heavy). Compare with **Concept 3** (online auction) if you chose that.
- **Final 20 min:** write **your own one-page cheat sheet**: the 5-step framework, numbers to remember, pattern-to-problem map, and your top 10 trade-off statements (compare with Concept 4).

### Week 4 checklist

- [ ] Can explain fan-out trade-offs for a feed
- [ ] Can design location-based matching
- [ ] Can design a ledger-based payment flow with idempotency
- [ ] Can design upload and streaming pipelines
- [ ] Can handle flash-sale contention
- [ ] Two timed mocks completed
- [ ] Final cheat sheet written

### After Day 30

- Repeat your **weakest two designs** in the following week.
- Do **2 to 3 mock interviews** with a friend or colleague, since explaining out loud is a different skill from designing on paper.
- Prepare **3 to 4 stories** from your own production experience (a migration, a scaling issue, an incident) that you can fit into design discussions.

### You're done with Day 30 when

You've completed two timed mocks, reviewed them honestly, and written your final one-page cheat sheet. Good luck with your interviews.
