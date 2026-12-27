# System Design Study Notes

**Day 14: Review and Mock Designs (Week 2)**

## Syllabus for Day 14: Review and Mock Designs (Week 2)

Today is different again. There is no new theory. You pull together everything from Days 8 to 13 into a **one-page cheat sheet**, then use it to design **two complete systems from a blank page**: a **rate limiter** and a **notification service**. Both are popular interview questions, and both lean heavily on this week's ideas: queues, events, idempotency, retries, and reliability patterns.

Each day follows the same 2-hour split, but today it's: 30 min cheat sheet, 60 min design, 30 min self-review.

### Topics

- The Week 2 cheat sheet: Days 8 to 13 on one page, with "use when / don't use when" for each pattern
- Mock design 1: a distributed rate limiter (algorithm, storage, distributed behaviour, failure cases)
- Mock design 2: a notification service (push, SMS, email, retries, priority, deduplication, user preferences)
- Self-review: where people usually hand-wave, and how to fix it

### Practice

- **30 min:** rewrite Days 8 to 13 as a one-page cheat sheet. Add a "when to use / when not to use" line for each pattern.
- **60 min:** design one of the two systems from a blank page, using the 5-step framework.
- **30 min:** self-review. Where did you hand-wave? Fix those parts.
- **Stretch:** do the second design tomorrow, in place of review time.

### You're done when

You can do either design in 35 to 40 minutes and name its top three failure scenarios.

## Concept 1: The Week 2 Cheat Sheet

### The idea in one line

Week 1 gave you the **building blocks** of one system (APIs, databases, caches, scaling). Week 2 gave you the tools for **many services working together**, and for **things going wrong**. This cheat sheet is the smallest set of rules you must be able to say **without looking**, plus the **one-line test** for when each pattern fits.

### The 5-step framework (from Day 1, still the backbone)

| Step | Minutes (of 45) | What you produce |
|---|---|---|
| **1. Clarify** | 0 to 5 | Functional and non-functional requirements, assumptions, out of scope |
| **2. Estimate** | 5 to 10 | Requests per second (with peak), storage, and the **conclusions** they lead to |
| **3. High-level design** | 10 to 20 | APIs, a clear diagram, the main flows |
| **4. Deep dive** | 20 to 35 | One or two hard parts in detail. Let the interviewer steer |
| **5. Trade-offs** | 35 to 45 | Failures, scaling, alternatives, monitoring |

### Day 8: Messaging and Kafka

| Pattern | Remember | Use when | Don't use when |
|---|---|---|---|
| **Queue** (SQS, RabbitMQ) | Each message goes to **one** worker. Deleted after processing | Distributing **work** among workers, background jobs | Many services need the **same** event, or you need replay |
| **Pub/sub / log** (Kafka) | Append-only log. **Many consumer groups**, each reads everything. **Replay** by offset | Events that **several services** react to, event streams, high throughput | Simple task queues with per-message delays and priorities |
| **Partitions** | Order **only within** a partition. Key = entity ID keeps one entity's events in order | You need per-entity ordering and parallelism | You need a **global** order (then one partition, low throughput) |
| **Consumer groups** | One partition → one consumer in a group. Max parallelism = partitions | Scaling consumers | More consumers than partitions (the extras sit idle) |
| **Delivery semantics** | At-most-once, **at-least-once** (default), exactly-once (Kafka transactions, inside Kafka only) | At-least-once **plus idempotent consumers** almost always | Assuming "exactly once" covers side effects outside Kafka |
| **Dead letter queue** | Park messages that keep failing, alert, fix, replay | Poison messages that would block a partition | Hiding errors nobody ever looks at |
| **Backpressure** | Consumers pull at their own pace. Watch **consumer lag** | Spikes the consumer can't absorb immediately |   |

### Day 9: Event-driven patterns

| Pattern | Remember | Use when | Don't use when |
|---|---|---|---|
| **Dual-write problem** | "Save to DB, then publish" can lose one of the two | Recognising the bug in any design |   |
| **Transactional outbox** | Write data **and** the event row in **one** local transaction. A relay publishes it | A service must update its DB **and** reliably emit an event | The service has no DB of its own, or the event isn't important |
| **CDC** (Debezium) | Stream the DB's change log to Kafka | Publishing outbox rows, feeding search, caches, warehouses | You need **business-meaningful** events and only have raw table changes |
| **Event sourcing** | Store **events** as the source of truth. Rebuild state by replaying | Strong audit needs, history matters (ledgers) | Simple CRUD. It adds a lot of complexity |
| **CQRS** | Separate write model and **read models** built from events | Very different read shapes or loads, cross-service views | Simple apps where one model serves both well |
| **Event design** | Event = fact in past tense. IDs, versions, timestamps. **Thin vs fat** events | Every event |   |
| **Schema evolution** | Add optional fields. Never remove or rename. Schema registry with compatibility checks | Any event used by other teams |   |

### Day 10: Distributed systems theory

| Idea | Remember | Use when (in an answer) |
|---|---|---|
| **Partial failure** | A timeout means **unknown**, not failed. Slow, dead and unreachable look the same | Explaining why you need retries, idempotency, timeouts |
| **Clocks** | Wall clocks drift. **Lamport** = order. **Vector clocks** = detect concurrency. **HLC** / TrueTime in databases | Ordering events, last-writer-wins risks |
| **Raft** | Leader + terms + majority. Committed = on a majority. Odd cluster sizes (3, 5) | Leader election, config stores (etcd, ZooKeeper, KRaft) |
| **Split brain** | Two leaders at once. Prevent with **majority, epochs, step-down, fencing, STONITH**. Never 2 nodes | Any failover discussion |
| **Quorums** | **R + W > N** gives overlap. Not linearizable. LOCAL_QUORUM for multi-region | Leaderless stores (Cassandra) |
| **Gossip + failure detection** | Spread state to random peers in ~log N rounds. **Phi accrual**, **SWIM** | Membership in big clusters. Not for agreement |
| **Fencing tokens** | Locks expire. Storage rejects **older tokens** | Any "distributed lock" answer |

### Day 11: Distributed transactions

| Pattern | Remember | Use when | Don't use when |
|---|---|---|---|
| **Local transaction** | ACID only inside **one** database | Data that must change together: keep it in **one service** | Spanning services |
| **2PC** | Prepare, then commit. **Blocks** if the coordinator dies | **Inside** one distributed database (Spanner, CockroachDB), Kafka transactions | Between independently owned microservices, or external APIs |
| **Saga** | Local transactions + **compensations**. Pivot step: before it compensate, after it retry forwards | Business flows across services (checkout, booking) | Data that really belongs in one aggregate |
| **Choreography** | Services react to events | Short flows (2 to 4 steps) | Long flows with branches and timeouts |
| **Orchestration** | One coordinator with saved state (Temporal, Camunda) | Long or complex flows, status visibility | Tiny flows where it's overkill |
| **Idempotency keys** | Client key per intent, stored with **request hash and response**, in the **same transaction** as the work | Any create, charge, or send operation | Naturally idempotent operations (absolute SET, GET) |
| **Dedup table** | `processed_events(consumer, event_id)` in the same transaction | Every at-least-once consumer |   |
| **Safe payment retry** | PENDING row + stable key + retry only transient errors + **reconcile unknowns** | Calling any payment provider |   |

### Day 12: Microservices architecture

| Pattern | Remember | Use when | Don't use when |
|---|---|---|---|
| **Bounded contexts** | Boundaries by **business capability**. Same word, different meaning. Never split an aggregate | Deciding service boundaries | Splitting by technical layer or by single nouns |
| **Modular monolith** | One deployable, **enforced** modules, schema per module | Small teams (under ~10 to 15), unclear domain | Many teams blocking each other |
| **Microservices** | Independent deploys, database per service. High operational cost | Many teams, very different scaling, compliance isolation | Small team, no platform, unclear boundaries |
| **Strangler fig** | Move one capability at a time behind a proxy | Migrating away from a monolith | Big-bang rewrites (never) |
| **API gateway** | Thin front door: routing, TLS, **authentication**, rate limits | Any external traffic | Holding business logic |
| **BFF** | One backend per client type, owned by the client team | Mobile vs web needs differ a lot | One client, simple API |
| **Service discovery** | Registry of healthy instances. Kubernetes Services + DNS | Any dynamic environment |   |
| **Client-side LB** | Caller picks the instance. No extra hop | High-volume internal calls, **gRPC** | Many languages without a mesh |
| **Service mesh** | Sidecars + control plane. mTLS, retries, traffic splits, metrics | Many services, many languages, mTLS required, a platform team | A handful of services |
| **Sync vs async** | Sync when the caller **needs the answer now**. Async to notify, fan out, absorb spikes | Keep sync chains short (2 to 3 hops) | Long sync chains on the user's path |
| **Database per service** | Only the owner touches its data. Share **IDs**, not tables | Always, with microservices |   |
| **Joins across services** | **API composition**, **local read model** from events, or a **warehouse** for reports | Each fits a different need | Reports against live service DBs |
| **Feature flags** | Separate **deploy** from **release**. Owners and expiry dates | Risky features, gradual rollout, kill switches | Permanent flags nobody removes |

### Day 13: Reliability patterns

| Pattern | Remember | Use when | Don't use when |
|---|---|---|---|
| **Token bucket** | Rate R, burst B. Two numbers per client | Most API rate limits | You need perfectly smooth output (leaky bucket) |
| **Sliding window counter** | Two counters, weighted. Accurate, cheap | General limits without edge bursts |   |
| **Fixed window** | One counter. **2× burst** at the edges | Daily quotas | Strict per-minute limits |
| **Distributed limiter** | Redis + **atomic** Lua script. Fail open with a local backstop | Many gateway instances | A single instance (in memory is fine) |
| **Circuit breaker** | Closed, open, half-open. Count **timeouts and slow calls**, not business errors | Calls to any dependency that can fail or slow down | Without a timeout and fallback alongside it |
| **Bulkhead** | Separate pools per dependency. Size = **rate × latency** + headroom | One dependency must not starve the rest |   |
| **Timeouts** | Every call. Based on **p99**. Propagate **deadlines** | Always | Infinite defaults |
| **Retries** | Transient errors, idempotent calls, **2 to 3 attempts**, **backoff + full jitter**, **one layer**, **retry budget** | Brief glitches | Overload, non-idempotent calls, every layer at once |
| **Load shedding** | Reject early and cheaply, **by priority** | Demand above capacity | Treating all traffic equally |
| **Graceful degradation** | Turn off optional features with kill switches. Protect the core | Partial outages and overload | Faking results for money or stock |
| **Liveness** | "Restart me?" **Shallow**. Never checks shared dependencies | Detecting a stuck process | Checking the database |
| **Readiness** | "Send me traffic?" Warm-up, shutdown, instance problems | Rolling deploys, slow starts | Pulling **every** pod out for a shared outage |
| **Active-passive** | Standby waits: backup, pilot light, warm, hot | Simpler setups, single-writer data | Untested failovers |
| **Active-active** | All sites serve. Headroom and **data conflicts** to design for | Global, low-latency, near-zero RTO | Money and stock with last-writer-wins |
| **RTO / RPO** | How long down / how much data lost. They choose the design | Every availability discussion |   |

### The numbers worth remembering from Week 2

| Number | Meaning |
|---|---|
| **R + W > N** | Quorum overlap (N = 3: W = 2, R = 2) |
| **3 or 5** voters | Raft/etcd/ZooKeeper cluster sizes. Never 2 |
| **~log N rounds** | Gossip reaching every node |
| **0.999^5 ≈ 99.5%** | Availability of 5 sync hops at 99.9% each |
| **3 × 3 × 3 = 27** | Retry amplification across three layers |
| **≤ 10%** | A typical retry budget |
| **rate × latency** | Little's law for bulkhead size |
| **≤ 50% per region** | Headroom for two-region active-active |
| **2 to 3 hops** | Maximum sync chain on the user's path |

### Before/after: how an answer sounds

**Before**

> "I'd use Kafka, microservices, circuit breakers and retries to make it scalable and reliable."

The interviewer will ask, "Why each one? What problem does each solve here, and what does it cost?"

**After**

> "Order placement writes the order and an outbox row in one transaction, so the OrderPlaced event can't be lost, and Kafka, keyed by order ID, fans it out to shipping, email and analytics, which are idempotent on event ID because delivery is at least once. Calls on the checkout path have timeouts from p99, a bulkhead each, and circuit breakers with fallbacks; we retry once with jittered backoff at one layer only, within a 10% budget, because retries add load exactly when a service is struggling. Each pattern is there for a named failure, and I'd drop any that doesn't have one."

### Remember this

- Week 2 = **many services** and **things going wrong**.
- For every pattern, know **what it is**, **when to use it**, **when not to**, and **what it costs**.
- The core chain: **outbox → Kafka → idempotent consumers**; **Sagas with compensations**; **timeouts + bulkheads + circuit breakers + limited retries**.
- In answers, tie each pattern to a **specific failure** it handles.

### Quick self-check

Without looking, say the "use when / don't use when" line for: the outbox pattern, 2PC, a service mesh, and retries.

*(Answer: **Outbox:** use when a service must update its database **and** reliably publish an event; not needed when there's no local write or the event doesn't matter. **2PC:** use **inside** one distributed database or Kafka transactions; don't use between independently owned services or with external APIs, because it blocks and couples them. **Service mesh:** use with many services in several languages, mTLS requirements and a platform team; skip it for a handful of services. **Retries:** use for transient errors on idempotent calls, 2 to 3 attempts with backoff and jitter at one layer within a budget; don't use under overload, for non-idempotent calls, or at every layer.)*

## Concept 2: Mock Design 1, a Distributed Rate Limiter

### The idea in one line

Design a **rate limiting service** that many API gateway instances use to decide, in **about a millisecond**, whether each request is **allowed or rejected**, with **per-client rules**, **accurate shared counts**, and **safe behaviour when its own storage fails**. Day 13 gave you the pieces. Today you present them as a full 40-minute answer.

### Simple example: the ticket barriers at a busy station

A big station has **many barriers** (gateway instances). Every traveller has a **day ticket** that allows a certain number of journeys (their **limit**). Whichever barrier you use, it must know how many journeys you've **already** made today (a **shared counter**), and it must decide **instantly**, or the queue backs up.

If the central ticket system goes down, the station has to choose: **open all the barriers** (keep people moving, risk some free rides) or **close them** (nobody travels). Most stations open them. That's the **fail open** decision.

### Step 1: Clarify requirements (0 to 5 minutes)

**Questions to ask:**

| Question | Why it changes the design |
|---|---|
| "Is this a **library** inside the gateway, or a **separate service**?" | A separate service adds a network hop. A library with shared storage is often better |
| "What do we limit **by**: user, API key, IP, tenant, endpoint?" | Decides the **key** and the number of counters |
| "How **accurate** must it be? Is 2% over the limit acceptable?" | Exact limits cost more (sliding log, a Redis call on every request) |
| "What **scale**? How many requests per second and how many clients?" | Sizing the store |
| "**Single region** or **global** limits?" | Global counters across regions are slow |
| "Do limits differ by **plan** (free, pro, enterprise), and can they change **without a deploy**?" | A rules store and caching |
| "What should happen if the limiter **itself** fails?" | Fail open or fail closed |

**State the requirements:**

| Functional | Non-functional |
|---|---|
| Decide **allow or reject** for each request, by configurable rules (key + limit + window) | **Low latency**: under ~1 to 2 ms added at p99 |
| Different limits **per plan, per endpoint**, changeable at runtime | **Highly available**: the limiter must never take the API down |
| Return **429 with Retry-After** and **rate-limit headers** | **Accurate enough**: small overshoot (a few percent) acceptable |
| Support **bursts** within limits | Scales to **millions of clients** and **hundreds of thousands** of requests per second |
|   | **Consistent across all gateway instances** |

**Out of scope:** DDoS protection at the network level (handled by the CDN/WAF), billing for usage.

> "I'll design it as a library in each gateway instance that uses a shared Redis cluster for counters, with rules loaded from a config store. Limits are per API key and endpoint, per region. Small overshoot is fine. If Redis is unavailable we fail open with a local fallback limit, except for login-type endpoints, which fail closed. Does that match what you had in mind?"

### Step 2: Estimate (5 to 10 minutes)

| Item | Estimate |
|---|---|
| **Traffic** | 500,000 requests/s at peak through the gateway |
| **Clients** | 10 million API keys, of which ~1 million active in any hour |
| **Rules per request** | ~2 checks (for example per key and per key+endpoint) → **~1 million Redis operations/s** at peak |
| **Memory per bucket** | Token bucket in a hash: key ~50 bytes + 2 numbers + overhead ≈ **~150 bytes** |
| **Active buckets** | 1 million keys × ~3 buckets ≈ 3 million → **~450 MB** |

**Conclusions:**

- **Memory is tiny**: under 1 GB fits easily in Redis.
- **Operations per second** is the real load: ~1 million/s needs a **Redis Cluster** with several shards (a single Redis node handles roughly 100,000+ simple operations/s, so plan **8 to 16 primaries** with headroom, each with a replica).
- **Latency budget**: one Redis round trip in the same zone is ~0.2 to 0.5 ms, which fits.
- For the **heaviest** clients, we may batch tokens locally to cut Redis calls.

### Step 3: High-level design (10 to 20 minutes)

#### API and responses

The limiter isn't a public API; it's a decision inside the gateway. If it runs as a service, it exposes:

```
POST /v1/ratelimit/check
{ "key": "api_key:abc123", "rule": "orders:create", "cost": 1 }

→ 200 { "allowed": true,  "remaining": 37, "resetMs": 1800 }
→ 200 { "allowed": false, "remaining": 0,  "retryAfterMs": 1200 }
```

What the **client** of our API sees when limited:

```
HTTP/1.1 429 Too Many Requests
Retry-After: 2
RateLimit-Limit: 100
RateLimit-Remaining: 0
RateLimit-Reset: 2
```

#### The diagram

```
Clients ──→ CDN / WAF (per-IP flood protection)
        ──→ Load balancer
        ──→ API gateway instances (many)
              │  rate-limit filter (library):
              │    1. find matching rules (cached locally)
              │    2. run atomic Lua script on Redis ───→ Redis Cluster
              │    3. allow → forward;  reject → 429        (counters, per region)
              │
              ├── rules cache ←── Rules service / config store (DB + admin UI)
              │                     pushes changes (or polled every ~10 s)
              │
              └── metrics: allowed / rejected per rule → Prometheus, alerts
        ──→ Backend services
```

#### The main flow

> "A request arrives at any gateway instance. The filter finds the rules that apply, from a local cache of the rules, for example 100 per minute per API key on POST /orders, with a burst of 20. For each rule it builds a key like `rl:{abc123}:orders:create` and runs one Lua script on Redis that refills and takes a token atomically, returning allowed, remaining tokens and time to reset. If any rule rejects, we return 429 with Retry-After and rate-limit headers. Otherwise we forward the request and add the headers to the response."

#### Why a library plus shared Redis, not a separate service?

| Option | Pros | Cons |
|---|---|---|
| **Library in the gateway + Redis** | One hop (to Redis). No extra service to run | Logic in every gateway (fine if one gateway technology) |
| **Separate rate-limit service** (like Envoy's global rate limit service) | Language-neutral, central | **Two** hops (gateway → service → Redis), another critical service |
| **Purely local, per instance** | Fastest, no dependency | **Not accurate**: limit × number of instances |

### Step 4: Deep dive (20 to 35 minutes)

#### 4.1 The algorithm

> "I'd use a token bucket: it allows short bursts while capping the average, and it needs only two numbers per bucket. For daily quotas on partner plans, a fixed window counter is enough. If the interviewer wants smooth limits without edge bursts and no burst allowance, a sliding window counter is a good alternative."

| Algorithm | Why or why not here |
|---|---|
| **Token bucket** | **Chosen** for per-second/minute limits: bursts allowed, cheap |
| Fixed window | For **daily quotas** only. 2× edge bursts on short windows |
| Sliding window counter | Good alternative, also cheap |
| Sliding window log | Exact but stores every request. Only for login-type limits |
| Leaky bucket | For **shaping** outbound calls to a partner, not for API limits |

#### 4.2 Atomicity and race conditions

| Problem | Fix |
|---|---|
| **Read-then-write race**: two gateways read "1 token left," both allow | One **Lua script** does refill + check + take atomically |
| **Key without expiry** if a crash happens between steps | `PEXPIRE` inside the **same** script |
| **Clock skew** between gateways | Use **Redis** **`TIME`** inside the script |
| **Several rules per request** | Check all in **one** script (keys in the same hash slot using a `{hash tag}` like `{abc123}`), or check each and accept that a rejected request may have used a token from an earlier rule |

#### 4.3 Scaling Redis

| Concern | Approach |
|---|---|
| **1 million ops/s** | **Redis Cluster**, keys spread by hash slot. Add shards as traffic grows |
| **Hot key**: one enormous client | **Local token batching**: each gateway takes, say, 50 tokens at a time and spends them locally. Or split the client's bucket into N sub-buckets |
| **Network round trips** | Connection pooling, pipelining. Gateways in the **same zone** as Redis primaries where possible |
| **Memory** | Buckets **expire** when idle, so only active clients use memory |

#### 4.4 Rules and configuration

```
rule: orders-create-pro
  match: plan = "pro", method = POST, path = "/orders"
  key: api_key
  limit: 1000 per minute, burst 100
  failure_mode: open
```

- Stored in a **database** with an admin UI, **versioned and audited**.
- Gateways **cache** all rules in memory and receive updates by **push** or by **polling** every few seconds.
- Rule changes roll out **gradually**, like any config change (Day 12).

#### 4.5 Distributed and multi-region behaviour

| Option | Trade-off |
|---|---|
| **Per-region limits** (separate Redis per region; global limit split, e.g. 60/40 by traffic) | **Chosen**: fast, regions independent. A client using two regions could get slightly more than intended |
| **Global counter in one region** | Accurate, but every request pays **cross-region latency**, and that region becomes a dependency for all |
| **Async sync between regions** (share counts every second) | Close to global accuracy, more complex |

### Step 5: Trade-offs and failures (35 to 45 minutes)

#### The top three failure scenarios

| # | Scenario | What happens | How we handle it |
|---|---|---|---|
| **1** | **Redis is down or very slow** | Every request would wait or fail, and the limiter would take down the whole API | **Short timeout** (~5 to 10 ms) on Redis calls and a **circuit breaker**. **Fail open** to a **local per-instance token bucket** (global limit ÷ number of instances) so there's still rough protection. **Fail closed** for security limits (login, password reset). **Alert** immediately |
| **2** | **Race conditions and clock skew** let clients far exceed limits | Concurrent requests across many gateways all see the last token; skewed clocks over-refill | **Atomic Lua script** for refill-check-take, **expiry in the same script**, **Redis** **`TIME`** as the single clock |
| **3** | **Hot key / abusive client** overloads one Redis shard | One shard saturates, raising latency for every client on that shard | **Local token batching** for very hot keys, **per-IP limits at the edge** (WAF) before traffic reaches the gateway, shard monitoring and alerts on hot slots |

#### Other failure cases worth a sentence

| Case | Handling |
|---|---|
| **Redis failover** loses recent counts (async replicas) | Brief over-allowance. Acceptable for rate limiting |
| **Bad rule pushed** (limit set to 0 for everyone) | Validate rules, roll out gradually, alert on a sudden jump in 429s, one-click rollback |
| **Gateway restarts** | No local state that matters. Counters live in Redis |
| **Clients retrying aggressively on 429** | `Retry-After` header, documented backoff, and repeated violators get longer blocks |

#### Trade-offs to state

- **Token bucket** over sliding log: cheaper, allows bursts, **cost**: slightly less exact.
- **Fail open** over fail closed: the API stays up if Redis fails, **cost**: brief loss of protection, mitigated by local limits and edge protection.
- **Per-region** counters over global: low latency and regional independence, **cost**: a multi-region client can exceed the global limit slightly.
- **Library + Redis** over a separate service: one fewer hop, **cost**: logic tied to our gateway technology.

#### What to monitor

| Metric | Why |
|---|---|
| Allowed vs rejected **per rule and per client** | Spot abuse, and spot rules set too tight |
| **Limiter latency** p99 | It's on every request |
| **Redis** CPU, ops/s per shard, memory, hot slots | Capacity and hot keys |
| **Fail-open events** | How often we're running without shared limits |
| **Sudden 429 spikes** after a rule change | Bad configuration |

### What to put on the board

```
┌ Requirements ───────────────┐  ┌ Numbers ──────────────────────┐
│ allow/reject per rule       │  │ 500k req/s peak               │
│ per key + endpoint, by plan │  │ ~1M Redis ops/s               │
│ +1-2 ms p99, never down     │  │ ~3M buckets ≈ 450 MB          │
│ small overshoot OK          │  │ Redis Cluster 8-16 shards     │
└─────────────────────────────┘  └───────────────────────────────┘

Client → WAF (per IP) → LB → Gateway [rate-limit filter] ──Lua──→ Redis Cluster
                               │  rules cache ← Rules service
                               ├ allow → backend
                               └ reject → 429 + Retry-After
       Redis down → local bucket (fail open) / fail closed for login
```

### Before/after: how an answer sounds

**Before**

> "I'd use Redis to count requests per user and block them after 100."

The interviewer will ask, "Using which algorithm, how do you avoid race conditions across 50 gateways, and what happens when Redis goes down?"

**After**

> "Each gateway runs a rate-limit filter with rules cached from a config service, per API key and endpoint, by plan. It uses a token bucket in a Redis Cluster: one Lua script refills and takes a token atomically using Redis's clock and sets the expiry, so concurrent requests can't race past the limit. At 500,000 requests a second that's about a million Redis operations, so 8 to 16 shards; memory is under a gigabyte. Limits are per region to avoid cross-region latency. The top three failures: Redis down, where we time out in milliseconds and fail open to a local per-instance bucket, but fail closed for login; races and clock skew, solved by the atomic script and Redis TIME; and hot keys, handled with local token batching and per-IP limits at the WAF. Rejections return 429 with Retry-After, and we alert on fail-open events and 429 spikes."

### Remember this

- Clarify: **library or service**, **key**, **accuracy**, **scale**, **regions**, **plans**, **failure mode**.
- Estimate: **ops per second** is the load, **memory** is small.
- Design: **gateway filter + rules cache + Redis Cluster + atomic Lua script**, 429 with headers.
- Deep dive: **token bucket**, **atomicity**, **hot keys**, **rules**, **per-region limits**.
- Top three failures: **Redis down (fail open with local backstop)**, **races and clock skew (atomic script, Redis TIME)**, **hot keys (batching, edge limits)**.

### Quick self-check

Halfway through your answer, the interviewer says: "We now need a **global** limit of 10,000 requests per minute for a partner who calls us from three regions." How do you adapt the design?

*(Answer: Options: 1) **Split the global limit** across regions by expected traffic (for example 5,000 / 3,000 / 2,000), each enforced locally: fast, but uneven traffic may reject requests early in one region while another has spare capacity. 2) **Periodically rebalance**: each region reports its usage every few seconds to a coordinator that adjusts the regional shares. 3) **One global counter** in a single region: exact, but every partner request pays **cross-region latency** and depends on that region. For most cases, **split + periodic rebalancing** is the best balance; say the cost: brief over- or under-allowance when traffic shifts suddenly.)*

## Concept 3: Mock Design 2, a Notification Service

### The idea in one line

Design a **central notification service** that other services call to send messages to users over **push, SMS and email**. It must respect **user preferences**, send **urgent messages first**, **never send duplicates**, **retry** when providers fail, and keep working when one provider goes down. It's a perfect Week 2 problem: **queues, priorities, idempotency, retries, circuit breakers and fallbacks** all appear.

### Simple example: a company's post room

A big company has one **post room**. Any department can drop off a letter ("send this to customer 42").

- The post room checks the customer's **preferences**: "prefers email, no marketing, don't contact after 9 p.m."
- **Urgent** items (a security alert) go out **straight away by courier**. **Newsletters** go in the **bulk sack** for later.
- If the same letter is dropped off **twice** by mistake, the post room notices and **sends only one**.
- If one courier company is on strike, it uses **another**.

Departments don't need to know any of this. They just hand over the letter.

### Step 1: Clarify requirements (0 to 5 minutes)

**Questions to ask:**

| Question | Why it changes the design |
|---|---|
| "Which **channels**: push (iOS/Android), SMS, email, in-app?" | One worker type and provider integration per channel |
| "What **kinds** of notifications: transactional (OTP, order shipped), alerts, marketing?" | Drives **priority** and **opt-out** rules |
| "What **scale**, and how **spiky**?" (a marketing campaign to 50 million users) | Queue sizing, rate limits to providers |
| "How **fast** must urgent ones arrive?" (OTP in seconds) | Separate high-priority path |
| "Do we need **templates**, **localisation**, **scheduling**, **quiet hours**?" | Template service, scheduler |
| "Must we track **delivery status** (sent, delivered, opened, bounced)?" | Status store, provider webhooks |
| "Is **exactly once** required, or is a rare duplicate acceptable?" | Dedup design |

**State the requirements:**

| Functional | Non-functional |
|---|---|
| Accept send requests from internal services (single and bulk) | **Urgent** (OTP, security) delivered within **seconds**, even during campaigns |
| Channels: **push, SMS, email** (in-app later) | **No duplicates** to users (idempotent end to end, as far as providers allow) |
| **User preferences**: channel opt-in/out, categories, quiet hours, time zone | **At-least-once** internally, **effectively once** to users |
| **Templates** with localisation | **Highly available**: accepting requests must not fail if a provider is down |
| **Priority**: critical > transactional > marketing | **Scales** to campaigns of tens of millions |
| **Retries** and **provider failover** | **Respects provider limits** and legal rules (opt-out, unsubscribe) |
| **Delivery status** tracking | Auditable: who was sent what, when |

**Out of scope:** building our own SMS/email delivery (we use providers like **APNs, FCM, Twilio, SES, SendGrid**), campaign design tools, analytics dashboards.

### Step 2: Estimate (5 to 10 minutes)

| Item | Estimate |
|---|---|
| **Users** | 100 million |
| **Daily notifications** | ~1 billion/day across channels (mostly push and email) |
| **Average rate** | 1 billion ÷ 100,000 ≈ **10,000/s** |
| **Peak** | Campaigns: **50,000 to 100,000/s** for short periods |
| **Urgent traffic** | Small: OTPs and alerts, maybe **1,000/s** peak, but latency-critical |
| **Status records** | 1 billion/day × ~200 bytes ≈ **200 GB/day**. Keep 30 to 90 days hot → **6 to 18 TB** |
| **Provider limits** | SMS and email providers allow a contracted rate (for example a few thousand per second per account) |

**Conclusions:**

- **Queues are essential**: campaigns create spikes far above what providers accept, so we **buffer** and **send at the providers' pace**.
- **Urgent messages need their own path**, or a 50-million campaign would delay OTPs by hours.
- The **status store** is large and write-heavy: a wide-column or time-partitioned store (Cassandra, DynamoDB) with a TTL.
- **Outbound rate limiting** per provider is required (Day 13: leaky bucket / token bucket on our side).

### Step 3: High-level design (10 to 20 minutes)

#### API

```
POST /v1/notifications
Idempotency-Key: order-1001-shipped
{
  "userId": "u-42",
  "type": "ORDER_SHIPPED",            // maps to template + category + priority
  "data": { "orderId": "1001", "eta": "Tuesday" },
  "channels": ["push", "email"]       // optional; otherwise use preferences
}
→ 202 Accepted { "notificationId": "n-9f3a" }

POST /v1/notifications/bulk           // campaigns: audience segment + template
GET  /v1/notifications/{id}           // status per channel
```

**202 Accepted**, not 200: the request is **stored and queued**, and delivery happens asynchronously (Day 12's "accept now, process later").

#### The diagram

```
Order / Auth / Marketing services
        │  POST /v1/notifications  (Idempotency-Key)
        ▼
[ Notification API ] ── validate, dedup (idempotency table), save request (DB + outbox)
        │
        ▼ (outbox → Kafka)
[ Router / Preference service ] ── user prefs, opt-outs, quiet hours, templates
        │  fans out one message per channel, picks priority
        ▼
Kafka topics by channel AND priority:
   push.critical   push.normal   push.bulk
   sms.critical    sms.normal
   email.critical  email.normal  email.bulk
        │
        ▼
[ Channel workers ] ── rate limit per provider, circuit breakers, retries
   push  → APNs / FCM
   sms   → Twilio (fallback: Vonage)
   email → SES (fallback: SendGrid)
        │
        ▼
[ Status store ] ← provider webhooks (delivered, bounced, opened)
        │
        ▼
Dead letter topics → alerts, replay tooling
```

#### The main flow

> "A service calls POST /notifications with an idempotency key, like `order-1001-shipped`. The API checks the idempotency table, stores the request and an outbox row in one transaction, and returns 202. The outbox relay publishes it to Kafka. The router loads the user's preferences and devices, drops channels the user has opted out of, applies quiet hours by delaying non-urgent messages, renders the template in the user's language, and publishes one message per channel to a topic for that channel and priority. Channel workers send to the provider, respecting the provider's rate limit, retry transient failures with backoff, fail over to a second provider if the first is down, and record the status. Provider webhooks update delivery status later."

### Step 4: Deep dive (20 to 35 minutes)

#### 4.1 Priority: urgent messages must never wait behind campaigns

| Technique | Detail |
|---|---|
| **Separate topics per priority** | `critical`, `normal`, `bulk` |
| **Separate consumer pools** (bulkheads, Day 13) | Critical workers are **never** busy with bulk work |
| **Separate provider capacity** | Reserve part of the SMS provider's rate (or a separate account/sender ID) for OTPs |
| **Bulk is throttled** | Campaigns are sent at a controlled rate, spread over minutes or hours |
| **Load shedding** | Under pressure, **pause bulk** first (Day 13) |

#### 4.2 Deduplication: never send the same message twice

Duplicates can appear at **every** step: client retries, outbox relay re-publishing, consumer redelivery, and worker crashes after sending but before recording.

| Layer | Technique |
|---|---|
| **API** | **Idempotency key** from the caller (Day 11). Same key → return the same `notificationId`, don't create another |
| **Router** | Dedup table keyed by **event ID** (processed-events table) |
| **Channel workers** | Each send has a **deterministic ID**: `notificationId + channel + deviceId`. Before sending, check a **"sent" record** (Redis `SET NX` with a TTL, or a DB unique key) |
| **Providers** | Pass our ID as the provider's **idempotency key** where supported (some email/SMS APIs accept one), so a retried call isn't sent twice |
| **Content-level dedup** | Optionally, suppress identical messages to the same user within a short window ("you have a new message" ×5 → one) |

**Honest limit:** if a worker sends an SMS and **crashes before recording it**, and the provider has **no idempotency key**, a retry can send it twice. Say so, and minimise the window: record "SENDING" before the call, and on restart **check the provider's status** for that message ID where possible, as with Day 11's safe payment retry.

#### 4.3 Retries and provider failover

| Error | Action |
|---|---|
| Provider **timeout, 5xx, 429** | Retry with **exponential backoff and jitter**, a few attempts, within the message's **useful lifetime** |
| **Invalid token / number / bounced email** | **Don't retry**. Mark the device or address invalid, update the user's profile |
| **Provider down** (circuit breaker open) | **Fail over** to the secondary provider (Twilio → Vonage, SES → SendGrid) |
| Retries exhausted | **Dead letter topic**, alert, replay tool |

**Delayed retries without blocking the partition:** use **retry topics** with increasing delays (`sms.retry.1m`, `sms.retry.10m`) instead of sleeping in the consumer.

**Expiry:** each message has a **time to live**. An OTP that's 10 minutes old is useless, so drop it instead of retrying.

#### 4.4 User preferences

| Preference | Stored where | Applied by |
|---|---|---|
| Channel opt-in/out per **category** (marketing, orders, security) | Preference service (DB + cache) | Router |
| **Quiet hours** and **time zone** | Preference service | Router (delays non-urgent messages via a scheduler) |
| **Devices** (push tokens, multiple per user) | Device registry | Router fans out per device |
| **Unsubscribe** (legal requirement for marketing email) | Preference service, updated by unsubscribe links | Router, before sending any marketing |
| **Frequency caps** (max 3 marketing pushes a day) | Counters in Redis | Router |

**Security and transactional messages** (password reset, fraud alert) usually **ignore** marketing opt-outs and quiet hours, but still respect the user's chosen **channel**.

#### 4.5 Bulk campaigns

```
Campaign: "Spring sale" → audience segment (20 million users)
  1. Campaign service pages through the segment in batches of 1,000
  2. Publishes batches to the bulk topic at a controlled rate
  3. Router applies preferences per user (many are filtered out here)
  4. Bulk workers send at the provider's allowed rate
```

Spread over time (and by time zone, so users get it at a sensible local hour).

### Step 5: Trade-offs and failures (35 to 45 minutes)

#### The top three failure scenarios

| # | Scenario | What happens | How we handle it |
|---|---|---|---|
| **1** | **A provider is down or slow** (e.g. the SMS provider has an outage) | Sends time out, workers' threads fill, retries pile up, OTPs fail | **Timeouts + circuit breaker** per provider; **fail over** to a secondary provider; **retry topics** with backoff and jitter, not tight loops; **TTL** so stale OTPs are dropped; bulkheads so one provider's problems don't affect other channels; alert |
| **2** | **Duplicate sends** (client retries, redelivery, worker crash after sending) | Users get the same SMS or push several times, which is annoying and costs money | **Idempotency key** at the API; **dedup tables** at each consumer; deterministic **send IDs** with a "sent" check before calling the provider; provider idempotency keys where supported; record SENDING before the call and reconcile after crashes |
| **3** | **A huge campaign floods the system and delays urgent messages** | OTPs and security alerts wait behind 50 million marketing pushes | **Separate topics, consumers and provider capacity per priority**; bulk throttled to a set rate; **pause bulk** under load; alert on **critical-queue lag** |

#### Other cases worth a sentence

| Case | Handling |
|---|---|
| **Kafka unavailable** | API still accepts requests (stored in DB + outbox); relay publishes when Kafka is back |
| **Preference service down** | Use **cached** preferences; for marketing, **don't send** if preferences are unknown (safer legally) |
| **Bad template deployed** | Template versioning, preview/test sends, roll back |
| **Invalid push tokens pile up** | Remove tokens when APNs/FCM say they're invalid |
| **Poison message** | Dead letter after N attempts, so it doesn't block the partition |

#### Trade-offs to state

- **Async (202) over sync**: callers aren't blocked by providers, spikes are absorbed, **cost**: delivery is eventual, so callers check status if they need it.
- **Kafka with topics per channel and priority**: isolation and replay, **cost**: more topics and consumer groups to run.
- **At-least-once + dedup** over exactly-once: realistic and robust, **cost**: a tiny chance of duplicates where providers lack idempotency keys.
- **Two providers per channel**: survives provider outages, **cost**: two integrations and contracts.
- **Filtering marketing when preferences are unknown**: legally safe, **cost**: some campaign messages not sent during an outage.

#### What to monitor

| Metric | Why |
|---|---|
| **End-to-end latency for critical messages** (request → provider accepted) | OTPs must arrive in seconds |
| **Consumer lag per topic**, especially critical | Early sign of backlog |
| **Provider error rate and latency**, breaker state | Trigger failover |
| **Delivery, bounce, and complaint rates** | Sender reputation (email providers block senders with high complaint rates) |
| **Duplicate rate** (same send ID seen twice) | Dedup working? |
| **Dead letter volume** | Things that need a human |

### What to put on the board

```
┌ Requirements ─────────────────┐  ┌ Numbers ─────────────────────┐
│ push, SMS, email              │  │ 1B/day ≈ 10k/s avg           │
│ prefs, quiet hours, opt-out   │  │ campaigns 50-100k/s peak     │
│ priority: OTP in seconds      │  │ status ≈ 200 GB/day          │
│ no duplicates, retries        │  │ provider rate limits         │
└───────────────────────────────┘  └──────────────────────────────┘

Services → API (idem key, DB+outbox) → Kafka → Router (prefs, templates)
         → topics per channel × priority → workers (rate limit, breaker, retry)
         → providers (primary + fallback) → webhooks → status store
                       retry topics / DLQ ↗
```

### Before/after: how an answer sounds

**Before**

> "Services call the notification service, which sends the message through Twilio or SES."

The interviewer will ask, "What happens to OTPs during a 50-million-user campaign, and what if Twilio is down or the request is retried?"

**After**

> "Services call POST /notifications with an idempotency key and get 202; the request is stored with an outbox row and published to Kafka. A router applies preferences, opt-outs, quiet hours and templates, then fans out per channel and priority to separate topics, with separate consumer pools and reserved provider capacity, so a campaign can never delay an OTP. Workers send at each provider's allowed rate, with timeouts and a circuit breaker per provider, retry transient errors through delayed retry topics with jitter, drop messages past their time to live, and fail over to a secondary provider. Duplicates are stopped by the API's idempotency key, dedup on event IDs, and a deterministic send ID checked before every provider call. The top three failures are a provider outage, duplicate sends and campaign floods, and I'd monitor critical-queue lag, provider errors, and bounce and complaint rates."

### Remember this

- Clarify: **channels, kinds, scale and spikes, urgency, preferences, status, duplicates**.
- Estimate: average vs **campaign peaks**, **provider limits**, status storage.
- Design: **API (202 + idempotency) → outbox → Kafka → router (preferences, templates) → topics per channel × priority → workers → providers → status**.
- Deep dive: **priority isolation**, **dedup at every layer**, **retries with retry topics and TTL**, **provider failover**, **preferences and legal opt-out**.
- Top three failures: **provider outage**, **duplicate sends**, **campaigns delaying urgent messages**.

### Quick self-check

The interviewer asks: "A user changes their phone number. An OTP sent one second earlier is still being retried to the old number. How do you handle it?"

*(Answer: Two protections. 1) **TTL**: OTPs have a short time to live (for example 2 to 5 minutes), and workers **drop** messages past it instead of retrying. 2) **Re-check at send time**: workers (or the router, for retries) look up the **current** contact details or include a **version** of the user's contact info in the message; if the number has changed since the message was routed, **don't send** to the old one. For security, the auth service should also **invalidate** older OTPs when a new one is requested, so even a late delivery can't be used.)*

## Concept 4: Self-Review, Where People Hand-Wave and How to Fix It

### The idea in one line

**Hand-waving** is saying a pattern's **name** without saying **how it works here, what it costs, or what happens when it fails**. Interviewers notice it immediately, and it's the most common reason a decent design scores poorly. The self-review turns each vague phrase into a **specific, checkable** one.

### Simple example: a builder's quote

Two builders quote for a new kitchen.

- Builder A says: "We'll do it properly, good materials, all sorted."
- Builder B says: "Oak worktops, 3 cm thick; we'll move the sink 1 metre left, which means new pipes under the floor; it takes 10 days; if we find damp, we stop and quote separately."

You'd trust **Builder B**, because every claim can be **checked**. Interviewers think the same way.

### The most common hand-waves, and the fix

| Hand-wave | Interviewer's follow-up | The fix: say this instead |
|---|---|---|
| "We'll use **Kafka** for scalability." | "Partition key? Ordering? What if a consumer crashes?" | "Topic keyed by **order ID** so each order's events stay in order, 12 partitions for 12 consumers, at-least-once with **idempotent consumers** on event ID, DLQ after 5 attempts." |
| "We'll publish an **event** after saving." | "What if the publish fails after the commit?" | "**Outbox** row in the same transaction, relay or Debezium publishes it." |
| "It's **eventually consistent**." | "How long? What does the user see?" | "Usually under a second; the order shows 'confirming' and updates by WebSocket; the user sees their own change immediately." |
| "We'll use a **Saga**." | "Which steps, which compensations, which is the pivot?" | List steps, **compensation per step**, the **pivot**, orchestration or choreography and why. |
| "We'll **retry** failures." | "What if it's overloaded? What if it's not idempotent?" | "Transient errors only, idempotent or with a key, 2 attempts, backoff + jitter, one layer, 10% budget." |
| "We'll add a **circuit breaker**." | "What trips it? What's the fallback?" | "Opens at 50% failures or slow calls over 50 calls, 30 s open, 5 trial calls; fallback is cached data." |
| "We'll make it **idempotent**." | "How? What about two identical requests at once?" | "Idempotency table with the key as primary key, request hash and saved response, in the same transaction as the work." |
| "We'll use **Redis** for rate limiting." | "Algorithm? Races? Redis down?" | "Token bucket in an atomic Lua script, Redis TIME, fail open with a local backstop." |
| "We'll use **microservices**." | "Why not a monolith? How many engineers?" | Boundaries by **bounded context**, a reason for each split, and what you'd keep together. |
| "It's **highly available**." | "What happens when a zone, or the region, fails?" | "3 instances across 3 AZs, multi-AZ DB; warm standby region, RTO 15 min, RPO under 1 min, tested quarterly." |
| "We'll **monitor** it." | "Which metrics? What alerts?" | Name 3 to 5 metrics and the alert thresholds (consumer lag, p99, error rate, breaker opens). |
| "We'll **scale horizontally**." | "What's the bottleneck at 10×?" | Name **what breaks first** and the fix (a shard key, more partitions, a cache). |

### The four questions that expose hand-waving

For every box and arrow on your diagram, ask yourself:

| Question | Example answer it forces |
|---|---|
| **1. How does it work here, specifically?** | "Keyed by user ID, so one user's events stay ordered." |
| **2. What happens when it fails or is slow?** | "Timeout 300 ms, breaker opens, cached fallback." |
| **3. What does it cost?** | "Extra hop, eventual consistency, another system to run." |
| **4. When would I choose differently?** | "If we needed global ordering, I'd use one partition and accept lower throughput." |

### Self-review checklist for today's designs

Score yourself honestly after a timed run (1 point each).

**Step 1: Clarify (5)**

- [ ] I asked about scale, spikes, and the most important requirement (latency for the limiter, urgency for notifications)
- [ ] I asked what should happen when the system **itself** fails (fail open/closed, provider down)
- [ ] I listed functional and non-functional requirements
- [ ] I said what is out of scope
- [ ] I checked in: "Does that match what you had in mind?"

**Step 2: Estimate (4)**

- [ ] Average and **peak** requests per second
- [ ] The real bottleneck (ops/s for the limiter; provider limits and campaigns for notifications)
- [ ] Storage, where it matters (status records)
- [ ] I ended with **conclusions** that shape the design

**Step 3: High-level design (5)**

- [ ] The API, with status codes (429 + headers; 202 + idempotency key)
- [ ] A clear diagram with the main flow
- [ ] Where state lives (Redis Cluster; DB + outbox + status store)
- [ ] Sync vs async choices explained
- [ ] Why this shape over an alternative (library vs service; queue vs direct calls)

**Step 4: Deep dive (6)**

- [ ] Algorithm or mechanism chosen, with the reason (token bucket; topics per priority)
- [ ] **Race conditions or duplicates** handled concretely (Lua script; dedup at each layer)
- [ ] **Retries**: what's retried, backoff and jitter, limits, TTL
- [ ] **Isolation**: hot keys, bulkheads, priority separation
- [ ] Multi-instance or multi-region behaviour
- [ ] Configuration or preferences handled (rules store; user preferences and opt-outs)

**Step 5: Trade-offs (5)**

- [ ] **Top three failure scenarios**, each with detection and handling
- [ ] At least three trade-offs as "X because Y, cost Z"
- [ ] What breaks first at 10×
- [ ] Metrics and alerts named
- [ ] A one-sentence summary at the end

**Delivery (5)**

- [ ] Finished within 40 minutes
- [ ] Said the plan at the start
- [ ] Thought aloud, no long silences
- [ ] Reasons, not just names (no hand-waves from the table above)
- [ ] Clean, readable diagram

**Scoring (30 points)**

| Score | Meaning |
|---|---|
| 26 to 30 | Strong. Do the other design tomorrow |
| 20 to 25 | Good. Redo the weakest step, then the other design |
| Below 20 | Re-read the matching day (8 to 13), then redo the whole run |

### How to practise today

1. **Timer on: 45 minutes, blank page, speak out loud.** Pick the rate limiter or the notification service.
2. **Record yourself** (audio is enough).
3. **Listen back** and mark every hand-wave from the table above.
4. **Score** with the checklist, and write down your **three weakest spots**.
5. **Fix** each one: rewrite the vague sentence as a specific one, and re-read the matching day.
6. **Tomorrow:** do the **other** design in place of review time.

### Before/after: how an answer sounds

**Before**

> "For reliability we'll add retries, circuit breakers, and monitoring."

The interviewer will ask, "Specifically how, and for which failure?"

**After**

> "The main failure is the SMS provider going down. Calls have a 2-second timeout and a circuit breaker per provider that opens at 50% errors; when it opens, we fail over to the secondary provider. Transient errors go to delayed retry topics with jittered backoff, at most 3 attempts, and OTPs older than 5 minutes are dropped. I'd alert on critical-queue lag over 10 seconds and on the breaker opening."

### Remember this

- **Hand-waving** = a name without **how, failure, cost, and alternative**.
- For every box, answer the **four questions**: how it works here, what happens when it fails, what it costs, when you'd choose differently.
- Score each timed run with the **30-point checklist**, and fix the **three weakest spots**.
- Run it **timed and out loud**. Recording yourself is the fastest way to hear the vague parts.

### Quick self-check

Rewrite this hand-wave into a specific statement: "The notification service will handle duplicates."

*(Answer, for example: "Callers send an idempotency key, stored in a table with the key as primary key in the same transaction as the request, so retries return the same notification ID. The router and workers keep processed-event tables keyed by event ID. Before each provider call, the worker checks a 'sent' record for the send ID (notification + channel + device) with SET NX, and passes that ID to the provider as an idempotency key where supported. The remaining risk is a worker crash after sending to a provider without idempotency support, which we reduce by recording SENDING first and checking provider status on restart.")*

## Day 14 Wrap-up

### Day 14 is complete, and so is Week 2

#### What you did this week

| Day | You learned |
|---|---|
| **8** | Messaging: queues vs pub/sub, Kafka partitions, ordering, consumer groups, delivery semantics, DLQs |
| **9** | Event-driven patterns: dual writes, outbox, CDC, event sourcing, CQRS, event design and schema evolution |
| **10** | Distributed theory: partial failure, clocks, Raft, split brain, quorums, gossip, fencing tokens |
| **11** | Distributed transactions: 2PC, Sagas, compensations, idempotency keys, safe retries, eventual consistency |
| **12** | Microservices: boundaries, modular monolith, gateway and BFF, discovery, mesh, sync vs async, data ownership, flags |
| **13** | Reliability: rate limiting, circuit breakers, bulkheads, timeouts and retries, load shedding, health checks, failover |
| **14** | A cheat sheet and two full mock designs: rate limiter and notification service |

### Practice for the rest of today (about 45 minutes)

- Run **one** of the two designs from a blank page, in **35 to 40 minutes**, speaking out loud.
    - **Rate limiter:** algorithm, storage, distributed behaviour, failure cases.
    - **Notification service:** push, SMS, email, retries, priority, deduplication, user preferences.
- For your design, name its **top three failure scenarios** and how you detect and handle each.
- Score yourself with the **30-point checklist**, and fix your **three weakest spots**.
- Finish your one-page **Week 2 cheat sheet** in your own words, with a "use when / don't use when" line for each pattern.
- **Stretch:** do the **other** design tomorrow, in place of review time.

### Week 2 checklist

- [ ] Can explain Kafka partitions, ordering, and consumer groups
- [ ] Can explain the outbox pattern and why it exists
- [ ] Can describe quorum and leader election in plain terms
- [ ] Can design a Saga with compensations
- [ ] Can pick the right reliability pattern for a given failure
- [ ] Two mock designs completed (rate limiter, notification service)

### You're done with Day 14 when

You can do either design in 35 to 40 minutes and name its top three failure scenarios.
