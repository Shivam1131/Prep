# Java Interview Answers

**Category 17: Batch Processing, Scheduling & File Processing (15 Questions)**

# Questions

This set has **15 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic — processing and scheduling fundamentals

**Q1.** What is batch processing, and when would you choose it over processing work within an individual API request?

**Q2.** How can Spring Batch help process millions of records?

**Q3.** Does processing a large file require loading the entire file into memory? Explain the alternatives.

**Q4.** What happens when two `@Scheduled` methods become eligible to run at the same time? Which scheduler settings affect their execution?

## Intermediate — efficient processing and execution

**Q5.** How would you process a 5 GB CSV file without causing `OutOfMemoryError`?

**Q6.** How would you batch incoming events, calculate aggregates, and write the results efficiently to a database?

**Q7.** How would you choose a batch size while balancing memory usage, database load, and recovery cost?

**Q8.** A scheduled job runs once locally but executes five times after deployment to five instances. Why does this happen?

**Q9.** For heavy file processing, how would you decide whether the user should wait or the work should continue in the background?

**Q10.** What challenges would you test for in large-file upload and processing workflows, including interrupted uploads and malformed input?

## Advanced — recovery, coordination, and scale

**Q11.** A job processes nine million of ten million records and then crashes. How would you resume safely without unnecessarily repeating completed work?

**Q12.** How would you coordinate a scheduled job across multiple application instances to prevent concurrent duplicate execution?

**Q13.** The instance running a coordinated job fails halfway through. How would another instance take over while preventing duplicate business effects?

**Q14.** A batch job works with 50 GB of data but performs poorly with 1 TB despite no code changes. What resource and algorithmic limits would you investigate?

**Q15.** Design a distributed job scheduler supporting recurring jobs, execution tracking, retries, and recovery after worker failure. How would you define its execution guarantees?

---

# Part 1: Basic — Processing and Scheduling Fundamentals

Versions used in this file: **Spring Batch 5.x** (Spring Boot 3.x) and **Spring Batch 6.x** (Spring Boot 4.x), Spring's `@Scheduled` support, **ShedLock** for scheduler locking, PostgreSQL as the job repository and target database, Java 21+. Running example: a nightly import of a bank's transaction file (10 million rows, ~5 GB CSV) into a `txn` table, plus daily statement generation.

## Q1. What is batch processing, and when would you choose it over processing work within an individual API request?

### Meaning

**Batch processing** handles a **large set of records as one job**, usually without a user waiting: read many items, process them, write results, track progress, and restart on failure. It runs on a schedule (nightly), on a trigger (a file arrives), or on demand (admin starts a re-run).

```text
API request:  1 user action -> a few rows -> response in < 1 s
Batch job:    10 million rows -> read in chunks -> process -> write
              -> minutes to hours, restartable
```

### When batch is the better choice

| Situation | Why batch |
|---|---|
| **Large volumes** (millions of rows): imports, exports, migrations, re-pricing | A request would time out (gateway 30–60 s), hold a DB connection and memory for too long |
| **Periodic business processes**: interest calculation, statements, invoicing, settlement, reconciliation | Natural cut-off times; consistent snapshot of a period |
| **Bulk efficiency** | Batch inserts, sequential reads and set-based SQL are far cheaper per record than one request per record |
| **Partner/legacy files** (CSV, fixed-width, XML via SFTP) | Files arrive as units; process them as units |
| **Restartability and audit** | Job repositories record what ran, how many items, what failed |
| **Off-peak resource usage** | Run heavy work at night or on separate workers, away from customer traffic |

### When to keep it in the request (or event-driven)

- The user needs the result **now** and the work is small.
- Each item must be processed **soon after it happens** (fraud check, notification): use **streaming/event processing** (Kafka consumers) instead of nightly batches.

Many systems combine both: events for near-real-time effects, batch for reconciliation and heavy periodic work.

## Q2. How can Spring Batch help process millions of records?

### Core model

```text
Job ("importTransactionsJob")
 └─ Step 1: validateFile        (Tasklet)
 └─ Step 2: importRows          (chunk-oriented: reader -> processor -> writer)
 └─ Step 3: reconcileTotals     (Tasklet)

JobRepository (DB tables BATCH_JOB_INSTANCE, BATCH_JOB_EXECUTION, BATCH_STEP_EXECUTION,
              BATCH_*_EXECUTION_CONTEXT): status, counts, restart position
```

### Chunk-oriented processing

```text
repeat until the reader returns null:
    read 1,000 items one by one (streaming, not all at once)
    process each (validate, transform, filter)
    write the 1,000 items in ONE transaction (JDBC batch insert)
    commit + save progress (read count, file position) in the JobRepository
```

### Example (Spring Batch 5)

```java
@Configuration
class ImportJobConfig {

    @Bean
    FlatFileItemReader<TxnLine> reader(@Value("${import.file}") Resource file) {
        return new FlatFileItemReaderBuilder<TxnLine>()
                .name("txnReader")                       // name = restart state key
                .resource(file)
                .linesToSkip(1)
                .delimited().names("txnId", "account", "amount", "currency", "bookedAt")
                .targetType(TxnLine.class)
                .build();
    }

    @Bean
    JdbcBatchItemWriter<Txn> writer(DataSource ds) {
        return new JdbcBatchItemWriterBuilder<Txn>()
                .dataSource(ds)
                .sql("""
                     INSERT INTO txn (txn_id, account_id, amount, currency, booked_at)
                     VALUES (:txnId, :accountId, :amount, :currency, :bookedAt)
                     ON CONFLICT (txn_id) DO NOTHING""")      // idempotent re-runs
                .beanMapped()
                .build();
    }

    @Bean
    Step importStep(JobRepository repo, PlatformTransactionManager tx,
                    FlatFileItemReader<TxnLine> reader, TxnProcessor processor,
                    JdbcBatchItemWriter<Txn> writer) {
        return new StepBuilder("importRows", repo)
                .<TxnLine, Txn>chunk(1_000, tx)
                .reader(reader)
                .processor(processor)
                .writer(writer)
                .faultTolerant()
                .skip(FlatFileParseException.class).skipLimit(100)
                .retry(TransientDataAccessException.class).retryLimit(3)
                .build();
    }

    @Bean
    Job importJob(JobRepository repo, Step importStep) {
        return new JobBuilder("importTransactionsJob", repo).start(importStep).build();
    }
}
```

(In Spring Batch 6 the chunk builder API was revised, e.g. `chunk(1_000)` with the transaction manager configured separately; the concepts are the same.)

### What it gives you for millions of records

| Feature | Benefit |
|---|---|
| **Streaming readers** (`FlatFileItemReader`, `JdbcCursorItemReader`, `JdbcPagingItemReader`, `JpaPagingItemReader`, Kafka, MongoDB) | Constant memory |
| **Chunk transactions** + batch writers | Efficient writes; bounded transaction size |
| **Restart** from the last committed chunk | No re-processing of completed chunks (Q11) |
| **Skip / retry / listeners** | Bad rows skipped and logged, transient errors retried |
| **Job parameters and instances** | The same job with the same parameters (e.g. `file=2026-12-10.csv`) can't run twice successfully |
| **Scaling**: multi-threaded steps, **partitioning** (split by ID range/file), remote chunking/partitioning over messaging | Use many cores or many workers |
| **Metrics** | Micrometer metrics for jobs, steps, chunks |

## Q3. Does processing a large file require loading the entire file into memory? Explain the alternatives.

**No.** Loading a 5 GB file into memory (`Files.readAllLines`, `readAllBytes`, or Jackson `readTree` on a giant JSON) needs more than 5 GB of heap (Java strings and objects multiply it) and fails. Process it as a **stream**: keep only the current record (or a small batch) in memory.

| Format | Streaming approach |
|---|---|
| Text / CSV | `BufferedReader.readLine()`, `Files.lines(path)` (lazy stream; close it), Spring Batch `FlatFileItemReader`, Apache Commons CSV / univocity / Jackson CSV iterators |
| JSON | Jackson **streaming** `JsonParser` (token by token), or `MappingIterator` over an array of objects; NDJSON (one object per line) is ideal |
| XML | **StAX** (`XMLStreamReader`), Spring Batch `StaxEventItemReader` |
| Excel (.xlsx) | Apache POI **SAX/streaming** event model (`XSSF` event API), not `XSSFWorkbook` in memory |
| Binary / huge blobs | Fixed-size buffers via `InputStream`/`FileChannel`, memory-mapped files for random access |
| Parquet / Avro | Row-group/record readers |
| From object storage (S3) | Stream the object (`ResponseInputStream`), or ranged GETs to split work |

### Streaming CSV example

```java
try (BufferedReader in = Files.newBufferedReader(path, StandardCharsets.UTF_8)) {
    String header = in.readLine();
    List<Txn> batch = new ArrayList<>(1_000);
    String line;
    while ((line = in.readLine()) != null) {
        batch.add(parse(line));
        if (batch.size() == 1_000) {
            repository.insertBatch(batch);       // write and release memory
            batch.clear();
        }
    }
    if (!batch.isEmpty()) repository.insertBatch(batch);
}
```

### Other alternatives

- **Split the file** into parts (by line ranges or byte offsets aligned to line ends) and process parts in parallel (Spring Batch partitioning).
- **Let the database load it**: PostgreSQL `COPY ... FROM STDIN` via the JDBC `CopyManager` (fastest bulk load), MySQL `LOAD DATA`, Oracle external tables / SQL*Loader, into a **staging table**, then validate and merge with SQL.
- **Streaming uploads**: don't buffer multipart uploads in memory; stream to disk/object storage first (Q10).

## Q4. What happens when two `@Scheduled` methods become eligible to run at the same time? Which scheduler settings affect their execution?

### Default behaviour

Spring Boot auto-configures a `ThreadPoolTaskScheduler` with **one thread** (`spring.task.scheduling.pool.size=1` by default). So if two `@Scheduled` methods are due at the same time, **one runs and the other waits** until the thread is free. A long-running job delays every other scheduled task, and their schedules drift.

```java
@Scheduled(cron = "0 0 2 * * *")          // 02:00 daily, takes 40 minutes
public void generateStatements() { ... }

@Scheduled(fixedRate = 60_000)            // every minute: STARVED during those 40 minutes
public void pollPaymentStatus() { ... }
```

### How the trigger types behave

| Trigger | Meaning | Overlap with itself |
|---|---|---|
| `fixedRate = 60_000` | Start every 60 s measured from the previous **start** | A single task never overlaps itself: if a run takes longer, the next starts right after it finishes |
| `fixedDelay = 60_000` | Wait 60 s after the previous run **ends** | No overlap |
| `cron = "0 */5 * * * *"` | Calendar-based (Spring cron has **6 fields**, seconds first); `zone = "Europe/London"` attribute | No overlap; a run missed while the previous one is still running is skipped |
| `initialDelay` | Delay before the first run | — |

### Settings that matter

| Setting | Effect |
|---|---|
| `spring.task.scheduling.pool.size` | Number of scheduler threads: lets different tasks run at the same time |
| `spring.task.scheduling.thread-name-prefix` | Identify threads in dumps/logs |
| `spring.threads.virtual.enabled=true` (Boot 3.2+, Java 21) | Scheduler uses a `SimpleAsyncTaskScheduler` with **virtual threads**: each run gets its own virtual thread, so tasks don't block each other (and a task **can** overlap itself with `fixedRate` if runs are slow; guard against it) |
| `@Async` + `@EnableAsync` on the scheduled method | Hands each run to the async executor: runs no longer block the scheduler, but **can overlap themselves** |
| Custom `SchedulingConfigurer` / `TaskScheduler` bean | Full control (pool size, error handler) |
| `spring.task.scheduling.shutdown.await-termination` | Let running jobs finish on shutdown |
| ShedLock / distributed lock | Prevents concurrent runs **across instances** (Q8, Q12) |

### Recommended setup

```yaml
spring:
  task:
    scheduling:
      pool:
        size: 4
      thread-name-prefix: sched-
      shutdown:
        await-termination: true
        await-termination-period: 60s
```

- Keep scheduled methods **short**: they should **trigger** work (launch a Spring Batch job, enqueue messages), not do hours of processing on the scheduler thread.
- Handle exceptions inside the method (an exception is logged and the schedule continues; set an `ErrorHandler` to alert).
- Make each run **idempotent**, and protect against overlaps explicitly when needed (a lock or an "already running" check).

# Part 2: Intermediate — Efficient Processing and Execution

## Q5. How would you process a 5 GB CSV file without causing `OutOfMemoryError`?

### Plan

1. **Never load the file**: read line by line (Q3).
2. **Bounded batches**: keep at most one chunk (e.g. 1,000–5,000 rows) in memory; write it, then clear.
3. **Bulk writes**: JDBC batch inserts with `reWriteBatchedInserts=true` (PostgreSQL driver), or `COPY` into a staging table.
4. **Avoid accumulating state**: no "collect all IDs in a `HashSet`" for 50 million rows; use the database (unique constraints, staging + SQL) for de-duplication and lookups.
5. **No ORM persistence context growth**: don't `save()` millions of JPA entities in one transaction; use JDBC, or flush/clear per chunk.
6. **Restartability**: track progress (line number / byte offset) per committed chunk.
7. **Parallelism when needed**: split by byte ranges into partitions processed by separate threads/workers.

### Option A: Spring Batch chunk step (production default)

`FlatFileItemReader` → processor (validate/transform) → `JdbcBatchItemWriter`, `chunk(2_000)`, skip policy for bad lines writing to an error file, restart from the last committed chunk (Q2, Q11).

### Option B: staging with `COPY`, then set-based SQL (fastest)

```java
try (Connection con = dataSource.getConnection();
     Reader file = Files.newBufferedReader(path)) {
    CopyManager copy = con.unwrap(PGConnection.class).getCopyAPI();
    long rows = copy.copyIn(
        "COPY txn_staging (txn_id, account, amount, currency, booked_at) " +
        "FROM STDIN WITH (FORMAT csv, HEADER true)", file);    // streams the file
}
```

```sql
-- validate and merge in the database, in batches by id range if huge
INSERT INTO txn (txn_id, account_id, amount, currency, booked_at)
SELECT s.txn_id, a.id, s.amount, s.currency, s.booked_at
FROM txn_staging s JOIN account a ON a.account_no = s.account
ON CONFLICT (txn_id) DO NOTHING;
```

### JVM-level checks

- Heap sized for the **chunk**, not the file; watch allocation rate (parsing creates garbage; G1/ZGC handle it if objects die young).
- Use primitive/compact representations for hot paths; avoid `String.split` with regex for very large files (use a CSV parser).
- `-XX:+HeapDumpOnOutOfMemoryError` in case something still accumulates.

### Typical OOM causes I'd look for in a review

`readAllLines`, `collect(toList())` of the whole stream, JPA persistence context growth, building one giant `INSERT` string, storing all errors in a list (write them to a file instead), `Page`-based reading that keeps previous pages referenced, and logging every row.

## Q6. How would you batch incoming events, calculate aggregates, and write the results efficiently to a database?

Example: card transactions arrive on Kafka (20,000/s); we maintain **per-merchant, per-minute** totals (count, sum) in PostgreSQL for dashboards.

### Approach

1. **Consume in batches** (Kafka batch listener, `max.poll.records=1000`).
2. **Aggregate in memory per batch** by key (`merchantId + minute`): 1,000 events often collapse to ~50 rows.
3. **Upsert aggregates** with a single batched statement that **adds** to existing totals (so partial aggregates from different batches/instances combine correctly).
4. **Commit offsets after the DB write** (at-least-once), and make re-application safe.

```java
@KafkaListener(topics = "card-txn", batch = "true", concurrency = "6")
public void onBatch(List<CardTxn> events, Acknowledgment ack) {
    Map<AggKey, Agg> partial = new HashMap<>();
    for (CardTxn e : events) {
        AggKey key = new AggKey(e.merchantId(), e.time().truncatedTo(ChronoUnit.MINUTES));
        partial.computeIfAbsent(key, k -> new Agg()).add(e.amount());
    }
    aggregateDao.upsertAll(partial);     // one round-trip, one transaction
    ack.acknowledge();                    // after successful write
}
```

```sql
INSERT INTO merchant_minute_agg (merchant_id, minute, txn_count, txn_sum)
VALUES (?, ?, ?, ?)                                     -- JDBC batch
ON CONFLICT (merchant_id, minute)
DO UPDATE SET txn_count = merchant_minute_agg.txn_count + EXCLUDED.txn_count,
              txn_sum   = merchant_minute_agg.txn_sum   + EXCLUDED.txn_sum;
```

### Correctness concerns

| Concern | Solution |
|---|---|
| **Duplicates on redelivery** (crash after DB write, before offset commit) would double-count | Store processed **offsets per partition in the same DB transaction** (`kafka_offsets(topic, partition, offset)`), skip already-applied batches; or de-duplicate by event ID in a table with a unique key before aggregating |
| **Late events** (arrive after the minute closed) | Upsert still works (additive); define a watermark after which minutes are final, then reconcile |
| **Hot keys** (one huge merchant) | Pre-aggregation per batch already reduces row contention; partition by merchant so one consumer owns a key |
| **Deadlocks** from upserting rows in different orders across consumers | Sort keys before writing; key-partitioned consumption avoids overlap |

### Alternatives at higher scale

- **Kafka Streams** windowed aggregations (`groupByKey().windowedBy(TimeWindows.ofSizeWithNoGrace(...)).aggregate(...)`) with exactly-once processing, writing results to a topic and then the DB via a sink connector.
- Flink for complex event-time windows.
- A time-series/OLAP store (ClickHouse, TimescaleDB continuous aggregates) instead of hand-made aggregation tables.

## Q7. How would you choose a batch size while balancing memory usage, database load, and recovery cost?

### What the batch (chunk/commit) size affects

| Larger batches | Smaller batches |
|---|---|
| Fewer round-trips and commits: **higher throughput** (up to a point) | More commits: more overhead |
| **More memory** per chunk | Less memory |
| **Longer transactions**: locks held longer, more undo/WAL per transaction, replica lag spikes | Short transactions, friendlier to online traffic |
| **More rework on failure**: a failed chunk rolls back and is retried entirely; skip logic may re-process the chunk item by item to find the bad record | Less rework |
| Bigger "blast radius" of a single bad record | Smaller |

### How I'd choose

1. **Start from constraints**: memory per item × batch size must fit comfortably; transaction duration should stay in the **sub-second to few-second** range if online traffic shares the database.
2. **Measure throughput** at 100, 500, 1,000, 2,000, 5,000. Throughput usually rises quickly then **flattens** (beyond ~1,000 rows per JDBC batch, gains are small); pick the knee of the curve.
3. **Check side effects** at the chosen size: lock waits, replica lag, WAL rate, CPU on the DB.
4. **Recovery cost**: with restartable jobs, a crash loses at most one chunk of work; with expensive per-item processing (API calls), smaller chunks.
5. **Separate the knobs**: JDBC batch size (rows per statement round-trip, e.g. 500), commit interval (rows per transaction, e.g. 2,000), reader page/fetch size (e.g. 2,000), Kafka `max.poll.records`. They need not be equal.
6. Make it **configurable** and revisit when data volume changes.

### Example result

| Chunk size | Rows/s | Avg tx time | Replica lag |
|---|---|---|---|
| 100 | 9,000 | 11 ms | none |
| 1,000 | 31,000 | 32 ms | none |
| 5,000 | 34,000 | 150 ms | spikes 2 s |
| 20,000 | 35,000 | 600 ms | spikes 8 s |

Chosen: **1,000**: near-maximal throughput, short transactions, no replica lag.

## Q8. A scheduled job runs once locally but executes five times after deployment to five instances. Why does this happen?

`@Scheduled` is **in-process**: every running copy of the application has its own scheduler and triggers its own run. Locally there is one JVM; in production, five pods each fire at 02:00, so the job runs **five times**: duplicate emails, five copies of a report, double interest postings, or contention on the same rows.

```text
02:00  pod-1: generateStatements()
       pod-2: generateStatements()
       ...
       pod-5: generateStatements()
```

Spring has no built-in cluster awareness for `@Scheduled`. Kubernetes scaling or a blue/green deployment (old + new versions running together) makes it worse.

### Fixes

| Approach | How |
|---|---|
| **Distributed lock** around the run (most common) | **ShedLock** with a JDBC/Redis/Mongo lock provider: only the instance that acquires the lock runs (Q12) |
| **Leader election** | Spring Integration `LockRegistryLeaderInitiator`, Kubernetes leader election (Spring Cloud Kubernetes): only the leader schedules |
| **External scheduler** | Kubernetes **CronJob**, cloud schedulers (EventBridge Scheduler, Cloud Scheduler), Quartz in clustered mode, a workflow engine: triggers the job **once**, e.g. by calling an endpoint or launching a Spring Batch job |
| **Make the job itself safe to run concurrently** | Idempotent processing with DB-level claiming (`SELECT ... FOR UPDATE SKIP LOCKED`), so five instances share the work instead of duplicating it |
| **Separate deployment** for scheduled work | One replica "worker" deployment with scheduling enabled (`@Profile("scheduler")` / property toggle), web pods without it. Simple, but not HA unless combined with a lock |

Even with a lock, design the job to be **idempotent**: locks can expire or fail over (Q13).

## Q9. For heavy file processing, how would you decide whether the user should wait or the work should continue in the background?

### Decision factors

| Factor | User waits (synchronous) | Background (asynchronous) |
|---|---|---|
| Expected duration | Reliably **< a few seconds** (p99) | Seconds to hours, or unpredictable |
| Gateway/load balancer timeouts | Comfortably below (often 30–60 s) | Would exceed them |
| Does the user need the result to continue? | Yes, immediately (e.g. validate a small form file) | They can be notified later |
| Resource usage | Small, bounded | Heavy CPU/memory/DB: should be isolated and throttled |
| Failure handling | Simple retry by user | Needs retries, partial results, resume |
| Volume of concurrent uploads | Low | Spikes would overload request threads |

### Background pattern (asynchronous request-reply)

```text
1. POST /imports (upload)           -> stream file to object storage (S3) with checksum
2. Server creates import job row    -> status RECEIVED, returns 202 Accepted
                                       Location: /imports/{id}
3. Worker picks the job (queue/Kafka/Spring Batch) -> VALIDATING -> PROCESSING (progress %)
4. Client polls GET /imports/{id}   (or gets SSE/WebSocket/email/webhook notification)
5. Status COMPLETED / COMPLETED_WITH_ERRORS (+ link to error report) / FAILED
```

```json
{ "id": "imp_8f2c", "status": "PROCESSING", "processed": 4200000,
  "total": 10000000, "errors": 37, "errorReportUrl": null }
```

### Hybrid

- Do **quick validation synchronously** (file type, size, header columns, checksum) so the user gets immediate feedback on obvious problems, then process in the background.
- For medium files, wait up to N seconds; if not finished, switch to 202 with a status URL.

### Background work design points

- Durable job record and queue (not `@Async` in memory, which loses work on restart).
- Idempotent submission (idempotency key / file hash) to avoid duplicate imports on retried uploads.
- Per-tenant concurrency limits so one big customer doesn't starve others.
- Cancellation support and cleanup of temporary files.

## Q10. What challenges would you test for in large-file upload and processing workflows, including interrupted uploads and malformed input?

### Upload stage

| Challenge | What to test |
|---|---|
| **Size limits** | Files at, just over and far over the limit (`spring.servlet.multipart.max-file-size`, gateway/ingress body limits like nginx `client_max_body_size`); clear 413 errors |
| **Memory** | Uploads are streamed to disk/S3, not buffered in heap (`file-size-threshold`, `StreamingResponseBody`, direct-to-S3 **presigned URLs**) |
| **Interrupted uploads** | Network drop at 30%, 99%; client retry. Resumable uploads: S3 **multipart upload** (parts + complete), tus protocol; partial uploads cleaned up (S3 lifecycle rule for incomplete multipart uploads) |
| **Duplicate submissions** | Same file uploaded twice / double click: idempotency key or content hash → one job |
| **Integrity** | Checksum (MD5/SHA-256) validated after upload; truncated files detected |
| **Slow clients / timeouts** | Very slow upload doesn't hold threads indefinitely; read timeouts |
| **Concurrency** | Many simultaneous uploads: disk space, bandwidth, worker queue limits |
| **Security** | Wrong content type, zip bombs, path traversal in file names, malware scanning, authorization (user can only upload to their tenant) |

### Processing stage

| Challenge | What to test |
|---|---|
| **Malformed input** | Wrong delimiter, missing/extra columns, unclosed quotes, embedded newlines in quoted fields, wrong encoding (Windows-1252 vs UTF-8, BOM), invalid dates/numbers, empty file, header only |
| **Partial validity** | 37 bad rows out of 10 million: skip with an **error report** (line number, reason) vs fail whole file; thresholds (fail if > 1% bad) |
| **Business validation** | Unknown accounts, duplicates within the file and against existing data |
| **Crash and restart** | Kill the worker mid-file; restart continues from the last committed chunk without duplicates (Q11) |
| **Idempotent re-run** | Running the same file again doesn't double-insert |
| **Large volumes** | Performance test with the biggest realistic file (and 2× it); memory stays flat |
| **Downstream failures** | DB unavailable, deadlocks, timeouts: retries and eventual failure states |
| **Ordering/dependencies** | Files that must be processed in sequence (day 1 before day 2) |
| **Status reporting** | Progress, final counts, notifications, error report downloadable |
| **Cleanup** | Temp files removed, failed jobs leave no half-visible data (staging table pattern, then atomic switch) |

### Test techniques

Generated files (fixtures with edge cases and a generator for huge files), Testcontainers (PostgreSQL, LocalStack/MinIO for S3), fault injection (kill pods, Toxiproxy for network cuts), contract tests for the status API.

# Part 3: Advanced — Recovery, Coordination, and Scale

## Q11. A job processes nine million of ten million records and then crashes. How would you resume safely without unnecessarily repeating completed work?

### Two requirements

1. **Know exactly what was completed** (durable progress, committed together with the data).
2. **Make re-processing harmless** for the small overlap that is unavoidable (the in-flight chunk).

### With Spring Batch

- Each chunk commits its writes **and** the step's `ExecutionContext` (e.g. `txnReader.read.count = 9_000_000`) in the **same transaction** into `BATCH_STEP_EXECUTION_CONTEXT`.
- After the crash, the execution is left as `STARTED`/`FAILED`. Restart the **same job instance** (same identifying parameters):

```bash
java -jar import.jar --spring.batch.job.name=importTransactionsJob file=2026-12-10.csv
```

- The `FlatFileItemReader` (an `ItemStream`) reopens the file and **skips to line 9,000,001**; completed steps are not re-run.
- If the JVM died abruptly, the execution may still say `STARTED`: an operator (or a startup check) marks it `FAILED` (`JobOperator.abandon`/stop, or update status after verifying no process is running) so it can be restarted.

### Rules that make restart work

| Rule | Why |
|---|---|
| Readers must be **restartable and deterministic** | A DB reader must read in a **stable order** (`ORDER BY id`) so "position 9,000,000" means the same rows; prefer **keyset**-based readers (`JdbcPagingItemReader` with a sort key) over OFFSET, and avoid readers over data that changes during the run |
| Readers must have a **name** and `saveState=true` | State key in the execution context |
| Progress committed **atomically** with the output | Never "write data, then later save the position" in separate transactions |
| Writes are **idempotent** | `INSERT ... ON CONFLICT (txn_id) DO NOTHING` or upsert by business key: covers the last in-flight chunk and manual re-runs |
| External side effects (emails, API calls) | Record each effect with a unique key (outbox / "sent" table) so a retry doesn't repeat it |
| Multi-threaded steps | `saveState=false` is required for most readers; restart then needs another mechanism: use **partitioning** (each partition has its own restartable state) or a "processed" flag on source rows |

### Without Spring Batch (hand-rolled)

```sql
CREATE TABLE job_checkpoint (job_name TEXT, run_id TEXT, last_key BIGINT,
                             PRIMARY KEY (job_name, run_id));
```

Each chunk: `BEGIN; write chunk (idempotently); UPDATE job_checkpoint SET last_key = :maxKeyOfChunk; COMMIT;`. On restart, read `WHERE id > last_key ORDER BY id`.

### Alternatively: status on source rows

Mark source records `PROCESSED` in the same transaction as the output (claim with `FOR UPDATE SKIP LOCKED`); restarting simply picks rows still `PENDING`. Works well for queue-like tables and parallel workers.

## Q12. How would you coordinate a scheduled job across multiple application instances to prevent concurrent duplicate execution?

### Option 1: ShedLock (lock in a shared store)

```java
@Configuration
@EnableScheduling
@EnableSchedulerLock(defaultLockAtMostFor = "PT30M")
class SchedulerConfig {
    @Bean
    LockProvider lockProvider(DataSource ds) {
        return new JdbcTemplateLockProvider(JdbcTemplateLockProvider.Configuration.builder()
                .withJdbcTemplate(new JdbcTemplate(ds))
                .usingDbTime()                 // use DB clock, not each pod's clock
                .build());
    }
}

@Component
class StatementJob {
    @Scheduled(cron = "0 0 2 * * *", zone = "Europe/London")
    @SchedulerLock(name = "statementJob", lockAtMostFor = "PT2H", lockAtLeastFor = "PT5M")
    public void run() {
        LockAssert.assertLocked();
        jobLauncher.launch(statementJob, paramsFor(LocalDate.now()));
    }
}
```

```sql
CREATE TABLE shedlock (name VARCHAR(64) PRIMARY KEY, lock_until TIMESTAMP NOT NULL,
                       locked_at TIMESTAMP NOT NULL, locked_by VARCHAR(255) NOT NULL);
```

- All instances fire at 02:00; each tries `UPDATE shedlock SET lock_until = now + 2h WHERE name = 'statementJob' AND lock_until <= now`. **Only one update succeeds**; the others skip this run.
- `lockAtMostFor`: safety expiry if the holder dies (must exceed the **maximum** normal run time). `lockAtLeastFor`: keeps the lock briefly so instances with slightly skewed clocks don't run it again right after a short run.
- ShedLock is **not a scheduler** and doesn't queue skipped runs; the run simply happens on whichever node wins.

### Option 2: Spring Batch job instance uniqueness

Launch with identifying parameters (`runDate=2026-12-10`). The `JobRepository` refuses to start a **second** execution of an instance that is running (`JobExecutionAlreadyRunningException`) or completed (`JobInstanceAlreadyCompleteException`), using a database constraint on job instance keys. Combined with ShedLock, this gives **both** "one at a time" and "once per business date".

### Option 3: Leader election

Spring Integration's `LockRegistryLeaderInitiator` (JDBC/Redis lock registry) or Kubernetes leases (Spring Cloud Kubernetes leader election): only the leader's scheduler is active. Good when many jobs should run on one node.

### Option 4: External single trigger

Kubernetes `CronJob` with `concurrencyPolicy: Forbid`, Quartz clustered (`JobStoreTX` with `isClustered=true`, uses DB row locks), cloud schedulers, or a workflow engine (Temporal) triggering the job once.

### Which to choose

| Need | Choice |
|---|---|
| A few app-embedded periodic jobs | **ShedLock** (JDBC provider on the existing DB) |
| Many jobs, misfire handling, persistent schedules editable at runtime | Quartz clustered or a dedicated scheduler service (Q15) |
| Batch jobs with restart/audit | Spring Batch + ShedLock or external trigger |
| Kubernetes-native ops | CronJob running the batch app as a short-lived pod |

## Q13. The instance running a coordinated job fails halfway through. How would another instance take over while preventing duplicate business effects?

### Take-over mechanics

1. **Failure detection**: the lock has a **lease** (ShedLock `lock_until`, a heartbeat column updated every 30 s, or a Kubernetes lease). When the holder dies, the lease isn't renewed and expires.
2. **Another instance acquires the lock** at the next trigger or via a watchdog that checks for expired leases of running jobs.
3. **Mark the old execution failed**: the dead execution is still `STARTED` in the job repository; the new owner (or a recovery step) sets it to `FAILED`/`ABANDONED` after confirming the lease expired, then **restarts the same job instance** so it **continues from the last checkpoint** (Q11).

### The danger: the "dead" instance isn't dead

A long GC pause or a network partition can make the original holder look dead. Its lease expires, a second instance starts, then the first wakes up and **continues writing**: two writers.

### Preventing duplicate business effects

| Technique | How it helps |
|---|---|
| **Idempotent writes** | Upserts / unique constraints by business key (`statement(account_id, period)` unique): a duplicate attempt is a no-op |
| **Fencing tokens** | Each lock acquisition gets a monotonically increasing token (`job_run.epoch`). Writes include it: `UPDATE ... WHERE epoch = :myEpoch`, or the job checks `SELECT epoch` before each chunk commit and stops if it's no longer the owner. The stale owner's writes are rejected |
| **Checkpoint ownership in the same transaction** | The chunk commit updates `job_checkpoint SET last_key = ?, owner = ? WHERE job = ? AND owner = :me`; 0 rows updated → you've lost ownership → roll back and stop |
| **Item claiming** | Workers claim items with `UPDATE ... SET status='IN_PROGRESS', owner=?, lease_until=? WHERE status='PENDING'` (or `SKIP LOCKED`); expired leases are reclaimed; completion is conditional on still owning the item |
| **Effect records / outbox** | External effects (emails, payments, files to partners) are recorded with an idempotency key; a sender checks/inserts the key before sending, and downstream APIs receive the key |
| **Self-fencing** | The worker renews its lease well before expiry and **stops itself** if it can't renew (e.g. lease 2 min, renew every 30 s, abort if last renewal > 90 s ago) |

### Example flow

```text
pod-1: lease epoch 41, processed up to id 5,000,000, then GC pause 3 min
pod-2: lease expired -> acquires epoch 42, restarts from checkpoint 5,000,000
pod-1: wakes, tries to commit chunk with epoch 41 -> UPDATE ... WHERE epoch = 41 -> 0 rows
       -> rolls back, logs "lost leadership", exits
Result: each statement generated once (unique key), no double emails (outbox keys)
```

## Q14. A batch job works with 50 GB of data but performs poorly with 1 TB despite no code changes. What resource and algorithmic limits would you investigate?

At 20× the data, anything **worse than linear** explodes, and resources that used to fit in memory **stop fitting**.

### Algorithmic limits

| Pattern | At 50 GB | At 1 TB |
|---|---|---|
| O(n²) logic (nested loops, per-item lookups in lists, `List.contains`) | Tolerable | Impossible |
| Per-row queries (N+1, lookup per record) | Millions of round-trips | Billions; network latency dominates |
| OFFSET pagination | Pages get slower | Last pages take minutes each (use keyset) |
| Sorting / grouping that fit in memory | In-memory sort | Spills to disk, external merge sort |
| Hash maps of all keys (dedupe, joins in app memory) | Fits in heap | OOM or GC thrashing |
| Single-threaded step | Acceptable duration | Exceeds the batch window |

### Resource limits

| Resource | What to check |
|---|---|
| **Memory / cache** | DB working set no longer fits in buffer cache → disk reads; JVM heap and GC (allocation rate, full GCs) |
| **Disk I/O** | IOPS/throughput caps (cloud volume burst credits exhausted), temp space for sorts, WAL volume |
| **Database** | Index size vs memory, index maintenance cost during inserts (consider dropping secondary indexes during bulk load and rebuilding), lock escalation, autovacuum falling behind, replica lag, long transactions |
| **Network** | Bandwidth between job and DB/S3; cross-zone traffic |
| **Partition skew** | One partition holds 40% of data (one huge customer), so parallelism doesn't help |
| **External limits** | API rate limits, connection pool size, S3 request rates per prefix |
| **Time-based effects** | Job now overlaps with daytime traffic; contention with online load |

### Investigation approach

1. **Profile by phase**: read, process, write; per-step metrics from Spring Batch (`spring.batch.step`, chunk timings), DB time vs app time.
2. **Sample at increasing sizes** (50 GB, 200 GB, 500 GB) and plot runtime: linear, n log n, or quadratic? The curve shape points to the cause.
3. **Execution plans** of the job's queries at full scale (plan changes from index scans to sequential scans or nested loops gone wrong).
4. **System metrics**: CPU, iowait, disk queue depth, GC logs, DB wait events.

### Fixes

- **Set-based processing** in the database (one `INSERT ... SELECT`/`MERGE` instead of row-by-row).
- **Partitioning**: split by key ranges/date into partitions processed in parallel (Spring Batch partitioned steps, remote partitioning), with balanced partition sizes.
- **Bulk loading**: `COPY`, disable/rebuild non-essential indexes, unlogged staging tables, larger batches (within limits).
- **Incremental processing**: process only changed data (CDC, watermarks) instead of the full 1 TB each time.
- **Move to a distributed engine** when the work is really analytical (Spark/Databricks, Flink, BigQuery/Snowflake SQL) rather than forcing it through a single JVM and OLTP database.

## Q15. Design a distributed job scheduler supporting recurring jobs, execution tracking, retries, and recovery after worker failure. How would you define its execution guarantees?

### Step 1: Clarify requirements

**Functional**

- Register jobs: one-off (run at time T) and **recurring** (cron with time zone, fixed interval).
- Trigger executions on time; run them on a pool of workers.
- Track each execution: status, start/end, attempts, logs/output, who ran it.
- Retries with backoff and a maximum; timeouts per job; manual re-run, pause, cancel.
- Recover executions whose worker died.
- Concurrency policy per job: allow overlap, skip if running, or queue.

**Non-functional**

- No missed triggers during scheduler restarts (catch-up policy per job: run once, run all missed, or skip).
- High availability of the scheduler itself; horizontally scalable workers.
- Clear **execution guarantee**: at-least-once execution with idempotency support (exactly-once *effect* is the job's responsibility).
- Auditability; multi-tenant isolation; observability.

### Step 2: Estimate scale

- 50,000 job definitions, average once per hour, peaks at the top of the hour (cron alignment): ~**15,000 triggers in the first second of a busy hour** if many jobs use `0 * * * *`.
- Executions: 50,000/hour ≈ 1.2 million/day; each execution record ~1 KB → ~1.2 GB/day; keep 90 days ≈ 110 GB (partition by day).
- Job durations: seconds to hours; up to 5,000 running concurrently.
- **What this tells us:** the trigger loop must handle bursts (spread jobs with jitter, batch-claim due triggers); state fits comfortably in PostgreSQL with partitioning; workers must pull work with leases rather than hold long DB transactions.

### Step 3: High-level design

```text
            +-------------------+      +--------------------------+
API/UI ---> | Scheduler API     | ---> | PostgreSQL               |
            | (CRUD jobs, runs) |      | job, trigger, execution, |
            +-------------------+      | execution_attempt        |
                                       +--------------------------+
                                          ^            ^
+------------------------+  claims due    |            | heartbeats, results
| Trigger service (N)    | --triggers-----+            |
| leader or SKIP LOCKED  |  creates execution rows     |
+------------------------+  -> enqueue -> [ queue: Kafka / SQS / DB table ]
                                               |
                                               v
                                     +--------------------+
                                     | Workers (M)        |  run handler, heartbeat,
                                     | lease-based claims |  report result
                                     +--------------------+
Reaper: finds executions with expired leases -> retry or fail
```

### Step 4: Deep dive

**Data model**

```sql
CREATE TABLE job (
    id              BIGINT PRIMARY KEY,
    name            TEXT UNIQUE NOT NULL,
    schedule        TEXT NOT NULL,             -- cron or interval
    time_zone       TEXT NOT NULL DEFAULT 'UTC',
    handler         TEXT NOT NULL,             -- which worker code to run
    payload         JSONB,
    concurrency     TEXT NOT NULL DEFAULT 'SKIP_IF_RUNNING',
    max_attempts    INT  NOT NULL DEFAULT 3,
    timeout_sec     INT  NOT NULL DEFAULT 3600,
    misfire_policy  TEXT NOT NULL DEFAULT 'RUN_ONCE',
    next_fire_at    TIMESTAMPTZ NOT NULL,
    paused          BOOLEAN NOT NULL DEFAULT false
);
CREATE INDEX ix_job_due ON job (next_fire_at) WHERE NOT paused;

CREATE TABLE execution (
    id               BIGINT PRIMARY KEY,
    job_id           BIGINT NOT NULL REFERENCES job(id),
    scheduled_for    TIMESTAMPTZ NOT NULL,
    status           TEXT NOT NULL,   -- QUEUED, RUNNING, SUCCEEDED, FAILED,
                                      -- RETRY_WAIT, DEAD
    attempt          INT NOT NULL DEFAULT 0,
    worker_id        TEXT,
    lease_until      TIMESTAMPTZ,
    fencing_token    BIGINT NOT NULL DEFAULT 0,
    next_attempt_at  TIMESTAMPTZ,
    last_error       TEXT,
    UNIQUE (job_id, scheduled_for)       -- one execution per trigger time: no duplicates
);
```

**Triggering (no duplicate executions per trigger time)**

```sql
-- any number of trigger nodes can run this safely
WITH due AS (
    SELECT id FROM job
    WHERE next_fire_at <= now() AND NOT paused
    ORDER BY next_fire_at
    LIMIT 500
    FOR UPDATE SKIP LOCKED
)
UPDATE job j SET next_fire_at = :computedNext      -- computed per job from its cron
FROM due WHERE j.id = due.id
RETURNING j.id, j.next_fire_at;
-- then INSERT INTO execution (job_id, scheduled_for, status) ... ON CONFLICT DO NOTHING
```

The `UNIQUE (job_id, scheduled_for)` constraint makes trigger creation idempotent even if two trigger nodes race or one crashes mid-way. Misfires after downtime are handled by the job's policy (create one execution for the latest missed time, or one per missed time, or skip).

**Claiming and running (lease-based)**

```sql
UPDATE execution
SET status = 'RUNNING', worker_id = :me, attempt = attempt + 1,
    lease_until = now() + interval '2 minutes',
    fencing_token = fencing_token + 1
WHERE id = (SELECT id FROM execution
            WHERE status IN ('QUEUED','RETRY_WAIT')
              AND (next_attempt_at IS NULL OR next_attempt_at <= now())
            ORDER BY scheduled_for
            LIMIT 1 FOR UPDATE SKIP LOCKED)
RETURNING id, job_id, fencing_token;
```

- The worker **heartbeats** every 30 s: `UPDATE execution SET lease_until = now() + 2 min WHERE id = ? AND fencing_token = ?`. If 0 rows are updated, it has lost the execution and must stop.
- Completion is conditional on the token: `UPDATE ... SET status = 'SUCCEEDED' WHERE id = ? AND fencing_token = ?`.
- The **handler receives** `executionId`, `scheduledFor` and the fencing token, so it can use them as **idempotency keys** for its own effects.

**Failure handling**

| Failure | Handling |
|---|---|
| Handler throws | `attempt < max_attempts` → `RETRY_WAIT` with `next_attempt_at = now + backoff × 2^attempt + jitter`; else `DEAD` + alert |
| Worker crashes | Lease expires; the **reaper** moves the execution back to `RETRY_WAIT` (counts as an attempt) |
| Timeout | Reaper marks it timed out; worker self-cancels when the timeout passes |
| Trigger node crashes | Other trigger nodes continue (SKIP LOCKED); unique constraint prevents duplicates |
| DB failover | Clients retry; leases measured with **DB time** to avoid clock skew between nodes |

**Concurrency policies**

`SKIP_IF_RUNNING`: when triggering, don't create an execution if one for this job is `RUNNING` (or create it as `SKIPPED` for audit). `QUEUE`: create it, workers run them in order per job. `ALLOW`: run in parallel.

### Execution guarantees (state them explicitly)

| Guarantee | Statement |
|---|---|
| **Trigger** | Each (job, scheduled time) produces **at most one execution record**, and (barring the misfire policy) **at least one** |
| **Execution** | **At-least-once**: an execution may run more than once (worker died after doing the work but before reporting, or a paused worker lost its lease) |
| **Exactly-once effects** | **Not provided by the scheduler**; achieved by handlers using the execution ID / fencing token as idempotency keys and conditional writes |
| **Mutual exclusion** | Best-effort with leases + **fencing** to reject stale owners' writes |
| **Timing** | Executions start within a bounded delay of the scheduled time under normal load (e.g. p99 < 5 s); not a real-time guarantee |

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| PostgreSQL as the coordination store | Simple, transactional, unique constraints, SKIP LOCKED | Becomes the bottleneck at very high trigger rates; needs partitioning and tuning |
| Separate queue (Kafka/SQS) for dispatch | Scales workers, buffering | Two systems to keep consistent (use outbox from execution table) |
| Leases with heartbeats | Detects dead workers | Lease length trade-off: short = fast recovery but more false takeovers; long = slow recovery |
| At-least-once | Simple and robust | Handlers must be idempotent |
| Top-of-hour cron alignment | Familiar for users | Thundering herd: add jitter or spread schedules |

**Alternatives** to building it: Quartz (clustered JDBC store), db-scheduler, JobRunr, Temporal (durable workflows with retries and timers), Kubernetes CronJobs, cloud schedulers. I'd build only if requirements (multi-tenant control, custom guarantees, scale) aren't met by these.

### Before/after: how an answer sounds

**Before**

> "I'd use a cron library on several servers with a lock so only one runs each job."

**After**

> "Job definitions and executions live in PostgreSQL. Trigger nodes claim due jobs with SKIP LOCKED and create execution rows, and a unique key on job and scheduled time makes triggering idempotent. Workers claim executions with a lease and a fencing token, heartbeat, and finish with conditional updates, so a stale worker can't overwrite results. A reaper retries expired leases with exponential backoff up to a limit, then marks them dead. The guarantee is at-least-once execution with one execution record per trigger time; exactly-once effects come from handlers using the execution ID as an idempotency key."

### Remember this

**A scheduler can promise one trigger record and at-least-once execution; exactly-once effects need idempotent handlers and fencing.**

### Quick self-check

A worker pauses for 3 minutes (GC), its 2-minute lease expires and another worker re-runs the execution. How do you stop the first worker's late result from overwriting the second's?

*(Answer: Each claim increments a fencing token. All heartbeats and the final status update include `WHERE fencing_token = :myToken`. The first worker holds the old token, so its updates affect 0 rows, and it stops. Handlers also use the execution ID/token as an idempotency key for external effects.)*
