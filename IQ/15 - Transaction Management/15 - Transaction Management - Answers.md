# Java Interview Answers

**Category 15: Transaction Management (40 Questions)**

# Questions

This set has **40 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

For implementation-dependent questions, specify the **database, Spring configuration, and transaction manager** involved.

## Basic — transaction fundamentals

**Q1.** What is a database transaction, and why do applications need transactions?

**Q2.** Explain atomicity, consistency, isolation, and durability with a practical example.

**Q3.** What is the difference between committing and rolling back a transaction?

**Q4.** What is transaction isolation, and why does it matter when requests execute concurrently?

**Q5.** Explain `READ_UNCOMMITTED`, `READ_COMMITTED`, `REPEATABLE_READ`, and `SERIALIZABLE`.

**Q6.** What are dirty reads, non-repeatable reads, and phantom reads? Demonstrate each with two concurrent transactions.

**Q7.** What is transaction propagation, and how does it differ from isolation?

**Q8.** What does Spring’s `@Transactional` annotation do?

**Q9.** How would you decide where a transaction should begin and end in a service operation?

**Q10.** What does `@Transactional(readOnly = true)` communicate, and what optimizations might it enable?

**Q11.** What are Spring’s default rollback rules for checked and unchecked exceptions?

**Q12.** How does a local database transaction differ from a transaction involving multiple independent resources or services?

## Intermediate — Spring behavior and propagation

**Q13.** Walk through how Spring starts, joins, commits, or rolls back a transaction around a proxied method call.

**Q14.** How do method visibility, final methods, and static methods affect proxy-based transactional interception?

**Q15.** A method calls another `@Transactional` method in the same class. How does the outcome differ depending on whether a transaction is already active?

**Q16.** What happens when an exception is caught and suppressed inside a transactional method?

**Q17.** How would you configure rollback for a checked exception or prevent rollback for a particular exception?

**Q18.** How does `REQUIRED` behave when a transaction already exists and when none exists?

**Q19.** How does `REQUIRES_NEW` affect an existing outer transaction?

**Q20.** How does `NESTED` differ from `REQUIRES_NEW`? What role do savepoints and transaction-manager support play?

**Q21.** How do `SUPPORTS` and `MANDATORY` differ?

**Q22.** How do `NOT_SUPPORTED` and `NEVER` differ?

**Q23.** A method joins an existing transaction but declares a different isolation level or read-only setting. Which settings take effect?

**Q24.** Does a read-only transaction necessarily prevent database writes? How would you verify the behavior of your stack?

**Q25.** What is transaction synchronization, and what role does `TransactionSynchronizationManager` play?

**Q26.** How would you arrange for an action to execute only after a successful commit?

**Q27.** How does publishing an ordinary application event inside a transaction differ from using a transaction-bound listener?

**Q28.** What happens to transaction context when work moves to another thread or an asynchronous event listener?

## Advanced — failure scenarios and production diagnosis

**Q29.** An inner operation marks a shared transaction rollback-only, but the outer method catches the exception and returns normally. What happens when the outer operation completes?

**Q30.** An inner `REQUIRES_NEW` transaction commits, but the outer transaction later rolls back. Which changes remain?

**Q31.** How can `REQUIRES_NEW` affect database connection demand and contribute to pool exhaustion?

**Q32.** Two database transactions deadlock. How would you investigate their queries, lock acquisition order, and transaction duration?

**Q33.** Two requests read the same value and then overwrite each other’s updates. Why might a transaction alone be insufficient to prevent this?

**Q34.** How would you choose an isolation level for an inventory or payment operation while balancing correctness and throughput?

**Q35.** A transactional method makes a slow HTTP call while holding database resources. What problems can this cause, and how would you redesign the boundary?

**Q36.** An order operation saves an order, calls a payment service, and updates payment status. What can a local transaction undo if payment succeeds but the database later rolls back?

**Q37.** A database commit succeeds, but publishing a corresponding Kafka event fails. Why is an after-commit callback alone insufficient to guarantee eventual publication?

**Q38.** A database fails between debiting one account and crediting another. How would you reason about atomicity and determine the final transaction outcome?

**Q39.** A method annotated with `@Transactional` leaves partial updates behind after failure. How would you investigate interception, rollback rules, propagation, and participating resources?

**Q40.** How would you test transaction behavior—including rollback, nested calls, independent commits, concurrent updates, and failures near the commit boundary?

---

# Part 1: Basic — Transaction Fundamentals

Stack used in this file unless stated otherwise: **PostgreSQL 16**, **Spring Boot 3.x/4.x** (Spring Framework 6.x/7.x) with **Spring Data JPA / Hibernate 6–7**, so the transaction manager is **`JpaTransactionManager`** (auto-configured by Boot when JPA is present). For plain JDBC (`JdbcClient`, `JdbcTemplate`) it would be **`DataSourceTransactionManager`/`JdbcTransactionManager`**; for multiple XA resources, a **`JtaTransactionManager`**. Differences for MySQL (InnoDB), Oracle and SQL Server are called out where they matter.

Running example: a `transfer` table, `account(id, owner, balance)`, and an order service.

## Q1. What is a database transaction, and why do applications need transactions?

### Meaning

A **transaction** is a group of database operations that the database treats as **one unit of work**: either **all** of them take effect (commit) or **none** of them do (rollback), and concurrent transactions are kept from interfering with each other in controlled ways.

```sql
BEGIN;
UPDATE account SET balance = balance - 500 WHERE id = 1;   -- debit Asha
UPDATE account SET balance = balance + 500 WHERE id = 2;   -- credit Ravi
INSERT INTO transfer(from_id, to_id, amount) VALUES (1, 2, 500);
COMMIT;
```

### Why applications need them

| Without transactions | With transactions |
|---|---|
| App crashes after the debit: money **disappears** | Both updates or neither |
| Another request reads the half-finished state (Asha debited, Ravi not credited) | Others don't see uncommitted changes |
| Two requests overwrite each other's work | Isolation and locks control concurrent access |
| Partial data after a constraint error in step 3 | Error → rollback of steps 1 and 2 |
| Power failure after "success" loses the change | Committed data is durable |

Transactions let developers write code **as if** it ran alone and never failed halfway; the database handles the hard parts (locking, logging, recovery).

## Q2. Explain atomicity, consistency, isolation, and durability with a practical example.

Example: **place an order** = insert `orders`, insert `order_line` rows, reduce `product.stock`, insert a `payment_intent`.

| Property | Meaning | In the example | How the database provides it |
|---|---|---|---|
| **Atomicity** | All or nothing | If reducing stock fails (stock would go negative), the order and lines are **not** saved either | Undo information / MVCC row versions; rollback discards changes |
| **Consistency** | A transaction moves the database from one **valid state** to another; all constraints hold at commit | `CHECK (stock >= 0)`, FK from `order_line` to `orders`, unique `order_number` are never violated | Constraints, triggers, plus **application logic** (the database can't know every business rule) |
| **Isolation** | Concurrent transactions don't see each other's intermediate state (to the degree of the isolation level) | Another customer checking stock doesn't see the stock reduced for an order that later rolls back | Locks and MVCC snapshots; isolation levels (Q5) |
| **Durability** | Once committed, the change survives crashes | After the API returns "order placed", a power failure doesn't lose the order | Write-ahead log (WAL/redo) flushed to disk at commit (`synchronous_commit = on`), replication |

### Notes a lead should add

- "C" in ACID is partly the **application's** responsibility: if code commits an order without lines, the database is "consistent" with its constraints but the business data is wrong. Encode invariants as constraints where possible.
- Isolation is **configurable** and usually **not full** by default (READ COMMITTED), so some anomalies are allowed (Q6, Q33).
- Durability can be relaxed for speed (`synchronous_commit = off` in PostgreSQL, `innodb_flush_log_at_trx_commit = 2` in MySQL): a recent commit can be lost on crash. Know your settings.

## Q3. What is the difference between committing and rolling back a transaction?

| | **Commit** | **Rollback** |
|---|---|---|
| Effect | Makes all changes of the transaction **permanent** | **Discards** all changes of the transaction |
| Visibility | Changes become visible to other transactions (per their isolation) | Nothing was ever visible to others |
| Locks | Released | Released |
| Durability | Commit record written and flushed to the WAL/redo log | Undo applied (or row versions marked dead in MVCC) |
| Triggered by | Explicit `COMMIT`; Spring at normal method return | Explicit `ROLLBACK`; Spring on unchecked exception; connection loss; database errors in PostgreSQL (the transaction becomes "aborted") |

### Partial rollback

A **savepoint** lets you roll back part of a transaction:

```sql
BEGIN;
INSERT INTO orders ...;
SAVEPOINT before_coupon;
UPDATE coupon SET used = true WHERE code = 'X';      -- fails or not allowed
ROLLBACK TO SAVEPOINT before_coupon;                 -- keep the order, undo the coupon
COMMIT;
```

Spring uses savepoints for `Propagation.NESTED` (Q20).

### Database-specific behaviour worth knowing

- **PostgreSQL**: after any error in a transaction, every following statement fails with "current transaction is aborted, commands ignored until end of transaction block" until rollback (or rollback to a savepoint).
- **Oracle / MySQL**: a failed statement is rolled back by itself; the transaction continues.
- **DDL**: Oracle and MySQL **auto-commit** around DDL; PostgreSQL and SQL Server allow transactional DDL.
- If the connection drops **during** `COMMIT`, the client doesn't know whether it committed (Q38).

## Q4. What is transaction isolation, and why does it matter when requests execute concurrently?

### Meaning

**Isolation** defines **how much one transaction can see of, and be affected by, other concurrent transactions**. Perfect isolation (**serializable**) means the result equals some order of running the transactions one after another. Weaker levels allow certain anomalies in exchange for more concurrency and fewer conflicts.

### Why it matters

A web application runs many requests at the same time against the same rows. Without the right isolation or locking:

- A report sums balances while transfers are running and shows money that never existed (**inconsistent read**).
- Two requests read stock = 1 and both sell it (**lost update / write skew**).
- A doctor-on-call rule ("at least one doctor on call") is broken when two doctors go off call at the same time (**write skew**).

### How databases implement it

| Technique | Idea | Used by |
|---|---|---|
| **MVCC** (multi-version concurrency control) | Readers see a **snapshot**; writers create new row versions. Readers don't block writers | PostgreSQL, Oracle, MySQL InnoDB, SQL Server with RCSI/snapshot |
| **Locking** | Shared/exclusive locks on rows/ranges | SQL Server default READ COMMITTED; all databases for writes and `SELECT ... FOR UPDATE` |
| **Serializable Snapshot Isolation (SSI)** | Snapshot + detection of dangerous dependency cycles → abort one transaction | PostgreSQL SERIALIZABLE |

### In Spring

```java
@Transactional(isolation = Isolation.REPEATABLE_READ)
public Report monthlyReport() { ... }
```

`Isolation.DEFAULT` (the default) uses the **database's** default: READ COMMITTED in PostgreSQL, Oracle and SQL Server; **REPEATABLE READ in MySQL InnoDB**.

## Q5. Explain `READ_UNCOMMITTED`, `READ_COMMITTED`, `REPEATABLE_READ`, and `SERIALIZABLE`.

### Standard definitions (which anomalies are prevented)

| Level | Dirty read | Non-repeatable read | Phantom read | Notes |
|---|---|---|---|---|
| `READ_UNCOMMITTED` | Possible | Possible | Possible | Can read uncommitted data |
| `READ_COMMITTED` | **Prevented** | Possible | Possible | Each **statement** sees data committed before it started |
| `REPEATABLE_READ` | Prevented | **Prevented** | Possible (by the standard) | Rows already read don't change |
| `SERIALIZABLE` | Prevented | Prevented | **Prevented** | Equivalent to some serial order |

### What real databases actually do

| Database | Default | Behaviour |
|---|---|---|
| **PostgreSQL** | READ COMMITTED | READ UNCOMMITTED behaves as READ COMMITTED (no dirty reads ever). REPEATABLE READ = **snapshot isolation** for the whole transaction: also prevents phantoms; concurrent update of the same row → error `40001 could not serialize access due to concurrent update`. SERIALIZABLE = **SSI**: also prevents write skew; may abort with `40001`, so **retry** is required |
| **MySQL InnoDB** | **REPEATABLE READ** | Consistent snapshot for plain reads; locking reads (`FOR UPDATE`) and updates use **next-key/gap locks** to prevent phantoms; but updates read the **latest** committed row, which can surprise. SERIALIZABLE turns plain selects into shared-locking reads |
| **Oracle** | READ COMMITTED | Supports READ COMMITTED and SERIALIZABLE (actually snapshot isolation; `ORA-08177` on conflict). No READ UNCOMMITTED or REPEATABLE READ |
| **SQL Server** | READ COMMITTED (locking) | READ COMMITTED **SNAPSHOT** (RCSI, if enabled) uses versions; SNAPSHOT level; REPEATABLE READ and SERIALIZABLE via locks (range locks), more blocking and deadlocks |

### Choosing (summary; details in Q34)

- **READ COMMITTED** for most OLTP work, combined with **explicit locking** (`FOR UPDATE`), **optimistic locking** (`@Version`) or **atomic conditional updates** where needed.
- **REPEATABLE READ** for consistent multi-query reads (reports, exports) in PostgreSQL.
- **SERIALIZABLE** for complex invariants across many rows, with automatic retries.
- **READ UNCOMMITTED**: practically never.

## Q6. What are dirty reads, non-repeatable reads, and phantom reads? Demonstrate each with two concurrent transactions.

Table: `account(id, owner, balance)` with row `(1, 'Asha', 1000)`.

### Dirty read: reading data that is **not committed** (and may be rolled back)

```text
T1                                         T2 (READ UNCOMMITTED, where supported)
BEGIN;
UPDATE account SET balance = 0
  WHERE id = 1;
                                           BEGIN;
                                           SELECT balance FROM account WHERE id = 1;
                                           --> 0   (uncommitted value!)
ROLLBACK;                                  -- T2 acted on a value that never existed
```

Prevented by READ COMMITTED and above. **PostgreSQL never allows it** (it returns 1000 even at READ UNCOMMITTED); SQL Server and MySQL do at READ UNCOMMITTED (`NOLOCK` hint in SQL Server is the same thing).

### Non-repeatable read: the **same row** read twice returns **different values**

```text
T1 (READ COMMITTED)                        T2
BEGIN;
SELECT balance FROM account WHERE id = 1;
--> 1000
                                           BEGIN;
                                           UPDATE account SET balance = 700 WHERE id = 1;
                                           COMMIT;
SELECT balance FROM account WHERE id = 1;
--> 700   (changed within T1)
COMMIT;
```

Prevented by REPEATABLE READ: T1's second read still returns 1000 (snapshot in PostgreSQL/MySQL; shared locks in SQL Server, where T2 would wait).

### Phantom read: a **query's set of rows** changes because another transaction inserted/deleted matching rows

```text
T1 (READ COMMITTED)                        T2
BEGIN;
SELECT count(*) FROM account
  WHERE balance > 500;
--> 3
                                           BEGIN;
                                           INSERT INTO account VALUES (9, 'New', 900);
                                           COMMIT;
SELECT count(*) FROM account
  WHERE balance > 500;
--> 4   (a "phantom" row appeared)
COMMIT;
```

Prevented by SERIALIZABLE (and by PostgreSQL's REPEATABLE READ snapshot; by MySQL's REPEATABLE READ for plain snapshot reads and for locking reads via gap locks).

### Try it yourself (two psql sessions)

```sql
-- session 1
BEGIN ISOLATION LEVEL READ COMMITTED;
SELECT balance FROM account WHERE id = 1;
-- session 2: UPDATE account SET balance = 700 WHERE id = 1;  (autocommit)
SELECT balance FROM account WHERE id = 1;    -- 700 at READ COMMITTED
COMMIT;
-- repeat with BEGIN ISOLATION LEVEL REPEATABLE READ: the second read stays 1000
```

### Related anomalies the standard names don't cover

- **Lost update**: two read-modify-write transactions overwrite each other (Q33).
- **Write skew**: two transactions read overlapping data, update different rows, and together break a rule (only SERIALIZABLE or explicit locks prevent it).

## Q7. What is transaction propagation, and how does it differ from isolation?

| | **Propagation** | **Isolation** |
|---|---|---|
| Question it answers | **"When this method is called, should it join the current transaction, start a new one, run without one, or fail?"** | **"How much can this transaction see of other concurrent transactions?"** |
| Concept of | **Spring** (the application's transaction manager) | **The database** (SQL standard levels) |
| Applies to | Method call boundaries inside one application thread | Data visibility between concurrent transactions |
| Example values | `REQUIRED`, `REQUIRES_NEW`, `NESTED`, `SUPPORTS`, `MANDATORY`, `NOT_SUPPORTED`, `NEVER` | `READ_COMMITTED`, `REPEATABLE_READ`, `SERIALIZABLE` |

### Propagation types at a glance

| Propagation | Transaction exists | No transaction |
|---|---|---|
| `REQUIRED` (default) | **Join** it | Start new |
| `REQUIRES_NEW` | **Suspend** it, start a new independent one | Start new |
| `NESTED` | Savepoint inside the existing one | Start new |
| `SUPPORTS` | Join | Run without |
| `MANDATORY` | Join | **Exception** |
| `NOT_SUPPORTED` | Suspend it, run without | Run without |
| `NEVER` | **Exception** | Run without |

```java
@Transactional                                             // REQUIRED
public void placeOrder(...) {
    orderRepository.save(order);
    auditService.record("ORDER_PLACED", order.getId());   // REQUIRES_NEW (below)
}

@Transactional(propagation = Propagation.REQUIRES_NEW)    // own commit
public void record(String type, Long refId) { ... }
```

Isolation is set only when a **new** transaction starts; a method that **joins** an existing transaction can't change its isolation (Q23).

## Q8. What does Spring's `@Transactional` annotation do?

### Meaning

`@Transactional` declares that a method (or all public/protected/package methods of a class) must run **within a transaction**. Spring wraps the bean in a **proxy**; the proxy's `TransactionInterceptor` asks the `PlatformTransactionManager` to begin/join a transaction before the method and to commit or roll back after it.

### Attributes

| Attribute | Default | Meaning |
|---|---|---|
| `propagation` | `REQUIRED` | Join or start (Q7) |
| `isolation` | `DEFAULT` (DB default) | Isolation for new transactions |
| `readOnly` | `false` | Hint for optimisations (Q10) |
| `timeout` | none (−1) | Seconds; transaction rolls back if exceeded (Hibernate/JDBC statement timeouts are set from the remaining time) |
| `rollbackFor` / `rollbackForClassName` | — | Extra exceptions that roll back (e.g. checked) |
| `noRollbackFor` | — | Exceptions that should **not** roll back |
| `transactionManager` / `value` | primary manager | Which manager, when there are several (two databases) |
| `label` | — | Labels for custom managers/monitoring |

### What it does **not** do

- It doesn't work on **self-invocation** (calls within the same class bypass the proxy, Q15).
- It doesn't cover **other threads** (Q28).
- It doesn't make **external systems** (HTTP, Kafka, email) transactional (Q12, Q36, Q37).
- It doesn't prevent **lost updates** by itself (Q33).

### Configuration

Spring Boot enables it automatically (`@EnableTransactionManagement` via auto-configuration), creating proxies with **CGLIB** (class-based) by default. Works on classes and interface methods; put it on **service-layer classes/methods**, not on controllers or repositories (Spring Data repositories already have their own `@Transactional`).

```java
@Service
@Transactional(readOnly = true)            // default for all methods: read-only
public class OrderService {

    @Transactional                           // write methods override it
    public OrderId placeOrder(PlaceOrder cmd) { ... }

    public OrderView find(OrderId id) { ... }   // read-only
}
```

The programmatic alternative is `TransactionTemplate` (Q9).

## Q9. How would you decide where a transaction should begin and end in a service operation?

### Principle

A transaction should wrap **exactly one business unit of work that must be atomic**, and be **as short as possible**.

### Guidelines

1. **Start at the service (use-case) layer**, not in controllers (too wide: includes HTTP/serialization) and not per repository call (too narrow: no atomicity across calls).
2. Include everything that must succeed or fail **together in the database**: insert order + lines + stock reservation + outbox event.
3. **Exclude slow or external work**: HTTP calls to other services, payment gateways, file uploads, sending emails, waiting for user input. Do them **before** (prepare data) or **after** commit (events, outbox) (Q35).
4. Keep **reads that don't need consistency with the write** outside, or in separate read-only transactions.
5. For **large batches**, use **many small transactions** (chunks), not one huge one.
6. Make the boundary **explicit and visible**: one `@Transactional` public method per use case, or `TransactionTemplate` for fine-grained control.

### Example: order placement with a payment call

```java
@Service
public class CheckoutService {

    private final TransactionTemplate tx;            // programmatic boundaries
    private final OrderRepository orders;
    private final PaymentClient payments;

    public CheckoutResult checkout(CheckoutCommand cmd) {
        // T1: create order PENDING + reserve stock (short)
        Long orderId = tx.execute(s -> createPendingOrder(cmd));

        // outside any transaction: slow external call, with idempotency key
        PaymentResult pr = payments.charge(orderId, cmd.amount(), "order-" + orderId);

        // T2: record outcome (short)
        tx.executeWithoutResult(s -> recordPayment(orderId, pr));
        return new CheckoutResult(orderId, pr.status());
    }
}
```

A failure between T1 and T2 leaves a `PENDING` order with a known payment key, which a **reconciliation job** resolves (Q36). That is the price of short transactions, and it is the right trade.

### Questions to ask when choosing the boundary

- What must be atomic? What can be eventually consistent?
- How long will locks and the connection be held?
- What happens if the process dies at each line? (Write it down.)

## Q10. What does `@Transactional(readOnly = true)` communicate, and what optimizations might it enable?

### What it communicates

"This unit of work **only reads** data." It is a **hint** to the transaction manager, the ORM, the JDBC driver and the database. Whether writes are actually blocked depends on the stack (Q24).

### Optimisations it enables (JpaTransactionManager + Hibernate + PostgreSQL)

| Layer | Effect |
|---|---|
| **Hibernate** | Spring sets the session to **`FlushMode.MANUAL`** and **read-only by default**: entities are loaded **without dirty-checking snapshots**, and no flush happens at commit. Less memory and CPU for large reads |
| **JDBC driver** | `Connection.setReadOnly(true)`. PostgreSQL driver (default `readOnlyMode=transaction`) starts the transaction as `BEGIN READ ONLY`, so writes fail with an error. MySQL Connector/J sends `SET SESSION TRANSACTION READ ONLY` |
| **Database** | Can skip some work for read-only transactions (e.g. PostgreSQL doesn't assign a transaction ID; MySQL InnoDB avoids creating transaction structures). PostgreSQL `SERIALIZABLE READ ONLY DEFERRABLE` can run without serialization failures |
| **Routing** | A routing `DataSource` (`AbstractRoutingDataSource` + `LazyConnectionDataSourceProxy`) can send read-only transactions to a **replica** (File 13, Q45) |
| **Readers of the code** | Documents intent; reviewers see that the method must not write |

### Usage pattern

```java
@Service
@Transactional(readOnly = true)               // class default
public class CatalogService {
    public List<ProductView> search(Filter f) { ... }

    @Transactional                            // overrides for writes
    public void updatePrice(Long id, BigDecimal price) { ... }
}
```

### Caution

- A `readOnly` method that **joins** an existing read-write transaction does **not** change it to read-only, and a **write** method joining a read-only outer transaction may have its changes **silently not flushed** (FlushMode.MANUAL), or fail at the driver. See Q23.
- Without a transaction at all, reads still work but each repository call has its own short transaction; `readOnly` gives one consistent context and the optimisations above.

## Q11. What are Spring's default rollback rules for checked and unchecked exceptions?

### Default rule

| Exception thrown out of the `@Transactional` method | Default outcome |
|---|---|
| **Unchecked** (`RuntimeException` and subclasses) | **Rollback** |
| **`Error`** (`OutOfMemoryError`, `AssertionError`) | **Rollback** |
| **Checked** (`Exception` but not `RuntimeException`, e.g. `IOException`, custom `InsufficientFundsException extends Exception`) | **Commit**! |
| No exception (normal return) | Commit (unless marked rollback-only) |
| Exception **caught inside** the method | Not seen by Spring → commit (Q16) |

The checked-exception rule comes from EJB conventions: checked exceptions were seen as "expected business outcomes" where the work done so far might still be valid.

### Example of the trap

```java
@Transactional
public void transfer(Long from, Long to, BigDecimal amount)
        throws InsufficientFundsException {
    accounts.debit(from, amount);                 // executed
    if (balanceBelowZero(from)) {
        throw new InsufficientFundsException();   // checked -> the DEBIT IS COMMITTED
    }
    accounts.credit(to, amount);
}
```

### Fixes

```java
@Transactional(rollbackFor = InsufficientFundsException.class)
// or roll back for everything:
@Transactional(rollbackFor = Exception.class)
```

- Spring Framework **6.2+** can change the default globally: `@EnableTransactionManagement(rollbackOn = RollbackOn.ALL_EXCEPTIONS)`.
- Or make business exceptions **unchecked** (common in Spring codebases).
- Kotlin has no checked exceptions, so this rule surprises Kotlin teams (all exceptions are "checked" from Spring's view unless they extend `RuntimeException`).

Configuring exceptions in detail is Q17.

## Q12. How does a local database transaction differ from a transaction involving multiple independent resources or services?

### Local transaction

One **resource** (one database connection) controls atomicity. `BEGIN ... COMMIT` on that connection; the database guarantees ACID. In Spring: `JpaTransactionManager` or `DataSourceTransactionManager`.

### Multiple resources

Examples: two databases, a database + a JMS broker, a database + Kafka, a database + another microservice's REST API.

| Approach | How | Trade-offs |
|---|---|---|
| **Distributed transaction (XA / 2PC)** | A coordinator (`JtaTransactionManager` with Atomikos/Narayana, or an app server) runs **prepare** on every resource, then **commit** on all | All resources must support XA; locks held across the network; coordinator failure leaves **in-doubt** transactions; poor latency and availability; **Kafka and REST APIs don't support XA**. Rare in modern microservices |
| **Transactional outbox** | Write business data **and** an outbox row in the **same local transaction**; a relay publishes to Kafka afterwards | At-least-once delivery; consumers must be idempotent. **Standard pattern** (Q37) |
| **Saga** | A sequence of local transactions in different services; failures trigger **compensating** actions (refund, release stock) | No global isolation: intermediate states are visible; compensations must be designed |
| **Idempotent retries + reconciliation** | Every external call has an idempotency key; a job resolves unknown outcomes | Eventually consistent |
| **Best-effort 1PC** (`ChainedTransactionManager`, deprecated) | Commit resources one after another | A failure between commits leaves inconsistency; deprecated since Spring Data Commons 2.5 |

### Key mental model

```text
Local:   [ DB: order + lines + stock + outbox ]  <- one atomic commit
Remote:  payment service, Kafka, email           <- NOT undone by DB rollback
```

A local rollback **cannot undo** an HTTP call or a message already sent. Design for that explicitly (Q36, Q37).

# Part 2: Intermediate — Spring Behavior and Propagation

## Q13. Walk through how Spring starts, joins, commits, or rolls back a transaction around a proxied method call.

### The call path

```text
controller -> orderService (CGLIB proxy)
                -> TransactionInterceptor.invoke()
                     -> TransactionAspectSupport.invokeWithinTransaction()
                          1. read @Transactional attributes (cached per method)
                          2. choose PlatformTransactionManager (JpaTransactionManager)
                          3. getTransaction(definition)  -> start, join or suspend
                          4. invoke the real method       -> OrderService.placeOrder()
                          5a. exception -> completeTransactionAfterThrowing()
                          5b. normal    -> commitTransactionAfterReturning()
```

### Step 3: `getTransaction()` (AbstractPlatformTransactionManager)

1. Check for an **existing transaction**: is an `EntityManagerHolder`/`ConnectionHolder` bound to this thread in `TransactionSynchronizationManager` (a set of `ThreadLocal`s)?
2. **Existing transaction** → apply propagation: `REQUIRED` joins (participates); `REQUIRES_NEW` suspends the current one (unbinds its resources) and starts a new one; `NESTED` creates a savepoint; `MANDATORY` joins; `NEVER` throws.
3. **No transaction** → `REQUIRED`/`REQUIRES_NEW`/`NESTED` start one. `JpaTransactionManager.doBegin()`: create an `EntityManager`, begin the JPA transaction (Hibernate gets a JDBC connection from HikariCP, sets `autoCommit = false`, applies isolation/read-only/timeout), bind the `EntityManagerHolder` and the `ConnectionHolder` to the thread.
4. Initialise **transaction synchronizations** (Q25).

Repositories and `@PersistenceContext` proxies called inside the method find the bound `EntityManager` and use it.

### Step 5a: exception

- `rollbackOn(ex)`: by default `RuntimeException` or `Error` (Q11), adjusted by `rollbackFor`/`noRollbackFor`.
- **New transaction** owned by this method → **rollback**. **Participating** (joined) transaction → mark the **whole** transaction **rollback-only** (it can't roll back alone). The exception is **re-thrown** to the caller.
- If the rule says "no rollback" → commit (or leave the outer transaction as is) and re-throw.

### Step 5b: normal return

- If this method **started** the transaction: `commit()` → `triggerBeforeCommit` (Hibernate **flush**: dirty checking, SQL executed) → `triggerBeforeCompletion` → database **COMMIT** → `triggerAfterCommit` → `triggerAfterCompletion` → unbind resources, close the `EntityManager`, return the connection to the pool.
- If the transaction was rollback-only (a participant failed) → roll back and throw **`UnexpectedRollbackException`** (Q29).
- If it **joined** an outer transaction: nothing happens yet; the outer method commits.

### Seeing it in logs

```yaml
logging:
  level:
    org.springframework.orm.jpa.JpaTransactionManager: debug
    org.springframework.transaction.interceptor: trace
```

```text
Creating new transaction with name [com.shop.OrderService.placeOrder]:
    PROPAGATION_REQUIRED,ISOLATION_DEFAULT
Opened new EntityManager [SessionImpl(...)] for JPA transaction
Found thread-bound EntityManager ... Participating in existing transaction
Initiating transaction commit
Committing JPA transaction on EntityManager [SessionImpl(...)]
```

## Q14. How do method visibility, final methods, and static methods affect proxy-based transactional interception?

Spring Boot uses **CGLIB class-based proxies** by default (`spring.aop.proxy-target-class=true`): a generated **subclass** overrides your methods and adds the interceptor.

| Method kind | Intercepted? | Why |
|---|---|---|
| `public` | **Yes** | Overridden by the proxy |
| `protected` / package-private | **Yes since Spring Framework 6.0** with class-based proxies (earlier versions: ignored) | Spring 6 relaxed the rule; with JDK interface proxies only interface methods are intercepted |
| `private` | **No** | Can't be overridden |
| `final` | **No** (silently!) | CGLIB can't override final methods; the call runs on the proxy instance whose fields are **not injected** (often NPE) |
| `static` | **No** | Not instance methods; no proxy involvement |
| Called from **inside the same object** (`this.method()`) | **No** | The call doesn't go through the proxy (Q15) |
| Class is `final` | Proxy creation **fails** at startup | Can't subclass |

### Kotlin note

Kotlin classes and methods are **final by default**: use the `kotlin-spring` (all-open) compiler plugin, which opens classes annotated with `@Transactional`, `@Service` etc.

### JDK dynamic proxies

If the bean is proxied by **interface** (`proxy-target-class=false`), only methods **declared in the interface** are intercepted; injecting the concrete class fails.

### AspectJ mode

`@EnableTransactionManagement(mode = AdviceMode.ASPECTJ)` with load-time or compile-time weaving modifies the **class bytecode** itself: self-invocation, private and final methods are all transactional. Rarely used because it needs weaving setup.

### How to detect mistakes

Startup logs don't warn about final/private `@Transactional` methods. Use tests that assert a transaction is active (`TransactionSynchronizationManager.isActualTransactionActive()`), and static analysis (IntelliJ inspections, ArchUnit rules: "@Transactional methods must be public and non-final").

## Q15. A method calls another `@Transactional` method in the same class. How does the outcome differ depending on whether a transaction is already active?

### The self-invocation problem

```java
@Service
public class ReportService {

    public void generateAll() {                     // no @Transactional
        for (Long id : ids()) {
            generate(id);                           // this.generate(): bypasses the proxy
        }
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void generate(Long id) { ... }
}
```

The call `generate(id)` is `this.generate(id)`: it goes **directly to the target object**, not through the proxy. The `@Transactional` attributes on `generate` are **ignored**.

### Outcome by case

| Caller state | What happens to the inner method |
|---|---|
| **Outer method has no transaction** (as above) | Inner runs **without a transaction**: each repository call runs in its own short transaction (Spring Data's repository-level `@Transactional`), so a failure halfway leaves **partial updates**; lazy loading fails after each call |
| **Outer method is `@Transactional`** | Inner runs **inside the outer transaction** (as if `REQUIRED`), regardless of its own settings: `REQUIRES_NEW` doesn't create a new transaction, `readOnly`/isolation/`rollbackFor` of the inner method are ignored. An exception in the inner method rolls back the **whole** outer transaction (if it propagates) |

### Fixes

**Fix 1: move the inner method to another bean** (cleanest; it usually is a separate responsibility).

```java
@Service
class ReportGenerator {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void generate(Long id) { ... }
}

@Service
class ReportService {
    private final ReportGenerator generator;
    ReportService(ReportGenerator generator) { this.generator = generator; }
    public void generateAll() { ids().forEach(generator::generate); }   // via proxy
}
```

**Fix 2: `TransactionTemplate` inside the same class** (explicit, no proxy needed).

```java
public void generateAll() {
    TransactionTemplate requiresNew = new TransactionTemplate(txManager);
    requiresNew.setPropagationBehavior(TransactionDefinition.PROPAGATION_REQUIRES_NEW);
    for (Long id : ids()) {
        requiresNew.executeWithoutResult(status -> doGenerate(id));
    }
}
```

**Fix 3:** self-injection (`@Lazy @Autowired ReportService self; self.generate(id)`) works but hides the design problem.
**Fix 4:** AspectJ weaving mode (rare).

## Q16. What happens when an exception is caught and suppressed inside a transactional method?

### Case 1: caught in the **same** method that owns the transaction

```java
@Transactional
public void importCustomers(List<CustomerDto> rows) {
    for (CustomerDto row : rows) {
        try {
            customerRepository.save(map(row));
        } catch (RuntimeException e) {
            log.warn("skip row {}", row.id(), e);       // suppressed
        }
    }
}   // returns normally -> Spring COMMITS
```

- Spring never sees the exception, so it **commits** everything that was done, including possibly half-applied work in the failed iteration.
- **Database-level problems**: in **PostgreSQL**, once a statement fails the transaction is **aborted**; all later statements fail ("current transaction is aborted") and the commit becomes a rollback. With JPA, the failure often only appears at **flush/commit** (outside the try block), e.g. a unique violation.
- **Hibernate**: after an exception from the `EntityManager`, the persistence context is in an undefined state; the JPA spec says the transaction should be rolled back. Continuing to use the session is unsafe.

### Case 2: the exception passed through an **inner `@Transactional` proxy** first

```java
@Transactional
public void outer() {
    try {
        inventoryService.reserve(...);  // @Transactional (REQUIRED) throws RuntimeException
    } catch (OutOfStockException e) {
        // suppressed: "we'll handle it"
    }
}   // -> UnexpectedRollbackException at commit!
```

The inner proxy saw the exception leave a **participating** method and **marked the shared transaction rollback-only**. The outer method returns normally, Spring tries to commit, finds the rollback-only flag, rolls back and throws `UnexpectedRollbackException` (Q29).

### What to do instead

- **Don't swallow** exceptions in transactional code; let them propagate, or rethrow as a domain exception.
- If you must continue after a failure per item: give each item its **own transaction** (`REQUIRES_NEW` in another bean or `TransactionTemplate`), or use a **savepoint** (`NESTED`) with JDBC, or validate before writing.
- If an exception is expected and **shouldn't** roll back, declare it: `noRollbackFor` on **the inner** method too.
- Manually mark rollback when handling an error but returning normally: `TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()`.

## Q17. How would you configure rollback for a checked exception or prevent rollback for a particular exception?

### Roll back on a checked exception

```java
@Transactional(rollbackFor = PaymentDeclinedException.class)    // checked exception
public void pay(Long orderId) throws PaymentDeclinedException { ... }

@Transactional(rollbackFor = Exception.class)                   // all exceptions
public void importFile(Path file) throws IOException { ... }
```

### Prevent rollback for a specific exception

```java
@Transactional(noRollbackFor = DuplicateNotificationException.class)
public void notifyCustomer(Long id) {
    // a duplicate notification is harmless: keep the other work
}
```

### Rules

- Matching uses the **exception type hierarchy**: `rollbackFor = BusinessException.class` also covers its subclasses. The **most specific** rule wins when several match (`rollbackFor = Exception.class, noRollbackFor = WarningException.class`).
- `rollbackForClassName`/`noRollbackForClassName` match by name pattern (avoid: substring matching can surprise; since 6.0 type-based matching is preferred).
- **Every participating proxy** applies its own rules. If an inner `REQUIRED` method without `noRollbackFor` lets the exception escape, it already marked the transaction rollback-only; adding `noRollbackFor` only on the outer method doesn't help. Put the rule where the exception **leaves** a transactional boundary.
- Global default (Spring 6.2+): `@EnableTransactionManagement(rollbackOn = RollbackOn.ALL_EXCEPTIONS)`.
- Programmatic: `TransactionTemplate` rolls back on any `RuntimeException`/`Error` thrown from the callback; call `status.setRollbackOnly()` for other cases.

### Team convention (recommended)

Make business exceptions **unchecked** and let them roll back, or set `rollbackFor = Exception.class` as a project-wide default via the global setting, so nobody needs to remember the checked-exception rule.

## Q18. How does `REQUIRED` behave when a transaction already exists and when none exists?

`REQUIRED` is the default propagation.

| Situation | Behaviour |
|---|---|
| **No transaction** | Starts a **new physical transaction**; the method is its owner; commit/rollback at method exit |
| **Transaction exists** | **Joins** it: same connection, same persistence context. The inner method is a **participant**; commit happens only when the **outermost** owner returns |

```java
@Transactional                       // owner: starts T1
public void placeOrder(Cmd cmd) {
    orderRepo.save(order);           // in T1
    stockService.reserve(cmd);       // @Transactional(REQUIRED): joins T1
    outbox.add(event);               // in T1
}                                    // T1 commits: order + stock + outbox together
```

### Consequences of joining

- **One atomic unit**: if `reserve` throws, everything rolls back, including the order.
- An exception escaping a participant marks the transaction **rollback-only** even if the outer method catches it (Q16, Q29).
- The participant's `isolation`, `readOnly` and `timeout` settings are **ignored** (Q23).
- They share the **persistence context**: entities loaded by the outer method are the same instances in the inner one; changes are flushed together.

Spring distinguishes a **logical** transaction scope per method from the single **physical** database transaction underneath.

## Q19. How does `REQUIRES_NEW` affect an existing outer transaction?

### Behaviour

1. The outer transaction is **suspended**: its `EntityManager`/connection are unbound from the thread (kept aside, still open, **still holding locks**).
2. A **new, independent physical transaction** starts on a **second connection**, with its own persistence context.
3. The inner transaction **commits or rolls back on its own** when the method returns.
4. The outer transaction is **resumed**.

```java
@Transactional
public void placeOrder(Cmd cmd) {
    orderRepo.save(order);
    auditService.log("ATTEMPT", cmd);   // REQUIRES_NEW: committed immediately
    payment.charge(cmd);                // throws -> outer rolls back
}                                       // audit row REMAINS (independent commit)
```

### Effects to keep in mind

| Effect | Detail |
|---|---|
| Independent outcome | Inner commit survives outer rollback (Q30); inner rollback doesn't affect the outer unless the exception propagates and isn't caught |
| **Visibility** | The inner transaction **can't see** uncommitted changes of the outer one (different transaction); it may even **wait for locks** held by the suspended outer transaction: a **self-deadlock** (the thread waits for itself), resolved only by lock timeout |
| **Two connections** per thread | Pool demand doubles for that path; can exhaust the pool (Q31) |
| Different persistence context | Entities from the outer context are **detached** from the inner one's point of view; pass IDs, not entities |
| Exception propagation | An exception from the inner method still propagates to the outer method; if not caught there, the outer also rolls back |

### Good uses

- **Audit logs / failure records** that must persist even if the business transaction fails.
- **Per-item transactions** in a batch loop (each item commits independently).
- Allocating a number from a sequence table that must not be held locked for the whole outer transaction.

Avoid it as a general "fix" for transaction problems; it hides design issues and adds connection pressure.

## Q20. How does `NESTED` differ from `REQUIRES_NEW`? What role do savepoints and transaction-manager support play?

| | `NESTED` | `REQUIRES_NEW` |
|---|---|---|
| Physical transactions | **One** (the outer) | **Two** (outer suspended, inner independent) |
| Mechanism | JDBC **savepoint** inside the outer transaction | New connection, new transaction |
| Inner failure | Roll back **to the savepoint**; outer continues | Inner rolls back; outer unaffected |
| Inner success | Changes remain part of the outer transaction: **committed only if the outer commits** | **Committed immediately**, independent of the outer |
| Outer rollback | **Undoes the inner work too** | Inner work **stays** |
| Sees outer's uncommitted changes | **Yes** (same transaction) | No |
| Connections | 1 | 2 |
| Locks | Shared with outer | Separate (risk of waiting on the outer's locks) |

```java
@Transactional
public void importBatch(List<Row> rows) {
    for (Row r : rows) {
        try {
            rowImporter.importRow(r);         // NESTED: savepoint per row
        } catch (InvalidRowException e) {
            errors.add(r);                    // rolled back to savepoint; continue
        }
    }
}   // all good rows commit together, or none if the batch fails overall
```

### Transaction-manager support

| Manager | `NESTED` |
|---|---|
| `DataSourceTransactionManager` / `JdbcTransactionManager` | **Supported** (savepoints; `nestedTransactionAllowed = true` by default) |
| `JpaTransactionManager` | **Off by default** (`nestedTransactionAllowed = false`). Can be enabled; savepoints are created on the JDBC connection, but the **persistence context is not rolled back**: entities in memory keep the changes from the rolled-back part, and a later flush may write them again. Only safe if you `clear()`/avoid reusing those entities. Generally avoid with JPA |
| `JtaTransactionManager` | **Not supported** (JTA has no nested transactions) |
| Reactive managers (`R2dbcTransactionManager`) | Supported via savepoints in recent versions; check your version |
| Database | Must support savepoints (all major ones do) |

When `NESTED` isn't supported, Spring throws `NestedTransactionNotSupportedException`.

### Rule of thumb

- **"Partial rollback, but all-or-nothing overall"** → `NESTED` (with JDBC).
- **"Must survive outer failure"** → `REQUIRES_NEW`.
- With JPA, prefer separate transactions per item or validation before writes over `NESTED`.

## Q21. How do `SUPPORTS` and `MANDATORY` differ?

Both **join** an existing transaction. They differ when **no transaction** exists:

| | Transaction exists | No transaction |
|---|---|---|
| `SUPPORTS` | Join it | Run **non-transactionally** (no error) |
| `MANDATORY` | Join it | Throw **`IllegalTransactionStateException`** |

### `SUPPORTS`

"I don't need a transaction, but if the caller has one, I'll take part in it (see its uncommitted data, use its persistence context)."

```java
@Transactional(propagation = Propagation.SUPPORTS, readOnly = true)
public CustomerView findCustomer(Long id) { ... }
```

Caution: without a transaction, each repository call is separate; lazy loading needs an open context; Spring still creates a **transaction synchronization scope** (`SYNCHRONIZATION_ALWAYS` by default), so the same `EntityManager` may be reused across calls within the method. Behaviour differs depending on the caller, which can confuse; many teams prefer explicit `REQUIRED` + `readOnly`.

### `MANDATORY`

"I must be part of a larger unit of work; calling me alone is a bug."

```java
@Transactional(propagation = Propagation.MANDATORY)
public void debit(Long accountId, BigDecimal amount) { ... }
// Must only run inside a transfer transaction; calling it alone would let a debit
// commit without its matching credit.
```

Useful for internal domain/repository methods that are never a complete unit of work by themselves; it **documents and enforces** the design.

## Q22. How do `NOT_SUPPORTED` and `NEVER` differ?

Both run **without** a transaction. They differ when a transaction **exists**:

| | Transaction exists | No transaction |
|---|---|---|
| `NOT_SUPPORTED` | **Suspend** it, run non-transactionally, then resume | Run non-transactionally |
| `NEVER` | Throw **`IllegalTransactionStateException`** | Run non-transactionally |

### `NOT_SUPPORTED`

```java
@Transactional(propagation = Propagation.NOT_SUPPORTED)
public byte[] renderPdf(ReportData data) { ... }   // CPU-heavy, no DB writes
```

Use it for work that **must not** be inside the caller's transaction: long computations, calls to external systems, reading from a different data source without enlisting. Note: the outer transaction is only **suspended**; its connection and locks are **still held** while this method runs. It doesn't shorten lock time; it only prevents this work from joining the transaction.

### `NEVER`

```java
@Transactional(propagation = Propagation.NEVER)
public void callPaymentGateway(...) { ... }
```

Enforces "this must never be called inside a transaction", e.g. a slow remote call that would otherwise hold DB resources (Q35). Calling it from a transactional method fails fast in tests.

## Q23. A method joins an existing transaction but declares a different isolation level or read-only setting. Which settings take effect?

### Default behaviour: the **outer** transaction's settings win

Isolation, read-only flag and timeout are applied **when a physical transaction starts**. A participating method (e.g. `REQUIRED` joining) can't change them; Spring silently ignores the inner declaration (debug log only).

| Outer | Inner (`REQUIRED`) | Effective |
|---|---|---|
| `READ_COMMITTED` | `SERIALIZABLE` | **READ_COMMITTED**: the inner method doesn't get the isolation it asked for |
| read-write | `readOnly = true` | **Read-write**: the inner method can write; no read-only optimisations |
| `readOnly = true` | read-write | **Read-only**: inner writes may be **silently not flushed** (Hibernate `FlushMode.MANUAL`) or **fail** at the database (`ERROR: cannot execute UPDATE in a read-only transaction` in PostgreSQL when `BEGIN READ ONLY` was used) |
| timeout 5 s | timeout 30 s | Outer's 5 s |

### Make mismatches fail fast

```java
@Bean
PlatformTransactionManager transactionManager(EntityManagerFactory emf) {
    JpaTransactionManager tm = new JpaTransactionManager(emf);
    tm.setValidateExistingTransaction(true);   // throws IllegalTransactionStateException
    return tm;
}
```

With `validateExistingTransaction = true`, joining a transaction with an incompatible isolation level, or a **read-write** method joining a **read-only** transaction, throws `IllegalTransactionStateException`.

### Getting different settings

Use `REQUIRES_NEW` (a new physical transaction with its own isolation/read-only), at the cost of a second connection and independent commit. Or restructure so the outer method declares the needed settings.

## Q24. Does a read-only transaction necessarily prevent database writes? How would you verify the behavior of your stack?

**No, not necessarily.** `readOnly = true` is a **hint**; enforcement depends on every layer.

| Layer | Behaviour |
|---|---|
| Spring | Passes the flag to the transaction manager; doesn't block writes itself |
| **Hibernate** (via `JpaTransactionManager`) | `FlushMode.MANUAL` + read-only session: **changes to managed entities aren't flushed** (silently ignored). But **explicit SQL still runs**: `@Modifying` JPQL updates, native queries, `em.flush()` called manually, `JdbcTemplate` on the same connection |
| JDBC `Connection.setReadOnly(true)` | Driver-dependent: **PostgreSQL** (`readOnlyMode=transaction`, default) sends `BEGIN READ ONLY` → database rejects writes. With `readOnlyMode=ignore` nothing happens. MySQL Connector/J sets session read-only → writes fail. Oracle: driver-dependent (`SET TRANSACTION READ ONLY` is used by some configurations); **verify** |
| Database | Enforces only if told (READ ONLY transaction); a replica rejects writes anyway |
| Plain `DataSourceTransactionManager` | Sets `Connection.setReadOnly(true)`; with `enforceReadOnly = true` it also executes `SET TRANSACTION READ ONLY` explicitly |
| Joined transaction | If the read-only method joins a read-write transaction, nothing is read-only (Q23) |

### How to verify

**Check 1: an integration test** against the real database (Testcontainers, same driver version and properties as production).

```java
@Test
void readOnlyTransactionRejectsNativeWrite() {
    TransactionTemplate ro = new TransactionTemplate(txManager);
    ro.setReadOnly(true);
    assertThatThrownBy(() -> ro.executeWithoutResult(s ->
            jdbcClient.sql("UPDATE product SET price = 1 WHERE id = 1").update()))
        .isInstanceOf(DataAccessException.class)
        .hasMessageContaining("read-only transaction");
}

@Test
void readOnlyTransactionDoesNotFlushEntityChanges() {
    Long id = createProduct("Pen", "10.00");
    productService.renameInReadOnlyTx(id, "Changed");      // modifies managed entity
    assertThat(productRepository.findById(id).orElseThrow().getName()).isEqualTo("Pen");
}
```

**Check 2: watch the wire.** Enable PostgreSQL statement logging (`log_statement = 'all'` on a test DB) or driver logging to see `BEGIN READ ONLY`.
**Check 3: the effective configuration.** Driver properties (`readOnlyMode`), transaction manager type, `validateExistingTransaction`.

### Lesson

Treat `readOnly` as an **optimisation and documentation**, not a security control. If writes must be impossible, use a **database user without write privileges** or a read replica.

## Q25. What is transaction synchronization, and what role does `TransactionSynchronizationManager` play?

### Transaction synchronization

A mechanism that lets code **register callbacks** tied to the lifecycle of the current transaction:

```java
public interface TransactionSynchronization {
    default void beforeCommit(boolean readOnly) { }   // e.g. Hibernate flush
    default void beforeCompletion() { }
    default void afterCommit() { }                    // only after a successful commit
    // STATUS_COMMITTED / ROLLED_BACK / UNKNOWN
    default void afterCompletion(int status) { }
    default void suspend() { }
    default void resume() { }
}
```

### `TransactionSynchronizationManager`

A central class holding **per-thread transaction state** in `ThreadLocal`s:

| Thread-bound state | Used for |
|---|---|
| **Resources** map (`DataSource` → `ConnectionHolder`, `EntityManagerFactory` → `EntityManagerHolder`) | Repositories, `JdbcTemplate`, `@PersistenceContext` proxies find "the current connection/EntityManager" here; this is how they all share one transaction |
| **Synchronizations** list | Callbacks registered for this transaction |
| Current transaction name, read-only flag, isolation level, "actual transaction active" | Introspection, routing data sources |

```java
boolean active = TransactionSynchronizationManager.isActualTransactionActive();
boolean ro     = TransactionSynchronizationManager.isCurrentTransactionReadOnly();
String name    = TransactionSynchronizationManager.getCurrentTransactionName();
```

### Who uses it

- `DataSourceUtils.getConnection()` and the JPA shared `EntityManager` proxy to obtain the bound resource.
- Hibernate session flush via `beforeCommit`.
- `@TransactionalEventListener` (Q27) registers a synchronization to publish at the right phase.
- Spring's cache abstraction with `TransactionAwareCacheDecorator` (put/evict after commit).
- Your own after-commit actions (Q26).

Because it's **ThreadLocal**-based, the transaction context doesn't follow work to other threads (Q28).

## Q26. How would you arrange for an action to execute only after a successful commit?

Example: send an "order confirmed" email or evict a cache entry only if the order really committed.

### Option 1: `@TransactionalEventListener` (preferred)

```java
public record OrderPlaced(Long orderId, String email) { }

@Service
class OrderService {
    private final ApplicationEventPublisher events;
    ...
    @Transactional
    public Long placeOrder(PlaceOrder cmd) {
        Order order = orderRepository.save(Order.from(cmd));
        // held until commit
        events.publishEvent(new OrderPlaced(order.getId(), cmd.email()));
        return order.getId();
    }
}

@Component
class OrderEmailListener {
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)   // default phase
    public void onOrderPlaced(OrderPlaced e) {
        emailClient.sendConfirmation(e.email(), e.orderId());
    }
}
```

### Option 2: register a synchronization directly

```java
@Transactional
public void updatePrice(Long productId, BigDecimal price) {
    productRepository.updatePrice(productId, price);
    TransactionSynchronizationManager.registerSynchronization(
            new TransactionSynchronization() {
                @Override public void afterCommit() { priceCache.evict(productId); }
            });
}
```

### Important details

- If the transaction **rolls back**, the after-commit action **doesn't run**. That is the goal.
- The after-commit callback runs **after** the commit; the transaction resources are still bound but the transaction is finished. **Database writes** in the listener need `@Transactional(propagation = REQUIRES_NEW)` on the listener, otherwise they run without a proper transaction or are lost.
- Exceptions in after-commit listeners **don't** roll back anything (already committed); they are propagated to the caller in some setups or just logged. Don't let the caller think the operation failed.
- If the publishing method runs **without** a transaction, the event is dropped unless `fallbackExecution = true`.
- **Not guaranteed delivery**: if the process crashes right after commit, the action never happens. For must-happen actions (Kafka events, payments), use the **transactional outbox** (Q37).
- For slow actions, make the listener `@Async` so the request isn't delayed.

## Q27. How does publishing an ordinary application event inside a transaction differ from using a transaction-bound listener?

| | Ordinary `@EventListener` | `@TransactionalEventListener` |
|---|---|---|
| When it runs | **Immediately**, synchronously, during `publishEvent()` | At a **transaction phase**: `AFTER_COMMIT` (default), `AFTER_ROLLBACK`, `AFTER_COMPLETION`, `BEFORE_COMMIT` |
| Transaction context | Runs **inside** the publisher's transaction (same thread, same connection) | After commit: transaction finished; `BEFORE_COMMIT`: still inside |
| Exception in listener | Propagates to the publisher → can **roll back** the business transaction | After commit: can't roll back the business operation |
| Sees uncommitted data | Yes | After commit: data is committed |
| If the transaction rolls back | The listener **already ran** (email sent for an order that doesn't exist!) | `AFTER_COMMIT` listener **doesn't run** |
| No transaction active | Runs normally | Skipped unless `fallbackExecution = true` |

### Example of the difference

```java
@EventListener
public void audit(OrderPlaced e) { auditRepository.save(...); }
// Runs inside the order transaction: audit row commits or rolls back WITH the order.
// Good for "must be atomic with the business change".

@TransactionalEventListener
public void email(OrderPlaced e) { emailClient.send(...); }
// Runs only once the order has committed: no emails for rolled-back orders.
```

### Choosing

- Side effect that must be **atomic** with the business data (write in same DB) → ordinary `@EventListener` (or just call the code), or `BEFORE_COMMIT`.
- Side effect **outside the database** that must only happen for committed data → `AFTER_COMMIT`.
- Compensation/notification when a transaction failed → `AFTER_ROLLBACK`.
- Must-not-be-lost integration events → outbox, not listeners.

## Q28. What happens to transaction context when work moves to another thread or an asynchronous event listener?

### The rule

Spring's transaction context lives in **`ThreadLocal`s** (Q25). Code running on **another thread** does **not** see the caller's transaction: no shared connection, no shared persistence context, no shared commit/rollback.

```java
@Transactional
public void placeOrder(Cmd cmd) {
    Order order = orderRepository.save(Order.from(cmd));     // not yet committed
    CompletableFuture.runAsync(() -> invoiceService.create(order.getId()));
    // other thread: no transaction from here; it may run BEFORE the order commits
    // and not find the order at all (READ COMMITTED), or create an invoice for an
    // order that later rolls back.
}
```

### Common cases

| Case | Effect |
|---|---|
| `@Async` method | Runs on a task executor thread; if it's `@Transactional`, it starts its **own** transaction; the caller's may not be committed yet |
| `CompletableFuture`, `ExecutorService`, parallel streams | No transaction unless the task code starts one |
| Virtual threads (Java 21) | Same rule: a new virtual thread has no bound resources |
| `@TransactionalEventListener` + `@Async` | Runs after commit on another thread: data is committed and visible. Its DB work needs its own `@Transactional` |
| `@EventListener` + `@Async` | Runs immediately on another thread, possibly **before** commit: race conditions |
| Passing **entities** to another thread | Detached (or worse, shared with a non-thread-safe `EntityManager`): lazy loading fails, concurrent modification. Pass **IDs** and reload |
| Reactive (WebFlux, R2DBC) | ThreadLocals don't work; use reactive transactions (`TransactionalOperator`, `@Transactional` on reactive methods with `R2dbcTransactionManager`), with context carried in the **Reactor Context** |

### Correct patterns

```java
@Transactional
public void placeOrder(Cmd cmd) {
    Order order = orderRepository.save(Order.from(cmd));
    events.publishEvent(new OrderPlaced(order.getId()));
}

@Component
class InvoiceListener {
    @Async
    @TransactionalEventListener                         // after commit, other thread
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void on(OrderPlaced e) {
        invoiceService.createFor(e.orderId());          // reload by ID in its own tx
    }
}
```

- A transaction can't be "shared" across threads: one physical connection must not be used concurrently.
- For durability across crashes (async work must eventually happen), use an outbox or a job table, not in-memory async.

# Part 3: Advanced — Failure Scenarios and Production Diagnosis

## Q29. An inner operation marks a shared transaction rollback-only, but the outer method catches the exception and returns normally. What happens when the outer operation completes?

### Scenario

```java
@Service
class OrderService {
    @Transactional
    public void placeOrder(Cmd cmd) {
        orderRepository.save(Order.from(cmd));
        try {
            loyaltyService.addPoints(cmd.customerId(), 50);   // @Transactional (REQUIRED)
        } catch (LoyaltyException e) {                         // RuntimeException
            log.warn("points not added, continuing", e);        // swallowed
        }
    }
}
```

### What happens

1. `addPoints` **joins** the outer transaction (participant).
2. It throws `LoyaltyException`; its proxy sees a rollback-worthy exception leaving a participating method. It can't roll back a transaction it doesn't own, so it marks the **shared transaction rollback-only** (`globalRollbackOnParticipationFailure = true` by default).
3. The outer method catches the exception and **returns normally**.
4. The outer proxy tries to **commit**, sees the rollback-only flag, **rolls back everything** (including the order), and throws:

```text
org.springframework.transaction.UnexpectedRollbackException:
Transaction silently rolled back because it has been marked as rollback-only
```

The caller sees an exception although the code "handled" the error, and **the order is not saved**.

### Why Spring does this

Atomicity: once part of a unit of work failed, committing the rest silently would leave inconsistent data. Spring makes the problem **visible** instead.

### Fixes depending on intent

| Intent | Fix |
|---|---|
| Points are optional; order must succeed anyway | Run points in **its own transaction**: `REQUIRES_NEW` on `addPoints` (separate bean), or do it **after commit** via an event (Q26) |
| `LoyaltyException` is an expected outcome that shouldn't poison the transaction | `@Transactional(noRollbackFor = LoyaltyException.class)` on **`addPoints`** (the participant), or check the condition first and return a result instead of throwing |
| Everything should fail together | Don't catch: let it propagate |
| Partial rollback of only the points work (JDBC) | `NESTED` with a savepoint |

Setting `globalRollbackOnParticipationFailure = false` on the transaction manager changes the global behaviour (the participant's failure no longer marks the transaction rollback-only); it's risky and rarely the right answer.

## Q30. An inner `REQUIRES_NEW` transaction commits, but the outer transaction later rolls back. Which changes remain?

```java
@Transactional
public void transfer(TransferCmd cmd) {
    transferRepository.save(Transfer.pending(cmd));                // outer T1
    auditService.record("TRANSFER_REQUESTED", cmd);  // REQUIRES_NEW T2 -> COMMIT
    accountService.debit(cmd.from(), cmd.amount());               // T1
    throw new IllegalStateException("limit exceeded");           // T1 -> ROLLBACK
}
```

| Change | Transaction | Final state |
|---|---|---|
| `transfer` row | T1 (outer) | **Rolled back**, gone |
| Debit | T1 | **Rolled back** |
| Audit record | T2 (`REQUIRES_NEW`) | **Remains**: it committed independently before T1 rolled back |

### Consequences to design for

- The audit says "TRANSFER_REQUESTED" for a transfer that doesn't exist. That's often **intended** (record attempts), but readers of the audit must understand it. Record outcomes too (`TRANSFER_FAILED` via `AFTER_ROLLBACK` listener or the error handler).
- Data written in T2 **can't reference** uncommitted data from T1 (a foreign key to the transfer row would fail or block: T2 can't see T1's insert, and might wait on its locks).
- If T2 updates a row T1 already locked → **self-deadlock**: the thread waits for its own suspended transaction until lock timeout.
- **Reverse case**: T2 fails and rolls back while T1 commits: T1's data remains, T2's doesn't (if the exception was caught).

This independence is exactly why `REQUIRES_NEW` exists; use it only for work that is **meant** to outlive the outer transaction.

## Q31. How can `REQUIRES_NEW` affect database connection demand and contribute to pool exhaustion?

### Why it needs two connections

The outer transaction is **suspended, not closed**: its connection stays borrowed (and its locks held) while the inner transaction borrows **another** connection. A request path with one level of `REQUIRES_NEW` needs **2 connections at the same time**; nested levels need more.

### How the pool deadlocks

```text
Hikari pool size = 10, 10 concurrent requests:
  each request: outer tx holds 1 connection, then calls REQUIRES_NEW -> needs a 2nd
  all 10 connections are held by outer transactions
  every request waits for a connection that only another waiting request can free
  -> nobody progresses -> connectionTimeout (30 s) -> SQLTransientConnectionException
```

This is **pool starvation deadlock**. It appears only under load, so tests with a few requests pass.

### Prevention

| Measure | Detail |
|---|---|
| **Avoid `REQUIRES_NEW` on hot paths** | Use after-commit events, outbox, or restructure into sequential short transactions (`TransactionTemplate`) instead of nested ones |
| Size the pool for the nesting | HikariCP's guidance: `pool size ≥ Tn × (Cm − 1) + 1` where Tn = max concurrent threads, Cm = max simultaneous connections per thread. With 10 threads and Cm = 2: at least 11 |
| **Limit concurrency** | Bound the number of threads that can enter this path (bulkhead/semaphore) below what the pool can serve |
| Short `connectionTimeout` (2–3 s) | Fail fast and visibly instead of piling up |
| Detect | Hikari metrics: `active = max`, `pending` high, threads blocked in `HikariPool.getConnection` inside `TransactionInterceptor` (thread dump); `leakDetectionThreshold` logs holders |
| Virtual threads | Many more concurrent requests reach the pool → starvation even sooner; size the bulkhead to the pool |

### Related trap

The same doubling happens when a `@Transactional` method calls code that **acquires a connection outside the transaction** (e.g. a different `DataSource`/`JdbcTemplate` not bound to the transaction manager, or `NOT_SUPPORTED` methods that query).

## Q32. Two database transactions deadlock. How would you investigate their queries, lock acquisition order, and transaction duration?

### What a deadlock is

```text
T1: UPDATE account ... WHERE id = 1;  -- locks 1
                                      T2: UPDATE account ... WHERE id = 2;  -- locks 2
T1: UPDATE account ... WHERE id = 2;  -- waits T2
                                      T2: UPDATE account ... WHERE id = 1;  -- waits T1
-> cycle: the database detects it and aborts one (the "victim")
```

PostgreSQL: `ERROR: deadlock detected` (SQLSTATE **40P01**), checked after `deadlock_timeout` (default 1 s). Spring translates it to `CannotAcquireLockException` / `PessimisticLockingFailureException`.

### Investigation steps

1. **Get the database's deadlock report**, which names both statements and the locks involved (where to find it per database is in the table below).
2. **Map statements to code paths**: `application_name` per service, SQL comments, APM traces with the failed span; find the two use cases (e.g. "transfer A→B" and "transfer B→A", or "order update" vs "nightly batch").
3. **Reconstruct lock acquisition order**: which rows/tables each transaction locks first. Include **implicit locks**: foreign key checks (inserting a child takes a share lock on the parent row), unique index checks, `SELECT ... FOR UPDATE`, Hibernate **flush order** (inserts, updates, deletes in its own order, not your code order), cascades, triggers.
4. **Measure transaction duration**: long transactions widen the deadlock window. `pg_stat_activity.xact_start`, Spring/APM transaction spans; look for HTTP calls or user waits inside transactions.
5. **Reproduce** with two sessions/threads in an integration test.

| Database | Where the deadlock report is |
|---|---|
| PostgreSQL | Server log entry (`Process 1234 waits for ShareLock on transaction 5678; blocked by process 4321`, followed by both statements). Enable `log_lock_waits = on` to also log long waits |
| MySQL | `SHOW ENGINE INNODB STATUS` → "LATEST DETECTED DEADLOCK"; `innodb_print_all_deadlocks = ON` to log all |
| SQL Server | `system_health` Extended Events session → `xml_deadlock_report` (deadlock graph) |
| Oracle | `ORA-00060` and the trace file with the deadlock graph |

### Fixes

| Cause | Fix |
|---|---|
| Inconsistent lock order | Always lock rows in a **consistent order** (e.g. sort account IDs; `SELECT ... FOR UPDATE ... ORDER BY id` up front) |
| Long transactions | Shorten them; move external calls out |
| Lock escalation / range locks (SQL Server, MySQL gap locks) | Better indexes so fewer rows/ranges are locked; consider RCSI in SQL Server; READ COMMITTED in MySQL for some workloads |
| Missing index on FK columns | Index FKs (parent deletes/updates otherwise scan and lock children) |
| Batch job vs online traffic on same rows | Smaller batches, run at quiet times, or `SKIP LOCKED` patterns |
| Unavoidable occasional deadlocks | **Retry** the whole transaction (idempotently) a few times with jitter |

```java
@Retryable(retryFor = PessimisticLockingFailureException.class, maxAttempts = 3,
           backoff = @Backoff(delay = 50, random = true))
public void transfer(TransferCmd cmd) { transferTx.execute(cmd); }  // tx inside the retry
```

## Q33. Two requests read the same value and then overwrite each other's updates. Why might a transaction alone be insufficient to prevent this?

### The lost update

```text
T1 (READ COMMITTED)                    T2 (READ COMMITTED)
SELECT stock FROM product WHERE id=7;  SELECT stock FROM product WHERE id=7;
--> 10                                 --> 10
UPDATE product SET stock = 9 ...;      
COMMIT;                                UPDATE product SET stock = 9 ...;  (should be 8)
                                       COMMIT;
```

Both transactions were **atomic** and saw only **committed** data, yet one update is lost. READ COMMITTED (the default in PostgreSQL, Oracle and SQL Server) **allows** this: each statement sees the latest committed data, but nothing stops T2 from writing a value computed from a stale read. The JPA pattern `find → setStock(getStock() - 1) → flush` is exactly this read-modify-write.

### What actually prevents it

| Technique | How |
|---|---|
| **Atomic update** | `UPDATE product SET stock = stock - 1 WHERE id = 7 AND stock >= 1`: the database reads and writes under the row lock |
| **Optimistic locking** | `@Version`: T2's `UPDATE ... WHERE version = 3` updates 0 rows → exception → retry |
| **Pessimistic locking** | `SELECT ... FOR UPDATE` (`@Lock(PESSIMISTIC_WRITE)`): T2 waits until T1 commits, then reads 9 |
| **Higher isolation** | PostgreSQL **REPEATABLE READ**: T2's update fails with `40001 could not serialize access due to concurrent update` → retry. **SERIALIZABLE** also detects write skew. (MySQL REPEATABLE READ does **not** prevent this: its update reads the latest row version) |

### Why the transaction "isn't enough"

A transaction guarantees atomicity and a certain isolation level, not **serial execution**. With MVCC, readers don't block writers, so two transactions happily read the same snapshot value. Preventing lost updates needs **either locks, version checks, a stronger isolation level with retries, or single-statement updates**.

### HTTP-level version

The same problem occurs **across requests** (user A and B edit the same product form). No database transaction spans both requests, so use a version/ETag (`If-Match`) and reject stale writes with 412.

## Q34. How would you choose an isolation level for an inventory or payment operation while balancing correctness and throughput?

### Start from the invariant, not the isolation level

| Operation | Invariant | Typical choice |
|---|---|---|
| Reserve stock | `stock` never negative; no lost decrements | **READ COMMITTED + atomic conditional update** (`stock = stock - :q WHERE stock >= :q`), plus `CHECK (stock >= 0)` |
| Transfer money between accounts | No money created or lost; balance ≥ 0 | READ COMMITTED + **`SELECT ... FOR UPDATE` on both accounts in id order** (or conditional updates) + double-entry ledger + idempotency key |
| Booking with "no overlapping reservations" | No two bookings overlap | PostgreSQL **exclusion constraint**, or SERIALIZABLE with retry, or lock the parent resource row |
| Payment status change | Valid state transitions only | Guarded update `WHERE status = 'AUTHORIZED'` + `@Version` |
| Consistent report over many tables | One point-in-time view | **REPEATABLE READ** (PostgreSQL snapshot) read-only, or replica |
| Complex multi-row rules hard to express with locks (on-call doctors, credit limits across accounts) | Rule holds under concurrency | **SERIALIZABLE** + automatic retry on `40001` |

### Throughput considerations

- **Higher isolation ≠ always slower**, but it adds **aborts** (PostgreSQL REPEATABLE READ/SERIALIZABLE) or **blocking** (SQL Server/MySQL locking levels). Under contention on hot rows, abort-and-retry loops waste work.
- **Targeted locks** at READ COMMITTED usually give the best throughput: only the rows that matter are locked, for a short time.
- Keep transactions **short** whatever the level: no remote calls inside.
- Hot rows (one merchant account receiving thousands of credits/s) need **design** changes (append-only ledger entries + periodic balance aggregation, sharded counters), not isolation tweaks.

### Making SERIALIZABLE practical (when chosen)

```java
@Retryable(retryFor = {CannotAcquireLockException.class,
                       ConcurrencyFailureException.class},
           maxAttempts = 5, backoff = @Backoff(delay = 20, multiplier = 2, random = true))
public void allocate(Request r) {
    serializableTx.executeWithoutResult(s -> doAllocate(r));   // isolation SERIALIZABLE
}
```

Retries require the transaction body to be **idempotent** and side-effect-free outside the DB.

### Decision summary I'd give

"I use READ COMMITTED as the baseline and protect each invariant explicitly: atomic conditional updates for counters, `FOR UPDATE` in a fixed order for multi-row money movements, `@Version` for user edits, and database constraints as the safety net. I raise isolation to SERIALIZABLE with retries only for rules that can't be expressed with row locks or constraints, and I verify with concurrent integration tests."

## Q35. A transactional method makes a slow HTTP call while holding database resources. What problems can this cause, and how would you redesign the boundary?

### The problem code

```java
@Transactional
public void confirmOrder(Long orderId) {
    Order order = orderRepository.findByIdForUpdate(orderId);      // row lock taken
    FraudResult fraud = fraudClient.check(order);                   // HTTP: 200 ms .. 30 s
    order.confirm(fraud);
}  // commit, lock released
```

### Problems

| Problem | Why |
|---|---|
| **Connection held** for the whole HTTP call | Pool of 20 + fraud service slow (5 s) + 10 req/s → pool exhausted in 2 s; **every** endpoint fails (File 13, Q40–41) |
| **Locks held** | Other requests touching that order (or rows locked by earlier statements) wait; deadlock risk rises |
| **Long transactions** in the database | PostgreSQL: blocks vacuum cleanup (bloat), holds snapshot; Oracle: undo growth |
| **Timeouts misaligned** | HTTP timeout 30 s, transaction timeout none, client timeout 10 s: the user gives up while DB resources stay held |
| **Inconsistent outcomes** | HTTP call succeeds (side effect happened remotely) but the transaction rolls back later (flush error, timeout): remote state and local state disagree (Q36) |
| **Retries multiply** | A retried request repeats the remote call: duplicates unless idempotent |

### Redesign: split into short transactions around the remote call

```java
public void confirmOrder(Long orderId) {
    // T1: read what's needed, mark the step as in progress (short)
    FraudRequest req = tx.execute(s -> orderService.startFraudCheck(orderId));

    // No transaction, no connection: remote call with timeout, retry, circuit breaker
    FraudResult fraud = fraudClient.check(req);          // idempotency key = orderId

    // T2: apply the result with a guarded update (short)
    tx.executeWithoutResult(s -> orderService.applyFraudResult(orderId, fraud));
}
```

```java
@Transactional
public void applyFraudResult(Long orderId, FraudResult fraud) {
    Order order = orderRepository.findById(orderId).orElseThrow();
    order.applyFraud(fraud);      // valid only from FRAUD_CHECK_PENDING; @Version protects
}
```

### Other options

- **Asynchronous**: commit the order as `PENDING_FRAUD_CHECK`, publish an event via outbox; a consumer calls the fraud service and updates the order. The user sees "processing".
- **Call before the transaction** if the remote call needs only request data.
- Set **HTTP client timeouts** (connect + read), and a `@Transactional(timeout = ...)` / statement timeout as a safety net.
- Use `Propagation.NEVER` on client wrapper methods so calling them inside a transaction fails in tests (Q22).
- A **state machine** with explicit intermediate states and a **reconciliation job** for orders stuck in an intermediate state.

## Q36. An order operation saves an order, calls a payment service, and updates payment status. What can a local transaction undo if payment succeeds but the database later rolls back?

### What a local transaction can and can't undo

```text
@Transactional
1. INSERT order (PENDING)                 <- undone by rollback
2. POST /payments  -> card CHARGED        <- NOT undone: happened in another system
3. UPDATE order SET payment = PAID        <- undone by rollback
4. COMMIT fails (constraint, timeout, DB failover)
Result: customer charged, no order in our database
```

A local rollback undoes only changes **in that database connection**. The payment provider's charge, messages already sent, emails, files written, and calls to other services are **outside** it.

### Design that handles it

**Step 1: persist intent first, in its own short transaction.**
Insert the order as `PAYMENT_PENDING` with a unique **payment idempotency key** (e.g. `order-{id}`) and commit.

**Step 2: call the payment provider outside any transaction.**
Pass the idempotency key so retries never double-charge. Record the provider's reference.

**Step 3: record the outcome in a second short transaction.**
Guarded update: `UPDATE orders SET status = 'PAID', payment_ref = ? WHERE id = ? AND status = 'PAYMENT_PENDING'`, plus an outbox event.

**Step 4: recover from failures between steps.**
A **reconciliation job** finds orders stuck in `PAYMENT_PENDING` for more than N minutes, asks the provider for the status by idempotency key, and then either completes the order or marks it failed. **Webhooks** from the provider update the same state idempotently.

**Step 5: compensate when the business transaction can't complete.**
If the order can't be fulfilled after a successful charge (stock gone), issue a **refund** (compensating action) and record it. Use authorise-then-capture where possible: authorise first, capture only after the order is confirmed, void the authorisation otherwise.

### Why not a distributed transaction?

Payment providers don't take part in XA/2PC. The realistic guarantees are: **idempotency** (no double charge), **durable intent** (we always know a payment may exist), and **reconciliation + compensation** (we converge to a correct state). This is a **saga**.

```text
order: PAYMENT_PENDING --charge ok--> PAID --fulfil--> CONFIRMED
                 |                        \--cannot fulfil--> REFUND_PENDING --> REFUNDED
                 \--charge failed / timeout & provider says no charge--> PAYMENT_FAILED
```

## Q37. A database commit succeeds, but publishing a corresponding Kafka event fails. Why is an after-commit callback alone insufficient to guarantee eventual publication?

### The after-commit approach

```java
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void publish(OrderPlaced e) {
    kafkaTemplate.send("orders", e.orderId().toString(), e);
}
```

### Why it can lose events

| Failure | Result |
|---|---|
| Kafka is down or times out; send fails | The DB commit already happened; the exception can't roll it back. The event is **lost** unless retried somewhere durable |
| **Process crashes** (deploy, OOM, kill) after commit but before or during the send | The in-memory event is gone; nothing remembers it should be sent |
| Send is asynchronous (`send()` returns a future) and the app shuts down before the broker acks | Lost |
| Retrying in memory | Still lost on crash; also blocks request threads |

The core issue: the database commit and the Kafka send are **two separate systems** with no shared atomic commit (the **dual-write problem**). After-commit only ensures you don't publish events for **rolled-back** data; it doesn't ensure you **always** publish for committed data.

### The fix: transactional outbox

```sql
CREATE TABLE outbox_event (
    id            UUID PRIMARY KEY,
    aggregate_id  VARCHAR(64)  NOT NULL,
    type          VARCHAR(100) NOT NULL,
    payload       JSONB        NOT NULL,
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT now(),
    published_at  TIMESTAMPTZ
);
CREATE INDEX ix_outbox_unpublished ON outbox_event (created_at) WHERE published_at IS NULL;
```

```java
@Transactional
public Long placeOrder(PlaceOrder cmd) {
    Order order = orderRepository.save(Order.from(cmd));
    outboxRepository.save(OutboxEvent.of("OrderPlaced", order.getId(), payloadOf(order)));
    return order.getId();                      // order + event commit atomically
}
```

A **relay** publishes outbox rows:

- **CDC** (Debezium reading the PostgreSQL WAL, outbox event router), or
- a **poller**: `SELECT ... WHERE published_at IS NULL ORDER BY created_at LIMIT 100 FOR UPDATE SKIP LOCKED`, send to Kafka and wait for the ack, then set `published_at`.

### Guarantees and consequences

- **At-least-once** delivery: the relay may send an event twice (crash after send, before marking). Consumers must be **idempotent** (dedupe by event ID).
- **Ordering** per aggregate: use the aggregate ID as the Kafka key; the relay preserves order per key.
- **Cleanup**: delete or partition old outbox rows.
- Alternative: **Kafka transactions** only make Kafka-to-Kafka processing exactly-once; they don't make a DB commit and a Kafka send atomic (except via the outbox/CDC or listen-to-yourself patterns).

## Q38. A database fails between debiting one account and crediting another. How would you reason about atomicity and determine the final transaction outcome?

### Case 1: both updates in **one local transaction** in one database

```sql
BEGIN;
UPDATE account SET balance = balance - 500 WHERE id = 1;
-- database crashes here
UPDATE account SET balance = balance + 500 WHERE id = 2;
COMMIT;
```

- **No commit record** was written to the WAL/redo log, so on restart **crash recovery** rolls the transaction back (in PostgreSQL the transaction is simply never marked committed; its row versions are invisible). The debit **does not survive**. Atomicity holds.
- If the crash happened **after** the commit record was flushed, both changes survive (durability), even if the client never got the "OK".

### The hard part: the client doesn't know the outcome

If the connection breaks **during `COMMIT`**, the application gets an exception but the transaction **may or may not** have committed (**in-doubt / unknown outcome**). Retrying blindly can transfer the money twice.

How to determine the outcome:

1. Every transfer has a **unique ID / idempotency key** stored **in the same transaction** (`transfer` row with a unique constraint).
2. After reconnecting, **query by that ID**: row exists → committed; no row → not committed, safe to retry.
3. Retrying with the same key is safe anyway: a duplicate insert hits the unique constraint and returns the original result.
4. With a **failover** to a replica (async replication), a transaction acknowledged as committed on the old primary might be **missing** on the new primary (data-loss window). Synchronous replication (`synchronous_commit = remote_apply` / `on` with sync standbys, Aurora/RDS Multi-AZ semantics) closes that window; otherwise reconciliation must check.

### Case 2: accounts in **different databases or services**

There is no single atomic commit. Use a **saga with a ledger**:

```text
1. Transfer record: INITIATED (idempotency key)          [service A DB]
2. Debit account 1 with reference transferId             [bank/ledger 1]
3. Credit account 2 with reference transferId            [bank/ledger 2]
4. Transfer: COMPLETED
Failure after 2: retry 3 (idempotent by transferId) or compensate by reversing 2;
state is always discoverable from the transfer record and the ledgers.
```

### Reasoning checklist

- Which **single resource** owns the atomic commit? Everything within it is all-or-nothing.
- Where is the **record of intent** (transfer ID) stored, so the outcome can be checked after any failure?
- Are all steps **idempotent** by that ID?
- Is there a **reconciliation** process comparing ledgers and fixing stuck transfers?
- What is the **replication** guarantee on failover?

## Q39. A method annotated with `@Transactional` leaves partial updates behind after failure. How would you investigate interception, rollback rules, propagation, and participating resources?

### 1. Was the method actually intercepted?

| Check | How |
|---|---|
| Self-invocation (`this.method()`) | Look at the call site (Q15) |
| `private` / `final` / `static` method, `final` class (Kotlin without all-open) | Code inspection (Q14) |
| Bean created with `new`, not by Spring | No proxy at all |
| Called during `@PostConstruct` / constructor | Proxy not used for self-calls; transactions may not be applied yet |
| Wrong annotation import | `jakarta.transaction.Transactional` works in Spring, but has **different rollback attributes** (`rollbackOn`, `dontRollbackOn`); a custom/other `@Transactional` does nothing |
| Transaction management enabled | Spring Boot does it; plain Spring needs `@EnableTransactionManagement` |

**Verify at runtime:** log `TransactionSynchronizationManager.isActualTransactionActive()` and the transaction name inside the method; enable `logging.level.org.springframework.transaction.interceptor=TRACE` to see "Getting transaction for [...]".

### 2. Did the rollback rule apply?

- **Checked exception** thrown → commit by default (Q11).
- Exception **caught and swallowed** inside the method → commit (Q16).
- `noRollbackFor` covering it.
- Exception thrown **after** the method returned (in a controller) → too late.

### 3. Propagation: were the updates in the same transaction?

- Inner methods with **`REQUIRES_NEW`** commit independently (Q19, Q30).
- **`NOT_SUPPORTED` / `SUPPORTS` without transaction**: those writes auto-committed individually.
- Spring Data repository methods called **outside** the transaction each commit on their own.
- Work done in **another thread** (`@Async`, `CompletableFuture`) isn't part of it (Q28).

### 4. Were all resources managed by the same transaction manager?

| Situation | Effect |
|---|---|
| **Two `DataSource`s** (two databases), `@Transactional` uses the primary manager | Writes to the second DB are **auto-committed** or in another transaction |
| `JdbcTemplate` built on a **different `DataSource` bean** (or a raw, non-proxied `DataSource`) than the `JpaTransactionManager`'s | Its statements use another connection: not rolled back |
| Writes to **Kafka, Redis, files, remote APIs** | Never rolled back by a DB transaction |
| **DDL** in MySQL/Oracle | Implicit commit in the middle of the transaction |
| **MyISAM** tables (MySQL) | Non-transactional engine |
| Database **triggers** with autonomous transactions (Oracle `PRAGMA AUTONOMOUS_TRANSACTION`) | Commit independently |
| Connection `autoCommit` forced `true` by a pool setting | Every statement commits |

### 5. Reproduce and prove

Write an integration test (Testcontainers) that calls the method, forces a failure after the first write, and asserts **no rows** were changed. Use the transaction debug logs to see begin/commit/rollback and which connection each statement used.

## Q40. How would you test transaction behavior—including rollback, nested calls, independent commits, concurrent updates, and failures near the commit boundary?

### Ground rules

- Test against the **real database engine** (PostgreSQL via **Testcontainers**), not H2: isolation, locking and error behaviour differ.
- Don't wrap these tests in the test framework's transaction: `@DataJpaTest` and `@Transactional` test methods **roll back at the end**, and the code under test then **joins** the test's transaction, hiding commit behaviour. Use `@SpringBootTest` without `@Transactional` (clean up explicitly), or `@Transactional(propagation = NOT_SUPPORTED)` on the test.
- Use `TransactionTemplate` in tests to set up data in committed transactions.

### 1. Rollback on failure

```java
@Test
void transferRollsBackWhenCreditFails() {
    Long a = accounts.create(1000), b = accounts.createClosed();   // credit will fail
    assertThatThrownBy(() -> transferService.transfer(a, b, new BigDecimal("500")))
        .isInstanceOf(AccountClosedException.class);
    assertThat(accounts.balance(a)).isEqualByComparingTo("1000");  // debit undone
    assertThat(transferRepository.count()).isZero();
}
```

Also test **checked exceptions** and `rollbackFor` configuration explicitly.

### 2. Nested calls and rollback-only

```java
@Test
void swallowedParticipantFailureCausesUnexpectedRollback() {
    assertThatThrownBy(() -> orderService.placeOrderIgnoringLoyaltyErrors(cmd))
        .isInstanceOf(UnexpectedRollbackException.class);
    assertThat(orderRepository.count()).isZero();
}
```

### 3. Independent commits (`REQUIRES_NEW`)

```java
@Test
void auditSurvivesBusinessRollback() {
    assertThatThrownBy(() -> transferService.transfer(a, b, tooMuch))
        .isInstanceOf(LimitExceededException.class);
    assertThat(auditRepository.findByType("TRANSFER_REQUESTED")).hasSize(1);
    assertThat(transferRepository.count()).isZero();
}
```

### 4. Concurrent updates (lost updates, locking, deadlocks)

```java
@Test
void concurrentReservationsNeverOversell() throws Exception {
    Long productId = products.create(10);                      // stock 10
    int threads = 50;
    ExecutorService pool = Executors.newFixedThreadPool(threads);
    CountDownLatch start = new CountDownLatch(1);
    List<Future<Boolean>> results = new ArrayList<>();
    for (int i = 0; i < threads; i++) {
        results.add(pool.submit(() -> {
            start.await();                                     // maximise overlap
            try { stockService.reserve(productId, 1); return true; }
            catch (OutOfStockException e) { return false; }
        }));
    }
    start.countDown();
    long ok = 0;
    for (Future<Boolean> f : results) { if (f.get()) ok++; }
    assertThat(ok).isEqualTo(10);
    assertThat(products.stock(productId)).isZero();
}
```

For deterministic interleavings (T1 reads, T2 reads, T1 writes...), coordinate two threads with latches/`CyclicBarrier` at specific points, or open two explicit JDBC connections in the test and step through statements manually.

### 5. Failures near the commit boundary

| Scenario | How to simulate |
|---|---|
| Constraint violation at **flush/commit** (not at `save`) | Insert duplicate unique key; assert exception type and rollback |
| Failure in `beforeCommit` / after-commit listeners | Register a test `TransactionSynchronization` that throws; assert data state and that after-commit actions don't run on rollback |
| After-commit side effect fails (Kafka down) | Stop the Kafka Testcontainer or mock the client to throw; assert the **outbox row** remains unpublished and the relay publishes it later |
| Connection lost during commit | Toxiproxy (Testcontainers module) between app and DB: cut the connection at commit; assert the idempotent retry/reconciliation finds the true outcome |
| Transaction timeout | `@Transactional(timeout = 1)` with `pg_sleep(2)` in the test DB; assert `TransactionTimedOutException`/`QueryTimeoutException` and rollback |
| Database failover | Restart the DB container mid-test; assert retries and no duplicates |

### 6. Verify wiring

- Assert a transaction is active inside service methods (catches self-invocation/final mistakes): a test aspect or `TransactionSynchronizationManager` check in a test-only hook.
- **ArchUnit** rules: `@Transactional` only on service classes, methods public and non-final, no HTTP client calls from `@Transactional` methods.
- **Query/connection metrics** in tests: Hikari `active` connections ≤ 1 per request path (detects hidden `REQUIRES_NEW`).
