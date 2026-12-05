# System Design Study Notes

**Day 16: Search and Data Processing**

## Syllabus for Day 16: Search and Data Processing

Day 15 looked inside storage engines. Today covers two jobs that ordinary databases do badly: **searching text** ("red running shoes size 9") and **processing large amounts of data**, either in big batches or as a continuous stream. Both appear in most product designs: a search box, a "trending now" list, a recommendations pipeline, or a reporting warehouse.

Each day follows the same 2-hour split: 45 min learn, 45 min practice, 30 min notes.

### Topics

- Inverted index in plain English, tokenization, ranking basics (TF-IDF idea)
- Elasticsearch/OpenSearch: shards, replicas, near-real-time search
- Keeping a search index in sync with your main database (CDC or outbox)
- Batch vs stream processing
- Lambda vs Kappa architecture
- Spark and Flink at concept level: windows, watermarks, stateful processing
- Data pipelines: ingestion, transformation, warehouse vs data lake

### Practice

- Add search to your e-commerce design: how does a product update reach the index?
- Design a real-time "top 10 trending products in the last hour" feature.

### You're done when

You can explain why you never use the search index as your source of truth.

## Concept 1: The Inverted Index, Tokenization, and Ranking

### The idea in one line

A normal index maps **a row to its contents**. An **inverted index** maps **each word to the list of documents that contain it**, so finding "every product mentioning 'leather'" is a **quick lookup** instead of a scan. Text is first broken into **tokens** and normalised (lowercased, stemmed), and results are **ranked** by how well they match, using ideas like **TF-IDF** and its modern version, **BM25**.

### Simple example: the index at the back of a book

To find every page about "photosynthesis" in a biology book, you don't read all 600 pages. You go to the **index at the back**:

```
photosynthesis ........ 45, 46, 112, 310
pigment ............... 47, 112
```

That's an inverted index: **word → pages**. A database `LIKE '%leather%'` query is like **reading the whole book** every time.

The index also has to be **clever**: "Photosynthesis," "photosynthetic" and "photosynthesising" should probably all lead to the same pages. And if you search for two words, the pages that mention **both**, many times, are probably the **most relevant**.

### Why a database LIKE isn't enough

| Need | `WHERE description LIKE '%leather boot%'` | Search engine |
|---|---|---|
| Speed on millions of rows | **Full scan**: a B-tree can't help with a leading `%` | Index lookup: milliseconds |
| "Boots" should match "boot" | No | **Stemming** |
| "Lether" (typo) should match | No | **Fuzzy matching** |
| Words in any order | No | Yes |
| Best matches first | No ranking | **Relevance scoring** |
| Filters + counts ("Brand: 12, Size 9: 40") | Slow, many queries | **Facets / aggregations** |
| Synonyms ("sofa" = "couch") | No | **Synonym lists** |

(PostgreSQL's **full-text search** with `tsvector` and GIN indexes covers basic needs well. For large catalogues with ranking, facets and typo tolerance, teams use a search engine.)

### Building an inverted index

```
Documents:
  d1: "Brown leather boots"
  d2: "Leather wallet, brown"
  d3: "Running boots for men"

After tokenization and normalisation:
  d1: [brown, leather, boot]
  d2: [leather, wallet, brown]
  d3: [run, boot, men]

Inverted index (term → postings list):
  boot    → d1, d3
  brown   → d1, d2
  leather → d1, d2
  men     → d3
  run     → d3
  wallet  → d2

Query "leather boots" → tokens [leather, boot]
  leather → {d1, d2}     boot → {d1, d3}
  OR → {d1, d2, d3}      AND → {d1}       (d1 ranks highest: matches both)
```

A **postings list** stores, for each document, extra details: **how often** the term appears, and **where** (positions), which allows **phrase** searches ("leather boots" as a phrase).

### Tokenization and analysis

Before indexing, text passes through an **analyzer**:

| Step | What it does | "The Runners' Boots!" becomes... |
|---|---|---|
| **Character filters** | Strip HTML, normalise characters | "The Runners' Boots!" |
| **Tokenizer** | Split into words | [The, Runners', Boots] |
| **Lowercase** | Case-insensitive | [the, runners', boots] |
| **Stop words** (optional) | Drop very common words | [runners', boots] |
| **Stemming / lemmatisation** | Reduce to a root form | [runner, boot] |
| **Synonyms** (optional) | Add equivalent terms | [runner, boot, trainer] |

**The same analyzer must be used for the query**, or "Boots" in a search won't match "boot" in the index.

| Special case | Technique |
|---|---|
| **Typos** | **Fuzzy** matching by edit distance ("lether" → "leather") |
| **Search-as-you-type / autocomplete** | **Edge n-grams** ("lea", "leat", "leath"...) or a completion suggester |
| **Exact codes** (SKU, email) | **Keyword** fields: not analysed, matched exactly |
| **Other languages** | Language-specific analyzers (stemming differs per language). Chinese/Japanese need special tokenizers |

### Ranking: which results come first?

#### The TF-IDF idea

| Part | Meaning | Intuition |
|---|---|---|
| **TF** (term frequency) | How often the term appears **in this document** | A product mentioning "leather" 5 times is probably more about leather than one mentioning it once |
| **IDF** (inverse document frequency) | How **rare** the term is across **all** documents | "Leather" (in 2% of products) tells you more than "the" or "new" (in 90%) |
| **TF × IDF** | High when a term is **frequent here** but **rare overall** | Rewards distinctive matches |

```
Query "brown leather"
  "brown" appears in 30% of products → low IDF (common)
  "leather" appears in 2% of products → high IDF (distinctive)
  → a document matching "leather" scores much more than one matching only "brown"
```

#### BM25: what search engines actually use

**BM25** (the default in **Elasticsearch, OpenSearch, Lucene, Solr**) improves on TF-IDF:

| Improvement | Why |
|---|---|
| **TF saturates** | The 20th mention of "leather" adds little. Stops keyword stuffing from winning |
| **Length normalisation** | A match in a short title counts more than in a 5,000-word description |

#### Beyond text relevance

Real e-commerce ranking mixes text scores with **business signals**:

| Signal | Example |
|---|---|
| **Field boosts** | A match in the **title** counts 3× a match in the description |
| **Popularity** | Sales, clicks, ratings |
| **Freshness** | New products or news ranked higher |
| **Availability** | Out-of-stock items pushed down |
| **Personalisation** | The user's past brands and sizes |
| **Learning to rank / vector search** | Machine-learned ranking, and **semantic search** with embeddings (vectors) to match meaning, not just words. Often combined with BM25 as **hybrid search** |

### Before/after: how an answer sounds

**Before**

> "We'll search products with a SQL LIKE query."

The interviewer will ask, "On 50 million products? With typos, plurals, and best matches first?"

**After**

> "Search uses an inverted index in a search engine, mapping each normalised term to the products that contain it, so a query is a lookup of a few postings lists rather than a scan. Titles and descriptions use an English analyzer with lowercasing, stemming and a synonym list, and the same analyzer applies to queries, so 'Boots' matches 'boot' and 'sofa' matches 'couch.' SKUs and brands are keyword fields matched exactly. Ranking starts from BM25, with the title boosted over the description, then blends in popularity and stock availability, and fuzzy matching handles typos."

### Remember this

- **Inverted index:** **term → list of documents** (postings, with frequencies and positions). Fast full-text lookup.
- **Analyzer:** tokenize, lowercase, stop words, **stemming**, synonyms. **Use the same analyzer** for queries.
- Special needs: **fuzzy** (typos), **edge n-grams** (autocomplete), **keyword** fields (exact codes).
- **TF-IDF:** frequent **here** × rare **overall**. **BM25** adds **saturation** and **length normalisation** (the default today).
- Real ranking adds **field boosts, popularity, freshness, availability, personalisation**, and increasingly **vector (semantic) search**.

### Quick self-check

Users searching "iphone case" get results where the word "case" appears many times in long descriptions of unrelated products, above actual iPhone cases. What's going wrong, and how would you improve ranking?

*(Answer: Matches in **long descriptions** and **repeated common terms** are being over-rewarded, and the important term "iphone" isn't weighted enough. Fixes: use **BM25** (term frequency **saturates** and **long fields are normalised**); **boost the title** and category fields over the description; require **both terms** or rank documents matching both much higher (AND or minimum-should-match); add **phrase proximity** boosts for "iphone case" appearing together; and blend in **business signals** like category relevance and sales. Check that the same analyzer handles "iPhone" vs "iphone".)*

## Concept 2: Elasticsearch / OpenSearch, Shards, Replicas, Near-Real-Time Search

### The idea in one line

**Elasticsearch** and its open-source fork **OpenSearch** are distributed search engines built on **Apache Lucene**. An **index** is split into **shards** so it can grow across many machines and be searched in parallel, and each shard has **replicas** for availability and extra read capacity. New documents become searchable after a short **refresh** (about 1 second by default), which is why it's called **near-real-time**, not instant.

### Simple example: a library with several branches

A city library has too many books for one building, so the catalogue is **split across 5 branches** (shards): A to E in one, F to J in the next, and so on. Each branch also has a **copy of its catalogue** in another branch (a replica), so if one branch closes, people can still look things up.

When you search "every book about whales," a **front desk** (the coordinating node) sends your question to **all 5 branches at once**, each finds its best matches, and the front desk **merges the lists** into one ranked answer.

And when a new book arrives, it's not on the shelf **immediately**: it's catalogued in the next **batch**, about a second later.

### The building blocks

| Term | Meaning |
|---|---|
| **Cluster** | A group of nodes working together |
| **Node** | One server. Roles: **master-eligible** (cluster state), **data** (holds shards), **coordinating** (routes queries), ingest |
| **Index** | A collection of documents with a **mapping** (field types and analyzers), like a table |
| **Document** | A JSON object with an `_id` |
| **Mapping** | Defines each field: `text` (analysed, for full-text), `keyword` (exact, for filters, sorting, aggregations), numbers, dates, geo |
| **Shard (primary)** | A slice of the index. Each shard **is a Lucene index**, with its own inverted index |
| **Replica shard** | A copy of a primary shard, on a **different node** |

```
Index "products": 3 primary shards, 1 replica each

Node 1: [P0] [R1]
Node 2: [P1] [R2]
Node 3: [P2] [R0]

Lose Node 2 → R1 on Node 1 is promoted to primary for shard 1, a new replica is rebuilt.
```

### Shards

| Topic | Detail |
|---|---|
| **Routing** | A document goes to shard `hash(_id) % number_of_primary_shards` (custom routing keys are possible) |
| **Writes** | Go to the **primary** shard, then are copied to its replicas |
| **Searches** | Go to **one copy of every shard** (primary or replica), run in parallel, then the coordinating node **merges** the top results ("scatter-gather") |
| **Number of primary shards** | **Fixed when the index is created** (changing it needs **split**, **shrink** or **reindex**) |

#### Sizing shards

| Too few shards | Too many shards |
|---|---|
| Huge shards: slow recovery and rebalancing, limited parallelism | Each shard has **overhead** (memory, file handles, cluster state). Thousands of tiny shards slow the whole cluster ("oversharding") |

**Common guidance:** aim for shards of roughly **10 to 50 GB** each, and avoid very large numbers of small shards. For data that grows over time (logs), use **time-based indices** (one per day or week) with **rollover** and **index lifecycle management** (hot-warm-cold, Day 15).

**Aliases** let the app use a stable name (`products`) that points to the current physical index (`products_v7`), so you can **reindex** into `products_v8` in the background and switch the alias instantly. This is the standard way to change mappings or shard counts **without downtime**.

### Replicas

| Benefit | Detail |
|---|---|
| **High availability** | If a node fails, a replica is promoted. Replicas are never on the same node as their primary |
| **Read throughput** | Searches can use **either** copy, so more replicas = more search capacity |
| **Cost** | Each replica = another full copy of the data: more disk and indexing work |

**Typical:** at least **1 replica** in production, spread across **availability zones** (shard allocation awareness). **3 master-eligible nodes** (an odd number for a majority, Day 10's quorum idea) so the cluster can elect a master without split brain.

### Near-real-time search: refresh, flush, translog

```
Index a document
   │
   ├─→ written to the TRANSLOG (Elasticsearch's write-ahead log) → durable
   └─→ added to an in-memory buffer → NOT yet searchable
          │
          ▼ REFRESH (default every 1 s, on indices being searched)
   new Lucene SEGMENT created (in the OS file cache) → NOW searchable
          │
          ▼ FLUSH (periodically)
   segments fsynced to disk, translog trimmed
          │
          ▼ MERGE (background)
   small segments merged into bigger ones (like LSM compaction, Day 15)
```

| Term | Meaning |
|---|---|
| **Refresh** | Makes recent writes **visible to search**. Default `refresh_interval` is **1 s** |
| **Translog** | Every write is logged here first, so a crash doesn't lose acknowledged writes |
| **Segment** | An **immutable** mini-index. Searches check all segments of a shard. Deletes are **marked**, not removed until a merge |
| **Merge** | Combines segments, purging deleted documents |

**Lucene segments are immutable, just like SSTables.** An update is really a **delete + new document**. That's why very high update rates on the same documents are costly.

#### Tuning refresh

| Need | Setting |
|---|---|
| Normal search | Default 1 s |
| **Bulk loading** or heavy indexing | Increase `refresh_interval` (e.g. 30 s) or disable it during a full reindex, then turn it back on |
| A test or a single request must see its own write | `?refresh=wait_for` on that request (slower; don't use on every write) |

"**Near-real-time**" means a user who saves a product and immediately searches **might not see it for about a second**. Design the UI around that (read-your-own-writes from the database, Day 11).

### Writing and querying (briefly)

```
PUT /products_v7/_doc/sku-123
{ "title": "Brown leather boots", "brand": "Acme", "price": 89.99,
  "inStock": true, "categories": ["shoes", "boots"], "updatedAt": "2026-11-28T10:00:00Z" }

GET /products/_search
{
  "query": { "bool": {
      "must": { "multi_match": {
          "query": "leather boots",
          "fields": ["title^3", "description"] } },
      "filter": [
          { "term":  { "inStock": true } },
          { "range": { "price": { "lte": 100 } } } ] } },
  "aggs": { "by_brand": { "terms": { "field": "brand" } } },
  "size": 20
}
```

| Part | Purpose |
|---|---|
| **`must`** (query context) | Affects the **score** (BM25) |
| **`filter`** (filter context) | Yes/no, **no scoring**, and **cached**: faster for things like stock and price ranges |
| **`aggs`** | **Facets**: counts per brand, price buckets |
| **`_bulk`** **API** | Index many documents in one request: essential for throughput |

In Java: the **Elasticsearch Java API Client** or the **OpenSearch Java client**, or **Spring Data Elasticsearch**.

### What a search engine is NOT good at

| Weakness | Why |
|---|---|
| **Transactions** | No multi-document ACID transactions |
| **Strong consistency** | Near-real-time, and replicas may lag slightly |
| **Being the only copy of data** | Index mappings change, reindexing is routine, and durability guarantees are weaker than a database's (Concept 3) |
| **Joins** | Very limited. Denormalise data into each document instead |
| **Very frequent updates to the same documents** | Every update rewrites the document (delete + insert) |
| **Deep pagination** | Page 10,000 is expensive. Use `search_after` (cursor-style) instead of large `from` values |

### Before/after: how an answer sounds

**Before**

> "We'll put the products in Elasticsearch."

The interviewer will ask, "How many shards? What happens when a node dies? And when is a new product searchable?"

**After**

> "The product index has about 50 million documents, around 100 GB, so I'd use 4 primary shards of about 25 GB, with 1 replica each, allocated across three zones, and 3 dedicated master-eligible nodes. The app queries an alias, so we can reindex into a new index with a changed mapping and switch over with no downtime. Writes go to the translog first, and a 1-second refresh makes them searchable, so search is near-real-time; the product page itself reads from the database, so a seller always sees their own edit. Filters like in-stock and price use filter context so they're cached and unscored, facets come from aggregations, and deep paging uses search_after."

### Remember this

- **Elasticsearch/OpenSearch** = distributed **Lucene**. **Index → shards → segments**.
- **Primary shards** split the data (fixed at creation; use **aliases + reindex** to change). **Replicas** add availability and read capacity.
- Search = **scatter to every shard, gather and merge** the top results.
- Aim for shards of roughly **10 to 50 GB**. Avoid oversharding. Time-based indices with **rollover and ILM** for logs.
- **Near-real-time:** writes go to the **translog**, become searchable after a **refresh** (~1 s). Segments are **immutable** and **merged** in the background.
- Use **filter** context for yes/no conditions (cached), **aggregations** for facets, **`search_after`** for deep paging.
- Not for **transactions, joins, or being the only copy of the data**.

### Quick self-check

A team creates a product index with 200 primary shards "to be future-proof," holding 20 GB of data in total. The cluster is slow and uses a lot of memory. What's wrong, and how would you fix it without downtime?

*(Answer: **Oversharding**: 200 shards × ~100 MB each means huge per-shard **overhead** (memory, file handles, cluster state) and every search **fans out to 200 shards**, then merges, which is slow. 20 GB needs only **1 to 2 primary shards**. Fix: create a new index (`products_v2`) with **1 or 2 primaries and 1 replica**, **reindex** into it (or use the **shrink** API), then **switch the alias** from the old index to the new one, which applies instantly with no downtime, and delete the old index. Plan to grow by reindexing or splitting later, when the data actually grows.)*

## Concept 3: Keeping a Search Index in Sync with Your Main Database

### The idea in one line

The **database is the source of truth**; the search index is a **derived, read-optimised copy** of it. Changes must flow from the database to the index **reliably** (none lost), **in order** (no older version overwriting a newer one), and **idempotently** (duplicates are harmless), using an **outbox** or **CDC** feeding Kafka. And because the index can always be **rebuilt** from the database, you **never** treat it as the source of truth: today's "done when."

### Simple example: a shop's price tags and the stock system

A shop's **stock system** (the database) holds the **real** price of every item. The **shelf labels** (the search index) are printed **from** it so customers can find things quickly.

- When a price changes, the label must be **reprinted**. If the shop forgets, customers see the **wrong** price.
- If two price changes happen quickly and the labels are printed **out of order**, the **older** price ends up on the shelf.
- If a label gets torn or lost, you **reprint it from the stock system**. You'd never do the reverse: work out the real price **from** a shelf label.

### The wrong way: dual writes

```
@Transactional
public void updateProduct(Product p) {
    productRepo.save(p);          // 1. database
    searchClient.index(toDoc(p)); // 2. search index
}
```

| Failure | Result |
|---|---|
| Index call fails after the DB commit | Index is **stale** forever (nobody retries) |
| DB transaction rolls back after the index call succeeded | Index shows a product change that **never happened** |
| Two updates race | The **older** one may be indexed **last** |
| Search cluster is down | **Product updates fail** too, or you skip indexing and lose changes |

This is Day 9's **dual-write problem**. The fix is the same.

### The right way: database → events → indexer

#### Option A: transactional outbox

```
Product Service
  BEGIN
    UPDATE products SET ... WHERE id = 'sku-123'
    INSERT INTO outbox (event: ProductUpdated, sku-123, version 42)
  COMMIT
     │
     ▼ relay or Debezium (reads the outbox)
  Kafka topic "product-events" (key = productId → per-product ordering)
     │
     ▼
  Search Indexer (consumer group)
     → build the search document → upsert into Elasticsearch (alias "products")
```

#### Option B: CDC from the database log

```
PostgreSQL WAL ──Debezium──→ Kafka topics per table (products, prices, stock)
                                 │
                                 ▼
                        Search Indexer joins/denormalises → Elasticsearch
```

|   | Outbox | CDC on tables |
|---|---|---|
| Events are | **Business events** you design (`ProductUpdated`) | **Row changes** of internal tables |
| Coupling | Indexer depends on a **published contract** | Indexer depends on the **table schema** |
| App changes needed | Write outbox rows | None (reads the WAL) |
| Good for | Services you own | Legacy databases, many tables, quick start |

Both deliver **every committed change**, **at least once**, **after** commit. (Day 9 covered both in depth.)

### Making the indexer correct

| Problem | Fix |
|---|---|
| **Lost updates** | Outbox/CDC + Kafka: nothing committed is skipped. Consumer commits offsets only **after** a successful index write |
| **Duplicates** (at-least-once) | Indexing is an **upsert by product ID**: writing the same document twice is harmless (idempotent) |
| **Out-of-order updates** | Kafka key = **product ID**, so one product's events stay in one partition, in order. Also use **external versioning**: send the DB's version number, and Elasticsearch **rejects** a write with an older version (`version_type=external`) |
| **Partial events** | Either send **full state** in the event ("fat" event), or have the indexer **re-read the current row** from the database or service API before indexing |
| **Data from several services** (product + price + stock + rating) | The indexer **denormalises**: consumes several topics and builds one document per product. Or it calls the owning services for the current values |
| **Deletes** | Publish a `ProductDeleted` event (or a CDC delete/tombstone) and **delete** the document |
| **Search cluster down** | Events **wait in Kafka**. When the cluster is back, the indexer catches up. Product updates in the database **aren't affected** |
| **Poison event** | Retry, then a **dead letter queue** and an alert |

```
// Indexer: idempotent, ordered, version-checked upsert
IndexRequest<ProductDoc> req = IndexRequest.of(r -> r
    .index("products")
    .id(event.productId())
    .version(event.version())             // DB version, always increasing
    .versionType(VersionType.External)    // reject anything older than what's indexed
    .document(toDoc(event)));
```

#### Full rebuilds

Sometimes you need to rebuild the whole index (new mapping, new analyzer, a bug). Because the database is the truth, you can:

```
1. Create products_v8 with the new mapping
2. Bulk-load all products from the DB (or a snapshot) into products_v8
3. Meanwhile, the indexer writes live changes to BOTH v7 and v8 (or replays Kafka from
   the snapshot's offset into v8)
4. Verify counts and spot-check results
5. Switch the alias "products" → products_v8. Delete v7 later.
```

### Practice: add search to the e-commerce design

**"How does a product update reach the index?"**

| Step | What happens | Typical delay |
|---|---|---|
| 1 | A merchandiser edits a product's title in the admin UI |   |
| 2 | Catalogue Service updates the `products` row **and** inserts a `ProductUpdated` outbox row (version 42) in **one transaction** | ms |
| 3 | Debezium reads the outbox from the WAL and publishes to Kafka `product-events`, key = productId | ~100 ms |
| 4 | Search Indexer consumes it, fetches current price, stock and rating (from its own local copies fed by `PriceChanged`, `StockChanged`, `ReviewAdded` events) | ~ms |
| 5 | Indexer **upserts** the document into the `products` alias with **external version 42** | ~10 ms |
| 6 | Elasticsearch **refreshes** (≤ 1 s): now searchable | ≤ 1 s |
| 7 | Indexer commits its Kafka offset |   |

**End to end:** usually **1 to 2 seconds**. Monitor it: **indexer consumer lag**, and a canary that updates a test product every minute and measures time-to-searchable.

**What the user sees:** the product page reads from the **database**, so the merchandiser sees their edit **immediately**. Search catches up a second later.

### Today's "done when": why you never use the search index as your source of truth

| Reason | Detail |
|---|---|
| **1. It's a derived copy, by design** | It's built **from** the database through an asynchronous pipeline. It can **lag**, miss an event during an incident, or hold an older version. Truth must come from the place that **accepts and validates writes** |
| **2. Near-real-time, not consistent** | Writes become visible after a **refresh**, replicas may differ briefly, and there are **no multi-document transactions**. You can't safely do "check stock, then reserve it" against it |
| **3. Weaker durability guarantees** | Search engines are built for **speed and relevance**, not as systems of record. Clusters can lose data in failure scenarios that databases are designed to survive, and operators routinely **delete and rebuild** indices |
| **4. It's routinely rebuilt** | Changing an analyzer, mapping, or shard count usually means **reindexing from scratch**. If the index were the only copy, you couldn't |
| **5. Data is transformed and lossy** | Documents are **denormalised, analysed** (stemmed, lowercased), sometimes **truncated** or missing fields that search doesn't need. You can't reconstruct exact original data from it |
| **6. No constraints** | No foreign keys, no unique constraints (other than `_id`), no validation. Nothing stops invalid data |
| **7. Wrong decisions** | Using it for **price at checkout** or **stock availability** could charge the wrong price or oversell. Those always come from the owning service's database |

**How to say it in an interview:**

> "The search index is a read-optimised projection of the catalogue database, updated asynchronously through the outbox and Kafka. It's eventually consistent, near-real-time, has no transactions or constraints, stores analysed and denormalised copies of the data, and we deliberately delete and rebuild it whenever the mapping changes. So it's great for finding products, but anything that decides money or stock, like the price at checkout or whether an item can be reserved, is read from the owning service's database. If the index is ever wrong or lost, we rebuild it from the database; we'd never be able to go the other way."

### Before/after: how an answer sounds

**Before**

> "When a product is updated, the service writes it to the database and to Elasticsearch."

The interviewer will ask, "What if the Elasticsearch call fails, or two updates arrive out of order?"

**After**

> "The Catalogue Service writes the change and an outbox row in one transaction; Debezium publishes it to Kafka keyed by product ID, so each product's events stay in order. The indexer builds a denormalised document, including price and stock from its own event-fed copies, and upserts it with the database version as an external version, so duplicates are harmless and older versions are rejected. If Elasticsearch is down, events wait in Kafka and the catalogue keeps working. Changes are searchable in about one to two seconds, we alert on indexer lag, and full rebuilds go into a new index behind an alias. Checkout never trusts the index for price or stock."

### Remember this

- **Database = source of truth. Search index = derived, rebuildable copy.**
- **Never dual-write.** Use **outbox** or **CDC → Kafka → indexer**.
- Indexer must be **idempotent** (upsert by ID), **ordered** (Kafka key = entity ID), and **version-checked** (external versioning).
- **Denormalise** data from several services into one search document. Handle **deletes**. Kafka buffers if the cluster is down.
- **Rebuild** into a new index and **switch the alias**.
- Never the source of truth: **async and lagging, no transactions or constraints, weaker durability, rebuilt routinely, transformed data**. Price and stock decisions come from the **database**.

### Quick self-check

A developer suggests: "To show stock on the checkout page, let's read it from Elasticsearch, since it's faster than calling the Inventory Service." What's the risk, and what would you do instead?

*(Answer: The index is a **lagging, eventually consistent copy**: stock may have changed in the last seconds (or minutes during an indexer backlog), and it has **no transactions**, so reading stock there and then reserving elsewhere can **oversell** or block a valid purchase. Checkout must check and **reserve stock atomically in the Inventory Service's database** (Day 11). It's fine for **search results and listing pages** to show an approximate "in stock" flag from the index, with the final check at checkout. If speed matters, cache inventory reads close to the Inventory Service, but keep the **reservation** as the source of truth.)*

## Concept 4: Batch vs Stream Processing

### The idea in one line

**Batch processing** collects data over a period and processes it **all at once** on a schedule (for example every night), which is simple, efficient and easy to rerun, but the results are **hours old**. **Stream processing** handles each event **continuously as it arrives**, giving results in **seconds**, at the cost of more complexity around **time, state, ordering and failures**.

### Simple example: doing the laundry vs washing up as you go

- **Batch:** you put dirty clothes in a basket all week and do **one big wash on Sunday**. Efficient: one cycle, full load. But if you need a particular shirt on Wednesday, it's still dirty.
- **Stream:** you wash each **cup as soon as you've used it**. It's always clean and ready, but you're constantly doing small bits of work, and you have to handle interruptions (the doorbell rings mid-wash).

Neither is "better." It depends on **how soon you need the result**.

### Side by side

|   | Batch | Stream |
|---|---|---|
| **Input** | A **bounded** dataset (yesterday's files, a table snapshot) | An **unbounded**, never-ending flow of events (Kafka topics) |
| **When it runs** | On a schedule (hourly, nightly) or on demand | **Continuously** |
| **Latency of results** | Minutes to **hours** | **Milliseconds to seconds** |
| **Throughput efficiency** | **Very high**: large sequential reads, fewer overheads | Good, but per-event overhead and always-on resources |
| **Complexity** | **Simpler**: all data is there, rerun if it fails | **Harder**: late and out-of-order events, state, exactly-once, long-running jobs |
| **Correctness fixes** | **Easy**: fix the code, **rerun** the job | Harder: replay from the log (Kappa, Concept 5) |
| **Typical tools** | **Spark**, Hadoop MapReduce (older), SQL in a warehouse (dbt), AWS Glue | **Flink**, **Kafka Streams**, Spark Structured Streaming, Google Dataflow (Apache Beam) |
| **Typical uses** | Daily reports, billing runs, ML model training, data warehouse loads, backfills | **Fraud detection**, real-time dashboards, alerts, **trending** lists, live recommendations, IoT monitoring |

### How batch processing works

```
Sources (DB snapshots, logs, files in S3)
        │  every night at 02:00
        ▼
[ Batch job: read ALL of yesterday's data → transform → aggregate → write ]
        │
        ▼
Warehouse tables / reports / ML features (ready by 06:00)
```

**Strengths:** you see **all** the data, so complex joins and global calculations are easy; failures are handled by **rerunning**; results are **deterministic**.

**Weaknesses:** results are **stale** until the next run; jobs get **longer** as data grows; a failed nightly job can delay everything downstream.

**Micro-batch** is the middle ground: run small batches every few seconds or minutes (Spark Structured Streaming's default mode). Latency of seconds, with batch-style simplicity.

### How stream processing works

```
Producers → Kafka (events, ordered per key)
               │
               ▼
[ Stream job (always running): for each event → update state → emit results ]
   e.g. count purchases per product in 5-minute windows
               │
               ▼
Sinks: Redis (live counters), Kafka (derived events), alerts, dashboards, DB
```

#### What makes streaming harder

| Challenge | Why | Concept |
|---|---|---|
| **Event time vs processing time** | An event that **happened** at 10:00:05 may **arrive** at 10:00:40 (mobile offline, network delay) | Concept 6 |
| **Late and out-of-order events** | Results for "10:00 to 10:05" can't be final the moment the clock reaches 10:05 | **Watermarks** (Concept 6) |
| **State** | Counting, joining or detecting patterns needs memory **across events**, which must survive crashes | **Stateful processing, checkpoints** (Concept 6) |
| **Exactly-once results** | Reprocessing after a failure must not double-count | Checkpoints + transactional or idempotent sinks |
| **Always-on operations** | Upgrading a job without losing state, handling backpressure and skew | Savepoints, scaling |

### Choosing between them

| Question | Batch if... | Stream if... |
|---|---|---|
| How fresh must results be? | Hours are fine | Seconds or minutes matter |
| Does the value of the result **decay quickly**? | No (monthly revenue) | **Yes** (fraud, trending, alerts) |
| How complex is the logic? | Heavy joins across everything, ML training | Per-event or per-window logic |
| Cost and team skills | Simpler to build and run | Worth the extra complexity |
| Correctness and reprocessing | Easy reruns needed | Replayable log available |

**Many systems use both:** streaming for the **live view** (today's sales so far) and batch for the **official, complete** numbers (yesterday's final revenue, after late refunds and corrections). Concept 5 covers how to combine them.

### Examples in an e-commerce system

| Feature | Batch or stream | Why |
|---|---|---|
| Nightly revenue and finance reports | **Batch** | Must be complete and exact. Hours are fine |
| Training the recommendation model | **Batch** | Needs all history. Daily is fine |
| "Customers also bought" refreshed nightly | **Batch** | Slow-changing |
| **Fraud check on each payment** | **Stream** | Must decide in **under a second** |
| **"Top 10 trending in the last hour"** | **Stream** | Value disappears if it's an hour late (Concept 6) |
| Low-stock alerts | **Stream** | Act before it sells out |
| Live sales dashboard during Black Friday | **Stream** (or micro-batch) | People watch it minute by minute |
| Search index updates | **Stream** (Concept 3) | Seconds matter for new products and price changes |

### Before/after: how an answer sounds

**Before**

> "We'll run a job to calculate the trending products."

The interviewer will ask, "How often? If it runs nightly, it's not trending any more."

**After**

> "Trending needs results within a minute, so that's a streaming job: purchase and view events flow through Kafka into Flink, which keeps sliding-window counts per product and writes the top list to Redis. Finance reports are different: they must be complete and exact, including late refunds, so they come from a nightly batch job in the warehouse, which we can simply rerun if something was wrong. The streaming numbers are for live views; the batch numbers are the official ones."

### Remember this

- **Batch:** bounded data, on a schedule, **hours** of latency, **simple and efficient**, easy to **rerun**. Spark, warehouse SQL.
- **Stream:** unbounded events, continuous, **seconds** of latency, harder (**event time, late data, state, exactly-once**). Flink, Kafka Streams.
- **Micro-batch:** small batches every few seconds (Spark Structured Streaming).
- Choose by **how fast the value of the result decays**.
- Common pattern: **stream for the live view, batch for the official numbers**.

### Quick self-check

A bank computes fraud scores for card payments in a batch job every night, and fraud losses are high. A colleague suggests running the batch job every hour instead. Is that enough? What would you propose?

*(Answer: Hourly is still too slow: a stolen card can be used **many times within an hour**, and the score arrives **after** the money has gone. Fraud checks need to run **in the payment path, per event**, in well under a second: a **stream processing** job (Flink or Kafka Streams) keeping **state per card** (recent amounts, locations, merchants, velocity in sliding windows) and scoring each payment as it arrives, or a synchronous scoring service fed with those streaming features. Keep the **batch** job for **training models** and computing slower-changing features (spending history over months), which feed the real-time scorer.)*

## Concept 5: Lambda vs Kappa Architecture

### The idea in one line

**Lambda architecture** runs **two pipelines side by side**: a **batch layer** that periodically recomputes complete, accurate results from all data, and a **speed (stream) layer** that covers the recent gap with fast, approximate results, which are **merged** when queried. **Kappa architecture** uses **one streaming pipeline only**, and when logic changes, it **replays** the event log from the start to recompute. Kappa is simpler; Lambda is a safety net when streaming can't be trusted to be complete on its own.

### Simple example: a cricket scoreboard

- **The live scoreboard (speed layer):** updated after every ball by an operator. Instant, but occasionally wrong (a run is later disallowed, a boundary was actually a six).
- **The official scorebook (batch layer):** the scorers go through everything carefully and produce the **correct** totals, but only at the end of each session.
- **Lambda:** during the match, the TV shows "official score at lunch + live updates since lunch." After each session, the official figures **replace** the live ones.
- **Kappa:** there's only **one** scoring process, which is careful enough to be correct live. If a scoring rule changes, someone **replays the recording** of the whole match through the scoring process to produce new totals.

### Lambda architecture

```
All events ──→ master dataset (immutable log / data lake)
                 │
                 ├──→ BATCH LAYER (e.g. Spark, nightly)
                 │      recompute from ALL data: complete, exact
                 │      → batch views (up to last night) ─────────┐
                 │                                                ▼
                 └──→ SPEED LAYER (e.g. Flink / Storm)       SERVING LAYER
                        only RECENT events: fast, approximate    merges both
                        → real-time views (since last batch) ─────┘
```

| Layer | Job | Properties |
|---|---|---|
| **Batch layer** | Recompute views from **all** historical data | **Accurate, complete**, handles late data and corrections. Slow (hours) |
| **Speed layer** | Process only events **since the last batch run** | **Fast**, may be approximate or miss late data. Its results are **thrown away** when the next batch run covers that period |
| **Serving layer** | Answer queries by **merging** batch views + real-time views | Low-latency reads |

| Pros | Cons |
|---|---|
| **Accuracy safety net**: batch fixes any streaming mistakes | **Two codebases** for the same logic (batch and streaming), which **drift apart** |
| Handles late data and reprocessing naturally (just rerun batch) | Two systems to build, run, monitor and debug |
| Each layer uses the best tool for its job | Merging at query time adds complexity |

Lambda was popular in the **Hadoop + Storm** era (described by Nathan Marz around 2011), when stream processors couldn't guarantee correct, exactly-once results.

### Kappa architecture

```
All events ──→ Kafka (long retention, or tiered storage, as the replayable log)
                  │
                  ▼
        [ ONE stream processing job (e.g. Flink) v1 ] ──→ serving table v1  ←── queries

To change logic or fix a bug:
        [ job v2 ] reads the log FROM THE BEGINNING ──→ serving table v2
        when v2 catches up to live → switch queries to v2 → stop v1
```

| Idea | Detail |
|---|---|
| **The log is the source** | All events kept in a **replayable log** (Kafka with long retention, tiered storage to S3, or compacted topics) |
| **One code path** | The same streaming job produces both live and historical results |
| **Reprocessing = replay** | Run a new version of the job over the whole log, in parallel with the old, then switch over |

Proposed by **Jay Kreps** (one of Kafka's creators) in 2014, as stream processors like **Flink** gained **exactly-once state** and **event-time** handling.

| Pros | Cons |
|---|---|
| **One codebase**, one system | Needs a **replayable log** of all relevant history (storage cost, retention planning) |
| No merge at query time | **Replaying** years of events can take a long time and lots of compute |
| Same logic for history and live | Some workloads (huge joins over all history, ML training) are still **easier in batch** |
| Matches event-driven designs (Days 8 and 9) | Needs a strong streaming engine and team |

### Comparing them

|   | Lambda | Kappa |
|---|---|---|
| Pipelines | **Two** (batch + speed) | **One** (stream) |
| Code for the same logic | Written **twice** | Written **once** |
| Reprocessing | Rerun the batch job | **Replay the log** through a new job version |
| Accuracy | Batch layer guarantees it | Relies on the streaming engine (event time, watermarks, exactly-once) |
| Complexity | **Higher** (two systems + merge) | Lower in code, but needs good streaming skills |
| Historical data source | Data lake / HDFS / S3 | Kafka log (long retention or tiered storage) |
| Good for | Heavy historical computation + real-time view; teams that already have both | **Event-driven** systems; most new real-time analytics |

### What's common today

The strict "Lambda vs Kappa" debate has softened:

| Trend | Effect |
|---|---|
| **Unified engines** (Apache Beam, Spark Structured Streaming, Flink batch mode) | **One codebase** can run as **batch or stream**, reducing Lambda's "two codebases" pain |
| **Lakehouse table formats** (Apache Iceberg, Delta Lake, Apache Hudi) | Streams can **write** to tables in the lake, and batch jobs **read the same tables**. Updates and time travel are supported |
| **Kafka tiered storage** | Keeping long history in Kafka is cheap, making Kappa replays practical |
| **Pragmatic mixes** | Streaming for live metrics, plus a **nightly batch reconciliation** for the official numbers (e.g. finance) |

**A sensible interview answer:** default to **Kappa-style streaming** for real-time features, keep events in a **replayable log** and the **data lake**, and use **batch** for heavy historical work and **official reconciled** numbers. Mention Lambda as the classic pattern and its main drawback: **two codebases**.

### Before/after: how an answer sounds

**Before**

> "We'll use Lambda architecture."

The interviewer will ask, "So you'll write and maintain the same logic twice? Why not just streaming?"

**After**

> "For the trending feature and live dashboards, I'd use a Kappa-style design: all events go to Kafka with long retention and tiered storage, and one Flink job computes the views; if we change the logic, we run a new version of the job from the start of the log alongside the old one and switch the serving table when it catches up. Streams also land in an Iceberg table in the data lake. For finance, where numbers must include late refunds and be auditable, a nightly batch job over that table produces the official figures. That gives us one main code path for real-time, with batch only where completeness really matters, rather than a full Lambda setup with duplicated logic."

### Remember this

- **Lambda:** **batch layer** (complete, accurate, slow) + **speed layer** (fast, approximate) + **serving layer** merging both. Main cost: **two codebases**.
- **Kappa:** **one** streaming pipeline over a **replayable log**. Reprocess by **replaying** with a new job version, then switching.
- Kappa became practical with **exactly-once, event-time** stream processors (Flink) and cheap long **Kafka retention**.
- Today: **unified engines** (Beam, Spark), **lakehouse tables** (Iceberg, Delta, Hudi), and pragmatic mixes: **stream for live**, **batch for official** numbers.

### Quick self-check

A team runs a Lambda architecture: a Spark batch job and a separate Storm job compute "revenue per merchant." The two numbers often disagree, and every logic change has to be made in both. What would you suggest?

*(Answer: The disagreement is Lambda's classic problem: **two implementations** of the same logic **drift**. Options: move to **Kappa**: a single **Flink** job (event-time windows, watermarks, exactly-once state) reading Kafka with long retention or tiered storage, and **replay** to reprocess after logic changes; or keep two execution modes but use **one codebase**, with a unified engine like **Apache Beam** or **Spark Structured Streaming**, running the same logic in batch and streaming. If finance needs an official figure, keep a **nightly reconciliation** over the lake table, produced by the **same** code, and treat the streaming number as the live estimate.)*

## Concept 6: Spark and Flink, Windows, Watermarks, and Stateful Processing

### The idea in one line

**Apache Spark** is the most widely used engine for **large-scale batch** processing (with micro-batch streaming too), and **Apache Flink** is the leading engine for **true event-by-event streaming**. Streaming jobs group events into **windows** of time, use **watermarks** to decide when a window's results are complete despite **late events**, and keep **state** (counts, sums, recent history) that's **checkpointed** so it survives crashes without double-counting.

### Simple example: counting cars at a junction

A traffic officer counts cars passing a junction, and reports a total **every 5 minutes**.

- **Window:** "cars between 10:00 and 10:05" is one window.
- **State:** the officer keeps a **running tally** in a notebook during the window.
- **Late events:** a colleague down the road radios at 10:06: "Three cars passed my point at 10:04, I forgot to tell you." They belong to the **10:00 to 10:05** window, even though they arrived late.
- **Watermark:** the officer decides: "I'll wait **2 minutes** after each window ends for late reports, then I'll **close** that window and send the total." At 10:07, the 10:00 to 10:05 window is final.
- **Checkpoint:** every few minutes the officer **photographs the notebook**. If they're replaced mid-shift, the new officer continues from the last photo, not from zero.

### Spark vs Flink

|   | Apache Spark | Apache Flink |
|---|---|---|
| Core model | **Batch first**: data as distributed collections (DataFrames, Datasets) processed in stages | **Stream first**: every event flows through operators continuously. Batch is a bounded stream |
| Streaming | **Structured Streaming**: **micro-batches** (seconds), plus a continuous mode | **True streaming**, per event, **millisecond** latency |
| Strengths | Huge batch jobs, SQL, ML (MLlib), data lake processing, a very large ecosystem | **Event time**, **watermarks**, **large stateful** jobs, exactly-once, low latency |
| State | Supported in Structured Streaming | **Core strength**: managed keyed state, RocksDB state backend for state bigger than memory |
| Typical uses | ETL, warehouse/lake loads, ML training, analytics (Databricks, EMR) | Fraud detection, real-time analytics, alerting, streaming ETL, event-driven apps |
| Java | Java and Scala APIs, Spark SQL | Java DataStream API, Table API and **Flink SQL** |

**Also worth naming:** **Kafka Streams** (a Java **library**, not a cluster: streaming inside your own service, state in local RocksDB backed by Kafka), **Apache Beam** (one API, runs on Flink, Spark or Google **Dataflow**), and managed options (AWS Managed Service for Apache Flink, Confluent Flink, Databricks).

#### How they scale (concept level)

Both split work into **parallel tasks** across a cluster. For keyed operations (count per product), data is **partitioned by key** (a **shuffle**), so all events for one product go to the same task, which owns that product's state. Like Kafka partitions (Day 8), **hot keys** can overload one task.

### Event time vs processing time

|   | Event time | Processing time |
|---|---|---|
| Meaning | When the event **actually happened** (timestamp in the event) | When the engine **sees** it |
| Correctness | **Correct** results even when events arrive late or out of order | Results depend on delays: rerunning gives **different** answers |
| Use | Almost always for business metrics | Simple monitoring where small errors don't matter |

A purchase at 09:59:58 that arrives at 10:00:03 belongs to the **09:00 to 10:00** hour by event time.

### Windows

| Window type | Shape | Example |
|---|---|---|
| **Tumbling** | Fixed size, **no overlap** | Sales per **5 minutes**: 10:00-10:05, 10:05-10:10 |
| **Sliding (hopping)** | Fixed size, **overlapping**, moves by a step | Views in the **last 60 minutes**, updated **every minute** |
| **Session** | Grouped by **activity**, closed after a **gap** of inactivity | One user's browsing session, ending after 30 min of no activity |
| **Global** + custom trigger | One window, emit on your own rule | "Every 100 events" |

```
Tumbling (5 min):  [10:00-10:05) [10:05-10:10) [10:10-10:15)
Sliding (10 min, every 5 min):
                   [10:00-10:10)
                         [10:05-10:15)
                               [10:10-10:20)
Session (gap 30 min): user clicks at 10:00, 10:07, 10:20 ... nothing until 11:10
                      → session 1 = 10:00 to 10:50 (closes 30 min after 10:20)
```

### Watermarks: deciding when a window is complete

Events arrive **out of order**, so the engine can't close the 10:00-10:05 window the moment it sees a 10:05 event. A **watermark** is the engine's statement: "**I believe all events up to time T have now arrived.**"

```
Watermark = (largest event time seen so far) − (allowed lateness, e.g. 2 minutes)

Event times arriving:  10:03  10:01  10:06  10:04  10:07  10:02  10:08 ...
Max seen = 10:07  → watermark = 10:05  → window [10:00-10:05) can now FIRE
A later event with time 10:02 → LATE (after the window fired)
```

| Setting | Trade-off |
|---|---|
| **Short delay** (e.g. 5 s) | **Fast** results, but more late events are missed |
| **Long delay** (e.g. 10 min) | **Complete** results, but **slower**, and more state held in memory |

| What to do with late events | How |
|---|---|
| **Drop** them | Simplest. Fine for trending lists |
| **Allowed lateness**: update the window's result again | Flink `allowedLateness`. The window re-fires with a corrected value |
| **Side output** | Send them to a separate stream for a batch correction later |

### Stateful processing

**State** is anything the job remembers between events: running counts, sums, the last known location of a card, recent events for pattern detection, or a table for joins.

| Concept | Detail |
|---|---|
| **Keyed state** | State **per key** (per product, per user), stored with the task that owns that key |
| **State backends** | In memory (fast, limited) or **RocksDB** on local disk (large state, an LSM tree from Day 15) |
| **Checkpoints** | Periodic, consistent **snapshots** of all state plus the **input offsets** (Kafka positions), saved to durable storage like S3 |
| **Recovery** | After a crash, restore the last checkpoint and **rewind** the Kafka offsets to match. Every event is counted **exactly once in state** |
| **End-to-end exactly-once** | Also needs the **sink** to cooperate: **transactional** (Kafka transactions, two-phase commit sink) or **idempotent** writes (upsert by key) |
| **Savepoints** | Manually triggered snapshots, used to **upgrade** or **rescale** a job without losing state |
| **State TTL** | Expire state for inactive keys, or state grows forever |

```
// Flink (Java), simplified: product views per 5-minute window, by event time
DataStream<ViewEvent> views = env.fromSource(kafkaSource,
    WatermarkStrategy.<ViewEvent>forBoundedOutOfOrderness(Duration.ofSeconds(30))
        .withTimestampAssigner((e, ts) -> e.eventTimeMillis()),
    "views");

views.keyBy(ViewEvent::productId)
     .window(TumblingEventTimeWindows.of(Duration.ofMinutes(5)))
     .aggregate(new CountAggregate())          // keeps a small count per key per window
     .sinkTo(countsSink);
```

### Practice: real-time "top 10 trending products in the last hour"

#### Step 1: requirements

| Requirement | Decision |
|---|---|
| What counts as "trending"? | **Purchases and views** in the **last 60 minutes**, weighted (a purchase = 10 views). Ask the interviewer |
| Freshness | Updated **every minute** |
| Scope | Global top 10, and **per category** and **per country** as variants |
| Accuracy | Approximate is fine (it's a display feature), but **bots** must not game it |
| Scale (assume) | 50,000 view events/s, 2,000 purchases/s at peak, 10 million products |

#### Step 2: the design

```
Web/App → event collector → Kafka "product-events" (key = productId)
                                   │
                                   ▼
               Flink job (event time, watermark 30 s)
   1. Filter: drop bots (rate-limited or known-bad user agents), dedup event IDs
   2. Weight: view = 1, add-to-basket = 3, purchase = 10
   3. keyBy(productId) → SLIDING window 60 min, slide 1 min → score per product
   4. Top-K: per window, keep the 10 highest (two-stage: local top-K per task,
      then a global top-K over the partial results)
   5. Sink: write the list to Redis   trending:global = [ {sku, score}, ... ] (TTL 5 min)
                                   │
                                   ▼
          Trending API → reads Redis (or a CDN-cached JSON) → home page widget
```

#### Step 3: the hard parts

| Challenge | Approach |
|---|---|
| **Sliding windows are expensive**: a 60-min window sliding every 1 min means each event belongs to **60 windows** | Use **per-minute tumbling counts** (pre-aggregation: each event updates **one** bucket), keep the **last 60 buckets** per product, and sum them each minute. Or use Flink's sliding window with incremental aggregation, which does this internally |
| **10 million products of state** | Only products with **recent activity** keep state. **State TTL** of ~70 minutes. RocksDB backend |
| **Global top 10 across many parallel tasks** | **Two-stage top-K**: each task computes its local top 10 (or top 100), one final task merges them. Avoids sending every product's score to one place |
| **Hot products** (a viral item) | Pre-aggregate before `keyBy`, or split the key (salt it) and combine later. The trending list needs only approximate counts |
| **Late events** | Watermark of ~30 s. Later events are **dropped**: fine for trending |
| **Bots and manipulation** | Filter bots, count **unique users** per product (approximate with **HyperLogLog**) instead of raw views, cap each user's contribution |
| **Failures** | **Checkpoints** every 30 to 60 s to S3. Restore and rewind Kafka offsets. Redis write is an **overwrite** (idempotent) |
| **Cold start / empty list** | Fall back to "best sellers" from a daily batch job |
| **Variants** (per category, per country) | Key by `(category, productId)` and run top-K per category. Many small lists in Redis |

#### Simpler alternative for smaller scale

**Redis sorted sets** alone: increment `ZINCRBY trending:{minute} 1 sku-123` for each event, and every minute `ZUNIONSTORE` the last 60 minute-keys into `trending:hour`, then `ZREVRANGE 0 9`. Each minute key expires after ~70 minutes. Simple and good up to moderate traffic, but no event-time handling and all writes land on Redis.

### Before/after: how an answer sounds

**Before**

> "We'll count views per product in the database and sort them."

The interviewer will ask, "At 50,000 events a second, with a sliding one-hour window, updated every minute?"

**After**

> "Product events go to Kafka keyed by product ID. A Flink job uses event time with a 30-second watermark, filters bots, weights purchases above views, and keeps per-product counts in one-minute buckets, summing the last 60 each minute, so each event updates only one bucket. State expires after 70 minutes and lives in RocksDB, checkpointed to S3 every 30 seconds, so a crash resumes from the checkpoint without double-counting. A two-stage top-K produces the global and per-category top 10, written to Redis with a short TTL and served through a cached API. Late events past the watermark are dropped, which is fine for a trending widget. At small scale, Redis sorted sets with per-minute keys would do the same job more simply."

### Remember this

- **Spark:** batch first, micro-batch streaming, huge ETL and ML. **Flink:** true streaming, **event time, watermarks, large state, exactly-once**. **Kafka Streams:** a library inside your service.
- Use **event time**, not processing time, for business results.
- Windows: **tumbling** (no overlap), **sliding** (overlapping), **session** (activity gaps).
- **Watermark** = "events up to T have arrived." Trade **speed vs completeness**. Late events: drop, allowed lateness, or side output.
- **State** is keyed, stored in memory or **RocksDB**, **checkpointed** with Kafka offsets for **exactly-once**. Use **state TTL**.
- **Trending top 10:** Kafka → Flink (bots filtered, weights, **per-minute buckets** over 60 min, **two-stage top-K**) → Redis → API.

### Quick self-check

Your trending job uses processing time and a 60-minute sliding window that moves every 10 seconds. After a 20-minute outage of the mobile event collector, a burst of buffered events arrives at once and products from 20 minutes ago suddenly appear "trending." Also, the job uses a lot of CPU. What would you change?

*(Answer: With **processing time**, the burst of old events is counted as if it **just happened**, so stale activity looks like a spike. Switch to **event time** with a **watermark** (for example 30 to 60 s of allowed out-of-orderness), so old events land in their **real** time buckets, and very late ones are **dropped** (or capped). For CPU: a 60-minute window sliding every **10 s** puts each event in **360 windows**. Slide every **1 minute** instead, and **pre-aggregate** into per-minute buckets summed over the last 60, so each event updates **one** bucket; use **two-stage top-K** for the final list.)*

## Concept 7: Data Pipelines, Ingestion, Transformation, Warehouse vs Data Lake

### The idea in one line

A **data pipeline** moves data from where it's **created** (service databases, events, logs, third-party tools) to where it's **analysed** (a **data warehouse**, a **data lake**, or both), and **transforms** it along the way into clean, joined, trustworthy tables. **Warehouses** store **structured, modelled** data for fast SQL; **lakes** store **any data, raw and cheap**, in object storage; the **lakehouse** combines both.

### Simple example: a restaurant's supply chain

- **Ingestion:** deliveries arrive from many suppliers: vegetables, meat, spices, all in different packaging (data from many sources, in different formats).
- **Storage room (data lake):** everything goes into a big, cheap storeroom **as delivered**, unopened and unsorted. You can keep anything, and you'll sort it out when you need it.
- **Prep kitchen (transformation):** ingredients are washed, chopped, portioned and labelled.
- **Service fridge (data warehouse):** only **prepared, labelled, ready-to-use** ingredients, organised so chefs can grab them instantly.

Chefs (analysts) work from the service fridge. Specialists (data scientists) sometimes go into the storeroom for unusual raw ingredients.

### The stages of a pipeline

```
SOURCES             INGESTION            STORAGE + TRANSFORM          CONSUMERS
Service DBs ─CDC─┐
Kafka events ────┼─→ Kafka / Kinesis ─→ Data lake (S3:           ─→ BI dashboards
SaaS (CRM) ──────┼─→ Fivetran/Airbyte    raw → cleaned → curated) ─→ ML / data science
Logs, files ─────┘   batch file loads   Warehouse (Snowflake,     ─→ reverse ETL
                                          BigQuery, Redshift)
                                        transforms (dbt, Spark)

ORCHESTRATION: Airflow / Dagster / Step Functions (schedules, dependencies, retries)
QUALITY + CATALOGUE: tests, schemas, lineage, ownership
```

#### 1. Ingestion

| Source | How it's ingested |
|---|---|
| **Service databases** | **CDC** (Debezium → Kafka) for changes, or periodic **snapshots**. Never heavy queries against production (Day 12) |
| **Application events** | Already on **Kafka** (Day 8). A sink connector or stream job writes them to the lake/warehouse |
| **SaaS tools** (Salesforce, Stripe, Google Ads) | Managed connectors (**Fivetran, Airbyte**) |
| **Logs and files** | Shipped to object storage (Fluent Bit, Vector), or uploaded files |
| **Batch vs streaming ingestion** | Nightly loads for slow-changing data, **streaming** for near-real-time dashboards |

#### 2. Transformation: ETL vs ELT

|   | ETL (Extract, Transform, Load) | ELT (Extract, Load, Transform) |
|---|---|---|
| Order | Transform **before** loading into the warehouse | Load **raw** data first, transform **inside** the warehouse/lake |
| Where the work runs | A separate processing engine (Spark, an ETL tool) | The warehouse's own compute (SQL) |
| When it fits | Older warehouses with limited compute, sensitive data that must be cleaned or masked first | **Modern cloud warehouses** with cheap, scalable compute. **The common approach today** |
| Typical tools | Spark, Informatica, AWS Glue | **dbt** (SQL models, tests, documentation) on Snowflake/BigQuery/Redshift/Databricks |

**Typical transformations:** clean bad values, remove duplicates, convert types and time zones, **join** data from different services (orders + customers + products), **mask personal data**, compute business metrics, and build **dimensional models** (fact and dimension tables).

#### Layers ("medallion" architecture)

| Layer | Contents | Who uses it |
|---|---|---|
| **Bronze (raw)** | Data exactly as ingested. Immutable, replayable | Engineers, reprocessing |
| **Silver (cleaned)** | Deduplicated, typed, validated, conformed, joined | Data engineers, data scientists |
| **Gold (curated)** | Business-level tables and metrics: "daily revenue by region," "customer lifetime value" | **Analysts, BI dashboards, executives** |

#### 3. Orchestration

| Tool | Notes |
|---|---|
| **Apache Airflow** | The most common. Pipelines as **DAGs** (tasks with dependencies) in Python. Managed versions on AWS, GCP and Astronomer |
| **Dagster**, **Prefect** | Newer, data-asset-focused orchestrators |
| **AWS Step Functions**, cloud schedulers | Simpler or cloud-native workflows |

They handle **schedules, dependencies** ("build revenue only after orders and refunds have loaded"), **retries, backfills** and **alerting**.

### Data warehouse vs data lake vs lakehouse

|   | Data warehouse | Data lake | Lakehouse |
|---|---|---|---|
| What it stores | **Structured**, modelled tables | **Anything**: raw files, JSON, logs, images, Parquet | Lake storage with **table** features |
| Schema | **Schema-on-write**: data must fit the schema when loaded | **Schema-on-read**: structure applied when you query | Table schemas on open file formats, with evolution |
| Storage | Managed, columnar, inside the warehouse | **Object storage (S3/GCS/ADLS)**: cheapest | Object storage + open table formats |
| Formats | Proprietary internal | **Open**: Parquet, ORC, Avro, JSON, CSV | **Parquet + Iceberg / Delta Lake / Hudi** |
| Query performance | **Fastest** for SQL and BI | Varies, slower without care | Good to very good |
| Transactions, updates | **Yes** | Not by default (files are immutable) | **Yes**: ACID commits, updates, deletes, **time travel** |
| Users | Analysts, BI, finance | Data engineers, **data scientists**, ML | Both |
| Risk | Cost at very large scale, less flexible for raw/unstructured data | Turning into a **"data swamp"**: nobody knows what's there or whether it's correct | Newer. Needs good engineering |
| Examples | **Snowflake, BigQuery, Redshift**, Azure Synapse | S3/GCS + Spark, Athena, Presto/Trino | **Databricks** (Delta), **Iceberg** on S3 with Trino/Spark/Snowflake/Athena |

**Columnar storage** (Day 15) is what makes both warehouses and lakes fast for analytics: queries read only the columns they need, and similar values compress very well.

#### OLTP vs OLAP (a quick reminder)

|   | OLTP (your service databases) | OLAP (warehouse / lake) |
|---|---|---|
| Queries | Many **small** reads and writes by key | Few **large** scans and aggregations |
| Example | "Get order 1001," "insert payment" | "Revenue by region by month for 3 years" |
| Storage | Row-oriented (PostgreSQL, MySQL) | **Column-oriented** (Parquet, Snowflake) |

**Never run OLAP queries on OLTP databases** in production. That's the whole reason pipelines exist.

### Making pipelines trustworthy

| Practice | Why |
|---|---|
| **Data quality tests** (dbt tests, Great Expectations) | Catch nulls, duplicates, broken relationships, sudden drops in row counts **before** dashboards show wrong numbers |
| **Schema contracts** (Day 9) | Producers can't silently break downstream tables |
| **Idempotent, re-runnable jobs** | Rerunning a day's load gives the same result: **overwrite partitions**, use **merge/upsert**, never blind appends |
| **Partition by date** | Fast queries, easy backfills and deletion |
| **Backfills** | Reprocess history after a logic change, from the **raw (bronze)** layer |
| **Lineage and catalogue** (DataHub, OpenMetadata, AWS Glue Catalog) | Know where each table comes from and who owns it |
| **Freshness SLAs and alerts** | "Revenue table must be updated by 06:00" |
| **Privacy** | Mask or tokenise personal data, enforce access controls, and support **deletion requests** (GDPR) across the lake and warehouse |
| **Cost control** | Partition pruning, clustering, avoiding `SELECT *`, tiering old data (Day 15) |

### Before/after: how an answer sounds

**Before**

> "We'll put all the data into a data lake for analytics."

The interviewer will ask, "How does it get there, how do analysts trust it, and how do you stop it becoming a swamp?"

**After**

> "Service databases stream changes through Debezium into Kafka, alongside application events, and Kafka connectors land everything as Parquet in an S3 bronze layer, partitioned by date. Spark jobs clean and deduplicate into silver Iceberg tables, and dbt models build gold tables, like daily revenue by region, which analysts query through Snowflake or Trino. Airflow orchestrates dependencies and backfills, dbt tests check row counts, uniqueness and relationships before publishing, and a catalogue records owners and lineage. Personal data is masked in silver, and we never run analytics on production databases."

### Remember this

- Pipeline stages: **ingest → store raw → transform → serve**, with **orchestration** and **quality** throughout.
- Ingest with **CDC, Kafka connectors, SaaS connectors, log shippers**, not production queries.
- **ETL** transforms before loading; **ELT** (modern default, **dbt**) loads raw then transforms in the warehouse.
- **Bronze → silver → gold** layers.
- **Warehouse:** structured, schema-on-write, fastest SQL (Snowflake, BigQuery, Redshift). **Lake:** anything, cheap, schema-on-read (S3 + Parquet). **Lakehouse:** lake + **ACID tables** (**Iceberg, Delta, Hudi**).
- **OLTP vs OLAP:** never run analytics on production databases.
- Trust needs **tests, contracts, idempotent re-runs, partitions, lineage, freshness alerts, privacy controls**.

### Quick self-check

Analysts complain that the "daily revenue" dashboard sometimes shows numbers that are double the real figure, and sometimes shows nothing until noon. What are the likely causes, and what would you fix?

*(Answer: **Doubled numbers:** the daily load probably **appends** data, so a **retried or re-run** job loads the same day **twice**. Make jobs **idempotent**: **overwrite the day's partition** or use **MERGE/upsert** on a unique key, and add a **dbt test** for duplicates and for row counts within an expected range. **Late numbers:** an upstream source or job is late, and the revenue job runs on a fixed time rather than on its **dependencies**. Use an **orchestrator** (Airflow/Dagster) so revenue runs **after** orders and refunds have loaded, add **freshness checks** and alerts (an SLA such as "ready by 06:00"), and show the dashboard's **last updated time** so stale data is obvious.)*

## Day 16 Wrap-up

### Day 16 is complete

You've covered all 7 concepts:

1. The inverted index (tokenization, analyzers, TF-IDF and BM25, ranking signals)
2. Elasticsearch / OpenSearch (shards, replicas, aliases and reindexing, refresh and near-real-time search)
3. Keeping a search index in sync (outbox or CDC to Kafka, idempotent versioned indexing, never the source of truth)
4. Batch vs stream processing (latency, complexity, where each fits)
5. Lambda vs Kappa (two pipelines vs one replayable stream, and today's pragmatic mix)
6. Spark and Flink (event time, windows, watermarks, state and checkpoints, the trending top 10)
7. Data pipelines (ingestion, ETL vs ELT, medallion layers, warehouse vs lake vs lakehouse, trust)

### Practice for the rest of today (about 45 minutes)

- **Add search to your e-commerce design.** Without looking at Concept 3, write:
    - The path a product update takes from the database to being searchable, with each component
    - How you prevent **lost**, **duplicate** and **out-of-order** updates
    - How price, stock and ratings from other services get into the search document
    - How you rebuild the index with a new mapping, with no downtime
- **Design a real-time "top 10 trending products in the last hour" feature.** Without looking at Concept 6, cover:
    - What counts as "trending," and the expected event rate
    - Window type, slide, watermark, and how you avoid each event landing in 60 windows
    - How the global top 10 is computed across many parallel tasks
    - Failure recovery, bots, and where the result is served from
- **Explain, in under a minute, why you never use the search index as your source of truth.** Say it out loud.
- Write your one-page notes, one line per concept.

### You're done with Day 16 when

You can explain why you never use the search index as your source of truth.
