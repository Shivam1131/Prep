# Java Interview Answers

**Category 19: Distributed Systems & Resilience (45 Questions)**

# Questions

This set has **45 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic questions

**Q1.** What is a distributed system, and what challenges arise when operations span multiple services?

**Q2.** What is a partial failure, and how does it differ from a complete system failure?

**Q3.** What is the CAP theorem, and what trade-off does a network partition introduce?

**Q4.** What is the difference between strong consistency and eventual consistency?

**Q5.** What is a cascading failure, and how can it spread between services?

**Q6.** How do timeout, retry, circuit breaker, and fallback mechanisms differ?

**Q7.** What is the circuit breaker pattern, and how do its closed, open, and half-open states work?

**Q8.** What is the bulkhead pattern, and how does it isolate failures?

**Q9.** What is exponential backoff, and why is jitter useful when retrying requests?

**Q10.** How does rate limiting differ from limiting concurrent requests?

**Q11.** What is idempotency, and why is it important when operations may be retried?

**Q12.** What is a distributed transaction, and why is it more difficult to manage than a local transaction?

**Q13.** What is two-phase commit, and what limitations does it introduce?

**Q14.** What is the Saga pattern, and what is a compensating action?

**Q15.** What is the transactional outbox pattern, and what problem does it solve?

## Intermediate questions

**Q16.** How would you implement and configure a circuit breaker using Resilience4j in Spring Boot?

**Q17.** How would you choose circuit breaker failure thresholds, observation windows, and recovery settings?

**Q18.** Which failures should trigger retries, and which should fail immediately?

**Q19.** How would you choose timeout and retry settings for a request that passes through several services?

**Q20.** How does the order of retry and circuit breaker execution affect system behavior?

**Q21.** How would you isolate downstream dependencies using separate thread pools or concurrency limits?

**Q22.** How would you design a fallback that remains useful without hiding failures or returning misleading results?

**Q23.** How would you implement rate limiting across multiple instances of a service?

**Q24.** How do Saga orchestration and choreography differ, and when would you choose each?

**Q25.** How would you choose between a Saga and two-phase commit?

**Q26.** How would you implement an order-processing Saga involving inventory, payment, and shipping?

**Q27.** How does a compensating action differ from rolling back a database transaction?

**Q28.** How would you implement a transactional outbox in Spring Boot, including event publication and duplicate handling?

**Q29.** How would you design idempotency keys, including who generates them, where they are stored, and how long they remain valid?

**Q30.** What is CQRS, how does it relate to event sourcing, and when would their benefits justify the additional complexity?

## Advanced and scenario-based questions

**Q31.** A downstream service becomes slow, and upstream retries multiply its traffic. How would you stop the retry storm and support recovery?

**Q32.** Each service in a call chain retries independently. How would you prevent excessive total attempts and response times?

**Q33.** A circuit breaker repeatedly switches between open and half-open states. How would you investigate and tune its behavior?

**Q34.** Your primary dependency fails, and every request switches to a fallback dependency. How would you prevent the fallback from becoming overloaded?

**Q35.** Two requests with the same idempotency key arrive simultaneously at different application instances. How would you ensure only one performs the operation?

**Q36.** A client reuses an idempotency key with a different request payload. How should the system handle it?

**Q37.** A payment succeeds, but the service crashes before returning a response. How would you allow a safe retry without charging the customer twice?

**Q38.** An idempotency record expires before a delayed retry arrives. How would you handle the risk of duplicate processing?

**Q39.** Two services must update related data, but a distributed database transaction is unavailable. How would you maintain business consistency?

**Q40.** A Saga step fails, and its compensating action also fails. How would you recover and track the unresolved operation?

**Q41.** An outbox publisher sends an event successfully but crashes before marking it as published. How would you handle the subsequent republishing?

**Q42.** A database update succeeds, but search results or a CQRS read model remain stale. How would you manage the delay and detect failures to converge?

**Q43.** A distributed lock expires while its original owner is still working. What can go wrong, and how would you prevent conflicting updates?

**Q44.** During a network partition, how would you decide which operations remain available and which must reject or defer requests to preserve correctness?

**Q45.** How would you test a distributed workflow against timeouts, duplicate requests, service crashes, and failed compensations?

---

# Part 1: Basic Questions

Versions used in this file: **Java 21/25**, **Spring Boot 3.5 / 4.0**, **Resilience4j 2.x** (`resilience4j-spring-boot3`), **Spring Cloud CircuitBreaker**, **PostgreSQL 17**, **Kafka 4.x** and **Redis 7/8**. Spring Framework 7 also adds built-in `@Retryable` and `@ConcurrencyLimit` annotations (package `org.springframework.resilience.annotation`, enabled with `@EnableResilientMethods`); both are mentioned where relevant. Running example: an order platform with order, inventory, payment and shipping services.

## Q1. What is a distributed system, and what challenges arise when operations span multiple services?

### Meaning

A **distributed system** is a set of independent processes, on different machines, that communicate over a network and cooperate to look like one system to its users. A microservices platform, a Kafka cluster and a replicated database are all distributed systems.

### Challenges when one operation spans several services

| Challenge | What it means in practice |
|---|---|
| **Unreliable network** | Messages can be lost, delayed, duplicated or reordered. A timeout doesn't tell you whether the other side did the work |
| **Partial failure** | One service is down while others run (Q2) |
| **Latency** | Every hop adds milliseconds; tail latency (p99) of a chain is worse than any single service |
| **No shared clock** | Clocks drift; you can't order events across machines by timestamp reliably (use versions, sequence numbers, logical clocks) |
| **No shared transaction** | Updating order DB and payment DB atomically isn't possible with a local transaction (Q12) |
| **Consistency vs availability** | During partitions you must choose (Q3) |
| **Concurrency** | Many instances act on the same data at once: races, duplicate processing, need for locks/fencing |
| **Duplicates** | Retries and at-least-once delivery mean the same request/event arrives twice: idempotency (Q11) |
| **Cascading failures** | A slow dependency exhausts callers' threads (Q5) |
| **Observability** | One user request spans many logs: tracing and correlation IDs needed |
| **Testing** | Failure combinations are many and timing-dependent (Q45) |

### The "fallacies of distributed computing"

The network is reliable; latency is zero; bandwidth is infinite; the network is secure; topology doesn't change; there is one administrator; transport cost is zero; the network is homogeneous. Every one of these is false, and designs that assume them break in production.

## Q2. What is a partial failure, and how does it differ from a complete system failure?

### Meaning

A **partial failure** is when **some components fail while others keep working**. A **complete failure** is when the whole system is down.

| | Complete failure | Partial failure |
|---|---|---|
| Example | The single server loses power | Payment service is down; catalog and search work; inventory is slow |
| Detection | Obvious: nothing responds | Hard: some requests succeed, some fail, some hang |
| Ambiguity | None | **"Did it happen?"**: a timed-out call may have succeeded on the other side |
| Typical in | Monoliths on one machine | Every distributed system, all the time |
| Handling | Restart / fail over the whole thing | Timeouts, retries, idempotency, circuit breakers, fallbacks, compensation |

### Why partial failure is the hard one

```text
Order service --charge(€50)--> Payment service
                  ... no response after 2 s ...
Possibilities: 1) request lost, nothing charged
               2) charged, response lost
               3) still processing (slow)
The caller cannot tell which one happened.
```

So designs must make operations **safe to retry** (idempotency keys), be able to **ask for status** ("what happened to payment X?"), and have **reconciliation** for unresolved cases.

### A useful mindset

Design every remote call assuming it can: succeed, fail, time out, succeed twice, or succeed late.

## Q3. What is the CAP theorem, and what trade-off does a network partition introduce?

### Meaning

For a distributed data store, **CAP** says that during a **network partition** (P) you can't have both:

- **Consistency (C)**: every read sees the latest successful write (linearizability).
- **Availability (A)**: every request to a non-failed node gets a non-error response.

Partitions **will** happen in real networks, so the real choice is **what to do while partitioned**: refuse some requests (CP) or answer with possibly stale/conflicting data (AP).

```text
        Network partition
 [Node A] ---- X ---- [Node B]
 client writes x=2 to A; client reads x from B:
 CP choice: B refuses (or A refuses the write) -> consistent but unavailable
 AP choice: B returns old x=1                  -> available but stale
```

### Examples

| System / mode | Choice during partition |
|---|---|
| ZooKeeper, etcd, Consul KV (Raft/ZAB quorum) | **CP**: minority side rejects writes |
| Cassandra/DynamoDB with low consistency levels, Eureka | **AP**: serve and reconcile later |
| Cassandra with QUORUM reads + writes | Closer to CP for those operations |
| PostgreSQL primary + async replica | Reads from replica are available but may be stale |

### PACELC: the full picture

**If Partition** → choose **A or C**; **Else** (normal operation) → choose **Latency or Consistency**. Even without partitions, synchronous replication costs latency. Example: DynamoDB is PA/EL by default; Spanner is PC/EC.

### Interview point

CAP is per **operation**, not per company: a shop can keep browsing available (AP, cached catalog) while making payment capture consistent (CP: reject if unsure) (Q44).

## Q4. What is the difference between strong consistency and eventual consistency?

| | **Strong consistency** | **Eventual consistency** |
|---|---|---|
| Guarantee | After a write completes, **every** subsequent read returns it | If no new writes happen, all replicas **eventually** converge; reads may be stale meanwhile |
| Cost | Coordination: quorum/synchronous replication, higher latency, less availability in partitions | Low latency, high availability |
| Examples | Single PostgreSQL primary, Spanner, etcd | DNS, CDN caches, async replicas, search indexes, CQRS read models, cross-service data via events |
| Typical use | Balances, inventory reservation, unique usernames | Product views, likes counters, search, recommendations, notifications |

### Example

You change your profile name. With **strong** consistency, the next page load shows the new name everywhere. With **eventual** consistency, the header (served from a cache) might show the old name for a few seconds.

### Useful intermediate guarantees

| Guarantee | Meaning |
|---|---|
| **Read-your-writes** | A user always sees their own updates (route their reads to the primary for a short time, or include a version token) |
| **Monotonic reads** | A user never sees data go "back in time" (stick to one replica) |
| **Causal consistency** | If B was caused by A, everyone sees A before B |
| **Bounded staleness** | Reads at most N seconds behind |

Most microservice systems are **strongly consistent inside a service** (its own DB) and **eventually consistent between services**.

## Q5. What is a cascading failure, and how can it spread between services?

### Meaning

A **cascading failure** is when a failure in one component causes failures in others, which cause more, until a large part of the system is down.

### How it spreads: a typical chain

```text
1. Payment's DB gets slow; payment responses take 10 s instead of 100 ms
2. Order service threads wait on payment (no/long timeout); its 200-thread pool fills
3. Order stops answering ALL requests, even ones not needing payment
4. Gateway threads wait on order; gateway connections pile up
5. Clients retry, multiplying load (retry storm)
6. Health checks fail, instances restart, remaining instances get even more load
=> whole platform down because one DB was slow
```

### Spreading mechanisms

| Mechanism | Example |
|---|---|
| **Resource exhaustion** | Threads, connections, memory held by waiting requests |
| **Retry amplification** | 3 layers × 3 retries = 27 attempts per user request (Q32) |
| **Load redistribution** | One instance dies, others take its load and also die |
| **Shared dependencies** | All services use one Redis/DB; its saturation hits everyone |
| **Failover overload** | Fallback dependency can't handle the full load (Q34) |
| **Synchronized behaviour** | All clients reconnecting/retrying at the same instant (thundering herd) |

### Defences

Timeouts on every call; circuit breakers; bulkheads per dependency; retries with backoff + jitter and a retry budget; load shedding (reject early with 503/429 when overloaded); autoscaling with headroom; asynchronous decoupling; health checks that don't restart instances just because a dependency is down (liveness vs readiness).

## Q6. How do timeout, retry, circuit breaker, and fallback mechanisms differ?

| Mechanism | Question it answers | What it does | Example |
|---|---|---|---|
| **Timeout** | "How long will I wait?" | Stops waiting after a limit; frees resources | Payment call fails after 2 s instead of hanging for 60 s |
| **Retry** | "Should I try again?" | Repeats a failed call, ideally with backoff | Retry once on connection reset (transient failure) |
| **Circuit breaker** | "Should I even try right now?" | After many failures, **stops calling** for a while (fail fast), then probes | Payment failing 60% → reject immediately for 30 s, then test with a few calls |
| **Fallback** | "What do I return instead?" | Provides an alternative result when the call fails or is rejected | Show cached recommendations, or "payment pending" status |

### How they work together

```text
request -> [circuit breaker open?] --yes--> fallback
              | no
              v
          call with timeout --success--> result
              | failure (timeout / 5xx / connection error)
              v
          retry? (transient + idempotent + attempts left) --yes--> wait backoff, call again
              | no
              v
          record failure in circuit breaker -> fallback or error
```

### Key differences

- A **timeout** limits one attempt; a **retry** adds attempts (more load); a **circuit breaker** removes attempts (less load); a **fallback** changes the response.
- Retries help with **brief, random** failures; circuit breakers help with **sustained** failures.
- Without timeouts, none of the others work well: a hung call never "fails".

## Q7. What is the circuit breaker pattern, and how do its closed, open, and half-open states work?

### Meaning

A **circuit breaker** wraps calls to a dependency and tracks their outcomes. When failures exceed a threshold, it **opens** and fails calls **immediately** without calling the dependency, protecting both the caller (no blocked threads) and the struggling dependency (time to recover).

```text
            failure rate >= threshold
  CLOSED  -------------------------------->  OPEN
  (calls pass,                               (calls rejected immediately,
   outcomes recorded)                         CallNotPermittedException)
     ^                                           |
     | trial calls succeed                       | wait duration elapses
     |                                           v
     +---------------  HALF_OPEN  <--------------+
                     (limited trial calls)
                          |
                          | trial calls fail -> back to OPEN
```

### States in Resilience4j terms

| State | Behaviour | Defaults (Resilience4j 2.x) |
|---|---|---|
| **CLOSED** | Normal; records results in a sliding window (count-based or time-based) | `slidingWindowSize=100`, `minimumNumberOfCalls=100`, `failureRateThreshold=50` |
| **OPEN** | Rejects every call with `CallNotPermittedException`; fallback can run | `waitDurationInOpenState=60s` |
| **HALF_OPEN** | Allows a limited number of trial calls; if their failure rate is below the threshold → CLOSED, else → OPEN | `permittedNumberOfCallsInHalfOpenState=10` |

Slow calls also count: if the **slow-call rate** (calls slower than `slowCallDurationThreshold`, default 60 s) exceeds `slowCallRateThreshold` (default 100%), it opens. Additional states: `DISABLED`, `FORCED_OPEN`, `METRICS_ONLY` (manual control).

### Example

Payment: window of the last 50 calls, open at 50% failures, stay open 20 s, then 5 trial calls. During the 20 s, checkout immediately shows "Payment temporarily unavailable, your cart is saved" instead of hanging.

## Q8. What is the bulkhead pattern, and how does it isolate failures?

### Meaning

Named after ship compartments: a **bulkhead** partitions resources so one failing part can't consume everything. In services: give each dependency (or type of work) its **own limited pool** of threads/connections/permits.

```text
Without bulkhead:                      With bulkheads:
Order service: 200 shared threads      Order service:
  payment slow -> all 200 threads        payment pool:  max 30 concurrent
  stuck on payment                       inventory pool: max 30 concurrent
  => inventory, catalog calls fail too   catalog pool:   max 50 concurrent
                                         payment slow -> only 30 stuck; others work
```

### Types

| Type | How | Resilience4j |
|---|---|---|
| **Semaphore / concurrency limit** | Max N concurrent calls; extra calls wait briefly or are rejected | `Bulkhead` (`maxConcurrentCalls`, `maxWaitDuration`) |
| **Thread-pool bulkhead** | Calls run in a dedicated bounded thread pool + queue | `ThreadPoolBulkhead` (`maxThreadPoolSize`, `coreThreadPoolSize`, `queueCapacity`) |
| **Infrastructure bulkheads** | Separate connection pools, separate instances/deployments for critical vs batch traffic, separate Kafka consumer groups, cell-based architecture | — |

### Notes

- With **virtual threads**, threads are cheap, so thread exhaustion is less of a risk, but downstream capacity (DB connections, the dependency itself) still needs **concurrency limits** (semaphores, Spring 7 `@ConcurrencyLimit`).
- Bulkheads limit the blast radius; they don't fix the slow dependency. Combine with timeouts and circuit breakers.

## Q9. What is exponential backoff, and why is jitter useful when retrying requests?

### Exponential backoff

Increase the wait between retries exponentially: `delay = base × multiplier^attempt`, capped at a maximum.

```text
base 200 ms, multiplier 2, cap 5 s:
attempt 1 fails -> wait 200 ms
attempt 2 fails -> wait 400 ms
attempt 3 fails -> wait 800 ms
attempt 4 fails -> wait 1.6 s  ... up to 5 s
```

It gives a struggling dependency more and more time to recover, instead of hammering it at a constant rate.

### Why jitter

If 10,000 clients fail at the same moment (a dependency blip), plain exponential backoff makes them all retry **at the same moments** (200 ms, 600 ms, 1.4 s...): synchronized waves that knock the dependency over again (**thundering herd**).

**Jitter** adds randomness so retries spread out:

| Strategy | Formula |
|---|---|
| **Full jitter** (recommended by AWS analysis) | `sleep = random(0, min(cap, base × 2^attempt))` |
| Equal jitter | `temp = min(cap, base × 2^attempt); sleep = temp/2 + random(0, temp/2)` |
| Decorrelated jitter | `sleep = min(cap, random(base, previous_sleep × 3))` |

```text
no jitter:     ||||||       ||||||            ||||||     (waves)
full jitter:   | || |  | ||  |  | |  || |  |  ||   |   (spread)
```

### Resilience4j

```yaml
resilience4j.retry.instances.payment:
  max-attempts: 3
  wait-duration: 200ms
  enable-exponential-backoff: true
  exponential-backoff-multiplier: 2
  enable-randomized-wait: true
  randomized-wait-factor: 0.5          # +/- 50% jitter
```

Spring Retry supports randomised backoff (`@Backoff(random = true)`), and the Spring Framework 7 `@Retryable` has `delay`, `multiplier`, `maxDelay` and `jitter` attributes.

## Q10. How does rate limiting differ from limiting concurrent requests?

| | **Rate limiting** | **Concurrency limiting** |
|---|---|---|
| Limits | Number of requests **per time unit** (100 req/s) | Number of requests **in flight at the same time** (max 20) |
| Protects against | High request **arrival** rates, abuse, quota overuse, cost | Resource exhaustion from **slow** requests (threads, connections, memory) |
| Reacts to slowness? | No: 100 req/s is allowed even if each takes 30 s (3,000 in flight) | Yes: slow responses hold permits, so fewer new requests are admitted |
| Typical algorithms | Token bucket, leaky bucket, fixed/sliding window | Semaphore, bulkhead, adaptive limits (TCP-Vegas/AIMD like Netflix concurrency-limits) |
| Typical response | `429 Too Many Requests` with `Retry-After` | Wait briefly or reject with `503` |
| Typical place | API gateway per client/API key; outbound calls to quota-limited APIs | Around a dependency (bulkhead), server request handling |
| Resilience4j | `RateLimiter` (`limitForPeriod`, `limitRefreshPeriod`, `timeoutDuration`) | `Bulkhead` / `ThreadPoolBulkhead`; Spring 7 `@ConcurrencyLimit` |

### Example

A PSP allows 50 req/s per merchant → **rate-limit** outbound calls to 50/s. The same PSP becomes slow (5 s per call) → at 50 req/s that's 250 concurrent calls holding connections; a **concurrency limit** of 40 protects your service.

**Little's law** connects them: concurrency = arrival rate × latency. A rate limit bounds the first factor, a concurrency limit bounds the result.

## Q11. What is idempotency, and why is it important when operations may be retried?

### Meaning

An operation is **idempotent** if performing it **many times has the same effect as performing it once**.

| Idempotent | Not idempotent |
|---|---|
| `PUT /users/42 {name:"Asha"}` | `POST /payments {amount:50}` (each call charges again) |
| `DELETE /carts/7` | `UPDATE account SET balance = balance - 50` |
| `UPDATE order SET status='SHIPPED' WHERE id=1` | "Send email" |
| Setting a value, upserts | Incrementing counters, appending |

### Why it matters

Retries and at-least-once messaging are unavoidable:

- Client times out and retries, but the first request actually succeeded.
- Kafka redelivers after a consumer crash before committing the offset.
- Load balancer retries on another instance.
- User double-clicks "Pay".

Without idempotency these cause **double charges, duplicate orders, duplicate emails**.

### How to make non-idempotent operations safe

| Technique | Example |
|---|---|
| **Idempotency key** supplied by the client | `Idempotency-Key: 9f1c...` stored with the result; repeats return the stored result (Q29) |
| **Natural business key + unique constraint** | `UNIQUE(order_id)` on payments; insert `ON CONFLICT DO NOTHING` |
| **Processed-message table** for consumers | Store event IDs; skip if already processed (in the same DB transaction as the effect) |
| **Conditional updates / state machines** | `UPDATE orders SET status='PAID' WHERE id=? AND status='PENDING'` |
| **Versioning** | Apply an update only if `version` matches (optimistic locking) |
| **Absolute instead of relative changes** | "Set stock to 8" instead of "decrement by 2" where feasible |

**Rule:** only retry operations that are idempotent, or made idempotent.

## Q12. What is a distributed transaction, and why is it more difficult to manage than a local transaction?

### Meaning

A **distributed transaction** updates data in **more than one resource** (two databases, a database and a message broker, two services) and must be all-or-nothing across them.

```text
Local transaction:        BEGIN; update orders; update order_lines; COMMIT;   (one DB, ACID)
Distributed transaction:  update order DB  +  update payment DB  +  publish Kafka event
                          all must succeed or none
```

### Why it's harder

| Difficulty | Explanation |
|---|---|
| **No single coordinator of truth** | Each resource commits independently; someone must coordinate (2PC) or the design must tolerate in-between states (sagas) |
| **Partial failure** | One participant commits, another crashes; the network fails between "prepare" and "commit" |
| **Blocking and locks** | Participants hold locks while waiting for the coordinator: lower throughput, risk of long blocking |
| **Latency** | Extra round trips for prepare/commit |
| **Availability** | All participants must be up; availability multiplies (0.999³ ≈ 0.997) |
| **Technology support** | Many modern systems (Kafka with external DBs, most REST APIs, many NoSQL stores, cloud services) don't support XA |
| **Isolation across services** | Other requests can see intermediate states (sagas lack isolation) |
| **Operations** | In-doubt transactions need manual resolution; heuristic outcomes |

### In microservices

Each service owns its DB, and services talk over HTTP/Kafka, so classic distributed transactions are usually **unavailable or undesirable**. Instead: **sagas** (Q14), **transactional outbox** (Q15), **idempotent consumers**, and designing boundaries so strongly consistent data lives in one service.

## Q13. What is two-phase commit, and what limitations does it introduce?

### How 2PC works

```text
Coordinator (transaction manager)        Participants (DB A, DB B)
Phase 1: PREPARE  ------------------->   each writes changes durably, locks rows,
                  <-------------------   votes YES (prepared) or NO
Phase 2: if all YES: COMMIT ---------->  commit, release locks
         if any NO / timeout: ROLLBACK ->  roll back
```

In Java: **XA** transactions through JTA (Narayana, Atomikos) with XA-capable resources (PostgreSQL `PREPARE TRANSACTION`, Oracle, IBM MQ, ActiveMQ Artemis).

### Limitations

| Limitation | Why |
|---|---|
| **Blocking** | If the coordinator crashes after participants voted YES, they stay **in doubt**, holding locks until it recovers |
| **Coordinator is a single point of failure** | Needs durable logs and HA |
| **Latency** | Two round trips + forced disk writes on every participant |
| **Reduced throughput** | Locks held across the network round trips |
| **Availability** | Every participant must be available to commit |
| **Limited support** | Kafka (no XA), REST services, most cloud managed services, many NoSQL stores |
| **Coupling** | Services must share a transaction manager and expose their databases: contrary to service autonomy |
| **Operational pain** | Orphaned prepared transactions (`pg_prepared_xacts`) block vacuum and hold locks |

3PC and consensus-based commit (Paxos Commit, as in Spanner) reduce blocking but add complexity.

### When 2PC is still reasonable

Within one organisation's infrastructure, few participants that support XA, low volume, and a strong need for atomicity (e.g. moving data between two databases in a legacy enterprise system, DB + JMS queue).

## Q14. What is the Saga pattern, and what is a compensating action?

### Saga

A **saga** splits a business transaction spanning services into a **sequence of local transactions**. Each step commits in its own service and triggers the next step (via events or an orchestrator). If a step fails, previously completed steps are undone by **compensating actions**.

```text
Happy path:
T1 Order: create order (PENDING)
T2 Inventory: reserve items
T3 Payment: charge card
T4 Shipping: schedule shipment
T5 Order: mark CONFIRMED

Payment fails at T3:
C2 Inventory: release reservation
C1 Order: mark CANCELLED (reason: payment declined)
```

### Compensating action

A **compensating action** is a new business operation that **semantically reverses** the effect of a committed step: release stock, refund payment, cancel shipment, send an apology email. It isn't a database rollback: the original change was committed and may have been seen by others (Q27).

### Properties of a saga

- **ACD without I**: atomic in outcome (eventually all or compensated), consistent, durable, but **not isolated**: other transactions can see intermediate states ("PENDING" orders, reserved stock). Countermeasures: semantic locks (status fields), commutative updates, reordering steps (put risky/irreversible steps last).
- Steps and compensations must be **idempotent** and **retryable**.
- Some steps can't be compensated (email sent, goods shipped): order the saga so **pivot** (point of no return) and irreversible steps come last.

### Coordination styles

**Orchestration** (a central orchestrator tells each service what to do) or **choreography** (services react to each other's events) (Q24).

## Q15. What is the transactional outbox pattern, and what problem does it solve?

### The problem: dual write

```java
@Transactional
public void placeOrder(Order o) {
    orderRepository.save(o);                       // DB commit happens at method end
    kafkaTemplate.send("orders", o.id(), event);   // separate system
}
```

- If Kafka send succeeds and the DB transaction then rolls back → **event for an order that doesn't exist**.
- If the DB commits and the app crashes before/while sending → **order without event**; downstream never knows.

You can't atomically write to the DB **and** Kafka without distributed transactions.

### The pattern

Write the event into an **outbox table in the same local transaction** as the business data. A separate process publishes outbox rows to the broker.

```text
@Transactional:  INSERT orders(...)  +  INSERT outbox(event)   -> one atomic commit
Relay:           read outbox rows -> publish to Kafka -> mark published / delete
   (polling publisher, or CDC: Debezium reads the DB log and publishes outbox rows)
Consumers:       idempotent (dedupe by event ID), since the relay may publish twice
```

### What it guarantees

- **No lost events**: if the order committed, its event is in the outbox and will be published eventually.
- **No phantom events**: if the transaction rolled back, the event row is gone too.
- **At-least-once** delivery: duplicates possible (relay crash after send, before marking) → consumers must be idempotent (Q41).
- Ordering per aggregate can be preserved by publishing in outbox order with the aggregate ID as the Kafka key.

The mirror pattern on the consumer side is the **inbox** (processed-message table) for deduplication. Implementation details are in Q28.

# Part 2: Intermediate Questions

## Q16. How would you implement and configure a circuit breaker using Resilience4j in Spring Boot?

### Dependencies

`io.github.resilience4j:resilience4j-spring-boot3` plus `spring-boot-starter-aop` (named `spring-boot-starter-aspectj` in Boot 4) for the annotations, and `spring-boot-starter-actuator` for health and metrics. (Alternatively `spring-cloud-starter-circuitbreaker-resilience4j` for the Spring Cloud CircuitBreaker abstraction.)

### Configuration

```yaml
resilience4j:
  circuitbreaker:
    configs:
      default:
        sliding-window-type: COUNT_BASED
        sliding-window-size: 50
        minimum-number-of-calls: 20
        failure-rate-threshold: 50
        slow-call-duration-threshold: 2s
        slow-call-rate-threshold: 60
        wait-duration-in-open-state: 20s
        permitted-number-of-calls-in-half-open-state: 5
        automatic-transition-from-open-to-half-open-enabled: true
        record-exceptions:
          - java.io.IOException
          - java.util.concurrent.TimeoutException
          - org.springframework.web.client.HttpServerErrorException
        ignore-exceptions:
          - com.shop.payment.PaymentDeclinedException   # business outcome, not a fault
        register-health-indicator: true
    instances:
      payment:
        base-config: default
  timelimiter:
    instances:
      payment:
        timeout-duration: 2s
management:
  health:
    circuitbreakers:
      enabled: true
```

### Using it

```java
@Service
class PaymentGateway {

    private final PaymentClient client;

    PaymentGateway(PaymentClient client) { this.client = client; }

    @CircuitBreaker(name = "payment", fallbackMethod = "paymentUnavailable")
    public PaymentResult charge(ChargeRequest req) {
        return client.charge(req);                    // HTTP call with its own timeouts
    }

    // same parameters + the exception; runs on failure or when the breaker is OPEN
    private PaymentResult paymentUnavailable(ChargeRequest req,
                                             CallNotPermittedException e) {
        return PaymentResult.pending(req.orderId(), "Payment unavailable, retry later");
    }

    private PaymentResult paymentUnavailable(ChargeRequest req, Exception e) {
        throw new PaymentTemporarilyUnavailableException(req.orderId(), e);
    }
}
```

The most specific fallback method by exception type is chosen.

### Programmatic alternative

```java
CircuitBreaker cb = circuitBreakerRegistry.circuitBreaker("payment");
Supplier<PaymentResult> guarded =
        CircuitBreaker.decorateSupplier(cb, () -> client.charge(req));
PaymentResult result = Try.ofSupplier(guarded)
        .recover(CallNotPermittedException.class,
                 ex -> PaymentResult.pending(req.orderId(), "busy"))
        .get();
```

### Operating it

- Actuator: `/actuator/circuitbreakers`, `/actuator/circuitbreakerevents`, health contribution.
- Micrometer metrics: `resilience4j.circuitbreaker.state`, `.calls` (by kind: successful, failed, not_permitted), `.failure.rate`, `.slow.call.rate`. Alert on state changes.
- Annotations work through Spring AOP proxies: **self-invocation** bypasses them, and the method must be public (or at least proxyable).

## Q17. How would you choose circuit breaker failure thresholds, observation windows, and recovery settings?

### Start from data

Measure the dependency's normal error rate, latency percentiles (p50/p99/p99.9), traffic volume per instance, and how quickly it typically recovers from incidents.

### Settings and how to pick them

| Setting | Guidance |
|---|---|
| **Sliding window type** | COUNT_BASED for steady traffic; TIME_BASED (e.g. last 10–30 s) when traffic varies a lot, so the window reflects "now" |
| **Window size** | Big enough to be statistically meaningful, small enough to react quickly. At 50 req/s per instance, a 10 s time window = 500 calls: fine. At 1 req/s, a 100-call window reacts after ~2 minutes: too slow; use a time window + lower minimum |
| **`minimumNumberOfCalls`** | Prevents opening on 2 failures out of 3 calls at low traffic. Typically 10–20, ≤ window size |
| **`failureRateThreshold`** | Well above the normal error rate (normal 1% → threshold 25–50%). Too low → flapping on noise; too high → opens late |
| **Slow-call threshold** | Slightly above normal p99 and **below the caller's timeout** (p99 = 300 ms, timeout 1 s → slow at 800 ms); slow-call rate 50–80% |
| **`waitDurationInOpenState`** | About the dependency's typical recovery time: 10–60 s. Resilience4j can also grow this wait on repeated openings (exponential backoff through `waitIntervalFunctionInOpenState`) |
| **`permittedNumberOfCallsInHalfOpenState`** | Enough for a signal (5–20), small enough not to hurt a fragile dependency |
| **What counts as failure** | Record I/O errors, timeouts, 5xx, 429 maybe; **ignore** 4xx business errors (400, 404, declined payment): they don't indicate the dependency is unhealthy |

### Validate

- Replay realistic traffic in a load test with injected failures (WireMock delays/faults, Toxiproxy) and check how quickly it opens, how it recovers, and the false-positive rate under normal noise.
- Monitor state transitions and `not_permitted` counts in production; tune iteratively.
- Remember each **instance** has its own breaker: with 20 instances, each sees 1/20 of the traffic, which affects window statistics.

### Example

Payment: ~30 req/s per instance, normal error 0.5%, p99 400 ms. Choose TIME_BASED 20 s window, minimum 20 calls, failure threshold 40%, slow call 1.5 s at 60%, open for 30 s, 10 half-open calls.

## Q18. Which failures should trigger retries, and which should fail immediately?

### Retry (transient, likely to succeed on another attempt), if the operation is idempotent

| Failure | Notes |
|---|---|
| Connection refused / reset, DNS hiccup during a deploy | Another instance or a moment later usually works |
| `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout` | Honour `Retry-After` if present |
| `429 Too Many Requests` | Only after `Retry-After`/backoff; consider not retrying in latency-sensitive paths |
| Read timeout | **Only for idempotent operations** (the first attempt may have succeeded) |
| Optimistic lock conflict (`OptimisticLockException`), DB deadlock / serialization failure (`40001`, `40P01`) | Retry the **whole transaction** |
| Leader election / broker not available (Kafka `NotLeaderOrFollower`) | Client libraries retry internally |

### Fail immediately (retrying won't help or is unsafe)

| Failure | Why |
|---|---|
| `400`, `422` validation errors | Same input, same answer |
| `401`/`403` | Credentials/permissions won't change by waiting (except refreshing an expired token once) |
| `404`, `409` business conflict, `PaymentDeclined` | Business outcome, not a fault |
| Circuit breaker open (`CallNotPermittedException`) | The point is to stop calling |
| Bulkhead full / rate limiter rejected locally | Retrying adds load; shed instead |
| Non-idempotent operation without an idempotency key, after a timeout | Risk of duplicates |
| Deserialization/programming errors, `NullPointerException` | Bugs |
| Out of retry budget / deadline exceeded | No time left for the user |

### Resilience4j example

```yaml
resilience4j.retry.instances.inventory:
  max-attempts: 3                       # total attempts, including the first
  wait-duration: 100ms
  enable-exponential-backoff: true
  exponential-backoff-multiplier: 2
  retry-exceptions:
    - java.io.IOException
    - org.springframework.web.client.HttpServerErrorException$ServiceUnavailable
    - org.springframework.web.client.HttpServerErrorException$BadGateway
  ignore-exceptions:
    - org.springframework.web.client.HttpClientErrorException
```

## Q19. How would you choose timeout and retry settings for a request that passes through several services?

### Work from the user-facing budget backwards

```text
Client SLA: 2 s
Gateway -> Order (budget 1.8 s)
   Order -> Inventory   (timeout 300 ms, up to 2 attempts = 600 ms + backoff)
   Order -> Payment     (timeout 1000 ms, 1 attempt; non-idempotent without key)
   Order -> Pricing     (parallel with inventory, 200 ms, cached fallback)
Sum of worst cases on the critical path must fit inside 1.8 s
```

### Rules

1. **Timeouts shrink deeper in the chain**: each caller's timeout must exceed its callee's total (timeout × attempts + backoff), or the caller gives up while the callee is still working and retrying (wasted work).
2. **Base timeouts on measured latency**: slightly above the callee's p99 (or p99.9), not arbitrary round numbers. Separate **connect timeout** (short: 100–500 ms) and **read timeout**.
3. **Retry at one layer only**, preferably the one closest to the failure (or the edge), not at every layer (Q32).
4. **Propagate a deadline**: pass the remaining time (gRPC deadlines do this natively; for HTTP, a header such as `X-Request-Deadline`) so downstream services skip work the caller no longer waits for.
5. **Retry budget**: cap retries to e.g. 10% of requests per instance (Envoy/Finagle style) so retries can't multiply load in an outage.
6. **Hedged requests** for idempotent reads with long tails: send a second request after p95 latency, take the first answer (only with capacity to spare).
7. **Total attempts** small: 2–3 at most; with backoff and jitter.

### Example of a broken configuration

Gateway timeout 1 s, Order → Payment timeout 3 s with 3 retries. The gateway has returned 504 long before Order finishes; Order keeps retrying payment, maybe charging after the client already saw an error and retried checkout. Fix: payment timeout under the remaining budget, idempotency key, one attempt, and propagate the deadline.

## Q20. How does the order of retry and circuit breaker execution affect system behavior?

### Resilience4j's default aspect order

```text
Retry ( CircuitBreaker ( RateLimiter ( TimeLimiter ( Bulkhead ( call ) ) ) ) )
outermost                                                         innermost
```

So **Retry wraps CircuitBreaker**: each retry attempt passes through the breaker and is recorded.

### Option A: Retry outside the circuit breaker (default)

```text
attempt 1 -> CB records failure
attempt 2 -> CB records failure
attempt 3 -> CB (now OPEN) -> CallNotPermittedException immediately
```

- Every attempt is counted, so the breaker opens faster under failure.
- Once open, the remaining retries fail instantly. Configure Retry to **ignore `CallNotPermittedException`** (don't retry when the breaker is open, or you just spin).
- Generally the recommended arrangement.

### Option B: Circuit breaker outside the retry

```text
CB sees one "call" = up to 3 attempts inside
```

- The breaker sees only the final outcome of a retried group: it opens more slowly (transient failures that a retry fixed don't count).
- When open, no retries happen at all (good).
- But each "call" can generate 3× load before the breaker notices.

### Other ordering effects

| Combination | Effect |
|---|---|
| **TimeLimiter inside Retry** | Each attempt has its own timeout (usual). TimeLimiter outside Retry would bound the **total** time of all attempts |
| **Bulkhead innermost** | Each attempt needs a permit; a retry waiting for backoff doesn't hold one |
| **RateLimiter inside Retry** | Retries consume rate limit tokens: correct accounting of real calls |
| Fallback | Applied at the outermost decorator that declares it; a fallback on the CircuitBreaker annotation runs before Retry sees the failure, **which disables retries**. Put the fallback on the outermost layer |

Change order with `resilience4j.retry.retry-aspect-order` / `circuitbreaker.circuit-breaker-aspect-order` (higher value = higher priority = outer), or by composing decorators programmatically (`Decorators.ofSupplier(...).withCircuitBreaker(cb).withRetry(retry)`, where the last applied is outermost).

## Q21. How would you isolate downstream dependencies using separate thread pools or concurrency limits?

### Concurrency limit per dependency (semaphore)

```yaml
resilience4j.bulkhead.instances:
  payment:
    max-concurrent-calls: 30
    max-wait-duration: 20ms           # wait briefly for a permit, then reject
  inventory:
    max-concurrent-calls: 50
    max-wait-duration: 0
```

```java
@Bulkhead(name = "payment", fallbackMethod = "paymentBusy")
@CircuitBreaker(name = "payment")
public PaymentResult charge(ChargeRequest r) { return client.charge(r); }
```

With Spring Framework 7:

```java
@ConcurrencyLimit(30)            // requires @EnableResilientMethods
public PaymentResult charge(ChargeRequest r) { ... }
```

Note: Spring's `@ConcurrencyLimit` **blocks** extra callers until a permit is free (designed with virtual threads in mind), while Resilience4j's `Bulkhead` can reject after `max-wait-duration`. Choose based on whether you prefer queuing or shedding.

### Thread-pool bulkhead

```yaml
resilience4j.thread-pool-bulkhead.instances:
  reporting:
    core-thread-pool-size: 4
    max-thread-pool-size: 8
    queue-capacity: 20
```

```java
@Bulkhead(name = "reporting", type = Bulkhead.Type.THREADPOOL)
public CompletableFuture<Report> fetchReport(String id) {
    return CompletableFuture.completedFuture(client.report(id));
}
```

The call runs on a dedicated pool; the caller's thread is free, and a TimeLimiter can cancel waiting. Costs: context switching, and **ThreadLocals (security context, MDC, transactions) don't propagate** automatically.

### Sizing

Use Little's law: `permits ≈ target throughput × p99 latency × headroom`. Example: payment 100 req/s per instance × 0.3 s × 1.5 ≈ 45. Also align with the **HTTP client's connection pool** per route (a pool of 20 connections makes a 45-permit bulkhead pointless) and with the dependency's capacity divided by your instance count.

### Other isolation levels

- Separate **HTTP connection pools** per dependency (`PoolingHttpClientConnectionManager` max per route).
- Separate **DB connection pools** for OLTP vs reporting queries.
- Separate **Kafka consumer groups/executors** for critical vs bulk topics.
- Separate **deployments** (critical checkout pods vs batch/admin pods), cell-based architecture for tenant isolation.
- With **virtual threads**, thread-pool bulkheads lose their main purpose; use semaphores to protect downstream resources.

## Q22. How would you design a fallback that remains useful without hiding failures or returning misleading results?

### Good fallback options (by situation)

| Situation | Fallback | Honest? |
|---|---|---|
| Recommendations down | Show bestsellers / hide the widget | Yes: non-critical feature degrades |
| Price service down | Cached price **with a staleness limit**; refuse checkout if cache is too old | Yes, if bounded and marked |
| Shipping estimate down | "Delivery estimate unavailable" | Yes |
| Payment down | Save order as `PAYMENT_PENDING`, tell the user they'll get confirmation, process via queue | Yes: explicit state |
| Fraud check down | Allow small orders (< €50) with manual review queue, block large ones | Yes: risk-based business decision |
| Inventory down | Accept order as "pending confirmation" or fail checkout | Depends on business |
| Balance service down | **Don't** return 0 or a cached balance for spending decisions; fail clearly | — |

### Principles

1. **Fallbacks are a business decision**: decide with product owners which degradation is acceptable for each feature.
2. **Never fake success**: returning an empty list for "your orders" makes users think orders vanished. Prefer explicit "temporarily unavailable" messages or flagged responses (`"stale": true`, `"degraded": true`).
3. **Bounded staleness**: cache entries carry timestamps; beyond a limit, don't use them.
4. **Keep fallbacks simple and local**: a fallback that calls another remote service can fail too and can be overwhelmed (Q34).
5. **Make failures visible**: count fallback executions as a metric, log with correlation IDs, alert when the fallback rate exceeds a threshold, include degraded status in health/readiness where appropriate.
6. **Distinguish errors**: fall back for infrastructure failures (timeouts, 5xx, open breaker) but not for business errors (a declined payment must not become "pending").
7. **Test them**: fallback paths are rarely exercised; include them in chaos/failure tests.

### Example

```java
private ProductPrice priceFallback(String sku, Exception e) {
    meterRegistry.counter("price.fallback",
            "reason", e.getClass().getSimpleName()).increment();
    return priceCache.getIfFresh(sku, Duration.ofMinutes(15))
            .map(p -> p.withDegraded(true))
            .orElseThrow(() -> new PriceUnavailableException(sku, e));
}
```

## Q23. How would you implement rate limiting across multiple instances of a service?

### The problem

A local Resilience4j `RateLimiter` limits **per instance**: 10 instances × 100 req/s = 1,000 req/s overall, and it changes when you scale. For a **global** limit (per API key, per tenant, or toward a third-party quota), instances must share state.

### Options

| Option | How | Trade-offs |
|---|---|---|
| **Gateway rate limiting** | Spring Cloud Gateway `RequestRateLimiter` with `RedisRateLimiter` (token bucket in Redis via Lua), Kong, Envoy global rate limit service, cloud API gateways | Centralised; best for inbound per-client limits |
| **Redis-based limiter in the service** | Bucket4j with a Redis/Hazelcast backend, Redisson `RRateLimiter`, or a custom Lua script | Accurate global limit; Redis round trip per request; Redis availability matters |
| **Divide the limit** | Each instance gets `global / instance count` locally (updated on scaling) | No shared state; inaccurate with uneven load balancing |
| **Token leasing** | Instances fetch batches of tokens from a central store | Fewer round trips, slight overshoot risk |
| **Queue in front of the quota-limited dependency** | Workers consume at the allowed rate | Smooths bursts; async only |

### Redis token bucket (sliding behaviour, atomic via Lua)

```lua
-- KEYS[1]=bucket key; ARGV: rate per sec, capacity, now (ms), requested
local b = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(b[1]) or tonumber(ARGV[2])
local ts = tonumber(b[2]) or tonumber(ARGV[3])
local elapsed = math.max(0, tonumber(ARGV[3]) - ts) / 1000
tokens = math.min(tonumber(ARGV[2]), tokens + elapsed * tonumber(ARGV[1]))
local allowed = tokens >= tonumber(ARGV[4])
if allowed then tokens = tokens - tonumber(ARGV[4]) end
redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', ARGV[3])
redis.call('PEXPIRE', KEYS[1], 60000)
return allowed and 1 or 0
```

(Use Redis server time or tolerate small clock differences between instances.)

### Design points

- **Key choice**: API key, user ID, tenant, IP (beware NAT), endpoint.
- **Response**: `429` with `Retry-After` and `RateLimit-*` headers.
- **Failure mode when Redis is down**: fail open (allow, with a local fallback limiter) for availability, or fail closed for strict quotas; decide per use case.
- **Hot keys**: one big tenant hammering one Redis key; shard or use local pre-limiting.
- Algorithms: token bucket (allows bursts), sliding window log/counter (smooth), fixed window (simple, bursty at boundaries).

## Q24. How do Saga orchestration and choreography differ, and when would you choose each?

### Choreography: services react to events

```text
Order --OrderCreated--> Inventory --StockReserved--> Payment --PaymentCompleted--> Shipping
  ^                         |                            |
  |<----StockRejected-------+                            |
  |<----------------PaymentFailed------------------------+
                     (Inventory also listens to PaymentFailed and releases stock)
```

### Orchestration: a central coordinator issues commands

```text
                 Order Saga Orchestrator (state machine, persisted)
           /            |               |              \
  ReserveStock     ChargePayment    ScheduleShipment   (commands)
      v                 v                 v
  Inventory          Payment          Shipping   --replies/events--> Orchestrator
```

| Aspect | **Choreography** | **Orchestration** |
|---|---|---|
| Control | Decentralised; each service knows what to do on which event | Central workflow definition |
| Coupling | Services coupled to **events** of others; no central dependency | Orchestrator knows all participants; participants are simpler |
| Visibility | Flow is implicit, spread across services; hard to answer "where is order 42?" | Explicit state per saga instance; easy monitoring and timeouts |
| Adding steps | Add a new subscriber (easy) but flow changes touch many services | Change the orchestrator |
| Compensation logic | Spread across services | Centralised and explicit |
| Risk | Cyclic event dependencies, "event spaghetti" | Orchestrator becomes a "god service" if it absorbs business logic |
| Tools | Kafka/RabbitMQ events | Custom state machine with outbox, Temporal, Camunda/Zeebe, AWS Step Functions, Axon, Eventuate Tram |

### When to choose

- **Choreography**: few steps (2–4), simple linear flows, teams want maximum autonomy, mostly "notify others" reactions.
- **Orchestration**: many steps, branching, timeouts, human tasks, complex compensation, strong need to observe and operate each instance (order fulfilment, loan approval, onboarding).
- Hybrid is common: orchestration inside a bounded context (order fulfilment), choreography between contexts (OrderConfirmed event consumed by loyalty, notifications, analytics).

## Q25. How would you choose between a Saga and two-phase commit?

| Criterion | Prefer **2PC/XA** | Prefer **Saga** |
|---|---|---|
| Isolation needed | Other transactions must never see intermediate states | Intermediate states acceptable (PENDING, RESERVED) |
| Participants | Few, same organisation, XA-capable (two relational DBs, DB + JMS) | Independent services, REST/Kafka, third-party APIs, NoSQL |
| Duration | Milliseconds | Seconds to days (waits for payment, human approval) |
| Throughput / latency | Low volume; extra latency acceptable | High volume; locks across services unacceptable |
| Availability | All participants reliably up | Must keep working when a participant is temporarily down |
| Autonomy | Shared transaction manager acceptable | Service autonomy and independent deployment are priorities |
| Compensation feasibility | Hard to define business compensations | Each step has a clear compensating action |
| Team skills / ops | XA tooling, in-doubt transaction handling available | Event-driven tooling, idempotency, monitoring |

### Typical conclusion

- In **microservices**, sagas are the default: participants don't support XA, steps call external systems (PSP), and long locks across services would kill availability.
- **2PC** fits narrow cases: a monolith or a single service writing to two XA resources atomically, low volume, and short transactions.
- Before either, ask whether the boundary is right: if two services always need atomic updates, maybe the data belongs in **one service** with a local transaction.

## Q26. How would you implement an order-processing Saga involving inventory, payment, and shipping?

### Step 1: Clarify requirements

- **Flow**: customer places an order → reserve stock → charge payment → create shipment → order confirmed.
- **Failure rules**:
  - Out of stock → cancel the order; no charge.
  - Payment declined → release stock, cancel the order.
  - Shipping can't be created → refund payment, release stock, cancel (or retry shipping for a while first).
- **Guarantees**:
  - No double charges.
  - No stock held forever.
  - Every order ends in a final state (`CONFIRMED` or `CANCELLED`) or is visibly flagged for manual action.
- **Non-functional**:
  - 2,000 orders/min peak.
  - The customer sees "order received" within 500 ms.
  - Each saga is traceable end to end.

### Step 2: Estimate scale

- 2,000 orders/min ≈ 33 sagas/s; each saga has ~6 messages (3 commands + 3 replies) ≈ 200 messages/s: small for Kafka.
- Saga state rows: 33/s ≈ 2.9 million/day; keep 90 days hot ≈ 260 million rows → partition by month, or archive completed sagas.
- Payment PSP latency 300 ms–3 s; shipping label API up to 5 s.
- **What this tells us:** throughput is modest; the hard parts are **correctness under retries, crashes and timeouts**, and observability. An orchestrator in the order service with a persisted state machine and outbox is enough; no need for a workflow engine unless flows grow complex.

### Step 3: High-level design

```text
Client -> POST /orders -> Order service
   Order service (orchestrator):
     tx: insert order(PENDING) + saga(STARTED) + outbox(ReserveStock)   -> 202 Accepted
   Outbox relay -> Kafka "inventory.commands"
   Inventory: reserve (idempotent by sagaId) -> outbox reply StockReserved / StockRejected
   Orchestrator consumes reply -> tx: saga step update + outbox(ChargePayment)
   Payment: charge PSP with idempotency key = sagaId -> PaymentCompleted / PaymentFailed
   Orchestrator -> CreateShipment -> Shipping -> ShipmentCreated / ShipmentFailed
   Orchestrator -> order CONFIRMED (publish OrderConfirmed event)
Compensations: ReleaseStock, RefundPayment, CancelShipment
Timeout scheduler: sagas stuck in a step past a deadline -> retry command or compensate
```

### Step 4: Deep dive

**Saga state machine**

| State | On success reply | On failure reply / timeout |
|---|---|---|
| `RESERVING_STOCK` | → `CHARGING_PAYMENT` | `StockRejected` → `CANCELLED` |
| `CHARGING_PAYMENT` | → `CREATING_SHIPMENT` | `PaymentFailed` → `RELEASING_STOCK` → `CANCELLED` |
| `CREATING_SHIPMENT` | → `CONFIRMED` | → `REFUNDING_PAYMENT` → `RELEASING_STOCK` → `CANCELLED` |
| Compensation step fails repeatedly | — | → `COMPENSATION_FAILED` (manual queue, Q40) |

**Saga table**

```sql
CREATE TABLE order_saga (
    saga_id      UUID PRIMARY KEY,
    order_id     BIGINT NOT NULL UNIQUE,
    state        VARCHAR(30) NOT NULL,
    step_deadline TIMESTAMPTZ,          -- for the timeout scanner
    attempts     INT NOT NULL DEFAULT 0,
    payment_ref  VARCHAR(64),
    version      INT NOT NULL,          -- optimistic locking for concurrent replies
    updated_at   TIMESTAMPTZ NOT NULL
);
```

**Orchestrator reply handler (Spring Kafka + JPA + outbox)**

```java
@KafkaListener(topics = "order.saga.replies", groupId = "order-saga")
@Transactional
public void onReply(SagaReply reply) {
    if (!processedMessages.markProcessed(reply.messageId())) return;   // inbox dedupe
    OrderSaga saga = sagas.findById(reply.sagaId()).orElseThrow();

    switch (saga.getState()) {
        case RESERVING_STOCK -> {
            if (reply instanceof StockReserved) {
                saga.moveTo(CHARGING_PAYMENT, deadline(Duration.ofMinutes(2)));
                outbox.add("payment.commands",
                        new ChargePayment(saga.id(), saga.orderId(), saga.total()));
            } else if (reply instanceof StockRejected r) {
                saga.moveTo(CANCELLED, null);
                orders.cancel(saga.orderId(), "OUT_OF_STOCK");
            }
        }
        case CHARGING_PAYMENT -> {
            if (reply instanceof PaymentCompleted p) {
                saga.setPaymentRef(p.paymentRef());
                saga.moveTo(CREATING_SHIPMENT, deadline(Duration.ofMinutes(10)));
                outbox.add("shipping.commands",
                        new CreateShipment(saga.id(), saga.orderId()));
            } else if (reply instanceof PaymentFailed) {
                saga.moveTo(RELEASING_STOCK, deadline(Duration.ofMinutes(5)));
                outbox.add("inventory.commands", new ReleaseStock(saga.id()));
            }
        }
        // ... CREATING_SHIPMENT, REFUNDING_PAYMENT, RELEASING_STOCK similarly
        default -> log.info("Ignoring {} in state {}", reply.type(), saga.getState());
    }
}
```

Every state change and the next command are written **in one local transaction** (saga row + outbox row), so a crash never loses a step.

**Participant rules**

- **Inventory**: `reservation(saga_id UNIQUE)`; reserve is idempotent (repeat returns the same result); reservations have an **expiry** (e.g. 30 min) as a safety net; `ReleaseStock` for a non-existent reservation is a no-op success.
- **Payment**: PSP idempotency key = `sagaId`; store the payment attempt **before** calling the PSP; on timeout, query the PSP by key instead of charging again (Q37). `RefundPayment` idempotent by `sagaId`.
- **Shipping**: idempotent by `sagaId`; retry the carrier API with backoff for up to N minutes before replying `ShipmentFailed`.

**Timeouts**

A scheduled scanner (`SELECT ... WHERE step_deadline < now() FOR UPDATE SKIP LOCKED`) resends the current command (safe because participants are idempotent) up to N times, then starts compensation.

**Ordering the steps**

Stock reservation (cheap, reversible) first; payment (reversible via refund, but customer-visible) second; shipping (hard to reverse once dispatched) last. The pivot is "shipment created".

**Observability**

Saga ID as a trace attribute and Kafka header; metrics: sagas by state, time in state, compensation count, `COMPENSATION_FAILED` count (alert on any).

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Orchestration in order service | Clear state, single place for timeouts and compensation | Order service knows every participant |
| Async commands via Kafka + outbox | Resilient to participant downtime | Eventual consistency; customer sees "processing" |
| Reservation expiry | Stock never locked forever | Must handle a late `ChargePayment` after expiry (re-check stock or compensate) |
| Idempotency everywhere | Safe retries, safe redelivery | Extra tables and keys |
| Custom state machine vs Temporal/Camunda | No new infrastructure | More code for timers, retries, versioning of flows |

**Bottlenecks and risks**: PSP latency (handled asynchronously), saga table growth (partition/archive), poison messages on reply topics (DLT + alert), and **lack of isolation** (customer may see stock "reserved" then released: acceptable, with status messages).

### Before/after: how an answer sounds

**Before**

> "Order calls inventory, then payment, then shipping. If something fails we roll back."

**After**

> "I'd use an orchestrated saga in the order service: a persisted state machine where every transition and the next command are written in one transaction with an outbox. Inventory reserves with an expiry, payment charges with the saga ID as PSP idempotency key, shipping comes last because it's hardest to undo. Failures trigger compensations in reverse order: refund, release stock, cancel. All participants are idempotent, so a timeout scanner can safely resend commands, and anything that can't be compensated lands in a COMPENSATION_FAILED state with an alert and a manual queue."

### Remember this

**A saga is only as reliable as its weakest step: every step and compensation must be idempotent, persisted, and time-bounded.**

### Quick self-check

The orchestrator crashes right after Payment replied `PaymentCompleted`, before processing the reply. What happens?

*(Answer: The reply's Kafka offset isn't committed, so it's redelivered after restart. The orchestrator processes it, using the inbox table to avoid double handling, moves to `CREATING_SHIPMENT` and writes the shipment command to the outbox. No step is lost, and no charge is repeated.)*

## Q27. How does a compensating action differ from rolling back a database transaction?

| | **Database rollback** | **Compensating action** |
|---|---|---|
| When | Before commit | **After** the original change was committed |
| Mechanism | DB discards uncommitted changes (undo log) | A new business transaction that reverses the **effect** |
| Visibility | Uncommitted changes were never visible to others (isolation) | The original change **was visible**; others may have acted on it |
| Result | As if nothing happened | History shows both: charge **and** refund, reservation **and** release |
| Completeness | Exact | Semantic; may be imperfect (fees, emails already sent, prices changed) |
| Can it fail? | Effectively no (DB guarantees it) | **Yes**: must be retried, idempotent, monitored (Q40) |
| Scope | One database | Any service or external system |

### Examples

| Step | Compensation | Why it's not a rollback |
|---|---|---|
| Charge €50 | Refund €50 | Customer saw the charge; PSP fees may not be refunded; refund appears as a separate statement line |
| Reserve stock | Release stock | Another customer may have been told "only 1 left" meanwhile |
| Send "order confirmed" email | Send "order cancelled, sorry" email | The first email can't be unsent |
| Book a flight seat | Cancel booking (maybe with a fee) | Business rules apply |

### Design implications

- Model compensations explicitly in the domain (`Refund`, `Release`), with their own states and audit trail.
- Some actions are **not compensatable**: delay them until the end of the saga (after the pivot) or make them reversible (e.g. authorize payment first, capture later).
- Compensations need the data to reverse: store the payment reference, reservation ID, etc.

## Q28. How would you implement a transactional outbox in Spring Boot, including event publication and duplicate handling?

### 1. Outbox table

```sql
CREATE TABLE outbox_event (
    id             UUID PRIMARY KEY,               -- also the event ID consumers dedupe on
    aggregate_type VARCHAR(50)  NOT NULL,
    aggregate_id   VARCHAR(64)  NOT NULL,          -- Kafka key: keeps per-order ordering
    event_type     VARCHAR(100) NOT NULL,
    payload        JSONB        NOT NULL,
    created_at     TIMESTAMPTZ  NOT NULL DEFAULT now(),
    published_at   TIMESTAMPTZ
);
CREATE INDEX outbox_unpublished ON outbox_event (created_at) WHERE published_at IS NULL;
```

### 2. Write business data and event in one transaction

```java
@Service
class OrderService {
    @Transactional
    public Order place(PlaceOrder cmd) {
        Order order = orderRepository.save(Order.from(cmd));
        outboxRepository.save(OutboxEvent.of("Order", order.getId().toString(),
                "OrderPlaced", OrderPlaced.from(order)));       // same DB, same transaction
        return order;
    }
}
```

### 3a. Polling publisher

```java
@Component
class OutboxRelay {

    @Scheduled(fixedDelay = 500)
    @SchedulerLock(name = "outboxRelay")    // or use SKIP LOCKED to run on all instances
    @Transactional
    public void publish() {
        List<OutboxEvent> batch = outboxRepository.lockNextBatch(200);
        for (OutboxEvent e : batch) {
            ProducerRecord<String, String> rec =
                    new ProducerRecord<>("orders.events",
                            e.getAggregateId(), e.getPayload());
            rec.headers().add("eventId", e.getId().toString().getBytes(UTF_8));
            rec.headers().add("eventType", e.getEventType().getBytes(UTF_8));
            kafkaTemplate.send(rec).join();     // wait for the broker ack (acks=all)
            e.markPublished();
        }
    }
}
```

```java
@Query(value = """
    SELECT * FROM outbox_event WHERE published_at IS NULL
    ORDER BY created_at LIMIT :n FOR UPDATE SKIP LOCKED""", nativeQuery = true)
List<OutboxEvent> lockNextBatch(@Param("n") int n);
```

Notes: sending one by one with `join()` keeps order but is slower; for throughput, send the batch asynchronously and wait for all futures before marking. With `SKIP LOCKED` across instances, events of the **same aggregate** can be published out of order; if ordering matters, use a single active relay (ShedLock/leader) or partition the outbox by aggregate hash.

### 3b. CDC alternative (Debezium)

Debezium reads the PostgreSQL WAL and publishes inserted outbox rows to Kafka with its **Outbox Event Router** (topic by `aggregate_type`, key by `aggregate_id`). No polling, low latency, correct commit order; requires running Kafka Connect and managing replication slots. Rows can be deleted right after insert (the WAL still has them).

### 4. Cleanup

Delete or archive published rows (`DELETE ... WHERE published_at < now() - interval '7 days'`), or use partitions dropped daily.

### 5. Duplicate handling on the consumer side (inbox)

The relay can publish an event and crash before marking it, so delivery is **at least once**.

```sql
CREATE TABLE processed_event (
    consumer   VARCHAR(50) NOT NULL,
    event_id   UUID        NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (consumer, event_id)
);
```

```java
@KafkaListener(topics = "orders.events", groupId = "loyalty")
@Transactional
public void on(ConsumerRecord<String, String> rec) {
    byte[] idBytes = rec.headers().lastHeader("eventId").value();
    UUID eventId = UUID.fromString(new String(idBytes, UTF_8));
    int inserted = jdbc.update("""
        INSERT INTO processed_event(consumer, event_id) VALUES ('loyalty', ?)
        ON CONFLICT DO NOTHING""", eventId);
    if (inserted == 0) return;                 // duplicate: already handled
    loyaltyService.apply(parse(rec.value()));  // effect in the same DB transaction
}
```

The dedupe insert and the business effect commit together; the offset commit afterwards may still fail, which only causes another harmless redelivery.

### Alternatives

Spring Modulith's **event publication registry** (persists application events and republishes incomplete ones, with externalisation to Kafka), Eventuate Tram, Axon.

## Q29. How would you design idempotency keys, including who generates them, where they are stored, and how long they remain valid?

### Who generates the key

| Option | Use |
|---|---|
| **The client** (recommended for APIs): a UUID generated once per **logical operation** (one checkout attempt), reused on every retry | Stripe-style `Idempotency-Key` header. The client knows when it's retrying |
| **A natural business key** | `orderId` for "charge this order", `sagaId` for saga steps, `(invoiceId, attempt)` |
| **The producer of an event** | Event ID set when the event is created (outbox row ID), not when it's sent |
| Server-derived hash of the request | Last resort; can't distinguish "same request twice" from "legitimately identical second purchase" |

**Important:** generate the key **before** the first attempt and persist it on the client side (or in the calling service's DB) so it survives the caller's own crash.

### Where to store it

```sql
CREATE TABLE idempotency_record (
    idem_key       VARCHAR(100) NOT NULL,
    client_id      VARCHAR(50)  NOT NULL,          -- keys are scoped per client/merchant
    request_hash   CHAR(64)     NOT NULL,          -- SHA-256 of the canonical request
    status         VARCHAR(20)  NOT NULL,          -- IN_PROGRESS, COMPLETED, FAILED
    response_code  INT,
    response_body  JSONB,
    resource_id    VARCHAR(64),                    -- e.g. payment ID created
    created_at     TIMESTAMPTZ  NOT NULL DEFAULT now(),
    expires_at     TIMESTAMPTZ  NOT NULL,
    PRIMARY KEY (client_id, idem_key)
);
```

- Store it in the **same database as the business data** so the record and the effect commit atomically (strongest guarantee).
- Redis (`SET key value NX PX ttl`) is fine as a fast pre-check or lock, but on its own it can lose records (eviction, failover) and isn't atomic with your DB write.

### Processing flow

```text
1. INSERT (client_id, key, hash, IN_PROGRESS)  -- unique PK; only one request wins (Q35)
   conflict? -> load existing:
      hash differs        -> 422 "key reused with different payload" (Q36)
      COMPLETED           -> return stored response (same status code and body)
      IN_PROGRESS         -> 409 "request in progress, retry later" (or wait briefly)
2. Perform the operation (local transaction; external calls with the same key passed on)
3. UPDATE record -> COMPLETED with response
   (in the same transaction as the business write if possible)
4. On retryable failure: delete the record or mark FAILED_RETRYABLE so the client can retry;
   on final business failure (validation): store the error response too
```

### How long keys remain valid

- At least as long as the **longest realistic retry window** of clients: client retry policies, offline mobile apps, queued jobs, plus margin. Stripe keeps keys for 24 hours; payment systems often use 24 h–7 days; for events, at least the topic retention or replay window.
- Document the TTL in the API contract.
- Expired records are deleted by a cleanup job (`DELETE WHERE expires_at < now()` in batches, or partition dropping).
- For operations where duplicates are costly beyond the TTL, add **business-level uniqueness** too (`UNIQUE(order_id)` on payments) so even expired keys can't cause duplicates (Q38).

## Q30. What is CQRS, how does it relate to event sourcing, and when would their benefits justify the additional complexity?

### CQRS (Command Query Responsibility Segregation)

Use **separate models** for writes (commands) and reads (queries).

```text
Commands -> Write model (normalised, enforces invariants) -> DB
                    |  events / CDC
                    v
            Projections -> Read models (denormalised, query-optimised):
                           OpenSearch index, Redis view, reporting tables
Queries  -> Read models
```

### Event sourcing

Store the **sequence of events** as the source of truth instead of current state; current state = replaying events (with snapshots for speed).

```text
Account 42 events: Opened(0) -> Deposited(100) -> Withdrawn(30) -> Deposited(50)
Current balance = 120 (computed)
```

### How they relate

- **Independent patterns**: CQRS can be used with a normal relational write model (very common); event sourcing **almost always needs CQRS**, because querying an event log directly is impractical ("all customers with balance > 1,000").
- Event sourcing gives CQRS a natural feed: projections subscribe to the event stream.

### Benefits

| Benefit | CQRS | Event sourcing |
|---|---|---|
| Read and write scale independently | Yes | — |
| Query-optimised views (search, dashboards) | Yes | — |
| Full audit trail / history | — | Yes, by construction |
| Rebuild new read models from history | Partial (from CDC/events) | Yes: replay |
| Temporal queries ("balance on March 1") | — | Yes |
| Debugging by replaying events | — | Yes |

### Costs

Eventual consistency between write and read sides (Q42); more moving parts (projectors, brokers, rebuild tooling); event schema evolution forever (old events must stay readable: upcasting); GDPR deletion in immutable logs (crypto-shredding); snapshots; developer learning curve.

### When justified

- **CQRS**: read patterns very different from writes (full-text search, heavy dashboards), large read/write ratio, read models that combine several services' data.
- **Event sourcing**: domains where history **is** the business: ledgers and accounting, audit-heavy regulated domains, order/booking lifecycles needing temporal analysis, collaborative editing.
- **Not justified**: CRUD-style admin apps, small teams without event-driven experience, domains where only the current state matters.

# Part 3: Advanced and Scenario-Based Questions

## Q31. A downstream service becomes slow, and upstream retries multiply its traffic. How would you stop the retry storm and support recovery?

### Immediate actions (during the incident)

1. **Confirm it's a retry storm**: request rate at the downstream far exceeds the user request rate; metrics show `retry` counters spiking; latency high and rising.
2. **Shed load at the edge**: tighten gateway rate limits, return 503/429 quickly for non-critical endpoints, turn off non-essential features with feature flags (recommendations, background syncs).
3. **Stop retries**: switch retries off or down to 1 via config/feature flag in the callers (dynamic config is valuable here).
4. **Let circuit breakers open**, or force them open (`FORCED_OPEN` via an admin endpoint) so callers fail fast and give the downstream breathing room.
5. **Scale the downstream** only if the bottleneck is its own capacity (not its DB); scaling into a saturated DB makes it worse.
6. **Drain queues** carefully: pause consumers or reduce their concurrency so backlog replay doesn't create a second spike.

### Recovery

- Bring traffic back **gradually**: circuit breaker half-open with few trial calls; ramp up rate limits in steps; consider slow-start at the load balancer for new instances.
- Watch the downstream's saturation (CPU, DB connections, queue depth) during the ramp.

### Long-term fixes

| Fix | Effect |
|---|---|
| **Retry at one layer only** | No multiplication across layers (Q32) |
| **Retry budgets** (e.g. max 10% extra traffic from retries per client) | Retries can't multiply load in an outage |
| **Exponential backoff with full jitter** | No synchronized waves |
| **Circuit breakers with slow-call detection** | Open on slowness, not only errors |
| **Server-side load shedding / adaptive concurrency limits** | The downstream rejects excess work early with cheap 503s instead of queueing |
| **Honour `Retry-After`** | Server controls when clients come back |
| **Deadline propagation** | Downstream drops work whose caller already gave up |
| **Short queues** | Long queues turn overload into huge latency; prefer rejecting early |
| **Load tests with failure injection** | Verify no storm appears when a dependency slows down |

### Key insight

When a system is overloaded, **retries are additional load**, not a fix. The first rule of recovery is to reduce work entering the system.

## Q32. Each service in a call chain retries independently. How would you prevent excessive total attempts and response times?

### The multiplication

```text
Gateway (3 attempts) -> A (3 attempts) -> B (3 attempts) -> C
If C is down: C receives 3 x 3 x 3 = 27 requests per user request,
and the user waits for all the nested backoffs and timeouts.
```

### Fixes

1. **Retry at a single layer**: usually the layer directly calling the failing dependency **or** the outermost client, not both. Inner services fail fast and return a clear "retryable" signal (503 with `Retry-After`).
2. **Mark responses as already retried**: a header (e.g. `X-Retry-Attempted: true`) or a gRPC status that tells callers "don't retry this: I already did". Some meshes support this pattern.
3. **Deadline propagation**: each hop gets the remaining time budget; no retry starts if the remaining budget can't fit another attempt.
4. **Retry budgets** per client (token bucket of retries, e.g. 10% of request volume) rather than fixed attempts per call.
5. **Total timeout per request** at the edge (TimeLimiter around the whole operation, not per attempt).
6. **Circuit breakers** at every hop stop attempts entirely during sustained failures.
7. **Align layers that retry implicitly**: HTTP client libraries, Spring Cloud LoadBalancer retry, Feign `Retryer`, service mesh retries (Istio defaults to 2 retries on some failures), Kafka client retries. Turn off overlapping ones and document which layer owns retries.
8. **Make operations idempotent** so the single retry layer is safe.

### Example policy

"Only the edge (BFF) retries idempotent reads once, with jitter. Service-to-service calls don't retry except on connection failures before any bytes were sent (safe for all methods). Mesh retries are disabled. Every service has circuit breakers and propagates the deadline header."

## Q33. A circuit breaker repeatedly switches between open and half-open states. How would you investigate and tune its behavior?

### Understand what's happening

```text
OPEN (30 s) -> HALF_OPEN (10 trial calls) -> trials fail -> OPEN -> ...
```

This **flapping** means either the dependency really is still unhealthy (the breaker is doing its job), or the breaker's settings or failure classification are wrong.

### Investigation

1. **Is the dependency actually healthy?** Check its own metrics (error rate, latency, saturation) independently of the breaker. If it's still failing, the breaker is correct; fix the dependency.
2. **Which calls fail in half-open?** Look at `circuitbreakerevents`: exceptions and durations of trial calls. Common culprits: trial calls count as **slow calls** because the dependency is cold after a restart (JIT warm-up, empty caches, new connection pools); trial calls fail with **4xx business errors** that are wrongly recorded as failures; or timeouts are too tight (TimeLimiter shorter than cold-start latency).
3. **Does the dependency fall over when traffic returns?** Half-open passes, breaker closes, full traffic hits, dependency fails again → OPEN. That's **closed/open flapping**, a capacity problem: recovery needs gradual ramp-up.
4. **Multiple instances**: 20 caller instances each sending 10 trial calls at nearly the same moment = 200 calls at once to a fragile service.
5. **Low traffic**: tiny windows make the failure rate noisy.

### Tuning options

| Problem | Tuning |
|---|---|
| Dependency needs longer to recover | Increase `waitDurationInOpenState`; use exponential backoff for open-state wait |
| Cold-start slowness | Raise `slowCallDurationThreshold` during half-open or overall; warm up the dependency (readiness only after warm-up) |
| Wrong failure classification | `ignoreExceptions` for business errors; record only timeouts, I/O, 5xx |
| Too few trial calls (one bad call decides) | Increase `permittedNumberOfCallsInHalfOpenState` |
| Synchronized trials across instances | Jitter the open-state wait (randomized wait), or fewer trial calls per instance |
| Full traffic overwhelms after closing | Ramp traffic gradually: rate limiter on the call path, load balancer slow start, adaptive concurrency limits |
| Noisy statistics | Time-based window, higher `minimumNumberOfCalls` |

### Also check

Whether the fallback itself throws (recorded as failure), and whether retries outside the breaker send extra trial calls during half-open.

## Q34. Your primary dependency fails, and every request switches to a fallback dependency. How would you prevent the fallback from becoming overloaded?

### The risk

The fallback (secondary PSP, backup search cluster, replica database) is often sized for a fraction of the traffic or shared with other systems. Sending 100% of traffic to it instantly can take it down too, leaving no option.

### Measures

| Measure | How |
|---|---|
| **Capacity planning** | Size the fallback for the expected failover load, or know its limit and plan to shed the rest |
| **Bulkhead / rate limit on the fallback path** | Allow only N concurrent / N req/s to the fallback; above it, fail fast with a clear message |
| **Prioritise traffic** | Send critical requests (checkout, paying customers) to the fallback; degrade or reject non-critical ones (browsing recommendations, internal reports) |
| **Cheaper fallbacks first** | Cached/static responses (no dependency at all) before calling a secondary service |
| **Circuit breaker on the fallback too** | If the fallback fails, stop hammering it |
| **Gradual failover** | Shift traffic in steps (10% → 50% → 100%) when possible, e.g. via weighted routing |
| **Autoscaling / pre-warming** | Keep the fallback warm with a small share of live traffic (active-active) so caches, connections and autoscaling are ready |
| **Quotas** | Third-party fallbacks (secondary PSP) have contractual rate limits: respect them |
| **Monitoring** | Alert on fallback usage rate and fallback saturation, not only on primary failure |
| **Failback carefully** | When the primary recovers, return traffic gradually so the primary isn't overwhelmed in turn |

### Example

Primary search cluster fails; fallback is a smaller replica cluster sized at 40%. The gateway sends logged-in users' searches to the replica with a rate limit of 40% of normal traffic; anonymous users get cached popular results; autocomplete is disabled via feature flag; alerts fire for both the primary failure and replica saturation.

## Q35. Two requests with the same idempotency key arrive simultaneously at different application instances. How would you ensure only one performs the operation?

### Use an atomic claim in shared storage

**Option 1: database unique constraint (recommended)**

```sql
INSERT INTO idempotency_record (client_id, idem_key, request_hash, status, expires_at)
VALUES (?, ?, ?, 'IN_PROGRESS', now() + interval '24 hours')
ON CONFLICT (client_id, idem_key) DO NOTHING;
-- 1 row inserted -> this instance owns the operation
-- 0 rows         -> someone else has (or had) it: read the existing record
```

The database serialises the two inserts: exactly one wins, no matter which instances they reach.

**Option 2: Redis `SET NX` with TTL** as a lock/claim (`SET idem:merchant:key <owner> NX PX 30000`). Fast, but needs care: the claim can expire during long operations, and Redis failover can lose it; combine with a DB uniqueness check for money-related operations.

### Handling the loser

| Existing record state | Response to the second request |
|---|---|
| `IN_PROGRESS` | `409 Conflict` ("request with this key is being processed, retry later") with `Retry-After`, or wait/poll briefly for completion and then return the stored result |
| `COMPLETED` | Return the stored response (same status and body) |
| Different request hash | `422` (Q36) |

### Making it robust

- **Stuck IN_PROGRESS**: if the winner crashes, the record stays IN_PROGRESS. Store `locked_until`/`owner` and allow takeover after a timeout, but only if the operation's outcome can be determined (check the PSP by the same key before re-executing).
- **Same transaction**: if the operation is a local DB write, do the claim, the business write and the COMPLETED update in **one transaction** (or claim in one transaction and finish in another, with the business write protected by its own unique constraint).
- **Pass the key downstream** (PSP idempotency key) so even a takeover can't produce a double charge.

## Q36. A client reuses an idempotency key with a different request payload. How should the system handle it?

### Rule

An idempotency key identifies **one specific operation**. Reusing it with a different payload is a **client error**: reject it, never execute the new request and never return the old response as if it matched.

### Implementation

1. On first use, store a **fingerprint** of the request: SHA-256 of a canonical form (sorted JSON keys, normalised amounts/currency, selected significant fields; exclude volatile fields such as client timestamps or trace IDs).
2. On a repeated key, compare fingerprints:
   - Same → return the stored result (normal retry).
   - Different → respond `422 Unprocessable Entity` (Stripe's behaviour) or `409 Conflict`, with an error such as `"idempotency_key_reused"`, and log/alert (it often reveals a client bug, such as a key generated per session instead of per operation).

```java
IdempotencyRecord existing = repo.find(clientId, key);
if (existing != null && !existing.requestHash().equals(hash(request))) {
    throw new ResponseStatusException(HttpStatus.UNPROCESSABLE_ENTITY,
            "Idempotency-Key was already used with a different request");
}
```

### Why not just process it

- If you execute it: the client believes it's retrying, but you perform a **different** operation (charge €80 instead of €50): confusing and dangerous.
- If you return the old result: the client thinks the €80 request succeeded, but €50 was charged.

### Also

Scope keys per client/merchant so two clients' keys never collide; document which fields form the fingerprint; consider including the endpoint/method in the scope.

## Q37. A payment succeeds, but the service crashes before returning a response. How would you allow a safe retry without charging the customer twice?

### The scenario

```text
Checkout -> Payment service -> PSP: charge €50  (succeeds at PSP)
                 X crash before saving the result / responding
Checkout times out, retries
```

### Design

1. **Idempotency key from the caller** (`Idempotency-Key = checkout attempt ID` or order ID), passed through to the PSP as **the PSP's idempotency key** (Stripe, Adyen and most PSPs support this).
2. **Record intent before calling the PSP**: in the payment DB, insert `payment(order_id UNIQUE, idem_key, status=INITIATED, psp_key)` and commit **before** the external call.
3. Call the PSP with the same key; on response, update `status=SUCCEEDED/FAILED` with the PSP reference.

### What happens on retry

```text
Retry arrives with the same key
-> payment record exists with status INITIATED (we crashed mid-way)
-> do NOT charge blindly: ask the PSP
     option A: call charge again with the SAME PSP idempotency key
               -> PSP returns the original result instead of charging again
     option B: query the PSP by our reference ("status of payment psp_key?")
-> update our record to SUCCEEDED with the PSP reference
-> return the success response to Checkout
```

### Additional safety nets

| Safety net | Purpose |
|---|---|
| `UNIQUE(order_id)` on successful payments | Even with a new key, an order can't be paid twice by our own system |
| **PSP webhooks** | PSP notifies `payment.succeeded`; the webhook handler updates the INITIATED record even if no retry ever comes |
| **Reconciliation job** | Periodically list INITIATED records older than N minutes and resolve them with the PSP; daily settlement-report reconciliation |
| **Authorize then capture** | Capture only once the order is confirmed; uncaptured authorizations expire and can be voided |
| **Automatic refund for detected duplicates** | Last line of defence |

### Interview summary

"Persist intent before the external call, use the same idempotency key end to end including the PSP, resolve unknown outcomes by querying rather than re-executing, and back it with webhooks and reconciliation."

## Q38. An idempotency record expires before a delayed retry arrives. How would you handle the risk of duplicate processing?

### Why it happens

Mobile client offline for 3 days; a message stuck in a DLQ and replayed a week later; a batch job re-run; TTL set shorter than the client retry policy.

### Defences in layers

1. **Choose the TTL from the retry window**: TTL ≥ maximum retry window of every client and replay path (DLQ replays included), plus margin. Document it and enforce it on the client side ("keys older than 24 h must not be reused; create a new operation").
2. **Business-level uniqueness that never expires**: `UNIQUE(order_id)` on payments, `UNIQUE(invoice_number)`, `UNIQUE(source_event_id)` on ledger entries. The idempotency record is a convenience for returning the same response; the **business constraint** prevents the duplicate effect.
3. **State machine checks**: "charge order 42" only if order 42 is `AWAITING_PAYMENT`; a late duplicate finds it `PAID` and is rejected or answered with the current state.
4. **Reject keys that are too old**: if requests carry a creation timestamp, reject retries older than the TTL with a clear error (`idempotency_key_expired`) instead of processing them as new.
5. **Long-term compact storage**: keep only `(key, resource_id)` for a long time (cheap), and the full response for a short time.
6. **Downstream idempotency**: PSP keys are typically valid for at least 24 hours; for longer windows rely on order-level uniqueness.
7. **Detection and repair**: reconciliation jobs detect duplicates (two payments for one order) and trigger refunds plus alerts.

### For event consumers

Keep processed-event IDs at least as long as the topic **retention** plus any replay window, or rely on idempotent effects (upserts keyed by event ID, versioned updates `WHERE version < :eventVersion`).

## Q39. Two services must update related data, but a distributed database transaction is unavailable. How would you maintain business consistency?

Example: Order service creates an order; Inventory must reserve stock.

### Toolbox

| Technique | Role |
|---|---|
| **Saga** (orchestrated or choreographed) | Sequence of local transactions with compensations (Q14, Q26) |
| **Transactional outbox** | Each local change and its event commit atomically (Q15, Q28) |
| **Idempotent consumers / inbox** | Redelivery doesn't duplicate effects |
| **Explicit intermediate states** | `PENDING`, `RESERVED`: semantic locks that tell everyone the operation is in progress |
| **Reservations with expiry** | Temporary holds instead of final changes until the saga completes |
| **Timeouts and retries** | Every step completes or fails within bounds |
| **Reconciliation** | Periodic comparison of both sides (orders PENDING > 15 min without reservation) and repair |
| **Ordering by key** | Kafka key by order ID so events for one order are processed in order |
| **Version numbers** | Consumers ignore stale events (`if event.version <= current.version`) |

### Flow

```text
Order svc:   tx { insert order(PENDING); outbox(OrderCreated) }
Inventory:   consume -> tx { reserve(order_id UNIQUE); outbox(StockReserved) }
Order svc:   consume -> tx { order -> CONFIRMED }
Failure:     StockRejected -> order CANCELLED; timeouts -> retry or cancel;
             nightly reconciliation catches anything left over
```

### Also consider

- **Rethinking the boundary**: if the two pieces of data must always be atomically consistent, they may belong in the same service.
- **Design for commutativity**: operations that can be applied in any order (counters, sets) reduce coordination needs.
- **User experience**: show "processing" states honestly; notify on final outcome.

## Q40. A Saga step fails, and its compensating action also fails. How would you recover and track the unresolved operation?

### Example

Shipping failed → saga must refund payment → PSP refund API returns errors.

### Recovery approach

1. **Retry compensation automatically**: compensations must be idempotent (refund keyed by `sagaId`), so retry with exponential backoff over a longer horizon (minutes to hours), not just three quick attempts.
2. **Classify the failure**: a transient failure (PSP down, timeout) → keep retrying; a permanent one (refund not allowed: card closed, payment already disputed) → no point retrying; it needs an alternative (bank transfer refund, store credit) or a human.
3. **Move the saga to an explicit state**: `COMPENSATION_FAILED` (or `REQUIRES_ATTENTION`) with the failing step, error details, attempt count and timestamps. Never leave it silently in an intermediate state.
4. **Alert and queue for humans**: create an operations task/ticket with all context (order, customer, amounts, PSP references); dashboard of unresolved sagas by age and value.
5. **Provide operator tools**: admin actions to "retry compensation", "mark resolved manually" (with reason and audit trail), or "apply alternative compensation".
6. **Customer communication**: tell the customer the order is cancelled and the refund is being processed; don't confirm a refund that hasn't happened.
7. **Reconciliation**: financial reconciliation (PSP settlement reports vs internal ledger) catches anything missed.

### Data to track

```sql
CREATE TABLE saga_incident (
    saga_id       UUID PRIMARY KEY,
    failed_step   VARCHAR(40) NOT NULL,      -- e.g. REFUND_PAYMENT
    last_error    TEXT,
    attempts      INT NOT NULL,
    first_failed  TIMESTAMPTZ NOT NULL,
    status        VARCHAR(20) NOT NULL,      -- OPEN, RETRYING, RESOLVED_MANUAL/AUTO
    resolved_by   VARCHAR(100),
    resolution    TEXT
);
```

### Prevention

- Prefer compensations that are **simple, local and very likely to succeed** (void an authorization instead of refunding a capture).
- Order steps so the hardest-to-compensate ones come last.
- Workflow engines (Temporal, Camunda) give durable retries, timers and visibility out of the box for these cases.

## Q41. An outbox publisher sends an event successfully but crashes before marking it as published. How would you handle the subsequent republishing?

### What happens

```text
relay: read outbox row E1 -> send to Kafka (acked) -> CRASH before UPDATE published_at
restart: E1 still unpublished -> sent again -> consumers receive E1 twice
```

This is expected: the outbox gives **at-least-once** delivery. The answer is to make republishing harmless, not to prevent it.

### Handling

1. **Stable event ID**: the event's ID is the outbox row's primary key, set at creation, and sent as a header/field. The duplicate carries the **same ID**.
2. **Idempotent consumers**: inbox/processed-event table keyed by `(consumer, eventId)`, inserted in the same transaction as the effect (Q28), or naturally idempotent effects (upsert, versioned update).
3. **Same partition key** (aggregate ID) so the duplicate lands in the same partition; ordering consumers can also ignore events whose aggregate version is ≤ the last applied version.
4. **Kafka idempotent producer** (`enable.idempotence=true`, the default since Kafka 3.0) prevents duplicates caused by the producer's **internal** retries, but not duplicates from a relay restart (new producer session). Kafka transactions don't help either, since the DB update is outside the Kafka transaction.
5. **Reduce the window**: mark rows published promptly after each ack (small batches), or use CDC (Debezium stores its WAL position in Kafka Connect offsets; after a crash it may still resend a few records, so consumers stay idempotent).
6. **Monitoring**: duplicates detected count per consumer; a sudden increase signals relay restarts or misbehaviour.

## Q42. A database update succeeds, but search results or a CQRS read model remain stale. How would you manage the delay and detect failures to converge?

### Managing expected delay (UX and design)

| Technique | Example |
|---|---|
| **Read-your-writes for the actor** | After updating a product, the admin UI reads from the write model (or uses the version returned by the update) for a short time |
| **Return the new state in the command response** | UI shows the updated data without re-querying the read model |
| **Version tokens** | The write returns version 17; the UI polls the read model until it reports ≥ 17, or shows "updating…" |
| **Optimistic UI** | Show the change immediately, reconcile later |
| **Communicate freshness** | "Results may take a few seconds to update" for search |

### Detecting failures to converge

1. **Projection lag metrics**: consumer lag on the source topic (records and **time lag**: now − timestamp of the last processed event); alert when lag exceeds the SLO (e.g. 60 s).
2. **End-to-end freshness probe (synthetic)**: periodically write a canary record and measure how long until it's searchable; alert on threshold.
3. **DLT monitoring**: projection errors (mapping failures, index rejections) go to a dead-letter topic; alert on any message there.
4. **Reconciliation jobs**: compare counts/checksums/`updated_at` versions between source and read model per partition or time bucket; re-index mismatches automatically.
5. **Version comparison**: store the source version in each read model document; a job samples recent writes and checks the read model has the same version.

### Recovery

- Replay from Kafka (reset the projector's consumer group offsets to a timestamp) or run a **full rebuild** into a new index and switch an alias (blue/green re-index) with zero downtime.
- Make projections **idempotent and order-safe** (apply only if `event.version > doc.version`) so replays are harmless.

## Q43. A distributed lock expires while its original owner is still working. What can go wrong, and how would you prevent conflicting updates?

### What goes wrong

```text
t0  Worker A acquires lock (TTL 30 s), starts processing invoice batch
t20 A pauses: long GC / slow DB / network partition
t30 Lock expires; Worker B acquires it and starts the same batch
t35 A resumes, still believes it holds the lock, writes results
=> both write: duplicate invoices, lost updates, corrupted state
```

A lock with a TTL is a **lease**: it guarantees mutual exclusion only if the holder never exceeds the TTL, which can't be guaranteed (GC pauses, VM suspension, clock jumps).

### Prevention

**Fix 1: Fencing tokens.** The lock service issues a **monotonically increasing token** with each grant (A gets 33, B gets 34). Every write to the protected resource includes the token, and the resource **rejects writes with a lower token than the highest it has seen**:

```sql
UPDATE invoice_batch
SET status = 'DONE', result = ?, fence = :token
WHERE id = :batchId AND fence < :token;   -- A's stale token 33 < 34 -> 0 rows, rejected
```

Sources of tokens: ZooKeeper zxid/znode version, etcd revision, a DB sequence or row version. (Plain Redis locks don't provide them, and Redlock doesn't solve this.)

**Fix 2: Lease renewal (heartbeat/watchdog).** The owner extends the lease while working (Redisson's watchdog) and stops work immediately if renewal fails. This reduces the risk but doesn't eliminate it.

**Fix 3: Check the lease before committing**, and keep critical sections short. A check-then-write race still remains without fencing.

**Fix 4: Make the work idempotent.** Unique constraints on outputs (`UNIQUE(batch_id, invoice_no)`) mean a duplicate run can't create duplicates.

**Fix 5: Use the database itself** where possible: `SELECT ... FOR UPDATE`, advisory locks held in a transaction, or optimistic locking with version columns. The lock lives where the data lives, and transaction aborts handle crashes.

**Fix 6: Consensus-based lock services** (etcd, ZooKeeper, Consul sessions) for correctness-critical locks, rather than single-node Redis.

## Q44. During a network partition, how would you decide which operations remain available and which must reject or defer requests to preserve correctness?

### Decide per operation, based on the cost of being wrong

| Question | If yes → |
|---|---|
| Would acting on stale data cause **irreversible harm or money loss**? (overselling the last item, spending a balance twice, double-booking a seat) | **Consistency first**: reject or defer |
| Can conflicts be **merged or compensated cheaply** later? (shopping cart additions, likes, profile edits) | **Availability first**: accept and reconcile |
| Is a **stale read** acceptable for a while? (catalog, search, recommendations) | Serve from cache/replica |
| Can the operation be **queued** and executed when the partition heals? | Defer: accept the request as "pending" |

### Example classification for a shop

| Operation | Choice during partition | How |
|---|---|---|
| Browse catalog, search | Available (AP) | Serve from local replicas/caches, mark possibly stale |
| Add to cart | Available | Store locally; merge carts later (union) |
| Place order | Accept as `PENDING` (defer) | Queue; confirm when inventory/payment reachable |
| Reserve last units of stock | Consistent (CP) | Only the side with the inventory primary/quorum decides; others reject or defer |
| Charge payment / spend balance | Consistent | Reject or defer if the ledger can't be reached; never authorize on stale balance |
| Change password, permissions | Consistent | Reject when the auth source of truth is unreachable |
| Analytics events | Available | Buffer and send later |

### Techniques

- **Quorum-based writes** (majority side keeps working; minority rejects): Raft/Paxos stores, Kafka `min.insync.replicas` with `acks=all`.
- **Fencing and epochs** so a stale primary on the minority side can't keep accepting writes (split brain).
- **CRDTs / last-writer-wins / merge functions** for AP data.
- **Bounded risk**: allow limited operations offline (e.g. small payments up to a limit, like card terminals' offline floor limits).
- Make the behaviour **explicit and tested**: chaos experiments with network partitions; documented runbooks; clear user messages ("Order received, confirmation pending").

## Q45. How would you test a distributed workflow against timeouts, duplicate requests, service crashes, and failed compensations?

### Layers of testing

| Layer | What to test | Tools |
|---|---|---|
| **Unit tests of the saga state machine** | Every state × every reply, including duplicates, out-of-order and late replies, timeouts | JUnit, parameterised tests; pure domain logic without infrastructure |
| **Component tests with real infrastructure** | Outbox, inbox dedupe, Kafka redelivery, DB constraints | **Testcontainers** (PostgreSQL, Kafka, Redis), Spring Boot tests, Awaitility for async assertions |
| **Fault injection in dependencies** | Slow responses, 5xx, connection resets, timeouts after success | **WireMock** (delays, faults, stateful scenarios), **Toxiproxy** (latency, bandwidth, connection cuts between containers) |
| **Contract tests** | Message and API compatibility between participants | Spring Cloud Contract, Pact |
| **Chaos experiments in staging/production-like envs** | Pod kills, network partitions, broker failover, DB failover | Chaos Mesh, LitmusChaos, AWS FIS, Gremlin |
| **Load tests with failures** | Retry storms, circuit breaker behaviour, backlog recovery | Gatling, k6 + fault injection |

### Specific scenarios to cover

| Scenario | How to simulate | Expected result |
|---|---|---|
| **Timeout after success** | WireMock returns success after a delay longer than the client timeout | Retry with the same key returns the original result; one charge only |
| **Duplicate request** | Send the same command twice concurrently (two threads, same idempotency key) | Exactly one effect; second gets stored response or 409 |
| **Duplicate event** | Publish the same event twice / reset consumer offsets | Inbox dedupe; no double effect |
| **Crash between DB commit and publish** | Kill the app (or throw) after commit in tests; restart | Outbox relay publishes after restart |
| **Crash after publish before marking** | Kill relay after send | Event republished; consumers dedupe |
| **Participant down for minutes** | Stop the container | Saga waits/retries, times out, compensates; no stuck states |
| **Compensation fails** | WireMock refund endpoint returns 500 persistently, then permanent error | Retries with backoff, then `COMPENSATION_FAILED` + alert/incident row |
| **Out-of-order replies** | Deliver a late `PaymentCompleted` after the saga timed out and compensated | Handled per design (refund issued, or ignored with audit) |
| **Poison message** | Malformed event | Sent to DLT, partition continues |

### Example (Testcontainers + Awaitility)

```java
@Test
void paymentTimeoutAfterSuccessDoesNotChargeTwice() {
    pspMock.stubFor(post("/charges").willReturn(okJson(CHARGE_OK).withFixedDelay(3000)));

    String orderId = api.placeOrder(cart());  // payment client timeout = 1 s

    await().atMost(Duration.ofSeconds(30)).untilAsserted(() ->
            assertThat(orders.status(orderId)).isEqualTo("CONFIRMED"));
    pspMock.verify(postRequestedFor(urlEqualTo("/charges"))
            .withHeader("Idempotency-Key", equalTo(sagaIdOf(orderId))));
    assertThat(payments.successfulChargesFor(orderId)).isEqualTo(1);
}
```

### Production confidence

Observability is part of testing: assert in staging that traces show each step, metrics count compensations, and alerts fire for `COMPENSATION_FAILED`. Run game days where the team practises the runbook for stuck sagas.
