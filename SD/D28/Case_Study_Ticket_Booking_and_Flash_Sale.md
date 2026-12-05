# System Design Study Notes

**Day 28: Case Study, Ticket Booking and Flash Sale**

## Syllabus for Day 28: Case Study, Ticket Booking and Flash Sale

Today's case study is the one where everything happens **at once**: a stadium concert goes on sale at 10:00, or a limited sneaker drop opens, and **millions of people** arrive in the same minute for **a few thousand items**. Day 20 gave you the low-level tools (atomic updates, holds, single writers). Today is the **whole system**: protecting it from the spike with a **virtual waiting room**, controlling inventory under **extreme contention**, stopping **bots** and **duplicate orders**, **pre-warming** for the moment of the sale, and handling **payment failures** so held items return to sale.

Week 4 rhythm:

- **15 min:** read the problem and write down requirements and numbers.
- **45 min:** design it on your own, on paper, with no references.
- **30 min:** compare with a reference solution (Alex Xu, Hello Interview, or ByteByteGo) and note what you missed.
- **30 min:** write a one-page summary with the key trade-offs.

### Focus

- Inventory control under extreme contention
- Hold-and-confirm flow with expiry (this builds on Day 20)
- Virtual waiting room and queueing to protect the system
- Preventing overselling, bots, and duplicate orders
- Pre-warming caches, rate limiting, and graceful degradation
- Handling payment failure and releasing held inventory

### You're done when

You can explain fairness and correctness vs throughput during a spike (the key trade-off).

## Concept 1 (Part 1 of 3): Requirements, Estimates, and the High-Level Design

### The idea in one line

A flash sale has **demand far above supply** (often **100 to 1,000 times**) concentrated in **seconds**. Most users **will** be disappointed; the system's job is to disappoint them **quickly, fairly and correctly**: never sell more than exists, never sell twice, never charge without a ticket, and **stay up** for the people who do get through. The design **separates** the crowd (waiting room, static pages, caches) from the small, carefully controlled **inventory core**.

### Simple example: a popular bakery's limited cake

A famous bakery makes **200 special cakes** and announces they'll go on sale at 9:00. By 8:30, **5,000 people** are outside.

- If the doors open and everyone rushes in, the shop is **crushed**, the tills jam, and some cakes get **promised to two people**.
- Instead, the bakery hands out **numbered tickets** at the door and lets people in **20 at a time** (waiting room).
- Inside, each customer **reserves** a cake at the counter for **5 minutes** while they pay (hold with expiry). If their card is declined, the cake goes **back on the shelf** (release).
- Once all 200 are sold, a staff member walks down the queue saying "**sold out, sorry**" so nobody waits for nothing (fast rejection).
- People who try to cut the queue or come back with ten friends' tickets are turned away (bots and limits).

### Two flavours of the problem

|   | Ticket booking (concert, match, flight seats) | Flash sale (limited product drop) |
|---|---|---|
| Inventory | **Distinct items**: seat A12, A13 ... each unique | **Fungible units**: 5,000 identical pairs of shoes |
| User choice | Pick specific seats (or "best available") | Just "buy one" (size/colour variants) |
| Contention | On popular **sections/seats**; spread across many rows | On **one counter** per variant: an extreme hot spot |
| Typical technique | Atomic holds on **seat rows** (Day 20), best-available with `SKIP LOCKED` | **Redis atomic gate**, pre-allocated tokens, sharded stock, queue/single writer |

Clarify which one the interviewer means; the design shares most parts.

### Step 1: Clarify requirements (0 to 5 minutes)

**Questions to ask:**

| Question | Why it matters |
|---|---|
| "Seats (distinct) or units (fungible)? How many?" | Inventory model |
| "Expected **peak** users at sale time?" | Waiting room capacity, edge scale |
| "**Per-user limits**? (e.g. 4 tickets, 1 pair of shoes)" | Fairness, bots |
| "How long may users **hold** items while paying?" | Hold expiry |
| "**Fairness model**: first-come first-served, or random lottery among those who arrive early?" | Waiting-room ordering (key trade-off) |
| "Payment: card via provider? 3-D Secure?" | Payment time and failure modes |
| "Bots and resellers: how aggressive must we be?" | Verification, risk scoring |
| "Is it acceptable to show '**sold out**' while a few holds might still be released?" | Honesty vs throughput |

**Requirements to state:**

| Functional | Non-functional |
|---|---|
| Browse the event/product page before the sale | **Never oversell**, never double-book |
| **Join the queue** at sale time; get admitted in turn | **Stay available** under a 100× spike; degrade gracefully, never crash |
| **Select and hold** seats/units with an **expiry** | **Fair**: clear, predictable order; bots don't win |
| **Pay**; on success **confirm** and issue tickets/order | **Fast rejection** once sold out |
| On failure or timeout, **release** the hold | **No double charges**, no charges without inventory |
| Per-user purchase **limits** | Auditable: every hold and sale recorded |

### Step 2: Estimates (5 to 10 minutes)

| Item | Estimate |
|---|---|
| **Inventory** | **50,000 seats** (stadium) or **10,000 units** (flash sale) |
| **Users arriving at the start** | **2 million** within the first few minutes |
| **Request rate at the edge** | 2M users refreshing/polling → **hundreds of thousands to ~1 million requests/s** at the CDN/edge |
| **Demand vs supply** | 2M vs 50k → **40×** oversubscribed; flash sales often **100× to 1,000×** |
| **Admission rate** (what the booking core can handle) | Each admitted user makes ~5 to 10 requests over a few minutes; if the core handles ~5,000 booking requests/s, admit **~1,000 users/s** |
| **Holds** | Each hold lasts **~10 min**; at most a few thousand concurrent holds per section |
| **Time to sell out** | 50k seats, ~2 seats per order, ~25k orders; at ~200 to 500 confirmed orders/s → **~1 to 2 minutes** |
| **Payments** | ~25k payments in a few minutes → a few hundred per second to the provider (check its rate limits) |

**Conclusions to say out loud:**

- The crowd is **40 to 1,000 times** larger than what can succeed: the **edge and waiting room** must absorb it with **static and cached** responses.
- The **inventory core** only needs to handle the **admitted** flow, but on **very hot rows/counters**: atomic operations, holds, maybe single writers.
- Once sold out, **millions** of users need a **cheap "sold out" answer** without touching the database.
- **Payments** are the slowest step: holds must outlast them, and failures must release inventory.

### Step 3: High-level design (10 to 20 minutes)

```
Users ──→ CDN / edge
           │  static event page, seat map snapshot, "sale starts in 00:59"
           │  bot checks (challenge), per-IP rate limits
           ▼
     [ VIRTUAL WAITING ROOM ] (edge workers + Redis/queue service)
           │  assigns queue position at sale start (FIFO or randomised),
           │  admits N users/s, issues a SIGNED, short-lived ADMISSION TOKEN
           ▼
     API gateway (requires admission token; per-user + per-token rate limits)
           ▼
     [ Booking Service ] ────────────────┐
       1. availability (from cache)      │
       2. HOLD (atomic) ─────────────────┼──→ Inventory store
       3. create order PENDING           │     (DB rows per seat, or Redis gate
       4. PAY (Payment Service) ──→ PSP  │      + DB per unit; Part 2)
       5. CONFIRM or RELEASE ────────────┘
           │ outbox → Kafka
           ▼
     Tickets/emails, analytics, seat-map updates (push to clients), "sold out" flag → CDN
     Hold-expiry sweeper, reconciliation jobs
```

#### The flow for one user

```
09:58  opens event page (static, from CDN) → sees countdown
10:00  joins queue → position 31,442 (random among early arrivals, then FIFO)
10:04  admitted → admission token (valid 10 min, bound to user + device)
10:04  selects 2 seats → HOLD succeeds → 10:00 countdown to pay
10:06  pays (Idempotency-Key = holdId) → authorised → CONFIRM → capture → tickets issued
alt:   card declined → retry once, else RELEASE seats immediately
alt:   user leaves → hold EXPIRES at 10:14 → sweeper releases seats
alt:   sold out while queued → waiting room shows "sold out" (no DB hit)
```

### Before/after: how an answer sounds

**Before**

> "Users go to the booking page and buy tickets; we'll scale the servers for the sale."

The interviewer will ask, "Two million users arrive in one minute for 50,000 seats. Which servers handle that, and how do you stop overselling?"

**After**

> "Demand is about 40 times supply and arrives in a minute, so the crowd never touches the booking core directly. Event pages and seat maps are static and served from the CDN; at sale time a virtual waiting room at the edge assigns queue positions, admits about 1,000 users a second, and gives each a signed, short-lived admission token that the gateway requires. Admitted users hold seats with atomic conditional updates and a ten-minute expiry, pay with the hold ID as the idempotency key, and either confirm or release. Once inventory is gone, a sold-out flag at the edge answers everyone still waiting without touching the database."

### Remember this

- Two flavours: **distinct seats** (contention spread over rows) vs **fungible units** (one hot counter).
- Clarify: **inventory, peak users, per-user limits, hold time, fairness model, payment, bots**.
- Estimates: **40× to 1,000× oversubscribed**; **~1M req/s at the edge**, a **few thousand/s** at the core; sell-out in **minutes**; payments are the slowest step.
- Design: **CDN + waiting room** absorb the crowd; **admission tokens** gate the core; **hold → pay → confirm/release**; **sold-out flag** at the edge.

### Quick self-check

Why is it important that the event page and seat map are served from the CDN rather than the booking service, even though they show live-ish availability?

*(Answer: Millions of users refresh those pages around sale time; serving them from the **booking service** would put the whole spike on the **core**, the exact thing we must protect. A **static page** plus a **seat map snapshot** cached at the CDN for a few seconds handles near-unlimited traffic cheaply. Slight staleness is acceptable because the **hold** step is the real check: if a user picks a seat that just went, the atomic hold fails and they choose again. Live updates for **admitted** users can come via a push channel or short-TTL cached availability.)*

## Concept 1 (Part 2 of 3): Inventory Under Extreme Contention, Hold-and-Confirm, and Payment Failures

### The idea in one line

The inventory core must make **one decision correctly, many thousands of times a second**: "does this user get this seat/unit?" For **distinct seats**, atomic conditional updates on **individual seat rows** spread the contention; for **fungible units**, a single counter becomes a hot spot, so use a **fast atomic gate** (Redis), **pre-allocated tokens**, **sharded stock**, or a **single writer** per item, with the **database as the durable truth**. Every success becomes a **hold with an expiry**, confirmed after payment or **released** on failure.

### Simple example: a cinema with numbered seats vs a market stall

- **Cinema seats:** each seat is a separate ticket stub in a rack. Two people grabbing **different** stubs don't interfere; only two hands on the **same** stub collide (contention spread across many rows).
- **Market stall with 500 identical mugs:** everyone grabs from **one pile**, and someone has to keep an exact count. That one count is the bottleneck (a hot counter). The stall could split the mugs into **10 piles** with 10 assistants (sharded stock), or hand out **500 numbered vouchers** in advance (pre-allocated tokens).

### Inventory control for distinct seats (Day 20 recap, at scale)

```
HOLD 2 seats (all-or-nothing, seats locked in sorted order to avoid deadlocks):
UPDATE seats SET status='HELD', hold_id=:h, held_by=:u, hold_expires_at=now()+'10 min'
WHERE event_id=:e AND seat_id IN (:seats)
  AND (status='AVAILABLE' OR (status='HELD' AND hold_expires_at < now()));
-- rows updated must equal 2, otherwise ROLLBACK and tell the user to pick again
```

| Technique | Why |
|---|---|
| **Seat rows, not one counter** | 50,000 rows: contention only when users want the **same** seats |
| **Partial unique index** on active bookings per seat | Last line of defence against double booking |
| **Best-available allocation** with `FOR UPDATE SKIP LOCKED` ordered by seat quality | Concurrent "best 2 seats" requests take **different** seats instead of fighting (Day 20) |
| **Section-level availability counters** in Redis | Cheap "Section 104: 37 left" for the seat map; updated by events, **not** used for the decision |
| **Partition by event** (and section for huge venues) | Hot event isolated from others |

### Inventory control for fungible units (the hard case)

All buyers decrement the **same** number. A database row lock serialises them: maybe a few thousand updates per second at best, with long lock queues under a 100× spike (Day 20, Concept 2).

#### Option A: Redis atomic gate + durable DB record (the usual answer)

```
Before the sale:   SET stock:sku-1 10000     (and per-size keys)
On "buy" (Lua, atomic):
  if per-user count >= limit → return LIMIT
  n = DECR stock:sku-1
  if n < 0 → INCR stock:sku-1; return SOLD_OUT  (and set sold-out flag at the edge)
  HINCRBY bought:sku-1 user 1
  return OK
Then:  create a HOLD row in the database (durable), with expiry → payment → confirm
On release/expiry:  INCR stock:sku-1 (give it back), delete the hold
```

| Strength | Risk and mitigation |
|---|---|
| Redis handles **very high** atomic throughput on one key | **Redis failover can lose** recent decrements → **reconcile** Redis against DB holds/orders; for strict cases use Redis with AOF `fsync` and a replica wait (`WAIT`), or treat Redis as a gate that may **under**-sell briefly, never over-sell (the DB unique/conditional checks catch the rest) |
| 99%+ of requests rejected **in memory** once sold out | Keep the **DB as the source of truth** for orders; Redis only decides who **gets a chance** |

#### Option B: pre-allocated inventory tokens

```
Before the sale: create 10,000 rows in inventory_tokens (token_id, sku, status='FREE')
On "buy":
  UPDATE inventory_tokens SET status='HELD', hold_id=:h, holder=:u, expires=now()+'10 min'
  WHERE token_id = (SELECT token_id FROM inventory_tokens
                    WHERE sku=:sku AND status='FREE'
                    LIMIT 1 FOR UPDATE SKIP LOCKED)
  RETURNING token_id;          -- none returned → sold out
```

Turns one hot counter into **10,000 separately lockable rows**: concurrent buyers grab **different** rows without waiting (`SKIP LOCKED`). Durable and correct in the database itself.

#### Option C: sharded stock counters

Split 10,000 units into **20 rows of 500**; each request picks a random shard with stock (retry another if empty). Contention drops 20×; "sold out" means all shards are empty; small leftovers are swept into other shards near the end.

#### Option D: queue + single writer per item (Day 20, Concept 7)

All purchase requests for the SKU go to a **Kafka partition** (key = SKU); one consumer decides in order, keeps stock in memory, writes holds in **batches**. Perfectly **fair** (FIFO) and contention-free, at the cost of **asynchronous** responses (202 + push/poll).

#### Choosing

| Situation | Choice |
|---|---|
| Distinct seats | Atomic conditional updates on seat rows + best-available with `SKIP LOCKED` |
| Fungible units, very high spike | **Redis gate** for speed + **DB holds** as truth, or **pre-allocated tokens** with `SKIP LOCKED` |
| Strict FIFO fairness required | **Queue + single writer** per item |
| Moderate demand | A single conditional decrement on the stock row is enough |

### Preventing overselling, duplicates and double charges

| Risk | Defence |
|---|---|
| **Overselling** | Atomic decision (conditional update / Lua / `SKIP LOCKED` / single writer); **CHECK (stock >= 0)**; partial **unique indexes** on active seat bookings; reconciliation of Redis vs DB |
| **Duplicate orders** (double-click, retries) | **Idempotency key** per checkout action (e.g. holdId), unique constraint on orders by hold ID (Day 11) |
| **One user holding too much** | Per-user limits enforced **atomically** in the same step (Lua or a unique constraint on `(event, user)` for active holds) |
| **Double charge** | Payment idempotency key = holdId; safe retry and reconciliation (Day 11, Day 24) |
| **Charge without a ticket** | **Authorise first**, capture only after confirm; if confirm fails, **void** |
| **Ticket without payment** | Confirm only after a **definitive** payment success; unknown → keep hold in PAYMENT_PENDING and reconcile |

### Hold-and-confirm with expiry

```
AVAILABLE ──hold──→ HELD (expires in 10 min)
   HELD ──pay ok──────────────────────→ CONFIRMED (sold)
   HELD ──pay unknown─→ PAYMENT_PENDING ──reconcile──→ CONFIRMED or RELEASED
   HELD ──cancel / pay failed / expired──→ RELEASED → AVAILABLE
```

| Detail | Why |
|---|---|
| **Short hold** (5 to 10 min) with a visible **countdown** | Seats return quickly if users don't pay |
| **Margin**: refuse to start payment with < 60 s left | Avoid paying for an expiring hold |
| **Confirm by hold ID** (`HELD → CONFIRMED WHERE hold_id = :h`) | If the hold expired and someone else took it, 0 rows → **void** the payment (Day 20) |
| **Lazy + active expiry** | Holds count as free once expired; a sweeper (`SKIP LOCKED`, batches) releases them and returns stock to Redis |
| **One active hold per user per event** | Anti-hoarding |

### Handling payment failure and releasing held inventory

| Failure | What happens |
|---|---|
| **Card declined** | Let the user **retry** (another card) **within the hold window**; if they give up or time runs out, **release immediately** (don't wait for expiry) so the item goes back on sale |
| **3-D Secure abandoned** | Hold expires normally; authorisation (if any) voided |
| **Payment provider timeout** | **Unknown**: don't release yet. Keep the hold in **PAYMENT_PENDING**, retry with the **same idempotency key**, query status, wait for the webhook; release only once the payment is **definitively failed** (Day 11, Day 24) |
| **Provider down** | Circuit breaker; tell users "payments are delayed, your seats are held"; extend holds briefly if policy allows; fail over to a secondary provider |
| **Payment succeeded but confirm failed** (crash) | Recovery job finds authorised payments without confirmed orders → confirm if the hold is still valid, otherwise **void/refund** |
| **Released items** | Go back to **AVAILABLE**; for flash sales, `INCR` the Redis gate; notify the waiting room that stock is available again (admit a few more users) |

**The principle:** inventory and money must **always agree**: a held item is either confirmed with a captured payment, or released with a voided/failed payment, and **reconciliation** checks this continuously.

### Before/after: how an answer sounds

**Before**

> "We decrement the stock when someone buys, inside a transaction."

The interviewer will ask, "With 200,000 buy attempts in the first second, all on the same stock row?"

**After**

> "For a fungible flash sale, a single stock row would serialise every buyer, so the decision happens in a Redis Lua script: check the user's limit, decrement the counter, and reject instantly once it's below zero, which also flips a sold-out flag at the edge. Winners get a durable hold row in the database with a ten-minute expiry, which stays the source of truth; Redis is reconciled against holds. An alternative with full durability is 10,000 pre-allocated inventory rows claimed with SKIP LOCKED. Payment uses the hold ID as the idempotency key, authorising first; declines release the hold immediately and return the unit to Redis, unknown outcomes stay pending until reconciled, and confirmation by hold ID voids the payment if the hold was lost."

### Remember this

- **Seats:** atomic holds on **seat rows**, sorted lock order, partial unique index, **best-available with** **`SKIP LOCKED`**.
- **Fungible units:** avoid one hot row: **Redis Lua gate + DB holds**, **pre-allocated tokens with** **`SKIP LOCKED`**, **sharded counters**, or **queue + single writer**.
- **No overselling / duplicates / double charges:** atomic decisions, constraints, **idempotency keys** (holdId), **authorise then capture**, per-user limits enforced atomically.
- **Hold → pay → confirm or release**, short holds with countdown and margin, lazy + active expiry.
- **Payment failures:** declined → retry then **release now**; **unknown → keep pending and reconcile**; confirm failed → void; released stock goes back to the gate and the waiting room.

### Quick self-check

During a flash sale, Redis fails over and the new primary is missing the last 300 decrements. What could go wrong, and how does your design stay correct?

*(Answer: The counter "comes back" with **300 extra units**, so up to 300 more buyers could pass the **gate** than there is stock: an **oversell risk**. The design stays correct because Redis is only the **gate**; each winner must also create a **durable hold** in the database, protected by a **conditional check against real remaining stock** (e.g. a DB counter decremented with `WHERE remaining >= 1`, or claiming one of the **pre-allocated token rows**), so extra buyers fail at that step and are told "sold out." **Reconciliation** then resets the Redis counter to (total − active holds − confirmed orders). For stricter setups, use Redis `WAIT` for replica acknowledgement or AOF with `fsync`, accepting some latency.)*

## Concept 1 (Part 3 of 3): The Waiting Room, Bots, Pre-Warming, Rate Limiting, Graceful Degradation, and the Key Trade-off

### The idea in one line

The **virtual waiting room** is the system's front door during a spike: it turns a stampede of millions into a **steady, controlled flow**, decides **who goes first** (fairness), and lets everyone else wait cheaply at the edge. Around it, **bot defences**, **pre-warmed caches and capacity**, **layered rate limits** and **graceful degradation** keep the core alive. Deciding how much to admit, in what order, and how strictly to check is the **fairness and correctness vs throughput** trade-off.

### Simple example: a theme park's new ride

A theme park opens a new roller coaster. Ten thousand people want to ride on day one.

- Instead of a crowd pushing at the gate, visitors get a **virtual queue slot** on their phone ("return at 14:20"): the ride runs at full capacity, never more (waiting room).
- People who arrived **before opening** are put in a **random order**, so racing to the gate at 08:59:59 gives no advantage over 08:55 (fairness).
- Staff check that each ticket belongs to a **real visitor**, not someone with fifty fake tickets (bots).
- The ride itself was **tested and warmed up** before opening (pre-warming).
- If the queue gets enormous, the gift shop and the photo booth close early so staff can focus on the ride (graceful degradation).

### The virtual waiting room

```
Before sale (e.g. from 09:30):  users land on a static "waiting" page (CDN)
At 10:00:00:  everyone already waiting gets a RANDOM position (lottery for early birds);
              later arrivals are appended in arrival order (FIFO)
Admission:    admit N users per second (N set by measured core capacity, e.g. 1,000/s)
              each admitted user gets a SIGNED, short-lived ADMISSION TOKEN
              (JWT: userId, deviceId, eventId, expiry 10 to 15 min, single use per session)
Waiting page: polls a cheap edge endpoint every ~10 to 30 s for position/ETA
Sold out:     a flag at the edge ends the queue immediately ("sold out" for everyone left)
```

| Design point | Detail |
|---|---|
| **Runs at the edge** (CDN workers) or as a lightweight queue service backed by Redis | Millions of waiting users must cost almost nothing |
| **Admission tokens** verified at the gateway | Nobody can skip the queue by calling the booking API directly |
| **Token bound to user and device**, short-lived, one session at a time | Stops sharing and reselling queue positions |
| **Adaptive admission rate** | Raise or lower N based on the core's health (latency, error rate, payment backlog) |
| **Transparent UX** | Position, estimated wait, "don't refresh" message; refreshing doesn't lose your place (position stored server-side, keyed by user) |
| **Stock-aware** | When remaining inventory is low, slow admissions; when holds are released, admit a few more |
| **Products** | Queue-it, Cloudflare Waiting Room, Akamai, or built in-house with Redis sorted sets |

#### FIFO vs randomised order

|   | Pure FIFO (first to arrive) | Randomised among early arrivals |
|---|---|---|
| Fair? | Rewards the **fastest connection** and **bots** that fire at 10:00:00.000 | Everyone who arrived **before** the start has an **equal** chance |
| Bot advantage | **High** | Lower (speed doesn't help) |
| User perception | "First come, first served" | "Lottery," feels fairer for a known start time |
| Common practice | After the start, for latecomers | **At the start** for everyone already waiting |

### Bots and abuse

Scalpers' bots can send thousands of requests a second, create many accounts, and buy out a sale in seconds.

| Layer | Defence |
|---|---|
| **Edge / WAF** | Bot management (behavioural signals, device fingerprinting, known bad IPs/ASNs), **challenges** only when risk is high (avoid punishing real users), per-IP rate limits |
| **Account level** | Verified accounts (phone/email verification, account age), **one queue position per account**, limits per payment card and per address |
| **Waiting room** | Randomised admission at start, tokens bound to account and device, detection of many sessions from one device/IP range |
| **Checkout** | Per-user/card/address **purchase limits** enforced atomically; risk scoring; 3-D Secure |
| **After the sale** | Cancel orders detected as bot purchases; named or non-transferable tickets, controlled resale platforms |
| **Pre-registration** | "Verified fan" programmes: register in advance, get a code; the sale only accepts codes |

### Pre-warming

A flash sale's spike is **predictable**: you know the exact minute.

| What | Why |
|---|---|
| **Scale up in advance** | Autoscaling reacts in **minutes**, the spike arrives in **seconds**: pre-scale API, booking, payment adapters, Redis, DB read replicas (Day 17) |
| **Warm caches** | Load event pages, seat maps, product details, prices into CDN and Redis before the sale, so the first second isn't a stampede of misses (Day 6) |
| **Warm the JVMs** | Send synthetic traffic so JIT compilation, connection pools and class loading are done (Day 19) |
| **Pre-load inventory** | Redis stock counters, pre-allocated token rows, per-user limit structures |
| **Pre-split / pre-shard** | Make sure hot keys and partitions are spread before the load arrives |
| **Load test** at expected peak × 2 | Find the real admission rate the core can sustain |
| **Inform partners** | Payment provider and CDN know the expected spike (some providers need notice for very high volumes) |
| **Freeze changes** | No deploys during the sale window (Day 17) |

### Rate limiting (layered, Day 13)

| Layer | Limit |
|---|---|
| **Edge** | Per IP and per device fingerprint; generous for page views, strict for API calls |
| **Waiting room** | Position polling rate per session |
| **Gateway** | **Admission token required**; per-user limits on hold/pay requests (e.g. 5 hold attempts per minute) |
| **Booking core** | **Concurrency limits** and **load shedding** (Day 13): reject quickly rather than queue internally |
| **Outbound** | Respect the **payment provider's** rate limits (queue payment calls if needed) |

### Graceful degradation

| Under pressure, turn off or simplify... | Keep |
|---|---|
| Live seat-map animations → **cached snapshots** refreshed every few seconds | Hold, pay, confirm |
| Recommendations, reviews, "people also bought" | Waiting room and queue position |
| Account history pages, non-essential APIs | Sold-out signalling |
| Detailed seat selection → **"best available"** only (fewer conflicts, less load) | Payment processing and the order record itself |
| Email/SMS confirmations sent **asynchronously** later | Correctness checks (never relaxed) |

**Never degrade correctness**: overselling checks, idempotency and payment safety stay on, whatever the load.

### The key trade-off: fairness and correctness vs throughput during a spike

#### Where they pull against each other

| Choice | More throughput | More fairness / correctness |
|---|---|---|
| **Admission rate** | Admit many users at once: inventory sells faster, servers busier | Admit at a controlled rate: the core stays healthy, every admitted user gets a smooth experience |
| **Ordering** | Let everyone hit the booking API: fastest clicks win | **Waiting room**: randomised/FIFO order, bots disadvantaged |
| **Decision mechanism** | Optimistic, parallel decisions with occasional conflicts | **Single writer** per item: strict order, no conflicts, a bit slower and asynchronous |
| **Verification** | Skip bot checks, skip per-user limits | Bot checks, limits and verification add latency and some friction |
| **Consistency** | Approximate availability, sell first and fix later (oversell, then cancel) | **Atomic** checks, holds, never oversell |
| **Hold length** | Short holds return stock faster | Long enough for real people to pay (3-D Secure, typing card details) |

#### How to decide

| Principle | Detail |
|---|---|
| **Correctness is non-negotiable** | Never oversell, never double-charge: atomic checks and idempotency stay on at any load. Cancelling oversold orders destroys trust (and may be illegal for tickets) |
| **Fairness is a product decision** | Ask: FIFO or lottery? Per-user limits? How strict on bots? Then build it in at the waiting room, where it's cheap |
| **Throughput is capped by the core**, so use it fully but not beyond | Set the admission rate from **load tests and live health**; admitting more than the core can handle **reduces** real throughput (timeouts, retries, collapse: Day 13) |
| **Reject fast** | Once sold out, tell everyone immediately from the edge: unfair waiting is worse than a quick "no" |
| **Spend throughput where it matters** | Degrade non-essential features to give capacity to hold/pay/confirm |

#### How to say it in an interview

> "During the spike, correctness isn't up for trade: atomic holds, unique constraints and idempotent payments stay on whatever the load, because overselling or double charging is far worse than a slower sale. Fairness and throughput are the real trade-off. If we let everyone hit the booking API, throughput looks higher for a moment, but the fastest bots win and the core collapses under retries. So the waiting room randomises everyone who arrived before the start, then admits users at the rate the core can actually sustain, measured in load tests and adjusted from live latency and error rates, with signed admission tokens, per-user limits and bot checks. We sell out in a couple of minutes instead of thirty seconds, but every admitted user gets a working checkout, bots don't jump the queue, and the moment stock runs out, everyone still waiting is told immediately from the edge."

### Before/after: how an answer sounds

**Before**

> "We'll autoscale the servers and add a CAPTCHA."

The interviewer will ask, "Autoscaling takes minutes and the spike is seconds. And who gets the tickets: the fastest clickers, or the bots?"

**After**

> "The sale time is known, so we pre-scale, warm caches and JVMs, and pre-load inventory. A waiting room at the edge randomises everyone who arrived before 10:00 and admits users at the measured core capacity with signed, device-bound admission tokens; bot management and per-account, per-card limits make scalping harder. Inside, holds are atomic and short, payments idempotent, and failed payments release stock straight back. Under pressure we switch to best-available selection and cached seat maps, but never relax correctness. When stock is gone, an edge flag tells everyone still queued at once."

### Remember this

- **Waiting room:** edge-based, **randomised order at start then FIFO**, **admission rate = measured core capacity** (adaptive), **signed, short-lived, device-bound admission tokens**, transparent UX, **stock-aware**, sold-out flag.
- **Bots:** edge bot management, verified accounts, one position per account, per-user/card/address limits, pre-registration codes.
- **Pre-warm:** pre-scale, warm CDN/Redis/JVMs, pre-load inventory, load test, notify partners, freeze deploys.
- **Rate limits** at edge, waiting room, gateway, core (load shedding), outbound to the payment provider.
- **Degrade** extras (live maps, recommendations, emails), **never** correctness.
- **Key trade-off:** **correctness fixed**, **fairness designed in at the waiting room**, **throughput capped at what the core sustains**; reject fast once sold out.

### Quick self-check

The business asks: "Can we turn off the waiting room so tickets sell out faster?" What do you answer?

*(Answer: Turning it off usually makes the sale **worse**, not faster. All users would hit the booking core at once, far beyond its capacity, so requests would **time out**, users would **retry**, and the core could **collapse** (Day 13), lowering real throughput; meanwhile the **fastest bots** would win most tickets, which is **unfair** and damages trust. The waiting room lets us run the core at its **maximum sustainable rate**, so the sell-out time is set by real capacity, not chaos. If faster sell-out matters, **raise the admission rate** after load tests show the core can take it, use **best-available** allocation to reduce conflicts, and shorten payment steps (saved cards, fast 3-D Secure), keeping correctness checks on.)*

## Concept 2: The 40-Minute Ticket Booking Answer, Comparing with References, and the One-Page Summary

### The idea in one line

Ticket booking and flash-sale interviews are judged on whether you **protect the system from the spike** (waiting room, edge caching, pre-warming), **never oversell** under extreme contention (atomic holds, the right inventory model), **handle payment failures** cleanly, and can argue **fairness vs throughput** while keeping **correctness** fixed.

### Simple example: crowd control at a stadium

A stadium on match day succeeds if **nobody is crushed at the gates**, **every seat is sold once**, people **with tickets get in**, and the queue **moves fairly**. A design that only talks about "more turnstiles" misses most of what matters.

### The pacing plan (45-minute interview)

| Time | Step | What you do |
|---|---|---|
| **0 to 5 min** | Clarify | Seats or units, quantity, peak users, per-user limits, hold time, **fairness model**, payment, bots |
| **5 to 10 min** | Estimate | Oversubscription ratio, edge request rate, core admission rate, sell-out time, payment rate. Conclusions |
| **10 to 20 min** | High-level design | Edge + waiting room + admission tokens + booking core + payments + sold-out flag; one user's timeline |
| **20 to 35 min** | Deep dives | **Inventory under contention** (seats vs units, Redis gate, tokens with `SKIP LOCKED`, single writer), **hold/confirm/release**, **payment failures**, **waiting room** design |
| **35 to 45 min** | Trade-offs | **Fairness and correctness vs throughput**, bots, pre-warming, degradation, failures, monitoring |

### What reference solutions usually emphasise

| Point | Why it matters |
|---|---|
| **Separate browsing (cached) from booking (transactional)** | Read spike vs write correctness |
| **Virtual waiting room / queue** | Protects the system, provides fairness |
| **Reservation (hold) with TTL**, then confirm on payment | Users need time to pay |
| **Locking strategy** for seats (optimistic vs pessimistic vs atomic) | No double booking |
| **Redis for hot inventory / distributed locks** (with care) | Speed under contention |
| **Idempotent payments** and **releasing holds** on failure | Money and inventory agree |
| **Bot protection** and **rate limiting** | Fairness |
| **Pre-scaling, caching, CDN** | Predictable spike |
| **Push updates** of availability (WebSocket/SSE) | Fewer refreshes, better UX |

**Commonly missed:** **signed admission tokens** (so the queue can't be bypassed), **randomising early arrivals**, **stock-aware admission**, **sold-out flag at the edge**, **unknown payment outcomes kept pending**, **reconciling Redis with the database**, and **never degrading correctness**.

### The model answer, in short

**Minutes 0 to 5:**

> "I'll clarify, estimate, sketch the system, go deep on inventory, holds and the waiting room, then trade-offs. I'll assume a stadium concert with 50,000 numbered seats, about 2 million fans arriving in the first minutes, a limit of four tickets per account, ten-minute holds to pay by card with 3-D Secure, and scalper bots to defend against. The fairness model is a lottery among people waiting before the start, then first come, first served. Overselling and double charging are never acceptable."

**Minutes 5 to 10:**

> "Demand is about 40 times supply, arriving within a minute, so the edge sees up to a million requests a second while the booking core should only see the admitted flow, a few thousand requests a second. About 25,000 orders should sell out in one to two minutes, and payments will be the slowest step, a few hundred a second to the provider. So the crowd waits at the edge, the core admits at its sustainable rate, and once stock is gone, everyone must be told immediately without touching the database."

**Minutes 10 to 20:** the diagram and one user's timeline.

**Minutes 20 to 35:** inventory under contention (seats vs fungible units), hold-confirm-release, payment failures, the waiting room.

**Minutes 35 to 45:** the key trade-off, bots, pre-warming, degradation, failures, monitoring.

### The key trade-off, in one breath

> "Correctness is fixed: atomic holds, unique constraints and idempotent payments stay on at any load. The real trade-off is fairness against throughput: letting everyone hit the core looks faster but lets bots win and collapses the system under retries, so a waiting room randomises early arrivals and admits users at the rate the core can sustain, with signed admission tokens, per-user limits and bot checks. We sell out a little slower, but fairly, without errors, and everyone left is told 'sold out' instantly from the edge."

### Failures to discuss

| Failure | Handling |
|---|---|
| **Booking core overloaded** | Waiting room lowers the admission rate automatically; load shedding returns fast errors; users keep their place |
| **Redis gate failover** | DB holds remain the truth; reconcile counters; possible brief under-selling, never overselling |
| **Payment provider slow/down** | Holds kept (or extended) for pending payments; circuit breaker; secondary provider; unknown outcomes reconciled |
| **Hold sweeper stops** | Lazy expiry still treats expired holds as free; alert on sweeper lag |
| **Waiting room service fails** | Fail **closed** to a static "please wait" page (never open the floodgates to the core) |
| **Bot surge** | Raise challenge level, tighten limits, block offending networks |
| **Database primary fails mid-sale** | Synchronous standby with fencing (Day 17); bookings pause briefly; queue holds users |

### What to monitor

| Metric | Why |
|---|---|
| **Admission rate**, queue length, queue wait time | Waiting room health |
| **Hold success/failure rate**, conflict rate | Contention |
| **Oversell checks** (sold + held ≤ total): **must be zero violations** | Correctness |
| **Payment success / decline / unknown rates**, payment latency | Money flow |
| Holds expiring vs confirmed | Abandonment; hold length tuning |
| Core p99 latency, error rate, saturation | Adjust admission rate |
| Bot detection rate, challenges served | Fairness |
| Time to sell out, remaining stock over time | Business view |

### Self-review checklist

Score yourself (1 point each).

**Clarify and estimate (6)**

- [ ] Seats vs fungible units, quantity
- [ ] Peak users and oversubscription ratio
- [ ] Per-user limits and fairness model asked
- [ ] Hold length and payment method
- [ ] Edge vs core request rates
- [ ] Conclusions: crowd at the edge, admitted flow at the core, fast sold-out

**Design (8)**

- [ ] Static pages and seat maps from the CDN
- [ ] Waiting room with admission rate and signed tokens
- [ ] Booking core: hold → pay → confirm/release
- [ ] Correct inventory model for seats vs units
- [ ] Redis gate or pre-allocated tokens or single writer for hot units
- [ ] Durable holds in the DB as source of truth
- [ ] Sold-out flag at the edge
- [ ] Push updates for availability

**Correctness and trade-off (9)**

- [ ] No overselling: atomic checks + constraints + reconciliation
- [ ] No duplicate orders: idempotency keys
- [ ] No double charges: payment idempotency, authorise then capture
- [ ] Payment failure: release now; unknown: pending + reconcile
- [ ] Confirm by hold ID; void if the hold was lost
- [ ] Key trade-off: correctness fixed; fairness vs throughput
- [ ] Randomised vs FIFO ordering
- [ ] Bot defences and per-user limits
- [ ] Graceful degradation that never touches correctness

**Delivery (7)**

- [ ] Within 40 minutes
- [ ] Plan stated first
- [ ] Checked in
- [ ] Pre-warming covered
- [ ] Failures discussed
- [ ] Monitoring named
- [ ] Clean diagram

**Scoring (30 points):** 26 to 30 strong; 20 to 25 redo the weakest section; below 20 re-read Parts 1 to 3 and redo the run.

### The one-page summary (model)

```
TICKET BOOKING / FLASH SALE: ONE-PAGE SUMMARY
Scale:    50k seats (or 10k units); 2M users in minutes → 40× to 1,000× oversubscribed;
          edge ~1M req/s; core admits ~1k users/s (a few thousand req/s);
          sells out in ~1-2 min
Edge:     static pages + seat-map snapshots on CDN; bot management; per-IP limits
Queue:    virtual waiting room: randomise early arrivals at start, FIFO after;
          admit at measured core capacity (adaptive, stock-aware);
          signed, short-lived, device-bound ADMISSION TOKENS checked at the gateway;
          sold-out flag at the edge ends the queue instantly
Inventory: seats → atomic conditional holds on seat rows (sorted lock order), partial
          UNIQUE index, best-available via SKIP LOCKED;
          units → Redis Lua gate (limit + DECR) + durable DB holds, OR pre-allocated
          token rows + SKIP LOCKED, OR sharded counters, OR queue + single writer
Holds:    HELD 10 min (countdown, 60 s margin) → pay (Idempotency-Key = holdId,
          authorise first) → CONFIRM by hold_id (0 rows → void) → capture;
          declined → release now; unknown → PAYMENT_PENDING + reconcile;
          sweeper + lazy expiry
Bots:     verified accounts, 1 queue slot/account, per-user/card/address limits,
          pre-registration
Pre-warm: pre-scale, warm CDN/Redis/JVM, pre-load inventory, load test ×2, freeze deploys
Degrade:  cached maps, best-available only, async emails; NEVER relax correctness
KEY TRADE-OFF: correctness fixed; fairness vs throughput → waiting room admits at what the
          core sustains, fair ordering, bots disadvantaged, reject fast when sold out
Monitor:  oversell violations (0), admission rate, hold conflicts, payment outcomes,
          core p99, bot rates
```

### Before/after: how an answer sounds

**Before**

> "It's like Day 20's seat booking, just bigger."

The interviewer will ask, "What's different when 2 million people arrive in one minute?"

**After**

> "The core logic is Day 20's: atomic holds, short expiries, idempotent payments, release on failure. What changes at this scale is everything in front of it: a waiting room that randomises early arrivals and admits at the core's sustainable rate with signed tokens, edge-cached pages, bot defences and per-user limits, pre-scaling and pre-warming for a known start time, a sold-out flag at the edge, and degradation that drops extras but never correctness."

### Remember this

- Interviewers judge: **spike protection, no overselling under contention, payment failure handling, fairness vs throughput**.
- Pace: **5, 5, 10, 15, 10** minutes; deep dives on **inventory model**, **hold/confirm/release**, **waiting room**.
- Commonly missed: **signed admission tokens, randomised early arrivals, stock-aware admission, edge sold-out flag, pending payments, Redis-DB reconciliation, correctness never degraded**.
- Keep the **key trade-off** as one memorised paragraph.

### Quick self-check

Compare this design with Day 20's seat booking practice. Which parts are the same, and which are new because of the scale and the spike?

*(Answer: **Same:** atomic conditional holds on seat rows, all-or-nothing group holds with sorted lock order, partial unique indexes, holds with expiry and a sweeper, idempotent authorise-then-capture payments, confirm by hold ID and void if lost, a Redis "sold out" gate, `SKIP LOCKED` for best-available, and a queue/single-writer option for extreme contention. **New at this scale:** the **waiting room** as a first-class component (randomised start, adaptive admission rate, **signed admission tokens**), **edge-first** serving of pages and the sold-out state, **bot and reseller defences**, **pre-scaling and pre-warming** for a known start time, inventory models for **fungible units** (pre-allocated tokens, sharded counters), **payment-provider capacity** planning, and explicit **graceful degradation** rules.)*

## Day 28 Wrap-up

### Day 28 is complete

You've covered the ticket booking and flash sale case study:

1. Requirements, estimates and the high-level design (seats vs fungible units, edge vs core)
2. Inventory under extreme contention, hold-and-confirm with expiry, preventing overselling and duplicates, payment failures and releasing inventory
3. The virtual waiting room, bots, pre-warming, rate limiting, graceful degradation, and the key trade-off
4. The 40-minute answer, comparing with references, failures, a self-review checklist, and a model one-page summary

### Practice for today (the Week 4 rhythm, 2 hours)

- **15 min:** read the problem again and write down your own requirements and numbers.
- **45 min:** design ticket booking / flash sale **on paper, without looking**, covering:
    - Inventory control under extreme contention
    - The hold-and-confirm flow with expiry
    - The virtual waiting room and queueing
    - Preventing overselling, bots and duplicate orders
    - Pre-warming caches, rate limiting and graceful degradation
    - Payment failure and releasing held inventory
- **30 min:** compare with a reference solution (Alex Xu, Hello Interview, or ByteByteGo) and with Concepts 1 and 2 here. List what you **missed**.
- **30 min:** write your own **one-page summary** with the key trade-offs.

### You're done with Day 28 when

You can explain fairness and correctness vs throughput during a spike.
