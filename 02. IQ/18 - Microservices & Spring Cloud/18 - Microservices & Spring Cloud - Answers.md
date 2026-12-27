# Java Interview Answers

**Category 18: Microservices & Spring Cloud (40 Questions)**

# Questions

This set has **40 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic questions

**Q1.** What is microservices architecture, and how does it differ from a monolithic architecture?

**Q2.** What are the main advantages and challenges of microservices?

**Q3.** When should you choose microservices, and when would a monolith be more appropriate?

**Q4.** How do Spring Framework, Spring Boot, and Spring Cloud relate to building microservices?

**Q5.** How do you identify service boundaries and assign responsibilities to individual microservices?

**Q6.** What are the different ways microservices communicate with one another?

**Q7.** What is the difference between synchronous and asynchronous service communication?

**Q8.** What is service discovery, and why is it needed?

**Q9.** What is an API gateway, and why would clients communicate through it?

**Q10.** What is load balancing in a microservices architecture?

**Q11.** How do an API gateway, service discovery, and a load balancer differ?

**Q12.** What is the database-per-service pattern, and how does it compare with sharing a database?

**Q13.** What is centralized configuration, and how does it differ from keeping configuration inside each service?

**Q14.** What is the sidecar pattern, and what problems does it address?

## Intermediate questions

**Q15.** How does a Spring Boot service register with Eureka, and how do other services discover it?

**Q16.** What is the difference between client-side and server-side service discovery?

**Q17.** What factors would you consider when choosing between Eureka and Consul?

**Q18.** What is the difference between client-side and server-side load balancing?

**Q19.** How does Spring Cloud LoadBalancer select a service instance for an outgoing request?

**Q20.** How would you migrate an application using Ribbon to Spring Cloud LoadBalancer?

**Q21.** What is Spring Cloud OpenFeign, and how do you define and use a declarative HTTP client?

**Q22.** How would you configure OpenFeign to resolve service names through discovery and distribute requests across instances?

**Q23.** How would you use a Feign `RequestInterceptor` to propagate required headers between services?

**Q24.** How would you set up Spring Cloud Config Server and connect multiple Spring Boot services to it?

**Q25.** How would you organize shared, service-specific, and environment-specific configuration in a centralized configuration repository?

**Q26.** How would you configure an API gateway to route requests to dynamically discovered service instances?

**Q27.** Which responsibilities belong in an API gateway, and which should remain within individual services?

**Q28.** How would you implement request aggregation when a client needs information from several microservices?

**Q29.** What role does Spring Cloud Stream play in asynchronous communication between services?

**Q30.** How would you arrange message delivery when five different microservices must each receive the same event?

## Advanced and scenario-based questions

**Q31.** How would you incrementally migrate a large Spring Boot monolith into independently deployable microservices?

**Q32.** How would you divide an application into catalog, order, payment, search, and notification services while defining clear ownership?

**Q33.** What signs indicate that a microservices system has become a distributed monolith, and how would you address them?

**Q34.** How would you migrate services away from a shared database without disrupting existing functionality?

**Q35.** Service A publishes an event consumed by Service B, which then calls Service C synchronously. How would you evaluate this communication design?

**Q36.** When would synchronous communication be preferable to asynchronous messaging despite the additional runtime dependency?

**Q37.** How would you reduce latency caused by frequent or excessively granular calls between microservices?

**Q38.** A service is reachable directly, but requests through the gateway fail. How would you investigate routing, discovery, and instance selection?

**Q39.** How would you introduce configuration changes across multiple services while controlling refresh behavior, validation, and rollback?

**Q40.** How would you design a new Spring Boot microservice from scratch, covering its boundaries, configuration, discovery, communication, gateway integration, and data ownership?

---

# Part 1: Basic Questions

Versions used in this file: **Spring Boot 3.5** with **Spring Cloud 2025.0** and **Spring Boot 4.0** with **Spring Cloud 2025.1**. Since Spring Cloud 2025.0, Spring Cloud Gateway ships as **Gateway Server WebFlux** and **Gateway Server Web MVC** (starters `spring-cloud-starter-gateway-server-webflux` / `-webmvc`, properties under `spring.cloud.gateway.server.webflux.*`). **Spring Cloud OpenFeign** is feature-complete; Spring now recommends **HTTP service interfaces** (`@HttpExchange`) backed by `RestClient`/`WebClient`, and both are shown. Netflix **Ribbon, Hystrix and Zuul** were removed in Spring Cloud 2020.0. Running example: an e-commerce platform with catalog, order, payment, search and notification services.

## Q1. What is microservices architecture, and how does it differ from a monolithic architecture?

### Meaning

**Microservices architecture** structures an application as a set of **small, independently deployable services**, each owning one business capability and its own data, communicating over the network (HTTP/gRPC/messaging).

A **monolith** is one deployable unit containing all capabilities, usually sharing one database.

```text
Monolith                                  Microservices
+----------------------------------+      [Catalog]--catalog DB
| UI | Catalog | Orders | Payments |      [Orders] --orders DB    <- events / API calls ->
| Search | Notifications           |      [Payment]--payment DB
+----------------------------------+      [Search] --search index
            one shared DB                 [Notification]
     one build, one deploy                each built, deployed and scaled separately
```

| Point | Monolith | Microservices |
|---|---|---|
| Deployment | One unit; any change redeploys everything | Each service independently |
| Scaling | Scale the whole app | Scale hot services only (e.g. search) |
| Data | One shared database, ACID transactions across modules | Database per service; consistency via events/sagas |
| Communication | In-process method calls (fast, reliable) | Network calls (latency, partial failure) |
| Technology | One stack | Can differ per service (use sparingly) |
| Team structure | Teams share one codebase | Teams own services end to end |
| Failure isolation | A memory leak can take down everything | Failures can be contained (with resilience patterns) |
| Operations | Simple: one app to monitor | Complex: discovery, tracing, many pipelines |
| Testing | End-to-end in one process | Contract tests, integration environments |

A **modular monolith** sits in between: one deployable with strictly separated modules (e.g. Spring Modulith), often the best starting point.

## Q2. What are the main advantages and challenges of microservices?

### Advantages

| Advantage | Example |
|---|---|
| **Independent deployment** | Payment team ships a fix at 11:00 without coordinating with search |
| **Independent scaling** | Search runs 20 instances during a sale, payment runs 4 |
| **Team autonomy** | Clear ownership ("you build it, you run it"), smaller codebases, faster onboarding |
| **Fault isolation** | Recommendations failing doesn't stop checkout (with timeouts/fallbacks) |
| **Technology fit** | Search uses OpenSearch; analytics in Python; core in Java |
| **Evolvability** | Replace or rewrite one service without touching others |

### Challenges

| Challenge | Why it hurts |
|---|---|
| **Distributed systems complexity** | Network latency, partial failures, retries, timeouts (File 19) |
| **Data consistency** | No cross-service ACID transactions: sagas, outbox, eventual consistency |
| **Operational overhead** | Many deployables, pipelines, configs, secrets, dashboards; needs Kubernetes, CI/CD, observability maturity |
| **Observability** | One user request spans 8 services: distributed tracing, correlation IDs, central logs |
| **Testing** | Contract testing, test environments, versioning of APIs and events |
| **Performance** | Network hops and serialization add latency; chatty designs are slow |
| **Wrong boundaries** | Services that must change together → **distributed monolith** (Q33) |
| **Organisational cost** | Needs teams aligned to services (Conway's law); platform team |

## Q3. When should you choose microservices, and when would a monolith be more appropriate?

### Microservices make sense when

- **Several teams** (e.g. 5+ teams, 40+ engineers) work on one product and block each other in one codebase.
- Parts of the system have **very different scaling or availability needs** (search vs back-office).
- Domain boundaries are **well understood** and stable.
- The organisation has **operational maturity**: automated CI/CD, containers/Kubernetes, monitoring, tracing, on-call per team.
- Independent release cadence is a real business need.

### A monolith (ideally modular) is better when

- A **new product** with uncertain domain boundaries (boundaries drawn early are usually wrong; moving them across services is expensive).
- **Small team** (one or two teams).
- Strong consistency across most operations and simple scaling needs.
- Limited DevOps capacity.

### Practical path

Start with a **modular monolith** (clear packages/modules, no cross-module DB access, internal APIs/events, Spring Modulith to verify module rules). Extract services **when there is a concrete reason**: a module needs independent scaling, a different release cadence, or a separate team. The module boundaries become the service boundaries (Q31).

## Q4. How do Spring Framework, Spring Boot, and Spring Cloud relate to building microservices?

| Layer | Role in microservices | Examples |
|---|---|---|
| **Spring Framework** | Core programming model | DI/IoC, Spring MVC/WebFlux, `RestClient`/`WebClient`, transactions, `@HttpExchange` interfaces, resilience annotations (`@Retryable`, `@ConcurrencyLimit` in Framework 7) |
| **Spring Boot** | Makes each service **production-ready and self-contained** | Auto-configuration, embedded server (executable jar), externalised config and profiles, **Actuator** (health, metrics, info), Micrometer observability, Docker image building (buildpacks), graceful shutdown |
| **Spring Cloud** | Solves **distributed-system concerns between services** | Service discovery (Eureka, Consul, Kubernetes), **Gateway**, client-side **LoadBalancer**, **Config** server, **OpenFeign**, **Circuit Breaker** abstraction (Resilience4j), **Stream** (Kafka/RabbitMQ binders), **Bus**, Contract testing |

```text
Spring Framework  ->  how you write the code
Spring Boot       ->  how each service starts, configures itself, is monitored
Spring Cloud      ->  how services find, call, configure and protect each other
```

### Versions must match

Spring Cloud release trains are tied to Boot versions: **2025.0.x ↔ Boot 3.5.x**, **2025.1.x ↔ Boot 4.0.x**. Import the BOM:

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.cloud</groupId>
      <artifactId>spring-cloud-dependencies</artifactId>
      <version>${spring-cloud.version}</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

On **Kubernetes**, many Spring Cloud features are replaced by the platform: Kubernetes Services for discovery and load balancing, ConfigMaps/Secrets for config, an ingress or service mesh for gateway and mTLS.

## Q5. How do you identify service boundaries and assign responsibilities to individual microservices?

### Principles

1. **Business capabilities, not technical layers**: "Payments", "Catalog", "Ordering"; never "DAO service" or "validation service".
2. **Domain-Driven Design**: find **bounded contexts**, areas where a term has one meaning and one model. "Product" means different things in Catalog (description, images), Inventory (stock per warehouse) and Ordering (price at purchase).
3. **High cohesion, low coupling**: things that change together stay together. If two candidate services always change and deploy together, they're one service.
4. **Data ownership**: each service owns its data and is the only writer. Ask: "who is the source of truth for this data?"
5. **Autonomy**: a service should complete most of its requests without synchronously calling many others.
6. **Team alignment**: a service should be owned by one team (Conway's law); size services so a team can own a few.

### Techniques

| Technique | What it gives |
|---|---|
| **Event Storming** workshop | Domain events ("OrderPlaced", "PaymentCaptured") on a timeline → clusters → bounded contexts |
| **Context mapping** | Relationships between contexts (customer/supplier, anti-corruption layer, published language) |
| Analyse an existing monolith | Change coupling from git history (files changed together), call graphs, table access per module |
| Transaction boundaries | Operations needing strong consistency belong in the same service |

### Example result

| Service | Owns | Responsibilities |
|---|---|---|
| Catalog | products, categories, descriptions | Product information management, publish product events |
| Inventory | stock per warehouse, reservations | Reserve/release stock |
| Order | orders, order lines, order state | Checkout, order lifecycle, saga orchestration |
| Payment | payments, refunds | Integrate with PSP, idempotent charges |
| Search | search index (read model) | Full-text search, built from catalog/inventory events |
| Notification | templates, delivery log | Email/SMS/push from events |

### Warning signs of wrong boundaries

Frequent cross-service changes for one feature, shared tables, chatty synchronous calls, distributed transactions needed for common operations (Q33).

## Q6. What are the different ways microservices communicate with one another?

| Style | Protocols / tools | Characteristics | Use for |
|---|---|---|---|
| **Synchronous request/response** | REST over HTTP (`RestClient`, `WebClient`, OpenFeign, HTTP interfaces), **gRPC** (HTTP/2, protobuf), GraphQL | Caller waits for the answer; temporal coupling | Queries, commands needing an immediate answer |
| **Asynchronous messaging: commands** | RabbitMQ/SQS/JMS queues | One consumer handles each message; decoupled in time | "Do this work" handed to another service |
| **Asynchronous events (pub/sub)** | **Kafka**, RabbitMQ exchanges, SNS/SQS, Pulsar; Spring Cloud Stream | Many consumers react; publisher doesn't know them | "Something happened": OrderPlaced → payment, email, analytics |
| **Streaming** | Kafka Streams, gRPC streams, WebSockets/SSE | Continuous flows | Real-time updates |
| **Data replication (CDC)** | Debezium from a service's DB to Kafka | Other services keep local read copies | Read models, search indexing |
| **Shared database** | — | Hidden coupling | **Avoid** (Q12) |

### Choosing

- Need the answer **now** to proceed (price for checkout, auth decision) → synchronous, with timeouts and resilience.
- Others must **react** but the caller doesn't need to wait → events.
- Long-running work → async command + status.
- Internal high-throughput service-to-service → gRPC is efficient; public APIs → REST/JSON.

## Q7. What is the difference between synchronous and asynchronous service communication?

| | **Synchronous** | **Asynchronous** |
|---|---|---|
| Interaction | Caller sends a request and **waits** for the response | Caller sends a message and **continues**; processing happens later |
| Coupling in time | Both services must be **up at the same time** | Receiver can be down; the broker stores messages |
| Failure impact | Callee failure/slowness propagates to the caller (cascading failures) | Contained; backlog builds up instead |
| Latency | User latency = sum of the chain | User gets a quick acknowledgement; final result later |
| Consistency | Easy to give immediate, consistent answers | Eventual consistency; UI shows "processing" |
| Complexity | Simple to reason about and debug | Brokers, idempotent consumers, ordering, retries, DLQs, tracing across messages |
| Examples | `GET /prices/42`, gRPC `GetCustomer` | Kafka `OrderPlaced` event, RabbitMQ command queue |

### Example: placing an order

```text
Synchronous chain:  Client -> Order -> Inventory -> Payment -> Order -> Client
                    (all must be up at the same time)
Asynchronous:       Client -> Order (save PENDING, publish OrderPlaced) -> 202 Accepted
                    Inventory and Payment react to events; Order updates status;
                    the client polls or gets a push notification
```

Note: **asynchronous ≠ non-blocking**. A `WebClient` call is a non-blocking synchronous interaction (the caller still needs the response); a Kafka message is asynchronous communication even if the producer blocks briefly on `send().get()`.

Most systems use **both**: synchronous for queries and immediate decisions, asynchronous for propagating state changes.

## Q8. What is service discovery, and why is it needed?

### The problem

In dynamic environments (containers, autoscaling, rolling deploys), service instances come and go and their IP addresses change. Hard-coding `http://10.0.3.17:8080` in configuration breaks immediately.

### Meaning

**Service discovery** keeps a live **registry** of available instances for each logical service name, and lets clients resolve `order-service` to healthy instances.

```text
order-service instance A (10.0.3.17:8080) --register/heartbeat--> Registry
order-service instance B (10.0.4.22:8080) --register/heartbeat--> Registry
payment-service --"where is order-service?"--> Registry --> [A, B]
payment-service --> calls A or B (load balanced)
```

### What it provides

- **Registration**: instances register on startup (self-registration) or are registered by the platform.
- **Health**: unhealthy or stopped instances are removed (heartbeats, health checks).
- **Lookup**: clients get the current instance list (often cached locally).
- **Metadata**: zone, version, weights for routing decisions.

### Implementations

| Implementation | Notes |
|---|---|
| **Netflix Eureka** (Spring Cloud Netflix) | AP registry, client-side discovery, Java-centric |
| **HashiCorp Consul** | Registry + health checks + KV config + service mesh; CP (Raft) |
| **Kubernetes** Services + DNS | Platform-native: `http://order-service` resolves via cluster DNS to a ClusterIP; kube-proxy load balances |
| Zookeeper, etcd, Nacos | Other registries |
| Cloud: AWS Cloud Map, ECS service discovery | Managed |

On Kubernetes, you usually **don't need Eureka**: use Kubernetes Services (optionally Spring Cloud Kubernetes for discovery-aware features).

## Q9. What is an API gateway, and why would clients communicate through it?

### Meaning

An **API gateway** is a **single entry point** in front of the microservices. Clients call the gateway; it routes each request to the right service and applies cross-cutting policies.

```text
Mobile / Web / Partners
          |
     API Gateway  (TLS, authentication, rate limiting, routing, logging)
     /    |     \
 catalog order  payment   (internal network, not exposed directly)
```

### Why clients go through it

| Reason | Benefit |
|---|---|
| **One address** | Clients don't know internal service names, versions, or count |
| **Routing** | `/api/orders/**` → order-service, `/api/catalog/**` → catalog-service; version/canary routing |
| **Security at the edge** | TLS termination, token validation (OAuth2/JWT), API keys, WAF integration |
| **Rate limiting / quotas** | Protect services; per-client limits |
| **Cross-cutting concerns** | CORS, request/response header manipulation, correlation IDs, access logs, metrics |
| **Resilience** | Timeouts, retries, circuit breakers for routes |
| **Aggregation / BFF** | Combine several calls for a client screen (Q28) |
| **Protocol translation** | REST to gRPC, WebSocket handling |
| **Hiding refactoring** | Split a service behind the gateway without changing clients |

### Implementations

Spring Cloud Gateway (Server WebFlux / Server Web MVC), Kong, NGINX, Envoy-based gateways, AWS API Gateway, Azure API Management, Apigee, Kubernetes Gateway API implementations.

### Risks

A **single point of failure** (run several instances), a **bottleneck**, and a place where **business logic** sneaks in (keep it thin, Q27).

## Q10. What is load balancing in a microservices architecture?

### Meaning

**Load balancing** distributes requests across the **multiple instances** of a service, so no instance is overloaded and failed instances stop receiving traffic.

```text
client --> [load balancer] --> order-service #1
                           --> order-service #2
                           --> order-service #3
```

### Where it happens

| Level | Example |
|---|---|
| **Edge** | Cloud load balancer (AWS ALB/NLB), ingress controller in front of the gateway |
| **Service-to-service, server-side** | Kubernetes Service (kube-proxy/iptables/IPVS), an internal load balancer, service mesh sidecar (Envoy) |
| **Service-to-service, client-side** | **Spring Cloud LoadBalancer** inside the calling service picks an instance from discovery (Q18, Q19) |

### Algorithms

Round robin (default in Spring Cloud LoadBalancer), random, least connections / least outstanding requests, weighted (for canaries or bigger instances), consistent hashing (session affinity, cache locality), zone-aware (prefer same availability zone to cut latency and cost).

### Related concerns

Health checks (active probes, passive outlier detection), connection draining during deploys, retries to another instance on connection failure, and **gRPC/HTTP/2** long-lived connections (L4 balancing pins all requests of one connection to one instance; use L7 or client-side balancing).

## Q11. How do an API gateway, service discovery, and a load balancer differ?

| | **API gateway** | **Service discovery** | **Load balancer** |
|---|---|---|---|
| Question it answers | "**Which service** should handle this external request, and is it allowed?" | "**Where** are the instances of service X right now?" | "**Which instance** of service X gets this request?" |
| Position | Edge, in front of all services | A registry (or DNS) consulted by gateway and services | In front of instances, or inside the client |
| Layer | L7 (HTTP aware: paths, headers, tokens) | Control plane / metadata | L4 or L7 |
| Typical concerns | Routing by path, auth, rate limiting, CORS, aggregation | Registration, health, lookup | Distribution algorithm, health, failover |
| Examples | Spring Cloud Gateway, Kong, AWS API Gateway | Eureka, Consul, Kubernetes DNS | Spring Cloud LoadBalancer, kube-proxy, ALB, Envoy |

### How they work together

```text
Client --GET /api/orders/42--> Gateway
  Gateway route: /api/orders/** -> lb://order-service        (routing decision)
  LoadBalancer asks Discovery: instances of order-service    (lookup)
  -> [10.0.3.17, 10.0.4.22]; round robin picks 10.0.4.22     (instance selection)
  Gateway forwards the request to 10.0.4.22:8080
```

The gateway **uses** discovery and load balancing; it doesn't replace them.

## Q12. What is the database-per-service pattern, and how does it compare with sharing a database?

### Meaning

Each service has **its own private database** (or at least its own schema with exclusive access). No other service reads or writes it directly; others get data through the owner's **API** or **events**.

```text
Database per service                 Shared database
[Order]-->(orders DB)                [Order]   \
[Payment]-->(payments DB)            [Payment] --> (one DB: orders, payments, customers)
[Customer]-->(customers DB)          [Customer]/
```

| Point | Database per service | Shared database |
|---|---|---|
| Coupling | Low: schema changes are internal | High: changing a column can break other services |
| Independent deployment | Yes | Schema migrations need coordination |
| Technology choice | Each picks what fits (PostgreSQL, Mongo, OpenSearch) | One technology |
| Scaling / failure isolation | Per service | One DB is a shared bottleneck and SPOF |
| Transactions across data | **Not available** → sagas, outbox, eventual consistency | Easy ACID joins and transactions |
| Queries across services | API composition, CQRS read models | Simple joins |
| Ownership clarity | Clear source of truth | Blurred: who owns `customer.status`? |
| Operational cost | More databases to run (can share a server with separate schemas/users) | Fewer |

### Practical guidance

- Separate **schemas and credentials** per service on a shared database server is a pragmatic start: logical isolation without many servers.
- For cross-service queries: **API composition** (call owners, combine), or **CQRS read models** built from events (e.g. a search index).
- A shared database is often a sign of a **distributed monolith** (Q33); migrating away is Q34.

## Q13. What is centralized configuration, and how does it differ from keeping configuration inside each service?

### Configuration inside each service

`application.yml` packaged in the jar, overridden by environment variables or Kubernetes ConfigMaps per deployment.

### Centralized configuration

An external **configuration service** stores configuration for all services and environments; services fetch it at startup (and optionally refresh at runtime).

```text
config repo (Git) --> Config Server --> order-service (prod)
                                         gets order-service-prod.yml + application.yml
                                    --> payment-service (prod)
                                         gets payment-service-prod.yml + application.yml
```

| Point | Inside each service | Centralized (Spring Cloud Config, Consul KV, AWS AppConfig/Parameter Store, Azure App Configuration) |
|---|---|---|
| Change process | Rebuild/redeploy or edit each deployment | Change once in Git/store; audit trail; review via pull requests |
| Consistency across services | Duplicated settings drift | Shared values (`application.yml`) in one place |
| Runtime refresh | Restart needed | Possible (`@RefreshScope`, Spring Cloud Bus) |
| Environments | Per-deployment files | Profiles/labels (`prod`, `staging`), branches |
| Dependency | None | Config server must be available at startup (fail-fast/retry, HA) |
| Secrets | Env vars/secret stores | Encrypted values or integration with Vault/cloud secret managers |

### Typical modern setup

- **Defaults** in the service's own `application.yml` (so it runs locally).
- **Environment-specific overrides** from the central store or Kubernetes ConfigMaps.
- **Secrets** from a secrets manager (Vault, AWS Secrets Manager, Kubernetes Secrets with external-secrets), never in Git in plain text.
- Config changes go through the same review and rollout discipline as code (Q39).

## Q14. What is the sidecar pattern, and what problems does it address?

### Meaning

A **sidecar** is a separate process/container deployed **alongside each service instance** (same Kubernetes pod), sharing its network and lifecycle, that adds capabilities **without changing the service's code**.

```text
Pod
+-----------------------------------------------+
| order-service container  <-->  sidecar (Envoy) | <--- mTLS ---> other pods' sidecars
|          localhost                              |
+-----------------------------------------------+
```

### Problems it addresses

| Concern handled by the sidecar | Example |
|---|---|
| **mTLS and identity** between services | Istio/Linkerd proxies |
| Traffic management: retries, timeouts, circuit breaking, load balancing, canary routing | Envoy in a service mesh |
| **Observability** | Metrics, traces, access logs for every call |
| Log shipping | Fluent Bit sidecar |
| Secrets/config injection and rotation | Vault Agent sidecar |
| Protocol adaptation / legacy integration | Ambassador/adapter sidecars |
| Polyglot consistency | Same behaviour for Java, Go and Python services without per-language libraries |

### Trade-offs

- Extra resource use (CPU/memory per pod) and an additional network hop (latency, though small).
- Operational complexity of the mesh control plane.
- Overlap with in-app libraries: if the mesh does retries **and** the app does retries, attempts multiply (File 19). Decide which layer owns which concern.
- Newer **sidecar-less** meshes (Istio ambient mode, eBPF-based Cilium) reduce per-pod overhead.

# Part 2: Intermediate Questions

## Q15. How does a Spring Boot service register with Eureka, and how do other services discover it?

### Eureka server

```java
@SpringBootApplication
@EnableEurekaServer                       // spring-cloud-starter-netflix-eureka-server
public class DiscoveryServer {
    public static void main(String[] args) {
        SpringApplication.run(DiscoveryServer.class, args);
    }
}
```

```yaml
server.port: 8761
eureka:
  client:
    register-with-eureka: false      # standalone server; in prod run 2-3 peers
    fetch-registry: false
```

### Registering a service

Add `spring-cloud-starter-netflix-eureka-client`; registration is **automatic** (no annotation needed).

```yaml
spring:
  application:
    name: order-service              # the logical service ID others use
eureka:
  client:
    service-url:
      defaultZone: http://eureka-1:8761/eureka/,http://eureka-2:8761/eureka/
  instance:
    prefer-ip-address: true
    metadata-map:
      zone: eu-west-1a
      version: 2.4.0
```

### What happens at runtime

```text
1. Startup: client sends POST /eureka/apps/ORDER-SERVICE
   (host, port, health URL, metadata)
2. Heartbeat (renew) every 30 s; if none for 90 s, the server evicts the instance
3. Clients fetch the registry (delta) every 30 s and cache it locally
4. Shutdown: client sends DELETE (deregister) during graceful shutdown
```

### Discovering and calling it

```java
@Configuration
class Clients {
    @Bean
    @LoadBalanced                                   // resolves service IDs via discovery
    RestClient.Builder lbRestClientBuilder() { return RestClient.builder(); }
}

@Component
class InventoryClient {
    private final RestClient rest;
    InventoryClient(@LoadBalanced RestClient.Builder builder) {
        this.rest = builder.baseUrl("http://inventory-service").build();
    }
    StockLevel stock(String sku) {
        return rest.get().uri("/stock/{sku}", sku).retrieve().body(StockLevel.class);
    }
}
```

Lower level: inject `DiscoveryClient` and call `getInstances("inventory-service")`.

### Things to know

- **Propagation delay**: with default intervals, a new or dead instance may take **up to ~90 s+** to be noticed by clients (heartbeat + eviction + client cache + LoadBalancer cache). Tune intervals, use graceful deregistration, and add retries to another instance.
- **Self-preservation mode**: if many heartbeats are lost at once (network issue), Eureka stops evicting to avoid wiping the registry; stale instances may be returned.
- Eureka favours **availability** (AP): peers replicate asynchronously.
- Health: by default Eureka uses the heartbeat only; `eureka.client.healthcheck.enabled=true` reports Actuator health status.

## Q16. What is the difference between client-side and server-side service discovery?

| | **Client-side discovery** | **Server-side discovery** |
|---|---|---|
| Who queries the registry | The **calling service** (library inside it) | A **router/load balancer** in between |
| Who picks the instance | Client (Spring Cloud LoadBalancer) | The router (Kubernetes Service/kube-proxy, AWS ALB, mesh proxy) |
| Flow | Client → registry (cached) → choose instance → call it directly | Client → `http://order-service` (stable address) → router → instance |
| Examples | Eureka + Spring Cloud LoadBalancer, Consul + client library | Kubernetes Services, AWS ELB + ECS, Istio/Envoy sidecars |
| Pros | No extra hop; smart client decisions (zone, version, sticky, retries per instance) | Clients are simple and language-agnostic; platform-managed |
| Cons | Library per language; every client must be updated for new logic | Extra hop or proxy; router must be HA |

```text
Client-side:   order --(registry lookup, cached)--> picks 10.0.4.22 --> inventory#2
Server-side:   order --> inventory-service (virtual IP / DNS) --> kube-proxy --> inventory#2
```

On Kubernetes, **server-side** discovery is the default and usually sufficient. Client-side discovery remains useful outside Kubernetes (VMs, mixed estates) or when you need application-level routing logic.

## Q17. What factors would you consider when choosing between Eureka and Consul?

| Factor | Eureka | Consul |
|---|---|---|
| Consistency model | **AP**: peer replication, eventually consistent, self-preservation | **CP**: Raft consensus for the catalog; agents gossip membership |
| Health checking | Client heartbeats (optionally Actuator health) | **Server-side/agent checks**: HTTP, TCP, gRPC, script, TTL |
| Features | Discovery only | Discovery, **KV store** (configuration), DNS interface, multi-datacenter, ACLs, **service mesh** (Consul Connect) |
| Ecosystem | Java/Spring-centric | Language-agnostic (DNS + HTTP API), HashiCorp tooling (Vault, Nomad, Terraform) |
| Operations | Simple Spring Boot app | Cluster of servers + agents on nodes; more to operate, more capable |
| Spring support | `spring-cloud-starter-netflix-eureka-*` | `spring-cloud-starter-consul-discovery`, `-consul-config` |
| Multi-DC / WAN | Limited | Built in |
| Licensing | Apache 2.0 | **Business Source License** (since 2023) for newer versions; check your policy |

### How I'd decide

- Running on **Kubernetes** → likely neither: use Kubernetes Services (or a mesh).
- Spring-only estate on VMs, want simplicity → **Eureka**.
- Polyglot services, need health checks done by the platform, KV config, multi-datacenter or a path to mesh → **Consul**.
- Also weigh team experience, existing HashiCorp tooling, and licence constraints.

## Q18. What is the difference between client-side and server-side load balancing?

| | **Client-side load balancing** | **Server-side load balancing** |
|---|---|---|
| Where the decision happens | Inside the calling application (library) | In a separate load balancer/proxy |
| Instance list from | Service discovery (Eureka, Consul, Kubernetes API) | LB configuration / platform |
| Network path | Client → instance directly | Client → LB → instance |
| Examples | **Spring Cloud LoadBalancer**, gRPC client-side LB | AWS ALB/NLB, NGINX/HAProxy, kube-proxy, Envoy sidecar |
| Pros | No extra hop, no central bottleneck, request-aware logic (hints, zones, sticky), retries on another instance | Clients stay simple and polyglot; central control, TLS termination |
| Cons | Logic in every client; consistent behaviour across languages is hard; stale instance lists | Extra hop/latency, LB must scale and be HA, may cost money |

### When client-side is needed even on Kubernetes

Long-lived HTTP/2 or **gRPC** connections: kube-proxy balances **connections**, not requests, so one client may send all its requests to one pod. Options: client-side balancing over a headless Service, or an L7 proxy/mesh.

## Q19. How does Spring Cloud LoadBalancer select a service instance for an outgoing request?

### The pipeline

```text
@LoadBalanced RestClient / WebClient / Feign / Gateway "lb://inventory-service"
   -> LoadBalancerInterceptor / ReactorLoadBalancerExchangeFilterFunction
   -> ReactorServiceInstanceLoadBalancer for "inventory-service"  (RoundRobin by default)
        <- ServiceInstanceListSupplier chain:
             DiscoveryClient supplier (Eureka/Consul/Kubernetes/simple config)
             -> caching (Caffeine if on classpath, TTL 35 s by default)
             -> optional filters: health-check, zone-preference, same-instance,
                request-based sticky session, hint-based, weighted, subset
   -> chosen ServiceInstance -> URI rewritten to http://10.0.4.22:8080/...
```

### Algorithms

| Implementation | Behaviour |
|---|---|
| `RoundRobinLoadBalancer` (default) | Cycles through instances (position starts at a random index) |
| `RandomLoadBalancer` | Random instance |
| Custom | Implement `ReactorServiceInstanceLoadBalancer` |

### Configuration examples

```yaml
spring:
  cloud:
    loadbalancer:
      configurations: zone-preference      # or health-check, same-instance-preference,
                                           # request-based-sticky-session, weighted, subset
      zone: eu-west-1a
      cache:
        ttl: 10s
      retry:
        enabled: true
        max-retries-on-same-service-instance: 0
        max-retries-on-next-service-instance: 1
        retryable-status-codes: 502,503
```

```java
@LoadBalancerClient(name = "inventory-service", configuration = RandomLbConfig.class)
class LbClients { }

class RandomLbConfig {              // not a @Configuration picked by component scan
    @Bean
    ReactorLoadBalancer<ServiceInstance> randomLb(Environment env,
            LoadBalancerClientFactory factory) {
        String name = env.getProperty(LoadBalancerClientFactory.PROPERTY_NAME);
        return new RandomLoadBalancer(
                factory.getLazyProvider(name, ServiceInstanceListSupplier.class), name);
    }
}
```

### Notes

- Each service ID gets its own **child application context** with its LB configuration.
- **Retries** on the next instance help during deploys, but only for idempotent requests (configure per method/status).
- Health-check supplier pings instances itself; useful with the "simple" discovery client where no registry health exists.

## Q20. How would you migrate an application using Ribbon to Spring Cloud LoadBalancer?

Ribbon (Netflix, in maintenance since 2018) was **removed in Spring Cloud 2020.0**. Upgrading Spring Boot/Cloud forces the migration.

### Steps

1. **Upgrade dependencies**: align Spring Boot and the Spring Cloud release train (BOM). Remove `spring-cloud-starter-netflix-ribbon`; add `spring-cloud-starter-loadbalancer` (often pulled in by Eureka/Consul/Feign starters). Add Caffeine for production caching.
2. **Keep `@LoadBalanced`**: `@LoadBalanced RestTemplate`/`WebClient.Builder` continue to work, now backed by Spring Cloud LoadBalancer. (Prefer migrating `RestTemplate` to `RestClient` too, since `RestTemplate` is deprecated in Spring Framework 7.1.)
3. **Translate configuration** using the mapping below.
4. **Replace custom Ribbon code**: `IRule` implementations become `ReactorServiceInstanceLoadBalancer`; `ServerListFilter`/`IPing` become a `ServiceInstanceListSupplier` (or the built-in health-check supplier); `@RibbonClient` becomes `@LoadBalancerClient`.
5. **Retries**: Ribbon's `MaxAutoRetries`/`MaxAutoRetriesNextServer` become LoadBalancer retry properties (needs Spring Retry for blocking clients). Review: some teams relied on Ribbon retries implicitly.
6. **Timeouts**: Ribbon `ReadTimeout`/`ConnectTimeout` moved to the HTTP client (`RestClient` request factory, Feign `spring.cloud.openfeign.client.config.*`).
7. **Test**: instance failover, zone preference, retries during rolling deployments, and load distribution in a staging environment.

### Configuration mapping

| Ribbon | Spring Cloud LoadBalancer |
|---|---|
| `inventory.ribbon.NFLoadBalancerRuleClassName` (`RoundRobinRule`, `RandomRule`) | Default round robin, or `@LoadBalancerClient(configuration = ...)` with `RandomLoadBalancer`/custom |
| `inventory.ribbon.listOfServers=host1:8080,host2:8080` | `spring.cloud.discovery.client.simple.instances.inventory[0].uri=http://host1:8080` |
| `ZoneAvoidanceRule`, zone awareness | `spring.cloud.loadbalancer.configurations=zone-preference` + `spring.cloud.loadbalancer.zone` |
| `IPing`, `NIWSDiscoveryPing` | `health-check` configuration |
| `MaxAutoRetries` | `spring.cloud.loadbalancer.retry.max-retries-on-same-service-instance` |
| `MaxAutoRetriesNextServer` | `...retry.max-retries-on-next-service-instance` |
| `OkToRetryOnAllOperations` | `...retry.retry-on-all-operations` (careful with non-idempotent requests) |
| `ServerListRefreshInterval` | `spring.cloud.loadbalancer.cache.ttl` |
| `@RibbonClient(name, configuration)` | `@LoadBalancerClient(name, configuration)` |

## Q21. What is Spring Cloud OpenFeign, and how do you define and use a declarative HTTP client?

### Meaning

**OpenFeign** lets you define an HTTP client as a **Java interface** with Spring MVC annotations; Spring Cloud generates the implementation, integrated with LoadBalancer, circuit breakers, encoders/decoders and interceptors.

**Status note:** Spring Cloud OpenFeign is **feature-complete** (maintained, but no major new features). For new code Spring recommends **HTTP service interfaces** (`@HttpExchange`) with `RestClient`, which give the same declarative style natively (example at the end).

### Defining and using a Feign client

```java
@SpringBootApplication
@EnableFeignClients
public class OrderServiceApplication { ... }

@FeignClient(name = "inventory-service", path = "/api/stock",
             fallbackFactory = InventoryFallbackFactory.class)
public interface InventoryClient {

    @GetMapping("/{sku}")
    StockLevel getStock(@PathVariable("sku") String sku);

    @PostMapping("/reservations")
    ReservationResult reserve(@RequestBody ReserveRequest request,
                              @RequestHeader("Idempotency-Key") String key);
}

@Service
class CheckoutService {
    private final InventoryClient inventory;
    CheckoutService(InventoryClient inventory) { this.inventory = inventory; }

    void checkout(Cart cart) {
        ReservationResult r = inventory.reserve(ReserveRequest.of(cart), cart.id());
        ...
    }
}
```

```yaml
spring:
  cloud:
    openfeign:
      client:
        config:
          default:
            connect-timeout: 1000
            read-timeout: 2000
            logger-level: basic
          inventory-service:
            read-timeout: 1500
      circuitbreaker:
        enabled: true               # Resilience4j via Spring Cloud CircuitBreaker
      httpclient:
        hc5:
          enabled: true             # Apache HttpClient 5 with connection pooling
```

### Error handling

- Non-2xx responses throw `FeignException` by default; customise with an `ErrorDecoder` to map 404 → `null`/domain exception, 409 → conflict exception, 5xx → retryable exception.
- Fallbacks (`fallback`/`fallbackFactory`) run when the circuit breaker is open or the call fails; make them honest (File 19).

### The recommended alternative: HTTP service interface

```java
@HttpExchange("/api/stock")
public interface InventoryHttp {
    @GetExchange("/{sku}")
    StockLevel getStock(@PathVariable String sku);
}

@Bean
InventoryHttp inventoryHttp(@LoadBalanced RestClient.Builder builder) {
    RestClient client = builder.baseUrl("http://inventory-service").build();
    return HttpServiceProxyFactory.builderFor(RestClientAdapter.create(client))
            .build().createClient(InventoryHttp.class);
}
```

(Spring Framework 7 adds `@ImportHttpServices` to register such interfaces in groups without boilerplate.)

## Q22. How would you configure OpenFeign to resolve service names through discovery and distribute requests across instances?

### Setup

1. Dependencies: `spring-cloud-starter-openfeign`, a discovery client (`spring-cloud-starter-netflix-eureka-client`, Consul or Kubernetes), and `spring-cloud-starter-loadbalancer` (plus Caffeine for caching).
2. Declare the client by **service ID only**, without a `url`: `@FeignClient(name = "inventory-service")`.
3. Feign then uses the **load-balanced** client: for each call, Spring Cloud LoadBalancer resolves `inventory-service` via the `DiscoveryClient` and picks an instance (round robin by default).

```java
@FeignClient(name = "inventory-service")          // no url -> discovery + load balancing
public interface InventoryClient {
    @GetMapping("/api/stock/{sku}")
    StockLevel getStock(@PathVariable("sku") String sku);
}
```

```yaml
spring:
  application:
    name: order-service
  cloud:
    loadbalancer:
      configurations: zone-preference
      zone: eu-west-1a
      retry:
        enabled: true
        max-retries-on-next-service-instance: 1
      cache:
        ttl: 10s
eureka:
  client:
    service-url:
      defaultZone: http://eureka:8761/eureka/
```

### Points to verify

- If `url` is set (`@FeignClient(name = "x", url = "${inventory.url}")`), discovery and load balancing are **bypassed**: use that only for external APIs or local testing.
- Per-client LB configuration: `@LoadBalancerClient(name = "inventory-service", configuration = ...)`.
- Without a registry (local or tests): `spring.cloud.discovery.client.simple.instances.inventory-service[0].uri=http://localhost:8082`.
- On **Kubernetes** with Spring Cloud Kubernetes discovery, or simply `url = "http://inventory-service"` resolved by cluster DNS (server-side LB).
- Confirm distribution with metrics per instance (or logs of the chosen instance) during a load test; check behaviour during a rolling deploy (retries to the next instance on connection refused).

## Q23. How would you use a Feign `RequestInterceptor` to propagate required headers between services?

### Which headers usually need propagation

| Header | Purpose |
|---|---|
| `Authorization` (user JWT) or a service token | Downstream authorization |
| `X-Correlation-Id` / `X-Request-Id` | Log correlation (tracing headers `traceparent` are propagated automatically by Micrometer Tracing) |
| `Accept-Language`, `X-Tenant-Id` | Localisation, multi-tenancy |
| Feature flags / canary routing headers | Consistent routing through the call chain |

### Interceptor

```java
@Configuration
class FeignHeaderPropagation {

    private static final List<String> HEADERS =
            List.of("X-Correlation-Id", "X-Tenant-Id", "Accept-Language");

    @Bean
    RequestInterceptor propagateHeaders() {
        return template -> {
            if (!(RequestContextHolder.getRequestAttributes()
                    instanceof ServletRequestAttributes attrs)) {
                return;  // not in a web request (job, consumer)
            }
            HttpServletRequest incoming = attrs.getRequest();
            for (String h : HEADERS) {
                String value = incoming.getHeader(h);
                if (value != null && !template.headers().containsKey(h)) {
                    template.header(h, value);
                }
            }
        };
    }

    @Bean
    RequestInterceptor bearerToken() {                   // forward the user's JWT
        return template -> {
            Authentication auth = SecurityContextHolder.getContext().getAuthentication();
            if (auth instanceof JwtAuthenticationToken jwt) {
                template.header(HttpHeaders.AUTHORIZATION,
                        "Bearer " + jwt.getToken().getTokenValue());
            }
        };
    }
}
```

Beans of type `RequestInterceptor` in the main context apply to **all** Feign clients; register them in a client-specific `configuration` class to scope them to one client.

### Pitfalls

- **ThreadLocal context**: `RequestContextHolder` and `SecurityContextHolder` are thread-bound. With `@Async`, `CompletableFuture`, or Feign calls inside a circuit breaker running on another thread (Resilience4j `TimeLimiter`/thread-pool bulkhead), the context is empty. Use context propagation (Micrometer `ContextSnapshot`, `DelegatingSecurityContextExecutor`) or capture values before switching threads.
- **Don't forward everything**: copying all incoming headers leaks `Host`, `Content-Length`, cookies and hop-by-hop headers and can break requests.
- **Token forwarding vs token exchange**: forwarding the user's token is simple but grants downstream services the user's full token. For stricter security, use the OAuth2 **client credentials** flow for service identity or **token exchange** (RFC 8693) for a downscoped token.
- Kafka consumers and batch jobs have no incoming HTTP request: provide correlation IDs from message headers instead.

## Q24. How would you set up Spring Cloud Config Server and connect multiple Spring Boot services to it?

### Config Server

```java
@SpringBootApplication
@EnableConfigServer                              // spring-cloud-config-server
public class ConfigServerApplication { ... }
```

```yaml
server.port: 8888
spring:
  cloud:
    config:
      server:
        git:
          uri: https://git.example.com/platform/config-repo.git
          default-label: main
          search-paths: '{application}'          # folder per service (optional)
          clone-on-start: true
          username: ${GIT_USER}
          password: ${GIT_TOKEN}
  security:
    user:
      name: config
      password: ${CONFIG_SERVER_PASSWORD}
encrypt:
  key: ${CONFIG_ENCRYPT_KEY}             # for {cipher} values (or a Vault backend)
```

Backends: Git (most common), Vault, JDBC, AWS S3/Parameter Store/Secrets Manager, native filesystem; several can be combined (composite).

### Clients (each service)

Add `spring-cloud-starter-config` and import the config server:

```yaml
spring:
  application:
    name: order-service                          # selects order-service*.yml
  profiles:
    active: prod
  config:
    import: "optional:configserver:http://config:8888"   # drop optional: to fail fast
  cloud:
    config:
      username: config
      password: ${CONFIG_SERVER_PASSWORD}
      fail-fast: true
      retry:
        max-attempts: 10
```

The client requests `GET /order-service/prod/main` and receives property sources in priority order: `order-service-prod.yml`, `order-service.yml`, `application-prod.yml`, `application.yml`.

### Production considerations

- Run **multiple Config Server instances** behind a load balancer (or register it in discovery).
- Secure it (Basic auth/mTLS/OAuth2), and keep secrets in **Vault** or encrypted.
- Clients cache what they loaded; a Config Server outage affects **startup**, not running services (design fail-fast/retry accordingly).
- Runtime refresh: `@RefreshScope` beans + `/actuator/refresh`, or **Spring Cloud Bus** (`/actuator/busrefresh` broadcasts over Kafka/RabbitMQ) (Q39).
- On Kubernetes, many teams use **ConfigMaps/Secrets** (optionally Spring Cloud Kubernetes Config) instead of a Config Server.

## Q25. How would you organize shared, service-specific, and environment-specific configuration in a centralized configuration repository?

### Repository layout

```text
config-repo/
├── application.yml                 # shared by ALL services, all environments
├── application-dev.yml             # shared, dev only
├── application-prod.yml            # shared, prod only (e.g. observability endpoints)
├── order-service.yml               # order-service, all environments
├── order-service-dev.yml
├── order-service-prod.yml
├── payment-service.yml
├── payment-service-prod.yml
└── README.md                        # ownership, conventions, review rules
```

### Precedence (highest first)

```text
order-service-prod.yml  >  order-service.yml  >  application-prod.yml  >  application.yml
(then the service's own packaged application.yml defaults)
```

### What goes where

| Level | Examples |
|---|---|
| `application.yml` (shared) | Actuator exposure, tracing sampling defaults, Jackson settings, common timeouts, logging pattern |
| `application-{env}.yml` | Environment endpoints: Kafka bootstrap servers, OTLP collector URL, Eureka URL |
| `{service}.yml` | Service behaviour: feature flags, business limits, pool sizes, topic names |
| `{service}-{env}.yml` | Environment-specific overrides for that service: DB URL, scaling-related settings |
| **Not in Git** | Passwords, API keys, private keys: Vault/secret manager references, or `{cipher}` values at minimum |
| In the service jar | Safe defaults so the service runs locally and in tests without the config server |

### Practices

- **Labels/branches** for versions (`main` for prod, or tags pinned per release) so a rollback can pin the previous label.
- **Pull-request reviews** with CODEOWNERS per service file; automated validation (YAML lint, schema checks, `@ConfigurationProperties` validation in a CI test that boots the service with each environment's config).
- Avoid **duplicating** the same value in many service files: move it to the shared file.
- Keep **environment differences minimal**: the same keys everywhere, different values only.
- Document every custom property (use `@ConfigurationProperties` with metadata for IDE help).

## Q26. How would you configure an API gateway to route requests to dynamically discovered service instances?

### Spring Cloud Gateway Server WebFlux with Eureka

Dependencies: `spring-cloud-starter-gateway-server-webflux`, `spring-cloud-starter-netflix-eureka-client`, `spring-cloud-starter-loadbalancer`.

```yaml
spring:
  application:
    name: api-gateway
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: orders
              uri: lb://order-service              # resolved via discovery + LoadBalancer
              predicates:
                - Path=/api/orders/**
              filters:
                - StripPrefix=1                    # /api/orders/42 -> /orders/42
                - name: CircuitBreaker
                  args:
                    name: orders
                    fallbackUri: forward:/fallback/orders
                - name: RequestRateLimiter
                  args:
                    redis-rate-limiter.replenishRate: 50
                    redis-rate-limiter.burstCapacity: 100
                    key-resolver: "#{@userKeyResolver}"
            - id: catalog
              uri: lb://catalog-service
              predicates:
                - Path=/api/catalog/**
              filters:
                - StripPrefix=1
          httpclient:
            connect-timeout: 1000
            response-timeout: 3s
          # Optional: automatic routes for every registered service
          discovery:
            locator:
              enabled: false                       # explicit routes are safer
```

(Before Spring Cloud 2025.0 the same properties lived under `spring.cloud.gateway.*` and the starter was `spring-cloud-starter-gateway`.)

### Java DSL alternative

```java
@Bean
RouteLocator routes(RouteLocatorBuilder b) {
    return b.routes()
            .route("orders", r -> r.path("/api/orders/**")
                    .filters(f -> f.stripPrefix(1).retry(c -> c.setRetries(1)))
                    .uri("lb://order-service"))
            .build();
}
```

### How `lb://` works

The gateway's `ReactiveLoadBalancerClientFilter` asks Spring Cloud LoadBalancer for an instance of `order-service`, which gets the instance list from the discovery client (cached), applies the configured algorithm, and rewrites the URI to the chosen instance.

### Notes

- **Discovery locator** (`discovery.locator.enabled=true`) creates routes like `/order-service/**` for every registered service automatically: convenient, but it exposes **all** services. Prefer explicit routes.
- On **Kubernetes**, use `uri: http://order-service:8080` (cluster DNS) or Spring Cloud Kubernetes discovery.
- The Web MVC variant (`spring-cloud-starter-gateway-server-webmvc`) offers similar routing on servlet stacks, with virtual threads.

## Q27. Which responsibilities belong in an API gateway, and which should remain within individual services?

| Belongs in the gateway (cross-cutting, edge) | Stays in services (business and domain) |
|---|---|
| Routing, path rewriting, API versioning routes | **Business rules and validation** (pricing, eligibility, order rules) |
| TLS termination, CORS | **Fine-grained authorization** ("can this user see order 42?") |
| **Coarse authentication**: validate tokens, reject anonymous calls | Data access and ownership |
| Rate limiting, quotas, IP allow/deny, request size limits | Domain workflows, sagas |
| Request/response header manipulation, correlation ID injection | Business error handling and meaningful error responses |
| Edge observability: access logs, metrics per route | Domain events |
| Simple resilience: timeouts, limited retries, circuit breakers per route | Transactions |
| Response caching of public content | Data transformation that depends on domain knowledge |
| Optional: BFF aggregation for specific clients (Q28) | |

### Why keep business logic out

- The gateway is shared by all teams: business logic there couples everyone to one deployable (a new monolith at the edge).
- It becomes a release bottleneck and a single point of failure.
- Services must still **defend themselves**: authorization and validation can't rely only on the gateway, because internal traffic may bypass it (zero-trust: validate the JWT again in each service, or use mTLS + service identity).

### Rule of thumb

If the logic needs to know **what an order or product is**, it belongs in a service. If it applies the same way to **any** request, it may belong in the gateway.

## Q28. How would you implement request aggregation when a client needs information from several microservices?

Example: the mobile "order details" screen needs the order (order-service), product details (catalog-service), shipment tracking (shipping-service) and payment status (payment-service).

### Options

| Option | How | Pros | Cons |
|---|---|---|---|
| **Client calls each service** | 4 HTTP calls from the app | No backend work | Chatty over mobile networks; client knows internal topology; slow |
| **Aggregation at the gateway** | Gateway route handler calls services in parallel and merges | One round-trip | Business logic creeps into the shared gateway |
| **Backend-for-Frontend (BFF)** | A small service per client type (mobile BFF, web BFF) owned by the client team, composes calls | Tailored payloads, team autonomy, gateway stays thin | Another service to run |
| **GraphQL gateway/federation** | Client queries exactly the fields it needs; resolvers call services | Flexible for many screens | Complexity, N+1 resolver issues, caching harder |
| **Pre-composed read model (CQRS)** | A view service builds an "order details" projection from events | Fast reads, no runtime fan-out | Eventual consistency, extra storage and pipelines |

### BFF implementation with parallel calls and partial failure handling

```java
@GetMapping("/mobile/orders/{id}")
public Mono<OrderDetailsView> details(@PathVariable Long id) {
    Mono<Order> order = orderClient.get(id);                                // required
    Mono<List<Product>> products = order.flatMap(o -> catalogClient.getMany(o.skus()));
    Mono<Optional<Shipment>> shipment = shippingClient.forOrder(id)
            .map(Optional::of)
            .timeout(Duration.ofMillis(300))
            .onErrorReturn(Optional.empty());                               // optional part
    Mono<PaymentStatus> payment = paymentClient.status(id)
            .timeout(Duration.ofMillis(300))
            .onErrorReturn(PaymentStatus.UNKNOWN);

    return Mono.zip(order, products, shipment, payment)
            .map(t -> OrderDetailsView.of(t.getT1(), t.getT2(), t.getT3(), t.getT4()));
}
```

(With Spring MVC on virtual threads, the same pattern works with `CompletableFuture`s or structured concurrency.)

### Design rules

- Call independent services **in parallel**; set **per-call timeouts** within an overall budget.
- Decide which parts are **required** (fail the request) and which are **optional** (degrade with a clear "unavailable" marker, not fake data).
- Use **batch endpoints** (`GET /products?ids=1,2,3`) to avoid N calls.
- Cache stable data (product details) in the BFF.
- Propagate auth and tracing headers.

## Q29. What role does Spring Cloud Stream play in asynchronous communication between services?

### Meaning

**Spring Cloud Stream** is a framework for building **message-driven microservices** with a **binder abstraction**: you write plain Java functions, and binders connect them to Kafka, RabbitMQ, Pulsar, Solace, Kinesis, Google Pub/Sub or Azure Event Hubs.

### Functional programming model

```java
@Configuration
class PaymentEvents {

    @Bean
    Function<OrderPlaced, PaymentRequested> requestPayment() {  // in: orders, out: payments
        return order -> new PaymentRequested(order.orderId(), order.total());
    }

    @Bean
    Consumer<PaymentCompleted> onPaymentCompleted(OrderService orders) {
        return event -> orders.markPaid(event.orderId());
    }
}
```

```yaml
spring:
  cloud:
    function:
      definition: requestPayment;onPaymentCompleted
    stream:
      bindings:
        requestPayment-in-0:
          destination: orders.placed          # Kafka topic / Rabbit exchange
          group: payment-service              # consumer group: one delivery per group
        requestPayment-out-0:
          destination: payments.requested
        onPaymentCompleted-in-0:
          destination: payments.completed
          group: order-service
          consumer:
            max-attempts: 3
      kafka:
        bindings:
          onPaymentCompleted-in-0:
            consumer:
              enable-dlq: true
              dlq-name: payments.completed.dlq
      binders:
        kafka:
          type: kafka
```

Producing on demand: `StreamBridge.send("orders.placed", event)`.

### What it gives you

| Feature | Benefit |
|---|---|
| Binder abstraction | Business code independent of broker APIs; switch or test with the test binder |
| **Consumer groups** and **partitioning** | Load sharing and per-key ordering across instances |
| Message conversion | JSON/Avro with content-type negotiation, schema registry integration |
| Error handling | Retries, DLQ per binding |
| Observability | Micrometer tracing across messages |

### When to use plain Spring Kafka instead

When you need Kafka-specific control (transactions, exactly-once processing, manual offset management details, Kafka Streams topologies beyond the binder's support), **Spring for Apache Kafka** directly is often clearer. Spring Cloud Stream shines for broker-agnostic, simple event flows.

## Q30. How would you arrange message delivery when five different microservices must each receive the same event?

Use **publish-subscribe** with **one subscription per service**, and **competing consumers within each service**.

### With Kafka

```text
Topic: orders.placed (partitions 0..11)
 ├─ consumer group "payment-service"       (3 instances share partitions)
 ├─ consumer group "inventory-service"     (2 instances)
 ├─ consumer group "notification-service"
 ├─ consumer group "loyalty-service"
 └─ consumer group "analytics-service"
Each GROUP receives every event once; within a group each event goes to one instance.
```

- Each service uses its **own `group.id`** (Spring Cloud Stream `group:` property, or `@KafkaListener(groupId = "payment-service")`).
- Each group keeps its **own offsets**: a slow analytics service doesn't affect payments; a new service can start from the beginning and replay.
- Partition by `orderId` key to preserve per-order ordering in every group.

### With RabbitMQ

```text
Exchange "orders" (topic/fanout)
 ├─ queue "payment.orders-placed"       bound with routing key order.placed
 ├─ queue "inventory.orders-placed"
 ├─ queue "notification.orders-placed"
 ├─ queue "loyalty.orders-placed"
 └─ queue "analytics.orders-placed"
Instances of one service compete on their own queue.
```

(Spring Cloud Stream's Rabbit binder creates exactly this: a durable queue per `group`.)

### Design points

| Point | Practice |
|---|---|
| Publishing reliably | Transactional **outbox** in the order service so the event is never lost after the order commits |
| Contract | A versioned, documented event schema (Avro/JSON Schema in a registry); additive changes only |
| Idempotent consumers | At-least-once delivery means duplicates; dedupe by event ID |
| Independent failure handling | Retries and DLQ **per consumer group/queue**; one failing consumer doesn't block others |
| Don't use a queue (point-to-point) | Five services on one queue would **compete**, each event reaching only one of them |
| Avoid synchronous fan-out | Order service calling five services directly couples it to all of them |

# Part 3: Advanced and Scenario-Based Questions

## Q31. How would you incrementally migrate a large Spring Boot monolith into independently deployable microservices?

### Strategy: Strangler Fig, one capability at a time

```text
Phase 0:  Clients -> Monolith
Phase 1:  Clients -> Gateway -> Monolith        (gateway in front, no behaviour change)
Phase 2:  Clients -> Gateway -> /api/notifications/** -> Notification service
                             -> everything else      -> Monolith
Phase n:  Monolith shrinks until it is one service among many (or disappears)
```

### Steps

1. **Define the target and the reasons**: which pains are we solving (deploy coupling, scaling, team contention)? Without a reason, a modular monolith may be enough.
2. **Modularise inside the monolith first**: identify bounded contexts (Q5), restructure packages into modules, remove cross-module database access and circular dependencies, introduce internal APIs/events. Tools: Spring Modulith (verifies module boundaries, publishes application events), ArchUnit.
3. **Put a gateway (or routing layer) in front** so traffic can be redirected per route without clients noticing.
4. **Build platform foundations**: CI/CD per service, container images, observability (tracing, logs, metrics), service-to-service security, contract testing, Kafka/outbox.
5. **Pick the first service** carefully: low-risk, loosely coupled, high value (notifications, search, catalog read side). Avoid starting with the core transactional heart (orders/payments).
6. **Extract with data**: the new service gets **its own database**; synchronise data during transition (Q34): CDC from monolith tables, or dual-write via events, then switch ownership.
7. **Redirect traffic gradually**: canary/percentage routing at the gateway, shadow traffic, feature flags; compare results.
8. **Remove the old code path** from the monolith once stable (don't keep two implementations indefinitely).
9. **Repeat**, measuring outcomes: deployment frequency, lead time, incident rate, latency.

### Techniques that reduce risk

| Technique | Use |
|---|---|
| **Anti-corruption layer** | The new service translates the monolith's model so legacy concepts don't leak in |
| **Branch by abstraction** | Introduce an interface in the monolith, implement it via a remote call to the new service behind a flag |
| **Events from the monolith** | Monolith publishes domain events (outbox) the new services consume |
| **Parallel run / shadow reads** | Call both implementations, compare, serve the old result until confident |
| **Contract tests** | Protect the API between monolith and new service |

### Common mistakes

Extracting too many services at once, splitting by technical layer, sharing the monolith's database with new services long-term, synchronous call chains replacing in-process calls without resilience, and no observability before the first extraction.

## Q32. How would you divide an application into catalog, order, payment, search, and notification services while defining clear ownership?

### Step 1: Clarify requirements

- **Capabilities**:
  - Browse/search products.
  - Place orders.
  - Take payments.
  - Notify customers.
  - Manage the catalogue.
- **Expected outcome**: each service has one owning team, its own data, a clear API/event contract, and can be deployed independently.
- **Consistency needs**:
  - Order + payment state must be correct.
  - Search may lag a few seconds.
  - Notifications are at-least-once.
- **Non-functional**:
  - Checkout p99 under 800 ms.
  - Search p99 under 200 ms.
  - Peak 2,000 orders/min during sales.
  - Catalogue of 2 million products.

### Step 2: Estimate scale

- Search: ~3,000 queries/s at peak (browse-heavy, 50:1 read/write ratio vs orders).
- Orders: ~35/s at peak; payments similar plus webhook callbacks.
- Catalogue changes: ~50,000 product updates/day (prices, stock flags, descriptions).
- Notifications: ~3 per order (confirmation, shipped, delivered) ≈ 100/s at peak.
- **What this tells us:** search and catalogue reads dominate and need independent scaling and a search engine; order/payment need strong consistency and careful saga design; notifications are naturally asynchronous.

### Step 3: High-level design

```text
                 Clients
                    |
               API Gateway (auth, routing, rate limits)
     +--------------+---------------+--------------+
     v              v               v              v
 Catalog svc     Search svc      Order svc      Payment svc --> PSP (Stripe/Adyen)
 (PostgreSQL)    (OpenSearch)    (PostgreSQL)   (PostgreSQL)
     |  ProductChanged   ^           | OrderPlaced  ^   PaymentCompleted/Failed
     +---- Kafka --------+           +---- Kafka ---+------------------+
                                                     |                 |
                                              Notification svc   (Order consumes payment
                                              (templates, log)    results)
```

### Step 4: Deep dive

**Ownership table**

| Service | Team | Owns (source of truth) | Exposes | Consumes |
|---|---|---|---|---|
| **Catalog** | Merchandising | Products, categories, attributes, base prices | `GET /products/{id}`, batch get; `ProductChanged` events | — |
| **Search** | Discovery | Search index (a **read model**, not a source of truth) | `GET /search?q=` with facets | `ProductChanged`, stock-status events |
| **Order** | Checkout | Orders, lines (price snapshots), order state machine, saga state | `POST /orders`, `GET /orders/{id}`; `OrderPlaced`, `OrderConfirmed`, `OrderCancelled` | `PaymentCompleted/Failed`, inventory results |
| **Payment** | Payments | Payment attempts, refunds, PSP references | `POST /payments` (idempotency key), PSP webhooks; `PaymentCompleted/Failed/Refunded` | `OrderPlaced` (or command from order) |
| **Notification** | Customer comms | Templates, preferences, delivery log | Admin APIs | Order/payment/shipping events |

**Key decisions**

- **Price at checkout**: Order calls Catalog synchronously for current prices (and validates), then **snapshots** them into order lines; later price changes don't affect the order.
- **Order ↔ Payment**: orchestrated saga in Order (state: `PENDING_PAYMENT → PAID → CONFIRMED`, or `PAYMENT_FAILED`); Payment is idempotent per order ID; outbox on both sides.
- **Search** builds its index from Catalog events (CDC or outbox), with a full re-index job for recovery; it never writes to Catalog.
- **Notification** is purely event-driven; it stores a delivery log with a unique key `(eventId, channel)` to avoid duplicate emails.
- **No shared database**: each service has its own schema/credentials; cross-service reads via APIs or events.
- **Contracts**: OpenAPI for REST, Avro/JSON Schema in a schema registry for events, consumer-driven contract tests (Spring Cloud Contract/Pact).

**Example event**

```json
{ "eventId": "8c1e...", "type": "OrderPlaced", "version": 2,
  "occurredAt": "2026-12-10T10:15:00Z",
  "orderId": "ORD-10042", "customerId": "C-77",
  "lines": [{"sku": "SKU-1", "qty": 2, "unitPrice": "19.99"}],
  "total": "39.98", "currency": "EUR" }
```

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Search as event-fed read model | Fast, independently scalable | Eventual consistency (seconds); re-index tooling |
| Synchronous price check at checkout | Correct prices | Runtime dependency on Catalog: needs timeouts, cache, fallback rules |
| Orchestrated payment saga | Clear state, easy to monitor | Order service holds workflow logic |
| Events for notifications | Decoupled, resilient | At-least-once duplicates handled by delivery log |
| Separate teams per service | Autonomy | Contract governance needed |

**Bottlenecks**: Catalog read load (cache product data in Order/Search; batch endpoints), hot products during sales, Kafka partitioning by `orderId`/`productId` for ordering, PSP latency (async confirmation + webhooks).

### Before/after: how an answer sounds

**Before**

> "We create five services, each with its own database, and they call each other via REST."

**After**

> "Each service maps to a bounded context with one owning team and one source of truth. Catalog owns products and publishes changes; Search is a read model built from those events. Order owns the order and its state machine, snapshots prices from Catalog at checkout and orchestrates payment through events with an outbox. Payment is idempotent per order and talks to the PSP. Notification only consumes events and keeps a delivery log to avoid duplicates. Contracts are versioned OpenAPI and schema-registry events with consumer-driven contract tests."

### Remember this

**A service boundary is defined by the data it owns and the decisions it makes, not by the endpoints it exposes.**

### Quick self-check

Search shows a product as in stock, but checkout says it's unavailable. Is the design broken?

*(Answer: Not necessarily. Search is an eventually consistent read model; Order/Inventory are the source of truth at checkout. The design should make lag small and visible, handle the rejection gracefully, and monitor event-processing lag.)*

## Q33. What signs indicate that a microservices system has become a distributed monolith, and how would you address them?

### Signs

| Sign | What it looks like |
|---|---|
| **Lock-step deployments** | A feature requires deploying 4 services together, in a specific order |
| **Shared database** | Services read/write each other's tables; schema change needs a cross-team meeting |
| **Long synchronous call chains** | A → B → C → D for one request; if D is down, everything fails |
| **Chatty interactions** | Dozens of calls per request; latency dominated by network hops |
| **Shared libraries with domain models** | A "common-model" jar every service must upgrade simultaneously |
| **Distributed transactions everywhere** | Many operations need sagas across many services: boundaries split one consistency unit |
| **Cascading failures** | One slow service degrades the whole platform |
| **No team ownership** | Every team touches every service |
| **Breaking API changes** | Consumers break on every release; no versioning or contract tests |
| **Can't test a service alone** | Needs the whole system running |

### How to address

1. **Re-examine boundaries**: services that always change together should be **merged**; split along business capabilities and data ownership (Q5). Merging is a valid fix.
2. **Remove shared database access**: one owner per table; others use APIs/events/read models (Q34).
3. **Replace synchronous chains with events** where the caller doesn't need an immediate answer; keep local copies of reference data.
4. **Make APIs backward compatible**: tolerant readers, additive changes, versioning, consumer-driven contract tests; deploy independently in any order.
5. **Shrink shared libraries** to technical concerns only (logging, tracing); no shared domain entities.
6. **Add resilience**: timeouts, circuit breakers, bulkheads (File 19).
7. **Align teams to services** (one owner each).
8. Measure progress: deployment independence (% of deploys that touch one service), change failure rate, lead time.

## Q34. How would you migrate services away from a shared database without disrupting existing functionality?

### Starting point

```text
order-service  ---\
billing-service ----> shared DB: orders, invoices, customers (everyone reads/writes)
report-service ---/
```

Goal: `orders` owned by order-service only; others get data via API/events.

### Steps

1. **Map access**: which service reads/writes which tables and columns (DB audit logs, `pg_stat_statements` by application user, code search). Give each service its **own DB user** to make access visible.
2. **Assign ownership**: decide the single owner of each table.
3. **Stop new coupling**: no new cross-service queries; code reviews and DB permissions enforce it.
4. **Provide alternatives for readers**: an **API** on the owner (`GET /orders?customerId=`); **events** (`OrderPlaced`, `OrderUpdated`) via outbox or **CDC (Debezium)** so consumers build local read models; and temporarily a **read-only database view** with a stable contract (decouples readers from the physical schema).
5. **Move writers** first (the most dangerous coupling): other services call the owner's API instead of writing tables.
6. **Migrate readers** to APIs/read models one by one; verify results match (shadow reads).
7. **Split physically**: move the owner's tables to its own schema/database. Use logical replication/CDC to keep data in sync during cutover, then switch the connection string, with a short write freeze or a dual-write window.
8. **Revoke** old grants; remove views; monitor for errors.

### Techniques for no-disruption cutover

| Technique | Use |
|---|---|
| **Expand/contract** schema changes | Add new structures, migrate, then remove old ones in later releases |
| **CDC replication** | Keep the new database in sync with the old tables until switch-over |
| **Dual writes with reconciliation** (careful) | Temporary; prefer CDC or outbox to avoid inconsistency |
| **Feature flags / gateway routing** | Switch readers gradually; instant rollback |
| **Data comparison jobs** | Row counts, checksums between old and new stores |

### Pitfalls

Reports that join everything (move them to a data warehouse fed by CDC), foreign keys across service boundaries (replace with IDs and eventual consistency), and transactions that spanned tables of two future services (redesign as saga or keep together).

## Q35. Service A publishes an event consumed by Service B, which then calls Service C synchronously. How would you evaluate this communication design?

```text
A --(event: OrderPlaced)--> Kafka --> B (consumer) --HTTP--> C
```

### Questions I'd ask

| Question | Why it matters |
|---|---|
| **What does B need from C?** Data for a decision, or an action in C? | If data: maybe B can keep a **local copy** (from C's events) and avoid the call. If an action: maybe C should consume an event too |
| **What happens when C is slow or down?** | B's consumer blocks; lag grows on the topic; retries can hammer C; partitions stall (ordering) |
| **Is the call idempotent?** | Kafka redelivers on failure: B may call C several times for the same event; C needs an idempotency key (event ID) |
| **What's the consistency requirement?** | If the end result must be quick, an async chain may be fine; if the user waits on it, design differently |
| **Ordering** | B processes per partition in order; a retry loop on one event blocks later events of the same partition |
| **Is A → B → C really one workflow?** | Then an explicit saga/orchestrator gives visibility and compensation |

### This design is reasonable when

- B needs **fresh, authoritative** data or a decision only C can make (e.g. fraud score), C is reliable, and B handles C's failures with timeouts, limited retries with backoff, a circuit breaker, and a **retry topic/DLQ** so one failure doesn't stall the partition.

### Improvements when it isn't

1. **Event-carried state transfer**: put the data B needs into A's event, or have B maintain a read model from C's events: no runtime dependency.
2. **Choreography**: B publishes an event that C consumes, instead of calling it.
3. **Non-blocking retries**: Spring Kafka `@RetryableTopic` with backoff topics and DLT, keeping the main partition flowing (accepting reordering for failed events).
4. **Bulkhead and concurrency limits** so B can't overload C during catch-up after downtime (lag replay can produce a burst of calls).
5. **Observability**: trace context propagated through Kafka headers into the HTTP call; consumer lag and C's latency on the same dashboard.

### Verdict pattern for the interview

"It's acceptable if C is required for B's decision, but I'd make the call idempotent with the event ID, bound it with a timeout and circuit breaker, use non-blocking retry topics and a DLT, limit concurrency so replays don't flood C, and check whether B could instead keep a local copy of C's data."

## Q36. When would synchronous communication be preferable to asynchronous messaging despite the additional runtime dependency?

| Situation | Why synchronous fits |
|---|---|
| **The caller needs the answer to continue** | Price and availability at checkout, authorization decisions, fraud score before capturing payment |
| **Queries / reads** | "Show order 42": request-response is natural; events don't answer questions |
| **Immediate validation and user feedback** | "Is this coupon valid?" must be answered in the same interaction |
| **Strong consistency at decision time** | Reading the **source of truth** (stock reservation result) rather than a possibly stale local copy |
| **Simple, low-latency internal APIs** | gRPC between two tightly cooperating services with reliable infrastructure |
| **Command with immediate outcome** | "Reserve 2 units": reply success/failure now so the UI can react |
| **Lower complexity is worth more than decoupling** | Small system; a broker, outbox, idempotent consumers and DLQs add significant operational weight |

### Making synchronous dependencies safe

- **Timeouts** on every call (connect + read) within the caller's latency budget.
- **Retries** only for idempotent operations, with backoff and a budget.
- **Circuit breaker** and **bulkhead** per dependency.
- **Fallbacks** where a degraded answer is acceptable (cached price with a clear flag), failing clearly where not.
- **Caching** of reference data to reduce calls.
- Keep chains **short** (ideally one hop for user-facing requests).

### Hybrid is common

Synchronous for the **decision** (reserve stock now), asynchronous for the **consequences** (OrderPlaced event → email, analytics, loyalty).

## Q37. How would you reduce latency caused by frequent or excessively granular calls between microservices?

### Diagnose first

Distributed tracing (Micrometer Tracing + OpenTelemetry → Tempo/Jaeger/Zipkin) shows the waterfall: number of calls per request, sequential vs parallel, and the slowest spans.

### Techniques

| Technique | Example |
|---|---|
| **Batch APIs** | `GET /products?ids=1,2,...,50` instead of 50 calls (fixes "N+1 over HTTP") |
| **Parallelise independent calls** | `Mono.zip`, `CompletableFuture.allOf`, structured concurrency |
| **Coarser-grained APIs** designed for use cases | `GET /orders/{id}/summary` returns what the screen needs |
| **Cache** reference data | Product names, configuration, exchange rates in Caffeine/Redis with TTL or event-based invalidation |
| **Local read models** (event-carried state transfer) | Order service keeps a copy of product names/prices from Catalog events: no call at runtime |
| **BFF / aggregation** close to services | One client call, fan-out inside the data centre (Q28) |
| **Efficient protocols** | gRPC/HTTP2 with protobuf, keep-alive connection pools, compression for large payloads |
| **Avoid unnecessary hops** | Gateway → service directly; avoid "service calls service just to forward" layers |
| **Asynchronous side effects** | Move non-essential calls (audit, notifications) to events after commit |
| **Co-locate or merge** services that are always called together (boundary problem) | Q33 |
| **Connection tuning** | Pool sizes, DNS caching, TLS session reuse, same-zone routing |

### Example

A product page made 1 + 30 calls (product + 30 recommendation lookups) sequentially: 30 × 15 ms = 450 ms. A batch endpoint plus parallel fetch of reviews brought it to 2 calls in parallel: 40 ms.

## Q38. A service is reachable directly, but requests through the gateway fail. How would you investigate routing, discovery, and instance selection?

### Narrow down the failure

1. **What error?** 404 (no route / wrong path), 503 (no instances / LB found nothing), 504/timeout (gateway can't reach or downstream slow), 401/403 (auth filters), 500 from a filter, `Connection refused` (wrong host/port).
2. **Reproduce** with `curl -v` through the gateway and directly to the instance, comparing **paths, headers and host**.

### Routing

- Check the configured routes: `GET /actuator/gateway/routes` (enable the `gateway` actuator endpoint) shows each route's predicates, filters and URI.
- Common mistakes:
  - **Path predicates** that don't match (`/api/orders/**` vs request `/orders/42`).
  - Missing **`StripPrefix`/`RewritePath`**, so the gateway forwards `/api/orders/42` to a service expecting `/orders/42` (the service returns 404).
  - **Route order**: a broader route matches first.
  - Properties under the wrong prefix after upgrading to Spring Cloud 2025.0 (`spring.cloud.gateway.server.webflux.routes` vs the old `spring.cloud.gateway.routes`): routes silently missing.
- Enable `logging.level.org.springframework.cloud.gateway=DEBUG` (or TRACE for the handler mapping) to see which route matched.

### Discovery

- Is the target registered under the **expected service ID**? Eureka dashboard / `GET /eureka/apps`, Consul UI, `DiscoveryClient.getServices()`. Service IDs are case-sensitive in `lb://` URIs depending on the registry (Eureka uppercases app names but resolves case-insensitively; Consul/Kubernetes don't).
- Does the gateway see the **same registry/namespace/zone** as the service?
- Registered **address**: an instance registered with an internal hostname or container IP the gateway can't reach (`prefer-ip-address`, Docker networks, wrong `eureka.instance.hostname`), or the wrong port (registered management port, or port 0 with random port not resolved).
- Stale instances after deploys (cache TTLs, self-preservation): the gateway picks dead instances.

### Instance selection (LoadBalancer)

- `503 Service Unavailable` with "Unable to find instance for order-service" → the LoadBalancer's supplier returned nothing: discovery problem, zone-preference filtering out all instances, or health-check supplier marking all down.
- Intermittent failures → one bad instance in the rotation: check per-instance responses (logs with instance ID), health endpoints.
- Missing `spring-cloud-starter-loadbalancer` → `lb://` can't be resolved.

### Gateway-specific filters and transport

- Security filters (token relay, JWT validation) rejecting requests that the service accepts directly.
- Header issues: `Host` header (`PreserveHostHeader`), `X-Forwarded-*`, large headers exceeding limits, CORS preflight handled differently.
- Timeouts: gateway `response-timeout` shorter than the service's response time; connection pool limits in the gateway's HTTP client.
- TLS: gateway → service over HTTPS with untrusted certificates.
- Network policies (Kubernetes `NetworkPolicy`, security groups) allowing your laptop but not the gateway pod.

### Tools

Gateway actuator routes and metrics (`spring.cloud.gateway.requests` by route and outcome), distributed traces (gateway span → downstream span missing or failing), access logs on both sides.

## Q39. How would you introduce configuration changes across multiple services while controlling refresh behavior, validation, and rollback?

### Treat configuration as code

1. **Version control** (config repo/GitOps) with pull requests, CODEOWNERS and audit history.
2. **Validation in CI**: YAML syntax and schema checks; start each affected service (or a test slice) with the new config so `@ConfigurationProperties` + `@Validated` constraints (`@NotNull`, `@Min`, `@Pattern`) fail **in CI**, not in production; policy checks (no plaintext secrets, allowed ranges).
3. **Typed properties with defaults** in code so missing values are safe.

### Controlled rollout

| Step | How |
|---|---|
| Stage by environment | dev → staging → canary prod → all prod, using labels/branches or environment files |
| Canary within prod | Apply to a subset of instances first (separate profile/label for canary pods, or restart a few pods) |
| Refresh mechanism | **Restart** (rolling deployment) is the most predictable; **runtime refresh** (`@RefreshScope` + `/actuator/refresh`, or **Spring Cloud Bus** `/actuator/busrefresh` to all instances) for values designed to change live |
| Feature flags for behaviour changes | A flag platform (Unleash, LaunchDarkly, OpenFeature) with gradual percentages and instant kill switches |
| Monitor | Error rates, latency, business KPIs after each step; automatic rollback triggers |

### Refresh behaviour to understand

- Only `@RefreshScope` beans and `@ConfigurationProperties` beans are rebound on refresh; values injected with `@Value` into singletons aren't (unless refresh-scoped). Connection pools, Kafka consumers and thread pools typically **need a restart** to pick up changes.
- Refresh is **not atomic across instances**: during a Bus refresh, instances briefly run different configurations; changes must be **compatible** with both old and new values.
- Avoid refreshing many services at once for risky changes.

### Rollback

- **Revert the commit** (or pin the previous label), then refresh/restart; keep the previous config version identifiable per release.
- For Kubernetes ConfigMaps: version them (hash suffix in the name, triggering a rolling update) so rollback = redeploying the previous version.
- Record which config version each instance runs (`/actuator/env` or an `info` contributor exposing the config commit).

### Example

Lowering an HTTP client timeout from 5 s to 2 s for 12 services: PR with the change in `application-prod.yml`; CI boots each service with it; deploy to staging; canary 10% of prod pods via restart; watch timeout errors and p99 for 30 minutes; roll out the rest; revert ready via a one-line revert and Bus refresh (the timeout is a `@ConfigurationProperties` bean bound to the client factory on refresh).

## Q40. How would you design a new Spring Boot microservice from scratch, covering its boundaries, configuration, discovery, communication, gateway integration, and data ownership?

Example: a new **Loyalty service**: customers earn points for orders and redeem them at checkout.

### Step 1: Clarify requirements

- **Capabilities**:
  - Earn points when an order is **delivered** (not when placed, to avoid points for cancelled orders).
  - Show the balance and history.
  - Redeem points at checkout (synchronous: checkout needs to know immediately).
  - Expire points after 12 months.
- **Consistency**:
  - Redemption must never overspend a balance.
  - Earning may lag minutes.
- **Non-functional**:
  - Redemption API p99 < 150 ms, 99.95% availability (it's in the checkout path).
  - Full audit of point movements.
- **Ownership**: Loyalty team owns points, rules and the ledger; Order owns orders; Customer owns profiles.

### Step 2: Estimate scale

- 5 million members; 100,000 orders/day → ~100,000 earn events/day (peaks ~30/s).
- Balance reads: ~200/s (account page, checkout).
- Redemptions: up to 35/s at peak (checkout rate).
- Ledger growth: ~150,000 entries/day ≈ 55 million/year at ~200 bytes ≈ 11 GB/year.
- **What this tells us:** modest load; one PostgreSQL database with a ledger table, partitioned by year, is enough. The critical part is **correctness and availability** of redemption, not throughput.

### Step 3: High-level design

```text
Clients -> API Gateway (JWT validation, routing /api/loyalty/** -> lb://loyalty-service)
                     |
             Loyalty service (Spring Boot 3.5/4, MVC + virtual threads)
              |  REST: GET /members/{id}/balance, GET /members/{id}/history
              |  REST: POST /redemptions (idempotency key)  <- called by Checkout/Order
              |  Kafka consumer: orders.delivered, orders.returned -> earn/reverse points
              |  Outbox -> Kafka: loyalty.points-earned, loyalty.points-redeemed
              v
         PostgreSQL (loyalty schema: member_balance, points_ledger, redemption, outbox)
Config: Config Server / ConfigMaps + Vault; Discovery: Eureka or Kubernetes Services
Observability: Actuator, Micrometer metrics, OpenTelemetry traces, JSON logs
```

### Step 4: Deep dive

**Boundaries and data ownership**

- Loyalty is the **only writer** of points data; others use its API/events.
- It stores only the **customer ID** and the order IDs it needs (no copy of customer profiles).
- Earning rules (points per euro, tier multipliers) live in Loyalty.

**Data model**

```sql
CREATE TABLE points_ledger (
    id           BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    member_id    BIGINT       NOT NULL,
    entry_type   VARCHAR(20)  NOT NULL,   -- EARN, REDEEM, REVERSE, EXPIRE
    points       INT          NOT NULL,   -- positive or negative
    source_ref   VARCHAR(64)  NOT NULL,   -- orderId / redemptionId
    created_at   TIMESTAMPTZ  NOT NULL DEFAULT now(),
    UNIQUE (entry_type, source_ref)       -- idempotency for events and redemptions
);
CREATE TABLE member_balance (
    member_id  BIGINT PRIMARY KEY,
    balance    INT NOT NULL CHECK (balance >= 0),
    version    INT NOT NULL DEFAULT 0
);
```

**Redemption (synchronous, safe under concurrency)**

```sql
UPDATE member_balance SET balance = balance - :points, version = version + 1
WHERE member_id = :memberId AND balance >= :points;   -- 0 rows -> insufficient points
-- same transaction: INSERT INTO points_ledger (REDEEM, -points, redemptionId) + outbox
```

The `Idempotency-Key` from Checkout maps to `source_ref`, so retries return the original result. If the order is later cancelled, an `orders.cancelled` event triggers a `REVERSE` entry.

**Earning (asynchronous)**

`@KafkaListener(groupId = "loyalty-service", topics = "orders.delivered")`, idempotent through `UNIQUE (entry_type, source_ref)`; non-blocking retries with a DLT.

**Configuration**

- `@ConfigurationProperties("loyalty")` with validation (points rate, expiry months, feature flags).
- Defaults in the jar; environment values from Config Server or ConfigMaps; DB password from Vault/Secrets.
- Profiles only for environment differences.

**Discovery and gateway**

- Registers as `loyalty-service` (Eureka) or is exposed as a Kubernetes Service.
- Gateway route `Path=/api/loyalty/**` → `lb://loyalty-service`, `StripPrefix=1`, rate limit per user.
- Service validates the JWT itself (resource server) and checks that the member ID matches the token subject (or the caller is a trusted service with a client-credentials token).

**Communication with Checkout**

- Checkout calls `POST /redemptions` with a 300 ms timeout, one retry (idempotent), circuit breaker. If Loyalty is unavailable, checkout proceeds **without** redemption and shows a message (business decision), instead of failing the whole order.

**Operations**

- Health groups for liveness/readiness (DB and Kafka in readiness), graceful shutdown, resource limits, HPA on CPU/latency.
- Dashboards: redemption latency, earn-consumer lag, DLT count, balance discrepancies (nightly reconciliation of `member_balance` against `SUM(points_ledger)`).
- Contract tests with Checkout (API) and Order (events); Testcontainers for PostgreSQL and Kafka.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Synchronous redemption | Immediate, correct answer at checkout | Runtime dependency in the checkout path: needs resilience and a degrade path |
| Asynchronous earning | Decoupled from Order, resilient | Points appear with delay |
| Ledger + balance table | Fast reads, full audit | Must keep both consistent (same transaction, reconciliation job) |
| Earn on delivery | No reversal for most cancellations | Longer delay before points show |
| One DB, partitioned ledger | Simple | Vertical limits (far beyond current needs) |

**Bottlenecks**: hot members (B2B accounts) updating one balance row (acceptable at this scale; could use ledger-only balances with periodic snapshots), Kafka replays after downtime (idempotency handles duplicates; concurrency limit protects the DB).

### Before/after: how an answer sounds

**Before**

> "I'd create a Spring Boot app with a REST controller, a JPA repository, register it in Eureka and add a gateway route."

**After**

> "I start with the boundary: Loyalty owns points and rules, stores only customer and order IDs, and is the only writer of its ledger. Redemption is a synchronous, idempotent API using a conditional balance update, so concurrent checkouts can't overspend, and Checkout degrades gracefully if Loyalty is down. Earning is event-driven from orders.delivered with idempotent consumers and a DLT, and changes are published through an outbox. Configuration is typed and validated, secrets come from Vault, discovery is via Eureka or Kubernetes, and the gateway handles routing and rate limits while the service still validates tokens. Contract tests, reconciliation and dashboards make it operable."

### Remember this

**Design a service from its data ownership and invariants outward; infrastructure (discovery, gateway, config) is plumbing around that core.**

### Quick self-check

Checkout retries `POST /redemptions` after a timeout, but the first request actually succeeded. How does the design prevent a double deduction?

*(Answer: The idempotency key is stored as `source_ref` with a unique constraint in the same transaction as the balance update. The retry hits the existing ledger entry and returns the original result without deducting again.)*
