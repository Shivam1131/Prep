# System Design Study Notes

**Day 17: Observability and Deployment**

## Syllabus for Day 17: Observability and Deployment

Designing a system is only half the job. The other half is **running it**: knowing when it's unhealthy, finding out **why**, shipping changes **without breaking it**, and **recovering** when something big goes wrong. Senior interviews almost always end with "How would you monitor this?" or "How would you deploy a change safely?" Today gives you strong, specific answers.

Each day follows the same 2-hour split: 45 min learn, 45 min practice, 30 min notes.

### Topics

- The three pillars: metrics, logs, traces
- Golden signals: latency, traffic, errors, saturation
- Alerting on SLOs and error budgets instead of noisy thresholds
- Distributed tracing: trace IDs, correlation across services
- Deployment strategies: rolling, blue-green, canary, feature flags
- Kubernetes basics: pods, deployments, services, autoscaling
- Multi-region design: active-active vs active-passive, RPO and RTO
- Disaster recovery and backups

### Practice

- Design the monitoring for a payment service: what metrics, what alerts, what dashboards?
- Plan a zero-downtime release with a database schema change.

### You're done when

You can explain how you'd find the root cause of a slow request spread across five services.

## Concept 1: The Three Pillars, Metrics, Logs, and Traces

### The idea in one line

**Observability** is being able to understand **what's happening inside** a system from the outside. Three kinds of data make that possible: **metrics** (numbers over time: "how much, how often, how fast"), **logs** (detailed records of individual events: "what exactly happened"), and **traces** (the path of **one request** across many services: "where did the time go"). Each answers a different question, and you need all three.

### Simple example: a car on a long journey

- **Metrics are the dashboard:** speed, fuel level, engine temperature. You glance at them constantly, and a warning light comes on if something's out of range. They tell you **that** something is wrong, cheaply.
- **Logs are the trip diary:** "08:14 filled up at Shell, 40 litres. 09:02 strange noise from the front left." Detailed, specific, but you only read them when you need to.
- **Traces are a GPS track of one journey:** every road you took, how long you spent on each, and where you sat in traffic. They tell you **where** the time went on **one** trip.

When the warning light comes on (metric), you check the diary (logs) and the route (trace) to find the cause.

### Metrics

**Numbers aggregated over time**, usually with **labels** (dimensions).

```
http_server_requests_seconds_count{service="payments", route="/charge", status="500"}  1423
http_server_requests_seconds{quantile="0.99", route="/charge"}  0.84
jvm_memory_used_bytes{area="heap"}  1.9e9
kafka_consumer_lag{group="ledger", topic="payments"}  12000
```

| Metric type | What it measures | Example |
|---|---|---|
| **Counter** | Only goes up | Total requests, total errors. You graph its **rate** |
| **Gauge** | Goes up and down | Memory used, queue depth, active connections |
| **Histogram** | Distribution in buckets | Request latency, so you can compute **p50, p95, p99** |
| **Summary** | Pre-calculated percentiles on each instance | Latency percentiles (can't be combined across instances, so histograms are usually preferred) |

| Strengths | Weaknesses |
|---|---|
| **Cheap** to store and query, even for years | Lose detail: you see "errors went up," not **which** request or **why** |
| Perfect for **dashboards** and **alerts** | **High-cardinality labels** (user ID, order ID) explode storage. Never use them as metric labels |
| Show **trends** and **anomalies** quickly |   |

**Tools:** **Prometheus** (pull-based, PromQL) + **Grafana**, Datadog, CloudWatch, Google Cloud Monitoring. In Java/Spring: **Micrometer** (built into Spring Boot Actuator) exposes metrics for Prometheus and others.

### Logs

**Timestamped records of individual events**, ideally **structured** (JSON), so they can be searched and filtered.

```
{"ts":"2026-11-29T10:14:03.512Z","level":"ERROR","service":"payments",
 "traceId":"4bf92f3577b34da6","orderId":"o-1001","provider":"stripe",
 "msg":"capture failed","error":"timeout after 2000 ms","attempt":2}
```

| Good practice | Why |
|---|---|
| **Structured** (JSON), not free text | Search by field: `orderId:o-1001 AND level:ERROR` |
| Include **trace ID** and **business IDs** (order, user, payment) | Jump from a trace to its logs, and find everything about one order |
| Use **levels** properly (ERROR, WARN, INFO, DEBUG) | Filter noise. Don't log every success at INFO on hot paths |
| **Never log secrets or personal data** (card numbers, passwords, tokens) | Security and privacy (PCI DSS, GDPR). Mask or omit |
| **Centralise** them | Ship from every instance to one place, since pods come and go |
| **Sample or limit** high-volume logs | Logs are the **most expensive** pillar at scale |

| Strengths | Weaknesses |
|---|---|
| **Full detail** about specific events | **Expensive** to store and index at volume |
| Essential for debugging, auditing, security | Hard to see **trends** from raw logs |
|   | Hard to follow **one request** across services without a trace ID |

**Tools:** **ELK/Elastic Stack** (Elasticsearch, Logstash, Kibana) or OpenSearch, **Grafana Loki**, Splunk, Datadog Logs, CloudWatch Logs. Shippers: Fluent Bit, Vector, the OpenTelemetry Collector. In Java: **SLF4J + Logback/Log4j2** with a JSON encoder, and **MDC** to add the trace ID to every log line.

### Traces

A **trace** follows **one request** through every service it touches. It's made of **spans**: one per unit of work (an HTTP call, a database query, a Kafka publish), each with a start time, duration, and parent.

```
Trace 4bf92f35... (total 1,240 ms)
├─ gateway            GET /checkout                    1,240 ms
│  └─ order-service   POST /orders                     1,210 ms
│     ├─ inventory    POST /reserve                       45 ms
│     ├─ pricing      GET /price                          30 ms
│     └─ payments     POST /charge                     1,100 ms   ← here
│        ├─ postgres  INSERT payments                     12 ms
│        └─ stripe    POST /v1/payment_intents         1,060 ms   ← the slow part
```

| Strengths | Weaknesses |
|---|---|
| Show **where time goes** across services | Need **instrumentation** in every service, and context **propagated** across every hop |
| Reveal **dependencies** and call patterns | Storing every trace is expensive, so they're usually **sampled** |
| Essential for **microservices** debugging | Less useful on their own for trends |

**Tools:** **OpenTelemetry** (the standard for producing traces, metrics and logs), backends like **Jaeger, Grafana Tempo, Zipkin**, Datadog APM, AWS X-Ray, Honeycomb. Concept 4 goes deeper.

### How the three work together

| Question | Best pillar |
|---|---|
| "**Is** something wrong? How bad? Since when?" | **Metrics** (and alerts on them) |
| "**Where** in the request path is it slow or failing?" | **Traces** |
| "**What exactly** happened in that request? What was the error?" | **Logs** |

**The typical debugging flow:**

```
Alert fires (metric: p99 checkout latency > 1 s)
  → dashboard: which service/route? (metrics broken down by labels)
  → open example traces for slow requests (exemplars link metrics → traces)
  → find the slow span (e.g. payments → stripe)
  → open logs for that trace ID (timeouts, retries, error details)
  → root cause
```

**Exemplars** (supported by Prometheus, Grafana and OpenTelemetry) attach a **trace ID** to a metric sample, so you can click from a latency spike straight to a real slow trace.

#### OpenTelemetry

**OpenTelemetry (OTel)** is a vendor-neutral standard and set of SDKs for **all three pillars**:

- **Instrument once** (the Java agent auto-instruments Spring, JDBC, HTTP clients, Kafka), send anywhere.
- The **OTel Collector** receives, processes (sampling, removing sensitive fields) and exports data to any backend.
- Correlates signals with the **same trace ID** and **resource attributes** (service name, version, region).

### Before/after: how an answer sounds

**Before**

> "We'll add logging and monitoring."

The interviewer will ask, "Which metrics? How do you find which service is slow? How do you link a log line to a request?"

**After**

> "Every service is instrumented with OpenTelemetry. Metrics go to Prometheus and Grafana: request rate, errors and latency histograms per route, plus saturation like pool usage and consumer lag, with no user IDs as labels. Logs are structured JSON with the trace ID and business IDs, shipped by Fluent Bit to Loki, with card data and tokens masked. Traces are sampled into Tempo, and exemplars link latency spikes to real traces. So an alert on a metric leads to a dashboard, then to a slow trace showing which span took the time, then to that trace's logs for the exact error."

### Remember this

- **Metrics** = numbers over time (counters, gauges, histograms). **Cheap**, for **dashboards and alerts**. No high-cardinality labels.
- **Logs** = detailed events. **Structured JSON**, with **trace ID and business IDs**, **no secrets or personal data**. Most **expensive**.
- **Traces** = one request across services, made of **spans**. Show **where time goes**. Usually **sampled**.
- Flow: **metric alert → dashboard → trace → logs → root cause**. **Exemplars** link metrics to traces.
- **OpenTelemetry** instruments all three, vendor-neutral. Java: **Micrometer, SLF4J + MDC, OTel Java agent**.

### Quick self-check

A team adds `userId` as a label on their Prometheus request-latency metric "so we can see each user's latency." Soon Prometheus runs out of memory. Why, and how should they get per-user insight instead?

*(Answer: Each distinct label value creates a **separate time series**. With millions of users, `userId` causes a **cardinality explosion**: millions of series, each with histogram buckets, which overwhelms memory and storage. Keep metric labels **low-cardinality** (service, route, status, region). For per-user investigation, use **logs and traces**, which carry the user ID as a **field or attribute**, and search them when needed; for aggregate per-segment views, label by **customer tier or plan**, not individual user.)*

## Concept 2: The Golden Signals (Latency, Traffic, Errors, Saturation)

### The idea in one line

If you could only measure **four things** about a user-facing service, Google's SRE book says measure these: **latency** (how long requests take), **traffic** (how much demand there is), **errors** (how many requests fail), and **saturation** (how full the service is). They tell you whether users are **having a good experience** and whether you're **running out of room**.

### Simple example: a coffee shop at rush hour

The manager watches four things:

- **Latency:** how long from ordering to getting your coffee. Normally 3 minutes; today 12.
- **Traffic:** how many customers are coming in. 40 an hour normally; 120 now.
- **Errors:** how many orders go wrong (wrong drink, dropped cup, card machine failed).
- **Saturation:** how busy the staff and machines are. Both espresso machines running non-stop, milk nearly out, queue out of the door.

Those four numbers tell the manager whether customers are happy **and** what's about to go wrong next.

### The four signals

| Signal | What it measures | Examples | Watch out for |
|---|---|---|---|
| **Latency** | Time to serve a request | p50, **p95, p99** response time per route | Measure **successful and failed** requests **separately**: fast errors can hide slow successes. Use **percentiles**, not averages |
| **Traffic** | Demand on the system | Requests per second, messages per second, active sessions, transactions per minute | Sudden **drops** can mean a problem too (clients can't reach you) |
| **Errors** | Rate of failed requests | 5xx rate, failed payments due to **our** faults, timeouts, wrong results | Count **explicit** errors (500s), **implicit** ones (200 with an error body, too slow to be useful), and exclude user errors (400s from bad input) where appropriate |
| **Saturation** | How "full" the service is, and how close to its limit | CPU, memory, **thread/connection pool usage**, **queue depth**, **consumer lag**, disk space, DB connections | Often the **earliest warning**: saturation rises **before** latency and errors do |

#### Why percentiles, not averages

```
100 requests: 98 take 50 ms, 2 take 5,000 ms
Average = (98 × 50 + 2 × 5,000) / 100 = 149 ms   ← looks fine
p99     = ~5,000 ms                              ← 1 in 100 users waits 5 seconds
```

And a page that calls **10 services** in parallel hits **someone's p99** much more often than 1% of the time. **Tail latency** matters.

#### Saturation needs the right resource

| Kind of service | Most useful saturation metric |
|---|---|
| Web/API service (Java) | **Thread pool or connection pool utilisation**, request queue length, CPU, GC time |
| Database | Connections in use vs maximum, CPU, I/O wait, replication lag, disk space |
| Kafka consumer | **Consumer lag** (messages behind) and its growth rate |
| Cache (Redis) | Memory used vs max, evictions, CPU (single-threaded) |
| Disk-heavy system | Disk usage %, I/O utilisation |

### Related methods: RED and USE

| Method | Signals | Best for |
|---|---|---|
| **RED** (Tom Wilkie) | **R**ate, **E**rrors, **D**uration | **Request-driven services** (APIs, microservices). Basically the golden signals without saturation |
| **USE** (Brendan Gregg) | **U**tilisation, **S**aturation, **E**rrors | **Resources** (CPU, memory, disks, network, pools) |
| **Golden signals** | Latency, traffic, errors, saturation | User-facing services overall. Combines both views |

**A practical approach:** RED for every **service and endpoint**, USE for every **resource** it depends on.

### Golden signals in Java / Spring Boot

Spring Boot Actuator + Micrometer gives most of these automatically:

| Signal | Metric (Micrometer/Prometheus names) |
|---|---|
| **Latency** | `http_server_requests_seconds` histogram (by `uri`, `method`, `status`, `outcome`) |
| **Traffic** | `rate(http_server_requests_seconds_count[1m])` |
| **Errors** | Same metric filtered by `status=~"5.."` or `outcome="SERVER_ERROR"` |
| **Saturation** | `hikaricp_connections_active` vs `hikaricp_connections_max`, `executor_active_threads`, `jvm_gc_pause_seconds`, `process_cpu_usage`, Kafka `records_lag_max` |

```
management:
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true      # publish histogram buckets for p95/p99
      slo:
        http.server.requests: 100ms,300ms,1s   # extra buckets at SLO boundaries
```

**Business metrics** are just as important: orders per minute, payments succeeded vs failed, sign-ups. A drop in **orders per minute** can reveal a problem that no technical metric shows (for example a broken "Buy" button that never sends a request).

### Golden signals on a dashboard

```
┌─ Checkout service ──────────────────────────────────────────────────┐
│ Traffic:   req/s by route          │ Errors:  5xx % by route        │
│ Latency:   p50 / p95 / p99         │ Saturation: DB pool %, threads,│
│            (success vs failure)    │            CPU, consumer lag   │
├─────────────────────────────────────────────────────────────────────┤
│ Business: orders/min, payment success rate, vs same time last week  │
│ Dependencies: latency + errors for payments, inventory, pricing     │
│ Deploy markers: vertical lines when versions changed                │
└─────────────────────────────────────────────────────────────────────┘
```

| Dashboard tip | Why |
|---|---|
| **Top of the page answers "are users OK?"** | Golden signals and business metrics first |
| **Compare with last week** | Shows whether a pattern is normal |
| **Deploy and config-change markers** | Most incidents follow a change |
| **One dashboard per service, plus one per user journey** | "Checkout" spans several services |

### Before/after: how an answer sounds

**Before**

> "We'll monitor CPU and memory."

The interviewer will ask, "CPU is at 40%, but users say checkout is slow. Would your monitoring notice?"

**After**

> "For each service I'd track the four golden signals: traffic in requests per second, error rate excluding client errors, latency as p50, p95 and p99 with successes and failures separated, and saturation, meaning connection-pool and thread-pool usage, GC pauses and consumer lag rather than just CPU. A Java service can have low CPU while every request waits for a database connection, so pool saturation is often the earliest warning. On top of that, business metrics like orders per minute compared with last week catch problems that technical metrics miss."

### Remember this

- **Golden signals:** **latency, traffic, errors, saturation**.
- Latency: **percentiles** (p95, p99), and successes and failures **separately**. Averages hide the tail.
- Errors: explicit, implicit and too-slow responses. Usually exclude **client** errors.
- Saturation: the **right resource** (pools, queues, lag, connections), often the **earliest warning**.
- **RED** for services, **USE** for resources.
- Add **business metrics** and **deploy markers**. Spring Boot: **Actuator + Micrometer** histograms.

### Quick self-check

A service's average latency is a steady 80 ms and CPU is 35%, yet users report frequent 5-second waits. What might the monitoring be missing?

*(Answer: The **average** hides the **tail**: a small percentage of 5-second requests barely moves the mean. Track **p95/p99** latency per route. The cause may be **saturation** that CPU doesn't show: a **database connection pool** or **thread pool** that's exhausted, so some requests **wait** for a connection; long **GC pauses**; or a slow **dependency** for some requests. Add **pool utilisation**, **pending connection waits**, **GC pause** metrics, and **per-dependency latency**, and look at **traces** of slow requests to see where the 5 seconds go.)*

## Concept 3: Alerting on SLOs and Error Budgets Instead of Noisy Thresholds

### The idea in one line

Instead of alerting whenever **any** number crosses a line ("CPU above 80%"), define what "good enough" means **for users** as a **Service Level Objective** (for example "99.9% of checkouts succeed within 1 second"), track how much failure you're **allowed** (the **error budget**), and page people **only when that budget is being used up too fast**. Fewer, more meaningful alerts, and a shared rule for balancing **speed of change** against **reliability**.

### Simple example: a monthly mobile data allowance

You get **10 GB of data a month**. That's your **budget**.

- You don't panic every time you watch a video (a single noisy threshold). Using data is **normal**.
- What matters is the **rate**: if you've used **5 GB in the first 3 days**, you'll run out by day 6. **That** needs action now.
- If you've used 2 GB by day 25, you have plenty left: you can **afford to stream** that new series (take more risks).

An **error budget** works the same: some failures are **expected and allowed**. You act when you're **burning** through the allowance too fast.

### The terms

| Term | Meaning | Example |
|---|---|---|
| **SLI** (Service Level **Indicator**) | A **measurement** of user experience, usually a ratio of good events to total events | Proportion of checkout requests that return success in under 1 s |
| **SLO** (Service Level **Objective**) | The **target** for an SLI over a time window | **99.9%** of checkouts good, over **30 days** |
| **SLA** (Service Level **Agreement**) | A **contract** with customers, with **penalties** (refunds, credits) if missed | 99.5% monthly availability, or a service credit |
| **Error budget** | **100% − SLO**: the amount of "bad" you're allowed | 0.1% of checkouts may fail or be slow in 30 days |

**SLOs should be stricter than SLAs**, so you notice and fix problems **before** you owe customers money.

#### What the numbers mean

| SLO (30 days) | Error budget | Allowed "fully down" time |
|---|---|---|
| 99% | 1% | ~7 hours 12 min |
| 99.5% | 0.5% | ~3 hours 36 min |
| **99.9%** | **0.1%** | **~43 minutes** |
| 99.95% | 0.05% | ~22 minutes |
| 99.99% | 0.01% | ~4.3 minutes |

With **1 million checkouts a month** and a 99.9% SLO, the budget is **1,000 bad checkouts**.

#### Choosing good SLIs

| Good SLI | Why |
|---|---|
| Measured **as close to the user** as possible (load balancer, gateway, or client) | Captures what users actually see |
| Based on **user journeys** ("checkout," "search," "login") | Not "CPU" or "pod restarts" |
| **Ratio** of good to total | Easy to turn into a budget |
| Covers **availability and latency** | "Succeeded **and** fast enough" |

| Bad SLO | Problem |
|---|---|
| **100%** | Impossible, and it forbids all change. Every tiny blip is a crisis |
| Too many SLOs | Nobody can follow them. Pick a **few per service** |
| Based on internal metrics (CPU) | Doesn't reflect user pain |

### Why threshold alerts are noisy

| Threshold alert | Problem |
|---|---|
| "CPU > 80%" | High CPU with happy users is **fine**. Low CPU with a broken dependency **isn't caught** |
| "Error rate > 1% for 1 minute" | Pages at 3 a.m. for a **brief blip** that used 0.01% of the budget. Misses a **slow leak** of 0.5% errors all week |
| "Any 5xx" | Constant noise at high traffic |
| Dozens of alerts per service | **Alert fatigue**: people start ignoring pages, and miss the real one |

**A good page is:** urgent, **user-impacting**, **actionable**, and **rare**.

### Burn-rate alerting

**Burn rate** = how fast you're using the error budget, compared with the "sustainable" rate.

```
Burn rate 1   → you'd use exactly the whole budget in 30 days (OK, on track)
Burn rate 14.4 → you'd use the whole budget in ~2 days
                 (2% of the 30-day budget is gone in 1 hour)
Burn rate 6   → whole budget in 5 days (5% gone in 6 hours)
```

Google's SRE workbook recommends **multi-window, multi-burn-rate** alerts:

| Severity | Condition (both windows must be true) | Meaning | Action |
|---|---|---|---|
| **Page** | Burn rate **> 14.4** over **1 hour** **and** over **5 minutes** | Fast, serious burn: 2% of the month's budget in an hour | Wake someone up |
| **Page** | Burn rate **> 6** over **6 hours** **and** over **30 minutes** | Sustained burn: 5% in 6 hours | Page |
| **Ticket** | Burn rate **> 1** over **3 days** (and a shorter window) | Slow leak, will miss the SLO this month | Fix during working hours |

The **short window** makes the alert **stop quickly** once the problem is fixed; the **long window** stops it firing on **brief blips**.

```
# Prometheus-style (simplified): fast burn for a 99.9% SLO (budget = 0.001)
(
  sum(rate(checkout_requests_bad_total[1h])) / sum(rate(checkout_requests_total[1h]))
) > (14.4 * 0.001)
and
(
  sum(rate(checkout_requests_bad_total[5m])) / sum(rate(checkout_requests_total[5m]))
) > (14.4 * 0.001)
```

Tools like **Sloth**, **Pyrra**, Google Cloud SLO monitoring, Datadog SLOs and Grafana SLO generate these rules for you.

### Error budgets as a decision rule

The budget isn't only for alerts. It's a **shared agreement** between product and engineering:

| Budget state | Typical policy |
|---|---|
| **Plenty left** | Ship features, run experiments, take reasonable risks |
| **Running low** | Slow down risky releases, focus on reliability work |
| **Exhausted** | **Freeze** non-critical releases (except fixes) until the SLO recovers. Prioritise reliability fixes found in postmortems |

This turns "should we ship or stabilise?" from an argument into a **data-driven rule**.

### What still deserves a non-SLO alert

| Alert | Why |
|---|---|
| **Disk will be full in 4 hours** (predictive) | It will cause an outage that SLOs only see after it happens |
| **Certificate expires in 14 days** | Same |
| **Backups failed** | No user impact today, disaster later (Concept 8) |
| **Security events** | Different urgency |
| **Dead letter queue not empty** for payments | Money is stuck |

Send most of these as **tickets**, not pages.

### Practice: monitoring for a payment service

#### SLIs and SLOs

| User journey | SLI | SLO (30 days) |
|---|---|---|
| **Authorise/charge a payment** | Requests that return a **definitive answer** (approved or declined) in **< 2 s**, out of all valid requests | **99.95%** |
| **Payment correctness** | Payments where our ledger **matches** the provider after reconciliation | **99.999%** (and every mismatch investigated) |
| **Refunds processed** | Refunds completed within **1 hour** | 99.9% |
| **Webhook processing** | Provider webhooks processed within **1 minute** | 99.9% |

Note: a **card decline** is a **successful** answer (the system worked). Count **our** failures: 5xx, timeouts, unknown outcomes.

#### Metrics

| Category | Metrics |
|---|---|
| **Golden signals** | Requests/s by endpoint; p50/p95/p99 latency (approved, declined, failed separately); 5xx and timeout rate |
| **Business** | Payments per minute; **approval rate** vs last week (a sudden drop may mean a provider or fraud-rule problem); declines by reason; total value per minute |
| **Provider dependency** | Latency and error rate **per provider**; **circuit breaker** state; failover count |
| **Correctness** | Payments stuck in **PENDING / UNKNOWN** for > 2 minutes; **reconciliation mismatches**; **duplicate charge** detections (same idempotency key charged twice) |
| **Saturation** | DB connection pool, thread pools, outbox backlog, webhook consumer lag |
| **Security / fraud** | Fraud-check latency, block rate, spikes in card-testing patterns (many small declines) |

#### Alerts

| Alert | Type | Why |
|---|---|---|
| **Fast burn** of the charge SLO (14.4× over 1 h and 5 min) | **Page** | Customers can't pay right now |
| **Slow burn** (6× over 6 h; 1× over 3 days) | Page / **ticket** | Sustained degradation |
| **Approval rate** drops > 20% vs same hour last week | **Page** | A provider issue or bad fraud rule, invisible to error rates |
| **Payments in UNKNOWN** > 50 for > 5 minutes | **Page** | Money in limbo, possible double charges |
| **Reconciliation mismatch** | **Ticket** (page if large) | Correctness and finance |
| **Payment DLQ not empty** | Ticket | Stuck money movements |
| Provider breaker open > 5 min | Notify (failover should cover it) | Context for the on-call engineer |

Every page links to a **runbook**: what to check, how to fail over, who to contact at the provider.

#### Dashboards

| Dashboard | Audience | Contents |
|---|---|---|
| **Payments overview** | On-call, everyone | SLO status and **remaining error budget**, golden signals, payments/min and approval rate vs last week, deploy markers |
| **Providers** | On-call | Per-provider latency, errors, breaker state, failovers |
| **Correctness** | Payments team, finance | PENDING/UNKNOWN counts, reconciliation results, duplicates, refunds |
| **Capacity** | Engineers | Pools, CPU, DB, outbox backlog, consumer lag |
| **Business** | Product, finance | Value processed, approval and decline trends by region and method |

### Before/after: how an answer sounds

**Before**

> "We'll alert when the error rate goes above 1% or CPU above 80%."

The interviewer will ask, "Will that wake someone up at 3 a.m. for a 30-second blip? Would it catch a 0.3% error leak all week?"

**After**

> "The payment service's main SLO is 99.95% of charge requests getting a definitive approve-or-decline in under two seconds over 30 days, measured at the gateway, with declines counted as good. We page on multi-window burn rates: 14.4 times over an hour and five minutes for fast burns, and six times over six hours, with a ticket for slow three-day burns. Two business alerts sit alongside it: approval rate dropping 20% against last week, and payments stuck in unknown state. Dashboards show the remaining error budget, golden signals, per-provider health and reconciliation results, and when the budget runs out we pause risky releases."

### Remember this

- **SLI** = measure of user experience (good ÷ total). **SLO** = target. **SLA** = contract with penalties. SLO **stricter** than SLA.
- **Error budget = 100% − SLO.** 99.9% over 30 days ≈ **43 minutes**.
- Threshold alerts on CPU or single error spikes are **noisy** and **miss slow leaks**.
- **Burn-rate alerts**, multi-window: **14.4× (1 h + 5 min)** and **6× (6 h + 30 min)** page; **1× over 3 days** is a ticket.
- Budget as policy: **plenty → ship, exhausted → freeze** risky releases.
- Payment service: SLOs on **definitive answers in time** and **correctness**; alerts on burn rate, **approval rate**, **stuck payments**; dashboards with **budget, providers, correctness**.

### Quick self-check

Your on-call engineers receive about 40 pages a week, mostly for CPU spikes and short error blips that fix themselves. Last month a 0.4% error rate went unnoticed for five days. How would you redesign the alerting?

*(Answer: Replace **threshold** alerts with **SLO-based** ones: define a few **user-centred SLIs** (for example checkout success within 1 s) and **SLOs** (99.9% over 30 days). **Page** only on **multi-window burn rates** (14.4× over 1 h and 5 min; 6× over 6 h and 30 min), so short blips that use little budget don't page, and create a **ticket** for **slow burns** (about 1× over 3 days), which would have caught the 0.4% leak (four times the 0.1% budget rate) within a day or two. Turn CPU and similar alerts into **dashboard signals** or tickets, keep **predictive** alerts (disk full, certificate expiry), and give each page a **runbook**.)*

## Concept 4: Distributed Tracing, Trace IDs and Correlation Across Services

### The idea in one line

When one user request passes through many services, **distributed tracing** gives it a **trace ID** at the edge and **passes it along** on every call and message. Each service records **spans** (timed pieces of work) tagged with that ID, so you can see the request's **whole journey as one timeline** and find exactly **which hop** made it slow or made it fail. Today's "done when" is built on this.

### Simple example: a parcel's tracking number

You send a parcel across the country. It gets a **tracking number** at the post office. Every depot that handles it scans the number and records "arrived 09:10, left 11:40."

When it arrives **two days late**, you don't ring every depot. You look up the tracking number and see: "Sat in the **Birmingham depot for 30 hours**." That's the slow hop.

Without the tracking number, each depot only knows "a parcel came through," and nobody can connect the dots.

### Key terms

| Term | Meaning |
|---|---|
| **Trace** | The whole journey of one request. Identified by a **trace ID** |
| **Span** | One timed operation within it (an HTTP call, DB query, Kafka publish, a method). Has a **span ID**, a **parent span ID**, start time, duration, status |
| **Root span** | The first span (usually at the gateway or the client) |
| **Attributes** | Key-value details on a span: `http.route`, `db.statement` (sanitised), `order.id`, `retry.count` |
| **Events** | Timestamped notes within a span ("retrying," "cache miss") |
| **Context propagation** | Passing the trace ID and current span ID to the next service |
| **Sampling** | Choosing which traces to keep |

### How context propagation works

```
Client → Gateway             creates trace 4bf92f35..., span A
  Gateway → Order            HTTP header:    traceparent: 00-4bf92f35...-<span A>-01
    Order → Payments         HTTP header:    traceparent: 00-4bf92f35...-<span B>-01
    Order → Kafka            message header: traceparent: 00-4bf92f35...-<span C>-01
      Shipping consumer      continues the same trace (or links to it)
```

| Standard | Detail |
|---|---|
| **W3C Trace Context** | The standard HTTP header **`traceparent`** (version, trace ID, parent span ID, flags) plus `tracestate`. Used by OpenTelemetry and most tools |
| **B3** (Zipkin) | Older headers (`X-B3-TraceId` and others), still common |
| **Messaging** | The same context is put in **Kafka/AMQP message headers**. Async work can continue the trace or start a new trace with a **link** to the original |
| **Baggage** | Extra key-values propagated with the trace (for example tenant ID). Use sparingly |

**Every hop must propagate the context**, or the trace breaks into pieces. Auto-instrumentation handles common libraries; **custom thread pools, async code and homemade HTTP clients** are where it usually breaks.

### Instrumenting Java services

| Approach | Detail |
|---|---|
| **OpenTelemetry Java agent** | Attach with `-javaagent:opentelemetry-javaagent.jar`. Automatically traces Spring MVC/WebFlux, RestTemplate/WebClient, JDBC, Kafka, gRPC, Redis clients, and propagates context |
| **Micrometer Tracing** (Spring Boot 3) | Spring's built-in tracing facade, exporting to OpenTelemetry/Zipkin. Adds trace IDs to logs automatically |
| **Manual spans** for important business steps | Add spans and attributes where auto-instrumentation can't see the logic |

```
Span span = tracer.spanBuilder("fraud-check").startSpan();
try (Scope scope = span.makeCurrent()) {
    span.setAttribute("order.id", orderId);
    FraudResult r = fraudClient.score(order);
    span.setAttribute("fraud.score", r.score());
} catch (Exception e) {
    span.recordException(e);
    span.setStatus(StatusCode.ERROR);
    throw e;
} finally {
    span.end();
}
```

**Put the trace ID in every log line** (MDC), so logs and traces link both ways:

```
<pattern>%d %-5level [%X{traceId},%X{spanId}] %logger - %msg%n</pattern>
```

### Sampling

Storing every span from every request is expensive at high traffic.

| Strategy | How | Trade-off |
|---|---|---|
| **Head-based** (decide at the start) | Keep, say, **5%** of traces, decided at the root and propagated | Cheap and simple, but may **miss** the rare slow or failed request |
| **Tail-based** (decide at the end) | Collect all spans briefly in the **OTel Collector**, then keep traces that are **slow, errored, or important**, plus a small random sample | Keeps the **interesting** traces. Needs more collector memory and all spans of a trace routed to the same collector |
| **Always keep** for key flows | 100% for payments or for specific customers during an investigation | Higher cost, targeted |

**A good default:** tail-based sampling that keeps **all errors**, **all requests slower than the SLO threshold**, and **1 to 5%** of the rest.

### Today's "done when": finding the root cause of a slow request across five services

**Scenario:** checkout normally takes 300 ms. Some requests now take 4 seconds. The request passes through **Gateway → Order → Inventory → Pricing → Payments** (and Payments calls an external provider).

#### Step 1: confirm and scope it with metrics

| Question | Where to look |
|---|---|
| Is it real, and how big? | **p95/p99 latency** for checkout, and the **SLO burn rate** |
| Since when? Anything change then? | Time series with **deploy, config and feature-flag markers** |
| All requests or some? | Break down by **route, region, version, customer tier, payment method** |
| Which service's latency went up? | **Per-service and per-dependency** latency panels (each service's view of its callees) |

#### Step 2: find slow traces

- Use **exemplars** from the latency graph, or search the tracing backend: "service = gateway, route = /checkout, duration > 2 s, last 30 min."
- Open several slow traces **and** a few fast ones to **compare**.

#### Step 3: read the trace timeline

```
gateway  /checkout                                   4,050 ms
└ order  POST /orders                                4,020 ms
  ├ inventory  POST /reserve                            40 ms
  ├ pricing    GET /price                               35 ms
  └ payments   POST /charge                          3,900 ms
     ├ (waiting for DB connection)                   3,500 ms   ← gap before the query
     ├ postgres INSERT payments                         15 ms
     └ provider POST /payment_intents                  350 ms
```

| What to look for | What it suggests |
|---|---|
| **One span much longer** than usual | That service or dependency is slow |
| A **gap**: parent span long, but child spans short | Time spent **inside** the service **without** an instrumented call: **waiting for a pool**, lock contention, GC pause, CPU throttling, a queue |
| **Many sequential** calls that could be parallel | Design issue (N+1 calls) |
| **Repeated** spans for the same call | **Retries** (timeouts upstream causing retry storms, Day 13) |
| Slow **only** for some attribute | A specific region, tenant, item, or **hot key** |
| Long span on a **message consumer** | Queue lag: the time is **waiting in Kafka**, not processing |

In the example, the gap inside Payments points to **waiting for a database connection**.

#### Step 4: zoom into that service with logs and resource metrics

| Check | Example finding |
|---|---|
| **Logs for the trace ID** | "Connection is not available, request timed out after 3,500 ms" (HikariCP) |
| **Saturation metrics** for Payments | `hikaricp_connections_pending` high, pool at 100% |
| **Why is the pool full?** | Database slow queries? A new code path holding connections during the provider call? Traffic spike? |
| **Database metrics** | Slow query log, locks, CPU, I/O |
| **What changed?** | A deploy 40 minutes ago moved the provider call **inside** a `@Transactional` method, holding a DB connection for the whole 350 ms external call |

#### Step 5: mitigate first, then fix

| Now (mitigate) | Later (fix and prevent) |
|---|---|
| **Roll back** the deploy, or turn off the feature flag | Move the external call **outside** the DB transaction |
| Temporarily raise the pool size if the DB has room | Add an **alert** on pool saturation and connection wait time |
| Shed or slow low-priority traffic | Add a **test** or code rule preventing remote calls inside transactions |
|   | **Postmortem**: blameless, with actions |

#### How to say it in an interview

> "First I'd confirm the scope with metrics: p99 latency and SLO burn for checkout, broken down by route, region and version, with deploy markers, and per-dependency latency to see which hop got slower. Then I'd open slow traces, via exemplars or a duration search, and compare them with fast ones. Because every service propagates the W3C traceparent header, including through Kafka headers, the trace shows the whole request as one timeline. I'd look for the longest span, and especially for gaps where a span is long but its children are short, which usually means waiting on a pool, a lock, GC or a queue. Then I'd pull the logs for that trace ID and the saturation metrics of that service, and check recent changes. Here, Payments was waiting for database connections because a deploy moved the provider call inside a transaction, so we'd roll back first, then fix the code and alert on pool wait time."

### Common gaps that break tracing

| Gap | Fix |
|---|---|
| A service without instrumentation | The trace shows a hole: add the agent everywhere, including gateways and proxies |
| **Async code / custom executors** lose context | Use context-propagating executors (OTel's `Context.taskWrapping`, Spring's `ContextPropagatingTaskDecorator`) |
| **Kafka** hops not linked | Propagate context in **message headers** |
| **Clock skew** between hosts | Spans look out of order. Durations within one host are still reliable |
| Sampling drops the slow requests | **Tail-based** sampling |
| Sensitive data in span attributes | Sanitise SQL parameters, never record card numbers or tokens |

### Before/after: how an answer sounds

**Before**

> "We'd check the logs of each service to see which one is slow."

The interviewer will ask, "Five services, 200 pods, millions of log lines. How do you know which lines belong to this request?"

**After**

> "Every request gets a W3C trace context at the gateway, propagated through HTTP headers and Kafka message headers by the OpenTelemetry agent, and every log line includes the trace ID. Tail-based sampling keeps all errors and all requests over the SLO threshold. So I'd go from the latency alert to an exemplar trace, find the longest span or the gap inside a span, then open that service's logs for the same trace ID and check its saturation metrics and recent deploys."

### Remember this

- **Trace** = one request's journey. **Spans** = timed steps with parents, attributes and events.
- **Context propagation** with **W3C** **`traceparent`**, through HTTP **and message headers**. Every hop must pass it on.
- Java: **OpenTelemetry Java agent** or **Micrometer Tracing**, plus manual spans for business steps. Trace ID in **every log line** (MDC).
- **Sampling:** head-based (cheap, may miss rare cases) vs **tail-based** (keep errors and slow traces).
- **Root cause across five services:** metrics to scope → slow traces vs fast → **longest span or gaps** → logs by trace ID + **saturation** + **recent changes** → **mitigate first** (roll back), then fix.

### Quick self-check

In your traces, the Order Service's span is 3 seconds long, but its child spans (calls to Inventory, Pricing and the database) add up to only 200 ms. What could explain the missing 2.8 seconds, and how would you find out?

*(Answer: The time is spent **inside** Order Service without an instrumented call. Likely causes: **waiting for a thread or connection pool** (request queued before work starts, or waiting for a DB connection), **lock contention** (synchronized blocks, row locks), a long **GC pause** or **CPU throttling** (container CPU limits), a **sleep/backoff in retry logic**, or an **uninstrumented** call (a custom HTTP client or async code that lost the trace context). Find out with that service's **logs for the trace ID** (pool timeouts, retries), **saturation metrics** (pool pending, thread usage), **JVM metrics** (GC pauses), container **CPU throttling** metrics, a **profiler** (async-profiler, JFR), and by adding **manual spans** around suspicious sections.)*

## Concept 5: Deployment Strategies (Rolling, Blue-Green, Canary, Feature Flags)

### The idea in one line

Most outages are caused by **changes**, so how you release matters as much as what you release. **Rolling** updates replace instances a few at a time; **blue-green** runs a full new copy and **switches traffic** at once (instant rollback); **canary** sends a **small share** of traffic to the new version first and watches it; **feature flags** separate **deploying code** from **turning features on**. Database schema changes need their own pattern: **expand and contract**.

### Simple example: changing the menu at a restaurant chain

- **Rolling:** update the menu at **one branch at a time** until all have it. Cheap, but for a while, some branches have the old menu and some the new.
- **Blue-green:** open a **fully prepared new branch** next door with the new menu. When ready, **redirect all customers** there. If something's wrong, send them **back** to the old branch immediately.
- **Canary:** offer the new menu to **5% of customers** in one branch. If complaints stay low, expand to 25%, then everyone.
- **Feature flag:** print the new dish on the menu but **cover it with a sticker** until the chef is ready, then peel it off. Or put it back on if it goes wrong.

### The strategies

#### Rolling update

```
v1 v1 v1 v1 v1 v1   → v2 v1 v1 v1 v1 v1   → v2 v2 v2 v1 v1 v1   → v2 v2 v2 v2 v2 v2
                       (replace a few at a time, wait for readiness, continue)
```

| Pros | Cons |
|---|---|
| **No extra capacity** needed (or just a little) | **v1 and v2 run together** for a while, so they must be **compatible** (APIs, events, DB schema) |
| **Kubernetes default** (`maxSurge`, `maxUnavailable`) | Rollback is **another rolling update** (minutes) |
| Simple | A bad version reaches **many** users before you notice, unless combined with good health checks |

#### Blue-green

```
           ┌──→ BLUE  (v1, live)        Router / LB / DNS
Users ──→  │
           └ ─ → GREEN (v2, idle, fully deployed and tested)

Switch: router now points to GREEN. BLUE stays running for fast rollback.
```

| Pros | Cons |
|---|---|
| **Instant switch** and **instant rollback** (flip back) | **Double capacity** during the release |
| Test the new version in production infrastructure **before** users see it | **Database** is usually shared, so schema changes must still be compatible with both |
| No mixed versions serving users | Long-lived connections, sessions and in-flight work need care when switching |

#### Canary

```
Traffic:  v1 ███████████████████ 95%     v2 █ 5%
          watch error rate, latency, business metrics vs v1 for 10-30 min
          → 25% → 50% → 100%   (or automatic rollback if metrics get worse)
```

| Pros | Cons |
|---|---|
| **Limits blast radius**: problems hit only a small share of users | Needs **good metrics** and **traffic splitting** (mesh, gateway, or tools) |
| Tests with **real production traffic** | Mixed versions, so **compatibility** still matters |
| Can be **automated**: compare canary vs baseline and roll back on bad signals | Low-traffic services may need a long time to get a reliable signal |

**Tools:** **Argo Rollouts**, **Flagger** (Kubernetes progressive delivery), service mesh traffic splits (Istio, Day 12), AWS CodeDeploy, Spinnaker. They can analyse metrics automatically and roll back.

#### Feature flags (Day 12, recap)

| Pros | Cons |
|---|---|
| **Deploy dark**, release later, to chosen users or percentages | **Flag debt** if not cleaned up |
| **Instant** kill switch without redeploying | Both code paths must be tested |
| Release independent of deploy schedule | Flags don't help with **infrastructure** or **schema** changes on their own |

#### Comparing them

|   | Rolling | Blue-green | Canary | Feature flag |
|---|---|---|---|---|
| Extra capacity | Little | **2×** during release | Small | None |
| Mixed versions live | Yes | No (except during switch) | **Yes, deliberately** | Same code, different behaviour |
| Rollback speed | Minutes | **Seconds** | Seconds (shift traffic back) | **Seconds** |
| Blast radius of a bad release | Grows as rollout proceeds | **All users** at switch time | **Small** | Chosen group |
| Best for | Routine updates | Big releases needing fast rollback | **Risky changes** at scale | **Feature** releases, experiments |

**A strong combination:** **canary** for every deploy (automated analysis), **feature flags** for new features, and **expand-contract** for schema changes.

### Release safety practices

| Practice | Why |
|---|---|
| **Backward and forward compatibility** | During any rollout, old and new versions coexist: APIs, events, and the database must work for both |
| **Readiness probes and slow start** | New instances only receive traffic when ready (Day 13) |
| **Automated rollback** on SLO or canary analysis | Faster than humans |
| **Deploy markers** on dashboards | Link incidents to changes |
| **Small, frequent releases** | Smaller changes are easier to verify and roll back |
| **Avoid big releases before weekends or peak events** | Fewer people around to respond, more users affected |
| **Change freezes** around peak events | Black Friday, end of year |

### Practice: a zero-downtime release with a database schema change

**Scenario:** rename the column `orders.address` to `orders.shipping_address`, and add a new required field `orders.delivery_instructions`. The Order Service runs 20 pods with rolling deploys.

#### Why the naive approach breaks

```
Deploy v2 that uses shipping_address, and run:
  ALTER TABLE orders RENAME COLUMN address TO shipping_address;

During the rolling deploy, v1 pods still query "address" → errors.
If the migration runs first, ALL v1 pods break immediately.
If v2 has a bug and you roll back to v1, v1 can't find "address" any more.
```

#### The expand-and-contract (parallel change) pattern

| Phase | Database | Application | Safe to roll back? |
|---|---|---|---|
| **1. Expand** | **Add** the new column `shipping_address` (nullable). Add `delivery_instructions` **nullable** (or with a default) | No change yet (v1 ignores new columns) | Yes |
| **2. Dual write** |   | Deploy **v2**: writes **both** `address` and `shipping_address`, still **reads** `address` | Yes (v1 still works: `address` is up to date) |
| **3. Backfill** | Copy `address` → `shipping_address` for old rows **in small batches** (e.g. 5,000 rows at a time, throttled) |   | Yes |
| **4. Switch reads** |   | Deploy **v3**: **reads** `shipping_address`, still writes both | Yes (roll back to v2) |
| **5. Stop old writes** |   | Deploy **v4**: writes only `shipping_address` | Roll back to v3 only. Wait until v4 is stable |
| **6. Contract** | **Drop** `address` (after a waiting period and a backup). Make `delivery_instructions` **NOT NULL** once all rows have a value |   | Only after it's proven safe |

**Each step is small, compatible with the previous version, and independently deployable.** Several app versions can be combined into fewer releases using a **feature flag** to switch reads.

#### Doing the database part safely

| Concern | Practice |
|---|---|
| **Long locks** | Some `ALTER TABLE` operations **rewrite the table** or take heavy locks. In PostgreSQL, adding a nullable column (or one with a constant default, since v11) is fast; creating an index should use **`CREATE INDEX CONCURRENTLY`**; adding `NOT NULL` safely means adding a **CHECK constraint** **`NOT VALID`**, validating it, then setting NOT NULL. In MySQL, use **online DDL** or tools like **gh-ost** / **pt-online-schema-change** |
| **Lock timeouts** | `SET lock_timeout = '5s'` so a migration that can't get its lock fails fast instead of blocking all queries behind it |
| **Backfills** | Batches, throttled, resumable, off-peak if large. Monitor replication lag |
| **Migration tooling** | **Flyway** or **Liquibase**, versioned migrations in the repo, run as a separate step (not by 20 pods at startup at once) |
| **Events and APIs** | The same expand-contract idea: add new fields, keep old ones until consumers have moved (Day 9 schema evolution) |
| **Rollback plan** | Every phase must be reversible, except the final drop, which happens only after a delay and a backup |

#### The release plan, in short

```
Week 1:  migration V41 → add shipping_address (nullable), delivery_instructions (nullable)
         deploy v2 (dual write) via canary 5% → 100%
         backfill job in batches; verify counts match
Week 2:  deploy v3 (read new column, behind flag "read-shipping-address"), canary → 100%
         deploy v4 (stop writing old column)
Week 4:  migration V42 → drop address; make delivery_instructions NOT NULL (safely)
```

### Before/after: how an answer sounds

**Before**

> "We'll run the migration and deploy the new version."

The interviewer will ask, "What happens to the 20 old pods during the rolling deploy, and how do you roll back if the new version is broken?"

**After**

> "Old and new versions run together during any rollout, so the schema change is expand-and-contract. First we add the new column as nullable, which is fast and lock-safe, then deploy a version that writes both columns while reading the old one, backfill old rows in throttled batches, switch reads to the new column behind a flag, stop writing the old one, and only weeks later drop it, after a backup. Every step is backward compatible, so any deploy can be rolled back. Each deploy goes out as a canary at 5% with automatic rollback if errors or latency rise, migrations run once through Flyway with a lock timeout, and indexes are created concurrently."

### Remember this

- **Rolling:** a few at a time, mixed versions, cheap, slower rollback.
- **Blue-green:** full new copy, **instant switch and rollback**, double capacity, shared DB still needs compatibility.
- **Canary:** small share first, **compare metrics**, expand or **auto-rollback** (Argo Rollouts, Flagger, mesh).
- **Feature flags:** deploy dark, release separately, kill switch.
- During any rollout, **old and new run together**: APIs, events and DB must be **compatible both ways**.
- **Expand → dual write → backfill → switch reads → stop old writes → contract.** Every step reversible.
- Safe DDL: **lock timeouts,** **`CREATE INDEX CONCURRENTLY`, NOT VALID constraints, online schema tools**, migrations run **once** (Flyway/Liquibase).

### Quick self-check

A team adds a `NOT NULL` column `currency` (no default) to a 500-million-row `payments` table in the same release as the code that writes it. During the deploy, payments fail and the database is locked for minutes. What went wrong, and what's the safe plan?

*(Answer: Two problems. 1) Adding a **NOT NULL column without a default** to a huge table requires a **value for every existing row** (fails or forces a rewrite) and can take a **heavy lock**, blocking all payment queries. 2) **Old pods** still running during the rolling deploy **don't write** **`currency`**, so their inserts violate NOT NULL and fail. Safe plan (**expand-contract**): add `currency` as **nullable** (or with a constant default, which is fast in modern PostgreSQL), with a **lock timeout**; deploy code that **writes** it; **backfill** old rows in throttled batches; then add a **CHECK (currency IS NOT NULL) NOT VALID** constraint, **VALIDATE** it, and only then set NOT NULL. Roll out code via **canary**, and keep each step reversible.)*

## Concept 6: Kubernetes Basics (Pods, Deployments, Services, Autoscaling)

### The idea in one line

**Kubernetes** runs your containers across a cluster of machines and keeps them in the state you **declare** ("I want 6 copies of payments v1.8, each with 1 CPU and 2 GB, reachable as `payments`"). It restarts crashed containers, replaces failed machines' workloads, rolls out new versions, routes traffic to healthy copies, and **scales** them up and down with load.

### Simple example: a hotel manager

You tell a hotel manager: "**Always** keep **6 rooms ready** for my team, each with a desk and a kettle."

- If a room's heating breaks, the manager **moves** your colleague to another room (reschedules a pod).
- If a whole floor closes, the manager finds rooms on **other floors** (another node).
- When your team grows to 10, you change the instruction and the manager **prepares 4 more rooms** (scaling).
- Guests don't need room numbers: they ask reception for "**the Acme team**," and reception sends them to any of its rooms (a Service).

You describe **what you want**; the manager keeps making reality **match** it. That's Kubernetes' **declarative, self-healing** model.

### The core objects

| Object | What it is | Analogy |
|---|---|---|
| **Container** | Your app packaged with its dependencies (a Docker/OCI image) | The guest |
| **Pod** | The smallest unit Kubernetes runs: **one or more containers** sharing an IP and storage. Usually one app container (plus sidecars, Day 12) | A room |
| **Node** | A machine (VM) that runs pods. The **kubelet** on each node starts and watches them | A floor |
| **Deployment** | Declares **how many replicas** of a pod, which **image version**, and the **rolling update** strategy. Manages ReplicaSets | "Always keep 6 rooms ready" |
| **ReplicaSet** | Keeps the exact number of pod copies running (created by a Deployment) | The housekeeping rota |
| **Service** | A **stable name and virtual IP** that load-balances across the matching pods (Day 12) | Reception desk |
| **Ingress / Gateway API** | HTTP routing from outside the cluster to Services (hosts, paths, TLS) | The hotel's front entrance |
| **ConfigMap / Secret** | Configuration and secrets injected into pods (Day 12) | Room information pack |
| **Namespace** | A logical group within the cluster (per team or environment), with its own quotas and permissions | Separate wings |
| **StatefulSet** | Like a Deployment, but with **stable names and storage** per pod (`kafka-0`, `kafka-1`) | Permanent residents with their own furniture |
| **DaemonSet** | One pod **on every node** (log shippers, monitoring agents) | A security guard on every floor |
| **Job / CronJob** | Run-to-completion tasks, or scheduled ones (migrations, nightly reports) | A one-off cleaning crew |
| **PersistentVolume (Claim)** | Durable storage (block storage, Day 15) attached to pods | A storage locker |

#### The control plane

| Component | Job |
|---|---|
| **API server** | The front door: every change goes through it |
| **etcd** | Stores the cluster's desired and current state (**Raft**, Day 10) |
| **Scheduler** | Decides **which node** each new pod runs on (resources, affinity, spread) |
| **Controller manager** | Control loops: "desired 6 replicas, actual 5 → create 1" |

**Managed Kubernetes** (EKS, GKE, AKS) runs the control plane for you.

### A Deployment and a Service

```
apiVersion: apps/v1
kind: Deployment
metadata: { name: payments }
spec:
  replicas: 6
  strategy:
    rollingUpdate: { maxSurge: 25%, maxUnavailable: 0 }   # never drop below 6 ready
  selector: { matchLabels: { app: payments } }
  template:
    metadata: { labels: { app: payments, version: "1.8.0" } }
    spec:
      containers:
        - name: app
          image: registry.example.com/payments:1.8.0
          ports: [ { containerPort: 8080 } ]
          resources:
            requests: { cpu: "500m", memory: "1Gi" }   # used for scheduling
            limits:   { memory: "1536Mi" }             # hard cap; OOM-killed above it
          readinessProbe: { httpGet: { path: /actuator/health/readiness, port: 8080 } }
          livenessProbe:  { httpGet: { path: /actuator/health/liveness,  port: 8080 } }
---
apiVersion: v1
kind: Service
metadata: { name: payments }
spec:
  selector: { app: payments }
  ports: [ { port: 80, targetPort: 8080 } ]
```

#### Requests and limits

| Setting | Meaning | Get it wrong |
|---|---|---|
| **CPU request** | Guaranteed share, used by the scheduler to place pods | Too low: pods packed onto busy nodes, slow. Too high: wasted capacity |
| **CPU limit** | Hard cap: the container is **throttled** above it | Can cause **latency spikes** (throttling). Many teams set requests but **no CPU limit** |
| **Memory request** | Used for scheduling |   |
| **Memory limit** | Hard cap: the container is **OOM-killed** above it | For Java, set the heap from the container size (`-XX:MaxRAMPercentage=75`) so the JVM stays under the limit |

### Spreading for availability

| Feature | Purpose |
|---|---|
| **Topology spread constraints / anti-affinity** | Spread replicas across **nodes and availability zones**, so one failure doesn't take them all |
| **PodDisruptionBudget (PDB)** | "Keep at least 4 of 6 running" during **voluntary** disruptions (node upgrades, drains) |
| **Multiple node pools** | Separate machine types (general, memory-heavy, GPU) |
| **Priority classes** | Critical pods can preempt less important ones when resources are short |

### Autoscaling

| Autoscaler | Scales | Based on |
|---|---|---|
| **Horizontal Pod Autoscaler (HPA)** | **Number of pods** | CPU, memory, or **custom metrics** (requests per second, queue length, consumer lag) |
| **Vertical Pod Autoscaler (VPA)** | **CPU/memory requests** of pods | Observed usage. Often used in "recommendation" mode |
| **Cluster Autoscaler / Karpenter** | **Number of nodes** | Pods that can't be scheduled (add nodes), idle nodes (remove) |
| **KEDA** | Pods, including **to zero** | **Event sources**: Kafka lag, SQS queue length, cron, Prometheus queries |

```
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: payments }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: payments }
  minReplicas: 6
  maxReplicas: 30
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 60 } }
```

| Autoscaling tip | Why |
|---|---|
| **Scale on the real bottleneck** | For a Kafka consumer, **lag** (KEDA) beats CPU. For an API, **requests per pod** often beats CPU |
| **Keep a sensible minimum** | Enough for zone failure and sudden spikes. Scaling takes time (pod start + JVM warm-up + maybe a new node) |
| **Pre-scale for known peaks** | Black Friday, a marketing email at 9 a.m. |
| **Don't scale beyond what dependencies can handle** | 100 pods × 20 DB connections = 2,000 connections. The database is the limit |
| **Stabilisation windows** | Avoid flapping up and down |

### How Kubernetes helps with the patterns you know

| Pattern (earlier days) | Kubernetes feature |
|---|---|
| Service discovery (Day 12) | Services + cluster DNS |
| Health checks (Day 13) | **Liveness, readiness, startup probes** |
| Rolling deploys (Concept 5) | Deployment rolling updates. Canary/blue-green with **Argo Rollouts** or a mesh |
| Config and secrets (Day 12) | ConfigMaps, Secrets (plus external secret managers) |
| Graceful shutdown (Day 13) | SIGTERM, `terminationGracePeriodSeconds`, preStop hooks |
| Bulkheads (Day 13) | Resource requests/limits, namespaces with quotas, separate node pools |
| Redundancy (Day 13) | Replicas spread across zones, PDBs |

### When Kubernetes is overkill

| Situation | Simpler option |
|---|---|
| A handful of services, small team | **Managed platforms**: AWS ECS/Fargate, Google Cloud Run, Azure Container Apps, Heroku-style PaaS |
| Spiky, event-driven, short tasks | **Serverless functions** (AWS Lambda) |
| No one to run and upgrade the platform | A managed service, or a managed Kubernetes with a platform team |

### Before/after: how an answer sounds

**Before**

> "We'll deploy it on Kubernetes so it scales."

The interviewer will ask, "Scales on what? And what happens when a node or a zone dies?"

**After**

> "Payments runs as a Kubernetes Deployment with 6 replicas spread across three zones by topology spread constraints, a PodDisruptionBudget keeping at least 4 up during node upgrades, and a Service giving it a stable name. Pods request half a CPU and 1 GB, with a memory limit sized for the JVM via MaxRAMPercentage and no CPU limit to avoid throttling. Readiness, liveness and startup probes come from Actuator. The HPA scales between 6 and 30 replicas on CPU and requests per pod, capped by what the database's connection limit allows, and Karpenter adds nodes when pods can't be scheduled. The ledger consumer scales on Kafka lag with KEDA."

### Remember this

- Kubernetes is **declarative and self-healing**: you state the desired state, control loops make it so.
- **Pod** (containers together) → **Deployment** (replicas, versions, rolling updates) → **Service** (stable name, load balancing) → **Ingress/Gateway** (outside traffic).
- Also: **ConfigMap/Secret, Namespace, StatefulSet, DaemonSet, Job/CronJob, PersistentVolume**.
- Set **requests** (scheduling) and **memory limits** carefully. Watch **CPU throttling**. Size the **JVM heap** to the container.
- Spread across **zones**, use **PDBs**.
- **HPA** (pods), **VPA** (sizes), **Cluster Autoscaler/Karpenter** (nodes), **KEDA** (events, scale to zero). Scale on the **real bottleneck**, respect **dependency limits**.
- For small setups, consider **ECS/Fargate, Cloud Run, or serverless**.

### Quick self-check

A Java service on Kubernetes is regularly restarted with "OOMKilled," even though the team set the heap to `-Xmx2g` to "match" the container's 2 GB memory limit. What's happening, and how would you fix it?

*(Answer: The **container limit** covers the **whole JVM process**, not just the heap: **metaspace, thread stacks, direct/NIO buffers, code cache, GC structures** and native libraries all add to it. With `-Xmx2g` and a 2 GB limit, the heap alone can fill the limit, so total usage goes **over** and the kernel **OOM-kills** the container. Fix: size the heap **relative to the container**, for example `-XX:MaxRAMPercentage=70` to 75 (leaving room for non-heap memory), or raise the memory limit (for example 2.5 to 3 GB for a 2 GB heap). Monitor **container memory** (not just heap) and set requests close to real usage.)*

## Concept 7: Multi-Region Design (Active-Active vs Active-Passive, RPO and RTO)

### The idea in one line

Day 13 introduced redundancy and failover. Today goes further into **how a system actually runs in several regions**: how users are **routed** to a region, how **data** is placed and replicated, how to choose between **active-passive and active-active** using **RPO and RTO**, and how to **evacuate** a region safely. The hard part is always **data**, not stateless services.

### Simple example: a bank with branches in several cities

- **Active-passive:** the bank has a **head office** in London that handles every account, and a **backup office** in Manchester with copies of the records, ready to take over if London goes down. Customers everywhere talk to London.
- **Active-active:** offices in London, New York and Singapore **all serve customers**, each handling **its own region's** customers. If one closes, the others take its customers. But an account can't be updated in **two cities at once** without careful rules, or the balances disagree.

### Why go multi-region?

| Reason | Detail |
|---|---|
| **Survive a region outage** | Rare, but cloud regions do have major incidents |
| **Lower latency for global users** | Serving Sydney users from Sydney saves ~150 to 250 ms per round trip vs Europe |
| **Data residency laws** | EU personal data may need to stay in the EU (GDPR and local laws), similarly in other countries |
| **Scale** | Spread load across regions |

| Costs | Detail |
|---|---|
| **Money** | More infrastructure, cross-region data transfer charges |
| **Complexity** | Replication, routing, conflict handling, testing failover |
| **Consistency** | Cross-region writes add **latency** (often 50 to 150+ ms per round trip) or **conflicts** |

**Start with multi-AZ in one region** (Day 13). Go multi-region when the **business** needs it: an RTO/RPO a single region can't meet, global latency, or residency rules.

### RPO and RTO drive the design (recap and deeper)

|   | RPO (Recovery Point Objective) | RTO (Recovery Time Objective) |
|---|---|---|
| Question | How much **data** can we lose? | How long can we be **down**? |
| Decided by | **Replication** type and frequency | **Standby readiness** and **failover automation** |

| Pattern | Typical RPO | Typical RTO | Cost |
|---|---|---|---|
| Backup and restore in another region | Hours (since last backup) | Hours to a day | $ |
| Pilot light (data replicated, little compute) | Seconds to minutes | Tens of minutes to an hour | $$ |
| Warm standby (scaled-down full stack) | Seconds to minutes | Minutes | $$$ |
| Hot standby / active-passive | Seconds (async) or zero (sync) | Minutes | $$$$ |
| **Active-active** | Near zero (depends on data design) | **Near zero** (stop routing to the failed region) | $$$$$ |

**Ask the business per service**, not one answer for everything: checkout may need minutes, the analytics dashboard can wait a day.

### Routing users to regions

| Method | How it works | Notes |
|---|---|---|
| **Geo / latency-based DNS** (Route 53, Cloud DNS, Azure Traffic Manager) | DNS answers with the nearest healthy region | Simple. **DNS caching** slows failover (keep TTLs low, ~30 to 60 s) |
| **Anycast global load balancer** (Google Cloud LB, AWS Global Accelerator, Cloudflare) | One IP address announced from many places; traffic enters the nearest edge and is routed to a healthy region | **Fast failover** (no DNS caching), DDoS protection |
| **Home region per user** | User's account is assigned to a region. Edge routes requests there based on a token or cookie | Needed for **data residency** and for avoiding write conflicts |
| **CDN** | Static content and cacheable APIs served from edges worldwide | Reduces what must come from the origin region |

### Placing data across regions

| Data pattern | How it works | Good for | Watch out |
|---|---|---|---|
| **Single primary region, replicas elsewhere** | All **writes** go to one region. Other regions **read** from async replicas | Read-heavy global apps. Active-passive for writes | Remote users' writes pay **cross-region latency**. Replica lag |
| **Home region / partitioned by user** | Each user's (or tenant's) data **lives in one region**, which takes all their writes | **Active-active** without conflicts, **data residency** | Moving users between regions, global features (search across all users) |
| **Globally consistent database** | **Consensus** across regions: Spanner, CockroachDB, YugabyteDB, Aurora DSQL-style designs | Strong consistency everywhere (balances, inventory) | **Write latency** includes cross-region round trips |
| **Multi-leader / multi-master** | Every region accepts writes and **replicates** to others, resolving conflicts (last-writer-wins, CRDTs, custom merge) | Data that tolerates conflicts: carts, preferences, counters, presence | **Conflicts** and lost updates if used for money or stock |
| **Global tables with eventual consistency** | DynamoDB Global Tables, Cosmos DB multi-region writes, Cassandra multi-DC | High availability and low latency everywhere | Last-writer-wins by default. Design keys to avoid conflicts |
| **Reference data everywhere** | Product catalogue, config, prices replicated to all regions | Read-mostly data | Small staleness acceptable |

**Rule for money and stock:** **one writer per item** (home region, or a consensus database). Never "write anywhere, last writer wins."

### Active-active in practice: a checklist

| Topic | What to decide |
|---|---|
| **Stateless services** | Deployed identically in every region, from the **same pipeline** |
| **Capacity** | Each region can absorb the others' traffic: with 2 regions, run each at **≤ 50%**; with 3, at **≤ ~66%** |
| **Data ownership** | Which data is regional (home region), which is global (consensus), which is replicated read-only |
| **Async messaging** | Kafka per region; replicate topics where needed (MirrorMaker 2, Confluent Cluster Linking). Consumers must handle duplicates (Day 11) |
| **Caches** | Per region. Invalidation events must reach every region |
| **IDs** | Globally unique IDs (UUIDv7, Snowflake-style with a region bit) so regions never collide |
| **Time** | No reliance on clocks across regions for ordering (Day 10) |
| **Testing** | Regular **region evacuation** drills |

### Region evacuation (failover) runbook

```
1. DETECT     Region health: SLO burn, synthetic checks failing from outside, cloud status
2. DECIDE     Automatic for stateless traffic; HUMAN approval for data promotion
3. STOP WRITES Fence the failing region (stop its writers, revoke its leases) - Day 10
4. PROMOTE    Promote replicas / move home regions of affected users
5. ROUTE      Shift traffic: global LB / DNS weights to 0 for the failed region
6. SCALE      Surviving regions scale out (pre-provisioned headroom + autoscaling)
7. VERIFY     SLOs, error budgets, data checks (missing writes within RPO?)
8. RECOVER    Re-sync the failed region, then fail back deliberately and gradually
```

**Practise it.** Many companies run **planned region evacuations** regularly (Netflix famously drills shifting traffic between regions).

### Before/after: how an answer sounds

**Before**

> "We'll deploy to three regions for availability."

The interviewer will ask, "Where do writes go? What happens to a customer's order if their region fails mid-checkout?"

**After**

> "Stateless services run in three regions behind an anycast global load balancer, each region sized to run at about two-thirds capacity so two can absorb the third. Each customer has a home region that owns their orders and payments, which avoids write conflicts and keeps EU data in the EU; the catalogue is replicated read-only everywhere, and carts use a multi-region table where last-writer-wins is acceptable. Checkout has an RTO of 15 minutes and an RPO under a minute: if a region fails, we fence it, promote its async replica in the paired region, move those customers' home region, and shift traffic. In-flight checkouts are completed by the Saga's reconciliation using idempotency keys. We rehearse region evacuation every quarter."

### Remember this

- Go multi-region for **region outages, global latency, data residency, scale**, when the business needs it. Start **multi-AZ**.
- **RPO** (data loss) is set by **replication**; **RTO** (downtime) by **standby readiness and automation**. Decide **per service**.
- Route with **geo/latency DNS** (low TTLs) or **anycast global load balancers**; use **home regions** for residency and conflict-free writes.
- Data patterns: **single primary + read replicas**, **home region per user**, **consensus databases**, **multi-leader with conflict resolution**, **replicated reference data**.
- **Money and stock: one writer per item.**
- Active-active needs **headroom**, **regional data ownership**, **unique IDs**, replicated messaging, and **regular evacuation drills**.

### Quick self-check

A social app runs active-active in the US and EU, with a multi-leader database using last-writer-wins. Users report that sometimes their profile edits "disappear," and occasionally a user's follower count goes down for no reason. Why, and how would you fix it?

*(Answer: With **multi-leader + last-writer-wins**, concurrent edits to the same record in **two regions** conflict, and the "losing" write is **silently discarded**, so edits disappear; clock skew makes it worse (Day 10). Follower counts stored as a single number suffer the same: two regions increment from the same old value, and one increment is lost. Fixes: give each user a **home region** that owns writes to their profile (route their writes there), so there's **one writer**; store counts as **CRDT counters** or as **per-region counters summed** on read (or count follow records instead of updating a number); use **field-level merges** for profiles if needed, rather than whole-record last-writer-wins.)*

## Concept 8: Disaster Recovery and Backups

### The idea in one line

**Replication protects you from hardware and region failures, but not from mistakes**: a bad migration, an accidental `DELETE`, a bug that corrupts data, or ransomware is **replicated instantly** to every copy. **Backups** are independent, **point-in-time** copies you can go **back** to. Disaster recovery (DR) is the **plan, tooling and practice** for restoring service and data within your **RTO and RPO**, and a backup only counts once you've **tested restoring it**.

### Simple example: photos on your phone

Your phone **syncs photos** to the cloud automatically. That's **replication**: lose the phone, and the photos are still there.

But if you **accidentally delete** an album, the sync **deletes it from the cloud too**, within seconds. Replication faithfully copied your mistake.

What saves you is a **separate backup**: an external drive you copy to every week, or the cloud's "**recently deleted**" folder that keeps things for 30 days. And you only find out whether that backup works when you **try to restore** from it.

### Replication vs backups

|   | Replication (Days 5, 13) | Backups |
|---|---|---|
| Protects against | Hardware failure, zone or region outage | **Human error, bugs, corruption, ransomware, malicious deletion**, plus disasters |
| Copies mistakes? | **Yes, immediately** | **No**: you can go back to before the mistake |
| Recovery | Fast failover (minutes) | Restore (minutes to hours, depending on size) |
| Point in time | Only "now" | **Any saved point** (or continuous with PITR) |

**You need both.**

### Kinds of disasters to plan for

| Disaster | Example | Main defence |
|---|---|---|
| **Hardware / zone failure** | A disk or a data centre fails | Multi-AZ replication (Day 13) |
| **Region failure** | Major cloud region outage | Multi-region (Concept 7) |
| **Human error** | `DELETE FROM orders` without a `WHERE`, dropped table, wrong migration | **Point-in-time recovery**, delayed replicas |
| **Application bug** | A release corrupts records for 6 hours before anyone notices | **PITR to before the bug**, event logs to replay |
| **Ransomware / malicious insider** | Attacker encrypts or deletes data **and backups** | **Immutable, isolated backups** in a separate account |
| **Provider or account problem** | Cloud account compromised or locked | Backups in a **separate account** (or provider) |

### Backup types and techniques

| Technique | How it works | Notes |
|---|---|---|
| **Full backup** | A complete copy | Simple restore, large and slow |
| **Incremental** | Only changes since the **last backup** | Small and fast, restore needs the chain |
| **Differential** | Changes since the **last full** backup | Middle ground |
| **Snapshots** | Block-level copy of a volume or database (EBS, RDS snapshots) | Fast, incremental under the hood |
| **Point-in-time recovery (PITR)** | Base backup + **continuous WAL/binlog archiving** (Day 15) | Restore to **any second** within the retention window. RDS, Aurora, Cloud SQL, pgBackRest, WAL-G |
| **Logical backups** | `pg_dump`, `mysqldump`: SQL or data export | Portable, good for single tables or migrations. Slow for huge databases |
| **Delayed replica** | A replica that applies changes **1 hour late** | Lets you grab data from just before a mistake quickly |
| **Object storage versioning** | Keep old versions of S3 objects (Day 15) | Undo overwrites and deletes |
| **Event log / Kafka retention** | Rebuild derived data by replaying events (Days 9, 16) | Great for search indexes and read models; not a backup of the source of truth by itself |

#### The 3-2-1 rule (and its modern extension)

| Rule | Meaning |
|---|---|
| **3** copies of data | The original + 2 backups |
| **2** different media / storage types | E.g. database snapshots + object storage |
| **1** copy **off-site** | Another region (and ideally another account) |
| **+1 immutable** (often written **3-2-1-1-0**) | At least one copy that **can't be changed or deleted** (S3 Object Lock, backup vault lock) |
| **+0 errors** | Restores are **tested** and verified |

#### Protecting the backups themselves

| Practice | Why |
|---|---|
| **Separate account / project** for backups, with restricted access | A compromised production account can't delete them |
| **Immutability** (Object Lock, AWS Backup Vault Lock, retention locks) | Ransomware and insiders can't encrypt or delete them |
| **Encryption** with carefully managed keys | Backups contain all your sensitive data. Losing the **key** means losing the backup |
| **Retention policy** | E.g. daily for 35 days, monthly for 1 year, yearly for 7 (finance). Also **delete** what you must not keep (privacy laws) |
| **Monitoring** | Alert when a backup **fails** or is **missing** |

### Testing restores

> A backup that has never been restored is a hope, not a backup.

| Practice | Detail |
|---|---|
| **Automated restore tests** | Regularly restore the latest backup into an isolated environment and run checks (row counts, checksums, app smoke tests) |
| **Measure real restore time** | Restoring 5 TB may take many hours, so it may **break the RTO** even if the backup is fine |
| **Table-level and point-in-time drills** | "Restore the `orders` table as of 14:32 yesterday" |
| **Full DR exercises / game days** | Fail over a region, restore a service from backups, follow the runbook, time it |
| **Runbooks** | Step-by-step, kept up to date, usable by someone who didn't write them, stored **outside** the systems they describe |

### DR beyond the database

| Component | How to recover it |
|---|---|
| **Infrastructure** | **Infrastructure as code** (Terraform, CloudFormation, Pulumi): rebuild environments from the repository |
| **Application deployments** | **GitOps** (Argo CD, Flux): cluster state from Git |
| **Container images and artifacts** | Replicated registries in another region |
| **Secrets and keys** | Secrets manager with cross-region replication. KMS keys available where restores happen |
| **Configuration and feature flags** | Versioned, backed up |
| **DNS and certificates** | Documented, automated, with access for the on-call team |
| **Third-party dependencies** | Contacts, status pages, alternatives (second payment provider, Day 14) |
| **People and process** | On-call rota, escalation contacts, communication templates, a status page |

### A worked example: an accidental delete

**14:32** A bad migration deletes 2 million rows from `orders` in production. It's replicated to all replicas immediately.

| Step | Action |
|---|---|
| 1. **Stop the damage** | Halt the migration, put the app in read-only or maintenance mode for orders if needed |
| 2. **Decide the recovery point** | Just before 14:32 (from the migration log) |
| 3. **Restore** | **PITR** to 14:31:59 into a **new** database instance (don't overwrite production) |
| 4. **Repair** | Copy the deleted rows back from the restored copy into production, or switch to the restored DB and **replay** the legitimate writes made after 14:32 (from logs, events, or the outbox) |
| 5. **Rebuild derived data** | Reindex search, refresh caches and read models from events |
| 6. **Verify** | Counts, reconciliation, spot checks with the business |
| 7. **Postmortem** | Why could a migration delete rows unchecked? Add review, dry runs, `lock_timeout` and row-count guards, and test migrations on a copy of production data |

### Before/after: how an answer sounds

**Before**

> "We don't need backups: the database is replicated across three zones."

The interviewer will ask, "What happens when someone runs a bad DELETE?"

**After**

> "Replication covers hardware and zone failures, but it copies mistakes instantly, so we also have backups. The orders database has continuous WAL archiving for point-in-time recovery over 35 days, plus daily snapshots copied to a separate backup account in another region with vault lock, so ransomware or a compromised production account can't delete them. Monthly snapshots are kept for a year and yearly ones for seven years for finance. Every week an automated job restores the latest backup into an isolated environment and checks it, and we know a full restore takes about three hours, which fits our four-hour RTO for a data-corruption scenario. Infrastructure is in Terraform and deployments in Git, so a region can be rebuilt from code."

### Remember this

- **Replication ≠ backup.** Replication copies **mistakes**; backups let you **go back**.
- Disasters: **hardware, region, human error, bugs, ransomware, account compromise**.
- Techniques: full/incremental, **snapshots**, **PITR** (WAL archiving), logical dumps, **delayed replicas**, object versioning, event replay.
- **3-2-1-1-0:** 3 copies, 2 media, 1 off-site, **1 immutable**, **0** untested restores.
- Protect backups: **separate account, immutability, encryption, retention, monitoring**.
- **Test restores regularly** and **measure restore time** against the RTO.
- DR covers **infrastructure as code, GitOps, images, secrets, DNS, third parties, people and runbooks**.

### Quick self-check

A company takes nightly database snapshots, stored in the same cloud account as production. They've never restored one. Ransomware gets into the account and encrypts the database. What's likely to go wrong, and what should they have had?

*(Answer: Backups in the **same account** are reachable by the attacker, who can **delete or encrypt** them too. Even if they survive, the company has **never tested a restore**, so it may fail, take far longer than expected, or depend on encryption keys or runbooks that are gone. And nightly snapshots mean up to **24 hours of lost data** (RPO). They should have had: **PITR** (continuous WAL archiving) for a small RPO; backups copied to a **separate, locked-down account** (and region) with **immutability** (Object Lock / Vault Lock); **encryption keys** managed so they're available for restore but not for the attacker; and **regular, automated restore tests** with measured restore time, plus a DR runbook stored outside the affected systems.)*

## Day 17 Wrap-up

### Day 17 is complete

You've covered all 8 concepts:

1. The three pillars (metrics, logs, traces, and how they connect, OpenTelemetry)
2. The golden signals (latency percentiles, traffic, errors, saturation, RED and USE, business metrics)
3. SLOs and error budgets (SLI, SLO, SLA, burn-rate alerts, budget policies, payment service monitoring)
4. Distributed tracing (trace context, spans, sampling, finding the root cause across five services)
5. Deployment strategies (rolling, blue-green, canary, flags, expand-and-contract schema changes)
6. Kubernetes basics (pods, deployments, services, requests and limits, spreading, autoscaling)
7. Multi-region design (routing, data placement, home regions, active-active checklist, evacuation)
8. Disaster recovery and backups (replication vs backups, PITR, 3-2-1-1-0, immutable backups, restore tests)

### Practice for the rest of today (about 45 minutes)

- **Design the monitoring for a payment service.** Without looking at Concept 3, write:
    - Two or three **SLIs and SLOs** (and why a card decline counts as "good")
    - The **metrics**: golden signals, business, provider, correctness, saturation
    - The **alerts**: which page, which create tickets, and the burn-rate windows
    - The **dashboards**, and who each one is for
- **Plan a zero-downtime release with a database schema change.** Pick a rename or a new required column, and write:
    - Each **expand-and-contract** step, with the app version at each step
    - How you keep **old and new pods** working during rolling or canary deploys
    - How you avoid **long locks** and run **backfills** safely
    - Where rollback is possible, and where it isn't
- **Explain, in under two minutes, how you'd find the root cause of a slow request spread across five services.** Say it out loud: metrics → traces → longest span or gap → logs and saturation → recent changes → mitigate, then fix.
- Write your one-page notes, one line per concept.

### You're done with Day 17 when

You can explain how you'd find the root cause of a slow request spread across five services.
