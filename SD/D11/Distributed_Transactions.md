# System Design Study Notes

**Day 11: Distributed Transactions**

## Syllabus for Day 11: Distributed Transactions

Day 9 showed how to save data and publish an event without losing either (the outbox). Day 10 explained why machines can't fully trust each other's clocks, messages, or health. Today puts both together to answer one of the most common interview questions: **how do you keep data correct when one business action touches several services, each with its own database?**

Each day follows the same 2-hour split: 45 min learn, 45 min practice, 30 min notes.

### Topics

- Why a normal DB transaction can't span services
- Two-phase commit (2PC): how it works and why it's rarely used between microservices
- Saga pattern: choreography vs orchestration, compensating actions
- Idempotency keys and deduplication tables
- Retries with backoff, and why retries without idempotency are dangerous
- Eventual consistency in practice: how to explain it to the business

### Practice

- Design a booking flow across Order, Payment, and Inventory services as a Saga. Write the compensating action for each step.
- Handle the case where the payment succeeds but the response is lost.

### You're done when

You can design a safe retry for a payment call.

## Concept 1: Why a Normal DB Transaction Can't Span Services

### The idea in one line

A database transaction gives you **all-or-nothing** inside **one database**. Once a business action spreads across **several services, each with its own database**, there's no single place that can commit or roll back everything together, so you have to **design** for the in-between states.

### Simple example: buying a house

In one bank, moving money between your own two accounts is easy: the bank takes it from one and adds it to the other in **one step**. If anything goes wrong, **nothing** happens.

Buying a house is different. Several **independent parties** are involved:

- **Your bank** releases the money.
- **The seller's bank** receives it.
- **The land registry** records the new owner.
- **The seller** hands over the keys.

No single person can press one button that makes **all four happen or none happen**. Each party has its own records and its own rules. So the process uses **steps, checks, and ways to undo**: money is held by a solicitor, documents are signed in a set order, and if the registry rejects the transfer, the money is **sent back**.

Microservices are the same. Order, Payment, and Inventory each own their own data, and **no one database** can wrap them all in one transaction.

### What a local transaction gives you (ACID, quickly)

| Letter | Meaning | In plain words |
|---|---|---|
| **A**tomicity | All or nothing | Either every change in the transaction is saved, or none is |
| **C**onsistency | Rules stay true | Constraints (foreign keys, unique keys, checks) hold before and after |
| **I**solation | No half-finished views | Other transactions don't see your changes until you commit |
| **D**urability | Saved means saved | Once committed, it survives a crash |

Inside one database, this is easy in Java:

```
@Transactional
public void placeOrder(OrderRequest req) {
    orderRepo.save(new Order(req));            // table: orders
    stockRepo.decrement(req.sku(), req.qty()); // table: stock
    paymentRepo.save(new Payment(req));        // table: payments
}   // any exception → all three are rolled back together
```

This works **only because all three tables live in the same database**, and that database's transaction manager controls them all.

### What changes with microservices

```
Monolith (one database):

  [ App ] ──→ [ One DB: orders, stock, payments ]   ← one transaction covers all

Microservices (database per service):

  [ Order Service ] ──→ [ Orders DB ]
          │
          ├── HTTP/event ──→ [ Inventory Service ] ──→ [ Inventory DB ]
          │
          └── HTTP/event ──→ [ Payment Service ]   ──→ [ Payments DB ]
                                    │
                                    └──→ [ Stripe / bank ]  (not even your system)
```

Now `@Transactional` in the Order Service covers **only the Orders DB**. It has **no control** over the Inventory DB, the Payments DB, or the payment provider.

### Why you can't just "wrap it all in one transaction"

| Reason | What it means |
|---|---|
| **Each service owns its database** | Day 12's rule: other services must not reach into it directly. So there's no shared transaction manager |
| **Different technologies** | Orders in PostgreSQL, inventory in MongoDB, events in Kafka, payments at Stripe. They don't share a transaction protocol |
| **External systems** | You can't roll back a card charge at a bank by rolling back your database. You have to **ask for a refund** |
| **Holding locks across the network is costly** | A cross-service transaction would keep rows locked while waiting on other services. One slow service blocks everyone (Concept 2) |
| **Partial failure** | From Day 10: a call can time out with **no way to know** whether it worked. A transaction can't hide that |
| **Availability** | If every order needs all three services up at once, your availability is the **product** of theirs: 99.9% × 99.9% × 99.9% ≈ **99.7%** |

### What goes wrong if you ignore this

The naive version, with three remote calls inside one method:

```
@Transactional   // only covers the Orders DB!
public void placeOrder(OrderRequest req) {
    Order order = orderRepo.save(new Order(req, PENDING));
    inventoryClient.reserve(req.sku(), req.qty());   // remote call 1
    paymentClient.charge(req.customerId(), req.total()); // remote call 2
    order.markConfirmed();
}
```

| Failure point | Result |
|---|---|
| `reserve` works, `charge` throws | The order is rolled back, but the **stock stays reserved**. Nobody releases it |
| `charge` works, then the Order DB commit fails | The customer is **charged**, but there's **no order** |
| `charge` times out | Did the payment happen? **You don't know**. Retrying might charge **twice** |
| The service crashes after `reserve` | Stock reserved forever, no order, no payment |

Each of these leaves the system in an **inconsistent state** that the code never planned for. The rest of today is about planning for them.

### The options, at a glance

| Approach | Idea | Covered in |
|---|---|---|
| **Two-phase commit (2PC)** | A coordinator asks everyone to prepare, then tells everyone to commit. True atomicity, but blocking and fragile | Concept 2 |
| **Saga** | A sequence of **local** transactions, with **compensating actions** to undo earlier steps if a later one fails | Concept 3 |
| **Outbox + events** | Make each local step reliably publish an event (Day 9), so the next step is triggered | Day 9, used inside Sagas |
| **Idempotency + retries** | Make each step safe to repeat, so "I don't know if it worked" becomes "just try again" | Concepts 4 and 5 |
| **Redraw the boundaries** | If two things **must** change together, maybe they belong in **one service** | Day 12 |

**The last row matters in interviews.** If you find yourself needing a distributed transaction for every request, the strongest answer is often: "These two pieces of data change together, so I'd keep them in the same service and the same database."

### Consistency you give up, and what you get instead

| With one local transaction | With a Saga across services |
|---|---|
| **Atomic**: all or nothing, instantly | **Eventually** all or nothing: either every step completes, or compensations undo the earlier ones |
| **Isolated**: nobody sees half-done work | **Not isolated**: others can see in-between states (an order "PENDING", stock "RESERVED") |
| Rollback is automatic | "Rollback" is **code you write** (refunds, releases, cancellations) |
| Simple to reason about | Needs explicit **states**, **timeouts**, and **monitoring** |

That loss of isolation is the price, and Concept 6 covers how to explain it to the business.

### Before/after: how an answer sounds

**Before**

> "The Order Service calls Inventory and Payment inside a transaction, so if anything fails it all rolls back."

The interviewer will ask, "Which transaction? Each service has its own database."

**After**

> "A local transaction only covers one database, and here Order, Inventory and Payment each own theirs, plus the payment provider is external, so there's nothing that can roll all of them back together. Rather than 2PC, which holds locks across services and blocks if the coordinator fails, I'd model checkout as a Saga: each service commits its own local step and publishes an event through an outbox, and if a later step fails, earlier steps are undone with compensating actions, like releasing the stock reservation or refunding the payment. Every step is idempotent so retries are safe, and the order has explicit states like PENDING, CONFIRMED and CANCELLED, so the in-between state is visible and handled rather than hidden."

### Remember this

- A **local transaction** (ACID) only works inside **one database**.
- With **database per service**, no single transaction manager controls all the data.
- **External systems** (payment providers, email, other companies) can't be rolled back. You **compensate** instead (refund, cancel).
- Remote calls inside `@Transactional` give a **false sense of safety**: the remote side effects are **not** rolled back.
- Partial failure means **"did it work?"** often has the answer **"unknown."**
- Options: **2PC** (rarely), **Sagas** (usually), plus **outbox, idempotency, and retries**, or **redraw the service boundary**.
- You trade **isolation** for **availability and independence**. In-between states become visible and must be designed.

### Quick self-check

A developer says: "I put the call to the Inventory Service and the Payment Service inside a Spring `@Transactional` method, so we're safe." Give two concrete failures this doesn't protect against.

*(Answer: `@Transactional` only covers the **local** database. 1) If Inventory **reserves stock** and then Payment fails, the local order insert is rolled back, but the **reservation stays** in the Inventory DB, so stock is locked up with no order. 2) If Payment **charges the card** and then the local commit fails (or the service crashes), the customer is **charged with no order** recorded. A timeout on the payment call is a third: the code can't tell whether the charge happened, and a blind retry may **charge twice**.)*

## Concept 2: Two-Phase Commit (2PC)

### The idea in one line

A **coordinator** first asks every participant **"can you commit?"** (prepare), and only if **everyone says yes** does it tell them all to **commit**. It gives real all-or-nothing across databases, but participants must **hold locks and wait**, and if the coordinator dies at the wrong moment, they're **stuck**.

### Simple example: a wedding ceremony

The officiant (the **coordinator**) asks each partner in turn:

- **Phase 1 (prepare):** "Do you take this person...?" Each one answers **"I do"** or **"I don't."** Once someone says "I do," they've **promised**. They can't walk away now.
- **Phase 2 (commit):** Only if **both** said "I do" does the officiant declare them married. If **either** said no, the whole thing is off for **both**.

Now imagine both say "I do," and then the officiant **faints** before the declaration. Are they married? The couple **can't decide alone**. They've promised, so they can't leave, but they're not married yet either. They have to **wait** for the officiant to wake up.

That waiting is 2PC's big weakness.

### How 2PC works

```
                 Coordinator (transaction manager)
                 /             |              \
         [Orders DB]     [Inventory DB]    [Payments DB]

PHASE 1: PREPARE
  Coordinator → all:  "PREPARE transaction T1"
  Each participant:   does the work, writes it to its log, LOCKS the rows,
                      and replies YES (ready to commit) or NO (can't)
  After saying YES, a participant MUST be able to commit later,
  even after a crash. It can no longer decide on its own.

PHASE 2: COMMIT or ABORT
  All said YES  → Coordinator writes "COMMIT T1" to its own log
                → sends COMMIT to all → each commits and releases locks
  Anyone said NO (or timed out in phase 1)
                → Coordinator sends ABORT to all → each rolls back
```

| Phase | Coordinator does | Participant does |
|---|---|---|
| **Prepare** | Sends PREPARE, collects votes | Does the work, makes it durable, **locks** data, votes YES or NO |
| **Decision** | Writes COMMIT or ABORT to its log. **This is the point of no return** | Waits |
| **Commit/Abort** | Sends the decision to everyone, retries until each one acknowledges | Applies the decision, **releases locks**, acknowledges |

### The key rule: a YES is a promise

Once a participant votes **YES**, it gives up the right to decide. It must either commit or abort, **whichever the coordinator says**, even if it crashes and restarts. That's what makes 2PC atomic, and also what makes it fragile.

### What happens when things fail

| Failure | What happens | Bad? |
|---|---|---|
| A participant votes **NO** | Coordinator aborts everyone | Fine. That's the design |
| A participant **crashes before voting** | Coordinator times out, aborts everyone | Fine |
| A participant **crashes after voting YES** | On restart it reads its log, sees "prepared," and **asks the coordinator** what was decided | OK, but slow |
| The coordinator **crashes before deciding** | Participants that voted YES are **stuck holding locks** until it comes back | **Bad** |
| The coordinator **crashes after deciding, before telling everyone** | Some participants committed, others are **stuck** in "prepared," locks held | **Very bad** |
| **Network partition** during phase 2 | Participants on the far side can't learn the decision. They **wait** | **Bad** |

The stuck state has a name: **in-doubt** transactions. A prepared participant **can't safely commit** (others might have aborted) and **can't safely abort** (others might have committed). It can only wait. This is why 2PC is called a **blocking** protocol.

```
Timeline of the worst case:

Coordinator:   PREPARE → (all vote YES) → writes COMMIT → sends COMMIT to Orders → CRASH
Orders DB:     prepared → COMMITTED ✓ (locks released)
Inventory DB:  prepared → ...waiting...  rows LOCKED
Payments DB:   prepared → ...waiting...  rows LOCKED

Every other transaction that touches those inventory or payment rows now waits too.
```

### Why 2PC is rarely used between microservices

| Problem | Why it hurts |
|---|---|
| **Blocking** | If the coordinator fails, participants **hold locks** until it recovers. One crash can freeze a hot row (for example a popular product's stock) |
| **Latency** | At least **two network round trips** to every participant, plus forced disk writes, on **every** transaction. Locks are held for the whole time |
| **Availability** | **Every** participant must be up and reachable for any transaction to commit. One slow service slows them all |
| **Tight coupling** | All services must speak the same protocol (XA) and share a coordinator. That breaks the "independent services" idea |
| **Poor support** | Many modern stores **don't support XA** at all: most NoSQL databases, many cloud services, and REST APIs |
| **External systems** | Stripe, a bank, or an email provider will **never** join your 2PC. You can't "prepare" a card charge |
| **Operations** | In-doubt transactions sometimes need a **human** to resolve them by hand |

**In short:** 2PC trades availability and speed for atomicity. Microservices usually want the opposite.

### Where 2PC is still used (and is fine)

| Place | Why it works there |
|---|---|
| **Inside a distributed database** (Google Spanner, CockroachDB, YugabyteDB) | The database runs 2PC **between its own shards**, and each participant is a **Raft group** (Day 10), so a "coordinator crash" is handled by electing a new leader. No human cleanup |
| **Kafka transactions** | The transaction coordinator uses a 2PC-style protocol to write to several partitions and commit consumer offsets atomically (exactly-once processing, Day 8) |
| **XA in a single application** (JTA with Atomikos or Narayana) | One Java app writing to **two resources it controls** (for example a database and IBM MQ) in a traditional enterprise setup |
| **Within one team's tightly controlled systems** | Low volume, same data centre, and the team owns every participant |

**The key point:** 2PC works well when it's **hidden inside one system** that makes the coordinator itself fault-tolerant (Spanner, CockroachDB). It works badly as glue between **independently owned services**.

### 2PC in Java, briefly

For recognition only. Most microservice designs don't do this:

```
// JTA / XA with two resources in ONE application
@Transactional   // backed by a JTA transaction manager (e.g. Atomikos, Narayana)
public void transfer(Order order) {
    ordersXaDataSource.save(order);   // XA resource 1: PostgreSQL
    jmsTemplate.convertAndSend("orders", order); // XA resource 2: IBM MQ
}   // the JTA manager runs prepare + commit across both
```

If the interviewer asks "why not XA?", the answer is the table above: blocking, latency, every participant must support it, and external services can't take part.

### What about three-phase commit (3PC)?

**3PC** adds an extra phase to avoid blocking when the coordinator crashes. But it assumes the network has **bounded delays**, which isn't true in real networks (Day 10, Concept 1). During a partition, it can even produce **inconsistent** results. It's mentioned in textbooks and almost never used. **Consensus-backed 2PC** (as in Spanner) is the real-world fix.

### 2PC vs Saga (preview of Concept 3)

|   | 2PC | Saga |
|---|---|---|
| Atomicity | **Yes**, at commit time | **Eventually**: complete, or compensated |
| Isolation | **Yes**: locks held until commit | **No**: in-between states are visible |
| Locks across services | **Yes**, for the whole transaction | **No**: each step commits locally right away |
| If the coordinator fails | Participants **block** | Steps resume or compensate later (state is saved) |
| Works with external APIs | **No** | **Yes** (refund, cancel) |
| Latency | Higher (locks plus round trips) | Each step is fast, and the whole flow is spread over time |
| Typical use | Inside one distributed database | Business flows across microservices |

### Before/after: how an answer sounds

**Before**

> "We'll use two-phase commit across the Order, Inventory and Payment services so it's all atomic."

The interviewer will ask, "What happens to the locks if the coordinator crashes after everyone has voted yes?"

**After**

> "2PC would give true atomicity: a coordinator asks every participant to prepare, which means doing the work and locking it, and only commits if all vote yes. But it's a blocking protocol: if the coordinator crashes after the prepare phase, participants are stuck in doubt, holding locks, until it recovers. Every transaction also needs every service up, adds two round trips with locks held, and the payment provider can't take part in XA anyway. So across microservices I'd use a Saga with compensating actions instead. I'd only rely on 2PC when it's hidden inside a database like Spanner or CockroachDB, where each participant is a Raft group, so the coordinator itself can't simply disappear."

### Remember this

- **2PC:** a coordinator asks everyone to **prepare** (do the work, lock, vote), then sends **commit** only if **all** voted yes.
- A **YES vote is a promise**: after it, the participant must follow the coordinator's decision.
- **Blocking:** if the coordinator dies after prepare, participants are **in doubt**, holding locks, until it returns.
- Costs: **latency, locks held across the network, every participant must be up, tight coupling, XA support needed**.
- **External systems** (payment providers) can't join 2PC.
- 2PC works well **inside** distributed databases (Spanner, CockroachDB) and **Kafka transactions**, where the coordinator is fault-tolerant.
- **3PC** isn't used in practice. Across microservices, use **Sagas**.

### Quick self-check

Your team wants to use XA two-phase commit between the Order Service's PostgreSQL database and the Inventory Service's MongoDB, coordinated by the Order Service. Give three reasons to push back, and say where 2PC would be acceptable.

*(Answer: 1) **Blocking:** if the Order Service crashes after the prepare phase, Inventory is left **in doubt**, holding locks on stock rows, so other orders for those products **wait**. 2) **Coupling and availability:** every order now needs **both** services and databases up and reachable, and the services can't evolve or deploy independently around a shared transaction. 3) **Support and latency:** MongoDB doesn't act as a standard **XA** participant, and even where XA works, every order pays extra round trips with **locks held** across the network. And the **payment provider** could never join anyway. 2PC is acceptable **inside one system** that makes it fault-tolerant, like **Spanner or CockroachDB** across their own shards, or **Kafka transactions**. Across services, use a **Saga**.)*

## Concept 3 (Part 1 of 2): The Saga Pattern, Choreography vs Orchestration

### The idea in one line

A **Saga** splits one big business transaction into a **sequence of local transactions**, one per service. Each step **commits on its own** and triggers the next. If a later step fails, the Saga runs **compensating actions** to undo the earlier steps. Steps can be coordinated by **events between services (choreography)** or by **one central orchestrator**.

### Simple example: booking a holiday

You book a holiday yourself, in three separate steps:

1. Book the **flight**. (Done, confirmed by the airline.)
2. Book the **hotel**. (Done, confirmed by the hotel.)
3. Book the **car hire**. **Sold out.**

There's no "undo the whole holiday" button. Instead, you **cancel the hotel** and **cancel the flight** yourself, maybe paying a small fee. In the end, either the **whole holiday is booked** or **everything is cancelled**, but for a while, you had a flight and a hotel with no car.

That's a Saga:

- Each booking is a **local transaction** that's fully done the moment it happens.
- The cancellations are **compensating actions**.
- The in-between state ("flight and hotel, but no car") is **real and visible** for a while.

### Saga vs one transaction

```
One ACID transaction (impossible across services):

  BEGIN → create order → reserve stock → charge card → COMMIT   (or ROLLBACK all)

Saga (a chain of local transactions):

  T1: Order Service     create order (PENDING)       commit ✓
  T2: Inventory Service reserve stock                commit ✓
  T3: Payment Service   charge card                  commit ✗  (card declined)

  Compensate in reverse order:
  C2: Inventory Service release stock                commit ✓
  C1: Order Service     mark order CANCELLED         commit ✓
```

Each **Tn** has a matching **Cn** that semantically undoes it. Part 2 covers how to write them.

### Two ways to coordinate a Saga

|   | Choreography | Orchestration |
|---|---|---|
| Who decides the next step | **Each service**, by reacting to events from others | **One orchestrator** that tells each service what to do |
| Communication | Services **publish events** ("OrderCreated", "StockReserved") | The orchestrator sends **commands** ("ReserveStock") and waits for **replies** |
| Where the flow lives | **Spread across** all the services | **In one place**: the orchestrator's code or workflow definition |
| Analogy | A **dance troupe** where everyone knows their cue | An **orchestra** with a **conductor** |

#### Choreography: services react to each other's events

```
[Order Service]       publishes  OrderCreated
        │
        ▼
[Inventory Service]   hears OrderCreated → reserves stock → publishes StockReserved
        │                                    (or StockUnavailable)
        ▼
[Payment Service]     hears StockReserved → charges card → publishes PaymentCompleted
        │                                    (or PaymentFailed)
        ▼
[Order Service]       hears PaymentCompleted → marks order CONFIRMED

Failure path:
[Payment Service]     publishes PaymentFailed
[Inventory Service]   hears PaymentFailed → releases stock → publishes StockReleased
[Order Service]       hears PaymentFailed → marks order CANCELLED
```

There's **no central controller**. Each service only knows: "when I see event X, I do Y and publish Z."

In Java, a choreographed step is just a Kafka listener plus the outbox from Day 9:

```
@KafkaListener(topics = "order-events")
@Transactional
public void on(OrderCreated event) {
    if (processedEvents.exists(event.eventId())) return;     // idempotent (Concept 4)
    boolean ok = stock.tryReserve(event.sku(), event.qty(), event.orderId());
    outbox.save(ok ? new StockReserved(event.orderId())
                   : new StockUnavailable(event.orderId())); // same local transaction
    processedEvents.save(event.eventId());
}
```

#### Orchestration: one coordinator drives the steps

```
                      ┌──────────────────────────────┐
                      │   Checkout Orchestrator      │
                      │   (saga state saved in DB)   │
                      └──────────────────────────────┘
                        │          │            │
           1. ReserveStock    2. ChargePayment   3. ConfirmOrder
                        ▼          ▼            ▼
              [Inventory]     [Payment]      [Order]
                 replies         replies        replies

If step 2 replies "failed":
  orchestrator sends  ReleaseStock → Inventory,  CancelOrder → Order
```

The orchestrator is a **state machine**. It stores **which step each Saga is on**, so if it crashes, it reloads the state and **carries on** from where it was.

```
Saga state (one row per checkout):

saga_id  | order_id | step              | status
---------+----------+-------------------+-------------
s-901    | o-1001   | CHARGING_PAYMENT  | IN_PROGRESS
s-902    | o-1002   | RELEASING_STOCK   | COMPENSATING
s-903    | o-1003   | DONE              | COMPLETED
```

In Java, a hand-written orchestrator step looks like this, though real systems usually use a framework (below):

```
public void onStockReserved(String sagaId) {
    Saga saga = sagaRepo.load(sagaId);
    saga.moveTo(Step.CHARGING_PAYMENT);
    sagaRepo.save(saga);                                  // save state first
    commands.send(new ChargePayment(saga.orderId(), saga.amount(), sagaId));
}

public void onPaymentFailed(String sagaId) {
    Saga saga = sagaRepo.load(sagaId);
    saga.moveTo(Step.RELEASING_STOCK, Status.COMPENSATING);
    sagaRepo.save(saga);
    commands.send(new ReleaseStock(saga.orderId(), sagaId));
}
```

### Comparing the two

|   | Choreography | Orchestration |
|---|---|---|
| Coupling | **Loose**: services only know about events | The orchestrator knows **every** participant |
| Seeing the whole flow | **Hard**: you have to read several services' code | **Easy**: one file, one diagram, one state table |
| Adding a step | Change **several** services' listeners | Change **the orchestrator** |
| Debugging "where is order 1001 stuck?" | Trace events across services and logs | **Look up the Saga row** |
| Risk | **Cyclic dependencies** and "event spaghetti" as flows grow | The orchestrator can become a **"god service"** holding business logic that belongs in the services |
| Single point of failure | None | The orchestrator, made safe by **saving state** and running several instances |
| Best for | **Short** flows (2 to 4 steps), few teams | **Long or complex** flows, many steps, branches, timeouts |

**A rule of thumb for interviews:** "For a simple two- or three-step flow I'd use choreography. Once there are more steps, branches, timeouts, or the business wants to see the status of each order, I'd use an orchestrator, because the flow is explicit and easy to monitor."

### Tools for orchestration

| Tool | What it is |
|---|---|
| **Temporal** (and **Cadence**) | A workflow engine: you write the Saga as **normal Java code**, and it saves progress after every step, retries, and resumes after crashes |
| **Camunda / Zeebe** | BPMN-based workflow engine, popular in Java enterprises. Flows can be drawn as diagrams |
| **AWS Step Functions** | Managed state machines defined in JSON. Built-in retries and error handling |
| **Axon Framework** | Java framework with Saga support alongside event sourcing (Day 9) |
| **Eventuate Tram Sagas** | A Java library for orchestrated Sagas over messaging with an outbox |
| **Hand-written state machine** | A Saga table plus Kafka commands and replies. Fine for one or two flows |

A Temporal workflow reads like ordinary code, which is why it's popular:

```
public class CheckoutWorkflowImpl implements CheckoutWorkflow {
    public void checkout(Order order) {
        Saga saga = new Saga(new Saga.Options.Builder().build());
        try {
            inventory.reserve(order);                      // step 1
            saga.addCompensation(() -> inventory.release(order));
            payment.charge(order);                         // step 2
            saga.addCompensation(() -> payment.refund(order));
            orders.confirm(order);                         // step 3
        } catch (ActivityFailure e) {
            saga.compensate();                             // runs in reverse order
            orders.cancel(order);
        }
    }
}
```

### What every Saga needs, whichever style

| Need | Why |
|---|---|
| **Reliable messaging** (the outbox, Day 9) | Each step must commit its data **and** send its event or reply together, or the Saga stalls |
| **Idempotent steps** (Concept 4) | Messages are delivered **at least once**, so every step and compensation will sometimes run twice |
| **Explicit states** on the business entity | `PENDING → CONFIRMED` or `PENDING → CANCELLED`, so everyone can see where it is |
| **Timeouts** | If a reply never comes, the Saga must decide: retry, or compensate |
| **Monitoring** | Alert on Sagas stuck in one step for too long |
| **Correlation ID** | A saga ID or order ID on every message, so replies are matched to the right Saga |

### Before/after: how an answer sounds

**Before**

> "We'll use the Saga pattern."

The interviewer will ask, "Choreography or orchestration, and how does it recover if something crashes halfway through?"

**After**

> "Checkout touches Order, Inventory and Payment, so I'd model it as a Saga: each service commits its own local step, and failures are undone with compensating actions. Because checkout has several steps, a timeout on payment, and the business wants to see each order's status, I'd use orchestration: a checkout orchestrator, for example on Temporal, sends commands and saves the Saga's state after every step, so after a crash it resumes from the last saved step. Each service publishes replies through an outbox, every handler is idempotent on the saga ID, and the order moves through explicit PENDING, CONFIRMED and CANCELLED states. For a simpler two-step flow, like sending a welcome email after sign-up, I'd just use choreography with events."

### Remember this

- A **Saga** = a sequence of **local transactions**, each committing on its own, with **compensating actions** to undo earlier steps on failure.
- **Choreography:** services react to each other's **events**. No central controller. Loosely coupled, but the flow is **hard to see** as it grows.
- **Orchestration:** one **orchestrator** sends commands and stores **Saga state**. Easy to follow and monitor, but don't let it hold all the business logic.
- Short, simple flows suit **choreography**. Long flows with branches and timeouts suit **orchestration**.
- Tools: **Temporal, Camunda, AWS Step Functions, Axon, Eventuate**.
- Every Saga needs an **outbox, idempotent steps, explicit states, timeouts, monitoring, and correlation IDs**.

### Quick self-check

A company built a six-step order flow with choreography: Order, Fraud, Inventory, Payment, Shipping and Notification services all react to each other's events. Support can't answer "why is order 1001 stuck?" without checking six services' logs. What would you change, and what new risk do you need to watch for?

*(Answer: Move the flow to **orchestration**: a single order orchestrator (for example on **Temporal** or Camunda) sends commands to each service and stores the **Saga state** for every order, so "where is order 1001?" becomes a **single lookup**, timeouts are handled in one place, and the whole flow is visible in one definition. The new risk is the orchestrator becoming a **"god service"**: keep business rules (fraud scoring, stock rules, pricing) **inside the services**, and let the orchestrator only decide **which step comes next**. Also run several orchestrator instances with **saved state**, so it isn't a single point of failure.)*

## Concept 3 (Part 2 of 2): Compensating Actions and the Booking Saga

### The idea in one line

A **compensating action** is a **new** local transaction that **semantically undoes** an earlier step (refund a charge, release a reservation, cancel an order). It's not a database rollback: the original step **really happened**, and the compensation records that it has been **reversed**.

### Simple example: a shop refund

You buy a jacket, then return it. The shop doesn't **delete** the sale from its records as if it never happened. It records a **new transaction**: a **refund** of the same amount.

- The sale **still exists** in the books.
- The refund **cancels out its effect**.
- The refund might **not be identical**: the money could take 5 days to reach you, or there could be a restocking fee.

Compensations work the same way: they're **forward-moving corrections**, not time travel.

### Rollback vs compensation

|   | Database rollback | Compensating action |
|---|---|---|
| When | **Before** commit | **After** the step has committed |
| Effect | As if it **never happened** | A **new** change that reverses the effect. History shows both |
| Visible to others? | No: nobody saw the change | **Yes**: others may have seen, or acted on, the earlier state |
| Who writes it | The database, automatically | **You**, as business logic |
| Can it fail? | Not really | **Yes**, so it must be **retried** until it succeeds |

### Rules for good compensations

| Rule | Why |
|---|---|
| **Every step that changes something has a compensation** (except the last, or steps that can't fail afterwards) | Otherwise a later failure leaves that step's effect stranded |
| **Compensations must be idempotent** | They'll be retried, and messages are delivered at least once (Concept 4) |
| **Compensations must eventually succeed** | They can't "give up." Retry with backoff. If they still fail, alert a human |
| **Run them in reverse order** | Undo the most recent step first, like unwinding a stack |
| **They must handle "the step never happened"** | A timeout might mean the original step never ran. Releasing a reservation that doesn't exist should just **succeed and do nothing** |
| **Some actions can't be undone** | An email sent, a parcel shipped. You can only **send a correction** or **intercept**. So put them **last** |

### Ordering the steps: put irreversible work last

Sagas are easiest when the steps are ordered by **how hard they are to undo**:

| Kind of step | Examples | Where it goes |
|---|---|---|
| **Compensatable** | Create a pending order, reserve stock, authorise (hold) a payment | **Early** |
| **Pivot** (the point of no return) | **Capture** the payment, confirm the booking with an airline | **Middle**: once it succeeds, the Saga **must** complete |
| **Retriable** (can't fail for business reasons, only temporarily) | Mark order confirmed, send the confirmation email, start shipping | **After the pivot**: just retry until they succeed |

**The pivot step** is the key idea: **before** it, failures are handled by **compensating backwards**; **after** it, failures are handled by **retrying forwards**.

### Practice: the booking Saga across Order, Payment and Inventory

**Scenario:** a customer books a concert seat (or buys a product). Three services are involved.

#### The happy path (orchestrated)

| Step | Service | Local transaction | Result state |
|---|---|---|---|
| **T1** | Order | Create the order with status **PENDING** | Order PENDING |
| **T2** | Inventory | **Reserve** the seat/stock for this order, with an expiry (for example 15 minutes) | Stock RESERVED |
| **T3** | Payment | **Authorise** the card: the money is **held**, not taken | Payment AUTHORISED |
| **T4** | Inventory | **Commit** the reservation: the seat is now **sold** | Stock SOLD |
| **T5** (pivot) | Payment | **Capture** the authorised payment: the money is **taken** | Payment CAPTURED |
| **T6** | Order | Mark the order **CONFIRMED**, send the ticket and email | Order CONFIRMED |

#### The compensation for each step

| Step | What it did | Compensation | Notes |
|---|---|---|---|
| **T1** Create order | Order row, PENDING | **C1: Mark order CANCELLED** (with a reason) | Never delete it. Keep the history for support and analytics |
| **T2** Reserve stock | Seat held for this order | **C2: Release the reservation** | Idempotent: if no reservation exists (it expired, or T2 never ran), succeed and do nothing |
| **T3** Authorise payment | Money held on the card | **C3: Void the authorisation** | Customers see the hold disappear. No refund fees. Holds also expire on their own after a few days |
| **T4** Commit reservation | Seat marked sold | **C4: Return the seat to stock** | Only needed if T5 fails |
| **T5** Capture payment (pivot) | Money taken | **None in this Saga.** After a successful capture, the Saga **must complete forwards** | If the business later cancels, that's a **new** flow: a **refund** |
| **T6** Confirm and notify | Order confirmed, email sent | **None**: retry until it succeeds | Emails can't be unsent. That's why this step is last |

#### What happens on each failure

```
Failure at T2 (no stock):       C1                  → order CANCELLED ("sold out")
Failure at T3 (card declined):  C2 → C1             → stock released, order CANCELLED
Failure at T4 (reservation expired before commit):
                                C3 → C2 → C1        → hold voided, order CANCELLED
Failure at T5 (capture error):  retry T5 first (it's idempotent, Concept 4);
                                if it truly can't succeed: C4 → C3 → C1
Failure at T6 (email service down): retry forwards. The order is already paid.
```

#### Why authorise first, then capture?

This is the trick that makes payment **compensatable**:

| Option | If a later step fails |
|---|---|
| **Charge (capture) straight away** | You have to **refund**: it takes days, the customer sees a charge **and** a refund, and some providers keep the fees |
| **Authorise, then capture at the end** | You just **void** the hold. Clean, instant, no fees, and the customer sees nothing on their statement |

Most card providers (Stripe, Adyen, Braintree) support this: `capture_method = manual` in Stripe, then `capture` or `cancel` later.

#### The reservation expiry: a safety net

Give the stock reservation (T2) an **expiry** (for example 15 minutes). If the whole Saga **crashes** and nobody ever runs C2, the seat **frees itself**. Day 10's lesson again: **design for the case where the cleanup never runs**.

### Isolation problems, and how to soften them

Sagas have **no isolation**: other requests can see in-between states. Common problems and fixes:

| Problem | Example | Countermeasure |
|---|---|---|
| **Dirty reads** | A report counts a PENDING order as revenue, then it's cancelled | Use **status fields**: only count CONFIRMED orders |
| **Lost updates** | Two Sagas change the same stock row in different orders | **Semantic locks**: a status such as `RESERVED_BY=order-1001` that other Sagas respect |
| **Acting on data that's about to be undone** | Loyalty points are given for an order that is then cancelled | **Put dependent work after the pivot**, or listen for the cancellation and reverse it |
| **Overselling** | Two buyers both see "1 seat left" | **Reserve first** (an atomic decrement with a check, for example `UPDATE stock SET qty = qty - 1 WHERE sku = ? AND qty >= 1`) |

### Choreographed version, in short

The same Saga with events instead of an orchestrator:

```
OrderCreated        → Inventory reserves     → StockReserved   (or StockUnavailable)
StockReserved       → Payment authorises     → PaymentAuthorised (or PaymentDeclined)
PaymentAuthorised   → Inventory commits      → StockCommitted
StockCommitted      → Payment captures       → PaymentCaptured
PaymentCaptured     → Order confirms         → OrderConfirmed  → Notification sends email

PaymentDeclined     → Inventory releases, Order cancels
StockUnavailable    → Order cancels
```

With six steps and several failure paths, this is already getting hard to follow, which is why the orchestrated version is usually the better interview answer here.

### Before/after: how an answer sounds

**Before**

> "If the payment fails, we roll back the order and the inventory."

The interviewer will ask, "They're already committed in other databases. How exactly do you roll them back?"

**After**

> "Each step has a compensating action, written as business logic. The order starts as PENDING; inventory reserves the seat with a 15-minute expiry; payment only authorises the card. If authorisation is declined, the orchestrator releases the reservation and marks the order CANCELLED, in reverse order. Then inventory commits the seat, and capturing the payment is the pivot: before it, failures compensate backwards, and after it, the remaining steps, confirming the order and sending the email, just retry forwards. Every compensation is idempotent and treats 'nothing to undo' as success, and the reservation expiry means a seat frees itself even if the Saga crashes and no compensation ever runs."

### Remember this

- A **compensation** is a **new** transaction that reverses an earlier step's effect. It is **not** a rollback, and history keeps both.
- Compensations must be **idempotent**, **retried until they succeed**, run in **reverse order**, and treat **"nothing to undo"** as success.
- Order steps by reversibility: **compensatable → pivot → retriable**. Before the pivot, compensate backwards. After it, retry forwards.
- Put **irreversible** actions (emails, shipping) **last**.
- **Authorise, then capture** makes payment easy to undo (void instead of refund).
- **Reservations with expiry** clean themselves up if the Saga crashes.
- No isolation: soften it with **status fields, semantic locks, and reserving first**.

### Quick self-check

In a booking Saga, the Payment Service **captures** the money immediately (no authorise step), and the confirmation email is sent **before** Inventory commits the seat. Inventory then fails because the seat was sold to someone else. What goes wrong, and how would you reorder the Saga?

*(Answer: The customer has been **charged** and **told they have a seat**, but there is no seat. Undoing it needs a **refund** (slow, visible on their statement, possible fees) and a **"sorry, cancelled" email**, which is a bad experience. Reorder: **create the order PENDING → reserve the seat (with expiry) → authorise the payment → commit the seat → capture the payment (pivot) → confirm and send the email**. Now a seat failure only needs a **void** of the hold and an order cancellation, and the email is sent only after the point of no return.)*

## Concept 3 recap

- A **Saga** replaces one distributed transaction with **local transactions plus compensations**.
- **Choreography** (events) suits short flows. **Orchestration** (a stateful coordinator, for example Temporal) suits longer flows and makes them visible.
- Compensations are **business logic**: idempotent, retried, reverse order, and "nothing to undo" is success.
- Design steps as **compensatable → pivot → retriable**, with **authorise-then-capture** and **expiring reservations**.
- Sagas give up **isolation**. Use **status fields** and **semantic locks** to handle in-between states.

## Concept 4: Idempotency Keys and Deduplication Tables

### The idea in one line

An operation is **idempotent** if doing it **twice has the same effect as doing it once**. Since networks and message brokers **will** deliver some requests more than once, every step that changes something should carry a **unique key**, and the service should **remember keys it has already processed** so a repeat **returns the earlier result instead of doing the work again**.

### Simple example: the lift button

Press the lift call button once, and the lift comes. Press it **five more times** because you're impatient, and **still only one lift comes**. The button is **idempotent**: extra presses change nothing.

Now imagine a **vending machine** that charges you **every time** you press "pay" because the screen was slow to respond. Press three times, get charged three times. That's **not** idempotent, and it's exactly what happens to a payment API that isn't designed carefully.

### Why duplicates are guaranteed

| Source of duplicates | How it happens |
|---|---|
| **Client retries after a timeout** | The request **worked**, but the response was lost. The client can't tell, so it **tries again** (Day 10, Concept 1) |
| **User double-clicks** | Two "Pay" requests leave the browser a few milliseconds apart |
| **At-least-once messaging** | Kafka, SQS and RabbitMQ redeliver a message if the consumer crashes **after** doing the work but **before** acknowledging it (Day 8) |
| **Outbox relays** | The relay publishes an event, crashes before marking it sent, and publishes it **again** after restart (Day 9) |
| **Saga retries** | An orchestrator re-sends a command after a timeout (Concept 3) |
| **Load balancer or gateway retries** | Some proxies retry automatically on a failed connection |

**"Exactly once" delivery doesn't exist across a network.** What you build is **at-least-once delivery + idempotent processing = effectively exactly-once**.

### Naturally idempotent vs not

| Operation | Idempotent? | Why |
|---|---|---|
| `GET /orders/1001` | **Yes** | Reading changes nothing |
| `PUT /users/42/email = "a@b.com"` | **Yes** | Setting a value to the same thing twice gives the same result |
| `DELETE /cart/items/7` | **Yes** (effect-wise) | The second delete finds nothing to delete. The item is still gone |
| `UPDATE stock SET qty = 5` | **Yes** | An absolute value |
| `UPDATE stock SET qty = qty - 1` | **No** | Each repeat takes **another** one |
| `POST /payments` (charge £50) | **No** | Each repeat charges **another** £50 |
| `INSERT INTO orders ...` with a generated ID | **No** | Each repeat creates **another** order |
| Send an email | **No** | Each repeat sends **another** email |

The dangerous ones are **"add, subtract, create, send."** Those are the ones that need an **idempotency key**.

### Idempotency keys for APIs

The **client** generates a unique key (usually a UUID) **once per logical operation**, and sends it with **every attempt** of that operation:

```
POST /payments
Idempotency-Key: 7f3c9a2e-5b1d-4e8a-9c6f-2d4b8e1a0f37
Content-Type: application/json

{ "orderId": "o-1001", "amount": 5000, "currency": "GBP" }
```

The **server** checks the key before doing any work:

```
Request arrives with key K
   │
   ├─ K never seen         → record K as IN_PROGRESS, do the work,
   │                          save the result against K, return it
   │
   ├─ K seen, COMPLETED     → return the SAVED result. Do nothing else.
   │
   ├─ K seen, IN_PROGRESS   → return 409 Conflict ("still processing, try later")
   │
   └─ K seen, but the body is DIFFERENT → return 422 (key reused for another request)
```

This is how **Stripe**, **Adyen**, **PayPal** and most payment APIs work. Stripe keeps keys for **24 hours**.

#### Rules for the key

| Rule | Why |
|---|---|
| **Generated by the client**, once per **user intent** | The server can't tell a retry from a genuinely new request. Only the caller knows |
| **Reused on every retry** of the same operation | A new key per retry defeats the purpose |
| **New key for a genuinely new operation** | Two real purchases of the same item must not be merged into one |
| **Tied to the request body** (store a hash) | Stops a bug where the same key is accidentally sent with different data |
| **Stored long enough** to cover all retries | Hours to days, depending on the retry window |
| **Scoped per client or account** | Two customers' keys must never collide |

**A good choice for the key:** derive it from something stable in the business, such as the **order ID** plus the action (`o-1001:capture`). Then even a client that crashes and restarts sends the **same** key.

### The idempotency table

```
CREATE TABLE idempotency_keys (
    idem_key        VARCHAR(100) PRIMARY KEY,   -- unique: the core of the whole idea
    request_hash    CHAR(64)     NOT NULL,      -- SHA-256 of the request body
    status          VARCHAR(20)  NOT NULL,      -- IN_PROGRESS / COMPLETED
    response_code   INT,
    response_body   TEXT,
    created_at      TIMESTAMP    NOT NULL,
    expires_at      TIMESTAMP    NOT NULL
);
```

The **primary key** makes the database itself refuse a second insert with the same key, so **two concurrent duplicates can't both get through**, even on different app servers.

#### In Java (Spring)

```
@Transactional
public PaymentResult pay(String idemKey, PaymentRequest req) {
    String hash = sha256(req);
    Optional<IdemRecord> existing = idemRepo.findById(idemKey);
    if (existing.isPresent()) {
        IdemRecord r = existing.get();
        if (!r.requestHash().equals(hash)) throw new KeyReusedException(idemKey);
        if (r.isCompleted()) return r.savedResult();      // replay, no new work
        throw new StillProcessingException(idemKey);      // → 409
    }
    idemRepo.insert(IdemRecord.inProgress(idemKey, hash)); // PK blocks a racing duplicate
    PaymentResult result = ledger.recordPayment(req);      // the real work, same DB
    idemRepo.markCompleted(idemKey, result);
    return result;
}
```

The key line is that the **key, the work, and the saved result commit in the same local transaction**. Either all three are saved or none are, so a crash halfway can't leave "work done, key not recorded."

**When the real work is a call to another system** (like a card provider), you can't put it in the same transaction. Then: save the key as IN_PROGRESS, call the provider **with an idempotency key of its own** (Concept 5), and save the result afterwards. If you crash in between, a retry finds IN_PROGRESS and **asks the provider** what happened.

### Deduplication tables for message consumers

The same idea for Kafka or SQS consumers. Every event carries a unique **event ID** (Day 9), and the consumer records which IDs it has handled:

```
CREATE TABLE processed_events (
    consumer_name  VARCHAR(50),
    event_id       VARCHAR(64),
    processed_at   TIMESTAMP,
    PRIMARY KEY (consumer_name, event_id)
);
```

```
@KafkaListener(topics = "payment-events")
@Transactional
public void on(PaymentCaptured event) {
    int inserted = jdbc.update(
        "INSERT INTO processed_events VALUES (?, ?, now()) ON CONFLICT DO NOTHING",
        "order-service", event.eventId());
    if (inserted == 0) return;                // already handled: skip
    orders.markPaid(event.orderId());         // the real work, same transaction
}
```

| Step | Why it's safe |
|---|---|
| Insert the event ID first | If it's a duplicate, the insert does nothing, and we skip the work |
| Do the work **in the same transaction** | If the work fails, the event ID insert is rolled back too, so the retry **will** do the work |
| Commit, **then** acknowledge to Kafka | If we crash before acknowledging, Kafka redelivers, and the dedup row stops a second run |

### Other ways to make an operation idempotent

You don't always need a separate table:

| Technique | Example |
|---|---|
| **Natural unique key** | `orders` has a unique constraint on `(customer_id, cart_id)`, so a second insert fails cleanly |
| **Absolute values instead of increments** | `SET status = 'PAID'` rather than "toggle status." Setting it twice is harmless |
| **Conditional updates (state checks)** | `UPDATE orders SET status = 'PAID' WHERE id = ? AND status = 'PENDING'`. The second run updates 0 rows |
| **Version numbers** | `UPDATE ... WHERE id = ? AND version = 7`. A repeat with an old version does nothing (optimistic locking) |
| **Upserts** | `INSERT ... ON CONFLICT (id) DO UPDATE`. A repeat writes the same values |
| **Store the event's position** | A consumer saves the last applied Kafka offset alongside its data, and skips anything at or below it |

**Conditional updates on a state machine** are especially neat: a compensation like "release reservation for order o-1001" becomes `UPDATE reservations SET status = 'RELEASED' WHERE order_id = ? AND status = 'RESERVED'`. Running it twice, or when nothing was reserved, is harmless.

### Practical details

| Topic | Advice |
|---|---|
| **Where to store keys** | The **same database** as the work, so they commit together. Redis is fine for **short-lived** dedup of cheap work, but it can lose keys on failover |
| **How long to keep them** | Longer than the **longest retry window** (including consumer lag). Then delete old rows with a scheduled job, or TTL |
| **Key size and indexing** | A primary key on the key column. Partition or archive old rows if the table is huge |
| **Which response to replay** | Replay the **same** status and body, including errors from the business (for example "card declined"). Don't cache **temporary** errors like a 503: let those be retried |
| **Scope** | Prefix keys with the client or account ID to avoid collisions |

### Before/after: how an answer sounds

**Before**

> "We'll make the payment endpoint idempotent."

The interviewer will ask, "How, exactly? What happens if two identical requests arrive at the same moment on two servers?"

**After**

> "The client generates an idempotency key per checkout attempt, for example derived from the order ID, and sends it on every retry. The payment service has an idempotency table with the key as the primary key, plus a hash of the request and the saved response. It inserts the key as IN_PROGRESS inside the same transaction as the ledger write, so two concurrent duplicates race on the primary key and only one wins; the other gets a 409 and retries later. When the first one finishes, the result is saved against the key, and any repeat just gets the saved response with no second charge. For Kafka consumers I'd do the same with a processed-events table keyed by event ID, written in the same transaction as the work, and acknowledge only after commit."

### Remember this

- **Idempotent** = doing it twice has the **same effect** as once.
- Duplicates are **guaranteed**: client retries, double-clicks, at-least-once messaging, relays, Saga retries.
- **At-least-once delivery + idempotent processing = effectively exactly-once.**
- **"Add, subtract, create, send"** need protection. **"Set, read, delete"** usually don't.
- **Idempotency key:** made by the **client**, once per user intent, sent on **every retry**. The server stores **key, request hash, status, and response**.
- Save the key **in the same transaction** as the work, with a **unique constraint**, so concurrent duplicates can't both win.
- Consumers use a **processed-events table** keyed by event ID, in the same transaction, and acknowledge **after** commit.
- Alternatives: **natural unique keys, absolute values, conditional updates, version numbers, upserts**.

### Quick self-check

A Kafka consumer handles `PaymentCaptured` events by adding loyalty points: `UPDATE accounts SET points = points + 50 WHERE id = ?`, then acknowledging. After a consumer restart, some customers got their points twice. Why, and how do you fix it?

*(Answer: The consumer **did the update and committed**, then crashed (or was rebalanced) **before acknowledging** the offset, so Kafka **redelivered** the event, and `points = points + 50` is **not idempotent**, so it ran again. Fix: add a **processed-events table** with a unique key on `(consumer, event_id)`, and in **one local transaction**, insert the event ID (`ON CONFLICT DO NOTHING`) and only add the points if the insert succeeded. Acknowledge **after** commit. Alternatively, record points as **rows in a ledger** with a unique key on the event ID (`INSERT ... points_awarded(event_id, account_id, 50)`), and compute the balance from the ledger, which is idempotent by design.)*

## Concept 5: Retries with Backoff, and Why Retries Without Idempotency Are Dangerous

### The idea in one line

Many failures are **temporary** (a blip, a restart, a busy server), so **retrying** often succeeds. But a retry is only safe if the operation is **idempotent** (Concept 4), and retries must be **spaced out with exponential backoff and jitter**, **limited**, and used only for errors that are **worth retrying**, or they turn a small problem into duplicates and outages.

### Simple example: calling a busy restaurant

You ring a restaurant to book a table. It's engaged.

- **Bad retry:** you redial **instantly, 50 times in a row**. So does everyone else who wants a table. The line stays jammed for everyone.
- **Good retry:** you wait **1 minute**, then **2**, then **4**. Everyone else waits slightly different amounts, so calls spread out, and the line clears.
- **Dangerous retry:** the line **cuts off** just after you said "table for four at 8." You ring again and book **again**. Now you have **two** tables, because you never asked "do you already have my booking?"

That last case is **retrying without idempotency**. The fix is to give a **booking reference** each time ("this is booking Smith-0814"), so the restaurant can say "already got it."

### Which errors to retry

| Error | Retry? | Why |
|---|---|---|
| **Connection refused, connection reset** | **Yes** | Usually a restart or a brief blip. The request likely never arrived |
| **Timeout** | **Only if idempotent** | The request **may have worked**. A blind retry may do it twice |
| **HTTP 503 Service Unavailable, 502, 504** | **Yes** (if idempotent) | Server overloaded or restarting |
| **HTTP 429 Too Many Requests** | **Yes, after the** **`Retry-After`** **time** | You're being rate-limited. Retrying sooner makes it worse |
| **HTTP 500** | **Carefully** | Could be a bug (won't fix itself) or temporary. Retry a few times at most |
| **HTTP 400, 401, 403, 404, 422** | **No** | The request is wrong. It will fail the same way every time |
| **Business rejection** (card declined, out of stock) | **No** | That's an answer, not a failure |

### Exponential backoff with jitter

```
Fixed retries (bad):        retry at  0.1s, 0.2s, 0.3s, 0.4s ...   (hammering)

Exponential backoff:        wait      0.1s, 0.2s, 0.4s, 0.8s, 1.6s ... up to a cap

With jitter (best):         wait      random(0, 0.1), random(0, 0.2), random(0, 0.4) ...
```

| Part | What it does | Why |
|---|---|---|
| **Exponential** | Each wait is **double** the previous one | Gives the struggling service **more and more time** to recover |
| **Cap** | Never wait longer than, say, 10 to 30 seconds | Keeps users from waiting forever |
| **Jitter** (randomness) | Each client waits a **random** part of the wait time | Stops thousands of clients retrying **at the same instant** (the **thundering herd**) |
| **Max attempts** | Stop after, say, 3 to 5 attempts | Then fail, or move the work to a dead letter queue (Day 8) |

Without jitter, every client that failed at 12:00:00.000 retries together at 12:00:00.100, then 12:00:00.300, and so on: **synchronised waves** that knock the service down again each time it gets up.

### Why retries can make things worse

| Danger | What happens |
|---|---|
| **Duplicates** | A retried non-idempotent call **charges twice**, ships twice, creates two orders |
| **Retry storms** | A service slows down → callers time out → callers retry → **more** load → it slows down more |
| **Retry amplification** across layers | Gateway retries 3×, Service A retries 3×, Service B retries 3× → one user click becomes **27 calls** to the bottom service |
| **Retrying too long** | The user gave up 10 seconds ago, but the system is still retrying, wasting capacity |

**Fixes:** retry at **one layer only** (usually the one closest to the failing call), use a **retry budget** (for example "retries may add at most 10% extra traffic"), and add a **circuit breaker** (Day 13) that stops calling a service that's clearly down.

### Retries in Java

With **Resilience4j**:

```
RetryConfig config = RetryConfig.custom()
    .maxAttempts(4)
    .intervalFunction(IntervalFunction.ofExponentialRandomBackoff(
        Duration.ofMillis(200), 2.0, 0.5))          // 200ms, ×2 each time, ±50% jitter
    .retryExceptions(ConnectException.class, ServiceUnavailableException.class)
    .ignoreExceptions(CardDeclinedException.class, BadRequestException.class)
    .build();

Retry retry = Retry.of("paymentProvider", config);
PaymentResult result = Retry.decorateSupplier(retry, () -> provider.capture(req)).get();
```

Spring Retry offers the same with `@Retryable(maxAttempts = 4, backoff = @Backoff(delay = 200, multiplier = 2, random = true))`.

**The important part isn't the library. It's the list of which exceptions are retried, and that the call is idempotent.**

### Practice: the payment succeeds, but the response is lost

```
Order Service ──── POST /charge (£50) ────→ Payment Provider
                                             charges the card ✓
Order Service ←──── response LOST ───────── (network drop, or our timeout fired)

Order Service sees: TIMEOUT.
Did the customer get charged? It CAN'T tell.
```

| What you could do | Result |
|---|---|
| **Assume it failed, retry blindly** | Customer charged **twice** |
| **Assume it failed, cancel the order** | Customer **charged with no order** |
| **Assume it worked** | If it hadn't, you ship **without being paid** |
| **Retry with the same idempotency key** | The provider recognises the key and returns the **original result**. Charged **exactly once** ✓ |
| **Look up the status by our own reference** | Ask the provider "what happened to payment for order o-1001?" ✓ |

The safe answer uses **both** of the last two.

### Designing a safe retry for a payment call (today's "done when")

#### Step 1: record the intent before calling out

```
payments table (Payment Service's own DB)

payment_id | order_id | idem_key        | amount | status
-----------+----------+-----------------+--------+-----------
p-77       | o-1001   | o-1001:capture  | 5000   | PENDING
```

Write a **PENDING** payment row with a **stable idempotency key** **before** calling the provider. Now there's a record that a charge **might** be happening, even if we crash.

#### Step 2: call the provider with that idempotency key

```
public PaymentResult capture(Payment p) {
    RequestOptions opts = RequestOptions.builder()
        .setIdempotencyKey(p.idemKey())   // "o-1001:capture", same every retry
        .build();
    PaymentIntent intent = PaymentIntent.retrieve(p.providerIntentId());
    return toResult(intent.capture(PaymentIntentCaptureParams.builder().build(), opts));
}
```

(This uses Stripe's Java SDK. Adyen, Braintree and PayPal have the same idea.)

#### Step 3: retry only safe errors, with backoff, jitter and a limit

| Outcome | Action |
|---|---|
| **Success** | Mark the payment **CAPTURED**, publish `PaymentCaptured` via the outbox |
| **Card declined / business error** | Mark **FAILED**. **Don't retry.** The Saga compensates |
| **Timeout, connection error, 5xx, 429** | Retry with **the same key**, exponential backoff and jitter, up to N attempts |
| **Still unknown after N attempts** | Leave it as **PENDING_UNKNOWN**. Don't cancel, don't retry blindly |

#### Step 4: reconcile anything still unknown

A background job (or the Saga's timeout handler) checks **every payment stuck in PENDING or UNKNOWN** for more than, say, 2 minutes:

```
for each stuck payment:
    ask the provider:  "status of the payment with metadata order_id = o-1001?"
       → succeeded   : mark CAPTURED, continue the Saga forwards
       → failed      : mark FAILED, compensate
       → not found   : the request never arrived; retry with the SAME key
```

Plus the provider's **webhooks** ("payment_intent.succeeded") give the same answer **asynchronously**. Handle them **idempotently** (Concept 4), because they're delivered at least once too.

And a **daily reconciliation** compares your payments table with the provider's settlement report, to catch anything that slipped through.

#### The whole design, in one picture

```
1. Payments DB:  insert payment (PENDING, idem_key = o-1001:capture)    ← intent recorded
2. Call provider with Idempotency-Key: o-1001:capture
       ├─ OK         → CAPTURED → outbox: PaymentCaptured
       ├─ declined   → FAILED   → outbox: PaymentFailed  (Saga compensates)
       └─ timeout/5xx → retry SAME key, backoff + jitter, max 4 attempts
                         └─ still unknown → PENDING_UNKNOWN
3. Reconciler + webhooks: ask the provider for the real status, finish the payment
4. Daily: compare with the provider's report
```

**Why it's safe:**

- The **same key** on every retry means the provider **charges at most once**.
- The **PENDING row** means a crash never "forgets" a payment that might have happened.
- **Not retrying business errors** means a declined card isn't retried into a fraud block.
- **Backoff, jitter and a limit** mean retries don't overload the provider.
- **Reconciliation** means "unknown" always ends up **known**.

### Before/after: how an answer sounds

**Before**

> "If the payment call fails, we'll retry it three times."

The interviewer will ask, "What if it timed out after the provider had already charged the card?"

**After**

> "A timeout doesn't tell me whether the charge happened, so the retry has to be idempotent. Before calling the provider, I write a PENDING payment row with a stable idempotency key, derived from the order ID, and send that key on every attempt, so the provider returns the original result instead of charging again. I only retry timeouts, connection errors, 5xx and 429s, with exponential backoff and jitter, up to four attempts, and never retry a decline. If it's still unknown, the payment stays PENDING_UNKNOWN, and a reconciler, plus the provider's webhooks, asks the provider for the real status before the Saga continues or compensates. A daily reconciliation against the provider's report catches anything left over."

### Remember this

- Retry **temporary** errors (connection errors, 503, 429 after `Retry-After`). **Never** retry 4xx or business rejections.
- A **timeout means "unknown,"** not "failed." Only retry if the call is **idempotent**.
- **Exponential backoff + cap + jitter + max attempts.** Jitter prevents the **thundering herd**.
- Retries can **amplify** load (27× across three layers). Retry at **one layer**, use a **retry budget**, add a **circuit breaker** (Day 13).
- **Safe payment retry:** record a **PENDING** row with a **stable idempotency key**, send the **same key** on every retry, retry only safe errors, and **reconcile** anything still unknown via status lookups, webhooks and daily reports.

### Quick self-check

A checkout service calls the payment provider with a 2-second timeout and retries up to 3 times on any exception, with a new UUID as the idempotency key on each attempt. What's wrong, and what would you change?

*(Answer: **A new key on each attempt** makes the idempotency key useless: if the first call charged the card but timed out, the retry looks like a **new** payment and the customer is **charged twice**. Retrying **any exception** also retries **card declines** and bad requests, which will never succeed and may trigger fraud checks. And there's no mention of **backoff or jitter**. Change: use **one stable key per payment** (for example `orderId:capture`), saved in a **PENDING** payment row before the first call; retry only **timeouts, connection errors, 5xx and 429**, with **exponential backoff and jitter**; and after the last attempt, mark it **unknown** and **reconcile** with the provider rather than failing or retrying blindly.)*

## Concept 6: Eventual Consistency in Practice, and How to Explain It to the Business

### The idea in one line

With Sagas, events and replicas, different parts of the system **agree a little later** rather than instantly. **Eventual consistency** means: if no new changes happen, **every part will end up with the same correct answer**, usually within **milliseconds to seconds**. The skill is to decide **where that's fine, where it isn't**, and to explain it to the business in terms of **what customers see**, not in database terms.

### Simple example: a bank cheque, or a parcel tracker

When you pay a cheque into a bank, your balance shows it **straight away** as "pending," but the money isn't **cleared** for a day or two. Nobody calls this "broken." The bank tells you clearly what's **pending** and what's **available**.

A parcel tracker might say "Out for delivery" for **a few minutes after** the driver has already handed it over. Again, nobody minds, because the parcel **did** arrive, and the tracker **catches up**.

Eventual consistency in software is the same: the **true** state exists, and some views of it **lag behind** for a short time. The trick is to **show the lag honestly** where customers might notice.

### Where you'll see it in today's designs

| Place | What lags | Typical delay |
|---|---|---|
| **Saga in progress** | The order says PENDING while stock and payment are being handled | Seconds (minutes if a service is slow) |
| **Events to other services** | The search index, recommendations, or loyalty points update after the order | Milliseconds to seconds |
| **CQRS read models** (Day 9) | The "My orders" page is built from events | Usually under a second |
| **Read replicas** (Day 5) | A replica hasn't applied the latest write yet | Milliseconds, more under load |
| **Caches** (Day 6) | A cached product price until the TTL expires or it's invalidated | Seconds to minutes |
| **Multi-region** | Another region sees the change later | Tens to hundreds of milliseconds |

### Where it's fine, and where it isn't

| Usually fine to be eventually consistent | Usually needs strong consistency |
|---|---|
| Product view counts, "likes," reviews | **Account balances** you can spend from |
| Search results and recommendations | **The last seat or last item in stock** (no overselling) |
| "My orders" list updating a second later | **Unique usernames or email addresses** |
| Analytics dashboards and reports | **Payment capture** (charge exactly once) |
| Loyalty points appearing shortly after purchase | **Permissions** (a removed admin must lose access now) |
| Notifications and emails | **Anything with legal or financial limits** (credit limits, betting stakes) |

The pattern: strong consistency is needed where **two people acting at once** could break a rule (**invariants**), or where **money, legal, or security** limits apply. Most other things can lag.

**A good interview move:** apply strong consistency **only to the small core** (the stock decrement, the payment, the balance) and let everything around it be eventual.

### Making eventual consistency pleasant for users

| Technique | What it looks like |
|---|---|
| **Honest in-between states** | "Order received, confirming payment..." instead of pretending it's done. Then "Confirmed" a second later |
| **Read-your-own-writes** | After a user changes something, show **them** the new value straight away (from the write response, or by reading from the primary for a short time), even if other views lag |
| **Optimistic UI** | Show the change instantly in the app ("Added to basket"), and quietly fix it if the server later disagrees |
| **Push the update** | WebSockets or server-sent events notify the page when the order becomes CONFIRMED, so there's no stale page to refresh |
| **Set expectations in words** | "Your points will appear within a few minutes." "Refunds take 3 to 5 working days" |
| **Never show contradictions** | Don't show "Payment failed" on one screen and "Order confirmed" on another. Drive every view from **one status field** on the order |

### How to explain it to the business

Business people don't care about replicas or Sagas. They care about **customers, money, and risk**. Translate:

| Instead of saying | Say |
|---|---|
| "The system is eventually consistent." | "For about **a second** after checkout, the order shows as **'confirming'** while we check the payment and stock. Then it updates on its own." |
| "We can't have distributed transactions." | "Each part of the system (orders, stock, payments) keeps its own records so they can **keep working if another part is down**. They sync up within seconds." |
| "Compensating transactions handle failures." | "If the payment is declined, we **automatically release the stock and cancel the order**, and the customer is told straight away. They're **never charged** for an order that didn't go through." |
| "There's replication lag." | "Reports can be **up to a minute behind** live sales. For real-time numbers, use this other screen." |
| "Strong consistency would reduce availability." | "We **could** make every screen perfectly up to date instantly, but then **if any one system is slow, checkout stops for everyone**. We chose to keep checkout working." |

#### The questions to ask the business

Rather than **telling** them it's eventually consistent, ask them to decide, with numbers:

| Question | Why it matters |
|---|---|
| **"How stale can this be before a customer notices or complains?"** | Turns "consistent" into a **number**: 1 second, 1 minute, 1 day |
| **"What's worse: showing slightly old data, or showing an error page?"** | This is the **CAP trade-off** (Day 5) in business words |
| **"What should happen if we sell the last item twice?"** | Some businesses **prefer** to oversell slightly and apologise (airlines, some retailers); others never can (concert seats) |
| **"Who fixes it, and how, if something gets stuck?"** | Decides whether you need **automated reconciliation**, a **support tool**, or both |

### Monitoring it: eventual must actually happen

"Eventually" must not quietly become "never." Measure it:

| What to monitor | Example alert |
|---|---|
| **Sagas stuck** in one state | More than 50 orders in PENDING for over 5 minutes |
| **Consumer lag** (Day 8) | The read-model consumer is more than 30 seconds behind |
| **Outbox backlog** (Day 9) | More than 1,000 unsent outbox rows |
| **Dead letter queue size** | Any message in the payments DLQ |
| **Reconciliation mismatches** | Payments table vs the provider's report don't match |
| **Replica lag** | A read replica is more than 5 seconds behind |

Also give support staff a **tool** to see a single order's whole journey (its Saga state and events), and to **retry** or **compensate** it by hand when needed.

### Before/after: how an answer sounds

**Before**

> "It's eventually consistent, so it'll be fine."

The interviewer will ask, "How long is 'eventually,' what does the customer see in the meantime, and which parts can't be eventual?"

**After**

> "The core invariants are strongly consistent: the stock decrement is a single conditional update in the Inventory DB, so we can't oversell, and the payment capture is idempotent with reconciliation, so we charge exactly once. Everything around that core is eventually consistent: the order shows 'confirming' for usually under a second while the Saga runs, then updates over a WebSocket; search, recommendations and loyalty points catch up from events within seconds. The user always sees their own change immediately. To the business I'd frame it as: checkout keeps working even if one system is slow, customers see an honest status for a second or two, and nobody is ever charged for an order that failed. And I'd monitor stuck Sagas, consumer lag and outbox backlog so 'eventually' really happens."

### Remember this

- **Eventual consistency:** every part reaches the **same correct answer**, just **not instantly**. Usually milliseconds to seconds.
- Keep **strong consistency** for the small core: **balances, last item in stock, uniqueness, payment capture, permissions**. Let the rest be eventual.
- Make it pleasant: **honest in-between states, read-your-own-writes, optimistic UI, push updates, one status field**.
- Explain it to the business in terms of **customers, money and risk**, and ask them **"how stale is too stale?"** as a number.
- **Monitor** that "eventually" happens: stuck Sagas, consumer lag, outbox backlog, DLQs, reconciliation.

### Quick self-check

A product manager complains: "After a customer pays, the order page sometimes says 'Payment pending' for a few seconds, and some customers pay again in a new tab." How do you explain what's happening, and what would you change?

*(Answer: Explain it in business terms: "Payment and order are handled by separate systems so checkout stays up if one is slow. For a few seconds the order page **hasn't heard back yet**, but the payment has gone through." Changes: 1) **Read-your-own-writes**: after paying, show the result from the **payment response** itself, and **push** the CONFIRMED status to the page (WebSocket or polling), instead of a stale "pending." 2) Make the message **honest and calming**: "Payment received, confirming your order..." 3) Stop double payments at the source: use **one idempotency key per order** for payment, so a second attempt in a new tab returns the **original** payment rather than charging again, and block checkout for an order that already has a payment in progress. 4) **Monitor** how long orders stay pending, so a real delay is noticed.)*

## Day 11 Wrap-up

### Day 11 is complete

You've covered all 6 concepts:

1. Why a normal DB transaction can't span services (database per service, external systems, false safety of `@Transactional`)
2. Two-phase commit (prepare and commit, in-doubt transactions, why it blocks, where it's still used)
3. The Saga pattern (choreography vs orchestration, compensating actions, pivot steps, authorise-then-capture)
4. Idempotency keys and deduplication tables (client keys, request hashes, same-transaction storage, processed-events tables)
5. Retries with backoff (what to retry, backoff with jitter, retry storms, the lost payment response, the safe payment retry)
6. Eventual consistency in practice (where it's fine, keeping a strong core, user experience, explaining it to the business, monitoring)

### Practice for the rest of today (about 45 minutes)

- **Design a booking flow across Order, Payment and Inventory as a Saga.** Without looking at Concept 3, write:
    - Each step, which service runs it, and the state it leaves behind
    - The **compensating action** for each step, and which step is the **pivot**
    - What happens when each step fails
    - Whether you'd use **choreography** or **orchestration**, and why
- **Handle the case where the payment succeeds but the response is lost.** Write out:
    - What the Order Service knows at that moment, and what it doesn't
    - Where the **idempotency key** comes from, and where it's stored
    - Which errors you retry, how you space retries out, and when you stop
    - How a payment stuck in **unknown** gets resolved (status lookup, webhooks, daily reconciliation)
- Write your one-page notes, one line per concept.

### You're done with Day 11 when

You can design a safe retry for a payment call.
