# System Design Study Notes

**Day 25: Case Study, Video Streaming**

## Syllabus for Day 25: Case Study, Video Streaming (YouTube / Netflix)

Today's case study is **video streaming**: creators upload videos, the platform converts them into many formats and qualities, and hundreds of millions of viewers watch them smoothly on phones, laptops and TVs, on fast and slow networks. The numbers are enormous: **petabytes** of storage and **terabits per second** of traffic. The design is mostly about **moving bytes cheaply and quickly**: a robust **upload and transcoding pipeline**, **adaptive bitrate streaming**, and a **CDN strategy** that balances **cost against latency**.

Week 4 rhythm:

- **15 min:** read the problem and write down requirements and numbers.
- **45 min:** design it on your own, on paper, with no references.
- **30 min:** compare with a reference solution (Alex Xu, Hello Interview, or ByteByteGo) and note what you missed.
- **30 min:** write a one-page summary with the key trade-offs.

### Focus

- Upload pipeline: chunked upload, object storage, queue, transcoding workers
- Multiple resolutions and formats, adaptive bitrate streaming (HLS/DASH idea)
- CDN strategy: popular vs long-tail content, edge caching
- Metadata store, search, and recommendations at a high level
- View counts at scale: batching and approximate counting

### You're done when

You can explain the cost vs latency trade-off when deciding what content lives on the CDN (the key trade-off).

## Concept 1 (Part 1 of 3): Requirements, Estimates, and the High-Level Design

### The idea in one line

A video platform has two very different paths. The **upload path** is relatively rare but **heavy**: each video must be stored, checked and **transcoded** into many versions, which takes minutes and lots of CPU. The **watch path** is **massive**: billions of views a day, where almost all the bytes come from a **CDN** near the viewer, and the player **adapts quality** to the network second by second. The metadata, search, recommendations and counters sit alongside, but the **bytes** dominate everything.

### Simple example: a film distributor

A film studio finishes a movie (upload). Before cinemas can show it, the distributor makes **copies in different formats**: a big-screen version, a DVD, a version for aeroplanes, a version for phones (transcoding). Copies of the **blockbusters** are sent to **every cinema in the country** in advance (CDN for popular content). An obscure art film is kept in the **central warehouse**, and a copy is sent to a cinema only when someone actually wants to show it (long tail).

Keeping every film in every cinema would be very expensive; keeping everything only in the warehouse would make every showing slow. That's today's key trade-off.

### Step 1: Clarify requirements (0 to 5 minutes)

**Questions to ask:**

| Question | Why it matters |
|---|---|
| "**User-generated** (YouTube) or a **curated catalogue** (Netflix)?" | Upload volume, long tail, how much to pre-position |
| "How many **daily viewers**, **views per day**, **average watch time**?" | Egress bandwidth: the biggest cost |
| "How many **uploads** per day, typical length and size?" | Transcoding compute, storage |
| "Which **devices** and **networks**? 4K? HDR?" | Renditions and codecs |
| "How soon must an upload be **watchable**?" | Pipeline latency targets |
| "**Live streaming** in scope?" | Very different (low-latency ingest); usually out of scope |
| "Search, recommendations, comments, likes, view counts?" | Metadata services |
| "DRM / paid content? Regional restrictions?" | Licences, geo rules |

**Requirements to state:**

| Functional | Non-functional |
|---|---|
| **Upload** videos (up to a few GB), resumable | **Smooth playback**: start in **< 2 s**, minimal rebuffering |
| **Process**: validate, transcode into multiple resolutions and formats, thumbnails | **Adaptive** to network conditions |
| **Watch** on any device with **adaptive bitrate** | **Highly available** watch path (reads matter most) |
| **Video page**: title, description, channel, counts | **Durable** storage of originals and renditions |
| **Search** and **recommendations** (high level) | **Cost-efficient** at petabyte scale |
| **View counts**, likes | Upload watchable within **minutes** (eventual is fine) |

**Out of scope (say it):** live streaming, comments system details, monetisation/ads, full recommendation ML, content moderation internals (mention hooks).

### Step 2: Estimates (5 to 10 minutes)

| Item | Estimate |
|---|---|
| **Daily active viewers** | **200 million** |
| **Views per day** | 5 per viewer → **1 billion views/day** → ~**12,000 views started/s**, peak ~**35,000/s** |
| **Average watched per view** | ~**10 minutes** |
| **Average bitrate delivered** | ~**3 Mbps** (mix of mobile 480p/720p and some 1080p/4K) → 10 min ≈ **~225 MB per view** |
| **Egress per day** | 1B × 225 MB ≈ **225 PB/day** |
| **Average egress bandwidth** | 225 PB ÷ 86,400 s ≈ 2.6 TB/s ≈ **~21 Tbps** (peak 2 to 3× higher) |
| **Uploads** | **500 hours of video per minute** → ~**720,000 hours/day** (YouTube has quoted figures of this order) |
| **Raw upload size** | ~**2 GB per hour** of video on average → **~1.4 PB/day** of originals |
| **Renditions** | ~6 resolutions × 2 codecs; total roughly **1 to 2×** the original size → **~1.5 to 3 PB/day** more |
| **Transcoding compute** | Each hour of video needs many CPU-hours across renditions → **hundreds of thousands of CPU cores** busy continuously (or hardware encoders) |
| **Metadata** | 720k hours ≈ ~4M videos/day × ~5 KB ≈ **20 GB/day**: tiny by comparison |

**Conclusions to say out loud:**

- **Egress dominates** (tens of terabits per second): it must come from a **CDN**, and CDN **cost** drives the design (Part 3).
- **Storage grows by petabytes per day**: object storage, **tiering**, and decisions about which renditions to keep.
- **Transcoding** is a huge, **parallel, asynchronous** batch workload: queues and many workers, split by chunk.
- **Metadata** is small and read-heavy: ordinary databases + caches.

### Step 3: High-level design (10 to 20 minutes)

#### APIs

```
POST /v1/uploads                {title, size, contentType}  → {uploadId, partSize, ...}
POST /v1/uploads/{id}/part-urls {parts}                     → pre-signed URLs
POST /v1/uploads/{id}/complete  {etags}       → 202 {videoId, status: PROCESSING}
GET  /v1/videos/{id}            → metadata + manifest URL (HLS .m3u8 / DASH .mpd) + counts
GET  /v1/search?q=...&cursor=   → results
GET  /v1/feed/recommended       → personalised list
POST /v1/videos/{id}/views      {sessionId, watchedSeconds} (batched by the player)
```

#### The diagram

```
UPLOAD PATH
Creator app ──multipart, pre-signed──→ [ S3: raw-uploads ]
     │ start/complete                        │ ObjectCreated / complete event
     ▼                                       ▼
[ Upload Service ] ── metadata DB    [ Kafka "video-uploaded" ]
                                             ▼
                              [ Processing orchestrator (DAG per video) ]
                                validate → split into chunks → transcode chunks
                                (worker pool, many renditions) → package HLS/DASH
                                → thumbnails → moderation/copyright checks
                                             ▼
                              [ S3: media (renditions + manifests) ] → status READY

WATCH PATH
Viewer player ──→ [ API ] → video metadata + manifest URL (signed)
              ──→ [ CDN edge ] ──miss──→ [ origin shield ] ──miss──→ [ S3 media ]
              (player fetches 2 to 6 s segments, switching quality as bandwidth changes)

SIDE SERVICES
[ Metadata DB + cache ]  [ Search index (from CDC/events) ]  [ Recommendations ]
[ View/like counters (batched) ]  [ Analytics pipeline (Kafka → lake) ]
```

#### The two main flows

**Upload (creator):**

```
1. Start upload → multipart pre-signed URLs (Day 15) → parts go straight to S3, resumable
2. Complete → video row PROCESSING → event to Kafka
3. Orchestrator: validate, split into chunks,
   transcode chunks in parallel into each rendition,
   package into HLS/DASH segments + manifests, generate thumbnails, run checks
4. Write outputs to the media bucket → status READY (low resolutions first, so the video is
   watchable quickly; higher resolutions follow) → notify creator, index for search
```

**Watch (viewer):**

```
1. Open video → API returns metadata + a signed manifest URL (cached aggressively)
2. Player downloads the manifest (list of renditions and segments) from the CDN
3. Player picks a starting quality, downloads segments from the nearest CDN edge
4. Every few seconds: measure throughput and buffer → switch quality up or down (ABR)
5. Player reports views/watch time in batches → counters and analytics
```

### Before/after: how an answer sounds

**Before**

> "Users upload videos to our servers, we store them in a database, and stream them to viewers."

The interviewer will ask, "At 20 terabits a second of video traffic, from where? And how does a phone on a train play a 4K upload?"

**After**

> "The watch path dominates: a billion views a day at about 225 MB each is roughly 225 petabytes of egress a day, around 20 terabits a second on average, so nearly all bytes must come from a CDN, and CDN cost shapes the design. Uploads go straight to object storage with resumable multipart uploads, then an asynchronous pipeline splits each video into chunks, transcodes them in parallel into several resolutions and codecs, and packages them as HLS and DASH segments with manifests. Players use adaptive bitrate: they fetch short segments from the nearest edge and switch quality as bandwidth changes, so a phone on a train drops to 360p instead of stalling. Metadata, search, recommendations and counters are small, ordinary services beside the byte pipeline."

### Remember this

- Clarify: **UGC vs catalogue, viewers and watch time, uploads, devices, time-to-watchable, live (out), DRM**.
- Estimates: **~1B views/day**, **~225 MB/view**, **~225 PB/day egress (~21 Tbps)**, **~1.4 PB/day of uploads** plus renditions, huge **transcoding** compute, **tiny metadata**.
- Two paths: **upload → async processing pipeline** and **watch → CDN + adaptive bitrate**.
- Bytes dominate: **object storage + CDN**; everything else is ordinary services.

### Quick self-check

Why does the video service return a manifest URL instead of streaming the video bytes through the application servers?

*(Answer: At **~21 Tbps** of average egress, streaming through application servers would need an impossible number of servers and bandwidth, add latency (viewers far from the data centre), and cost far more than CDN delivery. A **manifest** is a tiny file listing the renditions and segment URLs; the **player** then fetches **segments directly from the nearest CDN edge**, which caches them close to viewers. The application servers only handle **small metadata requests**, and access control is enforced with **signed URLs or cookies** on the CDN.)*

## Concept 1 (Part 2 of 3): The Upload Pipeline, Transcoding, and Adaptive Bitrate Streaming

### The idea in one line

Uploads go **directly to object storage** in resumable chunks, then an **event** starts an asynchronous **processing pipeline**: validate, **split the video into small pieces**, **transcode** the pieces **in parallel** into many resolutions and codecs, **package** them into short segments with **manifests** (HLS/DASH), and publish. The player uses those manifests for **adaptive bitrate (ABR) streaming**, choosing the best quality the network can sustain for each next segment.

### Simple example: a print shop making copies of a book

An author sends a manuscript to a print shop.

- The manuscript arrives **in parts**, by courier (chunked upload). If one parcel is lost, only that part is resent.
- The shop **splits the book into chapters** and gives each chapter to a **different printer** at the same time (parallel transcoding of chunks).
- Each chapter is printed in **several editions**: large print, pocket size, an audiobook (resolutions and formats).
- Everything is bound into **numbered volumes** with a **table of contents** (segments and manifests).
- A reader on a train picks up the **pocket edition** of the next chapter; at home they switch to **large print** (adaptive bitrate).

### The upload pipeline

#### 1. Chunked, resumable upload (Day 15)

```
Creator app → Upload Service: start (size 2 GB, type) → S3 multipart upload, uploadId
          → pre-signed URLs for parts (e.g. 16 MB each → 128 parts)
          → parts uploaded directly to S3, in parallel; failed parts retried
          → on app restart: ListParts → upload only missing parts
          → complete → S3 assembles the object in raw-uploads/
```

| Point | Why |
|---|---|
| **Bytes never pass through our servers** | Uploads total petabytes a day |
| **Resumable** | Large files on mobile networks |
| **Upload Service stores metadata** (video row: PROCESSING) | Status, ownership, quotas |
| **Edge upload acceleration** (S3 Transfer Acceleration / nearest regional bucket) | Creators worldwide |
| **Lifecycle rules** abort abandoned multipart uploads | Cost |

#### 2. The processing pipeline as a DAG

```
                ┌──→ transcode chunk 1 → [240p ... 4K] × [H.264, VP9/AV1]
validate ──→ split ──→ transcode chunk 2 → ...
 (probe,        └──→ transcode chunk N → ...
  scan)                         │
          ┌─────────────────────┘
          ▼
   merge/package → HLS + DASH segments (2 to 6 s)
                 + manifests per rendition + master manifest
          │
          ├──→ thumbnails (several frames, AI-picked), preview sprites
          ├──→ audio tracks (several bitrates/languages), captions (speech-to-text)
          ├──→ content checks (moderation, copyright fingerprinting)
          ▼
   publish: write to media bucket, update metadata READY, index for search, notify creator
```

| Design point | Detail |
|---|---|
| **Event-driven start** | S3 `ObjectCreated` or the "complete" call → Kafka/SQS message → orchestrator |
| **DAG orchestration** | Each video is a small workflow (Temporal, AWS Step Functions, or a custom DAG scheduler) with saved state, retries per task, and timeouts (Day 11) |
| **Split into chunks** (e.g. a few seconds to a minute each, at keyframes) | Thousands of tasks run **in parallel**, so a 2-hour film is ready in minutes rather than hours |
| **Worker pool** pulling tasks from queues | Horizontally scalable; CPU-heavy (Day 19: size workers to cores); GPUs or hardware encoders for some codecs |
| **Priority queues** | Popular creators or short videos first; batch re-encoding of old videos last (Day 13) |
| **Spot / pre-emptible instances** | Transcoding is retryable and stateless per chunk: a big cost saving |
| **Idempotent tasks** | Output keys are deterministic (`videoId/rendition/chunk`); a retried task overwrites the same object |
| **Fast first availability** | Produce **low resolutions first** so the video is watchable within minutes; 4K later |
| **Failure handling** | Retry tasks with backoff; dead-letter corrupt inputs; mark the video FAILED with a reason |

#### 3. Resolutions, codecs and containers

| Dimension | Options | Why several |
|---|---|---|
| **Resolutions / bitrates** (the "**bitrate ladder**") | 144p, 240p, 360p, 480p, 720p, 1080p, 1440p, 4K | Different screens and network speeds |
| **Video codecs** | **H.264/AVC** (plays everywhere), **VP9**, **H.265/HEVC**, **AV1** (much better compression, more CPU to encode) | Newer codecs save **30 to 50% bandwidth** at the same quality, but not every device supports them |
| **Audio** | AAC, Opus; several bitrates and languages |   |
| **Packaging** | **HLS** (Apple, `.m3u8`, segments), **MPEG-DASH** (`.mpd`), **CMAF** (common segment format usable by both) | Device compatibility |
| **Per-title / per-scene encoding** | Choose the ladder per video based on complexity (a cartoon needs fewer bits than a football match) | Netflix has described this; big bandwidth savings |

**The cost trade-off inside transcoding:** encoding popular videos in **AV1** costs more CPU once but saves bandwidth on **every** view; for long-tail videos with few views, **H.264** only (or encode the expensive codecs **on demand** once a video becomes popular).

### Adaptive bitrate streaming (HLS/DASH idea)

#### How a video is laid out for streaming

```
master.m3u8                       ← lists every rendition (bandwidth, resolution, codec)
  ├── 1080p/playlist.m3u8         ← lists that rendition's segments
  │      seg_00001.m4s  (4 s)
  │      seg_00002.m4s  (4 s) ...
  ├── 720p/playlist.m3u8
  ├── 480p/playlist.m3u8
  └── 360p/playlist.m3u8
```

Every rendition is cut at the **same time boundaries**, so the player can switch quality **between any two segments** seamlessly.

#### How the player adapts

```
Start:   fetch master manifest → pick a safe starting quality (e.g. 480p) for a fast start
Loop:    download the next segment → measure throughput and buffer level
         buffer healthy and bandwidth high  → switch UP   (720p → 1080p)
         buffer draining / bandwidth falls → switch DOWN (1080p → 480p) before it stalls
         (the decision is made per segment, every few seconds)
```

| Concept | Detail |
|---|---|
| **Client-driven** | The **player** decides, using throughput and buffer measurements (buffer-based algorithms like BOLA, or throughput-based) |
| **Segments are plain HTTP files** | Cacheable by any CDN; no special streaming servers |
| **Segment length** | 2 to 6 s: shorter = faster adaptation and start, more requests; longer = fewer requests, slower adaptation |
| **Fast start** | Start low, small first segments, preload the first seconds while the page loads |
| **Seeking** | Jump to the segment at that time; manifests make it easy |
| **DRM** | Segments encrypted (Widevine, FairPlay, PlayReady); licence server issues keys to authorised players |

#### Why ABR matters

| Without ABR | With ABR |
|---|---|
| One fixed quality: either too high for slow networks (**stalls**) or too low for fast ones (blurry) | Each viewer gets the **best quality their connection can sustain**, changing as conditions change |
| Big single file: can't start until enough downloads; seeking is slow | Short segments: **fast start**, instant seeking |
| Hard to cache efficiently | Small, immutable segment files: **perfect for CDNs** |

### Before/after: how an answer sounds

**Before**

> "After upload, we convert the video to MP4 and save it."

The interviewer will ask, "One MP4? What about slow networks, different devices, and how long does a 2-hour film take to convert?"

**After**

> "Uploads go straight to S3 with resumable multipart uploads, and the completion event starts a per-video workflow: probe and validate, split at keyframes into short chunks, transcode chunks in parallel on a large worker pool, often on spot instances, into a bitrate ladder from 144p to 4K in H.264 plus VP9 or AV1, then package everything as CMAF segments with HLS and DASH manifests, generate thumbnails and captions, and run moderation and copyright checks. Low resolutions are published first so the video is watchable within minutes. Tasks are idempotent with deterministic output keys, so retries are safe. Players use adaptive bitrate: they fetch 4-second segments from the CDN and step quality up or down per segment based on throughput and buffer, so playback rarely stalls."

### Remember this

- **Upload:** multipart, pre-signed, resumable, **direct to S3**; metadata row PROCESSING.
- **Pipeline:** event → **DAG per video**: validate → **split into chunks** → **parallel transcoding** (worker pools, spot instances, priorities) → **package HLS/DASH (CMAF)** → thumbnails, captions, checks → publish. **Idempotent** tasks, **low resolutions first**.
- **Bitrate ladder** (144p to 4K) × **codecs** (H.264 everywhere; VP9/HEVC/AV1 save 30 to 50% bandwidth). **Per-title encoding**. Expensive codecs for popular videos.
- **ABR:** master manifest + per-rendition playlists of **2 to 6 s segments**, aligned so the **player** switches quality per segment using **throughput and buffer**.
- Segments are **plain, immutable HTTP files**: ideal for **CDN caching**.

### Quick self-check

A creator uploads a 3-hour lecture. With your current design, it takes 4 hours before anyone can watch it. What's likely wrong, and how would you fix it?

*(Answer: The pipeline is probably transcoding the **whole file sequentially**, and maybe producing **all renditions** (including 4K and AV1) before publishing. Fixes: **split the video into chunks** at keyframes and transcode them **in parallel** across many workers, then stitch/package, which turns hours into minutes; **publish low resolutions first** (360p/480p H.264) and add higher resolutions and expensive codecs afterwards; use **priority queues** so a long video doesn't block shorter ones; and scale the worker pool with **spot instances** and autoscaling on queue length (KEDA, Day 17). For a lecture, a shorter **bitrate ladder** (per-title encoding) also cuts the work.)*

## Concept 1 (Part 3 of 3): CDN Strategy, Metadata, Search, Recommendations, and View Counts at Scale

### The idea in one line

Video popularity is extremely **skewed**: a small share of videos gets most of the views, and a huge **long tail** gets very few. The CDN strategy follows that shape: **popular** content is **pushed close to viewers** (edges, even boxes inside ISPs), while **long-tail** content is **pulled on demand** from an origin through shield layers. Deciding what lives on the CDN is a **cost vs latency** trade-off: today's key point. Around the bytes sit modest services for **metadata, search, recommendations** and **view counts**, which must be **batched and approximate** at this scale.

### Simple example: a bookshop chain

A bookshop chain has **small local shops** and **one big central warehouse**.

- **Bestsellers** are stocked in **every local shop**: customers get them instantly (low latency), but shelf space in every shop costs money.
- A **rare book** isn't stocked locally. If someone asks, the shop **orders it from the warehouse** (slower, a day's wait), and might keep a copy if more people ask.
- Stocking **every** book in **every** shop would be impossibly expensive; stocking **nothing** locally would make everyone wait.

The chain watches what sells and **moves stock** accordingly. That's a CDN strategy.

### The popularity curve

```
views
  │█
  │██
  │████
  │███████▄▄▄▄▄
  │█████████████████▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄
  └──────────────────────────────────────────────────────────────→ videos (ranked)
   head: few videos,                      long tail: most videos,
   most of the views                      few views each
```

A small fraction of videos (new releases, viral clips, top series) receives the majority of traffic. Most uploaded videos are watched rarely. (Exact numbers vary by platform; the **shape** is what matters.)

### CDN layers

```
Viewer ──→ Edge PoP (near the viewer, or an appliance INSIDE the viewer's ISP)
              │ miss
              ▼
           Regional / mid-tier cache ("origin shield")
              │ miss
              ▼
           Origin (object storage: media bucket, per region)
```

| Layer | Role |
|---|---|
| **ISP-embedded appliances** | Large platforms place cache servers **inside ISPs' networks** (Netflix **Open Connect**, Google's **Global Cache**). Traffic never crosses the internet backbone: cheaper for everyone, lower latency |
| **Edge PoPs** | Many locations near users; small caches (relative to the catalogue) |
| **Mid-tier / origin shield** | Fewer, bigger caches; absorb edge misses so the origin isn't hammered; collapse simultaneous requests for the same segment |
| **Origin** | Object storage (S3/GCS), the full catalogue; the most expensive place to serve from (egress) |

### Push vs pull caching

|   | Push (pre-positioning) | Pull (on-demand) |
|---|---|---|
| How | Copy content to edges **before** it's requested, often **off-peak** at night | Edge fetches from the shield/origin on the **first request**, then caches it |
| Best for | **Popular / predictable** content: new episodes of a hit series, trending videos, a big release next Friday | **Long tail**: unpredictable, rarely watched content |
| Latency for the first viewer | **Low** | **Higher** (cache miss → fetch from origin) |
| Cost | Edge storage + transfer for content that **might** not be watched | Only pay for what's requested, but each miss costs origin egress |
| Example | Netflix fills Open Connect appliances overnight based on predicted demand per region | Most UGC platforms rely on pull with shield layers |

**Granularity matters:** cache decisions can be per **segment** and per **rendition**. The first minute of a video is watched far more than the end; 480p and 720p far more than 4K. Pre-position the **popular parts** of popular videos; let the rest be pulled.

### The key trade-off: cost vs latency when deciding what lives on the CDN

| Choice | Latency | Cost |
|---|---|---|
| **Everything on every edge** | Best possible | **Enormous**: petabytes × thousands of locations; most of it never watched there |
| **Nothing pre-positioned, all pulled** | **Slow first views**, more stalls, origin overloaded; heavy **origin egress** bills | Low storage, but high transfer cost and poor experience |
| **Tiered by popularity** (the usual answer) | Low for the **head** (most views), acceptable for the **tail** | Balanced: storage spent where it serves the most views |

#### How to decide what goes where

| Signal | Use |
|---|---|
| **Predicted popularity** (new release, creator's subscriber count, early view velocity, trending) | Push to edges **before** demand peaks |
| **Regional demand** | A Bollywood film pre-positioned in Mumbai, not everywhere |
| **Time of day** | Fill caches **off-peak** (cheaper bandwidth, idle links) |
| **Rendition and segment popularity** | Pre-position common renditions and the **first segments**; pull 4K and late segments on demand |
| **Cache eviction policy** | LRU/LFU variants at edges, with admission control so one-off long-tail requests don't evict popular content |
| **Cost per GB at each layer** | Edge storage vs origin egress vs transit; ISP appliances are often the cheapest per GB delivered at volume |

#### How to say it in an interview

> "Because views follow a heavy long-tail curve, I'd tier content by popularity. The head, meaning new releases, trending and predictable hits, is pushed to edge caches and ISP-embedded appliances off-peak, especially its common renditions and first segments, so most views start fast and cheaply. The long tail is pulled on demand through a mid-tier origin shield and cached only while it's requested, with eviction tuned so one-off requests don't push out popular content. Putting everything everywhere would give the best latency at an absurd storage cost; pulling everything would save storage but make first views slow and run up origin egress. The tiering puts storage where it serves the most views and accepts slightly slower starts for rarely watched videos."

### Metadata store

| Data | Store | Notes |
|---|---|---|
| **Videos** (title, description, owner, status, durations, rendition list, manifest paths, visibility, region rules) | Sharded **MySQL/PostgreSQL** (by video ID) or a wide-column store; **heavily cached** (Redis/Memcached, CDN for public metadata) | Read-heavy, small |
| **Channels / users**, subscriptions | Relational, sharded by user/channel |   |
| **Comments** | Separate service, wide-column store by video ID | Out of scope detail |
| **Counters** (views, likes) | Separate counter service (below) | Very write-heavy |

### Search (high level)

```
Metadata changes ──CDC / outbox──→ Kafka ──→ indexer ──→ Elasticsearch/OpenSearch (Day 16)
   indexed fields: title, description, tags, channel, captions/transcripts, language
   ranking: text relevance (BM25) + popularity, freshness, quality signals, personalisation
```

The index is a **derived copy**, never the source of truth (Day 16).

### Recommendations (high level)

| Stage | Detail |
|---|---|
| **Signals** | Watch history, watch time, likes, subscriptions, searches, skips, device, time of day |
| **Candidate generation** | Pull a few hundred candidates from many sources: subscriptions, "similar videos" (embeddings), trending, co-watch patterns |
| **Ranking** | An ML model scores candidates (predicted watch time, satisfaction) |
| **Re-ranking** | Diversity, freshness, policy filters, de-duplication |
| **Infrastructure** | Batch training (Spark, Day 16), **feature store**, real-time features from streams (Flink), low-latency model serving; results cached per user |

Recommendations also **feed the CDN strategy**: what's going to be recommended heavily tomorrow is what should be pre-positioned tonight.

### View counts at scale

A billion views a day means **~12,000 increments per second**, and a viral video can get **tens of thousands per second on one counter**. Updating a database row per view would create a massive **hot spot** (Day 20).

#### Batching

```
Player → POST /views (batched: start, every N seconds of watch, end)
      → View Service validates (session, dedup, bot filtering) → Kafka "view-events"
      → Stream job (Flink/Kafka Streams): aggregate per video per 10 s window
      → ONE update per video per window: UPDATE counts SET views = views + 3,481
      → Redis/cache for display; warehouse for analytics
```

| Technique | Detail |
|---|---|
| **Client-side batching** | The player sends one report every 10 to 30 s, not a request per second of video |
| **Server-side aggregation** | Many events → one counter update per video per window |
| **Sharded counters** | A hot video's counter split into N sub-counters summed on read (Day 20) |
| **Redis** **`INCRBY`** in front of the DB | Fast in-memory counting, flushed periodically |
| **Display rounding** | "1.2M views" doesn't need exact digits, so staleness of seconds or minutes is invisible |

#### Approximate counting

| Need | Tool |
|---|---|
| **Unique viewers** (not just views) | **HyperLogLog** (Redis `PFADD`/`PFCOUNT`): counts distinct users in ~12 KB per counter with ~1% error (Day 15) |
| **Top videos / trending** | **Count-Min Sketch** or windowed counts in a stream job (Day 16's trending design) |
| **"Is this a repeat view?"** | Per-session dedup windows; Bloom filters for "seen recently" |

#### Trust and correctness

| Concern | Approach |
|---|---|
| **Fake views / bots** | Filter by session validity, rate limits per IP/device, watch-time thresholds, fraud models. Counts may be **frozen briefly** while verified (YouTube has done this publicly) |
| **Monetised counts** (creator payouts, ad billing) | Computed by **batch pipelines** over the raw event log with full dedup and fraud filtering: **exact and auditable** (Day 16's "stream for live, batch for official") |
| **Display counts** | Approximate, eventually consistent, rounded |

### Before/after: how an answer sounds

**Before**

> "We'll put the videos on a CDN and increment a view counter in the database for each view."

The interviewer will ask, "All 3 PB a day of renditions on every edge? And a database update per view for a video getting 50,000 views a second?"

**After**

> "Not everything belongs on every edge: popular titles and their common renditions are pushed to edges and ISP appliances off-peak based on predicted regional demand, while the long tail is pulled through an origin shield and evicted when it goes quiet. That's the cost-latency balance: most views start fast from nearby caches, and we don't pay to store rarely watched videos everywhere. View counts never hit the database per view: players report in batches, events go to Kafka, a stream job aggregates per video every few seconds into one counter update, unique viewers use HyperLogLog, and displayed counts are rounded and slightly delayed. Monetised counts come from a batch pipeline over the raw events with full dedup and fraud filtering."

### Remember this

- Popularity is **heavily skewed**: a small **head** gets most views; a huge **long tail** gets few.
- CDN layers: **ISP appliances / edges → mid-tier shield → origin** (object storage).
- **Push** popular, predictable content off-peak; **pull** the long tail on demand. Decide per **segment and rendition**.
- **Key trade-off:** everything everywhere = best latency, absurd cost; everything pulled = cheap storage, slow first views and high origin egress; **tier by popularity**.
- Metadata: small, read-heavy, cached. Search: **derived index** via CDC. Recommendations: **candidates → ranking → re-ranking**, and they inform **pre-positioning**.
- View counts: **batch** in clients, **aggregate** in streams, **sharded counters**, **HyperLogLog** for uniques, rounded display; **exact counts for money** from batch pipelines.

### Quick self-check

A new season of a hit series will be released worldwide at midnight Friday. What would you do in the days before, and why?

*(Answer: **Pre-position** it: during off-peak hours in the preceding days, **push** the episodes' segments, especially the **first episode**, the **most common renditions** (720p/1080p, the codecs each region's devices support) and the **first minutes**, to edge caches and **ISP-embedded appliances** in every region where demand is predicted (using recommendations and past viewing), so the midnight spike is served locally without overwhelming the origin or backbone links. Warm the **metadata and manifest caches**, scale the API/licence (DRM) services ahead of time, and have **load shedding** and graceful degradation (start at a lower quality) ready. This is the push side of the cost-latency trade-off: predictable, massive demand justifies the storage cost.)*

## Concept 2: The 40-Minute Video Streaming Answer, Comparing with References, and the One-Page Summary

### The idea in one line

Video streaming interviews are judged on whether you understand that **bytes dominate**: a scalable **upload and transcoding pipeline**, **adaptive bitrate** delivery, and a **CDN strategy** with a clear **cost vs latency** argument. Metadata, search, recommendations and counters should be present but brief, with **view counts** handled by batching and approximation.

### Simple example: planning a music festival

A festival organiser worries most about **getting people in and out** (gates, roads, trains), not the colour of the wristbands. The wristbands still matter, but if the crowd can't move, nothing else works. For video, the "crowd" is the **bytes**: pipeline and delivery first, everything else after.

### The pacing plan (45-minute interview)

| Time | Step | What you do |
|---|---|---|
| **0 to 5 min** | Clarify | UGC vs catalogue, viewers, watch time, uploads, devices, time-to-watchable, live (out of scope), DRM |
| **5 to 10 min** | Estimate | Views/day, MB per view, **egress per day and Tbps**, upload volume and storage growth, transcoding compute, metadata size. **Conclusions** |
| **10 to 20 min** | High-level design | APIs, diagram with **upload path** and **watch path**, both flows |
| **20 to 35 min** | Deep dives | **Transcoding pipeline** (chunks, DAG, workers), **ABR** (manifests, segments, player logic), **CDN strategy + key trade-off** |
| **35 to 45 min** | Trade-offs | Metadata, search, recommendations in a minute each; **view counts** at scale; failures; costs; monitoring |

### What reference solutions usually emphasise

| Point | Why it matters |
|---|---|
| **Pre-signed, resumable uploads** directly to object storage | Bytes never touch app servers |
| **Asynchronous transcoding pipeline** with a queue and many workers, often a **DAG** | Parallelism, retries |
| **Splitting videos into chunks** for parallel encoding | Time-to-watchable |
| **Multiple resolutions and codecs**, **HLS/DASH** | Device and network coverage |
| **Adaptive bitrate streaming** | Smooth playback |
| **CDN** with edge caching; popular vs long-tail | Egress cost and latency |
| **Metadata DB + cache**, separate from blob storage | Clean separation |
| **Cost optimisation**: codecs, what to encode, where to cache | The biggest cost lines are egress, storage, compute |
| **Counters** batched/approximate | Hot spots |

**Commonly missed:** **origin shield** layers, **ISP-embedded caches**, deciding per **segment/rendition**, **publishing low resolutions first**, **idempotent** transcoding tasks, **spot instances**, **expensive codecs only for popular videos**, and the distinction between **display counts** and **billing counts**.

### The model answer, in short

**Minutes 0 to 5:**

> "I'll clarify, estimate, sketch the upload and watch paths, go deep on transcoding, adaptive streaming and the CDN, then cover metadata, counters and trade-offs. I'll assume a YouTube-style platform: 200 million daily viewers watching about five videos a day for ten minutes each, creators uploading around 500 hours of video a minute, phones to TVs on any network, playback starting in under two seconds with minimal rebuffering, and uploads watchable within minutes. Live streaming, ads and comments are out of scope."

**Minutes 5 to 10:**

> "That's a billion views a day; at about 3 Mbps for ten minutes, each view is roughly 225 MB, so about 225 petabytes of egress a day, around 20 terabits a second on average. Uploads are about 720,000 hours a day, roughly 1.4 PB of originals, plus a similar amount again for renditions. Transcoding needs hundreds of thousands of cores. Metadata is only tens of GB a day. So: egress must come from a CDN and its cost drives the design, storage grows by petabytes a day, transcoding is a massively parallel batch workload, and metadata is an ordinary service."

**Minutes 10 to 20:** APIs, diagram, the upload flow and the watch flow.

**Minutes 20 to 35:** the pipeline DAG with chunked parallel transcoding; ABR with manifests and segments; CDN tiers and the key trade-off.

**Minutes 35 to 45:** metadata, search, recommendations briefly; view counts; failures; cost levers; monitoring.

### The key trade-off, in one breath

> "Views follow a long-tail curve, so I tier content by popularity: the head is pushed to edges and ISP appliances off-peak, especially common renditions and opening segments, giving fast starts for most views at reasonable storage cost; the long tail is pulled on demand through an origin shield and evicted when it cools. Everything everywhere would be fastest but absurdly expensive; pulling everything would be cheap to store but slow to start and costly in origin egress."

### Cost levers (worth a minute)

| Lever | Effect |
|---|---|
| **Better codecs** (AV1/VP9/HEVC) for popular videos | 30 to 50% less egress per view |
| **Per-title encoding** | Fewer bits for simple content |
| **Tiered CDN + ISP appliances** | Cheapest per GB delivered at volume |
| **Don't encode everything** | Skip 4K/AV1 for long-tail videos; encode on demand if they become popular |
| **Storage tiering** (Day 15) | Originals and rarely watched renditions to cold storage |
| **Spot instances** for transcoding | Large compute savings; tasks are retryable |
| **Default quality by device** | Phones rarely need 4K |

### Failures to discuss

| Failure | Handling |
|---|---|
| **Transcoding worker dies** | Task retried (idempotent output keys); spot interruptions are routine |
| **Corrupt or malicious upload** | Validation/probe step rejects it; status FAILED with reason; malware scanning |
| **Edge PoP failure** | Traffic routed to the next nearest PoP (anycast/DNS); players retry segments |
| **Origin overload on a viral video** | Origin shield collapses requests; pre-position once velocity spikes |
| **Viewer's network degrades** | ABR drops quality before the buffer empties |
| **Metadata DB slow** | Cached video pages; playback continues (manifests and segments come from the CDN) |
| **Counter pipeline lag** | Display counts lag; billing counts recomputed by batch |

### What to monitor

| Metric | Why |
|---|---|
| **Start-up time**, **rebuffering ratio**, average delivered bitrate, playback failures (client-side QoE) | Viewer experience |
| **CDN hit ratio** per layer, origin egress | Cost and origin protection |
| **Time from upload to watchable**, pipeline queue depth, task failure rate | Creator experience |
| Transcoding cost per hour of video | Efficiency |
| Egress cost per view, storage growth | Budget |
| Counter pipeline lag, bot-filter rates | Integrity |

### Self-review checklist

Score yourself (1 point each).

**Clarify and estimate (7)**

- [ ] Asked UGC vs catalogue, devices, time-to-watchable, live (out)
- [ ] Views per day and MB per view
- [ ] Egress per day and in Tbps
- [ ] Upload volume and storage growth
- [ ] Transcoding compute
- [ ] Metadata is small
- [ ] Conclusions: CDN cost dominates, pipeline is batch and parallel

**Design (8)**

- [ ] Pre-signed, resumable uploads to object storage
- [ ] Event → pipeline DAG with queue and workers
- [ ] Chunked parallel transcoding
- [ ] Bitrate ladder × codecs, HLS/DASH packaging
- [ ] Low resolutions published first
- [ ] Idempotent tasks, retries, dead letters
- [ ] ABR: manifests, segments, player switching logic
- [ ] Metadata DB + cache separate from blobs

**CDN and trade-offs (8)**

- [ ] CDN layers (edge, shield, origin; ISP appliances)
- [ ] Push vs pull, and per segment/rendition decisions
- [ ] Key trade-off: cost vs latency, tiered by popularity
- [ ] Pre-positioning for predictable releases
- [ ] Cost levers (codecs, per-title, don't encode everything, tiering)
- [ ] Search as a derived index; recommendations pipeline at a high level
- [ ] View counts: batching, aggregation, sharded counters, HyperLogLog
- [ ] Display vs billing counts

**Delivery (7)**

- [ ] Finished within 40 minutes
- [ ] Said the plan first
- [ ] Checked in with the interviewer
- [ ] Failures discussed
- [ ] Monitoring (QoE) named
- [ ] Reasons and costs, not just names
- [ ] Clean diagram

**Scoring (30 points):** 26 to 30 strong; 20 to 25 redo the weakest section; below 20 re-read Parts 1 to 3 and redo the run.

### The one-page summary (model)

```
VIDEO STREAMING: ONE-PAGE SUMMARY
Scale:    200M DAU, 1B views/day (~12k starts/s), ~225 MB/view
          → ~225 PB/day egress (~21 Tbps)
          uploads ~500 h/min → ~1.4 PB/day originals + renditions; metadata tiny
Upload:   multipart pre-signed → S3 raw → event → DAG: validate → split at keyframes
          → parallel transcode (workers, spot, priority queues) → bitrate ladder × codecs
          → package CMAF (HLS + DASH) → thumbnails/captions/checks → media bucket → READY
          low resolutions first; idempotent tasks (deterministic keys); AV1 for popular only
Watch:    API → metadata + signed manifest URL → player fetches 2-6 s segments from CDN
          ABR: per-segment quality switch from throughput + buffer
CDN:      ISP appliances / edges → origin shield → origin (S3)
KEY TRADE-OFF (cost vs latency): long-tail popularity → PUSH the head (popular titles,
          common renditions, first segments) off-peak by predicted regional demand;
          PULL the long tail on demand via shield, evict when cold
Side:     metadata DB + cache; search = derived index via CDC; recommendations =
          candidates → ranking → re-ranking (also drives pre-positioning)
Counts:   client batching → Kafka → stream aggregation → one update per video per window;
          sharded counters; HyperLogLog uniques; rounded display; billing counts by batch
Monitor:  start-up time, rebuffering, bitrate, CDN hit ratio, origin egress,
          upload-to-watchable time, cost per view
```

### Before/after: how an answer sounds

**Before**

> "We store videos in S3, put a CDN in front, and transcode them after upload."

The interviewer will ask, "What decides which videos sit on the CDN, and how quickly can a 3-hour upload be watched?"

**After**

> "Uploads are split at keyframes and transcoded in parallel, with low resolutions published first, so even a 3-hour video is watchable within minutes. CDN placement follows popularity: predictable hits and their common renditions are pushed to edges and ISP caches off-peak, while the long tail is pulled through an origin shield, which keeps first-view latency low where it matters most without paying to store rarely watched videos everywhere."

### Remember this

- Interviewers judge video streaming on **pipeline, ABR, CDN strategy and cost**.
- Pace: **5, 5, 10, 15, 10** minutes. Deep dives: **transcoding DAG**, **ABR**, **CDN + key trade-off**.
- Commonly missed: **origin shield, ISP caches, per-segment/rendition decisions, low resolutions first, idempotent tasks, spot instances, codecs by popularity, display vs billing counts**.
- Keep the **key trade-off** as one memorised paragraph.

### Quick self-check

Netflix and YouTube both stream video, yet their CDN strategies differ. Why?

*(Answer: **Netflix** has a **curated, relatively small catalogue** with **predictable** demand (new releases, series, regional tastes), so it can **push** most popular content to **ISP-embedded Open Connect appliances** off-peak every night, serving the vast majority of traffic locally. **YouTube** has a **gigantic, constantly growing user-generated catalogue** (hundreds of hours uploaded per minute) with an extreme **long tail** and **unpredictable virality**, so it relies much more on **pull-based caching** through edge and shield layers, reacting to view velocity, while still pre-positioning what's clearly popular. Same cost-latency trade-off, different catalogue shape.)*

## Day 25 Wrap-up

### Day 25 is complete

You've covered the video streaming case study:

1. Requirements, estimates and the high-level design (upload path and watch path)
2. The upload pipeline, chunked parallel transcoding, bitrate ladders and codecs, and adaptive bitrate streaming
3. CDN strategy and the key trade-off (cost vs latency), metadata, search, recommendations, and view counts at scale
4. The 40-minute answer, comparing with references, cost levers, failures, a self-review checklist, and a model one-page summary

### Practice for today (the Week 4 rhythm, 2 hours)

- **15 min:** read the problem again and write down your own requirements and numbers.
- **45 min:** design video streaming **on paper, without looking**, covering:
    - The upload pipeline: chunked upload, object storage, queue, transcoding workers
    - Multiple resolutions and formats, and adaptive bitrate streaming (HLS/DASH idea)
    - CDN strategy: popular vs long-tail content, edge caching
    - Metadata store, search, and recommendations at a high level
    - View counts at scale: batching and approximate counting
- **30 min:** compare with a reference solution (Alex Xu, Hello Interview, or ByteByteGo) and with Concepts 1 and 2 here. List what you **missed**.
- **30 min:** write your own **one-page summary** with the key trade-offs.

### You're done with Day 25 when

You can explain the cost vs latency trade-off when deciding what content lives on the CDN.
