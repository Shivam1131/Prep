# System Design Study Notes

**Day 29: Case Study, File Storage and Job Scheduler**

## Syllabus for Day 29: Case Study, File Storage (Drive/Dropbox) and Job Scheduler

Today has two case studies that look different but share a theme: **keeping things in sync reliably over time**. A **file storage and sync service** (like Google Drive or Dropbox) keeps the same files consistent across a user's laptop, phone and the cloud, even when they edit offline. A **distributed job scheduler** runs millions of one-time and recurring jobs **at the right time, once** (or safely more than once), even when workers crash. Both lean on Day 15 (object storage, chunking, hashing), Day 11 (idempotency) and Day 20 (atomic claims, `SKIP LOCKED`).

Week 4 rhythm:

- **15 min:** read the problem and write down requirements and numbers.
- **45 min:** design it on your own, on paper, with no references.
- **30 min:** compare with a reference solution (Alex Xu, Hello Interview, or ByteByteGo) and note what you missed.
- **30 min:** write a one-page summary with the key trade-offs.

### Focus

- File storage: chunking, deduplication, sync across devices, conflict handling, metadata vs blob storage, sharing and permissions, versioning
- Job scheduler: one-time vs recurring jobs, delayed execution, storing and polling jobs efficiently, avoiding double execution, retries, worker failure, scaling to millions of jobs

### You're done when

You can explain at-least-once vs at-most-once execution for jobs, and how you'd make jobs safe to run twice (the key trade-off).

## Concept 1 (Part 1 of 2): File Storage, Requirements, Chunking, Deduplication, and Metadata vs Blob Storage

### The idea in one line

A file storage service splits every file into **chunks**, identifies each chunk by its **content hash**, stores chunks once in **object storage** (blob store), and keeps a separate **metadata database** that says which chunks make up which version of which file, in which folder, shared with whom. That split makes uploads **resumable**, edits **cheap** (only changed chunks move), and storage **deduplicated**.

### Simple example: a library of photocopied pages

Imagine a library that stores documents **page by page**.

- Each page gets a **fingerprint** (a code computed from its exact content). If two documents contain an identical page, the library keeps **one copy** of that page (deduplication).
- A **catalogue card** for each document lists its pages in order: "Report v3 = pages #a91, #c27, #f03" (metadata).
- When someone edits page 2 of a 300-page report, only the **new page 2** is stored, and a **new catalogue card** (version 4) points to the 299 old pages plus the new one (versioning, efficient sync).
- The shelves of pages (blob storage) and the card catalogue (metadata) live in **different rooms**, built for different jobs.

### Step 1: Clarify requirements

| Question | Why it matters |
|---|---|
| "**Upload, download, sync** across devices? Desktop clients that watch folders?" | Sync engine on clients |
| "Max **file size**? Typical sizes?" | Chunking strategy |
| "**Sharing**: links, users, groups? Edit vs view?" | Permissions model |
| "**Versioning** and how long to keep old versions?" | Storage growth |
| "**Offline** editing? Conflict handling?" | Sync and conflict rules |
| "**Real-time co-editing** (like Google Docs)?" | A different problem (operational transforms/CRDTs); usually out of scope |
| "Scale: users, storage per user, files per user?" | Sizing |

**Requirements to state:**

| Functional | Non-functional |
|---|---|
| **Upload/download** files of any size (up to e.g. 50 GB), resumable | **Durable**: never lose a file (11 nines in the blob store) |
| **Sync** a folder across a user's devices automatically | **Consistent metadata**: a file's version history and folder tree must be correct |
| **Versions**: restore previous versions (e.g. 30 days or N versions) | **Efficient**: minimal bandwidth (only changed chunks), deduplication |
| **Share** files/folders with users or by link (view/edit) | **Low latency** for metadata operations; high throughput for transfers |
| **Offline** edits, with **conflict** detection | **Scales** to hundreds of millions of users, exabytes of data |
| Notifications of changes to other devices | **Secure**: encryption in transit and at rest, access control |

**Out of scope (say it):** real-time collaborative editing, full-text search inside documents, previews/thumbnails (mention briefly).

### Step 2: Estimates

| Item | Estimate |
|---|---|
| **Users** | 500 million registered, **100 million daily active** |
| **Storage per user** | ~**10 GB** average used → **5 EB** logical in total (before dedup and replication) |
| **Files per user** | ~**1,000** on average → **~500 billion** file rows (plus versions): metadata is large but structured |
| **Uploads/edits per day** | 100M DAU × 10 file changes ≈ **1 billion changes/day** → ~**12,000/s**, peak ~**35,000/s** |
| **Average changed data per edit** | Most edits touch a few chunks; average ~**1 MB** uploaded → ~**1 PB/day** of new chunk data (less after dedup) |
| **Sync notifications** | Each change notifies the user's other devices (~2 to 3) plus collaborators → **~100,000 notifications/s** at peak |
| **Metadata reads** (listing folders, syncing) | Much higher than writes: clients poll or long-poll for changes |

**Conclusions:**

- **Blob data is enormous** (exabytes): object storage with erasure coding, tiering, and **deduplication**.
- **Metadata is the hard, transactional part**: folder trees, versions, permissions, sync cursors. It needs a **strongly consistent**, sharded database.
- **Bandwidth** is the main cost of sync: send **only changed chunks**.
- **Change notifications** to devices are a high-volume, real-time fan-out (Day 21's push ideas).

### Step 3: High-level design

```
Desktop/mobile clients (sync engine: watches folder, chunks files, local DB of state)
   │ metadata API (HTTPS)                    │ chunk upload/download (pre-signed URLs)
   ▼                                         ▼
[ API gateway ] → [ Metadata Service ]   [ Block (chunk) storage: S3/GCS ]
                   │  files, versions, folders,   (content-addressed: key = chunk hash)
                   │  chunk lists, sharing,          ▲
                   │  per-user change journal         │ CDN for downloads (optional)
                   ▼                                  │
            Metadata DB (sharded, strongly consistent; e.g. sharded MySQL/Postgres,
            or Spanner-style)          [ Upload Service: checks which chunks exist ]
                   │ outbox → Kafka "changes"
                   ▼
            [ Notification Service ] ── long-poll / WebSocket ──→ other devices
            [ Indexing / previews / virus scan / trash & version cleanup jobs ]
```

#### Upload / edit flow

```
1. Client detects a changed file → splits it into chunks → hashes each chunk (SHA-256)
2. Client → Metadata/Upload Service: "commit file F, new version, chunks [h1, h2, ... hn],
   base version = 7"
3. Service replies: "I already have h1, h3 ... (dedup); please upload h2, h7"
   + pre-signed URLs
4. Client uploads ONLY missing chunks directly to block storage (parallel, resumable)
5. Client confirms → Metadata Service, in ONE transaction:
     check base version is still 7 (else CONFLICT, Part 2)
     → create version 8 with the chunk list
     → append to the change journal → outbox event
6. Notification Service tells the user's other devices and collaborators: "F changed"
7. Other devices fetch the new chunk list, download only the chunks they don't have
```

### Chunking

| Approach | How | Strengths | Weaknesses |
|---|---|---|---|
| **Fixed-size chunks** (e.g. **4 MB**, as Dropbox has described) | Split every N bytes | Simple, fast | Inserting 1 byte at the start **shifts every chunk**, so they all look "changed" |
| **Content-defined chunking** (CDC) | Use a **rolling hash** (Rabin fingerprint, FastCDC) over the bytes; cut a boundary where the hash matches a pattern, giving variable-size chunks (e.g. 1 to 8 MB) | Insertions change only the **nearby** chunks: much better dedup and delta sync | More CPU; variable sizes |

| Chunk size | Trade-off |
|---|---|
| **Small** (e.g. 64 KB to 1 MB) | Better dedup and finer delta sync, but **more metadata** (more chunk entries) and more requests |
| **Large** (4 to 8 MB) | Less metadata, fewer requests, but re-uploads more for small edits |
| Typical | **~4 MB**, with CDC for desktop sync clients; many systems also compress chunks |

### Deduplication

| Level | Detail |
|---|---|
| **Content addressing** | A chunk's storage key **is its hash** (`SHA-256(content)`): identical chunks map to the same object, so they're stored **once** |
| **Per-user dedup** | Same chunk within one user's files/versions: safe and common (huge savings for versions) |
| **Cross-user dedup** | Same chunk across different users (the same movie, installer, PDF): bigger savings, but **privacy risk**: an attacker could test "do you already have this chunk?" to learn whether someone stored a file. Mitigations: dedup only server-side without revealing it to the client (still upload), restrict cross-user dedup, or per-user/per-tenant encryption keys (which prevent cross-user dedup) |
| **Reference counting / garbage collection** | Track how many file versions reference each chunk; delete chunks only when **no** live version uses them (a periodic mark-and-sweep is safer than exact refcounts under failures) |
| **Hash collisions** | With SHA-256, practically impossible; some systems also compare size |

### Metadata vs blob storage

|   | Metadata store | Blob (block) store |
|---|---|---|
| Holds | Users, folders (tree), files, **versions**, **chunk lists**, sharing ACLs, change journals, device sync cursors, quotas | **Chunk bytes**, keyed by content hash |
| Access pattern | Small, frequent, **transactional** reads/writes; tree queries ("list folder") | Large, immutable objects; write once, read many |
| Consistency | **Strong** (versions, renames, moves, permissions must be exact) | Content-addressed and immutable, so caching is trivial |
| Technology | **Sharded relational DB** (MySQL/Postgres sharded by user or namespace; Dropbox built "Edgestore" on MySQL), or distributed SQL (Spanner-style) | **Object storage** (S3/GCS; Dropbox moved to its own "Magic Pocket"), erasure coded, tiered |
| Scale problem | Number of rows (billions), hot users with huge trees, cross-shard moves | Exabytes, durability, cost |

#### Metadata model (simplified)

```
namespaces(namespace_id, owner)                       -- a user's root or a shared folder
files(file_id, namespace_id, parent_id, name, is_folder, latest_version, deleted)
versions(file_id, version, size, chunk_list[], created_by, device, created_at, hash)
chunks(hash, size, ref_count / last_seen)              -- optional, for GC
journal(namespace_id, seq, file_id, op, version)       -- ordered change log per namespace
shares(namespace_id or file_id, principal, role)       -- ACLs (Part 2)
```

**Shard by namespace** (user root or shared folder): a folder tree and its journal live on one shard, so listing and committing are single-shard transactions.

### Before/after: how an answer sounds

**Before**

> "Users upload files to the server, which stores them in S3 and records the path in a database."

The interviewer will ask, "A user edits one paragraph in a 2 GB file. What gets uploaded? And what if two users store the same 4 GB installer?"

**After**

> "Clients split files into roughly 4 MB content-defined chunks and hash each one. Chunks are stored once in object storage under their hash, and a separate, strongly consistent metadata database records each file version as an ordered list of chunk hashes, along with folders, sharing and a per-namespace change journal. To commit an edit, the client sends the new chunk list and the version it was based on; the service says which chunks it already has, the client uploads only the missing ones through pre-signed URLs, and the metadata transaction creates the new version only if the base version is still current. So editing a paragraph in a 2 GB file uploads one or two chunks, identical chunks across versions are stored once, and blobs and metadata scale independently."

### Remember this

- Requirements: **upload/download/sync, versions, sharing, offline + conflicts, durability, minimal bandwidth**.
- Estimates: **exabytes** of blobs, **billions** of metadata rows, **~35k changes/s peak**, **~100k notifications/s**.
- **Chunking:** fixed ~4 MB (simple) vs **content-defined** (rolling hash; insert-friendly). Size trades dedup vs metadata.
- **Dedup:** **content-addressed** chunks (key = hash); per-user safe, **cross-user** has a privacy risk; **GC** by reference/mark-and-sweep.
- **Metadata vs blob:** **strongly consistent, sharded DB** (tree, versions, chunk lists, ACLs, journals) vs **object storage** (immutable chunks).
- Flow: **hash chunks → ask which exist → upload only missing (pre-signed) → transactional commit with base version → notify devices**.

### Quick self-check

Why does fixed-size chunking perform badly when a user inserts a single line at the top of a large text file, and how does content-defined chunking fix it?

*(Answer: With **fixed-size** chunks, inserting bytes at the start **shifts every byte** after it, so every chunk boundary moves and **every chunk's hash changes**: the whole file looks new and must be re-uploaded. **Content-defined chunking** places boundaries where a **rolling hash** of the content matches a pattern, so boundaries are tied to the **content itself**, not byte offsets. After an insertion, only the chunk(s) **around the change** get new boundaries; the rest of the file produces the **same chunks and hashes** as before, so only one or two chunks are uploaded.)*

## Concept 1 (Part 2 of 2): Sync Across Devices, Conflict Handling, Versioning, Sharing and Permissions

### The idea in one line

Each device keeps a **local record** of what it last synced and a **cursor** into a per-namespace **change journal**; it **pushes** local changes as commits based on a known version, and **pulls** remote changes by reading the journal from its cursor, woken up by **notifications**. When two devices change the same file from the same base version, the server **detects the conflict** and keeps **both** (a "conflicted copy") rather than silently losing work. **Versions** are cheap because they're just chunk lists, and **sharing** is an access-control layer over namespaces and files.

### Simple example: a shared family calendar on paper

A family keeps a paper calendar in the kitchen, and each person keeps a **pocket copy**.

- Each pocket copy has a note: "**last copied from the kitchen at entry 52**" (cursor).
- When Dad adds an appointment, he writes it in the kitchen calendar as entry 53 and tells everyone "the kitchen calendar changed" (journal + notification).
- Others copy **entries after 52** into their pocket copies (pull from cursor).
- If Mum and Dad both changed **the same Saturday slot** while away, and both started from the same old version, the kitchen calendar keeps **both** notes and flags them (conflict), instead of rubbing one out.
- Old pages are kept for a month, so a mistake can be undone (versioning).

### Sync across devices

#### What each client keeps

| Local state | Purpose |
|---|---|
| **Local database** of files: path, size, mtime, content hash, chunk list, **server version** it's based on | Detect local changes and know the base version |
| **Journal cursor** per namespace (`last_seen_seq`) | Pull only changes since the last sync |
| **Chunk cache** | Avoid re-downloading chunks it already has (also enables local dedup) |
| **Upload queue** | Pending local changes, resumable |

#### Push (local → server)

```
File watcher (OS events: inotify, FSEvents, ReadDirectoryChangesW) + periodic scan
 → debounce (wait until the file stops changing)
 → chunk + hash → commit {file, chunks, base_version}
 → upload missing chunks → server commits new version (or reports CONFLICT)
```

#### Pull (server → local)

```
Notification arrives ("namespace N has changes") via long-poll or WebSocket
 → GET /journal?namespace=N&after=<cursor>&limit=1000
 → for each change: fetch chunk list, download missing chunks, write the file atomically
   (write to temp, then rename), update local DB and cursor
```

| Design point | Detail |
|---|---|
| **Per-namespace journal** with a monotonically increasing **sequence number** | Simple, ordered "changes since X"; also the basis for the cursor (Day 21's sync idea) |
| **Notifications carry no data**, just "something changed" | Clients then pull from their cursor; missed notifications are harmless (next poll catches up) |
| **Long polling or WebSockets** for notifications | Hundreds of millions of idle connections: a dedicated, lightweight notification tier (Day 21) |
| **Atomic local writes** | Never leave half-written files if the app crashes |
| **Ignore our own echoes** | The device that made a change shouldn't re-download it |
| **Bandwidth controls** | Throttling, pausing on metered networks, LAN sync between devices on the same network (Dropbox has a LAN sync feature) |
| **Selective sync** | Only some folders on a device; placeholders ("online-only" files) downloaded on open |

### Conflict handling

**When does a conflict happen?** Two devices (or users) modify the **same file** starting from the **same base version**, and both try to commit.

```
Base: report.docx v7
Laptop (offline) edits → commit {base: v7}  → server: latest is v7 → OK → v8
Phone  (offline) edits → commit {base: v7}  → server: latest is v8 ≠ v7 → CONFLICT
```

The **metadata commit** is a **conditional update** (Day 20, optimistic locking): `UPDATE files SET latest_version = 8 WHERE file_id = ? AND latest_version = 7`.

#### What to do on conflict

| Strategy | How | When |
|---|---|---|
| **Keep both: "conflicted copy"** | The second commit is saved as a **new file**: `report (Phone's conflicted copy 2026-11-29).docx`; the user merges manually | **Default for general files** (Dropbox does this). Never lose data |
| **Last-writer-wins** | Overwrite with the later commit; keep the other as a **previous version** | Simple cases; the user can still restore from version history |
| **Automatic merge** | Merge non-overlapping changes (text files, structured data) | Specific file types only |
| **Real-time co-editing** | Operational transforms or CRDTs, edits applied live | Google Docs-style editors: a separate design |
| **Locking** (check-out) | Lock a file while editing (some enterprise tools) | Rarely used for sync clients; locks go stale offline |

#### Other conflict cases

| Case | Handling |
|---|---|
| **Edit vs delete** | Prefer **keeping** the edited file (restore it), since deletion is recoverable from trash anyway |
| **Rename/move vs edit** | Moves update metadata only (file ID stays), so edits still apply to the same file ID |
| **Both create a file with the same name** in a folder | Rename the second: `notes (1).txt` |
| **Folder move cycles** (A into B while B into A on another device) | Validate moves server-side in one transaction per namespace; reject one |
| **Case-sensitivity differences** (Windows/macOS vs Linux) | Normalise names per platform; detect clashes |

### Versioning

| Feature | Implementation |
|---|---|
| **Every commit = a new version** | A new row with a **chunk list**; unchanged chunks are **shared** with previous versions, so versions are cheap |
| **Restore** | Make a new version whose chunk list equals the old one (no data copied) |
| **Retention policy** | Keep e.g. **30 days** or **N versions** (longer for paid plans), then expire |
| **Deletion** | Soft delete to **trash** (restorable), then hard delete after the retention period |
| **Garbage collection** | After versions expire, chunks with **no remaining references** are deleted from blob storage by a background job (mark-and-sweep with a safety delay) |
| **Storage tiering** | Old versions and rarely accessed files → colder storage classes (Day 15) |

### Sharing and permissions

#### Model

| Concept | Detail |
|---|---|
| **Namespace** | A user's home tree, or a **shared folder** (its own namespace that appears inside each member's tree) |
| **ACL entries** | `(resource, principal, role)` where principal = user, group, domain, or "anyone with the link"; role = **owner / editor / commenter / viewer** |
| **Inheritance** | Permissions on a folder apply to everything inside it (unless overridden) |
| **Share links** | Unguessable tokens, optional password, expiry, view/edit, download disabled |
| **Checks** | Every metadata and chunk-download request checks the ACL (object-level authorization, Day 18); pre-signed URLs are issued only after the check and expire quickly |

| Implementation choice | Detail |
|---|---|
| **ReBAC** (relationship-based, Day 18: Google Zanzibar, OpenFGA, SpiceDB) | Natural fit: "user → member of group → editor of folder → parent of file" |
| **Caching permission checks** | Very frequent; cache with careful invalidation when sharing changes |
| **Revocation** | Removing access must take effect quickly: invalidate caches, stop issuing URLs; already-downloaded copies can't be recalled (say so) |
| **Shared folder sync** | A shared folder's journal notifies **all members' devices** (fan-out, like a group chat, Day 21) |
| **Audit** | Log shares, link creation, access by external users (Day 18) |
| **Security** | TLS everywhere; encryption at rest with KMS (Day 18); optional client-side encryption for enterprise (prevents server-side dedup and previews) |

### Before/after: how an answer sounds

**Before**

> "When a file changes, the app uploads it and the other devices download it."

The interviewer will ask, "What if the laptop and the phone both edited the file offline? And how does the phone know something changed?"

**After**

> "Each namespace has an ordered change journal, and every device keeps a cursor into it plus a local record of the server version each file is based on. Devices are notified over a long-poll or WebSocket that something changed, then pull journal entries after their cursor and download only missing chunks, writing files atomically. Commits are conditional on the base version, like optimistic locking, so if the laptop and phone both edited version 7 offline, the first commit becomes version 8 and the second is saved as a conflicted copy, so no work is lost. Versions are just chunk lists, so keeping 30 days of history is cheap, and sharing is a ReBAC permission layer over namespaces, checked on every metadata call and before issuing short-lived download URLs."

### Remember this

- Client state: **local DB of files + base versions**, **journal cursor**, chunk cache, upload queue.
- **Push:** watch → debounce → chunk/hash → **commit with base version** → upload missing chunks.
- **Pull:** **notification (no data)** → read **journal after cursor** → download missing chunks → atomic write.
- **Conflicts:** detected by **conditional commit on base version**; default **keep both (conflicted copy)**; handle edit-vs-delete, renames, name clashes, move cycles.
- **Versioning:** versions are **chunk lists** (cheap), restore = new version, retention + trash, **GC** of unreferenced chunks, tiering.
- **Sharing:** namespaces, **ACL roles**, inheritance, **share links**, **ReBAC**, cached checks with fast revocation, audit.

### Quick self-check

A user's laptop has been offline for two weeks. When it reconnects, how does it catch up efficiently, and what if the journal entries it needs have been compacted away?

*(Answer: It sends its **journal cursor** for each namespace and pulls all changes **after** it in pages (e.g. 1,000 at a time), downloading only **chunks it doesn't already have** (many may already be in its chunk cache or unchanged), while pushing its own offline edits as commits based on their **base versions** (conflicts become conflicted copies). If the server has **compacted** old journal entries (its cursor is older than the retained history), the server tells the client to do a **full resync**: fetch the **current snapshot** of the namespace's metadata tree, compare it with its local DB by file ID and content hash, download what differs, upload what's new locally, and then continue from the latest cursor.)*

## Concept 2: Designing a Distributed Job Scheduler

### The idea in one line

A job scheduler stores **jobs** (what to run, when, how often), finds the ones that are **due** efficiently, hands each to a **worker** exactly when it should run, and copes with crashes, retries and millions of jobs. The central decision is **delivery semantics**: **at-most-once** (never run twice, but sometimes not at all) or **at-least-once** (always run, but sometimes twice). Real systems choose **at-least-once** and make jobs **idempotent**, so running twice is harmless: today's key trade-off.

### Simple example: an office reminders board

An office has a **reminders board** with cards: "Send invoices, every 1st of the month, 09:00," "Call Mr Shah, Tuesday 15:00 (once)."

- A **clerk** checks the board every minute for cards that are **due** (polling).
- When a card is due, the clerk gives it to an **assistant** (worker) and writes "**taken by Priya at 09:00, back by 09:30**" on it (lease).
- If Priya falls ill and doesn't report back by 09:30, the clerk gives the card to someone else (lease expiry, retry).
- But what if Priya actually **did** send the invoices and just forgot to report? Now they're sent **twice**. Unless the invoice system checks "**invoices for November already sent?**" (idempotency).
- Recurring cards are **re-pinned** with the next date after each run.

### Step 1: Clarify requirements

| Question | Why it matters |
|---|---|
| "**One-time**, **delayed** (run in 10 minutes), and **recurring** (cron) jobs?" | Scheduling model |
| "How many jobs, how many run per second at peak (e.g. midnight)?" | Polling and partitioning design |
| "How **precise** must timing be: seconds, minutes?" | Polling interval, timer structures |
| "How long do jobs run? Seconds or hours?" | Leases, heartbeats |
| "What does a job **do**: call an HTTP endpoint, publish a message, run a container?" | Execution model |
| "**Exactly once** required? Can jobs be made idempotent?" | Key trade-off |
| "Priorities, per-tenant fairness, dependencies between jobs?" | Queues, DAGs (out of scope unless asked) |

**Requirements to state:**

| Functional | Non-functional |
|---|---|
| Create **one-time**, **delayed**, and **recurring (cron)** jobs | **Reliable**: a scheduled job **must run** (no silent loss) |
| Cancel/pause/update jobs | **Timely**: start within **a few seconds** of the due time |
| Run the job (e.g. call a target with a payload) | **No harmful double execution** (key trade-off) |
| **Retries** with backoff; dead-letter after N failures | **Scales** to **hundreds of millions** of scheduled jobs and **tens of thousands** of executions per second |
| Execution history and status | **Highly available**: no single scheduler node failure stops jobs |

### Step 2: Estimates

| Item | Estimate |
|---|---|
| **Scheduled jobs stored** | **500 million** (reminders, retries, subscription renewals, reports) |
| **Executions per day** | **1 billion** → ~**12,000/s** average |
| **Peak** | Many jobs at round times (midnight, top of the hour): **10× spikes** → **~100,000+/s** briefly |
| **Job record size** | ~**1 KB** → **~500 GB** of job definitions |
| **Execution history** | 1B × ~200 bytes ≈ **200 GB/day** (keep 30 days, then archive) |

**Conclusions:**

- **Finding due jobs** among 500 million efficiently is the core storage problem (index by next run time, partition).
- **Spikes at round times** need smoothing (jitter) and horizontal scaling of dispatchers and workers.
- **Crashes happen constantly** at this scale: leases, retries, and **idempotent** jobs are mandatory.

### Step 3: High-level design

```
Clients ──→ [ Scheduler API ] ── create/cancel/update ──→ Jobs DB
                                     (sharded by job_id hash,
                                      index on (shard, next_run_at))
                                                │
                     ┌──────────────────────────┘
                     ▼
         [ Dispatchers ] (one or more per shard/partition)
           every ~1 s: claim due jobs (next_run_at <= now) with SKIP LOCKED / leases
           → push to a queue (Kafka/SQS), compute next_run_at for recurring jobs
                     ▼
         [ Execution queue ] (partitioned, priority lanes)
                     ▼
         [ Workers ] run the job (call endpoint / run task), heartbeat while running,
                     report success/failure (idempotency key = job_id + scheduled_time)
                     ▼
         Execution history store, metrics, dead-letter queue, alerts
```

#### One-time vs delayed vs recurring

| Type | Stored as | After it runs |
|---|---|---|
| **One-time** (run at 2026-12-01 09:00) | `next_run_at = that time` | Mark **COMPLETED** |
| **Delayed** (run in 15 minutes) | `next_run_at = now + 15 min` | Mark **COMPLETED** |
| **Recurring** (cron `0 9 * * MON`, with a **time zone**) | `next_run_at = next occurrence` | **Compute the next occurrence** and update `next_run_at` (same transaction as claiming) |

**Time zones and daylight saving:** store cron expressions **with a time zone**, compute occurrences in that zone, and store `next_run_at` in **UTC**. Decide what happens to a 02:30 job on the night clocks skip 02:00 to 03:00 (run at 03:00, or skip).

### Storing and polling jobs efficiently

#### The naive approach and its problems

```
Every second:  SELECT * FROM jobs WHERE next_run_at <= now() AND status = 'SCHEDULED';
```

| Problem | Fix |
|---|---|
| Scans a huge table | **Index on** **`(next_run_at)`** (or `(partition, next_run_at)`) so "due jobs" is a range read |
| Several dispatchers grab the **same** jobs | **Atomic claim** (below) |
| One database for 500M jobs and 100k/s claims | **Partition** jobs across shards; one dispatcher (or a few) per partition |

#### Claiming due jobs safely (Day 20)

```
-- PostgreSQL: each dispatcher claims a batch without blocking others
UPDATE jobs SET status = 'CLAIMED', claimed_by = :node,
                lease_until = now() + interval '60 s'
WHERE job_id IN (
    SELECT job_id FROM jobs
    WHERE partition = :p AND status = 'SCHEDULED' AND next_run_at <= now()
    ORDER BY next_run_at
    LIMIT 500
    FOR UPDATE SKIP LOCKED )
RETURNING job_id, payload, next_run_at, schedule;
```

| Detail | Why |
|---|---|
| **`FOR UPDATE SKIP LOCKED`** | Many dispatchers can claim **different** jobs concurrently without waiting (Day 20) |
| **Lease (`lease_until`)** | If the dispatcher/worker dies, the job becomes claimable again after the lease expires |
| **Batching** | Claim hundreds at a time to keep up with peaks |
| **Recurring: compute the next run in the same transaction** | The next occurrence is never lost, even if execution fails |

#### Other storage designs (at larger scale)

| Design | How | Notes |
|---|---|---|
| **Time-bucketed partitions** | Store jobs in buckets by due minute (`bucket = floor(next_run_at / 60s)`); dispatchers read the **current bucket** | Very cheap "what's due now?"; used by systems built on Cassandra/DynamoDB (e.g. partition key = time bucket + shard) |
| **Two tiers: long-term store + near-term queue** | Jobs due in the **next few minutes** are moved into an in-memory/fast structure (Redis sorted set by timestamp, or a delay queue); far-future jobs stay in the DB | Precise timing for near jobs, cheap storage for far ones |
| **Redis sorted set** (`ZADD due <timestamp> jobId`; poll `ZRANGEBYSCORE due -inf now`) | Simple, fast | Claim atomically with a Lua script (move to an "in progress" set with a lease) |
| **Hierarchical timing wheels** | In-memory timer structure for millions of timers (used in Kafka and Netty) | Inside a dispatcher, for near-term precision |
| **Message queues with delays** | SQS delay (up to 15 minutes), RabbitMQ delayed messages, Kafka retry topics | Fine for short delays; not for long-term schedules |

#### Smoothing spikes

| Problem | Fix |
|---|---|
| Millions of jobs at **00:00** | Add **jitter** where exact time doesn't matter ("daily report, any time 00:00 to 02:00") |
| One tenant schedules huge bursts | **Per-tenant quotas** and fair queues |
| Workers overwhelmed | **Queue between dispatchers and workers** absorbs bursts; autoscale workers on queue lag (KEDA, Day 17) |

### Avoiding double execution, retries and worker failure

#### Where duplicates come from

| Cause | Example |
|---|---|
| **Two dispatchers claim the same job** | Without atomic claims |
| **Lease expires while the job is still running** | A long job, a GC pause, a slow network (Day 10) |
| **Worker finishes but crashes before reporting success** | The scheduler sees no ack → retries |
| **Queue redelivery** | At-least-once messaging (Day 8) |
| **Failover of the scheduler** | Two instances briefly think they own the same partition (split brain, Day 10) |

#### Defences

| Defence | Detail |
|---|---|
| **Atomic claims** (`SKIP LOCKED`, conditional updates, Lua) | No two dispatchers claim the same job |
| **Leases + heartbeats** | Workers extend the lease while running; if heartbeats stop, the job is reclaimed |
| **Fencing tokens** | Each claim increments a `run_token`; status updates and side effects carry it; stale workers are rejected (Day 10, Day 20) |
| **Execution ID / idempotency key** = `job_id + scheduled_time` (or run token) | The **target** dedups: "invoice run for 2026-11 already done" (Day 11) |
| **Single leader per partition** | Partitions assigned via consensus (etcd/ZooKeeper) so only one dispatcher owns each (with fencing) |
| **Record outcomes transactionally** | Mark COMPLETED with a conditional update on the run token |

#### Retries

| Practice | Detail |
|---|---|
| **Classify errors** | Retry transient ones (timeouts, 5xx); don't retry permanent ones (bad payload, 4xx) |
| **Exponential backoff + jitter**, max attempts | Day 13 |
| **Reschedule as a new attempt** | `next_run_at = now + backoff`, `attempt = attempt + 1` |
| **Dead-letter after N attempts** | Alert, inspect, replay manually |
| **Timeouts per job** | A hung job's lease expires and it's retried (only safe if idempotent) |
| **Recurring jobs and missed runs** | If the system was down at 09:00, decide the **misfire policy**: run once now (catch up), run all missed occurrences, or skip to the next. (Quartz Scheduler in Java has explicit misfire instructions) |

### The key trade-off: at-least-once vs at-most-once execution

|   | At-most-once | At-least-once |
|---|---|---|
| Rule | Mark the job as done (or remove it) **before** running it | Mark it done **after** it succeeds; retry if no confirmation |
| On a crash mid-run | The job is **lost**: never retried | The job is **retried**: it may run **twice** |
| Duplicates | **Never** | **Possible** |
| Missed jobs | **Possible** | **Never** (eventually runs) |
| Good for | Jobs where running twice is **dangerous** and missing one is **acceptable**: e.g. a non-critical promotional push, a cache warm-up | **Almost everything important**: billing runs, emails, data processing, payments, cleanup |
| Implementation | Delete/complete first, no retry | Leases, retries, acknowledgements |

**"Exactly-once" execution isn't achievable** in general across a network and external side effects (Day 8, Day 11): a worker can always crash **after** the side effect but **before** recording it. What you can build is **at-least-once execution + idempotent jobs = effectively once**.

#### Making jobs safe to run twice

| Technique | Example |
|---|---|
| **Idempotency key per execution** (`job_id:scheduled_time`) passed to the target | The billing service has a unique constraint on `(customer, billing_period)`: a second run inserts nothing |
| **Natural idempotency** | "Set subscription status to EXPIRED where it's ACTIVE and end_date < today" (a conditional update is harmless twice, Day 20) |
| **Check-then-act with a unique record** | Insert a row in `job_runs(job_id, scheduled_time)` with a **unique** constraint **in the same transaction** as the job's database work |
| **Outbox for side effects** | The job writes its results and an outbox event in one transaction; the relay publishes (Day 9) |
| **External calls with idempotency keys** | Payment providers, email/SMS providers accept keys (Day 11, Day 14) |
| **Fencing tokens** | The target rejects writes from a run whose token is older than the latest (stale workers after a pause) |
| **Design jobs as "reconcile to desired state"** | "Make sure everyone due a reminder today has received one" rather than "send a reminder": rerunning only fills gaps |

#### How to say it in an interview

> "At-most-once means marking a job done before running it, so a crash loses it; at-least-once means marking it done only after it succeeds, so a crash causes a retry and possibly a second run. For anything that matters, losing a job is worse than running it twice, so I'd choose at-least-once: atomic claims with SKIP LOCKED, leases with heartbeats, fencing tokens, and retries with backoff. Then I make jobs safe to run twice: every execution carries an idempotency key of job ID plus scheduled time, the job's own writes record that key under a unique constraint in the same transaction, external calls pass the key to providers, and where possible jobs are written as 'reconcile to the desired state', so a second run finds nothing left to do. That gives effectively-once behaviour, which is the realistic goal, since true exactly-once across crashes and external systems isn't achievable. I'd use at-most-once only for jobs where a duplicate is harmful and a miss is acceptable, like a non-critical marketing push."

### Scaling to millions of jobs

| Concern | Approach |
|---|---|
| **Storage** | Shard jobs by `hash(job_id)` into partitions; index `(partition, status, next_run_at)`; or time-bucketed tables in a wide-column store |
| **Dispatch** | One active dispatcher per partition (leader via etcd/ZooKeeper, with fencing) or several using `SKIP LOCKED`; scale by adding partitions |
| **Execution** | Stateless workers pulling from a partitioned queue; autoscale on lag; separate **priority lanes** and per-tenant quotas |
| **Long-running jobs** | Workers heartbeat and extend leases; checkpoint progress so retries resume |
| **History** | Write execution records to a separate, append-only store; archive after N days |
| **Observability** | Scheduling delay (actual start − due time), success/failure rates, retries, DLQ size, lease expiries, duplicate-detection hits |
| **Multi-region** | Partitions homed in one region (Day 17); failover with fencing |

**In Java:** **Quartz** (JDBC job store with clustering), **ShedLock** (only one instance runs a `@Scheduled` task), **db-scheduler**, **JobRunr**; cloud: **AWS EventBridge Scheduler**, Google Cloud Scheduler, Kubernetes CronJobs (with `concurrencyPolicy: Forbid`); workflows: **Temporal** (durable timers and retries).

### Before/after: how an answer sounds

**Before**

> "A cron job on one server checks the database every minute and runs whatever is due."

The interviewer will ask, "What happens when that server dies, when there are 500 million jobs, or when the job runs twice?"

**After**

> "Jobs live in a sharded table indexed by partition and next run time. Dispatchers, one leader per partition with fencing, claim due jobs in batches with SELECT FOR UPDATE SKIP LOCKED, set a lease, compute the next occurrence for recurring jobs in the same transaction, and push executions to a partitioned queue. Workers run jobs, heartbeat to extend leases, and report results with a run token; failures retry with exponential backoff and jitter, and dead-letter after five attempts. Execution is at-least-once, so every job carries an idempotency key of job ID plus scheduled time that targets enforce with unique constraints, making a second run harmless. Spikes at midnight are smoothed with jitter where allowed, and workers autoscale on queue lag."

### Remember this

- Job types: **one-time, delayed, recurring (cron with time zone, next run in UTC)**.
- **Find due jobs efficiently:** index on **next_run_at**, **partition**, **claim atomically** (`SKIP LOCKED` / Lua) with **leases**; or **time buckets**, **two tiers** (DB + near-term Redis/timing wheel).
- **Recurring:** compute the **next occurrence in the same transaction** as the claim; define a **misfire policy**.
- **Spikes:** jitter, per-tenant quotas, a queue between dispatchers and workers, autoscaling.
- **Duplicates** come from double claims, expired leases, crash-before-ack, redelivery, failover. Defend with **atomic claims, leases + heartbeats, fencing tokens, idempotency keys**.
- **Key trade-off:** **at-most-once** (never twice, may be lost) vs **at-least-once** (never lost, may run twice). Choose **at-least-once + idempotent jobs = effectively once**.

### Quick self-check

A nightly "charge subscription renewals" job sometimes charges customers twice. Logs show the job's lease (5 minutes) expired while the first worker was still processing a large batch, and a second worker picked it up. How would you fix it?

*(Answer: The lease expired during a **long run**, so the job was legitimately reclaimed: at-least-once **will** run it twice in such cases, so the job must be **idempotent**. Fixes: give each charge an **idempotency key** like `customer_id:billing_period` with a **unique constraint** on the renewal/payment record (and pass the key to the **payment provider**), so a second run skips already-charged customers; have workers **heartbeat and extend the lease** while processing, and **checkpoint** progress per customer; use a **fencing token** so a stale worker's writes are rejected; and **split** the batch into smaller per-customer (or per-shard) jobs so no single run approaches the lease time.)*

## Concept 3: Presenting These Designs, Comparing with References, and One-Page Summaries

### The idea in one line

File storage is judged on the **split between metadata and blobs**, **chunking and dedup**, a **sync protocol with cursors**, and **conflict handling that never loses work**. The job scheduler is judged on **finding due jobs efficiently**, **claiming them safely**, **surviving worker failure**, and a clear position on **at-least-once vs at-most-once** with **idempotent jobs**.

### Simple example: two kinds of filing

A **family photo album shared between relatives** (file storage) works if everyone sees the same photos, nobody's additions get lost when two people add photos at once, and the same photo isn't printed twice. A **household chores rota** (job scheduler) works if every chore gets done on time, a chore isn't forgotten when someone's ill, and doing a chore twice (taking the bins out twice) does no harm.

### Pacing (45 minutes, one problem)

| Time | File storage | Job scheduler |
|---|---|---|
| **0 to 5** | Sync, sharing, versions, offline, file sizes, co-editing (out) | Job types, volume, timing precision, job duration, what jobs do, exactly-once needs |
| **5 to 10** | Storage (EB), metadata rows, changes/s, notifications/s. Conclusions | Jobs stored, executions/s, peaks at round times, history size. Conclusions |
| **10 to 20** | Clients with sync engine, metadata service + DB, block storage, notification tier; upload/edit flow | API, jobs DB, dispatchers, queue, workers; one-time vs recurring |
| **20 to 35** | Chunking (CDC), dedup, metadata vs blob, **sync with journal cursors**, **conflicts** | **Polling and claiming** (index, `SKIP LOCKED`, leases, time buckets), **duplicates**, **retries**, **key trade-off** |
| **35 to 45** | Versioning and GC, sharing/permissions, failures, monitoring | Scaling, misfire policy, spikes, failures, monitoring |

### What reference solutions usually emphasise

| Problem | Emphasis |
|---|---|
| **File storage** | **Block servers** splitting files into blocks (~4 MB), **compression** and **encryption** of blocks, **delta sync** (only modified blocks), **metadata DB** (strongly consistent) separate from **cloud storage**, **notification service** with **long polling**, **conflict resolution** (first version wins, the other saved as a conflicted copy), **offline backup queue**, cold storage for inactive data, high availability |
| **Job scheduler** | Job store indexed by execution time, **partitioning**, **leader election / coordination**, **at-least-once with idempotent jobs**, leases/visibility timeouts, retries and DLQ, separating scheduling from execution via a **queue**, handling **clock skew**, scaling workers |

**Commonly missed (file storage):** **content-defined chunking**, the **cross-user dedup privacy risk**, **journal cursors** (vs "notify with data"), **full resync** when the journal is compacted, **edit-vs-delete** conflicts, and **garbage collection** of unreferenced chunks.

**Commonly missed (scheduler):** computing the **next occurrence in the same transaction**, **time zones and daylight saving**, **misfire policy**, **fencing tokens** for stale workers, **jitter** for round-time spikes, and **lease extension** for long jobs.

### The key trade-off, in one breath (job scheduler)

> "At-most-once marks a job done before running it, so a crash loses it; at-least-once marks it done after success, so a crash means a retry and maybe a second run. For anything that matters, a lost job is worse than a duplicate, so I choose at-least-once with atomic claims, leases, heartbeats and fencing tokens, and make jobs idempotent with a key of job ID plus scheduled time, enforced by unique constraints in the target's own transaction and passed to external providers. That's effectively-once, the realistic goal; I'd use at-most-once only where a duplicate is harmful and a miss is acceptable."

### Failures to discuss

| System | Failure | Handling |
|---|---|---|
| File storage | Client crashes mid-upload | Resumable chunk uploads; commit happens only after all chunks exist |
| File storage | Metadata shard down | Replica failover (strongly consistent); clients queue changes locally and retry |
| File storage | Notification tier down | Clients fall back to periodic polling from their cursor |
| File storage | Chunk GC deletes a chunk still needed | Mark-and-sweep with a safety delay; never delete chunks referenced by any live version |
| File storage | Two devices edit offline | Conditional commit → conflicted copy |
| Scheduler | Dispatcher dies | Leases expire; another dispatcher (or the new partition leader) claims the jobs |
| Scheduler | Worker dies mid-job | Heartbeats stop → lease expires → retry (idempotent) |
| Scheduler | Scheduler down at 09:00 | Misfire policy on recovery (catch up once, all, or skip) |
| Scheduler | Midnight spike | Jitter, queue buffering, autoscaled workers |
| Scheduler | Split brain between dispatchers | Leader election with fencing; atomic claims |

### What to monitor

| System | Metrics |
|---|---|
| File storage | Sync latency (change to other device), upload/download success, chunk dedup ratio, metadata p99, conflict rate, notification fan-out lag, storage growth, GC backlog |
| Scheduler | **Scheduling delay** (start − due), executions/s, success/failure/retry rates, DLQ size, lease expiries, duplicate-detection hits, queue lag, missed-run alerts |

### Self-review checklist (job scheduler)

Score yourself (1 point each).

**Clarify and estimate (5)**

- [ ] One-time, delayed and recurring jobs
- [ ] Timing precision and job duration
- [ ] Jobs stored and executions/s, with round-time peaks
- [ ] Exactly-once needs asked
- [ ] Conclusions: efficient due-job lookup, crashes are normal, spikes

**Design (9)**

- [ ] API, jobs DB, dispatchers, queue, workers
- [ ] Index/partition by next run time (or time buckets)
- [ ] Atomic claims with `SKIP LOCKED` or Lua
- [ ] Leases and heartbeats
- [ ] Next occurrence computed in the same transaction
- [ ] Time zones and DST
- [ ] Misfire policy
- [ ] Retries with backoff, DLQ, permanent vs transient errors
- [ ] Two-tier storage or timing wheels for precision (mentioned)

**Key trade-off (8)**

- [ ] At-most-once explained, with its failure mode
- [ ] At-least-once explained, with its failure mode
- [ ] Why exactly-once isn't achievable in general
- [ ] Choice made, with reasons
- [ ] Idempotency key per execution
- [ ] Unique constraints / conditional updates in the target
- [ ] Fencing tokens for stale workers
- [ ] "Reconcile to desired state" job design

**Delivery (8)**

- [ ] Within 40 minutes
- [ ] Plan stated first
- [ ] Checked in
- [ ] Clean diagram
- [ ] Spike handling
- [ ] Failures discussed
- [ ] Monitoring named
- [ ] Mentioned real tools (Quartz, ShedLock, Temporal, EventBridge)

**Scoring (30 points):** 26 to 30 strong; 20 to 25 redo the weakest section; below 20 re-read Concept 2 and redo the run.

### One-page summaries (model)

```
FILE STORAGE & SYNC
Scale:   100M DAU, ~10 GB/user → exabytes of blobs; ~500B file rows; ~35k changes/s peak
Split:   METADATA (sharded by namespace, strongly consistent: tree, versions = chunk lists,
         ACLs, per-namespace JOURNAL) vs BLOBS (object storage, content-addressed chunks)
Chunks:  ~4 MB content-defined (rolling hash) → SHA-256 key → store once (dedup;
         per-user safe, cross-user privacy risk) → GC unreferenced chunks (mark-and-sweep)
Upload:  hash chunks → server says which are missing → pre-signed upload of missing only
         → transactional commit conditioned on BASE VERSION
Sync:    notification (no data) via long-poll/WebSocket → pull journal after CURSOR
         → download missing chunks → atomic local write; full resync if cursor too old
Conflict: base version changed → keep both (conflicted copy); edit beats delete
Versions: cheap (chunk lists), restore = new version, retention + trash, cold tiering
Sharing: namespaces + ACL roles + inheritance + links; ReBAC; cached checks; audit
```

```
JOB SCHEDULER
Scale:   500M jobs stored; ~12k executions/s avg, ~100k/s at round-time peaks
Store:   jobs sharded by job_id; index (partition, status, next_run_at) or time buckets;
         optional near-term tier (Redis ZSET / timing wheel)
Claim:   dispatcher per partition (leader + fencing) → batch claim due jobs with
         FOR UPDATE SKIP LOCKED + lease → compute next cron occurrence (TZ-aware) in the
         same txn → queue → workers (heartbeat, extend lease, report with run token)
Retries: transient only; exponential backoff + jitter; DLQ after N; misfire policy
KEY TRADE-OFF: at-most-once (never twice, may be lost) vs at-least-once (never lost,
         may run twice) → AT-LEAST-ONCE + IDEMPOTENT jobs (key = job_id + scheduled_time,
         unique constraints, provider idempotency keys, reconcile-to-desired-state)
Spikes:  jitter, per-tenant quotas, queue buffer, autoscale on lag
Tools:   Quartz, ShedLock, db-scheduler, JobRunr, Temporal, EventBridge Scheduler
```

### Before/after: how an answer sounds

**Before**

> "Files go to S3, and jobs run from cron."

The interviewer will ask, "What happens to a file edited on two offline devices, and to a job whose worker crashes after charging the customer?"

**After**

> "Commits are conditioned on the base version, so the second offline edit becomes a conflicted copy and nothing is lost. Jobs run at-least-once, and every execution carries an idempotency key enforced by a unique constraint in the billing service, so a retry after a crash finds the charge already recorded and does nothing."

### Remember this

- File storage: **metadata vs blobs**, **CDC chunking + content-addressed dedup**, **journal cursors**, **conditional commits → conflicted copies**, cheap **versions**, **ReBAC sharing**.
- Scheduler: **index/partition by next run**, **atomic claims + leases**, **next occurrence in the same transaction**, **retries + DLQ + misfire policy**, **at-least-once + idempotent jobs**.
- Commonly missed: CDC, cross-user dedup privacy, full resync, GC; TZ/DST, misfire policy, fencing, jitter, lease extension.
- Keep the **scheduler key trade-off** as one memorised paragraph.

### Quick self-check

Both designs use a similar trick to stay correct under concurrency: the file commit "conditioned on the base version" and the job claim "conditioned on the job still being SCHEDULED." What's the common idea, and where did you first meet it?

*(Answer: Both are **conditional, atomic state transitions**: an update that succeeds **only if the current state is what you expect** (`WHERE latest_version = 7`, `WHERE status = 'SCHEDULED'` with `SKIP LOCKED`), so concurrent actors can't both win, and the loser learns it lost (0 rows) and reacts: a **conflicted copy** for files, **skipping** an already-claimed job for the scheduler. It's **optimistic concurrency / compare-and-set**, from **Day 20** (optimistic locking, atomic conditional updates), and the same idea behind seat holds (Day 20, 28), payment state machines (Day 24) and ride assignment (Day 23).)*

## Day 29 Wrap-up

### Day 29 is complete

You've covered two case studies:

1. File storage, Part 1 (requirements, estimates, chunking, deduplication, metadata vs blob storage, the upload flow)
2. File storage, Part 2 (sync across devices with journal cursors, conflict handling, versioning, sharing and permissions)
3. Job scheduler (one-time, delayed and recurring jobs; storing and polling; claiming; duplicates; retries; worker failure; scaling; the key trade-off)
4. Presenting the designs, references, failures, a self-review checklist, and model one-page summaries

### Practice for today (the Week 4 rhythm, 2 hours)

- **15 min:** read both problems and write down requirements and numbers.
- **45 min:** design them **on paper, without looking** (about 25 minutes file storage, 20 minutes scheduler):
    - File storage: chunking, deduplication, sync across devices, conflict handling, metadata vs blob storage, sharing and permissions, versioning
    - Job scheduler: one-time vs recurring jobs, delayed execution, storing and polling jobs efficiently, avoiding double execution, retries, worker failure, scaling to millions of jobs
- **30 min:** compare with a reference solution (Alex Xu, Hello Interview, or ByteByteGo) and with Concepts 1 to 3 here. List what you **missed**.
- **30 min:** write your own **one-page summaries** with the key trade-offs.

### You're done with Day 29 when

You can explain at-least-once vs at-most-once execution for jobs, and how you'd make jobs safe to run twice.
