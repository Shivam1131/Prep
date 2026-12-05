# System Design Study Notes

**Day 27: Case Study, Typeahead and Web Crawler**

## Syllabus for Day 27: Case Study, Typeahead (Search Autocomplete) and Web Crawler

Today has two classic problems that both revolve around **text and the web**. **Typeahead** (search autocomplete) must return the best suggestions for a prefix like "how to ma" in **tens of milliseconds**, for every keystroke of millions of users. A **web crawler** must download **billions of pages** politely and efficiently, without getting lost in infinite loops or downloading the same content twice. Both use ideas from Days 15 and 16 (inverted indexes, Bloom filters, batch vs stream processing) and Day 13 (rate limiting).

Week 4 rhythm:

- **15 min:** read the problem and write down requirements and numbers.
- **45 min:** design it on your own, on paper, with no references.
- **30 min:** compare with a reference solution (Alex Xu, Hello Interview, or ByteByteGo) and note what you missed.
- **30 min:** write a one-page summary with the key trade-offs.

### Focus

- Typeahead: trie vs inverted index, top-K suggestions, ranking by frequency, offline aggregation vs real-time updates, caching popular prefixes
- Web crawler: URL frontier, politeness (robots.txt, rate per domain), deduplication (hashing, Bloom filter), handling traps, distributed crawling, priority and freshness

### You're done when

You can explain freshness of suggestions vs the cost of updating them in real time (the key trade-off).

## Concept 1 (Part 1 of 2): Typeahead, Requirements, Data Structures, and Serving

### The idea in one line

Typeahead returns the **top K** (usually 5 to 10) most relevant completions for a **prefix**, on **every keystroke**, in well under **100 ms**. The trick is to do almost all the work **in advance**: store a **trie** (prefix tree) where each node already holds its **precomputed top-K list**, serve it from **memory**, and **cache** popular prefixes everywhere, from the browser to the CDN.

### Simple example: a dictionary's thumb index

A big paper dictionary has **thumb tabs** cut into the edge: A, B, C... You put your thumb on "M," and you're already in the right section. Now imagine a magic dictionary where, the moment you open the "MA" page, the **ten most-looked-up words** starting with "MA" are printed in a box at the top. You don't scan anything; the answer is **already waiting** on that page.

That's a trie with precomputed top-K suggestions at each node.

### Step 1: Clarify requirements (0 to 5 minutes)

**Questions to ask:**

| Question | Why it matters |
|---|---|
| "Suggestions for **what**: search queries, products, people, places?" | Data source and ranking signals |
| "How many suggestions, and ranked by what (**popularity**, recency, personalisation)?" | Top-K and scoring |
| "How **fresh** must suggestions be? Do trending topics need to appear within minutes?" | Offline vs real-time pipeline (the key trade-off) |
| "**Languages**, spelling correction, matching in the middle of words?" | Prefix-only vs fuzzy, tokenisation |
| "Scale: **users**, **searches per day**?" | Request rate (every keystroke!) |
| "Filtering of **offensive** or unsafe suggestions?" | Blocklists, policy |
| "**Personalised** suggestions?" | Per-user data, privacy |

**Requirements to state:**

| Functional | Non-functional |
|---|---|
| Return **top 5 to 10** completions for a prefix | **Latency < 100 ms** end to end (the server part ideally **< 10 to 20 ms**) |
| Rank by **popularity** (query frequency), with recency boosts | **Highly available**: autocomplete is non-critical, but users notice if it disappears |
| Update suggestions as query trends change | **Scales** to every keystroke of every user |
| Filter offensive or blocked terms | **Freshness**: daily is fine for most; trending within **minutes** for news (key trade-off, Part 2) |
| English, lowercase, prefix matching (extensions: multi-language, fuzzy) |   |

### Step 2: Estimates (5 to 10 minutes)

| Item | Estimate |
|---|---|
| **Daily active users** | **100 million** |
| **Searches per user per day** | 10 → **1 billion searches/day** |
| **Keystrokes per search** | ~**15** characters typed, but clients send a request only after a short pause (**debounce**), say **~5 requests per search** |
| **Suggestion requests** | 1B × 5 = **5 billion/day** → ~**58,000/s**, peak **~150,000/s** |
| **Unique queries** to index | Hundreds of millions; keep the **top ~100 million** by frequency |
| **Trie size** | 100M queries × ~20 chars, with shared prefixes, plus top-K lists per node: roughly **tens of GB**: fits in memory on a few large servers, or sharded |
| **Query logs** | 1B searches × ~100 bytes ≈ **100 GB/day** for the aggregation pipeline |

**Conclusions:**

- **Reads dominate massively** (150k/s at peak) and must be **fast** → serve from **memory**, with **precomputed** top-K lists.
- Popular prefixes (short ones especially) are **extremely hot** → **cache** at every layer.
- The data **changes slowly** for most prefixes → building the index **offline** in batches is cheap; **real-time** updates are where the cost lies (Part 2).

### Data structures: trie vs inverted index

#### The trie (prefix tree)

```
                    (root)
                 /     |     \
               m       t      ...
              /
             a
           /   \
          k     p          node "ma" stores top-K:
         /       \           [make (900k), map (650k), mango (400k), ...]
        e         s
        │          ╲
  "make" (900k)    "maps" (300k)
   ...
```

| Operation | Naive trie | Optimised trie |
|---|---|---|
| Find the prefix node | O(length of prefix) | Same |
| Get the top K under that node | Traverse **all** descendants and sort: **slow** for short prefixes ("a" has millions) | **Precompute and store top K at every node**: O(1) after finding the node |

| Optimisation | Detail |
|---|---|
| **Top-K cached at each node** | The main trick: reads become "walk ~10 characters, return a list." Costs extra memory and makes **updates more expensive** (a new popular query changes the top-K of every ancestor) |
| **Limit prefix length** | Users rarely type 50 characters before choosing; cap at ~20 to 50 |
| **Compressed trie (radix tree)** | Merge single-child chains ("m-a-k-e" → "make"): far fewer nodes |
| **Store query IDs, not strings, in top-K lists** | Less memory |

#### The inverted index alternative (Day 16)

Use a search engine (Elasticsearch/OpenSearch) with **edge n-gram** analysis (`m`, `ma`, `mak`, `make`) or a **completion suggester** (which internally uses an in-memory finite state transducer, a compact trie-like structure).

|   | Trie with top-K per node | Inverted index / search engine |
|---|---|---|
| Latency | **Lowest** (memory walk + precomputed list) | Low, but higher (query, scoring) |
| Prefix only vs anywhere | Prefix of the **whole query** | Can match **any word** in the phrase ("york" → "new york hotels"), fuzzy matching, typo tolerance |
| Ranking | Precomputed (static scores) | Flexible scoring at query time (popularity + text relevance + personalisation) |
| Updates | Rebuild or update nodes (expensive for top-K) | Index new documents in near-real-time (~1 s refresh) |
| Operational effort | Custom service | Off-the-shelf |
| Best for | **Web-scale query autocomplete** with strict latency | **Product/entity search boxes**, mid-scale, richer matching |

**Interview answer:** "For web-scale query autocomplete, a trie with precomputed top-K per node, held in memory and sharded. For a product search box in an e-commerce site, Elasticsearch's completion suggester or edge n-grams is simpler and supports fuzzy, mid-word matching."

### High-level design

```
SERVING PATH
Browser/app (debounce ~100 to 200 ms, local cache of recent prefixes)
   │ GET /suggest?q=ma
   ▼
CDN / edge cache (popular short prefixes cached for minutes)
   ▼
API gateway → Suggestion Service (stateless)
                 │ 1. normalise prefix (lowercase, trim)
                 │ 2. look up shard for the prefix → in-memory trie (replicated)
                 │ 3. return top-K, filtered (blocklist), optionally re-ranked
                 ▼
              Trie servers (in-memory, sharded by prefix range, replicated)

DATA PATH (Part 2)
Search logs → Kafka → aggregation (batch daily/hourly + streaming for trends)
   → frequency table → trie builder → new trie snapshots → load into trie servers
```

#### Sharding the trie

| Strategy | Detail | Watch out |
|---|---|---|
| **By first character(s)** ("a" to "c" on shard 1...) | Simple routing | **Uneven**: far more queries start with "s" than "x" |
| **By prefix ranges chosen from data** (balance by query volume) | Even load, decided when building the trie | Ranges recomputed per build |
| **Replicate whole trie** if it fits in memory (tens of GB) | Each server can answer any prefix; scale by adding replicas | Simplest when it fits |

#### Caching popular prefixes

| Layer | What | TTL |
|---|---|---|
| **Browser / app** | Results for prefixes typed recently in this session (typing "ma" then backspacing) | Session |
| **CDN / edge** | Short, popular prefixes ("a", "ma", "how to") with `Cache-Control: public, max-age=...` | Minutes to an hour |
| **Suggestion Service** | In-process cache of the hottest prefixes | Seconds to minutes |
| **Precomputed tables** | For prefixes of 1 to 3 characters, a **simple map** prefix → top-K | Rebuilt with the trie |

Short prefixes are both the **hottest** and the **most expensive** without precomputation, so caching them gives the biggest win.

#### Client-side behaviour

| Technique | Why |
|---|---|
| **Debounce** (wait ~100 to 200 ms after typing stops) | Cuts requests per search sharply |
| **Cancel** in-flight requests when the user types more | Avoid wasted work and out-of-order results |
| **Reuse results**: if "mak" returned 10 results all starting with "make", filter locally for "make" | Fewer requests |
| **Prefetch** next likely prefixes (sometimes) | Lower perceived latency |
| **HTTP/2 or keep-alive** connections | Avoid connection setup per keystroke |

### Before/after: how an answer sounds

**Before**

> "For each keystroke we run a SQL query with LIKE 'prefix%' ordered by count."

The interviewer will ask, "At 150,000 requests a second, with the prefix 'a' matching millions of rows?"

**After**

> "Suggestions are served from an in-memory trie where every node already stores its top 10 completions, so a lookup is a walk of a few characters plus returning a precomputed list, well under 10 milliseconds. The trie is built offline from aggregated query logs, compressed as a radix tree, and either replicated whole or sharded by prefix ranges balanced by traffic. Clients debounce typing and cache recent prefixes, the CDN caches popular short prefixes for minutes, and the service keeps an in-process cache of the hottest ones. Results pass a blocklist filter before returning."

### Remember this

- Requirements: **top 5 to 10**, **< 100 ms** (server **< 20 ms**), popularity ranking, freshness, filtering.
- Estimates: **~150k suggestion requests/s at peak** (with debounce), trie of **tens of GB**, **~100 GB/day** of logs.
- **Trie with precomputed top-K per node**: fast reads, more memory, **expensive updates**. Compress (radix), cap prefix length, store IDs.
- **Inverted index / completion suggester**: mid-word and fuzzy matching, flexible ranking, simpler ops; better for product search boxes.
- Serve from **memory**; **shard** by balanced prefix ranges or **replicate** the whole trie; **cache** popular prefixes in the browser, **CDN**, and service.
- Clients **debounce**, **cancel**, and **reuse** results.

### Quick self-check

Why are short prefixes like "a" or "th" both the most important and the most dangerous for performance, and how does the design handle them?

*(Answer: They're typed by **almost every user** at the start of every search, so they're the **hottest** requests, and in a naive trie they have the **largest subtrees** (millions of descendants), so finding the top K would mean scanning and sorting huge numbers of entries. The design **precomputes top-K at every node** (so "a" is as cheap as "amazon"), keeps a simple **map for 1 to 3 character prefixes**, and **caches** them heavily at the **CDN**, in the **service**, and in the **browser**, so most of those requests never reach the trie servers.)*

## Concept 1 (Part 2 of 2): Typeahead Data Pipeline, Ranking, and the Freshness vs Cost Trade-off

### The idea in one line

Suggestions come from **what people search**. Search logs are **aggregated** into query frequencies, which build the trie and its top-K lists. Doing this **offline** (hourly or daily batches) is **cheap and stable** but **slow** to reflect new trends; updating the trie **in real time** makes trends appear within seconds but is **expensive and risky** (every popular query updates many nodes, and spam can surface instantly). The practical answer is a **hybrid**: a big offline trie plus a small, fast **trending layer**.

### Simple example: a newspaper's "most read" box

A newspaper prints a "**most read this week**" box in each daily edition, calculated overnight (offline). It's cheap and reliable, but when big news breaks at 10 a.m., the box doesn't show it until tomorrow.

The website adds a **live "trending now" strip**, updated every minute from a smaller, fast counter. It catches breaking news, but it costs more to run, and editors must watch it so nothing embarrassing appears.

The printed box and the live strip together are the hybrid.

### The data pipeline

```
Every search ──→ log event {query, timestamp, userId (hashed), locale, clicked?}
     │
     ▼ Kafka "search-logs"
┌────────────────────────────┬─────────────────────────────────────┐
│ OFFLINE (batch, daily/hourly)│ REAL-TIME (stream, every minute)    │
│ Spark over the data lake:   │ Flink: windowed counts per query    │
│  normalise, filter spam,    │  (last 5 min / 1 h), detect spikes  │
│  count per query with time  │  vs normal levels → "trending" list │
│  decay → frequency table    │  (small: thousands of queries)      │
│  → build trie + top-K       │  → filtered → pushed to a small     │
│  → snapshot to object store │    in-memory trending trie/map      │
└────────────────────────────┴─────────────────────────────────────┘
     ▼                                      ▼
Trie servers load the new snapshot     Suggestion Service merges
(blue-green: load, verify, switch)     trending results into top-K
```

#### Offline aggregation details

| Step | Detail |
|---|---|
| **Normalise** | Lowercase, trim, collapse spaces, unify punctuation and Unicode |
| **Filter** | Remove bots and spam, blocked/offensive terms, personal data (emails, phone numbers), rare queries (privacy: a query seen from fewer than N users is never suggested) |
| **Count with time decay** | Weight recent searches more: e.g. score = Σ count × decay^(age in days), so last week matters more than last year |
| **Rank** | Score per query: frequency (decayed) + click-through rate + quality signals |
| **Build** | Construct the (radix) trie, compute **top-K per node** bottom-up, serialise to a **snapshot** |
| **Deploy** | Trie servers load the new snapshot alongside the old one, run checks (sizes, sample lookups), then **switch atomically** (blue-green, Day 17); keep the previous snapshot for rollback |

Building the full trie from scratch in batch is simple and **robust**: no partial updates, easy to test, easy to roll back.

### Ranking signals

| Signal | Use |
|---|---|
| **Query frequency** (with time decay) | The base score |
| **Recency / trending** | Boost queries spiking right now |
| **Click-through / success rate** | Suggestions people actually pick and that lead to results |
| **Locale and language** | "football" means different things in the UK and US |
| **Personalisation** | The user's own past searches (stored per user, merged at serving time, often on the client) |
| **Freshness of the answer** | For news, prefer recent events |
| **Safety and policy** | Remove or demote offensive, misleading, or legally sensitive completions |

**Serving-time merge:** fetch the global top-K from the trie (maybe top 20), merge with **trending** and **personal** candidates, re-rank, filter, return the top 10. Keep it cheap: a few small lists merged in memory.

### The key trade-off: freshness of suggestions vs the cost of updating them in real time

#### Why real-time updates are expensive

| Cost | Detail |
|---|---|
| **Write amplification in the trie** | A query's count changes → its **top-K position** may change at **every ancestor node** (up to ~20 nodes per query), and these updates happen for **thousands of queries per second** |
| **Contention with reads** | The trie is read **150,000 times a second**; updating it in place needs locking or copy-on-write, adding latency and complexity |
| **Replication** | Every update must reach every replica and shard consistently |
| **Stream processing infrastructure** | Always-on Flink jobs, state, checkpoints (Day 16) |
| **Safety risk** | Real-time means **manipulation** (bots pushing a query) or offensive content can appear **instantly**, before any review |
| **Noise** | Short spikes (typos, a bot burst) cause suggestions to flicker |

#### Why offline-only isn't always enough

| Problem | Detail |
|---|---|
| **Breaking news and trends** | An earthquake, an election result, a new product launch: users type it **now**, but the daily trie doesn't know it until tomorrow |
| **Seasonal and time-of-day shifts** | "Christmas gifts" in December, "lunch near me" at noon |
| **Lost value** | Autocomplete is most valuable exactly when everyone is searching the same new thing |

#### Choosing the balance

| Approach | Freshness | Cost and risk | Fits |
|---|---|---|---|
| **Daily batch rebuild** | ~1 day | **Lowest**, safest | Product catalogues, stable domains, enterprise search |
| **Hourly batch rebuild** (or incremental hourly) | ~1 hour | Low | Most consumer apps |
| **Hybrid: batch trie + real-time trending layer** | **Minutes** for trends, hours for the rest | Moderate: a **small** stream job and a **small** trending structure, with stricter filtering | **Web search, news, social**: the usual answer |
| **Fully real-time trie updates** | Seconds for everything | **Highest**: write amplification, contention, safety | Rarely worth it |

#### How to say it in an interview

> "Most suggestions change slowly, so the main trie is rebuilt offline every hour or day from aggregated, decayed query counts. That's cheap, easy to test and roll back, and lets us filter spam and offensive terms carefully. Updating the main trie in real time would be expensive: each popular query would rewrite the top-K lists of every ancestor node while we serve 150,000 reads a second, and bots or offensive spikes could surface instantly. But for breaking news, a day is too slow, so I'd add a small streaming layer: Flink counts queries in five-minute windows, detects spikes against normal levels, applies stricter filters and minimum-user thresholds, and publishes a small trending list that the suggestion service merges into the top results. That buys minute-level freshness for the few queries that need it, at a fraction of the cost of making the whole trie real-time."

### Other details worth mentioning

| Topic | Detail |
|---|---|
| **Multiple languages** | Separate tries per language/locale; Unicode normalisation; tokenisation for languages without spaces |
| **Fuzzy matching / typos** | Edit-distance search over the trie, or an inverted index with fuzzy queries; usually a secondary path |
| **Mid-phrase matching** | "york hotels" → "new york hotels": index suffixes or use an inverted index |
| **Privacy** | Only suggest queries seen from many distinct users; strip personal data; personal history stored per user, deletable |
| **Abuse** | Rate limits on searching, bot detection before counting, manual blocklists, an emergency "remove this suggestion now" path that overrides the trie |
| **Monitoring** | Latency p99, cache hit ratio per layer, suggestion acceptance rate, freshness lag of the trending layer, blocked-term hits |

### Before/after: how an answer sounds

**Before**

> "We'll update the trie whenever someone searches, so suggestions are always fresh."

The interviewer will ask, "How many trie nodes change per search, and what stops a bot making something offensive appear for everyone?"

**After**

> "Real-time updates to the whole trie would rewrite the top-K lists along every ancestor path for thousands of queries a second, competing with 150,000 reads a second, and could surface manipulated or offensive queries instantly. So the main trie is rebuilt hourly in batch, with spam filtering, privacy thresholds and blocklists, then swapped in blue-green. A small streaming layer adds trending queries within minutes, under stricter filters, and there's a manual override to remove a suggestion immediately."

### Remember this

- Pipeline: **search logs → Kafka → offline aggregation (normalise, filter, decayed counts) → trie + top-K snapshot → blue-green load**.
- Ranking: **decayed frequency**, **trending boost**, **click-through**, **locale**, **personalisation**, **safety**. Merge small candidate lists at serving time.
- **Key trade-off:** **offline** = cheap, safe, stable, but **hours/days stale**; **real-time** = fresh, but **write amplification**, **contention**, **safety risks**, noise.
- Usual answer: **hybrid**: batch trie (hourly/daily) + **small real-time trending layer** with stricter filters, plus a **manual removal** path.
- Also: per-language tries, fuzzy/mid-phrase via inverted index, **privacy thresholds**, abuse controls, monitoring.

### Quick self-check

During a major sporting final, millions of people search for the winning team's name, but your daily-built autocomplete doesn't suggest it until the next day. The product team asks for "real-time suggestions everywhere." What would you propose instead, and why?

*(Answer: Propose a **trending layer** rather than making the **whole trie** real-time. A stream job (Flink) counts queries in short windows (e.g. 5 minutes), compares them with normal levels to detect **spikes**, requires a **minimum number of distinct users**, applies **stricter safety filters**, and publishes a **small trending list** (thousands of entries) that the suggestion service **merges** into results for matching prefixes. This gives **minute-level freshness** exactly where it matters, without the cost of updating top-K lists along every ancestor path for all queries, the read contention, and the risk of bots or offensive content surfacing instantly. Optionally move the main rebuild from daily to **hourly**.)*

## Concept 2: Designing a Web Crawler

### The idea in one line

A web crawler starts from **seed URLs**, downloads pages, extracts links, and adds new URLs to a **frontier** (a smart to-do list), repeating at a scale of **billions of pages**. The hard parts aren't downloading: they're **politeness** (never overloading a website, obeying `robots.txt`), **deduplication** (not crawling the same URL or the same content twice), avoiding **traps** (infinite URL spaces), **distributing** the work across many machines, and deciding **what to crawl first and how often to re-crawl** (priority and freshness).

### Simple example: a librarian collecting every leaflet in a city

A librarian wants a copy of every public leaflet in the city.

- She starts with a few **known shops** (seed URLs). Each leaflet lists other shops ("visit our sister shop on King Street"): she adds them to her **to-do list** (frontier).
- She never sends **ten assistants to the same small shop at once**; one visit every few minutes per shop, and she respects "**No leaflet collectors**" signs (politeness, robots.txt).
- She keeps a list of shops **already visited**, and notices when two shops hand out the **identical leaflet** (URL and content dedup).
- One shop has a leaflet saying "see leaflet 2," which says "see leaflet 3"... forever (crawler trap): she stops after a reasonable number.
- Important shops (big department stores) get visited **first** and **more often**; tiny shops occasionally (priority and freshness).

### Step 1: Clarify requirements

| Question | Why it matters |
|---|---|
| "**Purpose**: search engine indexing, archiving, data mining, monitoring?" | What to store, freshness needs |
| "How many pages, and over what period?" | Throughput |
| "Content types: HTML only, or also PDFs, images?" | Parsing, storage |
| "**New** pages vs **re-crawling** for changes?" | Freshness strategy |
| "Do we render **JavaScript**?" | Much more expensive (headless browsers) |
| "Store raw pages, or just extracted content/links?" | Storage size |

**Requirements to state:**

| Functional | Non-functional |
|---|---|
| Crawl from seeds, extract and follow links | **Scalable**: billions of pages per month |
| Respect **robots.txt** and per-site rate limits | **Polite**: never overload a site |
| Store page content for indexing (HTML first) | **Robust**: survive bad HTML, slow servers, traps, crashes |
| **Deduplicate** URLs and content | **Extensible**: new content types, new processing steps |
| **Prioritise** important pages; **re-crawl** to keep fresh | Efficient use of bandwidth and storage |

**Out of scope (say it):** JavaScript rendering at full scale (mention as a separate, expensive tier), the search index itself (Day 16), ranking.

### Step 2: Estimates

| Item | Estimate |
|---|---|
| **Pages per month** | **1 billion** (a common interview figure; real search engines crawl far more) |
| **Pages per second** | 10⁹ ÷ (30 × 86,400) ≈ **~400 pages/s** average, plan for **~1,000/s** peak |
| **Average page size** | ~**500 KB** HTML (compressed transfer smaller) |
| **Storage per month** | 10⁹ × 500 KB = **500 TB/month** raw (compressed ~100 to 150 TB) → **object storage** with tiering |
| **Bandwidth** | 1,000 pages/s × 500 KB ≈ **500 MB/s ≈ 4 Gbps** |
| **URLs seen** | Each page has ~50 links → **tens of billions** of URLs seen per month: URL dedup must be cheap (Bloom filters, sharded stores) |

**Conclusions:** the fetching is **IO-bound** and **parallel** (thousands of concurrent connections); the bottlenecks are **politeness per host**, **DNS**, **URL dedup at tens of billions**, and **storage**.

### Step 3: High-level design

```
Seed URLs ──→ [ URL FRONTIER ]  (prioritised + per-host politeness queues)
                    │ next URL that is allowed now
                    ▼
            [ Fetcher workers ] ──→ DNS resolver (cached) ──→ website
                    │   (robots.txt cache, rate limits, timeouts, redirects)
                    ▼
            [ Content store ]  raw page → object storage (S3), metadata → DB
                    │
                    ▼
            [ Parser / extractor ]  HTML → text, links, metadata
                    │
         ┌──────────┴──────────────┐
         ▼                         ▼
 [ Content dedup ]            [ Link extractor ] → normalise URLs → filters
 (fingerprint seen?)                 │  (traps, blocked domains, file types)
 duplicate → skip/link               ▼
         │                     [ URL dedup ] (Bloom filter + URL store: seen?)
         ▼                           │ new
 [ Indexing pipeline ]               ▼
  (Day 16)                    back to the URL FRONTIER (with priority)
```

### Deep dive 1: the URL frontier

The frontier isn't a simple FIFO queue. It must balance **priority** (crawl important pages first) with **politeness** (never hit one host too often).

```
           ┌──── FRONT QUEUES (priority) ────┐
new URLs → │ prioritiser assigns P1..Pn      │ → selector picks queues,
           │ [P1] [P2] [P3] ... [Pn]         │   biased to higher priority
           └──────────────┬──────────────────┘
                          ▼
           ┌──── BACK QUEUES (politeness) ───┐
           │ one queue per HOST               │
           │ [example.com] [news.org] ...     │
           │ + a HEAP of "next allowed fetch   │
           │   time" per host                 │
           └──────────────┬──────────────────┘
                          ▼
         fetcher asks for work → gets a URL from a host whose next-allowed time has passed
```

(This **front queue / back queue** design is the classic "Mercator" crawler architecture, described in Alex Xu's book too.)

| Part | Role |
|---|---|
| **Prioritiser** | Scores each URL: page importance (link-based rank, domain authority), freshness need, depth from seeds |
| **Front queues** | One per priority level |
| **Back queues** | One per **host**; each host's URLs wait here so they're fetched **one at a time** with a delay |
| **Heap of next-fetch times** | Fetchers take the host whose turn is next |
| **Storage** | Too large for memory: keep the **head** of each queue in memory, the rest on disk (or in Kafka / a database / RocksDB), loaded in batches |

### Deep dive 2: politeness

| Rule | Implementation |
|---|---|
| **robots.txt** | Fetch and **cache** each host's `robots.txt` (e.g. for 24 h); check every URL against its `Disallow` rules for our user agent; respect `Crawl-delay` where given |
| **One connection per host** at a time (or very few) | Back queues per host |
| **Delay between requests to the same host** | e.g. **at least 1 to 10 s**, adapted to the server's response time (slower responses → longer delay) |
| **Back off on errors** | 429/503 → exponential backoff for that host (Day 13), honour `Retry-After` |
| **Identify yourself** | A clear **User-Agent** with a contact URL |
| **Per-IP limits** | Many hostnames can share one server: limit per **IP** too |
| **Off-peak crawling** for small sites | Optional, kind to small servers |

**Politeness is a hard constraint**, not an optimisation: an impolite crawler gets **blocked** (and can harm small sites).

### Deep dive 3: deduplication

#### URL deduplication

| Step | Detail |
|---|---|
| **Normalise URLs** | Lowercase scheme and host, remove default ports, resolve `../`, remove fragments (`#section`), sort or strip tracking query parameters (`utm_*`), handle trailing slashes |
| **"Seen before?" check** | Tens of billions of URLs: use a **Bloom filter** in front (Day 15): "definitely new" → add to the frontier; "maybe seen" → check the **URL store** (a sharded key-value store of URL hashes) |
| **Store** | URL hash (e.g. 64-bit) → last crawl time, status, content fingerprint, priority |

#### Content deduplication

| Technique | Detects |
|---|---|
| **Exact hash** (e.g. SHA-256 or a 64-bit hash of the normalised content) | Identical pages at different URLs (mirrors, `http` vs `https`, session IDs in URLs) |
| **Near-duplicate fingerprints**: **SimHash** or **MinHash** | Pages that differ only slightly (timestamps, ads, counters). SimHash fingerprints differ in only a few bits for similar pages (Google has described using SimHash for this) |
| **Canonical URL** (`<link rel="canonical">`) | The site tells you which URL is the "real" one |

Duplicates are **not re-processed or re-indexed**; the URL is linked to the canonical copy.

### Deep dive 4: handling traps

**Crawler traps** generate **infinite** URL spaces, either by accident or deliberately.

| Trap | Example | Defence |
|---|---|---|
| **Calendars** | `/calendar?month=1`, `?month=2`... forever | Limit **URLs per host** per crawl cycle; detect repeating patterns |
| **Infinite depth** | `/a/b/a/b/a/b/...` (relative links gone wrong) | Limit **path depth** and **URL length** (e.g. 2,000 chars) |
| **Session IDs in URLs** | `?sid=abc123` → every visit a "new" URL | Strip known session parameters; **content dedup** catches the rest |
| **Faceted navigation** | Every combination of filters (`?color=red&size=9&sort=...`) | Cap query parameters, prefer canonical URLs, limit per-host budget |
| **Soft 404s / generated junk** | Endless auto-generated pages | Content quality scoring, near-duplicate detection |
| **Spider traps on purpose** | Malicious or anti-bot pages | Per-host budgets, blocklists, manual review of hosts with explosive URL counts |

**The general defence:** a **crawl budget per host** (max pages per cycle, based on its importance) plus monitoring for hosts whose URL count grows unusually fast.

### Deep dive 5: distributed crawling

| Topic | Approach |
|---|---|
| **Partition by host** (hash of the hostname, or consistent hashing, Day 5) | Each crawler node owns a set of hosts, so **politeness** for a host is enforced in **one** place, and its robots.txt and DNS caches stay local |
| **New URLs for other hosts** | Sent to the owning node (via Kafka partitioned by host hash) |
| **Fetchers** | Highly concurrent, non-blocking IO (Netty, async HTTP clients, or virtual threads, Day 19): thousands of in-flight requests per node |
| **DNS** | A **local caching resolver** per node; DNS lookups are slow and can be a hidden bottleneck |
| **Geographic distribution** | Crawl from data centres near the sites (lower latency) |
| **Fault tolerance** | Frontier state persisted (disk/Kafka/DB); a failed node's hosts are reassigned; URLs being fetched are retried after a timeout (idempotent: re-fetching is harmless) |
| **Storage** | Raw pages in **object storage** (compressed, tiered, Day 15); metadata in a sharded DB/KV store |

### Deep dive 6: priority and freshness

#### What to crawl first

| Signal | Why |
|---|---|
| **Page importance** (link-based score like PageRank, domain authority) | Important pages matter most for search quality |
| **Depth from seeds / site structure** | Home and section pages before deep archive pages |
| **Discovery source** | Links from important pages, sitemaps |
| **Freshness need** | News sites change hourly; reference pages rarely |

#### When to re-crawl

| Technique | Detail |
|---|---|
| **Adaptive re-crawl interval** | Track how often each page **changed** when re-fetched; crawl fast-changing pages more often (minutes for news front pages, months for static pages) |
| **Conditional requests** | `If-Modified-Since` / `If-None-Match` (ETag): server answers **304 Not Modified**, saving bandwidth |
| **Sitemaps** (`sitemap.xml`, `lastmod`) | Sites tell you what changed |
| **Push signals** | RSS/Atom feeds, IndexNow-style pings, WebSub |
| **Budget split** | Part of capacity for **discovery** (new URLs), part for **refresh** (known URLs) |

### Robustness

| Concern | Handling |
|---|---|
| **Slow or hanging servers** | Connect and read **timeouts**, maximum page size, maximum redirects |
| **Malformed HTML** | Lenient parsers; never crash the worker |
| **Huge or binary files** | Check `Content-Type` and `Content-Length` before downloading |
| **Crashes** | Frontier and progress persisted; at-least-once processing with dedup |
| **Security** | Never execute downloaded code outside a sandbox; JS rendering (if any) in isolated headless browsers |

### Before/after: how an answer sounds

**Before**

> "We'll use a queue of URLs, download each page, extract links, and add them to the queue."

The interviewer will ask, "What stops you hammering one small website with 500 requests a second, or crawling an infinite calendar forever?"

**After**

> "The frontier has priority front queues and per-host back queues with a heap of next-allowed fetch times, so each host is fetched by one worker with a delay adapted to its response time, after checking cached robots.txt rules, with backoff on 429s and 503s. Work is partitioned by host hash across nodes, so politeness, robots and DNS caches are local. URLs are normalised and checked against a Bloom filter backed by a sharded URL store, and content is deduplicated by exact hashes and SimHash near-duplicate fingerprints. Traps are contained by per-host crawl budgets and limits on depth, URL length and query parameters. Important pages are crawled first, and re-crawl intervals adapt to how often each page changes, using conditional GETs and sitemaps to save bandwidth."

### Remember this

- Loop: **frontier → fetch (DNS, robots, politeness) → store → parse → content dedup → extract links → URL dedup → frontier**.
- Estimates: **1B pages/month ≈ 400 to 1,000 pages/s**, **~500 TB/month raw**, **tens of billions of URLs seen**.
- **Frontier:** **priority front queues + per-host back queues + next-fetch heap**; mostly on disk.
- **Politeness:** **robots.txt** cached, one connection per host, delays, backoff, per-IP limits, clear User-Agent.
- **Dedup:** URL **normalisation + Bloom filter + URL store**; content **exact hash + SimHash/MinHash**, canonical URLs.
- **Traps:** per-host **crawl budgets**, depth/length/parameter limits, pattern detection.
- **Distributed:** **partition by host**, async fetchers, local DNS cache, persisted frontier.
- **Priority and freshness:** importance scores, adaptive re-crawl, **conditional GETs**, sitemaps, discovery vs refresh budget.

### Quick self-check

Your crawler's dashboards show one small hosting provider's IP address receiving 300 requests per second from your crawler, even though every hostname is limited to one request every 2 seconds. What's happening, and how do you fix it?

*(Answer: Politeness is applied **per hostname**, but that provider hosts **hundreds or thousands of sites on one IP address** (shared hosting), so each site's polite rate adds up to an overwhelming load on the **same server**. Fix: enforce politeness **per IP address** as well (resolve DNS, group back queues or apply an extra rate limiter by IP / IP range), assign hosts that share an IP to the **same crawler node** so one place enforces the combined limit, adapt the delay to **server response times**, and **back off** quickly on errors or slowdowns from that IP.)*

## Concept 3: Presenting These Designs, Comparing with References, and One-Page Summaries

### The idea in one line

Typeahead is judged on **latency** (precomputation, memory, caching) and the **freshness vs cost** trade-off; the crawler is judged on **politeness, deduplication, traps and distribution**. Both are pipeline problems: show the **data flowing** through each stage, then go deep on the one or two stages the interviewer cares about.

### Simple example: two kinds of kitchen

A **fast-food counter** (typeahead) wins by having burgers **ready before customers arrive** and handing them over in seconds. A **food bank collecting donations** (crawler) wins by **visiting every donor politely**, never collecting the same box twice, and not wasting trips on empty addresses. Same building blocks (queues, storage, workers), very different priorities.

### Pacing (45 minutes, one problem)

| Time | Typeahead | Web crawler |
|---|---|---|
| **0 to 5** | What's suggested, K, ranking, freshness, languages, filtering, scale | Purpose, page count, content types, re-crawl, JS rendering |
| **5 to 10** | Requests/s with debounce, trie size, log volume. Conclusions | Pages/s, storage, bandwidth, URLs seen. Conclusions |
| **10 to 20** | Serving path (client → CDN → service → trie) and data path (logs → aggregation → trie) | The crawl loop diagram |
| **20 to 35** | Trie with top-K vs inverted index; caching; **freshness vs cost** with the hybrid | Frontier (priority + politeness), dedup, traps, distribution |
| **35 to 45** | Ranking signals, filtering and privacy, sharding, failures, monitoring | Priority and freshness, robustness, failures, monitoring |

### What reference solutions usually emphasise

| Problem | Emphasis |
|---|---|
| **Typeahead** | Trie, **top-K cached at each node**, limiting prefix length, **data gathering service** (logs → aggregation, weekly/hourly), **query service**, trie stored in a **document/KV store** and cached, **sharding by prefix with balancing**, browser caching and AJAX, filter layer, real-time trending as an extension |
| **Web crawler** | BFS vs DFS (BFS with priorities), **URL frontier with politeness and priority** (front/back queues), **robots.txt**, **DNS resolver** as a bottleneck, **content seen?** and **URL seen?** (hashes, Bloom filters), **spider traps**, distributed crawl, **extensibility** (new modules), freshness/re-crawl |

**Commonly missed (typeahead):** client **debounce**, CDN caching of short prefixes, **blue-green trie swaps**, **privacy thresholds**, a **manual removal path**, and time decay.

**Commonly missed (crawler):** **per-IP politeness**, **URL normalisation**, **near-duplicate detection** (SimHash), **conditional GETs**, **per-host crawl budgets**, and **partitioning by host**.

### The key trade-off, in one breath (typeahead)

> "The main trie is rebuilt offline every hour or day from decayed query counts, which is cheap, safe and easy to roll back, but stale for breaking trends. Updating the whole trie in real time would rewrite top-K lists along every ancestor path for thousands of queries a second, fight with 150,000 reads a second, and let bots or offensive spikes appear instantly. So I add a small streaming trending layer with stricter filters that's merged at serving time: minute-level freshness only where it matters, at a fraction of the cost."

### Failures to discuss

| System | Failure | Handling |
|---|---|---|
| Typeahead | Trie server down | Replicas; CDN and service caches keep popular prefixes working |
| Typeahead | Bad trie build (missing data, offensive terms) | Validation before switch, **blue-green swap**, instant rollback to previous snapshot |
| Typeahead | Trending layer spammed | Stricter thresholds, distinct-user minimums, manual removal override |
| Typeahead | Aggregation pipeline late | Keep serving the previous trie; alert on freshness lag |
| Crawler | Node crash | Persisted frontier; its hosts reassigned; in-flight URLs retried |
| Crawler | Site slows or errors | Per-host backoff, adaptive delays |
| Crawler | Trap explodes URL count | Per-host budgets, depth/length limits, alert on unusual growth |
| Crawler | DNS slow | Local caching resolvers, prefetch DNS for queued hosts |

### What to monitor

| System | Metrics |
|---|---|
| Typeahead | p50/p99 latency, cache hit ratio per layer, requests/s, suggestion **acceptance rate**, trending freshness lag, blocked-term hits, trie build success and age |
| Crawler | Pages/s, fetch success rate by status, **politeness violations (should be zero)**, frontier size and age, duplicate rate, per-host budgets hit, DNS latency, bandwidth, storage growth |

### Self-review checklist (typeahead)

Score yourself (1 point each).

**Clarify and estimate (5)**

- [ ] What's suggested, K, ranking, languages, filtering
- [ ] Freshness requirement asked explicitly
- [ ] Requests/s with debounce
- [ ] Trie size estimate
- [ ] Conclusions: reads dominate, precompute, cache

**Design (9)**

- [ ] Serving path diagram
- [ ] Data path diagram (logs → aggregation → trie)
- [ ] Trie with **top-K per node**, and why
- [ ] Inverted index alternative and when to use it
- [ ] Compressed trie, prefix length cap
- [ ] Sharding by balanced prefix ranges (or full replication)
- [ ] Caching at client, CDN and service
- [ ] Client debounce and cancellation
- [ ] Blue-green trie deployment

**Trade-off and quality (8)**

- [ ] Why real-time updates are expensive
- [ ] Why offline-only is too stale for trends
- [ ] Hybrid with a trending layer
- [ ] Ranking signals including time decay
- [ ] Offensive/blocked term filtering and manual removal
- [ ] Privacy thresholds (distinct users)
- [ ] Personalisation merge
- [ ] Multi-language / fuzzy as extensions

**Delivery (8)**

- [ ] Within 40 minutes
- [ ] Plan stated first
- [ ] Checked in
- [ ] Clean diagrams
- [ ] Failures discussed
- [ ] Monitoring named
- [ ] Reasons and costs, not just names
- [ ] Summarised at the end

**Scoring (30 points):** 26 to 30 strong; 20 to 25 redo the weakest section; below 20 re-read Concept 1 and redo the run.

### One-page summaries (model)

```
TYPEAHEAD
Scale:   100M DAU, 1B searches/day, ~5 requests/search after debounce → ~150k req/s peak
Serving: client debounce + local cache → CDN (short prefixes) → Suggestion Service
         → in-memory trie (radix, top-K precomputed per node, prefix cap)
         sharded by balanced prefix ranges or fully replicated; blocklist filter
Data:    search logs → Kafka → batch (hourly/daily): normalise, filter spam/PII,
         privacy threshold, decayed counts → build trie snapshot → blue-green swap
KEY TRADE-OFF: offline = cheap/safe/stale; real-time = fresh but write amplification
         (top-K along every ancestor), read contention, abuse risk
         → HYBRID: batch trie + small streaming trending layer (strict filters), merged
Ranking: decayed frequency, trending, CTR, locale, personal history, safety
Alt:     inverted index / completion suggester for product search, fuzzy, mid-word
```

```
WEB CRAWLER
Scale:   1B pages/month ≈ 400-1,000 pages/s, ~500 TB/month raw, tens of billions of URLs
Loop:    frontier → fetch (DNS cache, robots.txt, politeness) → store (S3) → parse
         → content dedup (hash + SimHash) → extract + normalise links
         → URL dedup (Bloom filter + URL store) → frontier
Frontier: priority FRONT queues + per-host BACK queues + next-fetch-time heap;
         mostly on disk
Polite:  robots.txt cached, 1 connection per host, adaptive delay, backoff on 429/503,
         per-IP limits, clear User-Agent
Traps:   per-host crawl budget, depth/URL-length/param limits, pattern detection
Scale-out: partition by host hash; async fetchers; local DNS; persisted frontier
Freshness: importance-based priority; adaptive re-crawl; conditional GETs (304);
         sitemaps/feeds; split discovery vs refresh budget
```

### Before/after: how an answer sounds

**Before**

> "Typeahead uses a trie, and the crawler uses a queue."

The interviewer will ask, "How does the trie answer 'a' quickly, and how does the queue stay polite?"

**After**

> "Every trie node stores its precomputed top 10, so 'a' is as cheap as any other prefix, and short prefixes are cached at the CDN. The crawler's queue is really two layers: priority front queues decide what matters, and per-host back queues with a next-fetch-time heap make sure each host is fetched slowly by one worker, after checking robots.txt, with extra limits per IP."

### Remember this

- Typeahead is judged on **latency** and **freshness vs cost**; the crawler on **politeness, dedup, traps, distribution, freshness**.
- Pace: **5, 5, 10, 15, 10** minutes, with a clear **data flow** diagram.
- Commonly missed: typeahead **debounce, CDN prefixes, blue-green swaps, privacy thresholds, manual removal**; crawler **per-IP politeness, URL normalisation, SimHash, conditional GETs, per-host budgets, partition by host**.
- Keep the **typeahead key trade-off** as one memorised paragraph.

### Quick self-check

Why does partitioning crawl work **by host** (rather than by URL hash) make politeness much easier?

*(Answer: If URLs were spread by **URL hash**, pages from the same website would be fetched by **many different nodes**, and each node would only know its own request rate, so enforcing "no more than one request every few seconds to this host" would need **global coordination** (a distributed rate limiter on every fetch). Partitioning **by host** puts **all** of a host's URLs on **one node**, which can enforce politeness with a **local** per-host queue and timer, and also keep that host's **robots.txt** and **DNS** cached locally. Shared-hosting IPs are handled by also grouping hosts by IP on the same node.)*

## Day 27 Wrap-up

### Day 27 is complete

You've covered two case studies:

1. Typeahead, Part 1 (requirements, estimates, trie with top-K vs inverted index, sharding, caching popular prefixes, client behaviour)
2. Typeahead, Part 2 (data pipeline, ranking, and the key trade-off: freshness vs the cost of real-time updates)
3. Web crawler (URL frontier, politeness, URL and content dedup, traps, distributed crawling, priority and freshness)
4. Presenting the designs, references, failures, a self-review checklist, and model one-page summaries

### Practice for today (the Week 4 rhythm, 2 hours)

- **15 min:** read both problems and write down requirements and numbers.
- **45 min:** design them **on paper, without looking** (about 25 minutes typeahead, 20 minutes crawler):
    - Typeahead: trie vs inverted index, top-K suggestions, ranking by frequency, offline aggregation vs real-time updates, caching popular prefixes
    - Web crawler: URL frontier, politeness (robots.txt, rate per domain), deduplication (hashing, Bloom filter), handling traps, distributed crawling, priority and freshness
- **30 min:** compare with a reference solution (Alex Xu, Hello Interview, or ByteByteGo) and with Concepts 1 to 3 here. List what you **missed**.
- **30 min:** write your own **one-page summaries** with the key trade-offs.

### You're done with Day 27 when

You can explain freshness of suggestions vs the cost of updating them in real time.
