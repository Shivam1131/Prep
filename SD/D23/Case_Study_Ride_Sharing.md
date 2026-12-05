# System Design Study Notes

**Day 23: Case Study, Ride Sharing**

## Syllabus for Day 23: Case Study, Ride Sharing (Uber)

Today's case study is a **ride-sharing service**: a rider asks for a car, the system finds a **nearby available driver** within seconds, both watch each other move on a map, and the trip ends with a fare and a payment. It's a different shape from yesterday's news feed: the hardest data is **where millions of drivers are right now**, which changes every few seconds and is only useful for a short time. The core skills are **geospatial indexing**, **high write rates of short-lived data**, **safe matching** under concurrency (Day 20), and a **trip state machine** with payments (Day 11).

Week 4 rhythm:

- **15 min:** read the problem and write down requirements and numbers.
- **45 min:** design it on your own, on paper, with no references.
- **30 min:** compare with a reference solution (Alex Xu, Hello Interview, or ByteByteGo) and note what you missed.
- **30 min:** write a one-page summary with the key trade-offs.

### Focus

- Geospatial indexing: geohash, quadtree, S2 cells
- Real-time driver location updates (high write rate, short-lived data)
- Matching riders to nearby drivers, and handling two riders claiming one driver
- Trip state machine: requested, matched, started, completed, paid
- ETA and pricing at a high level, surge pricing idea

### You're done when

You can explain what to store in memory/Redis vs a durable database for location data (the key trade-off).

## Concept 1 (Part 1 of 3): Requirements, Estimates, and the High-Level Design

### The idea in one line

A ride-sharing system has two very different kinds of data: a **firehose of driver locations** (hundreds of thousands of updates per second, each useful for only a few seconds) and a much smaller stream of **trips and payments** (rare, but must never be lost or duplicated). The design keeps these **separate**: fast, in-memory, approximate structures for "**who's nearby right now**," and durable, transactional storage for "**what happened on this trip**."

### Simple example: a taxi dispatcher with a wall map

An old-fashioned taxi company has a **big wall map** with a magnet for every taxi. Drivers radio in their position every few minutes, and the dispatcher **moves the magnets** (location updates). When a customer calls, the dispatcher looks at the **area of the map** around the pickup point (geospatial query), picks the closest free taxi, and radios them (matching). Each job is written in the **logbook**: picked up, dropped off, fare paid (trip records).

Nobody keeps a record of **every** magnet movement forever: only the current position matters. But the **logbook** is kept for years. That's today's key trade-off in miniature.

### Step 1: Clarify requirements (0 to 5 minutes)

**Questions to ask:**

| Question | Why it matters |
|---|---|
| "Which **trip types**: standard rides only, or pooled/shared rides, deliveries?" | Pooling is a much harder matching problem |
| "How many **riders and drivers**, how many **trips per day**, which **cities**?" | Write rates, sharding by region |
| "How often do drivers send **location**?" | The biggest write load |
| "How fast must matching be? What if no driver accepts?" | Timeouts, retries, widening the search |
| "Do we need **ETA**, **fare estimates**, **surge pricing**?" | Routing and pricing services |
| "Payments in scope? Ratings? Trip history?" | Durable data and integrations |
| "Do drivers **accept/decline** offers, or are they auto-assigned?" | Offer flow and timeouts |

**Requirements to state:**

| Functional | Non-functional |
|---|---|
| Riders see **nearby drivers** and a **fare estimate + ETA** | **Matching in a few seconds** (p99 < ~5 s to an offer) |
| Rider **requests a ride**; system **matches** a nearby available driver who **accepts** | **No double assignment**: one driver, one trip at a time |
| **Live tracking** of the driver (before pickup) and the trip | Location freshness **within a few seconds** |
| **Trip lifecycle**: requested, matched, arrived, started, completed, **paid** | **Highly available** in each city; degrade gracefully |
| Drivers go **online/offline** and send location continuously | **Durable** trips and payments; **no double charges** |
| **Pricing** with **surge** at a high level | Scales to millions of drivers, hundreds of cities |

**Out of scope (say it):** pooled rides, food delivery, the routing engine internals, driver onboarding, fraud details.

### Step 2: Estimates (5 to 10 minutes)

| Item | Estimate |
|---|---|
| **Trips per day** | **20 million** |
| **Ride requests** | 20M ÷ 86,400 ≈ **230/s** average; peak (rush hour, events, ×5) **~1,200/s** |
| **Drivers online at peak** | **1.5 million** worldwide |
| **Location update interval** | Every **4 seconds** while online |
| **Location writes** | 1.5M ÷ 4 = **~375,000 updates/s** at peak |
| **Size of one update** | driverId, lat, lng, heading, speed, timestamp, status ≈ **~100 bytes** |
| **Current locations (hot set)** | 1.5M × ~100 B ≈ **150 MB**: tiny, fits in memory many times over |
| **Raw location stream** | 375k/s × 100 B ≈ **37 MB/s** ≈ **~3 TB/day** if every update were kept |
| **"Nearby drivers" queries** | Riders opening the app + matching: say **~50,000/s** at peak |
| **Trip records** | 20M × ~2 KB ≈ **40 GB/day** (≈ 15 TB/year) |
| **Riders watching the driver move** | ~1M active trips/pickups at peak × 1 push per 4 s ≈ **250,000 pushes/s** |

**Conclusions to say out loud:**

- **Location writes dominate**: ~375,000 per second, but the **current state is only ~150 MB**. This is a **memory** problem, not a storage problem.
- Each location is **useful for seconds**: overwrite in place, keep history only where it's needed (active trips, analytics).
- Ride requests are **few** (~1,200/s) but **critical**: matching must be **correct under concurrency** and trips **durable**.
- Everything is **local to a city**: shard by **region**, which keeps each shard small and fast.

### Step 3: High-level design (10 to 20 minutes)

#### APIs

```
Driver app (WebSocket / persistent connection, or HTTP every 4 s):
  location {lat, lng, heading, speed, ts}          → Location Service
  status ONLINE / OFFLINE
  offer received → accept/decline {offerId}

Rider app:
  GET  /v1/estimate?pickup=...&dropoff=...          → fare, ETA, surge multiplier
  POST /v1/rides   {pickup, dropoff, product}       → 201 {rideId, status: REQUESTED}
       (Idempotency-Key header)
  GET  /v1/rides/{id}  (+ WebSocket push for status and driver location)
  POST /v1/rides/{id}/cancel
```

#### The diagram

```
LOCATION PATH
Driver apps ──location every 4 s──→ [ Gateway (WebSocket / MQTT) ]
                                        ▼
                               [ Location Service ]
                                 ├──→ Redis per city: GEO index of AVAILABLE drivers
                                 │                    + driver:{id} last location (TTL)
                                 └──→ Kafka "locations" ──→ trip tracking, ETA models,
                                                            sampled analytics (S3)
RIDE PATH
Rider apps ──→ [ API gateway ] ──→ [ Ride Service ] ── trips DB (PostgreSQL, by city)
                                        │ 1. create ride (REQUESTED)
                                        ▼
                               [ Matching Service ] (per city)
                                 2. find nearby drivers (Redis GEO)
                                 3. rank by ETA, pick the best driver
                                 4. atomic claim: AVAILABLE → OFFERED
                                        ▼
                               [ Driver Dispatch ] → offer → accept → MATCHED

SUPPORTING SERVICES
[ Pricing / Surge ]  [ ETA / Routing ]  [ Payment Service ]  [ Notifications ]
```

#### The main flow: Priya requests a ride

```
1. Priya: GET /estimate → fare £14 to £17, ETA 4 min, surge 1.2×
2. Priya: POST /rides (Idempotency-Key) → Ride Service stores ride REQUESTED (durable)
3. Matching Service (Priya's city): find AVAILABLE drivers within ~2 km of pickup,
   compute ETA for the closest ~10, pick the best
4. Atomically claim the driver (AVAILABLE → OFFERED for this ride), send an offer
5. Driver accepts within 10 s → ride MATCHED, driver ASSIGNED
   (declines or times out → release the claim, try the next driver)
6. Priya's app shows the driver approaching (location pushed every few seconds)
7. Driver arrives → ARRIVED; trip starts → IN_PROGRESS; ends → COMPLETED
8. Fare calculated from the trip's distance/time → payment charged → PAID
   → receipts, ratings
```

### Before/after: how an answer sounds

**Before**

> "Drivers send their location to the server, which saves it in the database, and we query the closest driver when a ride is requested."

The interviewer will ask, "375,000 location writes a second into a database? And how do you find the closest driver quickly?"

**After**

> "Location updates are the dominant load, about 375,000 a second at peak, but the current position of every online driver is only about 150 MB, and each update is stale within seconds. So the Location Service keeps current positions in memory, in Redis geospatial indexes partitioned by city, overwriting in place with a short TTL, and streams updates to Kafka for trip tracking and sampled analytics rather than writing each one to a database. Ride requests are few, about 1,200 a second at peak, but critical: they're stored durably in PostgreSQL by city, and the Matching Service queries nearby available drivers from the geo index, ranks them by ETA, and claims one atomically before sending an offer."

### Remember this

- Clarify: **trip types, scale, update interval, matching speed, ETA/pricing/surge, payments, accept/decline**.
- Estimates: **~375k location updates/s**, **~150 MB of current state**, **~1,200 ride requests/s peak**, **~50k nearby queries/s**, **~40 GB/day of trips**.
- Two worlds: **hot, short-lived location data in memory**, and **durable trips and payments** in a database.
- Everything is **city-local**: shard by **region**.
- Components: **gateway, Location Service + Redis geo per city, Kafka, Ride Service + trips DB, Matching, Dispatch, Pricing/Surge, ETA, Payments, Notifications**.

### Quick self-check

Why is sharding by city (or region) such a natural choice here?

*(Answer: Almost every operation is **local**: riders are matched with drivers **in the same city**, nearby-driver queries cover a few kilometres, and surge pricing is computed per area. Sharding by region keeps each shard's **geo index small and fast**, lets each city's matching run **independently** (a problem in one city doesn't affect others), places data **near users** (latency, data residency), and spreads the 375,000 updates/s across many shards. Cross-city cases (airport trips across a boundary) are rare and handled at the edges, for example by querying neighbouring shards.)*

## Concept 1 (Part 2 of 3): Geospatial Indexing and Real-Time Location Updates

### The idea in one line

To find "**drivers within 2 km of this point**" quickly, you can't scan 1.5 million drivers and compute distances. **Geospatial indexes** divide the map into **cells** (geohash, quadtree, or S2 cells), so a query only looks at drivers in a **few nearby cells**. Because driver locations change every few seconds and are only useful briefly, the **current** positions live **in memory (Redis)**, overwritten in place, while **history** is streamed to Kafka and stored only where it's needed. That split is today's key trade-off.

### Simple example: postcodes

To find all the pharmacies near you, you don't check every pharmacy in the country. You look at **your postcode area and the neighbouring ones**. Postcodes divide the country into areas; nearby addresses usually share the **first part** of the postcode.

Geohashes and S2 cells are **postcodes for the whole planet**, with as many levels of detail as you like.

### Why a normal index doesn't work

| Approach | Problem |
|---|---|
| Scan all drivers, compute distance | 1.5M distance calculations per query × 50,000 queries/s |
| B-tree index on `lat` and `lng` separately | A range on latitude returns a **thin strip around the whole world**; combining two ranges is still slow |
| A `WHERE lat BETWEEN ... AND lng BETWEEN ...` box | Better, but the index can only use one range efficiently, and the data changes 375,000 times a second |

### Geohash

A **geohash** turns a (lat, lng) into a **short string** by repeatedly halving the world: each character narrows the area. **Nearby points share a common prefix** (most of the time).

```
Pickup point (London):            gcpvj0e5
Precision (characters → cell size, approximately):
  4 chars  → ~39 km × 20 km
  5 chars  → ~4.9 km × 4.9 km
  6 chars  → ~1.2 km × 0.6 km
  7 chars  → ~153 m × 153 m
```

**Query "drivers within ~1 km":** compute the pickup's 6-character geohash, then look at **that cell plus its 8 neighbours** (because a nearby driver may be just across a cell edge), then filter by exact distance.

```
┌───────┬───────┬───────┐
│ gcpvhv│ gcpvjj│ gcpvjk│
├───────┼───────┼───────┤
│ gcpvht│ gcpvj0│ gcpvj2│   ← search the centre cell AND all 8 neighbours
├───────┼───────┼───────┤
│ gcpvhs│ gcpvhu│ gcpvhv│
└───────┴───────┴───────┘   (illustrative cell names)
```

| Strengths | Weaknesses |
|---|---|
| **Simple**: a string, works in any key-value store or B-tree index (prefix queries) | **Edge problems**: neighbours can have very different prefixes, so always check the 8 neighbours |
| Easy to shard by prefix | Cells are **rectangles of fixed size**: too big in dense city centres, too small in the countryside |
| **Redis GEO** commands use a geohash-based encoding internally | Cell sizes vary with latitude |

#### Redis GEO

```
GEOADD drivers:london:available -0.1276 51.5072 driver:42      # add / update position
GEOSEARCH drivers:london:available FROMLONLAT -0.13 51.51 BYRADIUS 2 km
          ASC COUNT 20 WITHDIST                                 # nearest 20 within 2 km
ZREM drivers:london:available driver:42                          # driver busy / offline
```

Internally, Redis stores members in a **sorted set** scored by a **52-bit geohash**, so a radius search is a set of range scans. Fast enough for this scale **per city shard**.

### Quadtree

A **quadtree** recursively splits the map into **four** squares, but **only where it's dense**: split a cell when it holds more than, say, 100 drivers.

```
Whole city ──split──→ 4 quadrants
  busy centre quadrant ──split──→ 4 smaller ones ──split──→ ... (small cells downtown)
  quiet suburban quadrant: not split (one big cell)
```

| Strengths | Weaknesses |
|---|---|
| **Adapts to density**: small cells where drivers cluster, big cells elsewhere | **In-memory tree** that must be rebuilt or rebalanced as drivers move (375k updates/s) |
| "Find the k nearest" is natural: walk neighbouring nodes until enough drivers | Harder to distribute across machines |
| Good for **static or slowly changing** points (restaurants, places) |   |

Often used for **places/business search** (Yelp-style) more than for fast-moving drivers, or rebuilt periodically.

### S2 cells (Google) and H3 (Uber)

| System | Idea | Notes |
|---|---|---|
| **S2** (Google) | Projects the sphere onto a **cube**, then divides each face hierarchically along a **Hilbert curve**. Each cell has a **64-bit ID**; nearby cells have nearby IDs; 30 levels from ~85M km² down to ~1 cm² | Handles the **sphere properly** (no distortion near poles), cells are fairly uniform, and a circle can be **covered** by a small set of cells (a "region coverer"). Used by Google Maps and others |
| **H3** (Uber's open-source system) | Divides the world into **hexagons** at 16 resolutions | Hexagons have **equal distance to all 6 neighbours**, which suits movement, **surge pricing areas**, and supply/demand analysis |

### Comparing the options

|   | Geohash | Quadtree | S2 / H3 |
|---|---|---|---|
| Cell shape | Rectangles, fixed per precision | Squares, **adaptive** to density | S2: near-uniform cells on a sphere; H3: hexagons |
| Storage | Strings / integers in any store | In-memory tree | 64-bit cell IDs in any store |
| Fast-moving points | **Good** (just update the key) | Harder (tree updates) | **Good** (just update the cell ID) |
| Edge handling | Query neighbours | Walk neighbours | Region coverings, neighbour functions |
| Typical use | **Redis GEO**, simple services | Static places search | **Large-scale mapping and mobility** (S2 at Google, H3 at Uber for pricing and analytics) |

**Interview answer:** "I'd index available drivers by cell: Redis GEO (geohash-based) per city is simple and fast enough; at Uber scale, S2 or H3 cell IDs as keys give uniform cells and good coverings, and H3 hexagons are also handy for surge areas."

### Real-time location updates

#### The write path

```
Driver app (every 4 s, over a persistent connection; batched/compressed if offline briefly)
  → Gateway → Location Service (stateless, sharded by city)
       1. validate (plausible speed/jump? GPS noise?), drop stale/out-of-order updates
       2. Redis (city shard):
            GEOADD drivers:{city}:available lng lat driver:42   (only if AVAILABLE)
            HSET   driver:42 lat lng heading ts status ...       EXPIRE 30 s
       3. if the driver is on an active trip: push location to the rider (WebSocket)
       4. publish to Kafka "locations" (key = driverId) for downstream consumers
```

| Detail | Why |
|---|---|
| **Overwrite in place** | Only the latest position matters for matching |
| **TTL (e.g. 30 s)** on driver keys | If a driver's app dies, they **disappear from search automatically** instead of being matched as a ghost |
| **Index only AVAILABLE drivers** in the search set | Busy drivers shouldn't be returned; remove them when assigned |
| **Persistent connections** (WebSocket/MQTT) from drivers | Lower overhead than an HTTP request every 4 s; also used to send offers |
| **Adaptive frequency** | Update more often when moving fast or on a trip, less when parked |
| **Drop out-of-order updates** | Compare timestamps; mobile networks deliver late |
| **Shard Redis by city** (and by cell within huge cities) | Spreads 375k writes/s, keeps each GEO set small |

#### Reading: who sees location?

| Consumer | Needs | Source |
|---|---|---|
| **Matching** | Available drivers near a point, now | Redis GEO index |
| **Rider app (nearby cars on the map)** | Approximate positions, a few seconds old | Redis, served via a cache; can be **coarse and sampled** |
| **Rider tracking an assigned driver** | That one driver's position, every few seconds | Pushed via WebSocket from the Location Service |
| **Trip record** (distance for the fare, safety, disputes) | The **path** of the trip | Kafka → trip-trace store (durable) |
| **ETA and traffic models, analytics** | Large volumes of history | Kafka → data lake (sampled/aggregated), Day 16 |

### The key trade-off: memory/Redis vs a durable database for location data

| Data | Where | Why |
|---|---|---|
| **Current position of each online driver** | **Memory / Redis** (GEO index + per-driver hash with **TTL**) | ~375k writes/s, ~150 MB total, **only useful for seconds**, overwritten constantly; must be **fast** for 50k queries/s. **Losing it is fine**: drivers resend within 4 s |
| **Driver availability status for matching** | **Redis** (fast gate), with the **assignment** recorded durably in the trips DB | Matching needs speed; the **source of truth** for "who is on which trip" must be durable (Part 3) |
| **Location history during an active trip** (the route) | **Durable**: Kafka → a trip-trace store (Cassandra/DynamoDB, keyed by trip ID), compressed | Needed for **fare calculation**, receipts, **safety investigations**, disputes, insurance |
| **Raw location stream for analytics/ETA models** | **Kafka → data lake** (Parquet on S3), **sampled or aggregated**, tiered to cold storage | Valuable in bulk for models; too much (~3 TB/day) to keep at full resolution in a database |
| **Trips, payments, ratings** | **Durable database** (PostgreSQL by city, plus ledger) | Business records: must never be lost; transactions and constraints |

#### Why not write every location to a durable database?

| Reason | Detail |
|---|---|
| **Write rate** | ~375,000 writes/s, mostly **overwriting** the same 1.5M rows: heavy WAL, replication and index churn (B-tree random writes, Day 15) |
| **No value in durability** | A location from 10 seconds ago is useless for matching; after a crash, drivers resend within seconds |
| **Latency** | Matching and map views need sub-millisecond reads from memory |
| **Cost** | Storage and IOPS for data almost nobody reads |

#### Why not keep everything only in Redis?

| Reason | Detail |
|---|---|
| **Trips and money** | Assignments, fares and payments must survive failures and be auditable |
| **Trip routes** | Needed later for fares, safety and disputes: Redis TTLs and failover could lose them |
| **Redis failover can lose recent writes** (async replication, Day 10) | Acceptable for positions (refilled in seconds), not for trip state |

#### How to say it in an interview

> "Current driver locations live in memory: a Redis geo index of available drivers per city, plus a per-driver hash with a 30-second TTL. That's 375,000 overwrites a second but only about 150 MB, each value is useful for a few seconds, and if Redis loses it, drivers resend within four seconds, so durability adds cost without value. What must be durable goes elsewhere: the trip record, the driver assignment and payments go to PostgreSQL; the route of each active trip goes from Kafka to a trip-trace store, because fares, safety reviews and disputes need it; and the raw stream lands in the data lake, sampled, for ETA and demand models. So: memory for the present, a database for the trip, and the lake for history."

### Before/after: how an answer sounds

**Before**

> "We'll store driver locations in PostgreSQL with a spatial index."

The interviewer will ask, "At 375,000 updates a second, mostly overwrites of data that's stale in five seconds?"

**After**

> "PostGIS is great for places that don't move, but driver positions are a hot, short-lived stream, so I'd keep them in Redis geo sets per city, holding only available drivers, with per-driver TTLs so dead apps disappear from search. Nearby queries are GEOSEARCH within a radius, then exact distance and ETA ranking. Every update also goes to Kafka keyed by driver, where trip tracking writes the route of active trips durably and analytics keeps a sampled history in the lake."

### Remember this

- Geospatial indexes divide the map into **cells**; query the **pickup cell + neighbours**, then filter by exact distance.
- **Geohash:** prefix strings, simple, used by **Redis GEO**; watch cell **edges**. **Quadtree:** adaptive to density, in-memory, best for **static** places. **S2 / H3:** uniform cells on a sphere / hexagons; large-scale mobility and surge.
- Location updates: **~every 4 s**, persistent connections, **overwrite in place**, **TTL**, index **only available drivers**, shard by **city**, drop out-of-order updates, stream to **Kafka**.
- **Key trade-off:** **current positions in memory (Redis)**: huge write rate, tiny size, short-lived, loss is harmless. **Durable** storage for **trips, assignments, payments, and active-trip routes**. **Data lake** for sampled history.

### Quick self-check

The Redis shard holding London's driver locations fails, and the replica is promoted, but it's missing the last second of updates. What's the impact, and is that acceptable?

*(Answer: For a second or two, some drivers' positions are **slightly stale** (a few hundred metres at most), and a few drivers who just went busy or offline may still appear available. Impact is small and **self-healing**: drivers send new positions every **4 seconds**, refreshing the index, and TTLs remove dead entries. Matching still claims drivers **atomically** and checks their **durable assignment state** before an offer (Part 3), so a stale "available" entry can't cause a double assignment. That's exactly why short-lived location data can live in memory: losing it costs seconds of freshness, not correctness.)*

## Concept 1 (Part 3 of 3): Matching, Two Riders and One Driver, the Trip State Machine, ETA and Pricing

### The idea in one line

**Matching** finds nearby available drivers, ranks them by **ETA** (not straight-line distance), and **atomically claims** one before offering the ride, so two riders can never get the same driver (Day 20). The **trip** then moves through a strict **state machine** (requested → matched → arrived → started → completed → paid), with every transition **conditional** and **idempotent**. **ETA** comes from a routing engine, and **pricing** combines a base fare with a **surge multiplier** based on local supply and demand.

### Simple example: a restaurant host seating guests

A restaurant host (matching) sees two parties arrive at the same moment, and there's **one** free table near the window (one nearby driver).

- A careless host tells **both** parties "table 7 is yours." Chaos (double assignment).
- A good host **puts a "reserved" card on table 7** for the first party **before** walking them over (atomic claim). The second party is offered table 9 instead.
- If the first party decides not to sit there (driver declines), the card is **removed** and the table goes back on offer.

Then each table moves through steps: **seated → ordered → served → bill paid**. You can't serve a table that hasn't ordered, or charge one twice (state machine).

### Matching riders to nearby drivers

```
Ride requested at pickup P (city: London)
 1. Candidates: GEOSEARCH available drivers within r = 2 km of P (Part 2), up to ~30
    (widen to 4 km, then 8 km if too few)
 2. Filter: right product (standard/XL), not already offered, rating, vehicle constraints
 3. Rank by ETA to P (routing engine, Concept below), not straight-line distance
    (a driver 500 m away across a river may be 12 minutes away)
 4. Pick the best → ATOMIC CLAIM (next section) → send offer (10 to 15 s to accept)
 5. Accept → MATCHED.  Decline / timeout → release claim, mark "offered", next candidate
 6. No driver after N attempts / T seconds → tell the rider,
    suggest waiting or a surge price
```

| Design choice | Detail |
|---|---|
| **Matching Service per city** (sharded) | Small candidate sets, independent failure domains |
| **Rank by ETA**, plus factors | Driver heading (already driving towards P), acceptance rate, fairness across drivers |
| **Batch matching** (advanced) | Instead of matching each request instantly, collect requests for ~1 to 2 seconds and solve a small **assignment problem** across many riders and drivers, minimising total pickup time. Better overall, slightly slower. Mention as an optimisation |
| **Offer one driver at a time** (with short timeouts) | Avoids drivers racing each other; some systems offer to a few in parallel and take the first accept (needs the same atomic claim) |

### Handling two riders claiming one driver

**The race:** two ride requests arrive at the same moment; both nearby searches return **driver 42** as the best candidate. Both matching workers try to offer driver 42.

#### Fix 1: atomic claim on the driver's state (the main answer)

**In Redis (fast path):**

```
-- KEYS[1] = driver:42 state key; ARGV[1] = rideId, ARGV[2] = offer TTL (ms)
if redis.call('HGET', KEYS[1], 'status') == 'AVAILABLE' then
    redis.call('HSET', KEYS[1], 'status', 'OFFERED', 'rideId', ARGV[1])
    redis.call('PEXPIRE', KEYS[1] .. ':offer', ARGV[2])        -- offer timeout marker
    redis.call('ZREM', 'drivers:london:available', 'driver:42') -- hide from searches
    return 1
end
return 0                                                        -- someone else got him
```

**And durably, in the trips database (source of truth):**

```
UPDATE drivers SET state = 'ASSIGNED', current_ride_id = :rideId, version = version + 1
WHERE driver_id = :driverId AND state IN ('AVAILABLE', 'OFFERED')
  AND (current_ride_id IS NULL OR current_ride_id = :rideId);
-- 1 row → this ride got the driver; 0 rows → already taken, try the next candidate
```

| Detail | Why |
|---|---|
| **Check and change in one atomic step** | No check-then-act race (Day 20, Concept 1) |
| **Redis claim for speed, DB update on accept for durability** | Offers are fast; the **assignment** that matters is durable |
| **Unique constraint** "one active ride per driver" (`UNIQUE (driver_id) WHERE status IN ('MATCHED','ARRIVED','IN_PROGRESS')`) | Last line of defence |
| **Offer timeout** | If the driver doesn't respond, the claim **expires** and the driver returns to AVAILABLE |

#### Fix 2: single writer per area (alternative)

Route all matching for a **city zone** through **one matching worker** (partitioned queue by zone or H3 cell, Day 20 Concept 7). No two workers can assign the same driver, and the worker can do **batch matching**. Costs: zone boundaries, a hot zone (stadium) can bottleneck one worker.

#### And the reverse: one rider, two drivers

If offers go to **several drivers in parallel**, two may accept. The **ride** row also has a conditional transition: `UPDATE rides SET status='MATCHED', driver_id=:d WHERE ride_id=:r AND status='REQUESTED'`. The second accept gets 0 rows → that driver is released with "ride already taken."

### The trip state machine

```
REQUESTED ──match──→ MATCHED ──driver arrives──→ ARRIVED ──start──→ IN_PROGRESS
    │                   │                           │                    │
 cancel/no driver    cancel (rider/driver,       no-show (fee)        complete
    ▼                   fee rules)                  ▼                    ▼
 CANCELLED           CANCELLED                  CANCELLED            COMPLETED
                                                                          │ charge
                                                                          ▼
                                                       PAID
                                     (or PAYMENT_FAILED → retry/collect)
```

| Rule | Implementation |
|---|---|
| **Only valid transitions** | Conditional updates: `... SET status='IN_PROGRESS' WHERE ride_id=? AND status='ARRIVED'` (Day 20) |
| **Idempotent commands** | Each driver/rider action carries an **idempotency key**; retries (bad mobile networks!) don't double-apply |
| **Durable history** | Append each transition to a `ride_events` table (who, when, where): disputes, support, analytics |
| **Events out via outbox** | `RideMatched`, `RideStarted`, `RideCompleted` → Kafka (notifications, payments, analytics) |
| **Timers** | Offer timeout, driver arrival timeout, no-show window: scheduled jobs or a workflow engine (Temporal, Day 11) |
| **Driver state follows** | AVAILABLE → OFFERED → ASSIGNED (on a ride) → AVAILABLE again after completion or cancel |

#### Payment at the end (Day 11)

```
At request:   authorise an estimated amount (hold) on the rider's card
              (optional, reduces fraud)
At complete:  fare = f(distance, time, base, surge, tolls) from the trip trace
              → capture (or charge) with Idempotency-Key = rideId:charge
              → PAID; ledger entries for rider charge, driver earnings, platform fee
Failure:      PAYMENT_FAILED → retry later, try another method, or collect on next ride
              (never block the driver from being paid by their own schedule)
```

The **payment** is a separate service with the **safe retry** pattern (PENDING row, stable idempotency key, reconcile unknowns).

### ETA at a high level

| Piece | Detail |
|---|---|
| **Road graph** | The map as a graph (intersections = nodes, roads = edges), with **travel times** as edge weights |
| **Routing algorithm** | Shortest-path search (Dijkstra or A-star), made fast with precomputation such as **contraction hierarchies**, giving millisecond routes on continent-sized graphs |
| **Live traffic** | Edge weights updated from **recent driver speeds** (the location stream, aggregated), plus historical patterns by time of day |
| **ML correction** | A model adjusts raw routing ETAs using features (time, weather, area, events): Uber has described this approach publicly |
| **Usage** | Ranking candidates (ETA to pickup), rider estimates (pickup ETA, trip duration), fare estimates |
| **Caching / approximation** | For ranking many candidates, use fast approximations (cell-to-cell travel-time tables), then exact routing for the chosen one |

### Pricing and surge at a high level

```
Fare estimate = (base fare + per-km × distance + per-minute × time) × surge multiplier
                + booking fee + tolls, with a minimum fare
```

**Surge pricing idea:**

```
Every ~1 minute, per area (e.g. an H3 hexagon):
  demand = ride requests (and app opens) in the last few minutes
  supply = available drivers in and near the area
  ratio = demand / supply → multiplier (e.g. 1.0× up to 2.5×, smoothed and capped)
Effects: some riders wait or choose cheaper options (demand falls),
         drivers move towards surge areas (supply rises)
```

| Design point | Detail |
|---|---|
| **Computed by a stream job** (Day 16) | Flink/Kafka Streams aggregating requests and supply per hexagon, per minute |
| **Stored in a fast cache** | Pricing Service reads the current multiplier for the pickup cell |
| **Quote locking** | The rider sees a price/multiplier, which is **locked for a few minutes** (signed quote ID), so the price doesn't jump between estimate and request |
| **Smoothing and caps** | Avoid wild jumps between neighbouring areas or minutes; regulatory caps in some places |
| **Fairness and trust** | Show the multiplier clearly; many cities regulate surge during emergencies |

### Before/after: how an answer sounds

**Before**

> "We find the nearest driver and assign them to the ride."

The interviewer will ask, "What if two riders are matched with the same nearest driver at the same moment?"

**After**

> "Matching takes up to 30 available drivers within 2 km from the city's geo index, widening if needed, ranks them by routed ETA, and claims the best one atomically: a Lua script moves the driver from AVAILABLE to OFFERED for this ride and removes them from the search set, so a second ride's claim fails and moves to the next candidate. On accept, the database records the assignment with a conditional update plus a unique index of one active ride per driver, and the ride itself moves REQUESTED to MATCHED conditionally, so two accepting drivers can't both win. Offers time out after 10 seconds and release the driver. The trip then follows a state machine with conditional, idempotent transitions and an event log, and payment at completion uses the ride ID as the idempotency key."

### Remember this

- **Matching:** nearby available drivers from the geo index → filter → **rank by ETA** → **atomic claim** → offer with timeout → accept or next. Widen radius if needed. **Batch matching** as an optimisation.
- **Two riders, one driver:** **atomic claim** (Redis Lua: AVAILABLE → OFFERED, remove from search) + **durable conditional assignment** + **unique "one active ride per driver"**. Or a **single writer per zone**.
- **One rider, two drivers:** conditional `REQUESTED → MATCHED` on the ride.
- **Trip state machine:** REQUESTED → MATCHED → ARRIVED → IN_PROGRESS → COMPLETED → PAID (plus CANCELLED). **Conditional, idempotent transitions**, event log, outbox, timers.
- **Payment:** authorise early, charge at completion with **rideId** as idempotency key, ledger entries.
- **ETA:** road graph + fast shortest-path (contraction hierarchies) + live traffic + ML correction.
- **Surge:** per-hexagon **demand/supply** ratio from a stream job, smoothed and capped, **quote locked** for a few minutes.

### Quick self-check

A driver accepts an offer, but their phone loses signal and the app retries the "accept" three times. Meanwhile, the offer timed out after the first attempt, and the ride was offered to another driver, who also accepted. What should happen, and how does the design guarantee it?

*(Answer: Only **one** driver can be assigned. The ride's transition `REQUESTED → MATCHED` (or `OFFERED_TO:driverA → MATCHED`) is a **conditional update**: whichever accept is processed first **while the ride is still unassigned** wins; the other gets **0 rows** and is told "ride no longer available," and their claim is released. The first driver's three retries carry the **same idempotency key**, so they count as **one** accept; if they arrive **after** the offer expired and the second driver already has the ride, they fail cleanly. The **unique active-ride constraint** per driver and the **driver state** checks prevent any driver holding two rides.)*

## Concept 2: The 40-Minute Ride-Sharing Answer, Comparing with References, and the One-Page Summary

### The idea in one line

As yesterday: present the design in **40 minutes**, **compare** with a reference solution to find gaps, and write a **one-page summary**. Ride-sharing answers are judged mostly on three things: a convincing **geospatial index**, a clear story for **location data** (memory vs durable), and **safe matching** under concurrency.

### Simple example: a driving test

In a driving test, the examiner doesn't check everything equally. A few things **always** matter: mirrors, speed, and junctions. Get those right and small slips are forgiven; get them wrong and nothing else saves you. In a ride-sharing interview, the "mirrors, speed and junctions" are **geo indexing, location data handling and matching correctness**.

### The pacing plan (45-minute interview)

| Time | Step | What you do |
|---|---|---|
| **0 to 5 min** | Clarify | Trip types, scale and cities, update interval, matching speed, accept/decline, ETA/pricing/surge, payments. State out of scope (pooling, delivery) |
| **5 to 10 min** | Estimate | Location updates/s (~375k), current state size (~150 MB), ride requests/s, nearby queries/s, trip storage. **Conclusions** |
| **10 to 20 min** | High-level design | APIs, diagram, the request-to-payment flow |
| **20 to 35 min** | Deep dives | **Geo indexing** (geohash vs quadtree vs S2/H3), **location data placement** (the key trade-off), **matching + atomic claim** |
| **35 to 45 min** | Trade-offs | State machine and payments, ETA and surge briefly, failures, 10× growth, monitoring |

### What reference solutions usually emphasise

| Point | Why it matters |
|---|---|
| **Location updates are the dominant write load** | Drives the whole storage design |
| **In-memory geo index** (Redis GEO / geohash / quadtree / S2/H3) | Fast nearby searches |
| **Sharding by region** | Locality, independent failure domains |
| **Persistent connections** to drivers (WebSocket) for updates and offers | Efficiency and push |
| **Matching with locking/claiming** a driver | No double assignment |
| **Trip state machine** with durable storage | Correctness, history |
| **ETA via routing service**, not straight-line distance | Ranking quality |
| **Surge pricing from supply/demand per area** | Market balance |
| **Payments** separate, idempotent | No double charges |
| **Failure handling**: driver app disconnects, region failover | Real-world robustness |

**Commonly missed:** location **TTLs** (ghost drivers), **out-of-order** updates, checking **neighbouring cells**, **offer timeouts**, the **reverse race** (two drivers accept one ride), **quote locking** for surge, and keeping **trip routes** durably for fares and disputes.

### The model answer, in short

**Minutes 0 to 5:**

> "I'll clarify, estimate, sketch the design, go deep on geo indexing, location data and matching, then trade-offs. I'll assume standard rides, not pooling, 20 million trips a day across hundreds of cities, 1.5 million drivers online at peak sending a location every four seconds, drivers accept or decline offers, and we need ETAs, fare estimates with surge, live tracking and payment at the end. Matching should produce an offer within a few seconds, a driver can never have two rides, and trips and payments must never be lost or duplicated."

**Minutes 5 to 10:**

> "1.5 million drivers every 4 seconds is about 375,000 location updates a second, but the current state is only about 150 MB, and each position is stale within seconds. Ride requests are about 230 a second on average and maybe 1,200 at peak. Nearby-driver queries are tens of thousands a second. Trips are about 40 GB a day. So: locations are a memory problem, matching is a correctness problem, and everything is local to a city, so we shard by region."

**Minutes 10 to 20:** APIs, the diagram, and the flow from estimate to payment.

**Minutes 20 to 35:** geo index options and the choice; the key trade-off; matching with atomic claims and the reverse race.

**Minutes 35 to 45:** state machine and payments, ETA and surge in a minute each, failures, 10×, monitoring.

### The key trade-off, in one breath

> "Current driver positions live in memory, in Redis geo indexes per city with per-driver TTLs: it's 375,000 overwrites a second of data that's useless after a few seconds and is resent every four seconds, so durability adds cost and latency for no benefit. What must survive goes to durable storage: the trip, the driver assignment and the payment in PostgreSQL, and each active trip's route via Kafka into a trip-trace store for fares and disputes. The raw stream goes to the data lake, sampled, for ETA and demand models."

### Failures to discuss

| Failure | Handling |
|---|---|
| **Driver app loses connection** | TTL removes the driver from search after ~30 s; on an active trip, the rider sees "updating location"; the trip continues and the route gap is filled from later points |
| **Redis city shard fails** | Replica promotion; a few seconds of stale positions; drivers refill it within 4 s (Part 2 self-check) |
| **Matching Service instance crashes** mid-offer | Claims have **TTLs** (released automatically); ride stays REQUESTED; another instance resumes from the durable ride state |
| **Payment provider down** | Trip completes; payment retried later (PAYMENT_FAILED → retry), driver earnings unaffected |
| **Big event ends** (stadium) | Surge rises; matching zone hot spot: batch matching, wider radius, waiting room-style queuing for requests |
| **Region outage** | Cities fail over to another region (active-passive per city group), drivers reconnect and resend positions; trips restored from replicated durable stores (Day 17) |

### What breaks first at 10×

| Pressure | Mitigation |
|---|---|
| **Location writes** (~3.75M/s) | More Redis shards per city (by cell), reduce update frequency when parked, edge aggregation in gateways |
| **Nearby queries** | Cache coarse results per cell for a second or two (map views), separate exact queries for matching |
| **Matching in dense hot spots** | Batch matching per cell, single writer per zone |
| **Kafka location stream** | More partitions, sampling for analytics |

### What to monitor

| Metric | Why |
|---|---|
| **Time to match** (request → accepted offer) p50/p99 and **match rate** | Core experience |
| **Location update lag** and **stale-driver rate** (offers to drivers who've vanished) | Data freshness |
| **Offer acceptance rate**, timeouts | Matching quality |
| **Double-assignment detections** (should be zero) | Correctness |
| **ETA accuracy** (predicted vs actual) | Ranking and trust |
| **Surge levels by area**, supply/demand | Market health |
| **Payment success rate**, unknown payments | Money |

### Self-review checklist

Score yourself (1 point each).

**Clarify and estimate (7)**

- [ ] Asked about trip types, cities, accept/decline, ETA/pricing, payments
- [ ] Location updates/s with the update interval
- [ ] Current location state size
- [ ] Ride requests/s and nearby queries/s
- [ ] Trip storage
- [ ] Conclusion: location = memory problem, matching = correctness problem
- [ ] Conclusion: shard by region

**Design (8)**

- [ ] APIs for drivers (persistent connection) and riders
- [ ] Clear diagram: location path, ride/matching path, pricing, ETA, payments
- [ ] Geo index choice explained (geohash/Redis GEO vs quadtree vs S2/H3)
- [ ] Querying neighbouring cells, then exact distance
- [ ] TTLs and "available only" in the search index
- [ ] Ranking by ETA, not straight-line distance
- [ ] Trip state machine with conditional transitions
- [ ] Payments with idempotency

**Key trade-off and correctness (8)**

- [ ] What goes in memory vs durable storage, with reasons
- [ ] Why not every location in a database
- [ ] Why not everything only in Redis
- [ ] Atomic claim of a driver (two riders, one driver)
- [ ] Durable assignment + unique constraint
- [ ] Reverse race (two drivers accept one ride)
- [ ] Offer timeouts and releases
- [ ] Out-of-order location updates

**Delivery (7)**

- [ ] Finished within 40 minutes
- [ ] Said the plan first
- [ ] Checked in with the interviewer
- [ ] Surge and ETA explained briefly but clearly
- [ ] Failures discussed
- [ ] Monitoring named
- [ ] Clean diagram

**Scoring (30 points):** 26 to 30 strong; 20 to 25 redo the weakest section; below 20 re-read Parts 1 to 3 and redo the run.

### The one-page summary (model)

```
RIDE SHARING: ONE-PAGE SUMMARY
Scale:     20M trips/day (~230 req/s, ~1.2k peak); 1.5M drivers online at peak
           location every 4 s → ~375k updates/s; current state ≈ 150 MB; trips ≈ 40 GB/day
Location:  drivers → WebSocket gateway → Location Service → Redis per city:
           GEO set of AVAILABLE drivers + driver hash with 30 s TTL; drop out-of-order
           → Kafka: active-trip routes → trip-trace store; sampled history → data lake
Geo index: geohash (Redis GEO), query cell + 8 neighbours, exact distance;
           quadtree for static places; S2/H3 at large scale (H3 hexagons for surge)
Matching:  candidates within 2 km (widen) → filter → rank by routed ETA
           → ATOMIC CLAIM (Lua: AVAILABLE→OFFERED, remove from set) → offer 10 s
           → accept → durable conditional assignment + UNIQUE active ride per driver
           ride REQUESTED→MATCHED conditional (two drivers can't both win)
Trip:      REQUESTED→MATCHED→ARRIVED→IN_PROGRESS→COMPLETED→PAID (+CANCELLED);
           conditional, idempotent transitions; event log; outbox; timers
Payment:   authorise early, charge at completion (Idempotency-Key = rideId), ledger
ETA/price: road graph + contraction hierarchies + live traffic + ML;
           fare × surge(demand/supply per hexagon, smoothed, capped, quote locked)
KEY TRADE-OFF: memory/Redis for current positions (huge write rate, tiny, short-lived,
               loss harmless); durable DB for trips/assignments/payments and trip routes
Shard by:  city/region. Monitor: time to match, stale drivers, double assignments (0),
           ETA accuracy, payment success
```

### Before/after: how an answer sounds

**Before**

> "It's like Uber: we track drivers, find the closest one, and charge the rider."

The interviewer will ask, "Where do 375,000 location updates a second go, and how do you stop two riders getting the same driver?"

**After**

> "Positions go to Redis geo sets per city with TTLs, never to the transactional database; matching claims drivers atomically and records assignments with conditional updates and a unique active-ride constraint; trips follow a state machine with idempotent transitions; and only trip routes, trips and payments are stored durably."

### Remember this

- Interviewers judge ride-sharing on **geo indexing**, **location data placement**, and **matching correctness**.
- Pace: **5, 5, 10, 15, 10** minutes. Deep dives: **geo index, memory vs durable, atomic claim**.
- Commonly missed: **TTLs, out-of-order updates, neighbour cells, offer timeouts, the reverse race, quote locking, durable trip routes**.
- Keep the **key trade-off** as one memorised paragraph.

### Quick self-check

In your comparison, a reference solution uses a **quadtree** for drivers, while you used Redis GEO (geohash). How would you justify your choice, and when would you switch?

*(Answer: Drivers **move constantly** (375k updates/s), so an index where each update is a simple **key overwrite** (Redis GEO, geohash/S2/H3 cell IDs) is easier to keep current, shard by city, and replicate than an **in-memory tree** that must be updated or rebuilt as points cross node boundaries; neighbour-cell queries plus exact distance give correct results. A **quadtree** shines when density varies hugely and points are **static or slow-changing** (restaurants, places), or when you need adaptive "k nearest" searches; it could also be rebuilt every few seconds per city as a read-optimised snapshot. I'd switch to **S2/H3 cell IDs** at very large scale for uniform cells and coverings, and use H3 for surge areas.)*

## Day 23 Wrap-up

### Day 23 is complete

You've covered the ride-sharing case study:

1. Requirements, estimates and the high-level design (location path and ride path)
2. Geospatial indexing (geohash, quadtree, S2/H3) and real-time location updates, plus the key trade-off (memory vs durable)
3. Matching, two riders and one driver, the trip state machine, payment, ETA and surge pricing
4. The 40-minute answer, comparing with references, failures, a self-review checklist, and a model one-page summary

### Practice for today (the Week 4 rhythm, 2 hours)

- **15 min:** read the problem again and write down your own requirements and numbers.
- **45 min:** design ride sharing **on paper, without looking**, covering:
    - Geospatial indexing: geohash, quadtree, S2 cells (and which you'd choose)
    - Real-time driver location updates
    - Matching riders to nearby drivers, and two riders claiming one driver
    - The trip state machine: requested, matched, started, completed, paid
    - ETA and pricing at a high level, and the surge idea
- **30 min:** compare with a reference solution (Alex Xu, Hello Interview, or ByteByteGo) and with Concepts 1 and 2 here. List what you **missed**.
- **30 min:** write your own **one-page summary** with the key trade-offs.

### You're done with Day 23 when

You can explain what to store in memory/Redis vs a durable database for location data, and why.
