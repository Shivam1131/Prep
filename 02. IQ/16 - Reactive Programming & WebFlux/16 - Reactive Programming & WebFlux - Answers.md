# Java Interview Answers

**Category 16: Reactive Programming & WebFlux (15 Questions)**

# Questions

This set has **15 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic — reactive fundamentals

**Q1.** What is reactive programming in Java, and what problems does it address?

**Q2.** What is `Flux`, and what kinds of results or events can it represent?

**Q3.** How does asynchronous programming differ from reactive programming?

**Q4.** How does Spring WebFlux’s execution model differ from traditional Spring MVC?

**Q5.** What role does `WebClient` play in reactive HTTP communication?

## Intermediate — execution and backpressure

**Q6.** How does `CompletableFuture` differ from Reactive Streams in the way it represents and coordinates results?

**Q7.** What is backpressure, and why does it matter when producers generate data faster than consumers can process it?

**Q8.** Which backpressure strategies would you consider, and what are their trade-offs?

**Q9.** How can blocking operations undermine a reactive application’s throughput?

**Q10.** Does using `WebClient` automatically make an entire request-processing flow non-blocking? How would you assess the complete flow?

## Advanced — architecture and production scenarios

**Q11.** When would you choose WebFlux over Spring MVC, and when could that choice make the application more complex or slower?

**Q12.** How would you choose between `CompletableFuture`, `@Async`, a message queue, and reactive programming for a business operation?

**Q13.** A reactive endpoint calls a blocking database driver or third-party SDK. How would you handle that dependency and evaluate whether the reactive approach remains worthwhile?

**Q14.** A downstream consumer becomes persistently slower than the incoming event rate. How would you prevent unbounded buffering while defining what happens to excess work?

**Q15.** A WebFlux service performs poorly under load despite being described as “non-blocking.” How would you investigate blocking calls, downstream capacity, and backpressure behavior?

---

# Part 1: Basic — Reactive Fundamentals

Versions used in this file: **Project Reactor 3.7/3.8**, **Spring WebFlux 6.x** (Spring Boot 3.x) and **7.x** (Spring Boot 4.x), **Reactor Netty** as the default server, **R2DBC** for reactive SQL, and **Java 21+** (virtual threads are compared where relevant). Running example: an order service that calls a pricing service and a stock service.

## Q1. What is reactive programming in Java, and what problems does it address?

### The idea in one line

**Reactive programming** means writing code as a **pipeline that reacts to data and events as they arrive** (asynchronously), instead of a thread asking for a value and **waiting** for it. The pipeline is declared first and runs only when someone subscribes.

```java
Flux<OrderView> orders = orderRepository.findByCustomerId(customerId)   // R2DBC: async rows
        .filter(o -> o.status() != Status.CANCELLED)
        .flatMap(o -> pricingClient.price(o.id())                     // async HTTP calls
                                   .map(p -> OrderView.of(o, p)), 8)  // at most 8 at once
        .timeout(Duration.ofSeconds(2));
// nothing has run yet; WebFlux subscribes when it writes the HTTP response
```

### The standard behind it: Reactive Streams

Java's reactive libraries share one small specification (also in the JDK as `java.util.concurrent.Flow` since Java 9):

| Interface | Role |
|---|---|
| `Publisher<T>` | Produces items: `subscribe(Subscriber)` |
| `Subscriber<T>` | Receives `onSubscribe`, `onNext(item)`, then `onError(e)` **or** `onComplete()` |
| `Subscription` | The link: `request(n)` asks for **n more items** (backpressure), `cancel()` stops |
| `Processor<T,R>` | Both subscriber and publisher |

Implementations: **Project Reactor** (`Mono`, `Flux`; used by Spring), RxJava, Akka Streams, SmallRye Mutiny (Quarkus).

### Problems it addresses

| Problem in the thread-per-request model | Reactive answer |
|---|---|
| Each request holds a thread while **waiting** on I/O (DB, HTTP). 10,000 slow concurrent calls need 10,000 threads (memory, context switching) | A **few event-loop threads** serve many requests; while waiting, the thread handles other work |
| Combining several async results (call A and B in parallel, then C) with callbacks becomes "callback hell" | **Composable operators**: `zip`, `flatMap`, `merge`, `timeout`, `retryWhen` |
| Fast producers overwhelming slow consumers (memory blow-up) | **Backpressure**: consumers say how much they can take (`request(n)`) |
| Streams of events (live prices, SSE, Kafka) don't fit request/response | `Flux` models infinite streams naturally |
| Cancellation is hard to propagate | Cancelling a subscription cancels upstream work (HTTP requests are aborted) |

### What it costs

Harder debugging (stack traces show operator internals), a different style that's hard to learn, **everything in the chain must be non-blocking**, and ThreadLocal-based features (MDC, security context, `@Transactional`) need reactive equivalents. Since **Java 21 virtual threads**, the "too many threads" argument is much weaker for request/response services (Q11).

## Q2. What is `Flux`, and what kinds of results or events can it represent?

### Meaning

`Flux<T>` is Reactor's `Publisher` that emits **0 to N items**, followed by **either** a completion signal **or** an error signal. `Mono<T>` is the special case for **0 or 1** item.

```text
Flux:  --a--b--c--d--|        4 items, then complete
       --a--b--X              2 items, then error X (no more items after an error)
       --|                    empty: completes without items
       --a--b--c--d--e-- ...  infinite (never completes)
Mono:  --a|   or   --|   or   --X
```

### What it can represent

| Kind | Example |
|---|---|
| A **finite collection** produced asynchronously | Rows from R2DBC `findAll()`, items of a paginated API fetched page by page |
| An **infinite stream of events** | Stock prices, sensor readings, Kafka records (Reactor Kafka), `Flux.interval` ticks |
| **Server-Sent Events / WebSocket** messages | `Flux<ServerSentEvent<Price>>` returned from a controller |
| **Chunks of data** | `Flux<DataBuffer>` for streaming file upload/download without loading it into memory |
| Results of **many async calls** | `Flux.fromIterable(ids).flatMap(client::fetch)` |
| Progress or status updates | `Flux<JobProgress>` |

### Creating and using

```java
Flux<Integer> numbers  = Flux.just(1, 2, 3);
Flux<String>  fromList = Flux.fromIterable(List.of("a", "b"));
Flux<Long>    ticks    = Flux.interval(Duration.ofSeconds(1));       // infinite
Flux<Product> products = productRepository.findAll();                 // R2DBC

products.filter(Product::active)
        .map(ProductView::from)
        .take(20)                       // cancels upstream after 20 items
        .subscribe(view -> log.info("{}", view),
                   error -> log.error("failed", error),
                   () -> log.info("done"));
```

### Key properties

- **Lazy**: nothing happens until `subscribe()` (in WebFlux, the framework subscribes).
- Usually **cold**: each subscriber triggers the work again (a new DB query). **Hot** fluxes (`Sinks.many()`, `share()`) broadcast the same events to all subscribers.
- **Error is terminal**: after `onError` no more items arrive; handle with `onErrorResume`, `onErrorReturn`, `retryWhen`.
- `collectList()` turns a `Flux<T>` into `Mono<List<T>>` (use carefully on large streams).

## Q3. How does asynchronous programming differ from reactive programming?

| | **Asynchronous programming** | **Reactive programming** |
|---|---|---|
| Core idea | Start work **without waiting**; get the result later (callback, future) | Declare a **pipeline over a stream** of async signals, with flow control |
| Typical Java tools | `CompletableFuture`, `@Async`, `ExecutorService`, callbacks | Reactor `Flux`/`Mono`, RxJava, `Flow` API |
| Number of results | Usually **one** result per task | **0..N**, possibly infinite |
| Execution | **Eager**: the task starts when submitted | **Lazy**: nothing runs until subscription |
| Backpressure | **No**: the producer can't be slowed by the consumer | **Yes**: `request(n)` |
| Cancellation | Limited (`cancel` often doesn't stop the running work) | Propagates upstream through the whole chain |
| Composition | `thenApply`, `thenCompose`, `allOf` | Rich operators: `zip`, `merge`, `window`, `buffer`, `retryWhen`, `timeout`, `limitRate` |
| Threads | Often a thread **per task** (pool) that may still block inside | Built for **non-blocking I/O** on few threads |

### Example of the same task

```java
// Asynchronous: two calls in parallel, one result each
CompletableFuture<Price> price = CompletableFuture.supplyAsync(() -> pricing.get(id), pool);
CompletableFuture<Stock> stock = CompletableFuture.supplyAsync(() -> stocks.get(id), pool);
ProductView view = price.thenCombine(stock, ProductView::new).join();
// each supplyAsync task still BLOCKS a pool thread during its HTTP call

// Reactive: non-blocking clients, nothing blocks, cancellable, with timeout
Mono<ProductView> viewMono = Mono.zip(pricingClient.get(id), stockClient.get(id))
        .map(t -> new ProductView(t.getT1(), t.getT2()))
        .timeout(Duration.ofMillis(500));
```

### Summary

**All reactive code is asynchronous, but not all asynchronous code is reactive.** Reactive adds stream semantics, laziness, backpressure and cancellation on top of asynchrony.

## Q4. How does Spring WebFlux's execution model differ from traditional Spring MVC?

### Spring MVC: thread per request

```text
Tomcat thread pool (200 threads by default)
request 1 -> thread-1: controller -> service -> JDBC query (thread WAITS 50 ms) -> response
request 2 -> thread-2: ...
request 201 -> waits in the queue until a thread is free
```

- Built on the **Servlet API**; **blocking I/O**: a thread is busy for the whole request, including time spent waiting for the database or a remote service.
- Simple, sequential code; ThreadLocal context (security, transactions, MDC) just works.
- With **Java 21 virtual threads** (`spring.threads.virtual.enabled=true`), each request gets a cheap virtual thread, so waiting no longer pins a scarce platform thread.

### WebFlux: event loop, non-blocking

```text
Reactor Netty event loop: a few threads (about one per CPU core: reactor-http-nio-1..N)
request 1 -> loop-1: controller returns Mono -> R2DBC query sent -> loop-1 is FREE
request 2 -> loop-1: ...                                          (handles others)
DB response arrives -> loop-1 continues the pipeline of request 1 -> writes response
```

- Built on **Reactive Streams**; runs on Netty (default), or Servlet 3.1+ containers in non-blocking mode (Tomcat, Jetty, Undertow).
- Handlers return `Mono`/`Flux`; the framework subscribes and writes the response as signals arrive.
- A few threads handle **many concurrent connections**, as long as **no code blocks** an event-loop thread.
- **Backpressure** between the network and your code (e.g. streaming responses).

### Side by side

| | Spring MVC | Spring WebFlux |
|---|---|---|
| API | Servlet, blocking | Reactive Streams, non-blocking |
| Threads | One per request (platform or virtual) | Few event-loop threads + `boundedElastic` for blocking work |
| Return types | `T`, `ResponseEntity<T>` (also async types) | `Mono<T>`, `Flux<T>` |
| Data access | JDBC, JPA (blocking) | R2DBC, reactive MongoDB/Redis/Cassandra drivers |
| HTTP client | `RestClient` (or `WebClient` used blocking) | `WebClient` |
| Context | `ThreadLocal` (SecurityContextHolder, MDC, `@Transactional`) | Reactor **Context** (`ReactiveSecurityContextHolder`, reactive transactions) |
| Programming styles | Annotated controllers | Annotated controllers **or** functional routes (`RouterFunction`) |
| Debugging | Simple stack traces | Assembly tracing, `checkpoint()`, `log()` |

```java
// The same endpoint in WebFlux
@GetMapping("/orders/{id}")
public Mono<OrderView> get(@PathVariable Long id) {
    return orderService.find(id)                              // Mono<Order>, R2DBC
            .switchIfEmpty(Mono.error(new OrderNotFoundException(id)))
            .map(OrderView::from);
}
```

If both `spring-boot-starter-web` and `spring-boot-starter-webflux` are on the classpath, Spring Boot configures **Spring MVC**; `WebClient` can still be used inside an MVC application.

## Q5. What role does `WebClient` play in reactive HTTP communication?

### Meaning

`WebClient` is Spring's **non-blocking, reactive HTTP client** (`spring-webflux`). Requests return `Mono`/`Flux`; no thread waits for the response. By default it runs on **Reactor Netty**'s HTTP client (also supports Jetty, Apache HttpClient 5 and the JDK `HttpClient` connectors).

### Example

```java
@Configuration
class ClientConfig {
    @Bean
    WebClient pricingWebClient(WebClient.Builder builder) {
        HttpClient http = HttpClient.create()
                .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 1_000)
                .responseTimeout(Duration.ofSeconds(2));
        return builder.baseUrl("https://pricing.internal")
                .clientConnector(new ReactorClientHttpConnector(http))
                .build();
    }
}

@Component
class PricingClient {
    private final WebClient web;
    PricingClient(WebClient pricingWebClient) { this.web = pricingWebClient; }

    Mono<Price> price(Long productId) {
        return web.get().uri("/prices/{id}", productId)
                .retrieve()
                .onStatus(s -> s.value() == 404, r -> Mono.empty())
                .bodyToMono(Price.class)
                .timeout(Duration.ofMillis(800))
                .retryWhen(Retry.backoff(2, Duration.ofMillis(100))
                        .filter(e -> e instanceof WebClientRequestException));
    }

    Flux<Price> stream() {                                   // SSE / streaming JSON
        return web.get().uri("/prices/stream")
                .accept(MediaType.TEXT_EVENT_STREAM)
                .retrieve()
                .bodyToFlux(Price.class);
    }
}
```

### What it provides

| Capability | Detail |
|---|---|
| Non-blocking calls | Thousands of concurrent outbound calls on a few threads |
| Composition | `Mono.zip(a, b)` for parallel calls; `flatMap` with a concurrency limit for fan-out |
| Streaming | `bodyToFlux` for SSE, NDJSON, large downloads as `Flux<DataBuffer>` |
| Backpressure | Reading the response body respects downstream demand |
| Cancellation | Cancelling the subscription aborts the HTTP request |
| Filters | `ExchangeFilterFunction` for auth headers, logging, metrics, OAuth2 client tokens |
| Observability | Micrometer observations and tracing headers built in (when using the Boot-provided builder) |
| HTTP interfaces | `@HttpExchange` interfaces backed by `WebClient` (reactive) or `RestClient` (blocking) |

### WebClient vs RestClient vs RestTemplate

- **`WebClient`**: reactive apps, or MVC apps that need streaming or massive fan-out.
- **`RestClient`** (Spring 6.1+): the modern **blocking** client for MVC; pairs well with virtual threads.
- **`RestTemplate`**: deprecated as of Spring Framework 7.1 in favour of `RestClient`.

Calling `.block()` on `WebClient` inside a reactive pipeline defeats its purpose (Q9, Q10).

# Part 2: Intermediate — Execution and Backpressure

## Q6. How does `CompletableFuture` differ from Reactive Streams in the way it represents and coordinates results?

| Point | `CompletableFuture<T>` | Reactive Streams (`Mono`/`Flux`) |
|---|---|---|
| Results | **Exactly one** value or one exception | `Mono`: 0..1; `Flux`: **0..N**, possibly infinite |
| Start | **Eager**: work starts when created (`supplyAsync`) | **Lazy**: starts on `subscribe()`; can be re-subscribed (cold) |
| Who drives the flow | Producer pushes the single result when ready | Consumer **pulls demand** (`request(n)`), producer pushes up to that |
| Backpressure | None | Built in |
| Cancellation | `cancel()` completes the future exceptionally but usually **doesn't stop** the running task | `cancel()` propagates **upstream**: HTTP calls aborted, DB cursors closed |
| Re-execution / retry | Must create a new future yourself | `retry()`, `retryWhen(Retry.backoff(...))` re-subscribe to the source |
| Timeouts | `orTimeout`, `completeOnTimeout` (Java 9+) | `timeout()`, with fallback publisher |
| Combining | `thenCombine`, `allOf`, `anyOf`, `thenCompose` | `zip`, `merge`, `concat`, `flatMap` (with concurrency limit), `switchMap`, `window`, `buffer` |
| Threading | Runs on a pool (common `ForkJoinPool` by default: a common mistake) | Runs on the subscribing thread unless told otherwise (`publishOn`, `subscribeOn`) |
| Errors | `exceptionally`, `handle` | `onErrorResume`, `onErrorMap`, `doOnError`; errors are terminal signals |
| Context | ThreadLocals don't follow across stages automatically | Reactor `Context` travels with the subscription |

### Coordinating three calls

```java
// CompletableFuture: blocking clients wrapped on a dedicated pool
CompletableFuture<Customer> c = supplyAsync(() -> customerApi.get(id), ioPool);
CompletableFuture<List<Order>> o = supplyAsync(() -> orderApi.list(id), ioPool);
CompletableFuture<Dashboard> d = c.thenCombine(o, Dashboard::new)
        .orTimeout(2, TimeUnit.SECONDS);

// Reactor: non-blocking clients, lazy, cancellable
Mono<Dashboard> dm = Mono.zip(customerClient.get(id), orderClient.list(id).collectList())
        .map(t -> new Dashboard(t.getT1(), t.getT2()))
        .timeout(Duration.ofSeconds(2));    // on timeout both HTTP calls are cancelled
```

### Bridging

```java
Mono<Price> m = Mono.fromFuture(() -> legacyClient.priceAsync(id));  // lazy supplier form
CompletableFuture<Price> f = priceMono.toFuture();
```

Use `Mono.fromFuture(Supplier)` (not the eager `fromFuture(future)`) to keep laziness.

## Q7. What is backpressure, and why does it matter when producers generate data faster than consumers can process it?

### Meaning

**Backpressure** is a feedback mechanism: the **consumer tells the producer how much data it can handle**, so the producer doesn't overwhelm it. In Reactive Streams it is the `Subscription.request(n)` call.

```text
Producer (Kafka / DB cursor / feed) --- items ---> Consumer (writes to a slow API)
          <--- request(32) ----------------------
  sends at most 32 items, then waits for more demand
          <--- request(32) ----------------------  (after processing some)
```

### Why it matters

Without backpressure, a producer emitting 10,000 events/s into a consumer that handles 2,000/s must put the difference **somewhere**:

| Where excess goes | Consequence |
|---|---|
| Unbounded in-memory queue | Memory grows by 8,000 items/s → GC pressure → `OutOfMemoryError` |
| Thread pool queue | Same, plus latency grows without limit (items wait minutes) |
| Dropped silently | Data loss without anyone deciding it |
| Downstream system | It gets overloaded and fails, causing retries and cascading failure |

Backpressure makes the mismatch **explicit**: either the producer slows down (if it can), or the system applies a **chosen strategy** for excess (Q8).

### In Reactor

```java
Flux.range(1, 1_000_000)
    .doOnRequest(n -> log.info("requested {}", n))
    .limitRate(100)                 // request in batches of 100 (replenish at 75%)
    .flatMap(this::slowCall, 8)     // at most 8 concurrent calls -> limits demand
    .subscribe();
```

- Operators propagate demand: `flatMap(f, 8)` requests only as much as 8 in-flight calls allow.
- Sources that **can** slow down: DB cursors (R2DBC fetches more rows on demand), Reactor Kafka (pauses partitions), file reading, HTTP streaming over TCP (TCP flow control propagates to the sender).
- Sources that **can't**: user clicks, market data feeds, `Flux.interval` (fails with `OverflowException` if downstream can't keep up), webhooks. For these, a strategy is required.

Backpressure only works **end to end** if every stage respects demand; a hand-written `Flux.create` that ignores `requested()` or a blocking queue in the middle breaks it.

## Q8. Which backpressure strategies would you consider, and what are their trade-offs?

| Strategy | Reactor operator | Behaviour | Trade-off / use when |
|---|---|---|---|
| **Slow the producer** (true backpressure) | Natural with `request(n)`; `limitRate`, `flatMap` concurrency | Producer emits only what's requested | **Best** when the source can pause (DB, Kafka, files); latency grows at the source instead of memory |
| **Bounded buffer** | `onBackpressureBuffer(10_000, BufferOverflowStrategy.DROP_OLDEST)` | Absorb short bursts | Memory bounded; must decide overflow: error, drop oldest, drop latest |
| **Unbounded buffer** | `onBackpressureBuffer()` | Keep everything | Only if bursts are provably short; otherwise OOM. Avoid |
| **Drop new items** | `onBackpressureDrop(item -> metrics.dropped())` | Ignore items while the consumer is busy | Data loss; fine for telemetry, UI refresh, sampling |
| **Keep latest** | `onBackpressureLatest()` | Only the most recent item is delivered when demand returns | Prices, positions, dashboards: only the current value matters |
| **Fail fast** | `onBackpressureError()` | Signal `OverflowException` | Make the problem visible; let a supervisor decide |
| **Sample / throttle** | `sample(Duration.ofSeconds(1))`, `sampleFirst` | Emit at most one item per period | Reduces volume deliberately |
| **Batch** | `buffer(500)`, `bufferTimeout(500, Duration.ofMillis(200))` | Process in groups | Higher throughput (bulk inserts), more latency per item |
| **Shed load at the edge** | Rate limiter (Resilience4j, gateway), HTTP 429/503 | Reject excess requests | Keeps the service healthy; clients must retry with backoff |
| **Spill to durable storage** | Write to Kafka/queue/table, process later | Decouple rates | Durable, scales consumers; adds infrastructure and eventual consistency |
| **Scale the consumer** | More partitions/instances, more concurrency | Raise capacity | Costs money; downstream limits may still apply |

### Example: a market-data feed to a slow UI websocket

```java
Flux<Quote> perClient = quoteFeed                       // hot, can't be slowed
        .filter(q -> client.watches(q.symbol()))
        .onBackpressureLatest();                        // UI only needs the newest quote
```

### Example: events that must not be lost

```java
kafkaReceiver.receive()  // Reactor Kafka: pauses on low demand
        .flatMap(rec -> process(rec).thenReturn(rec), 16)
        .concatMap(rec -> rec.receiverOffset().commit().thenReturn(rec))
        .subscribe();
```

### How to choose

Ask: **Can the source wait? Can items be lost? Does only the latest matter? How long are bursts?** Then pick the strategy and **record metrics** (buffer size, dropped count) so the choice is observable (Q14).

## Q9. How can blocking operations undermine a reactive application's throughput?

### Why it hurts so much

WebFlux runs on **few event-loop threads** (about one per CPU core). Each thread multiplexes thousands of requests. If code blocks one of them, **every request assigned to that loop stops**:

```text
8-core machine -> 8 event-loop threads
Each blocking JDBC call takes 50 ms on an event-loop thread
Max throughput ≈ 8 threads × (1000 ms / 50 ms) = 160 requests/s for the WHOLE service
(Spring MVC with 200 threads would handle ~4,000/s for the same blocking call)
```

Blocking in WebFlux is **worse** than blocking in MVC, because there are far fewer threads.

### Common blocking calls hiding in reactive code

| Blocking call | Reactive alternative |
|---|---|
| JDBC / JPA repositories | R2DBC (Spring Data R2DBC), or offload (Q13) |
| `RestTemplate`, `RestClient`, blocking SDKs (AWS SDK v1, some payment SDKs) | `WebClient`, async SDKs (AWS SDK v2 async clients) |
| `mono.block()`, `flux.toIterable()`, `future.get()` inside a pipeline | Compose with `flatMap`, `zip` |
| `Thread.sleep` | `delayElements`, `Mono.delay` |
| File I/O (`Files.readAllBytes`), `InputStream` | `DataBufferUtils.read`, offload to `boundedElastic` |
| `synchronized` blocks / locks held across slow work, `BlockingQueue.take()` | Non-blocking structures, `Sinks` |
| Logging appenders writing synchronously to slow disks | Async appenders |
| DNS resolution with the JDK resolver | Reactor Netty's non-blocking DNS resolver (default) |
| `UUID.randomUUID()` on low-entropy systems, crypto key generation | Pre-generate or offload |

### Symptoms

- Throughput plateaus at a low number while CPU is low.
- Latency rises for **all** endpoints, including ones that do nothing slow.
- Thread dumps show `reactor-http-nio-*` threads in `RUNNABLE` socket reads or `WAITING` on locks/futures.

### Detection

```java
// Test or dev profile: BlockHound fails when blocking calls run on non-blocking threads
BlockHound.install();                    // reactor-tools / blockhound dependency
```

BlockHound throws `BlockingOperationError` with the stack trace of the offending call. Also: Reactor's `Schedulers` metrics, Netty event-loop pending tasks, JFR thread analysis.

### When blocking is unavoidable

Offload it: `Mono.fromCallable(blockingCall).subscribeOn(Schedulers.boundedElastic())`. That keeps the event loop free, but now throughput is limited by the bounded-elastic pool (default **10 × CPU cores** threads, with a queue of up to 100,000 tasks per thread), and you've rebuilt thread-per-request inside a reactive app (Q13).

## Q10. Does using `WebClient` automatically make an entire request-processing flow non-blocking? How would you assess the complete flow?

**No.** `WebClient` makes **that HTTP call** non-blocking. The flow is non-blocking only if **every step** between the incoming request and the response is non-blocking, and nobody calls `.block()`.

### Ways a flow stays blocking despite `WebClient`

```java
// 1. Blocking on the result (in MVC, or worse, inside a WebFlux handler)
Price p = webClient.get().uri("/price/{id}", id).retrieve()
        .bodyToMono(Price.class).block();          // thread waits: same as RestTemplate

// 2. Other steps block
return webClient.get()...bodyToMono(Price.class)
        .map(price -> {
            Order o = orderJpaRepository.findById(id).orElseThrow();   // JDBC: blocks loop
            auditService.writeToFile(o);                               // file I/O
            return OrderView.of(o, price);
        });
```

- In **Spring MVC**, using `WebClient` with `.block()` keeps the servlet thread waiting; you gain nothing over `RestClient` (except streaming). Returning `Mono` from an MVC controller frees the servlet thread (async servlet), but other blocking steps in the request still consume threads.
- Filters, interceptors, security (a blocking `UserDetailsService` or JDBC session store), serialization of huge objects, logging, and **connection pool limits** can all block or queue.

### How to assess the complete flow

1. **Map every step** of the request: inbound filters (security, rate limiting), controller, services, data access (R2DBC or JDBC?), outbound calls, caches (reactive Redis client or blocking?), messaging, logging, response writing.
2. **Check each library's model**: does the driver/SDK return `Publisher`/`CompletableFuture` backed by non-blocking I/O, or does it block internally?
3. **Run BlockHound** in integration tests and load tests to find blocking calls on event-loop threads.
4. **Search the code** for `.block()`, `.toFuture().get()`, `Thread.sleep`, `JdbcTemplate`, `RestTemplate`, `synchronized` in reactive paths (ArchUnit rules can enforce this).
5. **Thread analysis under load**: thread dumps/JFR: are `reactor-http-nio` threads ever waiting? How busy is `boundedElastic`?
6. **Check pool limits** that act as hidden queues: WebClient connection pool (`maxConnections`, pending acquire queue and timeout), R2DBC pool size, downstream rate limits.
7. **Load test** with realistic downstream latency (Toxiproxy/WireMock with delays): a truly non-blocking flow keeps a flat thread count and rising concurrency as latency rises; a blocking one hits a throughput ceiling.

### Example assessment result

| Step | Model | Action |
|---|---|---|
| Spring Security with JWT (reactive resource server) | Non-blocking | OK |
| `ProductRepository` (Spring Data JPA) | **Blocking** | Move to R2DBC, or offload on `boundedElastic` |
| Pricing call via `WebClient` | Non-blocking | Add timeout and concurrency limit |
| Fraud SDK (blocking HTTP inside) | **Blocking** | Offload with a dedicated bounded scheduler (Q13) |
| Logback console appender | Blocking writes | Async appender |

# Part 3: Advanced — Architecture and Production Scenarios

## Q11. When would you choose WebFlux over Spring MVC, and when could that choice make the application more complex or slower?

### Choose WebFlux when

| Situation | Why WebFlux helps |
|---|---|
| **Streaming** responses: SSE, WebSockets, live dashboards, large downloads/uploads processed chunk by chunk | `Flux` with backpressure is the natural model |
| **Very high concurrency of slow I/O**: API gateways, aggregators/BFFs fanning out to many services, proxies | Few threads handle tens of thousands of open connections; `zip`/`flatMap` compose fan-out with timeouts and cancellation |
| The **whole stack is non-blocking**: R2DBC/reactive Mongo/Redis/Cassandra, `WebClient`, Reactor Kafka | Benefits are real end to end |
| Event-processing pipelines with **flow control** (Kafka → transform → sink) | Backpressure and operators (`bufferTimeout`, `window`, `retryWhen`) |
| Spring Cloud Gateway | Built on WebFlux |

### Prefer Spring MVC when

| Situation | Why |
|---|---|
| Typical CRUD / business services on **JPA/JDBC** | No mature reactive JPA; offloading every call to `boundedElastic` gives you MVC with extra steps |
| Team mostly knows imperative Spring | Reactive learning curve, harder code reviews |
| Heavy use of ThreadLocal-based libraries (`@Transactional` with JPA, MDC logging, some SDKs) | Need reactive equivalents or context propagation |
| CPU-bound work | Reactive doesn't make computation faster |
| **Java 21+ available** | **Virtual threads** give MVC most of the scalability for blocking I/O with simple code: `spring.threads.virtual.enabled=true` |

### How WebFlux can make things more complex or slower

- **Blocking calls on event loops** collapse throughput (Q9).
- **Per-request overhead**: operator chains allocate objects; for low-concurrency, fast endpoints MVC is often equal or faster.
- **Debugging**: stack traces through operators; need `checkpoint()`, `Hooks.onOperatorDebug()` (dev only), or the `reactor-tools` agent.
- **Context**: security context, tracing and MDC require Reactor `Context` and Micrometer context propagation (`Hooks.enableAutomaticContextPropagation()`).
- **Transactions**: reactive transactions (`R2dbcTransactionManager`, `TransactionalOperator`) behave differently; no lazy-loading ORM.
- **Error handling and testing** are different (`StepVerifier`, virtual time).
- **Hidden queues**: connection pools and buffers still saturate; "non-blocking" doesn't mean "unlimited".
- Libraries: some ecosystems (JPA, many SDKs) are blocking; mixing models adds offloading code and risk.

### Decision rule I'd state

"Default to **Spring MVC with virtual threads** for business services on relational databases. Choose **WebFlux** where streaming, massive fan-out or gateway-style concurrency is the core requirement and the dependencies are non-blocking, and only if the team is ready to own the reactive model. Measure with a load test before committing."

## Q12. How would you choose between `CompletableFuture`, `@Async`, a message queue, and reactive programming for a business operation?

### What each one is

| Option | What it gives | Durability | Scope |
|---|---|---|---|
| **`CompletableFuture`** | Run and combine a few async tasks inside one request; get results back | **None** (in memory) | Same JVM, same request |
| **`@Async`** | Fire a method on another thread (Spring proxy); optionally returns `CompletableFuture` | **None**; lost on crash or restart | Same JVM, background |
| **Message queue / log** (Kafka, RabbitMQ, SQS) | Hand work to another process/service; retries, scaling, buffering | **Durable** | Across services, survives crashes |
| **Reactive** (`Mono`/`Flux`) | Non-blocking pipelines with backpressure, cancellation, streaming | None by itself (unless the source is durable, e.g. Reactor Kafka) | In-process I/O orchestration |

### Decision questions

1. **Does the caller need the result in this response?** Yes → `CompletableFuture` (parallel blocking calls, ideally with virtual threads) or reactive (non-blocking stack). No → background or queue.
2. **Must the work survive a crash/deploy?** Yes → **message queue** (with the transactional outbox for DB consistency). `@Async` and futures lose work.
3. **Is the work long-running or spiky?** → queue, so consumers process at their own pace (natural backpressure through the broker).
4. **Do other services need to react?** → events on Kafka.
5. **Is it a stream or massive fan-out with flow control?** → reactive.
6. **Is it a small "nice-to-have" side task** (warm a cache, send an analytics ping) where loss is acceptable? → `@Async` with a **bounded** executor.

### Example: placing an order

| Step | Choice | Reason |
|---|---|---|
| Fetch price and stock in parallel for the response | `CompletableFuture` with virtual threads (MVC) or `Mono.zip` (WebFlux) | Result needed now; parallel I/O |
| Save order + outbox event | One DB transaction | Atomic |
| Notify shipping, email, loyalty | **Kafka event** from the outbox | Durable, decoupled, retried |
| Refresh a "recently viewed" cache | `@Async` | Losing it is harmless |
| Live order-status updates to the browser | Reactive `Flux` via SSE | Streaming |

### Pitfalls to mention

- `@Async` uses a default executor; configure a **bounded** `ThreadPoolTaskExecutor` (or virtual threads) and handle exceptions (`AsyncUncaughtExceptionHandler`); self-invocation bypasses it; no transaction or security context unless propagated.
- `CompletableFuture.supplyAsync` without an executor uses the common `ForkJoinPool`: blocking I/O there starves parallel streams.
- Message queues bring at-least-once delivery: consumers must be idempotent.

## Q13. A reactive endpoint calls a blocking database driver or third-party SDK. How would you handle that dependency and evaluate whether the reactive approach remains worthwhile?

### Step 1: Look for a non-blocking alternative first

- JDBC → **R2DBC** (PostgreSQL, MySQL, SQL Server, Oracle drivers exist), or the database's reactive client (MongoDB, Cassandra, Redis Lettuce).
- Vendor SDK → its async variant (AWS SDK v2 async clients use Netty), or call the vendor's HTTP API directly with `WebClient`.

### Step 2: If none exists, isolate and offload it

```java
@Component
class FraudGateway {

    private final FraudSdk sdk;                  // blocking SDK
    private final Scheduler fraudScheduler =
            Schedulers.newBoundedElastic(32, 1_000, "fraud");  // threads, queued tasks

    FraudGateway(FraudSdk sdk) { this.sdk = sdk; }

    Mono<FraudResult> check(Order order) {
        return Mono.fromCallable(() -> sdk.check(order.toFraudRequest()))  // lazy
                .subscribeOn(fraudScheduler)     // runs on the dedicated pool, not the loop
                .timeout(Duration.ofSeconds(2))
                .onErrorResume(TimeoutException.class,
                        e -> Mono.just(FraudResult.reviewManually()));
    }
}
```

Rules:

- Use **`Mono.fromCallable`/`defer`** so the call happens at subscription time on the chosen scheduler (not `Mono.just(sdk.check(...))`, which runs immediately on the current thread).
- Use a **dedicated, bounded** scheduler per dependency (a bulkhead): a slow SDK can't exhaust the shared `boundedElastic` pool used by everything else. Size it to the dependency's capacity, not larger.
- Add **timeouts**, and a **circuit breaker** (Resilience4j reactor operators) so the queue doesn't fill when the dependency is down.
- Note: `timeout` cancels the `Mono`, but the **blocked thread keeps running** until the SDK call returns.
- Blocking JDBC in a reactive transaction is not possible: JDBC calls run outside reactive transaction management.

### Step 3: Evaluate whether reactive is still worthwhile

| Question | If the answer is... |
|---|---|
| What share of the request's time is spent in blocking calls? | Most of it → you've rebuilt thread-per-request with extra complexity; **Spring MVC + virtual threads** is likely simpler and as fast |
| Are there other strong reasons for reactive (streaming, huge fan-out to non-blocking services, gateway)? | Yes → keep reactive and isolate the blocking part |
| Throughput limit | Bounded by the offload pool size × (1 / call duration); compare with MVC under the same load |
| Operational cost | Two concurrency models, BlockHound exceptions, context propagation across schedulers |

**Measure**: load test both variants (WebFlux + offload vs MVC + virtual threads) with realistic latency; compare p99, throughput, CPU, memory and code complexity. Choose the simpler one unless reactive clearly wins.

## Q14. A downstream consumer becomes persistently slower than the incoming event rate. How would you prevent unbounded buffering while defining what happens to excess work?

### Step 1: Clarify requirements

- **Rates**: incoming 5,000 events/s at peak; the downstream (e.g. a partner API or a database) handles 2,000/s **persistently**, not just in bursts.
- **Can events be lost?** Order events: no. Telemetry/position updates: yes, or only the latest matters.
- **Latency tolerance**: must events be processed within seconds, or is hours acceptable?
- **Can the producer be slowed?** Our own Kafka topic: yes (consumers just lag). Incoming HTTP webhooks/clicks: no.
- **Ordering**: per key (per account)? Globally?
- **What is "excess"?** Define it: work beyond capacity must be **delayed durably, dropped by rule, coalesced, or rejected**, never silently queued in memory.

### Step 2: Estimate scale

- Deficit: 5,000 − 2,000 = **3,000 events/s**, i.e. **10.8 million events/hour** of backlog.
- At 1 KB each, an in-memory buffer grows by about **3 MB/s, roughly 10 GB/hour**: a heap blows up within minutes.
- Even a durable backlog grows forever if the deficit is persistent; Kafka retention (e.g. 7 days ≈ 1.8 billion events, 1.8 TB) only buys time.
- **What this tells us:** buffering can absorb **bursts**, never a **persistent** deficit. We must (a) bound every buffer, (b) move excess to durable storage or apply a loss policy, and (c) **raise capacity or reduce work**, because a persistent deficit has no other solution.

### Step 3: High-level design

```text
Producers --> [edge: rate limit / 429]  (for sources we can't slow, e.g. webhooks)
          --> Kafka topic (durable buffer, partitioned by key)
          --> Consumer service (reactive, bounded concurrency, pulls on demand)
                 | batch / coalesce / prioritise
                 v
              Downstream (2,000/s)  <- protected by concurrency limit + circuit breaker
Monitoring: consumer lag, processing rate, drops, buffer sizes -> alerts + autoscaling
DLQ topic for poison messages
```

### Step 4: Deep dive

**Bounded, demand-driven consumption.** Reactor Kafka only polls when downstream requests more, so memory stays flat and the backlog lives in Kafka:

```java
kafkaReceiver.receive()
        .groupBy(rec -> rec.partition())                       // keep per-partition order
        .flatMap(partition -> partition
                .bufferTimeout(200, Duration.ofMillis(100))    // batch for the downstream
                .concatMap(batch -> downstream.sendBatch(batch)
                        .timeout(Duration.ofSeconds(5))
                        .retryWhen(Retry.backoff(3, Duration.ofMillis(200)))
                        .then(commitLast(batch))), 12)  // at most 12 partitions busy
        .subscribe();
```

**Policies for excess work, chosen per event type:**

| Event type | Policy | Mechanism |
|---|---|---|
| Must not be lost (orders, payments) | **Durable backlog** + catch up later + capacity increase | Kafka retention, consumer lag alerts, scale consumers/downstream |
| Only the latest value matters (positions, prices, status) | **Coalesce** | Compacted topic, or `onBackpressureLatest()`/keyed "latest wins" map flushed periodically |
| Low value under pressure (analytics, logs) | **Drop / sample** with metrics | `onBackpressureDrop(counter::increment)`, `sample()` |
| Uncontrollable source (webhooks, user requests) | **Reject early** | Rate limit, HTTP 429 with `Retry-After`; producer retries later |
| Mixed priorities | **Priority lanes** | Separate topics/consumers; high-priority lane reserved capacity |

**In-process buffers must be bounded:**

```java
inbound.onBackpressureBuffer(10_000,
        dropped -> metrics.counter("events.dropped").increment(),
        BufferOverflowStrategy.DROP_OLDEST);
```

**Increase effective capacity:**

- **Batching** (bulk API or multi-row insert: 2,000 single calls/s may become 20,000 events/s in batches of 100).
- More partitions and consumer instances; **downstream** scaling, or negotiating higher partner limits.
- Remove unnecessary work: filter, deduplicate, skip unchanged values.

**Protect the downstream:**

- Concurrency limit (`flatMap` concurrency, Resilience4j `Bulkhead`), **adaptive** rate limiting on 429/latency signals, circuit breaker to pause consumption when it fails (pausing is safe because Kafka holds the backlog).

### Step 5: Trade-offs and bottlenecks

| Choice | Benefit | Cost |
|---|---|---|
| Durable backlog (Kafka) | No loss, memory safe | Latency grows with lag; storage; catch-up time |
| Drop/sample | Bounded latency and cost | Data loss (must be acceptable and measured) |
| Coalesce | Huge volume reduction | Intermediate values lost |
| Reject at edge | Protects the system | Pushes retry burden to clients |
| Batching | Throughput | Per-item latency; partial batch failures to handle |
| Scaling | Fixes the deficit | Cost; downstream may be the real limit |

**Bottlenecks to watch:** a single hot partition/key (ordering limits parallelism), consumer rebalances during scaling, retries amplifying load on a struggling downstream (use backoff with jitter and a retry budget), DLQ growth.

### Before/after: how an answer sounds

**Before**

> "I'd add a buffer so the consumer can catch up."

**After**

> "A buffer only absorbs bursts; a persistent 3,000 events per second deficit grows a heap by gigabytes per hour. I keep the backlog in Kafka and consume on demand with Reactor Kafka, with bounded concurrency and batching towards the downstream. For each event type I define the excess policy: durable catch-up for orders, coalescing for status updates, sampling with metrics for telemetry, and 429 at the edge for webhooks. Every in-memory buffer is bounded, and consumer lag drives alerts and autoscaling. Because the deficit is persistent, I also raise capacity through batching and scaling, otherwise lag grows forever."

### Remember this

**Never let memory absorb a persistent rate mismatch: bound every buffer, choose an explicit policy for excess, and fix the capacity gap.**

### Quick self-check

Why doesn't `onBackpressureBuffer()` (unbounded) solve a consumer that is permanently 60% slower than the producer?

*(Answer: The buffer grows without limit at the rate difference, so memory and latency grow until the JVM runs out of heap. It only postpones the failure; you need a bounded buffer plus an explicit overflow policy, a durable backlog, or more capacity.)*

## Q15. A WebFlux service performs poorly under load despite being described as "non-blocking." How would you investigate blocking calls, downstream capacity, and backpressure behavior?

### 1. Characterise the problem

- Throughput ceiling, latency spikes, errors (timeouts, `PoolAcquireTimeoutException`, 503s)?
- CPU high or low? **Low CPU with a low throughput ceiling** usually means waiting: blocking or a saturated pool. **High CPU** means real work, serialization, logging, or busy retries.
- Which endpoints and which downstream calls are involved (tracing spans per call)?

### 2. Blocking calls on event loops

| Check | Tool |
|---|---|
| Blocking calls in reactive threads | **BlockHound** in a load-test environment (fails with the exact stack trace) |
| What `reactor-http-nio-*` threads are doing | Thread dumps during load, **JFR** (thread park/socket read events), async-profiler wall-clock profile |
| Event-loop health | Netty metrics: pending tasks, event loop latency (Reactor Netty Micrometer metrics) |
| Offloaded work | Metrics for `boundedElastic`/custom schedulers (`Schedulers.enableMetrics()` in older versions; Micrometer `TimedScheduler`): queue size, active threads |
| Code search | `.block()`, JPA/JDBC, `RestTemplate`, blocking SDKs, `synchronized`, `Thread.sleep` |

### 3. Downstream capacity and hidden queues

| Resource | What to check |
|---|---|
| **WebClient connection pool** (Reactor Netty) | `maxConnections` (default `2 × cores`, minimum 16), **pending acquire** queue and timeout, metrics `reactor.netty.connection.provider.*`. A saturated pool queues requests invisibly |
| **R2DBC pool** | `initial-size`, `max-size`, acquire time; long-running queries |
| **Downstream services** | Their latency and error rates; are they the real bottleneck (rate limits, 429)? |
| **Database** | Slow queries, locks, CPU (File 13) |
| Timeouts and retries | Retries without backoff multiply load during a slowdown (retry storm) |

### 4. Backpressure behaviour

- Unbounded **`flatMap`** fan-out (default concurrency 256) can flood a downstream or the connection pool; set explicit concurrency (`flatMap(f, 16)`).
- **Unbounded buffers** (`onBackpressureBuffer()`, `Sinks.many().multicast().onBackpressureBuffer()`, `collectList()` on large streams, `cache()`) grow memory → GC pauses that look like latency spikes.
- Streaming responses to **slow clients**: does the pipeline respect demand, or are items buffered per connection?
- `publishOn` queues (default prefetch 256) and `limitRate` settings.
- Use `log()` or `doOnRequest` temporarily on a staging environment to see request(n) patterns.

### 5. Other common causes

- **Large payloads** decoded into memory (`bodyToMono(String.class)` on 50 MB responses; codec `maxInMemorySize`).
- **Expensive logging** (logging every element, MDC propagation overhead with `Hooks.onOperatorDebug()` left on in production: big slowdown).
- **Context propagation** misconfiguration causing extra work.
- **GC**: allocation-heavy operator chains; check allocation rate in JFR.
- **CPU-heavy work** (crypto, JSON of huge objects, image processing) on event loops: move to `Schedulers.parallel()`.

### 6. Reproduce and verify

- Load test (Gatling/k6) with **realistic downstream latency** injected (WireMock delays, Toxiproxy).
- Change one thing at a time; watch throughput, p99, event-loop latency, pool pending counts, GC.

### Example finding

A product-aggregation endpoint plateaued at 300 req/s with CPU at 25%. BlockHound flagged a blocking `JwtDecoder` key-set fetch and a JDBC audit insert on event loops; Reactor Netty metrics showed the WebClient pool (16 connections) with 400 pending acquires. Fixes: reactive JWT decoder with cached keys, audit insert via R2DBC, connection pool raised to 200 with a 2 s acquire timeout, and `flatMap` concurrency 32 towards the pricing service. Result: **3,200 req/s** at p99 180 ms, with CPU at 70%.
