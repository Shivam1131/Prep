# System Design Study Notes

**Day 13: Reliability Patterns**

## Syllabus for Day 13: Reliability Patterns

Day 12 split the system into services that call each other. Today is about keeping that system **standing up when things go wrong**: too much traffic, a slow dependency, a crashed instance, or a whole data centre down. These patterns turn up in nearly every interview design, usually as the follow-up question "and what happens when this part fails or gets overloaded?"

Each day follows the same 2-hour split: 45 min learn, 45 min practice, 30 min notes.

### Topics

- Rate limiting algorithms: token bucket, leaky bucket, fixed window, sliding window
- Where to rate limit: gateway, service, per user, per IP
- Circuit breaker: closed, open, half-open
- Bulkhead: isolating resources so one failure doesn't sink everything
- Timeouts, retries, exponential backoff with jitter
- Load shedding and graceful degradation
- Health checks, readiness vs liveness
- Redundancy and failover: active-active vs active-passive

### Practice

- Design a distributed rate limiter backed by Redis. Handle race conditions.
- Describe what should happen when a downstream service is slow (not down).

### You're done when

You can explain why retries can make an outage worse, and how to prevent that.

## Concept 1: Rate Limiting Algorithms

### The idea in one line

**Rate limiting** caps **how many requests** a client may make in a period of time (for example 100 per minute), so one heavy or abusive client can't **overload** the system or **starve** everyone else. The four classic algorithms differ in how they count, how they handle **bursts**, and how much **memory** they need.

### Simple example: a nightclub door

A club holds a limited number of people. The bouncer has to decide how fast to let people in:

- **Fixed window:** "**100 people per hour**, counted from the start of each hour." At 8:59, 100 people rush in; at 9:00 the count resets and another 100 rush in. **200 people in two minutes.**
- **Sliding window:** "No more than **100 in any 60-minute stretch**." The 9:00 rush is blocked because the last hour already had 100.
- **Token bucket:** the bouncer has a jar of **tickets**. A new ticket is added every 36 seconds, and the jar holds at most 20. Each person needs a ticket. If tickets have built up, a **small group can enter at once (a burst)**, but the long-run rate stays at 100 an hour.
- **Leaky bucket:** people join a **queue** outside, and the bouncer lets them in at a **steady pace**, one every 36 seconds, however fast they arrive. If the queue is full, new arrivals are **turned away**.

### What happens when a client is over the limit

| Response | Detail |
|---|---|
| **HTTP 429 Too Many Requests** | The standard status code |
| **`Retry-After`** **header** | Tells the client how many seconds to wait |
| **Rate-limit headers** | `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset` (or the older `X-RateLimit-*`), so well-behaved clients can slow down **before** hitting the limit |
| **Queue or delay** instead of reject | For internal jobs, sometimes better to wait than to fail |

### Algorithm 1: fixed window counter

Count requests in **fixed time blocks** (for example each calendar minute). Reset the count when a new block starts.

```
Limit: 5 per minute

12:00:00 ─────────── 12:01:00 ─────────── 12:02:00
  [ 1 2 3 4 5 ✗ ✗ ]    [ 1 2 3 ... ]
  counter key: "user42:12:00"  → resets at 12:01:00
```

**The boundary problem:**

```
Limit 5 per minute:
12:00:55  5 requests  (allowed: window 12:00)
12:01:05  5 requests  (allowed: new window 12:01)
→ 10 requests in 10 seconds, double the intended rate
```

| Pros | Cons |
|---|---|
| **Simplest**: one counter per client per window | **Bursts at window edges** can reach **2×** the limit |
| Tiny memory, very fast (`INCR` + `EXPIRE` in Redis) | Everyone's window resets at the same moment, which can cause a **rush** |

### Algorithm 2: sliding window log

Store the **timestamp of every request**. To decide, count timestamps within the **last 60 seconds**.

```
User 42's log (sorted set): [12:00:10, 12:00:31, 12:00:47, 12:01:02, 12:01:05]
New request at 12:01:20 → drop entries before 12:00:20 → 4 left → under 5 → allow
```

| Pros | Cons |
|---|---|
| **Exact**: no boundary problem | **Memory heavy**: one entry per request. 1,000 requests/min per user × 1 million users is a lot |
|   | Slower: must trim and count on every request |

### Algorithm 3: sliding window counter

A clever **approximation**: keep counters for the **current** and **previous** fixed windows, and **weight** the previous one by how much of it still overlaps the sliding window.

```
Limit 100/min. Now = 12:01:15 (25% into the current minute)
Previous window (12:00) count = 80
Current window  (12:01) count = 30

Estimated count = 30 + 80 × (1 − 0.25) = 30 + 60 = 90  → under 100 → allow
```

| Pros | Cons |
|---|---|
| **Small memory**: just two counters | An **approximation** (assumes the previous window's requests were spread evenly) |
| **Smooths** the boundary problem very well | Slightly more maths than fixed window |

Cloudflare has described using this method at very large scale, with very small error in practice.

### Algorithm 4: token bucket

A bucket holds up to **B tokens** (the **burst size**). Tokens are added at **R per second** (the **rate**). Each request **takes a token**. No token = rejected.

```
Bucket capacity 10, refill 2 tokens/second

t=0s   bucket: 10   → burst of 10 requests all allowed → bucket: 0
t=1s   bucket: 2    → 2 requests allowed
t=5s   (idle) bucket: 10 again (capped at capacity)
```

You don't need a timer. Store **tokens** and **last refill time**, and on each request calculate how many tokens have been added since:

```
long now = clock.millis();
double refill = (now - lastRefillMs) / 1000.0 * ratePerSecond;
tokens = Math.min(capacity, tokens + refill);
lastRefillMs = now;
if (tokens >= 1) { tokens -= 1; return ALLOW; }
return REJECT;
```

| Pros | Cons |
|---|---|
| **Allows bursts** up to B while keeping the average at R. Matches real user behaviour (a page loads 10 things at once) | Two values to tune (rate and burst) |
| Small memory: two numbers per client |   |
| **Most widely used**: AWS API Gateway, Stripe, Bucket4j, Envoy, Spring Cloud Gateway's Redis limiter |   |

### Algorithm 5: leaky bucket

Requests enter a **queue (the bucket)** and are **processed at a fixed rate**, like water dripping from a hole. If the queue is full, new requests are **dropped**.

```
Incoming (bursty):   ######   #   ####
Queue (capacity 5):  [#####] ← extras dropped
Outgoing (steady):   # # # # # # # #   one every 200 ms
```

| Pros | Cons |
|---|---|
| **Perfectly smooth output**. Protects a downstream that can only handle a steady rate | **No bursts** allowed. Requests wait, adding latency |
| Good for **traffic shaping** (network routers, sending to a fragile partner API) | A burst can **fill the queue** with old requests, delaying fresh ones |

(Some descriptions use "leaky bucket" as a **meter** that rejects rather than queues. Then it behaves much like a token bucket.)

### Comparing the algorithms

| Algorithm | Bursts | Accuracy | Memory per client | Typical use |
|---|---|---|---|---|
| **Fixed window** | Up to **2×** at edges | Low | **1 counter** | Simple quotas ("10,000 calls per day") |
| **Sliding window log** | No | **Exact** | **One entry per request** | Low-volume, strict limits (login attempts) |
| **Sliding window counter** | Smoothed | Very good | **2 counters** | General API limits at scale |
| **Token bucket** | **Yes, up to B** | Good | **2 values** | **Most APIs**: allows short bursts, caps the average |
| **Leaky bucket** | No: smoothed out | Good | A queue | **Shaping** traffic to a steady rate |

**In an interview:** "I'd use a **token bucket**: it allows short bursts, which real clients need, while capping the average rate, and it only needs two numbers per client. For daily quotas, a fixed window counter is enough."

### In Java

| Library | Notes |
|---|---|
| **Bucket4j** | Token bucket, in memory or **distributed** (Redis, Hazelcast, JCache). Very common |
| **Resilience4j RateLimiter** | Limits calls **per instance** (protects a downstream from **your** service) |
| **Spring Cloud Gateway** **`RequestRateLimiter`** | Redis-based token bucket at the gateway |
| **Guava** **`RateLimiter`** | Single-process, smooth rate. Fine for local throttling |

```
Bucket bucket = Bucket.builder()
    .addLimit(Bandwidth.builder()
        .capacity(20)
        .refillGreedy(100, Duration.ofMinutes(1))
        .build())
    .build();

if (bucket.tryConsume(1)) { handle(request); }
else { return ResponseEntity.status(429).header("Retry-After", "1").build(); }
```

### Before/after: how an answer sounds

**Before**

> "We'll limit users to 100 requests a minute."

The interviewer will ask, "Using which algorithm? What happens at the boundary of the minute, and do you allow bursts?"

**After**

> "I'd use a token bucket per API key, with a refill rate of 100 per minute and a burst capacity of 20, so a page that fires several requests at once isn't blocked, but the average can't exceed the limit. It only needs two numbers per key: tokens left and last refill time. A fixed window would allow up to double the limit at the minute boundary; a sliding window log would be exact but stores every request. Over-limit requests get a 429 with Retry-After and rate-limit headers, so good clients can slow down. For daily quotas on partner APIs, a simple fixed window counter is enough."

### Remember this

- Rate limiting caps requests per client per time, protecting the system and **fairness**. Over the limit: **429 + Retry-After**.
- **Fixed window:** simplest, but **2× bursts** at window edges.
- **Sliding window log:** exact, but stores **every request**.
- **Sliding window counter:** two counters, weighted. **Accurate and cheap.**
- **Token bucket:** rate **R**, burst **B**. Allows bursts, caps the average. **The usual choice.**
- **Leaky bucket:** queue drained at a **steady rate**. For **smoothing** traffic.
- Java: **Bucket4j** (distributed), **Resilience4j**, **Spring Cloud Gateway**.

### Quick self-check

A public API uses a fixed window limit of 1,000 requests per minute per key. Monitoring shows a partner regularly sending about 2,000 requests in a few seconds around each minute boundary, causing spikes. Explain why, and suggest a better algorithm.

*(Answer: With a **fixed window**, the partner can use all 1,000 requests at the **end** of one minute (12:00:59) and another 1,000 at the **start** of the next (12:01:00), because the counter **resets** at the boundary, so nearly **2×** the limit lands in a few seconds. Switch to a **sliding window counter** (weights the previous window, so the boundary burst is blocked) or a **token bucket** with a **rate** of 1,000/min and a **small burst capacity** (for example 50), so short bursts are allowed but a 2,000-request spike is not.)*

## Concept 2: Where to Rate Limit, and a Distributed Rate Limiter on Redis

### The idea in one line

Rate limits belong at **several layers**: a coarse limit **at the edge** (per IP, to stop floods), **per user or API key at the gateway** (fairness and plans), and **inside services** (to protect expensive operations and fragile dependencies). With many gateway instances, the counters must be **shared**, usually in **Redis**, and updated **atomically** so concurrent requests can't slip past the limit.

### Simple example: security at an airport

An airport doesn't have just one checkpoint:

- **At the entrance**, staff turn away obvious trouble and limit how many people enter at once (**edge, per IP**).
- **At check-in**, each passenger is allowed **a certain amount of luggage** depending on their ticket (**per user, by plan**).
- **At the boarding gate**, only so many people can board per minute, however many are waiting, because the jet bridge is narrow (**per service / per resource**).

Each check protects something different. And if the airport has **ten check-in desks**, they all need to know you've **already checked in two bags at desk 3**. That's the **shared counter**.

### Where to rate limit

| Layer | Limit by | Protects against | Typical tool |
|---|---|---|---|
| **Edge / CDN / WAF** | **IP address**, country, bot signals | DDoS floods, scrapers, credential stuffing | Cloudflare, AWS WAF, Akamai |
| **API gateway** | **User ID**, **API key**, tenant, plan tier | One client hogging capacity. Enforcing **paid plans** (free = 100/min, pro = 5,000/min) | Spring Cloud Gateway, Kong, AWS API Gateway |
| **Service** | Endpoint, operation cost, per user | Expensive endpoints (search, report export, login, password reset) | Bucket4j, Resilience4j in the service |
| **Outbound to a dependency** | Calls **from your service** to it | Exceeding a **partner's or provider's limit** (for example a payments or SMS API that allows 100/s) | Resilience4j RateLimiter, a leaky-bucket queue |
| **Database / queue consumers** | Concurrency, messages per second | Overloading a shared database | Connection pool limits, consumer concurrency |

#### Choosing the key

| Key | Good for | Watch out |
|---|---|---|
| **IP address** | Anonymous traffic, login pages, DDoS | Many users can share **one IP** (offices, mobile carriers using NAT). Attackers rotate IPs |
| **User ID** | Logged-in users: fair per-person limits | Doesn't help before login |
| **API key / client ID** | Partner and public APIs, **paid plans** | Keys can be shared or leaked |
| **Tenant / organisation** | B2B SaaS: one customer can't starve others | A big tenant may need a bigger limit |
| **Endpoint + user** | Different limits for cheap and expensive operations | More counters |

**Combine them**: for example **per IP** at the edge, **per API key** at the gateway, and a **stricter per-user limit on** **`/login`** (5 attempts per 15 minutes) in the auth service.

#### Cost-based limits

Not all requests cost the same. A search over 10 years of data is much heavier than fetching one product. Charge **more tokens** for expensive calls (`bucket.tryConsume(10)` for a report export), the way GitHub's GraphQL API uses a **points** budget.

### Practice: a distributed rate limiter backed by Redis

#### The problem

```
               ┌──→ Gateway #1  (own memory counter: user42 = 40)
Client ── LB ──┼──→ Gateway #2  (own memory counter: user42 = 35)
               └──→ Gateway #3  (own memory counter: user42 = 38)

Limit is 50/min, but user42 has really made 113 requests.
```

In-memory counters on each instance **don't add up**. Requests are spread across instances, so the real limit becomes **limit × number of instances**. We need **one shared counter** per client: **Redis** is the usual choice because it's fast (sub-millisecond), in memory, and supports **atomic operations**.

#### Race condition 1: read-then-write

The naive version:

```
long count = redis.get("rl:user42");      // both requests read 49
if (count < 50) {
    redis.incr("rl:user42");               // both increment → 51
    allow();                               // both allowed!
}
```

Two gateway instances read **49** at the same moment, both decide "under 50," and both let the request through. Under heavy load, a client can exceed the limit by a lot.

**Fix: never read and then write as separate steps.** Use an **atomic** operation.

#### Fixed window: atomic with INCR

```
long count = redis.incr("rl:user42:" + currentMinute);   // atomic: returns the NEW value
if (count == 1) redis.expire("rl:user42:" + currentMinute, 60);
if (count > 50) reject(); else allow();
```

`INCR` is **atomic** in Redis (Redis runs commands one at a time), so two concurrent requests get **50** and **51**, never both 50.

**Race condition 2:** if the process crashes **between INCR and EXPIRE**, the key **never expires**, and the user is blocked forever. Fix: do both together in a **Lua script** (or `SET key 0 EX 60 NX` first, then `INCR`).

#### Token bucket: atomic with a Lua script

A token bucket needs to **read** tokens and the last refill time, **calculate**, and **write** them back. That must happen as **one atomic step**, so use a **Lua script**: Redis runs the whole script without interleaving other commands.

```
-- KEYS[1] = bucket key, ARGV: capacity, refill per ms, now (ms), cost
local b = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local capacity, rate = tonumber(ARGV[1]), tonumber(ARGV[2])
local now, cost = tonumber(ARGV[3]), tonumber(ARGV[4])
local tokens = tonumber(b[1]) or capacity
local ts = tonumber(b[2]) or now
tokens = math.min(capacity, tokens + (now - ts) * rate)
local allowed = 0
if tokens >= cost then tokens = tokens - cost; allowed = 1 end
redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', now)
redis.call('PEXPIRE', KEYS[1], math.ceil(capacity / rate) * 2)
return { allowed, tokens }
```

| Detail | Why |
|---|---|
| **Lua script** | Read, calculate and write as **one atomic step**: fixes the read-then-write race |
| **`PEXPIRE`** in the same script | Idle buckets are cleaned up, with no crash gap |
| **Return remaining tokens** | To fill the `RateLimit-Remaining` header |
| **Pass** **`now`** **carefully** | Gateways' clocks differ (Day 10). Either use **Redis's own clock** (`redis.call('TIME')`) inside the script, or accept small skew |

In Java, you don't have to write this yourself: **Bucket4j's Redis integration** (Lettuce, Redisson or Jedis) and **Spring Cloud Gateway's** **`RedisRateLimiter`** both run an atomic Lua script like this.

#### Sliding window log: atomic with a sorted set

```
MULTI
  ZREMRANGEBYSCORE rl:user42  0  (now - 60000)      -- drop old entries
  ZADD             rl:user42  now  requestId        -- add this request
  ZCARD            rl:user42                        -- count
  PEXPIRE          rl:user42  60000
EXEC
-- if count > limit → reject (and optionally ZREM this request)
```

Exact, but memory grows with traffic. Use it only for **low-volume, strict** limits like login attempts.

#### Making it fast and reliable

| Concern | Solution |
|---|---|
| **Latency**: one Redis round trip per request | Redis is sub-millisecond in the same zone. Use **pipelining** and connection pools |
| **Hot keys**: one huge client hammers one Redis key | **Redis Cluster** spreads different keys across nodes. For a single huge client, split its bucket into **N sub-keys** and give each instance a share |
| **Very high volume** | **Local + global**: each instance takes a **batch of tokens** from Redis (for example 100 at a time) and spends them locally. Far fewer Redis calls, at the cost of slight inaccuracy |
| **Redis is down** | Decide in advance: **fail open** (allow requests, keeping a local in-memory limit as a backstop) for most APIs, or **fail closed** (reject) for security-sensitive limits like login attempts |
| **Redis failover** | Replicas are asynchronous, so a failover may **lose recent counts**. For rate limiting, a little inaccuracy is acceptable |
| **Clock skew** | Use Redis's `TIME` inside the script, so all instances share one clock |
| **Multi-region** | Usually **limit per region** (separate Redis per region), and divide the global limit between regions. A global counter across regions adds too much latency |

#### The whole design, in one picture

```
Client ──→ Edge/WAF (per-IP flood protection)
       ──→ Gateway instances (many) ──Lua script, atomic──→ Redis Cluster
                │                        key = rl:{apiKey}:{route}
                │                        token bucket: rate + burst per plan
                ├─ allowed  → route to service, add RateLimit-* headers
                └─ rejected → 429 + Retry-After
       Fallback if Redis is unreachable: local per-instance bucket (fail open)
```

### Before/after: how an answer sounds

**Before**

> "Each gateway instance keeps a counter per user in memory."

The interviewer will ask, "With 10 gateway instances behind a load balancer, what's the real limit?"

**After**

> "Counters must be shared, or the real limit becomes the limit times the number of instances, so I'd keep a token bucket per API key and route in Redis Cluster. Reading and updating the bucket is one Lua script, so two concurrent requests can't both see the last token; that fixes the read-then-write race, and the script sets the expiry in the same step so no key is left without a TTL. It uses Redis's own clock to avoid skew between gateways. If Redis is unreachable, we fail open with a local per-instance limit as a backstop, except for login attempts, which fail closed. For very high-volume clients, instances can fetch tokens in batches to cut Redis calls. Per-IP limits sit at the edge, plan-based limits at the gateway, and stricter per-endpoint limits in services like auth."

### Remember this

- Limit at **several layers**: **edge** (per IP), **gateway** (per user/API key/plan), **service** (expensive endpoints), **outbound** (respect partners' limits).
- Pick keys carefully: **IP** (shared NAT problems), **user**, **API key**, **tenant**, **endpoint**. Consider **cost-based** tokens.
- In-memory counters on many instances **don't add up**. Share them in **Redis**.
- **Race condition:** read-then-write lets concurrent requests exceed the limit. Use **atomic** operations: `INCR`, or a **Lua script** for token buckets.
- Set **expiry in the same atomic step**. Use **Redis** **`TIME`** to avoid clock skew.
- Plan for **Redis down** (fail open with a local backstop, or fail closed for security), **hot keys**, and **multi-region** (limit per region).

### Quick self-check

A rate limiter on Redis uses this logic per request: `GET count; if count < 100 then INCR count`. Under load tests with 20 gateway instances, clients regularly get 130 to 150 requests through per minute. Explain why, and fix it.

*(Answer: **Read-then-write race**: many gateway instances `GET` the same value (say 99) at the same moment, all decide it's under 100, and all `INCR`, so dozens of requests pass the check together. Fix: make the check-and-update **atomic**. For a fixed window, call **`INCR`** **first** and compare the **returned** value (`if INCR(key) > 100 → reject`), setting the expiry atomically (Lua script, or `SET NX EX` before INCR). For a token bucket, put the whole read-calculate-write in **one Lua script**, which Redis runs without interleaving other commands. Libraries like **Bucket4j's Redis backend** or **Spring Cloud Gateway's RedisRateLimiter** already do this.)*

## Concept 3: Circuit Breaker (Closed, Open, Half-Open)

### The idea in one line

A **circuit breaker** sits around calls to a dependency and **watches for failures**. When too many calls fail or are too slow, it **opens** and **stops calling** the dependency for a while, **failing fast** (or using a fallback) instead of waiting on something that's broken. After a pause, it lets **a few test calls** through (**half-open**) to see whether the dependency has recovered.

### Simple example: the fuse box at home

A faulty kettle starts drawing too much current. Without a fuse, the wires **overheat** and could start a fire across the whole house. With a fuse (a **breaker**), the circuit **trips**: power to that circuit is cut **instantly**, and the rest of the house is safe.

You don't keep trying to boil the kettle while the breaker is off. Later, you **flip the breaker back** to test. If the fault is fixed, power stays on. If not, it **trips again** straight away.

A software circuit breaker does the same for calls to a failing service: **trip, wait, test, then reset or trip again**.

### Why it's needed

When a dependency is failing or very slow, callers that keep trying make everything worse:

| Without a circuit breaker | Effect |
|---|---|
| Every request **waits for the timeout** (say 2 s) before failing | Users wait 2 s for an error |
| Threads and connections are **held** while waiting | The caller runs out of threads and **stops serving everything**, including requests that don't need the broken dependency (**cascading failure**) |
| Callers **keep sending** traffic to the struggling service | It gets **no chance to recover** |
| Retries multiply the load (Concept 5) | A small problem becomes an outage |

With a circuit breaker, once the dependency is clearly broken, calls **fail in microseconds**, threads are freed, the dependency gets **breathing room**, and the caller can serve a **fallback**.

### The three states

```
                failure rate ≥ threshold
     ┌────────────┐ ───────────────────────────→ ┌────────────┐
     │   CLOSED   │                               │    OPEN    │
     │ calls pass │                               │ calls fail │
     │  through,  │ ←──────┐                      │    fast    │
     │  counted   │        │                      └────────────┘
     └────────────┘        │                            │
                           │ test calls succeed         │ wait duration
                           │                            │ (e.g. 30 s)
                      ┌────────────┐                    │
                      │ HALF-OPEN  │ ←──────────────────┘
                      │ a few test │
                      │ calls pass │ ── test calls fail ──→ back to OPEN
                      └────────────┘
```

| State | Behaviour | Moves to... |
|---|---|---|
| **Closed** (normal) | All calls go through. Successes, failures and slow calls are **recorded** in a sliding window | **Open**, when the failure or slow-call rate passes the threshold |
| **Open** (tripped) | Calls are **rejected immediately** without contacting the dependency. A fallback runs, or an error is returned | **Half-open**, after a wait (for example 30 s) |
| **Half-open** (testing) | A **small number** of trial calls are allowed through | **Closed** if they succeed. **Open** again if they fail |

**Naming trap:** like an electrical circuit, **closed = working** (current flows), **open = broken** (no current). Interviewers sometimes check that you know this.

### What counts as a failure

| Counted as a failure | Usually not |
|---|---|
| **Timeouts** | **Business errors** (card declined, not found, validation errors): the dependency is working fine |
| Connection refused / reset | 4xx caused by **your** bad input |
| **HTTP 5xx** |   |
| **Slow calls** above a threshold (for example over 1 s), even if they eventually succeed |   |

Counting **slow calls** is important: a dependency that answers in 10 seconds is often **worse** than one that fails instantly (Concept 6).

### Configuring one in Java (Resilience4j)

```
CircuitBreakerConfig config = CircuitBreakerConfig.custom()
    .slidingWindowType(SlidingWindowType.COUNT_BASED)
    .slidingWindowSize(50)                       // look at the last 50 calls
    .minimumNumberOfCalls(20)                    // don't judge on 2 calls
    .failureRateThreshold(50)                    // open at 50% failures...
    .slowCallDurationThreshold(Duration.ofSeconds(1))
    .slowCallRateThreshold(60)                   // ...or 60% slower than 1 s
    .waitDurationInOpenState(Duration.ofSeconds(30))
    .permittedNumberOfCallsInHalfOpenState(5)
    .ignoreExceptions(CardDeclinedException.class) // business errors don't count
    .build();
```

With Spring Boot, an annotation and a fallback method:

```
@CircuitBreaker(name = "recommendations", fallbackMethod = "popularProducts")
public List<Product> recommendationsFor(String userId) {
    return recommendationClient.get(userId);
}

private List<Product> popularProducts(String userId, Throwable t) {
    return popularProductsCache.top(10);       // degraded but useful answer
}
```

| Setting | What it controls | Too low | Too high |
|---|---|---|---|
| **Sliding window size** | How many recent calls (or seconds) are judged | Trips on a few random errors | Slow to notice a real outage |
| **Minimum calls** | Calls needed before judging | Trips at night on 1 failure out of 2 | Low-traffic services never trip |
| **Failure / slow-call threshold** | Percentage that trips it | Trips too easily | Keeps calling a broken service |
| **Wait in open state** | How long before testing again | Hammers a recovering service | Stays degraded long after recovery |
| **Half-open trial calls** | How many tests before deciding | One unlucky call decides | Floods a fragile service |

### Fallbacks: what to do when the breaker is open

| Fallback | Example |
|---|---|
| **Cached or stale data** | Last known product price, last known stock level marked "may be out of date" |
| **A sensible default** | Generic "popular products" instead of personal recommendations |
| **Leave it out** | Product page without reviews |
| **Queue the work for later** | "We'll email your receipt shortly," with the request saved to a queue |
| **A clear, fast error** | "Payment is temporarily unavailable, please try again in a minute." Better than a 30-second spinner |

**Don't invent data** where it matters: for **payments or stock**, a fast honest error is safer than a fake success.

### Where circuit breakers live

| Place | Example |
|---|---|
| **In the caller's code** | Resilience4j (Java), Polly (.NET). Older Java systems used **Netflix Hystrix**, which is no longer developed |
| **In a service mesh / proxy** | Envoy and Istio **outlier detection** removes failing instances from load balancing, plus connection and request limits (Day 12) |
| **At the gateway** | Spring Cloud Gateway's `CircuitBreaker` filter on a route |

A mesh works **per instance** (eject a bad pod), while an app-level breaker works **per dependency** and can run **business-aware fallbacks**. Many systems use both.

### Common mistakes

| Mistake | Problem |
|---|---|
| **One breaker for a whole service** with many endpoints | One broken endpoint trips calls to healthy ones. Use one per dependency or per important operation |
| **Counting business errors** as failures | "Card declined" spikes trip the breaker on a healthy payment service |
| **No timeout** on the wrapped call | Slow calls hold threads **before** the breaker can judge them. Always pair breakers with **timeouts** |
| **No monitoring** of breaker state | Nobody notices the system has been running on fallbacks for hours. **Alert** when a breaker opens |
| **Breaker inside a retry loop** the wrong way round | Retries should sit **inside** the breaker's view, so rejected calls aren't retried endlessly. In Resilience4j, the usual order is Retry wrapping CircuitBreaker, wrapping TimeLimiter, with retries **not** triggered by "call not permitted" |

### Before/after: how an answer sounds

**Before**

> "If the recommendation service is down, the call will just fail."

The interviewer will ask, "After how long? And what happens to your threads while 1,000 requests a second each wait for a timeout?"

**After**

> "Calls to Recommendations have a 300 ms timeout and a Resilience4j circuit breaker. It looks at the last 50 calls and opens if half fail or most are slower than a second, ignoring business errors. When open, calls fail in microseconds and we show popular products from a cache instead, so product pages stay fast and our threads aren't tied up. After 30 seconds it goes half-open and lets 5 trial calls through; if they succeed it closes, otherwise it opens again. We alert when it opens, and Istio's outlier detection also ejects individual bad pods."

### Remember this

- A **circuit breaker** stops calling a failing dependency, **fails fast**, and gives it time to recover.
- **Closed** = normal, counting. **Open** = rejecting immediately. **Half-open** = a few trial calls decide.
- Count **timeouts, connection errors, 5xx and slow calls**. Don't count **business errors**.
- Always pair it with **timeouts** and a **fallback**: cached data, defaults, leave it out, queue for later, or a fast clear error.
- Tune **window size, minimum calls, thresholds, open wait, and half-open trials**.
- Use one breaker **per dependency or operation**, **monitor** its state, and use mesh **outlier detection** for bad instances.
- Java: **Resilience4j** (Hystrix is retired).

### Quick self-check

The Product Service calls the Reviews Service with a 10-second timeout and no circuit breaker. When Reviews becomes very slow, product pages stop loading entirely, even though most of the page doesn't need reviews. Explain what's happening and how you'd fix it.

*(Answer: Each product page request **waits up to 10 seconds** on Reviews, holding a **thread** (and connection) the whole time. At high traffic, the Product Service's thread pool fills with requests stuck on Reviews, so it **can't serve anything**: a **cascading failure** from an optional feature. Fix: a **short timeout** (for example 300 ms); a **circuit breaker** that opens on a high **slow-call or failure rate**, so calls fail instantly while Reviews is struggling; a **fallback** that renders the page **without reviews** (or with cached ones); and a **bulkhead** (Concept 4) limiting how many threads can be used for Reviews calls at once. Alert when the breaker opens.)*

## Concept 4: Bulkhead (Isolating Resources So One Failure Doesn't Sink Everything)

### The idea in one line

A **bulkhead** splits shared resources (threads, connections, instances, even whole clusters) into **separate compartments**, so a problem in one part (a slow dependency, a noisy customer, a heavy feature) can only use up **its own compartment**, and everything else **keeps working**.

### Simple example: a ship's hull

Ships are divided into **watertight compartments** by walls called **bulkheads**. If the hull is breached, water floods **one compartment**, and the doors seal it off. The ship **stays afloat** because the other compartments are dry.

A ship with **one big open hull** sinks from a single hole.

Software is the same. If every feature shares **one thread pool**, one slow dependency can fill it, and the whole service **sinks**.

### The problem: shared pools

```
Product Service: one shared pool of 200 threads

  Requests needing Catalogue   ──┐
  Requests needing Pricing     ──┼──→ [ 200 threads ]
  Requests needing Reviews     ──┘

Reviews becomes slow (5 s per call):
  → Reviews requests pile up and hold threads
  → after a few seconds, ALL 200 threads are waiting on Reviews
  → Catalogue and Pricing requests can't get a thread → the whole page fails
```

One slow, **optional** dependency took down the entire service. This is the **cascading failure** from Concept 3, and the circuit breaker alone may not trip fast enough to prevent it.

### With bulkheads

```
Product Service:

  Catalogue calls  ──→ [ pool: 80 threads ]
  Pricing calls    ──→ [ pool: 80 threads ]
  Reviews calls    ──→ [ pool: 20 threads ]   ← if this fills up, extra Reviews
                                                 calls are rejected immediately
Reviews is slow → only its 20 slots fill → Catalogue and Pricing are unaffected
```

### Kinds of bulkheads

| Level | What's separated | Example |
|---|---|---|
| **Thread pools / concurrency limits** | Threads or concurrent calls **per dependency** | At most 20 concurrent calls to Reviews |
| **Connection pools** | DB or HTTP connections per use | Separate DB pools for the **API** and for **batch jobs**, so a big export can't take every connection |
| **Separate instances** | Deploy the same service twice, for different traffic | One deployment for **customer checkout**, another for **internal admin and reports** |
| **Per-tenant isolation** | Resources per customer group | **Big customers** on their own cells or clusters, so one tenant's spike can't hurt others |
| **Cells (cell-based architecture)** | Full copies of the stack, each serving a **subset of users** | AWS and others split services into **cells**; a bad deploy or failure hits **one cell**, not everyone |
| **Queues / consumer groups** | Separate queues per priority or type | Payment events on their own topic and consumers, not behind millions of analytics events |
| **Availability zones / regions** | Physical infrastructure | Failure of one zone leaves the others running (Concept 8) |

### Bulkheads in Java

#### Resilience4j: semaphore bulkhead (limit concurrent calls)

```
BulkheadConfig config = BulkheadConfig.custom()
    .maxConcurrentCalls(20)                 // at most 20 calls to Reviews at once
    .maxWaitDuration(Duration.ofMillis(10)) // wait at most 10 ms for a slot, then reject
    .build();

@Bulkhead(name = "reviews", fallbackMethod = "noReviews")
@CircuitBreaker(name = "reviews", fallbackMethod = "noReviews")
public List<Review> reviewsFor(String productId) { return reviewsClient.get(productId); }
```

#### Resilience4j: thread pool bulkhead (separate threads)

```
ThreadPoolBulkheadConfig tp = ThreadPoolBulkheadConfig.custom()
    .coreThreadPoolSize(10)
    .maxThreadPoolSize(20)
    .queueCapacity(10)                      // small queue: fail fast rather than pile up
    .build();
```

|   | Semaphore bulkhead | Thread pool bulkhead |
|---|---|---|
| How it works | Counts concurrent calls on the **caller's** thread | Runs calls on a **separate pool** of threads |
| Overhead | **Very low** | Extra threads and context switching |
| Protects against | Too many concurrent calls | Also isolates **blocking** calls from the caller's threads, and supports timeouts on them |
| Good with | Reactive / non-blocking code, virtual threads | Classic blocking clients |

#### Separate connection pools

```
# Two DataSources: the API can never be starved by batch jobs
spring.datasource.api.hikari.maximum-pool-size=40
spring.datasource.batch.hikari.maximum-pool-size=5
```

#### A note on virtual threads (Java 21+)

Virtual threads make **threads** cheap, so you may not run out of threads any more. But the **downstream** still has limits: you can now send **10,000 concurrent calls** to a struggling Reviews Service instead of 200. **Concurrency limits (semaphore bulkheads) matter even more** with virtual threads.

### Sizing a bulkhead

A useful rule is **Little's law**: **concurrent calls needed = requests per second × average latency (in seconds)**.

```
Reviews: 200 requests/s × 0.05 s typical latency = 10 concurrent calls normally
Give headroom for spikes: limit ≈ 20 to 30
If Reviews slows to 2 s: 200 × 2 = 400 needed → the bulkhead caps it at 20-30
→ extra calls are rejected fast and use the fallback, instead of eating the whole service
```

| Too small | Too large |
|---|---|
| Normal traffic gets rejected | Doesn't protect anything: a slow dependency still fills it, along with everything else |

### Bulkheads for noisy neighbours (multi-tenant)

In a SaaS system, one customer running a huge import can slow **everyone**. Options:

| Technique | Detail |
|---|---|
| **Per-tenant rate limits** | Concept 2 |
| **Per-tenant concurrency limits** | At most N concurrent jobs per tenant |
| **Separate queues** by tier or tenant | Big tenants' jobs don't block small tenants' jobs |
| **Shuffle sharding** | Each tenant is assigned to a **random small set** of workers. Two tenants rarely share **all** their workers, so one bad tenant affects very few others. Used by AWS (Route 53) |
| **Dedicated cells** for the largest tenants | Full isolation for those who need (and pay for) it |

### Bulkhead + circuit breaker + timeout: how they fit together

| Pattern | Protects against | Answers the question |
|---|---|---|
| **Timeout** | A single call hanging | "How long will I wait for **this** call?" |
| **Bulkhead** | Too many calls waiting **at once** | "How much of **my** capacity can this dependency use?" |
| **Circuit breaker** | Calling something that's **clearly broken** | "Should I call it **at all** right now?" |
| **Fallback** | Users seeing errors | "What do I return **instead**?" |

They're used **together**: the timeout bounds each call, the bulkhead bounds the total, the breaker stops calls once failures are obvious, and the fallback keeps the user experience reasonable.

### Before/after: how an answer sounds

**Before**

> "The service has a thread pool of 200, which is plenty."

The interviewer will ask, "What happens to those 200 threads when one of your five dependencies starts taking 5 seconds per call?"

**After**

> "Each dependency gets its own bulkhead, so no single one can take all the capacity. Reviews, which is optional, is limited to about 25 concurrent calls, sized with Little's law: 200 requests a second times 50 ms is 10, plus headroom. If Reviews slows down, only those 25 slots fill; extra calls are rejected in milliseconds and the page renders without reviews, while Catalogue and Pricing keep their own capacity. Batch jobs use a separate, small database pool so they can't starve the API, and our largest tenants run in their own cell. Bulkheads work alongside per-call timeouts and a circuit breaker on each dependency."

### Remember this

- A **bulkhead** splits resources into **compartments**, so one failure only uses up **its own share**.
- Shared pools let one slow dependency cause a **cascading failure** across the whole service.
- Levels: **concurrency/thread pools, connection pools, separate deployments, per-tenant limits, cells, queues, zones and regions**.
- Resilience4j: **semaphore** bulkhead (cheap concurrency limit) or **thread-pool** bulkhead (separate threads).
- **Virtual threads** don't remove the need: the **downstream** still has limits.
- Size with **Little's law**: **rate × latency**, plus headroom.
- Combine **timeout + bulkhead + circuit breaker + fallback**.

### Quick self-check

A reporting feature and the customer-facing API run in the same Spring Boot service and share one HikariCP pool of 30 connections. Every month-end, finance runs large exports and customers see timeouts. What's happening, and give two ways to fix it.

*(Answer: The exports run **long queries** that hold many of the **30 shared connections**, so customer requests **wait for a connection** and time out: there's **no bulkhead** between them. Fix 1: **separate connection pools**: for example 40 for the API and a small pool of 5 for reports, so exports can never take the API's connections (and use a **read replica** for reports). Fix 2: **separate deployments**: run reporting as its **own service or instance** (or move it to a data warehouse, Day 12), so it can't affect customer traffic at all. Adding a **concurrency limit** on exports and running them off-peak also helps.)*

## Concept 5: Timeouts, Retries, and Exponential Backoff with Jitter

### The idea in one line

Every remote call needs a **timeout** so it can't hang forever, and **retries** can hide brief glitches. But retries **add load at exactly the moment a service is struggling**, so without **limits, backoff, jitter, retry budgets and circuit breakers**, they turn a small slowdown into a **full outage**. That's today's "done when" question.

### Simple example: a queue at the post office

The post office has one clerk, and on a normal day the queue moves fine. One morning the clerk's computer is slow, so each customer takes **twice as long**.

- **Patient customers** wait, and the queue gets longer, but it clears by lunchtime.
- **Impatient customers** give up after 5 minutes, then **rejoin at the back** of the queue, and tell **two friends** to queue as well "in case." The queue now has **three times** as many people, the clerk is still slow, and nobody is ever served.

The slow computer was the **trigger**. The **retries** caused the collapse.

### Part 1: timeouts

#### Why every call needs one

Without a timeout, a call to a hung service can wait **minutes or forever**, holding a thread, a connection, and memory. Many HTTP clients' defaults are **infinite** or very long.

#### Kinds of timeout

| Timeout | What it limits | Typical value |
|---|---|---|
| **Connect timeout** | Establishing the TCP connection | Short: **100 ms to 1 s** (same region) |
| **Read / response timeout** | Waiting for the response after sending | Based on the dependency's **p99 latency**, plus a margin |
| **Connection pool wait** | Waiting for a free connection from the pool | Short, so pool exhaustion fails fast |
| **Overall request deadline** | The whole operation, including retries | The **user-facing budget** (for example 2 s for a page) |

```
// Java 11+ HttpClient
HttpClient client = HttpClient.newBuilder()
    .connectTimeout(Duration.ofMillis(500))
    .build();
HttpRequest req = HttpRequest.newBuilder(uri)
    .timeout(Duration.ofMillis(800))          // response timeout
    .build();
```

#### Choosing a value

- Look at the dependency's **latency percentiles**. If p99 is 200 ms, a timeout around **400 to 500 ms** catches real problems without cutting off normal slow requests.
- **Too long:** threads pile up while a dependency is sick (Concept 4).
- **Too short:** you cancel requests that would have succeeded, then retry them, **adding** load.

#### Deadline propagation

```
User → Gateway (budget 2,000 ms) → Order (remaining 1,800 ms) → Pricing (remaining 1,500 ms)
```

Pass the **remaining time** down the chain (gRPC does this with **deadlines** built in). If only 50 ms are left, Pricing shouldn't start a 300 ms database query: the caller has already given up. Without this, deep services keep doing **work nobody is waiting for**.

### Part 2: retries (recap from Day 11)

| Rule | Why |
|---|---|
| Retry only **transient** errors: connection errors, timeouts, 503, 429 (after `Retry-After`) | 4xx and business errors fail the same way every time |
| Retry only **idempotent** operations, or use **idempotency keys** | Otherwise retries create duplicates |
| **Limit** attempts (2 or 3 total is usually plenty) | More attempts rarely help and add load |
| **Exponential backoff** with a cap | Gives the dependency time to recover |
| **Jitter** | Spreads retries out so clients don't retry in sync |
| Stay within the **overall deadline** | No point retrying after the user has gone |

#### Jitter, in more detail

```
No jitter:     every client retries at exactly 100 ms, 200 ms, 400 ms → synchronised spikes
Full jitter:   wait = random(0, min(cap, base × 2^attempt))
Equal jitter:  wait = half of that + random(0, other half)
```

AWS's well-known analysis found **full jitter** spreads load best and finishes the total work fastest. Resilience4j's `ofExponentialRandomBackoff` does a version of this for you.

### Part 3: why retries can make an outage worse (today's "done when")

#### 1. Retries multiply load just when capacity is lowest

```
Normal:        1,000 requests/s → service handles them fine (capacity 1,200/s)

Slowdown:      capacity drops to 800/s → 20% of requests time out
With 3 retries per failure:
               1,000 original + retries of the failing ones
               → load climbs towards 2,000+/s
               → MORE requests time out → MORE retries → capacity collapses
```

A service that was **slightly overloaded** (needed 25% more capacity) becomes **massively overloaded**. This is a **retry storm**, and it can keep the service down **even after** the original cause is fixed, because the backlog of retries is so large (a **metastable failure**).

#### 2. Retries multiply across layers

```
Gateway (3 attempts) → Service A (3 attempts) → Service B (3 attempts) → Database

1 user request → up to 3 × 3 × 3 = 27 calls to the database
```

Each layer thinks it's being helpful. Together, they send **27 times** the load to the service at the bottom, which is usually the one that's struggling.

#### 3. Timeouts that are too short cause retries of work that was going to succeed

The original request is **still running** on the server when the client gives up and sends another. Now the server does the work **twice**, and the first result is thrown away.

#### 4. Synchronised retries create waves

Without jitter, thousands of clients that failed together retry together, hitting the recovering service with **spike after spike** (the **thundering herd**).

#### 5. Retries add duplicates

Retrying non-idempotent operations creates **double orders and double charges** (Day 11), which then need cleaning up during the incident.

### How to prevent it

| Technique | How it helps |
|---|---|
| **Retry at one layer only** | Usually the layer closest to the failing call, or the outermost one. Others **don't retry**. Stops 3 × 3 × 3 multiplication |
| **Retry budgets** | Retries may add at most, say, **10%** extra traffic. When the budget is used up, failures are **not retried**. Envoy and gRPC support this, and Google's SRE practice describes per-client retry ratios |
| **Few attempts** | 2 or 3 total, not 10 |
| **Exponential backoff + jitter** | Spreads retries over time instead of in waves |
| **Circuit breakers** (Concept 3) | Once failure is obvious, **stop calling** entirely, so retries stop too |
| **Respect** **`Retry-After`** **and 429/503** | Let the overloaded server tell you **when** to come back |
| **Deadlines / overall timeouts** | Never retry after the caller has given up. Propagate the remaining time |
| **Don't retry on overload signals** | If the server says "I'm overloaded" (503 with a specific header, or a gRPC `RESOURCE_EXHAUSTED`), back off rather than retry immediately |
| **Server-side load shedding** (Concept 6) | The server rejects excess work **cheaply** instead of slowly timing out |
| **Idempotency** | So the retries that do happen are safe |
| **Sensible timeouts** | Based on real latency percentiles, not guesses |

#### A safe retry policy, put together

```
Calls from Order Service → Pricing Service:

timeout per attempt:  400 ms   (Pricing p99 ≈ 180 ms)
overall deadline:     1,000 ms (or less if the incoming request has less left)
attempts:             2 total (1 retry), only for connect errors, 503, timeouts
backoff:              100 ms base, ×2, full jitter
retry budget:         retries ≤ 10% of requests (else no retry)
circuit breaker:      opens at 50% failures or slow calls over 50 calls
no retries:           at the gateway or in Pricing's own calls to its database
```

### Before/after: how an answer sounds

**Before**

> "We'll add retries so temporary failures don't affect users."

The interviewer will ask, "What happens when the downstream service is overloaded and every caller retries three times?"

**After**

> "Retries add load at exactly the moment a service has least capacity: if it's slightly overloaded and every failure is retried three times, load can double and it collapses into a retry storm, sometimes staying down after the original cause is gone. Retries also multiply across layers: three layers retrying three times is 27 calls at the bottom. So I'd retry at one layer only, at most once or twice, only for transient errors and idempotent calls, with exponential backoff and full jitter, inside an overall deadline that's propagated downstream. A retry budget caps retries at around 10% of traffic, a circuit breaker stops calls entirely when failures are obvious, clients respect 429 and Retry-After, and the server sheds excess load cheaply rather than timing out slowly."

### Remember this

- **Every remote call needs a timeout**: connect, response, pool wait, and an **overall deadline**. Base them on **latency percentiles**.
- **Propagate deadlines** so deep services don't do work nobody is waiting for.
- Retry only **transient** errors on **idempotent** calls, **2 or 3 attempts**, **exponential backoff + full jitter**.
- **Why retries make outages worse:** they **add load when capacity is lowest** (retry storms, metastable failure), **multiply across layers** (27×), **duplicate work** cut off by short timeouts, arrive in **synchronised waves**, and create **duplicates**.
- **Prevent it:** retry at **one layer**, **retry budgets**, **circuit breakers**, respect **429/Retry-After**, **deadlines**, server-side **load shedding**, and **idempotency**.

### Quick self-check

During a database slowdown, a team sees their Order Service receiving 4× its normal request rate, even though user traffic is flat. After the database recovers, the Order Service stays overloaded for another 20 minutes. Explain what's happening and what you'd change.

*(Answer: A **retry storm**: as the database slowed, Order Service calls timed out, and callers (the gateway, the BFF, and maybe the client apps) **retried**, possibly at **several layers**, multiplying traffic to 4×. After the database recovered, the **backlog** of queued and retried requests kept the service overloaded: a **metastable failure**. Change: retry at **one layer only**, with **2 attempts max**, **exponential backoff and jitter**, and a **retry budget** (around 10%); add **circuit breakers** so callers stop when failures are obvious; use **deadlines** so expired requests are dropped instead of processed; and add **load shedding** in the Order Service so excess requests are rejected quickly (Concept 6), letting it recover as soon as the database does.)*

## Concept 6: Load Shedding and Graceful Degradation

### The idea in one line

When demand is more than a system can handle, it's better to **serve some requests well** than **all requests badly**. **Load shedding** means **deliberately rejecting** excess or low-priority work, quickly and cheaply. **Graceful degradation** means **turning off non-essential features** so the **core** (browsing, checkout, payments) keeps working.

### Simple example: a restaurant on a very busy night

A restaurant with 20 tables suddenly has 60 people turn up.

- **Bad response:** seat everyone, squeeze in extra chairs, take every order. The kitchen is swamped, **every** meal is an hour late, food comes out cold, and **everyone** leaves unhappy.
- **Load shedding:** the host says, "We're full, the wait is 45 minutes," and **turns some people away politely** at the door. The 20 tables inside get a good meal.
- **Graceful degradation:** the kitchen switches to a **shorter menu** for the night: no complicated desserts, no made-to-order specials. Main courses still come out on time.

Both are **deliberate choices** to protect the experience that matters most.

### Why overloaded systems collapse instead of slowing gently

```
Throughput
   │        ┌──────── ideal: stays at maximum
   │       /
   │      /   ╲
   │     /     ╲   real: throughput FALLS as load grows
   │    /       ╲
   │   /         ╲____
   └──────────────────────→ Offered load
            ↑ capacity
```

| Reason | What happens |
|---|---|
| **Queues grow** | Requests wait longer than clients' timeouts, so the server finishes work **nobody is waiting for** |
| **Retries** | Timed-out clients retry, adding more load (Concept 5) |
| **Resource thrashing** | Too many threads, garbage-collection pauses, memory pressure, lock contention, so each request gets slower |
| **Everything slows equally** | Checkout is as slow as a "recently viewed" widget |

Load shedding **keeps throughput near maximum** by refusing work early instead of accepting work it can't finish.

### Load shedding techniques

| Technique | How it works |
|---|---|
| **Concurrency limit** | Only N requests in flight. Extra ones get an immediate **503** (cheap to reject) |
| **Bounded queues** | Small queues, so requests don't wait longer than they're useful. Reject when full |
| **Drop expired work** | If a request has waited longer than its **deadline** (Concept 5), drop it without processing |
| **Adaptive concurrency limits** | Automatically find the right limit by watching latency (like TCP congestion control). Netflix's **concurrency-limits** library and Envoy's adaptive concurrency filter do this |
| **Priority-based shedding** | Under pressure, reject **low-priority** traffic first |
| **CPU or latency-based** | Start shedding when CPU passes, say, 85%, or p99 latency rises above a target |
| **LIFO under overload** | Some systems serve the **newest** requests first when overloaded, since old ones have probably been abandoned already |

#### Prioritise what to shed

| Priority | Examples | Shed... |
|---|---|---|
| **Critical** | Checkout, payment, login | **Last** |
| **Important** | Product pages, search, basket | Under heavy load |
| **Nice to have** | Recommendations, "recently viewed," reviews | **Early** |
| **Background** | Analytics events, prefetching, batch jobs, crawlers | **First** |

Mark priority in a **request header** (set by the gateway or BFF), so every service knows which requests to drop first. Google's SRE writing describes shedding by **criticality** this way.

#### Cheap rejection matters

Rejecting a request should cost **almost nothing**. If the server has to parse the body, check the database, and build a response before saying no, rejection itself becomes a load. Shed **as early as possible**: at the load balancer, gateway, or the very first filter in the service.

### Graceful degradation

| Feature | Degraded version |
|---|---|
| **Personal recommendations** | Generic "popular products" from a cache |
| **Reviews** | Hidden, or cached reviews from earlier |
| **Live stock count** | "In stock" from a slightly stale cache, with a final check at checkout |
| **Search** | Simpler search (no spelling correction, fewer facets), or category browsing |
| **Real-time prices for many products** | Cached prices, with the **exact** price confirmed at checkout |
| **High-resolution images and video** | Lower resolution |
| **Order confirmation email** | Queued and sent later |
| **Analytics and tracking** | Sampled or paused |

#### How to make degradation possible

| Practice | Detail |
|---|---|
| **Decide in advance** what's core and what's optional | Write it down with the business. "If we can only keep three things working, which three?" |
| **Kill switches** | Feature flags (Day 12) that turn off expensive features **instantly**, by hand or automatically |
| **Fallbacks on every optional call** | Circuit breakers with sensible fallbacks (Concept 3) |
| **Static or cached versions** | A static "store is busy" page, or cached product pages served from the CDN |
| **Design the UI for missing parts** | The page must look fine **without** the reviews section |
| **Test it** | Game days and chaos testing: turn a dependency off on purpose and check that the page degrades as expected |

### Practice: a downstream service is slow (not down)

**Scenario:** the Product Service calls **Pricing** for every product page. Pricing isn't down, but responses have gone from **50 ms to 3 seconds**.

**Why "slow" is worse than "down":**

| Down | Slow |
|---|---|
| Calls fail **instantly** (connection refused) | Calls **hang** until a timeout |
| Threads are freed immediately | Threads and connections are **held** for seconds |
| Circuit breakers trip quickly | Failures look like successes until the timeout. Breakers trip only if **slow calls** are counted |
| Easy to see in monitoring | Errors may stay low while latency and queues climb |

**What should happen, step by step:**

| Step | What happens | Pattern |
|---|---|---|
| 1. **Each call is bounded** | Calls to Pricing time out at **300 ms** (p99 normally ~120 ms) instead of waiting 3 s | **Timeout** (Concept 5) |
| 2. **Pricing can't take all the capacity** | At most ~30 concurrent calls to Pricing. Extra calls are rejected in milliseconds | **Bulkhead** (Concept 4) |
| 3. **Stop calling once it's clearly slow** | The circuit breaker counts calls over 300 ms as **slow**. At 60% slow calls, it **opens** | **Circuit breaker** (Concept 3) |
| 4. **Show something useful** | Product pages use **cached prices** (marked as "price confirmed at checkout"), or hide price-dependent widgets | **Fallback / degradation** |
| 5. **Don't make it worse** | At most **one** retry, with backoff and jitter, within a retry budget. **No retries** while the breaker is open | **Safe retries** (Concept 5) |
| 6. **Protect the core** | Checkout still calls Pricing for the **exact** price (critical path), with its own bulkhead and a longer budget. Low-priority callers (recommendation widgets, crawlers) are **shed first** | **Priority-based shedding** |
| 7. **Let Pricing recover** | With less traffic, Pricing's queues drain. Half-open trial calls test recovery, then the breaker closes | **Half-open** |
| 8. **People are told** | Alerts on Pricing's p99 latency and on the breaker opening. Dashboards show fallback usage | **Monitoring** |

Inside **Pricing** itself, it should also **shed load**: limit concurrency, drop requests whose deadline has passed, and reject low-priority callers first, so it doesn't spend its remaining capacity on work nobody is waiting for.

### Before/after: how an answer sounds

**Before**

> "If Pricing is slow, pages will be a bit slower."

The interviewer will ask, "How much slower, and what happens to your service's threads when every page waits 3 seconds?"

**After**

> "A slow dependency is often worse than a dead one, because it holds our threads instead of failing fast. Calls to Pricing have a 300 ms timeout, a bulkhead of about 30 concurrent calls, and a circuit breaker that counts slow calls; once most calls are slow, it opens and product pages fall back to cached prices with 'confirmed at checkout,' while checkout keeps its own protected path to Pricing for the exact price. We retry at most once within a budget, never while the breaker is open. Under overall overload, we shed by priority: crawlers and recommendation widgets first, checkout last, rejecting at the gateway so rejections are cheap. Pricing itself drops expired requests and limits concurrency so it can recover."

### Remember this

- Overloaded systems **collapse** rather than slow gently: queues, retries and thrashing push throughput **down**.
- **Load shedding:** reject excess work **early and cheaply**: concurrency limits, bounded queues, dropping expired work, **adaptive limits**.
- **Shed by priority:** background and nice-to-have first, **checkout and payments last**. Carry priority in a header.
- **Graceful degradation:** turn off or simplify **optional** features (recommendations, reviews, live counts) to protect the **core**.
- Prepare with **kill switches, fallbacks, cached/static versions, UI that handles missing parts**, and **game days**.
- **Slow is worse than down.** For a slow dependency: **timeout → bulkhead → circuit breaker (counting slow calls) → fallback → limited retries → protect the core → let it recover → alert**.

### Quick self-check

On Black Friday, an online shop's traffic triples. The site doesn't crash, but every page, including checkout, takes 15 seconds, and conversion drops to almost zero. What should the system have done instead?

*(Answer: It accepted **all** the work and served **everyone badly**. Instead: **shed load by priority**: reject or delay bots, crawlers, analytics and background jobs first, then non-essential features, keeping capacity for **browsing and checkout**; use **concurrency limits** and **bounded queues** so excess requests get a quick "busy, please retry" (or a **waiting room** / queue page) rather than a 15-second wait; **degrade gracefully** with kill switches: turn off personal recommendations, live stock counts and reviews, serve product pages from the **CDN cache**, and confirm exact price and stock only at checkout. Plan this before the event, with **load tests** and **pre-scaling**.)*

## Concept 7: Health Checks, Readiness vs Liveness

### The idea in one line

Platforms like Kubernetes and load balancers regularly **ask each instance how it's doing**. A **liveness** check answers "**is this process stuck and in need of a restart?**" A **readiness** check answers "**should this instance receive traffic right now?**" Mixing them up is a classic way to turn a small problem into a **cluster-wide outage**.

### Simple example: a shop assistant

A manager checks on a shop assistant in two different ways:

- **"Are you awake and able to work at all?"** If the assistant has fainted, the manager needs to **call for help** and replace them. That's **liveness**: a stuck process needs a **restart**.
- **"Can you take a customer right now?"** The assistant might be **fine**, but busy restocking, on a short break, or still setting up the till in the morning. The manager simply **sends customers to someone else** for now. That's **readiness**: stop sending traffic, but **don't** replace them.

Calling for help because an assistant is **busy** would be absurd. Yet that's exactly what a badly designed liveness check does.

### The three probes in Kubernetes

| Probe | Question | If it fails |
|---|---|---|
| **Startup** | "Have you finished starting up?" | Keep waiting (up to a limit). Liveness and readiness checks **don't start** until this passes |
| **Liveness** | "Are you alive, or stuck beyond repair?" | Kubernetes **restarts the container** |
| **Readiness** | "Can you handle requests right now?" | The pod is **removed from the Service's endpoints**: no traffic, but **no restart** |

```
livenessProbe:
  httpGet: { path: /actuator/health/liveness, port: 8080 }
  periodSeconds: 10
  failureThreshold: 3          # 3 failures in a row → restart
readinessProbe:
  httpGet: { path: /actuator/health/readiness, port: 8080 }
  periodSeconds: 5
  failureThreshold: 2          # 2 failures → stop sending traffic
startupProbe:
  httpGet: { path: /actuator/health/liveness, port: 8080 }
  periodSeconds: 5
  failureThreshold: 30         # allow up to 150 s to start
```

### What each check should look at

#### Liveness: keep it simple and local

| Should check | Should not check |
|---|---|
| The process can **respond at all** (the web server answers) | **The database** |
| No **deadlock** in a critical component | **Other services** |
| An internal "heartbeat" from the main loop is recent | **Kafka, Redis**, or any other dependency |

**Why not dependencies?** If the database is down and liveness checks the database, **every pod fails liveness** and Kubernetes **restarts all of them**, repeatedly. Restarting doesn't fix the database. It just adds a storm of restarts, cold caches and startup load on top of the outage. A liveness failure should mean "**restarting this pod would help**."

#### Readiness: "can I usefully serve traffic?"

| Can be not ready when... | Example |
|---|---|
| **Still warming up** | Loading caches, JIT warm-up, building a local index |
| **Shutting down** | Graceful shutdown starts: mark not ready **first**, so no new traffic arrives, then finish in-flight requests |
| **Overloaded** (with care) | Temporarily stop receiving new traffic while it catches up |
| **A required local resource is missing** | Its own database connection pool can't connect at all |

**Be careful with dependencies here too.** If **every** pod depends on the same database and marks itself not ready when it's down, **all** pods leave the load balancer, and users get "no healthy upstream" errors instead of your **friendly fallback page** or **cached responses**. Often it's better to **stay ready** and let circuit breakers and fallbacks (Concepts 3 and 6) handle the dependency failure.

**A useful rule:** readiness checks **things specific to this instance**. Problems **shared by all instances** (a shared database down) are handled by **fallbacks and alerts**, not by pulling every pod out of service.

### Spring Boot Actuator

Spring Boot has these built in, and enables them automatically on Kubernetes:

```
management:
  endpoint:
    health:
      probes:
        enabled: true                  # /actuator/health/liveness and /readiness
      group:
        readiness:
          include: readinessState, db  # add db only if needed
```

| Endpoint | Default content |
|---|---|
| `/actuator/health/liveness` | Application's **LivenessState** (CORRECT or BROKEN) only. **No** external checks |
| `/actuator/health/readiness` | Application's **ReadinessState** (ACCEPTING_TRAFFIC or REFUSING_TRAFFIC). You choose what else to add |

Your code can change these states, for example when a fatal internal error happens:

```
AvailabilityChangeEvent.publish(context, LivenessState.BROKEN);       // please restart me
AvailabilityChangeEvent.publish(context, ReadinessState.REFUSING_TRAFFIC); // pause traffic
```

### Graceful shutdown, done properly

```
1. Kubernetes sends SIGTERM (e.g. during a rolling deploy)
2. App marks itself NOT READY → removed from Service endpoints
   (Kubernetes also removes it, but other components take a few seconds to notice,
    so a short preStop sleep of ~5-10 s is common)
3. App stops accepting new connections, finishes in-flight requests
4. App closes Kafka consumers cleanly (commits offsets), closes DB pools
5. Process exits (before terminationGracePeriodSeconds, default 30 s)
```

In Spring Boot: `server.shutdown=graceful` and `spring.lifecycle.timeout-per-shutdown-phase=20s`.

### Health checks outside Kubernetes

| Where | What it does |
|---|---|
| **Cloud load balancers** (AWS ALB/NLB target groups, GCP health checks) | Stop sending traffic to unhealthy targets. Like **readiness** |
| **Auto Scaling groups** | Replace instances that fail health checks. Like **liveness** (so the same warning applies) |
| **Service registries** (Consul, Eureka) | Remove unhealthy instances from discovery (Day 12) |
| **DNS failover** (Route 53 health checks) | Move traffic away from an unhealthy **region** (Concept 8) |
| **Synthetic monitoring** | An outside robot runs real user journeys ("log in, add to basket") every minute. Catches problems no internal check sees |

#### Shallow vs deep health checks

|   | Shallow | Deep |
|---|---|---|
| Checks | Process is up and responding | Also database, cache, downstream services |
| Risk | May miss real problems | **One shared dependency fails → everything marked unhealthy** (cascading removal) |
| Use for | **Liveness**, load balancer routing | **Dashboards, alerts, synthetic checks**, and careful readiness |

Many teams expose a **deep health endpoint for humans and monitoring**, but use **shallow** checks for automatic restart and routing decisions.

### Common mistakes

| Mistake | What happens |
|---|---|
| **Liveness checks the database** | Database blip → all pods restarted → slower recovery, lost in-flight work |
| **Same endpoint for liveness and readiness** | A busy or warming-up pod gets **restarted** instead of just paused |
| **No startup probe** for a slow-starting Java app | Liveness fails during a 60 s startup → restart → never finishes starting (**crash loop**) |
| **Timeouts too tight** | A GC pause or brief CPU spike fails the check, causing needless restarts |
| **Health check does heavy work** | Every 5 s × many pods adds real load |
| **Health endpoint public and detailed** | Leaks internal details. Keep detail internal, or require auth |

### Before/after: how an answer sounds

**Before**

> "We have a health endpoint that checks the database, Redis and Kafka, and Kubernetes uses it for liveness."

The interviewer will ask, "What happens to all your pods when Redis has a 30-second blip?"

**After**

> "Liveness only checks that the process itself is healthy, with no external dependencies, so Kubernetes restarts a pod only if restarting would help, for example after a deadlock. Readiness reflects whether this instance can take traffic: false while warming caches at startup and at the start of graceful shutdown. I'd be careful adding shared dependencies to readiness, because a Redis blip would pull every pod out of service at once; instead, Redis calls have circuit breakers and fallbacks. A startup probe gives the JVM time to boot without liveness killing it. Deep checks of the database, Redis and Kafka feed dashboards and alerts, plus synthetic tests of the checkout journey."

### Remember this

- **Liveness:** "am I stuck?" Failure → **restart**. Keep it **shallow and local**. **Never** check shared dependencies.
- **Readiness:** "can I take traffic now?" Failure → **no traffic, no restart**. Use for **warm-up, shutdown, instance-specific problems**.
- **Startup probe:** protects slow starts (JVMs) from liveness restarts.
- A shared dependency failing should trigger **fallbacks and alerts**, not mass restarts or pulling **every** pod out.
- **Graceful shutdown:** not ready first, finish in-flight work, close consumers and pools, then exit.
- **Shallow** checks for automation. **Deep** checks for dashboards, alerts and **synthetic monitoring**.
- Spring Boot: `/actuator/health/liveness` and `/actuator/health/readiness`.

### Quick self-check

A team's liveness probe calls `/health`, which checks PostgreSQL. During a 2-minute database failover, Kubernetes restarts all 40 pods of the Order Service, and the service takes 10 minutes to recover after the database is back. Explain why, and how you'd change the probes.

*(Answer: The **liveness** probe checked a **shared dependency**. When PostgreSQL failed over, **every** pod failed liveness, so Kubernetes **restarted all 40**. Restarting doesn't fix the database, and the restarts added **cold starts** (JVM warm-up, empty caches, connection pools reconnecting all at once), and probably crash loops while the database was still down, so recovery took far longer. Change: **liveness** checks only the **process itself** (Spring Boot's `/actuator/health/liveness`); **readiness** covers warm-up and shutdown; add a **startup probe** for JVM start time; handle the database outage with **timeouts, circuit breakers and clear errors**, and **alert** on the deep health check instead of restarting.)*

## Concept 8: Redundancy and Failover, Active-Active vs Active-Passive

### The idea in one line

**Redundancy** means having **more than one** of everything important, in **separate failure zones**, so losing one doesn't stop the system. **Failover** is how traffic moves from a failed copy to a working one. In **active-passive**, a standby waits and takes over when the primary fails. In **active-active**, **all copies serve traffic all the time**, and the survivors absorb the failed one's share.

### Simple example: shop staff cover

A shop needs someone at the till at all times.

- **Active-passive:** one person works the till, and a **colleague in the back office** is ready to step in if they fall ill. The colleague isn't serving customers most of the day, so you're paying for **spare capacity** that sits idle, and when the switch happens, there's a **short gap** while they get to the till and log in.
- **Active-active:** **two tills, both open**, each serving half the customers. If one person falls ill, the other serves everyone. **No gap**, and you use both people all day. But the two tills must **agree on stock and the cash count**, which takes coordination, and the remaining person must be able to cope with **double** the queue.

### Redundancy at every level

| Level | Redundant copy | Protects against |
|---|---|---|
| **Instance** | Several pods/VMs behind a load balancer | One process crashing, a bad host |
| **Availability zone (AZ)** | Instances and database replicas spread across **2 or 3 zones** in a region | A data-centre power, cooling or network failure |
| **Region** | A second region (or more) | A whole region failing, a major network or provider problem, disasters |
| **Data** | Replicas, backups, cross-region copies | Hardware loss, corruption, accidental deletion |
| **Dependencies** | Two DNS providers, two CDNs, two payment providers | A third-party outage |

**Common baseline:** run **at least 3 instances across 3 AZs**, with a **multi-AZ database** (synchronous standby or a Raft-based cluster). Multi-region is a bigger step, taken when the business needs it.

#### Avoid hidden single points of failure

| Hidden single point | Example |
|---|---|
| One NAT gateway, one load balancer, one DNS zone | All traffic passes through it |
| A shared config service, secrets store, or identity provider | Every service needs it to start |
| A single Redis or message broker node | Everything depends on it |
| The deployment pipeline | Can't deploy a fix during an incident |
| One person who knows how it works | The "bus factor" |

### Active-passive

```
             ┌──→ [ Region A: ACTIVE ]   serves 100% of traffic
Users ──DNS ─┤         │ replicates data (often async) ↓
             └ ─ ─ ─→ [ Region B: PASSIVE ] standby, ready to take over
```

#### Flavours of standby

| Flavour | State of the standby | Recovery time | Cost |
|---|---|---|---|
| **Backup and restore** | Only **backups** exist. Build everything when needed | **Hours** | Lowest |
| **Pilot light** | Data replicated, core pieces (database) running, **app servers off** | Tens of minutes | Low |
| **Warm standby** | A **scaled-down** but working copy of the whole stack | Minutes | Medium |
| **Hot standby** | A **full-size** copy, running and ready, just not receiving traffic | Seconds to minutes | High (double) |

| Pros | Cons |
|---|---|
| **Simpler**: one place takes writes, so **no write conflicts** | **Standby capacity sits idle** (except pilot light/backups) |
| Easy to reason about consistency | **Failover takes time** (detect, decide, promote, switch DNS) |
|   | Failover is **rarely exercised**, so it often **fails when needed** unless tested regularly |
|   | With async replication, **recent writes can be lost** (see RPO below) |
|   | Risk of **split brain** if the old primary comes back (Day 10): needs fencing |

### Active-active

```
             ┌──→ [ Region A: ACTIVE ]  serves ~50%  ┐
Users ──GSLB ┤                                       ├── data replicated both ways
             └──→ [ Region B: ACTIVE ]  serves ~50%  ┘
   (geo-DNS or anycast routes each user to the nearest healthy region)
```

| Pros | Cons |
|---|---|
| **No idle capacity**: everything serves traffic | **Data is the hard part**: writes in both places can **conflict** |
| **Fast failover**: just stop routing to the failed side | Each side needs **headroom** to take the other's traffic (often run at **≤ 50%** for two regions) |
| **Lower latency**: users served from the nearest region | More complex to build, test, and operate |
| Failover is **exercised constantly**, so it's known to work | Cross-region consistency costs latency (Day 10) |

#### Handling data in active-active

| Approach | How | Fits |
|---|---|---|
| **Partition by user or tenant ("home region")** | Each user's data has **one** home region that takes its writes. Others can read or forward | Most common. Avoids conflicts |
| **Globally consistent database** | Spanner, CockroachDB, YugabyteDB use consensus across regions | Strong consistency, at the cost of **cross-region write latency** |
| **Multi-leader with conflict resolution** | DynamoDB Global Tables, Cassandra multi-DC: write anywhere, resolve conflicts (last-writer-wins, CRDTs) | Data that tolerates conflicts: carts, profiles, counters |
| **Read local, write to one primary region** | All writes go to one region, reads served everywhere | Read-heavy systems. Not fully active-active for writes |

**For money and stock**, choose a **single writer** per item (home region) or a **consensus-backed** database. Last-writer-wins can silently lose a payment or oversell stock.

### RTO and RPO: the two numbers that decide the design

| Term | Meaning | Question for the business |
|---|---|---|
| **RTO** (Recovery Time Objective) | How long until service is **back** | "How long can we be down?" |
| **RPO** (Recovery Point Objective) | How much **recent data** you can afford to **lose** | "How many minutes of orders can we lose?" |

| Target | Design that fits |
|---|---|
| RTO hours, RPO hours | Backup and restore |
| RTO ~30 min, RPO minutes | Pilot light / warm standby, async replication |
| RTO minutes, RPO seconds | Hot standby, fast async replication |
| RTO ~0, RPO ~0 | **Active-active** with **synchronous** or consensus replication (costly in latency) |

**Synchronous** replication to another region gives **RPO = 0** but adds the cross-region round trip (often **tens of milliseconds or more**) to every write. **Asynchronous** is fast but can lose the last few seconds of writes on failover. That's the trade-off.

### How failover actually happens

| Step | Mechanism |
|---|---|
| **Detect** | Health checks, synthetic monitoring, error-rate alarms (Concept 7) |
| **Decide** | **Automatic** (fast, but risk of flapping or split brain) or **human-approved** (slower, safer for region-level failovers) |
| **Move traffic** | **DNS** (Route 53 failover/latency routing, low TTLs), **global load balancers / anycast** (Cloudflare, AWS Global Accelerator, GCP global LB) |
| **Promote data** | Promote the standby database, with **fencing** of the old primary (Day 10) |
| **Scale up** | The surviving side may need to **scale out** quickly, so pre-provision or keep headroom |
| **Fail back** | Re-sync data, then move traffic back **deliberately** (often the riskiest step) |

**DNS caveat:** clients and resolvers may **cache** DNS longer than the TTL, so DNS-based failover can take minutes to fully take effect. Anycast and global load balancers switch faster.

#### Test it regularly

A failover that's never practised is a **hope, not a plan**.

- **Game days:** fail over a region on purpose, during working hours.
- **Chaos engineering:** randomly kill instances (Netflix's Chaos Monkey), or simulate a zone loss.
- **Measure** the real RTO and RPO each time, and fix what was slow.

### Comparing the two

|   | Active-passive | Active-active |
|---|---|---|
| Traffic | Primary only | All sites |
| Idle capacity | Yes (standby) | No, but each site needs **headroom** |
| Failover time | Seconds to hours, depending on standby type | **Near-instant** (stop routing to the failed site) |
| Data conflicts | **None** (one writer) | **Must be designed for** |
| Complexity | Lower | **Higher** |
| Confidence it works | Low unless **tested often** | High: it runs every day |
| Latency for global users | Far users go to one region | Users served from the **nearest** region |
| Good for | Most systems, databases, cost-sensitive setups | Global, high-availability, latency-sensitive services |

**A common real-world mix:** **active-active across AZs within a region** (stateless services across 3 zones, multi-AZ database), plus **active-passive (warm standby) across regions**. Truly active-active **multi-region** is used where the business needs it, often only for the most important services.

### Before/after: how an answer sounds

**Before**

> "We'll deploy to two regions for high availability."

The interviewer will ask, "Active-active or active-passive? How does data replicate, and what happens to writes during failover?"

**After**

> "Within the region, stateless services run as at least three instances across three availability zones, with a multi-AZ database using a synchronous standby, so losing a zone costs nothing. Across regions, the business asked for an RTO of 15 minutes and an RPO under a minute, so I'd use a warm standby: async database replication to a second region with a scaled-down stack, failover via Route 53 health checks with human approval, fencing the old primary before promotion. Full active-active would cut RTO to near zero, but we'd need to handle writes in both regions, for example by giving each customer a home region, and keep each region under 50% load. We'd run failover game days every quarter and measure real RTO and RPO."

### Remember this

- **Redundancy** at every level: **instances, AZs, regions, data, third-party dependencies**. Hunt **hidden single points of failure**.
- Baseline: **3+ instances across 3 AZs** and a **multi-AZ database**.
- **Active-passive:** one serves, standby waits (**backup/restore → pilot light → warm → hot**). Simple, no conflicts, but idle capacity and **untested failovers**.
- **Active-active:** all serve. Fast failover, no idle capacity, lower latency, but **data conflicts** and **headroom** needed.
- Active-active data: **home region per user**, **consensus databases**, or **multi-leader with conflict resolution**. Single writer for **money and stock**.
- **RTO** = how long down. **RPO** = how much data lost. They decide the design. Sync replication: RPO 0, slower writes.
- Failover: **detect, decide, move traffic (DNS/anycast), promote with fencing, scale, fail back**. **Test it** with game days.

### Quick self-check

A company has run active-passive across two regions for three years. When the primary region finally has a major outage, failover takes 4 hours: the standby's configuration is out of date, it can't handle full traffic, and DNS changes take a long time to reach users. What went wrong, and what would you change?

*(Answer: The standby was **never exercised**, so it **drifted**: config and versions weren't kept in sync, it was **under-sized** for full traffic, and DNS TTLs were too long. Changes: deploy to **both regions from the same pipeline**, so the standby always runs the **same version and config**; size it to take full load (or make scaling up **automatic and tested**); use **low DNS TTLs** or a **global load balancer / anycast** for faster switching; and hold regular **failover game days** that measure real **RTO and RPO**. If the business needs faster recovery, move the most important services to **active-active**, so the "standby" serves traffic every day and is known to work.)*

## Day 13 Wrap-up

### Day 13 is complete

You've covered all 8 concepts:

1. Rate limiting algorithms (fixed window, sliding window log and counter, token bucket, leaky bucket)
2. Where to rate limit, and a distributed limiter on Redis (layers, keys, atomic Lua scripts, race conditions, Redis failure)
3. Circuit breaker (closed, open, half-open, what counts as failure, fallbacks, Resilience4j)
4. Bulkhead (separate pools, connection pools, cells, noisy neighbours, Little's law)
5. Timeouts, retries, backoff and jitter (deadlines, retry storms, 27× amplification, retry budgets)
6. Load shedding and graceful degradation (cheap rejection, priority shedding, kill switches, slow vs down)
7. Health checks (liveness vs readiness vs startup, shallow vs deep, graceful shutdown)
8. Redundancy and failover (AZs and regions, active-passive standby types, active-active data, RTO and RPO)

### Practice for the rest of today (about 45 minutes)

- **Design a distributed rate limiter backed by Redis.** Without looking at Concept 2, write:
    - The algorithm you'd use, and the **Redis key** format
    - The **race condition** in a naive version, and how an **atomic** operation or Lua script fixes it
    - How you avoid keys without an expiry, and how you handle **clock skew**
    - What happens if **Redis is down** (fail open or fail closed, and why)
    - How it works with **many gateway instances** and with **two regions**
- **Describe what should happen when a downstream service is slow (not down).** Walk through:
    - Why slow is often **worse** than down
    - The **timeout**, **bulkhead**, **circuit breaker** and **fallback** you'd use, with numbers
    - How retries are limited, and how the **core** flow (checkout) is protected
    - What the slow service itself should do to recover
- **Explain, in under two minutes, why retries can make an outage worse and how to prevent it.** Say it out loud.
- Write your one-page notes, one line per concept.

### You're done with Day 13 when

You can explain why retries can make an outage worse, and how to prevent that.
