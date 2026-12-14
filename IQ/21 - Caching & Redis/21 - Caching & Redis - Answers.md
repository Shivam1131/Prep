# Java Interview Answers

**Category 21: Caching & Redis (35 Questions)**

# Questions

This set has **35 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic questions

**Q1.** What is caching, and how can it reduce response times and database load?

**Q2.** When should you introduce caching, and what data should you avoid caching?

**Q3.** What is the difference between a cache hit and a cache miss?

**Q4.** How does a local in-memory cache differ from a distributed cache?

**Q5.** What is Redis, and how does a Spring Boot application communicate with it?

**Q6.** When would you choose Redis over Caffeine or a `ConcurrentHashMap`?

**Q7.** What is time-to-live (TTL), and how would you choose an appropriate expiration period?

**Q8.** How does expiration differ from eviction and explicit invalidation?

**Q9.** How do least recently used (LRU) and least frequently used (LFU) eviction policies differ?

**Q10.** Does Redis automatically reflect changes made to a database? How are cached values kept current?

## Intermediate questions

**Q11.** How do cache-aside, write-through, and write-behind strategies work, and what are their trade-offs?

**Q12.** How would you integrate Redis caching into a Spring Boot application, including connection settings and cache configuration?

**Q13.** What are the differences between `@Cacheable`, `@CachePut`, and `@CacheEvict`?

**Q14.** How would you design cache keys to distinguish method arguments, users, and tenants correctly?

**Q15.** Why might `@Cacheable` fail to intercept a method call made from within the same class?

**Q16.** A method annotated with `@Cacheable` executes on every request. What would you investigate?

**Q17.** How would you choose between updating a cached value and evicting it after a database change?

**Q18.** How would you implement a bounded, thread-safe in-memory cache with expiration?

**Q19.** How would you implement an LRU cache with constant-time lookup and eviction while supporting concurrent access?

**Q20.** What is cache penetration, and how would you handle repeated requests for nonexistent records?

**Q21.** What is a cache stampede, and how does it differ from an ordinary cache miss?

**Q22.** What happens when many cache entries expire simultaneously, and how would you reduce the resulting load?

**Q23.** Which metrics would you monitor to determine whether caching is improving application performance?

## Advanced and scenario-based questions

**Q24.** A database update succeeds, but users immediately receive an older cached value. Where could the consistency problem originate?

**Q25.** A reader loads an old database value while another request updates the database and invalidates the cache. How would you prevent the reader from repopulating stale data?

**Q26.** How would you coordinate cache invalidation across multiple application instances and microservices?

**Q27.** How would you design caching and invalidation across multiple regions with different latency and consistency requirements?

**Q28.** A frequently accessed key expires during peak traffic. How would you prevent thousands of requests from rebuilding it simultaneously?

**Q29.** One Redis key receives disproportionately high traffic. How would you identify and mitigate the hot-key problem?

**Q30.** Redis becomes unavailable. How should the application respond without overwhelming the database?

**Q31.** Redis recovers with an empty cache after an outage. How would you rebuild the cache while controlling database load?

**Q32.** Redis is serving requests successfully, but database utilization remains at 100%. What would you investigate?

**Q33.** Introducing caching makes an application slower. What costs or configuration problems could explain this?

**Q34.** An in-memory cache grows continuously and eventually causes an `OutOfMemoryError`. How would you diagnose and correct the design?

**Q35.** A write-behind cache accepts an update, but persistence to the database fails. How would you handle retries, recovery, and the risk of data loss?

---

# Part 1: Basic Questions

Versions used in this file: **Spring Boot 3.5 / 4.0** with **Spring Data Redis** (Lettuce is the default client), **Redis 7.x / 8.x** (Valkey, the open-source Redis fork, behaves the same for everything shown), **Caffeine 3.x** and **PostgreSQL 17**. Running example: an e-commerce platform caching product details, prices, user sessions and category pages.

## Q1. What is caching, and how can it reduce response times and database load?

### Meaning

A **cache** is a fast storage layer that keeps a **copy** of data that is expensive to compute or fetch, so later requests can be answered from the copy instead of the original source.

```text
Without cache:  request -> service -> PostgreSQL (5-20 ms, query + network)   every time
With cache:     request -> service -> Redis (0.3-1 ms)     -> hit: return
                                                           -> miss: DB, then store in Redis
                or      -> service -> in-process Caffeine (~100 ns) -> hit: return
```

### How it helps

| Benefit | Example |
|---|---|
| **Lower latency** | Product page: DB query 15 ms → Redis 0.5 ms → local cache 0.0001 ms |
| **Less database load** | 95% hit rate means the DB sees only 5% of read traffic: 20,000 reads/s become 1,000 |
| **Higher throughput** | The same DB supports far more users |
| **Protection of slow/expensive dependencies** | Cache results of a third-party exchange-rate API that charges per call |
| **Cheaper computation** | Cache rendered category pages or aggregated dashboards instead of recomputing |
| **Resilience** | Stale cached data can be served briefly when the source is down (if acceptable) |

### Where caches live

Browser and HTTP caches (`Cache-Control`, ETags), CDN, API gateway, **application in-process cache** (Caffeine), **distributed cache** (Redis), database buffer pool, OS page cache, CPU caches. A request can be served by the first layer that has the data.

### The cost

Every cache introduces **staleness** (the copy can be older than the source), memory cost, extra code paths and failure modes (Q24–Q35). Caching is a trade of freshness for speed.

## Q2. When should you introduce caching, and what data should you avoid caching?

### Introduce caching when

- **Measurements** show a real problem: high read latency, DB CPU saturation, expensive repeated computations, rate-limited external APIs.
- Data is **read much more often than written** (read/write ratio 10:1 or higher).
- Requests are **repetitive**: many users ask for the same keys (popular products, configuration, reference data). Access follows a skewed (Zipf-like) distribution.
- Some **staleness is acceptable** for that data, for a known period.
- Cheaper fixes have been considered first: missing indexes, N+1 queries, bad query plans, oversized payloads.

### Good candidates

Product details, category trees, price lists (with care), configuration and feature flags, country/currency reference data, user profiles, permission sets, rendered fragments, results of expensive aggregations, external API responses, session data.

### Avoid caching (or be very careful)

| Data | Why |
|---|---|
| **Highly volatile data** (live stock counts in a flash sale, account balances used for decisions) | Changes faster than the cache can stay correct; stale values cause wrong decisions |
| **Data requiring strong consistency** for writes (payment state, seat availability at booking time) | Read from the source of truth for decisions; cache only for display |
| **Rarely re-read data** (one-off reports, unique search queries) | Low hit rate: costs memory and adds a hop without benefit |
| **Very large objects** | Large values slow Redis (single-threaded command execution) and the network; serialization costs |
| **Sensitive data** (passwords, full card numbers, secrets) | Security exposure, compliance scope (PCI DSS); if needed, encrypt and restrict |
| **Per-user data with no reuse** | Each entry used once |
| **Data that's cheap to fetch** | Simple primary-key lookups on a well-indexed, lightly loaded DB may not need a cache |

### Rule

Cache to solve a measured problem, decide the acceptable staleness per data type, and keep the source of truth authoritative.

## Q3. What is the difference between a cache hit and a cache miss?

| | **Cache hit** | **Cache miss** |
|---|---|---|
| Meaning | Requested key **found** in the cache (and not expired) | Key **not found** (never cached, expired, evicted, or invalidated) |
| Result | Value returned from the cache | Value loaded from the source (DB/API), usually then stored in the cache |
| Latency | Low | Cache lookup **plus** source fetch (slower than without a cache) |
| Source load | None | One source request |

### Hit ratio

```text
hit ratio = hits / (hits + misses)

10,000 requests, 9,200 hits -> 92% hit ratio -> DB receives 800 requests instead of 10,000
average latency = 0.92 x 1 ms + 0.08 x (1 ms + 15 ms) = 2.2 ms
```

### Kinds of misses

| Miss type | Cause | Fix |
|---|---|---|
| **Cold / compulsory** | First access, or after a restart | Warm-up for critical keys (Q31) |
| **Capacity** | Evicted because the cache is full | More memory, better eviction policy, smaller values |
| **Expiry** | TTL elapsed | Longer TTL, refresh-ahead |
| **Invalidation** | Evicted after a data change | Expected; update instead of evict if appropriate (Q17) |
| **Non-existent key** | The record doesn't exist (every lookup misses) | Cache negative results, Bloom filter (Q20) |

## Q4. How does a local in-memory cache differ from a distributed cache?

| | **Local (in-process) cache** (Caffeine, Ehcache, `ConcurrentHashMap`) | **Distributed cache** (Redis, Valkey, Memcached, Hazelcast) |
|---|---|---|
| Location | Inside each application instance's JVM heap | Separate server(s) shared by all instances |
| Latency | Nanoseconds to microseconds (no network, no serialization) | ~0.2–1 ms (network round trip + serialization) |
| Consistency across instances | Each instance has **its own copy**; instances can disagree | **One shared copy**: all instances see the same value |
| Capacity | Limited by heap; affects GC | Large (GBs to TBs with clustering) |
| Survives app restart/deploy | No (cold after every deploy) | Yes |
| Invalidation | Must be broadcast to every instance (Q26) | One delete affects everyone |
| Failure modes | GC pressure, OOM | Network failures, Redis outage, extra infrastructure |
| Extra features | Simple | Data structures, atomic operations, pub/sub, locks, rate limiting, sessions |
| Cost | Free (memory per instance) | Servers to run or a managed service |

### Two-level (near) cache

Combine them: **L1 Caffeine** (small, short TTL, e.g. 10–30 s) in front of **L2 Redis** (larger, longer TTL), with invalidation messages to clear L1 across instances. Hot keys are served locally (protecting Redis from hot-key load), and most other reads still avoid the DB.

```text
request -> L1 Caffeine (hit 70%) -> L2 Redis (hit 25%) -> DB (5%)
```

## Q5. What is Redis, and how does a Spring Boot application communicate with it?

### Meaning

**Redis** is an **in-memory data structure store** used as a cache, database, message broker and coordination tool. Data lives in RAM (optionally persisted with RDB snapshots and/or AOF logs), and commands execute on a single main thread, which makes each command **atomic**.

### Data structures and common uses

| Structure | Example use |
|---|---|
| String | Cached JSON objects, counters (`INCR`), distributed locks (`SET NX PX`) |
| Hash | Object fields (`HSET product:42 price 19.99 stock 5`) |
| List | Queues, recent items |
| Set | Unique visitors, tags |
| Sorted set | Leaderboards, rate-limit windows, scheduling by score |
| Stream | Event log with consumer groups |
| Bitmap / HyperLogLog | Daily active users, unique counts |
| Geo | Nearby stores |
| JSON / Search (Redis Stack, built into Redis 8) | Document storage and secondary indexing |

Other features: TTL per key, pub/sub, Lua scripting and functions, transactions (`MULTI/EXEC`), replication, Sentinel (failover), Redis Cluster (sharding over 16,384 hash slots).

### How Spring Boot talks to Redis

```text
Spring Boot app
  @Cacheable / RedisTemplate / StringRedisTemplate / Spring Session / repositories
        |
  Spring Data Redis (RedisConnectionFactory, serializers)
        |
  Lettuce client (default; Netty-based, thread-safe, one shared connection, async/reactive)
  or Jedis (connection pool, blocking)
        |
  RESP protocol over TCP (TLS optional), port 6379
        v
  Redis (standalone / Sentinel / Cluster / managed: ElastiCache, Azure Cache, Memorystore)
```

Add `spring-boot-starter-data-redis`; configure `spring.data.redis.*`:

```yaml
spring:
  data:
    redis:
      host: redis.internal
      port: 6379
      password: ${REDIS_PASSWORD}
      ssl:
        enabled: true
      timeout: 500ms            # command timeout
      connect-timeout: 1s
```

```java
@Service
class ProductViewCounter {
    private final StringRedisTemplate redis;
    ProductViewCounter(StringRedisTemplate redis) { this.redis = redis; }

    long increment(long productId) {
        return redis.opsForValue().increment("views:product:" + productId);
    }
}
```

## Q6. When would you choose Redis over Caffeine or a `ConcurrentHashMap`?

| Need | Best fit |
|---|---|
| Simple, small, never-changing lookup table loaded at startup | `ConcurrentHashMap` (or an immutable `Map`) |
| In-process cache with **size limits, TTL, eviction, statistics, async refresh** | **Caffeine** |
| **Shared** cache across many instances; data must be consistent between them | **Redis** |
| Cache must **survive restarts/deployments** | Redis |
| Cache larger than a JVM heap can comfortably hold | Redis |
| **Atomic shared operations**: counters, rate limits, locks, leaderboards, sessions | Redis |
| Lowest possible latency for hot keys, data can differ briefly between instances | Caffeine (optionally as L1 in front of Redis) |
| No extra infrastructure allowed | Caffeine |

### Why not `ConcurrentHashMap` as a general cache

It has **no size limit, no expiration, no eviction**: it grows until `OutOfMemoryError` (Q34), and it has no statistics. Use it only for bounded, known key sets.

### Why not Redis for everything

Every lookup costs a network round trip and serialization; Redis is another system to operate and secure, and its outage becomes your problem (Q30). For per-instance hot data (config, reference data), Caffeine is faster and simpler.

### Typical combination

Caffeine for reference data and hot keys (seconds to minutes TTL); Redis for shared, larger or cross-instance data (sessions, product details, rate limits).

## Q7. What is time-to-live (TTL), and how would you choose an appropriate expiration period?

### Meaning

**TTL** is how long a cache entry stays valid after it's written (or, with expire-after-access, after it was last read). When it expires, the next read misses and reloads from the source.

```text
SET product:42 "{...}" EX 600     -> expires 10 minutes after writing
Caffeine: expireAfterWrite(Duration.ofMinutes(10))
```

### How to choose

| Factor | Effect on TTL |
|---|---|
| **Acceptable staleness** (business decision) | The upper bound: "prices may be up to 1 min old on listing pages" → TTL ≤ 60 s |
| **Change frequency** | Rarely changing (country list) → hours/days; often changing → seconds |
| **Is there explicit invalidation?** | With reliable invalidation on change, TTL can be long (safety net only); without it, TTL defines freshness |
| **Cost of a miss** | Expensive recomputation → longer TTL or refresh-ahead |
| **Hit ratio vs memory** | Longer TTL → higher hit ratio but more memory |
| **Access pattern** | Session-like data → expire-after-access (sliding) |
| **Stampede risk** | Add **jitter** so many keys don't expire together (Q22) |

### Examples

| Data | TTL |
|---|---|
| Country/currency reference data | 24 h + invalidation on admin change |
| Product description | 1 h + evict on update |
| Price on listing page | 1–5 min (re-checked at checkout from the DB) |
| Stock indicator "in stock / low" | 10–30 s |
| Exchange rate from API | Provider's update frequency (e.g. 60 s) |
| Negative cache ("product not found") | 30–60 s (short) |
| User permissions | 1–5 min, evicted on role change |

### Always set a TTL

Even with event-driven invalidation, a TTL limits the damage of missed invalidations and bounds memory use.

## Q8. How does expiration differ from eviction and explicit invalidation?

| | **Expiration** | **Eviction** | **Explicit invalidation** |
|---|---|---|---|
| Trigger | **Time**: the entry's TTL elapsed | **Memory pressure**: the cache is full (size or `maxmemory` limit) | **Data change**: application deletes/updates the entry |
| Who decides | Cache, based on the TTL set at write | Cache's eviction policy (LRU, LFU, random, TTL-based) | Your code (`@CacheEvict`, `DEL`, event listener) |
| Entry still valid? | Considered stale by policy | Might still be perfectly valid, removed only for space | No longer correct (source changed) |
| Purpose | Bound staleness, free memory over time | Keep the cache within its limits | Keep the cache consistent with the source |
| Predictability | Predictable (time-based) | Depends on load and policy | Depends on your code catching every change |

### How Redis implements them

- **Expiration**: lazy (checked on access) plus active (a background cycle samples keys with TTLs and deletes expired ones). Expired keys may occupy memory briefly.
- **Eviction**: when `maxmemory` is reached, `maxmemory-policy` decides: `noeviction` (default: writes fail with OOM errors), `allkeys-lru`, `allkeys-lfu`, `volatile-lru`, `volatile-lfu`, `allkeys-random`, `volatile-random`, `volatile-ttl`. For a pure cache use `allkeys-lru` or `allkeys-lfu`.
- **Invalidation**: `DEL`/`UNLINK` (non-blocking delete) from application code, triggered by writes or change events.

### In Caffeine

`expireAfterWrite` / `expireAfterAccess` / custom `Expiry` (expiration); `maximumSize` / `maximumWeight` with the W-TinyLFU policy (eviction); `invalidate(key)` / `invalidateAll()` (invalidation). A `RemovalListener` reports the `RemovalCause` (`EXPIRED`, `SIZE`, `EXPLICIT`, `REPLACED`), which helps diagnose hit-ratio problems.

## Q9. How do least recently used (LRU) and least frequently used (LFU) eviction policies differ?

| | **LRU** | **LFU** |
|---|---|---|
| Evicts | The entry **not accessed for the longest time** | The entry **accessed the fewest times** |
| Tracks | Recency (last access time/order) | Frequency (access counters, often decayed over time) |
| Good at | Workloads where recently used items are likely reused soon (sessions, recent orders) | Workloads with **stable popular items** (top products, reference data) |
| Weakness | **Scan pollution**: one pass over many cold keys (a batch job, a crawler) pushes out genuinely hot keys | **Old popularity sticks**: items popular yesterday stay; new items struggle to get in (mitigated by counter decay) |

### Example

```text
Cache capacity 3. Access sequence: A A A A B C D
LRU: when D arrives, evict A (least recently used) -> {B, C, D}
     even though A was the hottest key
LFU: when D arrives, evict B or C (count 1) -> {A, C, D} or {A, B, D}
```

### In practice

- **Redis** uses approximated algorithms: it samples `maxmemory-samples` keys (default 5) and evicts the best candidate. Redis LFU uses a logarithmic 8-bit counter with decay (`lfu-log-factor`, `lfu-decay-time`).
- **Caffeine** uses **W-TinyLFU**: a small LRU "window" admits new entries, a frequency sketch decides whether a candidate is more valuable than the main region's victim. It combines recency and frequency and resists scans: typically a higher hit ratio than pure LRU or LFU.
- Choose by workload: measure the hit ratio with each policy on real traffic if the cache is important.

## Q10. Does Redis automatically reflect changes made to a database? How are cached values kept current?

**No.** Redis and the database are independent systems. If you update a row in PostgreSQL, the cached copy in Redis stays exactly as it was until it expires, is evicted, or your system updates/deletes it.

### Ways to keep cached values current

| Approach | How | Notes |
|---|---|---|
| **TTL only** | Entries expire; next read reloads | Simple; staleness up to the TTL |
| **Invalidate on write (application)** | After the DB transaction commits, `DEL` the key (`@CacheEvict`) | Most common; must cover **every** write path (admin tools, batch jobs, other services) |
| **Update on write** | Write the new value into the cache after commit (`@CachePut`) | Risk of races between concurrent writers (Q17) |
| **Change events (CDC)** | Debezium reads the DB's WAL/binlog → Kafka → a cache-updater service deletes/updates keys | Catches all writes, including those from other apps or SQL scripts; eventually consistent (seconds) |
| **Domain events** | The owning service publishes `ProductUpdated`; consumers evict their caches | Works across services (Q26) |
| **Write-through** | All writes go through a layer that updates DB and cache together (Q11) | Centralised write path required |
| **Versioned keys** | Key includes a version (`product:42:v17`); readers fetch the current version number cheaply | Old versions simply expire; avoids races |

### Important detail: invalidate after commit

Evicting **inside** the transaction (before commit) lets another reader reload the **old** value from the DB before the commit becomes visible. Evict **after commit** (`@TransactionalEventListener(phase = AFTER_COMMIT)`, or Spring's cache manager wrapped in `TransactionAwareCacheManagerProxy`, which defers puts/evicts until after commit).

# Part 2: Intermediate Questions

## Q11. How do cache-aside, write-through, and write-behind strategies work, and what are their trade-offs?

### Cache-aside (lazy loading)

```text
Read:   app -> cache  -> hit: return
                      -> miss: app reads DB -> app writes cache -> return
Write:  app -> DB (commit) -> app deletes (or updates) the cache key
```

The application manages the cache; the cache knows nothing about the DB. This is what `@Cacheable` + `@CacheEvict` implement.

### Read-through

Like cache-aside, but the **cache itself** loads from the source on a miss (Caffeine `LoadingCache`, some cache providers with loaders). The application only talks to the cache.

### Write-through

```text
Write:  app -> cache layer -> writes DB synchronously -> updates cache -> ack
Read:   app -> cache (always warm for written data)
```

### Write-behind (write-back)

```text
Write:  app -> cache (ack immediately) -> queue -> asynchronously batched writes to DB
```

### Comparison

| | Cache-aside | Write-through | Write-behind |
|---|---|---|---|
| Write latency | DB latency | DB + cache latency | **Cache latency only** (fast) |
| Read after write | Miss, then reload (or put) | Hit, fresh | Hit, fresh |
| Consistency | Stale window between DB commit and eviction; race risks (Q25) | Good if all writes go through the layer | DB lags behind the cache |
| Durability | DB is always the source of truth | DB is always updated | **Risk of data loss** if the cache fails before flushing (Q35) |
| Cache contents | Only data that was read (efficient) | Everything written, even if never read | Everything written |
| Cache failure | Reads go to the DB (degraded) | Writes may fail | Writes may be lost |
| Complexity | Low | Medium | High (queues, retries, ordering, recovery) |
| Typical use | **Default for most applications** | Write-then-read-soon data, profiles | High write rates where some lag is OK: counters, view counts, metrics, gaming scores |

### Refresh-ahead

Entries are refreshed **before** they expire when they're still being read (Caffeine `refreshAfterWrite`): hot keys never miss, with reloads in the background.

## Q12. How would you integrate Redis caching into a Spring Boot application, including connection settings and cache configuration?

### Dependencies

`spring-boot-starter-data-redis`, `spring-boot-starter-cache` (or just `spring-context` caching), and `commons-pool2` if you enable Lettuce pooling.

### Configuration

```yaml
spring:
  data:
    redis:
      host: redis.internal
      port: 6379
      username: app
      password: ${REDIS_PASSWORD}
      ssl:
        enabled: true
      timeout: 300ms                 # command timeout: fail fast, don't hang requests
      connect-timeout: 1s
      lettuce:
        pool:                        # optional; Lettuce shares one connection by default
          enabled: true
          max-active: 16
          max-idle: 8
          min-idle: 2
        # cluster.refresh.adaptive: true   for Redis Cluster topology changes
  cache:
    type: redis
    redis:
      time-to-live: 10m              # default TTL for all caches
      cache-null-values: false
      key-prefix: "shop:v1:"
      use-key-prefix: true
```

### Per-cache settings and JSON serialization

```java
@Configuration
@EnableCaching
class CacheConfig {

    @Bean
    RedisCacheManagerBuilderCustomizer cacheCustomizer(ObjectMapper mapper) {
        var json = new GenericJackson2JsonRedisSerializer(mapper.copy()
                .activateDefaultTyping(mapper.getPolymorphicTypeValidator(),
                        ObjectMapper.DefaultTyping.NON_FINAL));
        var base = RedisCacheConfiguration.defaultCacheConfig()
                .serializeValuesWith(
                        RedisSerializationContext.SerializationPair.fromSerializer(json))
                .disableCachingNullValues()
                .prefixCacheNameWith("shop:v1:");
        return builder -> builder
                .cacheDefaults(base.entryTtl(Duration.ofMinutes(10)))
                .withCacheConfiguration("products", base.entryTtl(Duration.ofHours(1)))
                .withCacheConfiguration("prices", base.entryTtl(Duration.ofMinutes(2)))
                .transactionAware();  // puts/evicts happen after the DB transaction commits
    }
}
```

Simpler and safer than default typing: a **typed serializer per cache** (`Jackson2JsonRedisSerializer<ProductDto>`), so the stored JSON has no class names. (With Jackson 3 in Spring Boot 4, Spring Data Redis 4 provides Jackson 3 based serializers; the idea is the same.) Avoid the default JDK serialization: it's verbose, brittle across class changes and a security risk.

### Using it

```java
@Service
class ProductService {

    @Cacheable(cacheNames = "products", key = "#id")
    public ProductDto getProduct(long id) {
        return mapper.toDto(productRepository.findById(id).orElseThrow());
    }

    @Transactional
    @CacheEvict(cacheNames = "products", key = "#cmd.id()")
    public void update(UpdateProduct cmd) { ... }
}
```

### Production checklist

- Command **timeouts** short (100–500 ms); a slow Redis must not block request threads.
- Handle Redis failures gracefully: a custom `CacheErrorHandler` that logs and treats errors as misses (Q30).
- Cache DTOs, **not JPA entities** (lazy proxies, sessions, huge graphs).
- Key prefix with a **version** (`shop:v1:`) so incompatible DTO changes can switch to `v2` without deserialization errors.
- Monitoring: `cache.gets{result=hit|miss}` metrics (enable `enableStatistics()` on the builder), Redis `INFO` stats.
- Topology: Sentinel (`spring.data.redis.sentinel.*`) or Cluster (`spring.data.redis.cluster.nodes`) for HA.

## Q13. What are the differences between `@Cacheable`, `@CachePut`, and `@CacheEvict`?

| Annotation | Method executes? | Effect on cache | Typical use |
|---|---|---|---|
| **`@Cacheable`** | **Only on a miss** | On a hit returns the cached value; on a miss runs the method and stores the result | Read methods: `getProduct(id)` |
| **`@CachePut`** | **Always** | Stores the method's return value under the key (replaces) | Update methods returning the new state: `updateProduct(cmd)` |
| **`@CacheEvict`** | **Always** | Removes the key (or all entries with `allEntries = true`); `beforeInvocation = true` evicts even if the method throws | Delete/update methods |
| `@Caching` | — | Combines several of the above | Update that evicts a list cache and puts the item |

```java
@Cacheable(cacheNames = "products", key = "#id", unless = "#result == null")
public ProductDto find(long id) { ... }

@CachePut(cacheNames = "products", key = "#result.id()")
public ProductDto update(UpdateProduct cmd) { ... }

@Caching(evict = {
        @CacheEvict(cacheNames = "products", key = "#id"),
        @CacheEvict(cacheNames = "categoryPages", allEntries = true) })
public void delete(long id) { ... }
```

### Useful attributes

- `key` / `keyGenerator`: SpEL for the key (`#id`, `#p0`, `#root.methodName`).
- `condition`: evaluated **before** the call; decides whether caching applies (`condition = "#id > 0"`).
- `unless`: evaluated **after** the call on `#result`; vetoes storing (`unless = "#result == null"`).
- `sync = true` (`@Cacheable` only): only one thread per key **in this JVM** computes the value on a miss; others wait (stampede protection within one instance) (Q21).
- `cacheManager` / `cacheResolver`: choose which cache backend.

### Pitfall

Don't put `@Cacheable` and `@CachePut` on the same method (one would skip the call, the other always calls). Also remember `allEntries = true` on Redis removes keys with `SCAN` + `DEL` (or `KEYS` with older strategies): configure `BatchStrategies.scan(1000)` to avoid blocking Redis on big caches.

## Q14. How would you design cache keys to distinguish method arguments, users, and tenants correctly?

### Principles

1. The key must include **every input that changes the result**: method arguments, the user (if results are user-specific), tenant, locale, currency, API version, feature flags/variants.
2. The key must **not** include things that don't change the result (request IDs, timestamps), or the hit rate collapses.
3. Keys should be **readable, namespaced and versioned** for debugging and safe schema changes.

### Format

```text
<app>:<version>:<cache>:<tenant>:<entity>:<id>[:<qualifiers>]

shop:v2:product:t-acme:42:en-GB:EUR
shop:v2:permissions:t-acme:user-981
shop:v2:search:t-acme:sha256(normalized query + filters + page)
```

### Spring examples

```java
@Cacheable(cacheNames = "prices",
           key = "T(com.shop.tenant.TenantContext).current()"
                 + " + ':' + #productId + ':' + #currency")
public Price price(long productId, String currency) { ... }

@Cacheable(cacheNames = "dashboard", key = "#root.target.userKey() + ':' + #period")
public Dashboard dashboard(Period period) { ... }
```

Or a custom `KeyGenerator` bean that always prefixes the tenant and the current user where relevant, so developers can't forget it:

```java
@Component("tenantKeyGenerator")
class TenantKeyGenerator implements KeyGenerator {
    public Object generate(Object target, Method method, Object... params) {
        return TenantContext.current() + ":" + method.getName() + ":"
                + Arrays.stream(params).map(String::valueOf)
                        .collect(Collectors.joining(":"));
    }
}
```

### Pitfalls

| Pitfall | Consequence |
|---|---|
| Missing tenant/user in the key | **Data leaks**: user A sees user B's cached data (a security incident) |
| Default `SimpleKeyGenerator` with object arguments lacking proper `equals`/`hashCode`/`toString` | Every call is a miss, or different arguments collide |
| Unnormalized inputs (`"Shoes "` vs `"shoes"`, unordered filter lists) | Poor hit rate |
| Very long keys (whole JSON queries) | Memory waste; hash them (SHA-256) but keep a readable prefix |
| Keys containing personal data (emails) | Privacy issues in logs/monitoring; use IDs or hashes |
| No version segment | Deploying a changed DTO causes deserialization errors on old entries |

## Q15. Why might `@Cacheable` fail to intercept a method call made from within the same class?

### Cause: proxy-based AOP

Spring caching (like `@Transactional`) works through a **proxy** around the bean. Calls from **other beans** go through the proxy, which checks the cache. A call from inside the same object (`this.getProduct(id)`) goes directly to the target method, **bypassing the proxy**, so no caching happens.

```java
@Service
class ProductService {
    public ProductPage page(List<Long> ids) {
        return new ProductPage(ids.stream().map(this::getProduct).toList()); // no caching!
    }

    @Cacheable("products")
    public ProductDto getProduct(long id) { ... }
}
```

```text
Controller -> [proxy: cache check] -> ProductService.page()
           -> this.getProduct()   (direct call, no proxy, no cache)
```

### Fixes

| Fix | Notes |
|---|---|
| **Move the cached method to another bean** (`ProductCache`/`ProductReader`) | Cleanest; recommended |
| Inject the bean's own proxy (`@Lazy @Autowired ProductService self;` then `self.getProduct(id)`) | Works; slightly awkward |
| Use the `CacheManager` / `Cache` API directly | Explicit control |
| AspectJ mode (`@EnableCaching(mode = AdviceMode.ASPECTJ)`) with weaving | Intercepts self-calls; build/agent complexity |

### Other proxy-related reasons for no interception

- The method is **private** or **final** (CGLIB can't override it); since Spring 6, protected and package-private methods on CGLIB proxies are intercepted, but private/final never are.
- The class isn't a Spring bean (created with `new`).
- `@EnableCaching` is missing (Spring Boot auto-configures the cache manager, but caching annotations need `@EnableCaching`).

## Q16. A method annotated with `@Cacheable` executes on every request. What would you investigate?

### Checklist

| Check | What to look for |
|---|---|
| **Caching enabled?** | `@EnableCaching` present; a `CacheManager` bean exists (`/actuator/caches` lists caches) |
| **Proxy bypassed?** | Self-invocation, private/final method, object not a Spring bean (Q15) |
| **Key changes every call** | Arguments include a timestamp, request object, or a type without `equals/hashCode` (default key uses them); log the generated key (`logging.level.org.springframework.cache=TRACE`) |
| **`condition`/`unless` prevents storing** | `unless = "#result == null"` with null results; `condition` false |
| **Value not storable** | Serialization error on put (non-serializable type, Jackson failure) swallowed by a `CacheErrorHandler` that only logs; check logs |
| **TTL extremely short or zero** | Misconfigured `time-to-live` (e.g. `10` interpreted as 10 ms) |
| **Eviction immediately after put** | Small `maximumSize`, Redis `maxmemory` reached with eviction, or another method evicting `allEntries` frequently |
| **Different cache managers/instances** | Local cache per instance with round-robin load balancing (each instance misses once); "NoOp" cache manager in a profile (`spring.cache.type=none`) |
| **Redis unavailable** | Error handler turns every failure into a miss; check connection errors |
| **Transaction-aware cache** | Puts deferred until commit; if the transaction rolls back, nothing is cached |
| **Return type** | Wrapping types (`Optional` is unwrapped; `ResponseEntity` may not serialize); async types (`CompletableFuture`, `Mono`) need a cache manager supporting async caching (Spring 6.1+ with Caffeine async or Redis) |

### Verify

Enable cache statistics and check `cache.gets{result=miss}` vs `hit`, inspect keys in Redis (`SCAN 0 MATCH shop:v1:products:* COUNT 100`), and write an integration test that calls the method twice and asserts the repository was called once.

## Q17. How would you choose between updating a cached value and evicting it after a database change?

### Evict (delete) after the change

```text
UPDATE product SET price = 21.99 WHERE id = 42;  COMMIT;
DEL shop:v1:product:42           -> next reader reloads from DB
```

### Update (put) after the change

```text
UPDATE ...; COMMIT;
SET shop:v1:product:42 <new DTO>  -> cache immediately holds the new value
```

| Criterion | **Evict** | **Update** |
|---|---|---|
| Correctness under concurrent writers | Safer: whatever happens, the next read loads the committed DB state | Risky: two writers can put values in the wrong order (W1 commits v1, W2 commits v2, W2 puts v2, **W1 puts v1** → stale until TTL) |
| Cost of computing the cached value | Recomputed on next read (fine if cheap) | Write path must build the full cached representation |
| Read-after-write latency | One miss after each change | No miss |
| Stampede risk on hot keys | Eviction of a very hot key can cause a burst of reloads (use locking/refresh) | None |
| Cached value composed of several tables | Simple: evict all affected keys | Hard: write path must know how to rebuild each affected view |
| Frequently written, rarely read data | Good: no wasted work | Wasteful: computing values nobody reads |

### Rule of thumb

- **Default: evict after commit.** Simple and robust.
- **Update** when the write path already has the complete new value, writes for a key are **serialized** (single writer, or a version check), and the key is hot enough that a miss is costly.
- If updating, guard against out-of-order puts with **versions**: store `{version: 17, data: ...}` and only overwrite if the new version is higher (a Lua script compares atomically).

```lua
-- KEYS[1] = cache key; ARGV[1] = new version; ARGV[2] = payload; ARGV[3] = ttl seconds
local cur = redis.call('HGET', KEYS[1], 'v')
if (not cur) or tonumber(ARGV[1]) > tonumber(cur) then
  redis.call('HSET', KEYS[1], 'v', ARGV[1], 'd', ARGV[2])
  redis.call('EXPIRE', KEYS[1], ARGV[3])
  return 1
end
return 0
```

## Q18. How would you implement a bounded, thread-safe in-memory cache with expiration?

### Use a library in production: Caffeine

```java
LoadingCache<Long, ProductDto> products = Caffeine.newBuilder()
        .maximumSize(10_000)                          // bounded: W-TinyLFU eviction
        .expireAfterWrite(Duration.ofMinutes(10))      // expiration
        .refreshAfterWrite(Duration.ofMinutes(2))      // refresh hot entries in background
        .recordStats()                                 // hit/miss/eviction statistics
        .build(id -> productRepository.loadDto(id));   // loader: one load per key at a time

ProductDto p = products.get(42L);
```

With Spring: `spring.cache.type=caffeine`, `spring.cache.caffeine.spec=maximumSize=10000,expireAfterWrite=10m,recordStats`.

### Writing one yourself (interview exercise)

**Approach**

1. Store entries in a `ConcurrentHashMap<K, Entry<V>>` where `Entry` holds the value and its expiry time.
2. On `get`, return the value if not expired; otherwise treat it as a miss and reload it (lazy expiration).
3. Use `computeIfAbsent`-style loading so concurrent misses for the same key load only once.
4. Bound the size: when over capacity, evict one entry. For simplicity this version evicts the entry closest to expiry (the oldest written); Q19 shows a true LRU.
5. A scheduled cleaner removes expired entries periodically so unused entries don't stay forever.

```java
public final class TtlCache<K, V> {
    private record Entry<V>(V value, long expiresAtNanos) {
        boolean expired(long now) { return now - expiresAtNanos >= 0; }
    }

    private final ConcurrentHashMap<K, Entry<V>> map = new ConcurrentHashMap<>();
    private final long ttlNanos;
    private final int maxSize;
    private final ScheduledExecutorService cleaner =
            Executors.newSingleThreadScheduledExecutor(Thread.ofVirtual().factory());

    public TtlCache(Duration ttl, int maxSize) {
        this.ttlNanos = ttl.toNanos();
        this.maxSize = maxSize;
        cleaner.scheduleAtFixedRate(this::removeExpired, 1, 1, TimeUnit.SECONDS);
    }

    public V get(K key, Function<K, V> loader) {
        long now = System.nanoTime();
        Entry<V> e = map.compute(key, (k, old) ->
                (old == null || old.expired(now))
                        // one loader per key
                        ? new Entry<>(loader.apply(k), now + ttlNanos)
                        : old);
        if (map.size() > maxSize) evictOne();
        return e.value();
    }

    public void invalidate(K key) { map.remove(key); }

    private void removeExpired() {
        long now = System.nanoTime();
        map.entrySet().removeIf(en -> en.getValue().expired(now));
    }

    private void evictOne() {                     // evict the entry closest to expiry
        map.entrySet().stream()
                .min(Comparator.comparingLong(en -> en.getValue().expiresAtNanos()))
                .ifPresent(en -> map.remove(en.getKey(), en.getValue()));
    }

    public void close() { cleaner.shutdownNow(); }
}
```

### Notes on this design

- `compute` locks only the key's bin, so loading is once-per-key, but a **slow loader blocks other keys in the same bin**: Caffeine avoids this with futures (`AsyncLoadingCache`).
- `evictOne` is O(n); acceptable for an exercise, not for large caches (Q19 gives O(1) LRU).
- `System.nanoTime()` is used for expiry because it's monotonic (wall-clock changes don't affect TTLs).

## Q19. How would you implement an LRU cache with constant-time lookup and eviction while supporting concurrent access?

### Approach

1. **HashMap** from key to node: O(1) lookup.
2. **Doubly linked list** of nodes in access order: most recently used at the head, least recently used at the tail. Moving a node or removing the tail is O(1).
3. On `get`: find the node, move it to the head.
4. On `put`: update/move an existing node, or insert at the head; if size exceeds capacity, remove the tail node and its map entry.
5. Concurrency: protect the map + list together with a lock (they must change atomically). For high concurrency, **shard** into N independent LRU segments by key hash, or use Caffeine (lock-free reads with buffered reordering).

### Picture

```text
put(A) put(B) put(C)        head [C] <-> [B] <-> [A] tail
get(A)                      head [A] <-> [C] <-> [B] tail      (A moved to head)
put(D), capacity 3          head [D] <-> [A] <-> [C] tail      (B evicted from tail)
```

### Code

```java
public final class LruCache<K, V> {
    private static final class Node<K, V> {
        final K key; V value; Node<K, V> prev, next;
        Node(K key, V value) { this.key = key; this.value = value; }
    }

    private final int capacity;
    private final Map<K, Node<K, V>> map = new HashMap<>();
    private final Node<K, V> head = new Node<>(null, null);   // sentinels
    private final Node<K, V> tail = new Node<>(null, null);
    private final ReentrantLock lock = new ReentrantLock();

    public LruCache(int capacity) {
        this.capacity = capacity;
        head.next = tail; tail.prev = head;
    }

    public V get(K key) {
        lock.lock();
        try {
            Node<K, V> n = map.get(key);
            if (n == null) return null;
            unlink(n); addFirst(n);
            return n.value;
        } finally { lock.unlock(); }
    }

    public void put(K key, V value) {
        lock.lock();
        try {
            Node<K, V> n = map.get(key);
            if (n != null) { n.value = value; unlink(n); addFirst(n); return; }
            n = new Node<>(key, value);
            map.put(key, n); addFirst(n);
            if (map.size() > capacity) {
                Node<K, V> lru = tail.prev;
                unlink(lru); map.remove(lru.key);
            }
        } finally { lock.unlock(); }
    }

    private void unlink(Node<K, V> n) { n.prev.next = n.next; n.next.prev = n.prev; }
    private void addFirst(Node<K, V> n) {
        n.next = head.next; n.prev = head;
        head.next.prev = n; head.next = n;
    }
}
```

Complexity: `get` and `put` are O(1); memory O(capacity).

### Notes

- A `ReentrantLock` is needed even for `get` because reads **modify** the list order (that's why a `ReadWriteLock` doesn't help).
- The shortcut: `new LinkedHashMap<>(16, 0.75f, true)` (access order) with `removeEldestEntry` overridden, wrapped in `Collections.synchronizedMap`. Same O(1) behaviour, single lock.
- For heavy concurrency: lock striping (e.g. 16 segments, each its own `LruCache`): eviction becomes "LRU per segment", an acceptable approximation. Caffeine records reads in striped ring buffers and replays them under a lock asynchronously, so reads don't contend.

## Q20. What is cache penetration, and how would you handle repeated requests for nonexistent records?

### Meaning

**Cache penetration** happens when requests ask for keys that **don't exist in the database**. The cache never stores anything for them, so **every request misses and hits the DB**. Causes: bots/attackers iterating random IDs, broken clients, deleted products still linked from old pages.

```text
GET /products/99999999 -> cache miss -> DB: no row -> nothing cached
repeat 5,000 times per second -> every request reaches the DB -> DB overloaded
```

### Defences

| Technique | How | Trade-off |
|---|---|---|
| **Cache negative results** | Store a "not found" marker (`NULL_SENTINEL`) with a **short TTL** (30–60 s) | Memory for junk keys (bounded by TTL); if the record is created later, the marker must be evicted on create or expire |
| **Bloom filter** in front of the cache | A compact probabilistic set of all existing IDs; "definitely not present" → return 404 without touching cache/DB | False positives (small % still go to DB); filter must be updated on inserts (RedisBloom `BF.ADD`/`BF.EXISTS`, Guava `BloomFilter` locally); deletions need rebuilding or a counting/cuckoo filter |
| **Input validation** | Reject malformed IDs (negative, wrong format, out of known range) at the API layer | Only catches obviously invalid input |
| **Rate limiting** per client/IP | Throttle clients producing many 404s | Needs good client identification |
| **Non-enumerable IDs** | UUIDs or opaque IDs make guessing harder | Doesn't stop replay of known-missing IDs |
| **WAF / bot detection** | Block abusive patterns at the edge | Infrastructure |

### Spring example (negative caching)

```java
@Cacheable(cacheNames = "products", key = "#id")
public Optional<ProductDto> find(long id) {          // Optional.empty() is cached as null
    return productRepository.findById(id).map(mapper::toDto);
}
```

With `RedisCacheConfiguration` **allowing null values** for this cache only, and a separate, shorter TTL (e.g. a dedicated `productsMissing` cache, or a custom `RedisCacheWriter`/TTL function keyed on null values: Spring Data Redis 3.2+ supports a `TtlFunction` that can give `null` values a shorter TTL).

## Q21. What is a cache stampede, and how does it differ from an ordinary cache miss?

### Meaning

A **cache stampede** (thundering herd, dog-piling) happens when a **popular key** is missing (expired or evicted) and **many concurrent requests** miss at the same moment, all recomputing it and hitting the DB simultaneously.

| | Ordinary miss | Stampede |
|---|---|---|
| Requests per key at miss time | One (or a few) | Hundreds to thousands simultaneously |
| DB impact | One query | A burst of identical expensive queries |
| Result | Slight latency for one request | DB overload, timeouts, possibly cascading failure; the cache may never be repopulated if every load times out |

```text
t=0     key "homepage" expires (5,000 req/s for it)
t=0-200ms: 1,000 requests miss -> 1,000 identical 200 ms queries -> DB CPU 100%
```

### Prevention

| Technique | How |
|---|---|
| **Request coalescing / single flight (per instance)** | Only one thread per key loads; others wait for its result: `@Cacheable(sync = true)`, Caffeine `LoadingCache` (one load per key) |
| **Distributed lock / lease** | `SET lock:homepage <token> NX PX 5000`; the winner loads and writes the cache; others wait briefly and re-read the cache, or serve stale data |
| **Serve stale while revalidating** | Keep a "soft TTL" inside the value and a longer "hard TTL" on the key; after the soft TTL one request refreshes while others still get the old value |
| **Refresh-ahead** | Refresh hot keys in the background before expiry (Caffeine `refreshAfterWrite`, scheduled refresh for known hot keys) |
| **Probabilistic early expiration** (XFetch) | Each reader recomputes early with a probability increasing as expiry approaches, so one request refreshes before the deadline |
| **TTL jitter** | Prevents many keys expiring at once (Q22) |
| **Never-expiring hot keys** | Updated only by events/jobs; TTL as a long safety net |

Details for an extremely hot key during peak traffic are in Q28.

## Q22. What happens when many cache entries expire simultaneously, and how would you reduce the resulting load?

### The problem: cache avalanche

If many keys were written at the same time with the **same TTL** (cache warm-up after a deploy, a nightly batch loading all prices with TTL 24 h, a Redis restart followed by refill), they all **expire together**. The DB suddenly receives the misses for a large part of the key space: a load spike similar to having no cache.

```text
02:00 batch loads 2M prices with TTL 24h  -> 02:00 next day all 2M expire
-> DB read load jumps from 500 to 15,000 queries/s for several minutes
```

### Mitigation

| Technique | How |
|---|---|
| **TTL jitter** | `ttl = base + random(0, 10-20% of base)`: spreads expirations over time |
| **Staggered warm-up** | Load caches gradually, not all at once |
| **Refresh-ahead / background refresh** | Popular entries refreshed before expiry |
| **Stale-while-revalidate** | Serve old values while a single refresh runs |
| **Request coalescing** | One load per key (Q21) |
| **Rate-limit or queue DB reloads** | Bulkhead/concurrency limit on the loader so the DB is never flooded; excess requests get stale data or a degraded response |
| **Multi-level caches** | L1 local caches with different TTLs absorb part of the spike |
| **Event-driven updates instead of expiry** | Keys updated on change; TTL long and jittered as a safety net |
| **High availability for Redis** | Replication + Sentinel/Cluster so a node failure doesn't empty the cache (an outage is the extreme "everything expired" case, Q31) |

Spring Data Redis supports a **`TtlFunction`** per cache, which can compute TTL per entry (for example adding jitter).

```java
RedisCacheConfiguration.defaultCacheConfig()
        .entryTtl((key, value) -> Duration.ofMinutes(60)
                .plusSeconds(ThreadLocalRandom.current().nextInt(0, 600)));
```

## Q23. Which metrics would you monitor to determine whether caching is improving application performance?

### Cache effectiveness

| Metric | Why |
|---|---|
| **Hit ratio** per cache (and per key pattern) | Core effectiveness; a low ratio means wasted memory and an extra hop |
| Miss rate in absolute numbers | What the DB still receives |
| **Load time / miss penalty** (Caffeine `averageLoadPenalty`, loader timers) | How expensive misses are |
| Evictions by cause (size vs expiry vs explicit) | Capacity problems (size evictions) vs TTL choices |
| Entry count, memory used per cache | Sizing |

Spring exposes `cache.gets{result=hit|miss}`, `cache.puts`, `cache.evictions`, `cache.size` via Micrometer when statistics are enabled.

### Application impact (the real goal)

| Metric | Expectation |
|---|---|
| Endpoint latency p50/p95/p99 | Lower after caching (check p99: misses and stampedes appear there) |
| **DB load**: QPS, CPU, connection pool usage/wait | Lower |
| Downstream API call counts and cost | Lower |
| Error rates, timeouts | Not higher (cache failures shouldn't cause errors) |
| Throughput at the same resources | Higher |

### Redis server health

`INFO stats`: `keyspace_hits`, `keyspace_misses`, `evicted_keys`, `expired_keys`; `used_memory` vs `maxmemory`, fragmentation ratio; `instantaneous_ops_per_sec`; CPU (single main thread saturation); command latency (`LATENCY DOCTOR`, `SLOWLOG`); connected clients, rejected connections; network bandwidth; replication lag; hot keys and big keys (`redis-cli --hotkeys`, `--bigkeys`, `--memkeys`).

### Client side

Redis command latency from the app (Lettuce metrics: `lettuce.command.completion` with Micrometer), timeouts, connection errors, serialization time and payload sizes.

### Correctness

Staleness indicators: age of cached values at read time, user-reported inconsistencies, reconciliation checks comparing sampled cache values with DB values.

### Verdict

Caching is helping when DB/downstream load and tail latency drop **without** a rise in errors or stale-data incidents, at an acceptable memory cost. Compare before/after in load tests and in production.

# Part 3: Advanced and Scenario-Based Questions

## Q24. A database update succeeds, but users immediately receive an older cached value. Where could the consistency problem originate?

### Possible origins

| Origin | What happens |
|---|---|
| **No invalidation on that write path** | Update made by an admin tool, batch job, SQL script, or another service that doesn't evict; value stays until TTL |
| **Eviction before commit** | `@CacheEvict` runs inside the transaction (or `beforeInvocation = true`); a concurrent reader reloads the **old committed** value before the new one is committed (Q25) |
| **Race between reader and writer** | Reader fetched the old value from the DB, writer committed and evicted, reader then **put** the old value into the cache |
| **Out-of-order `@CachePut`** | Two concurrent updates put values in reverse order (Q17) |
| **Wrong key evicted** | Eviction key differs from the read key (different key generator, missing tenant/locale segment, a typo in SpEL); or a list/page cache containing the item wasn't evicted |
| **Multiple cache layers** | Redis evicted, but **local L1 caches** on other instances, the **HTTP/CDN cache** (`Cache-Control: max-age`), or the **browser** still hold the old value |
| **Reading from a lagging replica** | Cache reloaded from a **read replica** that hasn't applied the update yet; the old value gets cached for a full TTL |
| **Asynchronous invalidation lag** | CDC/event-based eviction takes seconds (Kafka lag, consumer down) |
| **Failed eviction** | Redis timeout during `DEL`; the error handler logged and continued |
| **Transaction rolled back after eviction**, or the update happened in a different transaction than expected | Cache state and DB state diverge |
| **Clock/TTL issues** | Very long TTL on the stale entry; the reader actually got the value from a CDN |

### Investigation

Check where the response came from (response headers like `X-Cache`, trace spans showing cache hit vs DB), the key used for read vs evict (TRACE logs), the timing of the update vs the cache write (Redis `OBJECT IDLETIME`/`TTL` on the key, keyspace notifications), and every layer between user and DB.

### Fixes

Evict **after commit**; also evict with a **short delay** a second time (delayed double delete) for race windows; route cache-filling reads to the **primary** right after writes; use versioned values; cover all write paths via CDC; reduce HTTP cache max-age for mutable resources or use ETags.

## Q25. A reader loads an old database value while another request updates the database and invalidates the cache. How would you prevent the reader from repopulating stale data?

### The race (cache-aside)

```text
t1 Reader: cache miss for product:42
t2 Reader: SELECT -> price 19.99 (old)
t3 Writer: UPDATE price = 21.99; COMMIT
t4 Writer: DEL product:42
t5 Reader: SET product:42 = 19.99   <- stale value cached until TTL expires
```

The reader's slow path straddles the writer's commit and eviction.

### Solutions

**Fix 1: Version-checked writes to the cache.** Store a version (row version column, `updated_at`, or an incrementing number) with the cached value; the cache write is conditional, so a lower version never overwrites a higher one. Also make the writer **put a tombstone with the new version** instead of plain delete:

```text
Writer: COMMIT (version 8) -> SET product:42 {tombstone, v=8}   (short TTL)
Reader: loaded v=7 -> conditional SET only if stored version < 7 -> rejected
```

Use a Lua script (as in Q17) for the atomic compare-and-set.

**Fix 2: Lease / token (Memcache "lease" pattern).** On a miss, the reader obtains a **lease token** (`SET lease:product:42 <token> NX PX 2000`). The writer's invalidation **deletes the lease**. When the reader tries to fill the cache, it does so only if its lease is still present (atomic check-and-set in Lua). Since the writer removed it at t4, the reader's stale fill is rejected.

**Fix 3: Delayed double delete.** Writer deletes the key after commit, then deletes it **again** after a delay longer than a typical read (e.g. 500 ms–1 s). Simple; reduces but doesn't eliminate the window.

**Fix 4: Short TTL on values loaded close to a write**, so any stale value disappears quickly.

**Fix 5: CDC-driven invalidation**, which evicts after the change is durable, combined with versioning, so late invalidations still win.

**Fix 6: Read from the primary** for cache fills (avoid replica lag making the window larger).

### Which to choose

Version-checked writes are the most robust when a version column exists. Leases protect cache-aside without versions. Delayed double delete is a pragmatic partial fix. State the remaining staleness bound in all cases.

## Q26. How would you coordinate cache invalidation across multiple application instances and microservices?

### Within one service (many instances)

| Cache type | Coordination |
|---|---|
| **Shared Redis only** | One `DEL` is visible to all instances: no broadcast needed |
| **Local caches (Caffeine L1)** | Broadcast invalidations to every instance: **Redis pub/sub** channel (`cache-invalidation`), Kafka topic consumed by every instance (unique group per instance, or a broadcast consumer), or Spring Cloud Bus; each instance evicts its local entry |
| **Redis client-side caching** (Redis 6+ `CLIENT TRACKING`) | Redis itself notifies clients when tracked keys change (supported by Lettuce/Redisson with near-cache features) |

```java
// publish after commit
redis.convertAndSend("cache-invalidation", "products:" + id);

// every instance
@Bean
RedisMessageListenerContainer invalidationListener(RedisConnectionFactory cf, Cache local) {
    var c = new RedisMessageListenerContainer();
    c.setConnectionFactory(cf);
    c.addMessageListener((msg, pattern) -> local.evict(new String(msg.getBody())),
            new ChannelTopic("cache-invalidation"));
    return c;
}
```

Redis pub/sub is **fire-and-forget**: an instance disconnected at that moment misses the message. So keep **short TTLs** on L1 (seconds), or use Kafka (durable) for invalidations, and clear L1 completely on reconnect.

### Across microservices

The service that **owns** the data publishes **domain events** (`ProductUpdated{id, version}`) via an outbox. Every service that caches that data consumes the events and evicts or updates its own cache entries. Benefits: the owner doesn't need to know who caches; consumers decide their own strategy.

- **CDC** (Debezium on the owner's DB) when the owner can't easily publish events, or to catch all write paths.
- Include **versions** in events so consumers ignore out-of-order invalidations.
- Monitor consumer lag: invalidation delay = staleness.

### Design rules

1. Only the **owning service** writes the source data; others cache **read-only copies**.
2. Every cache has a **TTL** as a safety net for lost messages.
3. Invalidations are **idempotent** (deleting twice is harmless).
4. Prefer **invalidate** over pushing full values across services (smaller messages, no ordering issues), unless consumers need the data without calling back (event-carried state transfer with versions).

## Q27. How would you design caching and invalidation across multiple regions with different latency and consistency requirements?

### Step 1: Clarify requirements

- **Regions**: EU, US and APAC, active-active for reads; writes for most data go to a home region (or a multi-region DB).
- **Data classes with different needs**:
  - Product catalog and descriptions: read-heavy; staleness up to 60 s is acceptable.
  - Prices: staleness up to 10 s for display; checkout must use the authoritative price.
  - Inventory "available to promise": display may lag a few seconds; reservation must be strongly consistent.
  - User sessions and carts: must follow the user to whatever region serves them (usually sticky to one region).
  - Permissions after revocation: must apply everywhere within seconds (security).
- **Targets**:
  - Read p99 < 50 ms within a region.
  - A region outage must not take down the others.
  - Cross-region round trips (80–200 ms) must be avoided on hot read paths.

### Step 2: Estimate scale

- 60,000 reads/s globally (EU 25k, US 25k, APAC 10k); 300 writes/s, mostly catalog/price updates.
- 3 million products × ~2 KB cached DTO ≈ 6 GB per region (plus overhead ≈ 10 GB Redis per region).
- Invalidation messages: ~300/s globally, each fanned out to 3 regions.
- **What this tells us:** each region needs its own cache cluster (cross-region reads would blow the latency budget), and the invalidation volume is small, so a durable cross-region event stream is affordable.

### Step 3: High-level design

```text
                      Writes (home region / primary DB)
                                  |
                    DB commit + outbox -> Kafka (home region)
                                  |  MirrorMaker 2 / cluster linking / managed replication
         +------------------------+--------------------------+
         v                        v                          v
   EU region                 US region                 APAC region
   cache-invalidator         cache-invalidator         cache-invalidator
   Redis cluster (L2)        Redis cluster (L2)        Redis cluster (L2)
   app pods with L1          app pods with L1          app pods with L1
   CDN edge (public data)    CDN edge                  CDN edge
   DB read replica           DB read replica           DB read replica
```

### Step 4: Deep dive

**Per-region caches, never cross-region cache reads**

Each region runs its own Redis cluster and fills it from its local read replica (or from the home region on a miss for data not replicated). Caches are **independent**: losing one region's Redis affects only that region.

**Invalidation pipeline**

1. The writing service commits to the primary DB and writes `CacheInvalidation{entity, id, version}` to an outbox.
2. The event is replicated to every region's Kafka.
3. A regional **cache-invalidator** evicts or version-updates the regional Redis key, publishes a local pub/sub message to clear L1 caches, and purges CDN paths for public content (with a batch purge API).
4. Versions in events and cached values ensure an older event can't overwrite newer state.

**Replica lag trap**

If a regional invalidator evicts a key before that region's **DB replica** has applied the change, the next miss reloads the old value from the replica and caches it. Mitigations:
- The invalidator waits until the replica's replayed position (LSN) has reached the event's commit LSN, or evicts again after the replica-lag bound (delayed double delete).
- Or cache fills use version checks against the event's version (a fill with an older version than the last invalidation is rejected).

**Per data class policy**

| Data | Cache policy | Consistency approach |
|---|---|---|
| Catalog | L1 30 s + L2 1 h + CDN 60 s | Event invalidation; TTL safety net |
| Display prices | L1 5 s + L2 10 min | Event invalidation with versions; checkout always reads the primary/price service |
| Inventory display | L2 5 s, no L1 | Short TTL; reservations go to the home region's inventory service (strongly consistent) |
| Sessions/carts | Regional Redis, user pinned to a home region by the global load balancer | On failover: session re-auth / cart recovered from the durable cart service |
| Permissions/revocations | No long caching: L1 10 s max; revocation events processed with priority | Token revocation list replicated; short-lived tokens |

**Region failure**

Traffic shifts to another region (global load balancer / DNS). That region's cache becomes hotter; protect its DB with request coalescing and rate-limited cache fills; pre-scale caches for failover capacity.

**Observability**

Invalidation lag per region (event commit time → eviction time), hit ratio per region, cross-region replication lag, count of version-rejected fills, sampled cache-vs-DB comparisons.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Independent regional caches | Low latency, fault isolation | Each region warms separately; invalidation must reach all |
| Durable event-based invalidation | No lost invalidations; replayable | Seconds of lag; Kafka replication to run |
| Versioned values | Protection against reordering and replica lag | Version columns, Lua scripts |
| Short TTLs for sensitive data | Bounded staleness | Lower hit ratio, more DB load |
| Authoritative checks at decision points (checkout) | Correctness where it matters | Cross-region latency for those operations |

**Bottlenecks**: CDN purge rate limits (batch purges, use surrogate keys/tags), cross-region link outages (TTL bounds staleness; alert on invalidation lag), cold caches after region failover.

### Before/after: how an answer sounds

**Before**

> "We'll use one Redis cluster with replication to all regions so everyone sees the same data."

**After**

> "Each region gets its own cache tiers so reads never cross regions. Writes commit in the home region and publish versioned invalidation events through an outbox; Kafka replication delivers them to regional invalidators that clear Redis, L1 and the CDN. Versioned values stop old events or lagging replicas from re-caching stale data. Each data class has its own staleness budget: catalog 60 s, prices 10 s for display with checkout reading the source of truth, and permissions effectively uncached. We monitor invalidation lag per region as the staleness SLO."

### Remember this

**Cache per region for latency, invalidate through a durable versioned event stream for correctness, and make decisions against the source of truth, never the cache.**

### Quick self-check

The EU invalidator evicts `product:42` at 10:00:00.100, but the EU read replica applies the update at 10:00:00.900. A request at 10:00:00.300 misses. What gets cached, and how does the design handle it?

*(Answer: The miss reloads the old value from the lagging replica. If the fill is version-checked against the invalidation's version, it's rejected (or cached with a very short TTL). Otherwise the invalidator's second, delayed eviction after the replica-lag bound removes it. Without either, the stale value would stay for a full TTL.)*

## Q28. A frequently accessed key expires during peak traffic. How would you prevent thousands of requests from rebuilding it simultaneously?

### Layered approach

**Fix 1: Don't let the hottest keys expire at all.** Keep them refreshed by a background job or by change events; give them a long TTL only as a safety net. For known hot keys (homepage, top categories, flash-sale product), refresh **every N seconds** proactively.

**Fix 2: Serve stale while one request refreshes.** Store the value with a **logical expiry** inside it, and a longer physical TTL on the key:

```java
record CachedValue<T>(T data, Instant softExpiry) {}

public ProductPage homepage() {
    CachedValue<ProductPage> cv = cache.get("homepage");
    if (cv != null && Instant.now().isBefore(cv.softExpiry())) return cv.data();   // fresh
    if (cv != null) {  // stale: one refresher, rest serve stale
        if (lock.tryAcquire("refresh:homepage", Duration.ofSeconds(10))) {
            executor.submit(() -> rebuildAndStore());     // releases the lock when done
        }
        return cv.data();
    }
    return rebuildWithLock();                             // nothing at all: see Fix 3
}
```

**Fix 3: Single-flight rebuild with a distributed lock.** When nothing is cached, one request acquires `SET lock:homepage <token> NX PX 5000`, rebuilds and stores the value; the others **wait briefly** (poll the cache every 50 ms up to a limit) and then read the fresh value, or fail fast with a degraded response if the rebuild takes too long. Release the lock with a compare-and-delete Lua script (only the owner's token deletes it).

**Fix 4: Per-instance coalescing.** `@Cacheable(sync = true)` or Caffeine `LoadingCache` so each instance sends at most one rebuild; with 50 instances, at most 50 instead of thousands (still combine with Fix 3 for a single global rebuild).

**Fix 5: L1 local cache in front** with a few seconds of TTL: most hits never reach Redis; misses are absorbed per instance.

**Fix 6: Probabilistic early refresh** (XFetch): requests close to expiry occasionally refresh early, so expiry rarely happens under load.

**Fix 7: Protect the DB**: a concurrency limit/bulkhead around the rebuild query; if exceeded, serve stale or a simplified response.

### Result

Under peak traffic, the hot key is either never missing (refresh-ahead) or rebuilt by exactly one worker while everyone else gets the previous value.

## Q29. One Redis key receives disproportionately high traffic. How would you identify and mitigate the hot-key problem?

### Why it's a problem

In Redis Cluster, a key lives on **one shard** (hash slot), and Redis executes commands on a single main thread per node. A key receiving 200,000 ops/s can saturate that node's CPU or network, increasing latency for **all** keys on that shard, while other nodes are idle.

### Identify

| Method | Notes |
|---|---|
| `redis-cli --hotkeys` | Uses LFU counters; requires an LFU `maxmemory-policy` |
| `MONITOR` sampling (briefly!) | Shows every command; heavy, use for seconds only in production |
| `redis-cli --bigkeys` / `--memkeys` | Large keys often coincide with hot keys (big values × high frequency = network saturation) |
| Per-node metrics | One node's CPU/network/ops much higher than others; `SLOWLOG`, latency monitoring |
| Client-side instrumentation | Count accesses per key pattern in the application (sampled), or proxy metrics (Envoy/Twemproxy) |
| Managed services | ElastiCache/MemoryDB/Azure metrics per shard; Redis Enterprise hot-key reports |

### Mitigate

| Technique | How | Trade-off |
|---|---|---|
| **Local L1 cache** for that key | Caffeine with 1–5 s TTL in each app instance: Redis sees one read per instance per TTL | Brief staleness between instances |
| **Key replication / splitting reads** | Store copies `product:42#0..#9` on different slots; readers pick a random copy; writers update all copies | Writes N×; consistency between copies |
| **Read from replicas** | Lettuce `ReadFrom.REPLICA_PREFERRED` spreads reads across replicas of that shard | Replica lag (slightly stale reads) |
| **Split big values** | Break a large hash/list into smaller keys; fetch only needed fields (`HGET` vs whole JSON) | Code changes |
| **Shard write-hot counters** | `counter:likes:42:{0..15}` incremented randomly, summed on read (or aggregated periodically) | Read cost; approximate real-time totals |
| **Batch and pipeline** | Fewer round trips | — |
| **CDN/edge caching** for public hot data | The request never reaches the app | Purge management |
| **Rate limiting** abusive clients | If the hot key comes from a bot | Needs identification |

### Example

A flash-sale product page key took 150,000 GET/s on one shard (8 KB JSON → 1.2 GB/s network). A 2-second Caffeine L1 cache in 60 app instances reduced Redis reads for that key to 30/s, and splitting the stock counter into a separate small key kept the frequently changing part out of the big cached object.

## Q30. Redis becomes unavailable. How should the application respond without overwhelming the database?

### The danger

If every cache error becomes "go to the DB", a Redis outage instantly multiplies DB load by 1/(1 − hit ratio): at a 95% hit ratio that's **20×** the usual load, which can take the DB down and turn a cache outage into a full outage.

### Response design

| Measure | How |
|---|---|
| **Fail fast on Redis** | Short command timeout (100–300 ms) and connect timeout; a circuit breaker around Redis so the app stops waiting on a dead endpoint |
| **Treat cache errors as misses, not request failures** | Spring `CacheErrorHandler` that logs and returns null for `get`, and ignores failed `put`/`evict` |
| **Protect the DB with a concurrency limit** | A bulkhead around the loader: at most N concurrent DB loads per instance; excess requests get a degraded response, stale data from L1, or `503` with `Retry-After` |
| **Local L1 cache** | Caffeine keeps serving the hottest keys during the outage |
| **Request coalescing** | One DB load per key per instance (`sync = true`) |
| **Prioritise traffic** | Keep checkout and logged-in flows working; degrade non-essential pages (recommendations, counts) or serve static fallbacks |
| **Feature flags / load shedding** | Disable expensive features; gateway rate limits tightened during the incident |
| **Separate concerns using Redis** | Rate limiting, sessions and locks also depend on Redis: decide their fallback separately (fail open with local limits for rate limiting; sessions may force re-login or use a fallback store; locks must fail closed for correctness) |
| **High availability** | Replicas + Sentinel or Redis Cluster / managed Multi-AZ so failover takes seconds |

```java
@Configuration
class CacheErrorConfig implements CachingConfigurer {
    @Override
    public CacheErrorHandler errorHandler() {
        return new CacheErrorHandler() {
            public void handleCacheGetError(RuntimeException e, Cache c, Object key) {
                // treated as miss
                log.warn("Cache get failed for {}:{}", c.getName(), key, e);
            }
            public void handleCachePutError(RuntimeException e, Cache c,
                                            Object k, Object v) {
                log.warn("Cache put failed", e);
            }
            public void handleCacheEvictError(RuntimeException e, Cache c, Object key) {
                // stale risk
                log.error("Cache evict failed for {}:{}", c.getName(), key, e);
                staleKeysToRetry.add(c.getName() + ":" + key);
            }
            public void handleCacheClearError(RuntimeException e, Cache c) {
                log.error("Cache clear failed", e);
            }
        };
    }
}
```

### Watch out: failed evictions

If an eviction fails while Redis is partly reachable, stale data can remain after recovery. Record failed evictions and retry them, or flush affected caches when Redis comes back.

## Q31. Redis recovers with an empty cache after an outage. How would you rebuild the cache while controlling database load?

### Options

| Technique | How |
|---|---|
| **Gradual traffic ramp** | Re-enable Redis usage progressively (feature flag percentage, circuit breaker half-open), so only a share of requests start filling the cache at first |
| **Prioritised warm-up** | A warm-up job loads the **hottest keys first** (top 10,000 products from analytics or access logs; known hot keys list), at a controlled rate (e.g. 500 loads/s), using bulk queries (`WHERE id IN (...)`) and pipelined `SET`s |
| **Concurrency-limited lazy loading** | The normal cache-aside path still runs, but with request coalescing and a DB-load bulkhead; excess misses get stale L1 data or a degraded response |
| **TTL jitter on refill** | Prevents the entire refilled cache from expiring at the same moment later (Q22) |
| **Persistence and replication** | Prevent the empty cache in the first place: replicas with automatic failover, RDB/AOF persistence so a restarted node loads its data |
| **Snapshot restore** | Restore from the latest RDB snapshot for very large caches (possibly stale: combine with short TTLs or a version check) |
| **Monitor during rebuild** | DB CPU, connection pool wait, p99 latency, hit ratio recovery; slow down the warm-up if DB metrics cross thresholds (adaptive rate) |

### Example plan

1. Redis cluster restored (empty) at 10:00.
2. Warm-up job loads 50,000 hottest product DTOs in batches of 500 at 1,000 keys/s (50 s), reading from a read replica.
3. Cache usage enabled for 10% of traffic, then 50%, then 100% over 5 minutes, watching DB CPU < 70%.
4. Hit ratio back above 90% after ~10 minutes; the remaining long tail fills lazily.

### Don't forget

Caches that hold **state** rather than copies (sessions, rate-limit counters, distributed locks, write-behind queues) can't be "rebuilt" from the DB. Decide in advance: sessions → users re-authenticate; rate limits → reset is acceptable; write-behind data → must have been persisted elsewhere (Q35).

## Q32. Redis is serving requests successfully, but database utilization remains at 100%. What would you investigate?

### Is the cache actually absorbing the right load?

| Check | Possible finding |
|---|---|
| **Hit ratio per cache and per endpoint** | Low hit ratio: keys too specific (timestamps, unnormalized inputs), TTL too short, evictions due to memory pressure, every request has a unique key |
| **Which queries consume the DB** | `pg_stat_statements` top queries by total time: they may come from paths that **aren't cached at all** (writes, search, reports, batch jobs, admin tools) |
| **Write load** | Caching doesn't reduce writes; a write-heavy workload, lock contention, or vacuum/autovacuum work can saturate the DB |
| **Cache bypass** | `@Cacheable` not intercepting (self-invocation, Q15); some code paths call the repository directly |
| **Cache penetration** | Many requests for non-existent IDs (Q20) |
| **Stampedes / avalanches** | Periodic spikes aligned with expirations (Q21, Q22) |
| **Expensive misses** | Each miss triggers a heavy query (N+1 inside the loader, missing index); even a 98% hit ratio leaves heavy work |
| **Cache invalidation too aggressive** | `allEntries = true` evictions on every write wipe whole caches; frequent CDC events evicting hot keys |
| **Background jobs** | Reports, exports, reindexing, analytics queries on the primary |
| **DB itself** | Missing indexes, bad plans after statistics changes, bloat, lock waits, too many connections (connection storms from many pods), checkpoints, replication |
| **Other clients** | Other services or tools using the same DB |

### Approach

1. Find the DB's top consumers (by total time, calls, rows) and map them to application endpoints/jobs (query comments, `application_name` per service, tracing).
2. For each top query decide: optimise (index, rewrite), cache (if read-heavy and repeatable), move (to a replica/warehouse), or throttle (batch jobs).
3. Confirm improvements with DB metrics, not only cache metrics.

## Q33. Introducing caching makes an application slower. What costs or configuration problems could explain this?

| Cause | Explanation |
|---|---|
| **Low hit ratio** | Every request pays cache lookup + DB; caching adds latency with almost no hits (unique keys, short TTLs, tiny cache) |
| **Network round trips to Redis** | For data that was a fast local lookup or a cheap indexed query, a remote cache adds ~0.5–1 ms per call; many calls per request (one per item in a loop) add up: use `MGET`/pipelining or local caching |
| **Serialization overhead** | Large objects, JDK serialization, or polymorphic JSON with type metadata: CPU and GC cost can exceed the DB query |
| **Huge values** | Caching whole lists/pages of several MB; transferring and deserializing them is slow; Redis blocks while sending big values |
| **Blocking Redis commands** | `KEYS *`, big `DEL`s, `allEntries` evictions using `KEYS`, Lua scripts that run long: Redis is single-threaded per node, so everyone waits |
| **Connection problems** | Too small pool with Jedis, Lettuce with blocking operations (`BLPOP`, transactions) on the shared connection, connection churn, TLS handshakes per request |
| **Timeouts/retries** | Redis slow or unreachable, each call waits for a long timeout before falling back |
| **Local cache GC pressure** | Large Caffeine caches on the heap increase GC pause times; old-gen growth |
| **Lock contention** | `sync = true` or custom locks making requests queue behind slow loads; a global lock instead of per-key locks |
| **Cross-region/zone Redis** | Redis in another AZ/region adds latency |
| **Hot keys** | One overloaded shard slows all commands (Q29) |
| **Caching the wrong layer** | Caching JPA entities triggering lazy loading later; caching at a fine granularity causing many calls instead of one |
| **Transaction-aware cache misuse** | Puts delayed until commit, but readers within long transactions keep missing |

### How to verify

Trace a request (spans for cache calls show count and duration), compare latency with caching disabled per cache, check Redis `SLOWLOG` and latency stats, measure serialization time and payload sizes, inspect GC logs.

## Q34. An in-memory cache grows continuously and eventually causes an `OutOfMemoryError`. How would you diagnose and correct the design?

### Diagnose

1. **Heap dump** at OOM (`-XX:+HeapDumpOnOutOfMemoryError`) or from a running instance (`jcmd <pid> GC.heap_dump`); analyse with Eclipse MAT / VisualVM: dominator tree shows which map holds most memory and what the keys are.
2. **Class histogram** over time (`jcmd <pid> GC.class_histogram`) to see growth.
3. Inspect **the cache configuration**: is there a `maximumSize`/`maximumWeight`? Expiration? Is it a plain `HashMap`/`ConcurrentHashMap`?
4. Look at **keys**: unbounded key space (user IDs, search strings, request parameters, timestamps in keys), or keys with bad `equals/hashCode` creating duplicates (a mutable key object that changes after insertion never gets found or removed).
5. Look at **values**: huge object graphs (JPA entities with collections, cached responses with byte arrays).
6. Check **metrics**: `cache.size` growing linearly with traffic; evictions at zero.

### Common causes

| Cause | Example |
|---|---|
| Unbounded map used as a cache | `static Map<String, Report> cache = new ConcurrentHashMap<>()` |
| Size limit but no weight limit | `maximumSize(10_000)` with entries ranging from 1 KB to 50 MB |
| Key per request | Caching search results keyed by free-text query |
| Leaky keys | Mutable keys; keys containing `Instant.now()` |
| Expiration only on access | `expireAfterAccess` with constantly accessed keys never expiring, plus unbounded growth |
| Caching entities | Entities holding the persistence context or large lazy-loaded graphs |
| Per-tenant/per-user caches created dynamically | A new cache instance per user, never removed |
| `ThreadLocal` caches in pooled threads | Never cleared |

### Correct the design

- Replace ad-hoc maps with **Caffeine** (or Spring's cache abstraction backed by Caffeine) configured with **`maximumSize`** or **`maximumWeight` + `weigher`** and **`expireAfterWrite`**.
- Cache **small DTOs**, not entities or full responses; cap value sizes (don't cache objects over a threshold).
- Restrict what's cached: only hot, reusable keys (e.g. cache only top search queries, not all).
- Move large or shared datasets to **Redis** (off-heap, shared) or use off-heap caches if necessary.
- Size the cache from measurements: entries × average size + overhead, leaving headroom within the heap; monitor `cache.size`, eviction counts, heap after GC.
- Add an alert on heap usage after GC and on cache size growth.

## Q35. A write-behind cache accepts an update, but persistence to the database fails. How would you handle retries, recovery, and the risk of data loss?

### The core risk

With write-behind, the client got "success" after the **cache** accepted the write. If the DB write fails and the cache entry is later evicted or the cache node dies, the update is **lost**, even though the user was told it succeeded.

### Design for durability first

| Measure | Purpose |
|---|---|
| **Durable write queue** | Don't keep pending writes only in a volatile structure: append each update to a durable log first (Kafka topic, Redis Stream with AOF `appendfsync everysec`/`always` and replicas, or a local WAL) |
| **Acknowledge only after the update is durable in the queue** | The "success" promise is backed by the log, not by RAM |
| **Pin dirty entries** | Mark cache entries as dirty; never evict them until persisted |
| **Replication** | Redis with replicas + `WAIT 1 100` for critical writes (wait for replication), or Kafka with `acks=all`, `min.insync.replicas=2` |

### Retries

- Persist with **retries and exponential backoff with jitter** for transient DB errors (timeouts, deadlocks, failover).
- Writes must be **idempotent** (upsert by key with a version: `UPDATE ... WHERE version < :v`), so retries and replays don't corrupt data or reorder updates.
- **Coalesce** updates per key (only the latest version needs writing) to reduce load, preserving order per key (partition the queue by key).
- Distinguish **permanent failures** (constraint violation, invalid data): move to a **dead-letter queue** with full context instead of retrying forever; alert.

### Recovery

- On restart, the flusher **replays** the durable queue from the last confirmed position (consumer offset / stream ID acknowledged only after the DB commit).
- Reconciliation job: compare cache/queue state with the DB for recent keys; repair differences.
- Runbook for the DLQ: fix data or code, then replay; communicate with affected users if needed.

### Monitoring

Queue depth and age of the oldest unpersisted write (= potential data loss window), flush error rate, DLQ size, replication lag. Alert when the oldest pending write is older than, say, 60 s.

### When not to use write-behind

For financial or otherwise critical data where "acknowledged but lost" is unacceptable, use **write-through** (or cache-aside with DB-first writes) instead. Write-behind fits counters, view counts, analytics, game scores, and similar data where small loss or delay is tolerable, or where the durable log becomes the true system of record.
