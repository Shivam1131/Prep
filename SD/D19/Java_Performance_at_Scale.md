# System Design Study Notes

**Day 19: Java Performance at Scale**

## Syllabus for Day 19: Java Performance at Scale

This is home ground for you. With a Java background, interviewers will expect you to go **deeper than most candidates** when performance comes up: why a Spring Boot service falls over at 1,000 requests per second, how big the thread pool and HikariCP pool should be, what virtual threads really change, and how you'd find the problem with real tools. Today turns experience into clear, structured answers.

Each day follows the same 2-hour split: 45 min learn, 45 min practice, 30 min notes.

### Topics

- Where Java systems actually bottleneck: CPU, memory, GC, threads, connection pools, slow downstream calls
- JVM memory layout and GC basics (G1, ZGC): pauses and throughput
- Thread pool sizing: CPU-bound vs IO-bound
- Connection pool sizing (HikariCP) and why bigger isn't better
- Virtual threads (Java 21): what they fix and what they don't
- Blocking vs non-blocking IO, reactive vs virtual threads trade-off
- Profiling approach: metrics first, then thread dumps, heap dumps, flame graphs
- Common pitfalls: N+1 queries, unbounded queues, large payloads, synchronous chains

### Practice

- A service handles 200 RPS fine but collapses at 1,000 RPS. List your investigation steps in order.
- Size the thread pool and DB pool for a service that makes one DB call and one HTTP call per request.

### You're done when

You can tell a CPU-bound problem from an IO-bound one and fix each differently.

## Concept 1: Where Java Systems Actually Bottleneck

### The idea in one line

A Java service slows down because some **resource runs out first**: **CPU** (too much computation), **memory and GC** (too many objects, long pauses), **threads** (all busy or waiting), **connection pools** (requests queue for a connection), or **slow downstream calls** (the database or another service). Most real-world problems are **waiting**, not computing. Finding **which** resource is exhausted decides the fix, and today's "done when" is telling **CPU-bound** from **IO-bound**.

### Simple example: a restaurant kitchen

A restaurant can't serve more customers. Why?

- **CPU-bound:** the **chefs are flat out cooking** every second. More orders can only be served with **more chefs** or **simpler recipes**.
- **IO-bound:** the chefs are mostly **standing around waiting**: for the delivery van, for the one shared oven, for the waiter to bring plates. Hiring more chefs doesn't help; they'd just **wait too**. You need a **faster supplier**, a **bigger oven**, or chefs who **start another dish while waiting**.
- **Memory/GC:** the kitchen is so cluttered with dirty pans that every so often **everyone stops** to clear up.
- **Pool exhaustion:** there are only **10 plates**, so finished meals wait for a plate to come back.

### The usual suspects

| Bottleneck | Symptoms | Typical causes |
|---|---|---|
| **CPU** | CPU near 100% (or **throttled** in a container), latency rises with load, thread dumps show threads **RUNNABLE** in your code | Heavy computation, inefficient algorithms, JSON (de)serialisation of big payloads, regex, logging, crypto, too much GC |
| **Memory / GC** | Frequent or long **GC pauses**, rising heap after GC, `OutOfMemoryError`, latency spikes at regular intervals | Too many short-lived objects (allocation rate), memory leaks (caches without limits, listeners), huge objects, heap too small |
| **Threads** | All request threads busy, requests **queue** before being handled, CPU **low**, thread dumps show threads **WAITING / TIMED_WAITING / BLOCKED** | Blocking IO with too few threads, lock contention (`synchronized` hot spots), deadlocks |
| **Connection pools** | **Pool wait time** rising, "Connection is not available, request timed out" (HikariCP), DB itself may be fine | Pool too small for the IO wait, connections held too long (remote calls inside transactions), leaks |
| **Slow downstream** | Your service's latency follows a dependency's latency, threads waiting on sockets | Slow DB queries, missing indexes, a slow service or third-party API, no timeouts |
| **Network / payload** | High bytes transferred, serialisation cost, GC from large buffers | Huge responses, no pagination, no compression |
| **Locks and contention** | Throughput doesn't grow with threads, threads **BLOCKED** on the same monitor | Synchronized singletons, shared caches with global locks, DB row locks |

**In most business services (REST + database + other services), the bottleneck is waiting on IO or a pool, not CPU.** Low CPU with high latency is the classic sign.

### CPU-bound vs IO-bound

|   | CPU-bound | IO-bound |
|---|---|---|
| Time is spent... | **Computing** on the CPU | **Waiting**: database, HTTP calls, disk, locks, pools |
| CPU utilisation | **High** (near 100% of available cores, or throttled) | **Low to moderate**, even when slow |
| Thread states in a dump | Mostly **RUNNABLE**, inside your own methods | Mostly **WAITING / TIMED_WAITING** (socket reads, pool waits), or **BLOCKED** on locks |
| Flame graph (CPU profile) | Wide stacks in your code or libraries (JSON, regex, hashing) | **Not much CPU time**: use a **wall-clock** profile to see waiting |
| Adding threads | **Hurts** beyond the number of cores (context switching) | **Helps** up to the limit of the downstream resource |
| Latency vs load | Rises steadily as cores saturate | Rises sharply when a pool or downstream saturates |
| Example | Image resizing, PDF generation, pricing calculations over big catalogues, encryption | A typical Spring service: one DB query + one HTTP call per request |

### Today's "done when": telling them apart and fixing each differently

#### How to tell

| Step | CPU-bound points to | IO-bound points to |
|---|---|---|
| 1. **CPU metrics** (`process_cpu_usage`, container CPU, **throttling**) | High / throttled | Low or moderate |
| 2. **Thread states** (thread dump, `jvm_threads_states`) | RUNNABLE in app code | WAITING/TIMED_WAITING on sockets, pools, futures; BLOCKED on locks |
| 3. **Pool metrics** (HikariCP pending, executor queue) | Normal | **Pending/queued rising** |
| 4. **Dependency latency** (traces, client metrics) | Normal | **Rising** (DB, HTTP calls) |
| 5. **Profiler** (async-profiler/JFR) | CPU flame graph shows hot methods | Wall-clock profile shows time in socket reads, `LockSupport.park`, `getConnection` |
| 6. **GC metrics** | GC can be the CPU consumer | GC usually normal |

#### How to fix

| CPU-bound fixes | IO-bound fixes |
|---|---|
| **Profile and optimise hot code**: better algorithms, avoid repeated work, faster libraries | **Make the slow thing faster**: add indexes, fix slow queries, cache results (Day 6) |
| **Reduce allocation** (less GC CPU): reuse buffers, avoid needless object creation | **Do less waiting per request**: batch calls, fix **N+1**, parallelise independent calls |
| **Cache computed results** | **Right-size pools** to match concurrency (Concepts 3, 4) without overloading the DB |
| **Scale out / up**: more pods, more cores (it's truly a capacity problem) | **Virtual threads** or **non-blocking IO** so waiting doesn't tie up platform threads (Concepts 5, 6) |
| **Limit CPU-heavy work** with a bounded pool sized to cores, and move it **off the request path** (async jobs) | **Timeouts, bulkheads, circuit breakers** so one slow dependency can't stall everything (Day 13) |
| **Remove CPU throttling**: set realistic CPU requests, avoid tight CPU limits | **Don't hold connections while waiting** on other calls (no remote calls inside transactions) |
| Keep thread count **≈ number of cores** for CPU work | Use **async/queues** for work that doesn't need to finish before replying |

**The key difference:** for **CPU-bound** work, **more threads make it worse**; you need **less work or more cores**. For **IO-bound** work, **more concurrency helps** (up to the downstream's limit), and the real fix is usually **making the wait shorter or not waiting at all**.

#### How to say it in an interview

> "First I check CPU. If CPU is near 100% or throttled and thread dumps show threads RUNNABLE in our code, it's CPU-bound: I'd take a CPU flame graph with async-profiler, optimise the hot paths, reduce allocation, cache expensive results, keep CPU-heavy work in a pool sized to the core count, and scale out. If CPU is low but latency is high, and threads are waiting on sockets or HikariCP's getConnection, it's IO-bound: adding cores won't help. I'd look at traces for the slow dependency, fix slow queries or add caching, remove N+1 calls, size the pools to the real concurrency without overloading the database, add timeouts and bulkheads, and consider virtual threads so waiting doesn't consume platform threads."

### Before/after: how an answer sounds

**Before**

> "The service is slow, so we'll add more pods and increase the thread pool."

The interviewer will ask, "CPU is at 30%. Will more pods and threads help, or make the database worse?"

**After**

> "With CPU at 30% and high latency, it's almost certainly IO-bound, so more threads and pods would mostly add more waiting, and more database connections could overload the database. I'd confirm with thread dumps and HikariCP's pending-connections metric, then use traces to find the slow call: a missing index, an N+1 pattern, or a slow downstream service. The fix is to shorten or remove that wait, then size the pools from the measured latency."

### Remember this

- Bottlenecks: **CPU, memory/GC, threads, connection pools, slow downstream, payload size, locks**.
- Most business services are **IO-bound**: **low CPU, high latency**, threads **waiting**.
- **CPU-bound:** high CPU, RUNNABLE threads, hot methods in a **CPU flame graph**. Fix: **less work, less allocation, caching, cores ≈ threads, scale out**.
- **IO-bound:** low CPU, WAITING threads, **pool waits**, slow dependencies. Fix: **faster/fewer waits, caching, batching, pool sizing, timeouts and bulkheads, virtual threads**.
- For CPU-bound work, **more threads hurt**. For IO-bound work, more concurrency helps **up to the downstream's limit**.

### Quick self-check

A report-generation endpoint shows CPU at 98% on all pods, and thread dumps show most threads RUNNABLE inside a PDF library and Jackson serialisation. The team proposes raising Tomcat's max threads from 200 to 800. Will it help? What would you do?

*(Answer: No. It's **CPU-bound**: the cores are already saturated, so 800 threads only add **context switching**, memory use and longer queues, making latency **worse**. Instead: **profile** (CPU flame graph) to find the hottest code; **reduce work** (smaller documents, stream output instead of building huge objects, avoid serialising the same data repeatedly, faster serialisation settings); **cache** reports that are requested repeatedly; move report generation **off the request path** to an **async job** with a **bounded worker pool sized to the CPU count**, returning 202 and a download link; and **scale out** those workers if demand is real.)*

## Concept 2: JVM Memory Layout and GC Basics (G1, ZGC)

### The idea in one line

The JVM stores objects on the **heap**, which is split into a **young generation** (new, mostly short-lived objects) and an **old generation** (long-lived objects). The **garbage collector** frees memory from dead objects, trading **pause times** (how long the application stops) against **throughput** (how much CPU goes to GC rather than your code). **G1** is the balanced default; **ZGC** keeps pauses **under a millisecond** even on huge heaps, at the cost of some extra CPU and memory.

### Simple example: cleaning an office

- **Young generation:** the **desks**, covered in coffee cups and sticky notes that are thrown away within hours. Cleaners sweep them **often** and **quickly**, because almost everything there is rubbish.
- **Old generation:** the **filing cabinets**, holding documents kept for years. They're cleaned **rarely**, and a full clean-out is a big job.
- **Stop-the-world pause:** the cleaner says "**everyone stop working** while I clean." Short for desks, long for the whole building.
- **Concurrent collector (ZGC):** cleaners work **while people keep working**, only pausing everyone for a moment or two.

### JVM memory layout

```
┌──────────────────────────── JVM process memory ────────────────────────────┐
│  HEAP (-Xms / -Xmx, or MaxRAMPercentage)                                   │
│   ┌──────────── Young generation ────────────┐ ┌──── Old generation ────┐  │
│   │  Eden (new objects) │ Survivor │ Survivor │ │ long-lived objects     │  │
│   └──────────────────────────────────────────┘ └────────────────────────┘  │
│  NON-HEAP                                                                  │
│   Metaspace (class metadata) │ Thread stacks (~512 KB-1 MB per platform    │
│   thread) │ Code cache (JIT) │ Direct/NIO buffers (Netty, Kafka) │ GC data  │
└────────────────────────────────────────────────────────────────────────────┘
```

| Area | Holds | Common problems |
|---|---|---|
| **Eden** | Newly created objects | High **allocation rate** → frequent young GCs |
| **Survivor spaces** | Objects that survived a young GC or two |   |
| **Old generation** | Objects that lived long enough to be **promoted** | **Leaks** fill it; long **full GCs** |
| **Metaspace** | Class metadata | Leaks from dynamic class generation, redeploys |
| **Thread stacks** | One stack per **platform** thread | Thousands of threads = lots of memory |
| **Direct buffers** | Off-heap IO buffers | Not visible in heap metrics. Can trigger container **OOM kills** |

**The generational hypothesis:** most objects **die young** (request objects, DTOs, temporary strings). Collecting the young generation often and cheaply is efficient.

### How GC works (concept level)

| Step | Meaning |
|---|---|
| **Mark** | Find all objects still **reachable** from roots (thread stacks, static fields) |
| **Sweep / evacuate** | Reclaim dead objects. Modern collectors **copy** live objects to fresh regions (compaction), freeing whole regions |
| **Stop-the-world (STW) pause** | Application threads are **stopped** while part of the work happens |
| **Concurrent phases** | Work done **while the application runs** (uses extra CPU) |

| GC event | What happens | Typical cost |
|---|---|---|
| **Young (minor) GC** | Collect Eden + survivors, promote survivors to old | Short pauses (ms to tens of ms with G1) |
| **Mixed GC** (G1) | Young + some old regions with the most garbage | Short pauses |
| **Full GC** | Collect **everything**, usually single-threaded fallback in trouble | **Long** pauses (seconds on big heaps). A warning sign |

### The collectors worth knowing

| Collector | Goal | Pauses | Notes |
|---|---|---|---|
| **G1** (default since Java 9) | **Balanced**: predictable pauses with good throughput | Target via `-XX:MaxGCPauseMillis` (default **200 ms**); often tens of ms | Heap split into **regions**. Good default for most services with heaps of a few GB to tens of GB |
| **ZGC** (production-ready since Java 15; **generational** since Java 21) | **Ultra-low latency** | **Sub-millisecond**, almost independent of heap size (even TB heaps) | Concurrent compaction. Uses somewhat more CPU and memory. Java 21: `-XX:+UseZGC -XX:+ZGenerational` (generational is the default in Java 23+) |
| **Shenandoah** | Low latency | Very short | Similar goals to ZGC (in OpenJDK builds from Red Hat and others) |
| **Parallel GC** | **Maximum throughput** | Longer pauses | Batch jobs where pauses don't matter |
| **Serial GC** | Tiny heaps, single core | Pauses | Small containers, CLIs |

#### Pause time vs throughput

|   | Low pause (ZGC, Shenandoah) | High throughput (Parallel) | Balanced (G1) |
|---|---|---|---|
| Best for | Latency-sensitive APIs, trading, large heaps | Batch processing, ETL | **Most web services** |
| Cost | More CPU and memory overhead | Long pauses | Moderate pauses |

### GC problems and what they look like

| Problem | Symptoms | Fix |
|---|---|---|
| **High allocation rate** | Very frequent young GCs, GC CPU high | Reduce garbage: avoid needless copies, stream large data, reuse buffers, avoid huge temporary collections |
| **Memory leak** | Old gen **after GC** keeps rising over hours/days, then OOM | **Heap dump** + analyse dominators (Eclipse MAT): unbounded caches, static maps, listeners not removed, ThreadLocals in pools |
| **Heap too small** | Constant GC, GC overhead, `OutOfMemoryError: Java heap space` | Increase heap (if the live set really needs it) |
| **Long pauses with G1** | p99 latency spikes matching GC pauses | Tune pause target, give more headroom, or switch to **ZGC** |
| **Humongous objects** (G1) | Objects larger than half a region (e.g. huge byte arrays) | Avoid giant arrays/strings, paginate, stream; or larger region size |
| **Container OOM kill** with a "fine" heap | Pod `OOMKilled`, no Java OOM | Non-heap memory: size the heap to ~70 to 75% of the container (`MaxRAMPercentage`), watch direct buffers and threads (Day 17) |

### Practical settings for a containerised service

```
JAVA_TOOL_OPTIONS="
  -XX:MaxRAMPercentage=75          # heap as % of container memory
  -XX:+UseG1GC                     # or: -XX:+UseZGC -XX:+ZGenerational (Java 21)
  -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps
  -Xlog:gc*:file=/logs/gc.log:time,uptime:filecount=5,filesize=20m
  -XX:+ExitOnOutOfMemoryError      # let Kubernetes restart a broken JVM
"
```

| Tip | Why |
|---|---|
| **Set** **`-Xms`** **=** **`-Xmx`** (or the same percentage) for servers | Avoids heap resizing at runtime |
| **Don't over-tune** | Modern G1 and ZGC defaults are good. Change one setting at a time and measure |
| **Monitor** `jvm_gc_pause_seconds`, heap after GC, allocation rate, GC CPU | Micrometer exposes these |
| **Choose ZGC when p99 latency matters** and heaps are large | Pauses stop being a latency factor |

### Before/after: how an answer sounds

**Before**

> "We'll give it a bigger heap so GC isn't a problem."

The interviewer will ask, "Bigger heap, longer full GCs? What's actually causing the pauses?"

**After**

> "I'd look at the GC logs and Micrometer's GC metrics first. If old-gen usage after GC keeps climbing, it's a leak, so I'd take a heap dump and find the dominator, often an unbounded cache. If young GCs are very frequent, the allocation rate is the problem, usually from large temporary objects or JSON processing. For a latency-sensitive API with an 8 GB heap where G1 pauses show up in p99, I'd try generational ZGC on Java 21, which keeps pauses under a millisecond, accepting a bit more CPU. Heap is set with MaxRAMPercentage at 75% so non-heap memory fits in the container."

### Remember this

- Heap = **young** (Eden + survivors) + **old**. Non-heap: **metaspace, thread stacks, code cache, direct buffers**.
- Most objects **die young**: young GCs are frequent and cheap. **Full GCs** are a warning sign.
- **G1:** balanced default, pause target ~200 ms. **ZGC:** **sub-ms pauses**, large heaps, a bit more CPU (generational in Java 21+). **Parallel:** throughput for batch.
- Problems: **allocation rate**, **leaks** (old gen after GC rising), **heap too small**, **humongous objects**, **container OOM** from non-heap memory.
- Containers: **`MaxRAMPercentage`** **~75%**, heap dump on OOM, GC logs, monitor GC pauses and heap after GC.

### Quick self-check

A service's p99 latency jumps from 80 ms to 1.5 s every few minutes. GC logs show G1 pauses of about 1.2 s at the same times, and the old generation after each GC is stable at 40% of the heap. Is this a leak? What would you do?

*(Answer: **Probably not a leak**: old-gen usage **after GC** is **stable**, so live data isn't growing. The pauses are likely from a **high allocation rate** or **large objects** causing long collections (for example **humongous** allocations of big arrays/strings, or evacuation failures when the heap has little headroom). Steps: read the **GC log** details (pause causes, humongous allocations, to-space exhausted); **reduce allocation** (stream large payloads, avoid huge temporary collections); give G1 more **headroom** or adjust region size; and if low latency matters, switch to **generational ZGC** (Java 21), which keeps pauses **sub-millisecond** regardless of heap size, at a small CPU cost.)*

## Concept 3: Thread Pool Sizing, CPU-Bound vs IO-Bound

### The idea in one line

The right number of threads depends on **what the threads spend their time doing**. For **CPU-bound** work, use about **one thread per core**: more just fight over the CPU. For **IO-bound** work, threads spend most of their time **waiting**, so you need **more threads** to keep the CPU busy, roughly **cores × (1 + wait time ÷ compute time)**, capped by what the **downstream** can handle. **Little's law** (concurrency = throughput × latency) tells you how many requests are in flight at once.

### Simple example: checkout tills and phone orders

- **CPU-bound: supermarket tills.** Each cashier is **busy the whole time** scanning items. With 4 tills, opening a 5th queue that shares the same 4 tills doesn't help: it just shuffles cashiers between queues. **Threads ≈ cores.**
- **IO-bound: a phone order desk.** Each assistant spends 1 minute talking and **9 minutes on hold** with the warehouse. One assistant can't keep busy; you need about **10 assistants per desk** so someone is always talking. But if the **warehouse** can only handle 20 calls at once, hiring 100 assistants just means 80 of them wait on hold even longer.

### Little's law

```
Concurrency (requests in flight) = Throughput (requests/second) × Latency (seconds)

Example: 500 requests/s × 0.2 s average = 100 requests in flight at any moment
```

That's the **minimum** number of threads (in a thread-per-request model) needed to serve the load. If you have fewer, requests **queue**; if the queue grows without limit, latency explodes.

### CPU-bound pools

```
threads ≈ number of CPU cores (sometimes cores + 1)
```

| Why not more? | Detail |
|---|---|
| **Context switching** | The OS keeps swapping threads on and off cores, wasting CPU |
| **Cache misses** | Each switch disturbs CPU caches |
| **Memory** | Each platform thread has a stack (~0.5 to 1 MB) |
| **No gain** | The cores are already 100% busy |

In Java: `Runtime.getRuntime().availableProcessors()` (container-aware since Java 10), a fixed pool, or the **ForkJoinPool common pool** for parallel streams (which defaults to cores − 1). **Don't run blocking IO on the common pool** or parallel streams: it starves other users of that pool.

### IO-bound pools

The classic formula (from the book Java Concurrency in Practice):

```
threads ≈ cores × target CPU utilisation × (1 + wait time / compute time)

Example: 4 cores, aim for 80% CPU, each task computes 10 ms and waits 90 ms
threads ≈ 4 × 0.8 × (1 + 90/10) = 4 × 0.8 × 10 = 32
```

Or, more practically, **from Little's law**:

```
threads ≈ peak throughput per instance × latency per request × headroom
Example: 200 req/s per pod × 0.1 s × 1.5 headroom = 30 threads
```

| Then cap it by... | Why |
|---|---|
| **Downstream limits** | If each request needs a DB connection and the pool has 10, 200 threads just wait for connections |
| **Memory** | Thousands of platform threads use lots of stack memory |
| **The dependency's own capacity** | Sending more concurrent calls to a slow service makes it slower (Day 13) |

### Pools in a typical Spring Boot service

| Pool | Default | What it does |
|---|---|---|
| **Tomcat request threads** (`server.tomcat.threads.max`) | **200** | One thread per in-flight request (blocking servlet model) |
| **Tomcat accept queue** (`server.tomcat.accept-count`) | 100 | Connections waiting when all threads are busy |
| **HikariCP** (`maximum-pool-size`) | **10** | DB connections (Concept 4) |
| **HTTP client connection pool** (Apache HttpClient, OkHttp, Reactor Netty) | Varies (often small per route, e.g. 5 per route for Apache HttpClient 4) | Connections to each downstream host |
| **`@Async`** **/** **`TaskExecutor`** | Spring Boot: 8 core threads, **unbounded queue** by default | Background tasks |
| **Kafka consumer threads** | Concurrency setting per listener | Bounded by partitions (Day 8) |
| **ForkJoinPool.commonPool** | cores − 1 | Parallel streams, `CompletableFuture` without an executor |

**Common mistake:** the HTTP client's per-host connection limit is **far lower** than Tomcat's 200 threads, so requests silently queue inside the client. Check **every** pool on the request path.

### Design rules for thread pools

| Rule | Why |
|---|---|
| **Separate pools by type of work** | CPU work and IO work need different sizes. A bulkhead per dependency (Day 13) |
| **Bounded queues** | An unbounded queue hides overload until memory runs out and latency is enormous (Concept 8) |
| **A rejection policy** | When full: reject fast (503), or `CallerRunsPolicy` to push back on the producer |
| **Name your threads** | Thread dumps become readable: `payments-http-12`, not `pool-7-thread-3` |
| **Monitor** active threads, queue size, rejections | `executor_active_threads`, `executor_queued_tasks` via Micrometer |
| **Propagate context** (trace IDs, security) | Use decorators/wrappers (Day 17) |
| **Never block inside a small shared pool** | E.g. blocking calls in Netty event loops or the common pool |

```
ThreadPoolExecutor ioPool = new ThreadPoolExecutor(
    30, 30,                                   // fixed size from Little's law
    0L, TimeUnit.MILLISECONDS,
    new ArrayBlockingQueue<>(100),            // bounded queue
    new ThreadFactoryBuilder().setNameFormat("pricing-io-%d").build(),
    new ThreadPoolExecutor.AbortPolicy());    // reject when full → fast 503
```

### Before/after: how an answer sounds

**Before**

> "We'll set the thread pool to 500 to handle more traffic."

The interviewer will ask, "Is the work CPU-bound or IO-bound? And what happens to the database when 500 threads hit it?"

**After**

> "It depends on the work. For the CPU-heavy pricing calculation, I'd use a fixed pool equal to the core count, with a bounded queue, because more threads only add context switching. For request handling, which is IO-bound, I'd size from Little's law: 200 requests a second per pod at 100 milliseconds is 20 in flight, so around 30 threads with headroom, and the same numbers size the HTTP client's per-host connections. Every pool on the path is bounded, named and monitored, and the database pool is sized separately from the database's capacity, not from the thread count."

### Remember this

- **Little's law:** concurrency = **throughput × latency**.
- **CPU-bound:** threads ≈ **cores**. More threads = context switching, no gain.
- **IO-bound:** threads ≈ **cores × (1 + wait/compute)**, or **throughput × latency × headroom**, **capped by downstream limits**.
- Check **every pool** on the path: Tomcat (200), HikariCP (10), HTTP client per-host limits, `@Async` executor, common pool.
- **Separate pools** per kind of work, **bounded queues**, rejection policy, **named** threads, **monitored**.

### Quick self-check

A service uses `list.parallelStream().map(id -> restClient.getPrice(id))` to fetch 50 prices per request in parallel. Under load, latency gets much worse, and other parts of the app that use parallel streams slow down too. Why?

*(Answer: **Parallel streams** run on the **ForkJoinPool common pool**, sized to **cores − 1** (say 3 on a 4-core pod) and **shared by the whole JVM**. Using it for **blocking HTTP calls** (IO-bound) means only 3 calls run at once, and those threads spend their time **waiting**, so every other parallel stream in the app is **starved** too. Fix: don't do blocking IO on the common pool. Use a **dedicated, bounded IO executor** (sized from Little's law and the pricing service's capacity) with `CompletableFuture.supplyAsync(..., ioExecutor)`, or **virtual threads** (Concept 5), and better still, a **batch** endpoint (`getPrices(ids)`) so it's one call instead of 50.)*

## Concept 4: Connection Pool Sizing (HikariCP), and Why Bigger Isn't Better

### The idea in one line

A connection pool keeps a set of **open database connections** for threads to borrow. It should be **just big enough** for the concurrency that actually needs the database, because the **database** has a limited number of cores and disks: past a point, more connections mean **more contention, not more throughput**. Small pools with **short connection hold times** usually beat big pools. Today's second practice sizes both pools for a real service.

### Simple example: a bank with four cashiers

A bank branch has **4 cashiers** (the database's CPU cores).

- With a queue system and **4 to 8 customers** at the counters at a time, cashiers are always busy and everyone is served efficiently.
- If the bank lets **100 customers** crowd the counters **at once**, each cashier keeps switching between customers mid-transaction, papers get mixed up, and everyone is served **more slowly**, even though "more people are being served at the same time."

The queue (the pool) isn't the problem. **Letting too many in at once** is.

### Why bigger isn't better

| Reason | Detail |
|---|---|
| **The database has limited CPU and IO** | A database server with 8 cores can only truly run about 8 queries at once. Extra active connections **wait inside the database** instead of in your pool |
| **Context switching and contention** | More concurrent queries → more lock contention, more buffer cache churn, more CPU switching |
| **Memory per connection** | PostgreSQL uses a **separate process** per connection (several MB each). Hundreds of connections waste memory |
| **Total connections across all pods** | 50 pods × 20 connections = **1,000** connections. PostgreSQL's default `max_connections` is 100 |
| **Hides the real problem** | A bigger pool masks slow queries or connections held too long |

HikariCP's own guidance, based on PostgreSQL's long-standing advice, gives a starting point for the **database as a whole**:

```
connections ≈ (database server cores × 2) + effective number of disks (spindles)
Example: 8-core database on SSDs → about 16 to 20 active connections in total
```

That number is for **all clients combined**, shared across every pod of every service using that database. Benchmarks often show a pool of ~10 handling thousands of short queries per second.

### How long connections are held matters most

```
Pool needed (per pod) ≈ requests/s per pod × time the connection is HELD (s) × headroom

Hold 10 ms: 200 req/s × 0.010 s = 2 connections busy on average
Hold 300 ms (an HTTP call inside the transaction!): 200 × 0.3 = 60 connections
```

**Holding a connection while doing something else** (calling another service, processing a file, waiting on a lock) is the most common reason pools "need" to be huge.

| Bad pattern | Fix |
|---|---|
| `@Transactional` method that calls another service in the middle | Do remote calls **before or after** the transaction. Keep transactions short |
| Open Session in View (Spring's `spring.jpa.open-in-view=true`, **on by default**) | Keeps a connection for the **whole web request**, including rendering. Set it to **false** |
| Long-running reports on the same pool | **Separate pool** (bulkhead, Day 13) or a read replica |
| Connection leaks (not closed) | Use try-with-resources / Spring templates. HikariCP **`leakDetectionThreshold`** logs leaks |

### HikariCP settings that matter

| Setting | Meaning | Guidance |
|---|---|---|
| `maximumPoolSize` | Max connections | Sized from **hold time × throughput**, within the **database's total budget** |
| `minimumIdle` | Idle connections kept | HikariCP recommends **= maximumPoolSize** (a fixed-size pool) for steady performance |
| `connectionTimeout` | How long a thread waits for a connection | Default **30 s** is far too long for an API. Use **~1 to 3 s** so overload fails fast |
| `maxLifetime` | Max age of a connection | A bit **shorter** than any DB or network timeout (e.g. 30 min) |
| `idleTimeout` | Retire idle connections (if minimumIdle < max) |   |
| `leakDetectionThreshold` | Log connections held longer than X | e.g. 10 to 30 s in non-prod, or carefully in prod |

**Metrics to watch** (Micrometer): `hikaricp_connections_active`, `_idle`, **`_pending`** (threads waiting), **`hikaricp_connections_acquire_seconds`** (wait time), `_usage_seconds` (hold time), `_timeout_total`.

**Pending > 0 for long periods** with the database itself **not** busy usually means **connections are held too long**. Pending with the database **busy** means the **database** is the bottleneck: fix queries, add replicas or caching, not more connections.

### When there are many pods: connection poolers

```
100 pods × 10 connections = 1,000 client connections
        → PgBouncer (transaction pooling) → 40 real PostgreSQL connections
```

| Tool | Use |
|---|---|
| **PgBouncer** (or RDS Proxy, pgcat, Odyssey) | Multiplexes many client connections onto a small number of server connections |
| **Transaction pooling mode** | A server connection is used only for the duration of a transaction. Note: session features (some prepared statements, `SET`, advisory locks) need care |

### Practice: size the thread pool and DB pool for a service with one DB call and one HTTP call per request

#### The service

```
Per request (measured averages at the target load):
  CPU work (parsing, mapping, JSON)   5 ms
  DB query (connection held)          10 ms
  HTTP call to Pricing service        80 ms   (p99 ≈ 250 ms)
  Total latency                       ~95 ms average

Target: 1,000 requests/s at peak across the service
Plan:   5 pods, so 200 requests/s per pod at peak
Database: PostgreSQL with 8 cores (SSD), also used by 2 other services
```

#### Step 1: is it CPU-bound or IO-bound?

```
Per request: 5 ms CPU, ~90 ms waiting  →  IO-bound (wait/compute ≈ 18)
CPU needed: 1,000 req/s × 5 ms = 5 CPU-seconds per second = 5 cores in total
            → 1 core per pod at 100%; plan ~2 cores per pod to run at ~50 to 60%
```

#### Step 2: request threads (per pod), from Little's law

```
In flight per pod = 200 req/s × 0.095 s ≈ 19 requests on average
Bursts and p99 (250 ms HTTP calls) raise this: 200 × 0.25 = 50 at worst
Thread pool ≈ 50 to 60 per pod (instead of Tomcat's default 200)
             with a bounded accept queue, so overload fails fast
```

Check with the formula: `cores × utilisation × (1 + wait/compute)` = 2 × 0.6 × (1 + 90/5) ≈ **23** for the average case; the extra headroom covers p99 latency and bursts.

#### Step 3: DB connections (per pod)

```
Connection held only for the DB call (not during the HTTP call!):
  200 req/s × 0.010 s = 2 connections busy on average
  with bursts and p99 query time (say 30 ms): 200 × 0.03 = 6
Pool ≈ 8 per pod (fixed size: minimumIdle = maximumPoolSize = 8)
Total for this service: 5 pods × 8 = 40 connections
```

**Check against the database's budget:** an 8-core database works best with roughly **16 to 20 actively running** queries. On average this service only has ~10 queries active (2 per pod × 5), so it fits, but 40 **open** connections plus two other services could exceed what's sensible. Options: use **PgBouncer**, or reduce to **5 per pod** (25 total) and verify the pending metric stays near zero under load tests.

#### Step 4: HTTP client connections (per pod)

```
Calls to Pricing in flight = 200 req/s × 0.08 s ≈ 16 (p99: 200 × 0.25 = 50)
HTTP client max connections to Pricing ≈ 50 per pod, with a 300 to 500 ms timeout,
a bulkhead and a circuit breaker (Day 13)
```

#### Step 5: the crucial design rule

**Don't hold the DB connection during the HTTP call.** If the code did both inside one `@Transactional` method:

```
Connection held = 10 ms + 80 ms = 90 ms  →  200 × 0.09 = 18 per pod (p99: 200 × 0.26 = 52)
Total: 5 pods × 52 = 260 connections   → far beyond what the database can run efficiently
```

Call Pricing **before** opening the transaction (or after it commits), so the connection is held only for the 10 ms query.

#### The answer, summarised

| Pool | Per pod | Reason |
|---|---|---|
| CPU | ~2 cores | 1,000 × 5 ms = 5 cores total, run at ~50% |
| Request threads | **~50 to 60** | Little's law with p99 headroom (IO-bound) |
| DB pool (HikariCP) | **5 to 8**, fixed | Connection held only 10 ms; fits the database's total budget |
| HTTP client to Pricing | **~50** | Little's law for the 80 ms call, p99 headroom; plus timeout, bulkhead, breaker |
| `connectionTimeout` | **1 to 2 s** | Fail fast under overload |
| `open-in-view` | **false** | Don't hold connections for the whole request |

Then **load test** at 1,000 req/s (and beyond), watching **pending connections, thread usage, p99 latency, and database CPU**, and adjust.

#### Or with virtual threads

With **virtual threads** (Concept 5), the request-thread number stops mattering: each request gets its own cheap virtual thread. But the **DB pool, HTTP client limits, timeouts and bulkheads** must stay exactly as above, because they protect the **downstream** systems.

### Before/after: how an answer sounds

**Before**

> "We get connection timeouts, so we'll raise HikariCP's pool from 10 to 100."

The interviewer will ask, "Across 20 pods, that's 2,000 connections. Can your database run that many queries at once?"

**After**

> "Pool size comes from how long connections are held. Each request holds a connection for a 10 ms query, so at 200 requests a second per pod that's about 2 busy on average and around 6 at peak, so I'd use a fixed pool of 8 per pod, 40 in total, which fits an 8-core database that runs best with about 16 to 20 active queries. The timeouts usually mean connections are held too long, so I'd check that the HTTP call to Pricing happens outside the transaction and that open-in-view is off, and set connectionTimeout to about a second so overload fails fast. If more pods are needed, PgBouncer keeps the database's real connection count small."

### Remember this

- **Bigger isn't better:** the **database's** cores and disks limit real concurrency. Extra connections add contention and memory.
- Starting point for the whole database: **(cores × 2) + disks** active connections, shared by **all** clients.
- Pool per pod ≈ **throughput × connection hold time × headroom**. **Hold time** is the lever.
- Never hold a connection during **remote calls**; turn **`open-in-view`** **off**; separate pools for reports.
- HikariCP: **fixed-size** pool, **short** **`connectionTimeout`** (1 to 3 s), `maxLifetime` below DB/network timeouts, **leak detection**. Watch **pending** and **acquire time**.
- Many pods: **PgBouncer / RDS Proxy**.
- Practice answer: **~2 cores, ~50 to 60 threads, 5 to 8 DB connections, ~50 HTTP connections per pod**, then **load test**.

### Quick self-check

During a load test, HikariCP shows 10 active connections and 150 pending, but the database's CPU is only 15% and queries take 5 ms. What's most likely going on, and what would you check?

*(Answer: The database is **idle**, so it isn't the bottleneck: connections are being **held much longer than the 5 ms queries**. Likely causes: **remote calls or slow work inside** **`@Transactional`** **methods**, **open-session-in-view** keeping a connection for the whole request, **connection leaks**, or long **lock waits**. Check HikariCP's **usage (hold) time** metric, enable **`leakDetectionThreshold`**, review transaction boundaries in the code, take a **thread dump** to see what threads holding connections are doing (e.g. waiting on an HTTP response), and set `spring.jpa.open-in-view=false`. Fix the hold time rather than enlarging the pool.)*

## Concept 5: Virtual Threads (Java 21), What They Fix and What They Don't

### The idea in one line

**Virtual threads** (Project Loom, final in **Java 21**) are threads managed by the **JVM**, not the operating system. They're so cheap that you can have **millions**, and when one **blocks on IO**, the JVM **unmounts** it from its carrier thread, so the OS thread is free for other work. They make the simple **thread-per-request, blocking** style scale like asynchronous code for **IO-bound** work. They don't make **CPU-bound** work faster, and they don't remove the need to protect **downstream limits**.

### Simple example: taxis and passengers

- **Platform threads = taxis with their own driver.** Each passenger (request) gets a taxi for the **whole trip**, including when the passenger pops into a shop for 20 minutes (blocking IO). The taxi just **waits outside**. With 200 taxis, only 200 passengers can be served, even if most taxis are parked waiting.
- **Virtual threads = passengers with tickets, and a small pool of drivers.** When a passenger goes into a shop, the driver **drops them off and serves someone else**. When the passenger comes out, **any free driver** picks them up and continues. A handful of drivers (carrier threads, about one per core) can serve **thousands** of passengers.

But if every passenger wants to go to the **same small car park** (the database with 20 spaces), having thousands of passengers on the move doesn't create more spaces.

### How they work

| Concept | Detail |
|---|---|
| **Platform thread** | Wraps an **OS thread**. Expensive: ~1 MB stack reservation, OS scheduling, creation cost. Typically hundreds to a few thousand per JVM |
| **Virtual thread** | A lightweight Java object with a small, growable stack on the heap. Created in microseconds. **Millions** are possible |
| **Carrier threads** | A small **ForkJoinPool** of platform threads (≈ number of cores) that **run** virtual threads |
| **Mounting / unmounting** | When a virtual thread blocks on supported IO (sockets, `Thread.sleep`, `BlockingQueue`, `ReentrantLock`...), it's **unmounted**, freeing the carrier. When the IO completes, it's **remounted** on any carrier |

```
// Create directly
Thread.ofVirtual().start(() -> handle(request));

// An executor with one new virtual thread per task (don't pool virtual threads)
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<Price> price = executor.submit(() -> pricing.get(id));
    Future<Stock> stock = executor.submit(() -> inventory.get(id));
    return new ProductView(price.get(), stock.get());
}
```

**Spring Boot 3.2+:** one property runs Tomcat request handling, `@Async`, scheduled tasks and more on virtual threads:

```
spring.threads.virtual.enabled=true
```

### What virtual threads fix

| Problem | How virtual threads help |
|---|---|
| **Thread-pool exhaustion in IO-bound services** | Every request can have its own thread; waiting no longer ties up a scarce OS thread |
| **Having to size request thread pools** | Mostly goes away: no "200 threads" ceiling |
| **Complex async/reactive code just for scalability** | Write **simple, blocking, readable** code (JDBC, RestClient) and still handle high concurrency |
| **Fan-out calls** | Start a virtual thread per parallel call without worrying about pool sizes |
| **Readable stack traces and debugging** | Ordinary sequential code, ordinary stack traces (unlike reactive chains) |
| **Memory of many waiting threads** | Small, heap-allocated stacks |

### What virtual threads don't fix

| Not fixed | Why |
|---|---|
| **CPU-bound work** | Virtual threads still run on the **same cores**. Ten thousand of them computing just queue for the CPU. Use a bounded pool sized to cores |
| **Downstream limits** | Now **10,000** requests can try to use a **10-connection** HikariCP pool or a fragile service at once. **Connection pools, semaphores (bulkheads), rate limits, timeouts** are **more** important |
| **Slow dependencies** | A 2-second query is still 2 seconds. Users still wait |
| **Memory per request** | If each request holds big objects, 10,000 concurrent requests need 10,000 × that memory |
| **Unbounded load** | Without limits, a spike creates huge numbers of in-flight requests. You still need **load shedding** and backpressure (Day 13) |
| **Bad code** | N+1 queries, large payloads and lock contention are unchanged |

### Pitfalls

| Pitfall | Detail | What to do |
|---|---|---|
| **Pinning** | A virtual thread **can't unmount** while blocking inside a **`synchronized`** block or method (in Java 21 to 23), or during native calls. It holds its carrier thread, and with only ~cores carriers, the app can **stall** | Prefer **`ReentrantLock`** over `synchronized` around blocking IO in hot paths. Detect with **`-Djdk.tracePinnedThreads=full`** (Java 21) or JFR events. **Java 24 (JEP 491)** removed pinning for `synchronized` |
| **Pooling virtual threads** | Defeats the purpose. They're meant to be **created per task** | Use `newVirtualThreadPerTaskExecutor()`; limit concurrency with a **Semaphore**, not a pool size |
| **ThreadLocal-heavy code** | Millions of threads × big ThreadLocal caches = memory blow-up | Avoid caching expensive objects in ThreadLocals. Look at **ScopedValue** (preview, then finalised in later releases) |
| **Libraries that block in native code or use** **`synchronized`** **internally** | Older JDBC drivers and libraries may pin | Upgrade drivers (many have been updated for Loom), test under load |
| **CPU-heavy tasks on virtual threads** | They monopolise carriers and hurt fairness for IO tasks | Run CPU-heavy work on a **separate bounded platform-thread pool** |

#### Limiting concurrency with virtual threads

```
private final Semaphore pricingLimit = new Semaphore(50);   // bulkhead for Pricing

Price getPrice(String id) throws InterruptedException {
    if (!pricingLimit.tryAcquire(100, TimeUnit.MILLISECONDS)) {
        throw new ServiceBusyException("pricing");             // fail fast → fallback
    }
    try {
        return pricingClient.get(id);                          // blocking call, cheap now
    } finally {
        pricingLimit.release();
    }
}
```

### Structured concurrency (preview)

**Structured concurrency** (`StructuredTaskScope`, a **preview** API in Java 21 and later releases) treats a group of subtasks as **one unit**: if one fails, the others are **cancelled**, and the parent waits for all of them. It pairs naturally with virtual threads for fan-out calls. Mention it as "coming," not as a production default.

### Before/after: how an answer sounds

**Before**

> "We'll switch to virtual threads, so we can handle unlimited traffic."

The interviewer will ask, "What happens to your 10-connection database pool when 20,000 virtual threads want it at once?"

**After**

> "Our service is IO-bound, so on Java 21 with Spring Boot 3.2 I'd enable virtual threads: every request gets its own thread, the 200-thread Tomcat limit stops being the bottleneck, and the code stays simple blocking JDBC and RestClient. But virtual threads only remove the thread limit; the database pool, the HTTP client's connection limits, semaphores as bulkheads around each dependency, timeouts and load shedding all stay, because now far more requests can reach those resources at once. CPU-heavy work stays on a separate pool sized to the cores, and I'd check for pinning from synchronized blocks around IO with JFR, or move to Java 24 where that's fixed."

### Remember this

- **Virtual threads:** JVM-managed, **cheap (millions)**, **unmount on blocking IO**, run on ~cores **carrier** threads. Final in **Java 21**. Spring Boot: `spring.threads.virtual.enabled=true`.
- **Fix:** thread-pool exhaustion in **IO-bound** services, request-pool sizing, the need for reactive code **just for scale**, readable fan-out.
- **Don't fix:** **CPU-bound** work, **downstream limits** (DB pools, fragile services), slow dependencies, memory per request, unbounded load, bad code.
- **Limit concurrency with semaphores/bulkheads**, not thread pools. **Don't pool** virtual threads.
- Watch for **pinning** (`synchronized` + blocking IO in Java 21 to 23; fixed in Java 24), heavy **ThreadLocals**, old libraries.

### Quick self-check

After enabling virtual threads, a service handles far more concurrent requests, but under a traffic spike the database becomes overloaded and HikariCP throws "Connection is not available" errors for most requests. What happened, and what would you change?

*(Answer: Virtual threads removed the **200-thread ceiling** that was silently acting as a **concurrency limit**. Now thousands of requests reach the **database pool** at the same time, so most **wait** for a connection and time out, and the database is pushed to its limit. Fix: keep the **DB pool sized to the database's capacity** (don't just enlarge it), add an explicit **concurrency limit** (a **Semaphore**/bulkhead or rate limit) in front of database-heavy operations, set short **`connectionTimeout`** and request **timeouts**, add **load shedding** (reject early with 503 under overload), and reduce per-request DB time (indexes, caching, shorter transactions).)*

## Concept 6: Blocking vs Non-Blocking IO, Reactive vs Virtual Threads

### The idea in one line

With **blocking IO**, a thread **waits** for each IO operation to finish. With **non-blocking IO**, a few **event-loop** threads start many operations and are **notified** when results are ready, so no thread sits idle. **Reactive** frameworks (Spring WebFlux, Project Reactor) build on non-blocking IO to handle huge concurrency with few threads, at the cost of **harder code**. **Virtual threads** give similar scalability for most IO-bound services while keeping **simple blocking code**. The choice now depends on **streaming and backpressure needs**, existing code, and team skills.

### Simple example: a waiter in a restaurant

- **Blocking:** a waiter takes your order to the kitchen and **stands there** until the food is ready, then brings it. To serve 100 tables at once, you need 100 waiters.
- **Non-blocking:** a waiter takes your order to the kitchen, **leaves a ticket**, and goes to serve other tables. When a bell rings ("table 7 ready"), any waiter picks it up. **Four waiters** handle 100 tables. But the kitchen and waiters must follow a strict system of tickets and bells, which is harder to organise.
- **Virtual threads:** each table has its **own "virtual waiter,"** who appears to stand in the kitchen waiting, but actually **turns into a ticket** while waiting and comes back to life when the food's ready. The **simple** "one waiter per table" story, with the **efficiency** of the ticket system.

### Blocking IO (thread per request)

```
Request → thread T1:  query DB ...(waits 20 ms)... call API ...(waits 80 ms)... respond
          T1 is occupied for the whole 100 ms, doing almost nothing
```

| Pros | Cons |
|---|---|
| **Simple**, sequential code | With **platform threads**, concurrency limited by thread count |
| Easy debugging, readable stack traces | Memory for many threads |
| Works with **JDBC**, JPA, most libraries | Thread-pool exhaustion under slow dependencies |

### Non-blocking IO and the event loop

```
Event-loop thread (one per core):
  start DB query for req 1 → start API call for req 2 → handle result for req 7 →
  start DB query for req 3 → handle result for req 1 → ... never waits
```

| Pros | Cons |
|---|---|
| **Very high concurrency** with few threads | **Never block** an event-loop thread: one blocking call stalls everything on that loop |
| Low memory per connection | Needs **non-blocking libraries all the way down** (R2DBC instead of JDBC, reactive HTTP clients, reactive Kafka) |
| Natural for **streaming** and many idle connections (WebSockets, SSE) | Code becomes **callbacks or reactive chains**: harder to write, read, debug |

Netty, Vert.x, Node.js and Spring WebFlux (on Netty) use this model.

### Reactive programming (Spring WebFlux, Project Reactor)

```
public Mono<ProductView> product(String id) {
    return Mono.zip(
            catalogue.get(id),                       // non-blocking WebClient
            pricing.get(id).timeout(Duration.ofMillis(300))
                           .onErrorResume(e -> Mono.just(Price.unknown())),
            stockRepo.findBySku(id))                 // R2DBC, non-blocking
        .map(t -> ProductView.of(t.getT1(), t.getT2(), t.getT3()));
}
```

| Strengths | Weaknesses |
|---|---|
| **Backpressure** built in (Reactive Streams): consumers signal how much they can take | **Steep learning curve**: operators, schedulers, hot vs cold publishers |
| Excellent for **streaming** data, SSE, WebSockets, gateways and proxies | **Debugging**: stack traces show framework internals, not your logic |
| Efficient composition of many async calls, timeouts, retries | **One blocking call** (a JDBC call, a `block()`) can freeze an event loop |
| Very high concurrency with little memory | Needs reactive drivers everywhere; JPA/Hibernate classic isn't reactive |
|   | Context (security, tracing, MDC) needs special handling |

### Reactive vs virtual threads

|   | Reactive (WebFlux) | Virtual threads (Spring MVC on Java 21) |
|---|---|---|
| Programming style | Reactive chains (`Mono`, `Flux`) | **Plain blocking code** |
| Libraries | Need **non-blocking** ones (R2DBC, WebClient, reactive drivers) | **Existing** blocking ones (JDBC, JPA, RestClient) |
| Scalability for IO-bound request/response | Excellent | **Excellent** (similar in most services) |
| **Backpressure and streaming** | **Built in** | Must be built yourself (bounded queues, semaphores) |
| CPU-bound work | No help | No help |
| Debugging and readability | Harder | **Easier** |
| Team learning cost | High | Low |
| Maturity | Many years in production | Newer (Java 21, 2023), improving (pinning fixed in Java 24) |
| Downstream protection | Still needed | **Still needed** |

#### When to choose which

| Choose virtual threads + blocking code when... | Choose reactive when... |
|---|---|
| A typical **request/response** service: REST + database + a few HTTP calls | **Streaming**: SSE, WebSockets, large data streams, long-lived connections |
| You use **JPA/JDBC** and want to keep it | You need **backpressure** end to end |
| You want **simple, maintainable** code and an easier team | **Gateways/proxies** handling huge numbers of connections (Spring Cloud Gateway is reactive) |
| Migrating an existing Spring MVC app | The team is already fluent and the codebase is already reactive |
|   | You compose **many** concurrent async operations with rich operators |

**A practical summary for interviews:** "For new request/response services on Java 21, I'd use Spring MVC with virtual threads and keep the code simple. I'd keep reactive for streaming, backpressure-heavy pipelines, and gateways, or where a team already runs it well. Neither helps CPU-bound work, and both still need pools, timeouts and bulkheads for downstream systems."

#### Other async options

| Option | Use |
|---|---|
| **`CompletableFuture`** with a dedicated executor | Fan-out a few calls in classic code |
| **Kotlin coroutines** | Similar benefits on the JVM with suspend functions |
| **Message queues** | When the work doesn't need to finish before replying (Day 12) |

### Before/after: how an answer sounds

**Before**

> "We'll rewrite everything in WebFlux because reactive is faster."

The interviewer will ask, "Faster at what? Your service uses JPA and is mostly waiting on the database."

**After**

> "Reactive isn't faster per request; it uses threads more efficiently while waiting. Our service is classic request/response with JPA, so on Java 21 I'd keep Spring MVC and turn on virtual threads, which gives similar concurrency without rewriting to R2DBC or teaching the team Reactor. Where we stream price updates to browsers over SSE and need backpressure, and in the gateway, reactive is the better fit. In both cases, CPU-heavy work runs on a bounded pool, and database and HTTP pools, timeouts and bulkheads stay."

### Remember this

- **Blocking:** thread waits. Simple. Limited by thread count with platform threads.
- **Non-blocking / event loop:** few threads, many operations, **never block the loop**, needs non-blocking libraries everywhere.
- **Reactive (WebFlux/Reactor):** high concurrency, **backpressure**, great for **streaming** and gateways; **harder** code and debugging.
- **Virtual threads:** reactive-like scalability for IO-bound request/response with **plain blocking code and JDBC/JPA**.
- Default today: **MVC + virtual threads** for request/response; **reactive** for streaming, backpressure, gateways, or existing reactive teams.
- Neither fixes **CPU-bound** work or removes the need for **downstream limits**.

### Quick self-check

A WebFlux service calls a legacy library that uses JDBC internally, inside a `map()` operator. Under moderate load, the whole service stops responding, even requests that don't use the database. Why, and how would you fix it?

*(Answer: The **blocking JDBC call** runs on a **Netty event-loop thread** (there are only about one per core). While it waits on the database, that loop can't process **anything else**, so all requests assigned to it stall; with a few concurrent DB calls, every event loop is blocked and the whole service freezes. Fixes: move the blocking call off the event loop with **`Mono.fromCallable(...).subscribeOn(Schedulers.boundedElastic())`** (a bounded pool for blocking work), use a **non-blocking driver** (R2DBC) instead, or, if most of the service is blocking anyway, switch to **Spring MVC with virtual threads**. Tools like **BlockHound** detect blocking calls on event loops in tests.)*

## Concept 7: Profiling Approach (Metrics First, Then Thread Dumps, Heap Dumps, Flame Graphs)

### The idea in one line

Performance work goes **from broad to narrow**: start with **metrics** to find **which** resource is saturated and **when**, use **traces** to find **which** call is slow, then use the right deep tool: **thread dumps** for waiting and locks, **heap dumps** for memory, **flame graphs** (async-profiler, JFR) for CPU and time. **Measure before changing anything**, change **one thing at a time**, and **verify** with a load test.

### Simple example: a doctor's diagnosis

A good doctor doesn't start with surgery.

1. **Vital signs** (metrics): temperature, blood pressure, heart rate. Something's off, and roughly what.
2. **Questions** (traces and logs): when did it start, what were you doing, what changed?
3. **Targeted tests** (deep tools): a blood test **if** it looks like infection, an X-ray **if** it looks like a fracture.
4. **Treatment**, then **check again** that it worked.

Ordering every test at once wastes time; guessing without tests is dangerous.

### The toolbox

| Tool | Answers | How |
|---|---|---|
| **Metrics** (Micrometer, Prometheus, Grafana) | **What** is saturated, since **when**, under what load | CPU, throttling, GC pauses, heap after GC, thread states, pool active/pending, request latency percentiles, dependency latency |
| **Traces** (OpenTelemetry) | **Which call** in which service takes the time | Slow traces vs fast traces (Day 17) |
| **Logs** | **What error** or event happened | Timeouts, pool exhaustion messages, retries |
| **Thread dump** (`jcmd <pid> Thread.print`, `jstack`, Actuator `/threaddump`) | What every thread is **doing right now**: running, waiting, blocked on which lock | Take **3 dumps, 5 to 10 s apart**, compare |
| **Heap dump** (`jcmd <pid> GC.heap_dump`, `-XX:+HeapDumpOnOutOfMemoryError`) | **What objects** fill memory, and **who holds them** | Analyse with **Eclipse MAT** or VisualVM: dominator tree, leak suspects |
| **Heap histogram** (`jcmd <pid> GC.class_histogram`) | Object counts by class, quickly, without a full dump | Compare two over time |
| **GC logs** (`-Xlog:gc*`) | Pause times, frequency, causes | GCeasy, GCViewer, or read directly |
| **Java Flight Recorder (JFR)** + JDK Mission Control | Low-overhead recording: CPU samples, allocations, locks, IO, GC, virtual-thread pinning | `jcmd <pid> JFR.start duration=60s filename=rec.jfr`. Safe in production |
| **async-profiler** | **Flame graphs** for **CPU**, **wall-clock** (includes waiting), **allocations**, **locks** | Low overhead, production-friendly |
| **Database tools** | Slow queries, locks, plans | `pg_stat_statements`, `EXPLAIN ANALYZE`, slow query log |
| **Load testing** (Gatling, k6, JMeter) | Reproduce and verify at target load | Before and after each change |

### Reading thread dumps

```
"http-nio-8080-exec-87" #187 daemon prio=5 TIMED_WAITING (parking)
   at jdk.internal.misc.Unsafe.park(Native Method)
   at java.util.concurrent.locks.LockSupport.parkNanos(...)
   at com.zaxxer.hikari.util.ConcurrentBag.borrow(ConcurrentBag.java:151)
   at com.zaxxer.hikari.pool.HikariPool.getConnection(HikariPool.java:180)
                                     ← waiting for a DB connection
   at ...OrderRepository.findByCustomer(...)
```

| Thread state | Means | If many threads are here |
|---|---|---|
| **RUNNABLE** (in your code) | Using CPU (or in native IO, shown as RUNNABLE in socket reads) | CPU-bound hot spot, or blocking socket reads |
| **WAITING / TIMED_WAITING** in `getConnection` | Waiting for a pool connection | **Pool exhaustion**: connections held too long or pool too small |
| **RUNNABLE in** **`SocketInputStream.read`** / `NioSocketImpl` | Waiting for a response from DB/HTTP | **Slow downstream** |
| **BLOCKED** on a monitor | Waiting for a `synchronized` lock another thread holds | **Lock contention**. Find the thread that **holds** it |
| **Deadlock** | Threads waiting on each other's locks | The dump reports "Found one Java-level deadlock" |
| Same stack in **all 3 dumps** | Stuck | That's the bottleneck |

### Flame graphs

```
     ┌──────────────── handleRequest (100%) ─────────────────┐
     ┌── parseJson (45%) ──┐┌── computePrice (30%) ──┐┌ db ┐
     ┌ ObjectMapper.read ─┐ ┌ BigDecimal ops ─┐
```

| Reading tip | Detail |
|---|---|
| **Width = share of samples** (time) | Wide boxes are where time goes. **Height** is just stack depth |
| **CPU mode** | Only time on CPU: shows CPU-bound hot spots |
| **Wall-clock mode** | All time, including waiting: shows IO-bound waits (socket reads, `park`, `getConnection`) |
| **Allocation mode** | Who allocates the most memory: find GC pressure |
| **Lock mode** | Where threads contend |

```
# async-profiler (Java 11+), 30 s CPU profile → HTML flame graph
asprof -d 30 -e cpu -f /tmp/cpu.html <pid>
# wall-clock for IO-bound investigations; allocations for GC pressure
asprof -d 30 -e wall -t -f /tmp/wall.html <pid>
asprof -d 30 -e alloc -f /tmp/alloc.html <pid>
```

### Practice: a service handles 200 RPS fine but collapses at 1,000 RPS. Investigation steps, in order

#### Step 0: reproduce safely and define "collapse"

- Reproduce in a **load test** environment that matches production (same pod sizes, same DB size), or observe production carefully.
- Define what "collapse" means: p99 latency from 100 ms to 10 s? Errors? Timeouts? Pods restarting?
- Ramp load **gradually** (200 → 400 → 600 → 800 → 1,000 RPS) to find the **knee**: the load where latency starts climbing sharply.

#### Step 1: golden signals and saturation metrics at the knee

| Check | Points to |
|---|---|
| **CPU** per pod and **CPU throttling** | CPU-bound, or CPU limits too tight |
| **GC pause time and frequency**, heap after GC | Memory/allocation problem or leak |
| **Thread pool**: active vs max, queue length | Thread exhaustion |
| **HikariCP**: active, **pending**, acquire time, hold time | Pool exhaustion or long hold times |
| **HTTP client pools**: pending acquisitions | Client connection limits |
| **Dependency latency** (DB, other services) | Slow downstream |
| **Database** CPU, IO, locks, connections | DB is the real bottleneck |
| **Error types**: timeouts, 503s, OOM kills, restarts | Where it breaks |
| **Network** throughput, payload sizes | Bandwidth or serialisation |

**Find the first resource that saturates**: that's usually the root, and other symptoms follow from it.

#### Step 2: traces of slow requests

Compare slow and fast traces at 1,000 RPS (Day 17): which **span** grows? Are there **gaps** (waiting for pools, locks, GC)? Are **retries** appearing (amplification)?

#### Step 3: decide CPU-bound vs IO-bound (Concept 1)

| If... | Then |
|---|---|
| CPU high/throttled, threads RUNNABLE | **CPU-bound** → Step 4a |
| CPU low/moderate, threads waiting, pools pending, dependency latency up | **IO-bound** → Step 4b |
| GC pauses dominate | **Memory/GC** → Step 4c |
| Threads BLOCKED on the same lock | **Contention** → Step 4d |

#### Step 4: go deep with the right tool

| Case | Tool | Typical findings |
|---|---|---|
| **4a. CPU** | **CPU flame graph** (async-profiler/JFR) | JSON of huge payloads, regex, logging at DEBUG, inefficient loops, crypto, GC CPU |
| **4b. IO** | **Thread dumps** (3, a few seconds apart), **wall-clock** profile, **DB** stats (`pg_stat_statements`, `EXPLAIN ANALYZE`) | Threads waiting in `getConnection` (connections held during HTTP calls, open-in-view), slow queries/missing indexes, N+1, downstream timeouts too long |
| **4c. Memory/GC** | GC logs, **allocation** flame graph, **heap histogram/dump** | High allocation from large objects, unbounded caches or queues, leaks |
| **4d. Locks** | Thread dumps, JFR lock profiling | `synchronized` on a shared singleton, logging appender locks, connection pool contention |

#### Step 5: check the system around the service

| Check | Why |
|---|---|
| **Database** capacity, locks, replication lag | Often the true limit at 5× load |
| **Downstream services'** capacity | They may collapse first and drag you down |
| **Retries and timeouts** configuration | Retry storms multiply load (Day 13) |
| **Autoscaling** behaviour | Did pods scale? Too slowly? Did new pods add DB connections and make it worse? |
| **Load balancer** distribution | One pod overloaded (sticky sessions, HTTP/2 pinning, Day 12) |
| **Container limits** | CPU throttling, OOM kills |

#### Step 6: fix one thing at a time, then re-test

- Form a **hypothesis** ("connections are held during the HTTP call"), make **one** change, **re-run** the same load test, compare.
- Typical fixes, in order of impact: remove waits inside transactions, fix slow queries/indexes and N+1, add caching, right-size pools to the DB's budget, add timeouts/bulkheads/circuit breakers, reduce payload sizes, then scale out.
- Add **load shedding** so overload degrades gracefully instead of collapsing (Day 13).

#### Step 7: prevent recurrence

- **Capacity tests** in CI or before big releases.
- **Alerts** on the saturation signals that appeared first (pool pending, throttling).
- Document the **capacity limit** per pod ("knee at ~350 RPS per pod").

#### The answer, condensed

> "I'd reproduce it with a ramped load test to find the knee, then look at the golden signals and saturation metrics at that point: CPU and throttling, GC, thread pool, HikariCP pending and hold time, HTTP client pools, dependency latency and database load, to find the first resource that saturates. Traces of slow versus fast requests show which span grows. That tells me whether it's CPU-bound, IO-bound, GC or locks. For CPU I'd take an async-profiler flame graph; for IO, three thread dumps a few seconds apart, a wall-clock profile and pg_stat_statements; for memory, GC logs, an allocation profile and a heap dump. I'd also check retries, autoscaling and the database. Then fix one thing at a time and re-run the same test, and finally add alerts on the signal that saturated first and load shedding so it degrades instead of collapsing."

### Profiling in production safely

| Practice | Why |
|---|---|
| **JFR** continuously or on demand | Designed for production (low overhead, ~1 to 2%) |
| **async-profiler** for short sessions | Low overhead, but test it first |
| **Continuous profiling** (Pyroscope, Grafana Pyroscope, Datadog, Parca) | Always-on flame graphs, compare versions |
| **Heap dumps pause the JVM** and can be large | Take them from **one** pod, out of rotation if possible; they contain **sensitive data**, so protect them |
| **Thread dumps are cheap** | Safe to take any time |

### Before/after: how an answer sounds

**Before**

> "I'd look at the code to see what's slow."

The interviewer will ask, "Which code? There are 400 classes and five dependencies."

**After**

> "Metrics first: at the load where it breaks, which resource saturates first, CPU, GC, threads, a pool or a dependency? Traces show which span grows. Then the right deep tool: a CPU flame graph if it's CPU-bound; thread dumps and a wall-clock profile if threads are waiting; GC logs, an allocation profile and a heap dump if it's memory. I change one thing at a time and re-run the same load test."

### Remember this

- **Broad to narrow:** **metrics → traces → logs → deep tools**. Measure before changing.
- **Thread dumps** (3, seconds apart): RUNNABLE vs WAITING/TIMED_WAITING vs **BLOCKED**, and **where**.
- **Heap dumps** (Eclipse MAT): who holds memory. **Heap histograms** for quick comparisons.
- **Flame graphs** (async-profiler, JFR): **width = time**. Modes: **CPU, wall-clock, allocation, lock**.
- **200 → 1,000 RPS collapse:** find the **knee**, the **first saturated resource**, CPU vs IO vs GC vs locks, the matching deep tool, the **system around** the service (DB, retries, autoscaling), then **one change at a time** with the same load test.
- **JFR and continuous profiling** are production-safe. Heap dumps pause the JVM and hold sensitive data.

### Quick self-check

Three thread dumps taken 5 seconds apart during a slowdown show 180 of 200 Tomcat threads with the same stack: `BLOCKED (on object monitor)` waiting for `com.shop.PriceCache.get`, while one thread holding that lock is inside `PriceCache.refresh()` calling an HTTP API. What's the problem and the fix?

*(Answer: **Lock contention**: `PriceCache.get` is **`synchronized`** (or locks the same monitor as `refresh`), and `refresh()` holds that lock while making a **slow HTTP call**, so every request reading prices is **BLOCKED** behind it. CPU will look low, and adding threads won't help. Fix: **never hold a lock during IO**. Refresh in the background into a **new** map and **swap** it atomically (an `AtomicReference` or `volatile` field), so reads need **no lock**; or use a concurrent cache like **Caffeine** with `refreshAfterWrite`, which serves the old value while refreshing asynchronously. Add a timeout to the HTTP call.)*

## Concept 8: Common Pitfalls (N+1 Queries, Unbounded Queues, Large Payloads, Synchronous Chains)

### The idea in one line

A handful of mistakes cause most Java performance incidents. **N+1 queries** turn one page into hundreds of database round trips. **Unbounded queues** hide overload until memory runs out and latency explodes. **Large payloads** burn CPU, memory and network on data nobody needs. **Long synchronous chains** multiply latency and failure. Each is easy to spot once you know the signs, and each has a standard fix.

### Simple example: running errands

- **N+1:** you need 30 items from the shop, so you drive there **30 times**, buying one item each trip, instead of taking **one list**.
- **Unbounded queue:** your inbox has **no limit**, so you keep accepting tasks; by the time you get to them, they're weeks out of date and nobody cares any more.
- **Large payload:** someone asks for a phone number, and you post them the **entire phone book**.
- **Synchronous chain:** to answer a question, you ring A, who rings B, who rings C, who rings D, each waiting on the line. If anyone is slow or unreachable, **everyone** waits.

### Pitfall 1: N+1 queries

```
List<Order> orders = orderRepo.findByCustomerId(customerId);   // 1 query: 50 orders
for (Order o : orders) {
    o.getLines().size();                      // +50 queries (lazy loading)
    o.getCustomer().getName();                                   // +50 more?
}
// 1 + 50 + 50 = 101 round trips for one page
```

| Sign | How to spot it |
|---|---|
| Many **identical queries** with different IDs per request | SQL logs, Hibernate statistics (`hibernate.generate_statistics`), traces showing dozens of DB spans |
| Latency grows with the **size of the list** | 10 orders: fast. 500 orders: slow |
| DB shows huge counts of tiny, fast queries | `pg_stat_statements` |

| Fix | Example |
|---|---|
| **Fetch join / entity graph** | `@Query("select o from Order o join fetch o.lines where o.customerId = :id")` or `@EntityGraph(attributePaths = "lines")` |
| **Batch fetching** | `@BatchSize(size = 50)` or `hibernate.default_batch_fetch_size`: loads lazy collections with `IN (...)` |
| **DTO projections** | Select only the columns the page needs |
| **Batch APIs across services** | `GET /products?ids=1,2,3` instead of one call per product (the network N+1, Day 12) |
| **Detect in tests** | Assert query counts (e.g. with datasource-proxy or Hypersistence utilities) |

**N+1 also happens over HTTP**: looping over items and calling another service for each one. Same fix: **batch** endpoints, or local read models.

### Pitfall 2: unbounded queues

```
new ThreadPoolExecutor(10, 10, 0, MILLISECONDS, new LinkedBlockingQueue<>());  // no limit!
Executors.newFixedThreadPool(10)   // also uses an UNBOUNDED LinkedBlockingQueue
```

| What happens under overload | Why it's bad |
|---|---|
| Tasks pile up **without limit** | **Memory grows** until `OutOfMemoryError` |
| Every task waits behind thousands of others | **Latency explodes**: requests are processed long after clients gave up |
| The system looks "up" but does **useless work** | Clients have timed out and retried, so load **multiplies** (Day 13) |
| Problems are **hidden** | No rejection, no error, until it's too late |

| Fix | Detail |
|---|---|
| **Bounded queues** everywhere | `ArrayBlockingQueue(100)`, bounded Tomcat accept count, bounded Kafka consumer buffers |
| **Rejection policy** | Reject fast (503 / `AbortPolicy`) or push back (`CallerRunsPolicy`) |
| **Drop expired work** | Check the request deadline before processing (Day 13) |
| **Backpressure** | Reactive streams, Kafka consumer pause/resume, bounded in-memory buffers |
| **Monitor queue sizes** | Alert on growth |

Also watch **in-memory buffers** that grow without bound: unbounded caches (`HashMap` used as a cache, Day 6: use **Caffeine** with a maximum size), lists collecting results of huge queries, and **Spring's default** **`@Async`** **executor**, whose queue is effectively unbounded.

### Pitfall 3: large payloads

| Symptom | Cause |
|---|---|
| High CPU in **Jackson** / serialisation | Serialising huge object graphs |
| High **allocation rate** and GC | Building large strings and byte arrays |
| Slow responses on mobile networks | Megabytes per response |
| `OutOfMemoryError` on exports | Loading entire result sets into memory |
| Humongous allocations in G1 | Very large arrays (Concept 2) |

| Fix | Detail |
|---|---|
| **Pagination** (cursor-based) | Never return unbounded lists (Day 2) |
| **Field selection / DTOs** | Return only needed fields. Avoid serialising JPA entities directly (lazy-loading surprises, huge graphs) |
| **Compression** | gzip/Brotli for HTTP responses (Day 15) |
| **Streaming** | Stream large exports (`StreamingResponseBody`, JDBC fetch size / `Stream<T>` results, write CSV row by row) instead of building them in memory |
| **Binary formats** internally | Protobuf/gRPC for high-volume internal calls (Day 15) |
| **Move big files to object storage** | Return a pre-signed URL, not the bytes (Day 15) |
| **Request size limits** | Reject huge uploads or JSON bodies at the edge |

### Pitfall 4: long synchronous chains

```
Gateway → BFF → Orders → Pricing → Promotions → Customer → Loyalty
Each hop: +latency, × failure probability, threads held at every level
```

| Problem | Detail |
|---|---|
| **Latency adds up** | Six hops of 50 ms = 300 ms before any real work |
| **Availability multiplies** | 0.999^6 ≈ 99.4% (Day 12) |
| **Threads held at every level** | Every service in the chain holds a thread/connection while waiting for the next |
| **Slowness cascades** | The slowest service sets everyone's latency, and pools fill up the chain (Day 13) |
| **Retries multiply** | Retries at several levels (Day 13) |

| Fix | Detail |
|---|---|
| **Parallelise independent calls** | Call Pricing and Inventory **at the same time**, not one after the other (virtual threads or `CompletableFuture`) |
| **Collapse the chain** | Call services directly from the BFF/composer instead of each calling the next |
| **Local read models / caches** | Keep a copy of slow-changing data (prices, product info) updated by events (Day 12) |
| **Make it async** | Work that doesn't need to finish before replying goes on a queue |
| **Timeouts, deadlines, bulkheads, circuit breakers** | Day 13, with **deadline propagation** (Day 13, Concept 5) |
| **Retry at one layer only** | Day 13 |

### More pitfalls worth naming

| Pitfall | Fix |
|---|---|
| **Remote calls inside DB transactions** | Hold connections only for DB work (Concept 4) |
| **Open Session in View** on | `spring.jpa.open-in-view=false` |
| **Logging too much** on hot paths (string building, DEBUG in production, synchronous appenders) | Parameterised logging, async appenders, sensible levels |
| **Exceptions for control flow** | Creating stack traces is expensive in hot loops |
| **Regex compiled in loops**, catastrophic backtracking | Pre-compile patterns, avoid nested quantifiers on untrusted input |
| **No timeouts** on HTTP clients and DB queries | Always set connect/read/statement timeouts |
| **Missing database indexes** | Check `EXPLAIN ANALYZE` for sequential scans on hot queries |
| **`synchronized`** **around IO** | Lock contention (and virtual-thread pinning in Java 21 to 23) |
| **Unbounded result sets** (`findAll()`) | Pagination, limits, streaming |
| **Cold starts** (JIT warm-up, empty caches) after deploys | Readiness gates, warm-up traffic, slow start (Day 12), CDS / CRaC / GraalVM native for startup-sensitive apps |
| **Chatty ORM writes** (one `INSERT` per row) | JDBC batching (`hibernate.jdbc.batch_size`), bulk operations |

### Before/after: how an answer sounds

**Before**

> "We'll optimise the code if it gets slow."

The interviewer will ask, "What are the first things you'd look for in a Spring Boot service that gets slower as data grows?"

**After**

> "The usual suspects: N+1 queries from lazy loading, which I'd spot in traces as dozens of DB spans per request and fix with fetch joins, batch fetching or DTO projections, plus batch endpoints for cross-service calls. Unbounded queues, including Executors.newFixedThreadPool's default queue, which I'd replace with bounded queues and a rejection policy. Large payloads, fixed with pagination, field selection, compression and streaming exports. And long synchronous chains, which I'd shorten by parallelising independent calls, using local read models and making non-urgent work asynchronous, all with timeouts and bulkheads. I'd also check remote calls inside transactions and that open-in-view is off."

### Remember this

- **N+1:** one query per item (DB or HTTP). Fix with **fetch joins, batch fetching, projections, batch APIs**. Detect with traces and query-count tests.
- **Unbounded queues:** hide overload, grow memory, explode latency. Use **bounded queues + rejection + deadlines + backpressure**. `newFixedThreadPool` is unbounded.
- **Large payloads:** **paginate, select fields, compress, stream**, use object storage for files, binary formats internally.
- **Synchronous chains:** **parallelise, collapse, cache/read models, go async**, plus **timeouts, deadlines, bulkheads**, retries at one layer.
- Also: **remote calls in transactions, open-in-view, heavy logging, missing indexes, no timeouts,** **`findAll()`, chatty writes**.

### Quick self-check

An "order history" endpoint is fast for new customers but takes 8 seconds for customers with 400 orders. Traces show about 1,200 database spans per request. What's the likely cause, and how would you fix it?

*(Answer: Classic **N+1** (actually 1 + 400 × N): the endpoint loads the orders, then **lazy-loads** each order's lines, items and maybe status history **one query per order**, so latency grows with the number of orders. Fixes: load what's needed in **one or a few queries** with a **fetch join /** **`@EntityGraph`** or **batch fetching** (`default_batch_fetch_size`), use a **DTO projection** with only the fields the page shows, and **paginate** (for example 20 orders per page, cursor-based), so no request loads 400 orders at once. Add a **query-count assertion** in tests to stop it coming back.)*

## Day 19 Wrap-up

### Day 19 is complete

You've covered all 8 concepts:

1. Where Java systems bottleneck (CPU, memory/GC, threads, pools, downstream, telling CPU-bound from IO-bound)
2. JVM memory and GC (heap layout, young and old generations, G1 vs ZGC, pauses vs throughput, container sizing)
3. Thread pool sizing (Little's law, CPU-bound vs IO-bound formulas, every pool on the path)
4. Connection pool sizing (HikariCP, why bigger isn't better, hold time, sizing both pools for a real service)
5. Virtual threads (what they fix, what they don't, pinning, semaphores for downstream limits)
6. Blocking vs non-blocking IO (event loops, reactive vs virtual threads, when to choose each)
7. Profiling approach (metrics first, thread dumps, heap dumps, flame graphs, the 200 to 1,000 RPS investigation)
8. Common pitfalls (N+1, unbounded queues, large payloads, synchronous chains, and more)

### Practice for the rest of today (about 45 minutes)

- **A service handles 200 RPS fine but collapses at 1,000 RPS.** Without looking at Concept 7, list your investigation steps **in order**:
    - How you reproduce it and find the knee
    - Which metrics you check first, and what each would tell you
    - How you decide CPU-bound vs IO-bound vs GC vs locks
    - Which deep tool you'd use for each case
    - What you'd check outside the service, and how you'd verify a fix
- **Size the thread pool and DB pool** for a service with one DB call and one HTTP call per request. Pick your own numbers (throughput, latencies, pod count, database cores) and write:
    - CPU cores needed per pod
    - Request threads per pod (Little's law), and what changes with virtual threads
    - HikariCP size per pod and in total, checked against the database's budget
    - HTTP client connection limit, timeout and bulkhead
    - The one design rule that keeps the DB pool small
- **Explain, in under two minutes, how you tell a CPU-bound problem from an IO-bound one and fix each.** Say it out loud.
- Write your one-page notes, one line per concept.

### You're done with Day 19 when

You can tell a CPU-bound problem from an IO-bound one and fix each differently.
