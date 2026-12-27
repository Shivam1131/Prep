# System Design Study Notes

**Day 6: Caching**

## Syllabus for Day 6: Caching

Each day follows the same 2-hour split: 45 min learn, 45 min practice, 30 min notes.

### Topics

- Where to cache: client, CDN, API gateway, application, database
- Patterns: cache-aside, read-through, write-through, write-back, write-around
- Eviction: LRU, LFU, TTL
- Redis basics: data structures, persistence, clustering
- Problems: cache stampede, cache penetration, cache avalanche, stale data
- Cache invalidation strategies
- CDN: push vs pull, what to put on it

### Practice

- Add caching to your Day 3 e-commerce design: what do you cache, for how long, and how do you invalidate it?
- Handle a "viral product" that suddenly gets 100x traffic.

### You're done when

You can name three ways a cache can break a system and fix each one.

## Concept 1: Where to Cache

### The idea in one line

A **cache** is a small, fast store that keeps **copies of data you read often**, so you don't have to fetch it from the slow original source every time.

### Simple example: a kitchen

- **The slow source:** the warehouse across town (the database).
- **The cache:** the fridge in your kitchen. You keep the things you use daily there.
- Most of the time, you grab what you need from the fridge. Only when it's missing do you drive to the warehouse.

### Why caching matters (back to Day 1)

Remember the latency numbers:

| Operation | Approx. time |
|---|---|
| Read from memory (RAM) | ~100 ns |
| Network round trip in the same data center | ~0.5 ms |
| Database query (disk-backed) | ~5 ms or more |
| Cross-continent round trip | ~150 ms |

A cache turns a **5 ms database query** into a **sub-millisecond memory lookup**, and protects the database from load.

### The key number: hit ratio

- **Cache hit:** the data is in the cache. Fast.
- **Cache miss:** it isn't, so we go to the source (and usually store the result in the cache).

> **Hit ratio = hits ÷ (hits + misses)**

**Example:** 1,000 requests per second, 95% hit ratio.

- 950 requests are served by the cache.
- Only **50 requests per second** reach the database.

**Before (no cache):** 1,000 queries per second hit the database.

**After (95% hit ratio):** 50 queries per second hit the database, a **20x reduction**.

Even a modest hit ratio changes everything. Going from 90% to 99% cuts database load by another **10x**.

### The request path: caches at every layer

A request can be answered at **many points** along the way. The earlier it is answered, the faster and cheaper it is.

```
User's device
   │  1. Browser / client cache
   ▼
CDN (edge server near the user)
   │  2. CDN cache
   ▼
API gateway / reverse proxy
   │  3. Gateway cache
   ▼
Application server
   │  4. In-process cache, then distributed cache (Redis)
   ▼
Database
      5. Database's own buffer cache
```

### Layer 1: Client cache (browser or mobile app)

The data is stored **on the user's own device**.

**What it holds:** images, CSS, JavaScript, API responses, app data.

**How it is controlled:** HTTP headers.

```
Cache-Control: public, max-age=86400     (keep for 1 day)
ETag: "abc123"                            (a version tag for checking freshness)
```

- With `max-age`, the browser doesn't even ask the server until it expires.
- With an **ETag**, the browser asks "has this changed?", and the server replies **304 Not Modified** (no body), which is tiny and fast.

| Pros | Cons |
|---|---|
| **Fastest possible**: no network at all | **You can't clear it.** The data sits on millions of devices outside your control |
| **Zero load** on your servers | Different users may see different versions |
| Free | Not for private or sensitive data on shared devices |

**Best for:** static files and rarely changing content.

**Tip:** put a version or hash in file names (`app.3f9a1c.js`), so a new release gets a **new URL** and old caches are simply ignored.

### Layer 2: CDN (Content Delivery Network)

A network of servers **around the world**. Users get content from the **nearest edge server**.

```
User in Pune → CDN edge in Mumbai (cached)  ✔  fast
Origin server in the US                      only if the CDN doesn't have it
```

**What it holds:** images, videos, CSS, JS, downloads, and sometimes whole pages or API responses.

| Pros | Cons |
|---|---|
| **Short distance** to the user (low latency worldwide) | Costs money per GB |
| **Absorbs huge traffic**, including spikes and attacks | Updating content means **purging** many edge servers |
| Protects your origin servers | Not suited to highly personal or fast-changing data |

**Best for:** static assets, media, and public content. (We'll cover CDNs in detail later today.)

### Layer 3: API gateway or reverse proxy cache

The gateway (Nginx, Varnish, Kong, a cloud gateway) can cache **responses** before they reach your application.

```
GET /products/42   → first request: forwarded to the app, and the response is cached
GET /products/42   → next requests: answered by the gateway,
                     and the app never sees them
```

| Pros | Cons |
|---|---|
| **Protects all services** behind it | Must be careful with **personalised** responses (cache keys must include the user, or skip caching) |
| No code changes in the app | Coarse control over what is cached |
| Good for public GET endpoints | Needs sensible expiry and purge rules |

**Best for:** public, read-heavy GET endpoints (product pages, catalog lists).

### Layer 4: Application cache

This is the layer **you control most**, and the one interviewers ask about most. It has two kinds.

#### 4a. In-process (local) cache

Data kept **inside the application's own memory**, such as Caffeine or Guava in Java.

```
Cache<Long, Product> cache = Caffeine.newBuilder()
    .maximumSize(10_000)
    .expireAfterWrite(Duration.ofMinutes(5))
    .build();

Product p = cache.get(productId, id -> productRepo.findById(id));
```

| Pros | Cons |
|---|---|
| **Fastest** (just a memory read, no network) | Each server has **its own copy**, so servers can disagree |
| No extra infrastructure | **Memory limited** to the app's heap (and affects garbage collection) |
| Great for **hot keys** (spreads load across all servers) | **Lost on restart**, so a new deployment starts cold |
|   | Hard to invalidate **across all servers** at once |

**Best for:** small, rarely changing, very hot data (config, feature flags, reference data, a viral product for a few seconds).

#### 4b. Distributed cache (Redis, Memcached)

A **separate cluster** of cache servers that **all your app servers share**.

```
App server 1 ┐
App server 2 ├──→ Redis cluster  (one shared copy)
App server 3 ┘
```

| Pros | Cons |
|---|---|
| **One shared copy**, so all servers see the same data | **A network hop** (about 0.5 ms), slower than local memory |
| Much **larger** capacity (many machines) | Another system to run, monitor, and pay for |
| **Survives app restarts** and deployments | Becomes a **critical dependency** (if it fails, the database takes the load) |
| Easier to invalidate in one place | Needs serialisation of objects |

**Best for:** sessions, shared lookups, computed results, rate-limit counters, and anything several servers need to agree on.

#### Two-level cache (the best of both)

```
Request → local cache (Caffeine, ~1 µs)
        → Redis (~0.5 ms)
        → database (~5 ms)
```

Use a short local TTL (a few seconds) in front of Redis, to protect Redis from hot keys.

### Layer 5: Database cache

Databases cache **on their own**, without you doing anything.

- **Buffer pool / page cache:** recently used data pages are kept in memory (PostgreSQL's `shared_buffers`, MySQL's InnoDB buffer pool).
- **Query plan cache:** reuses the plan for repeated queries.
- (MySQL used to have a query result cache, but it was **removed in MySQL 8.0** because it caused contention.)

You help it by giving the database **enough memory** and writing **index-friendly queries**. This layer is automatic, but it is **not a substitute** for an application cache, because every request still reaches the database.

### All the layers side by side

| Layer | Where it lives | Speed | Shared by users? | Easy to invalidate? | Best for |
|---|---|---|---|---|---|
| **Client** | User's device | Fastest | No (per device) | **No** (use versioned URLs) | Static files, rarely changing data |
| **CDN** | Edge servers worldwide | Very fast | Yes | Medium (purge) | Static assets, media, public pages |
| **Gateway / proxy** | In front of your services | Fast | Yes | Medium | Public GET endpoints |
| **In-process** | App server memory | Fastest server-side | No (per server) | Hard | Small, hot, rarely changing data |
| **Distributed (Redis)** | Separate cache cluster | Fast (about 0.5 ms) | Yes | **Easy** | Shared data, sessions, computed results |
| **Database** | Inside the database | Automatic | Yes | Automatic | Everything, with no effort from you |

### A guiding rule

> **The closer to the user, the faster and cheaper the cache, but the harder it is to keep fresh.**

- Far from the user (database, Redis): easy to **update and invalidate**, but a longer trip.
- Close to the user (browser, CDN): **very fast**, but your data may be **stale** and hard to clear.

So match the layer to **how often the data changes** and **how bad stale data would be**.

### What to cache where (an e-commerce example)

| Data | Changes how often? | Where to cache |
|---|---|---|
| Logo, CSS, JS, product images | Almost never | Browser + **CDN** (long expiry, versioned names) |
| Product description page (public) | Occasionally | CDN or gateway (short expiry), plus Redis |
| Category lists, site config | Rarely | **In-process** cache plus Redis |
| Product price and stock | Often, and accuracy matters | Redis with a **short TTL**, and check the database at checkout |
| User's shopping cart | Per user, changes often | **Redis** |
| Login sessions | Per user, short-lived | **Redis** |
| Payment and account balance | Critical | **Don't cache**, or only with very careful rules |

### What NOT to cache (or cache very carefully)

- **Highly sensitive data** (payments, personal info), unless it's safe and encrypted.
- **Data that must always be exactly current** (an account balance before a payment).
- **Per-user data on shared caches**, unless the cache key includes the user.
- **Data that is rarely read.** Caching it wastes memory with no benefit.
- **Data that changes on almost every read.** The hit ratio will be near zero.

### Before/after: how an answer sounds

**Before**

> "We'll add Redis to make it faster."

**After**

> "I'd cache in layers. Static assets go on a CDN with versioned file names and long expiry. Public product pages get a short gateway cache. Category data uses a small in-process cache in front of Redis. Product details and carts live in Redis with sensible TTLs. Prices and stock are checked against the database at checkout, because stale data there causes real damage."

### Remember this

- **A cache keeps copies of hot data** in a faster place. A **95% hit ratio** cuts database load by **20x**.
- **Layers:** client, CDN, gateway, application (local and Redis), and database.
- **Closer to the user = faster, but harder to invalidate.**
- Match the layer to **how often the data changes** and **how bad stale data is**.
- Don't cache **critical, sensitive, or constantly changing** data without care.

### Quick self-check

Your site's logo, CSS, and JavaScript files change only with each new release. Where should you cache them, and how do you make sure users get the new version after a release?

*(Answer: Cache them in the **browser and on a CDN** with a long expiry (like a year). Put a **version or content hash in the file name** (such as `app.3f9a1c.js`), so a new release has a new URL and the old cached copies are simply ignored.)*

## Concept 2 (Part 1 of 3): Cache-Aside and Read-Through

### The idea in one line

A **caching pattern** is the **rule for who talks to the cache and the database, and in what order**. These first two patterns are about **reading** data.

### The 5 patterns (a quick map)

| Pattern | About | Who handles the cache? |
|---|---|---|
| **Cache-aside** | Reading | Your application |
| **Read-through** | Reading | The cache itself |
| **Write-through** | Writing | The cache, writing to the database at once |
| **Write-back** (write-behind) | Writing | The cache, writing to the database later |
| **Write-around** | Writing | Skips the cache and goes straight to the database |

Today's part covers the first two.

### Pattern 1: Cache-aside (also called lazy loading)

#### The idea

**Your application code** manages the cache. The cache is just a "side" store, and it knows nothing about the database.

#### The read flow

```
1. App asks the cache:        GET product:42
2. HIT?  → return it. Done.
3. MISS? → read from the database
4.         store the result in the cache (with an expiry)
5.         return it
```

#### A picture

```
          ┌──────── 1. check ────────→ Cache
App ──────┤                            │ miss
          └── 2. read on miss ──→ Database
          └── 3. save to cache ──→ Cache
```

#### In code (Java)

**Before (no cache, every read hits the database):**

```
public Product getProduct(long id) {
    return productRepo.findById(id);
}
```

**After (cache-aside):**

```
public Product getProduct(long id) {
    String key = "product:" + id;

    Product cached = redis.get(key);
    if (cached != null) {
        return cached;                          // hit
    }

    Product product = productRepo.findById(id); // miss: go to the database
    if (product != null) {
        redis.set(key, product, Duration.ofMinutes(10));
    }
    return product;
}
```

Spring can do this for you with an annotation:

```
@Cacheable(value = "products", key = "#id")
public Product getProduct(long id) {
    return productRepo.findById(id);
}
```

#### The write side of cache-aside

When data changes, **update the database first, then delete the cache entry**.

```
public void updateProduct(Product p) {
    productRepo.save(p);                  // 1. update the database
    redis.delete("product:" + p.getId()); // 2. remove the stale copy
}
```

The next read is a miss, so it reloads fresh data from the database.

**Why delete instead of update the cache?**

- Updating the cache with new data can go wrong if two updates cross each other (we'll see this in Part 3).
- Deleting is simpler and safer. The cache refills itself on the next read.

#### Why cache-aside is so popular

| Benefit | Why |
|---|---|
| **Only caches what is actually requested** | No wasted memory on data nobody reads |
| **The cache can fail safely** | If Redis is down, the app still works by reading from the database (slower) |
| **Flexible** | You decide what to cache, for how long, and in what shape |
| **Simple to understand** | Check, miss, load, save |
| **Works with any cache and any database** | They don't need to know about each other |

#### The costs

| Cost | What it means |
|---|---|
| **The first request is always slow** | A miss costs a cache check, a database read, and a cache write ("cold start") |
| **Code in every place that reads** | The check-and-load logic must be repeated (or wrapped in a helper) |
| **Stale data is possible** | If the database changes without clearing the cache, users see old data until expiry |
| **Thundering herd on a miss** | If a popular key expires, many requests all miss together and hit the database (Concept 5) |
| **A small race condition** | A read and a write at the same moment can leave stale data in the cache (Part 3) |

#### Where it fits

This is the **default choice** for most apps. Use it for **read-heavy data**, like products, profiles, and settings, where a short delay in seeing updates is acceptable.

### Pattern 2: Read-through

#### The idea

The **cache itself** loads data from the database on a miss. Your application only ever talks to the cache.

#### The read flow

```
1. App asks the cache:  GET product:42
2. HIT?  → return it.
3. MISS? → the CACHE reads from the database,
           stores the result, and returns it to the app.
```

#### A picture

```
App ────→ Cache ────→ Database
          (on a miss, the cache fetches and keeps the data)
```

The app never touches the database directly for reads.

#### Cache-aside vs read-through

|   | Cache-aside | Read-through |
|---|---|---|
| Who loads data on a miss | **Your app** | **The cache library or service** |
| App code | Has the check-and-load logic | Just calls `cache.get(key)` |
| Cache knows about the database? | No | **Yes** (you give it a loader function) |
| Flexibility | High | Lower |
| Cache failure | App can fall back to the database | Depends on the setup |

**The same logic, but the cache owns it.**

#### In code (Caffeine, a Java cache with a built-in loader)

```
LoadingCache<Long, Product> cache = Caffeine.newBuilder()
    .maximumSize(10_000)
    .expireAfterWrite(Duration.ofMinutes(10))
    .build(id -> productRepo.findById(id));   // the loader

Product p = cache.get(42L);   // on a miss, Caffeine calls the loader for you
```

Here, the app just asks for the data. The cache runs the loader on a miss.

#### A bonus: built-in protection from stampedes

Good read-through caches make sure that if 1,000 requests miss on the **same key** at once, **only one** loader call runs, and the rest wait for its result. With plain cache-aside, you'd have to build this yourself.

#### Where it appears in real life

- **In-process caches** like Caffeine and Guava `LoadingCache`.
- **Managed or enterprise caches** such as AWS DynamoDB Accelerator (DAX), and caching layers in some data grids (Hazelcast, Ehcache, Oracle Coherence).
- **Redis itself is not read-through.** It is a plain store, so with Redis you normally use cache-aside (or add a library layer on top).

#### The costs

| Cost | What it means |
|---|---|
| **Tied to your data source** | The cache needs to know how to load from the database |
| **Less flexible** | A uniform way of loading, so special cases are harder |
| **The first request is still slow** | A cold start looks the same as in cache-aside |
| **A failing cache can block reads** | If the cache is the only path to the data, its failure is serious |

#### Where it fits

- **Read-heavy** data with a simple "load by key" rule.
- When you want **less cache code** spread across your app.
- **Local caches inside one application**, where the loader is just a function.

### Side by side

|   | Cache-aside | Read-through |
|---|---|---|
| Typical with | **Redis, Memcached** | Caffeine, Guava, Hazelcast, DAX |
| Who writes the cache-miss logic | You | The cache |
| Simplicity for the app | More code | Less code |
| Control | Full | Limited |
| Safe if the cache is down | **Yes** (read from the database) | Depends |

### Before/after: how an answer sounds

**Before**

> "We'll cache product data in Redis."

**After**

> "I'll use cache-aside with Redis for product data. The service checks Redis first, loads from the database on a miss, and stores the result with a 10-minute TTL. On an update, we write to the database first and then delete the cache key. If Redis goes down, reads fall back to the database, so the cache is an optimisation and not a single point of failure."

### Remember this

- **Cache-aside:** the **app** checks the cache, loads from the database on a miss, and fills the cache. On writes, **update the database, then delete the cache key.**
- **Read-through:** the **cache** loads from the database on a miss, so the app only talks to the cache.
- **Cache-aside is the default** with Redis. **Read-through** is common in local caches (Caffeine).
- Both are great for **read-heavy data**, and both have a **slow first request** and some **staleness**.

### Quick self-check

Your app uses Redis, and the product's price changes in the database. Which should happen first, and what should you do with the cache entry?

*(Answer: **Update the database first**, then **delete the cache entry** (not update it). The next read is a miss and reloads the fresh price from the database.)*

## Concept 2 (Part 2 of 3): Write Patterns (Write-Through, Write-Back, Write-Around)

### The idea in one line

Part 1 covered **reading**. These three patterns decide what happens when data is **written or changed**: do you update the cache, the database, or both, and **when**?

### The problem

When a product's price changes, the database has the new price. The cache may still hold the **old** one. Each write pattern is a different answer to: **how do the cache and the database stay in agreement, and what does it cost?**

### Pattern 3: Write-through

#### The idea

Every write goes to the **cache and the database together**, and the write is only "done" when **both** are updated.

#### The write flow

```
1. App writes the new value
2. Cache stores it
3. Database stores it (at the same time, in the same operation)
4. Only then does the app get "done"
```

#### A picture

```
App ──write──→ Cache ──write──→ Database
                 │                  │
                 └──── both done ───┘ → reply "done"
```

#### In code (Java)

**Before (database only, so the cache may be stale):**

```
productRepo.save(product);
```

**After (write-through style):**

```
productRepo.save(product);                           // 1. database (source of truth)
redis.set("product:" + product.getId(), product,     // 2. cache gets the new value
          Duration.ofMinutes(10));
```

(In a true write-through cache, the cache layer does both steps for you. Done by hand, the idea is the same.)

#### What it does well

| Benefit | Why |
|---|---|
| **The cache is always fresh** | Right after a write, the cache already holds the new value |
| **Reads right after writes are fast and correct** | No miss and no stale data |
| **Simple to reason about** | Cache and database agree after every write |
| **Safe for data** | The database has the data before you say "done" |

#### The costs

| Cost | What it means |
|---|---|
| **Slower writes** | Each write waits for two stores (cache plus database) |
| **Caches data that may never be read** | Memory is wasted on items nobody asks for (a TTL helps) |
| **Two writes can disagree** | If the database write works but the cache write fails, the cache is stale. A TTL is the safety net |
| **Doesn't reduce write load** | The database still gets every single write |

#### Where it fits

- Data that is **read soon after it is written**, and must be **fresh** (user profile, settings, preferences).
- Often paired with **read-through**, so the cache handles both directions.
- When **consistency matters more than write speed**.

### Pattern 4: Write-back (also called write-behind)

#### The idea

Write to the **cache only**, reply "done" **immediately**, and let the cache write to the database **later**, in the background.

#### The write flow

```
1. App writes the new value
2. Cache stores it, and replies "done" at once   (very fast)
3. Later (after a delay or in a batch), the cache writes it to the database
```

#### A picture

```
App ──write──→ Cache ──→ "done"   (fast)
                 │
                 └── later, in the background ──→ Database
```

#### A simple example: counting page views

**Before (every view hits the database):**

```
// 1,000 views per second = 1,000 database updates per second
postRepo.incrementViews(postId);
```

**After (write-back with a flush):**

```
// Every page view only touches Redis (fast)
redis.incr("views:post:" + postId);

// A background job runs every 5 seconds
@Scheduled(fixedDelay = 5000)
public void flushViews() {
    for (String key : redis.scan("views:post:*")) {
        long delta = redis.getDel(key);                 // take the count and reset it
        // ONE update: views = views + delta
        postRepo.addViews(extractPostId(key), delta);
    }
}
```

**The result:**

- Before: **1,000** database writes per second.
- After: **one** write every 5 seconds, adding about 5,000 views at once.

#### What it does well

| Benefit | Why |
|---|---|
| **Very fast writes** | The app only waits for the cache (memory) |
| **Far less database load** | Many writes to the same item are **combined** into one |
| **Batching** | Many small writes become a few big ones, which databases love |
| **Absorbs spikes** | A burst of writes is soaked up by the cache and spread out over time |
| **Survives short database outages** | Writes keep being accepted while the database recovers |

#### The costs (this is the risky one)

| Cost | What it means |
|---|---|
| **Data loss risk** | If the cache crashes **before** it flushes, those writes are **gone forever** |
| **The database is behind** | Other readers (reports, other services, a restore) see **old data** for a while |
| **More complex** | You need flushing logic, retries on failure, and ordering rules |
| **Flush failures** | If the database rejects a write later, the user has already been told "done" |
| **Harder to debug** | The data lives in two places that are temporarily different |

#### Ways to reduce the risk

- Turn on **persistence** in the cache (Redis AOF) so a restart doesn't lose everything.
- **Replicate** the cache so another copy survives a crash.
- Put a **durable queue** (such as Kafka) between the cache and the database, so writes are kept safely until processed.
- **Flush often** (smaller delay means less to lose, but less batching).

#### Where it fits

- **Counters:** views, likes, impressions.
- **Analytics and activity logs.**
- **Heartbeats and "last seen" timestamps.**
- Anything where **losing a few seconds of data is acceptable**, and write volume is high.

#### Where it does NOT fit

- **Money, orders, inventory, anything that must never be lost.**
- Data that other systems read **directly from the database** right away.

### Pattern 5: Write-around

#### The idea

Writes go **straight to the database**, **skipping the cache**. The cache is filled only when someone **reads** the data.

#### The write flow

```
Write:  App ──→ Database          (the cache is not touched)
Read:   App ──→ Cache ── miss ──→ Database ──→ fills the cache
```

#### A picture

```
        write ───────────────────→ Database
App ──┤
        read  ──→ Cache ──(miss)──→ Database
```

#### In code (Java)

**Before (write-through style, every write also fills the cache):**

```
productRepo.save(product);
redis.set("product:" + product.getId(), product, ttl);
```

**After (write-around):**

```
productRepo.save(product);                    // database only
// remove any old copy, so no stale data stays
redis.delete("product:" + product.getId());
```

The cache fills later, when someone reads the product (cache-aside from Part 1).

#### What it does well

| Benefit | Why |
|---|---|
| **No cache pollution** | Data that is written once and rarely read never uses up cache memory |
| **Simple writes** | One store to update |
| **Protects the cache from bulk loads** | A big import won't push the useful, hot data out |

#### The costs

| Cost | What it means |
|---|---|
| **The first read after a write is a miss** | It is slow, because the cache has to be filled |
| **A stale entry may remain** | If the item was already cached, you **must delete it** on write, or readers see old data |
| **Doesn't help write speed or load** | The database still takes every write |

#### Where it fits

- **Write-once, rarely-read data:** logs, audit records, uploaded files, archives.
- **Bulk loads and imports.**
- Data that is **not read right after it is written**.
- It is the **natural write side of cache-aside** (write to the database, delete the key).

### The three write patterns side by side

|   | Write-through | Write-back | Write-around |
|---|---|---|---|
| Writes go to | Cache **and** database, together | Cache first, database **later** | Database only |
| Write speed | Slower (two writes) | **Fastest** | Normal |
| Cache freshness | **Always fresh** | Fresh (it holds the newest value) | Empty or deleted until the next read |
| Database freshness | Fresh | **Behind** | Fresh |
| Data-loss risk | None | **Yes, if the cache dies before flushing** | None |
| Reduces database write load? | No | **Yes** (batching and combining) | No |
| Complexity | Medium | **High** | Low |
| Best for | Read-after-write, profiles, settings | Counters, views, analytics | Logs, bulk loads, write-once data |

### Common combinations in real systems

| Combination | How it works | Typical use |
|---|---|---|
| **Cache-aside + write-around (delete on write)** | Read: check cache, then database. Write: update the database, delete the key | **The most common setup with Redis** |
| **Read-through + write-through** | The cache handles both directions, so cache and database always agree | Managed data grids, simple consistent caching |
| **Cache-aside + write-back for counters** | Normal data uses cache-aside, while counters are buffered and flushed | Likes, views, and similar |

### How to choose

| Question | Answer points to |
|---|---|
| Must the cache be **fresh immediately** after a write? | **Write-through** |
| Is write volume huge, and losing a few seconds of data **acceptable**? | **Write-back** |
| Is the data written once and **rarely read**? | **Write-around** |
| Is it money, orders, or inventory? | **Database first** (write-through or write-around), **never write-back** |
| Not sure? | **Cache-aside with delete on write** |

### Before/after: how an answer sounds

**Before**

> "When the data changes, we update the cache."

**After**

> "Most data uses cache-aside: on a write, we update the database and delete the cache key, so the next read reloads fresh data. Profile settings use write-through, since users expect to see their change immediately. Like and view counters use write-back: we increment in Redis and flush totals to the database every few seconds, accepting that a crash could lose a few seconds of counts. Orders and payments never use write-back."

### Remember this

- **Write-through:** cache and database together. Fresh and safe, but slower writes.
- **Write-back:** cache first, database later. Very fast and low database load, but **risk of data loss**.
- **Write-around:** database only, and the cache fills on read. Avoids cache pollution, but the first read misses (and **delete any old key**).
- **Never write-back money or critical data.**
- **Default:** cache-aside, update the database, delete the key.

### Quick self-check

You track **video view counts** at 5,000 views per second. Which write pattern fits, and what is the trade-off you accept?

*(Answer: **Write-back.** Increment the count in Redis and flush totals to the database every few seconds, which cuts thousands of writes into a few. The trade-off is that a cache crash can **lose a few seconds of counts**, which is fine for view counts.)*

## Concept 2 (Part 3 of 3): Keeping the Cache and Database Consistent

### The idea in one line

The cache and the database are **two separate stores**, so they can disagree, sometimes for a few milliseconds and sometimes for much longer. Knowing **how they drift apart** tells you which safety nets to add.

### Why this is hard

There is no single transaction that updates **both** the database and Redis. Each step can fail or be delayed on its own, and two users can act at the same moment.

```
Database  ←── one transaction ──→  ✔
Cache     ←── a separate call ───→  can fail, be late, or cross with another request
```

So we never promise "always identical." We aim for **"almost always fresh, and always fixes itself."**

### Problem 1: Why we delete instead of update

Two people change the same price at nearly the same moment.

**If you UPDATE the cache on every write:**

```
T1: write price = 100 to the database
T2: write price = 120 to the database
T2: set cache price = 120
T1: set cache price = 100      ← T1's cache write arrives late

Database says 120. Cache says 100. And it stays wrong until the entry expires.
```

**If you DELETE the cache key on every write:**

```
T1: write 100 to the database, delete the key
T2: write 120 to the database, delete the key
Next read: miss → loads 120 from the database → cache is correct
```

**Deleting is safer.** A delete can't leave a wrong value behind. It only forces the next reader to load the truth from the database.

### Problem 2: Why the order matters (database first, then cache)

**The wrong order: delete the cache first, then update the database.**

```
Writer: delete the cache key
Reader: cache miss → reads the OLD value from the database → puts it in the cache
Writer: updates the database to the NEW value

Now the cache holds the old value, and nothing will fix it until the TTL.
```

**The right order: update the database first, then delete the cache key.**

```
Writer: updates the database to the NEW value
Writer: deletes the cache key
Reader: cache miss → reads the NEW value → puts it in the cache
```

The window for trouble is much smaller this way. **Always: database first, cache second.**

### Problem 3: The rare race that still exists

Even with the right order, one unlucky timing can leave stale data:

```
Reader: cache miss → reads OLD value (100) from the database
Writer: updates the database to 120
Writer: deletes the cache key
Reader: (slow) now writes its OLD value (100) into the cache   ← stale!
```

For this to happen, the reader's slow read must **straddle** the writer's whole update and delete. It is rare, but at high traffic, rare things happen daily. The fixes below deal with it.

### Problem 4: The cache delete fails

```
Database update ✔
Cache delete    ✖  (network blip, Redis restarting)
```

The database is correct, but the cache keeps serving the old value until it expires.

### The safety-net toolbox

#### Safety net 1: Always set a TTL (expiry)

The simplest and most important rule. Even if every other mechanism fails, a stale entry **disappears on its own**.

```
redis.set(key, value, Duration.ofMinutes(10));   // never store without an expiry
```

Choose the TTL by how long stale data is acceptable:

| Data | Reasonable TTL |
|---|---|
| Product description | Minutes to hours |
| Price or stock count | Seconds to a minute |
| Session or token | Match its real lifetime |
| Config and feature flags | Seconds to minutes |

**Add a little random "jitter"** (for example, 10 minutes plus or minus 30 seconds), so many keys don't all expire at the same instant. (More on this in the stampede concept.)

#### Safety net 2: Delete, don't update (from Problem 1)

#### Safety net 3: Delayed double delete

Delete the key right away, then **delete it again after a short delay**, which removes a stale value that a slow reader may have written in between.

```
public void updateProduct(Product p) {
    productRepo.save(p);
    redis.delete(key(p));                              // first delete

    // second delete, after a short delay
    scheduler.schedule(() -> redis.delete(key(p)),
                       500, TimeUnit.MILLISECONDS);
}
```

Pick a delay a little longer than a typical database read (a few hundred milliseconds). It is not perfect, but it closes most of the gap in Problem 3.

#### Safety net 4: Retry through a queue

If the cache delete fails, don't lose it. Put an **"invalidate this key"** message on a durable queue, and let a consumer **retry until it succeeds**.

```
Update database  →  publish "invalidate product:42" (outbox or Kafka)
                 →  consumer deletes the cache key, retrying on failure
```

You already know this idea from Week 2: the **outbox pattern**. It makes sure the invalidation is never forgotten.

#### Safety net 5: Invalidate from the database's change log (CDC)

Instead of every service remembering to clear the cache, a tool such as **Debezium** reads the database's **change log** and deletes the matching cache keys.

```
Database change → change log → Debezium → Kafka → cache invalidator → delete key
```

| Benefit | Why |
|---|---|
| **Nothing is missed** | It catches every change, including from other services, batch jobs, and manual SQL fixes |
| **Application code stays clean** | No cache-delete calls scattered around |
| **Retries and ordering come with Kafka** | Reliable delivery |

The cost is more infrastructure, and a short delay (usually well under a second).

#### Safety net 6: Versioning (reject old writes)

Store a **version number** with each value, and only accept a cache write that is **newer** than what is there.

```
Cache holds: { price: 120, version: 8 }
Slow writer tries to set: { price: 100, version: 7 }  →  rejected (7 is older than 8)
```

You can do this atomically in Redis with a short Lua script (compare the version, then set), or put the version **inside the cache key** (`product:42:v8`), so old and new versions never collide. This fully fixes the race in Problem 3, at the cost of extra code and a version column.

#### Safety net 7: Short "lock" when reloading a hot key

When a hot key is missing, let **one** request reload it while others wait or serve the old value. (We'll cover this fully in the stampede concept.)

### Which safety net for which need?

| How fresh must the data be? | Use |
|---|---|
| A few minutes of staleness is fine | **TTL plus delete on write** (enough for most apps) |
| Should be fresh within a second or so | Add **delayed double delete** or **CDC invalidation** |
| Must never keep a wrong value | **Versioning**, or **don't cache it** and read from the database |
| Delete failures must never be lost | **Queue or outbox** with retries |
| Many services change the same data | **CDC-driven invalidation** |

### Putting it all together: a solid default

```
READ    check cache → on a miss, load from the database → store with TTL (plus jitter)

WRITE   1. update the database (in a transaction)
        2. delete the cache key
        3. (optional) delete again after a short delay
        4. (optional) publish an invalidation event, so a failed delete is retried

ALWAYS  keep a TTL as the final safety net
```

### How to choose a caching pattern (the full decision guide)

| Situation | Pattern |
|---|---|
| Typical read-heavy data (products, profiles), Redis | **Cache-aside + delete on write** |
| Small in-process cache with a simple loader | **Read-through** (Caffeine `LoadingCache`) |
| Users must see their own change immediately, and reads follow writes | **Write-through** (often with read-through) |
| Huge write volume, a few seconds of loss acceptable (counters, views) | **Write-back** with a flush |
| Written once, rarely read (logs, bulk imports) | **Write-around** |
| Money, orders, inventory | **Database is the truth.** Cache only with short TTLs, and read the database at the critical step |

### Before/after: how an answer sounds

**Before**

> "We update the database and the cache when something changes."

**After**

> "On a write we update the database first, then delete the cache key. We delete instead of updating, so two concurrent writers can't leave an older value in the cache. Every entry has a TTL with a little jitter as a final safety net. A failed delete is retried through the outbox, and for the hottest data we add a delayed second delete. For prices, where a wrong value is costly, the checkout reads straight from the database."

### Remember this

- **Delete, don't update**, to avoid crossed writes.
- **Database first, then the cache**, never the other way around.
- A rare race remains. Close it with a **delayed double delete**, **CDC**, or **versioning**.
- A failed cache delete must be **retried** (queue or outbox).
- **Always set a TTL.** It is the safety net that fixes everything eventually.
- For critical data, **read the database at the decision point.**

### Quick self-check

Your service updates the database, then the cache delete fails because Redis is restarting. The cache keeps serving the old value. Which two safety nets would you rely on?

*(Answer: **Retry the delete through a queue or outbox** until it succeeds, and a **TTL** on every cache entry, so even if the retry were lost, the stale value expires on its own.)*

### Concept 2 recap: Caching Patterns (all 3 parts)

| Part | Key point |
|---|---|
| 1. Cache-aside and read-through | Cache-aside: the app loads on a miss, and on writes update the database then delete the key. Read-through: the cache loads on a miss |
| 2. Write patterns | Write-through is fresh but slower. Write-back is fast but can lose data. Write-around skips the cache and avoids pollution |
| 3. Consistency | Delete, don't update. Database first, cache second. Use TTL, retries, delayed double delete, CDC, or versioning as safety nets |

## Concept 3: Eviction Policies (LRU, LFU, TTL)

### The idea in one line

A cache has **limited memory**. When it is full, it must decide **what to throw out** to make room for new data. That decision is the **eviction policy**.

### Why we need it

Memory is far smaller than your database. You might have 500 GB of data but only 20 GB of cache.

```
Cache is full → a new item arrives → something old must go. But what?
```

A good policy throws out items you **won't need soon**. A bad one throws out the **hot items**, and your hit ratio collapses.

### Two different ideas: expiry vs eviction

|   | Expiry (TTL) | Eviction (LRU, LFU...) |
|---|---|---|
| Triggered by | **Time**: the entry is too old | **Memory**: the cache is full |
| Purpose | Keep data **fresh** | Make **room** |
| Happens when | An entry reaches its time limit | A new entry needs space |
| Question it answers | "Is this still valid?" | "Is this still worth keeping?" |

You usually need **both**.

### Policy 1: TTL (Time To Live)

#### The idea

Each entry gets a **lifetime**. After that time, it is **removed automatically**.

```
redis.set("product:42", product, Duration.ofMinutes(10));   // gone after 10 minutes
```

#### What it is for

- **Freshness:** a stale entry disappears by itself (the safety net from Concept 2).
- **Natural lifetimes:** sessions, OTP codes, rate-limit windows, temporary tokens.
- **Memory cleanup:** things nobody touches vanish eventually.

#### How to choose a TTL

- **Short** (seconds): fast-changing data like prices, stock, and live scores.
- **Medium** (minutes to hours): product pages, profiles.
- **Long** (days): reference data, static content.

**Add jitter.** Instead of exactly 10 minutes, use 10 minutes plus or minus a random amount, so many keys don't all expire at the same instant (a stampede, covered later).

#### Limits of TTL alone

- It **doesn't react to memory pressure**. Memory can fill up before entries expire.
- It **doesn't know popularity**: a hot item expires on schedule, and a cold one occupies space until its time is up.

So TTL is **not a substitute** for an eviction policy.

### Policy 2: LRU (Least Recently Used)

#### The idea

When full, remove the item that **has not been used for the longest time**.

**Assumption:** if you used something recently, you will probably use it again soon. (This is called **temporal locality**, and it holds for most real traffic.)

#### A worked example

Cache capacity: **3**. Access order: A, B, C, A, D.

```
Access A:  [A]
Access B:  [A, B]
Access C:  [A, B, C]         (full)
Access A:  A is used again, so it becomes the "most recent"
           order from oldest to newest: [B, C, A]
Access D:  cache is full, so evict the least recently used = B
           result: [C, A, D]
```

`B` goes, because it was untouched the longest. `A` survives because it was just used.

#### How it is built: a hash map plus a linked list

```
HashMap:        key → node                (O(1) lookup)
Linked list:    most recent ⇄ ... ⇄ least recent
```

- On **every access**, move that node to the front (most recent).
- To **evict**, remove the node at the back (least recent).
- Both steps are **O(1)** (constant time).

#### In Java (a classic interview answer)

```
public class LruCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;

    public LruCache(int capacity) {
        super(capacity, 0.75f, true);        // true = order by ACCESS, not insertion
        this.capacity = capacity;
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;            // remove the oldest when over capacity
    }
}
```

How it works:

- `accessOrder = true` makes `LinkedHashMap` move an entry to the end every time it is read.
- `removeEldestEntry` runs after each insert, and removes the **least recently used** entry when the cache is over capacity.
- This version is **not thread-safe**. Wrap it with `Collections.synchronizedMap`, or use a library like Caffeine for real systems.

#### Pros and cons

| Pros | Cons |
|---|---|
| Simple and easy to explain | **A one-time big scan can flush your hot data** (see below) |
| Works well for most real traffic | Needs bookkeeping on **every read** (a small cost) |
| Adapts quickly when the "hot set" changes | Doesn't consider **how often** something is used, only **how recently** |

#### The scan problem

A report job reads **10 million rows once**. Each one enters the cache and becomes "most recent," pushing out the **truly hot** items. After the job, your cache is full of data nobody will read again, and the hit ratio crashes.

**Fixes:** don't cache bulk scans (bypass the cache, like **write-around**), or use a smarter policy (LFU, or Caffeine's TinyLFU).

### Policy 3: LFU (Least Frequently Used)

#### The idea

When full, remove the item that has been **used the fewest times**.

**Assumption:** items that were popular in the past will stay popular.

#### A worked example

Cache capacity: **3**. Access counts so far: A used 10 times, B used 2 times, C used 1 time.

```
Cache: A(10), B(2), C(1)
New item D arrives → the cache is full → evict the lowest count = C
Result: A(10), B(2), D(1)
```

`A` is safe, because it is clearly popular.

#### How it differs from LRU

Take the access pattern: A, A, A, A, B, C, D (capacity 3).

|   | LRU | LFU |
|---|---|---|
| Evicts when D arrives | **A** (oldest use) | **B or C** (count of 1) |
| Idea | "What was used most recently?" | "What is used most often?" |

LRU would throw away `A` even though it was used 4 times. LFU keeps `A`.

#### Pros and cons

| Pros | Cons |
|---|---|
| **Keeps truly popular items**, even if there is a quiet moment | **Old popularity lingers.** An item that was hot last month but is dead now still has a high count, so it stays |
| **Resists scans**: a one-time read has a count of 1 and is evicted first | **New items are disadvantaged**: a new item starts with a low count and may be evicted before it can build up |
| Good for stable, long-term hot sets (a product catalog, popular articles) | More complex: needs counters, and the counters take memory |

#### How real systems fix LFU's problems

- **Aging (decay):** counts slowly **shrink over time**, so old fame fades. Redis does this.
- **Approximate counters:** Redis uses a small **probabilistic counter**, so it doesn't spend much memory per key.
- **Admission filters:** Caffeine's **TinyLFU** only lets a new item in if it looks **more popular** than the one it would replace.

### Other simple policies (good to know)

| Policy | What it does | When it is used |
|---|---|---|
| **FIFO** (First In, First Out) | Evicts the **oldest inserted** item, whether or not it is used | Very simple, but it can evict hot items, so it is rarely the best |
| **Random** | Evicts a random item | Surprisingly decent, very cheap, and used when bookkeeping must be minimal |
| **MRU** (Most Recently Used) | Evicts the **newest** item | Odd, but useful for repeated sequential scans |
| **TTL-based** | Evicts the items **closest to expiring** first | Redis `volatile-ttl` |

### Eviction in real tools

#### Redis

You set a memory limit and a policy:

```
maxmemory 2gb
maxmemory-policy allkeys-lru
```

| Policy | What it does |
|---|---|
| `noeviction` | **Refuses new writes** when full (returns errors). This is the default in many setups |
| `allkeys-lru` | Evicts the least recently used key from **all keys**. **A good general default for a cache** |
| `allkeys-lfu` | Evicts the least frequently used key from all keys. Good when popularity is stable |
| `volatile-lru` / `volatile-lfu` | Same, but only among keys that **have a TTL** |
| `volatile-ttl` | Evicts keys with the **shortest remaining TTL** first |
| `allkeys-random` / `volatile-random` | Evicts random keys |

Notes:

- Redis uses **approximate LRU and LFU**. It **samples a few keys** (5 by default) and evicts the best candidate among them, which is much cheaper than a perfect ordering.
- **Use** **`allkeys-*`** **when Redis is a pure cache.** Use `volatile-*` or `noeviction` when Redis also holds data that **must not be evicted** (sessions, queues, locks), because eviction would delete it.

#### Caffeine (Java in-process cache)

- Uses **Window TinyLFU**, a mix of recency and frequency, with high hit ratios.
- Configured by size or weight, plus TTL:

```
Caffeine.newBuilder()
    .maximumSize(10_000)                         // eviction by size
    .expireAfterWrite(Duration.ofMinutes(10))    // expiry by time
    .build();
```

#### Memcached

- Uses **LRU** (with segmented lists), and each entry can also have a TTL.

### How to choose

| Situation | Suggested policy |
|---|---|
| General-purpose cache, traffic shifts over time | **LRU** (`allkeys-lru`) |
| Stable popular set (catalog, top articles), with occasional scans | **LFU** (`allkeys-lfu`) or TinyLFU |
| Entries have a natural lifetime (sessions, OTPs) | **TTL** (plus a memory policy as a backstop) |
| Redis holds some data that must never be evicted | Separate instances, or `volatile-*` with TTL only on cache keys |
| In-process Java cache | **Caffeine** (TinyLFU) |
| Not sure | **LRU plus TTL**, then measure the hit ratio |

### Sizing the cache: how big should it be?

Use the **80/20 rule**: often about **20% of the data gets 80% of the reads**. You don't have to cache everything, only the hot part.

**Example:**

- 10 million products, but 90% of views go to 100,000 popular ones.
- A cache holding about 200,000 products can reach a very high hit ratio.

**Steps:**

1. Estimate the **size of one entry** (for example, 2 KB).
2. Estimate the **hot set** (for example, 1 million entries).
3. **Memory ≈ hot entries × entry size × overhead** (add about 30 to 50% for metadata and fragmentation).
4. **Measure the hit ratio**, and grow the cache only if it pays off.

### How to monitor it

| Metric | What it tells you |
|---|---|
| **Hit ratio** | Is the cache doing its job? (target is often above 90% for hot data) |
| **Evictions per second** | A **rising** rate means memory is too small, or the policy doesn't fit |
| **Memory used vs limit** | How close you are to evicting |
| **Expired keys per second** | How much data is leaving by TTL |
| **Latency** | Whether eviction work is slowing things down |

**A warning sign:** a high eviction rate **and** a falling hit ratio means the cache is too small, or something (like a scan) is **polluting** it.

### Before/after: how an answer sounds

**Before**

> "The cache will just drop old data when it's full."

**After**

> "Redis runs with a 4 GB limit and `allkeys-lru`, since traffic shifts over time and this is a pure cache. Every key also has a TTL with jitter, so stale data expires on its own. Bulk reports bypass the cache, so a scan can't push out hot items. We watch the hit ratio and the eviction rate, and if evictions climb while hits drop, we add memory or look for something polluting the cache."

### Remember this

- **TTL** removes data by **time** (freshness). **Eviction** removes data by **memory pressure** (making room). You need **both**.
- **LRU:** evicts what was used **longest ago**. A good default, but a **big scan** can flush it.
- **LFU:** evicts what is used **least often**. It resists scans, but old popularity lingers unless counts **decay**.
- **Redis:** `allkeys-lru` is a solid default for a cache, and `noeviction` or `volatile-*` is for data that must stay.
- **Size by the hot set**, and **watch hit ratio and evictions**.

### Quick self-check

A nightly report reads millions of rows once, and afterwards your cache hit ratio drops sharply. Which policy problem is this, and what two things could you do?

*(Answer: This is the **LRU scan problem**: the one-time reads filled the cache and pushed out hot data. Make the report **bypass the cache** (read the database directly), or use a **frequency-aware policy** such as LFU or TinyLFU, which keeps items with a high access count.)*

## Concept 4 (Part 1 of 3): Redis and Its Data Structures

### The idea in one line

**Redis** is an **in-memory data store** that holds not just plain values but **ready-made data structures** (lists, sets, sorted sets, and more), and runs operations on them **very fast**.

### What Redis is

Think of it as a **giant dictionary in memory**, where each value can be a smart structure instead of just text.

```
key                 →  value (a string, a list, a set, a sorted set...)
"session:abc123"    →  "user 42"
"cart:42"           →  a hash of items
"leaderboard"       →  a sorted set of players and scores
```

You met it as a key-value store on Day 4. Today we look at it as a **cache and a toolbox**.

### Why Redis is so fast

| Reason | What it means |
|---|---|
| **Everything is in memory** | RAM access takes about 100 nanoseconds, versus milliseconds for disk |
| **Simple, efficient structures** | Each structure is built for speed, with most operations in constant or logarithmic time |
| **A single main thread runs commands** | No locks between commands, and no thread switching. Each command runs **one at a time**, from start to finish |
| **Simple protocol** | Small messages, with batching (pipelining) possible |
| **Network is the main cost** | A typical call takes about **0.2 to 1 ms**, almost all of it network time |

A single Redis node can often handle **100,000 operations per second or more**.

#### A very useful side effect: every command is atomic

Because commands run one at a time, **a single command can't be interrupted by another**.

```
INCR page:views     -- two clients doing this at once always give the correct total
```

No lost updates, with no locking needed on your side. This is why Redis is great for counters, rate limits, and locks.

### The data structures

#### 1. String

The simplest type. A value can be text, a number, or even raw bytes (up to 512 MB).

```
SET user:42:name "Ravi"
GET user:42:name                       → "Ravi"

SET otp:9876 "482913" EX 300           -- expires in 300 seconds
INCR page:views:home                   -- atomic counter, creates it at 0 if missing
INCRBY stock:shoes -1                  -- atomic decrement
SET lock:order:7 "worker1" NX EX 30    -- set ONLY if it doesn't exist (a simple lock)
```

| Use it for | Example |
|---|---|
| **Caching a value or a JSON blob** | A product serialised as JSON |
| **Counters** | Page views, API call counts |
| **Sessions and tokens** | With an expiry |
| **Simple locks and flags** | `SET ... NX EX` |

#### 2. Hash

A **mini-dictionary inside one key**, like an object with fields.

```
HSET user:42 name "Ravi" city "Pune" age 29
HGET user:42 city                       → "Pune"
HGETALL user:42                         → all fields
HINCRBY user:42 loginCount 1            -- change one field atomically
```

| Use it for | Why it beats a string |
|---|---|
| **Objects** (profiles, carts, settings) | Read or update **one field** without loading and rewriting the whole object |
| **Shopping carts** | `cart:42` has fields like `product:7 → 2` |

**Before (a JSON string):** to change one field, you read the whole JSON, change it in Java, and write it all back. (This also invites lost updates.)

**After (a hash):** `HSET user:42 city "Delhi"` changes only that field, atomically.

#### 3. List

An **ordered list**, fast at both ends (like a double-ended queue).

```
LPUSH recent:42 "item9"                -- add to the front
RPUSH queue:emails "job1"              -- add to the back
LPOP queue:emails                      -- take from the front
BRPOP queue:emails 5   -- wait up to 5 sec for an item (a simple blocking queue)
LRANGE recent:42 0 9                   → the latest 10
LTRIM recent:42 0 99                   -- keep only the newest 100
```

| Use it for | Example |
|---|---|
| **Recent activity** | The last 100 items a user viewed (`LPUSH` plus `LTRIM`) |
| **Simple queues** | Background jobs (though Streams or Kafka are better for serious queues) |

**Careful:** reaching the middle of a very long list is **slow** (linear time). Use lists for the two ends.

#### 4. Set

An **unordered collection of unique items**.

```
SADD likes:post:7 "ravi" "asha"
SISMEMBER likes:post:7 "ravi"           → 1 (yes), checked in constant time
SCARD likes:post:7                      → how many members
SINTER friends:ravi friends:asha        → mutual friends
SUNION / SDIFF ...                      -- combine or subtract sets
```

| Use it for | Example |
|---|---|
| **Uniqueness** | "Has this user already liked this post?" |
| **Tags and memberships** | Which users are online |
| **Set maths** | Mutual friends, "who follows both" |

#### 5. Sorted set (the star of Redis)

A set where each member has a **score**, and the members are **always kept in score order**.

```
ZADD leaderboard 950 "ravi"
ZADD leaderboard 870 "asha"
ZINCRBY leaderboard 25 "asha"                  -- add points
ZRANGE leaderboard 0 9 REV WITHSCORES          → top 10 (highest first)
ZRANK leaderboard "ravi"                       → position (lowest first)
ZRANGEBYSCORE leaderboard 800 900              → everyone scoring 800 to 900
```

(You may also see `ZREVRANGE leaderboard 0 9`. It does the same thing, and newer Redis prefers `ZRANGE ... REV`.)

| Use it for | Example |
|---|---|
| **Leaderboards and rankings** | Top players, top products |
| **Time-ordered feeds** | Score = timestamp, so "latest N" is a range query |
| **Delayed jobs** | Score = the time to run, and poll for items due |
| **Sliding-window rate limiting** | Score = request timestamp |

Adding or updating a member takes **logarithmic time**, so it stays fast even with millions of members.

### Other useful structures

| Structure | What it does | Example use |
|---|---|---|
| **Bitmap** | A string treated as a row of bits | "Which users were active on day X?" using **1 bit per user** |
| **HyperLogLog** | Counts **unique items approximately** in **about 12 KB**, whatever the size | Unique visitors per page (about 1% error) |
| **Geo** | Stores coordinates and answers "who is within 5 km?" | Nearby drivers, nearby stores |
| **Stream** | An **append-only log** with consumer groups | Event pipelines and lightweight messaging |
| **Pub/Sub** | Fire-and-forget messages to current subscribers | Live notifications (messages are **not stored**) |

### Choosing the right structure: a quick guide

| I need to... | Use |
|---|---|
| Cache a whole object that I read and write as one piece | **String** (JSON) |
| Update **single fields** of an object | **Hash** |
| Keep the **latest N** things | **List** (`LPUSH` plus `LTRIM`) |
| Check **membership** or keep **unique** items | **Set** |
| **Rank** by a score or order by time | **Sorted set** |
| Count **unique visitors** cheaply | **HyperLogLog** |
| Track a **yes/no flag for millions of IDs** | **Bitmap** |
| Find **nearby** places | **Geo** |

### Key habits that keep Redis healthy

#### 1. Name keys clearly, with a pattern

```
type:id:field    →   user:42:profile    cart:42    product:777    rate:ip:10.0.0.1
```

Use colons, keep names short but readable, and add a **version or environment** prefix if you share an instance (`v2:product:777`).

#### 2. Always set a TTL on cache keys

```
SET product:42 "...json..." EX 600
```

Without it, cache data stays forever and memory slowly fills (Concept 3).

#### 3. Never use KEYS * in production

`KEYS` scans **every key in one go** and **blocks Redis** (remember: one command at a time), freezing everyone else.

**Use** **`SCAN`** **instead**, which walks a little at a time:

```
SCAN 0 MATCH product:* COUNT 100
```

#### 4. Avoid "big keys" and slow commands

- A single key holding **millions of items**, or a **huge** value, makes some commands **take a long time**, and **blocks** the whole server while it runs.
- Be careful with commands that touch **everything**, such as `HGETALL`, `SMEMBERS`, and `LRANGE 0 -1` on huge collections.
- **Split** big structures (for example, by date or user group), and fetch in **pages**.

#### 5. Use pipelining or batching

Each call costs a network trip of about 0.5 ms. If you need 100 keys, do **one batch**, not 100 round trips.

**Before (100 round trips, about 50 ms):**

```
for (String id : ids) {
    values.add(redis.get("product:" + id));
}
```

**After (one round trip, about 1 ms):**

```
List<Object> values = redis.executePipelined(
    (RedisCallback<Object>) conn -> {
        for (String id : ids) {
            conn.stringCommands().get(("product:" + id).getBytes());
        }
        return null;
    });
```

(Or use `MGET` for simple strings: `MGET product:1 product:2 product:3`.)

#### 6. Don't treat it as your only copy of important data (yet)

Redis is in memory. Whether data **survives a restart** depends on **persistence**, which is the next part.

### A small Java example (Spring Data Redis)

```
// String with expiry: cache a value
redisTemplate.opsForValue().set("product:42", productJson, Duration.ofMinutes(10));

// Hash: update one field of a cart
redisTemplate.opsForHash().increment("cart:42", "product:7", 1);

// Sorted set: leaderboard
redisTemplate.opsForZSet().incrementScore("leaderboard", "asha", 25);
Set<String> top10 = redisTemplate.opsForZSet().reverseRange("leaderboard", 0, 9);

// Set: has this user liked the post?
Boolean liked = redisTemplate.opsForSet().isMember("likes:post:7", "ravi");
```

### Before/after: how an answer sounds

**Before**

> "We'll put things in Redis because it's fast."

**After**

> "Redis gives sub-millisecond access because it works in memory and runs each command atomically on one thread. I'd use strings with TTLs for cached product JSON, hashes for carts so we can update single fields, a sorted set for the leaderboard, and a set for 'who liked this.' We avoid KEYS and huge keys, batch calls to save round trips, and give every cache key an expiry."

### Remember this

- **Redis = in-memory data structures**, with single commands that are **atomic**.
- **String** (values and counters), **Hash** (objects), **List** (latest N, queues), **Set** (unique items), **Sorted set** (rankings and time order).
- Extras: **Bitmap, HyperLogLog, Geo, Stream, Pub/Sub**.
- **Habits:** clear key names, **TTLs**, `SCAN` not `KEYS`, **no big keys**, and **batch** your calls.

### Quick self-check

You store each user's shopping cart and often need to change the quantity of **one product** without touching the rest. Which Redis structure fits, and why?

*(Answer: A **hash**, with the cart as the key and each product as a field. You can update one field atomically (`HINCRBY cart:42 product:7 1`) without reading and rewriting the whole cart.)*

## Concept 4 (Part 2 of 3): Redis Persistence (RDB, AOF, and What Survives a Restart)

### The idea in one line

Redis keeps data **in memory**, so by default a crash or restart can **wipe it**. **Persistence** means saving data to disk, so Redis can **reload it** after a restart.

### The problem

```
Redis holds 5 million cached products in memory
Server restarts → memory is cleared → Redis starts EMPTY
```

For a **cache**, that is survivable. The data is rebuilt from the database, but the database suddenly takes the full load (a cold cache). For data that **only lives in Redis** (sessions, queues, counters), an empty restart means **real data loss**.

### Four options

| Option | What it does | Data you could lose |
|---|---|---|
| **No persistence** | Memory only | Everything on restart |
| **RDB snapshots** | Save a full copy at intervals | Changes since the last snapshot |
| **AOF (append-only file)** | Log every write | About 1 second of writes (or none, with the strictest setting) |
| **RDB + AOF together** | Both | About 1 second of writes, with fast restarts |

### Option 1: RDB snapshots

#### The idea

Redis takes a **photograph of all its data** at set times, and saves it to a file (`dump.rdb`).

```
10:00  snapshot saved
10:03  writes keep arriving...
10:05  CRASH ✖

After restart: Redis loads the 10:00 snapshot → the 5 minutes of changes are gone
```

#### How it is configured

```
save 3600 1        # snapshot if at least 1 key changed in 3600 seconds
save 300 100       # ... or 100 keys changed in 300 seconds
save 60 10000      # ... or 10000 keys changed in 60 seconds
```

You can also trigger one by hand with `BGSAVE`.

#### How it works without freezing Redis

Redis **forks** a child process. The child writes the snapshot, while the parent keeps serving clients. They share memory, and Redis only copies the memory pages that change during the save (this is called **copy-on-write**).

#### Pros and cons

| Pros | Cons |
|---|---|
| **One compact file**, easy to copy and back up | **You lose everything since the last snapshot** (minutes) |
| **Very fast restarts**, even for big datasets | Forking a **very large** dataset can cause a **short pause** |
| **Little impact on speed** between snapshots | During heavy writes, **extra memory** is used while the save runs (in a bad case, close to double) |
| Good for **disaster recovery** (ship the file elsewhere) | Not a good fit when you can't afford to lose recent data |

### Option 2: AOF (Append-Only File)

#### The idea

Redis writes **every write command** to a log file, in order. After a restart, it **replays the log** to rebuild the data.

```
appendonly.aof:
  SET user:42 "Ravi"
  INCR page:views
  HSET cart:42 product:7 2
  ...
```

#### How much you can lose: the fsync setting

Writing to the file isn't enough. The operating system must **flush it to disk** (fsync), which takes time. Redis lets you choose:

| Setting | Meaning | Data you could lose | Speed |
|---|---|---|---|
| `appendfsync always` | Flush after **every** command | Nearly nothing | **Slowest** |
| `appendfsync everysec` | Flush **once per second** | **Up to about 1 second** | Fast (the common choice) |
| `appendfsync no` | Let the operating system decide | Possibly **tens of seconds** | Fastest |

```
appendonly yes
appendfsync everysec
```

#### The file keeps growing, so Redis rewrites it

`INCR page:views` a million times makes a million log lines, but the end result is just one number. Redis occasionally **rewrites** the AOF into a **shorter equivalent** (in the background), with `BGREWRITEAOF`. It happens automatically, based on size settings.

#### Pros and cons

| Pros | Cons |
|---|---|
| **Much less data loss** (about 1 second with `everysec`) | **Bigger files** than RDB |
| Readable log, which is useful for recovery after an accident (a bad command can sometimes be removed from the log by hand) | **Slower restarts**, because it replays commands |
| Safe against partial writes (a damaged tail can be repaired) | A small, constant **write overhead** |
|   | The rewrite also uses a fork and extra memory |

### Option 3: RDB + AOF together (the usual production choice)

Modern Redis combines them:

- **AOF** gives low data loss.
- **An RDB-format base inside the AOF** (`aof-use-rdb-preamble yes`, the default in recent versions) gives **fast loading**, followed by a short replay of the recent changes.
- Many teams also keep **periodic RDB snapshots** as **backup files**.

If both exist when Redis starts, it **loads from the AOF**, because the AOF is the more complete one.

### Side by side

|   | None | RDB | AOF | RDB + AOF |
|---|---|---|---|---|
| Survives a restart? | No | Yes | Yes | Yes |
| Data loss window | Everything | **Minutes** | **About 1 second** | **About 1 second** |
| Restart speed | Instant, but empty | **Fast** | Slower | Fast |
| Disk usage | None | Small | Larger | Larger |
| Runtime overhead | None | Low | Low to medium | Low to medium |
| Best for | Pure cache | Cache you want to warm up quickly, backups | Data that matters | **Redis as a data store** |

### A gotcha that has caught many teams

**Replication and an empty restart.**

```
Master has NO persistence, and has 3 replicas.
Master crashes and an automatic process restarts it quickly. It comes back EMPTY.
The replicas see "the master is back" and sync from it → they copy the EMPTY data.

All the data is now gone from every node.
```

**Defences:**

- Turn **persistence on** for any master that holds important data.
- Make sure a **restarted master doesn't rejoin automatically** with an empty dataset. Let your failover tooling (Sentinel or Cluster) **promote a replica instead**.

### Redis replication is asynchronous

Even with persistence, remember from Day 5: Redis replication is **asynchronous by default**.

```
Master writes ✔ → replies "done" → copies to replicas later
Master dies right after → the newest writes may never have reached any replica
```

So after a failover, a **small number of recent writes can be lost**. The `WAIT` command lets a client wait until N replicas have acknowledged a write, which reduces this risk at the cost of speed, but it still isn't a guarantee of "no loss."

### Persistence is not a backup

|   | Persistence (RDB or AOF) | Backup |
|---|---|---|
| Purpose | Survive **restarts** | Survive **disasters and mistakes** |
| Where | The **same server's disk** | **Somewhere else** (another region or storage) |
| Protects against | A crash or reboot | Disk failure, a lost server, accidental `FLUSHALL`, bad deployments |

Copy your RDB files **off the machine** regularly (for example to object storage), and test restoring them. Managed services (AWS ElastiCache, Azure Cache, Google Memorystore) offer automatic snapshots and replication.

### How to choose

| Situation | Suggested setup |
|---|---|
| **Pure cache**, and the database can handle a cold start | **No persistence**, or RDB only to warm the cache quickly |
| Cache that is **expensive to rebuild** (a cold cache would crush the database) | **RDB** (periodic), plus replicas |
| **Sessions, carts, rate-limit counters, queues** that you can't easily recreate | **AOF** **`everysec`** (or RDB + AOF), plus replicas |
| **Strict durability** (rare for Redis) | `appendfsync always`, or **don't use Redis as the main store** |
| Anything that must **never** be lost (orders, payments) | **Keep it in the database.** Redis is a copy, not the source of truth |

**The big idea:** if losing the Redis data would be a disaster, Redis probably shouldn't be the **only** place it lives.

### Before/after: how an answer sounds

**Before**

> "Redis stores everything in memory, so we turn on persistence."

**After**

> "The product cache has no persistence needs, since it rebuilds from the database, but we keep periodic RDB snapshots so a restart doesn't hit the database with a fully cold cache. Sessions and carts use AOF with everysec plus replicas, so a restart loses at most about a second of writes. Redis replication is asynchronous, so a failover can lose a few recent writes, which is why orders and payments live in the database and Redis only holds copies. RDB files are also copied to object storage as backups."

### Remember this

- **RDB:** periodic snapshots. Compact and fast to restart, but you can lose **minutes** of data.
- **AOF:** a log of every write. Loses about **1 second** with `everysec`, but has bigger files and slower restarts.
- **RDB + AOF** is the usual choice when Redis holds data that matters.
- **Pure cache?** Persistence can be off, but think about the **cold-start load** on the database.
- **A master without persistence can wipe its replicas** when it restarts empty.
- **Replication is async**, so failover can lose recent writes, and **persistence is not a backup**.

### Quick self-check

Redis holds **user sessions**, and you can tolerate losing at most a second or so of changes if the server restarts. Which persistence setting fits?

*(Answer: **AOF with** **`appendfsync everysec`** (ideally together with RDB snapshots and replicas). It limits the loss to about one second of writes, while RDB alone could lose several minutes.)*

## Concept 4 (Part 3 of 3): Redis Scaling (Replication, Sentinel, and Cluster)

### The idea in one line

One Redis node has limits on **memory, speed, and safety**. Redis offers three steps to go beyond them: **replication** (copies), **Sentinel** (automatic failover), and **Cluster** (splitting data across many nodes).

### The limits of a single Redis node

| Limit | What it means |
|---|---|
| **Memory** | All data must fit in **one machine's RAM** (say 64 GB or 256 GB) |
| **Speed** | One main thread runs commands, so one node handles roughly 100,000 operations per second |
| **Failure** | If that one machine dies, the cache or data store is **gone** (and the database takes the full load) |

This matches the scaling ladder from Day 5:

- **Replication** helps with **reads and safety**.
- **Sentinel** adds **automatic failover**.
- **Cluster** helps with **memory and writes**, by sharding.

### Step 1: Replication (primary and replicas)

#### The idea

One **primary** takes all writes. One or more **replicas** copy it and can serve reads.

```
App ──writes──→ Primary
                  │  copies every change
          ┌───────┴───────┐
          ↓               ↓
      Replica 1       Replica 2  ←── reads
```

#### How it works

1. A replica connects to the primary and asks to sync.
2. The primary sends a **full snapshot** (an RDB), and then streams **every new write** to the replica.
3. If a replica disconnects briefly, it can often **catch up** from a buffer without a full resync.

Turn it on with one line on the replica:

```
replicaof 10.0.0.1 6379
```

#### What it gives you

| Benefit | Why |
|---|---|
| **More read capacity** | Spread reads across replicas |
| **A live copy of the data** | If the primary dies, a replica has almost everything |
| **Safe backups and heavy commands** | Run snapshots or analysis on a replica, so the primary stays fast |

#### What it does NOT give you

| Limit | Meaning |
|---|---|
| **No write scaling** | All writes still go to **one** primary |
| **No extra memory capacity** | Every replica holds the **full** dataset |
| **Stale reads are possible** | Replication is **asynchronous**, so replicas lag slightly (Day 5) |
| **No automatic failover** | If the primary dies, **someone** must promote a replica and repoint the clients |

That last point is what **Sentinel** fixes.

### Step 2: Sentinel (automatic failover)

#### The idea

**Sentinel** is a small group of helper processes that **watch** your primary and replicas, and **promote a replica automatically** if the primary fails.

```
        Sentinel 1    Sentinel 2    Sentinel 3     ← watch everything
              \            |            /
               Primary ───→ Replica 1, Replica 2
```

#### What Sentinel does

| Job | Meaning |
|---|---|
| **Monitoring** | Constantly checks whether the primary and replicas respond |
| **Failover** | If the primary is down, it **promotes** the best replica to be the new primary |
| **Configuration provider** | Clients ask Sentinel **"who is the primary now?"** and get the current address |
| **Notification** | Can alert you when something fails |

#### How a failover works

```
1. A Sentinel notices the primary isn't answering          ("subjectively down")
2. Enough Sentinels agree (the quorum)                      ("objectively down")
3. The Sentinels elect one of themselves to lead the failover (needs a majority)
4. The leader picks the best replica (the most up to date) and promotes it
5. The other replicas now copy from the new primary
6. Clients ask Sentinel for the new address, and carry on
```

The old primary, when it returns, rejoins as a **replica**.

#### The rules for running Sentinel

- Run **at least 3 Sentinels**, on **different machines** (or availability zones). A majority must be able to agree, so an odd number is best.
- Never put all Sentinels on the same machine as the primary.
- Your **client must be Sentinel-aware**, so it asks Sentinel for the primary instead of using a fixed address.

```
spring.data.redis.sentinel.master=mymaster
spring.data.redis.sentinel.nodes=sentinel1:26379,sentinel2:26379,sentinel3:26379
```

#### The limits of Sentinel

| Limit | Meaning |
|---|---|
| **Still one primary** | **No** extra write capacity and **no** extra memory |
| **Asynchronous replication** | A failover can **lose the most recent writes** |
| **Split brain risk** | If the old primary is cut off by the network but still alive, it may accept writes that are later thrown away. Setting `min-replicas-to-write` makes it **refuse writes** when it can't reach enough replicas, which limits the damage |
| **More moving parts** | You run Sentinels as well as Redis |

**Good fit:** a dataset that **fits on one machine**, where you need **high availability** without sharding.

### Step 3: Redis Cluster (sharding)

#### The idea

Split the data across **many primaries**, so memory and writes are spread. This is **sharding** (Day 5), built into Redis.

#### How the data is split: 16,384 hash slots

Redis Cluster doesn't use a ring. It uses **16,384 fixed slots** (the "fixed partitions" idea from Day 5).

```
slot = CRC16(key) mod 16384
```

Each primary **owns a range of slots**.

**Example: 3 primaries**

```
Primary A:  slots 0     to 5460
Primary B:  slots 5461  to 10922
Primary C:  slots 10923 to 16383
```

A key like `product:42` hashes to a slot (say 7000), which belongs to **Primary B**, so it lives there.

#### Replicas inside a cluster

Each primary should have **at least one replica**.

```
Primary A ──→ Replica A'
Primary B ──→ Replica B'
Primary C ──→ Replica C'
```

If a primary dies, **its replica is promoted automatically**. **No Sentinel is needed.** The primaries themselves vote (a majority of primaries must agree).

A sensible minimum is **3 primaries and 3 replicas (6 nodes)**.

#### How clients find the right node

- A **cluster-aware client** (like Lettuce or Jedis) downloads the **slot map** and sends each command **straight to the right node**.
- If the client's map is old, the node answers **`MOVED 7000 10.0.0.2:6379`** ("that slot lives over there"), and the client updates its map and retries.

```
spring.data.redis.cluster.nodes=node1:6379,node2:6379,node3:6379
```

#### Adding a node (resharding)

Move some slots from the existing primaries to the new one, **while the cluster keeps running**. Only the **keys in the moved slots** travel, which is the rebalancing idea from Day 5.

```
Before:  A: 5461 slots    B: 5461 slots    C: 5462 slots
Add D, then move about 1/4 of each node's slots:
After:   A: ~4096         B: ~4096         C: ~4096         D: ~4096
```

During the move, a request for a key that is mid-migration may get an **`ASK`** redirect to the new node.

#### The big catch: multi-key operations

Keys in **different slots** may live on **different nodes**, so commands that touch several keys can fail.

```
MGET product:1 product:2        → error if the two keys are in different slots
SINTER friends:ravi friends:asha → error (different slots)
```

**Cluster only allows multi-key commands, transactions, and Lua scripts when all the keys are in the same slot.**

**The fix: hash tags.** Put part of the key in `{curly braces}`. **Only that part is hashed**, so keys with the same tag go to the **same slot**.

```
cart:{42}        ┐
orders:{42}      ├─ all hash "42" → the same slot → multi-key commands work
profile:{42}     ┘
```

This is the **co-location** idea from Day 5: keep related data on one shard.

**Careful:** if you tag everything with the same value, you create a **hot slot** (Day 5).

#### Other limits of Cluster

| Limit | Meaning |
|---|---|
| **Only database 0** | No `SELECT 1`, `SELECT 2`... |
| **Multi-key commands need the same slot** | Plan keys with hash tags |
| **Hot keys are not fixed** | One very popular key still lives on one node (use a local cache or the other Day 5 fixes) |
| **More operations work** | Resharding, monitoring many nodes, upgrading carefully |
| **A node group failing = lost slots** | By default, if some slots have no owner, the cluster **stops accepting writes** to protect consistency |
| **Still asynchronous replication** | A failover can lose a few recent writes |
| **Larger memory overhead** | Slot map and cluster messages between nodes |

#### Reading from replicas in Cluster

By default, reads go to the **primary**. A client can be told to read from replicas to share the load, but the data may be slightly **stale**, so use it only for data where that is fine.

```
// Lettuce: prefer replicas for reads
ReadFrom.REPLICA_PREFERRED
```

### All the options side by side

|   | Single node | Replication only | Replication + Sentinel | Redis Cluster |
|---|---|---|---|---|
| Scales **reads** | No | **Yes** | **Yes** | **Yes** |
| Scales **writes** | No | No | No | **Yes** |
| Scales **memory** | No | No | No | **Yes** (add nodes) |
| **Automatic failover** | No | No | **Yes** | **Yes** |
| Multi-key operations | **All keys** | All keys | All keys | **Only within one slot** |
| Complexity | Lowest | Low | Medium | **Highest** |
| Typical size | Small | Small to medium | Up to one machine's RAM | Beyond one machine |

### Other ways to scale a cache (you may hear about)

| Approach | Idea | Note |
|---|---|---|
| **Client-side sharding** | The app picks the node itself (hash or consistent hashing) | Simple, but you lose automatic failover and resharding help (the old memcached style) |
| **Proxy-based** | A proxy such as Twemproxy or Envoy routes keys to nodes | Hides sharding from the app, and adds a hop |
| **Managed services** | AWS ElastiCache, Azure Cache for Redis, Google Memorystore | The cloud provider runs replication, failover, and cluster mode for you |

### How to choose

| Situation | Suggested setup |
|---|---|
| Small cache, and a short outage is acceptable | **Single node** |
| Read-heavy, and the data fits on one machine | **Primary + replicas**, and read from replicas |
| You need **high availability**, and the data fits on one machine | **Primary + replicas + Sentinel** (or a managed service) |
| Data **bigger than one machine**, or **write load too high** for one node | **Redis Cluster** |
| One extremely hot key | **Add a local cache** or split the key (Day 5), whatever the setup |
| You don't want to run it yourself | A **managed service** |

**Default path:** start with a single node, add replicas, add Sentinel (or use a managed service), and move to **Cluster only when** memory or writes demand it.

### Before/after: how an answer sounds

**Before**

> "We'll run a Redis cluster to be safe."

**After**

> "The cache is about 20 GB and read-heavy, so a primary with two replicas across availability zones, managed by Sentinel, is enough. Sentinel gives automatic failover, and reads go to the replicas where slight staleness is fine. If the data grows past one machine, or writes saturate the primary, we move to Redis Cluster, with hash tags like cart:{userId} so related keys share a slot. A single viral key would still sit on one node, so we also keep a short-lived local cache in front."

### Remember this

- **Replication:** copies for reads and safety. It doesn't scale writes or memory, and has no automatic failover.
- **Sentinel:** watches, promotes a replica, and tells clients who the primary is. Run **3 or more**, and expect a few lost writes on failover.
- **Cluster:** **16,384 slots** spread across many primaries, with replicas and built-in failover. It scales **memory and writes**.
- **Cluster catch:** **multi-key commands need the same slot**, so use **hash tags** carefully.
- **Start simple**, and move up the ladder only when you must.

### Quick self-check

Your Redis data is **15 GB**, the machine has 64 GB of RAM, and you want automatic failover if the primary dies. Do you need Redis Cluster?

*(Answer: **No.** The data fits on one machine, so **primary + replicas + Sentinel** (or a managed service) gives automatic failover. Cluster is only needed when memory or write load goes beyond one node.)*

### Concept 4 recap: Redis Basics (all 3 parts)

| Part | Key point |
|---|---|
| 1. Data structures | In-memory, atomic commands. String, hash, list, set, sorted set, plus bitmap, HyperLogLog, geo, stream. Use TTLs, `SCAN` not `KEYS`, and avoid big keys |
| 2. Persistence | RDB = snapshots (lose minutes). AOF = write log (lose about 1 second). Use both for important data. Replication is async, and persistence is not a backup |
| 3. Scaling | Replication for reads, Sentinel for automatic failover, Cluster (16,384 slots) for memory and writes. Hash tags for multi-key operations |

## Concept 5 (Part 1 of 3): Cache Stampede

### The idea in one line

A **cache stampede** (also called a **thundering herd** or **dogpile**) happens when a **very popular cache entry disappears**, and **thousands of requests all miss at the same moment**, and all rush to the database together.

### Simple example: a viral product page

A popular product gets **20,000 requests per second**. Redis serves them all, and the database sees almost nothing.

The cache entry has a 10-minute TTL. At the moment it **expires**:

```
10:00:00.000  entry expires
10:00:00.001  request 1 → miss → starts a database query (takes 200 ms)
10:00:00.002  request 2 → miss → starts the SAME query
10:00:00.003  request 3 → miss → starts the SAME query
...
10:00:00.200  about 4,000 identical queries are now hitting the database
```

The cache is empty **until the first query finishes**, so every request in that window misses too.

### Why it hurts

| Step | What happens |
|---|---|
| 1 | One hot key disappears |
| 2 | Thousands of requests miss together |
| 3 | The database gets thousands of **identical, expensive** queries at once |
| 4 | The database slows down, so each query takes **longer** than 200 ms |
| 5 | That makes the window **longer**, so even **more** requests miss |
| 6 | Connection pools fill, timeouts begin, and the whole system **falls over** |

It is a **vicious circle**: the slower the database gets, the longer the cache stays empty, and the more load arrives.

**The key numbers:**

- Database capacity: **1,000 queries per second**.
- Hot key traffic: **20,000 requests per second**.
- Reload time: **200 ms**.
- Queries fired during one reload: 20,000 × 0.2 = **about 4,000**, which is **4x** what the database can take.

### When it happens

| Trigger | Example |
|---|---|
| **A hot key's TTL expires** | The viral product above |
| **The cache restarts or is flushed** | A Redis failover, a deployment, or someone runs `FLUSHALL` (every key is cold) |
| **Eviction removes a hot key** | The cache is full, and a popular key is pushed out |
| **A new hot key appears** | A sudden flash sale, and nothing is cached yet |
| **An invalidation on a hot key** | A write deletes the key, and readers pile in |

### The fixes

#### Fix 1: Single-flight (request coalescing) inside one server

When many requests on **the same server** miss on the **same key**, let **one** of them load the data, and make the others **wait for that result**.

```
1,000 requests miss → 1 database query → all 1,000 get the same answer
```

**Caffeine does this for you** with a `LoadingCache`:

```
LoadingCache<Long, Product> cache = Caffeine.newBuilder()
    .maximumSize(10_000)
    .expireAfterWrite(Duration.ofMinutes(10))
    .build(id -> productRepo.findById(id));    // runs ONCE per key, even under load

Product p = cache.get(42L);   // other threads asking for 42 wait for the same load
```

**Or by hand:**

```
private final ConcurrentHashMap<Long, CompletableFuture<Product>> inFlight =
    new ConcurrentHashMap<>();

public Product getProduct(long id) throws Exception {
    Product cached = redis.get("product:" + id);
    if (cached != null) return cached;

    CompletableFuture<Product> future = inFlight.computeIfAbsent(id, k ->
        CompletableFuture.supplyAsync(() -> {
            Product p = productRepo.findById(k);          // only one thread does this
            redis.set("product:" + k, p, Duration.ofMinutes(10));
            return p;
        }));

    try {
        return future.get(2, TimeUnit.SECONDS);
    } finally {
        inFlight.remove(id, future);
    }
}
```

| Pros | Cons |
|---|---|
| Simple, with no extra infrastructure | Only protects **within one server**. With 50 servers, the database still gets up to **50** queries (much better than 4,000, though) |

#### Fix 2: A distributed lock (one reloader across all servers)

Use Redis to make sure only **one server in the whole fleet** reloads the key.

```
String lockKey = "lock:product:" + id;
String token = UUID.randomUUID().toString();

// Try to become the single reloader. NX = only if absent, with a short expiry.
Boolean won = redis.setIfAbsent(lockKey, token, Duration.ofSeconds(5));

if (Boolean.TRUE.equals(won)) {
    try {
        Product p = productRepo.findById(id);
        redis.set("product:" + id, p, Duration.ofMinutes(10));
        return p;
    } finally {
        releaseIfOwner(lockKey, token);   // delete only if the lock is still ours
    }
}

// Someone else is reloading. Wait a moment, then check the cache again.
for (int i = 0; i < 5; i++) {
    Thread.sleep(50);
    Product p = redis.get("product:" + id);
    if (p != null) return p;
}
return productRepo.findById(id);   // last resort, so a request never hangs
```

**Rules to follow:**

- **Always give the lock an expiry**, so a crashed reloader doesn't block everyone forever.
- **Release only your own lock** (compare the token, then delete, in one atomic Lua script). Otherwise, a slow reloader could delete a lock that now belongs to someone else.
- **Don't wait forever.** Retry a few times, then fall back or fail fast.
- Make the lock expiry **longer than a typical reload**, but short enough to recover quickly.

| Pros | Cons |
|---|---|
| **One reload for the whole fleet** | More code and more Redis calls |
| Works across many servers | Waiters add a little latency |
|   | The lock itself must be handled with care (expiry, ownership) |

#### Fix 3: Serve stale while refreshing (logical expiry)

Instead of letting the entry **vanish**, keep serving the **old value** while **one** worker refreshes it in the background.

**How:**

- Store the value with **two** deadlines: a **soft** expiry (when it should be refreshed) and a **hard** TTL in Redis that is much longer (when it is truly deleted).

```
Soft expiry: 10 minutes     → "time to refresh"
Hard TTL:    1 hour         → "now it can disappear"
```

```
record CacheEntry(Product value, long softExpiresAt) {}

public Product getProduct(long id) {
    CacheEntry e = redis.get("product:" + id);

    if (e != null && System.currentTimeMillis() < e.softExpiresAt()) {
        return e.value();                       // fresh: return it
    }

    if (e != null) {                            // soft-expired: serve the old value
        if (tryLock("lock:product:" + id)) {
            refreshInBackground(id);            // exactly one worker refreshes
        }
        return e.value();                       // nobody waits
    }

    return loadAndCache(id);                    // nothing cached at all: normal load
}
```

| Pros | Cons |
|---|---|
| **Nobody waits** and the database sees **one** reload | Users may briefly see data slightly **older** than the soft TTL |
| The best experience for **very hot keys** | More complex (two expiry times, a background refresh) |
|   | Not suitable where stale data is dangerous (balances, stock at checkout) |

#### Fix 4: Refresh ahead (refresh before it expires)

Reload popular keys **before** their TTL runs out, so they never go missing.

**Option A: refresh on access.** If a read finds the entry **close to expiring** (for example, under 20% of its TTL left), it triggers a background refresh.

**Option B: a scheduled job** reloads the **top N hottest keys** every few minutes.

**Caffeine supports this directly:**

```
Caffeine.newBuilder()
    .refreshAfterWrite(Duration.ofMinutes(8))     // start refreshing after 8 minutes
    .expireAfterWrite(Duration.ofMinutes(10))     // hard limit at 10 minutes
    .build(id -> productRepo.findById(id));
```

After 8 minutes, the next read **returns the old value immediately** and refreshes it in the background.

| Pros | Cons |
|---|---|
| Hot keys effectively **never miss** | You must know (or detect) which keys are hot |
| Smooth latency | Wasted work refreshing keys that nobody asks for again (limit it to hot keys) |

#### Fix 5: Don't let your hottest keys expire at all

For a handful of **extremely hot, important keys** (home page data, top products, config):

- Give them **no TTL**, or a very long one.
- **Update them from events or a scheduled job** (and by deleting or rewriting on change).

Keep this list **short**. Keys that never expire need a reliable update path, or they become permanently stale.

#### Fix 6: Add jitter to TTLs

If a thousand keys are all cached at the same moment with the same TTL, they **all expire together**. Add a small random amount:

```
// 540 to 660 seconds
long ttlSeconds = 600 + ThreadLocalRandom.current().nextInt(-60, 60);
redis.set(key, value, Duration.ofSeconds(ttlSeconds));
```

This spreads the expiries out. (It matters even more for the **avalanche** problem in Part 2.)

#### Fix 7: Protect the database itself

Even with the fixes above, put a **safety net** at the database:

- **Limit concurrent queries** per key or per endpoint (a bulkhead or semaphore).
- **Connection pool limits and timeouts**, so queries fail fast instead of piling up.
- **Circuit breaker:** if the database is struggling, stop sending new load for a short time.
- **Load shedding:** return a **default or an error quickly** for low-priority requests.

### Which fix for which situation

| Situation | Best fix |
|---|---|
| Hot keys, a single server or a small fleet | **Single-flight** (Caffeine `LoadingCache`) |
| Many servers, and an expensive reload | **Distributed lock** (or serve stale) |
| Very hot keys where **no one should wait** | **Serve stale while refreshing**, or **refresh ahead** |
| A small set of critical hot keys | **Never expire them**, and update them from events or a job |
| Lots of keys cached at the same time | **TTL jitter** |
| Any system under real load | **Database protection** (limits, timeouts, circuit breaker) |

### Quick comparison

| Fix | Database queries per hot-key expiry | Users wait? | Complexity |
|---|---|---|---|
| **Nothing** | Thousands | Yes, and it can crash | None |
| **Single-flight** | About 1 per server | A little | Low |
| **Distributed lock** | About 1 in total | A little | Medium |
| **Serve stale** | About 1 in total | **No** | Medium |
| **Refresh ahead** | About 1 in total, before expiry | **No** | Medium |

### Before/after: how an answer sounds

**Before**

> "If the cache entry expires, the next request will reload it."

**After**

> "A hot key expiring can send thousands of identical queries to the database at once, which is a cache stampede. For hot keys I'd use a soft TTL, so one worker refreshes the value in the background while everyone else keeps getting the previous value. For other keys, Caffeine's loading cache coalesces concurrent misses on each server, and a short Redis lock covers the whole fleet. TTLs get random jitter, and the database has a connection limit and a circuit breaker as a backstop."

### Remember this

- **Stampede = a hot key goes missing, and thousands of requests hit the database together.**
- It becomes a **vicious circle**: a slower database means a longer miss window and even more load.
- Fixes: **single-flight, a distributed lock, serve stale while refreshing, refresh ahead, never-expire for a few critical keys, and TTL jitter.**
- Always keep a **database-side safety net**.
- **Locks need an expiry, ownership checks, and a fallback** so no request waits forever.

### Quick self-check

A viral product's cache entry expires, and 5,000 requests per second miss at once. You have 40 app servers. Which two fixes would you combine to send only about one query to the database?

*(Answer: **Single-flight inside each server** (so each server sends at most one load), plus a **distributed lock** in Redis (so only one server in the fleet actually reloads). Alternatively, **serve stale while refreshing**, so no request misses at all.)*

## Concept 5 (Part 2 of 3): Cache Penetration and Cache Avalanche

### The idea in one line

- **Cache penetration:** requests for data that **doesn't exist anywhere**, so the cache can **never** help, and every request goes through to the database.
- **Cache avalanche:** **many cache entries disappear together** (or the whole cache goes down), and the database gets crushed by a wave of misses.

### How the three problems differ

|   | Stampede (Part 1) | Penetration (today) | Avalanche (today) |
|---|---|---|---|
| What goes missing? | **One** hot key | Keys that **never existed** | **Many** keys at once, or the whole cache |
| Does the data exist in the database? | Yes | **No** | Yes |
| Why does the cache not help? | It just expired | There is **nothing to cache** | It expired together, or the cache is down |
| Typical cause | A popular TTL expiring | Bad IDs, bots, attackers | Same TTL on many keys, or a cache crash |

### Problem A: Cache penetration

#### Simple example

Your product endpoint looks like this:

```
GET /products/{id}
```

Normally, the cache-aside flow works:

```
Request → cache miss → database finds the product → cache it → next request is a hit
```

Now someone (a bug, a scraper, or an attacker) requests **IDs that don't exist**:

```
GET /products/-1
GET /products/99999999
GET /products/abc-random-1
GET /products/abc-random-2     ← every request uses a NEW fake ID
```

For each one:

```
cache miss → database query → "not found" → nothing to cache
→ the next request does it all again
```

**Every single request reaches the database**, and the cache does nothing. With 10,000 requests per second, the database falls over. This is also a **common denial-of-service trick**.

#### Why plain cache-aside fails here

Cache-aside only stores a result **when the database returns something**. If the answer is "nothing," it stores nothing, so the next request misses again.

#### Fix 1: Validate input first

Reject requests that **can't possibly be valid**, before touching the cache or database.

```
if (id <= 0 || id > MAX_PRODUCT_ID) {
    // 400, no cache, no database
    throw new BadRequestException("Invalid product id");
}
```

- Check formats, ranges, lengths, and allowed characters.
- Cheap, and it removes the silliest traffic. But it **can't catch** IDs that look valid yet don't exist.

#### Fix 2: Cache the "not found" result (negative caching)

Store a **special marker** for missing items, with a **short TTL**.

```
private static final String NOT_FOUND = "__NULL__";

public Product getProduct(long id) {
    String key = "product:" + id;

    Object cached = redis.get(key);
    if (cached != null) {
        // hit, even for "missing"
        return NOT_FOUND.equals(cached) ? null : (Product) cached;
    }

    Product p = productRepo.findById(id);

    if (p == null) {
        redis.set(key, NOT_FOUND, Duration.ofSeconds(60));           // short TTL
        return null;
    }

    redis.set(key, p, Duration.ofMinutes(10));
    return p;
}
```

Now the **same fake ID** is answered by the cache for the next minute.

**Why a short TTL?** The item might be created later. If "not found" were cached for hours, a **new** product would look missing.

**Important:** when the item is **created**, delete the "not found" marker (or overwrite it).

| Pros | Cons |
|---|---|
| Simple, and works well for **repeated** bad keys | **Doesn't help** if every request uses a **different** fake ID |
| No extra infrastructure | Can **fill the cache with junk** keys (limit them with a short TTL, and a separate size limit) |

#### Fix 3: A Bloom filter (the strongest fix)

A **Bloom filter** is a tiny structure that answers **"is this ID definitely NOT in the set?"** extremely quickly.

**How it behaves:**

- It says **"definitely not present"**, and that answer is **always right**.
- Or it says **"maybe present"**, and a small percentage of those are **false alarms** (false positives).
- It **never** gives a false "not present," and it uses **very little memory**.

**Memory example:** 10 million IDs with a 1% false-positive rate needs only about **12 MB**.

**The flow:**

```
Request for ID 777
   │
   ▼
Bloom filter: "definitely not present"? ──yes──→ return 404 at once
   │                                               (no cache, no database)
   │ no ("maybe present")
   ▼
Cache → database (the normal path)
```

**In code (Guava, in-process):**

```
// 10M items, 1% false positives
BloomFilter<Long> productIds =
    BloomFilter.create(Funnels.longFunnel(), 10_000_000, 0.01);

// At startup, load every existing product ID
productRepo.findAllIds().forEach(productIds::put);

public Product getProduct(long id) {
    if (!productIds.mightContain(id)) {
        return null;                    // definitely not a real product
    }
    // ... normal cache-aside path ...
}
```

**When a new product is created:**

```
productRepo.save(product);
// add it to the filter, or it will be rejected!
productIds.put(product.getId());
```

**Shared across servers:** use **RedisBloom** (`BF.ADD`, `BF.EXISTS`), or a library such as Redisson, so every app server sees the same filter.

**Things to remember about Bloom filters:**

| Point | Why it matters |
|---|---|
| **Can't delete items** (in a basic filter) | A deleted product still shows "maybe present," which is fine, because those requests just go to the cache and database as normal. Rebuild the filter occasionally, or use a counting or cuckoo filter if you need deletes |
| **New items must be added** | Otherwise legitimate new IDs get wrongly rejected |
| **Size it up front** | If you add far more items than planned, the false-positive rate rises, so rebuild with a bigger size |
| **False positives are harmless here** | They just take the normal cache and database path |

| Pros | Cons |
|---|---|
| Stops **random fake IDs**, which negative caching can't | You must **build and maintain** the filter |
| **Tiny memory**, and extremely fast | Needs a plan for new and removed items |

#### Fix 4: Rate limiting and blocking

- **Rate limit** per IP, user, or API key (Week 2 patterns).
- Spot clients that make **many "not found" requests**, and slow or block them.
- Use a **WAF** or bot protection at the edge.
- **Require authentication** for endpoints that don't need to be public.

#### Fix 5: Make the database safe anyway

- A **primary key lookup** on a missing ID is cheap, but at huge volume it still adds up.
- Keep **timeouts, connection limits, and a circuit breaker** (Part 1, Fix 7).

#### Which fix for which situation

| Situation | Best fix |
|---|---|
| Obviously invalid IDs (negative, wrong format) | **Input validation** |
| The same missing key requested over and over | **Negative caching** (short TTL) |
| Endless **random, different** missing keys (attack or scraping) | **Bloom filter**, plus **rate limiting** |
| Abusive clients | **Rate limiting, blocking, authentication** |
| Everything | **Database protection** as a safety net |

### Problem B: Cache avalanche

#### Simple example 1: everything expires at once

At midnight, a job **loads 1 million products** into Redis, every one with a **TTL of 1 hour**.

```
00:00  1,000,000 keys cached, all with TTL = 3600 s
01:00  ALL 1,000,000 keys expire in the same second
01:00  every request is now a miss, so the hit ratio falls from 95% to about 0%
       The database suddenly gets about 20 times its normal load
```

The database slows down, requests time out, and the system may crash. That wave of misses is the **avalanche**.

#### Simple example 2: the cache itself goes down

Redis crashes, or is restarted (or its failover has a problem).

```
Redis is down → every request is a miss → the full traffic goes to the database
```

The database was designed for a **5% miss rate**, and now it sees **100%**.

#### How it differs from a stampede

A stampede is **one hot key**. An avalanche is **many keys** (or **all** of them). Both overload the database, but the fixes for an avalanche are about **spreading out expiry** and **keeping the cache alive**.

#### Common causes

| Cause | Example |
|---|---|
| **Same TTL on many keys loaded together** | Bulk warm-up, nightly refresh, a deployment that fills the cache |
| **Cache restart or crash** | Out of memory, a bad deployment, an infrastructure failure |
| **Failover that loses data** | A replica promoted without the latest data, or an empty restart |
| **Someone flushes the cache** | `FLUSHALL`, or a "clear cache" button |
| **A network issue** between the app and the cache | The cache is alive, but unreachable |
| **A cold start after a release** | New servers with empty local caches |

#### Fix 1: TTL jitter (the simplest, most important fix)

Add **random variation** to every TTL, so keys expire **spread out** instead of together.

```
long base = 3600;
// plus or minus 5 minutes
long jitter = ThreadLocalRandom.current().nextLong(-300, 300);
redis.set(key, value, Duration.ofSeconds(base + jitter));
```

**Before:** 1,000,000 keys expire at exactly 01:00:00.

**After:** the expiries spread over about **10 minutes**, so about 1,600 keys expire per second, which the database can handle.

A common rule is to use **10 to 20%** of the TTL as the jitter range.

#### Fix 2: Don't warm everything the same way

- Load the cache **gradually**, in batches, over time.
- Give different groups **different TTLs**.
- Warm up **only the hot data** (the top N), not the entire catalog.

#### Fix 3: Keep the cache highly available

Make sure the cache **doesn't disappear** as one piece.

| Measure | What it does |
|---|---|
| **Replication plus automatic failover** (Sentinel, or Cluster) | A replica takes over if a primary dies |
| **Multiple availability zones** | One zone failing doesn't take the cache down |
| **Cluster (sharding)** | Losing one node loses only **part** of the cache, not all of it |
| **Persistence (RDB or AOF)** | A restarted node **reloads its data**, rather than starting empty |
| **Managed services** | The provider handles failover and patches |
| **Avoid risky commands** | Protect `FLUSHALL` and `FLUSHDB` (rename or disable them, and restrict access) |

#### Fix 4: Layered caching (a local cache as a second line of defence)

Keep a **short-lived in-process cache** in each app server, in front of Redis.

```
Request → local cache (Caffeine, 30 to 60 seconds) → Redis → database
```

If Redis fails or loses data, the local caches **still answer** for a while. That buys the database time, and spreads the recovery out.

#### Fix 5: Protect the database (the safety net)

Assume the cache **will** fail one day, and make sure the database **survives it**.

| Protection | How it helps |
|---|---|
| **Circuit breaker** | If the database is struggling, stop sending it new queries for a short time |
| **Rate limiting or concurrency limits** | Cap how many queries run at once (a semaphore or bulkhead) |
| **Load shedding** | Reject low-priority requests early, so important ones succeed |
| **Timeouts and small connection pools** | Fail quickly instead of piling up and holding connections |
| **Queueing** | Let requests wait in a bounded queue instead of all arriving at once |

```
// Resilience4j-style: limit concurrent database calls
Bulkhead bulkhead = Bulkhead.of("db", BulkheadConfig.custom()
    .maxConcurrentCalls(100)
    .maxWaitDuration(Duration.ofMillis(50))
    .build());

Supplier<Product> guarded = Bulkhead.decorateSupplier(
    bulkhead, () -> productRepo.findById(id));
```

When the limit is hit, extra calls **fail fast** (or use a fallback), and the database stays alive.

#### Fix 6: Graceful degradation (a fallback answer)

When the cache **and** the database are overloaded, **return something useful**, instead of an error:

- A **stale copy** (serve an older cached value).
- A **default or simplified** response (for example, the product list without live stock numbers).
- A **"try again shortly"** message for non-critical features.

Example: if the recommendations service can't be reached, **hide that section** and still show the page.

#### Fix 7: Warm up before taking traffic

After a cache restart or a new deployment:

- **Pre-load** the hottest keys **before** the load balancer sends users to the new servers.
- Bring servers up **gradually** (a canary or rolling release), so cold caches fill a little at a time.
- **Don't restart the whole cache fleet at once.**

#### Fix 8: Hot keys that never expire, refreshed by a job

For a few critical keys (home page, config), **don't use TTL expiry**, and refresh them in the background (Part 1, Fix 5).

#### Which fix for which cause

| Cause | Best fix |
|---|---|
| Many keys with the same TTL | **TTL jitter**, and staggered warming |
| Cache node crash or restart | **Replication, failover, persistence, Cluster** |
| Whole cache outage | **Local cache layer**, **circuit breaker**, **degradation** |
| Cold start after a deployment | **Pre-warming**, gradual rollout |
| Accidental flush | **Disable or protect flush commands**, access control |
| Any of the above, as a last line of defence | **Database protection** (limits, timeouts, load shedding) |

### All three problems: a quick summary

| Problem | What goes wrong | Main fixes |
|---|---|---|
| **Stampede** | One hot key expires, and everyone reloads it at once | Single-flight, locks, serve stale, refresh ahead |
| **Penetration** | Requests for data that doesn't exist bypass the cache | Validation, **negative caching**, **Bloom filter**, rate limiting |
| **Avalanche** | Many keys expire together, or the cache dies | **TTL jitter**, high availability, local cache layer, database protection |

### Before/after: how an answer sounds

**Before**

> "If the cache fails, the requests just go to the database."

**After**

> "Two failure modes worry me. For penetration, such as bots requesting random IDs, I'd validate input, cache not-found results for a short time, and put a Bloom filter of valid IDs in front, so impossible IDs are rejected without touching the cache or the database. For avalanche, I'd add jitter to every TTL so bulk-loaded keys don't expire together, run Redis with replicas and automatic failover across zones, keep a small local cache in front, and protect the database with a circuit breaker and a concurrency limit, so even a total cache loss degrades gracefully instead of taking it down."

### Remember this

- **Penetration = requests for data that doesn't exist**, so the cache can't help. Fix with **validation, negative caching (short TTL), and a Bloom filter**, plus **rate limiting**.
- A **Bloom filter** says "definitely not present" or "maybe present," with a tiny memory cost. Add new IDs to it.
- **Avalanche = many keys expire together, or the cache goes down.** Fix with **TTL jitter**, a **highly available cache**, a **local cache layer**, and **graceful degradation**.
- **Always protect the database** with limits, timeouts, and a circuit breaker.

### Quick self-check

A bot sends millions of requests for **random, non-existent product IDs**, and negative caching doesn't help because every ID is different. What do you add?

*(Answer: A **Bloom filter** of valid product IDs in front of the cache. IDs that are "definitely not present" are rejected immediately, without touching the cache or the database. Also add **rate limiting** or bot protection for the abusive client.)*

## Concept 5 (Part 3 of 3): Stale Data, and a Checklist for Cache Problems

### The idea in one line

**Stale data** means the cache returns a value that is **older than the truth in the database**. Some staleness is normal and fine. The skill is deciding **how much is acceptable for each kind of data**, and building in the right safety nets.

### Simple example

```
10:00:00  Price in the database: ₹2,000. The cache copies it.
10:00:05  The seller changes the price to ₹1,500 in the database.
10:00:06  A customer opens the page. The cache still says ₹2,000.
```

For **a few seconds**, the customer sees the old price. Is that a problem? It depends:

- On a **product listing page**: probably fine.
- At **checkout, charging the card**: not fine.

So the question is never "is the cache stale?" (it always can be), but **"stale for how long, and what does it cost?"**

### Why stale data happens

| Cause | What happens |
|---|---|
| **The TTL window** | A change in the database isn't seen until the entry expires |
| **Failed invalidation** | The cache delete failed (network blip, Redis restart), so the old value stays until expiry |
| **Race conditions** | A slow reader writes an old value into the cache after a newer write (Concept 2, Part 3) |
| **Replica lag** | The cache loads from a **lagging database replica**, so it stores an old value (Day 5) |
| **Writes that skip the cache logic** | A batch job, a manual SQL fix, or another service changes the database **without** clearing the cache |
| **Many cache layers** | Browser, CDN, gateway, Redis, and local caches each hold a copy, and clearing one doesn't clear the others |
| **Per-server local caches** | Server A has the new value, and Server B still has the old one |
| **Derived data** | A cached **list or count** includes an item that has since changed (a product list still shows a removed product) |

**Notice the hidden one:** loading the cache from a **replica** can put stale data **into** the cache. Fresh data now comes from the leader only if you route those loads to the leader.

### The idea of a "staleness budget"

For every kind of data, decide **how old it is allowed to be**. Write it down, because it drives the TTL, the pattern, and the layer.

| Data | Acceptable staleness | Why | Suggested approach |
|---|---|---|---|
| Logo, CSS, JS | Days (and use versioned file names) | Rarely changes | Long browser and CDN cache |
| Product description, images | Minutes to hours | Low impact | TTL plus delete on write |
| Category lists, site config | Minutes | Low impact | TTL plus delete on write |
| Like counts, view counts | Seconds to minutes | Nobody checks exactly | Cache, and accept lag |
| Product price | Seconds to a minute | Customers notice, and it affects trust | Short TTL, delete on write, and **re-check at checkout** |
| Stock level | Seconds | Overselling risk | Short TTL for display, and **a database check at purchase** |
| Account balance | **None** at the decision point | Money | Read from the **database** when deciding |
| Permissions and access rights | Very short (or none) | **Security** | Short TTL plus **immediate invalidation** on change |
| Session and login state | Match the real lifetime | Security | TTL, and delete on logout |

**A powerful pattern: show cached, verify at the critical moment.**

```
Browse pages  →  cached price (may be a few seconds old)
Checkout      →  read the price and stock FROM THE DATABASE, then charge
```

The user sees fast pages, and the money step is always correct.

### How to control staleness

#### 1. Choose the TTL by the staleness budget

Short TTL means fresher data but more database load. Long TTL means less load but older data.

```
Hit ratio goes down as TTL gets shorter, so the database load rises.
```

Start with a TTL that matches the budget, then **measure the hit ratio**.

#### 2. Invalidate on write (delete the key)

The default from Concept 2: **update the database, then delete the key**. This turns "stale until expiry" into "stale for milliseconds."

#### 3. Version your keys

Instead of deleting, put a **version in the key**. A new version is a **new key**, so old and new can never mix.

```
product:42:v7    ← current
product:42:v8    ← after an update; the old v7 key just expires unused
```

**How to find the current version?** Keep a tiny pointer: `product:42:version → 8`, or use the row's `version` column.

```
long v = redis.getLong("product:42:version");           // cheap lookup
Product p = redis.get("product:42:v" + v);               // read the matching value
```

| Pros | Cons |
|---|---|
| **No race** between old and new values | An extra lookup per read |
| No delete needed | Old versions linger until their TTL |

**It is especially useful for:**

- **Static files** (`app.3f9a1c.js`): a new release means a new name.
- **Cached lists and pages** (see below).
- **Config snapshots.**

#### 4. Conditional requests (ETag, "has it changed?")

Instead of guessing, ask the source **whether your copy is still current**.

```
Client:  GET /products/42   If-None-Match: "v8"
Server:  304 Not Modified   (nothing to send, the copy is current)
     or  200 OK + new data  ETag: "v9"
```

This keeps data **correct** while saving bandwidth, because a "304" is tiny. It works well for browser and CDN caches.

#### 5. Stale-while-revalidate

Serve the old copy **immediately**, and refresh it in the background.

```
Cache-Control: max-age=60, stale-while-revalidate=300
```

- For the first 60 seconds: fresh.
- For the next 300 seconds: serve the old copy, and fetch a new one in the background.
- Users **never wait**, and staleness is **bounded** (about 6 minutes at most).

#### 6. Event-driven invalidation

When something changes, **publish an event**, and let consumers clear or update the right cache entries (outbox or CDC, from Concept 2). This catches changes from **every** source, including batch jobs and other services. We will go deeper in the next concept.

#### 7. Bypass the cache when it matters (read-your-writes)

After a user changes something, let **that user's** next reads skip the cache, or read from the leader (Day 4):

```
saveProfile(userId, profile);
markRecentWrite(userId);                    // remember for ~10 seconds

if (hasRecentWrite(userId)) {
    return profileRepo.findById(userId);    // go to the source of truth
}
return cachedProfile(userId);
```

The user always sees their own change, while everyone else is happy with a slightly older copy.

### A special case: cached lists and counts

Caching **one product** is easy. Caching **"the first page of products in category 7"** is harder, because that list depends on **many** products.

```
cache key:  category:7:page:1  →  [product 3, 9, 14, ...]
```

If product 9 changes, how do you know to clear this key? Options:

| Approach | How it works | Trade-off |
|---|---|---|
| **Short TTL only** | Let it expire in 30 to 60 seconds | Simple, and staleness is bounded |
| **Cache only IDs, then fetch each item** | The list holds IDs `[3, 9, 14]`, and each item is read from its **own** (fresh) cache key | Updates to an item appear immediately, though the list's **membership** can still be stale |
| **A version for the group** | `category:7:version` is bumped on any change, and list keys include it (`category:7:v12:page:1`) | One cheap bump invalidates **all** pages of that category |
| **Tag-based clearing** | Track which keys belong to a tag and delete them together | More bookkeeping |

**Group version example:**

```
// On any product change in category 7
redis.incr("category:7:version");           // every old list key is now unreachable

// On read
long v = redis.getLong("category:7:version");
String key = "category:7:v" + v + ":page:1";
```

### How to detect stale data

You can't fix what you don't notice.

| Technique | How it works |
|---|---|
| **Sampling checks** | Randomly read 0.1% of cache hits **and** the database, and compare. Report the mismatch rate |
| **Version or timestamp in the value** | Store `updatedAt` or `version` in each cached value, and compare it with the database in a background check |
| **Track cache age** | Record "how old is this entry when served?" and watch the **p99** (it should match your staleness budget) |
| **Invalidation metrics** | Count failed deletes and retries, since a rising number means growing risk |
| **User reports and logs** | "I changed X but still see the old value" is a signal. Log `cache hit/miss` with the request ID, so you can investigate |
| **Replica lag alerts** | If caches load from replicas, lag directly causes stale entries |

**A simple health check in code:**

```
// check about 0.1% of hits
if (ThreadLocalRandom.current().nextInt(1000) == 0) {
    Product fresh = productRepo.findById(id);
    if (fresh.getVersion() != cached.getVersion()) {
        metrics.counter("cache.stale.detected").increment();
        redis.delete(key);                                        // and repair it
    }
}
```

### Never cache these without extreme care

- **Authorisation decisions** (can this user do this?). A stale "yes" after access is removed is a **security hole**. Use very short TTLs and immediate invalidation on change.
- **Balances and money amounts** at decision time.
- **Inventory at the moment of purchase.**
- **One-time tokens and OTPs.** They must be consumed, not reused.
- **Personalised responses on shared caches** (a CDN, gateway, or a Redis key without the user ID), which can **leak one user's data to another**. Always include the user in the key, or mark such responses `Cache-Control: private` or `no-store`.

### The cache problems checklist

Use this list in design discussions and in incident reviews.

#### The four problems at a glance

| Problem | Symptom | Cause | Main fixes |
|---|---|---|---|
| **Stampede** | Database spike when one hot key expires | Many requests reload the same key | Single-flight, lock, serve stale, refresh ahead |
| **Penetration** | Database load from requests that always miss | Requests for data that **doesn't exist** | Validation, negative caching, **Bloom filter**, rate limits |
| **Avalanche** | Hit ratio collapses, database overloaded | Many keys expire together, or the cache is down | **TTL jitter**, high availability, local cache layer, database protection |
| **Stale data** | Users see old values | TTL window, failed invalidation, races, replica lag | Delete on write, retries, versioning, short TTLs, bypass at critical steps |

#### Design checklist: before you add a cache

- [ ] **Why** do we need it? (database load, latency, cost)
- [ ] **What** is cached, and how big is it? (the hot set, entry size)
- [ ] **Staleness budget** for each kind of data?
- [ ] **Pattern:** cache-aside plus delete on write, or something else?
- [ ] **TTL with jitter** on every key?
- [ ] **Eviction policy** and memory limit set?
- [ ] **Hot keys:** a plan (local cache, single-flight, serve stale)?
- [ ] **Missing data:** validation, negative caching, a Bloom filter if needed?
- [ ] **Cache failure:** what happens if Redis is down? (fallback, a circuit breaker, database limits)
- [ ] **Critical data** (money, stock, permissions) **read from the source** at the decision point?
- [ ] **Metrics and alerts:** hit ratio, evictions, latency, stale-detection rate?

#### Incident checklist: "the database is overloaded and the cache is involved"

| Check | What it tells you | If yes |
|---|---|---|
| Did the **hit ratio** suddenly drop? | The cache stopped helping | Look at the next questions |
| Did the **cache restart, fail over, or get flushed**? | Avalanche from a cold or empty cache | Warm it, add limits, rate limit non-critical traffic |
| Did many keys **expire at the same time**? | Missing jitter | Add jitter, and stagger warm-ups |
| Is **one key** hugely popular and missing? | Stampede | Single-flight, lock, serve stale |
| Are the misses for **keys that don't exist**? | Penetration | Negative caching, Bloom filter, block the abusive client |
| Are **evictions** high? | The cache is too small, or polluted by scans | Add memory, bypass the cache for bulk jobs |
| Are users reporting **old data**? | Stale data | Check failed invalidations, replica lag, and other layers |

**Immediate relief while you fix the cause:** rate limit or shed low-priority traffic, enable a circuit breaker on the database, serve stale values if you can, and bring the cache back gradually.

### Before/after: how an answer sounds

**Before**

> "We'll use a TTL, so the data stays reasonably fresh."

**After**

> "Each kind of data has a staleness budget. Descriptions can be minutes old, prices seconds, and balances and stock must come from the database at the critical step. On writes we update the database and delete the key, retried through the outbox if the delete fails, and every key has a TTL as a final safety net. Cached lists use a group version, so one bump invalidates every page. We sample cache hits against the database to measure how often we're stale, and we never cache authorisation decisions without very short TTLs and immediate invalidation."

### Remember this

- **Stale data is normal.** Decide **how stale is acceptable** for each kind of data (the staleness budget).
- Control it with **TTLs, delete on write, key versioning, conditional requests, stale-while-revalidate, and event-driven invalidation**.
- **Show cached data, but verify at the critical moment** (checkout, payment, permission checks).
- **Cached lists** need a short TTL, a **group version**, or IDs-only caching.
- **Measure staleness** with sampling checks and cache-age metrics.
- **Never cache** authorisation decisions, balances, and one-time tokens without extreme care, and never put personal data on **shared** caches without the user in the key.
- Know the four problems: **stampede, penetration, avalanche, stale data**, and the fixes for each.

### Quick self-check

Your site caches product prices for 10 minutes, and customers complain they were charged a different price than the one shown. What is the right fix?

*(Answer: **Read the price from the database at checkout**, and charge that price (show the customer if it changed). Also shorten the price TTL and **delete the cache key on every price change**. The cache is fine for browsing, but the **money step must use the source of truth**.)*

### Concept 5 recap: Cache Problems (all 3 parts)

| Part | Key point |
|---|---|
| 1. Stampede | A hot key expires and everyone reloads it. Use single-flight, locks, serve stale, refresh ahead, and jitter |
| 2. Penetration and avalanche | Missing data bypasses the cache (validate, negative cache, Bloom filter). Many keys expiring together or a cache outage needs jitter, high availability, and database protection |
| 3. Stale data | Set a staleness budget per data type. Delete on write, version keys, verify at critical steps, and measure staleness |

## Concept 6: Cache Invalidation Strategies

### The idea in one line

**Cache invalidation** means **removing or refreshing a cached copy when the original data changes**, so users don't keep seeing old data. It has a reputation as one of the hardest problems in computing, because the cache and the source are two separate things that must be kept in step.

### Why it is hard

- The cache **doesn't know** when the database changes.
- Changes can come from **many places**: your service, other services, batch jobs, admin scripts, manual SQL fixes.
- The copies can sit in **many layers**: browser, CDN, gateway, Redis, and local server memory.
- Messages can be **late, lost, or out of order**.

So we don't aim for perfection. We aim for **"fresh enough, and always fixes itself."** For that, you combine a few simple strategies.

### The strategies at a glance

| # | Strategy | Idea in one line |
|---|---|---|
| 1 | **Time-based (TTL)** | Let entries expire on a timer |
| 2 | **Write-time invalidation** | Delete (or update) the key when the data changes |
| 3 | **Versioned keys** | A change creates a new key, so the old one is simply ignored |
| 4 | **Event-driven invalidation** | A change publishes an event, and a consumer clears the cache |
| 5 | **Tag or group invalidation** | Clear many related keys together |
| 6 | **Validation (conditional requests)** | Ask the source "is my copy still current?" |
| 7 | **Refresh (stale-while-revalidate, refresh-ahead)** | Serve the old copy while updating it in the background |

### Strategy 1: Time-based (TTL)

#### The idea

Every entry has a lifetime. After that, it is gone. **Nobody has to notice the change.**

```
redis.set("product:42", json, Duration.ofMinutes(10));
```

#### Pros and cons

| Pros | Cons |
|---|---|
| **Simplest.** No extra code to find out when data changes | Data can be stale for the **whole TTL** |
| **Self-healing**: even if everything else fails, it fixes itself | A short TTL means more misses and more database load |
| Works for data you **don't control** (a third-party API) | One TTL for all data of a type, whether or not it changed |

#### Tips

- Choose the TTL from the **staleness budget** (Concept 5, Part 3).
- Add **jitter** so keys don't expire together.
- **Always** keep a TTL, even when you use the stronger strategies below. It is the final safety net.

**Best for:** data where staleness of seconds to minutes is fine, third-party data, and as the **backstop** under every other strategy.

### Strategy 2: Write-time invalidation (delete on write)

#### The idea

When the data changes, **your code deletes the cache key** right after updating the database.

```
public void updateProduct(Product p) {
    productRepo.save(p);                   // 1. database first
    redis.delete("product:" + p.getId());  // 2. then delete the key
}
```

The next read is a miss, and reloads fresh data.

#### The rules (from Concept 2)

- **Database first, cache second.**
- **Delete rather than update**, to avoid crossed writes.
- Consider a **delayed second delete** to close the small race.
- **Retry** failed deletes.

#### Pros and cons

| Pros | Cons |
|---|---|
| Staleness drops to **milliseconds** | **Every writer must remember** to do it (and one forgotten code path creates stale data) |
| Simple to understand | **Fails silently** if the delete fails |
| Works well with cache-aside | Only catches changes made **through your code**, not a batch job or a manual SQL fix |
|   | Hard when **one change affects many keys** (lists, counts) |

#### Make it safer: a wrapper

Put all cache clearing in **one place**, such as a repository or service layer, so nobody can write to the database without clearing the cache.

```
@CacheEvict(value = "products", key = "#p.id")      // Spring does the delete for you
public void updateProduct(Product p) {
    productRepo.save(p);
}
```

**Best for:** data that is changed through **one service**, which owns both the database and the cache keys.

### Strategy 3: Versioned keys

#### The idea

Put a **version** in the key. When data changes, **the version changes**, so readers go to a **new key**. The old key is never deleted, it just stops being used, and expires on its own.

```
product:42:v7     ← readers used this
product:42:v8     ← after an update, readers now use this one
```

#### How readers find the current version

A tiny, cheap pointer, or the version stored in the database row.

```
// or read it from a small, hot source
long v = redis.getLong("product:42:version");
Product p = redis.get("product:42:v" + v);
if (p == null) {
    p = productRepo.findById(42);
    redis.set("product:42:v" + v, p, Duration.ofHours(1));
}
```

On an update: **bump the version** (`INCR product:42:version`), and nothing else.

#### Static files use this everywhere

```
app.3f9a1c.js   →   after a release   →   app.8b27de.js
```

A new name means every browser and CDN fetches the new file, and the old one just fades away. **No purge required.**

#### Pros and cons

| Pros | Cons |
|---|---|
| **No race** between old and new values | An **extra lookup** for the version on every read |
| **No deletes** to fail | The old versions sit in memory until their TTL |
| Works across **every layer**, even ones you can't clear (browsers, CDNs) | The version pointer becomes the thing that must be correct |
| One bump can invalidate **many** keys (see tags) | Slightly more complex keys |

**Best for:** static assets, config snapshots, cached lists and pages, and any layer you can't purge.

### Strategy 4: Event-driven invalidation

#### The idea

When data changes, a **change event** is published. **Consumers** listen, and clear or refresh the matching cache entries.

```
Any writer → database change → event (outbox or CDC) → Kafka
           → cache invalidator → delete key
```

#### Why it is strong

It catches **every** change, whoever made it:

| Source of the change | Caught? |
|---|---|
| Your own service | Yes |
| A different service | Yes |
| A batch job or import | Yes |
| A manual SQL fix by an engineer | **Yes, with CDC** (it reads the database's change log) |

#### Two ways to produce the events

| Way | How it works | Trade-off |
|---|---|---|
| **Outbox pattern** | The service writes an "invalidate" row in the **same transaction** as the data, and a relay publishes it | Reliable, but only for changes made **by that service's code** |
| **CDC** (change data capture, such as Debezium) | A tool reads the database's **change log** and publishes events | Catches **everything**, but needs more infrastructure |

#### The consumer

```
@KafkaListener(topics = "db.products")
public void onProductChange(ProductChanged event) {
    redis.delete("product:" + event.getId());
    // also clear related keys: lists, counts, search results
}
```

Design it to be **idempotent**, because events can arrive twice.

#### Pros and cons

| Pros | Cons |
|---|---|
| **Nothing is missed**, and application code stays clean | **More infrastructure** (Kafka, Debezium) |
| **Retries and ordering** come from the queue | A short **delay** (usually well under a second) |
| One place to put the invalidation logic | The consumer can **fall behind**, so monitor its lag |
| Works across **many caches and services** | More moving parts to operate and debug |

**Best for:** shared data changed by **many sources**, systems with **several services and caches**, and when "someone updates the table directly" is a real possibility.

### Strategy 5: Tag or group invalidation

#### The problem

One change can affect **many** keys.

```
Product 9 changes → affects:
   product:9
   category:7:page:1, category:7:page:2 ...
   search:"red shoes"
   homepage:featured
```

Finding all of them by hand is error-prone.

#### Option A: A group version (cheap and reliable)

Include a **group version** in every key of the group, and bump it to invalidate them all.

```
// Keys
category:7:v12:page:1
category:7:v12:page:2

// On any change in category 7
redis.incr("category:7:version");      // v13: all the v12 keys are now unreachable
```

One tiny write invalidates **every page**. Old keys expire on their own.

#### Option B: A tag index (track which keys belong to a tag)

Keep a **set of keys per tag**, and delete them together.

```
// When caching a list
redis.set("category:7:page:1", data, ttl);
redis.sadd("tag:category:7", "category:7:page:1");

// To invalidate the tag
Set<String> keys = redis.smembers("tag:category:7");
redis.delete(keys);
redis.delete("tag:category:7");
```

|   | Group version | Tag index |
|---|---|---|
| Cost to invalidate | **One tiny write** | Read the set, then delete each key |
| Extra storage | None | The tag sets |
| Cleanup | Old keys expire | Tag sets must be tidied up |
| Risk | The version lookup on every read | **Stale tag sets** and extra complexity |
| Fits | Most cases | When you really need to delete the actual keys |

#### CDNs have this built in

Many CDNs support **surrogate keys** (also called cache tags). You label responses with tags, then **purge by tag**:

```
Surrogate-Key: product-9 category-7
```

One purge call clears every page labelled `product-9`.

**Best for:** cached **lists, pages, search results, and aggregates** that depend on many items.

### Strategy 6: Validation (conditional requests)

#### The idea

Don't guess. Ask the source **whether your copy is still current**.

```
Client:  GET /products/42     If-None-Match: "v8"
Server:  304 Not Modified     (copy is current, nothing sent)
   or    200 OK  + new body   ETag: "v9"
```

#### Pros and cons

| Pros | Cons |
|---|---|
| Data is **always correct** | Still needs **a round trip** to the server |
| Saves bandwidth (a 304 is tiny) | The server must be able to say "unchanged" **cheaply** |
| Needs **no invalidation messages** | Not a fit when the trip itself is the cost |

**Best for:** browser and CDN caches, and large responses where saving bandwidth matters.

### Strategy 7: Refresh instead of delete

#### The idea

Keep serving the **old copy**, and **update it in the background**. Readers never see a miss.

| Variant | How it works |
|---|---|
| **Stale-while-revalidate** | After the entry is "soft expired," serve the old copy and refresh once in the background |
| **Refresh-ahead** | Reload popular keys **before** they expire |
| **Write-through update** | On a change, **write the new value** into the cache (rather than delete) |

```
Cache-Control: max-age=60, stale-while-revalidate=300
```

#### Pros and cons

| Pros | Cons |
|---|---|
| **No miss, no waiting**, and no stampede | Users may briefly see the **old** copy |
| Smooth latency for hot data | More complex than a plain TTL |

**Best for:** very hot keys and pages where **speed matters more than the last few seconds of freshness**.

### Invalidating across layers

You often have the same data cached in **several places**, and each needs its own plan.

| Layer | How to invalidate it |
|---|---|
| **Browser** | You **can't** clear it. Use **versioned URLs**, or short `max-age` with validation (ETag) |
| **CDN** | **Purge** by URL, by tag, or by prefix, or use versioned URLs |
| **API gateway** | Purge, or short TTL |
| **Redis (shared)** | Delete the key, bump a version, or use an event |
| **In-process (per server)** | Each server holds its own copy, so you need a **broadcast** (below), or a short TTL |

#### The local cache problem

With 50 servers, each with a local cache, deleting the Redis key **doesn't clear the 50 local copies**.

**Fix: broadcast the invalidation**

```
Writer → Redis Pub/Sub channel "invalidate"
       → every server's listener → clears its local cache
```

```
// every app server
redisSubscriber.subscribe("invalidate", message -> localCache.invalidate(message));

// on a change
redis.publish("invalidate", "product:42");
```

**Caution:** Redis Pub/Sub is **fire-and-forget**. A server that is offline or briefly disconnected **misses the message**. So:

- Keep the **local TTL short** (seconds), as the safety net.
- For stronger delivery, use **Redis Streams** or **Kafka** instead.

### Putting it together: a solid combination

No single strategy is enough, so layer them:

```
Layer 1  TTL with jitter on every entry                   (self-healing safety net)
Layer 2  Delete on write, in one place in the code         (fast, simple freshness)
Layer 3  Event-driven or CDC invalidation                 (catches every other change)
Layer 4  Versioned keys for lists, pages, static files    (no race, works on any layer)
Layer 5  Short local TTL plus a broadcast                  (per-server caches)
Layer 6  Read from the source at critical steps            (money, stock, permissions)
```

### How to choose

| Situation | Suggested strategy |
|---|---|
| Staleness of minutes is fine, low effort | **TTL** only |
| One service owns the data, and you want fast freshness | **TTL + delete on write** |
| Many writers or services, or direct database edits | **Add CDC or event-driven invalidation** |
| Cached **lists, pages, search results** | **Group version**, or tag-based purging |
| Static files, or caches you **can't clear** (browser, CDN) | **Versioned URLs** |
| **Many servers with local caches** | **Short TTL + broadcast invalidation** |
| Hot keys where nobody should wait | **Stale-while-revalidate** or refresh-ahead |
| Money, stock, permissions | **Don't trust the cache**, read the source at the decision point |

### Common mistakes

| Mistake | Why it hurts |
|---|---|
| **No TTL** | One missed invalidation means stale data **forever** |
| **Invalidating before the database commit** | A reader reloads the **old** value (Concept 2) |
| **Updating the cache instead of deleting** | Two writers can leave an older value in place |
| **Invalidation spread across the codebase** | One forgotten path creates stale data. Centralise it |
| **Forgetting derived data** | Lists, counts, and search results still show the old item |
| **Ignoring other layers** | Redis is clear, but the CDN and browser still hold the old copy |
| **Forgetting local caches** | Each server keeps its own old copy |
| **Not retrying failed invalidations** | A single network blip causes long-lived stale data |
| **Over-invalidating** | Clearing everything on every change destroys your hit ratio |

### Before/after: how an answer sounds

**Before**

> "When the data changes, we clear the cache."

**After**

> "Invalidation is layered. Every key has a TTL with jitter as the safety net. Our service deletes the key right after the database commit, in one central place. Changes made by other services or batch jobs are caught by CDC, which publishes events that a consumer uses to clear the cache. Cached category pages carry a group version, so one counter bump invalidates every page. Static assets use hashed file names, so the CDN and browsers never need purging. Servers keep a short local cache and get a broadcast on change, and checkout reads prices from the database."

### Remember this

- **Invalidation = removing or refreshing copies when the source changes.** It is hard because there are many writers, many layers, and late or lost messages.
- Seven strategies: **TTL, write-time delete, versioned keys, event-driven (outbox or CDC), tag or group, validation (ETag), and refresh**.
- **Always keep a TTL** as the safety net, then add stronger strategies on top.
- **Versioned keys** work even where you can't delete (browsers, CDNs).
- **CDC** catches changes your code never sees.
- Plan for **every layer**, including **per-server local caches**.
- **Verify at the source** for money, stock, and permissions.

### Quick self-check

A cached "top 20 products in category 7" list must update whenever **any** product in that category changes. Deleting each page key one by one is messy. What is a simple fix?

*(Answer: Use a **group version**. Put `category:7:version` in every list key, and **increment it** whenever a product in that category changes. All old list keys become unreachable at once, and they expire on their own.)*

## Concept 7 (Part 1 of 2): CDN Basics, and Push vs Pull

### The idea in one line

A **CDN (Content Delivery Network)** is a network of cache servers **spread around the world**. It keeps copies of your content **close to your users**, so they don't have to fetch everything from your faraway main server.

### The problem: distance

Your **origin server** (the real home of your content) is in the US. A user in Pune opens your site.

```
Pune → (about 13,000 km of cable) → US server
```

Data travels at roughly the speed of light in fibre, and distance alone costs time:

| Trip | Round-trip time (approx.) |
|---|---|
| Pune to a server in **Mumbai** | 10 to 20 ms |
| Pune to a server in **Singapore** | 60 to 80 ms |
| Pune to a server in the **US** | 200 to 250 ms |

And one page needs **many** round trips:

- DNS lookup
- TCP handshake (1 round trip)
- TLS handshake (1 to 2 round trips)
- The request itself (1 round trip)
- Then dozens of images, scripts, and styles

At 200 ms per round trip, even a **simple page takes seconds** before anything appears. No amount of tuning your code fixes physics. The fix is to **move the content closer**.

### The idea

Put copies of your content on servers **near the user**.

```
Without a CDN:   User in Pune ───────────────→ Origin in the US   (slow)

With a CDN:      User in Pune ──→ Edge server in Mumbai  (fast, has a copy)
                                       │ only if it doesn't have it
                                       └────────────────→ Origin in the US
```

### The words you will hear

| Term | Meaning |
|---|---|
| **Origin** | Your real server or storage, the **source of truth** for the content |
| **Edge server** | A CDN cache server **close to users** |
| **PoP (Point of Presence)** | A location with edge servers (a city or data center). Big CDNs have **hundreds** of them |
| **Cache hit** | The edge has the content, and serves it immediately |
| **Cache miss** | The edge doesn't have it, so it fetches from the origin first |
| **Origin shield / tiered cache** | A middle layer that sits between the edges and the origin (explained below) |
| **Cache-hit ratio** | The share of requests served from the edge. For static content, **above 90%** is a good aim |

### How a request flows

```
1. User in Pune asks for  https://cdn.shop.com/images/shoes.jpg
2. DNS (or the network) sends the user to the NEAREST edge, say Mumbai
3. The Mumbai edge checks its cache:

     HIT   →  serve it at once, about 10 to 30 ms                       (fast path)

     MISS  →  fetch it from the origin, store a copy, then serve it
                                                                  (slow path, once)

4. The next user near Mumbai gets a hit, and the origin is not touched.
```

#### How does the user reach the nearest edge?

- **Geo-aware DNS:** the CDN's DNS answers with the IP of a nearby edge, based on where the user's request comes from.
- **Anycast:** the **same IP address** is announced from many locations, and internet routing naturally delivers the user to the closest one. (Cloudflare uses this a lot.)

#### Origin shield: protecting your origin from many edges

With 200 edge locations, a **new file** can miss at **many edges at the same time**, and all of them hit your origin.

```
Without a shield:   200 edges miss → 200 requests to the origin
With a shield:      200 edges miss → ask ONE shield server → 1 request to the origin
```

The shield (also called a **tiered cache** or **regional cache**) is one more cache layer. It acts as **request coalescing** for the whole CDN, the same idea as single-flight from the stampede concept.

### What a CDN gives you

| Benefit | Why |
|---|---|
| **Lower latency** | Content comes from a few milliseconds away |
| **Less load on your origin** | A 95% hit ratio means the origin sees about **5%** of the traffic |
| **Absorbs traffic spikes** | A viral moment or a big launch hits the CDN, not your servers |
| **Better availability** | If your origin is slow or briefly down, edges can **still serve cached copies** |
| **Cheaper bandwidth** | CDN delivery is often cheaper per GB than serving from your own servers or cloud egress |
| **Security** | Edges terminate TLS near the user, soak up **DDoS** traffic, and can run a **WAF** (web application firewall) |
| **Faster connections** | TLS and TCP handshakes happen with a **nearby** server, and the CDN keeps fast, reused connections back to the origin |

**Example:** 50,000 requests per second for images, with a 95% hit ratio.

- **Without a CDN:** 50,000 requests per second hit your origin.
- **With a CDN:** about **2,500 requests per second** reach it.

### The two big models: pull and push

The question is: **how does content get onto the edge servers?**

### Model 1: Pull CDN (origin pull)

#### The idea

The CDN **fetches content from your origin on demand**, the first time somebody asks for it, and **keeps a copy** for a while.

```
First request for /images/shoes.jpg:
   Edge: "I don't have it" → asks the origin → stores a copy → serves the user

Later requests:
   Edge: "I have it" → serves it (no trip to the origin)
```

You do **nothing special** to get content onto the CDN. You just point the CDN at your origin and use CDN URLs.

#### How you set it up

1. Keep your files on your origin (your servers, or object storage like S3).
2. Create a CDN distribution with that **origin**.
3. Use the CDN's hostname for assets (`cdn.shop.com`).
4. Control freshness with **cache headers**:

```
Cache-Control: public, max-age=31536000, immutable
                    (files with hashed names: one year)
Cache-Control: public, max-age=300
                    (a page that can be 5 minutes old)
```

#### Pros and cons

| Pros | Cons |
|---|---|
| **Very easy**: no upload step, and no sync job | **The first request to each edge is slow** (a miss, "cold") |
| **Only popular content uses cache space.** Rare files never get cached | A sudden surge of **new** content can cause **many misses at once** (reduce with an origin shield) |
| **Storage cost is low**, because the CDN keeps only what is requested | Your **origin must stay reachable** and fast enough for the misses |
| Content updates simply by **expiring** or being **purged** | After a change, copies stay stale until the **TTL ends or you purge** |
| Great for **many files and a long tail** | Less control over **exactly what is on each edge** |

#### Where it fits

- **Most websites and apps.** This is the **default**.
- Images, CSS, JavaScript, fonts, and downloads.
- A **huge catalog** (millions of images) where only some are popular.
- Typical products: **Amazon CloudFront, Cloudflare, Fastly, Akamai** (all are mainly pull).

### Model 2: Push CDN

#### The idea

**You upload** your content to the CDN **ahead of time**, and the CDN stores and distributes it. The CDN doesn't go back to your origin to get it.

```
You:    upload /videos/movie.mp4 to the CDN's storage
CDN:    copies it to its edge locations (all of them, or the ones you pick)
User:   gets it from the nearest edge (no "first request" penalty)
```

You are in **control of exactly what is on the CDN**, and **when**.

#### How you set it up

1. Upload files to the CDN's own storage (an upload API or tool).
2. Wait for (or trigger) distribution to the edges.
3. Use the CDN URLs.
4. **Delete or replace** files yourself when they change.

#### Pros and cons

| Pros | Cons |
|---|---|
| **No cold start**: content is already at the edge **before** the first user | **You must upload and keep it in sync** (a deployment step, a script, or a pipeline) |
| **Your origin isn't needed** at request time | **You pay for storage** of everything you push, whether or not anyone ever requests it |
| **Predictable**: you know exactly what is there | **Cleaning up old files** is your job (otherwise storage and costs grow) |
| **Good for huge files released at a known time** | More operational work |
| Good when the origin is **weak, far, or unreliable** | Awkward for **frequently changing** or **very large catalogs** |

#### Where it fits

- **A big launch at a fixed time:** a game patch, a software release, or a new episode, where **millions download at the same moment**. Pre-pushing means **no cold misses** and no origin stampede.
- **Large video-on-demand libraries** or big downloadable files that you **manage tightly**.
- **A small, known set of files**, rarely changed.
- Some providers (Akamai NetStorage, Bunny Storage, and others) have **push-style storage** built in.

### Pull vs push side by side

|   | Pull | Push |
|---|---|---|
| Who puts content on the edge | **The CDN**, on the first request | **You**, in advance |
| First request | Slow (a miss) | **Fast** (already there) |
| Effort for you | **Low** | Higher (uploads and cleanup) |
| Storage cost | Low (only what is requested) | Higher (everything you push) |
| Origin load | Some, on misses | **None** at request time |
| Updating content | Wait for TTL, or purge | **Re-upload or delete** |
| Best for | Websites, apps, big or changing catalogs | Planned launches, big files, small fixed sets |
| Typical default? | **Yes** | Special cases |

### The common real-world setup: pull from object storage

Many teams combine both ideas in a simple way:

```
Your build or upload process  →  Object storage (S3, the origin)  ←  CDN pulls from it
```

- You **push** to **S3** (your own storage).
- The **CDN pulls** from S3 on demand.

So from the CDN's point of view it's **pull**, and from yours it's "upload files to a bucket." It is simple, cheap, and works for most sites.

### Pre-warming a pull CDN

If you want pull's convenience, but **no cold start** for a big launch, you can **warm** the cache:

- Request the key URLs **from several regions** before the launch (a script or the CDN's prefetch feature).
- Or use the CDN's **preload** option, where available.

This approximates a push, without changing how you deploy.

### How to choose

| Situation | Suggested model |
|---|---|
| A normal website, app assets, images, and a long tail of files | **Pull** (the default) |
| A very large catalog where only some items are popular | **Pull** |
| Content that changes often | **Pull**, with sensible TTLs and purging |
| A **big, planned release** where **many users arrive at once** | **Push**, or **pull with pre-warming** |
| A **small, fixed set of large files** that you manage carefully | **Push** |
| The origin is **weak or unreliable** | **Push**, or pull with an origin shield and long TTLs |
| You want the **least effort** | **Pull from object storage** |

### Before/after: how an answer sounds

**Before**

> "We'll put a CDN in front to make it faster."

**After**

> "Static assets live in object storage, and a pull CDN sits in front of it, so edges fetch files on first request and keep them. An origin shield means a new file causes one origin fetch instead of one per edge. The CDN serves most image and script traffic, so the origin only sees about 5% of requests. For the big game-patch launch, I'd pre-warm the edges, or push the files ahead of time, so the first million downloads don't all miss at once."

### Remember this

- A **CDN** keeps copies of your content on **edge servers near users**, cutting latency and origin load.
- A **hit** is served from the edge. A **miss** goes to the **origin**, and the copy is stored. Aim for a **high hit ratio** (above 90% for static content).
- An **origin shield** merges many edge misses into **one** origin request.
- **Pull:** the CDN fetches on demand. It is **easy and cheap**, but the first request is slow. This is the **default**.
- **Push:** you upload in advance. It gives **no cold start** and **control**, but needs **upkeep and storage**. It is good for **planned launches** and **big fixed files**.
- A popular combination is **object storage as the origin, with a pull CDN in front**.

### Quick self-check

A game studio releases a **10 GB patch at midnight**, and **two million players** will download it within the first hour. Pull or push, and why?

*(Answer: **Push** (or pull with **pre-warming**). If the CDN only pulled on demand, the first requests at every edge would **all miss at once** and slam the origin. Pre-loading the patch to the edges means players get it from nearby servers right away.)*

## Concept 7 (Part 2 of 2): What to Put on a CDN, Cache Headers, and Invalidation

### The idea in one line

A CDN is only as good as **what you let it cache** and **the rules you give it**. Those rules are mostly **HTTP cache headers**, and getting them right decides your hit ratio, your freshness, and your safety.

### What to put on a CDN

Think of content on a spectrum, from "never changes" to "different for every user."

```
Same for everyone, never changes  ←───────────────→  Different per user, changes often
(logo, JS, images)                                   (cart, balance, inbox)
   ▲ cache hard                                         ▲ don't cache on the CDN
```

| Content | Cache it? | How long | Notes |
|---|---|---|---|
| **JS, CSS, fonts** with hashed names (`app.3f9a1c.js`) | **Yes, hard** | 1 year, `immutable` | A new release means a new name, so no purging |
| **Images and icons** | **Yes** | Days to a year | Use versioned names, or purge on change |
| **Video and audio** (HLS or DASH segments) | **Yes** | Long | The biggest bandwidth saver |
| **Downloads** (PDFs, installers, patches) | **Yes** | Long | Good candidates for push or pre-warming |
| **Public HTML pages** (blog, docs, marketing) | **Yes** | Seconds to minutes | Often with stale-while-revalidate |
| **Public API responses** (catalog, product details) | **Often yes** | Seconds to minutes | Use `s-maxage` and a clean cache key |
| **Search results, category lists** (public) | **Maybe** | Short | Many query variations can lower the hit ratio |
| **Personalised pages** (home feed, "my account") | **No** (or per-user keys, with care) | n/a | Risk of leaking one user's data to another |
| **Cart, balance, orders, inbox** | **No** | n/a | Private and fast-changing |
| **POST, PUT, DELETE requests** | **No** | n/a | They change state |
| **Login, OTP, tokens** | **No** | n/a | Sensitive and one-time |

**Rule of thumb:** put on the CDN everything that is **the same for many users** and **safe to be a little old**.

### Cache headers: how you tell the CDN what to do

The origin sends headers, and the CDN (and browsers) obey them.

#### The key Cache-Control directives

| Directive | Meaning |
|---|---|
| `public` | Any cache (CDN, browser, proxy) may store it |
| `private` | **Only the user's browser** may store it. **CDNs must not** (use for personal data) |
| `max-age=N` | Fresh for N seconds (browsers, and CDNs if no `s-maxage`) |
| `s-maxage=N` | Fresh for N seconds **in shared caches (the CDN)**, overriding `max-age` there |
| `no-cache` | May store it, but **must check with the origin before using it** (revalidate) |
| `no-store` | **Don't store it at all** (for sensitive responses) |
| `immutable` | This file will **never change**, so don't even revalidate |
| `stale-while-revalidate=N` | After expiry, serve the old copy for N more seconds while refreshing in the background |
| `stale-if-error=N` | If the origin is failing, serve the old copy for up to N seconds |

**Common mix-up:** `no-cache` does **not** mean "don't cache." It means "cache it, but **always check first**." `no-store` is the one that means "don't keep it."

#### Examples for different content

```
# Hashed JS/CSS/image files: cache forever
Cache-Control: public, max-age=31536000, immutable

# A public product page: browser 1 minute, CDN 5 minutes, then serve old for a while
Cache-Control: public, max-age=60, s-maxage=300,
               stale-while-revalidate=600, stale-if-error=3600

# A user's profile or account page: browser only
Cache-Control: private, max-age=60

# Banking or sensitive data
Cache-Control: no-store
```

#### In Spring (Java)

```
@GetMapping("/products/{id}")
public ResponseEntity<Product> getProduct(@PathVariable long id) {
    Product p = productService.get(id);
    return ResponseEntity.ok()
        .cacheControl(CacheControl.maxAge(60, TimeUnit.SECONDS)
            .sMaxAge(300, TimeUnit.SECONDS)
            .cachePublic())
        .eTag("\"" + p.getVersion() + "\"")
        .body(p);
}
```

#### Validators: ETag and Last-Modified

```
ETag: "v8"                    ← a version tag for this content
Last-Modified: Fri, 09 Oct 2026 10:00:00 GMT
```

When a copy expires, the CDN asks the origin `If-None-Match: "v8"`. If nothing changed, the origin replies **304 Not Modified** (tiny), and the CDN keeps its copy, with **almost no origin cost**.

### The cache key: what makes two requests "the same"

By default the CDN's **cache key** is the **URL** (host, path, and query string). Two requests with the same key share one cached copy.

**Problems that kill the hit ratio (cache fragmentation):**

| Problem | Example | Fix |
|---|---|---|
| **Junk query parameters** | `/shoes?utm_source=email`, `?utm_source=ads` are all different keys | **Ignore or strip** tracking params in the cache key |
| **Parameter order** | `?a=1&b=2` vs `?b=2&a=1` | **Sort** the parameters |
| **Cookies in the key** | Every user has a different cookie, so there is a different copy for every user | **Don't include cookies** for static content, and strip them |
| **Too many** **`Vary`** **values** | `Vary: User-Agent` creates a copy per browser version | Vary only on what truly changes the response (like `Accept-Encoding`, or a normalised device type) |
| **Case differences** | `/Shoes` vs `/shoes` | Normalise URLs |

**The** **`Vary`** **header** tells caches "this response differs depending on this request header." Used carelessly, it **splits the cache into many tiny pieces**. Used correctly, it prevents serving the wrong version (for example, gzip content to a client that can't decode it).

### Invalidation on a CDN

You met the strategies in Concept 6. Here is how they apply to a CDN.

#### 1. Best: versioned URLs (no purging at all)

```
app.3f9a1c.js  →  app.8b27de.js    (new release, new name)
```

The new file is a **new URL**, so no old copy can be served. Old files fade away. **This is the cleanest approach, and works for browsers too.**

#### 2. Purge (invalidate) by URL, tag, or prefix

| Purge type | Example |
|---|---|
| **By URL** | `/images/shoes.jpg` |
| **By prefix or path** | `/products/*` |
| **By tag (surrogate key)** | Everything labelled `product-9` |
| **Purge everything** | A last resort (it empties your whole edge cache and can send a wave of misses to the origin) |

**Surrogate keys (cache tags):** label responses at the origin, then purge by label.

```
Surrogate-Key: product-9 category-7
```

One API call purges every page that mentions product 9. This is the CDN's version of the **group version** idea.

#### 3. TTL (let it expire)

The simplest, and a good safety net. Pick the TTL from the **staleness budget**.

#### 4. Soft purge

Mark the content **stale** instead of deleting it. The CDN keeps serving it **while revalidating**, so users never wait and the origin isn't flooded. Fastly and others support this.

#### What to remember about purging

| Point | Why it matters |
|---|---|
| **It isn't instant everywhere** | A purge can take **seconds to a minute** to reach all edges (many CDNs aim for under 150 ms to a few seconds, but plan for a delay) |
| **It can cost money or have limits** | Some CDNs rate limit or charge for purges |
| **Purging everything is dangerous** | All edges miss at once, so the origin must be able to cope (use the **origin shield**, and purge selectively) |
| **It only clears the CDN** | **Browsers keep their copies** until `max-age` ends, so use short browser TTLs for content that changes |
| **Automate it** | Trigger purges from your deployment or from change events (CDC or webhooks) |

### Dynamic content and the CDN

"Dynamic" doesn't always mean "can't use a CDN."

#### 1. Micro-caching (very short TTLs)

Cache a "dynamic" response for just **1 to 5 seconds**.

```
Cache-Control: public, s-maxage=3, stale-while-revalidate=10
```

**Why it works:** a page that gets 5,000 requests per second hits the origin **once every 3 seconds** instead of 15,000 times, and nobody notices 3 seconds of staleness. A great defence for **news pages, live scores, and trending lists**.

#### 2. Cache the public part, and fetch the private part separately

Instead of one personalised page, split it:

```
Page shell and product info  →  cached on the CDN (same for everyone)
"Hello Ravi", cart count     →  loaded by JavaScript from a private, uncached API
```

The big, shared part is served from the edge, and only a tiny personal call goes to the origin.

#### 3. Edge computing

Run **small pieces of code at the edge** (Cloudflare Workers, Lambda@Edge, CloudFront Functions, Fastly Compute). Uses include:

- Rewriting URLs, redirects, A/B test routing.
- Checking a token before serving cached content.
- Resizing images for the user's device.
- Assembling a page from cached fragments.

#### 4. Dynamic acceleration (even when nothing is cacheable)

Even uncacheable requests are often **faster through a CDN**, because:

- The user connects (TCP and TLS) to a **nearby** edge.
- The CDN keeps **warm, reused connections** to the origin, and uses optimised routes.

So you save several slow round trips, even though the **response itself** still comes from the origin.

### Private content: signed URLs and cookies

Some content should be on a CDN, but **only for the right people** (paid videos, private downloads, a user's invoice PDF).

**Signed URL:** the origin generates a link that **expires** and **can't be tampered with**.

```
https://cdn.shop.com/videos/lesson1.mp4?expires=1760000000&signature=ab12cd...
```

The edge **checks the signature and the expiry** before serving. After the time passes, the link stops working. **Signed cookies** do the same for **many files** at once (a whole video's segments).

Also useful:

- **Hotlink protection:** block other websites from embedding your images and using your bandwidth.
- **Geo restrictions:** allow or block by country (licensing rules).

### Security and reliability benefits

| Feature | What it does |
|---|---|
| **DDoS absorption** | The CDN's huge capacity soaks up attack traffic **before** it reaches you |
| **WAF (web application firewall)** | Blocks common attacks (SQL injection, XSS) at the edge |
| **Bot management and rate limiting** | Stops scrapers and abusive clients early (this also reduces cache penetration) |
| **TLS at the edge** | Free or managed certificates, and modern protocols (HTTP/2 and HTTP/3) |
| **Origin protection** | Hide the origin's address, and only accept traffic **from the CDN** (an allow-list of CDN IPs, a secret header, or a private connection) |
| **Serve stale on error** | If the origin fails, the CDN keeps serving copies (`stale-if-error`) |
| **Multi-CDN** | Use two providers and switch between them if one fails (for very large systems) |

**Important:** if your origin is publicly reachable, attackers can **bypass** the CDN and hit it directly. Lock it down so **only the CDN can talk to it**.

### Common mistakes

| Mistake | What goes wrong |
|---|---|
| **Caching personalised pages on a shared cache** | One user sees **another user's data** (a serious privacy breach). Use `private` or `no-store`, or vary the key correctly |
| **Caching error responses** (500s, 404s) for too long | A brief failure becomes a long outage. Use **short TTLs for errors** |
| **No cache headers at all** | The CDN guesses (or doesn't cache), and your hit ratio is poor |
| **Cookies on static files** | Many CDNs refuse to cache responses that `Set-Cookie`, or fragment the cache |
| **Query strings with random values** | A cache-busting parameter on every request means **no hits** |
| **Same name, new content, long TTL** | Users get the old file for months. Use **hashed names** |
| **Purging everything on every deploy** | Empties the cache, and floods the origin |
| **Forgetting browsers** | You purged the CDN, but browsers hold the old file for a day |
| **Open origin** | Attackers skip the CDN, or your bill grows from direct traffic |

### Measuring a CDN

| Metric | What it tells you | Aim |
|---|---|---|
| **Cache-hit ratio** | How much is served from the edge | **90%+** for static content |
| **Origin offload** | How much traffic and bandwidth never reaches the origin | As high as possible |
| **Latency by region** (p50 and p95) | Real user experience around the world | Low and even |
| **Origin request rate** | Load on your servers | Flat and low, even during spikes |
| **4xx and 5xx rates** | Problems at the edge or origin | Low |
| **Bandwidth and cost** | Your bill | Watch the trend |

**If the hit ratio is low, check:** missing cache headers, cookies and query strings in the cache key, short TTLs, `Vary` values, and lots of one-off, rarely requested URLs.

### An e-commerce example

| Content | CDN approach |
|---|---|
| `app.3f9a1c.js`, CSS, fonts | `public, max-age=31536000, immutable` |
| Product images (`/img/42/v3.jpg`) | Long TTL with a version in the path |
| Product page HTML (public) | `s-maxage=300`, `stale-while-revalidate`, purge by tag `product-42` on change |
| Category listing | `s-maxage=60`, tag `category-7` |
| Home page | Micro-cache for 5 seconds, with personal parts loaded separately |
| `/api/cart`, `/api/account`, `/checkout` | `private` or `no-store`, **never cached at the edge** |
| Invoice PDFs | **Signed URLs** that expire in minutes |
| Promo video | Segments cached long, delivered through the CDN |

### Before/after: how an answer sounds

**Before**

> "We'll cache everything on the CDN."

**After**

> "Static assets carry content hashes, so they're cached for a year with immutable and never need purging. Public product pages use s-maxage with stale-while-revalidate, and a change publishes an event that purges by surrogate key. Personal data like the cart and account stays private or no-store, and the page's personal parts load from a separate uncached API. We strip tracking parameters and cookies from the cache key, use an origin shield, and lock the origin so only the CDN can reach it. Paid downloads use signed URLs, and we watch the hit ratio and origin offload."

### Remember this

- Put on a CDN what is **the same for many users** and **safe to be slightly old**. Keep **personal, sensitive, and state-changing** requests off it.
- **Headers drive everything:** `public`/`private`, `max-age` vs `s-maxage`, `immutable`, `stale-while-revalidate`, `stale-if-error`, and `no-store` (**not** `no-cache`) for "don't keep it."
- **Protect the hit ratio:** clean cache keys, no needless cookies or `Vary`, and stripped tracking parameters.
- **Invalidate with versioned URLs first**, then **tag or URL purges**, and remember **browsers keep their own copies**.
- **Dynamic content** can use **micro-caching**, **split shared and private parts**, **edge compute**, and **dynamic acceleration**.
- **Private files:** signed URLs. **Lock the origin** to the CDN.
- **Never cache personalised responses on a shared cache** without the user in the key.

### Quick self-check

A news site's home page gets **8,000 requests per second** and changes every few seconds, so the team says "it's dynamic, so no CDN." What would you do?

*(Answer: **Micro-cache** it on the CDN with something like `s-maxage=3` plus `stale-while-revalidate`. The origin then handles about one request every few seconds instead of thousands per second, and users only see content that is a few seconds old.)*

### Concept 7 recap: CDN (both parts)

| Part | Key point |
|---|---|
| 1. Basics, push vs pull | A CDN serves copies from edges near users, with an origin shield protecting the origin. Pull is the default, and push (or pre-warming) suits planned launches |
| 2. What to cache, headers, invalidation | Cache shared, safe-to-be-old content. Use cache headers and clean cache keys. Prefer versioned URLs, purge by tag, micro-cache dynamic content, and never cache personal data on shared caches |

## Day 6 Wrap-up

### Day 6 is complete

You've covered all 7 concepts:

1. Where to cache (client, CDN, gateway, application, database)
2. Caching patterns (cache-aside, read-through, write-through, write-back, write-around)
3. Eviction policies (LRU, LFU, TTL)
4. Redis basics (data structures, persistence, scaling)
5. Cache problems (stampede, penetration, avalanche, stale data)
6. Cache invalidation strategies
7. CDN (push vs pull, what to put on it)

### Practice for the rest of today (about 45 min)

- **Add caching to your Day 3 e-commerce design.** For each of these, say what you cache, where (browser, CDN, Redis, local), for how long, and how you invalidate it:
1. Product details and images
2. Category listing pages
3. Product price and stock
4. The shopping cart
5. The order history page
- **Handle a "viral product"** that suddenly gets 100x traffic. Name the problems it can cause (stampede, a hot key, and so on) and your fix for each.
- Write your one-page notes, one line per concept.

### You're done with Day 6 when

You can name three ways a cache can break a system and fix each one.
