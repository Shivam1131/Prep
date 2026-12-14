# Java Interview Answers

**Category 27: Observability, Performance & Production Troubleshooting (40 Questions)**

# Questions

This set has **40 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic questions

**Q1.** What is observability, and how do logs, metrics, and distributed traces complement one another?

**Q2.** What role does Spring Boot Actuator play in monitoring a production application?

**Q3.** How do Micrometer, Actuator, Prometheus, and Grafana work together?

**Q4.** What is centralized logging, and why is it useful in a microservices system?

**Q5.** What is distributed tracing, and how does it help follow a request across services?

**Q6.** What are correlation IDs, and how would you include them in application logs?

**Q7.** What do p95 and p99 latency mean, and why can average response time hide performance problems?

**Q8.** How do service-level indicators, objectives, and agreements relate to monitoring an API?

**Q9.** Which application, JVM, database, and dependency metrics would you monitor for a backend service?

**Q10.** How do thread dumps and heap dumps differ, and when would you collect each?

## Intermediate questions

**Q11.** How would you configure Prometheus to collect Spring Boot metrics and build useful Grafana dashboards?

**Q12.** How would you instrument a business operation with custom Micrometer metrics?

**Q13.** How would you secure Actuator endpoints while making the required monitoring data available?

**Q14.** What roles do the ELK stack and Grafana play in an observability setup?

**Q15.** How would you propagate tracing context across HTTP calls, asynchronous tasks, and message consumers?

**Q16.** Logs exist in every service, but you cannot follow one request end to end. What would you change?

**Q17.** Application logs are missing in production. How would you investigate logging configuration, output destinations, and collection failures?

**Q18.** How would you choose alerts that detect user impact without generating excessive noise?

**Q19.** How would you identify whether a slow request spends time in application code, database access, queues, or downstream calls?

**Q20.** How would you investigate high CPU usage and identify the responsible Java threads or code paths?

**Q21.** How would you use thread dumps to distinguish deadlock, lock contention, and threads waiting on external resources?

**Q22.** How would you investigate suspected memory growth using heap dumps, garbage collection data, and allocation evidence?

**Q23.** How can excessive logging reduce application performance, and how would you measure and reduce its impact?

**Q24.** How would you investigate database connection pool exhaustion and distinguish leaked connections from slow queries or insufficient capacity?

**Q25.** How would you verify that a performance improvement works under representative traffic without merely moving the bottleneck elsewhere?

## Advanced and scenario-based questions

**Q26.** An API takes 300 milliseconds locally but eight seconds in production. How would you narrow down the cause?

**Q27.** p99 latency suddenly doubles while CPU usage remains normal. What would you investigate first?

**Q28.** An API slows down every 15 minutes. How would you correlate the spikes with scheduled activity, resource contention, or dependency behavior?

**Q29.** HTTP 200 responses remain normal, but business operations are not completing. What additional signals would reveal the failure?

**Q30.** A production defect disappears when extra logging is enabled. What could explain this, and how would you investigate?

**Q31.** Distributed traces disappear precisely during incidents. How would you investigate sampling, exporter failures, buffering, and telemetry pipeline capacity?

**Q32.** A production issue occurs only under heavy traffic and cannot be reproduced locally. How would you capture evidence and build a representative reproduction?

**Q33.** A service accumulates thousands of threads while CPU remains low and response times worsen. What hypotheses would you test?

**Q34.** A thread dump shows hundreds of BLOCKED threads. What can you conclude, and what further evidence is needed?

**Q35.** Database CPU is low, but queries are slow. How would you distinguish lock waits, I/O delays, network overhead, and connection acquisition delays?

**Q36.** The same SQL is fast when executed manually but slow through Hibernate. What differences would you investigate?

**Q37.** Database connections increase even though traffic remains stable. Which application behaviors or configuration changes would you examine?

**Q38.** Identical application code works in one region but fails intermittently in another. How would you compare the environments and dependencies?

**Q39.** Users report failures, but application logs contain no exceptions. How would you investigate using metrics, traces, infrastructure signals, and business outcomes?

**Q40.** How would you handle a production incident from initial triage and mitigation through root-cause analysis, verification, and prevention of recurrence?

---

# Part 1: Basic Questions

Versions used in this file: **Java 21/25**, **Spring Boot 3.5 / 4.0** with **Actuator**, **Micrometer** (metrics and **Micrometer Tracing** / **OpenTelemetry**), **Prometheus 3**, **Grafana** (with Loki for logs and Tempo for traces), the **Elastic (ELK) stack** or OpenSearch, **HikariCP**, and JDK tools (`jcmd`, **Java Flight Recorder**, async-profiler). Running example: a `payments-service` calling `accounts-service` and a card network, using PostgreSQL and Kafka.

## Q1. What is observability, and how do logs, metrics, and distributed traces complement one another?

### Meaning

**Observability** is the ability to understand **what is happening inside a system from the data it emits**, including problems you didn't predict. Monitoring tells you **that** something is wrong (known questions); observability helps you find **why** (new questions), without deploying new code.

### The three main signals

| Signal | What it is | Strength | Weakness | Example |
|---|---|---|---|---|
| **Metrics** | Numeric time series, aggregated (counters, gauges, histograms) | Cheap, fast to query, great for dashboards and alerts, trends | Little context about individual requests; cardinality limits | `http_server_requests_seconds` p99 = 1.8 s for `POST /payments` |
| **Logs** | Timestamped records of events with details | Rich detail, exact error messages, business context | Expensive at volume; hard to aggregate; scattered across services | `ERROR payment declined: card network timeout, paymentId=P-9` |
| **Traces** | The path of one request through services as a tree of **spans** with timings | Shows where time goes and which service failed | Usually sampled; needs instrumentation and propagation | Span `card-network.authorize` took 1.6 s of the 1.8 s request |

Also useful: **profiles** (CPU/allocation profiling in production) and **events** (deployments, config changes).

### How they work together during an incident

```text
1 Metric alert: p99 latency of POST /payments > 1.5 s for 5 min      (something is wrong)
2 Dashboard: only POST /payments, started 10:02, all pods              (scope)
3 Exemplar on the latency graph -> trace 4bf92f...                      (an example request)
4 Trace: 1.6 s spent in card-network.authorize span                     (where)
5 Logs filtered by traceId: "connection pool to card network exhausted" (why)
6 Deployment marker at 10:00: pool size changed in config              (cause)
```

The key is **correlation**: the same `traceId` in logs and traces, shared labels (`service`, `env`, `version`) across signals, and exemplars linking metrics to traces.

## Q2. What role does Spring Boot Actuator play in monitoring a production application?

### Meaning

**Spring Boot Actuator** adds production-ready **endpoints and instrumentation** to an application: health, metrics, info, and operational controls, exposed over HTTP (or JMX).

### Main endpoints

| Endpoint | Purpose |
|---|---|
| `/actuator/health` (+ `/liveness`, `/readiness` groups) | Health of the app and its dependencies; Kubernetes probes |
| `/actuator/metrics` | Browse Micrometer metrics |
| `/actuator/prometheus` | Metrics in Prometheus format for scraping |
| `/actuator/info` | Build info (version, git commit), custom info |
| `/actuator/loggers` | View and **change log levels at runtime** |
| `/actuator/env`, `/configprops` | Effective configuration (values sanitised) |
| `/actuator/threaddump`, `/heapdump` | Diagnostics (sensitive: restrict) |
| `/actuator/httpexchanges`, `/mappings`, `/beans`, `/conditions` | Debugging request mappings and auto-configuration |
| `/actuator/scheduledtasks`, `/caches` | Scheduled jobs, cache managers |

### What it instruments automatically (via Micrometer)

HTTP server and client requests, JVM (memory, GC, threads, class loading), process CPU, HikariCP connection pools, Tomcat/Jetty threads, Kafka clients, cache hit/miss, Spring Data repository calls, `@Scheduled` tasks, and observations that create **traces** when tracing is enabled.

### Example configuration

```yaml
management:
  server:
    port: 8081                      # separate port, not exposed publicly
  endpoints:
    web:
      exposure:
        include: health, info, prometheus, loggers
  endpoint:
    health:
      probes:
        enabled: true
      show-details: when-authorized
  info:
    git:
      mode: simple
  metrics:
    tags:
      application: payments-service
```

Actuator is the **data source**; Prometheus, Grafana, log and tracing backends store and visualise the data (Q3).

## Q3. How do Micrometer, Actuator, Prometheus, and Grafana work together?

```text
Application code / libraries
   --> Micrometer (vendor-neutral metrics API: Counter, Timer, Gauge, DistributionSummary)
   --> Actuator exposes /actuator/prometheus (Prometheus registry formats the metrics)
   <-- Prometheus scrapes it every 15-30 s, stores time series, evaluates alert rules
   --> Alertmanager routes alerts (PagerDuty, Slack)
   <-- Grafana queries Prometheus (PromQL) for dashboards
```

| Component | Role |
|---|---|
| **Micrometer** | Like SLF4J for metrics: the application records measurements through one API; a registry exports them to a backend (Prometheus, Datadog, CloudWatch, OTLP) |
| **Actuator** | Auto-configures Micrometer, instruments Spring components, and exposes the scrape endpoint |
| **Prometheus** | Pull-based time-series database: discovers targets (Kubernetes service discovery), scrapes, stores, runs PromQL queries and alert rules |
| **Grafana** | Visualisation: dashboards, panels, variables, alerting; also shows logs (Loki) and traces (Tempo) in the same UI |

### Example

```xml
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

```text
# a few lines from /actuator/prometheus
http_server_requests_seconds_count{method="POST",uri="/payments",status="201",...} 15872
http_server_requests_seconds_bucket{method="POST",uri="/payments",le="0.5",...} 15201
hikaricp_connections_pending{pool="HikariPool-1",...} 0
jvm_gc_pause_seconds_sum{action="end of minor GC",...} 3.21
```

Grafana panel query for p99 latency:

```text
histogram_quantile(0.99,
  sum by (le, uri) (
    rate(http_server_requests_seconds_bucket{application="payments-service"}[5m])))
```

## Q4. What is centralized logging, and why is it useful in a microservices system?

### Meaning

**Centralized logging** collects logs from every service instance into **one searchable system** (Elasticsearch/OpenSearch with Kibana, Grafana Loki, Splunk, CloudWatch Logs, Datadog), instead of reading files on individual servers or pods.

```text
Services log JSON to stdout --> node agent (Fluent Bit / Vector / OpenTelemetry Collector)
   --> processing (parse, enrich with k8s metadata, mask PII, drop noise)
   --> storage + index (Elasticsearch/OpenSearch, Loki) --> search UI (Kibana, Grafana)
```

### Why it matters in microservices

| Problem without it | Benefit with it |
|---|---|
| One request touches 6 services and 30 pods | Search all logs for one `traceId` in one place |
| Pods are ephemeral: logs disappear when a pod dies | Logs survive pod restarts and scaling |
| Can't SSH into every container (and shouldn't) | Secure, audited access through a UI |
| Hard to see patterns across instances | Aggregate errors by service, version, exception type |
| Incidents need fast answers | Saved searches, dashboards, log-based alerts |
| Compliance needs retention | Central retention and access policies |

### Making logs useful

- **Structured JSON logs** (Spring Boot structured logging: `logging.structured.format.console=ecs` or `logstash`).
- Standard fields: timestamp, level, service, version, env, `traceId`, `spanId`, user/tenant IDs (non-sensitive), message, exception.
- **No secrets or personal data** (mask card numbers, tokens).
- Sensible levels: INFO for business events, DEBUG off in production by default, ERROR only for real errors.
- Retention tiers: hot (7–30 days), archive (months/years) for audit.

## Q5. What is distributed tracing, and how does it help follow a request across services?

### Meaning

**Distributed tracing** records the journey of a request through all services. A **trace** is made of **spans**: each span is one unit of work (an HTTP request handled, a DB query, a Kafka publish) with a start time, duration, attributes and a parent span.

```text
Trace 4bf92f3577b34da6 (POST /payments, 1,840 ms)
|- payments-service  POST /payments                         1,840 ms
|  |- SELECT account_limits                                     12 ms
|  |- accounts-service  GET /accounts/A-1                       45 ms
|  |  |- SELECT accounts                                          8 ms
|  |- card-network.authorize (HTTP client)                   1,610 ms  <-- slow
|  |- kafka publish payments.events                              6 ms
```

### How it works

1. The first service creates a **trace ID** and a span.
2. When it calls another service, it **propagates context** in headers: W3C **`traceparent`** (`00-<traceId>-<spanId>-<flags>`) and `tracestate`/baggage.
3. Each service continues the trace with child spans.
4. Spans are exported (OTLP) to a backend: Tempo, Jaeger, Zipkin, Elastic APM, Datadog, X-Ray.
5. Sampling decides which traces are kept (Q31).

### In Spring Boot

Micrometer Tracing with an OpenTelemetry bridge (or Spring Boot 4's OpenTelemetry starter) instruments RestClient/WebClient, Spring MVC/WebFlux, JDBC (with datasource-micrometer), Kafka and `@Observed` methods automatically, and puts `traceId`/`spanId` into the logging MDC.

```yaml
management:
  tracing:
    sampling:
      probability: 0.1          # keep 10% (tail sampling in the collector is better)
  otlp:
    tracing:
      endpoint: http://otel-collector:4318/v1/traces
```

### How it helps

- Find **which service or call** is slow or failing.
- See **fan-out** and N+1 call patterns (40 sequential calls to the same service).
- Understand dependencies (service maps).
- Jump from a trace to that request's logs (same `traceId`).

## Q6. What are correlation IDs, and how would you include them in application logs?

### Meaning

A **correlation ID** is an identifier attached to a request (or business transaction) and **passed along** to every service, message and log line involved, so all related records can be found together. With distributed tracing, the **trace ID** usually serves this purpose; some systems also keep a business correlation ID (order ID, payment ID) or a client-provided request ID.

### Including them in logs

**With Micrometer Tracing (recommended)**: `traceId` and `spanId` are put into the SLF4J **MDC** automatically and included by Spring Boot's default log pattern and structured logging formats.

```text
2026-12-14T10:02:03.120Z INFO [payments-service,4bf92f3577b34da6,00f067aa0ba902b7]
  c.e.p.PaymentService : Payment P-9 authorised
```

**Business IDs and client request IDs** via a filter:

```java
@Component
class RequestIdFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res,
            FilterChain chain) throws ServletException, IOException {
        String requestId = Optional.ofNullable(req.getHeader("X-Request-Id"))
                .filter(id -> id.matches("[A-Za-z0-9-]{1,64}"))      // don't trust blindly
                .orElseGet(() -> UUID.randomUUID().toString());
        MDC.put("requestId", requestId);
        res.setHeader("X-Request-Id", requestId);
        try {
            chain.doFilter(req, res);
        } finally {
            MDC.remove("requestId");                                 // threads are reused
        }
    }
}
```

```java
log.atInfo().addKeyValue("paymentId", payment.id())
        .addKeyValue("accountId", payment.accountId())
        .log("Payment authorised");
```

### Propagation rules

- HTTP: `traceparent` (automatic with instrumented clients) and `X-Request-Id` if used.
- Messaging: put trace context and correlation IDs in **message headers**; consumers restore them (Q15).
- Async code: context must be copied to other threads (context-propagating executors, Q15).
- Return the request ID to clients so support can find logs from a customer's report.

## Q7. What do p95 and p99 latency mean, and why can average response time hide performance problems?

### Meaning

- **p95** latency: 95% of requests were **faster** than this value; 5% were slower.
- **p99**: 99% faster, 1% slower. Also called the 95th/99th **percentile**.
- **p50** (median): half faster, half slower.

### Why averages mislead

```text
100 requests: 95 take 100 ms, 5 take 4,000 ms
average = (95 x 100 + 5 x 4,000) / 100 = 295 ms   -> "looks fine"
p95 = 100 ms (boundary), p99 = 4,000 ms            -> 5% of users wait 4 seconds
```

- Latency distributions are **skewed** (long tail): GC pauses, lock waits, cold caches, retries, slow dependencies affect a minority.
- An average mixes fast and slow requests and hides the tail; a small rise in the average may mean a huge rise for some users.
- **Users experience the tail often**: a page that makes 20 backend calls hits the p95 of at least one call most of the time (1 − 0.95^20 ≈ 64%).
- The slowest requests are often the most valuable (large carts, big accounts).

### Measuring percentiles correctly

- Use **histograms** (Micrometer `percentiles-histogram: true`) and compute percentiles in Prometheus with `histogram_quantile`; histograms can be **aggregated across instances**.
- Client-side precomputed percentiles **cannot be averaged** across pods.
- Look at percentiles **per endpoint** (mixing a 5 ms health check with a 2 s report hides both).
- Pair latency with **throughput and error rate**: a fast p99 with many timeouts excluded is misleading.

## Q8. How do service-level indicators, objectives, and agreements relate to monitoring an API?

| Term | Meaning | Example for `POST /payments` |
|---|---|---|
| **SLI** (indicator) | A measured quantity of service behaviour, usually a ratio of good events to total | % of requests that returned non-5xx in under 1 s |
| **SLO** (objective) | Target for an SLI over a window | 99.9% of requests good over 28 days |
| **Error budget** | Allowed failure = 1 − SLO | 0.1% ≈ 40 minutes of total failure or equivalent bad requests per 28 days |
| **SLA** (agreement) | A contract with customers, with consequences (credits, penalties) if missed | 99.5% monthly availability, service credits otherwise |

SLOs should be **stricter than SLAs** (internal safety margin).

### How they drive monitoring

- **Alert on SLO burn rate**, not on raw CPU: page when the error budget is being consumed fast (e.g. 2% of the monthly budget in 1 hour), ticket when slow (5% in 6 hours).
- Dashboards show SLI vs SLO and remaining error budget per service.
- **Error budget policy**: when the budget is exhausted, prioritise reliability work over features; when plenty remains, teams can release more aggressively.

### Example PromQL SLI

```text
sum(rate(http_server_requests_seconds_bucket{uri="/payments",le="1.0",status!~"5.."}[5m]))
/
sum(rate(http_server_requests_seconds_count{uri="/payments"}[5m]))
```

### Choosing good SLIs

Measure what users experience (at the load balancer or gateway, or with synthetic checks), cover availability, latency and correctness (business outcomes such as "payments completed"), and keep a few per service.

## Q9. Which application, JVM, database, and dependency metrics would you monitor for a backend service?

### Application (RED method: Rate, Errors, Duration)

| Metric | Why |
|---|---|
| Request rate per endpoint | Load, traffic changes |
| Error rate (5xx, and 4xx by type) | Failures, client problems after releases |
| Latency histograms (p50/p95/p99) per endpoint | User experience |
| Business metrics (payments completed/failed by reason, orders placed) | Correctness that HTTP codes don't show (Q29) |
| Thread pools (Tomcat busy threads, executor queue sizes) | Saturation |
| Kafka consumer lag, messages processed/failed, DLT counts | Async health |
| Cache hit ratio | Efficiency, DB protection |

### JVM

| Metric | Why |
|---|---|
| Heap used after GC, per pool | Memory leaks, sizing |
| GC pause time and frequency, allocation rate | Latency spikes |
| Non-heap (metaspace, code cache), direct buffers | Native memory, OOMKills |
| Live/daemon/peak threads, thread states | Thread leaks, blocking |
| CPU usage (process and container), CPU throttling | Saturation |
| Class loading counts | Class loader leaks |

### Database (from app and DB side)

| Metric | Why |
|---|---|
| Hikari active/idle/pending connections, acquisition time, timeouts | Pool exhaustion (Q24) |
| Query latency by query (via Performance Insights/pg_stat_statements) | Slow queries |
| DB CPU, I/O, locks and lock waits, deadlocks | DB saturation |
| Connections total vs max, replication lag | Capacity, read-your-writes issues |
| Table/index bloat, cache hit ratio | Long-term health |

### Dependencies

| Metric | Why |
|---|---|
| HTTP client latency/error rate per downstream | Slow or failing dependencies |
| Circuit breaker state, retries, rate limiter rejections | Resilience behaviour |
| Timeouts per dependency | Configuration and dependency health |
| External quota usage (429s) | Rate limits |

### Infrastructure

Pod restarts, OOM kills, readiness failures, node pressure, network errors, disk usage.

Use the **USE method** (Utilisation, Saturation, Errors) for resources and **RED** for services; build one dashboard per service in that order: traffic → errors → latency → saturation → dependencies.

## Q10. How do thread dumps and heap dumps differ, and when would you collect each?

| | Thread dump | Heap dump |
|---|---|---|
| **Contains** | Stack trace and state of every thread at one moment (RUNNABLE, BLOCKED, WAITING, TIMED_WAITING), locks held/waited | Snapshot of all objects in the heap: classes, sizes, references between objects |
| **Size** | Kilobytes to a few MB | About the size of the used heap (GBs) |
| **Cost to take** | Cheap, short pause | Stops the JVM (stop-the-world) for seconds to minutes; disk space needed |
| **Answers** | What is the JVM **doing** or **waiting** for? Deadlocks, contention, stuck threads, hot loops | What is **using memory**? Leaks, oversized caches, retained objects |
| **Tools to take** | `jcmd <pid> Thread.print`, `jstack`, `kill -3`, `/actuator/threaddump`, `jcmd <pid> Thread.dump_to_file -format=json` (includes virtual threads) | `jcmd <pid> GC.heap_dump /dumps/app.hprof`, `-XX:+HeapDumpOnOutOfMemoryError`, `/actuator/heapdump` |
| **Tools to analyse** | fastThread, IntelliJ, TDA, manual reading | Eclipse MAT, VisualVM, IntelliJ |

### When to collect

- **Thread dumps**: high CPU (combine with `top -H` to map hot threads), slow or hanging requests, thread pool exhaustion, suspected deadlocks. Take **3–5 dumps a few seconds apart** to see what persists.
- **Heap dumps**: memory growing over time, frequent full GCs, `OutOfMemoryError` (configure automatic dumps), suspicion of big caches/collections.

### Cautions

- Heap dumps contain **sensitive data** (passwords, personal data in memory): store and share them securely and delete them afterwards.
- Taking a heap dump of a large production JVM pauses it: remove the instance from traffic first if possible.
- For lower overhead, **Java Flight Recorder** gives continuous thread, lock, allocation and GC data (Q20, Q22).

# Part 2: Intermediate Questions

## Q11. How would you configure Prometheus to collect Spring Boot metrics and build useful Grafana dashboards?

### Application side

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, prometheus
  metrics:
    tags:
      application: ${spring.application.name}
      env: ${ENV:local}
    distribution:
      percentiles-histogram:
        http.server.requests: true             # histograms for p95/p99 in PromQL
      slo:
        http.server.requests: 100ms, 300ms, 1s # extra buckets at SLO thresholds
```

### Prometheus side (Kubernetes)

With the Prometheus Operator, a `ServiceMonitor` (or `PodMonitor`) tells Prometheus what to scrape:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata: { name: payments-service, labels: { release: prometheus } }
spec:
  selector: { matchLabels: { app: payments-service } }
  endpoints:
    - port: management                  # the Service port pointing to 8081
      path: /actuator/prometheus
      interval: 30s
```

Without the operator, a `scrape_configs` job with `kubernetes_sd_configs` and relabelling does the same. **Recording rules** precompute expensive queries used by dashboards and alerts:

```yaml
groups:
  - name: payments.rules
    rules:
      - record: service:http_requests:rate5m
        expr: >-
          sum by (application, uri, status)
          (rate(http_server_requests_seconds_count[5m]))
```

### Grafana dashboard design

Use variables (`application`, `env`, `instance`) so one dashboard serves all services. Arrange top to bottom:

| Row | Panels (PromQL ideas) |
|---|---|
| **SLO summary** | Availability and latency SLI vs target; error budget remaining |
| **Traffic** | `sum by (uri) (rate(http_server_requests_seconds_count[5m]))` |
| **Errors** | 5xx ratio per endpoint; 4xx by status |
| **Latency** | p50/p95/p99 via `histogram_quantile` per endpoint, with exemplars linking to traces |
| **Saturation** | CPU vs limit, CPU throttling, heap after GC, GC pause time, threads, Hikari pending |
| **Dependencies** | `http_client_requests_seconds` per target, circuit breaker states, Kafka lag |
| **Business** | Payments completed/failed by reason |
| **Events** | Deployment annotations |

### Tips

- Dashboards as code (JSON in Git, Grafana provisioning or Terraform) and reuse standard dashboards for all services.
- Avoid high-cardinality labels (`uri` must be templated like `/payments/{id}`, which Spring does automatically).
- Use `rate()` on counters, never raw counter values; pick ranges at least 4× the scrape interval.

## Q12. How would you instrument a business operation with custom Micrometer metrics?

### Choose the right meter

| Meter | Use for | Example |
|---|---|---|
| **Counter** | Things that happen | Payments completed/failed |
| **Timer** | Duration and count of operations | Time to authorise a payment |
| **DistributionSummary** | Distribution of non-time values | Payment amounts, batch sizes |
| **Gauge** | Current value sampled on scrape | Pending payments in the queue |
| **LongTaskTimer** | Currently running long tasks | Running settlement job |

### Example

```java
@Service
class PaymentService {
    private final MeterRegistry registry;
    private final Timer authorisationTimer;
    private final DistributionSummary amounts;

    PaymentService(MeterRegistry registry) {
        this.registry = registry;
        this.authorisationTimer = Timer.builder("payments.authorisation")
                .description("Time to authorise a payment with the card network")
                .publishPercentileHistogram()
                .register(registry);
        this.amounts = DistributionSummary.builder("payments.amount")
                .baseUnit("EUR").publishPercentileHistogram().register(registry);
    }

    PaymentResult pay(PaymentRequest req) {
        PaymentResult result = authorisationTimer.record(() -> cardNetwork.authorise(req));
        registry.counter("payments.completed",
                "outcome", result.outcome().name(),            // APPROVED / DECLINED
                "reason", result.declineCategory().name(),     // bounded set of values
                "channel", req.channel().name())               // WEB / MOBILE / API
                .increment();
        amounts.record(req.amount().doubleValue());
        return result;
    }
}
```

Alternative with the **Observation API** (one instrumentation producing metrics **and** a trace span):

```java
return Observation.createNotStarted("payments.pay", observationRegistry)
        .lowCardinalityKeyValue("channel", req.channel().name())
        .highCardinalityKeyValue("payment.id", req.id())       // trace only, not metrics
        .observe(() -> doPay(req));
```

Or annotate a method with `@Observed(name = "payments.pay")` (with the aspect enabled).

### Rules

- **Low-cardinality tags only** in metrics: never user IDs, payment IDs, raw URLs, free-text error messages. Use bounded enums (`reason=INSUFFICIENT_FUNDS`).
- Name with dots in code (`payments.completed`); Prometheus converts to `payments_completed_total`.
- Count both success and failure so you can compute ratios.
- Add alerts on business metrics (e.g. approval rate drop), not just technical ones.
- Test metrics in unit tests with `SimpleMeterRegistry`.

## Q13. How would you secure Actuator endpoints while making the required monitoring data available?

### Principles

1. **Expose only what you need** over HTTP: typically `health`, `info`, `prometheus`; enable `loggers`, `threaddump`, `heapdump` only if needed and protected.
2. **Separate network path**: run Actuator on a **management port** (`management.server.port=8081`) that is not exposed through the public ingress/gateway; only Prometheus and the cluster can reach it (NetworkPolicy).
3. **Authenticate and authorise** sensitive endpoints with Spring Security.
4. **Sanitise** values (`env`, `configprops` show `******` for secrets by default; keep `show-values: never` or `when-authorized`).

### Example

```yaml
management:
  server:
    port: 8081
  endpoints:
    web:
      exposure:
        include: health, info, prometheus, loggers
  endpoint:
    health:
      show-details: when-authorized
      roles: OPS
    env:
      show-values: never
```

```java
@Bean
@Order(1)
SecurityFilterChain actuator(HttpSecurity http) throws Exception {
    return http.securityMatcher(EndpointRequest.toAnyEndpoint())
            .authorizeHttpRequests(a -> a
                    .requestMatchers(EndpointRequest.to(HealthEndpoint.class,
                            InfoEndpoint.class)).permitAll()
                    .requestMatchers(EndpointRequest.to(PrometheusScrapeEndpoint.class))
                            .hasRole("METRICS")
                    .anyRequest().hasRole("OPS"))
            .httpBasic(Customizer.withDefaults())  // or mTLS / OAuth2 client credentials
            .build();
}
```

### Additional measures

- `heapdump` and `threaddump` can leak secrets and personal data: disable in production or allow only for an ops role, audited.
- Health details (`show-details`) can reveal infrastructure: show them only to authorised users; probes use the minimal `/liveness` and `/readiness` responses.
- Changing log levels via `/loggers` is useful during incidents but must be restricted and audited.
- Don't expose `/actuator` through public load balancers; add a gateway rule that blocks it.

## Q14. What roles do the ELK stack and Grafana play in an observability setup?

### ELK (Elastic stack)

| Component | Role |
|---|---|
| **Elasticsearch** (or OpenSearch) | Stores and indexes logs (and can store metrics/traces); full-text search and aggregations |
| **Logstash** | Ingestion pipeline: parse, transform, enrich, route (often replaced by Beats/Elastic Agent, Fluent Bit or the OpenTelemetry Collector) |
| **Kibana** | Search UI, log exploration (Discover), dashboards, alerting; Elastic APM UI for traces |
| **Beats / Elastic Agent** | Lightweight shippers on hosts/nodes |

Strength: powerful **full-text search** and analytics over logs; mature security and retention features.

### Grafana

A **visualisation and correlation layer** over many data sources: Prometheus/Mimir (metrics), Loki (logs), Tempo (traces), Pyroscope (profiles), Elasticsearch, CloudWatch, SQL databases. It provides dashboards, alerting, and links between signals (metric exemplar → trace → logs for that trace).

### Typical combinations

| Setup | Metrics | Logs | Traces | UI |
|---|---|---|---|---|
| Elastic-centric | Elasticsearch/Metricbeat | Elasticsearch | Elastic APM | Kibana |
| Grafana LGTM | Prometheus/Mimir | Loki | Tempo | Grafana |
| Mixed (common) | Prometheus | Elasticsearch | Tempo/Jaeger | Grafana for metrics and traces, Kibana for log search |

### Choosing

- ELK: rich log search, compliance needs, existing Elastic expertise; higher storage and compute cost for large log volumes.
- Loki: cheaper (indexes labels, not full text), good when you mostly filter by service/trace ID; weaker for ad-hoc full-text search.
- Whatever the tools, the goal is **one place to start an investigation** and **correlation IDs that link signals**.

## Q15. How would you propagate tracing context across HTTP calls, asynchronous tasks, and message consumers?

### HTTP calls

Use instrumented clients built from Spring Boot's auto-configured builders: `RestClient.Builder`, `WebClient.Builder`, `RestTemplateBuilder`, or `@HttpExchange` clients built on them. They add the W3C `traceparent` header automatically.

```java
@Bean
RestClient accountsClient(RestClient.Builder builder) {  // injected builder is instrumented
    return builder.baseUrl("http://accounts-service").build();
}
```

Creating clients with `RestClient.create()` or `new RestTemplate()` bypasses instrumentation, a common cause of broken traces (Q16).

### Asynchronous tasks (threads)

Trace context lives in thread-local storage; when work moves to another thread it must be **copied**.

```java
@Bean
ThreadPoolTaskExecutor reportExecutor() {
    var executor = new ThreadPoolTaskExecutor();
    executor.setTaskDecorator(new ContextPropagatingTaskDecorator());   // Spring 6.1+
    return executor;
}
```

- For `@Async` and Spring-managed executors, Spring Boot can apply context propagation (`spring.task.execution` with the decorator bean).
- For plain `ExecutorService`: `ContextExecutorService.wrap(executor, ContextSnapshotFactory.builder().build()::captureAll)` from Micrometer Context Propagation.
- For `CompletableFuture.supplyAsync`, pass a context-propagating executor.
- Reactor: `Hooks.enableAutomaticContextPropagation()` (Spring Boot property `spring.reactor.context-propagation=auto`).
- MDC values (requestId) need the same propagation; Micrometer's context propagation can handle MDC via accessors.

### Message producers and consumers

- **Kafka**: enable observation on templates and listener containers:

```yaml
spring:
  kafka:
    template:
      observation-enabled: true
    listener:
      observation-enabled: true
```

The producer adds `traceparent` to record headers; the consumer creates a span linked to the producer's trace.

- **RabbitMQ/JMS/SQS**: similar observation support in Spring AMQP/JMS/Spring Cloud AWS, or manual injection/extraction of headers with the tracer's propagator.
- Batch consumers: one record may belong to many traces; create a span per record or use span **links**.

### Verify

An integration test (or a staging check) that sends a request and asserts the trace in the backend has spans from all services; a log query by `traceId` returning lines from every service involved.

## Q16. Logs exist in every service, but you cannot follow one request end to end. What would you change?

### Typical reasons

- No shared ID in logs, or each service generates its own request ID.
- Tracing context isn't propagated: clients created without instrumentation, async hops, messaging without headers, gateways stripping headers.
- Logs are unstructured text in different formats; trace IDs are buried in messages.
- Logs live in different systems or indices per team.
- Different time zones or clock formats make ordering confusing.

### Changes

| Change | How |
|---|---|
| **Adopt distributed tracing everywhere** | Micrometer Tracing/OpenTelemetry in all services (shared starter/library); W3C `traceparent` as the standard |
| **Put trace IDs in every log line** | MDC-based `traceId`/`spanId` fields in structured logs |
| **Propagate across all hops** | Instrumented HTTP clients; Kafka/RabbitMQ observation; context-propagating executors; gateway/ingress configured to forward (or start) trace headers |
| **Standardise log format** | JSON with common field names (`service.name`, `trace.id`, `log.level`): ECS or OpenTelemetry semantic conventions |
| **Centralise** | All services ship to the same log platform with consistent indices/labels |
| **Link signals** | Grafana/Kibana links from a trace to logs filtered by `traceId`, and exemplars from metrics to traces |
| **Business correlation** | Log important business IDs (orderId, paymentId) as fields to search by them when the trace ID isn't known |
| **Return IDs to clients** | `traceparent`/`X-Request-Id` in responses so support can start from a customer's report |
| **Enforce** | Shared platform library, a checklist in the service template, a test or synthetic check that a request produces one connected trace |

### Example

After the change, an incident ticket with request ID `4bf92f3577b34da6` leads to one Kibana query `trace.id:4bf92f3577b34da6`, showing logs from gateway, payments, accounts and the Kafka consumer in time order, and the matching trace in Tempo.

## Q17. Application logs are missing in production. How would you investigate logging configuration, output destinations, and collection failures?

### Follow the path a log line travels

```text
code -> logging framework (Logback/Log4j2) -> appender (stdout/file) -> container runtime
     -> node log files -> collector (Fluent Bit/Vector/OTel) -> pipeline
     -> storage -> UI query
```

### Step 1: Is the application producing logs?

```bash
kubectl logs deploy/payments-service --tail=50
kubectl exec <pod> -- ls -la /app/logs        # logging to a file instead of stdout?
```

- **Level configuration**: `logging.level.root=WARN` in prod profile, or a package at `OFF`; check `/actuator/loggers`.
- **Wrong config file active**: `logback-spring.xml` vs `logback.xml`, profile-specific sections (`<springProfile>`), a library bringing its own config.
- **Logging framework conflicts**: multiple SLF4J bindings, Log4j2 and Logback both present, `java.util.logging` not bridged; start-up warnings show this.
- **Async appender** dropping events under load (`discardingThreshold`, queue full) or losing them on crash.
- **Application crashes before logging initialises**.

### Step 2: Is the platform capturing stdout?

- Logs written to a **file inside the container** aren't collected by stdout-based collectors.
- Container log rotation by the kubelet (`containerLogMaxSize`) dropping logs at high volume.

### Step 3: Is the collector working?

- Collector pods running on that node? Restarts, OOM kills, backpressure, buffer full (`kubectl logs` of Fluent Bit).
- **Parsing failures**: multiline Java stack traces, JSON parse errors sending records to a dead-letter or dropping them.
- Filters dropping records (namespace exclusions, level filters, sampling rules).
- Credentials/TLS to the backend expired.

### Step 4: Is the backend accepting and showing them?

- Ingestion errors: index mapping conflicts (a field is a string in one service and an object in another → rejected documents), rate limits, quotas, disk watermarks in Elasticsearch (read-only indices).
- Retention deleted them; wrong index pattern or time range in the UI; time zone of timestamps; wrong labels in Loki queries.

### Step 5: Fix and prevent

Standard logging configuration from a shared starter, JSON to stdout, alerts on collector errors and ingestion rejections, a "heartbeat" log per service with an alert if it disappears, and documented log fields with mappings.

### Example

Logs from `payments-service` vanished after a release. Pods showed logs with `kubectl logs`; Fluent Bit was fine; Elasticsearch rejected documents with `mapper_parsing_exception`: a new log field `amount` was an object (`{"value":..,"currency":..}`) while the index mapped `amount` as a number from another service. Fix: renamed the field (`payment.amount.value`), added a common field schema, and alerted on rejected document counts.

## Q18. How would you choose alerts that detect user impact without generating excessive noise?

### Principles

1. **Alert on symptoms, not causes**: page for what users feel (errors, latency, failed business operations), not for every high CPU or restarted pod.
2. **Every page must be actionable and urgent**; otherwise make it a ticket or a dashboard.
3. **Use SLOs and burn rates** to decide urgency.

### Alert design

| Type | Example | Route |
|---|---|---|
| **Fast burn** (SLO) | 2% of the 30-day error budget burned in 1 hour (and confirmed over 5 minutes) | Page |
| **Slow burn** (SLO) | 10% burned in 3 days | Ticket |
| **Business outcome** | Payment success rate < 90% of normal for 10 min | Page |
| **Hard failures** | No successful requests for 5 min; DLQ receiving messages | Page/ticket |
| **Cause-based capacity** | Disk 85% full, certificate expires in 14 days | Ticket |
| **Informational** | Pod restart | Dashboard only (unless repeated and impactful) |

Multi-window burn-rate rule (Prometheus):

```text
(
  job:slo_errors:ratio_rate1h{service="payments"} > (14.4 * 0.001)
and
  job:slo_errors:ratio_rate5m{service="payments"} > (14.4 * 0.001)
)
```

### Reducing noise

- `for:` durations to ignore brief blips; minimum traffic thresholds (one failure out of two requests at night isn't 50% downtime).
- Group related alerts (Alertmanager grouping by service/cluster); inhibit downstream alerts when an upstream dependency alert is firing.
- Deduplicate across replicas and regions.
- Each alert has an owner, severity, runbook link and dashboard link.
- **Review alerts regularly**: for each page ask "was it actionable?"; delete or tune those that weren't. Track pages per on-call shift.

### Don't miss silent failures

Add synthetic checks for key journeys and "absence" alerts (no payments processed in 15 minutes during business hours), since errors can't fire if traffic disappears.

## Q19. How would you identify whether a slow request spends time in application code, database access, queues, or downstream calls?

### Use traces first

A trace with good instrumentation shows the time breakdown:

```text
POST /payments 2,400 ms
|- (gap: 30 ms in controller/validation)
|- hikari connection acquire         600 ms   <- waiting for a DB connection
|- SELECT ... FROM accounts          40 ms
|- HTTP accounts-service              80 ms
|- HTTP card-network                 300 ms
|- (gap: 1,350 ms without child spans) <- time in application code or uninstrumented work
```

- **Child spans** show DB queries (JDBC observation), HTTP clients, Kafka publishes.
- **Gaps** between spans mean time inside the application: CPU work, locks, GC pauses, uninstrumented calls, waiting for a thread.

### Then confirm with targeted evidence

| Suspected area | Evidence |
|---|---|
| Application CPU | Profiler (async-profiler, JFR, continuous profiling like Pyroscope) flame graph for that endpoint |
| Lock contention | JFR `JavaMonitorEnter` events, thread dumps with BLOCKED threads |
| GC pauses | GC logs / `jvm_gc_pause_seconds` aligned with slow requests |
| DB | Query time in spans vs **connection acquisition time** (Hikari metrics); DB-side query stats and wait events |
| Queues/thread pools | Executor queue size, time waiting in the queue (add a span or metric for "queued time"); Tomcat thread saturation |
| Kafka/async | Consumer lag, time between produce and consume (record timestamp vs processing time) |
| Downstream | Client spans; compare with downstream's own server spans (network or connection pool waits if they differ) |
| Network | DNS lookup time, TLS handshakes, connection pool to downstream exhausted |

### Add missing instrumentation where gaps appear

`@Observed` on key methods, spans around expensive in-app work, metrics for queue wait times. Then repeat with real traffic.

### Example

`POST /payments` p99 2.4 s. Traces showed 600 ms in `hikari.acquire` and 1.3 s gaps. JFR showed a `synchronized` method in a currency conversion cache blocking threads while refreshing rates from a slow API. Fix: refresh asynchronously (Caffeine `refreshAfterWrite`) and remove the lock; connection waits disappeared because transactions no longer held connections while blocked.

## Q20. How would you investigate high CPU usage and identify the responsible Java threads or code paths?

### Step 1: Confirm and scope

Is it the JVM process? One pod or all? Since when (deploy, traffic increase)? Is the container being CPU-throttled (`container_cpu_cfs_throttled_seconds_total`)? Is it GC (high GC CPU) or application threads?

### Step 2: Find the hot threads

```bash
top -H -p <pid>                       # per-thread CPU; note thread IDs (decimal)
printf '%x\n' 12345                   # -> 3039 (hex)
jcmd <pid> Thread.print > td1.txt     # find nid=0x3039 in the dump
```

Take several dumps seconds apart; a thread repeatedly RUNNABLE in the same frames is the hot path. Thread names (`http-nio-8080-exec-12`, `G1 Conc#0`, `kafka-consumer-...`) tell you which subsystem.

### Step 3: Profile (better than guessing from dumps)

- **async-profiler**: low overhead CPU sampling with flame graphs.

```bash
asprof -d 30 -e cpu -f /tmp/cpu.html <pid>
```

- **Java Flight Recorder**: `jcmd <pid> JFR.start duration=60s filename=/tmp/cpu.jfr settings=profile`, open in JDK Mission Control (hot methods, allocation, GC).
- Continuous profiling (Pyroscope, Datadog, Elastic) to compare before/after a deployment.

### Common causes

| Cause | Signs |
|---|---|
| GC thrashing (heap almost full) | GC threads hot, high GC time, heap after GC near max |
| Busy loops / retry loops without backoff | One method hot, tight loop, often after a dependency failure |
| Inefficient algorithms (O(n²) on growing data) | Hot collection operations, regex, sorting |
| Excessive logging/serialization | Hot JSON/logging frames (Q23) |
| Regex catastrophic backtracking | `java.util.regex` frames dominating |
| Crypto/compression | TLS handshakes without connection reuse, gzip of huge payloads |
| Traffic increase | CPU proportional to requests (capacity issue) |
| Spin-waiting/contention | Hot `park`/CAS loops, `ConcurrentHashMap` contention |

### Step 4: Fix and verify

Fix the code path, add a benchmark or performance test, compare flame graphs and CPU per request before and after.

## Q21. How would you use thread dumps to distinguish deadlock, lock contention, and threads waiting on external resources?

### Take several dumps a few seconds apart and compare

| Situation | What the dumps show |
|---|---|
| **Deadlock** | JVM reports `Found one Java-level deadlock:` with a cycle: thread A holds lock 1 and waits for lock 2; thread B holds lock 2 and waits for lock 1. The same threads stay BLOCKED in every dump. |
| **Lock contention** | Many threads `BLOCKED (on object monitor)` "waiting to lock <0x...>" on the **same** lock, held by **one** thread that is making progress (its stack changes between dumps). Or many threads `WAITING (parking)` on the same `ReentrantLock`. |
| **Waiting on external resources** | Threads `RUNNABLE` in socket reads (`SocketInputStream.read`, `NioSocketImpl.read`) or `WAITING`/`TIMED_WAITING` in pool acquisition (`HikariPool.getConnection`, `ConcurrentBag.borrow`), HTTP client pools, or futures (`CompletableFuture.get`). No lock cycle; they're waiting for the DB, network or another service. |
| **Idle** | Pool threads `WAITING` in `LinkedBlockingQueue.take`: normal. |

Note: a thread blocked in a socket read is shown as **RUNNABLE**, not BLOCKED, so look at the frames, not just the state.

### Example snippets

```text
"http-nio-8080-exec-41" BLOCKED (on object monitor)
   at c.e.p.RateCache.get(RateCache.java:42)
   - waiting to lock <0x000000071a2b3c40> (a c.e.p.RateCache)
"http-nio-8080-exec-7" RUNNABLE
   at java.net.SocketInputStream.socketRead0(Native Method)
   at c.e.p.RateClient.fetch(RateClient.java:88)
   at c.e.p.RateCache.get(RateCache.java:45)
   - locked <0x000000071a2b3c40> (a c.e.p.RateCache)
```

Here 40 threads are **contending** for one lock because the holder is doing a **slow network call while holding the lock**: contention caused by an external wait.

### Tools and tips

- `jcmd <pid> Thread.print -l` shows owned synchronizers (`java.util.concurrent` locks).
- For **virtual threads**, use `jcmd <pid> Thread.dump_to_file -format=json file.json`; classic dumps don't list them. Pinned virtual threads (blocking inside `synchronized` before Java 24) show carrier threads stuck.
- Analysers (fastThread, IntelliJ) group identical stacks and highlight deadlocks.
- JFR shows lock contention over time with durations (`jdk.JavaMonitorEnter`, `jdk.ThreadPark`).

### Fixes by case

Deadlock: consistent lock ordering, `tryLock` with timeouts, fewer locks. Contention: shrink critical sections, never do I/O under locks, use concurrent structures. External waits: timeouts, pool sizing, circuit breakers, fix slow dependencies.

## Q22. How would you investigate suspected memory growth using heap dumps, garbage collection data, and allocation evidence?

### Step 1: Confirm it's a leak and not normal behaviour

- Look at **heap used after GC** (the floor after collections), not total heap used. A rising floor over hours/days = retained objects growing.
- GC logs (`-Xlog:gc*:file=/logs/gc.log:time,uptime:filecount=5,filesize=20m`): increasing old-gen occupancy, more frequent and longer collections, eventually full GCs and `OutOfMemoryError`.
- If heap is flat but **RSS** grows, it's native memory (Native Memory Tracking; see File 24, Q22).

### Step 2: Heap dumps (what is retained)

- Take **two dumps** some time apart (e.g. 1 hour), or one when usage is high.
- Analyse with **Eclipse MAT**: Leak Suspects report, **Dominator Tree** (objects retaining the most memory), histogram comparison between dumps, **path to GC roots** for suspicious objects (who keeps them alive).

```text
Dominator tree:
  java.util.concurrent.ConcurrentHashMap  @ c.e.p.IdempotencyCache.entries   1.9 GB (72%)
    -> 4,820,331 entries of IdempotencyRecord
  Path to GC root: static field IdempotencyCache.INSTANCE
```

### Step 3: Allocation evidence (what is creating objects)

- **JFR** allocation profiling (`jdk.ObjectAllocationSample`) or async-profiler `-e alloc` flame graphs show which code allocates the most.
- High allocation rate alone isn't a leak (it causes GC CPU), but it tells you where objects come from.

### Common leak patterns

Unbounded caches/maps, listeners or callbacks never removed, `ThreadLocal` values in pooled threads not cleared, sessions held too long, large collections in request-scoped objects captured by long-lived ones, class loader leaks after redeploys, queues growing because consumers are slower than producers.

### Step 4: Fix and verify

Bound the structure (Caffeine with size/TTL), remove references, clear `ThreadLocal`s in `finally`; then run a soak test and verify the heap-after-GC line stays flat. Add an alert on heap-after-GC above 80% for an extended time.

## Q23. How can excessive logging reduce application performance, and how would you measure and reduce its impact?

### How logging costs performance

| Cost | Explanation |
|---|---|
| CPU | Formatting messages, building strings, JSON encoding, stack traces |
| Allocation and GC | Strings and objects per log event; high allocation rates increase GC |
| I/O blocking | Synchronous appenders block request threads on disk/stdout writes |
| Lock contention | Appenders synchronise writes; many threads compete |
| Exceptions | Creating and printing stack traces is expensive, especially in loops |
| Downstream cost | Collector CPU, network, storage and indexing bills; collectors falling behind and dropping logs |
| Arguments evaluated even when disabled | `log.debug("x " + expensive())` computes `expensive()` even if DEBUG is off |

### Measure

- Profile (async-profiler/JFR): time in `ch.qos.logback`, `org.apache.logging.log4j`, JSON encoders.
- Log volume per service and per logger (lines/second, bytes), most frequent messages.
- Compare latency and CPU with the log level lowered in a load test.
- Watch collector lag and dropped records.

### Reduce

- **Right levels**: INFO for meaningful events, DEBUG off in production (enable temporarily via `/actuator/loggers` for one package).
- **Parameterised logging**: `log.debug("Order {} priced at {}", id, price)`; for expensive values use suppliers or `if (log.isDebugEnabled())`.
- **Async appenders** (Logback `AsyncAppender`, Log4j2 async loggers) with bounded queues and a defined drop policy.
- **Don't log in hot loops**; aggregate ("processed 10,000 records, 3 failed") instead of one line per record.
- **Rate-limit or sample** repetitive errors; log a stack trace once per error type per interval.
- **Avoid logging huge payloads** (request bodies, full objects); log IDs and sizes.
- Use **metrics** for counts and rates instead of logs.
- Logging sinks: write to stdout and let the platform ship; avoid synchronous network appenders.

### Example

A batch service logged each of 2 million records at INFO with full JSON payloads. CPU was 40% in JSON encoding and the collector dropped logs. Changing to per-chunk summaries, DEBUG for records, and logging only failed record IDs reduced CPU by 35% and log volume by 98%.

## Q24. How would you investigate database connection pool exhaustion and distinguish leaked connections from slow queries or insufficient capacity?

### Symptoms

`SQLTransientConnectionException: HikariPool-1 - Connection is not available, request timed out after 30000ms`, rising latency, threads waiting in `HikariPool.getConnection`.

### Key metrics

| Metric (Micrometer/Hikari) | Meaning |
|---|---|
| `hikaricp_connections_active` | Connections currently borrowed |
| `hikaricp_connections_pending` | Threads waiting for a connection |
| `hikaricp_connections_acquire_seconds` | Time to get a connection |
| `hikaricp_connections_usage_seconds` | How long connections are held |
| `hikaricp_connections_timeout_total` | Acquisition timeouts |

### Distinguishing the three causes

| | Leaked connections | Slow queries / long transactions | Insufficient capacity |
|---|---|---|---|
| Active connections | Stay at max even when traffic drops | High during load, drop when load drops | High only at traffic peaks |
| Usage time | Some connections held for minutes/hours | Elevated, matches slow query times | Normal per request |
| DB side | Idle-in-transaction or idle sessions held by the app | Long-running queries, lock waits, high DB load | DB healthy, queries fast |
| Pattern | Grows after specific code paths/errors; restart "fixes" it | Correlates with specific endpoints or data | Correlates with request rate |
| Evidence | Hikari leak detection warnings with stack traces | Slow query log, `pg_stat_activity`, traces showing long DB spans | Throughput × average hold time > pool size |

### Investigation tools

```yaml
spring:
  datasource:
    hikari:
      leak-detection-threshold: 20000   # log a stack trace if a connection is held > 20 s
```

```sql
SELECT pid, state, now() - xact_start AS tx_age, now() - query_start AS q_age, query
FROM pg_stat_activity
WHERE datname = 'payments' ORDER BY tx_age DESC NULLS LAST;
```

`idle in transaction` sessions with large `tx_age` suggest transactions left open (leaks or long transactions spanning remote calls).

Thread dumps: threads holding connections and waiting on something else (HTTP calls inside `@Transactional` methods are a classic cause).

### Capacity reasoning (Little's law)

`connections needed ≈ requests/s × average connection hold time`. 500 req/s × 0.04 s = 20 connections; a pool of 10 is too small, but if hold time is 0.4 s because of a remote call inside the transaction, the fix is to shorten the transaction, not to grow the pool.

### Fixes

- Leaks: always use framework-managed connections (Spring transactions/`JdbcTemplate`), try-with-resources for manual JDBC, close streams/cursors (`Stream` from repositories must be closed).
- Long transactions: keep remote calls and slow work **outside** transactions; add statement timeouts; fix slow queries and indexes.
- Capacity: size pools per Little's law and DB limits; more instances need a pooler (PgBouncer/RDS Proxy); set `connection-timeout` lower than client timeouts so requests fail fast.

## Q25. How would you verify that a performance improvement works under representative traffic without merely moving the bottleneck elsewhere?

### 1. Define the goal and baseline

- A measurable target: "p99 of `GET /accounts/{id}/transactions` < 300 ms at 2,000 req/s with < 0.1% errors".
- Record the **baseline** with the same test before the change: latency percentiles, throughput, error rate, and **resource usage of every component** (app CPU, DB CPU/IO, connections, cache, downstream services).

### 2. Use representative load

- Realistic **traffic mix** (endpoints, read/write ratio), **data volume** (production-sized anonymised data), **data distribution** (hot accounts, large customers), concurrency and arrival patterns (bursts), warm-up and cache states.
- Derive from production metrics/access logs; replay sanitised production traffic where possible.
- Tools: Gatling, k6, JMeter; run from enough load generators so they aren't the bottleneck.

### 3. Measure the whole system, not only the endpoint

```text
Before: app CPU 85%, DB CPU 40%, p99 900 ms
After:  app CPU 45%, DB CPU 92%, p99 280 ms at 2,000 req/s
        -> at 2,500 req/s DB saturates: bottleneck moved to the database
```

Watch saturation signals of all shared resources: DB, cache, downstream services, queues, network, connection pools. An improvement that pushes another component to its limit reduces headroom and may hurt other services that share it.

### 4. Test beyond the target

Step and stress tests to find the new **saturation point** and how the system fails (graceful degradation vs collapse). Soak tests (hours) catch leaks and GC issues introduced by the change (e.g. caching added memory pressure).

### 5. Control variables

Same environment, same data, same test, several runs (variance), one change at a time. Compare distributions, not single numbers.

### 6. Validate in production safely

Canary the change and compare canary vs baseline metrics (latency, CPU per request, DB load per request); monitor downstream dependencies too; keep a rollback ready.

### Example

Adding a Redis cache to the transactions endpoint cut p99 from 900 ms to 150 ms in the load test. The whole-system view showed Redis network bandwidth at 85% because entries were 200 KB lists. Paging the cached data and compressing values reduced bandwidth to 20%, and the improvement held at 1.5× target load.

# Part 3: Advanced and Scenario-Based Questions

## Q26. An API takes 300 milliseconds locally but eight seconds in production. How would you narrow down the cause?

### Think about what differs

| Difference | Typical effect |
|---|---|
| **Data volume** | Local DB has 1,000 rows; production has 50 million → full scans, missing indexes, N+1 queries become slow |
| **Network** | Local services on one machine; production crosses zones, proxies, TLS, DNS |
| **Dependencies** | Local mocks/stubs; production calls real slow services, rate limits, retries with backoff |
| **Concurrency** | Locally one user; production contention for connections, locks, threads |
| **Resources** | Laptop CPU/memory vs container limits, CPU throttling |
| **Configuration** | Timeouts, pool sizes, caches disabled, debug logging, different JVM flags |

### Narrow it down

**Step 1: Is it always 8 s or only sometimes?** Check the latency distribution and which requests (specific customers/data sizes).

**Step 2: Trace a slow production request**: where do the 8 seconds go (Q19)? DB spans, downstream spans, gaps.

**Step 3: Depending on the trace**:

- **DB slow**: get the actual SQL and run `EXPLAIN (ANALYZE, BUFFERS)` against production-like data; check indexes, query plans, lock waits, row counts returned (did the query return 200,000 rows to be filtered in Java?).
- **Many DB calls**: N+1 (100 queries × 80 ms network latency = 8 s) → fetch joins/batching.
- **Downstream**: timeouts plus retries (3 retries × 2 s timeout = 6 s+), connection setup per call (no pooling), DNS delays.
- **Gaps**: profiling for CPU, lock contention, GC.
- **Connection acquisition**: pool exhaustion under concurrency (Q24).

**Step 4: Reproduce with production-like conditions**: same data volume (anonymised copy), latency injection (Toxiproxy), same configuration.

### Example

`GET /customers/{id}/statements` took 300 ms locally and 8 s in production. Traces showed 1 query + 240 queries for statement lines (N+1); each query 30 ms in production (cross-zone network + larger tables) vs 1 ms locally. Fixed with a single fetch-join query and pagination: 180 ms in production.

## Q27. p99 latency suddenly doubles while CPU usage remains normal. What would you investigate first?

### Normal CPU + higher latency = the service is **waiting**, not computing

### Check first (fast, high-yield)

1. **What changed at that time?** Deployments (this service or dependencies), config/feature flag changes, infrastructure events, traffic mix changes. Deployment markers on dashboards.
2. **Which endpoints and instances?** All or one endpoint? All pods or one node/zone?
3. **Dependencies' latency**: HTTP client spans/metrics per downstream, DB query latency, cache latency.
4. **Waiting resources in the app**: Hikari pending/acquire time, HTTP client connection pool waits, Tomcat thread saturation, executor queues.
5. **GC pauses**: low CPU overall can still include long stop-the-world pauses (heap pressure).
6. **Locks**: DB lock waits (a migration or batch job locking tables), application lock contention.

### Likely causes

| Cause | Evidence |
|---|---|
| Slow dependency (DB, downstream, DNS) | Increased child span durations |
| Pool exhaustion (DB/HTTP) | Pending connection metrics, acquisition time |
| Lock contention (DB or app) | Lock wait events, BLOCKED threads |
| Retries/timeouts on a flaky dependency | Retry counters, timeout counts; p99 ≈ timeout value |
| GC pauses | GC pause metrics spikes |
| Network issues (packet loss, cross-zone routing) | TCP retransmits, latency per zone |
| Noisy neighbour on shared infrastructure | DB I/O wait, storage latency, cloud provider events |
| Batch job competing for DB | Timing correlation with job schedules |
| CPU throttling | Container throttling metrics while average CPU looks fine |

The p99 jumping to a round number (e.g. exactly 2 s) often points to a **timeout + retry**.

### Then go deeper with traces for slow requests and compare with fast requests from the same endpoint.

## Q28. An API slows down every 15 minutes. How would you correlate the spikes with scheduled activity, resource contention, or dependency behavior?

### Step 1: Characterise the pattern precisely

Exact period (15 min ± ?), duration of each spike, which endpoints, all pods simultaneously or staggered, time alignment with clock boundaries (:00, :15, :30, :45 suggests cron; offset from pod start time suggests something in-process like cache expiry).

### Step 2: Overlay candidate signals on the same time axis

| Candidate | Signal to overlay |
|---|---|
| **Scheduled jobs** (`@Scheduled`, Kubernetes CronJobs, DB jobs, ETL, backups, report generation) | Job start/end logs, CronJob schedules, `LongTaskTimer` metrics |
| **Cache expiry** | Cache miss rate, entries expiring together (same TTL set at start-up) → DB load spike |
| **GC** | Old-gen collection timing, pause durations |
| **Token/credential refresh** | Auth calls every 15 min (token TTL), JWKS refresh |
| **Connection recycling** | Hikari `maxLifetime` (all connections created at once expire together), DNS TTL refresh |
| **DB maintenance** | Autovacuum, checkpoints (`checkpoint_timeout`), statistics jobs, replication |
| **Dependencies** | Downstream latency in client metrics; their own scheduled jobs |
| **Infrastructure** | Metrics scrapes of expensive endpoints, log rotation, node-level jobs, backups/snapshots |
| **Batch consumers** | Kafka consumers processing periodic bulk messages |

### Step 3: Confirm the hypothesis

Disable or reschedule the suspect job in a test environment, add jitter, or shift its timing and check whether the spike moves. Traces from spike windows show which spans grow.

### Common fixes

- Spread scheduled work (jitter, off-peak scheduling, separate worker deployment, lower priority, rate-limited batch queries, read replicas for reports).
- Randomise cache TTLs (± 10–20%) and refresh-ahead to avoid synchronized expiry.
- Hikari `maxLifetime` has built-in variance; ensure it's below DB/proxy limits.
- Tune DB checkpoints/autovacuum.

### Example

Latency spiked at :00, :15, :30, :45. Overlaying showed a reporting CronJob running a large aggregation query on the primary database every 15 minutes, causing I/O saturation. Moved it to a read replica and added an index; spikes disappeared.

## Q29. HTTP 200 responses remain normal, but business operations are not completing. What additional signals would reveal the failure?

### Why HTTP 200 can lie

- The API **accepts** work (200/202) that is processed **asynchronously** later and fails there.
- Errors are returned **inside the body** (`{"status":"FAILED"}`) with HTTP 200.
- Downstream steps (messaging, batch, external partners) fail silently.
- A bug produces wrong results without exceptions.

### Signals to add or check

| Signal | Example |
|---|---|
| **Business outcome metrics** | Orders placed vs orders confirmed per minute; payment approval rate; emails sent |
| **Funnel/stage metrics** | Counts per state: CREATED → PAID → SHIPPED; growing counts stuck in one state |
| **Age of oldest item in a state** | Oldest order in `PAYMENT_PENDING` > 10 min |
| **Queue and stream health** | Kafka consumer lag, consumer group with no active members, DLT/DLQ counts, outbox table backlog |
| **Async job metrics** | Jobs started/completed/failed, last successful run time |
| **Partner/integration responses** | Acknowledgement files not received, webhook delivery failures |
| **Error codes in bodies** | Metrics tagged by business result, not just HTTP status |
| **Reconciliation** | Counts/sums compared between systems (orders vs payments vs ledger) |
| **Synthetic transactions** | End-to-end test order every 5 minutes that must reach "confirmed" |
| **Logs at WARN for business failures** | Declines, validation failures with categories |

### Alerting

Alert on business SLIs (confirmation rate drop, stuck-state age, lag growth), and on **absence** of expected events (no confirmations in 15 minutes during business hours).

### Example

Checkout returned 200, but confirmations dropped to zero. The order-confirmation consumer had stopped after a deserialization error on one poison message: the error handler was configured to retry indefinitely, blocking the partition. Lag graphs showed the partition stuck. Fix: DLT after retries, alerts on lag and on confirmation rate.

## Q30. A production defect disappears when extra logging is enabled. What could explain this, and how would you investigate?

### A "Heisenbug": observing it changes the behaviour

### Possible explanations

| Explanation | Why logging hides it |
|---|---|
| **Race condition / timing** | Logging adds delays and synchronisation (appender locks), changing thread interleavings |
| **Memory visibility** | Logging calls involve synchronisation that creates happens-before edges, making missing `volatile`/locking bugs disappear |
| **Lazy loading / side effects in `toString()`** | Logging an entity triggers Hibernate lazy loading or initialises state the code later relies on |
| **Evaluation of arguments with side effects** | `log.debug("{}", iterator.next())` or methods that mutate state |
| **Different code path** | Debug flags enabling other behaviour (`if (log.isDebugEnabled())` blocks with logic inside) |
| **Performance changes** | Slower processing avoids a timeout-sensitive bug or reduces concurrency (backpressure) |
| **JIT and optimisation** | Different inlining/compilation changes timing; extremely rare actual JIT bugs |
| **Buffering/flushing** | Output buffers flushed by logging hide stream-handling bugs |

### Investigation

- Use **low-perturbation** observation instead of logs: metrics counters, JFR events (low overhead, no synchronisation in the app path), sampled tracing, async logging into memory ring buffers dumped on error.
- **Review concurrency** in the affected code: shared mutable state, double-checked locking, non-thread-safe classes (`SimpleDateFormat`, `HashMap`) shared between threads, missing transaction isolation.
- **Reproduce under stress**: run concurrent tests at high iteration counts; tools like **jcstress** for low-level concurrency; vary thread counts and CPU limits.
- **Inspect `toString()`** implementations and logging statements for side effects; check entity logging with lazy relations.
- Static analysis for concurrency issues (Error Prone, SpotBugs).

### Example

Duplicate payment IDs appeared under load but not with DEBUG logging. A shared `SimpleDateFormat` used to build IDs was not thread-safe; logging slowed threads enough to avoid simultaneous access. Replaced with `DateTimeFormatter` (immutable) and a proper ID generator; a concurrent unit test with 32 threads reproduced the old bug.

## Q31. Distributed traces disappear precisely during incidents. How would you investigate sampling, exporter failures, buffering, and telemetry pipeline capacity?

### Why incidents are exactly when telemetry breaks

Incidents bring more traffic, more errors, more spans (retries), slower networks and resource pressure: the telemetry pipeline is stressed at the same moment, and it is often designed to **drop data first** to protect the application.

### Investigate each stage

```text
App SDK (sampler -> span processor queue -> exporter) -> OTel Collector (receivers ->
processors: memory_limiter, batch, tail_sampling -> exporters) -> backend (Tempo/Jaeger)
```

| Stage | What to check |
|---|---|
| **Sampling** | Head sampling at 1–10% drops most error traces by chance. Rate-limiting samplers keep N traces/s: during a spike, the share kept falls sharply. Check sampling config per service (inconsistent sampling breaks traces) |
| **SDK span queue** | Batch span processor queue (`maxQueueSize`, e.g. 2,048) fills → spans dropped. SDK metrics/logs: "dropped spans", `otel.sdk.span.processor.spans_dropped` |
| **Exporter** | Timeouts to the collector, connection errors, retries exhausted; exporter on the same network path that is failing |
| **App resource pressure** | CPU throttling or GC pauses slow export threads; pods restarted (OOM) lose buffered spans |
| **Collector** | `memory_limiter` refusing data, queue full, `otelcol_exporter_send_failed_spans`, `otelcol_processor_refused_spans`, CPU/memory limits, too few replicas, no autoscaling |
| **Tail sampling** | Needs all spans of a trace on the same collector instance (load-balancing exporter by trace ID); decision wait too short; memory limits |
| **Backend** | Ingestion rate limits per tenant, rejected spans, storage throttling |

### Fixes

- **Tail-based sampling** in the collector: keep **100% of error and slow traces**, sample normal ones.
- Size queues and collectors for incident load (load test the telemetry pipeline too), autoscale collectors, use persistent queues where appropriate.
- Monitor the telemetry pipeline itself (its own metrics, alerts on dropped spans) from a **separate** monitoring path.
- Keep logs with trace IDs and metrics with exemplars as fallback signals.
- Prioritise: drop debug spans first, never error spans.

## Q32. A production issue occurs only under heavy traffic and cannot be reproduced locally. How would you capture evidence and build a representative reproduction?

### Capture evidence in production (low overhead, ready before the next occurrence)

- **Dashboards and metrics** at fine resolution around the event (traffic, latency, errors, saturation of all components).
- **Traces** with tail sampling keeping slow/error traces.
- **Continuous profiling** or **JFR** running constantly with a ring buffer (`-XX:StartFlightRecording=disk=true,maxage=1h,maxsize=500m`): dump the last hour when the issue occurs (`jcmd <pid> JFR.dump`).
- **Automated diagnostics on triggers**: thread dumps every 10 s when latency exceeds a threshold, heap dump on OOM, GC logs always on.
- **DB evidence**: `pg_stat_statements`, lock waits, slow query logs, wait events snapshots.
- **Request samples**: anonymised request mix and payload sizes during the event.

### Build the reproduction

1. **Model the traffic**: rates, endpoint mix, concurrency, burst patterns, user distribution (hot keys), payload sizes, from production metrics and logs.
2. **Production-like environment**: same instance types, limits, replica counts, JVM flags, DB size (anonymised data copy), cache sizes, network topology.
3. **Load tests** with Gatling/k6 reproducing the traffic model; ramp to and beyond the production peak.
4. **Inject realistic conditions**: dependency latency and errors (Toxiproxy, WireMock), cache cold starts, pod restarts during load, GC pressure.
5. **Compare** the evidence from the reproduction with production evidence (same thread states, same bottleneck) before trusting it.

### Narrow the hypothesis

Use the production evidence to target the reproduction (e.g. "threads blocked in X under 1,500 req/s with hot account A"). A smaller targeted concurrency test often reproduces the root cause faster than a full-scale test.

### Example

Intermittent duplicate charges under Black Friday load. JFR showed lock-free retries in a payment deduplication method; traces showed client retries arriving 50 ms apart on different pods. A k6 test sending the same idempotency key from 20 concurrent clients to 3 pods reproduced it: the check-then-insert was not atomic across pods. Fixed with a unique constraint and insert-first logic.

## Q33. A service accumulates thousands of threads while CPU remains low and response times worsen. What hypotheses would you test?

### Low CPU + many threads = threads are **waiting**

| Hypothesis | How to test |
|---|---|
| **Blocking on slow dependency without timeouts** | Thread dumps: many threads in socket reads / HTTP client calls; client metrics; add timeouts |
| **Unbounded thread creation** | `new Thread()` per task, `Executors.newCachedThreadPool()` under load, `CompletableFuture` on a cached pool, unbounded `@Async` executor; check thread names in dumps |
| **Thread leaks** | Executors created per request and never shut down (thread names like `pool-4182-thread-1`); thread count grows even at low traffic |
| **Waiting on pools** | Threads in `HikariPool.getConnection` or HTTP connection pool lease |
| **Lock contention** | Many BLOCKED threads on one monitor (Q34) |
| **Server thread pool too large** | Tomcat `max-threads` set to thousands: more threads waiting doesn't help a saturated dependency |
| **Kafka/consumer or scheduler misconfiguration** | Many consumer threads/containers created dynamically |
| **Virtual thread pinning** (Java 21–23) | Carrier threads pinned in `synchronized` blocks during blocking I/O → many virtual threads waiting, compensation creates extra carriers; check JFR `jdk.VirtualThreadPinned` |

### Evidence

- Thread count metric (`jvm_threads_live_threads`) over time vs traffic.
- Thread dumps grouped by stack/name (which pool, which frame).
- Memory: each platform thread reserves stack memory → container memory rises (risk of OOMKill).

### Fixes

Timeouts on all I/O; bounded executors with bounded queues and rejection policies; shared executors as beans, shut down properly; circuit breakers and bulkheads to stop waiting on failing dependencies; right-sized server pools; virtual threads with `ReentrantLock` instead of `synchronized` for blocking sections on older JDKs (Java 24+ removed most monitor pinning).

## Q34. A thread dump shows hundreds of BLOCKED threads. What can you conclude, and what further evidence is needed?

### What BLOCKED means

A thread in `BLOCKED` state is waiting to **enter a `synchronized` block/method** (an intrinsic monitor) held by another thread. (Threads waiting on `java.util.concurrent` locks show as `WAITING (parking)` instead.)

### What you can conclude

- There is **monitor contention**: many threads want the same lock(s).
- Throughput is limited by the work done while that lock is held.
- It is **not** necessarily a deadlock.

### What you cannot conclude yet

- **Which** lock and **who holds it**.
- Whether the holder is making progress or stuck (deadlock, waiting on I/O).
- Whether the contention is the cause or a symptom (e.g. lock held during a slow DB call).

### Further evidence

1. Group BLOCKED threads by the lock address `waiting to lock <0x...>`; find the thread that shows `- locked <0x...>` for that address.
2. Look at the **holder's stack**: is it computing, doing I/O (socket read, DB call), waiting on another lock (possible deadlock chain), or in GC-related safepoints?
3. Take **several dumps** seconds apart: does the holder change (contention with progress) or stay the same (stuck)?
4. Check the JVM's deadlock detection section at the end of the dump.
5. **JFR** `jdk.JavaMonitorEnter` events: which monitors, how long threads wait, which code.
6. Correlate with metrics: latency, thread pool saturation, dependency latency at the same time.

### Typical findings and fixes

| Finding | Fix |
|---|---|
| Lock held during remote I/O | Move I/O outside the lock; use async refresh |
| Global `synchronized` on a hot path (singleton, cache, logger) | Concurrent data structures, finer-grained locks, lock striping, immutable snapshots |
| Legacy synchronized collections (`Hashtable`, `Collections.synchronizedMap`) | `ConcurrentHashMap` |
| Synchronous logging appender contention | Async appenders |
| Deadlock | Consistent lock ordering, timeouts with `tryLock` |
| Class initialisation lock (static initialiser doing slow work) | Move slow work out of static init |

## Q35. Database CPU is low, but queries are slow. How would you distinguish lock waits, I/O delays, network overhead, and connection acquisition delays?

### Split the "query time" the application sees

```text
App-observed time = connection acquisition (pool) + network round trips
                  + DB time (waiting for locks / I/O / CPU) + result transfer + mapping
```

### Evidence for each

| Cause | Evidence |
|---|---|
| **Connection acquisition delay** | Hikari `acquire` time and pending threads high; trace shows a gap before the query span; DB itself idle |
| **Lock waits** | DB wait events (`Lock:transactionid`, `Lock:tuple` in PostgreSQL), `pg_locks` joined with `pg_stat_activity` showing blockers, long transactions holding locks, deadlock logs |
| **I/O delays** | Wait events `IO:DataFileRead`, high read latency and IOPS at storage limits (cloud volume throttling, burst credits exhausted), low buffer cache hit ratio, `EXPLAIN (ANALYZE, BUFFERS)` showing many reads |
| **Network overhead** | Many small queries (N+1) each paying RTT; large result sets; cross-region/zone DB access; TLS handshakes per connection; app-side span much longer than DB-side execution time |
| **Client-side processing** | DB reports fast execution, but app span is long: result mapping, Hibernate dirty checking on thousands of entities, fetch size too small (many round trips per result set) |

### Tools

```sql
-- who is waiting on what (PostgreSQL)
SELECT a.pid, a.wait_event_type, a.wait_event, a.state, now() - a.query_start AS age,
       pg_blocking_pids(a.pid) AS blocked_by, left(a.query, 80) AS query
FROM pg_stat_activity a
WHERE a.state <> 'idle' ORDER BY age DESC;
```

- `pg_stat_statements` mean/total time vs calls; `auto_explain` for slow queries.
- Cloud DB tools (Performance Insights/Database Insights) show load broken down by wait type.
- Compare **DB-side execution time** with **app-side span time**: the difference is network + pool + driver + mapping.

### Example

DB CPU at 15% but checkout queries took 2 s. Performance Insights showed most load in `Lock:transactionid`; a nightly job updated `inventory` rows in one huge transaction, blocking checkout updates. Fix: batch commits of 500 rows and `lock_timeout` on the job.

## Q36. The same SQL is fast when executed manually but slow through Hibernate. What differences would you investigate?

| Difference | Explanation | Check |
|---|---|---|
| **Bind parameters vs literals** | Manual query uses literals; app uses prepared statements. PostgreSQL may switch to a **generic plan** after 5 executions, bad for skewed data | Run `PREPARE`/`EXECUTE` manually; `plan_cache_mode`; check `EXPLAIN` with parameters |
| **Parameter types** | Type mismatch (e.g. `varchar` column vs `text`/`bytea`/`numeric` parameter, or SQL Server `nvarchar` vs `varchar`) prevents index use | Logged bind types; Hibernate type mappings; JDBC `sendStringParametersAsUnicode` (SQL Server) |
| **It's not the same SQL** | Hibernate adds joins (eager fetching), different column lists, `ORDER BY`, pagination with `DISTINCT`, or in-memory pagination warnings (`HHH90003004`) | Log the actual SQL (`org.hibernate.SQL`, datasource-proxy/p6spy) |
| **Many queries, not one** | N+1 lazy loading after the main query | Count statements per request (Hibernate statistics, datasource-micrometer) |
| **Fetch size / result size** | JDBC default fetch size; streaming vs loading all rows; large result sets materialised as entities | `hibernate.jdbc.fetch_size`, DTO projections |
| **Entity processing cost** | Hydrating thousands of entities, dirty checking at flush, first-level cache growth | Profiling; read-only queries (`@Transactional(readOnly = true)`, `setReadOnly`) |
| **Auto-flush before query** | Hibernate flushes pending changes before running a query in the same session | Flush logs; transaction scope |
| **Transaction/session settings** | Isolation level, `autocommit`, session variables, search path, statement timeout differ from the manual session | Compare connection settings |
| **Locking** | App transaction holds locks or waits for them; manual test runs alone | Lock waits during app runs |
| **Connection pool wait** | Time includes acquiring a connection | Hikari metrics |
| **Warm vs cold cache** | Manual run after the data is cached | Run both cold/warm |

### Approach

1. Capture the exact SQL **and parameter values/types** from the application.
2. Reproduce with a prepared statement in `psql` (`PREPARE ... EXECUTE` multiple times) and `EXPLAIN (ANALYZE, BUFFERS)`.
3. Count statements and time per request in the app; profile entity hydration.

### Example

A search by `account_number` took 5 ms in DBeaver and 1.2 s via JPA. The entity mapped the column as `Long` while the DB column was `varchar`: PostgreSQL cast the column (`account_number::bigint = $1`), skipping the index. Fixed the mapping to `String`.

## Q37. Database connections increase even though traffic remains stable. Which application behaviors or configuration changes would you examine?

| Area | What to examine |
|---|---|
| **Pool configuration** | `maximumPoolSize`/`minimumIdle` changed; new deployments with bigger pools; multiple pools per app (several `DataSource` beans, per-tenant pools) |
| **Number of instances** | HPA scaled out (more pods × pool size), duplicate deployments (old and new versions running), batch jobs/CronJobs starting their own pools |
| **Connection leaks** | Connections not returned (Q24): active count grows, leak-detection logs |
| **Long transactions** | Transactions spanning remote calls or user think-time hold connections longer; more connections needed at the same traffic |
| **Slow queries/locks** | Holding time increases → more concurrent connections for the same request rate (Little's law) |
| **Connections created outside the pool** | `DriverManager.getConnection`, libraries/tools creating their own connections, migration tools left running |
| **Idle connection handling** | `idleTimeout`/`maxLifetime` misconfigured; proxies/firewalls killing idle connections causing reconnect churn; DB-side `idle_in_transaction_session_timeout` absent |
| **Retries** | Retry storms opening extra connections |
| **Reactive/R2DBC or virtual threads** | Virtual threads remove the natural limit of platform threads; without a bounded pool or semaphore, concurrency to the DB can grow |
| **Other clients** | Reporting tools, BI dashboards, admin sessions, monitoring queries |

### Investigation

```sql
SELECT application_name, client_addr, state, count(*)
FROM pg_stat_activity GROUP BY 1, 2, 3 ORDER BY 4 DESC;
```

Set `spring.datasource.hikari.pool-name` and the JDBC `ApplicationName` property per service so DB sessions are attributable. Compare connection counts per client over time with deployment history.

## Q38. Identical application code works in one region but fails intermittently in another. How would you compare the environments and dependencies?

### Compare systematically

| Area | Differences to check |
|---|---|
| **Deployment** | Image digests, config/flags, secrets versions, replica counts, resource limits, JVM flags |
| **Dependencies** | Endpoints used (regional vs global), versions of dependent services, database replicas (replication lag), cache cluster state, Kafka cluster config |
| **Network** | Latency to dependencies (cross-region calls), DNS resolution (different records, TTLs, resolvers), MTU/packet loss, NAT gateway port exhaustion, firewall/WAF rules, IP allow-lists at partners |
| **Data** | Region-specific data (formats, encodings, larger volumes), time zone and locale settings |
| **Quotas and limits** | Cloud service quotas, API rate limits per region, instance types or CPU architectures available |
| **Certificates and time** | Expiring certificates in one region, clock skew (NTP issues) affecting JWT validation or signatures |
| **Third parties** | Regional endpoints of providers with different behaviour or outages |
| **Infrastructure versions** | Kubernetes/node OS versions, sidecar/mesh versions, load balancer settings (idle timeouts) |

### Method

- Slice metrics, errors and traces **by region** (labels), and by zone/node within the failing region.
- Diff configuration and infrastructure as code (`terraform plan`/GitOps diffs) between regions.
- Inspect failing requests' traces: which span fails in the failing region only.
- Run the same synthetic checks in both regions, including from inside the cluster (DNS, connectivity, latency).

### Example

`eu-central-1` had intermittent `401` errors from the token validation. Traces showed failures only on some nodes; those nodes had 4 s clock skew (broken NTP config in a new node image), causing JWTs to be "not yet valid". Fixed the node image and added a small allowed clock skew in the validator.

## Q39. Users report failures, but application logs contain no exceptions. How would you investigate using metrics, traces, infrastructure signals, and business outcomes?

### The failure may happen before, around, or after the application

| Where | Signals |
|---|---|
| **Before the app** (DNS, CDN, WAF, load balancer, ingress, gateway, auth service) | LB/CDN logs and metrics (4xx/5xx generated by them, e.g. 502/504/403), WAF block logs, TLS errors, rate limiting (429) at the gateway |
| **In the app, without exceptions** | Error responses returned deliberately (4xx/5xx without logging), timeouts at clients, business rule rejections logged at DEBUG, swallowed exceptions (`catch` without logging) |
| **After the app** | Async processing failures in consumers, partner failures, notifications not delivered |
| **Client side** | Mobile/web errors (RUM, crash reporting), client timeouts shorter than server processing, CORS errors, app version bugs |

### Steps

1. **Get concrete examples** from users: time, user ID, action, error message, request ID.
2. **Metrics**: HTTP status distribution at the edge vs at the app (difference = edge failures), latency vs client timeouts, business outcome metrics (Q29).
3. **Traces** for affected users' requests: where did they end? Did they reach the app?
4. **Infrastructure**: pod restarts, readiness flaps, node issues, network errors, DNS failures, certificate expiry.
5. **Business outcomes**: are operations actually failing (orders not created), or is the UI showing errors for successful operations?
6. **Code review** for swallowed exceptions and error responses without logs; add structured logging of rejected requests with reasons.

### Example

Users saw "Payment failed" while logs were clean. Edge metrics showed 504s from the API gateway with a 10 s timeout; the payment service took 12 s for some card networks and completed successfully. Users retried and were charged twice where idempotency keys weren't sent by the old app version. Fixes: async payment status flow (202 + polling), aligned timeouts, idempotency enforced server-side for all clients.

## Q40. How would you handle a production incident from initial triage and mitigation through root-cause analysis, verification, and prevention of recurrence?

### 1. Detect and declare

- Alert fires or users report. On-call acknowledges, assesses **impact** (who is affected, how badly) and declares an incident with a **severity** level.
- Open an incident channel; assign roles for larger incidents: **incident commander** (coordinates), **operations lead** (hands-on), **communications lead** (stakeholders, status page), scribe.

### 2. Triage: what's broken and since when?

- Scope by service, endpoint, region, customer segment; check recent changes (deployments, config, flags, infrastructure, dependencies).
- Form hypotheses from dashboards, traces and logs; avoid many people changing things at once.

### 3. Mitigate first (restore service, then understand)

| Mitigation | When |
|---|---|
| Roll back the recent deployment/config | Change correlates with the start |
| Disable a feature flag | New feature implicated |
| Fail over (region, DB replica) | Infrastructure/regional problem |
| Scale out / shed load / rate limit | Capacity problem |
| Open circuit breakers / degrade gracefully | Failing dependency |
| Block abusive traffic | Attack or bad client |

Capture evidence (dumps, logs, metrics snapshots) **before** restarting things, when possible.

### 4. Communicate

Regular updates at fixed intervals (e.g. every 30 minutes) to stakeholders and the status page: impact, what's being done, next update time. State uncertainty honestly.

### 5. Verify recovery

Metrics back to normal (SLIs, business outcomes), backlog processed (queues drained), data consistency checked (reconciliation for financial data), customers' failed operations identified for follow-up (refunds, retries).

### 6. Root-cause analysis (blameless post-incident review)

- Timeline (detection, actions, recovery), impact numbers.
- Causes: the trigger **and** contributing factors (why did tests miss it, why did detection take 20 minutes, why did rollback take long). Techniques: 5 whys, causal factor analysis.
- Blameless: focus on systems and processes, not individuals.

### 7. Prevent recurrence

Action items with owners and due dates, prioritised: code fixes, tests that reproduce the issue, better alerts (earlier detection), runbook updates, safer deployment practices (canary, automated rollback), capacity changes, chaos/game-day exercises. Track completion; review trends across incidents.

### Example summary

Payments failed for 25 minutes after a config change lowered the card-network connection pool. Detection via SLO burn alert in 4 minutes; mitigation by config rollback at minute 18; post-incident actions: config changes go through the canary pipeline, alert on pool saturation, and a load test of the connection settings in staging.
