# System Design Study Notes

**Day 15: Storage Engines**

## Syllabus for Day 15: Storage Engines

Week 3 goes **one level down**. In Weeks 1 and 2 you chose databases, caches and queues as boxes on a diagram. Today you look **inside** those boxes: how a database actually lays data out on disk, why some are fast at writes and others at reads, and how large files, formats and storage tiers work. This is what lets you **justify** a choice like "Cassandra for this, PostgreSQL for that" with real reasons.

Each day follows the same 2-hour split: 45 min learn, 45 min practice, 30 min notes.

### Topics

- How databases store data on disk: B-tree vs LSM tree, and the read/write trade-off of each
- Write-ahead log (WAL), memtable, SSTables, compaction (concept level)
- Bloom filters: what they answer, and why a "maybe" is still useful
- Block vs file vs object storage, and when to use each
- Object storage (S3-style): buckets, keys, durability, pre-signed URLs, multipart upload
- Data compression, serialization formats (JSON vs Avro vs Protobuf), and schema evolution
- Hot, warm, and cold storage tiers

### Practice

- Explain why Cassandra is fast at writes and Postgres is strong at reads.
- Design file upload for a 2 GB video: chunking, resume on failure, and where the bytes are stored.

### You're done when

You can explain why an LSM tree turns random writes into sequential ones.

## Concept 1: B-Tree vs LSM Tree, the Read/Write Trade-off

### The idea in one line

Most databases store data in one of two structures. A **B-tree** keeps data **sorted in place** on fixed-size pages, so **reads are fast and predictable**, but each write **updates pages scattered around the disk**. An **LSM tree** (log-structured merge tree) **appends** writes to memory and then to **new sorted files**, so **writes are very fast and sequential**, but a read may need to **check several files**.

### Simple example: two ways to keep a phone book

**The ring binder (B-tree):** your contacts are kept in a binder, **in alphabetical order**, with tabs for each letter. To look someone up, you flip straight to the right tab and page: **fast**. But to add "Patel," you must find the P page, and if it's full, **split** it into two pages and re-file them. Every new contact means **finding and rewriting the right page**.

**The notebook plus re-sorting (LSM tree):** you jot every new contact on a **notepad, in the order they come**: very fast, no searching. When the notepad is full, you **sort it** and file it as a new little booklet. Every so often, you **merge** booklets into one bigger sorted booklet. Adding is **instant**. But to look someone up, you might check the notepad, then the newest booklet, then older ones, until you find them.

### How a B-tree works

```
                        [ root:  M ]
                       /            \
            [ D   H ]                  [ R   W ]
           /   |    \                 /   |    \
   [A B C] [E F G] [I J K L]   [N O P Q] [S T U V] [X Y Z]   ← leaf pages (data or pointers)
```

| Feature | Detail |
|---|---|
| **Pages** | Fixed-size blocks (PostgreSQL 8 KB, InnoDB 16 KB). Each page holds many keys |
| **High fan-out** | Each internal page points to **hundreds** of children, so even billions of rows need only **3 or 4 levels** |
| **Read** | Walk from the root to the leaf: **3 or 4 page reads**, and the top levels are almost always **in memory** |
| **Update in place** | Find the page, change it, write it back |
| **Insert into a full page** | **Split** the page into two, and update the parent |
| **Crash safety** | Changes go to the **WAL** first (Concept 2), so half-written pages can be repaired |

Used by: **PostgreSQL, MySQL InnoDB, Oracle, SQL Server**, and most relational databases (also MongoDB's WiredTiger by default).

#### The cost of B-tree writes

- A write touches a page **wherever its key lives**, which means **random I/O** across the disk.
- Changing **one row** rewrites a **whole page** (8 to 16 KB), plus the WAL record. That's **write amplification**.
- Page splits and half-empty pages cause **fragmentation** over time.

On modern SSDs random I/O is far cheaper than on spinning disks, but at **very high write rates**, B-trees still fall behind LSM trees.

### How an LSM tree works

```
WRITE PATH
  1. Append to the WAL (commit log) on disk  ← sequential, for crash safety
  2. Insert into the MEMTABLE (sorted, in memory)
  3. Memtable full → write it out as an SSTABLE (sorted, immutable file)  ← sequential
  4. Background COMPACTION merges SSTables into bigger ones  ← sequential

READ PATH
  memtable → newest SSTable → older SSTables ... (Bloom filters skip most files)

        [ Memtable (RAM) ]
              │ flush
   Level 0:  [SST] [SST] [SST]
              │ compaction
   Level 1:  [ SST ][ SST ][ SST ][ SST ]
              │
   Level 2:  [ SST ][ SST ][ SST ][ SST ][ SST ][ SST ][ SST ][ SST ] ...
```

| Feature | Detail |
|---|---|
| **Writes never update in place** | New versions are appended. Updates and deletes are just **newer entries** (a delete writes a **tombstone**) |
| **Sequential I/O** | WAL appends, memtable flushes and compaction all write **large sequential** chunks |
| **Immutable files** | SSTables are never modified, only merged into new ones and deleted |
| **Reads may check several places** | Memtable plus one or more SSTables. **Bloom filters** and **indexes** make this cheap (Concept 3) |

Used by: **Cassandra, ScyllaDB, HBase, RocksDB, LevelDB**, Google **Bigtable**, and storage layers of **CockroachDB, TiDB, YugabyteDB** (via RocksDB or Pebble). Also Kafka's log is append-only in a similar spirit.

### The trade-off

|   | B-tree | LSM tree |
|---|---|---|
| **Writes** | Slower: random page updates, page splits | **Faster**: sequential appends, batched flushes |
| **Reads (point lookups)** | **Fast and predictable**: one path, 3 to 4 pages | Can check **several** files. Fast with Bloom filters and caching, but less predictable |
| **Range scans** | **Very good**: leaves are in key order | Good, but must **merge** results from several SSTables |
| **Write amplification** | Rewrites whole pages | Data is rewritten **several times** by compaction |
| **Read amplification** | Low | Higher (several files per read) |
| **Space amplification** | Some fragmentation | Old versions and tombstones take space **until compaction** |
| **Latency spikes** | Fairly steady | **Compaction** can cause spikes if it falls behind |
| **Transactions, secondary indexes** | Mature and natural | Harder. Often more limited |
| **Best for** | **Read-heavy**, transactional, complex queries | **Write-heavy**: logs, events, time series, IoT, messaging |

**The one-sentence version:** B-trees **pay at write time** to keep data perfectly organised for reads; LSM trees **write fast now and tidy up later** (compaction), paying a little at read time.

#### RUM conjecture, in a sentence

Storage structures balance three costs: **Read**, **Update** (write) and **Memory/space**. You can optimise for two, but not all three at once. B-trees favour reads; LSM trees favour writes.

### Practice: why Cassandra is fast at writes and Postgres is strong at reads

#### Why Cassandra is fast at writes

| Reason | Detail |
|---|---|
| **LSM tree storage** | A write is: append to the **commit log** (sequential) + insert into the **memtable** (memory). That's it. No reading or rewriting existing pages |
| **No read before write** | An update doesn't need to find the old row first. It just writes a **newer version** |
| **Sequential I/O everywhere** | Memtable flushes and compaction write large sequential files |
| **Leaderless, any replica accepts writes** | Writes go to the replicas that own the key, with tunable consistency (`ONE`, `QUORUM`). No single primary bottleneck (Day 10) |
| **Partitioned by key** | Writes spread across many nodes (consistent hashing, Day 5), so throughput grows by adding nodes |

#### Why Postgres is strong at reads

| Reason | Detail |
|---|---|
| **B-tree indexes** | A lookup walks a short, predictable path. Upper levels stay in memory |
| **Data in one place** | No need to merge several files to answer a point query |
| **Rich query planner** | Joins, aggregations, complex filters, multiple index types (B-tree, GIN, GiST, BRIN) |
| **Secondary indexes** | Any column can be indexed efficiently, unlike Cassandra, which is designed around the **partition key** |
| **Buffer cache** | Hot pages stay in shared buffers and the OS page cache |
| **Strong consistency** | Reads see committed data from a single primary, no read repair or quorum needed |

#### How to say it in an interview

> "Cassandra uses an LSM tree: a write is an append to the commit log plus an insert into an in-memory memtable, flushed later as an immutable sorted file, so writes are sequential and never read or rewrite old data. It's also leaderless and partitioned, so any replica can take writes and throughput scales with nodes. The cost is on the read side: a read may check the memtable and several SSTables, which Bloom filters and compaction keep manageable, and you can only query efficiently by partition key. Postgres uses B-trees: data and indexes are kept sorted in place, so a lookup is three or four page reads, mostly from memory, and range scans, joins and secondary indexes work naturally. The cost is that writes update pages in place, which means random I/O and write amplification."

**A caveat worth adding:** Postgres can still handle **lots of writes** on modern SSDs, and Cassandra reads can be **very fast** for lookups by partition key. The difference shows at the extremes: **huge write volumes** (Cassandra) and **flexible, complex queries** (Postgres).

### Before/after: how an answer sounds

**Before**

> "Cassandra is a NoSQL database, so it's faster."

The interviewer will ask, "Faster at what, and why?"

**After**

> "For the sensor data, about 200,000 writes a second and mostly reads by device and time range, I'd use Cassandra: its LSM storage turns writes into sequential appends to a commit log and memtable, so write throughput is very high, and partitioning by device ID with time as the clustering key makes the main read a single-partition range scan. For orders and payments, where we need transactions, joins and secondary indexes, Postgres's B-trees give fast, predictable reads and strong consistency, at the cost of in-place page updates on writes."

### Remember this

- **B-tree:** sorted **pages updated in place**, 3 to 4 levels. **Fast, predictable reads** and range scans. Writes are **random I/O** with page splits. PostgreSQL, MySQL InnoDB.
- **LSM tree:** **WAL + memtable → immutable SSTables → compaction**. **Fast sequential writes**. Reads may check several files (Bloom filters help). Cassandra, RocksDB, HBase.
- B-trees pay **at write time**. LSM trees **write now, tidy later**.
- Three amplifications: **write, read, space**. Each structure trades them differently.
- Cassandra = fast writes (**LSM, no read-before-write, leaderless, partitioned**). Postgres = strong reads (**B-tree indexes, planner, secondary indexes, one copy of the truth**).

### Quick self-check

A team stores billions of click events per day in PostgreSQL. Inserts are slowing down, and index maintenance is heavy. Reads are mostly "all clicks for this campaign in the last hour." What storage engine would suit better, and what do they give up?

*(Answer: An **LSM-based** store such as **Cassandra/ScyllaDB** (or a time-series or columnar store): writes become **sequential appends** to a commit log and memtable, with no in-place B-tree page updates, so ingest scales much better, and partitioning by **campaign ID + time bucket** makes the main read a single-partition range scan. They give up **flexible queries** (joins, ad hoc filters, secondary indexes), **multi-row transactions**, and get **less predictable read latency** (compaction, several SSTables per read). Ad hoc analysis could move to a columnar warehouse fed from the same events.)*

## Concept 2: WAL, Memtable, SSTables and Compaction

### The idea in one line

Four parts make an LSM tree work. The **write-ahead log (WAL)** makes writes **durable** with a cheap sequential append. The **memtable** keeps recent writes **sorted in memory**. When it fills, it's written out as an **SSTable**, an immutable sorted file. **Compaction** merges SSTables in the background, dropping old versions and deleted data. Together, they turn **random writes into sequential ones**: today's "done when."

### Simple example: a busy restaurant's orders

- A waiter writes every order on a **carbon-copy pad** in the order it arrives. If the kitchen's screen crashes, the pad still has everything (the **WAL**).
- The kitchen screen shows current orders **sorted by table number** (the **memtable**).
- At the end of each hour, the screen's list is **printed and filed** as a sheet, sorted by table, and never changed again (an **SSTable**).
- At the end of the day, the manager **merges** the hourly sheets into one, keeping only each table's **final** bill and crossing out cancelled orders (**compaction**).

Writing on the pad and the screen is fast. The tidying happens in big batches, later.

### The write-ahead log (WAL)

| Question | Answer |
|---|---|
| **What is it?** | An **append-only file** where every change is recorded **before** it's applied elsewhere |
| **Why?** | **Durability**: if the process crashes, the WAL is **replayed** on restart to rebuild what was in memory |
| **Why is it fast?** | Appending to the end of a file is **sequential I/O**, the fastest thing a disk can do |
| **Who uses it?** | **Both** LSM trees (Cassandra calls it the **commit log**) and B-tree databases (PostgreSQL's **WAL**, InnoDB's **redo log**) |
| **Fsync** | To survive a power cut, the WAL must be **flushed to disk** (`fsync`). Databases often **group commits** to fsync many writes at once |
| **Other uses** | **Replication** (Postgres streams WAL to replicas), **CDC** (Debezium reads the WAL, Day 9), point-in-time recovery |

The WAL is trimmed once its contents are safely in SSTables (LSM) or data pages (B-tree, after a **checkpoint**).

### The memtable

| Feature | Detail |
|---|---|
| **In-memory, sorted** structure | Usually a **skip list** or balanced tree, so keys stay in order |
| **Every write goes here** (after the WAL) | Updates simply replace the key's entry in the memtable |
| **Reads check it first** | It has the newest data |
| **When full** (for example 64 to 256 MB) | It's **frozen** (made read-only), a new empty memtable takes writes, and the frozen one is **flushed** to disk as an SSTable |

### SSTables (Sorted String Tables)

```
SSTable file:
  [ data blocks: key1→value, key2→value, ... sorted by key ]
  [ index: first key of each block → offset ]
  [ Bloom filter: "might this file contain key X?" ]
  [ metadata: min/max key, timestamps, stats ]
```

| Property | Why it matters |
|---|---|
| **Sorted by key** | Fast lookups with the index (binary search), efficient merging |
| **Immutable** | Never modified after writing: easy to cache, copy, back up, and safe to read without locks |
| **Has a sparse index** | Jump straight to the right block instead of scanning the file |
| **Has a Bloom filter** | Skip files that **definitely don't** have the key (Concept 3) |
| **Compressed** in blocks | Saves disk space and I/O (Concept 6) |

#### Updates and deletes in an immutable world

| Operation | What actually happens |
|---|---|
| **Insert** | New entry in the memtable |
| **Update** | **Another** entry for the same key with a **newer timestamp**. The old one still exists in older SSTables |
| **Delete** | A **tombstone**: an entry that says "this key is deleted as of time T" |
| **Read** | Check newest to oldest. The **first** (newest) entry found wins. A tombstone means "not found" |

### Compaction

Without compaction, SSTables would pile up forever, reads would check more and more files, and old versions would waste space.

**What compaction does:**

```
SSTable A (older):  apple=1   banana=2   cherry=3
SSTable B (newer):  apple=5   banana=TOMBSTONE   date=4

Merge (like merge sort, keep newest per key, drop tombstones when safe):
New SSTable:        apple=5   cherry=3   date=4
→ delete A and B
```

| Benefit | Cost |
|---|---|
| **Fewer files** to check on each read | Uses **disk I/O and CPU** in the background |
| **Reclaims space** from old versions and tombstones | **Rewrites data several times** over its life (write amplification) |
| Keeps reads fast | If it **falls behind** heavy writes, reads slow down and disk fills |

#### Compaction strategies

| Strategy | How it works | Good for | Cost |
|---|---|---|---|
| **Size-tiered** (STCS, Cassandra's default) | Merge SSTables of **similar size** into one bigger file | **Write-heavy** workloads | A key may be in many files (slower reads). Needs lots of **temporary free space** (up to 2×) |
| **Leveled** (LCS, RocksDB's default) | Levels of fixed-size files. Each level ~10× bigger. Within a level, files **don't overlap** | **Read-heavy** workloads, updates | **More rewriting** (higher write amplification) |
| **Time-window** (TWCS) | Group SSTables by **time window**, never merge across windows | **Time series with TTL**: whole old files are just **dropped** when they expire | Bad if old data is updated |

**Tombstones need care.** A tombstone must survive until **every replica** has seen it, or deleted data can come back ("**zombie data**"). Cassandra keeps tombstones for `gc_grace_seconds` (default 10 days), so **regular repairs** must run within that time. Lots of tombstones also slow reads.

### The full LSM read path

```
GET key = "user42"
 1. Check the memtable (and any frozen memtables)        → found? return
 2. For each SSTable, newest first:
      Bloom filter says "definitely not here"?            → skip (no disk read)
      Otherwise: index → the right block → read and check → found? return
 3. Not found anywhere (or a tombstone)                   → not found
```

With Bloom filters, a point read usually touches **only one** SSTable on disk, plus caches (block cache, key cache).

### Today's "done when": why an LSM tree turns random writes into sequential ones

**The problem with random writes.** Applications write keys in **any order**: user 9182, then user 17, then user 55030. In a B-tree, each of those lives on a **different page** in a different place on disk, so each write means **seeking to a different spot**, reading the page, changing it, and writing it back.

**What the LSM tree does instead:**

| Step | Kind of I/O | Why |
|---|---|---|
| 1. **Append** the write to the WAL | **Sequential** | The WAL is just the end of a file, whatever the key |
| 2. **Insert** into the memtable | **Memory**, no disk | Sorting happens in RAM, where random access is cheap |
| 3. **Flush** the full memtable as an SSTable | **Sequential**: one large write of an already-sorted file | Thousands of random keys become **one sorted, contiguous file** |
| 4. **Compaction** merges SSTables | **Sequential** reads and writes | Merging sorted files is a streaming merge-sort |

**The key insight:** the LSM tree **never goes back to modify data in place**. It **buffers and sorts in memory**, then writes **big, sorted, sequential chunks**. Disks (spinning disks hugely, SSDs still noticeably) are much faster at sequential writes than at many small random ones, and SSDs also wear less.

**How to say it in an interview:**

> "In a B-tree, each write goes to the page where its key lives, so writes for random keys hit random places on disk. An LSM tree never updates in place: each write is appended to the write-ahead log, which is sequential, and inserted into a sorted in-memory memtable. When the memtable fills, it's written out in one go as a sorted, immutable SSTable, which is one large sequential write, and compaction later merges SSTables with streaming, sequential I/O. So the random order of incoming keys is absorbed in memory, and the disk only ever sees sequential appends and large sequential files. The price is that reads may check several SSTables, which Bloom filters keep cheap, and data is rewritten during compaction."

### Before/after: how an answer sounds

**Before**

> "LSM trees are faster for writes because they use memory."

The interviewer will ask, "What happens if the machine loses power? And what does the disk actually see?"

**After**

> "Each write is first appended to a write-ahead log and fsynced, so it survives a crash, then inserted into a sorted memtable. Full memtables are flushed as immutable SSTables with a sparse index and a Bloom filter, and compaction merges them in the background, keeping the newest version of each key and dropping tombstones after the grace period. All disk writes are sequential. For our time-series data with a 30-day TTL, I'd use time-window compaction, so expired data is dropped as whole files instead of rewritten."

### Remember this

- **WAL:** append-only, **sequential**, written **first**, replayed after a crash. Used by **both** B-tree and LSM databases, and for replication and CDC.
- **Memtable:** sorted, in memory. Flushed as an SSTable when full.
- **SSTable:** **sorted, immutable** file with an **index** and a **Bloom filter**.
- Updates = **newer entries**. Deletes = **tombstones**. Newest wins on read.
- **Compaction** merges SSTables: fewer files, space reclaimed. Strategies: **size-tiered** (writes), **leveled** (reads), **time-window** (TTL time series).
- **Random → sequential:** buffer and sort in **memory**, write only **appends** and **whole sorted files**, never update in place.

### Quick self-check

A Cassandra table stores user sessions, and the app deletes each session when the user logs out. After a few months, reads on this table get slow, and logs show warnings about scanning many tombstones. What's happening, and what would you change?

*(Answer: Every delete writes a **tombstone**, and tombstones are only removed by compaction **after** `gc_grace_seconds` (default 10 days). With heavy deletes, reads have to **scan past many tombstones** to find live data, which slows them down. Changes: instead of explicit deletes, write sessions with a **TTL** so they expire automatically, and use **time-window compaction (TWCS)**, so whole expired SSTables are dropped cheaply; design partitions so reads don't scan across many deleted rows (for example partition by user, not one huge partition); and make sure **repairs** run regularly so `gc_grace_seconds` can safely be reduced. If sessions are short-lived and need fast deletes, **Redis** with TTLs may be a better fit.)*

## Concept 3: Bloom Filters, and Why a "Maybe" Is Still Useful

### The idea in one line

A **Bloom filter** is a tiny, fast structure that answers one question: "**Is this item possibly in the set?**" It can say "**definitely not**" or "**maybe yes**." It never misses an item that's really there (no false negatives), but it sometimes says "maybe" for an item that isn't (**false positives**). That's still very useful, because "definitely not" lets you **skip expensive work** most of the time.

### Simple example: the guest list bouncer

A bouncer has a quick rule of thumb for a private party: the guest list only has people whose names start with certain letters, and he's memorised just those **letters**.

- Someone called "Zara" turns up, and no guest's name starts with Z. **Definitely not** on the list: turned away instantly, no need to check the full list.
- Someone called "Priya" turns up, and some guests' names start with P. **Maybe** on the list: he checks the full guest list (the expensive step).

He never turns away a real guest. He sometimes checks the list for someone who isn't on it. But he saves time on most people.

A Bloom filter is a much smarter version of this, using several **hash functions** instead of first letters.

### How it works

```
A bit array of m bits, all 0 at the start:     [0 0 0 0 0 0 0 0 0 0 0 0]
k hash functions (say k = 3)

ADD "apple":   h1=2, h2=5, h3=9  → set bits 2, 5, 9   [0 0 1 0 0 1 0 0 0 1 0 0]
ADD "banana":  h1=1, h2=5, h3=7  → set bits 1, 5, 7   [0 1 1 0 0 1 0 1 0 1 0 0]

CHECK "cherry": h1=3, h2=5, h3=9 → bit 3 is 0          → DEFINITELY NOT in the set
CHECK "grape":  h1=1, h2=2, h3=7 → bits 1, 2, 7 all 1  → MAYBE (false positive:
                                                          other items set those bits)
```

| Operation | Rule |
|---|---|
| **Add** | Hash the item with **k** functions, set those **k** bits to 1 |
| **Check** | If **any** of the k bits is 0 → **definitely not**. If **all** are 1 → **maybe** |
| **Delete** | **Not supported** in a basic Bloom filter (clearing bits could remove other items). **Counting Bloom filters** or **cuckoo filters** support deletes |

### Why "maybe" is still useful

The trick is **where** you use it: in front of an **expensive** check.

```
Without a Bloom filter:  every lookup → disk read (10 per request if 10 SSTables)
With a Bloom filter:     lookup → filter says "definitely not" for 9 files → 1 disk read
```

| Answer | What you do | Cost |
|---|---|---|
| **"Definitely not"** | **Skip** the expensive step | Almost free: a few hash computations in memory |
| **"Maybe"** | **Do** the expensive step to find out for sure | Same as without a filter |

If the false positive rate is 1%, then **99% of the "not present" lookups are answered from memory**. You only pay for the 1% of false alarms, plus the real hits.

### How big, and how accurate?

| Bits per item | Approx. false positive rate (with the best number of hash functions) |
|---|---|
| 5 | ~10% |
| **10** | **~1%** |
| 15 | ~0.1% |
| 20 | ~0.01% |

**Rule of thumb: about 10 bits per item gives a 1% false positive rate.** A filter for **1 billion** items at 1% needs roughly **1.2 GB**, far smaller than the items themselves.

| Lever | Effect |
|---|---|
| More bits (bigger m) | Fewer false positives, more memory |
| More items than planned | False positives **rise sharply**. Size it for the expected count |
| Number of hash functions (k) | About 0.7 × (bits per item) is optimal: ~7 for 10 bits/item |

### Where Bloom filters are used

| System | What the filter answers |
|---|---|
| **Cassandra, RocksDB, HBase, LevelDB** | "Could this SSTable contain key X?" Skip files on reads (Concept 2). Cassandra's `bloom_filter_fp_chance` is tunable per table |
| **PostgreSQL** | A `bloom` index extension for multi-column equality checks. Also used inside some join algorithms |
| **Web browsers / safe browsing** | "Could this URL be on the malicious list?" Only "maybe" results trigger a server check |
| **Caches and CDNs** | "Have we seen this URL before?" Avoid caching one-hit wonders (Akamai has described this) |
| **URL shortener / registration** (Day 7) | "Could this short code or username already exist?" Avoid a DB hit for clearly new values, or reject random probing |
| **Distributed joins and big data** (Spark, Hive) | Skip partitions or rows that can't match |
| **Bitcoin light clients** | Ask peers only for transactions that might be relevant |
| **Recommendation systems** | "Has this user already seen this article?" Don't show it again |
| **Redis** | The RedisBloom module provides Bloom and cuckoo filters as a data type |

### Bloom filters in Java

```
// Guava
BloomFilter<String> seen = BloomFilter.create(
    Funnels.stringFunnel(StandardCharsets.UTF_8),
    10_000_000,        // expected items
    0.01);             // 1% false positive rate

seen.put("user42");
if (!seen.mightContain(username)) {
    // definitely new: skip the database check
} else {
    // maybe: check the database to be sure
}
```

### Variants worth naming

| Variant | Adds |
|---|---|
| **Counting Bloom filter** | Small counters instead of bits, so items can be **deleted** |
| **Cuckoo filter** | Supports **deletes**, often better space use at low false-positive rates |
| **Scalable Bloom filter** | Grows by adding new filters as items increase |
| **HyperLogLog** (related, different job) | **Counts distinct** items approximately ("how many unique visitors?") in a few KB |
| **Count-Min Sketch** (related) | **Estimates frequencies** ("how often has this key been seen?"), useful for finding hot keys |

These **probabilistic data structures** all trade a little accuracy for a huge saving in memory and time.

### When not to use one

| Situation | Why not |
|---|---|
| You need an **exact** answer every time with no follow-up check | A "maybe" doesn't give you that |
| The set is **small** | Just use a hash set |
| Most lookups are for items that **are** present | Every lookup is a "maybe," so the filter saves nothing |
| Items must be **deleted** often | Use a counting or cuckoo filter, or rebuild periodically |
| The set grows without limit | False positives climb. Rebuild or use a scalable filter |

### Before/after: how an answer sounds

**Before**

> "We'll use a Bloom filter to check if the username exists."

The interviewer will ask, "A Bloom filter can be wrong. What happens when it is?"

**After**

> "Signup checks a Bloom filter of all existing usernames, about 200 million at 10 bits each, roughly 250 MB, with a 1% false positive rate. If it says 'definitely not,' the name is free and we skip the database lookup; if it says 'maybe,' we check the database, which is the source of truth, and the unique constraint still protects us from races. It never misses a taken name, so it's only an optimisation: 99% of checks for new names avoid the database. Because names are rarely deleted, a standard filter works; we rebuild it nightly to stay accurate."

### Remember this

- A **Bloom filter** answers "**definitely not**" or "**maybe**." **No false negatives**, some **false positives**.
- Put it **in front of an expensive check**: "definitely not" skips it, "maybe" does it.
- **~10 bits per item ≈ 1% false positives.** Overfilling makes it much worse.
- Basic filters **can't delete**. Use **counting** or **cuckoo** filters if needed.
- Used in **LSM SSTables**, browsers, CDNs, URL shorteners, big data joins, RedisBloom.
- Related: **HyperLogLog** (count distinct), **Count-Min Sketch** (frequencies).

### Quick self-check

Your Cassandra cluster has a table where most reads are for keys that **don't exist** (checking whether a device has ever been seen). Reads are slow and touch many SSTables. How can Bloom filters help, and what would you tune?

*(Answer: Each SSTable has a Bloom filter; for a missing key, a filter that says "**definitely not**" lets Cassandra **skip that file without a disk read**, so most "not found" reads can be answered from memory. Because this workload is dominated by **negative lookups**, **lower** **`bloom_filter_fp_chance`** for the table (for example from 0.01 to 0.001) so fewer files are read by mistake, at the cost of **more memory** for the filters. Also make sure compaction keeps the **number of SSTables** down (for example **leveled compaction** for this read-heavy table), so even a "maybe" checks fewer files.)*

## Concept 4: Block vs File vs Object Storage

### The idea in one line

There are three ways to store bytes. **Block storage** is a **raw disk** that one machine formats and uses (fast, low-level, for databases and OS disks). **File storage** is a **shared folder** with directories and files that many machines can mount. **Object storage** is a huge, cheap, **key-value store over HTTP** for whole files ("objects"), built for **massive scale and durability**, but you replace objects rather than edit them in place.

### Simple example: storing things in a city

- **Block storage is like renting an empty warehouse unit.** You get a bare space and **organise it however you like**: shelves, labels, layout. It's **yours alone**, close to your office, and very fast to use. But you have to set it up, and only you can easily use it at once.
- **File storage is like a shared office filing room.** Everyone in the company can walk in, open drawers, and find folders by **path** ("Finance / 2025 / Invoices"). Familiar and shared, but it gets crowded and slow when thousands of people use it at once.
- **Object storage is like a national parcel depot.** You hand over a box, get a **tracking number** (the key), and can collect it from anywhere with that number. It holds **billions** of boxes, almost never loses one, and is cheap. But you can't open a box inside the depot and **change one item**: you send a **whole new box**.

### Side by side

|   | Block | File | Object |
|---|---|---|---|
| **What you see** | A raw disk (volume) | Folders and files, a file system | Buckets with objects, addressed by **key** |
| **Access** | Mounted by **one** server (usually), formatted with a file system (ext4, XFS) | Mounted by **many** servers via NFS or SMB | **HTTP API** (PUT, GET, DELETE) from anywhere |
| **Granularity** | Read/write any **block** | Read/write **parts of files** | Read **whole objects** or byte ranges. **Write whole objects** (no in-place edits) |
| **Latency** | **Lowest** (sub-millisecond on SSD) | Low to medium | **Higher** (tens of ms per request) |
| **Scale** | Up to tens of TB per volume | Up to PB, with limits on file counts and metadata | **Practically unlimited** (trillions of objects) |
| **Durability** | Replicated within a zone (snapshots for more) | Replicated, depends on the service | **Very high**: S3 is designed for **11 nines** (99.999999999%) across zones |
| **Cost** | Highest per GB | Medium to high | **Lowest** per GB, with cheaper tiers |
| **Metadata** | None (just blocks) | File names, paths, permissions | **Rich custom metadata** per object |
| **Examples** | **AWS EBS**, Azure Managed Disks, GCP Persistent Disk, SAN | **AWS EFS**, Azure Files, Google Filestore, NFS servers | **AWS S3**, Azure Blob, Google Cloud Storage, MinIO, Ceph |

### When to use each

| Use block for... | Why |
|---|---|
| **Database data files** (PostgreSQL, MySQL, Cassandra, Kafka logs) | Low latency, random reads and writes, the database manages its own layout |
| **VM boot disks** and OS volumes | Needs a real disk |
| Anything that needs **in-place updates** with low latency | Object storage can't do that |

| Use file for... | Why |
|---|---|
| **Shared files** between several servers | Lift-and-shift apps that expect a POSIX file system |
| **Content management, home directories, legacy apps** | They read and write files by path |
| **Machine learning training data** read by many nodes | Shared, file-based access (although object storage is increasingly used) |
| **Kubernetes ReadWriteMany volumes** | Several pods need the same files |

| Use object for... | Why |
|---|---|
| **User uploads**: images, videos, documents | Cheap, durable, unlimited, and served straight to browsers or a CDN |
| **Static website assets** | Served via a **CDN** |
| **Backups, archives, logs** | Cheap, durable, with cold tiers (Concept 7) |
| **Data lakes** (Parquet files read by Spark, Athena, Snowflake) | Scale and low cost |
| **Large files in general** | Better than storing them inside a database |

### A key rule: don't put big files in your database

| Storing a 50 MB video in PostgreSQL | Storing it in S3, with a reference in PostgreSQL |
|---|---|
| Database grows huge, backups slow | Database stays small: just a row with the **object key**, size, type, owner |
| Every read streams bytes through the app and DB | Clients download **directly** from S3 or a CDN |
| Expensive block storage per GB | Cheap object storage per GB |
| Replicas copy all the bytes | S3 handles durability itself |

```
videos table (PostgreSQL)
id      | owner_id | object_key                          | size_bytes  | status
--------+----------+-------------------------------------+-------------+---------
v-1001  | u-42     | uploads/u-42/v-1001/original.mp4    | 2147483648  | READY
```

**Store the metadata in the database, the bytes in object storage.** This is the standard pattern, and Concept 5 builds on it.

### How object storage gets its durability (concept level)

| Technique | Detail |
|---|---|
| **Replication across zones** | Copies kept in several availability zones |
| **Erasure coding** | Split an object into **k data pieces + m parity pieces** (for example 10 + 4). Any 10 of the 14 rebuild it. Far less storage than 3 full copies, with similar or better durability |
| **Checksums** | Every piece is checked on read and in the background. Corrupt pieces are repaired |
| **Background repair** | Lost disks or nodes are detected, and their data is rebuilt elsewhere |

**Erasure coding vs replication:**

|   | 3× replication | Erasure coding (10 + 4) |
|---|---|---|
| Storage overhead | **200%** extra | **40%** extra |
| Survives losing | 2 copies | Any **4** pieces |
| Read cost | Read one copy | Read **10 pieces** and decode (more CPU and requests) |
| Typical use | Hot data, databases | **Object storage, cold data** |

### Consistency of object storage

**Amazon S3 has provided strong read-after-write consistency** for all PUTs and DELETEs since **December 2020**: after a successful write, any read sees the new object, and listings include it. Older material says S3 is "eventually consistent," which is now **out of date** for S3. Other S3-compatible stores may differ, so check.

There's still **no locking** and **no partial update**: two clients writing the same key at once results in **last writer wins**. Use **unique keys** (include an ID or version), or conditional writes where supported.

### Before/after: how an answer sounds

**Before**

> "We'll store user photos in the database as BLOBs."

The interviewer will ask, "How large will the database get, and how do you serve 50,000 image requests a second from it?"

**After**

> "Photos go to object storage, S3, under keys like `photos/{userId}/{photoId}/{size}.jpg`, and the database stores only metadata and the object key. Clients upload directly to S3 with pre-signed URLs and download through a CDN, so image bytes never pass through our app servers or database. S3 gives eleven nines of durability across zones and costs far less per GB than database block storage. The database itself runs on block storage, EBS with provisioned IOPS, because it needs low-latency random I/O. We'd only use shared file storage like EFS if a legacy tool needed a POSIX path."

### Remember this

- **Block:** a raw disk for **one** server. **Lowest latency**, random I/O, in-place updates. Databases, VM disks. (EBS)
- **File:** a **shared file system** (NFS/SMB) for many servers, by path. Shared and legacy apps. (EFS)
- **Object:** **HTTP key-value** for whole objects. **Unlimited scale, 11 nines durability, cheapest**, higher latency, **no in-place edits**. Uploads, media, backups, data lakes. (S3)
- **Bytes in object storage, metadata in the database.** Don't put big files in the DB.
- Object storage uses **replication and erasure coding** (k + m pieces) for durability.
- **S3 is strongly consistent** for reads after writes (since 2020), but has **no locking**: last writer wins.

### Quick self-check

An app runs on 6 servers and saves user-uploaded PDFs to each server's local disk. Users complain that their uploaded file is sometimes "missing." Why, and what storage would you use instead?

*(Answer: Each upload is saved on **the one server** that handled it (local **block** storage). Later requests go to **other** servers via the load balancer, which don't have the file, so it looks missing, and the file is lost if that server dies. Use **object storage (S3)**: upload once (ideally **directly from the client with a pre-signed URL**), store the **object key and metadata** in the database, and serve downloads from S3 or a CDN. Every server can reach it, it scales without limit, and it's highly durable. A shared **file** system (EFS) would also fix the "missing" problem, but object storage is cheaper and better suited to user uploads.)*

## Concept 5: Object Storage in Practice (Buckets, Keys, Pre-signed URLs, Multipart Upload)

### The idea in one line

S3-style object storage organises data into **buckets** holding **objects** addressed by **keys**. To handle large files well, clients upload and download **directly** to storage using short-lived **pre-signed URLs** (so bytes never pass through your servers), and big files are split into **parts** with **multipart upload**, so they can be sent **in parallel** and **resumed** after a failure. Today's practice: a **2 GB video upload**.

### Simple example: sending a large piece of furniture

You're sending a huge wardrobe to a friend.

- You don't carry it through **your own house** first. You give the courier a **collection slip** that says "you may collect one wardrobe from this address, valid today only." That's a **pre-signed URL**: permission to go **directly** to storage, for one action, for a short time.
- The wardrobe doesn't fit in one van, so you **take it apart** into numbered pieces and send them in **several vans at once**. If one van breaks down, you only resend **that piece**, not the whole wardrobe. At the other end, the pieces are **reassembled in order**. That's **multipart upload**.

### Buckets, keys and objects

| Term | Meaning |
|---|---|
| **Bucket** | A top-level container, with its own settings (region, access policy, versioning, lifecycle rules, encryption) |
| **Key** | The object's full name, like `videos/u-42/v-1001/original.mp4`. The `/` is just part of the name: there are **no real folders**, but tools show prefixes as folders |
| **Object** | The bytes plus **metadata** (content type, size, custom tags) and a version ID if versioning is on |
| **ETag** | A checksum-like ID of the object's content |

#### Designing keys

| Practice | Why |
|---|---|
| **Use unique, immutable keys**, like `.../{uploadId}/original.mp4` | Avoid overwrites and last-writer-wins races. Never reuse keys for different content |
| **Prefix by owner or type**: `videos/{userId}/{videoId}/...` | Easy lifecycle rules, permissions and listing per prefix |
| **Don't put sensitive data in keys** | Keys appear in logs and URLs |
| **Spread load across prefixes** if extremely high request rates | S3 scales request rates **per prefix** (thousands of requests per second each). Most apps never need to worry |

#### Durability and protection settings

| Setting | Purpose |
|---|---|
| **Versioning** | Keep old versions on overwrite or delete, so accidents can be undone |
| **Encryption at rest** | Server-side encryption (SSE-S3 or SSE-KMS) |
| **Block public access** | Buckets private by default. Serve publicly only through a CDN or pre-signed URLs |
| **Lifecycle rules** | Move objects to cheaper tiers or delete them after N days (Concept 7) |
| **Cross-region replication** | Copies in another region for disaster recovery |
| **Object Lock** | Write-once, read-many retention for compliance (and ransomware protection) |

### Pre-signed URLs

A **pre-signed URL** is a normal S3 URL with a **signature** that grants **one specific action** (PUT or GET) on **one specific key**, **until it expires**. It's generated by your backend using its credentials, and **anyone holding it** can do that one action, without having AWS credentials themselves.

```
1. Client → API:   "I want to upload profile.jpg (2 MB, image/jpeg)"
2. API checks auth, size, type → creates a DB row (PENDING)
   → generates a pre-signed PUT URL for key photos/u-42/p-77.jpg, valid 10 minutes
3. API → Client:   { uploadUrl: "https://...&X-Amz-Signature=...", photoId: "p-77" }
4. Client → S3:    PUT the bytes directly to uploadUrl
5. S3 → event:     ObjectCreated notification (or client calls "complete") → mark READY
```

```
// AWS SDK for Java v2
PutObjectRequest put = PutObjectRequest.builder()
    .bucket("user-media").key("photos/u-42/p-77.jpg")
    .contentType("image/jpeg").build();

PresignedPutObjectRequest presigned = presigner.presignPutObject(r -> r
    .signatureDuration(Duration.ofMinutes(10))
    .putObjectRequest(put));

String uploadUrl = presigned.url().toString();
```

| Benefit | Why |
|---|---|
| **Bytes skip your servers** | No app servers or bandwidth wasted on streaming large files. Scales with S3, not your fleet |
| **Least privilege** | One action, one key, short expiry |
| **Works for downloads too** | Private files (invoices, paid videos) served with a short-lived GET URL, often via a **CDN with signed URLs or cookies** |

| Risk | Mitigation |
|---|---|
| URL leaked and reused | **Short expiry** (minutes), one key per upload |
| Client uploads something else (huge file, wrong type) | Sign **content type** and use **POST policies** with a **size range** where possible; **validate after upload** (size, type, malware scan) before marking it READY |
| Orphaned uploads that never complete | A **lifecycle rule** to delete objects under `pending/` or unfinished uploads after N days |

### Multipart upload

For large objects (S3 recommends it above **~100 MB**, and requires it above **5 GB** for a single PUT), you split the file into **parts**.

| Rule (S3) | Value |
|---|---|
| Part size | **5 MB to 5 GB** (except the last part) |
| Max parts | **10,000** |
| Max object size | **5 TB** |

```
1. CreateMultipartUpload(key)            → uploadId
2. UploadPart(uploadId, partNumber=1..N) → ETag per part
   (parallel, any order, retry any part)
3. CompleteMultipartUpload(uploadId, [ (1, ETag1), (2, ETag2), ... ])  → one object
   (or AbortMultipartUpload to clean up)
```

| Benefit | Detail |
|---|---|
| **Parallel uploads** | Send several parts at once: faster on good connections |
| **Resume after failure** | Only **failed parts** are re-sent. `ListParts` shows what's already uploaded |
| **Start before the file is complete** | Useful for streaming or recording |
| **Integrity** | Each part has a checksum (ETag, or an explicit checksum like CRC32/SHA-256) |

**Unfinished multipart uploads still cost money** (the uploaded parts are stored). Add a lifecycle rule: "**abort incomplete multipart uploads after 7 days**."

### Practice: design file upload for a 2 GB video

#### Step 1: requirements

| Requirement | Detail |
|---|---|
| Upload videos **up to a few GB** from web and mobile | Mobile networks drop often |
| **Resume** after failures without starting again | Even after the app is closed and reopened |
| Don't route the bytes through our app servers | Cost and scale |
| Validate, scan, and **transcode** after upload | Into streaming formats (HLS/DASH) at several resolutions |
| Show **progress** and final status | Uploading → processing → ready |

#### Step 2: the numbers

| Item | Value |
|---|---|
| File size | 2 GB |
| Part size | **16 MB** (a good balance for mobile: small enough to retry cheaply) |
| Number of parts | 2,048 MB ÷ 16 MB = **128 parts** (well under 10,000) |
| Parallel parts | 4 at a time on mobile, more on desktop |
| On a 20 Mbit/s uplink | 2 GB ≈ 16,000 Mbit ÷ 20 ≈ **~13 to 14 minutes**. Failures **will** happen during that time |

#### Step 3: the flow

```
Client                          Upload API                    S3 (bucket: raw-uploads)
  │ 1. POST /uploads {name, size: 2 GB, type: video/mp4, sha256?}
  │ ─────────────────────────────→│ check auth, quota, type, size
  │                               │ CreateMultipartUpload → uploadId
  │                               │ DB: uploads(id=up-9, key, uploadId, partSize=16MB,
  │                               │             parts=128, status=UPLOADING)
  │ ←──── {uploadSessionId: up-9, partSize, partCount: 128}
  │
  │ 2. POST /uploads/up-9/part-urls {parts: 1..8}
  │ ←──── pre-signed URLs for UploadPart 1..8 (valid ~30 min)
  │
  │ 3. PUT part 1..8 directly ──────────────────────────────────→│ store parts, return ETags
  │    (4 in parallel, retry a failed part with backoff + jitter)
  │    ... repeat 2-3 for the next parts ...
  │
  │ 4. POST /uploads/up-9/complete {parts: [(1, ETag1) ... (128, ETag128)]}
  │ ─────────────────────────────→│ CompleteMultipartUpload
  │                               │ DB: status=UPLOADED  → event VideoUploaded (outbox)
  │ ←──── 202 {videoId: v-1001, status: PROCESSING}
                                        │
                     ┌──────────────────┘
                     ▼
     Processing pipeline (async, Kafka/SQS):
       validate (size, real type) → virus/malware scan → transcode to HLS
       (1080p, 720p, 480p) → thumbnails → write to "media" bucket
       → DB: status=READY → notify user → serve via CDN
```

#### Resume on failure

| Situation | What happens |
|---|---|
| **One part fails** (network blip) | Retry **that part only**, with backoff and jitter. Other parts are unaffected |
| **App closed or phone restarts** | The client stored `uploadSessionId` locally. On reopen it calls `GET /uploads/up-9`, the API calls **`ListParts`** and returns which part numbers are done. The client uploads **only the missing parts** |
| **Pre-signed URLs expired** | Ask the API for **fresh URLs** for the remaining parts |
| **Network switches** (Wi-Fi to mobile) | Same as a failed part: retry |
| **User abandons the upload** | Lifecycle rule **aborts incomplete multipart uploads** after, say, 7 days. A cleanup job marks the DB row ABANDONED |

#### Where the bytes are stored

| Stage | Where | Why |
|---|---|---|
| **While uploading** | S3 multipart parts (invisible until complete) | Durable from the moment each part is acknowledged |
| **Original after upload** | `raw-uploads` bucket, key `raw/{userId}/{uploadId}/original.mp4` | Private. Only the pipeline reads it |
| **Processed renditions** | `media` bucket, `videos/{videoId}/hls/{resolution}/...` | Served to viewers |
| **Delivery** | **CDN** in front of the `media` bucket (signed URLs/cookies if private) | Low latency worldwide, offloads S3 |
| **Metadata** | **Database**: video ID, owner, title, status, keys, duration, sizes | Queries, permissions, listing |
| **Original after N days** | Moved to a **colder tier** (Concept 7), or deleted if not needed | Cost |

#### Other details worth mentioning

| Detail | Why |
|---|---|
| **Idempotent "create upload" and "complete"** | Retries of those calls must not create two uploads or two videos (Day 11) |
| **Checksums** per part and for the whole file | Detect corruption. S3 supports CRC32/CRC32C/SHA-1/SHA-256 checksums on upload |
| **Don't trust the client's content type** | Detect the real type in the pipeline, and scan for malware before processing |
| **Quotas and rate limits** | Per user, to prevent abuse and runaway storage costs |
| **S3 Transfer Acceleration** or regional upload endpoints | Faster for users far from the bucket's region |
| **Resumable protocols** as alternatives | The **tus** open protocol, and Google Cloud Storage **resumable uploads**, solve the same problem |

### Before/after: how an answer sounds

**Before**

> "The client uploads the video to our API, which saves it to S3."

The interviewer will ask, "A 2 GB file streams through your API servers? And what happens when the upload fails at 90%?"

**After**

> "The client asks our API to start an upload; we check quota and type, start an S3 multipart upload, and store an upload session in the database. The file is split into 16 MB parts, 128 for 2 GB, and the client uploads them directly to S3 with short-lived pre-signed URLs, four at a time, retrying failed parts with backoff. If the app is closed, it resumes by asking the API which parts S3 already has, via ListParts, and uploads only the rest. On completion, the API completes the multipart upload and publishes an event; an async pipeline validates, scans and transcodes to HLS into a media bucket served through a CDN, and the database holds only metadata and keys. A lifecycle rule aborts multipart uploads abandoned for over seven days."

### Remember this

- **Buckets** hold **objects** addressed by **keys** (no real folders). Use **unique, immutable keys**.
- Protect buckets: **private by default, encryption, versioning, lifecycle rules, replication**.
- **Pre-signed URLs:** one action, one key, short expiry. **Bytes go directly** between client and storage.
- **Multipart upload:** parts of 5 MB to 5 GB, up to 10,000 parts. **Parallel**, **resumable** with `ListParts`, then **Complete**. Abort unfinished ones with a **lifecycle rule**.
- **2 GB video:** session in DB → multipart (16 MB × 128 parts) via pre-signed URLs → resume missing parts → complete → **async validate, scan, transcode** → media bucket + **CDN**. Metadata in the DB.

### Quick self-check

Users report that uploads of large videos from mobile often fail near the end and have to start again from zero. The current design uploads the whole file in one PUT through a pre-signed URL. What would you change?

*(Answer: A single PUT for a multi-GB file means **any** network drop loses **all** progress. Switch to **multipart upload**: split the file into parts (for example 8 to 16 MB on mobile), upload each with its own **pre-signed URL**, in parallel, and **retry only failed parts**. Store the upload session ID on the device, and on resume call the API, which uses **ListParts** to report which parts are done, so the client uploads **only the missing ones**, with fresh URLs if the old ones expired. Finish with **CompleteMultipartUpload**, and add a lifecycle rule to **abort abandoned uploads**.)*

## Concept 6: Compression, Serialization Formats (JSON vs Avro vs Protobuf), and Schema Evolution

### The idea in one line

**Serialization** turns objects in memory into **bytes** to store or send, and the format you choose affects **size, speed, readability and how safely the data can change over time**. **JSON** is readable and flexible but large and slow. **Avro** and **Protobuf** are compact **binary** formats with **schemas**, and they define clear rules for **adding and removing fields** without breaking old readers. **Compression** then shrinks the bytes further, trading CPU for space and bandwidth.

### Simple example: sending a form by post

- **JSON is like a handwritten letter** that says "Name: Priya. City: Pune. Age: 34." Anyone can read it, but it repeats the labels **every time**, and it's long.
- **Protobuf or Avro is like a numbered form** both sides already have a copy of: "1: Priya. 2: Pune. 3: 34." It's **much shorter**, because the labels live in the **shared form** (the **schema**). But you need the form to understand it.
- **Changing the form safely:** you can add a **new box 4** ("Email, optional"), and people with the old form simply ignore it. But if you **reuse box 2** for "Country" instead of "City," old readers get **wrong answers**. That's schema evolution.
- **Compression is like vacuum-packing** the envelope: smaller to post, but it takes a moment to pack and unpack.

### The common formats

|   | JSON | Avro | Protocol Buffers (Protobuf) |
|---|---|---|---|
| Encoding | **Text** | **Binary** | **Binary** |
| Human-readable | **Yes** | No | No |
| Schema | Optional (JSON Schema) | **Required**. Written in JSON. Field **names** matter | **Required**. `.proto` files. Field **numbers** matter |
| Field labels in each message | **Yes** (names repeated every time) | **No** (writer's schema needed to read) | **No**, just small **field numbers** |
| Size (typical) | Largest | **Smallest** | Very small |
| Speed | Slowest to parse | Fast | **Very fast** |
| Code generation | Not needed | Optional (generic records work) | **Typical** (generated classes) |
| Typical use | **Public REST APIs**, configs, logs, browsers | **Kafka** events with a **schema registry**, Hadoop/data lakes | **gRPC**, internal service APIs, mobile |

**Others worth naming:** **Thrift** (similar to Protobuf, from Facebook), **MessagePack** (binary JSON, no schema), **CBOR**. For **analytics files**: **Parquet** and **ORC** (columnar, Concept 7), and **Avro** for row-based files.

#### Size, roughly

The same order event:

| Format | Approx. size |
|---|---|
| JSON (pretty-printed) | ~420 bytes |
| JSON (minified) | ~300 bytes |
| Protobuf | ~90 bytes |
| Avro (schema stored separately, e.g. in a registry) | ~80 bytes |

Binary formats are often **3 to 5 times smaller** and **several times faster** to encode and decode than JSON. At millions of messages per second, that's a real saving in network, storage and CPU.

### Protobuf in practice

```
syntax = "proto3";
message OrderPlaced {
  string order_id    = 1;
  string customer_id = 2;
  int64  total_pence = 3;
  string currency    = 4;
  repeated OrderLine lines = 5;
  // field 6 was "coupon_code" (removed); never reuse its number
  reserved 6;
  reserved "coupon_code";
  string channel     = 7;   // new field: old readers ignore it
}
```

```
byte[] bytes = event.toByteArray();                 // serialise
OrderPlaced back = OrderPlaced.parseFrom(bytes);    // deserialise
```

**The golden rule:** the **field number** is what goes on the wire, so **never change or reuse a field number**. Names can be renamed (the bytes don't change), numbers can't.

### Avro in practice

```
{
  "type": "record", "name": "OrderPlaced", "namespace": "shop.orders",
  "fields": [
    { "name": "orderId",    "type": "string" },
    { "name": "customerId", "type": "string" },
    { "name": "totalPence", "type": "long" },
    { "name": "channel",    "type": ["null", "string"], "default": null }
  ]
}
```

Avro data **doesn't include field names or numbers**. A reader needs the **writer's schema** to decode it, then **resolves** it against its own (reader's) schema, matching fields **by name**. In Kafka, each message carries a small **schema ID**, and consumers fetch the schema from a **schema registry** (Confluent, Apicurio, AWS Glue).

### Schema evolution

Data lives longer than code. Old producers, new consumers, old files and new readers must all work together.

| Compatibility type | Meaning | Lets you |
|---|---|---|
| **Backward** | **New readers** can read **old data** | Upgrade **consumers first** |
| **Forward** | **Old readers** can read **new data** | Upgrade **producers first** |
| **Full** | Both | Upgrade in any order |

Schema registries **check** every new schema version against the rule you choose, and **reject** incompatible changes.

#### Safe and unsafe changes

| Change | JSON (no schema) | Protobuf | Avro |
|---|---|---|---|
| **Add an optional field** | Usually safe if readers ignore unknown fields | **Safe** (new number) | **Safe** if it has a **default** |
| **Remove a field** | Breaks readers that need it | **Safe** if you **reserve** its number and readers don't require it | Safe if the field **had a default** |
| **Rename a field** | **Breaks** readers | Safe on the wire (numbers unchanged), but breaks JSON mapping and code | **Breaks**, unless you add an **alias** |
| **Change a field's type** | Risky | Only between **compatible** types (e.g. int32 → int64) | Only allowed **promotions** (int → long, float → double) |
| **Reuse an old field number/name for new meaning** | Silent wrong data | **Never**: silent corruption | **Never** |
| **Make an optional field required** | Breaks old data | Avoid (proto3 has no required) | Breaks old data without the field |

**Rules of thumb (from Day 9, made concrete):**

- **Add, don't change.** New optional fields with defaults.
- **Never reuse** field numbers or names. Reserve them.
- **Don't rename or retype** in place. Add a new field, migrate, then retire the old one.
- For a truly **breaking** change, publish a **new version** (`OrderPlacedV2`, or a new topic) and run both for a while.
- **Readers must ignore unknown fields** (Jackson: `FAIL_ON_UNKNOWN_PROPERTIES = false`).

### Compression

| Algorithm | Speed | Ratio | Typical use |
|---|---|---|---|
| **gzip / deflate** | Medium | Good | HTTP responses, files, general use |
| **Snappy** | **Very fast** | Moderate | Cassandra, Kafka, Parquet. Low CPU cost |
| **LZ4** | **Very fast** | Moderate | Kafka, RocksDB, real-time systems |
| **Zstandard (zstd)** | Fast | **Very good**, tunable levels | Kafka, RocksDB, Parquet, modern default for many systems |
| **Brotli** | Slower to compress | Very good for text | HTTP for web assets (browsers support it) |

| Where compression helps | Example |
|---|---|
| **Network** | HTTP `Content-Encoding: gzip` or `br`. Kafka producer `compression.type=zstd` (compresses whole **batches**, which works much better than single messages) |
| **Storage** | SSTables and Parquet files compressed **per block**. Logs in object storage |
| **Cost** | Less storage and less cross-zone/egress traffic |

| Trade-off | Detail |
|---|---|
| **CPU vs size** | Higher levels compress more but use more CPU. Pick fast codecs (LZ4, Snappy) for hot paths, stronger ones (zstd high, gzip) for archives |
| **Already-compressed data** | JPEG, MP4, ZIP won't shrink further. Don't waste CPU on them |
| **Compress in blocks** | So you can read part of a file without decompressing all of it (SSTables, Parquet) |
| **Columnar + compression** | Columns of similar values compress extremely well (Concept 7's analytics storage) |

### Choosing a format: a quick guide

| Situation | Choose |
|---|---|
| **Public REST API**, browser clients, debugging ease | **JSON** (with gzip/brotli) |
| **Internal service-to-service** calls | **Protobuf** with **gRPC** |
| **Kafka events** shared across teams | **Avro** or **Protobuf** + **schema registry** with compatibility checks |
| **Data lake / analytics files** | **Parquet** (columnar) with **zstd or Snappy** |
| **Config files** | YAML or JSON |
| **Logs** | JSON lines (structured), compressed when archived |

### Before/after: how an answer sounds

**Before**

> "We'll send events as JSON."

The interviewer will ask, "At 200,000 events a second, what does that cost, and how will you change the event format without breaking ten consumers?"

**After**

> "Events on Kafka use Avro with a schema registry set to backward-compatible, so a producer can't register a schema that breaks existing consumers. Messages carry a schema ID rather than repeated field names, so they're a few times smaller than JSON, and the producer compresses batches with zstd, cutting network and storage further. Changes follow add-don't-change: new optional fields with defaults, never reusing names, and a new event version for breaking changes. Internal service calls use Protobuf over gRPC, with reserved field numbers for removed fields. The public API stays JSON with gzip, because external clients and browsers expect it."

### Remember this

- **JSON:** readable, flexible, **large and slow**. Public APIs, configs, logs.
- **Protobuf:** binary, **field numbers** on the wire, very fast, generated code. **gRPC** and internal APIs.
- **Avro:** binary, **writer's schema needed**, fields matched by **name**, **defaults** essential. **Kafka + schema registry**, data lakes.
- **Compatibility:** **backward** (new readers, old data), **forward** (old readers, new data), **full**. Let a **registry enforce** it.
- **Add, don't change. Never reuse** numbers or names. **Readers ignore unknown fields.** New version for breaking changes.
- **Compression:** **LZ4/Snappy** for speed, **zstd** for balance, **gzip/brotli** for HTTP. Compress **batches and blocks**, not already-compressed media.

### Quick self-check

A team renames the Protobuf field `customer_id = 2` to `user_id = 2`, and separately reuses field number 6 (previously a removed `coupon_code` string) for a new `loyalty_points` integer. Which change is safe, and which is dangerous?

*(Answer: The **rename** is **safe on the wire**: Protobuf encodes the **number** (2), not the name, so old and new binaries still agree (it may still break **JSON mappings** and code that uses the old name, so update those). **Reusing number 6 is dangerous**: old producers or stored messages may still contain field 6 as a **string**, and new readers would try to read it as an **integer** (or old readers would misread new data), causing **parse errors or silent wrong values**. Field 6 should have been marked **`reserved 6;`** and the new field given a **new number**.)*

## Concept 7: Hot, Warm, and Cold Storage Tiers

### The idea in one line

Most data is used **a lot when it's new** and **rarely when it's old**. **Storage tiering** keeps **hot** data on fast, expensive storage, moves **warm** data to cheaper, slower storage, and puts **cold** data in very cheap archive storage that may take **minutes or hours** to retrieve. Done well, it cuts storage costs dramatically without users noticing.

### Simple example: your clothes through the year

- **Hot:** this week's clothes are in the **wardrobe** in your bedroom. Grab them instantly.
- **Warm:** last season's clothes are in a **box under the bed**. A minute to get them out.
- **Cold:** old things you're keeping "just in case" are in the **loft** or a **storage unit across town**. It takes an afternoon to fetch them, but storage is cheap and they're safe.

You wouldn't keep everything in the bedroom (no space) or everything in the storage unit (too slow for daily use). You move things as they **age**.

### The tiers

| Tier | Access pattern | Latency | Cost per GB | Typical storage |
|---|---|---|---|---|
| **Hot** | Read and written constantly | **Microseconds to milliseconds** | **Highest** | RAM (Redis), local NVMe SSD, block storage (EBS gp3/io2), primary database |
| **Warm** | Read occasionally (days to weeks old) | Milliseconds to tens of ms | Medium | Cheaper disks (HDD-backed volumes), **S3 Standard**, read replicas, a warm search tier |
| **Cool / infrequent** | Read rarely (monthly) | Milliseconds, but **retrieval fees** | Low | **S3 Standard-IA**, One Zone-IA, Azure Cool, GCS Nearline/Coldline |
| **Cold / archive** | Almost never read (compliance, legal, backups) | **Minutes to hours** to restore (some classes: milliseconds) | **Lowest** | **S3 Glacier** (Instant, Flexible, Deep Archive), Azure Archive, GCS Archive, tape |

**Rough idea of the cost spread:** cold archive storage can cost **well over 10 times less per GB** than standard object storage, which in turn is several times cheaper than SSD block storage. Exact prices change, so quote **ratios**, not numbers, in interviews.

#### The catch with cold tiers

| Cost | Detail |
|---|---|
| **Retrieval fees** | Reading data from IA and archive tiers is charged per GB |
| **Restore time** | Glacier Flexible Retrieval takes minutes to hours; Deep Archive up to ~12 hours or more |
| **Minimum storage duration** | Deleting early is still charged (for example 30, 90 or 180 days, depending on class) |
| **Minimum object size charges** | Many tiny objects can cost more than expected in IA tiers |

So **cold is cheap to keep, expensive and slow to read**. Only put data there that you **really** expect not to need.

### How data moves between tiers

| Method | How it works | Example |
|---|---|---|
| **Lifecycle rules (age-based)** | "Move objects to IA after 30 days, Glacier after 180, delete after 7 years" | S3 Lifecycle, GCS Object Lifecycle, Azure Blob lifecycle |
| **Automatic tiering (access-based)** | The storage service watches access and moves each object itself | **S3 Intelligent-Tiering**: good when access patterns are **unknown** |
| **Application-managed** | The app moves data between systems | Orders older than 2 years moved from PostgreSQL to a data warehouse or Parquet files on S3 |
| **Database-native tiering** | The database places old partitions on cheaper storage | Elasticsearch/OpenSearch **hot-warm-cold** index lifecycle (ILM), Kafka **tiered storage** (old segments to S3), TimescaleDB tiering |
| **Partition by time** | Each day or month is a separate partition, so old ones can be moved or dropped as a whole | PostgreSQL partitioned tables, Cassandra TWCS (Concept 2) |

```
S3 lifecycle rule (example):
  prefix: logs/
    after 30 days  → Standard-IA
    after 90 days  → Glacier Flexible Retrieval
    after 7 years  → delete
  incomplete multipart uploads → abort after 7 days
```

### Real examples of tiering

| System | Hot | Warm | Cold |
|---|---|---|---|
| **Video platform** | New and popular videos on **CDN edges** and S3 Standard | Older videos in S3 Standard-IA | **Originals** of old uploads in Glacier (renditions kept warm) |
| **Logs and observability** | Last 7 days in Elasticsearch/OpenSearch on SSD | 30 days on cheaper nodes or searchable snapshots | 1 year+ as compressed files in S3/Glacier |
| **Kafka** | Recent segments on broker disks | **Tiered storage**: older segments in object storage, still readable |   |
| **E-commerce orders** | Last 90 days in PostgreSQL primary (customer-facing) | Older orders in a read replica or archive table | Many years in a **data warehouse / Parquet on S3** for reporting and legal retention |
| **Metrics** | Full resolution for 2 weeks | **Downsampled** (1-minute → 1-hour) for months | Daily summaries for years |
| **Backups** | Latest snapshots in standard storage | Weekly in IA | Monthly/yearly in Deep Archive |

**Downsampling** and **summarising** are tiering too: keep **less detail** for older data.

### Columnar storage for warm and cold analytics

Old data is mostly read for **analytics** ("revenue per month for 3 years"), which suits **columnar** formats:

| Row-oriented (PostgreSQL, Avro files) | Column-oriented (Parquet, ORC, warehouses) |
|---|---|
| Stores all fields of a row together | Stores each **column** together |
| Best for "get this whole order" | Best for "sum `total` over 100 million orders" (reads only the needed columns) |
| Compresses moderately | Compresses **very well** (similar values together) |

So a common pattern: **hot rows in the OLTP database**, **older data as compressed Parquet in object storage**, queried by **Athena, Spark, BigQuery or Snowflake**.

### Designing tiering: questions to ask

| Question | Why |
|---|---|
| **How is the data accessed as it ages?** | Find the natural "hot window" (7 days? 90 days?) |
| **How fast must old data be available?** | Seconds (Instant Retrieval / warm), or is hours fine (Deep Archive)? |
| **How long must it be kept?** | Legal and compliance rules (for example financial records for 7 years) |
| **When can it be deleted?** | **Deleting** is the cheapest tier of all. Also required by privacy laws (GDPR's storage limitation, right to erasure) |
| **Can old data be summarised or downsampled?** | Less data to keep |
| **What does a restore cost?** | Retrieval fees and time, especially for a large incident or audit |

### Before/after: how an answer sounds

**Before**

> "We'll keep all the videos and logs in S3."

The interviewer will ask, "All in the same storage class, forever? What does that cost after five years?"

**After**

> "Access drops sharply with age, so I'd tier it. For videos, renditions of popular content sit behind the CDN and in S3 Standard; after 60 days without views, lifecycle rules move them to Standard-IA, and the original uploads go to Glacier after 30 days because we only need them to re-transcode. For logs, 7 days are searchable in OpenSearch on SSD, 30 days on warm nodes, then compressed files go to S3 and Glacier for a year before deletion. For objects with unpredictable access, Intelligent-Tiering avoids guessing. I'd remember retrieval fees and minimum storage durations, so we only archive what we really expect not to read, and delete whatever we're no longer required to keep."

### Remember this

- Data is **hot when new**, rarely read when old. **Tier** it: **hot → warm → cool → cold/archive**.
- Hot: **RAM, SSD, primary DB**. Warm: **S3 Standard, cheaper disks, replicas**. Cool: **Standard-IA**. Cold: **Glacier, Archive**.
- Cold is **cheap to store, slow and costly to read**: retrieval fees, restore time, minimum durations.
- Move data with **lifecycle rules**, **Intelligent-Tiering**, **app-managed archiving**, **database tiering** (Elasticsearch ILM, Kafka tiered storage), and **time partitions**.
- **Downsample** and summarise old data. Use **columnar formats** (Parquet) for old analytical data.
- **Delete** when allowed: the cheapest tier, and often a legal requirement.

### Quick self-check

A company stores 5 PB of application logs in S3 Standard and keeps them forever. Engineers search only the last 14 days, and compliance needs 1 year of retention. What would you change?

*(Answer: Tier and delete by age. Keep the **last 14 days** searchable in a **hot** store (OpenSearch on SSD, or S3 Standard with a query engine). Move logs older than 14 to 30 days to **Standard-IA** (still readable quickly), then to **Glacier** (Flexible or Instant Retrieval) up to **1 year**, and **delete** after 1 year using **S3 lifecycle rules**, since compliance doesn't require more. **Compress** logs (zstd/gzip) and consider **Parquet** for structured logs to make occasional queries cheaper. This cuts most of the 5 PB's cost; mention **retrieval fees** in case an investigation needs old logs.)*

## Day 15 Wrap-up

### Day 15 is complete

You've covered all 7 concepts:

1. B-tree vs LSM tree (pages in place vs append and merge, read/write trade-offs, Cassandra vs Postgres)
2. WAL, memtable, SSTables and compaction (durability, tombstones, compaction strategies, random to sequential writes)
3. Bloom filters (definitely not vs maybe, sizing, where they're used, related sketches)
4. Block vs file vs object storage (what each is, when to use each, erasure coding, bytes in object storage)
5. Object storage in practice (buckets and keys, pre-signed URLs, multipart upload, the 2 GB video upload)
6. Serialization and compression (JSON vs Avro vs Protobuf, compatibility rules, safe schema changes, codecs)
7. Hot, warm and cold tiers (storage classes, lifecycle rules, tiering in real systems, columnar formats, deletion)

### Practice for the rest of today (about 45 minutes)

- **Explain why Cassandra is fast at writes and Postgres is strong at reads.** Without looking at Concept 1, cover:
    - What a write does in each (commit log + memtable vs B-tree page update)
    - What a read does in each (memtable + SSTables + Bloom filters vs a 3-to-4-level B-tree walk)
    - One situation where you'd pick each, and what you give up
- **Design file upload for a 2 GB video.** Without looking at Concept 5, write:
    - The API calls and the order they happen in
    - Part size and number of parts, and why
    - How the client **resumes** after a failure, and after the app is closed
    - **Where the bytes are stored** at each stage, and where the metadata lives
    - What happens after the upload completes (validation, scanning, transcoding, CDN)
- **Explain, in under a minute, why an LSM tree turns random writes into sequential ones.** Say it out loud.
- Write your one-page notes, one line per concept.

### You're done with Day 15 when

You can explain why an LSM tree turns random writes into sequential ones.
