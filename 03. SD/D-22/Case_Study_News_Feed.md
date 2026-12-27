# System Design Study Notes

**Day 22: Case Study, News Feed**

## Syllabus for Day 22: Case Study, News Feed (Twitter / Instagram)

Week 4 is the **case-study week**. Each day takes one classic interview problem and applies everything from Weeks 1 to 3. Today's problem is the **news feed**: when you open a social app, you see the latest posts from the people you follow, instantly, even though millions of people are posting and some accounts have **tens of millions of followers**. The heart of the problem is **fan-out**: when and how a post gets copied into everyone's feed.

This week, each day follows a different 2-hour rhythm:

- **15 min:** read the problem and write down requirements and numbers.
- **45 min:** design it on your own, on paper, with no references.
- **30 min:** compare with a reference solution (Alex Xu, Hello Interview, or ByteByteGo) and note what you missed.
- **30 min:** write a one-page summary with the key trade-offs.

### Focus

- Fan-out on write (push) vs fan-out on read (pull), and the hybrid approach
- The celebrity problem: one user with 50 million followers
- Feed storage, ranking basics, pagination (cursor-based)
- Follow graph storage, tweet/post storage, media handling
- Cache design for timelines

### You're done when

You can explain why pure push breaks for celebrities and pure pull breaks for read latency (the key trade-off).

## Concept 1 (Part 1 of 3): Requirements, Estimates, and the High-Level Design

### The idea in one line

A news feed has two very different paths: a **write path** (someone posts) that's relatively rare, and a **read path** (someone opens their feed) that's **far more frequent** and must be **fast**. The design is about **where to do the work**: copy posts into followers' feeds **when they're written**, or assemble feeds **when they're read**. Part 1 sets up the requirements, numbers and overall shape.

### Simple example: a newspaper delivery service

Imagine a city where anyone can publish a short newsletter, and you subscribe to the people you like.

- **Option 1 (push):** whenever someone publishes, the post office **copies it into every subscriber's letterbox** right away. Opening your letterbox is instant; everything's already there. But if a famous author has **50 million subscribers**, the post office must fill 50 million letterboxes for **every single** newsletter.
- **Option 2 (pull):** nobody copies anything. When you want to read, you **walk to the office of every person you follow** and collect their latest newsletters, then sort them. Publishing is free, but **reading is slow**, especially if you follow 500 people.

Real systems **mix** the two. Part 2 explains how.

### Step 1: Clarify requirements (0 to 5 minutes)

**Questions to ask:**

| Question | Why it matters |
|---|---|
| "Is the feed **chronological** or **ranked**?" | Ranking needs features and a scoring step |
| "How many **daily active users**? How many posts per user? How many feed views?" | Write vs read rates |
| "**Average and maximum** number of followers? Can users follow anyone (Twitter) or only friends with limits (Facebook ~5,000)?" | Fan-out cost and the celebrity problem |
| "What's in a post: text, images, video?" | Media pipeline and CDN |
| "How **fresh** must the feed be? Is a few seconds of delay OK?" | Allows asynchronous fan-out |
| "Do we need likes, comments, retweets/shares?" | Extra counters and events (often out of scope) |
| "Infinite scroll? How far back?" | Pagination and how much of each feed to keep |

**Requirements to state:**

| Functional | Non-functional |
|---|---|
| **Create a post** (text, up to a few images or a short video) | **Feed load fast**: p99 **< 200 ms** for the first page |
| **Follow / unfollow** users | **Highly available**: reading the feed matters more than perfect freshness |
| **View home feed**: posts from people you follow, newest (or best) first | **Eventual consistency** is fine: a new post can take **a few seconds** to appear |
| **Infinite scroll** (pagination) | Scales to **hundreds of millions** of users and **celebrities with 50M+ followers** |
| **View a user's profile timeline** (their own posts) | Durable posts, never lost |

**Out of scope (say it):** search, notifications, direct messages, ads, detailed ranking ML, likes/comments (mention briefly).

### Step 2: Estimates (5 to 10 minutes)

| Item | Estimate |
|---|---|
| **Daily active users** | **200 million** |
| **Posts per user per day** | 0.5 → **100 million posts/day** |
| **Post write rate** | 10⁸ ÷ 86,400 ≈ **1,200/s**, peak (×3) **~3,500/s** |
| **Feed views** | 10 per user per day → **2 billion/day** → **~23,000/s**, peak **~70,000/s** |
| **Read : write ratio** | ~**20 : 1** (feed views vs posts) |
| **Average followers** | **200** (but a few accounts have **tens of millions**) |
| **Fan-out writes (if pure push)** | 100M posts × 200 = **20 billion** feed inserts/day ≈ **230,000/s**, peak **~700,000/s** |
| **Post storage** | 100M × ~1 KB (text + metadata) = **100 GB/day** → **~36 TB/year** |
| **Media** | 20% of posts with media, ~500 KB average (after compression) → **~10 TB/day** to object storage |
| **Timeline cache** | Keep the **latest ~800 post IDs** per active user; ~16 bytes per entry (ID + score) → ~13 KB per user × 200M ≈ **~2.6 TB** in memory (Redis cluster), less if only recently active users are cached |

**Conclusions to say out loud:**

- **Reads dominate**, and they must be fast: the feed should be **pre-computed** or cheap to assemble.
- **Pure push** means **hundreds of thousands of writes per second**, and **one celebrity post = tens of millions of writes**: that's the problem Part 2 solves.
- Timelines fit in a **large Redis cluster** if we store **only post IDs**, not full posts.
- **Media** goes to object storage and a CDN (Day 15).

### Step 3: High-level design (10 to 20 minutes)

#### APIs

```
POST   /v1/posts                 { text, mediaIds[] }            → 201 { postId }
POST   /v1/users/{id}/follow                                      → 204
DELETE /v1/users/{id}/follow                                      → 204
GET    /v1/feed?limit=20&cursor=<opaque>                          → { posts[], nextCursor }
GET    /v1/users/{id}/posts?limit=20&cursor=<opaque>              → profile timeline
POST   /v1/media/uploads         { type, size }                   → { uploadUrl, mediaId }
```

#### The diagram

```
Clients ──→ CDN (media)
        ──→ API gateway (auth, rate limits)
              │
   ┌──────────┼─────────────────────────────┬──────────────────────┐
   ▼          ▼                             ▼                      ▼
Post Service  Feed Service (read path)     Graph Service          Media Service
   │            │  1. get timeline IDs       (follows)              (pre-signed S3,
   │            │     from Timeline Cache    store + cache           processing, CDN)
   │            │  2. merge celebrity posts
   │            │  3. hydrate posts + users
   │            │  4. rank, paginate
   ▼            ▼
Posts DB     Timeline Cache (Redis: feed:{userId} → recent post IDs)
   │ outbox          ▲
   ▼                 │
Kafka "post-created" ──→ Fan-out workers ──(followers from Graph Service)──┘
                          push post ID into each (non-celebrity) follower's timeline
```

#### The two main flows

**Write path (Asha posts):**

```
1. POST /v1/posts → Post Service stores the post (Posts DB) + outbox row (one transaction)
2. Outbox → Kafka "post-created" {postId, authorId, createdAt}
3. Fan-out workers: fetch Asha's followers (paged) from the Graph Service
   → for each follower: ZADD feed:{followerId} <timestamp> <postId>, trim to 800 entries
   (skipped for celebrity authors and inactive followers: Part 2)
4. Asha's own profile timeline also gets the post
```

**Read path (Ben opens his feed):**

```
1. GET /v1/feed → Feed Service reads feed:{ben} from the timeline cache (top 20 IDs)
2. Merges recent posts from celebrities Ben follows (pull, Part 2)
3. Hydrates IDs → full posts (post cache, then Posts DB) and author info (user cache)
4. Filters (deleted posts, blocked users), ranks if needed, returns 20 + nextCursor
```

### Before/after: how an answer sounds

**Before**

> "When a user opens the app, we query all the posts from the people they follow, sorted by time."

The interviewer will ask, "For 70,000 feed loads a second, each following 500 accounts?"

**After**

> "Reads outnumber posts about 20 to 1 and must load in under 200 milliseconds, so the feed is mostly pre-computed. A post is stored once, with an outbox event to Kafka; fan-out workers push its ID into each follower's timeline, a Redis sorted set of the latest 800 post IDs. Opening the feed reads that list, merges in recent posts from celebrities the user follows, hydrates the IDs from post and user caches, and returns a page with a cursor. Pure push would mean about 230,000 timeline writes a second on average and tens of millions for one celebrity post, which is why celebrities are handled differently."

### Remember this

- Clarify: **chronological vs ranked, DAU, posts and views per user, follower distribution, media, freshness**.
- Estimates: **~1,200 posts/s**, **~23,000 feed reads/s** (peak ~70k), **200 avg followers → ~230k fan-out writes/s**, **celebrities with 50M followers**, **~2.6 TB** of timeline IDs in Redis.
- Reads dominate and must be fast → **pre-compute** timelines; store **IDs only**, hydrate on read.
- Components: **Post, Graph, Feed, Media services**, **Kafka fan-out workers**, **timeline cache**, **post/user caches**, **CDN**.

### Quick self-check

Why does the timeline cache store only post IDs rather than full posts?

*(Answer: **Memory**: an ID and score are ~16 bytes, while a full post with text and metadata is ~1 KB, so storing full posts in 200 million timelines would need **~60 times more memory**. It also avoids **duplication**: the same post appears in thousands of timelines, and if it's edited or deleted, only **one** copy (in the post store/cache) needs to change. On read, the Feed Service **hydrates** the 20 IDs it needs from a **post cache** (popular posts are hot and cached once) and filters out deleted ones.)*

## Concept 1 (Part 2 of 3): Fan-out on Write vs Fan-out on Read, the Hybrid, and the Celebrity Problem

### The idea in one line

**Fan-out on write (push)** copies each new post into every follower's timeline **when it's posted**, so reads are instant but writes multiply. **Fan-out on read (pull)** gathers posts from everyone you follow **when you open the feed**, so writes are cheap but reads are slow. Neither works alone at scale: **push breaks for celebrities** (one post = tens of millions of writes) and **pull breaks for read latency** (hundreds of lookups per feed load). The **hybrid** pushes for normal users and pulls for celebrities. This is today's key trade-off.

### Simple example: a school notice board

- **Push:** when a teacher writes a notice, a helper **copies it into every pupil's personal folder**. Pupils open their folder and everything's there. For a class teacher with 30 pupils, easy. For the **head teacher with 2,000 pupils**, the helper is busy for hours every time.
- **Pull:** notices stay on each teacher's own board. Pupils **walk past every teacher's board** they care about and collect notices. The head teacher's notice costs nothing to post, but a pupil following 15 teachers walks to 15 boards **every time**.
- **Hybrid:** class teachers' notices are **copied** into folders (cheap), but the head teacher's notices stay on **one big board** in the hall that every pupil glances at. Pupils open their folder **and** look at the hall board.

### Fan-out on write (push)

```
Asha posts → fan-out workers → for each of Asha's 200 followers:
                                  ZADD feed:{follower} <ts> <postId>
Ben opens feed → ZREVRANGE feed:{ben} 0 19   → 20 post IDs, instantly
```

| Strengths | Weaknesses |
|---|---|
| **Reads are fast and cheap**: one cache lookup | **Write amplification**: one post → N timeline writes (N = followers) |
| Predictable read latency | **Celebrity posts**: N = 50 million → huge, slow bursts |
| Ranking/merging work done once per post | **Wasted work** for followers who never log in |
|   | Delay: a post reaches the last follower only after fan-out finishes |
|   | **Unfollow / delete** must clean up many timelines |

### Fan-out on read (pull)

```
Ben opens feed → get the 500 accounts Ben follows
              → fetch recent posts of each (500 lookups, or a big scatter-gather)
              → merge and sort → top 20
```

| Strengths | Weaknesses |
|---|---|
| **Writes are cheap**: a post is stored once | **Reads are slow and expensive**: hundreds of lookups per feed load, at ~70,000 loads/s |
| No wasted work for inactive users | **Tail latency**: the slowest of hundreds of lookups sets the response time |
| Always fresh; follow/unfollow takes effect immediately | Hot authors' post lists are read constantly (needs caching) |
| Celebrities cost nothing extra on write | Hard to rank across many sources quickly |

### Why each one breaks (the key trade-off)

#### Why pure push breaks for celebrities

```
A celebrity with 50,000,000 followers posts once.
Fan-out = 50,000,000 timeline writes.
Even at 1,000,000 writes/s across the whole cluster: ~50 seconds of full capacity.
Ten celebrities posting during a big event → minutes of backlog,
and every normal user's posts are stuck behind them in the queue.
```

| Problem | Effect |
|---|---|
| **Write storm** | One post creates a burst of tens of millions of writes, saturating Redis and the fan-out workers |
| **Delay for everyone** | Normal users' posts wait behind celebrity fan-out in the same queues |
| **Hot shards** | Writes concentrate on whichever cache shards hold followers' timelines, all at once |
| **Wasted memory and work** | Many of those 50M followers won't open the app for days |
| **Deletes and edits** | Removing a celebrity post means touching 50M timelines |

#### Why pure pull breaks for read latency

```
Ben follows 500 accounts. Opening the feed needs recent posts from all 500.
Even with caching, that's a scatter-gather over hundreds of keys per request,
× 70,000 feed loads per second = tens of millions of cache reads per second,
and p99 latency is set by the slowest of ~500 lookups.
```

| Problem | Effect |
|---|---|
| **Many lookups per read** | Reads multiply instead of writes, and reads are **20×** more frequent than writes |
| **Tail latency** | One slow shard among hundreds → slow feed (Day 17: tail latency) |
| **Merging and ranking at read time** | CPU cost on every feed load |
| **Latency target missed** | Can't meet **< 200 ms p99** at this scale without precomputation |

### The hybrid approach (what real systems do)

```
On post:
  author is a NORMAL user (followers < threshold, e.g. 100,000)?
      → PUSH the post ID into each ACTIVE follower's timeline
  author is a CELEBRITY (followers ≥ threshold)?
      → DON'T fan out. Just add it to the celebrity's own recent-posts list (hot, cached)

On read (Ben opens his feed):
  1. timeline IDs ← feed:{ben}                   (pushed posts from normal users)
  2. celebrity posts ← for each celebrity Ben follows (usually few, e.g. 10 to 50):
                       recent IDs from posts:{celebrity}  (cached, heavily read)
  3. merge by time (or score), take the top 20, hydrate, return
```

| Why it works | Detail |
|---|---|
| **Most authors have few followers** | Push is cheap for the vast majority of posts |
| **Few users are celebrities** | Their posts are pulled; each user follows only a handful of them, so the read-time merge is **small** |
| **Celebrity post lists are hot** | One cached list read by millions: perfect for caching (and local in-memory caches on Feed Service instances) |
| **Bounded work on both paths** | Writes: ≤ threshold per post. Reads: one timeline + a few celebrity lists |

#### Choosing the threshold

| Consideration | Detail |
|---|---|
| Typical value | Somewhere around **10,000 to 1,000,000** followers, tuned by measuring fan-out cost vs read-merge cost |
| Per-user flag | Mark accounts as "celebrity" (pull) when they cross it; some systems use **multiple tiers** |
| Users following **many** celebrities | Cap how many celebrity lists are merged live, or precompute a periodic "celebrity digest" for them |
| Sudden virality | An account that suddenly gains millions of followers switches to pull |

### Optimisations that make push cheaper

| Optimisation | Detail |
|---|---|
| **Skip inactive followers** | Only push to users **active in the last ~30 days**. For returning inactive users, **build the timeline on demand** (pull) when they log in, then resume pushing |
| **Asynchronous fan-out** via Kafka | The post request returns immediately; fan-out happens in the background in batches (Day 8) |
| **Batch writes** | Workers pipeline thousands of `ZADD`s per round trip, grouped by Redis shard |
| **Priority queues** | Separate queues so a big fan-out doesn't delay small ones (bulkheads, Day 13) |
| **Trim timelines** | Keep only the latest ~800 IDs per user (`ZREMRANGEBYRANK`); older pages come from pull/storage |
| **Idempotent fan-out** | Redis sorted sets ignore duplicate members, so redelivered events are harmless (Day 20) |

### Edge cases to mention

| Case | Handling |
|---|---|
| **New follow** | Backfill: add the followed user's recent posts into the follower's timeline (or just let the next pull include them) |
| **Unfollow** | Lazily filter at read time (cheap check against the follow list), and/or remove that author's IDs asynchronously |
| **Deleted post** | Mark deleted in the post store; **filter at hydration** time instead of removing from millions of timelines |
| **Blocked / muted users** | Filter at read time |
| **Edited post** | IDs don't change; hydration shows the latest version |
| **Cold start** (new user) | Seed with popular or suggested content |

### Before/after: how an answer sounds

**Before**

> "We'll use fan-out on write, so feeds are fast."

The interviewer will ask, "What happens when someone with 50 million followers posts?"

**After**

> "Pure push breaks for celebrities: one post becomes 50 million timeline writes, about a minute of the whole cluster's write capacity, delaying everyone else's posts and wasting work on followers who aren't active. Pure pull breaks the other way: every feed load would merge recent posts from hundreds of accounts, 70,000 times a second, and p99 would be set by the slowest of hundreds of lookups. So I'd use a hybrid: authors under about 100,000 followers are pushed asynchronously through Kafka into active followers' Redis timelines; celebrities aren't fanned out, and their recent posts live in hot cached lists that the Feed Service merges at read time. Inactive users don't receive pushes; their timeline is rebuilt by pull when they come back."

### Remember this

- **Push (fan-out on write):** fast reads, **write amplification**, celebrity storms, wasted work for inactive users.
- **Pull (fan-out on read):** cheap writes, **slow, expensive reads**, tail latency from hundreds of lookups.
- **Pure push breaks for celebrities** (50M writes per post). **Pure pull breaks for read latency** (hundreds of lookups × 70k feed loads/s).
- **Hybrid:** push for normal authors, **pull for celebrities** (cached recent-post lists merged at read time).
- Optimise push: **active followers only**, async Kafka fan-out, batching, priority queues, trimmed timelines, idempotent writes.
- Handle **follows, unfollows, deletes, blocks** mostly by **filtering at read time**.

### Quick self-check

A user follows 300 normal accounts and 200 celebrities. Their feed is slow even with the hybrid design. Why, and what would you do?

*(Answer: With the hybrid, the read path merges the **pushed timeline** plus the recent-post lists of **every celebrity** they follow: **200 extra lookups** per feed load, which brings back the **pull** problem for this user. Options: **cap** how many celebrity lists are merged live (e.g. the 20 most-engaged), and for the rest **precompute** a periodic "celebrity digest" for this user (a background job every few minutes merges those 200 lists into a small cached list); use **local in-memory caches** of celebrity lists in Feed Service instances (they're hot and shared by many users); or treat users who follow many celebrities as a special tier with partial push. Measure: most users follow only a few celebrities, so this only affects a small group.)*

## Concept 1 (Part 3 of 3): Storage, Timeline Cache, Ranking, and Pagination

### The idea in one line

Behind the fan-out logic sit four data stores, each chosen for its access pattern: **posts** (write-once, read by ID, huge volume), the **follow graph** (who follows whom, queried both ways), **media** (object storage + CDN), and the **timeline cache** (per-user lists of post IDs in Redis). On top of that, the feed needs **ranking** (at least basic) and **cursor-based pagination** so infinite scroll stays fast and correct while new posts keep arriving.

### Simple example: a library with a reading list

- The library's **shelves** hold every book once (post storage).
- The **membership register** records who's in which reading club (follow graph).
- **Large items** like maps and videos are kept in a separate **archive** with a quick-collect counter (media in object storage + CDN).
- Each member has a short **personal reading list** of book numbers (timeline cache). When they visit, the librarian fetches those books from the shelves (hydration).
- Members read the list **a page at a time**, and a **bookmark** remembers exactly where they stopped, even if new books were added to the top meanwhile (cursor pagination).

### Post storage

#### Access patterns

| Pattern | Frequency |
|---|---|
| **Get post by ID** (hydration, batches of ~20) | **Very high** |
| Create post | ~1,200/s (peak ~3,500/s) |
| **Get a user's recent posts** (profile, celebrity pull) | High |
| Edit / delete | Low |

#### Data model

```
posts                                     -- by ID, for hydration
  post_id (Snowflake: time-sortable), author_id, text, media_ids[], created_at,
  visibility, deleted, like_count (approximate; Part 2 of counters below)

user_posts                                -- a user's own timeline
  PRIMARY KEY (author_id, post_id DESC)   -- recent posts by author, newest first
```

| Choice | Why |
|---|---|
| **Snowflake-style IDs** (timestamp + worker + sequence) | Unique without coordination, and **sortable by time**, so IDs double as a time order and a cursor |
| **Wide-column / key-value store** (Cassandra, DynamoDB) or **sharded MySQL** (as Twitter/Instagram historically did) | ~36 TB/year, write-once, read by key. Shard **posts by post_id**, **user_posts by author_id** |
| **Post cache** (Redis/Memcached) | Hydration reads are extremely hot for popular posts; cache by post ID with TTL |
| **Counters** (likes, replies) | Updated asynchronously and approximately: per-post counters in Redis, flushed in batches; never fan out like counts to timelines |

### Follow graph storage

#### Access patterns

| Query | Used by |
|---|---|
| **Who does X follow?** (following list) | Feed read (which celebrities to pull), unfollow filtering |
| **Who follows X?** (followers list, paged) | **Fan-out workers** (can be millions of rows) |
| Does A follow B? | Filtering, UI buttons |
| Follower / following **counts** | Profiles, celebrity threshold |

#### Data model

```
following   PRIMARY KEY (follower_id, followee_id)     -- "who do I follow?"
followers   PRIMARY KEY (followee_id, follower_id)     -- "who follows me?" (paged)
counts      (user_id, followers_count, following_count) -- maintained asynchronously
```

| Choice | Why |
|---|---|
| **Two tables, one per direction** (denormalised) | Both queries are single-partition range scans. Writes go to both (in one transaction if same DB, or via an event) |
| Partition by the **first ID** | Fan-out reads `followers` for an author in pages of e.g. 5,000 |
| Sharded **MySQL/PostgreSQL**, Cassandra, or a dedicated graph service (Twitter built **FlockDB**; Facebook uses **TAO**) | Simple adjacency lists are enough: no need for a general graph database for "who follows whom" |
| **Cache** following lists for active users | The Feed Service needs them on every read |
| **Celebrity flag** on the user | Decides push vs pull (Part 2) |

**Huge follower lists** (50M rows for one celebrity) are fine as a partitioned list because celebrities **aren't fanned out**; for large-but-below-threshold accounts, fan-out reads them in **pages**.

### Media handling

Exactly the Day 15 pattern:

```
1. Client → Media Service: request upload → pre-signed S3 URL + mediaId
2. Client uploads directly to S3 (multipart for video)
3. Async pipeline: scan, resize images (thumbnail, small, large), transcode video (HLS),
   strip location metadata
4. Client creates the post with mediaIds
5. Feeds return CDN URLs; clients pick the size for their screen
```

| Point | Why |
|---|---|
| **Bytes never go through post or feed services** | ~10 TB/day of media |
| **Multiple sizes** and formats (WebP/AVIF, HLS) | Fast loads on mobile |
| **CDN** with long cache lifetimes | Media is immutable once processed |
| **Tiering** of old media (Day 15) | Cost |

### Timeline cache design

```
feed:{userId}   → Redis SORTED SET   member = postId, score = timestamp (or rank score)
                  keep top ~800 entries (ZREMRANGEBYRANK after each ZADD)
posts:{authorId} → recent post IDs of celebrities (pull path), sorted set, hot
post:{postId}    → hydrated post JSON (post cache), TTL
user:{userId}    → profile summary (name, avatar), TTL
```

| Decision | Reason |
|---|---|
| **Sorted sets** | Ordered by score, `ZREVRANGEBYSCORE` gives pages directly, duplicates ignored (idempotent fan-out) |
| **IDs only, capped at ~800** | Memory: ~2.6 TB for 200M users, mostly less (inactive users skipped) |
| **Redis Cluster**, sharded by user ID, with replicas | Spread ~700k writes/s and ~70k reads/s; survive node loss |
| **Only active users** | Users inactive > 30 days are evicted; their feed is rebuilt by pull when they return (cache-aside, Day 6) |
| **Rebuild on a miss** | Feed Service pulls recent posts from followed users (bounded), writes the timeline back |
| **Cache is not the source of truth** | Posts and follows live in databases; timelines can always be rebuilt (Day 16's lesson) |
| **Local caches** for celebrity lists and hot posts | Each Feed Service instance keeps them in memory for seconds, absorbing millions of identical reads |

#### Hydration path

```
20 post IDs → MGET post:{id}... from the post cache (one round trip)
            → misses → batch fetch from Posts DB → fill cache
            → MGET user:{authorId}... for author names/avatars
            → drop deleted posts, blocked authors, unfollowed authors
            → if fewer than 20 left, fetch more IDs and repeat
```

**Batching** matters: one feed load should be a few batched round trips, never 40 individual calls (Day 19's N+1).

### Ranking basics

| Approach | How | Notes |
|---|---|---|
| **Reverse chronological** | Sort by post time | Simple, predictable, easy to paginate. A good default in interviews |
| **Simple scoring** | `score = f(recency, engagement, affinity)`, e.g. likes and replies in the last hour, how often the viewer interacts with the author | Computed when the post is pushed (store as the sorted-set score) and/or adjusted at read time |
| **ML ranking** (real large feeds) | **Candidate generation** (pull a few hundred candidates: timeline + celebrities + recommendations) → **ranking model** scores them → **re-ranking** (diversity, remove duplicates, policy) | Mention at a high level; out of scope to design fully |

**Typical interview answer:** "Start chronological. For ranking, the timeline provides candidates; a ranking service scores the top few hundred with features like recency, engagement and the viewer's affinity to the author, then we apply diversity rules. Ranking happens at read time on a bounded candidate set, so cost is predictable."

### Pagination: cursor-based

#### Why not OFFSET

```
Page 1: posts 1 to 20.
Meanwhile 5 new posts arrive at the top.
Page 2 with OFFSET 20: returns old posts 16 to 35 → the user sees 5 posts TWICE.
(And deep OFFSETs are slow in databases.)
```

#### Cursor pagination

```
GET /v1/feed?limit=20
→ { posts: [...20...], nextCursor: "eyJzY29yZSI6MTczMjg..." }   (opaque, e.g. base64 of
                                                                  {lastScore, lastPostId})
GET /v1/feed?limit=20&cursor=eyJzY29yZSI6MTczMjg...
→ Redis: ZREVRANGEBYSCORE feed:{ben} (lastScore -inf LIMIT 0 20
  (exclusive of the last item; ties broken by postId)
```

| Benefit | Detail |
|---|---|
| **Stable while new posts arrive** | The cursor points to "**older than this item**," so inserts at the top don't shift pages |
| **Fast** | A range query from a known position, no scanning past skipped items |
| **Opaque** | Clients can't tamper with internals; you can change the format later |
| **New posts at the top** | A separate "**newer than**" request (or a "5 new posts" banner) fetches posts above the first item |
| **Beyond the cached 800** | When the cursor goes past the cache, fall back to **pull** from `user_posts` of followed users (rare: few users scroll that far) |

### Failure handling (one minute in the interview)

| Failure | Effect and handling |
|---|---|
| **Fan-out workers lag** (Kafka backlog) | Posts appear late in feeds; reads still work. Monitor **consumer lag**; scale workers; prioritise small fan-outs |
| **Timeline cache shard down** | Replica promotion; on misses, **rebuild by pull** (slower but correct). Protect the DB with request coalescing and rate limits (Day 6) |
| **Post cache down** | Hydration falls back to the Posts DB with limits; serve stale/partial pages rather than fail |
| **Celebrity posts during a big event** | Pull path: hot lists cached locally; no fan-out storm |
| **Graph Service slow** | Fan-out slows (async, acceptable); reads use cached following lists |

### Before/after: how an answer sounds

**Before**

> "Feeds are stored in the database and we use OFFSET and LIMIT to page through them."

The interviewer will ask, "What happens to page 2 when ten new posts arrive while I'm reading page 1?"

**After**

> "Timelines are Redis sorted sets of post IDs scored by time, capped at 800 per active user, sharded by user ID. Pages use an opaque cursor holding the last score and post ID, so the next page is a range query for items older than that point, stable even as new posts arrive at the top, with a separate 'newer than' call for the '5 new posts' banner. Hydration batches the 20 IDs through the post and user caches, filters deleted or blocked content, and fetches more if needed. Posts use time-sortable Snowflake IDs in a store sharded by post ID, with a per-author table for profiles and celebrity pulls; the follow graph is two denormalised adjacency tables, one per direction, and media goes through pre-signed S3 uploads and a CDN."

### Remember this

- **Posts:** Snowflake IDs (time-sortable), stored once, sharded by post ID; `user_posts` by author; **post cache** for hydration; counters async.
- **Follow graph:** **two adjacency tables** (following, followers), partitioned by the first ID, cached; **celebrity flag**.
- **Media:** pre-signed uploads, async processing, **CDN**, multiple sizes.
- **Timeline cache:** Redis **sorted sets of IDs**, **~800 per active user**, sharded, rebuilt by pull on a miss; **not** the source of truth.
- **Hydrate in batches**, filter at read time (deleted, blocked, unfollowed).
- **Ranking:** start **chronological**; real feeds use **candidates → scoring → re-ranking**.
- **Pagination:** **cursor** (last score + ID), stable under new inserts; never OFFSET.

### Quick self-check

A user deletes a post that was already pushed into 80,000 followers' timelines. How do you make sure nobody sees it, without 80,000 cache writes on the critical path?

*(Answer: Mark the post as **deleted** in the post store (and invalidate its entry in the **post cache**), so **hydration filters it out** wherever its ID appears: no follower ever sees it, even though the ID still sits in their timelines. If the page then has fewer than 20 posts, the Feed Service fetches more IDs. Optionally, an **asynchronous cleanup** job removes the ID from timelines in the background (via the same fan-out workers), but correctness doesn't depend on it. Also remove it from the author's `user_posts` list and any celebrity list, and purge media from the **CDN** if required.)*

## Concept 2: The 40-Minute News Feed Answer, Comparing with References, and the One-Page Summary

### The idea in one line

With the design in place, today's last step follows the Week 4 rhythm: present it in **40 minutes**, **compare** your version with a reference solution to find what you missed, and write a **one-page summary** of the key trade-offs. This concept gives you the pacing, the points references usually emphasise, a self-review checklist, and a model one-page summary.

### Simple example: checking your homework against the answer key

After solving a maths problem yourself, you compare with the answer key. You don't just check the final number: you look at **where your method differed**, which steps you **skipped**, and which **shortcuts** the answer used. Then you write a **short note** so you remember it next time. That's the 30-minute comparison and the 30-minute summary.

### The pacing plan (45-minute interview)

| Time | Step | What you do |
|---|---|---|
| **0 to 5 min** | Clarify | Chronological or ranked, DAU, posts/views per user, follower distribution (celebrities!), media, freshness. State out of scope |
| **5 to 10 min** | Estimate | Posts/s, feed reads/s, read:write ratio, **fan-out writes/s**, celebrity fan-out, timeline cache size, storage, media. **Conclusions** |
| **10 to 20 min** | High-level design | APIs, diagram, **write path** (post → outbox → Kafka → fan-out → timelines) and **read path** (timeline → merge celebrities → hydrate → rank → page) |
| **20 to 35 min** | Deep dives | **Push vs pull vs hybrid + celebrity problem** (always), then timeline cache, storage, pagination, ranking as time allows |
| **35 to 45 min** | Trade-offs | The key trade-off in one breath, failures (fan-out lag, cache loss), what breaks at 10×, monitoring |

### What reference solutions usually emphasise (check yourself against these)

| Point | Why it matters |
|---|---|
| **Separate write and read paths**, with the read path optimised | Feed reads ≫ posts |
| **Fan-out on write via a message queue**, asynchronous | Post request returns immediately |
| **Hybrid push/pull** with a **celebrity threshold** | The core trade-off |
| **Skip inactive users** in fan-out | Big saving in writes and memory |
| **Cache layers**: timeline (IDs), post (content), user (profile), social graph, counters | Most references draw several caches |
| **Store IDs in timelines, hydrate on read** | Memory and consistency |
| **Cursor pagination** | Stability and performance |
| **Media in object storage + CDN** | Never through the app servers |
| **Ranking pipeline** at a high level | Candidates → scoring → re-ranking |
| **Graph storage** design | Both directions, sharding |
| **Failure modes and monitoring** | Fan-out lag, hot keys, cache rebuilds |

**Commonly missed points:** inactive users, deleting posts (filter at read), new follows (backfill), users who follow many celebrities, hot posts in the post cache (local caching), and counters not being fanned out.

### The model answer, in short

**Minutes 0 to 5:**

> "I'll clarify, estimate, sketch the design, go deep on fan-out, then trade-offs. I'll assume a chronological feed with simple ranking later, 200 million daily users posting about once every two days and opening the feed ten times a day, an average of 200 followers but some accounts with tens of millions, text plus images and short video, and up to a few seconds of delay before a post appears. Feeds must load in under 200 milliseconds. Search, notifications and messaging are out of scope."

**Minutes 5 to 10:**

> "That's about 1,200 posts a second, peaking near 3,500, and 23,000 feed loads a second, peaking around 70,000, so reads outnumber writes about 20 to 1. Pure push would be about 230,000 timeline inserts a second on average, and a 50-million-follower account would generate 50 million writes per post. Timelines of 800 post IDs at 16 bytes are about 13 KB per user, roughly 2.6 TB for everyone, less if only active users are cached. Posts are about 100 GB a day; media about 10 TB a day. So: precompute feeds, store IDs not posts, treat celebrities differently, and put media behind a CDN."

**Minutes 10 to 20:** APIs, the diagram, then both paths.

**Minutes 20 to 35:** the push/pull analysis and the hybrid (always), then timeline cache, storage and cursor pagination.

**Minutes 35 to 45:** the key trade-off in one breath, failure handling, 10× growth, monitoring.

### The key trade-off, in one breath

> "Pure push gives instant reads but breaks for celebrities, because one post means tens of millions of timeline writes, delaying everyone and wasting work on inactive followers. Pure pull makes posting free but breaks read latency, because every feed load has to merge hundreds of authors' posts, 70,000 times a second, with p99 set by the slowest lookup. The hybrid pushes for normal authors to active followers and pulls celebrities' posts at read time from hot, cached lists, so both paths have bounded work."

### What breaks first at 10×

| Pressure | Mitigation |
|---|---|
| **Fan-out writes** (~2.3M/s average) | More Kafka partitions and workers, lower the celebrity threshold, stricter "active user" definition, batch writes per shard |
| **Timeline cache memory** | Shorter timelines (e.g. 400 IDs), compact encodings, evict inactive users sooner |
| **Hot posts and celebrity lists** | Local in-process caches on Feed Service instances, request coalescing |
| **Post storage** | More shards; tier old posts to cheaper storage |
| **Ranking cost** | Smaller candidate sets, precomputed features |

### What to monitor

| Metric | Why |
|---|---|
| **Feed load p99** and error rate (SLO) | User experience |
| **Fan-out lag** (Kafka consumer lag, time from post to appearing in feeds) | Freshness |
| **Timeline cache hit ratio** and rebuild rate | Cache health; rebuild storms hit the DB |
| **Hydration batch latency**, post cache hit ratio | Read path cost |
| Redis memory and **hot shards** | Capacity |
| Posts/s and feed loads/s vs last week | Traffic anomalies |

### Self-review checklist

Score yourself honestly after a timed run (1 point each).

**Clarify and estimate (8)**

- [ ] Asked chronological vs ranked
- [ ] Asked about follower distribution and celebrities
- [ ] Stated freshness (eventual consistency OK) and latency targets
- [ ] Stated out of scope
- [ ] Posts/s and feed reads/s, with peak
- [ ] Fan-out writes/s and celebrity fan-out
- [ ] Timeline cache size
- [ ] Conclusions that shape the design

**Design (8)**

- [ ] APIs including cursor pagination and media upload
- [ ] Clear diagram with separate write and read paths
- [ ] Asynchronous fan-out through a queue (with outbox)
- [ ] Timelines store IDs; hydration from caches in batches
- [ ] Follow graph in both directions
- [ ] Post storage and ID scheme (Snowflake)
- [ ] Media via object storage + CDN
- [ ] Ranking approach (at least chronological + a sketch of scoring)

**Key trade-off and edge cases (8)**

- [ ] Why pure push breaks for celebrities (with numbers)
- [ ] Why pure pull breaks for read latency (with numbers)
- [ ] Hybrid with a threshold, and how reads merge celebrity posts
- [ ] Inactive users skipped and rebuilt on return
- [ ] Deletes, unfollows and blocks filtered at read time
- [ ] New follows (backfill or pull)
- [ ] Users following many celebrities
- [ ] Failure handling (fan-out lag, cache loss)

**Delivery (6)**

- [ ] Finished within 40 minutes
- [ ] Said the plan at the start
- [ ] Checked in with the interviewer
- [ ] Reasons and costs, not just names
- [ ] Clean diagram
- [ ] Monitoring and what breaks at 10×

**Scoring (30 points):** 26 to 30 strong; 20 to 25 redo the weakest section; below 20 re-read Parts 1 to 3 and redo the run.

### The one-page summary (model)

```
NEWS FEED: ONE-PAGE SUMMARY
Scale:   200M DAU; ~1.2k posts/s (3.5k peak); ~23k feed loads/s (70k peak)
         read:write ≈ 20:1
         avg 200 followers → ~230k fan-out writes/s; celebrities up to 50M followers
Write:   Post Service → Posts DB + outbox → Kafka → fan-out workers
         → push post ID into ACTIVE followers' Redis timelines (sorted set, ≤800 IDs)
         celebrities (≥ ~100k followers): NO fan-out; posts kept in hot cached lists
Read:    timeline IDs + merge celebrity lists → hydrate (post/user caches, batched)
         → filter deleted/blocked/unfollowed → rank (chronological → scoring) → cursor page
Storage: posts by post_id (Snowflake, time-sortable); user_posts by author;
         follow graph as two adjacency tables; media in S3 + CDN; counters async
KEY TRADE-OFF: push = fast reads, breaks for celebrities (write storms, wasted work);
               pull = cheap writes, breaks read latency (hundreds of lookups per load);
               hybrid = push normal authors, pull celebrities
Edge cases: inactive users rebuilt by pull; deletes filtered at read; follow backfill;
            users following many celebrities → cap or digest
Failures:   fan-out lag (monitor consumer lag); cache loss → rebuild by pull (rate-limited)
Monitor:    feed p99 SLO, fan-out lag, cache hit ratio, hot shards
```

### Before/after: how an answer sounds

**Before**

> "It's like Twitter: we fan out tweets to followers and cache the feeds."

The interviewer will ask, "What did you decide about celebrities, inactive users and deleted posts, and why?"

**After**

> "Normal authors' posts are pushed asynchronously to active followers' timelines; celebrities above about 100,000 followers are pulled at read time from hot cached lists; inactive users get their timeline rebuilt by pull when they return; and deleted posts, blocks and unfollows are filtered during hydration, so we never rewrite millions of timelines. Each choice keeps both the write and read paths bounded."

### Remember this

- Week 4 rhythm: **15 min requirements and numbers, 45 min design alone, 30 min compare with a reference, 30 min one-page summary**.
- Pace: **5, 5, 10, 15, 10** minutes; always cover **push vs pull vs hybrid**.
- References stress: **async fan-out, hybrid with threshold, skip inactive users, IDs + hydration, several caches, cursor pagination, media + CDN, ranking pipeline**.
- Commonly missed: **inactive users, deletes, new follows, many-celebrity followers, counters**.
- Keep the **key trade-off** as one memorised paragraph.

### Quick self-check

In your comparison with a reference solution, you notice it keeps a separate "**social graph cache**" and a "**counters cache**," while your design only had a timeline cache and a post cache. Why would those two extra caches matter?

*(Answer: The **social graph cache** (following lists, follower counts, celebrity flags) is read on **every feed load** (to know which celebrities to pull and to filter unfollows) and by fan-out workers, so hitting the graph database each time would add load and latency. The **counters cache** holds likes, replies and shares, which change very frequently: keeping them in Redis (updated asynchronously, flushed in batches) avoids heavy write traffic on the post store and lets hydration show counts cheaply without fanning counts out to timelines. Both keep the read path to a few batched cache lookups.)*

## Day 22 Wrap-up

### Day 22 is complete

You've covered the news feed case study:

1. Requirements, estimates and the high-level design (write path and read path)
2. Fan-out on write vs fan-out on read, the hybrid, and the celebrity problem
3. Storage (posts, follow graph, media), the timeline cache, ranking and cursor pagination
4. The 40-minute answer, comparing with references, a self-review checklist, and a model one-page summary

### Practice for today (the Week 4 rhythm, 2 hours)

- **15 min:** read the problem again and write down your own requirements and numbers.
- **45 min:** design the news feed **on paper, without looking**, covering:
    - Fan-out on write vs read, and the hybrid
    - The celebrity problem with numbers
    - Feed storage, ranking basics and cursor pagination
    - Follow graph, post storage and media
    - The timeline cache
- **30 min:** compare with a reference solution (Alex Xu, Hello Interview, or ByteByteGo) and with Concepts 1 and 2 here. List what you **missed**.
- **30 min:** write your own **one-page summary** with the key trade-offs.

### You're done with Day 22 when

You can explain why pure push breaks for celebrities and pure pull breaks for read latency, and how the hybrid fixes both.
