# System Design Study Notes

**Day 7: Review and Your First Full Mock Design (URL Shortener)**

## Syllabus for Day 7: Review and Your First Full Mock Design (URL Shortener)

Today is different. There is no new theory. You **combine everything from Days 1 to 6** into one complete design.

Each day follows the same 2-hour split: 45 min learn, 45 min practice, 30 min notes.

### Topics

1. **The Week 1 cheat sheet:** one page that pulls together Days 1 to 6
2. **Requirements and estimation** for a URL shortener (Day 1 skills)
3. **API design:** create and redirect (Day 2 skills)
4. **Short code generation:** hash vs counter vs Base62, and collisions
5. **Database choice and schema** (Days 3 and 4 skills)
6. **Caching and scaling reads:** cache, replicas, sharding, CDN (Days 5 and 6 skills)
7. **Expiry, custom aliases, and analytics**
8. **Failure modes, abuse, and trade-offs**
9. **The full 40-minute answer, and a self-review**

### Practice

- Design the URL shortener again from a blank page, using the 5-step framework, in **35 to 40 minutes**.
- Self-review: where were you vague, and what did you skip?

### You're done when

You can present the whole design clearly, in 35 to 40 minutes, from a blank page.

## Concept 1: The Week 1 Cheat Sheet

### The idea in one line

A cheat sheet is **the smallest set of rules and numbers you must be able to recall instantly**. If you can say these without looking, you have the foundation for any design.

### Day 1: Approach and numbers

| Topic | Remember |
|---|---|
| **5-step framework** | Clarify, Estimate, Draw, Deep dive, Trade-offs |
| **Requirements** | Functional (what) and non-functional (how well: scale, availability, latency, consistency, durability) |
| **QPS** | Requests per day ÷ 100,000. **Peak = 2 to 3x** average |
| **Storage** | Items × size × years |
| **Latency** | RAM ≪ SSD ≪ same-data-center network ≪ disk seek ≪ cross-continent |
| **Availability** | 99.9% = about 44 min downtime a month. 99.99% = about 4.4 min |
| **Percentiles** | Use **p95 and p99**, not averages |

### Day 2: Networking and APIs

| Topic | Remember |
|---|---|
| **Request path** | DNS, TCP, TLS, HTTP, render |
| **HTTP versions** | HTTP/2 multiplexes over TCP. HTTP/3 uses QUIC over UDP |
| **Load balancer** | L4 = fast, L7 = smart routing. **Least connections** for uneven work. Add health checks |
| **Gateway** | One front door: auth, rate limiting, routing |
| **Protocols** | REST (public), gRPC (internal), GraphQL (flexible clients) |
| **Real-time** | Polling, SSE (server push), WebSockets (two-way) |
| **API design** | **Cursor** pagination, **idempotency keys**, versioning, 4xx vs 5xx, PUT vs PATCH |

### Day 3: SQL

| Topic | Remember |
|---|---|
| **ACID** | All or nothing, rules hold, isolated, durable |
| **Indexes** | B-tree. **Leftmost prefix**. Equals first, range last. Covering skips the table |
| **Clustered** | Rows stored in key order (one per table). Choose a **narrow, increasing** key |
| **Query tuning** | `EXPLAIN`. Avoid **N+1** |
| **Isolation** | Read Committed default. Dirty, non-repeatable, phantom reads |
| **Locks** | Atomic update, **pessimistic** (hot rows), **optimistic** (rare clashes) |
| **Schema** | Normalise first, denormalise with evidence. Soft delete with `deleted_at` |

### Day 4: NoSQL and consistency

| Topic | Remember |
|---|---|
| **Families** | Key-value, document, wide-column, graph, time-series |
| **CAP** | During a partition, choose **C or A**. P is not optional |
| **PACELC** | Else, latency vs consistency |
| **Models** | Eventual, read-your-writes, causal, strong. Pick the **weakest that works** |
| **Default** | **SQL first**, NoSQL for a named reason |
| **Polyglot** | One **source of truth**, the rest derived (sync with CDC, not dual writes) |

### Day 5: Scaling data

| Topic | Remember |
|---|---|
| **Scaling** | App servers: scale out. Databases: tune, cache, scale up, **replicas**, shard last |
| **Replication** | Leader-follower. Async is fast but lags. Sync is safe but slow. **Fencing** avoids split brain |
| **Sharding** | Range (ordered, hot spots), **hash** (even), directory (flexible) |
| **Shard key** | High cardinality, even spread, matches queries, stable |
| **Consistent hashing** | Ring plus **virtual nodes**: adding a node moves only about 1/N of the keys |
| **Hot keys** | Hashing can't split one key. Cache, replicate, salt, batch |
| **Cross-shard** | Slow and fragile. Co-locate data, use lookup tables |

### Day 6: Caching

| Topic | Remember |
|---|---|
| **Layers** | Browser, CDN, gateway, local, Redis, database |
| **Pattern** | **Cache-aside**: read, miss, load, store. On write: **database first, then delete the key** |
| **Eviction** | LRU default, LFU for stable popularity, TTL for freshness |
| **Redis** | Atomic commands. Replication, Sentinel, Cluster (16,384 slots) |
| **Problems** | **Stampede** (hot key expires), **penetration** (missing data, use a Bloom filter), **avalanche** (use TTL jitter), **stale data** |
| **CDN** | Pull by default. Versioned URLs. Never cache personal data on shared caches |

### How the cheat sheet maps onto the URL shortener

You will use almost every row, so here is a preview:

| Idea | Where it shows up |
|---|---|
| **5-step framework** | The structure of the whole answer |
| **QPS and storage math** | Sizing reads, writes, and 5 years of data |
| **Idempotency, API design** | Creating links safely |
| **ID generation, Snowflake** | Making unique short codes |
| **SQL vs NoSQL, key-value** | Choosing the store for `code → URL` |
| **Replicas and sharding by hash** | Scaling reads and storage |
| **Cache-aside, Redis, CDN** | The 100:1 read-heavy redirect path |
| **Stampede, penetration, avalanche** | Viral links, bots probing random codes |
| **TTL and soft delete** | Link expiry and deletion |
| **Rate limiting** | Stopping abuse |
| **Trade-offs** | 301 vs 302, consistency of analytics |

### How to use it today

1. **Cover the answers and quiz yourself.** Say each rule out loud.
2. Anything you can't recall, **re-read once**, and say it again.
3. Remember that interviewers want **the reasoning**, not a recital. For each rule, be ready to say **why**.

### Before/after: how an answer sounds

**Before**

> "We'll use a database and a cache and scale it as needed."

**After**

> "It's read-heavy, so I'll put a cache in front, using cache-aside with a TTL and jitter. The database is the source of truth, replicated for reads, and sharded by a hash of the short code only if the data outgrows one machine."

Every phrase in that "after" answer comes from the cheat sheet.

### Remember this

- Day 1 gives you the **method and numbers**, Days 2 to 6 give you the **building blocks**, and today you **combine them**.
- Know each rule **and its reason**.
- A design answer is a story: **requirements, numbers, a simple design, deep dives, and trade-offs**.

### Quick self-check

Without looking, answer these three:

1. What are the 5 steps of the framework?
2. A system gets 100 million requests per day. What are the average and peak QPS?
3. On a write, do you update the database first or delete the cache key first?

*(Answers: 1) **Clarify, Estimate, Draw, Deep dive, Trade-offs.** 2) 100M ÷ 100,000 = about **1,000 QPS** average, and **2,000 to 3,000** at peak. 3) **Update the database first**, then delete the cache key.)*

## Concept 2: Requirements and Estimation (Steps 1 and 2)

### The idea in one line

Before drawing anything, **agree on what you are building** (Step 1) and **how big it is** (Step 2). In the first 10 minutes, these two steps decide most of the design.

### The problem statement

> "Design a URL shortener, like bit.ly. A user gives a long URL, and gets a short one. When someone opens the short URL, they are sent to the long one."

```
https://www.shop.com/products/electronics/phones?id=88231&ref=email_campaign_7
                                  ↓
                         https://sho.rt/aZ3k9Qx
```

This sounds tiny, which is why interviewers like it. The depth is in the details.

### Step 1: Clarify requirements

#### Questions to ask (and why)

| Question | Why it matters |
|---|---|
| **Who uses it?** Public users, or internal only? | Decides abuse protection and scale |
| **Do links expire?** Can users delete them? | Affects storage, cleanup, and TTL design |
| **Can users pick custom aliases?** (`sho.rt/my-sale`) | Affects uniqueness checks and code generation |
| **Do we need analytics?** (click counts, countries) | Adds a write path on every redirect |
| **Does the same long URL always give the same short URL?** | Affects deduplication |
| **How long should short codes be?** | Affects the ID scheme |
| **What scale?** New links per month, and reads per write | Drives the whole estimate |
| **Do we need user accounts?** | Adds auth and ownership |
| **Is it OK if a redirect is a few seconds stale after a deletion?** | Decides consistency needs |

You don't have to ask all of them. Ask the **5 or 6 that change the design**, then **state your assumptions out loud** if the interviewer says "your call."

#### Our agreed requirements

**Functional (what it does)**

| Must have | Nice to have (say them, then park them) |
|---|---|
| **Create:** given a long URL, return a unique short URL | Custom aliases |
| **Redirect:** opening a short URL sends the user to the long URL | Link expiry (a default or chosen TTL) |
| Short codes are **unique** and **never reused** while active | Delete or disable a link |
|   | Basic click analytics |

**Non-functional (how well it does it)**

| Requirement | Target | Why |
|---|---|---|
| **Scale** | About 100 million new links per month, with reads about 100x writes | Read-heavy by design |
| **Latency** | Redirect **p99 under 100 ms** | A slow redirect is a slow web page for the user |
| **Availability** | **99.99%** for redirects | A broken short link is a broken link everywhere it was shared |
| **Durability** | Never lose a created link | Links live in printed material, emails, and QR codes |
| **Uniqueness** | **Strongly consistent** at creation | Two different URLs can never get the same code |
| **Freshness** | Eventual consistency is fine for analytics, and a short delay after deletion is acceptable | Reduces cost and complexity |
| **Safety** | Hard to guess or enumerate, and protected from abuse | Short codes shouldn't expose other people's links in order |

#### Out of scope (say it clearly)

- User accounts and billing
- Link previews and QR code generation
- A full analytics dashboard (we'll only count clicks)

Saying what is **out of scope** is a strong move. It shows you can limit a problem and finish it.

#### Say it out loud (a model opening, about 1 minute)

> "So we need to create short links and redirect them. I'll assume 100 million new links a month, with about 100 reads per write, so it's a very read-heavy system. Redirects need to be fast and highly available, because a broken link is broken everywhere it was shared. Links must never be lost, and codes must be unique. Custom aliases and expiry are nice to have, and I'll cover them after the core design. Analytics and user accounts are out of scope. Does that sound right?"

### Step 2: Estimate scale

#### Assumptions

| Item | Value |
|---|---|
| New links | **100 million per month** |
| Read to write ratio | **100 : 1** |
| Size of one record (code, long URL, dates, owner) | **About 500 bytes** |
| How long we keep links | **5 years** |

#### Writes (creating links)

```
100,000,000 per month ÷ 30 days   ≈ 3.3 million per day
3.3 million ÷ 100,000 (seconds)   ≈ 33, so about 40 writes per second
Peak (2 to 3x)                    ≈ 100 writes per second
```

#### Reads (redirects)

```
40 writes/s × 100                 = 4,000 reads per second
Peak (2x)                         ≈ 8,000 reads per second
Per day                           ≈ 350 million redirects
```

#### Storage

```
100,000,000 links × 500 bytes     = 50 GB per month
× 12 months                       = 600 GB per year
× 5 years                         ≈ 3 TB total
```

#### Total number of links (this decides the code length)

```
100 million per month × 60 months = 6 billion links in 5 years
```

How long must the short code be?

| Code length (Base62: a-z, A-Z, 0-9) | Possible codes | Enough for 6 billion links? |
|---|---|---|
| 5 characters | 62^5 ≈ 916 million | No |
| 6 characters | 62^6 ≈ 56.8 billion | Yes, with about 9x room |
| **7 characters** | 62^7 ≈ 3.5 trillion | **Yes, with a very large margin** |

**Choice: 7 characters.** It gives plenty of room, and avoids collisions becoming common. (The next concept covers how to generate them.)

#### Bandwidth

```
Reads: 4,000/s × 500 bytes        ≈ 2 MB per second
Writes: 40/s × 500 bytes          ≈ 20 KB per second
```

Tiny. Bandwidth is **not** a problem here.

#### Cache size (the 80/20 rule from Day 6)

About 20% of links get 80% of the traffic, so we only cache the hot ones.

```
Daily redirects ≈ 350 million
Cache the hot 20%: 350 million × 0.2 ≈ 70 million entries
70 million × 500 bytes ≈ 35 GB
```

(A cached entry only needs the code and URL, so it is often smaller than the full record, but 35 GB is a safe upper bound.)

That fits on **one large Redis node**, or comfortably on a **small cluster**.

#### Summary table

| Item | Result |
|---|---|
| **Writes** | About 40 per second (peak about 100) |
| **Reads** | About 4,000 per second (peak about 8,000) |
| **Total links in 5 years** | About 6 billion |
| **Storage in 5 years** | About 3 TB |
| **Code length** | 7 Base62 characters |
| **Bandwidth** | About 2 MB per second (small) |
| **Cache** | About 35 GB for the hot 20% |

### What the numbers tell us (the sentences that matter)

Always finish estimation with **conclusions**. The math is only a tool.

1. **It is read-heavy.** 4,000 reads against 40 writes means a **cache** will absorb most of the load.
2. **Writes are tiny.** 40 per second is easily handled by **one database leader**, so the write path is simple.
3. **3 TB over 5 years fits on one modern database**, with replicas. So we don't need sharding on day one, but we should **design the key so we can shard later** (by a hash of the code).
4. **Bandwidth is not a concern**, and a CDN isn't needed for payloads. (Redirects are tiny responses.)
5. **The code space is huge** (3.5 trillion against 6 billion needed), so collisions will be rare if codes are well spread.
6. **Availability matters most on the redirect path.** Creation can degrade, but redirects must keep working.

### Before/after: how an answer sounds

**Before**

> "It's a URL shortener, so we'll need a lot of storage and servers."

**After**

> "Assuming 100 million new links a month and a 100-to-1 read ratio, that's about 40 writes per second and 4,000 reads per second, peaking at about 8,000. Five years gives 6 billion links and about 3 terabytes, so a single replicated database is enough, and a 7-character Base62 code gives us 3.5 trillion possibilities. Because reads dominate, a cache will serve most redirects."

### Remember this

- **Step 1:** ask the few questions that change the design, **state assumptions**, list **functional**, **non-functional**, and **out of scope**.
- **Step 2:** writes per second, reads per second (with peak), storage over time, total items, and cache size.
- Every number must end in a **conclusion about the design**.
- URL shortener answers: **read-heavy**, about **40 writes and 4,000 reads per second**, about **3 TB** in 5 years, and **7-character Base62** codes.

### Quick self-check

The interviewer says: "Actually, assume **200 million** new links per month, and keep them for **10 years**." What is the new total storage, and does the 7-character code still fit?

*(Answer: 200 million × 12 × 10 = **24 billion links**. At 500 bytes each, that is about **12 TB**. A 7-character Base62 code has 3.5 trillion combinations, so it **still fits** with a large margin (24 billion is less than 1% of the space).)*

## Concept 3: API Design for the URL Shortener

### The idea in one line

The whole product is **two endpoints**: one to **create** a short link, and one to **redirect**. The interesting choices are in the details: **safe retries, validation, and which redirect status code to use**.

### The two core endpoints

| Purpose | Request | Success response |
|---|---|---|
| **Create a link** | `POST /api/v1/links` | `201 Created` plus the short URL |
| **Redirect** | `GET /{code}` | `302 Found` plus a `Location` header |

Two small extras that most designs include:

| Purpose | Request | Success response |
|---|---|---|
| **Get link details** | `GET /api/v1/links/{code}` | `200 OK` |
| **Delete a link** | `DELETE /api/v1/links/{code}` | `204 No Content` |

(And optionally `GET /api/v1/links/{code}/stats` for click counts, and `GET /api/v1/links?limit=20&after=...` to list a user's links with **cursor pagination** from Day 2.)

**Notice:** the management API is **versioned** (`/api/v1/`), but the redirect path `/{code}` is **not**. A short link must keep working for **years**, so its format must never change.

### Endpoint 1: Create a link

#### The request

```
POST /api/v1/links
Authorization: Bearer <token or API key>
Idempotency-Key: 7f3a9c-1b2d
Content-Type: application/json

{
  "longUrl": "https://www.shop.com/products/phones?id=88231",
  "customAlias": "my-sale",
  "expiresAt": "2027-01-01T00:00:00Z"
}
```

| Field | Required? | Notes |
|---|---|---|
| `longUrl` | **Yes** | Must be a valid `http` or `https` URL |
| `customAlias` | No | If given, must be unique. If missing, we generate a code |
| `expiresAt` | No | If missing, use a default (for example, never, or 5 years) |

#### The response

```
HTTP/1.1 201 Created
Location: https://sho.rt/aZ3k9Qx

{
  "code": "aZ3k9Qx",
  "shortUrl": "https://sho.rt/aZ3k9Qx",
  "longUrl": "https://www.shop.com/products/phones?id=88231",
  "createdAt": "2026-10-09T10:00:00Z",
  "expiresAt": "2027-01-01T00:00:00Z"
}
```

#### Safe retries with an idempotency key (Day 2)

A network timeout can make a client retry. Without protection, one click on "Shorten" could create **two different short links**.

```
First request  (Idempotency-Key: abc) → creates code aZ3k9Qx → stores {abc → response}
Retry          (Idempotency-Key: abc) → finds {abc} → returns the SAME response
```

The server keeps the key and the response for about 24 hours, under a **unique constraint**.

#### Should the same long URL always return the same short URL?

This is a **design choice** you should say out loud.

| Option | Pros | Cons |
|---|---|---|
| **Yes** (deduplicate) | Saves storage, and gives a stable link | Needs a lookup by long URL (an extra index), and two users would share one link, which breaks **per-user analytics** and ownership |
| **No** (every request makes a new code) | Simple, with independent analytics and expiry per link | More rows (fine at our scale) |

**A common answer:** **No global dedup.** At most, return the existing link **for the same user and the same URL**. It keeps ownership, expiry, and analytics simple.

#### Errors (consistent body from Day 2)

| Situation | Status | Error code |
|---|---|---|
| Missing or malformed `longUrl` | `400 Bad Request` | `INVALID_URL` |
| URL fails safety rules (see below) | `422 Unprocessable Entity` | `URL_NOT_ALLOWED` |
| Custom alias already taken | `409 Conflict` | `ALIAS_TAKEN` |
| Alias uses disallowed characters or is reserved | `422` | `INVALID_ALIAS` |
| Not logged in, or a bad token | `401 Unauthorized` | `UNAUTHENTICATED` |
| Too many requests | `429 Too Many Requests` | `RATE_LIMITED` (with `Retry-After`) |
| Our fault | `500` or `503` | `INTERNAL_ERROR` (with a `traceId`) |

```
{
  "error": {
    "code": "ALIAS_TAKEN",
    "message": "The alias 'my-sale' is already in use.",
    "traceId": "a1b2c3d4"
  }
}
```

#### Validate the URL carefully (a URL shortener is an attack target)

| Check | Why |
|---|---|
| **Only** **`http`** **and** **`https`** | Block `javascript:`, `data:`, `file:`, `ftp:` and similar schemes (cross-site scripting and local file risks) |
| **Maximum length** (for example, 2,048 characters) | Stops huge inputs |
| **Well-formed host** | Reject broken or empty hostnames |
| **Block private and internal targets** (`localhost`, `10.x.x.x`, `169.254.169.254`) | If the service ever **fetches** the URL (for a safety scan or preview), this prevents **SSRF** (tricking our servers into calling internal systems) |
| **Don't allow links to our own domain** | Avoids redirect loops (`sho.rt/a` → `sho.rt/b` → `sho.rt/a`) |
| **Safety checks** (malware and phishing lists, such as Google Safe Browsing, plus a blocklist) | A shortener **hides** the real destination, so attackers love it |
| **Reserved aliases** (`api`, `admin`, `login`, `health`) | Avoid clashing with our own paths |

### Endpoint 2: Redirect

#### The request and response

```
GET /aZ3k9Qx
Host: sho.rt
```

```
HTTP/1.1 302 Found
Location: https://www.shop.com/products/phones?id=88231
Cache-Control: private, max-age=60
```

The browser **follows the** **`Location`** **header automatically**. The user never sees the short URL's own page.

#### The key decision: 301 or 302?

|   | 301 Moved Permanently | 302 Found (temporary) |
|---|---|---|
| Meaning | "This link has **permanently** moved" | "It is **there for now**. Ask me again next time" |
| Browser behaviour | **Caches it** (often indefinitely) and goes **straight to the long URL** next time | Asks our server **on every click** (unless we allow short caching) |
| Load on our servers | **Lower** (repeat visitors skip us) | Higher |
| **Analytics** | **Undercounted**, because repeat clicks never reach us | **Accurate**, because every click hits us |
| **Expiry and deletion** | **Hard.** A browser may keep redirecting for a long time after we delete or change the link | **Easy.** The next click sees the change |
| Can we change the target later? | Not reliably | Yes |
| SEO | Passes link value to the long URL | Doesn't (normally) |

**Which should we choose?**

- If you want **analytics, expiry, disabling, and abuse blocking**, use **302**. This is what most real shorteners do.
- If you only care about **lowest cost** and links **never change**, **301** is cheaper.

**A middle path:** use **302 with a short** **`Cache-Control`** (for example `max-age=60`, as above). A repeat click within a minute may skip us, but a deleted or blocked link stops working quickly. (A 302 is only cached if you explicitly allow it.)

**Two cousins worth knowing:** `307` and `308` are the temporary and permanent versions that **keep the HTTP method** (a POST stays a POST). For a simple `GET` redirect, 301 and 302 are fine.

#### What if the code doesn't work?

| Situation | Response |
|---|---|
| Code **never existed** | `404 Not Found` |
| Link **expired** or was **deleted** | `410 Gone` (or `404`) |
| Link **blocked** as unsafe | A **warning page** (or `451`/`403`), and not a redirect |
| Malformed code (wrong characters or length) | `404`, **rejected cheaply before any lookup** (it blocks easy probing, as in cache penetration from Day 6) |

Use `410` for expired links if you want to say "it existed, but it's gone." Many systems simply use `404` for both, so they don't reveal which codes were ever valid.

### Split the read path from the write path

Redirects are **4,000 per second**, and creates are only **40 per second**. They have **different needs**:

|   | Redirect service | Management service |
|---|---|---|
| Traffic | Very high | Low |
| Latency goal | Lowest possible | Normal |
| Auth | **None** (public) | Required |
| Availability goal | **Highest** | High |
| Scaling | Many small instances, cache-heavy | A few instances |

Put them behind the **API gateway** (Day 2) on separate routes (`/{code}` and `/api/v1/*`), so a problem with link creation **can't take redirects down**.

### A small Spring example

**Create:**

```
@PostMapping("/api/v1/links")
public ResponseEntity<LinkResponse> create(
        @RequestHeader("Idempotency-Key") String key,
        @Valid @RequestBody CreateLinkRequest req) {

    LinkResponse link = linkService.create(key, req);
    return ResponseEntity
        .created(URI.create(link.shortUrl()))      // 201 + Location
        .body(link);
}
```

**Redirect:**

```
@GetMapping("/{code:[0-9A-Za-z]{7}}")              // rejects bad codes early
public ResponseEntity<Void> redirect(@PathVariable String code) {
    String longUrl = linkService.resolve(code);    // cache, then database

    return ResponseEntity.status(HttpStatus.FOUND) // 302
        .location(URI.create(longUrl))
        .cacheControl(CacheControl.maxAge(60, TimeUnit.SECONDS)
            .cachePrivate())
        .build();
}
```

Notice the **regular expression in the path**: a request with the wrong length or characters never even reaches the service logic.

### Before/after: how an answer sounds

**Before**

> "There's an API to create a short URL and another to open it."

**After**

> "Creation is `POST /api/v1/links` with an idempotency key, returning 201 with the short URL, and errors like 409 for a taken alias and 429 for rate limiting. The redirect is `GET /{code}`, which returns a 302 with a short cache window, so analytics stay accurate and expired or blocked links stop working quickly. I'd validate that URLs are http or https only, reject internal addresses, and check a blocklist. Redirects and creation run as separate services, because they differ by about 100 times in traffic."

### Remember this

- **Two endpoints:** `POST /api/v1/links` (create) and `GET /{code}` (redirect).
- **Idempotency key** makes creation safe to retry. **Validate URLs strictly** (scheme, length, private addresses, blocklists).
- **302 is the usual choice** (accurate analytics, working expiry and deletion), and **301** is cheaper but caches the redirect in browsers.
- Use `404` and `410` for missing or expired links, and **reject malformed codes early**.
- **Version the management API, not the redirect path.**
- **Separate** the redirect path from the write path.

### Quick self-check

Your team wants **click analytics** and the ability to **disable a malicious link immediately**. Should the redirect be a 301 or a 302, and why?

*(Answer: **302.** A 301 is cached by browsers, so repeat clicks would skip your server (undercounting analytics) and a disabled link could keep working for a long time. A 302 sends each click through your server, so analytics are accurate and a disabled link stops working at once, especially with only a short `Cache-Control` window.)*

## Concept 4 (Part 1 of 2): Generating Short Codes, Base62, Hashing, and Counters

### The idea in one line

Every link needs a **unique 7-character code**. There are three main ways to make one: **hash the URL**, **count and encode**, or **pick randomly**. Part 1 covers the first two, and Part 2 covers the rest and the final choice.

### What a good code generator needs

| Requirement | Why |
|---|---|
| **Unique** | Two different links must never share a code |
| **Short** | 7 characters, as we decided in the estimation |
| **URL-safe** | Only letters and digits, with no `+`, `/`, or `=` |
| **Fast** | Creation should take milliseconds |
| **Works across many servers** | No single server can be the only one making codes |
| **Hard to guess** | Nobody should be able to walk through all links in order |

### The building block: Base62 encoding

Base62 turns a **number** into a **short string**, using 62 symbols:

```
0-9  (10 symbols)    a-z  (26 symbols)    A-Z  (26 symbols)    = 62
```

It works like converting to hexadecimal, but with a bigger alphabet.

#### A worked example: the number 1,000,000

```
1,000,000 ÷ 62^3 (238,328) = 4,  remainder 46,688   → digit 4
46,688    ÷ 62^2 (3,844)   = 12, remainder 560      → digit 12 = 'c'
560       ÷ 62             = 9,  remainder 2        → digit 9
2                                                    → digit 2

Result: "4c92"
```

And `125` becomes `"21"` (2 × 62 + 1).

#### How long are the codes?

| Code length | Possible codes | Notes |
|---|---|---|
| 6 | 62^6 = about 56.8 billion | Enough for 6 billion links, but tight for collisions |
| **7** | 62^7 = **3,521,614,606,208** (about 3.5 trillion) | **Our choice** |
| 8 | 62^8 = about 218 trillion | More room, one more character |

#### In Java

```
private static final String ALPHABET =
    "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";

public static String encode(long n) {
    if (n == 0) return "0";
    StringBuilder sb = new StringBuilder();
    while (n > 0) {
        sb.append(ALPHABET.charAt((int) (n % 62)));
        n /= 62;
    }
    return sb.reverse().toString();
}

public static String pad7(String s) {
    return "0".repeat(Math.max(0, 7 - s.length())) + s;
}
```

**Why Base62 and not Base64?** Base64 uses `+`, `/`, and `=`, which have special meaning in URLs. Base62 has **no special characters**, so it is safe everywhere. (Some systems use "URL-safe Base64" with `-` and `_` instead, which is also fine.)

**Base62 is just the encoder.** The real question is **where the number comes from**. That is the difference between the approaches.

### Approach 1: Hash the long URL

#### The idea

Run the long URL through a hash function (MD5 or SHA-256), then take **the first part** of the result and encode it as the code.

```
longUrl → SHA-256 → 256-bit hash → take 42 bits or so → Base62 → "aZ3k9Qx"
```

#### In Java

```
public String createCode(String longUrl, String userId) {
    for (int attempt = 0; attempt < 5; attempt++) {
        String input = longUrl + "|" + userId + "|" + attempt;
        byte[] digest = sha256(input);

        long n = ByteBuffer.wrap(digest).getLong() >>> 1;     // 63 bits
        long space = 3_521_614_606_208L;                      // 62^7
        String code = pad7(encode(n % space));

        try {
            linkRepo.insert(code, longUrl);    // unique constraint on code
            return code;
        } catch (DuplicateKeyException e) {
            // collision: this code is already taken, so retry with a new salt
        }
    }
    throw new IllegalStateException("could not generate a code");
}
```

#### The collision problem

We take only a **small slice** of the hash (about 42 bits), so **two different URLs can map to the same code**. That is a **collision**.

The chance that a **new** code is already taken equals **how full the code space is**:

| Links already stored | Chance a new code collides |
|---|---|
| 100 million | about 0.003% (1 in 35,000) |
| 1 billion | about 0.03% (1 in 3,500) |
| **6 billion** (year 5) | about **0.17%** (1 in 600) |

That sounds small, but at 100 million creates a month, around **170,000 collisions per month** would happen near the end. So you **must** handle them.

#### How to handle collisions

1. **Check the database** (a unique constraint on `code` does this safely).
2. On a collision, **add a salt** (a counter or random bit) to the input, **hash again**, and **retry**.
3. If the existing row has the **same long URL and the same owner**, simply **return it**, because that is a repeat request and not a real collision.

#### Pros and cons

| Pros | Cons |
|---|---|
| **No central counter**, so any server can generate codes on its own | **Collisions** need a check and retry on every write |
| Same input gives the same code (natural **idempotency**) | The database check adds a read or a failed insert to the write path |
| Not sequential, so codes don't reveal the **order or volume** of links | The same URL from **different users** gives the **same code**, unless you add the user to the input (which we did) |
| Works well with a simple key-value store | Collisions **rise as the space fills**, so latency and retries grow over time |
|   | Truncating a hash and checking uniqueness is **more work than it looks** |

**Never use the raw hash alone without a uniqueness check.** Truncation makes collisions certain at scale.

### Approach 2: A counter, then Base62

#### The idea

Keep a **global counter** that goes up by 1 for each new link. Encode the new number as the code.

```
Link #1            → "1"        → padded "0000001"
Link #125          → "21"       → "0000021"
Link #1,000,000    → "4c92"     → "0004c92"
Link #6,000,000,000 → "6LAze"... → about 6 characters
```

Because every number is **unique**, every code is **unique**. There are **no collisions** at all.

#### With a database sequence

```
-- PostgreSQL
CREATE SEQUENCE link_id_seq;
SELECT nextval('link_id_seq');   -- 1, 2, 3, ...
```

```
long id = jdbc.queryForObject("SELECT nextval('link_id_seq')", Long.class);
String code = pad7(encode(id));
linkRepo.insert(id, code, longUrl);
```

#### Pros and cons

| Pros | Cons |
|---|---|
| **No collisions**, ever | **A single counter** is a bottleneck and a **single point of failure** |
| **Simple** and fast to encode | **Sequential codes are guessable.** `aaaaaab` is followed by `aaaaaac`, so anyone can **scrape every link** |
| Codes stay **short** (the number of characters grows slowly) | Reveals **how many links you have** and **how fast you grow** |
| Easy to reason about | Hard to scale **across several data centers** |

#### Fixing the bottleneck: allocate ranges (batches)

The central counter is only touched **once per batch**, not once per link.

```
App server A asks the counter: "give me 10,000 IDs"  →  gets 1 to 10,000
App server B asks:             "give me 10,000 IDs"  →  gets 10,001 to 20,000

Each server hands out IDs from its own range, in memory, with no network call.
```

- The central store is hit **once per 10,000 links**, so even a database can cope.
- **If a server crashes**, its unused IDs are **lost**. That doesn't matter, because we have trillions to spare.
- The central counter should be **highly available** (a replicated database, or ZooKeeper or etcd).

#### Fixing guessability: scramble the number

Sequential IDs are the problem. We can keep the **uniqueness** of a counter but hide the order, by passing the number through a **reversible scrambling function** before encoding.

```
1  → scramble → 2,943,018,266  → Base62 → "3aKd9Pq"
2  → scramble → 1,102,774,931  → Base62 → "1xB7mRt"
3  → scramble → 3,388,205,512  → Base62 → "3kQ2vWs"
```

**Properties:**

- It is a **one-to-one (bijective) mapping**, so two different counters can **never** give the same output (no collisions).
- The outputs **look random**, so they can't be walked in order.
- Techniques: a **Feistel network**, a **multiply by a large number modulo the code space** (with a number coprime to 62^7), or a ready-made library such as **Sqids** (the successor to Hashids).

```
// The idea: multiply by a big odd number that shares no factor with 62^7, modulo 62^7
long scrambled = (id * 2_654_435_761L) % 3_521_614_606_208L;
String code = pad7(encode(scrambled));
```

(This simple multiply is easy to reverse for someone who knows the trick, so it hides order only **casually**. For stronger hiding, use a proper **Feistel cipher** with a secret key.)

### Hash vs counter: where we are so far

|   | Hash the URL | Counter + Base62 |
|---|---|---|
| Collisions | **Yes** (must check and retry) | **None** |
| Needs a central coordinator? | No | **Yes** (or range allocation) |
| Guessable? | No | **Yes**, unless scrambled |
| Repeat of the same URL | Same code (if salted the same way) | A new code each time |
| Write path | Hash, then insert, with a possible retry | Take the next number, then insert |
| Simplicity | Medium | **Simple** |
| Typical use | Small to medium systems | **Large systems** (with ranges and scrambling) |

**Direction of the answer:** at our scale, a **counter with range allocation plus scrambling** avoids collisions and coordination bottlenecks. Part 2 adds the other options (random codes and a key generation service), covers **custom aliases**, and gives the final recommendation.

### Before/after: how an answer sounds

**Before**

> "We'll hash the URL with MD5 and use the first 7 characters."

**After**

> "Hashing and truncating collides at scale. By year five, about 0.17% of new codes would already be taken, which is hundreds of thousands of collisions a month. So I'd either check a unique constraint and retry with a salt, or avoid collisions entirely with a counter encoded in Base62, handing out ranges to each server so there's no per-request coordination, and scrambling the number so codes aren't guessable in order."

### Remember this

- **Base62** (`0-9a-zA-Z`) turns a number into a URL-safe string. **7 characters give about 3.5 trillion codes.**
- **Hashing** needs no coordination, but **truncation causes collisions**, so you need a unique constraint and a retry with a salt.
- **A counter** has **no collisions**, but a single counter is a **bottleneck** and **sequential codes are guessable**.
- Fix the counter with **range allocation** (batches per server) and **scrambling** (a reversible, one-to-one mixing function).

### Quick self-check

With **6 billion** of **3.5 trillion** possible codes already used, roughly how often does a **randomly chosen** new code collide, and what do you do when it happens?

*(Answer: about **0.17%** of the time (6 billion ÷ 3.5 trillion), or roughly 1 in 600. Handle it with a **unique constraint** on the code, and on a conflict **retry with a different salt** (or a new random value), unless the existing row is the same link for the same owner.)*

## Concept 4 (Part 2 of 2): Random Codes, a Key Generation Service, Snowflake IDs, Custom Aliases, and the Final Choice

### The idea in one line

Part 1 gave us **hashing** (collisions) and **counters** (guessable). Part 2 adds **random codes** and a **key generation service** (the two other common answers), explains why **Snowflake IDs** don't fit here, handles **custom aliases**, and ends with a **recommendation**.

### Approach 3: Random codes

#### The idea

Pick **7 random Base62 characters** with a secure random generator, and insert. If the code already exists, pick another.

```
public String createCode(String longUrl) {
    SecureRandom rnd = new SecureRandom();
    for (int attempt = 0; attempt < 5; attempt++) {
        StringBuilder sb = new StringBuilder(7);
        for (int i = 0; i < 7; i++) {
            sb.append(ALPHABET.charAt(rnd.nextInt(62)));
        }
        String code = sb.toString();
        try {
            linkRepo.insert(code, longUrl);   // unique constraint on code
            return code;
        } catch (DuplicateKeyException e) {
            // taken: try another random code
        }
    }
    throw new IllegalStateException("could not generate a code");
}
```

#### Pros and cons

| Pros | Cons |
|---|---|
| **No coordination** between servers | **Collisions** happen, and grow as the space fills (about 0.17% at 6 billion links) |
| **Not guessable**, because there is no order | Every create may need a **retry**, so write latency isn't constant |
| Very simple code | The uniqueness check hits the database on **every** create |
| No central point of failure | At very high fill levels, retries multiply |

Random codes are basically the same as hashing, but without the "same URL gives the same code" property.

### Approach 4: A Key Generation Service (KGS)

#### The idea

**Pre-generate** unique codes **ahead of time**, and store them in a table. When a server needs a code, it **takes one that is unused**. The uniqueness problem is solved **once, offline**, instead of on every create.

```
Offline job:     generate random 7-char codes
                 → insert into key_pool (unique) → status FREE
App server:      "give me 1,000 codes" → KGS hands out FREE codes
                 → marks them ASSIGNED
App server:      hands them out from memory, one per new link
```

#### How it looks

**Tables**

```
key_pool(code PRIMARY KEY, status)       -- FREE or ASSIGNED
links(code PRIMARY KEY, long_url, ...)   -- the real data
```

**Handing out a batch safely (PostgreSQL):**

```
UPDATE key_pool
SET status = 'ASSIGNED'
WHERE code IN (
    SELECT code FROM key_pool
    WHERE status = 'FREE'
    LIMIT 1000
    FOR UPDATE SKIP LOCKED
)
RETURNING code;
```

`FOR UPDATE SKIP LOCKED` lets several app servers take **different** batches at the same moment, without waiting on each other and without ever getting the same code twice.

#### Flow of a create

```
1. App server keeps about 1,000 codes in memory
2. A create arrives → pop a code (no network call, no collision possible)
3. Insert the link with that code
4. When the in-memory pool drops below a threshold (for example, 200),
   fetch another batch
```

#### Pros and cons

| Pros | Cons |
|---|---|
| **No collisions at runtime** | An **extra component** to build, run, and monitor |
| **Very fast creates** (a memory pop) | The KGS can be a **single point of failure** (reduce with replicas and local buffers) |
| **Unguessable**, because the codes were generated randomly | **Lost codes** if a server crashes with unused codes in memory (harmless, because the space is huge) |
| Uniqueness is handled **once**, in a controlled batch job | The pool must be **refilled** ahead of demand |

#### Keeping it safe

| Concern | Answer |
|---|---|
| **Server crashes with 1,000 codes in memory** | Those codes are **lost**. 1,000 of 3.5 trillion is nothing |
| **KGS goes down** | App servers keep creating links from their **local buffers** for a while. Run the KGS **replicated** |
| **Pool runs low** | **Alert** and refill. Generate far ahead of demand (for example, 100 million codes is only about 700 MB of strings) |
| **Duplicates inside the pool** | The **primary key** on `key_pool` rejects them when generating |
| **Two servers get the same code** | `SKIP LOCKED` and atomic assignment prevent it |

### A tempting option that doesn't fit: Snowflake IDs

Snowflake-style IDs (Day 1 and Day 5) are unique **without any coordination**:

```
| 41 bits: timestamp | 10 bits: machine | 12 bits: sequence |
```

They are great for **internal primary keys**. But for **short codes**, they are a poor fit:

| Problem | Why |
|---|---|
| **Too long** | A 64-bit ID needs about **10 to 11 Base62 characters**, not 7 |
| **Time-ordered** | Codes created around the same time look **similar**, so they are guessable |
| **We can't truncate** | Cutting the ID shorter **destroys uniqueness** |

**Good use:** a Snowflake ID as the **internal row ID** (clustered primary key from Day 3), with the **short code stored as a separate unique column**.

### Custom aliases

#### The requirement

A user asks for `sho.rt/my-sale`.

#### Rules to set

| Rule | Why |
|---|---|
| **Allowed characters** (letters, digits, `-`, `_`) | URL-safe |
| **Length limits** (for example, 4 to 30) | Avoid abuse and empty values |
| **Case handling** (decide: case-insensitive, or case-sensitive) | `Sale` and `sale` should not be two different links by accident |
| **Reserved words** (`api`, `admin`, `login`, `health`, `static`) | Don't clash with our own paths |
| **Blocklist** (offensive words, brand names you can't allow) | Moderation and abuse |

#### Uniqueness: let the database decide

**Two users claim** **`my-sale`** **at the same moment.** Don't check, then insert (a race). Insert, and let the **unique constraint** pick the winner.

```
try {
    linkRepo.insert(alias, longUrl, userId);     // unique constraint on code
} catch (DuplicateKeyException e) {
    throw new ConflictException("ALIAS_TAKEN");  // 409
}
```

This write must go to the **leader**, because uniqueness needs **strong consistency** (Day 4).

#### Clashes between aliases and generated codes

An alias could equal a code that the generator will produce **later** (for example, a user picks `aZ3k9Qx`).

| Option | How it works |
|---|---|
| **One shared table and one unique constraint** | A clash is rejected at insert. If a **generated** code hits an existing alias, **take another code** |
| **Separate namespaces** | For example, generated codes are exactly 7 characters, and aliases must be a **different length** or contain a hyphen, so they can never match |

The simplest is **one shared unique constraint**, with the generator retrying on a conflict (rare, with a 3.5 trillion space).

### All four approaches side by side

|   | Hash | Counter + scramble | Random | Key generation service |
|---|---|---|---|---|
| **Collisions** | Yes (retry) | **None** | Yes (retry) | **None at runtime** |
| **Coordination** | None | Range allocator | None | KGS component |
| **Guessable?** | No | No (if scrambled) | No | No |
| **Create speed** | Hash plus insert (and retries) | **Fast** (in-memory range) | Insert (and retries) | **Fast** (memory pop) |
| **Extra infrastructure** | None | A counter store | None | A KGS and a key pool |
| **Same URL gives same code?** | Yes | No | No | No |
| **Complexity** | Low | Medium | **Lowest** | Medium to high |
| **Best for** | Small systems | **Large systems** | Small to medium | Large systems, strict latency |

### The final recommendation for our design

**Primary choice: a counter with range allocation, scrambled into a 7-character Base62 code.**

```
1. A small replicated store (a database sequence, ZooKeeper, or etcd)
   hands out ID ranges
2. Each app server takes a range (for example, 10,000 IDs) and uses it from memory
3. For each new link:  id = next ID in my range
                       code = pad7(base62(scramble(id)))
4. Insert (code is the primary key)   ← the unique constraint stays as a safety net
```

Why this one:

- **No collisions**, so writes are predictable.
- **No per-request coordination**, since the central store is hit once per 10,000 links.
- **Unguessable codes**, thanks to scrambling.
- **Only a small extra component**, and it fits comfortably at 40 writes per second.

**The honest alternative:** if the interviewer pushes for **strict write latency and no collisions** without worrying about extra components, a **Key Generation Service** is just as good, and many strong answers pick it. Either is fine, as long as you can **explain the trade-offs** and **keep the unique constraint as a safety net**.

**Also say:**

- Keep a **unique constraint on** **`code`** no matter what (defence in depth).
- **Custom aliases** go through the same table and constraint, with a `409` on a clash.
- **Never rely on a truncated hash alone.**

### Before/after: how an answer sounds

**Before**

> "I'll generate a random 7-character string for each link."

**After**

> "I'd avoid per-request collision handling. Each app server leases a range of 10,000 IDs from a small replicated counter store, takes the next ID from memory, scrambles it with a reversible function so codes aren't sequential, and Base62-encodes it into 7 characters. The code is the primary key with a unique constraint as a backstop. A server crash just wastes part of its range, which is irrelevant out of 3.5 trillion. Custom aliases use the same unique constraint, so the database decides races, and a conflict returns a 409."

### Remember this

- **Four ways to make a code:** hash, counter, random, and pre-generated keys (KGS).
- **Random and hash** need collision handling. **Counter and KGS** avoid collisions.
- **KGS** solves uniqueness **once, offline**, and hands out batches with `FOR UPDATE SKIP LOCKED`.
- **Snowflake IDs** are great as **internal IDs**, but too long and too ordered for short codes.
- **Custom aliases:** validate, reserve words, and let the **unique constraint** settle races (`409` on a clash).
- **Our pick:** counter with ranges plus scrambling, with a unique constraint as the safety net.

### Quick self-check

An app server holding **5,000 unused codes** from a range (or a KGS batch) crashes. Is anything broken, and why or why not?

*(Answer: **No.** Those codes are simply never used, which is fine because 5,000 out of 3.5 trillion is negligible. No link is affected, and no code can be handed out twice, because ranges and batches are assigned atomically.)*

### Concept 4 recap: Generating Short Codes (both parts)

| Part | Key point |
|---|---|
| 1. Base62, hashing, counters | Base62 gives 3.5 trillion codes in 7 characters. Hashing collides, counters are guessable. Fix counters with ranges and scrambling |
| 2. Random, KGS, aliases, choice | Random and hash need retries. A KGS pre-generates keys. Snowflake is too long. Aliases rely on a unique constraint. We choose counter ranges plus scrambling |

## Concept 5 (Part 1 of 2): Database Choice and Schema

### The idea in one line

Choose the database **from the access patterns**, not from habit. For a URL shortener, almost everything is **"get one row by its code."**

### Step 1: List the access patterns (Day 4 skill)

| # | Operation | Frequency | What it needs |
|---|---|---|---|
| 1 | **Redirect:** find the long URL for a code | **About 4,000 per second** (peak 8,000) | A key lookup, p99 under 100 ms |
| 2 | **Create:** insert a new link | About 40 per second | A **unique** code, strongly consistent |
| 3 | **Custom alias:** claim a name | Rare | A unique insert, where the **database decides races** |
| 4 | **List my links** | Occasional | By user, newest first, with **cursor pagination** |
| 5 | **Get, disable, or delete one link** | Occasional | By code |
| 6 | **Find expired links** to clean up | Background job | By expiry time |
| 7 | **Click analytics** | **About 4,000 events per second** | A different kind of workload (we'll separate it) |

**What is missing from this list:** joins, multi-row transactions, and complex queries. The core data is **simple, huge, and read by key**.

### Step 2: Walk through the Day 4 checklist

| Question | Answer for the URL shortener |
|---|---|
| Strong transactions across several records? | **No.** One row per link |
| Highly relational data with joins? | **No** |
| Are the queries fixed and known? | **Yes.** Almost entirely lookup by code |
| How big is the scale, really? | **40 writes per second, 8,000 reads per second at peak (most served by cache), about 3 TB in 5 years** |
| Is the data shape flexible? | **No**, it is a simple, fixed record |
| One dominant simple access pattern? | **Yes: get by key** |
| How bad is stale data? | Uniqueness at creation must be **exact**. A short delay after a deletion is acceptable |
| Can the team run it? | A smaller, known technology is better |

**Reading the answers:** the access pattern is a **perfect key-value fit**, but the **scale is modest**. So both a relational database and a key-value store work.

### Step 3: The two good options

#### Option A: A relational database (PostgreSQL or MySQL)

| Pros | Cons |
|---|---|
| **Strong uniqueness** with a primary key, and the database settles alias races | One machine tops out eventually, so **sharding** must be added by hand |
| Easy secondary indexes for "list my links" and expiry | 6 billion rows needs **partitioning** and care |
| Familiar, with great tooling and backups | Scaling writes later is harder |
| Handles our 40 writes per second with ease |   |

#### Option B: A key-value or wide-column store (DynamoDB, Cassandra)

| Pros | Cons |
|---|---|
| Built to **scale out** by key (hash partitioning is automatic) | Secondary access patterns ("list my links") need an **index table** (a GSI in DynamoDB) |
| **Single-digit millisecond** reads at any size | Strong consistency has a cost, or needs options (such as conditional writes) |
| **Built-in TTL** for expiry (DynamoDB) | Weaker ad-hoc queries and reporting |
| Less operational work if managed | Vendor lock-in with managed services |

#### Comparison

|   | Relational (PostgreSQL) | Key-value (DynamoDB) |
|---|---|---|
| Redirect lookup by code | Primary key lookup | Partition key lookup |
| Unique code at create | Primary key and unique constraint | Conditional write (`attribute_not_exists(code)`) |
| List links by user | A normal secondary index | A global secondary index |
| Expiry | `expires_at` plus a cleanup job | **Native TTL** |
| Scaling to 6 billion rows | Partition and shard | **Automatic** |
| Operations | You run it (or use a managed service) | Fully managed |
| Ad-hoc queries | **Easy** | Hard |

### Our choice

**Start with a relational database (PostgreSQL), with a leader and read replicas, and design the key so we can shard by a hash of the code later.**

**Why:**

1. **Simplicity and strong uniqueness.** One unique primary key makes "never give two links the same code" a database guarantee.
2. **The scale doesn't force NoSQL.** At 40 writes per second, and with a cache absorbing most reads, one well-tuned database is comfortable.
3. **Flexible queries stay available** (listing links, finding expired ones, support lookups).
4. **A clear growth path:** when data or writes outgrow one machine, **shard by** **`hash(code)`** (Day 5), and most queries stay single-shard.

**The honest alternative (say this out loud):** "A key-value store like DynamoDB is an equally good fit, because the access pattern is get-by-key. It gives automatic scaling, native TTL, and conditional writes for uniqueness. I'd choose it if we were on AWS and wanted the least operations work."

Interviewers care that you **chose by access pattern, named the alternative, and gave the reason**. Either answer is right.

### Step 4: The schema

#### The main table

```
CREATE TABLE links (
  code        VARCHAR(30)  PRIMARY KEY,       -- 7 generated chars, or a custom alias
  long_url    TEXT         NOT NULL,
  user_id     BIGINT,                         -- NULL for anonymous links
  created_at  TIMESTAMPTZ  NOT NULL DEFAULT now(),
  expires_at  TIMESTAMPTZ,                    -- NULL = never expires
  status      SMALLINT     NOT NULL DEFAULT 0,  -- 0 active, 1 disabled, 2 blocked
  deleted_at  TIMESTAMPTZ                     -- soft delete (Day 3)
);
```

#### Why these choices

| Choice | Reason |
|---|---|
| **`code`** **is the primary key** | The **hot path** (redirect) is a lookup by code, so the primary key index serves it in one step, and the key is unique by definition |
| **`VARCHAR(30)`, not** **`CHAR(7)`** | Custom aliases can be longer than generated codes |
| **`status`** **column** | Lets us **disable or block** a link instantly without deleting it |
| **`deleted_at`** **(soft delete)** | Keeps history for abuse investigations, and allows undo. Remember the partial-index rules from Day 3 |
| **`expires_at`** | Checked on read, and cleaned up by a background job (covered in a later concept) |
| **`TEXT`** **for the URL** | URLs can be long, and we limit them in the API (about 2,048 characters) |
| **No clicks column on this table** | Updating a counter on every redirect would create **hot rows** and **4,000 writes per second**. Analytics go elsewhere |

#### The redirect query

```
SELECT long_url, expires_at, status
FROM links
WHERE code = 'aZ3k9Qx'
  AND deleted_at IS NULL;
```

One **primary key lookup**, about a millisecond, and the cache means we rarely run it.

#### Secondary indexes (only the ones we need)

**List a user's links, newest first (cursor pagination from Day 2):**

```
CREATE INDEX idx_links_user
ON links (user_id, created_at DESC, code)
WHERE deleted_at IS NULL;
```

**Find expired links for cleanup (a partial index, so it stays small):**

```
CREATE INDEX idx_links_expiry
ON links (expires_at)
WHERE expires_at IS NOT NULL AND deleted_at IS NULL;
```

Remember Day 3: **every extra index slows writes and uses space**. We add only these two, and the table stays write-light anyway.

#### A note on the clustered key (Day 3, Part 4)

Our codes are **scrambled**, so inserts land at **random places** in the primary key index. In a **clustered** engine such as MySQL InnoDB, that can cause page splits and fragmentation. At **40 writes per second** this is **not a problem**. If write rates were far higher, we would:

- Cluster on a compact, increasing internal ID (from the range allocator), and keep `code` as a **unique secondary index**, or
- Accept the cost, since the cache handles reads.

(In **PostgreSQL**, tables are heaps, and the random inserts only touch the index, so it is even less of a concern.)

#### The analytics write path is separate

Clicks are **4,000 events per second**, which is **100 times the link creation rate**. Don't write them to `links`.

```
Redirect service → publishes a click event (code, time, country, user agent) → Kafka
                 → consumer aggregates → analytics store (counts per code per hour)
```

The redirect stays fast, because publishing an event is asynchronous. Counts are **eventually consistent**, which we agreed is fine. (A later concept covers it.)

### The same design on DynamoDB (for completeness)

```
Table: links
  Partition key:  code  (string)
  Attributes:     long_url, user_id, created_at, expires_at (TTL), status

GSI: user_links
  Partition key:  user_id
  Sort key:       created_at

Create (unique):
  PutItem with ConditionExpression "attribute_not_exists(code)"
Redirect:
  GetItem by code (optionally ConsistentRead)
Expiry:
  Enable TTL on the expires_at attribute, and DynamoDB deletes items for you
```

### Before/after: how an answer sounds

**Before**

> "We'll store the links in a database, probably MongoDB since it scales."

**After**

> "The hot path is a lookup by code, and the data is a simple row, with no joins or multi-row transactions. At about 40 writes per second and 3 terabytes over five years, a relational database fits. I'd use PostgreSQL with the code as the primary key, so uniqueness is a database guarantee and the redirect is one index lookup, plus a leader with read replicas. Secondary indexes cover listing a user's links and finding expired ones. Click events go to Kafka rather than the links table. A key-value store like DynamoDB would be an equally good fit, and I'd consider it if we wanted managed automatic scaling and native TTL."

### Remember this

- **List the access patterns first.** The URL shortener is **get by code**, with no joins and no multi-row transactions.
- **Both SQL and key-value fit.** Pick one, **justify it**, and **name the alternative**.
- **`code`** **as the primary key** gives uniqueness and a one-step redirect lookup.
- Add only the **secondary indexes you need** (list by user, find expired), and use **partial indexes**.
- **Keep click counting off the main table.** It is a separate, high-volume event stream.
- Scrambled codes mean random inserts. That is fine at 40 writes per second.

### Quick self-check

Why is it a bad idea to keep a `click_count` column on the `links` table and increment it on every redirect?

*(Answer: Redirects arrive at about **4,000 per second**, so the counter would cause **4,000 writes per second** on the table, with **hot rows** for popular links and slower redirects. Instead, publish click events asynchronously (for example to Kafka) and aggregate them into a separate analytics store.)*

## Concept 5 (Part 2 of 2): Replication, Sharding, and How the Data Layer Grows

### The idea in one line

Don't build the final architecture on day one. **Start with one primary and replicas, and shard by a hash of the code only when measurements say you must.** Because we chose `code` as the key, that move stays easy.

### The growth ladder (Day 5)

| Step | What you do | Trigger |
|---|---|---|
| 1 | **One primary + read replicas**, across availability zones | Day one |
| 2 | **Cache** the hot links (Part 2 of this design) | Reads grow |
| 3 | **Scale up** the primary (more CPU, RAM, fast disks) | CPU or I/O is busy |
| 4 | **Shard by** **`hash(code)`** | Data or writes outgrow one machine |
| 5 | **Multi-region replicas** | Users spread worldwide |

Many designs never need step 4. We show the path so you can **say how it would grow**.

### Step 1: Primary + replicas

```
                 writes (create, alias, disable)
Create API ─────────────────────────→  Primary
                                          │  replication
                               ┌──────────┴──────────┐
                               ↓                     ↓
Redirect service ──reads──→  Replica 1           Replica 2
(on a cache miss)            (zone A)            (zone B)
```

#### Does one primary cope? Check the numbers

```
Peak reads:        8,000 per second
Cache hit ratio:   95%   (Day 6: hot links repeat a lot)
Reads reaching the database:  8,000 × 5% = 400 per second
Writes:            about 100 per second at peak
```

**400 key lookups per second** is tiny for a database, and the replicas share it. One primary and two replicas are **comfortable**.

#### Storage: does 3 TB fit?

Yes, on one large instance with fast disks. But a 3 TB node is **slower to back up, restore, and rebuild a replica**, and a failure takes longer to recover from. This (not raw speed) is usually the reason teams shard.

### The replication catch: a new link must work immediately

This is a **subtle and very testable** problem.

```
1. User creates sho.rt/aZ3k9Qx  → written to the PRIMARY
2. User pastes it into a chat, and a friend clicks it 50 ms later
3. The redirect reads a REPLICA that hasn't received the row yet
4. 404 Not Found!  (and if we cached that 404, it stays broken for a while)
```

This is **replication lag** and the read-your-writes problem from Days 4 and 5.

#### Fixes (use two of them)

| Fix | How it works |
|---|---|
| **Write to the cache on create** | After inserting, **put the code and URL in the cache** right away (the write-through idea from Day 6). The first click is a cache hit, and never reaches a replica |
| **Fall back to the primary on a miss** | If a replica says "not found" for a code that **looks valid**, ask the **primary** once before returning 404. Real 404s are rare, so the extra reads are cheap |
| **Don't negative-cache for long** | A "not found" entry must have a **very short TTL** (a few seconds), or a link that was just created looks missing |
| **Bloom filter updates** | If we use a Bloom filter for penetration (Day 6), **add the new code on create** |

#### Durability: don't lose a link we confirmed

Our requirement was **never lose a created link**. With plain asynchronous replication, a primary crash right after a confirm could lose the newest rows.

- Use **semi-synchronous replication** (Day 5): at least one replica in another zone has each write before we reply "201 Created."
- A managed service with multi-zone storage (for example Aurora or Cloud SQL high availability) gives similar protection.
- On failover, **promote the most up-to-date replica**, and **fence off** the old primary.

### Step 4: Sharding by hash of the code

#### When to shard

| Signal | Meaning |
|---|---|
| Data approaches **a few TB** per node | Backups, restores, and replica rebuilds get slow |
| **Write rate** nears what one primary can do | Not our case at 100 per second, but the plan should exist |
| Maintenance windows get risky | Smaller shards fail and recover faster |

#### The shard key: hash(code)

Checklist from Day 5:

| Quality | `code` |
|---|---|
| **High cardinality** | 6 billion distinct values |
| **Even distribution** | Codes are already scrambled, and hashing makes it even better |
| **Matches the main queries** | Redirect, create, alias claim, disable, and delete all **have the code** |
| **Stable** | A code never changes |
| **No hot values** | Mostly yes, with one exception (a viral link, handled by the cache) |

**The best property:** the same code **always** maps to the same shard. So:

- The redirect asks **exactly one shard**.
- **Uniqueness still holds**, because two identical codes can only ever meet on the same shard, where the primary key rejects the duplicate. No cross-shard uniqueness check is needed. (A custom alias claim also goes to one shard.)

#### Many logical shards, few physical nodes (Day 5, fixed partitions)

Create **many more logical shards than machines**, so adding machines later moves **whole shards**, not individual keys.

```
logical shards:   256            (hash(code) % 256)
physical nodes:   16 at first    (16 logical shards on each)

6 billion rows ÷ 256 shards  ≈  23 million rows, about 12 GB each
Per physical node: about 16 × 12 GB  ≈  190 GB
```

When a node gets full, add machines and **move some logical shards** to them (copy, catch up, verify, switch, clean up). No key ever changes shard.

#### The routing code

```
private static final int LOGICAL_SHARDS = 256;

public DataSource shardFor(String code) {
    int logical = Math.floorMod(hash(code), LOGICAL_SHARDS);
    return shardMap.get(logical);          // small map: logical shard → physical node
}

public String resolve(String code) {
    return new JdbcTemplate(shardFor(code)).queryForObject(
        "SELECT long_url FROM links WHERE code = ? AND deleted_at IS NULL",
        String.class, code);
}
```

The **shard map** is small, so it is cached in every app server and refreshed when it changes (or you let a layer like **Vitess** or **Citus** do the routing). Each physical shard has its **own primary and replicas**.

### What gets harder after sharding (Day 5, cross-shard queries)

| Query | Problem | Fix |
|---|---|---|
| **List a user's links** | `user_id` isn't the shard key, so it would hit **every shard** (scatter-gather) | Keep a small **user index** table, sharded by `user_id`, holding `(user_id, created_at, code)`. Fill it through the **outbox** or events (eventually consistent), then fetch each link by code |
| **Find expired links** | Needs every shard | **Each shard runs its own cleanup job locally.** No cross-shard query needed |
| **Reports ("top 100 links")** | Touches everything | Use the **analytics store**, not the production shards |
| **Count all links** | Every shard | Keep an **approximate counter**, or sum per-shard counts occasionally |
| **Ad-hoc support lookups** | By code works. By long URL doesn't | A search index, or a lookup table if really needed |

```
Create flow after sharding:
  1. Choose the code (counter range + scramble)
  2. shard = hash(code) → insert into that shard's primary
  3. Outbox event → update the user index and the cache
```

### Hot links (a hot key, Day 5)

One **viral link** gets millions of clicks, and it all lands on **one shard**, because that code lives in one place.

**The fix is not in the database.** It is in the layers in front of it:

- A **local in-process cache** on every redirect server (spreads the load across all servers).
- **Redis** for shared caching.
- A **CDN** for very hot public redirects (with a short TTL, and care about 302 vs 301).
- (Part 2 of this design covers all of it.)

By the time a request reaches the database, the **hit ratio** has removed almost all the heat.

### Step 5: Multi-region (when users are global)

```
        Region A (primary)                Region B (replica)
   Create API → Primary  ──── async ────→  Replica
                                              ↑
                       Redirect service in Region B reads here (and its own cache)
```

- **Redirects** (the huge read path) are served from the **nearest region's cache and replica**, for low latency.
- **Creates** go to the **home region's primary**.
- **The catch:** a link created in region A may not have reached region B yet. Use the same fix as before: **write to the cache** (including a regional cache fill through an event), and **fall back to the primary region** on a miss.
- **A key-value store with global tables** (such as DynamoDB Global Tables) does this replication for you, with conflict rules. Conflicts are unlikely here, because **codes are unique**.

### Failure modes of the data layer

| Failure | Effect | Handling |
|---|---|---|
| **Replica dies** | Less read capacity | Other replicas and the cache carry on. Rebuild it |
| **Primary dies** | Creates fail briefly | **Automatic failover** to the most up-to-date replica, with fencing. Redirects keep working from replicas and the cache |
| **A whole shard unavailable** | Only its codes (about 1/256 of links per logical shard) fail | The cache keeps hot links alive. Replicas and failover recover it |
| **Replication lag spike** | New links look missing | Cache write on create, and primary fallback on a miss |
| **Disk full** | Writes fail | Alerts, partitioning, and cleanup of expired rows |
| **Bad migration or deletion** | Data loss | **Backups and point-in-time recovery**, soft delete, and a tested restore |

**Remember:** replication is **not** a backup (Day 5). Keep **automated backups and point-in-time recovery**, and **test the restore**.

### Putting the data layer together

```
                    ┌─────────────────────────────────────────┐
Create API  ──────→ │ hash(code) → logical shard → Primary     │
                    │      each shard: 1 primary + replicas    │
Redirect ──cache──→ │ cache miss → replica (fallback: primary) │
                    └─────────────────────────────────────────┘
          outbox → user-index table, cache fill, Bloom filter
          click events → Kafka → analytics store (separate)
```

### Before/after: how an answer sounds

**Before**

> "We'll shard the database when it gets big."

**After**

> "We start with one PostgreSQL primary and two replicas across zones, with semi-synchronous replication so a confirmed link isn't lost. With a 95% cache hit ratio, only about 400 reads per second reach the database, so that's comfortable. The risk is replication lag making a brand-new link look missing, so creation writes the link to the cache, and a replica miss falls back to the primary. If data approaches a few terabytes, we shard by a hash of the code across 256 logical shards on a handful of nodes, so redirects, creates, and alias claims are all single-shard, and uniqueness still holds. 'List my links' becomes a lookup by user ID through a small index table filled by events, and reports come from the analytics store rather than the shards."

### Remember this

- **Start simple:** one primary, replicas, and a cache. Shard **only when measurements say so**.
- **Replication lag** can make a new link look missing, so **write to the cache on create**, **fall back to the primary on a miss**, and keep negative caching very short.
- **Use semi-synchronous replication** so a confirmed link is never lost.
- **Shard by** **`hash(code)`**, using many **logical shards on few nodes**. Every core operation stays **single-shard**, and **uniqueness still holds**.
- **After sharding**, "list my links" needs a **user index table**, expiry cleanup runs **per shard**, and reports go to a **warehouse**.
- **Hot links** are solved by **caches and the CDN**, not by the database.
- **Backups and a tested restore** are separate from replication.

### Quick self-check

After sharding by `hash(code)`, a user opens "My links," which lists their links newest first. Why is this slow, and what is the fix?

*(Answer: `user_id` isn't the shard key, so the query has to ask **every shard** (scatter-gather). Keep a small **user index table** sharded by `user_id`, holding `(user_id, created_at, code)`, filled through events or the outbox. Then one shard returns the user's codes, and the links are fetched by code.)*

### Concept 5 recap: Database Choice, Schema, and Scaling (both parts)

| Part | Key point |
|---|---|
| 1. Choice and schema | The access pattern is get-by-code. PostgreSQL (or DynamoDB) fits. `code` is the primary key, with only the secondary indexes we need, and clicks stay off the main table |
| 2. Replication and sharding | Start with a primary and replicas. Handle replication lag for new links. Shard by `hash(code)` with many logical shards. Fix cross-shard queries with an index table, and hot links with caches |

## Concept 6 (Part 1 of 2): The Redirect Path and Its Cache Design

### The idea in one line

Redirects are **99% of the traffic**, so the design succeeds or fails here. The goal is that **almost no redirect ever reaches the database**.

### The job of the redirect path

| Item | Value (from our estimate) |
|---|---|
| Traffic | About **4,000 per second**, peaking at about **8,000** |
| Latency goal | **p99 under 100 ms** (we aim for 10 to 20 ms on our side) |
| Availability goal | **99.99%** |
| Work per request | Look up one code, and return a `302` |

It is a **pure key lookup**: `code → long URL`. That is the easiest kind of workload to cache.

### A helpful fact: links are immutable

Once a short link is created, **its long URL never changes**. Only its **status** can change (active, disabled, blocked, expired, or deleted).

Why this matters:

- The cached value **can't become wrong** because the destination changed.
- We only need to worry about **status changes**, and those are rare.
- So we can cache **confidently, for a long time**, as long as we handle status changes quickly.

(If we allowed editing a link's destination, we would need invalidation on every edit. Saying "links are immutable" in the interview is a **design simplification worth stating out loud**.)

### The layers, from the user to the database

```
Browser  ──→  (optional) CDN  ──→  Load balancer  ──→  Redirect service
                                                          │
                                         1. local cache (in the process)
                                         2. Redis (shared)
                                         3. database replica (on a miss)
```

| Layer | Hit speed | What it holds | Notes |
|---|---|---|---|
| **Browser** | 0 ms | A repeat click, for the `Cache-Control` window | Only works if we allow it (Part 2 covers the 301 and 302 trade-off) |
| **CDN** (optional) | 5 to 30 ms | Very hot redirects at the edge | Short TTL (Part 2) |
| **Local cache** (Caffeine) | About 1 µs | The hottest links on **this server** | No network call |
| **Redis** | About 0.5 to 1 ms | The hot 20% of links, **shared** by all servers | The main cache |
| **Database replica** | About 3 to 10 ms | Everything | Only on a miss |

### What to cache, and how big it is

**Key:** `l:{code}` (for example `l:aZ3k9Qx`)

**Value:** the long URL, the expiry time, and the status, packed compactly.

```
l:aZ3k9Qx  →  "https://www.shop.com/products/phones?id=88231|1798761600|0"
              (long URL | expires-at as epoch seconds | status)
```

**Size:** the earlier estimate was **about 35 GB** for the hot 20% (70 million entries at 500 bytes, an upper bound). The cached value is smaller than the full row (no owner, timestamps, and so on), about **250 bytes**, so:

```
70 million entries × about 250 bytes ≈ 17 GB   (plus overhead, maybe 25 to 30 GB)
```

That fits on **one large Redis node**, but for **high availability and headroom** we use a **small cluster with replicas** (Day 6).

### The read flow (cache-aside, from Day 6)

```
1. Validate the code           (7 characters, Base62; otherwise 404 at once)
2. Local cache hit?            → check expiry and status → 302
3. Redis hit?                  → store in local cache → check → 302
4. Database replica hit?       → store in Redis and local → check → 302
5. Replica miss?               → ask the PRIMARY once (replication lag, see Part 5.2)
6. Still not found?            → short negative cache entry → 404
```

#### In code (Java)

```
public Optional<LinkInfo> resolve(String code) {
    // cheap rejection of bad codes
    if (!CODE_PATTERN.matcher(code).matches()) return Optional.empty();

    LinkInfo info = localCache.getIfPresent(code);                 // 1. in-process
    if (info == null) {
        info = redis.get("l:" + code);                             // 2. shared cache
        if (info == null) {
            info = replicaRepo.findByCode(code);       // 3. database replica
            if (info == null) info = primaryRepo.findByCode(code); // 4. lag fallback
            if (info != null) {
                redis.set("l:" + code, info, ttlWithJitter(info)); // fill Redis
            } else {
                // short negative cache
                redis.set("l:" + code, NOT_FOUND, Duration.ofSeconds(5));
                return Optional.empty();
            }
        }
        localCache.put(code, info);                                // fill local
    }

    if (info == NOT_FOUND || !info.isActive() || info.isExpired(now())) {
        // check status and expiry EVERY time
        return Optional.empty();
    }
    return Optional.of(info);
}
```

**Always check** **`status`** **and** **`expires_at`** **on every read**, even for a cache hit. A cached entry must never keep an expired or blocked link alive.

### Choosing the TTLs

| Cache | TTL | Why |
|---|---|---|
| **Local cache** | **30 to 60 seconds**, with a size limit (for example 100,000 entries, TinyLFU) | Short, so a status change (disable or block) reaches every server within about a minute, even if a broadcast is missed |
| **Redis** | **1 to 24 hours** with **jitter**, **but never past** **`expires_at`** | The data is immutable, so a long TTL is safe. Jitter prevents an avalanche (Part 2) |
| **Negative cache** (404) | **A few seconds** | A just-created link must not look missing (replication lag) |
| **Browser** | **0 to 60 seconds** (`Cache-Control: private, max-age=60`) | Keeps repeat clicks fast, and lets a disabled link stop quickly |

```
Duration ttlWithJitter(LinkInfo info) {
    long base = 6 * 3600;                                        // 6 hours
    // plus or minus 15 minutes
    long jitter = ThreadLocalRandom.current().nextLong(-900, 900);
    // Long.MAX if it never expires
    long untilExpiry = info.secondsUntilExpiry();
    return Duration.ofSeconds(Math.min(base + jitter, untilExpiry));
}
```

### Invalidation: when a link's status changes

Cases: the owner **deletes** it, an admin **blocks** it as malicious, or it **expires**.

| Case | Action | How fast must it be? |
|---|---|---|
| **Expires** | Handled by the `expires_at` check and the TTL cap | Exact, with no invalidation needed |
| **Deleted by the owner** | Delete the Redis key, and broadcast to local caches | Within about a minute is fine |
| **Blocked as malicious** | Same, but treat it as **urgent**: delete the key, broadcast immediately, and keep the local TTL short | As fast as possible (seconds) |

**The broadcast (from Day 6):**

```
Management service → DB update → outbox event → Kafka (or Redis Pub/Sub)
   → every redirect server: localCache.invalidate(code)
   → consumer:              redis.delete("l:" + code)
```

**The safety nets:**

1. A **short local TTL** (30 to 60 seconds), because a broadcast can be missed.
2. A **Redis delete** that is retried through the outbox, so it is never forgotten.
3. A **short browser cache window**, so a blocked link stops quickly for repeat visitors.

**Result:** the **maximum time a blocked link keeps working is about a minute**, and usually a few seconds. For a hard emergency (a phishing campaign), keep a small **blocklist** that every redirect server checks **before** the cache, refreshed every few seconds.

### Sizing the redirect tier

Redirect servers are **stateless** (Day 5: any server can answer any request), so we scale **out**.

```
Peak traffic:               8,000 requests per second
Cost per request:           mostly a cache lookup, about 0.1 to 1 ms of CPU
One small instance:         comfortably 2,000 to 5,000 requests per second
Instances needed at peak:   about 3, so run 6 to 10 for headroom and zone failure
```

| Design choice | Why |
|---|---|
| **Stateless servers** behind a **load balancer** (L7), health-checked | Any server can fail with no impact |
| **At least 3 availability zones** | A zone failure removes only a third of capacity |
| **Autoscale on CPU and request rate** | Absorbs spikes (a viral link) |
| **Small connection pools and tight timeouts** | If Redis or the database slows down, requests fail fast and don't pile up |
| **Separate from the create service** | Link creation problems never affect redirects |
| **Round robin is fine** | Requests are uniform and short, unlike the uneven work in Day 2's example |

### The latency budget (about 100 ms at p99)

| Step | Typical time |
|---|---|
| Client to load balancer (network, TLS reuse) | 20 to 60 ms (depends on distance, which a regional deployment or CDN shortens) |
| Load balancer to redirect server | 1 ms |
| Local cache hit | **under 0.1 ms** |
| Redis hit | **0.5 to 1 ms** |
| Database replica hit (a miss) | **3 to 10 ms** |
| Build and send the 302 | under 1 ms |

**Our side of the work is about 1 to 12 ms.** Most of the 100 ms is the **network between the user and us**, which is why a **CDN or multi-region deployment** (Part 2) matters for global users, and why the cache hit ratio matters for the tail.

### Expected hit ratios and database load

| Cache | Typical share of requests it serves |
|---|---|
| Local cache | About 60 to 80% (traffic is top-heavy, and the hottest few thousand links dominate) |
| Redis | Most of the rest, so about 95 to 99% **in total** across both |
| Database | **1 to 5%** |

```
8,000 per second × 5%  =  400 per second   (conservative)
8,000 per second × 1%  =   80 per second   (typical)
```

The database sees **tens to hundreds of lookups per second**, which is tiny.

### Before/after: how an answer sounds

**Before**

> "We'll cache the URLs in Redis."

**After**

> "Links are immutable, so I can cache them aggressively. Each redirect server has a small local cache with a 30 to 60 second TTL, backed by a Redis cluster holding the hot 20% of links, about 20 to 30 gigabytes, with long TTLs plus jitter and never past the link's expiry. A miss goes to a read replica, and if the replica says not found, it asks the primary once, so a brand-new link isn't lost to replication lag. Every read still checks status and expiry. When a link is deleted or blocked, an event deletes the Redis key and tells every server to drop its local copy, and the short local TTL is the backstop, so a blocked link dies within about a minute. With a 95 to 99% hit ratio, the database sees only 80 to 400 lookups per second."

### Remember this

- Redirect = **a pure key lookup** at 4,000 to 8,000 per second, so design for a **very high cache hit ratio**.
- **Links are immutable**, so caching is safe. Only **status** can change.
- **Two cache layers:** a short-TTL **local cache** and a shared **Redis** cache (long TTL with jitter, capped at the link's expiry).
- **Always check status and expiry** on every read.
- **Invalidate with an event** (Redis delete, plus a broadcast to local caches), with **short local TTLs** as the safety net.
- **Stateless redirect servers** across zones, **separate from the create path**, with tight timeouts.
- Most of the latency is **network distance**. The cache keeps our side to a few milliseconds.

### Quick self-check

A link is **blocked as phishing**. The Redis key is deleted, but a redirect server still redirects to it for another 30 seconds. Which design choice caused this, and why is it acceptable (or how would you shrink it)?

*(Answer: The **local in-process cache** still held the entry until its **30 to 60 second TTL** ended, or until the broadcast arrived. That is acceptable for ordinary links, and for urgent blocks you shrink it with an **immediate broadcast** and a small **blocklist** checked before the cache, refreshed every few seconds.)*

## Concept 6 (Part 2 of 2): Hot Links, the CDN, and Failure Modes on the Redirect Path

### The idea in one line

Part 1 built the normal path. Part 2 asks **"what breaks?"** A viral link, bots probing random codes, a cache outage, and a deployment can all send a flood to the database. We use the Day 5 and Day 6 fixes to stop each one.

### Problem 1: A viral link (a hot key)

#### The situation

A celebrity shares one short link. For an hour, it gets **50,000 requests per second**, which is more than the entire normal traffic.

```
Normal traffic:   8,000 requests per second, spread over millions of links
Viral moment:     50,000 requests per second, all for ONE code
```

Every request is for the **same key**, so it lands on **one Redis shard** and (on a miss) **one database shard**. Hashing can't split one key (Day 5).

#### Why our design already copes

We have **40 redirect servers**, each with a **local cache** (30 to 60 second TTL).

```
Local cache hit ratio for this link: about 100%
Each server asks Redis at most once per TTL:
  40 servers × 1 per 60 s ≈ 40 lookups per minute
```

So **50,000 requests per second** become **under one Redis lookup per second**. The local cache does the heavy lifting, which is exactly why we added it.

#### What can still go wrong: the cold start of a viral link

The very first moments, before any cache holds the link, can cause a **stampede** (Day 6).

```
Link becomes popular → many requests miss at once on each server
                    → all hit Redis/database together
```

**Fixes (combine them):**

| Fix | How it helps |
|---|---|
| **Single-flight per server** | Caffeine's `LoadingCache` makes sure that on each server, only **one** thread loads a missing code, and the others wait for that result |
| **Redis absorbs the first wave** | The Redis hit rate is usually high, because a link that is about to go viral was **just created** and **we wrote it to the cache on create** |
| **Serve stale while refreshing** | When a local entry soft-expires, keep serving it while **one** thread refreshes it |
| **Refresh ahead** | Reload hot entries **before** they expire (Caffeine `refreshAfterWrite`) |
| **A distributed lock for the database** | If many servers miss together, only one reloads from the database |

```
LoadingCache<String, LinkInfo> local = Caffeine.newBuilder()
    .maximumSize(100_000)
    .refreshAfterWrite(Duration.ofSeconds(30))     // refresh in the background
    .expireAfterWrite(Duration.ofSeconds(60))      // hard limit
    .build(code -> loadFromRedisOrDb(code));       // runs once per key
```

#### If one Redis shard is still too hot

At extreme levels, the local caches protect us. If Redis itself were hot (for example, many **new** servers starting cold), the options from Day 5 apply: **replicate the hot key** to several nodes, or rely on the **local cache** and a **CDN**.

### The CDN question for redirects

#### The idea

A CDN can serve the `302` **from the edge**, so the request **never reaches our servers**.

```
User in Pune → CDN edge in Mumbai (cached 302) → browser follows Location
```

#### Pros

| Benefit | Why |
|---|---|
| **Much lower latency worldwide** | 10 to 30 ms instead of 100 to 250 ms to a far-away region |
| **Absorbs viral spikes** | The edge soaks up millions of requests |
| **Protects the origin** | Even less load reaches our servers |
| **DDoS protection** | Attack traffic is stopped at the edge |

#### The catches (and why it is a real trade-off)

| Catch | Why it matters | Mitigation |
|---|---|---|
| **Stale blocked or deleted links** | The edge keeps serving the old redirect until its TTL ends | Keep the edge TTL **short** (about 30 to 60 seconds), and **purge by surrogate key** (the code) on block or delete |
| **Analytics are undercounted** | A request served by the edge **never reaches our servers**, so we don't see the click | Use **edge or CDN logs** to count clicks, or **edge compute** to emit a click event, or accept sampling |
| **Cache key must be clean** | Query strings and cookies would fragment the cache | Cache key = **host and path only**. Strip cookies and tracking parameters |
| **Cost** | Per-request CDN fees at hundreds of millions of redirects a day | Use it for **very hot links** only, or compare against more regional servers |
| **Control** | Less control over exactly what is cached | Purge APIs, soft purge, and short TTLs |

#### Headers for CDN-cached redirects

```
HTTP/1.1 302 Found
Location: https://www.shop.com/products/phones?id=88231
Cache-Control: public, s-maxage=60, max-age=0
Surrogate-Key: code-aZ3k9Qx
```

- `s-maxage=60`: the **CDN** may keep it for 60 seconds.
- `max-age=0`: the **browser** should **not** cache it (so a blocked link stops at once for users).
- `Surrogate-Key`: lets us **purge exactly that link** when it is blocked.

#### Our recommendation

- **Default: no CDN for redirects.** A regional deployment with local and Redis caches already gives a few milliseconds on our side, and keeps **analytics, expiry, and blocking simple**.
- **Add a CDN when:** users are spread globally and **latency matters**, or **viral spikes** threaten the origin. Use a **short TTL**, **purge by code on block**, and **count clicks from edge logs**.
- **Always put the CDN (or WAF) in front for DDoS protection**, even if redirects aren't cached.

Say it as a **trade-off**: "A CDN gives lower latency and spike protection, but costs analytics accuracy and slows how fast a blocked link stops. So I'd use it with short TTLs and purge by surrogate key."

### Problem 2: Bots probing random codes (cache penetration, Day 6)

#### The situation

Scrapers and attackers try codes at random, looking for valid links.

```
GET /aaaaaaa    → 404
GET /aaaaaab    → 404
GET /aaaaaac    → 404     (millions of different codes)
```

Every probe is a **cache miss**, and negative caching can't help, because **every code is different**.

#### A useful fact about our code space

```
Valid codes:   6 billion
Possible:      3.5 trillion
Chance a random 7-character code is valid:  6 billion ÷ 3.5 trillion ≈ 0.17%
```

So a random probe is **almost always** a miss (99.83%). Good for security (guessing is hard), but bad for our database if every miss reaches it.

#### The fixes (layered, from cheapest)

| Layer | What it does |
|---|---|
| **1. Validate the format** | The route accepts only exactly **7 Base62 characters** (the regular expression in the Spring example). Wrong length or characters get a `404` at once, with no cache or database |
| **2. Rate limit per IP** | Limit **404 responses** and total requests per IP (a token bucket at the gateway), then slow or block abusers |
| **3. WAF and bot management** | Block known scraping patterns and bad IPs at the edge |
| **4. A Bloom filter of valid codes** | "Definitely not present" means an **instant 404**, with no Redis or database call |
| **5. Short negative caching** | For repeated misses on the **same** code (a few seconds) |
| **6. Database protection** | Connection limits, timeouts, and a circuit breaker (below) |

#### Can a Bloom filter hold 6 billion codes?

```
6 billion items at a 1% false-positive rate ≈ 9.6 bits each ≈ 7 GB
```

- Too big for **every** app server's memory, but fine as a **shared RedisBloom filter** (sharded across the cluster), or as a **partitioned filter** (one per logical shard).
- **New codes must be added on create**, or valid links get rejected (we already do this in the create flow).
- **A simpler first step:** rate limiting plus the format check stops most scanning, and the Bloom filter is a later optimisation. Say that as a **phased plan**.

### Problem 3: Cache failure (avalanche, Day 6)

#### Scenario A: Redis goes down (or a node fails over)

```
Redis unavailable → every local-cache miss goes to the database
```

The local cache still covers the hottest links, but the **long tail** (about 20 to 40% of traffic) now needs the database: about **2,000 to 3,000 lookups per second** instead of 80 to 400.

**Defences:**

| Defence | How it helps |
|---|---|
| **Redis Cluster with replicas across zones** | A node failure promotes a replica in seconds. Only part of the keyspace is affected |
| **Local cache stays warm** | Hot links keep working through the outage |
| **Circuit breaker around Redis** | If Redis is failing, **stop calling it** (fail fast) and go straight to the database, instead of waiting on timeouts |
| **Bulkhead and concurrency limit on the database** | Cap concurrent lookups (for example 200), so the database isn't flooded |
| **Read replicas sized for it** | The database should survive a "cache is cold" moment (aim for about 3,000 key lookups per second across replicas, which is easy) |
| **Request coalescing** | Single-flight per code on every server |
| **Load shedding** | If the database queue is full, return `503` with `Retry-After` quickly, instead of timing out |

```
// Fail fast instead of piling up
CircuitBreaker redisBreaker = CircuitBreaker.ofDefaults("redis");
Bulkhead dbBulkhead = Bulkhead.of("db", BulkheadConfig.custom()
    .maxConcurrentCalls(200)
    .maxWaitDuration(Duration.ofMillis(20))
    .build());
```

#### Scenario B: A cold start (new deployment, or a Redis restart)

New servers have **empty local caches**, and a restarted Redis may be empty.

| Defence | How it helps |
|---|---|
| **Rolling deployments** | Replace a few servers at a time, so most local caches stay warm |
| **Warm up before taking traffic** | Pre-load the top N hot codes into the local cache and Redis first |
| **Persistence on Redis (RDB or AOF)** | A restarted node reloads its data, instead of starting empty |
| **Don't flush the cache** | Protect `FLUSHALL`, and never "clear the cache" as a fix |

#### Scenario C: Everything expires together

Codes created in a **bulk import** (for example, a marketing system creating 5 million links at once) would **all share the same TTL** if we cached them together.

- **TTL jitter** (plus or minus 15 minutes on a 6-hour base) spreads the expiry.
- **Cap by** **`expires_at`**, which is naturally spread out.

### Problem 4: The database is slow or down

| Situation | What users see | Our response |
|---|---|---|
| **Replica slow** | Cache misses get slower | Timeouts, the bulkhead, and another replica (retry with backoff and jitter) |
| **All replicas down, primary up** | Misses fail | Fall back to the **primary** for misses (with a tight concurrency limit) |
| **Database fully down** | Cache misses fail | Cached links keep redirecting. Others get a `503` with `Retry-After` |
| **Cache and database both down** | Outage | A friendly error page, and an alert. This is why **both** need multi-zone redundancy |

**The principle:** a **cache hit must never depend on the database**. That is why the **hot 95%+** of redirects keep working through most failures.

### Putting the redirect path together

```
Client → (optional CDN/WAF with rate limits)
       → Load balancer → Redirect servers (stateless, 3 zones, autoscaled)
            1. validate the code format  → else 404
            2. [optional] Bloom filter   → "definitely not present" → 404
            3. local cache (Caffeine, 30-60 s, single-flight, refresh-ahead)
            4. Redis cluster (replicated across zones, long TTL + jitter)
            5. replica DB (bulkhead + timeout), then primary on a miss
            6. check status and expiry → 302 (or 404/410)
       click event → Kafka (async, never blocks the redirect)
```

### All the failure modes in one table

| Problem | Cause | Fixes from our design |
|---|---|---|
| **Viral link** | One hot key | Local caches, single-flight, refresh-ahead, optional CDN |
| **Stampede** | A hot entry expires | Single-flight, serve stale, refresh-ahead |
| **Penetration** | Bots probing random codes | Format check, rate limits, WAF, Bloom filter |
| **Avalanche** | Many keys expire together, or Redis fails | TTL jitter, Redis HA, circuit breaker, bulkhead, warm-up |
| **Stale blocked link** | Cached entry outlives a block | Event invalidation, short local TTL, blocklist, and CDN purge |
| **New link looks missing** | Replication lag | Write to the cache on create, primary fallback, short negative TTL |
| **Database overload** | Anything above | Concurrency limits, timeouts, load shedding, replicas |

### Before/after: how an answer sounds

**Before**

> "The cache will handle viral links, and if it fails we fall back to the database."

**After**

> "For a viral link, every redirect server has a local cache with single-flight loading, so even 50,000 requests per second for one code become about one Redis lookup per server per minute. For bots probing random codes, I'd reject malformed codes immediately, rate limit 404s per IP, and later add a shared Bloom filter of valid codes, which is about 7 gigabytes for 6 billion links. If Redis fails, a circuit breaker sends traffic straight to the replicas behind a concurrency limit, and the local caches keep the hottest links working. Deployments are rolling, with a warm-up, and TTLs have jitter. A CDN is optional, because it gives lower global latency but undercounts clicks and slows how fast a blocked link stops, so I'd use short TTLs and purge by code."

### Remember this

- A **viral link** is solved by **local caches with single-flight and refresh-ahead**, not by the database.
- A **CDN for redirects** trades **latency and spike protection** against **analytics accuracy and fast blocking**. Use **short TTLs, clean cache keys, and purge by surrogate key**.
- **Random code probing:** valid codes are only 0.17% of the space, so **validate format, rate limit, WAF, and use a Bloom filter** (about 7 GB at 1% for 6 billion codes).
- **Redis failure:** **circuit breaker, bulkhead, replicas across zones, and warm local caches**.
- **Cold starts:** **rolling deploys, warm-up, Redis persistence, and jittered TTLs**.
- **A cache hit should never depend on the database.**

### Quick self-check

Redis fails over, and the database suddenly gets **5x its normal read load**, with queries timing out. Name two protections that stop it from collapsing.

*(Answer: A **bulkhead or concurrency limit** (plus timeouts) so only a bounded number of queries run at once, and a **circuit breaker or load shedding** that fails fast with a `503` and `Retry-After` for the excess. Also **single-flight** coalescing, and the **local caches**, which keep the hottest links off the database.)*

### Concept 6 recap: Scaling the Redirect Path (both parts)

| Part | Key point |
|---|---|
| 1. Redirect path and cache | Links are immutable, so cache boldly: local cache plus Redis, long TTLs with jitter capped at expiry. Check status on every read, and invalidate by event with short local TTLs as a backstop |
| 2. Hot links and failures | Local caches and single-flight absorb viral links. Rate limits and a Bloom filter stop probing. A circuit breaker, bulkhead, and warm-up survive cache failures. A CDN is a trade-off against analytics and fast blocking |

## Concept 7 (Part 1 of 2): Expiry, Deletion, and Custom Alias Lifecycle

### The idea in one line

A link isn't only "created and used." It also **expires, gets deleted, gets blocked, and sometimes has a custom name that someone else wants later**. These life-cycle rules look small, but they hide the **security and cleanup problems** interviewers like to probe.

### Part A: Expiry

#### The rule

`expires_at` is **optional**. If it is empty, the link never expires. If it is set, then after that time the link must **stop redirecting**.

#### Two ways to enforce it (use both)

| Way | What it does | Why we need it |
|---|---|---|
| **Lazy check** (on read) | Every redirect checks `expires_at < now` and returns `410 Gone` (or `404`) | **Exact.** An expired link stops working at the right moment, even if cleanup hasn't run |
| **Active cleanup** (background job) | A job finds expired rows and removes them | **Saves storage**, and keeps tables and indexes small |

**Never rely on the cleanup job alone.** It runs in batches and can lag by hours. The **read-time check is the real enforcement**, and cleanup is only housekeeping.

#### How the cache respects expiry (from Concept 6)

- The **Redis TTL is capped at** **`expires_at`**, so the cache can't keep an expired link alive.
- The **local cache and the redirect code both check** **`expires_at`** on every read.
- A cached entry for an expired link, if it somehow survives, still returns `410`.

```
Duration ttl = Duration.ofSeconds(
    Math.min(baseTtlWithJitter, info.secondsUntilExpiry()));
```

#### The cleanup job

**Requirements:** don't hurt live traffic, don't scan the whole table, and run on **every shard** (Day 5: a query across all shards is costly, so each shard cleans itself).

**Step 1: find expired rows cheaply.** The **partial index** on `expires_at` (from Concept 5) makes this fast:

```
SELECT code FROM links
WHERE expires_at < now() AND deleted_at IS NULL
ORDER BY expires_at
LIMIT 1000;
```

**Step 2: remove them in small batches.**

```
UPDATE links
SET deleted_at = now()
WHERE code IN (
    SELECT code FROM links
    WHERE expires_at < now() AND deleted_at IS NULL
    ORDER BY expires_at
    LIMIT 1000
    FOR UPDATE SKIP LOCKED
);
```

**Good habits for the job:**

| Habit | Why |
|---|---|
| **Small batches** (hundreds to thousands), with a short pause between them | Long transactions block writes, and big deletes create **replication lag** |
| **`SKIP LOCKED`** | Several workers can run at once without clashing |
| **Run per shard**, off-peak, and **throttle** | Keeps the load low (Day 5: moving or touching lots of data competes with live traffic) |
| **Make it idempotent** | Running it twice must be harmless |
| **Monitor** how many rows are overdue | A growing backlog means the job is failing |

#### Soft delete first, hard delete later

Matching Day 3, we **mark** a link as deleted, and **purge it for real after a retention period** (for example, 30 days).

```
Day 0:   expires_at passes      → redirects return 410 (lazy check)
Day 0-1: cleanup sets deleted_at → hidden from normal queries
Day 30:  purge job removes the row permanently
```

Why wait before purging?

- **Abuse investigations:** we may need to look up what a link pointed to.
- **Support:** "my link stopped working" needs an answer.
- **Undo:** the owner may extend or restore it.

For **privacy rules** (Day 3), a link that holds personal data must eventually be **truly erased**, so the purge job isn't optional.

#### An alternative: time-partitioned tables (Day 5)

If most links have an expiry, partition the table by **expiry month**. Removing a whole month becomes `DROP PARTITION`, which is **instant and creates no bloat**. The trade-off is that the **primary key must include the partition column**, which complicates lookups by `code`. For us, the **batched cleanup job is simpler**, and partitioning is an optimisation to mention.

#### On DynamoDB

Native **TTL** deletes expired items for you, but **not on the exact second** (it can take hours, even up to a couple of days). So the **lazy check on read is still required**, and DynamoDB also means a deleted-item event can feed cache invalidation (through streams).

#### Changing an expiry

If an owner **extends** a link's expiry:

1. Update `expires_at` in the database.
2. **Invalidate the cache** (delete the Redis key and broadcast), so the new, later expiry takes effect.

(Extending is safe. Shortening is the same flow, and it is also why the **local TTL must be short**.)

#### Status codes: 404 or 410?

| Situation | Response |
|---|---|
| Never existed | `404 Not Found` |
| Expired or deleted | `410 Gone` (or `404`, to avoid revealing which codes ever existed) |
| Blocked as unsafe | A **warning page**, and not a redirect |

### Part B: Deletion by the owner

| Step | What happens |
|---|---|
| 1 | `DELETE /api/v1/links/{code}` checks that the caller **owns** the link |
| 2 | Set `deleted_at` (soft delete), and `status = disabled` |
| 3 | Publish an **event** (outbox) that invalidates **Redis and every local cache** |
| 4 | Return `204 No Content` |
| 5 | After the retention period, **purge** |

**Authorisation matters here.** If we skip the ownership check, anyone could delete anyone's link. Use `403 Forbidden` if the link belongs to someone else, or `404` to avoid revealing that it exists.

### Part C: Custom alias lifecycle

Concept 4 covered **creating** an alias (validation, reserved words, the unique constraint). The **life-cycle questions** are:

#### 1. Case sensitivity

Decide it explicitly, because it changes uniqueness.

| Option | Behaviour | Trade-off |
|---|---|---|
| **Case-sensitive** | `Sale` and `sale` are different links | Maximum space, but **easy to confuse** and open to look-alike abuse |
| **Case-insensitive aliases** (recommended) | Store aliases **lowercase**, and compare lowercase | `Sale` and `sale` are the same link, which is friendlier and safer |

Our **generated codes** are case-sensitive Base62, and our **aliases** are stored lowercase. They share one unique constraint on `code`, so a collision is rejected by the database (very rare). For aliases, the redirect lookup can try the exact code first, and then the lowercased form.

#### 2. Alias takeover (a real security problem)

```
Day 1:   Acme creates sho.rt/summer-sale, prints it on 50,000 flyers
Day 90:  Acme deletes it (or it expires), and the alias is released
Day 91:  An attacker claims sho.rt/summer-sale, pointing to a phishing site
Result:  every flyer now sends people to the attacker
```

**Protections:**

| Protection | How it helps |
|---|---|
| **A cool-down period** after deletion or expiry (for example 90 days to a year) | The alias can't be re-claimed immediately |
| **Never reuse generated codes** | We have 3.5 trillion, so there is **no reason to recycle** them, and old links in the wild stay safe |
| **Keep a tombstone** (a reserved record) | The alias stays unavailable, even after the row is purged |
| **Warn owners** before expiry | Gives them a chance to extend |
| **Allow an owner to re-claim their own alias** | Legitimate users can recover it |

The cleanest approach is a small **`reserved_aliases`** **table** (alias, released-at date, previous owner), checked at claim time.

#### 3. Squatting and abuse

| Risk | Control |
|---|---|
| Someone claims thousands of good names | **Per-user and per-day limits**, and require **login** to claim aliases |
| **Brand and look-alike names** (`paypa1`, `login-bank`) | A **blocklist**, a **reserved list**, and review for suspicious patterns |
| Offensive aliases | A word filter and reporting |
| Aliases that look like our own paths | Reserved words (`api`, `admin`, `login`, `health`, `static`) |

#### 4. The create flow for an alias (summary)

```
1. Validate (characters, length, reserved words, blocklist), and lowercase it
2. Check the reserved/cool-down table
3. INSERT into links (unique constraint on code)
4. If a duplicate-key error comes back → 409 ALIAS_TAKEN
5. Write to the cache, and respond 201
```

The **database decides** the winner when two people claim the same alias at once (Day 7, Concept 4).

### Before/after: how an answer sounds

**Before**

> "Links have an expiry date, and we delete them when they expire."

**After**

> "Expiry is enforced on every read, so an expired link returns 410 right away, and the Redis TTL is capped at the expiry time. A background job per shard soft-deletes expired rows in small batches using a partial index and `SKIP LOCKED`, and a purge job removes them after 30 days for privacy. We never reuse generated codes, and released custom aliases go through a cool-down, so nobody can claim an old alias and hijack traffic from links that are still printed on flyers. Deleting a link is a soft delete plus an event that clears every cache."

### Remember this

- **Enforce expiry on read** (the real guarantee), and **clean up in the background** (housekeeping).
- **Cap the cache TTL at** **`expires_at`**, and invalidate the cache whenever expiry or status changes.
- **Cleanup:** per shard, small batches, a partial index, `SKIP LOCKED`, throttled, idempotent. **Soft delete first, hard purge later.**
- **Never reuse generated codes.** Put released aliases through a **cool-down**, to prevent takeover.
- Decide **case sensitivity** for aliases, and limit and monitor alias claims.
- Check **ownership** before deleting.

### Quick self-check

A custom alias `summer-sale` expired yesterday, and someone tries to claim it right away. Should you allow it, and why?

*(Answer: **Not immediately.** Put the alias through a **cool-down period**. Otherwise an attacker could claim it and receive traffic from old posts, emails, and printed material that still use the link, which is an **alias takeover**. Let the **original owner** re-claim it during the cool-down.)*

## Concept 7 (Part 2 of 2): Click Analytics and Abuse Protection

### The idea in one line

- **Analytics:** count clicks **without slowing down a single redirect**.
- **Abuse protection:** a shortener **hides the real destination**, so attackers love it. We must stop bad links, spam, and scraping without hurting normal users.

### Part A: Click analytics

#### The requirement (from Step 1)

Basic click counts per link, maybe split by **day, country, and referrer**. **Out of scope:** a full dashboard.

#### The challenge

```
Redirects:  about 4,000 per second  →  4,000 click events per second
Link creates: about 40 per second
```

Clicks are **100 times more frequent** than creates. If each redirect also wrote to the database, we would add **4,000 writes per second**, with hot rows for popular links, and slower redirects (Concept 5 warned us).

**The rule:** the redirect path must **never wait** for analytics.

#### The design: fire and forget into a pipeline

```
Redirect server ──(async, buffered)──→ Kafka topic "clicks"
                                          │
                              consumer (aggregates in time windows)
                                          │
                       ┌──────────────────┴──────────────────┐
                       ↓                                     ↓
              Analytics store                         Object storage
        (counts per code, per hour)                (raw events, for reprocessing)
```

| Piece | Job |
|---|---|
| **Kafka** | A durable buffer that absorbs spikes and decouples redirects from analytics (Week 2) |
| **Partition key =** **`code`** | Keeps one link's events in order, and spreads different links across partitions |
| **Consumer or stream job** (Flink, Spark, or a simple consumer) | Groups events into **1-minute windows** per code and country, then **writes one combined row** instead of thousands |
| **Analytics store** (ClickHouse, Cassandra, or even PostgreSQL for small scale) | Holds the **aggregates**, which the stats API reads |
| **Object storage** (S3) | Keeps **raw events** cheaply, so we can recompute if the logic changes (Day 4: Lambda and Kappa ideas) |

#### What goes in a click event

```
{ "code": "aZ3k9Qx",
  "ts": 1760000000123,
  "country": "IN",
  "device": "mobile",
  "referrerDomain": "twitter.com",
  "isBot": false }
```

**Privacy:** don't store the raw IP address. Look up the **country** from the IP, then **discard or hash** the IP. This keeps us on the right side of privacy rules (GDPR).

#### Don't block the redirect: buffer and batch

```
// In the redirect handler, this must take microseconds
clickBuffer.offer(new ClickEvent(code, now(), country, device, referrer));
// A background thread sends batches to Kafka
```

- Use a **bounded, in-memory queue**. If it is full (Kafka slow or down), **drop the event**. Losing a few click counts is **far better** than slowing or failing redirects.
- The Kafka producer sends in **batches** with `acks=1` (or `all` when you need stronger durability), so it is cheap per event.

#### Fixing the hot key in analytics

A viral link produces **50,000 events per second for one code**, which would overload one Kafka partition (Day 5: hot key).

**Fix: pre-aggregate on each redirect server** (the **write-back counter** idea from Day 6).

```
Map<String, LongAdder> counts = new ConcurrentHashMap<>();

// on each redirect
counts.computeIfAbsent(code, k -> new LongAdder()).increment();

// every 5 seconds, a background job
for each (code, adder) in counts:
    long n = adder.sumThenReset();
    if (n > 0) producer.send(new ClickBatch(code, n, windowStart, country...));
```

**Result:** 50,000 events per second become **one small message per server per code every 5 seconds**. With 40 servers, that is about **8 messages per second** for that link.

**The cost:** if a server crashes, we lose up to **5 seconds of counts** on that server. That is fine for analytics.

#### Counting accurately: at-least-once and duplicates

Kafka gives **at-least-once** delivery (Week 2), so a batch might be processed twice.

| Approach | Notes |
|---|---|
| **Accept small error** | Analytics rarely need exactness. This is the simplest |
| **Idempotent writes** | Give each batch an ID, and store processed IDs (or use the stream job's exactly-once features) |
| **Unique visitors** | Use **HyperLogLog** (Day 4): about 12 KB per link for about 1% error, instead of storing every visitor |

#### The storage shape

```
clicks_hourly(code, hour, country, device, count)
    PRIMARY KEY (code, hour, country, device)
```

- **Writes:** an upsert that **adds** the batch count.
- **Reads:** `GET /api/v1/links/{code}/stats?from=...&to=...` sums a range for **one code**, so it is a **single-partition** read (Day 5).
- **Retention:** raw events for **30 to 90 days**, hourly aggregates for **1 to 2 years**, then **daily rollups** (downsampling, Day 4).

#### Consistency: eventual is fine

Counts may lag by **seconds to minutes**. This matches our Step 1 requirement. The stats page can say "updated a few minutes ago."

#### Bots and fake clicks

- Flag **known crawlers and scanners** from the user agent, and count them separately.
- Anti-fraud rules (many clicks per IP per minute) mark suspicious traffic.
- **Link preview bots** (chat apps fetching a link to show a preview) can inflate counts, so filter them.

#### The CDN catch (from Part 2 of Concept 6)

If redirects are served from a CDN edge, those clicks **never reach us**. Count them from **CDN logs** or **edge code**, and say so.

### Part B: Abuse protection

#### Why shorteners are targeted

The short URL **hides** the destination, so people trust it. Attackers use it for:

| Threat | What happens |
|---|---|
| **Phishing and malware links** | A short link in an email or text leads to a fake login page |
| **Spam campaigns** | Millions of links created automatically |
| **Link chaining** | Shortener to shortener to the real site, to dodge filters |
| **Scraping and enumeration** | Bots walk through codes to harvest private links |
| **Resource attacks** | Flooding creates, or hammering redirects |
| **SSRF** | Tricking our servers (if they fetch URLs) into calling internal systems |
| **Late switching** | A harmless page at creation turns malicious later |
| **Alias hijacking and brand abuse** | Concept 7, Part 1 |

#### Defence in layers

#### Layer 1: At creation (keep bad links out)

| Control | How it helps |
|---|---|
| **Authentication** for creates, or **CAPTCHA** for anonymous ones | Makes mass automation costly |
| **Rate limits and quotas** per user, API key, and IP | Stops floods (see the token bucket below) |
| **URL validation** | Only `http` and `https`, a length cap, no private hosts, no links to our own domain |
| **Block other shorteners and redirectors** | Stops link chaining |
| **Blocklists and reputation checks** | Check the domain against **Google Safe Browsing or Web Risk**, PhishTank, and internal lists (a fast API lookup) |
| **Normalise the URL** | Lowercase the host, remove tricks (like confusing look-alike characters), and reject control characters that could inject headers (CRLF) |

**Sync or async?** Cheap checks (format, blocklist, a reputation lookup of about 20 to 100 ms) run **synchronously**. **Deep scans** (loading the page, looking for phishing forms) run **asynchronously**, because they are slow.

**The trade-off to state:** for **anonymous** creates, you can hold the link as **"pending"** until the scan passes. For **trusted accounts**, activate at once and scan in the background. Say which you choose, and why.

#### Layer 2: At redirect (stop bad links in use)

| Control | How it helps |
|---|---|
| **Check** **`status`** **on every read** | A blocked link stops (Concept 6) |
| **A fast blocklist** checked **before the cache** | For emergencies, refreshed every few seconds |
| **An interstitial warning page** for suspicious or unverified links | "You are about to visit example.com. Continue?" Users can see the destination |
| **A preview URL** (for example `sho.rt/aZ3k9Qx+`) | Lets users see where it goes **without clicking** |
| **Rate limit 404s per IP** | Stops code scanning (Concept 6, Part 2) |

#### Layer 3: After creation (links can turn bad later)

| Control | How it helps |
|---|---|
| **Re-scan popular links** on a schedule, and on sudden **click velocity** | Catches pages that changed after the first check |
| **A "Report abuse" endpoint** | Lets users flag links, feeding a review queue |
| **Automated and manual takedown** | Set `status = blocked`, publish the invalidation event (Concept 6), and add it to the fast blocklist |
| **Owner-level action** | If one user creates many bad links, **suspend the account** and block its links |
| **Alerts and dashboards** | Creates per minute, block rates, the top reported domains, and abuse queue age |

#### Layer 4: Resource protection

| Control | How it helps |
|---|---|
| **Gateway rate limiting** (token bucket) | Per IP, per user, and per API key |
| **WAF and bot management** at the edge | Blocks known bad IPs and scanning patterns |
| **DDoS protection** (a CDN or provider shield) | Absorbs volume attacks |
| **Separate services** for create and redirect | A flood of creates can't take redirects down |
| **Database protection** | Timeouts, bulkheads, and circuit breakers (Day 6) |

#### Rate limiting: a token bucket in Redis (Week 2)

**Idea:** each key (user or IP) has a bucket that holds tokens. Each request takes one. Tokens refill at a steady rate. If the bucket is empty, return **429**.

```
-- Lua script, so the check and the update are one atomic step
local key      = KEYS[1]
local capacity = tonumber(ARGV[1])      -- for example 20
local refill   = tonumber(ARGV[2])      -- tokens per second, for example 0.1
local now      = tonumber(ARGV[3])

local data   = redis.call('HMGET', key, 'tokens', 'ts')
local tokens = tonumber(data[1]) or capacity
local ts     = tonumber(data[2]) or now

tokens = math.min(capacity, tokens + (now - ts) * refill)
if tokens < 1 then
  return 0                              -- rate limited
end
redis.call('HSET', key, 'tokens', tokens - 1, 'ts', now)
redis.call('EXPIRE', key, 3600)
return 1                                -- allowed
```

**Suggested limits (examples):**

| Who | Create limit |
|---|---|
| Anonymous, per IP | Low (for example 10 per hour), with a CAPTCHA |
| Logged-in user | Moderate (for example 200 per hour) |
| API key (paid) | Higher, with a daily quota |
| **Redirects** | Generous per IP, but strict on **404 rates** |

Return **`429 Too Many Requests`** with a **`Retry-After`** header.

#### SSRF protection (if we fetch URLs)

If our scanner or preview service **visits** the URL, an attacker may submit `http://169.254.169.254/...` (a cloud metadata address) or an internal service.

| Control | Detail |
|---|---|
| **Block private, loopback, and link-local ranges** | `10.x`, `172.16-31.x`, `192.168.x`, `127.x`, `169.254.x`, and their IPv6 equivalents |
| **Resolve DNS once, then connect to that IP** | Stops **DNS rebinding** (a name that resolves to a public IP at check time and an internal one at connect time) |
| **Re-check every redirect hop** | A harmless site can redirect to an internal address |
| **Isolated network egress** | Run scanners in a sandbox with **no access** to internal systems |
| **Short timeouts and size limits** | Avoid hangs and huge downloads |

#### Privacy and compliance

- **Collect only what you need** (country, not full IP).
- **Retention limits** and **deletion on request**.
- A clear **abuse and takedown policy**, including how to appeal a wrongly blocked link.

### Trade-offs to say out loud

| Choice | Trade-off |
|---|---|
| **Scan before activating** | Safer, but slower creation and more friction |
| **Interstitial warnings** | Protect users, but add a click for everyone |
| **Strict rate limits** | Stop abuse, but can hurt legitimate bulk users (offer API keys and quotas) |
| **Pre-aggregating analytics** | Great for hot links, but lose a few seconds of counts on a crash |
| **Dropping events when Kafka is slow** | Keeps redirects fast, at the cost of slightly lower counts |

### Before/after: how an answer sounds

**Before**

> "We'll count clicks in the database, and block bad links manually."

**After**

> "Clicks never touch the links table. Each redirect server counts in memory and flushes batches to Kafka every few seconds, so even a viral link produces only a trickle of messages, and a slow Kafka just drops events instead of slowing redirects. A consumer aggregates by minute, code, and country into an analytics store, and raw events go to object storage. Counts are eventually consistent, and we keep the country but not the raw IP. For abuse, creation requires login or a CAPTCHA, is rate limited with a Redis token bucket, and validates the URL and checks it against Safe Browsing. Deeper scans run asynchronously, popular links are re-scanned, and a takedown sets the status to blocked, which fires the cache invalidation event and a fast blocklist, so a phishing link stops within seconds."

### Remember this

- **Analytics:** async, buffered, **off the redirect path**. **Pre-aggregate locally**, flush to **Kafka**, aggregate in windows, and store **counts**, with raw events in cheap storage. **Eventually consistent**, and **drop events rather than block**.
- **Privacy:** keep the country, not the raw IP, and set retention limits.
- **Abuse:** layer it. **At create** (auth, rate limits, validation, reputation lists), **at redirect** (status check, fast blocklist, warning page), **after creation** (re-scan, reports, takedown), and **resource protection** (rate limits, WAF, DDoS shields).
- **Rate limit with a token bucket**, and return **429** with `Retry-After`.
- **SSRF:** block private ranges, pin the DNS result, re-check redirects, and isolate scanners.

### Quick self-check

A link was harmless when created, but its destination became a phishing page a week later. Which control catches it, and how fast can the short link be shut down?

*(Answer: **Re-scanning** popular links (and links with sudden click spikes), plus **user abuse reports**. A takedown sets `status = blocked`, deletes the Redis key, broadcasts to local caches, and adds the code to the **fast blocklist**, so the link stops working within seconds, bounded by the short local TTL.)*

### Concept 7 recap: Expiry, Aliases, Analytics, and Abuse (both parts)

| Part | Key point |
|---|---|
| 1. Expiry, deletion, aliases | Enforce expiry on read, and clean up per shard in batches. Soft delete then purge. Never reuse codes, and use a cool-down on aliases to stop takeover |
| 2. Analytics and abuse | Async click pipeline with local pre-aggregation and Kafka, eventually consistent. Layered abuse defence with rate limits, reputation checks, re-scans, and fast takedown |

## Concept 8: Failure Modes and Trade-offs for the Whole Design

### The idea in one line

A design is only complete when you can say **what breaks, how you notice, how you survive it, and what each choice cost you**. Interviewers listen hardest in this last part, because it shows judgement.

### The design on one page

```
Users → [WAF / DDoS shield / optional CDN]
      → API gateway (rate limits, auth for management routes)
          ├─ /{code}        → Redirect service (stateless, 3 zones, autoscaled)
          │                      local cache → Redis cluster → DB replica → primary
          │                      click events → buffer → Kafka → analytics store
          └─ /api/v1/*      → Management service
                                 code generator (counter ranges + scramble)
                                 DB primary (sharded by hash(code) later)
                                 outbox → Kafka → cache invalidation,
                                                  user index, Bloom filter
Background: expiry cleanup per shard, link re-scans, purge jobs
```

### Failure modes, component by component

| Component fails | What users see | How we survive | How we notice |
|---|---|---|---|
| **One redirect server** | Nothing (the load balancer retries elsewhere) | Stateless servers, health checks, 3 zones | Instance health, error rate |
| **A whole availability zone** | Slightly higher latency | Capacity headroom for losing a third | Zone-level alerts |
| **A Redis node** | Brief slowdown on part of the keyspace | Replica promoted, local caches stay warm, circuit breaker | Cache hit ratio, failover events |
| **All of Redis** | Slower redirects, no outage | Local caches, bulkhead and limits on the database | Hit ratio collapse, DB load spike |
| **A DB replica** | None | Other replicas and the cache | Replica lag and health |
| **The DB primary** | **Creates fail for seconds**, redirects keep working | Automatic failover with fencing, semi-sync so no confirmed link is lost | Failover alerts, write errors |
| **A whole shard** (after sharding) | Only about 1/256 of the long tail breaks | Replicas, failover, hot links stay in cache | Per-shard error rate |
| **Kafka** | Analytics delayed or dropped, **redirects unaffected** | Bounded local buffer, drop events when full | Producer errors, consumer lag |
| **Code generator store** | Creates fail once local ranges run out | Large ranges (10,000+), replicated store | Range allocation errors, remaining range |
| **Management service** | Creating and deleting fail | Separate from redirects, so redirects continue | Create error rate |
| **Safe-browsing API** | Slower or blocked creates | Timeout, fall back to the local blocklist, scan async | Dependency latency |
| **Cleanup job stalls** | Storage grows, but **expiry still works** (read-time check) | Backlog alert | Overdue-rows count |

**The key design principle:** redirects depend only on **cache plus replicas**. Creation, analytics, scanning, and cleanup can all fail **without breaking redirects**. That is how we protect the 99.99% target.

### Single points of failure check

| Candidate | Verdict |
|---|---|
| Load balancer | Managed and multi-zone, so no |
| Redirect servers | Many, stateless, so no |
| Redis | Cluster with replicas, so no |
| DB primary | **Yes for writes**, covered by automatic failover |
| Counter store | Replicated, and servers hold ranges, so no |
| DNS | Use a managed, redundant provider |
| One region | **Yes**, covered by a multi-region plan (below) |

### Disaster recovery

| Question | Answer |
|---|---|
| **RPO** (how much data can we lose?) | Near zero for confirmed links (semi-sync replication), analytics may lose seconds |
| **RTO** (how fast do we recover?) | Minutes for a primary failover, longer for a region loss |
| **Backups** | Automated snapshots plus point-in-time recovery, copied to another region |
| **Restore test** | Run a restore drill regularly. An untested backup is a hope, not a backup |
| **Region loss** | A standby region with a replicated database and warm caches. Redirects can be served there, and creates resume once it is promoted |

### What if traffic grows 10x?

| Component | At 10x (80,000 redirects/s peak, 400 creates/s) | Action |
|---|---|---|
| Redirect servers | About 30 to 40 instances | Autoscale out |
| Local cache | Still absorbs the hot set | No change |
| Redis | Keys and traffic grow, maybe 100 GB | Add shards (Redis Cluster slots move online) |
| Database reads | Still only 1 to 5% of traffic | Add replicas |
| Database writes | 400 per second is still modest | Single primary still fine, shard for **size**, not speed |
| Kafka and analytics | 10x events | Add partitions and consumers (pre-aggregation helps) |
| Storage | About 30 TB over 5 years | **Shard by hash(code)** (already designed) |

**The first thing to hit a limit is storage size, not speed**, which is why the shard key was chosen early.

### The trade-offs we made (and when we'd change them)

| Decision | What we chose | The cost | The alternative and when to switch |
|---|---|---|---|
| **Redirect code** | **302** | More traffic reaches us | 301 if links never change and analytics don't matter |
| **Database** | PostgreSQL, key = code | Manual sharding later | DynamoDB for managed scale and native TTL |
| **Code generation** | Counter ranges + scramble | A small counter store to run | KGS for strict latency, hash or random for tiny systems |
| **Caching** | Local + Redis, long TTL with jitter | Brief staleness after a block | Shorter TTLs, or a blocklist for emergencies |
| **Link edits** | Immutable | Can't change a destination | Editing needs invalidation on every change |
| **CDN for redirects** | Off by default | Higher latency for far users | On with short TTL and purge by code, if global latency matters |
| **Analytics** | Async, eventually consistent | Counts lag and may lose seconds | Synchronous counting would slow redirects |
| **Deduplication** | None globally | More rows | Per-user dedup if storage matters |
| **Abuse scanning** | Cheap sync checks, deep scan async | Brief window for a bad link | Scan before activating anonymous links |
| **Sharding** | Delayed until needed | A later migration | Shard early only if growth is certain |
| **Consistency** | Strong for uniqueness, eventual for the rest | Replication lag handling | Strong reads everywhere would cost latency |

### Strong or eventual: the consistency map (Day 4)

| Data | Model | Why |
|---|---|---|
| Code uniqueness at creation | **Strong** (primary key on the primary) | Two links must never share a code |
| A link just created, then clicked | Read-your-writes (cache on create, primary fallback) | Must work immediately |
| Block or delete reaching all servers | Eventual, within about a minute (seconds for urgent blocks) | Event plus short TTLs |
| Click counts | Eventual | Nobody needs exact seconds |
| User's link list | Eventual (index table) | A short delay is fine |

### Observability: how we run it

**SLIs and SLOs (Day 1)**

| SLI | SLO |
|---|---|
| Redirect success (non-5xx) | **99.99%** monthly (about 4.4 minutes of error budget) |
| Redirect latency | **p99 under 100 ms**, p50 under 30 ms |
| Create success | 99.9% |
| Click-count freshness | Under 5 minutes |

**Key metrics:** cache hit ratio (local and Redis), DB queries per second and replication lag, 404 rate per IP (scan detection), Redis memory and evictions, Kafka consumer lag, code-range remaining, overdue expiry rows, blocked-link count, and the abuse queue age.

**Alerts on symptoms users feel:** error rate, latency, hit-ratio drops, and replication lag, not just CPU.

**Also:** distributed tracing with a `traceId` (Day 2), **synthetic checks** that create and click a real link every minute from several regions, and runbooks for failover, cache flush, and takedown.

### How to talk about trade-offs in the interview

A simple sentence pattern works every time:

> "I chose **X** because **reason**. The cost is **Y**. If **condition changes**, I'd switch to **Z**."

**Example:** "I chose 302 because we need accurate analytics and fast blocking. The cost is more traffic to our servers, which the caches absorb. If analytics didn't matter and links never changed, I'd use 301 to cut load."

Also remember:

- **Name the alternative** you rejected.
- **State your assumptions** and say what changes if they change.
- **Don't hide limits.** Saying "this is the weak spot" shows maturity.

### Before/after: how an answer sounds

**Before**

> "If something fails, the system will recover."

**After**

> "Redirects depend only on caches and replicas, so creation, analytics, scanning, and cleanup can fail without breaking them. A Redis failure falls back to local caches, replicas behind a bulkhead, and a circuit breaker. A primary failure causes only brief create errors while we fail over, and semi-synchronous replication means no confirmed link is lost. At 10x traffic the first limit is storage, not speed, so we shard by a hash of the code. We track a 99.99% redirect SLO and alert on error rate, p99 latency, and hit-ratio drops, and run synthetic create-and-click checks from several regions."

### Remember this

- **Keep the redirect path independent** of everything that can fail (creation, Kafka, scanning, cleanup).
- **Walk component by component:** what breaks, how we notice, how we survive.
- **Single points of failure:** the DB primary (failover) and a single region (standby plan).
- **At 10x, storage hits first**, so the shard key matters.
- **Every decision has a cost.** Use the pattern: choose X because, cost Y, switch to Z if...
- **Define SLOs, metrics, and alerts**, and test your backups.

### Quick self-check

The Kafka cluster goes down for 30 minutes. What happens to redirects, and what is lost?

*(Answer: **Redirects are unaffected**, because click events go to a bounded local buffer and are dropped when it is full. What is lost is some **click counts** (and delayed analytics) during the outage, which is acceptable because analytics are eventually consistent and never block the redirect path.)*

## Concept 9: The Full 40-Minute Answer, Pacing, and Self-Review

### The idea in one line

You now have every piece. This last concept is about **delivery**: spending the 40 minutes well, telling a clear story, and checking yourself honestly.

### The pacing plan (45-minute interview)

| Time | Step | What you do | Output on the board |
|---|---|---|---|
| **0 to 5 min** | 1. Clarify | Ask 5 or 6 questions, state assumptions, list in and out of scope | Requirements list |
| **5 to 10 min** | 2. Estimate | Writes, reads, peak, storage, code length, cache size, then **conclusions** | A small numbers box |
| **10 to 20 min** | 3. High-level design | APIs, then boxes and arrows, then the create and redirect flows | The main diagram |
| **20 to 35 min** | 4. Deep dive | Code generation, the redirect path and cache, the data layer. **Let the interviewer steer** | Details on 1 or 2 areas |
| **35 to 45 min** | 5. Trade-offs | Failures, scaling, abuse, alternatives, what you'd monitor | Notes on the diagram |

**Rules of thumb**

- **Say the plan first:** "I'll clarify, estimate, sketch the design, go deeper where you like, then cover trade-offs."
- **Check in** after each step: "Does that match your expectations?"
- If time is short, **protect the diagram and the trade-offs**. Skip nice-to-haves first (analytics detail, alias lifecycle).
- Don't spend more than **5 minutes** on any estimate.

### The model answer, step by step

#### Minutes 0 to 5: Clarify

> "So we need to create short links and redirect them. I'll assume 100 million new links a month and about 100 reads per write, so it's very read-heavy. Redirects need to be fast, with p99 under 100 milliseconds, and highly available, around 99.99%, because a broken link is broken everywhere it was shared. Links must never be lost, and codes must be unique. Custom aliases and expiry are nice to have, which I'll cover after the core. Accounts and a full analytics dashboard are out of scope. Does that sound right?"

#### Minutes 5 to 10: Estimate

> "100 million a month is about 40 writes per second, peaking near 100. With 100 times as many reads, that's about 4,000 reads per second, peaking around 8,000. Five years is 6 billion links, and at 500 bytes that's about 3 terabytes. A 7-character Base62 code gives 3.5 trillion combinations, which is plenty. The conclusions: it's read-heavy, so a cache will do most of the work. Writes are tiny, so one database leader copes. Three terabytes fits on a replicated database, so we don't need to shard on day one, but I'll choose the key so we can later."

#### Minutes 10 to 20: High-level design

**Say the APIs:**

> "Two core APIs. `POST /api/v1/links` creates a link, with an idempotency key so retries are safe, and returns 201. `GET /{code}` redirects with a 302. I choose 302 so analytics stay accurate and I can disable a link quickly. I'd run the redirect service separately from link creation, because traffic differs by about 100 times."

**Draw the diagram:**

```
Client → LB/WAF → Gateway
   ├─ GET /{code} → Redirect service → local cache → Redis → DB replica
   │                      └─ click event → Kafka → analytics
   └─ POST /api/v1/links → Create service → code generator → DB primary
                                              └─ outbox → cache fill / invalidation
```

**Walk the two flows:**

> "On create, the service validates the URL, takes the next ID from its leased range, scrambles it, encodes it as 7 Base62 characters, inserts it with the code as the primary key, and writes it to the cache. On redirect, we check the local cache, then Redis, then a replica, check status and expiry, and return a 302. The database sees only a few percent of reads."

#### Minutes 20 to 35: Deep dive (let the interviewer choose, otherwise take these in order)

**1. Code generation (3 to 4 minutes)**

> "Hashing and truncating collides at scale, about 0.17% by year five. So each app server leases a range of 10,000 IDs from a small replicated counter, takes the next one from memory, scrambles it with a reversible function so codes aren't guessable in order, and Base62-encodes it. There are no per-request collisions and almost no coordination. The unique constraint on the code stays as a safety net, and custom aliases use the same constraint, returning 409 on a clash. A crashed server just wastes part of its range, which doesn't matter out of 3.5 trillion."

**2. Redirect path and caching (4 to 5 minutes)**

> "Links are immutable, so I can cache aggressively. A local cache with a 30 to 60 second TTL sits in front of a Redis cluster holding the hot 20%, about 20 to 30 gigabytes, with long TTLs plus jitter, capped at the link's expiry. A miss goes to a replica, and if the replica says not found, the primary, so a brand-new link isn't lost to replication lag. We write to the cache on create too. Every read checks status and expiry. A viral link is absorbed by the local caches, with single-flight loading, so 50,000 requests per second become a trickle to Redis. Bots probing random codes are stopped by format checks, rate limits, and a Bloom filter."

**3. Data layer (3 to 4 minutes)**

> "PostgreSQL, with the code as the primary key, so uniqueness is a database guarantee and the redirect is one index lookup. One primary and two replicas across zones, with semi-synchronous replication, so a confirmed link is never lost. If data approaches a few terabytes, we shard by a hash of the code into many logical shards on a few nodes, so redirects, creates, and alias claims all stay single-shard. A key-value store like DynamoDB would also fit, since the access pattern is get-by-key."

**4. Features around the core (2 to 3 minutes, if time)**

> "Expiry is enforced on every read, with a per-shard background cleanup and a later purge. We never reuse generated codes, and released aliases go through a cool-down, to prevent takeover. Clicks never touch the links table: servers pre-aggregate in memory and send batches to Kafka, and a consumer aggregates by minute into an analytics store. For abuse, creation is rate limited, validated, and checked against reputation lists, deeper scans run asynchronously, and a takedown clears every cache within seconds."

#### Minutes 35 to 45: Trade-offs and wrap-up

> "Redirects depend only on caches and replicas, so creation, analytics, scanning, and cleanup can fail without breaking them. A Redis failure falls back to local caches and replicas behind a bulkhead and circuit breaker. A primary failure only affects creates briefly. At 10 times the traffic, storage hits first, so we shard. The main trade-offs: 302 over 301 costs some extra traffic but gives accurate analytics and fast blocking, immutable links simplify caching but remove editing, and I'd use a CDN with short TTLs only if global latency became a priority. I'd run a 99.99% redirect SLO, alert on error rate, p99 latency, and cache hit ratio, and run synthetic create-and-click checks from several regions."

### What to put on the board

```
┌ Requirements ──────┐  ┌ Numbers ───────────────┐
│ create, redirect   │  │ 40 w/s, 4,000 r/s      │
│ p99 < 100 ms       │  │ 6B links, 3 TB         │
│ 99.99% redirect    │  │ 7 chars Base62         │
│ out: accounts      │  │ cache ≈ 25 GB          │
└────────────────────┘  └────────────────────────┘

Client → LB/WAF → Gateway ─┬→ Redirect svc → Local cache → Redis → Replica → Primary
                           │       └→ click events → Kafka → Analytics
                           └→ Create svc → ID range + scramble → Primary
                                  └→ outbox → cache fill / invalidate / Bloom
```

A clean, simple diagram beats a crowded one.

### Common mistakes (and the fix)

| Mistake | Fix |
|---|---|
| Jumping to boxes before requirements | Spend the first 5 minutes asking and stating assumptions |
| Long estimates with no conclusion | End every number with "so the design needs..." |
| Hashing and truncating, with no collision plan | Show the math, then use ranges or a unique constraint with retry |
| One giant database with no caching story | Show the read path, hit ratio, and what reaches the database |
| Ignoring replication lag for new links | Cache on create, and fall back to the primary on a miss |
| Counting clicks in the main table | Async events, pre-aggregation, a separate store |
| No failure discussion | Walk component by component |
| Listing technologies with no reasons | Use "X because Y, cost Z, switch if W" |
| Going silent while thinking | Think aloud: "I'm weighing two options..." |
| Over-building at the start | Start simple, and say how it grows |

### Self-review checklist

Score yourself honestly after a timed run (1 point each).

**Step 1: Clarify (4)**

- [ ] I asked about scale, expiry, aliases, and analytics
- [ ] I stated assumptions out loud
- [ ] I listed functional and non-functional requirements
- [ ] I said what is out of scope

**Step 2: Estimate (5)**

- [ ] Writes and reads per second, with peak
- [ ] Storage over the retention period
- [ ] Code length from the total number of links
- [ ] Cache size using the 80/20 rule
- [ ] I ended with conclusions that shape the design

**Step 3: High-level design (5)**

- [ ] Both APIs, with status codes and idempotency
- [ ] 302 vs 301, with the reason
- [ ] A clear diagram with the redirect and create flows
- [ ] Redirect and create services separated
- [ ] Source of truth named

**Step 4: Deep dive (6)**

- [ ] Code generation with collisions handled
- [ ] Database choice, key, and one alternative named
- [ ] Cache layers, TTLs with jitter, and invalidation
- [ ] Replication lag for new links
- [ ] Sharding key and why it stays single-shard
- [ ] Hot links and bot probing

**Step 5: Trade-offs (5)**

- [ ] Failure of each major component
- [ ] Redirect path independent of the rest
- [ ] What breaks first at 10x
- [ ] At least three trade-offs stated as "X because Y, cost Z"
- [ ] Metrics, SLOs, and alerts

**Delivery (5)**

- [ ] I finished within 40 minutes
- [ ] I summarised at the end
- [ ] I checked in with the interviewer
- [ ] I explained reasons, not just names
- [ ] My diagram was clean and readable

**Scoring (30 points)**

| Score | Meaning |
|---|---|
| **26 to 30** | Strong. Practise a different problem next |
| **20 to 25** | Good. Repeat, focusing on the missed boxes |
| **Below 20** | Re-read the relevant day, then redo the whole run |

### How to practise

1. **Run it with a timer.** 45 minutes, a blank page, **speak out loud**.
2. **Record yourself** (audio is enough). Listen for silence, filler, and vague phrases.
3. **Score yourself** with the checklist, and write down your **three weakest spots**.
4. **Fix the weak spots** by re-reading the matching day, then run again two days later.
5. **Practise with a person** in Week 4. Explaining out loud to someone who interrupts is a different skill.

### Before/after: how an answer sounds

**Before**

> "I'd build a service with a database and a cache, and add more servers as it grows."

**After**

> "Let me start with requirements and numbers, then sketch the design, go deeper where you'd like, and finish with failures and trade-offs. It's read-heavy, around 4,000 reads and 40 writes per second, so the cache carries the redirect path, and the code comes from leased ID ranges with a scrambled Base62 encoding, so there are no per-request collisions."

### Remember this

- **Plan the time:** 5, 5, 10, 15, 10 minutes. **Say the plan** at the start.
- **Diagram early, deep dive where it matters, trade-offs at the end.**
- **Reasons beat names.** "X because Y, cost Z, switch if W."
- **Think aloud** and **check in** with the interviewer.
- **Run it timed, out loud, and score yourself** with the checklist.

### Quick self-check

You are at minute 30 and have only covered requirements, estimates, and the diagram. What do you prioritise in the last 15 minutes?

*(Answer: **One or two deep dives** that matter most (code generation and the redirect cache path), then **trade-offs and failures** (at least five minutes). Skip nice-to-haves like alias lifecycle and analytics detail, and mention them in one sentence.)*

## Day 7 Wrap-up

### Day 7 is complete, and so is Week 1

#### What you did this week

| Day | You learned |
|---|---|
| **1** | The 5-step framework, estimation, latency numbers, SLOs |
| **2** | Networking, load balancers, gateways, APIs |
| **3** | SQL: ACID, indexes (including clustered), isolation, normalisation |
| **4** | NoSQL, CAP, consistency models, polyglot persistence |
| **5** | Replication, sharding, consistent hashing, hot keys |
| **6** | Caching: patterns, Redis, problems, invalidation, CDN |
| **7** | A full, timed design that combines all of it |

### Practice for the rest of today (about 45 minutes)

- **Run the URL shortener again from a blank page**, in **35 to 40 minutes**, speaking out loud.
- **Score yourself** with the checklist, and write down your **three weakest areas**.
- Write your **one-page Week 1 cheat sheet** in your own words.
- **Optional stretch:** try a second design with a different shape, such as a **rate limiter** or a **pastebin** (store and share text), using the same 5 steps.

### You're done with Day 7 when

You can present the whole design clearly, in 35 to 40 minutes, from a blank page.
