# System Design Study Notes

**Day 12: Microservices Architecture**

## Syllabus for Day 12: Microservices Architecture

Days 8 to 11 gave you the building blocks for systems made of many services: messaging, events, distributed theory, and Sagas. Today steps back to the bigger question: **should you split the system into services at all, where do you draw the lines, and what infrastructure does a set of services need to work together?** In senior interviews, a clear "it depends, and here's on what" answer matters more than any diagram.

Each day follows the same 2-hour split: 45 min learn, 45 min practice, 30 min notes.

### Topics

- Finding service boundaries: domain-driven design basics, bounded contexts
- Monolith vs modular monolith vs microservices, and when not to split
- API gateway, BFF (backend for frontend)
- Service discovery and client-side vs server-side load balancing
- Service mesh in plain English (sidecar, mTLS, traffic control)
- Sync vs async communication between services
- Data ownership: database per service, and how to handle reports and joins
- Configuration management and feature flags

### Practice

- Split a monolithic e-commerce app into services. Justify each boundary and name one thing you'd keep together.
- Decide which calls should be sync and which async.

### You're done when

You can argue both for and against microservices for a team of 8 engineers.

## Concept 1: Finding Service Boundaries with Domain-Driven Design

### The idea in one line

Draw service boundaries around **business capabilities**, not technical layers: each service should own **one part of the business**, with its **own words, rules and data**, so it can change **without coordinating with other teams**. Domain-driven design (DDD) calls each such part a **bounded context**.

### Simple example: a hospital

A hospital is one organisation, but it isn't run as one big department. It has **Admissions**, **Pharmacy**, **Billing**, and **Wards**. Each one:

- has its **own staff and procedures**,
- keeps its **own records**,
- and uses the **same words with different meanings**.

Take the word **"patient"**:

| Department | What "patient" means there |
|---|---|
| **Admissions** | Name, address, next of kin, insurance details |
| **Pharmacy** | Allergies, prescriptions, doses given |
| **Billing** | Who pays, invoices, insurance claims |
| **Ward** | Bed number, observations, care plan |

If the hospital forced everyone to share **one giant "patient" form** with every field, every change would need **every department to agree**. Instead, each department keeps **its own view**, and they pass information between them (a referral, a prescription, an invoice) when needed.

That's a bounded context: **a boundary inside which a word has one clear meaning**, owned by one team.

### Bad boundaries vs good boundaries

| Bad: split by technical layer | Good: split by business capability |
|---|---|
| UI service, business-logic service, database service | Catalogue, Ordering, Payments, Shipping |
| Every feature needs changes in **all three** | Most features change **one** service |
| Teams must coordinate on every release | Teams release **independently** |

| Bad: split by noun / entity | Why it's bad |
|---|---|
| A "Customer Service" that everything calls for any customer field | It becomes a **shared bottleneck**. Every team needs it to change |
| A "Product Service" that holds price, stock, description, reviews and shipping weight | Different teams with **different reasons to change** are stuck in one service |

**The test of a good boundary:** most changes the business asks for land **inside one service**, and services talk to each other through **a few stable messages**, not dozens of fine-grained calls.

### DDD basics, in plain English

You don't need the whole DDD book for interviews. These terms are enough:

| Term | Plain meaning | E-commerce example |
|---|---|---|
| **Domain** | The whole business area the software serves | Online retail |
| **Subdomain** | One part of the business | Catalogue, ordering, payments, shipping, customer support |
| **Core subdomain** | The part that makes the business **special**. Invest most here | Pricing and recommendations for a retailer that competes on deals |
| **Supporting subdomain** | Needed, but not special | Returns handling |
| **Generic subdomain** | Every company has it. **Buy, don't build** | Payments processing (Stripe), email sending, authentication (Auth0, Keycloak) |
| **Bounded context** | A boundary in the **software** where a model and its words have one meaning. Often becomes **one service** | The Ordering context |
| **Ubiquitous language** | The words the business and developers share **inside** one context | In Ordering: "basket," "order," "order line," "placed," "cancelled" |
| **Aggregate** | A group of objects that must stay consistent together and change in **one transaction** | An Order with its order lines and total |
| **Context map** | A picture of the contexts and how they relate | Ordering sends `OrderPlaced` to Shipping and Payments |

#### Aggregates matter for boundaries

An **aggregate** is the biggest thing that must be consistent **instantly** (Day 11: one local transaction). So:

- **Never split an aggregate across services.** An Order and its order lines must live together.
- **Between aggregates**, eventual consistency is acceptable, so they can live in different services, connected by events or Sagas.

### How to find boundaries in practice

| Technique | What you do |
|---|---|
| **Event storming** | A workshop: business people and developers write every business **event** on sticky notes ("Order placed," "Payment captured," "Parcel dispatched"), arrange them in time order, and look for natural **clusters**. Each cluster is a candidate context |
| **Follow the language** | Where the **same word changes meaning** ("product" in the catalogue vs in the warehouse), there's a boundary |
| **Follow the teams** (Conway's law) | Systems end up mirroring the **communication structure** of the organisation. Shape services around **teams that can own them** |
| **Follow the rate of change** | Things that change **together and often** belong together. Things that change for **different reasons** can be split |
| **Follow the data and consistency** | Data that must be **strongly consistent together** (one aggregate) stays together |
| **Follow the scaling and risk** | A part with very different load (search) or risk (payments, PCI rules) may deserve its own service |

#### Conway's law, briefly

> "Organisations design systems that mirror their own communication structure." (Melvin Conway, 1967)

Three teams building a compiler produce a **three-pass compiler**. If you want independent services, you need **independent teams**. The **inverse Conway manoeuvre** is to design the **team structure first**, so that the architecture you want follows.

### Same word, different contexts: "Product" in e-commerce

| Context | What "Product" means there | Data it owns |
|---|---|---|
| **Catalogue** | Something to **show and describe** | Title, description, images, category, attributes |
| **Pricing** | Something with a **price** | Base price, discounts, promotions |
| **Inventory** | Something to **count** in a warehouse | SKU, quantity per warehouse, reservations |
| **Ordering** | A **line on an order** | SKU, quantity, the price **at the time of purchase** |
| **Shipping** | A **parcel** to send | Weight, dimensions, hazardous flag |

They all share **one identifier** (the SKU or product ID), but each keeps **only the fields it needs**. Ordering copies the price **at purchase time**, so later price changes don't rewrite old orders.

### How contexts relate (context mapping, simplified)

| Relationship | Meaning | Example |
|---|---|---|
| **Customer / supplier** | One context depends on another, and the supplier considers its needs | Ordering depends on Catalogue for product info |
| **Published language** | Contexts talk through a **documented, versioned** contract (events, APIs) | `OrderPlaced` v2 schema in a registry (Day 9) |
| **Anti-corruption layer** | A translation layer that stops another system's model **leaking into yours** | Wrapping an old ERP or a payment provider's API behind your own interface |
| **Shared kernel** | A small model **deliberately shared** by two contexts | A shared `Money` or `Address` type. Keep it tiny |
| **Conformist** | You just accept the other side's model | Using Stripe's objects as they are |

The **anti-corruption layer** is the one most worth mentioning in interviews, especially when splitting a legacy monolith.

### Signs a boundary is wrong

| Symptom | What it usually means |
|---|---|
| Most features need changes to **two or three services at once** | The services are split in the wrong place, or should be **merged** |
| Services make **many chatty calls** to each other for one request | The boundary cuts through something that's really one unit |
| A **distributed transaction** is needed for everyday operations | An **aggregate** was split across services |
| Two services must always be **deployed together** | A "**distributed monolith**": all the costs of microservices, none of the benefits |
| One team owns **many** tiny services and can't keep up | Too fine-grained ("nanoservices") |
| Many teams change **one** service and step on each other | Too coarse, or a missing boundary |

### Before/after: how an answer sounds

**Before**

> "We'll have a User Service, a Product Service, an Order Service and a Database Service."

The interviewer will ask, "Why those? What does the Database Service do, and who changes the Product Service when pricing rules change?"

**After**

> "I'd draw boundaries around business capabilities, using DDD bounded contexts: Catalogue, Pricing, Inventory, Ordering, Payments and Shipping. 'Product' means something different in each, so each keeps only the fields it needs, linked by the SKU, and Ordering copies the price at purchase time. I'd keep each aggregate, like an Order with its lines, inside one service, so everyday operations are local transactions, and use events or a Saga between contexts. Payments wraps the provider behind an anti-corruption layer. I'd check the boundaries by asking whether most business changes land in one service, and I'd align them with teams, because of Conway's law."

### Remember this

- Draw boundaries around **business capabilities**, not technical layers or single nouns.
- A **bounded context** is where a word has **one meaning**, owned by **one team**. It's often one service.
- **Core** subdomains deserve investment. **Generic** ones (payments processing, email, auth): **buy, don't build**.
- **Never split an aggregate** across services. Between aggregates, use events and Sagas.
- Find boundaries with **event storming, language, teams (Conway's law), rate of change, consistency needs, scaling and risk**.
- The same thing ("Product") appears in many contexts with **different fields**, sharing only an **ID**.
- Protect your model with an **anti-corruption layer** when integrating legacy or external systems.
- Wrong boundaries show as **changes across many services, chatty calls, distributed transactions, and lock-step deploys**.

### Quick self-check

A team split its system into a "Customer Service," a "Product Service" and an "Order Service." Now, adding a "gift wrapping" option needs changes to all three, plus a coordinated release. What's wrong, and how would you rethink the boundaries?

*(Answer: The services are split by **entity (noun)**, not by **business capability**, so any feature that touches a business process cuts across all of them, making a **distributed monolith**. Rethink around **bounded contexts**: gift wrapping belongs to **Ordering** (the order line can carry a "gift wrap" option and its price at purchase time) and possibly **Fulfilment/Shipping** (to actually wrap the parcel, triggered by an event). Customer and product data should be **split by what each context needs**, linked by IDs, instead of living in one shared service that every feature has to change. Check that most future features land in **one** service.)*

## Concept 2: Monolith vs Modular Monolith vs Microservices, and When Not to Split

### The idea in one line

A **monolith** is one deployable application. A **modular monolith** is one deployable application with **strict internal boundaries**. **Microservices** are **separately deployed** services, each owning its data. Microservices solve **organisational scaling** problems (many teams releasing independently) at a large **operational cost**, so for most small teams, a **well-structured modular monolith is the better start**.

### Simple example: one house, a house with rooms, or a street of houses

- **A big open-plan house (a messy monolith):** everyone shares one space. It's cheap and easy at first, but as the family grows, everything gets in everyone's way. You can't redecorate the kitchen without disturbing the living room.
- **A house with proper rooms and doors (a modular monolith):** still **one building**, one roof, one front door, one set of bills. But each room has a clear purpose, and you can redecorate one without touching the others.
- **A street of separate houses (microservices):** each family has its **own house, own bills, own front door**. Total independence, but now you need **roads, post, and phone calls** to talk to each other, and **each house needs its own roof, plumbing and repairs**.

A family of four doesn't need a street of houses. A town of 5,000 people can't live in one house.

### The three options

|   | Monolith | Modular monolith | Microservices |
|---|---|---|---|
| Deployable units | **One** | **One** | **Many** (one per service) |
| Internal boundaries | Often weak ("big ball of mud") | **Strong, enforced** modules | Enforced by the **network** |
| Database | One shared schema | One database, **separate schema or tables per module** | **Database per service** |
| Calls between parts | In-process method calls | In-process calls through **public module APIs** | **Network calls** (HTTP, gRPC, events) |
| Transactions | Easy (one DB) | Easy (one DB) | **Sagas** (Day 11) |
| Scaling | Scale the **whole** app | Scale the whole app | Scale **each service** separately |
| Release | Everything together | Everything together | **Each service independently** |
| Operations | **Simple** | **Simple** | **Complex**: many pipelines, monitoring, tracing |

### A modular monolith in Java

Same single Spring Boot app, but with modules that can only talk through **public APIs**:

```
shop-app/
  ordering/
    api/         OrderingApi.java          ← the ONLY thing other modules may use
    internal/    OrderService, OrderRepository, ...   (package-private / hidden)
  inventory/
    api/         InventoryApi.java
    internal/    ...
  payments/
    api/         PaymentsApi.java
    internal/    ...
```

| How to enforce the boundaries | Tool |
|---|---|
| **Spring Modulith** | Verifies module dependencies in a test, supports in-process **events** between modules, and documents the structure |
| **ArchUnit** | Unit tests such as "classes in `ordering.internal` must not be used outside `ordering`" |
| **Java modules (JPMS)** or **Maven/Gradle modules** | The compiler refuses forbidden dependencies |
| **Separate schemas per module** | `ordering.*` tables can't be joined directly by `inventory` code |

```
@Test
void modulesRespectBoundaries() {
    ApplicationModules.of(ShopApplication.class).verify();   // Spring Modulith
}
```

**Why this matters:** a well-built modular monolith can later be **split into microservices along the same lines**, module by module, when there's a real reason.

### What microservices really give you, and what they cost

| Benefit | Comes true only if... |
|---|---|
| **Independent deployment** | Services are truly decoupled, with stable, versioned contracts |
| **Team autonomy** | Each team owns its services end to end |
| **Independent scaling** | Parts have **very different** load (search vs checkout) |
| **Fault isolation** | Calls have timeouts, circuit breakers, and fallbacks (Day 13) |
| **Different technologies per service** | You're willing to support several stacks |
| **Smaller codebases** that are easier to understand | Boundaries are right (Concept 1) |

| Cost | What it means in practice |
|---|---|
| **Network calls** | Latency, timeouts, partial failure (Day 10), retries and idempotency (Day 11) |
| **No easy transactions** | Sagas, compensations, eventual consistency |
| **Data spread out** | Reports and joins across services get hard (Concept 7) |
| **Operational overhead** | A CI/CD pipeline, dashboards, alerts, on-call and security patching **per service** |
| **Observability** | You need **distributed tracing**, centralised logs and metrics to debug a single request |
| **Testing** | End-to-end tests across services are slow and flaky. Contract testing is needed |
| **Platform work** | Kubernetes, service discovery, a gateway, maybe a mesh (Concepts 3 to 5) |
| **Versioning** | Changing an API or event needs backward compatibility (Day 9) |

**Microservices are mostly an answer to an organisational problem**: too many people working in one codebase, blocking each other's releases.

### When NOT to split

| Situation | Why to stay with a (modular) monolith |
|---|---|
| **Small team** (under ~10 to 15 engineers) | Not enough people to own, run and be on call for many services |
| **New product, domain still unclear** | Boundaries will be **wrong**, and moving a boundary between services is far harder than moving code between modules |
| **No platform yet** (CI/CD, monitoring, tracing) | You'll spend your time on infrastructure instead of the product |
| **Strong consistency everywhere** | Constant Sagas for everyday operations is a sign the parts belong together |
| **Low, even load** | Independent scaling brings nothing |
| **"Because Netflix does it"** | Netflix had thousands of engineers and a specific scaling problem |

Martin Fowler's advice, widely repeated: **"monolith first."** Most successful microservice systems started as a monolith that was split **once its boundaries were proven**.

### When splitting does make sense

| Signal | Example |
|---|---|
| **Many teams** blocking each other in one codebase | 60 engineers, deploys queue up, one team's bug blocks everyone's release |
| **Very different scaling needs** | Search handles 50× the traffic of checkout |
| **Very different reliability or security needs** | Payments must meet **PCI DSS**: isolating it shrinks what's in scope for audits |
| **Different release rhythms** | Recommendations change daily, billing changes quarterly |
| **A part needs a different technology** | A machine-learning service in Python, a high-throughput ingest in Go |
| **Clear, stable boundaries** already proven as modules | The module has had a stable API for a year |

#### How to split safely: the strangler fig pattern

```
Step 1:  [ Clients ] ──→ [ Proxy / Gateway ] ──→ [ Monolith (everything) ]

Step 2:  [ Clients ] ──→ [ Proxy ] ──/search──→ [ New Search Service ]
                                  └─ else ───→ [ Monolith ]

Step 3:  more routes move to new services, one at a time ...

Step 4:  the monolith shrinks until it's small enough to keep, or retire
```

Named after a fig that slowly grows around a tree. Move **one capability at a time**, behind a proxy, with an **anti-corruption layer** (Concept 1) where the new service still needs old data. Never attempt a **big-bang rewrite**.

### The "team of 8 engineers" question (today's "done when")

#### The case for microservices with 8 engineers

- **Very different scaling:** if one part (for example image processing or search) has far higher or spikier load, running it separately lets you scale it **without scaling everything**.
- **Isolation of risk:** a **payments** or **PCI** component in its own service shrinks the audit scope and the blast radius of a bug.
- **Different technology:** an ML model in Python next to a Java core is easier as a separate service.
- **Expected growth:** if the company will grow to 40 engineers within a year, **some** well-chosen boundaries now make that easier.
- **Fault isolation:** a crash or memory leak in a background job doesn't take down the customer-facing API.
- **Managed platforms** (Kubernetes services from the cloud provider, serverless) have lowered the operational cost compared with a few years ago.

#### The case against microservices with 8 engineers

- **Not enough people per service:** 8 engineers running 10+ services means each person is on call for **several** systems, and nobody knows any of them deeply.
- **Most benefits are organisational,** and 8 people **can coordinate easily**. They fit in one room and one stand-up, so independent deployment solves a problem they don't have.
- **Big fixed costs:** separate pipelines, monitoring, tracing, service discovery, contract tests, Sagas and eventual consistency: a large share of 8 people's time goes to **infrastructure, not features**.
- **Boundaries are probably still moving:** at this size the product is often still finding its shape, and wrong service boundaries are **expensive to fix**.
- **Distributed systems problems** (Days 10 and 11) appear everywhere: partial failure, duplicates, retries, consistency.
- **Slower local development and debugging**: running 10 services on a laptop, tracing a bug across network hops.

#### A balanced answer

> "For 8 engineers, I'd default to a **modular monolith**: one deployable, strict module boundaries enforced with Spring Modulith or ArchUnit, a schema per module, and in-process events between modules. That keeps transactions simple and operations cheap while protecting the boundaries. I'd split out **at most one or two services** where there's a concrete reason: for example payments for PCI scope, or a CPU-heavy image pipeline with very different scaling. When the team grows and modules have stable APIs, those modules become the natural lines to extract further services with the strangler fig pattern."

### A useful rule of thumb

| Team size | Typical fit |
|---|---|
| **1 to 10 engineers** | Monolith or **modular monolith**, maybe 1 or 2 extracted services |
| **10 to 50 engineers** (2 to 6 teams) | Modular monolith or a **handful of services**, roughly **one or two per team** |
| **50+ engineers** | Microservices aligned with teams, plus a **platform team** providing shared tooling |

A good ratio to quote: **each service should be owned by one team, and each team should own only a few services**.

### Before/after: how an answer sounds

**Before**

> "We'll use microservices because they scale better."

The interviewer will ask, "Scale what, exactly? Your team is 8 people and traffic is modest."

**After**

> "Microservices mostly solve an organisational problem, letting many teams release independently, and they cost a lot in operations, network failure handling and data consistency. With 8 engineers I'd start with a modular monolith with enforced module boundaries, one database with a schema per module, and in-process events. I'd only split out a service with a concrete reason, like isolating payments for PCI or scaling a heavy image pipeline separately. As the organisation grows, I'd extract modules into services one at a time using the strangler fig pattern, following the boundaries the modules have already proven."

### Remember this

- **Monolith:** one deployable. **Modular monolith:** one deployable with **enforced** modules. **Microservices:** many deployables, **database per service**.
- Microservices mainly solve **organisational** scaling. They cost **network failures, Sagas, observability, and platform work**.
- **Don't split** with a small team, an unclear domain, no platform, or everyday strong-consistency needs. **"Monolith first."**
- **Do split** for many teams, very different scaling, security/compliance isolation, or different technology, along **proven** boundaries.
- Enforce modules in Java with **Spring Modulith, ArchUnit, or build modules**.
- Split gradually with the **strangler fig pattern**, never a big-bang rewrite.
- For **8 engineers**: a modular monolith, plus at most one or two services with a concrete reason.

### Quick self-check

A start-up with 6 engineers has built 14 microservices. Releases are slow, most bugs involve several services, and engineers spend more time on Kubernetes and tracing than on features. What would you recommend, and how would you do it safely?

*(Answer: They have a **distributed monolith** with far more services than the team can own: around **2 services per engineer**. Recommend **consolidating** into a **modular monolith** (or a few services): merge services that **change together** or call each other constantly, keep their code as **modules with enforced boundaries** (Spring Modulith or ArchUnit) and **separate schemas**, and replace network calls and Sagas between merged services with **in-process calls and local transactions**. Keep separate only the services with a real reason (for example payments for PCI, or a very differently scaled workload). Do it **gradually**, merging one pair at a time behind the same APIs, with tests and monitoring at each step, rather than a big-bang rewrite.)*

## Concept 3: API Gateway and BFF (Backend for Frontend)

### The idea in one line

An **API gateway** is the **single front door** for all outside traffic: it routes each request to the right service and handles shared concerns like **authentication, rate limiting, and TLS** in one place. A **BFF (backend for frontend)** is a small backend built **for one specific client** (web, mobile app, partner API) that shapes and combines data exactly the way that client needs.

### Simple example: a hotel reception

A big hotel has a kitchen, housekeeping, a spa, a concierge and maintenance. Guests don't wander into the kitchen to order food or find the maintenance room to report a broken light. They go to **reception**.

Reception:

- **checks who you are** (room key, ID),
- **sends your request** to the right department,
- **stops abuse** (someone calling 100 times an hour),
- and gives you **one place** to deal with, even though there are many departments behind it.

That's the **API gateway**.

Now, the hotel notices that **business travellers** and **families** want very different things. So it adds a **business desk** (fast check-in, invoices, meeting rooms) and a **family desk** (cots, kids' club, connecting rooms). Same departments behind them, but **each desk is designed for its own guests**. That's a **BFF**.

### Without a gateway

```
[ Mobile app ] ──→ Catalogue Service   (its own auth, own TLS, own rate limits)
               ──→ Ordering Service    (its own auth, ...)
               ──→ Payments Service
               ──→ Reviews Service
               ──→ ... 20 more public addresses
```

| Problem | Why it hurts |
|---|---|
| Clients must know **every service's address** | Moving or splitting a service breaks every app |
| **Auth, TLS, rate limiting** repeated in every service | Inconsistent, and easy to forget in one |
| **Many round trips** from a phone on a slow network | One screen needs 6 calls, each with mobile latency |
| Internal services **exposed to the internet** | A bigger attack surface |

### With an API gateway

```
                                   ┌──→ Catalogue Service
[ Web / Mobile / Partners ] ──→ [ API GATEWAY ] ──→ Ordering Service
                    one address      ├──→ Payments Service
                                     └──→ Reviews Service
                                  (internal network only)
```

#### What a gateway typically does

| Job | What it means |
|---|---|
| **Routing** | `/products/**` → Catalogue, `/orders/**` → Ordering |
| **TLS termination** | Handles HTTPS so services don't each need certificates for the internet |
| **Authentication** | Validates the **JWT** or OAuth token once, then passes the user's identity to services |
| **Rate limiting and quotas** | Per user, per API key, per IP (Day 13) |
| **Request/response transformation** | Add headers, rename fields, convert protocols (REST outside, gRPC inside) |
| **Load balancing** | Spreads requests across instances of each service (Concept 4) |
| **Caching** | Caches responses for public, read-heavy endpoints |
| **Observability** | Access logs, metrics per route, and adding a **trace ID** to every request |
| **Canary and versioning** | Send 5% of traffic to a new version, or route `/v2/**` to a new service |
| **Protection** | Request size limits, IP block lists, WAF rules |

#### Common gateways

| Gateway | Notes |
|---|---|
| **Spring Cloud Gateway** | Java/Spring, reactive, configured in YAML or Java. Natural fit for Spring teams |
| **Kong** | Nginx-based, with a large plugin ecosystem |
| **AWS API Gateway**, Azure API Management, Google Apigee | Managed. Apigee and Azure APIM focus on partner and public APIs |
| **Envoy**-based (Emissary, Gloo), **NGINX**, **Traefik** | Common at the edge of Kubernetes clusters |
| **Netflix Zuul** | The original Java gateway, now mostly replaced by Spring Cloud Gateway |

```
# Spring Cloud Gateway (application.yml)
spring:
  cloud:
    gateway:
      routes:
        - id: catalogue
          uri: lb://catalogue-service        # "lb://" = use service discovery (Concept 4)
          predicates:
            - Path=/products/**
          filters:
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 50
                redis-rate-limiter.burstCapacity: 100
```

### What a gateway should NOT do

| Don't | Why |
|---|---|
| **Put business logic in it** ("if the order is over £100, apply free shipping") | It becomes a hidden, shared monolith that every team must change |
| **Do heavy aggregation for every client** | It grows into a bottleneck owned by one team. That's what BFFs are for |
| **Be the only security layer** | Services should still check **authorisation** (can **this** user see **this** order?). The gateway handles **authentication** (who are you?) |
| **Run as a single instance** | It's on **every** request path. Run several instances behind a load balancer, across zones |

**Gateway = thin and generic. Business logic stays in the services.**

### Backend for Frontend (BFF)

Different clients need very different things:

| Client | Needs |
|---|---|
| **Web app** (big screen, fast network) | Rich data, many fields, several sections on one page |
| **Mobile app** (small screen, slow and costly network) | **Fewer fields**, **fewer round trips**, smaller payloads, supports **old app versions** still installed |
| **Partner / public API** | Stable, versioned, well-documented, strict quotas |
| **Smart TV, watch** | Very small payloads, very simple screens |

One general-purpose API either sends **too much** to mobile or needs **too many calls** from web. A BFF fixes that:

```
[ Web app ]     ──→ [ Web BFF ]     ──┐
[ iOS/Android ] ──→ [ Mobile BFF ]  ──┼──→ Catalogue, Ordering, Reviews, Pricing ...
[ Partners ]    ──→ [ Partner API ] ──┘
          (usually all behind the API gateway)
```

#### What a BFF does

| Job | Example |
|---|---|
| **Aggregate** several services into one response | The mobile product page needs product, price, stock, and the top 3 reviews: **one** call to the BFF, which makes **four** internal calls in parallel |
| **Trim and shape** the data | Send 8 fields to mobile instead of 60 |
| **Handle client-specific concerns** | Mobile push tokens, web session cookies, image sizes per device |
| **Absorb client versions** | Keep supporting app version 3.2 while version 4.0 rolls out |
| **Degrade gracefully** | If Reviews is down, return the product page **without reviews** rather than failing |

```
// Mobile BFF: one endpoint for the product screen, calls made in parallel
@GetMapping("/mobile/products/{id}")
public Mono<ProductScreen> productScreen(@PathVariable String id) {
    return Mono.zip(
            catalogue.getProduct(id),
            pricing.getPrice(id),
            inventory.getStock(id),
            reviews.getTop(id, 3).onErrorReturn(List.of())   // reviews optional
        )
        .map(t -> ProductScreen.of(t.getT1(), t.getT2(), t.getT3(), t.getT4()));
}
```

#### Who owns the BFF?

**The team that builds the client** usually owns its BFF. The mobile team owns the Mobile BFF, so it can change the screen's data **without waiting** for backend teams. That's the main benefit: it puts control of the client's API **with the client team**.

#### GraphQL as an alternative

A **GraphQL** endpoint lets each client **ask for exactly the fields it needs** in one request. It solves much of what BFFs solve (over-fetching, many round trips). Many companies use **GraphQL as their BFF layer**, or **federated GraphQL** (Apollo Federation), where each service contributes part of one schema.

|   | BFF per client | GraphQL |
|---|---|---|
| Shaping data per client | Written in code by the client team | The client **chooses fields** in the query |
| Number of backends | One per client type | Often **one** shared graph |
| Caching | Ordinary HTTP caching works | Harder (most queries are POSTs to one URL) |
| Risk | Duplicated logic across BFFs | Expensive queries need **limits** (depth, complexity) |

### Gateway vs BFF vs service mesh (preview of Concept 5)

|   | API gateway | BFF | Service mesh |
|---|---|---|---|
| Traffic it handles | **North-south**: outside → inside | Outside → inside, **per client type** | **East-west**: service ↔ service |
| Main purpose | One front door: routing, auth, rate limits | Shape and aggregate data for one client | Secure, observe, and control internal calls |
| Business logic? | **No** | **Some presentation logic** (what this screen needs) | **No** |
| Owned by | Platform team | **Client team** | Platform team |

### Before/after: how an answer sounds

**Before**

> "The mobile app calls each microservice directly."

The interviewer will ask, "So the app needs six calls over 4G for one screen, and every service handles auth and rate limiting on its own?"

**After**

> "All external traffic goes through an API gateway, for example Spring Cloud Gateway or a managed gateway, running several instances across zones. It terminates TLS, validates the JWT, applies per-user rate limits, routes by path using service discovery, and adds a trace ID. It stays thin, with no business logic. Behind it, the mobile team owns a Mobile BFF that turns the product screen into one call: it fetches product, price, stock and top reviews in parallel, trims the payload for mobile, and drops reviews if that service is down. The web app has its own BFF, and partners get a separate, versioned API. Services still check authorisation themselves, so the gateway isn't the only line of defence."

### Remember this

- **API gateway:** the single **front door** for outside traffic. Routing, TLS, **authentication**, rate limiting, observability, canaries.
- Keep the gateway **thin**: **no business logic**, and run **several instances**.
- Services still check **authorisation** themselves.
- **BFF:** a backend **per client type** (web, mobile, partner) that **aggregates, trims and shapes** data, and is usually **owned by the client team**.
- BFFs cut **round trips** for mobile and allow **graceful degradation** (return the page without reviews).
- **GraphQL** is a common alternative or implementation of the BFF idea. Limit query cost.
- Gateway = **north-south** traffic. Service mesh = **east-west** (Concept 5).

### Quick self-check

Over two years, a company's API gateway has gained custom code for discount rules, a special product-page aggregation for the iOS app, and partner-specific field renaming. Every team now waits for the platform team to change the gateway. What went wrong, and how would you restructure it?

*(Answer: The gateway turned into a **shared monolith** holding **business and client-specific logic**, so one team became a bottleneck for everyone. Restructure: move **discount rules** into the **Pricing service**, where they belong; move the iOS product-page aggregation into a **Mobile BFF** owned by the **mobile team**; and give partners a **Partner API** (a BFF of its own, or a managed API product) that handles their field mappings and versioning. The gateway goes back to being **thin and generic**: routing, TLS, authentication, rate limiting and observability, configured mostly by **declarative routes** rather than custom code.)*

## Concept 4: Service Discovery and Client-side vs Server-side Load Balancing

### The idea in one line

Service instances start, stop, move and scale all the time, so their addresses keep changing. **Service discovery** is a live **phone book** that tells callers where the healthy instances of a service are right now. **Load balancing** then picks **which** instance gets each request, either in a **separate load balancer (server-side)** or **inside the caller (client-side)**.

### Simple example: a taxi company

You ring a taxi company and say "I need a taxi." You don't know which drivers are working today or where they are.

- The **dispatcher** keeps a live list of drivers: who has **signed in**, who has **gone home**, who is **on a break** (that's **service discovery**: a registry of available instances).
- The dispatcher **picks a driver** for you, maybe the nearest or the least busy (that's **load balancing**).

There are two ways this can work:

- **Server-side:** you call the **dispatcher**, and the dispatcher sends a driver. You never see the list.
- **Client-side:** you have an **app that shows the live list of drivers**, and **you** choose one and call them directly.

### Why fixed addresses don't work

| Reason | Example |
|---|---|
| **Autoscaling** | Catalogue goes from 3 to 12 instances at lunchtime, then back to 3 |
| **Deployments** | Every rolling release replaces every instance with a new one, often with a new IP |
| **Failures** | An instance crashes and is replaced somewhere else |
| **Containers and Kubernetes** | Pods get new IP addresses every time they're recreated |

Hard-coding `10.0.3.17:8080` breaks within hours.

### How service discovery works

```
1. REGISTER     Instance starts → tells the registry "catalogue at 10.0.3.17:8080"
2. HEARTBEAT    Instance keeps saying "still alive" (or the registry health-checks it)
3. DEREGISTER   Instance shuts down cleanly → removed. Or misses heartbeats → removed
4. LOOK UP      Caller asks "where is catalogue?" → gets the list of healthy instances
```

| Part | Purpose |
|---|---|
| **Service registry** | The live list of services and their healthy instances |
| **Registration** | **Self-registration** (the app registers itself), or **third-party** (the platform, like Kubernetes, registers it) |
| **Health checking** | Removes instances that stop answering (Day 10's failure detection) |
| **Lookup** | Through an API, a client library, or plain **DNS** |

#### Common registries

| Registry | Notes |
|---|---|
| **Kubernetes Services + DNS** | The platform tracks pods, and `catalogue.shop.svc.cluster.local` resolves to the service. **The most common today** |
| **Consul** | Registry with health checks, DNS and HTTP lookup, and gossip-based membership (Day 10) |
| **Netflix Eureka** | Java/Spring Cloud registry. Common in older Spring Cloud systems |
| **etcd / ZooKeeper** | Used as the store behind registries. Raft/ZAB keep it consistent |
| **Cloud service registries** | AWS Cloud Map, and load balancers' target groups |

**In Kubernetes, you usually don't run a separate registry at all.** A `Service` object gives a stable name and virtual IP, and Kubernetes keeps the list of ready pods up to date.

### Server-side load balancing

The caller sends every request to **one stable address**, and a **load balancer** in the middle picks an instance.

```
[ Order Service ] ──→ [ Load balancer: catalogue ] ──→ Catalogue #1
                         (knows healthy instances)  ──→ Catalogue #2
                                                    ──→ Catalogue #3
```

**Examples:** AWS ALB / NLB, NGINX, HAProxy, Envoy, **Kubernetes Service (kube-proxy)**.

| Pros | Cons |
|---|---|
| **Callers stay simple**: just one address | An **extra network hop** on every call |
| Works for **any language** | The load balancer must be **highly available** and scaled |
| Central place to change balancing rules | Less **per-caller** smartness (for example, it can't use the caller's own latency view) |

### Client-side load balancing

The caller gets the **list of instances** from the registry, and **its own library** picks one for each request.

```
[ Order Service ]
   └─ client library: asks the registry for "catalogue"
         → [10.0.3.17, 10.0.4.22, 10.0.5.9]
      picks one (round robin, least busy...) and calls it DIRECTLY
```

**Examples:** **Spring Cloud LoadBalancer** (with Eureka or Consul), gRPC's built-in balancing, Netflix Ribbon (older).

```
@Bean
@LoadBalanced                       // Spring Cloud LoadBalancer picks an instance
WebClient.Builder webClientBuilder() {
    return WebClient.builder();
}

// "catalogue-service" is a logical name, resolved via the registry on each call
webClient.build().get()
    .uri("http://catalogue-service/products/{id}", id)
    .retrieve().bodyToMono(Product.class);
```

| Pros | Cons |
|---|---|
| **No extra hop**: lower latency | Balancing logic lives **in every caller**, in every language |
| **No central load balancer** to scale or fail | Library **upgrades** across many services |
| Caller can make **smart choices** (prefer same zone, avoid slow instances) | Each caller's list can be **slightly stale** |

### Comparing the two

|   | Server-side | Client-side |
|---|---|---|
| Who picks the instance | A **load balancer** | **The caller's library** |
| Network hops | **One extra** | **Direct** |
| Language support | Any | A library per language |
| Typical place | **Edge** traffic, simple setups, Kubernetes Services | High-volume **internal** calls, **gRPC** |
| Where it's going |   | Increasingly moved into a **sidecar proxy** (Concept 5): client-side benefits, no library in the app |

**A service mesh combines the best of both**: the balancing is done **next to the caller** (no central hop), but by a **sidecar proxy**, not a library in each app.

### Load balancing algorithms

| Algorithm | How it picks | Good for |
|---|---|---|
| **Round robin** | Each instance in turn | Similar instances, similar requests |
| **Weighted round robin** | Bigger instances get more | Mixed instance sizes, **canary** (5% to the new version) |
| **Least connections / least requests** | Instance with the fewest in-flight requests | Requests of **very different** lengths |
| **Power of two choices** | Pick **two** at random, send to the less busy one | Large fleets. Nearly as good as least-loaded, and cheap. Used by Envoy and others |
| **Latency-aware (EWMA)** | Prefer instances that have been **fastest recently** | Avoiding a slow or overloaded instance |
| **Consistent hashing** | Same key → same instance (Day 5) | **Sticky** routing: caches, session affinity, sharded work |
| **Zone-aware** | Prefer instances in the **same availability zone** | Lower latency and lower cross-zone data costs |

### Things that go wrong

| Problem | Fix |
|---|---|
| **Stale lists**: traffic sent to an instance that just died | Health checks, short cache times, and **retries to a different instance** (idempotent calls only, Day 11) |
| **Cold start**: a new instance gets full traffic before it's warm (JIT, caches, connection pools) | **Slow start** (ramp traffic up), and **readiness probes** that only pass when it's ready (Day 13) |
| **Shutting down mid-request** | **Graceful shutdown**: deregister first, wait for in-flight requests, then stop. In Spring Boot: `server.shutdown=graceful` |
| **Uneven load with long-lived connections** (gRPC over HTTP/2) | One connection carries many requests, so a server-side L4 balancer sends everything to **one** pod. Use **client-side** or **L7** (Envoy, a mesh) balancing |
| **The registry itself goes down** | Run it **clustered** (Raft), and let clients **cache** the last known list |

### Before/after: how an answer sounds

**Before**

> "The Order Service calls the Catalogue Service at its IP address."

The interviewer will ask, "What happens when Catalogue scales from 3 to 12 instances, or a pod restarts with a new IP?"

**After**

> "On Kubernetes, each service gets a stable DNS name through a Service object, and Kubernetes keeps the list of ready pods current using readiness probes, so callers never use raw IPs. For ordinary HTTP calls, the Service's server-side balancing is enough. For our high-volume gRPC calls between Ordering and Pricing, a server-side L4 balancer would pin each long-lived HTTP/2 connection to one pod, so I'd use client-side or mesh-based L7 balancing with least-requests or power-of-two-choices, preferring the same zone. New instances get slow-start, shutdowns are graceful, and retries go to a different instance only for idempotent calls."

### Remember this

- **Service discovery** = a live **registry** of healthy instances: register, heartbeat or health-check, deregister, look up.
- In **Kubernetes**, Services + DNS do this for you. Elsewhere: **Consul, Eureka**.
- **Server-side LB:** one stable address, a balancer picks. Simple, any language, **one extra hop**.
- **Client-side LB:** the caller's library picks directly. **No hop**, smarter choices, but a library in every service.
- A **service mesh** sidecar gives client-side balancing **without** app libraries.
- Algorithms: **round robin, weighted, least requests, power of two choices, latency-aware, consistent hashing, zone-aware**.
- Watch for **stale lists, cold starts, graceful shutdown, and HTTP/2/gRPC connection pinning**.

### Quick self-check

A team moves from REST to gRPC on Kubernetes. After the change, one Pricing pod sits at 95% CPU while the other four are nearly idle, even though traffic hasn't changed. Why, and what's the fix?

*(Answer: gRPC uses **HTTP/2**, which keeps **one long-lived connection** and sends **many requests** over it. A Kubernetes Service balances at **layer 4**, so it only chooses a pod when a **connection** is opened. Each caller opens one connection and then sends **all** its requests to that one pod. Fix: balance **per request (L7)** instead of per connection: use gRPC's **client-side load balancing** (with a headless Service so the client sees every pod IP, and a round-robin or least-request policy), or a **service mesh / Envoy** proxy that balances each request. Setting a **maximum connection age** on the server also forces clients to reconnect and spread out over time.)*

## Concept 5: Service Mesh in Plain English

### The idea in one line

A **service mesh** puts a small **proxy (a sidecar)** next to every service instance, and **all traffic between services goes through these proxies**. The proxies handle **encryption (mTLS), retries, timeouts, load balancing, traffic splitting and metrics** for every call, configured centrally, so application code doesn't have to.

### Simple example: personal assistants in an office

Imagine every employee in a large company gets a **personal assistant** who handles **all** their communication:

- The assistant **checks the ID** of anyone sending a message, and **seals every letter** so nobody can read it on the way (**mTLS**).
- If a colleague doesn't answer, the assistant **tries again**, but not too often, and gives up after a set time (**retries and timeouts**).
- If a department has several people who can help, the assistant picks the **least busy one** (**load balancing**).
- The assistant keeps a **log** of every message: who, when, how long it took (**metrics and tracing**).
- Management can tell all assistants at once: "send 10% of requests to the new team" (**traffic control**).

The employees just **do their jobs**. All the communication rules are handled by the assistants and set by **one office manager** (the **control plane**).

### The two parts of a mesh

```
                ┌────────────────────────────────────────┐
                │   CONTROL PLANE (e.g. Istio's istiod)   │
                │   config, certificates, routing rules   │
                └────────────────────────────────────────┘
                         │ pushes config + certs │
              ┌──────────┘                       └──────────┐
  ┌───────────────────────────┐            ┌───────────────────────────┐
  │ Pod: Order Service        │            │ Pod: Payment Service      │
  │  [ app ] ←→ [ sidecar ] ══╪═══ mTLS ═══╪═ [ sidecar ] ←→ [ app ]   │
  └───────────────────────────┘            └───────────────────────────┘
                       DATA PLANE: the sidecar proxies (e.g. Envoy)
```

| Part | What it does |
|---|---|
| **Data plane** | The **proxies** (usually **Envoy**) that every request passes through. They do the actual work |
| **Control plane** | The **brain**: tells every proxy the rules, and issues and rotates **certificates** |
| **Sidecar** | A proxy container in the **same pod** as the app. The app talks to `localhost`, and traffic is redirected through the sidecar automatically |

### What a mesh gives you

| Feature | What it means | Without a mesh |
|---|---|---|
| **mTLS** (mutual TLS) | Every call between services is **encrypted**, and **both sides prove their identity** with certificates | Each team sets up TLS and certificates itself, or (commonly) internal traffic is **plain text** |
| **Service identity and access policy** | "Only Order Service may call Payment Service's `/charge`" | Firewall rules by IP, which break as pods move |
| **Retries and timeouts** | Configured per route, consistently | A library in every service (Resilience4j), set differently by each team |
| **Circuit breaking / outlier detection** | Stop sending to an instance that keeps failing | Library code (Day 13) |
| **Load balancing** | Per-request, L7, latency-aware (Concept 4) | Kubernetes L4 balancing, or client libraries |
| **Traffic splitting** | Send 5% to v2 (**canary**), mirror traffic to a test version, route by header | Custom gateway or deployment tricks |
| **Fault injection** | Deliberately add delays or errors to test resilience | Hard to do |
| **Observability** | Request rates, errors and latency **for every service pair**, plus tracing spans, with no code changes | Instrument every service yourself |

#### mTLS, in a sentence

Ordinary HTTPS proves **the server** is who it says it is. **Mutual** TLS also makes **the client** prove who **it** is, so Payment Service knows a request really came from Order Service. The mesh **issues, rotates and checks** these certificates automatically. This is a big part of a **zero-trust** network: nothing is trusted just because it's "inside" the network.

#### Traffic control example (Istio)

```
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: payments
spec:
  hosts: [ payments ]
  http:
    - route:
        - destination: { host: payments, subset: v1 }
          weight: 95
        - destination: { host: payments, subset: v2 }     # canary
          weight: 5
      timeout: 2s
      retries: { attempts: 2, perTryTimeout: 800ms, retryOn: "connect-failure,503" }
```

The Java code in the Payment and Order services **doesn't change at all**.

### Common meshes

| Mesh | Notes |
|---|---|
| **Istio** | The most feature-rich. Envoy sidecars. Also offers a **sidecar-less "ambient" mode** |
| **Linkerd** | Simpler and lighter, with its own small Rust proxy. Focus on ease of use |
| **Consul Connect** | Part of Consul. Works across Kubernetes and VMs |
| **AWS App Mesh**, cloud-managed Istio (Google, Azure) | Managed options. (App Mesh is being retired in favour of other AWS services, so check before choosing it) |
| **Cilium service mesh** | Uses **eBPF** in the Linux kernel, avoiding a sidecar per pod for some features |

### The costs

| Cost | What it means |
|---|---|
| **Operational complexity** | Another distributed system to install, upgrade, monitor and debug. The control plane is critical |
| **Latency** | Each call passes through **two extra proxies** (one at each end). Usually around a millisecond or less, but it adds up across many hops |
| **Resources** | A sidecar in **every pod** uses CPU and memory. Thousands of pods means a lot of sidecars |
| **Learning curve** | Many new resource types, and failures can be confusing ("is it my app or the mesh?") |
| **Double configuration** | Retries in **both** the app library **and** the mesh can multiply calls (Day 11's retry amplification) |

**Sidecar-less designs** (Istio ambient mode, Cilium) reduce the resource and latency cost by moving some work to a **shared per-node proxy** or the kernel.

### When to use a mesh, and when not

| Use a mesh when... | Skip it when... |
|---|---|
| You have **many services** (dozens or more) across several teams | You have a **handful** of services, or a modular monolith |
| You need **mTLS everywhere** for compliance or zero-trust | Internal traffic security is already handled (for example by the cloud network) and not required to be stronger |
| Services are in **several languages**, so one library won't cover them all | Everything is Java/Spring and a shared library (Resilience4j, Spring Cloud) covers what you need |
| You want **consistent canaries, retries and metrics** across all services | The team has no capacity to run another critical platform |
| A **platform team** exists to own it | No one would own it |

### Library vs mesh, for a Java team

| Concern | Library approach (Spring Cloud, Resilience4j, Micrometer) | Mesh approach |
|---|---|---|
| Retries, timeouts, circuit breakers | In code and config, per service | In mesh config, per route |
| Load balancing | Spring Cloud LoadBalancer | Sidecar |
| mTLS | Hard to manage yourself | **Automatic** |
| Metrics and tracing | Micrometer + OpenTelemetry in each app | Automatic network-level metrics (still add app-level tracing for detail) |
| Languages | Java only | **Any** |
| Who changes it | Each service team, by redeploying | Platform team, without redeploying apps |

Many teams use **both**: the mesh for **mTLS, traffic splitting and network metrics**, and the app for **business-aware** decisions (which calls are safe to retry, fallbacks).

### Before/after: how an answer sounds

**Before**

> "We'll use Istio for everything."

The interviewer will ask, "What problem does it solve for you, and what does it cost?"

**After**

> "With around 40 services in Java, Go and Python, and a requirement to encrypt all internal traffic, I'd use a service mesh. Each pod gets an Envoy sidecar, and the control plane issues and rotates certificates, so every service-to-service call is mutually authenticated over mTLS, and we can write policies like 'only Ordering may call Payments.' The mesh also gives consistent timeouts, outlier detection, per-request load balancing, canary traffic splits and golden-signal metrics without code changes. The costs are an extra proxy hop on each side, sidecar CPU and memory, and another critical system to run, so a platform team would own it, and we'd avoid configuring retries in both the mesh and the apps. With only five Spring services, I'd skip the mesh and use Spring Cloud plus Resilience4j."

### Remember this

- **Service mesh** = a **sidecar proxy** beside every service (the **data plane**, usually Envoy) plus a **control plane** that configures them.
- It gives **mTLS and service identity, retries, timeouts, outlier detection, L7 load balancing, traffic splitting, fault injection, and metrics**, without app code changes.
- **mTLS:** both sides prove identity, and all traffic is encrypted. A core part of **zero trust**.
- Gateway = **north-south**. Mesh = **east-west**.
- Costs: **complexity, an extra hop on each side, sidecar resources, learning curve**, and **double retries** if you're not careful.
- Worth it for **many services, many languages, compliance, and a platform team**. Overkill for a handful of services.
- Options: **Istio** (including ambient mode), **Linkerd**, **Consul Connect**, **Cilium**.

### Quick self-check

After adding Istio, a team notices that when the Inventory Service is slow, it receives about **9 times** the normal number of requests. The Java code uses Resilience4j with 3 attempts, and the mesh is configured with 3 attempts too. What's happening, and how do you fix it?

*(Answer: **Retry amplification**: each app-level attempt goes through the sidecar, which itself retries up to 3 times, so one request becomes **3 × 3 = 9** calls to an already slow service, making it slower still (a **retry storm**). Fix: retry at **one layer only**. Typically, let the **mesh** handle retries for simple connection failures and 503s with a **retry budget** and per-try timeouts, and remove retries from Resilience4j, or the reverse. Keep **business-aware** decisions (whether an operation is idempotent and safe to retry) in the app. Also add **outlier detection / circuit breaking** so a slow Inventory instance gets **less** traffic, not more.)*

## Concept 6: Sync vs Async Communication Between Services

### The idea in one line

**Synchronous** calls (REST, gRPC) mean the caller **waits for an answer**, which is simple but **ties the caller's availability and speed to the callee's**. **Asynchronous** messaging (events, queues) means the caller **hands off the work and moves on**, which **decouples** services but brings **eventual consistency**. Use sync when the caller **needs the answer right now** to continue, and async for everything else.

### Simple example: a phone call vs a text message

- **A phone call (sync):** you get an answer **immediately**, and you can ask follow-up questions. But **both people must be available at the same time**, and while you're on the call, **you can't do anything else**. If they don't pick up, you're stuck.
- **A text message (async):** you send it and **carry on with your day**. They reply **when they can**. It works even if their phone is off for an hour. But you **don't get the answer straight away**, and you have to handle the reply later.

You **call** when you need an answer now ("Which platform is the train leaving from?"). You **text** when it can wait ("Running late, see you at 8").

### The two styles

```
SYNC (request/response):

[ Order ] ──── GET /stock/sku-1 ────→ [ Inventory ]
          ←─── 200 { qty: 4 } ───────
  waits here; if Inventory is slow, Order is slow; if it's down, Order fails

ASYNC (events / messages):

[ Order ] ── OrderPlaced ──→ [ Kafka topic ] ──→ [ Shipping ]
                                            ──→ [ Notifications ]
                                            ──→ [ Analytics ]
  continues immediately; consumers process when they can, even if they were down
```

|   | Synchronous | Asynchronous |
|---|---|---|
| Examples | REST/HTTP, **gRPC**, GraphQL | **Kafka**, RabbitMQ, SQS/SNS, Pub/Sub (Day 8) |
| Caller waits? | **Yes** | **No** |
| Coupling in time | **Both must be up** at the same moment | Consumer can be **down** and catch up later |
| Consistency | Caller sees the result **immediately** | **Eventual** |
| Error handling | Immediate: the caller gets an error or a timeout | Later: retries, **dead letter queues** (Day 8) |
| Debugging | Easy to follow one request | Harder: needs **correlation IDs** and tracing |
| Fan-out to many | Caller must call each one | **One event**, many consumers, and the producer doesn't know them |
| Load spikes | Callee must handle the peak **now** | The broker **absorbs** the spike, consumers work through it |

### The availability problem with long sync chains

```
Client → Gateway → Order → Pricing → Promotions → Customer
         each 99.9% available
         total ≈ 0.999^5 ≈ 99.5%   → about 44 hours down a year instead of ~9
```

Every sync hop **multiplies** the chance of failure and **adds** latency. Slow services also **tie up threads** all the way up the chain, which can cause **cascading failures** (Day 13).

**Rule of thumb:** keep sync chains **short** (ideally no more than 2 or 3 hops on the user's request path), and move anything that **doesn't need to finish before replying** to async.

### When to choose which

| Use sync when... | Use async when... |
|---|---|
| The caller **needs the answer to continue** ("is this coupon valid?") | The caller **doesn't need to wait** for the result ("send a confirmation email") |
| The user is **waiting on screen** for that exact result | Work can happen **in the background** |
| It's a **query** (reading data) | It's **notifying** others that something **happened** |
| Simple request/response with **one** callee | **Many** services need to react (fan-out) |
| Strong, immediate consistency is required for this step | **Eventual consistency** is acceptable |
|   | You want to **absorb spikes** or survive the consumer being **down** |
|   | It's a **long-running** job (video encoding, report generation) |

#### Commands vs events (a useful distinction)

|   | Command | Event |
|---|---|---|
| Meaning | "**Please do** X" | "X **has happened**" |
| Name | `ReserveStock`, `ChargePayment` | `OrderPlaced`, `PaymentCaptured` |
| Receivers | **One** specific service | **Anyone** interested |
| Coupling | Sender knows the receiver | Sender **doesn't know** who listens |
| Can be sync or async? | **Either** (REST call or a message on a queue) | Almost always **async** |

Orchestrated Sagas (Day 11) usually send **async commands**. Choreography uses **events**.

### Hybrid patterns

| Pattern | How it works | Use when |
|---|---|---|
| **Accept now, process later** (HTTP 202) | API saves the request, returns `202 Accepted` with a **status URL**, and a worker processes it from a queue | Long jobs: reports, video processing, bulk imports |
| **Async request/reply** | Send a command message with a **reply-to** topic and a correlation ID, and get the answer on that topic | Orchestrated Sagas |
| **Local copy of another service's data** | Inventory publishes `StockChanged` events. Ordering keeps a **local read-only copy**, so it doesn't need a sync call on every request | Avoiding a sync dependency for frequently read data (Concept 7) |
| **Sync for the critical step, async for the rest** | Checkout synchronously reserves stock and authorises payment, then publishes `OrderPlaced` for everything else | Most real checkout flows |
| **Push to the client** | After async work completes, notify the browser via WebSocket or server-sent events | Showing the result of background work to the user |

### Making sync calls safer

If you do call synchronously, always:

| Practice | Why |
|---|---|
| **Timeouts** on every call | Without one, a slow callee holds the caller's threads **forever** |
| **Retries** only for idempotent calls, with backoff and jitter | Day 11 |
| **Circuit breakers** | Stop calling a service that's failing (Day 13) |
| **Fallbacks** | Return cached data, a default, or a reduced response |
| **Bulkheads** | Separate thread or connection pools per dependency, so one slow callee can't use them all (Day 13) |
| **gRPC for high-volume internal calls** | Binary protocol, HTTP/2, generated clients, deadlines built in |

### Practice: split a monolithic e-commerce app into services

#### The starting point

One Spring Boot app: product pages, search, basket, checkout, payments, stock, shipping, customer accounts, reviews, emails, and admin reports, all in one database.

#### The proposed services and why

| Service (bounded context) | Owns | Why it's a separate boundary |
|---|---|---|
| **Identity / Accounts** | Login, profiles, addresses | Security-sensitive, **generic** subdomain. Often a bought product (Keycloak, Auth0, Cognito) |
| **Catalogue** | Product descriptions, images, categories, attributes | Edited by the **merchandising** team. Read-heavy, very cacheable |
| **Search** | Search index (Elasticsearch/OpenSearch), built from catalogue events | **Very different scaling** and technology. Rebuilt from events |
| **Pricing and promotions** | Prices, discounts, coupons | Changes **daily** for business reasons. Often a **core** subdomain |
| **Basket** | Shopping baskets | High write volume, short-lived data. Suits a key-value store (Redis/DynamoDB) |
| **Ordering** | Orders and order lines (one **aggregate**), checkout Saga | The **heart** of the business process |
| **Inventory** | Stock per warehouse, reservations | Strong consistency for "**don't oversell**." Fed by warehouse systems |
| **Payments** | Payment records, provider integration | **PCI scope** and risk isolation. Anti-corruption layer around the provider |
| **Shipping / Fulfilment** | Shipments, carriers, tracking | Integrates with **external** carriers. Different team and rhythm |
| **Reviews** | Ratings and reviews | Optional for checkout: the shop must work **even if it's down** |
| **Notifications** | Emails, SMS, push | Generic. Consumes events from everyone |

#### One thing to keep together

**Keep the Order and its order lines (and the order's price snapshot) together in the Ordering service.** It's one **aggregate**: the lines, quantities, and totals must be consistent **instantly**, in one local transaction. Splitting "order lines" into another service would turn every order change into a distributed transaction.

Other good answers:

- **Basket and checkout** could stay inside **Ordering** at first if one team owns both.
- **Pricing and promotions** stay together because a promotion is meaningless without the price it changes.
- For a small team, keep **all of this as modules** in a modular monolith (Concept 2), and only extract **Payments** and **Search** first.

#### Which calls are sync and which async

| Interaction | Style | Why |
|---|---|---|
| Web/Mobile → BFF → Catalogue (product page) | **Sync** | User is waiting for the page. Heavily **cached** |
| Search page → Search | **Sync** | User waits for results |
| Catalogue → Search index update | **Async** (`ProductUpdated` event) | A few seconds' delay in search is fine |
| Basket → Pricing (show current prices) | **Sync** | User needs the price **now** |
| Checkout: Ordering → Inventory (reserve stock) | **Sync** or **async command** in a Saga | Needs an answer before confirming. With a short Saga, a sync call with timeout is common. Async command for a fully orchestrated Saga |
| Checkout: Ordering → Payments (authorise) | **Sync** (with idempotency key) | The user is waiting for "payment accepted." Day 11's safe retry |
| Ordering → Shipping | **Async** (`OrderConfirmed` event) | Shipping can start a minute later. It must not block checkout |
| Ordering → Notifications (confirmation email) | **Async** | Email can be a few seconds late. Email outages must not break checkout |
| Ordering → Analytics / reporting | **Async** (events to Kafka → warehouse) | Reports don't need to be instant (Concept 7) |
| Payments → Ordering (payment captured later, webhooks) | **Async** | Provider webhooks arrive in the background |
| Product page → Reviews | **Sync**, but **optional** with a fallback | Page shows without reviews if the service is slow |
| Inventory → Catalogue ("in stock" badge) | **Async** (`StockChanged` events) | Catalogue keeps a local "in stock" flag instead of calling Inventory per page view |

**The pattern:** sync on the **user's critical path**, with as **few hops** as possible; async for **everything that reacts** to something that already happened.

### Before/after: how an answer sounds

**Before**

> "Services will talk to each other over REST."

The interviewer will ask, "All of them? What happens to checkout if the email service is down?"

**After**

> "On the user's critical path I'd use sync calls, but only where the user needs the answer: checkout synchronously reserves stock and authorises payment, with timeouts, circuit breakers and idempotency keys. Everything that reacts to an order, such as shipping, confirmation emails, loyalty points and analytics, subscribes to an OrderConfirmed event on Kafka, published through an outbox, so an email outage can't break checkout and spikes are absorbed by the broker. To avoid sync calls on every product page, Catalogue keeps a local in-stock flag updated from Inventory's StockChanged events. I'd keep sync chains to two or three hops, because each hop multiplies the failure rate and adds latency."

### Remember this

- **Sync** (REST, gRPC): caller **waits**. Simple and immediate, but **couples availability and latency**.
- **Async** (Kafka, queues): caller **moves on**. **Decoupled**, absorbs spikes, enables fan-out, but **eventually consistent** and harder to debug.
- Sync chains **multiply** failure rates: keep them **short**.
- Use sync when the caller **needs the answer to continue**. Use async to **notify**, fan out, run background work, or absorb load.
- **Commands** ("do X") go to one service. **Events** ("X happened") go to anyone.
- Hybrids: **202 Accepted + status URL**, **async request/reply**, **local copies of other services' data**, **sync critical step + async rest**.
- Every sync call needs **timeouts, safe retries, circuit breakers, fallbacks, and bulkheads**.

### Quick self-check

When a customer places an order, the Order Service synchronously calls Inventory, Payments, Shipping, Notifications, and Loyalty, in that order, before returning "Order placed." During a Loyalty Service outage, nobody can check out. How would you redesign it?

*(Answer: Only **Inventory** (reserve stock) and **Payments** (authorise) need to finish **before** the customer is told the order is placed. Keep those **sync**, with **timeouts, circuit breakers and idempotency keys** (or run them as a short Saga). Then commit the order and publish an **`OrderConfirmed`** **event** through an **outbox**. **Shipping, Notifications, and Loyalty** subscribe and process it **asynchronously**, retrying from Kafka if they're down. Now a Loyalty outage only **delays points**, it doesn't stop checkout, and checkout latency drops from five calls to two.)*

## Concept 7: Data Ownership, Database per Service, Reports and Joins

### The idea in one line

Each service **owns its data**, and **no other service may read or write that database directly**. Others get the data only through the owner's **API or events**. This keeps services independent, but it means **joins across services and company-wide reports** need new approaches: **API composition**, **local copies built from events (CQRS)**, and a **separate analytics store**.

### Simple example: departments and their filing cabinets

In a company, **HR** keeps employee files, **Finance** keeps invoices, and **Sales** keeps customer contracts. Each department has its **own locked filing cabinet**.

- If Sales needs an employee's phone number, they **ask HR** (an **API call**), or HR sends out a **staff list** every week that Sales keeps a copy of (**events and a local copy**).
- Sales doesn't get a key to HR's cabinet. If they did, HR could **never reorganise** its files without breaking Sales.
- When the **CEO wants a report** combining salaries, sales and invoices, nobody runs between the cabinets. Each department sends its numbers to a **central reporting team** (the **data warehouse**).

### Why database per service

| Shared database | Database per service |
|---|---|
| Any service can read any table | Only the owner touches its tables |
| Renaming a column can **break other teams** silently | The owner changes its schema freely, behind its API |
| One service's heavy query **slows everyone** | Load is isolated |
| One database technology for everything | Each service picks what fits (**polyglot persistence**) |
| Easy joins and transactions | **No cross-service joins or transactions** |
| Hidden coupling: a **distributed monolith** | Real independence |

**"Database per service" doesn't have to mean a separate database server.** It can be:

| Level of separation | Example | Isolation |
|---|---|---|
| **Private tables** in a shared database | Each service has its own tables, enforced by convention or permissions | Lowest. Cheap |
| **Schema per service** on one database server | `ordering.*`, `inventory.*` with separate database users | Medium. Common starting point |
| **Database server per service** | Separate PostgreSQL instances or managed databases | Highest. Independent scaling and failures |

The **rule** is the important part: **no direct access to another service's data**, whichever level you choose.

### Polyglot persistence

| Service | A good fit | Why |
|---|---|---|
| Ordering | **PostgreSQL** | Transactions, relational data, constraints |
| Basket | **Redis** or **DynamoDB** | Fast key-value access, short-lived data |
| Catalogue | **PostgreSQL** or **MongoDB** | Flexible product attributes |
| Search | **Elasticsearch / OpenSearch** | Full-text search, filters, ranking |
| Inventory | **PostgreSQL** | Atomic conditional updates (don't oversell) |
| Recommendations | A **graph database** or feature store | Relationships between users and products |
| Analytics | **Snowflake, BigQuery, Redshift** | Large analytical queries |

But each new technology is something your team must **run, back up, monitor and know**. Don't add one without a real need.

### The join problem

In the monolith, the "My orders" page was one SQL query:

```
SELECT o.id, o.placed_at, c.name, p.title, ol.qty, s.status
FROM orders o
JOIN customers c   ON c.id = o.customer_id
JOIN order_lines ol ON ol.order_id = o.id
JOIN products p    ON p.id = ol.product_id
JOIN shipments s   ON s.order_id = o.id
WHERE o.customer_id = ?;
```

Now orders, customers, products and shipments live in **four different services**. Three ways to rebuild that page:

#### Option 1: API composition

A BFF or composer service calls each owner and **joins the results in memory**.

```
Mobile BFF:
  orders    = ordering.getOrders(customerId)              // 1 call
  products  = catalogue.getProducts(productIdsFrom(orders)) // 1 batch call
  shipments = shipping.getShipments(orderIdsFrom(orders))   // 1 batch call
  → combine in memory → response
```

| Pros | Cons |
|---|---|
| Simple. Always **fresh** data | **Several calls** per page, so latency and availability depend on all of them |
| No extra storage | Bad for **large** joins, filtering, sorting and paging across services |

**Always use batch endpoints** (`getProducts(ids)`), never one call per item (the **N+1 problem** over the network).

#### Option 2: keep a local copy (CQRS read model)

The service that needs the data **subscribes to events** and keeps its **own read-only copy** of just the fields it needs (Day 9).

```
Catalogue ── ProductUpdated ──┐
Shipping  ── ShipmentUpdated ─┼──→ [ "My orders" view ] ──→ one fast query
Ordering  ── OrderPlaced ─────┘     (a table or document per order,
                                     with product title and shipment status)
```

| Pros | Cons |
|---|---|
| **One fast local query**, no runtime dependency on other services | Data is **eventually consistent** (seconds behind) |
| Shaped exactly for the screen | **Storage** and code to keep the copy up to date |
| Survives other services being **down** | Must handle **duplicates and out-of-order** events (Day 11) |

**Store a snapshot when history matters.** Ordering should keep the **product title and price at purchase time** in the order itself. That's not duplication, it's a **different fact** ("what they bought then").

#### Option 3: a separate analytics store for reports

**Company-wide reports** (revenue by region by product category, last 3 years) should **never** run against services' live databases.

```
Each service DB ──CDC (Debezium) / events──→ Kafka ──→ Data lake / warehouse
                                                       (Snowflake, BigQuery, Redshift)
                                                              │
                                                  BI tools (Looker, Tableau, Power BI)
```

**Why a separate analytics store**

- Heavy reports **don't slow** the live services
- **Joins across all services' data** are allowed there: it's a read-only copy made for analysis
- Keeps **history** that services may delete or overwrite
- Analysts use **SQL and BI tools** without knowing each service's API

**Watch out:** reports that read **raw internal tables** via CDC become coupled to each service's schema. Better: services publish **well-defined events or "data products"** with a contract (a schema in a registry, Day 9), and the analytics team builds on those. This idea is called **data mesh** when taken further: each domain team owns and publishes its data as a product.

#### Choosing between the three

| Need | Best option |
|---|---|
| A screen showing a few items from 2 or 3 services, must be fresh | **API composition** |
| A screen that's **heavily used**, needs filtering/sorting, or must work when others are down | **Local read model (CQRS)** |
| **Business reports** and analytics across everything, history | **Data warehouse / lake** fed by CDC or events |
| Searching across data from many services | A **search index** built from events (Elasticsearch) |

### Other data-ownership rules

| Rule | Why |
|---|---|
| **One owner per piece of data** | Only the owner **writes** it. Everyone else has a read copy or asks |
| **Share IDs, not tables** | Ordering stores `customer_id`, not a foreign key into the customer database |
| **No cross-service foreign keys** | Integrity between services is kept by **events and Sagas**, not database constraints |
| **Owners publish changes** | Via an **outbox** (Day 9), so others can keep copies |
| **Migrations stay inside the service** | A schema change never needs another team to redeploy |

### Splitting a shared database out of a monolith

| Step | What happens |
|---|---|
| 1. **Assign every table an owner** | Make a list: `orders` → Ordering, `stock` → Inventory. Tables used by many need a decision |
| 2. **Stop cross-module SQL** | Replace direct queries on another module's tables with calls to its **module API** (still in the monolith) |
| 3. **Separate schemas** | Move each module's tables into its own schema, with its own database user |
| 4. **Extract the service** | Move the code and its schema out. Sync data during the move with **CDC** if needed |
| 5. **Replace joins** | With API composition, local read models, or the warehouse |

### Before/after: how an answer sounds

**Before**

> "All the services share the same PostgreSQL database, so we can still do joins."

The interviewer will ask, "So when the Inventory team renames a column, which services break?"

**After**

> "Each service owns its data, and no other service touches its tables. They share IDs, not foreign keys, and owners publish changes through an outbox. For the 'My orders' page, which is heavily used and must work even if Shipping is slow, I'd keep a CQRS read model in Ordering, built from ProductUpdated and ShipmentUpdated events, with the product title and price snapshotted at purchase time. For an admin screen that's rarely used, API composition with batch calls is fine. For business reporting across all services, I'd stream changes through Kafka into a warehouse like BigQuery, ideally from published events with schemas rather than raw tables, so reports never load the live databases."

### Remember this

- **Database per service:** only the owner reads and writes its data. Others use its **API or events**.
- It can be **private tables, a schema per service, or a server per service**. The **no direct access** rule is what matters.
- **Polyglot persistence** lets each service pick a fitting store, but each one is something to run.
- Cross-service **joins**: **API composition** (fresh, but several calls), **local read models from events** (fast and resilient, but eventually consistent), or a **search index**.
- **Reports** go to a **data warehouse or lake**, fed by **CDC or events**, never against live service databases.
- **Share IDs, not tables.** No cross-service foreign keys. **Snapshot** data that must reflect the moment of purchase.

### Quick self-check

The finance team runs a monthly revenue report directly against the Ordering, Payments and Inventory production databases, joining across them over a read-only connection. Each month, checkout slows down while it runs, and last month the report broke after the Payments team renamed a column. What would you change?

*(Answer: Stop running reports against **live service databases**. Stream changes from each service into a **data warehouse** (for example **Debezium CDC or published events → Kafka → BigQuery/Snowflake**), and run the finance report there, so it **never loads** production. To avoid breaking when a team renames a column, have each service publish **contracted data** (versioned event schemas or curated "data product" tables) rather than exposing **raw internal tables**, and have the warehouse models build on those contracts. Ownership stays clear: each service owns its data, and the analytics platform owns the **read-only copies** for reporting.)*

## Concept 8: Configuration Management and Feature Flags

### The idea in one line

**Configuration** (database URLs, timeouts, limits, secrets) should live **outside the code** so the **same build** can run in every environment and settings can change **without a rebuild**. **Feature flags** go a step further: they let you **turn features on or off at runtime**, for some or all users, so **deploying code** and **releasing a feature** become two separate decisions.

### Simple example: a restaurant's specials board

A restaurant doesn't **reprint its menus** every time the soup of the day changes. It has a **specials board** that staff update in the morning (that's **configuration**: change the setting, not the product).

When the chef creates a **new dish**, they don't put it on every table's menu straight away. They offer it to **a few regular customers first**, see how it goes, then add it to the board for everyone. If people dislike it, they **wipe it off the board** within minutes, without changing the kitchen (that's a **feature flag**).

### Configuration: the basics

#### What counts as configuration

| Kind | Examples | Changes how often |
|---|---|---|
| **Environment settings** | Database URL, Kafka brokers, other services' addresses | Per environment |
| **Tuning** | Timeouts, pool sizes, retry counts, cache TTLs | Occasionally |
| **Business settings** | Free-delivery threshold, max basket size | Sometimes, by the business |
| **Secrets** | Passwords, API keys, certificates | Rotated regularly |
| **Feature flags** | `new-checkout-enabled` | Often, at runtime |

#### The rules (from the "twelve-factor app")

| Rule | Why |
|---|---|
| **Config is separate from code** | The **same artifact** (JAR, container image) is promoted from test to production unchanged |
| **Config per environment** | Dev, staging and production differ only in config |
| **No secrets in Git** | Anyone with repo access, or any leaked copy, would have production passwords |
| **Config changes are versioned and reviewed** | You can see **who changed what, when**, and **roll back** |
| **Validate config at startup** | Fail fast on a missing or invalid value, not hours later |

#### Where config lives

| Option | Notes |
|---|---|
| **Environment variables** | Simple, universal. Fine for a few values |
| **Kubernetes ConfigMaps** | Config files or values mounted into pods. Changes often need a **restart** (or a reload mechanism) |
| **Spring Cloud Config Server** | Central config served from a **Git repo**, per application and per environment (profiles). Can refresh beans at runtime |
| **Consul KV / etcd** | Key-value config with **watches** for live updates |
| **AWS AppConfig / Parameter Store, Azure App Configuration** | Managed config services with validation and gradual rollout |

```
# application.yml (defaults), overridden per environment
checkout:
  free-delivery-threshold: 50.00
  payment-timeout: 2s

@ConfigurationProperties(prefix = "checkout")
@Validated
public record CheckoutProperties(
    @NotNull BigDecimal freeDeliveryThreshold,
    @NotNull Duration paymentTimeout) {}
```

`@Validated` makes the app **refuse to start** if a value is missing, which is much better than finding out on the first checkout.

#### Secrets

Secrets need more than ordinary config:

| Practice | How |
|---|---|
| **Store them in a secrets manager** | **HashiCorp Vault**, AWS Secrets Manager, Azure Key Vault, Google Secret Manager |
| **Inject at runtime** | Spring Cloud Vault, the Kubernetes Secrets Store CSI driver, or External Secrets Operator |
| **Rotate them** | Ideally automatically. Vault can issue **short-lived database credentials** per service |
| **Least privilege** | Each service can read **only its own** secrets |
| **Audit access** | Log who or what read each secret |

Plain **Kubernetes Secrets** are only base64-encoded by default. Enable **encryption at rest** and restrict access, or use an external secrets manager.

### Feature flags

#### Deploy vs release

| Without flags | With flags |
|---|---|
| Deploying the code **is** releasing the feature | Code is **deployed switched off**, then **released** when ready |
| Rollback means **redeploying** the old version | Rollback means **flipping a switch** (seconds) |
| Long-lived feature branches and painful merges | **Trunk-based development**: unfinished work is merged, hidden behind a flag |
| Everyone gets the change at once | Release to **1%, 10%, 50%, 100%**, or to chosen users first |

```
if (flags.isEnabled("new-checkout", user)) {
    return newCheckout.start(basket);
}
return legacyCheckout.start(basket);
```

#### Kinds of feature flags

| Kind | Purpose | How long it lives |
|---|---|---|
| **Release toggle** | Hide unfinished or new features until ready | **Days to weeks**, then **delete it** |
| **Experiment (A/B test)** | Show variant A or B and measure which converts better | Weeks |
| **Ops toggle / kill switch** | Turn off an **expensive or risky** feature under load ("disable recommendations") | Long-lived, on purpose |
| **Permission / entitlement** | Premium features for paying customers, beta access | Long-lived (often really **product config**) |

#### Targeting and gradual rollout

A flag service decides **per request**, using rules like:

- **Internal staff only** first, then **beta users**, then **5% of everyone**, then 100%.
- By **country**, **app version**, **customer tier**, or **account ID**.
- **Consistent bucketing:** a hash of the user ID decides the bucket, so the **same user** sees the **same variant** every time.

#### Tools

| Tool | Notes |
|---|---|
| **LaunchDarkly** | The best-known commercial service. Targeting, experiments, audit logs |
| **Unleash**, **Flagsmith**, **GrowthBook** | Open source or self-hostable |
| **AWS AppConfig feature flags**, Azure App Configuration | Managed, cloud-native |
| **OpenFeature** | A **vendor-neutral standard API** (with a Java SDK), so you can switch providers without rewriting code |
| **Togglz**, **FF4j** | Java libraries for simpler, in-app flags |

#### How flag checks stay fast and safe

| Concern | Good practice |
|---|---|
| **Latency** | SDKs keep the rules **in memory** and receive updates by **streaming**, so a check is a local lookup, not a network call |
| **Flag service down** | SDK uses its **last known** rules, or a **safe default** in code |
| **Consistency across services** | Pass the **evaluated flags** (or user context) along the request, so frontend and backend agree for one user |
| **Audit** | Log every flag change: who, when, what. A flag flip is a production change |

### The dark side: flag debt

| Problem | Fix |
|---|---|
| **Hundreds of stale flags**, nobody knows which are still needed | Give every release flag an **owner** and an **expiry date**. Remove it once fully rolled out |
| **Combinations** of flags create untested paths | Keep flags few and short-lived. Test the **on** and **off** paths that really ship |
| **Flags in many places** for one feature | Check the flag at **one entry point**, not in 20 `if` statements |
| **A forgotten flag gets flipped** | The Knight Capital incident (2012): **reused** old flag and old code led to about **$440 million** lost in 45 minutes. Delete dead code and flags |

### Config and flags across many services

| Practice | Why |
|---|---|
| **One central config/flag service**, not settings scattered across repos | One place to see and change behaviour |
| **Gradual rollout of config changes**, like code | A bad timeout value can break production as badly as bad code |
| **Config changes visible in monitoring** | Mark them on dashboards, so you can link a spike to a change |
| **Kill switches for non-essential features** | Turn off recommendations or reviews during an incident to protect checkout (Day 13's graceful degradation) |

### Before/after: how an answer sounds

**Before**

> "We'll put the settings in application.properties and redeploy when we need to change them."

The interviewer will ask, "How would you roll out a risky new checkout to 5% of users, and turn it off within seconds if errors rise?"

**After**

> "Config lives outside the code: defaults in application.yml, environment values from Spring Cloud Config backed by Git, so changes are reviewed and versioned, and secrets from Vault with short-lived database credentials. Properties are validated at startup. The new checkout is deployed dark behind a feature flag through OpenFeature with a provider like LaunchDarkly or Unleash. We release it to staff, then 1%, 5%, 25% and 100%, bucketing by user ID so each user sees one version, and watch error rate and conversion at each step. If errors rise, flipping the flag turns it off in seconds without a redeploy. Each release flag has an owner and an expiry, and we remove it once it's at 100%. Non-essential features like recommendations also have kill switches to protect checkout during incidents."

### Remember this

- Keep **config out of code**. The **same build** runs everywhere. Version, review and **validate** config.
- Config sources: **env variables, ConfigMaps, Spring Cloud Config, Consul, cloud config services**.
- **Secrets** go in a **secrets manager** (Vault, cloud managers): injected at runtime, rotated, least privilege, audited. **Never in Git.**
- **Feature flags** separate **deploy** from **release**: gradual rollout, instant rollback, trunk-based development.
- Kinds: **release toggles** (short-lived), **experiments**, **kill switches**, **entitlements**.
- Flags are evaluated **in memory** with streamed updates and **safe defaults**. Use **OpenFeature** to avoid vendor lock-in.
- Avoid **flag debt**: owners, expiry dates, delete after rollout, check at **one entry point**.

### Quick self-check

A team deploys a new recommendation engine on Friday. It doubles database load, and checkout slows. Rolling back needs a full redeploy that takes 40 minutes. How would feature flags and config practices have helped, and what would you set up?

*(Answer: With the new engine behind a **release flag**, it could have been rolled out to **1% or 5%** of users first, where the extra database load would have shown up on dashboards **before** it affected everyone. When checkout slowed, flipping the flag (or a **kill switch** for recommendations) would have turned it off in **seconds**, without a redeploy. Set up: a **feature flag service** (via **OpenFeature**, with Unleash or LaunchDarkly), **gradual rollouts** with monitoring at each step, **kill switches** for non-essential features, flag changes shown on **dashboards**, and an **owner and expiry** for each release flag. Also avoid **Friday releases** of risky changes without someone watching.)*

## Day 12 Wrap-up

### Day 12 is complete

You've covered all 8 concepts:

1. Finding service boundaries (business capabilities, DDD terms, bounded contexts, aggregates, event storming, Conway's law, anti-corruption layers)
2. Monolith vs modular monolith vs microservices (real benefits and costs, when not to split, strangler fig, the team-of-8 argument)
3. API gateway and BFF (front door duties, keeping the gateway thin, per-client backends, GraphQL)
4. Service discovery and load balancing (registries, Kubernetes Services, server-side vs client-side, algorithms, gRPC pinning)
5. Service mesh (sidecars, control plane, mTLS, traffic control, costs, when to skip it)
6. Sync vs async communication (coupling and availability, commands vs events, hybrid patterns, the e-commerce split)
7. Data ownership (database per service, polyglot persistence, API composition, read models, warehouses for reports)
8. Configuration and feature flags (external config, secrets, deploy vs release, gradual rollout, flag debt)

### Practice for the rest of today (about 45 minutes)

- **Split a monolithic e-commerce app into services.** Without looking at Concept 6:
    - List the services, and for each, **what data it owns** and **why** it's a separate boundary
    - Name **one thing you'd keep together**, and explain why splitting it would hurt (think aggregates)
    - Say which **one or two** services you'd extract **first** if the team were small
- **Decide which calls should be sync and which async.** For checkout, product pages, search, shipping, emails, loyalty and reporting:
    - Mark each as **sync** or **async**, with a one-line reason
    - Count the **sync hops** on the checkout path, and remove any that don't need to be there
- **Argue both sides for a team of 8.** Write 3 points **for** microservices, 3 points **against**, and your recommendation in two sentences.
- Write your one-page notes, one line per concept.

### You're done with Day 12 when

You can argue both for and against microservices for a team of 8 engineers.
