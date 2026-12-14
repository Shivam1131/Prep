# Java Interview Answers

**Category 14: JPA, Hibernate & Data Access (45 Questions)**

# Questions

This set has **45 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic — ORM and persistence fundamentals

**Q1.** What is Object-Relational Mapping, and what problems does it solve?

**Q2.** How do JPA, Hibernate, and Spring Data JPA differ? How do they work together?

**Q3.** What advantages and trade-offs does JPA offer compared with direct JDBC access?

**Q4.** What is an entity, and how does an entity instance relate to a database row?

**Q5.** Which JPA annotations have you used, and what does each configure?

**Q6.** How do you define an entity’s primary key?

**Q7.** What identifier-generation strategies are available, and how would you choose one?

**Q8.** How would you map a composite primary key?

**Q9.** How do one-to-one, one-to-many, many-to-one, and many-to-many relationships differ?

**Q10.** How do JPA’s `EntityManager` and Hibernate’s `Session` relate?

**Q11.** What are the roles of `EntityManagerFactory` and `SessionFactory`?

**Q12.** How do `CrudRepository` and `JpaRepository` differ?

**Q13.** How does Spring Data create implementations of repository interfaces? Why can an explicit `@Repository` annotation be unnecessary?

**Q14.** How does Spring Data JPA derive queries from repository method names?

**Q15.** Implement retrieval of a customer by ID. Explain the responsibilities of the repository and service layers, including handling a missing customer.

## Intermediate — entity lifecycle, queries, and fetching

**Q16.** Explain how entity mappings can lead to database table creation during application startup. Which configuration controls this?

**Q17.** Explain the transient, managed, detached, and removed entity states.

**Q18.** What is a persistence context, and how does it track managed entities?

**Q19.** How does Hibernate dirty checking work?

**Q20.** How do `persist()` and `merge()` differ, particularly in their treatment of the supplied entity instance?

**Q21.** How does Spring Data JPA’s `save()` decide whether to persist or merge an entity?

**Q22.** How does `saveAndFlush()` differ from `save()`? How does flushing differ from committing?

**Q23.** In Hibernate versions that provide them, how do `save()` and `saveOrUpdate()` behave?

**Q24.** In Hibernate versions that provide them, how do `get()` and `load()` differ?

**Q25.** How do JPQL and native SQL queries differ? When would you choose each?

**Q26.** How would you use `@Query` when repository-derived methods are insufficient?

**Q27.** When would you use the Criteria API or Spring Data Specifications for dynamic queries?

**Q28.** How do lazy and eager fetching differ? What trade-offs arise when choosing between them?

**Q29.** What is the N+1 query problem, and how can ordinary entity navigation trigger it?

**Q30.** How does a fetch join affect association loading?

**Q31.** What is an entity graph, and how would you use `@EntityGraph` to control fetching?

**Q32.** How do Hibernate’s first-level and second-level caches differ in scope and behavior?

## Advanced — correctness, caching, and production behavior

**Q33.** How would you decide what to place in a second-level cache and evaluate its consistency and performance trade-offs?

**Q34.** How would you implement soft deletion while ensuring ordinary reads do not unexpectedly return deleted records?

**Q35.** How does a version column support optimistic locking in JPA?

**Q36.** When would you choose optimistic versus pessimistic locking?

**Q37.** Multiple users update the same product’s stock concurrently. How would you prevent lost updates and handle conflicts?

**Q38.** `LazyInitializationException` occurs in production but not locally. How would you investigate persistence-context boundaries and fetching differences?

**Q39.** An endpoint’s query count grows with the number of returned records. How would you detect the N+1 pattern and verify that your fix removes it?

**Q40.** The same SQL runs quickly in a database client but slowly through Hibernate. What additional work or configuration differences would you investigate?

**Q41.** A JPA query works well with 100 rows but becomes very slow with one million. How would you separate SQL execution, fetching, hydration, and application-side processing costs?

**Q42.** Hibernate generates SQL statements that the developer did not expect. How would you trace them to entity access, dirty checking, flushing, or relationship loading?

**Q43.** A large read or update operation causes unexpected memory growth. How would you investigate persistence-context retention and control memory usage?

**Q44.** How can Open Session in View conceal lazy-loading behavior and database work outside the intended service boundary? What trade-offs would you evaluate?

**Q45.** How would you validate data before persistence while still enforcing correctness when concurrent requests race? Which checks belong in application code, and which require database constraints?

---

# Part 1: Basic — ORM and Persistence Fundamentals

Versions used in this file: **Jakarta Persistence (JPA) 3.1/3.2**, **Hibernate ORM 6.x** (Spring Boot 3.x) and **Hibernate ORM 7.x** (Spring Boot 4.x), **Spring Data JPA 3.x/4.x**. Where a Hibernate method was deprecated or removed (for example `Session.save()`, `saveOrUpdate()`, `update()` and `load()`, removed in Hibernate 7), the answer says so. Examples use PostgreSQL and one running domain: `Customer`, `Order`, `OrderLine`, `Product`.

## Q1. What is Object-Relational Mapping, and what problems does it solve?

### The idea in one line

**ORM** is a technique, and a library, that maps **Java objects** to **relational tables**, so code works with `Customer` and `Order` objects while the library generates and runs the SQL.

### The gap it bridges (the "object-relational impedance mismatch")

| Java objects | Relational tables | ORM bridges it by |
|---|---|---|
| Classes with fields | Tables with columns | `@Entity`, `@Column` mappings |
| Object identity (`==`) and `equals()` | Primary keys | `@Id`, one instance per row inside a persistence context |
| References (`order.getCustomer()`) | Foreign keys and joins | `@ManyToOne`, `@OneToMany` |
| Collections (`List<OrderLine>`) | Child rows | Collection mappings |
| Inheritance (`CardPayment extends Payment`) | No inheritance | `@Inheritance` strategies |
| Java types (`LocalDate`, `enum`, `BigDecimal`) | SQL types | Type mapping, `@Enumerated`, converters |
| Navigating an object graph | Explicit queries | Lazy loading, fetch strategies |

### Problems it solves

- **Removes repetitive JDBC code**: opening statements, setting parameters, mapping `ResultSet` rows to objects, closing resources.
- **Change tracking**: modify a loaded object and the ORM writes the `UPDATE` at flush (dirty checking).
- **Identity and caching**: the same row loaded twice in one transaction is the same object (first-level cache).
- **Relationships and cascading**: save an order with its lines in one call.
- **Database portability**: dialects handle SQL differences (pagination, sequences, types).
- **Optimistic locking, auditing, batching** built in.

### Example

```java
// Without ORM (JDBC): ~20 lines of statements, parameters and ResultSet mapping
// With JPA:
Order order = entityManager.find(Order.class, 42L);
order.setStatus(OrderStatus.SHIPPED);   // UPDATE generated automatically at commit
```

### What it does not solve

ORM does not remove the need to understand SQL. Bad mappings cause **N+1 queries**, huge object graphs and slow bulk operations. A lead developer still reads the generated SQL and execution plans.

## Q2. How do JPA, Hibernate, and Spring Data JPA differ? How do they work together?

| Layer | What it is | Example API |
|---|---|---|
| **JPA (Jakarta Persistence)** | A **specification**: annotations and interfaces, no implementation | `@Entity`, `EntityManager`, JPQL, Criteria API |
| **Hibernate ORM** | An **implementation** (provider) of JPA, plus extra features | `Session`, `@BatchSize`, `@SoftDelete`, second-level cache, statistics |
| **Spring Data JPA** | A **Spring abstraction on top of JPA**: generates repositories | `JpaRepository`, derived queries, `@Query`, Specifications, paging |

```text
Your service code
   |  calls
Spring Data JPA repository (proxy)       orderRepository.findByStatus(...)
   |  uses
JPA API (EntityManager)                  em.createQuery("select o from Order o ...")
   |  implemented by
Hibernate ORM                            builds SQL, manages persistence context
   |  uses
JDBC driver + HikariCP pool              sends SQL to PostgreSQL
```

### How they work together in Spring Boot

1. `spring-boot-starter-data-jpa` brings Hibernate, Spring Data JPA and HikariCP.
2. Boot auto-configures a `DataSource`, an `EntityManagerFactory` (backed by Hibernate's `SessionFactory`) and a `JpaTransactionManager`.
3. Spring Data scans repository interfaces and creates proxy implementations that call the `EntityManager`.
4. `@Transactional` binds one `EntityManager` (persistence context) to the transaction.

### Versions

Spring Boot 3.x uses Hibernate 6.x and Jakarta Persistence 3.1; Spring Boot 4.x uses Hibernate 7.x and Jakarta Persistence 3.2. Packages are `jakarta.persistence.*` (the old `javax.persistence.*` belongs to Boot 2.x).

### Rule of thumb

Code against **JPA** interfaces by default; use **Hibernate-specific** features deliberately (and know you've done so); use **Spring Data** to remove boilerplate repository code.

## Q3. What advantages and trade-offs does JPA offer compared with direct JDBC access?

| Point | JPA (Hibernate) | Direct JDBC (`JdbcTemplate`, `JdbcClient`) |
|---|---|---|
| Boilerplate | Little: mappings and repositories | More: SQL strings and row mappers |
| Productivity for CRUD and rich domain models | **High** | Medium |
| Change tracking | Automatic dirty checking | Manual `UPDATE` statements |
| Relationships, cascades | Built in | Manual joins and inserts |
| Control over SQL | Indirect (generated SQL) | **Full** |
| Performance predictability | Needs care (N+1, flush surprises, large persistence contexts) | **Predictable**: you see every query |
| Bulk operations, reporting, complex SQL (window functions, CTEs) | Weak (use native queries) | **Strong** |
| Caching | First-level and optional second-level cache | None built in |
| Optimistic locking | `@Version` | Manual |
| Learning curve | Steep (lifecycle, proxies, flush, fetching) | Shallow (SQL knowledge) |
| Startup cost and memory | Higher (metamodel, proxies) | Lower |

### How to choose

- **JPA**: transactional business logic on a domain model (orders, customers, workflows).
- **JDBC**: reporting, analytics, bulk loads, performance-critical paths, complex SQL.
- **Both in one application** is normal: JPA for the domain, `JdbcClient` (Spring 6.1+) or jOOQ for reports and batch, sharing the same `DataSource` and transaction manager.

```java
// JdbcClient (Spring Framework 6.1+) for a report query
List<DailySales> rows = jdbcClient.sql("""
        SELECT date_trunc('day', created_at) AS day, sum(total) AS revenue
        FROM orders WHERE created_at >= :from GROUP BY 1 ORDER BY 1""")
    .param("from", from)
    .query(DailySales.class)
    .list();
```

## Q4. What is an entity, and how does an entity instance relate to a database row?

### Meaning

An **entity** is a Java class annotated with `@Entity` whose instances represent **rows** of a table. It must have:

- an identifier (`@Id`),
- a no-argument constructor (public or protected),
- a non-final class and non-final persistent methods (so Hibernate can create **proxies** for lazy loading).

```java
@Entity
@Table(name = "customer")
public class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE)
    private Long id;

    @Column(nullable = false, length = 320)
    private String email;

    @Column(name = "full_name", nullable = false)
    private String fullName;

    protected Customer() { }                       // for JPA

    public Customer(String email, String fullName) {
        this.email = email;
        this.fullName = fullName;
    }
    // getters, business methods
}
```

### Instance vs row

- **Class** ↔ **table**; **field** ↔ **column**; **instance** ↔ **one row** identified by its primary key.
- Inside one **persistence context** (usually one transaction), Hibernate guarantees **one Java instance per row**: `em.find(Customer.class, 1L) == em.find(Customer.class, 1L)` is `true`.
- An instance can exist **without** a row (new, not yet persisted) or be **disconnected** from tracking (detached). The entity lifecycle is Q17.
- Changes to a **managed** instance are written to its row at flush.

### Entities are not DTOs

Don't return entities directly from REST controllers in larger systems: lazy fields cause exceptions or extra queries, and internal fields leak. Map to DTOs/records.

### `equals()` and `hashCode()`

Base them on a **business key** (e.g. `email`) or on the ID with care (ID is null before persist). A common safe pattern: `equals` compares IDs when non-null, and `hashCode` returns a constant per class (`getClass().hashCode()`), so the hash doesn't change after persist while the object is in a `HashSet`.

## Q5. Which JPA annotations have you used, and what does each configure?

| Annotation | Configures |
|---|---|
| `@Entity` | Class is a persistent entity |
| `@Table(name, schema, uniqueConstraints, indexes)` | Table name and schema details (constraints/indexes used only for schema generation) |
| `@Id` | Primary key field |
| `@GeneratedValue(strategy)` | How IDs are generated (Q7) |
| `@SequenceGenerator` | Sequence name and `allocationSize` |
| `@Column(name, nullable, length, precision, scale, unique, updatable, insertable)` | Column mapping |
| `@Enumerated(EnumType.STRING)` | Store enums by name (never `ORDINAL` for evolving enums) |
| `@Lob` | Large text/binary |
| `@Transient` | Field not persisted |
| `@Version` | Optimistic locking column (Q35) |
| `@Embeddable` / `@Embedded` | Value objects (e.g. `Address`, `Money`) stored in the owner's table |
| `@EmbeddedId` / `@IdClass` / `@MapsId` | Composite and shared keys (Q8) |
| `@ManyToOne`, `@OneToMany`, `@OneToOne`, `@ManyToMany` | Relationships (Q9) |
| `@JoinColumn`, `@JoinTable` | Foreign key column / join table |
| `mappedBy` | The non-owning (inverse) side of a bidirectional relationship |
| `cascade`, `orphanRemoval` | Propagate operations to children; delete children removed from a collection |
| `fetch = FetchType.LAZY` | Load on access (Q28) |
| `@OrderBy`, `@OrderColumn` | Order of collection elements |
| `@Convert` / `@Converter` | Custom type conversion (e.g. encrypted string, JSON) |
| `@Inheritance`, `@DiscriminatorColumn` | Inheritance strategies (SINGLE_TABLE, JOINED, TABLE_PER_CLASS) |
| `@MappedSuperclass` | Shared fields (id, audit columns) without a table of its own |
| `@NamedQuery`, `@NamedEntityGraph` | Named JPQL and fetch graphs |
| `@PrePersist`, `@PreUpdate`, `@PostLoad`, `@EntityListeners` | Lifecycle callbacks (Spring Data `AuditingEntityListener`) |

### Example combining many of them

```java
@Entity
@Table(name = "orders")
public class Order extends BaseEntity {          // @MappedSuperclass with id, createdAt

    @Column(name = "order_number", nullable = false, unique = true, length = 20)
    private String orderNumber;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20)
    private OrderStatus status;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "customer_id")
    private Customer customer;

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    @OrderBy("lineNo")
    private List<OrderLine> lines = new ArrayList<>();

    @Embedded
    private Address shippingAddress;

    @Version
    private int version;
}
```

Useful Hibernate additions: `@BatchSize`, `@DynamicUpdate`, `@NaturalId`, `@SoftDelete` (6.4+), `@SQLRestriction` (6.3+, replaces `@Where`), `@JdbcTypeCode(SqlTypes.JSON)`, `@CreationTimestamp`/`@UpdateTimestamp`.

## Q6. How do you define an entity's primary key?

Mark one field with `@Id`. Rules and choices:

1. **Type**: `Long` (wrapper, so `null` means "not yet saved"), `UUID`, or a composite (Q8). Avoid primitive `long`: `0` is ambiguous for Spring Data's "is new" check (Q21).
2. **Generated or assigned**: add `@GeneratedValue` (Q7) or assign it yourself (e.g. a UUID created in the constructor).
3. **Surrogate vs natural key**: prefer a **surrogate** key (meaningless ID). Natural keys (email, ISBN) can change and are often long; map them as unique columns (`@NaturalId` in Hibernate).
4. **Immutable**: never change a primary key after persist.

```java
// 1. Database sequence (recommended for most PostgreSQL/Oracle entities)
@Id
@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "order_seq")
@SequenceGenerator(name = "order_seq", sequenceName = "order_seq", allocationSize = 50)
private Long id;

// 2. Application-assigned UUID (known before saving; good for distributed creation)
@Id
private UUID id = UuidCreator.getTimeOrderedEpoch();   // UUIDv7 via a library

// 3. JPA 3.1+ UUID generation
@Id
@GeneratedValue(strategy = GenerationType.UUID)
private UUID id;
```

When the ID is assigned by the application, Spring Data cannot use "id is null" to detect new entities; see Q21 (`Persistable` or `@Version`).

## Q7. What identifier-generation strategies are available, and how would you choose one?

| Strategy | How it works | Pros | Cons |
|---|---|---|---|
| `IDENTITY` | DB auto-increment column (`IDENTITY`, `AUTO_INCREMENT`, `SERIAL`) | Simple; natural in MySQL/SQL Server | Hibernate must **insert immediately** to learn the ID, so **JDBC insert batching is disabled** for that entity |
| `SEQUENCE` | Hibernate calls a DB sequence; with `allocationSize = 50` it fetches one value and allocates 50 IDs in memory (**pooled optimizer**) | **Batch inserts work**, few DB round-trips | Needs sequence support (PostgreSQL, Oracle, SQL Server 2012+, MariaDB 10.3+; not MySQL) |
| `TABLE` | Simulates a sequence with a table row | Portable | Row lock contention; slow. Avoid |
| `UUID` (JPA 3.1+) | Random UUID (v4) generated by Hibernate | No DB round-trip, globally unique | 16 bytes; random v4 values fragment B-tree indexes |
| `AUTO` (default) | Provider chooses: Hibernate 6+ picks `SEQUENCE` where supported (default: one sequence per entity named `<entity>_seq`, increment 50), or `UUID` for UUID fields | Easy | Implicit; be explicit in real projects |

### Choosing

- **PostgreSQL / Oracle**: `SEQUENCE` with `allocationSize` matching the sequence's `INCREMENT BY` (e.g. both 50). Mismatch causes duplicate key errors or gaps.
- **MySQL**: `IDENTITY` (no sequences), and use JDBC-level batching awareness; or application-generated UUIDv7.
- **Distributed systems / IDs needed before saving / merging data from many sources**: time-ordered **UUIDv7** (generated by a library such as uuid-creator, or by Hibernate's `@UuidGenerator` time-based style in recent versions), stored as native `uuid` (PostgreSQL) or `BINARY(16)`.
- **Never expose sequential IDs** in public URLs if enumeration matters; use a public UUID or order number in addition.

```java
@Id
@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "product_seq")
@SequenceGenerator(name = "product_seq", sequenceName = "product_seq", allocationSize = 50)
private Long id;
```

```sql
CREATE SEQUENCE product_seq START WITH 1 INCREMENT BY 50;
```

## Q8. How would you map a composite primary key?

Example: `order_line` has primary key `(order_id, line_no)`.

### Option 1: `@EmbeddedId` (recommended)

```java
@Embeddable
public record OrderLineId(Long orderId, Short lineNo) implements Serializable { }
// Records as embeddables: supported by Hibernate 6.2+ (and JPA 3.2).
// On older versions use a class with equals()/hashCode() and a no-arg constructor.

@Entity
@Table(name = "order_line")
public class OrderLine {

    @EmbeddedId
    private OrderLineId id;

    @MapsId("orderId")                        // FK column also fills id.orderId
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "order_id")
    private Order order;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "product_id", nullable = false)
    private Product product;

    private int quantity;
    private BigDecimal unitPrice;
}

// usage
OrderLine line = em.find(OrderLine.class, new OrderLineId(42L, (short) 1));
```

### Option 2: `@IdClass`

```java
public record OrderLinePk(Long order, Short lineNo) implements Serializable { }

@Entity
@IdClass(OrderLinePk.class)
public class OrderLine {
    @Id @ManyToOne(fetch = FetchType.LAZY) @JoinColumn(name = "order_id")
    private Order order;
    @Id
    private Short lineNo;
}
```

Fields stay directly on the entity (`line.getLineNo()`), which is convenient in JPQL, but the key is declared twice.

### Rules

- The key class must be **`Serializable`**, have correct **`equals()`/`hashCode()`**, and be **immutable** in practice.
- Spring Data repository type: `JpaRepository<OrderLine, OrderLineId>`.
- Generated values inside composite keys are poorly supported; assign them.
- Many teams prefer a **surrogate `id`** plus a **unique constraint** on `(order_id, line_no)`: simpler mappings and foreign keys, same integrity.

## Q9. How do one-to-one, one-to-many, many-to-one, and many-to-many relationships differ?

| Relationship | Example | Table structure | JPA mapping |
|---|---|---|---|
| **Many-to-one** | Many orders → one customer | FK `orders.customer_id` | `@ManyToOne` on `Order` (owning side) |
| **One-to-many** | One order → many lines | FK `order_line.order_id` (on the "many" side) | `@OneToMany(mappedBy = "order")` on `Order` (inverse side) |
| **One-to-one** | One user → one profile | FK with **unique** constraint, or shared primary key | `@OneToOne` (+ `@MapsId` for shared PK) |
| **Many-to-many** | Products ↔ categories | **Join table** `product_category(product_id, category_id)` | `@ManyToMany` + `@JoinTable` |

### Owning side vs inverse side

- The **owning side** holds the foreign key and decides what is written to the database. For `@ManyToOne`/`@OneToMany`, the owning side is the **`@ManyToOne`**.
- The inverse side uses `mappedBy` and is ignored for writes. **Always set both sides** in Java with helper methods, or the in-memory graph and the database disagree.

```java
@Entity
public class Order {
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderLine> lines = new ArrayList<>();

    public void addLine(OrderLine line) {    // keeps both sides in sync
        lines.add(line);
        line.setOrder(this);
    }
    public void removeLine(OrderLine line) {
        lines.remove(line);
        line.setOrder(null);                  // orphanRemoval deletes the row
    }
}

@Entity
public class OrderLine {
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "order_id")
    private Order order;                      // owning side: writes order_id
}
```

### Practical advice

| Mapping | Advice |
|---|---|
| `@ManyToOne` | Always `fetch = LAZY` (JPA default is EAGER) |
| `@OneToMany` | Prefer **bidirectional** with `mappedBy`. A unidirectional `@OneToMany` without `@JoinColumn` creates an extra join table and extra updates |
| `@OneToOne` | Default fetch is EAGER; the **inverse side can't be lazy** without bytecode enhancement (Hibernate must query to know whether it's null). Prefer `@MapsId` shared primary key, or map only the owning side |
| `@ManyToMany` | Use `Set`, not `List` (Hibernate deletes and re-inserts all join rows when a `List`/bag changes). If the link needs attributes (quantity, date), model the join table as **its own entity** with two `@ManyToOne` |
| Cascades | Cascade only from parent to **owned** children (order → lines). Never `CascadeType.REMOVE` on `@ManyToMany` or towards shared entities (deleting a product would delete categories) |
| Very large collections | Don't map them (a customer with 2 million orders). Query with a repository and paging instead |

## Q10. How do JPA's `EntityManager` and Hibernate's `Session` relate?

- `EntityManager` is the **JPA interface** for working with a persistence context: `persist`, `find`, `merge`, `remove`, `createQuery`, `flush`, `detach`, `getReference`, `lock`.
- `Session` is **Hibernate's native interface**. Since Hibernate 5.2, **`Session` extends `EntityManager`**, so a Hibernate `Session` *is* an `EntityManager` with extra methods.
- Both represent **one persistence context** (unit of work, first-level cache) and are **not thread-safe**: one per transaction/request.

```java
// Access Hibernate features when needed
Session session = entityManager.unwrap(Session.class);
session.setJdbcBatchSize(100);                        // per-session batch size
session.setDefaultReadOnly(true);                     // no dirty-check snapshots
var customer = session.bySimpleNaturalId(Customer.class).load("asha@x.com");
```

### Hibernate-only features through `Session`

- Natural ID loading (`byNaturalId`), multi-ID loading (`byMultipleIds` in 6, `findMultiple` in 7).
- Filters (`enableFilter`), read-only entities, `StatelessSession` (separate interface, no persistence context).
- Older methods `save`, `update`, `saveOrUpdate`, `load` (deprecated in 6, **removed in 7**: Q23, Q24).

### In Spring

You inject `EntityManager` with `@PersistenceContext` (or constructor injection). Spring gives you a **shared, transaction-aware proxy**: each call is routed to the `EntityManager` bound to the current transaction, so the injected object is safe to use from a singleton bean.

## Q11. What are the roles of `EntityManagerFactory` and `SessionFactory`?

| | `EntityManagerFactory` (JPA) | `SessionFactory` (Hibernate) |
|---|---|---|
| Role | **Creates `EntityManager`s**; holds the persistence unit configuration | Hibernate's equivalent; **extends `EntityManagerFactory`** (Hibernate 5.2+) |
| Lifetime | **One per database/persistence unit, for the application's lifetime** | Same |
| Thread safety | Thread-safe, shared | Thread-safe, shared |
| Cost to create | **Expensive**: parses mappings, builds the metamodel, SQL templates, connection to the pool, second-level cache regions | Same |

### What it holds

- Entity metadata and the **metamodel**.
- Pre-generated SQL for CRUD on each entity.
- **Query plan cache** (parsed JPQL/HQL).
- **Second-level cache** and query cache (shared across all sessions).
- **Statistics** (`hibernate.generate_statistics`).
- Connection provider (HikariCP `DataSource`), dialect, settings.

### In Spring Boot

`LocalContainerEntityManagerFactoryBean` (auto-configured by `HibernateJpaAutoConfiguration`) builds it at startup. Startup errors in mappings ("Could not determine recommended JdbcType", "mappedBy refers to unknown property") come from this step. With **two databases**, you define two `EntityManagerFactory` beans, each with its own `DataSource`, packages and `JpaTransactionManager`.

```java
SessionFactory sf = entityManagerFactory.unwrap(SessionFactory.class);
Statistics stats = sf.getStatistics();
long queries = stats.getQueryExecutionCount();
```

## Q12. How do `CrudRepository` and `JpaRepository` differ?

```text
Repository<T, ID>                          (marker)
  └─ CrudRepository<T, ID>             save, findById, existsById, findAll, count, delete
       └─ ListCrudRepository<T, ID>    same, returning List (Spring Data 3.0+)
  └─ PagingAndSortingRepository<T, ID>     findAll(Sort), findAll(Pageable)
       └─ ListPagingAndSortingRepository
JpaRepository<T, ID> extends ListCrudRepository, ListPagingAndSortingRepository,
                             QueryByExampleExecutor
```

| | `CrudRepository` | `JpaRepository` |
|---|---|---|
| Store | **Store-independent** (JPA, MongoDB, JDBC, Cassandra...) | **JPA-specific** |
| Return types | `Iterable` | `List` |
| Paging/sorting | No (since Spring Data 3.0, `PagingAndSortingRepository` no longer extends `CrudRepository`) | Yes |
| JPA extras | No | `flush()`, `saveAndFlush()`, `saveAllAndFlush()`, `deleteAllInBatch()`, `deleteAllByIdInBatch()`, `getReferenceById()`, Query by Example |

### Which to choose

- `JpaRepository` when using JPA and you need its extras: the usual choice.
- A **narrower** interface (`Repository` with only the methods you declare, or `ListCrudRepository`) to **limit what callers can do**, e.g. a read-only repository with no `delete`.

```java
public interface ProductCatalog extends Repository<Product, Long> {
    Optional<Product> findBySku(String sku);          // only these methods exist
    List<Product> findByActiveTrueOrderByNameAsc();
}
```

Notes: `getById()`/`getOne()` are deprecated in favour of `getReferenceById()` (returns a lazy proxy, no query). `deleteInBatch()` became `deleteAllInBatch()`.

## Q13. How does Spring Data create implementations of repository interfaces? Why can an explicit `@Repository` annotation be unnecessary?

### How the implementation is created

1. **Scanning**: Spring Boot auto-configuration enables JPA repositories (`@EnableJpaRepositories` implicitly) for the application's package and sub-packages. It finds interfaces extending `Repository`.
2. For each interface, a **`JpaRepositoryFactoryBean`** is registered as a bean definition.
3. At startup, the factory creates a **JDK dynamic proxy** implementing your interface. Its target is **`SimpleJpaRepository`** (the default implementation of `save`, `findById`, etc.).
4. For each **query method**, Spring Data creates a query once at startup: **derived** from the method name (`PartTree`, Q14), from `@Query` (JPQL/native), or from a named query. Invalid method names or JPQL fail **at startup**, not at runtime.
5. Interceptors are added around calls: **transactions** (`SimpleJpaRepository` is `@Transactional(readOnly = true)` at class level, with `@Transactional` on modifying methods), **exception translation**, and custom fragments.
6. Custom code: an interface `OrderRepositoryCustom` + class `OrderRepositoryCustomImpl` (the `Impl` suffix) is merged into the proxy as a **fragment**.

```text
orderRepository.findByStatus(PAID)
   -> JDK proxy
   -> TransactionInterceptor (readOnly tx if none active)
   -> QueryExecutorMethodInterceptor
        -> pre-built JPQL "select o from Order o where o.status = ?1"
   -> EntityManager -> Hibernate -> SQL
```

### Why `@Repository` is unnecessary

- The interface is detected because it **extends `Repository`**, not because of an annotation. Component scanning of `@Repository` only applies to **classes**.
- `@Repository`'s other purpose, **exception translation** (turning `PersistenceException`/`SQLException` into Spring's `DataAccessException` hierarchy), is already applied by the Spring Data proxy.
- You still annotate **your own DAO classes** (for example a `JdbcClient` DAO) with `@Repository` to get scanning and `PersistenceExceptionTranslationPostProcessor` translation.

## Q14. How does Spring Data JPA derive queries from repository method names?

Spring Data parses the method name with a **`PartTree`**: a **subject** (`find…By`, `exists…By`, `count…By`, `delete…By`, `findFirst10…By`, `findDistinct…By`) and a **predicate** made of property expressions joined by `And`/`Or`, plus optional `OrderBy`.

```java
public interface OrderRepository extends JpaRepository<Order, Long> {

    List<Order> findByStatus(OrderStatus status);
    // select o from Order o where o.status = ?1

    List<Order> findByCustomerEmailIgnoreCaseAndCreatedAtAfter(String email, Instant after);
    // ... join o.customer c where upper(c.email) = upper(?1) and o.createdAt > ?2

    Page<Order> findByStatusIn(Collection<OrderStatus> statuses, Pageable pageable);
    // + automatic count query for the Page

    Optional<Order> findFirstByCustomerIdOrderByCreatedAtDesc(Long customerId);

    boolean existsByOrderNumber(String orderNumber);

    long countByStatus(OrderStatus status);

    List<OrderSummary> findByCustomerId(Long customerId);    // interface/record projection
}
```

### Keywords

| Keyword | JPQL |
|---|---|
| `And`, `Or` | `and`, `or` |
| `Between`, `LessThan`, `GreaterThanEqual`, `After`, `Before` | range comparisons |
| `IsNull`, `IsNotNull` | `is null` |
| `Like`, `StartingWith`, `EndingWith`, `Containing` | `like` (with `%` added) |
| `In`, `NotIn` | `in` |
| `True`, `False` | `= true` |
| `IgnoreCase` | `upper(x) = upper(?)` |
| `OrderBy...Asc/Desc` | `order by` |
| `Top`/`First<N>` | limit |

**Nested properties**: `findByCustomerEmail` traverses `order.customer.email` (an implicit join). Use `_` to resolve ambiguity: `findByCustomer_Email`.

### When to stop deriving

Long names like `findByStatusAndCustomerRegionAndCreatedAtBetweenOrderByCreatedAtDesc` are hard to read. Switch to `@Query` (Q26) or Specifications (Q27). Also remember derived `deleteBy…` **loads each entity and deletes them one by one** (to run cascades and callbacks); use a `@Modifying @Query("delete ...")` for bulk deletes.

## Q15. Implement retrieval of a customer by ID. Explain the responsibilities of the repository and service layers, including handling a missing customer.

### Layers and responsibilities

| Layer | Responsibility |
|---|---|
| **Controller** | HTTP concerns: path variable, status codes, mapping exceptions to `ProblemDetail` |
| **Service** | Business rules, **transaction boundary**, deciding what "not found" means, mapping entity → DTO, authorization checks on data |
| **Repository** | Data access only: find by ID, return `Optional`; **no** business decisions, **no** HTTP knowledge |

### Repository

```java
public interface CustomerRepository extends JpaRepository<Customer, Long> {
    // findById(Long) inherited: returns Optional<Customer>
}
```

### DTO, exception and service

```java
public record CustomerDto(Long id, String email, String fullName) {
    static CustomerDto from(Customer c) {
        return new CustomerDto(c.getId(), c.getEmail(), c.getFullName());
    }
}

public class CustomerNotFoundException extends RuntimeException {
    public CustomerNotFoundException(Long id) {
        super("Customer " + id + " not found");
    }
}

@Service
public class CustomerService {

    private final CustomerRepository customers;

    public CustomerService(CustomerRepository customers) {
        this.customers = customers;
    }

    @Transactional(readOnly = true)
    public CustomerDto getCustomer(Long id) {
        return customers.findById(id)
                .map(CustomerDto::from)                  // map inside the transaction
                .orElseThrow(() -> new CustomerNotFoundException(id));
    }
}
```

### Controller and error mapping

```java
@RestController
@RequestMapping("/api/customers")
public class CustomerController {

    private final CustomerService service;

    public CustomerController(CustomerService service) { this.service = service; }

    @GetMapping("/{id}")
    public CustomerDto get(@PathVariable Long id) {
        return service.getCustomer(id);
    }
}

@RestControllerAdvice
public class ApiErrors {
    @ExceptionHandler(CustomerNotFoundException.class)
    public ProblemDetail notFound(CustomerNotFoundException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    }
}
```

### Design points to mention

- **`findById` vs `getReferenceById`**: `findById` queries and returns `Optional.empty()` when missing. `getReferenceById` returns a **proxy without a query** and throws `EntityNotFoundException` only when a field is accessed. Use it only to set associations (`order.setCustomer(customers.getReferenceById(id))`), not for reads.
- **Map to DTO inside the transaction** so lazy fields can still load, and the API doesn't expose the entity.
- Throw a **domain exception** in the service; let the web layer translate it to 404. Don't return `null` across layers.
- `readOnly = true`: Hibernate skips dirty-checking snapshots and flushes; the driver may route to a replica.
- **Authorization**: if customers may only see themselves, check ownership in the service (or `@PostAuthorize`), and return **404** rather than 403 to avoid revealing existence.
- **Tests**: `@DataJpaTest` for the repository (with Testcontainers PostgreSQL), unit test the service with a mocked repository (found / not found), `@WebMvcTest` for the 404 mapping.

# Part 2: Intermediate — Entity Lifecycle, Queries, and Fetching

## Q16. Explain how entity mappings can lead to database table creation during application startup. Which configuration controls this?

### How it happens

When the `EntityManagerFactory` starts, Hibernate builds a **metamodel** from your `@Entity` classes. Its **schema management tool** (`hbm2ddl`) can compare that model with the database and run DDL: `CREATE TABLE`, `ALTER TABLE ADD COLUMN`, `CREATE SEQUENCE`, foreign keys, unique constraints from `@Column(unique = true)` and `@Table(uniqueConstraints)`.

### Configuration

| Spring Boot property | Hibernate property | Values |
|---|---|---|
| `spring.jpa.hibernate.ddl-auto` | `hibernate.hbm2ddl.auto` | `none`, `validate`, `update`, `create`, `create-drop` |
| `spring.jpa.generate-ddl` | (vendor-neutral switch) | `true`/`false` |
| — | `jakarta.persistence.schema-generation.database.action` | JPA standard: `none`, `create`, `drop-and-create`, `drop` |
| — | `jakarta.persistence.schema-generation.scripts.*` | Write DDL to files instead of running it |

| Value | Effect |
|---|---|
| `none` | Nothing |
| `validate` | Checks tables/columns exist with compatible types; **fails startup** if not. Changes nothing |
| `update` | Adds missing tables/columns. **Never drops** or changes columns, can't rename, and doesn't handle data migration |
| `create` | Drops and recreates the schema at startup (**data lost**) |
| `create-drop` | Like `create`, and drops at shutdown |

**Spring Boot default**: `create-drop` for **embedded** databases (H2, HSQLDB, Derby) when no schema migration tool (Flyway/Liquibase) is detected; otherwise `none`.

### What to use where

- **Production and shared environments**: `ddl-auto=none` or **`validate`**, with **Flyway or Liquibase** versioned migrations owning the schema. Migrations are reviewed, repeatable, and can do data changes and online-safe steps (File 13, Q47).
- **Tests**: Testcontainers with the same Flyway migrations (`validate` to catch mapping drift).
- **Prototypes**: `update`/`create-drop` are fine.

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate
  flyway:
    enabled: true
    locations: classpath:db/migration
```

Tip: generate a first draft of the DDL from mappings with `jakarta.persistence.schema-generation.scripts.action=create` and `...create-target=build/schema.sql`, then turn it into a hand-reviewed Flyway script.

## Q17. Explain the transient, managed, detached, and removed entity states.

```text
             new Customer(...)
                   |
               TRANSIENT  (not tracked, no row, usually no id)
                   | persist()
                   v
  find()/query -> MANAGED  <------------ merge() returns a managed copy
                   |   ^                          ^
   remove()        |   |                          |
     v             |   |                          |
  REMOVED          |   +---- (re-loaded)          |
  (DELETE at flush)| close()/clear()/detach()/    |
                   | end of transaction           |
                   v                              |
               DETACHED  -------------------------+
               (has id + row, but no longer tracked)
```

| State | Has DB row? | Tracked by persistence context? | Changes saved automatically? |
|---|---|---|---|
| **Transient** (new) | No | No | No |
| **Managed** (persistent) | Yes (or will at flush) | **Yes** | **Yes**, by dirty checking at flush |
| **Detached** | Yes | No | No: must `merge()` |
| **Removed** | Yes until flush | Yes, scheduled for `DELETE` | Deleted at flush/commit |

### Example

```java
@Transactional
public void lifecycle() {
    Customer c = new Customer("asha@x.com", "Asha");   // transient
    em.persist(c);                                      // managed (INSERT at flush)
    c.setFullName("Asha Rao");                          // tracked: UPDATE at flush
    em.flush();
    em.detach(c);                                       // detached
    c.setFullName("A. Rao");                            // NOT saved
    Customer managed = em.merge(c);                     // managed copy; changes copied
    em.remove(managed);                                 // removed: DELETE at flush
}
```

In Spring, entities returned from a `@Transactional` service method are **detached** once the transaction ends (unless Open Session in View keeps the context open, Q44).

## Q18. What is a persistence context, and how does it track managed entities?

### Meaning

A **persistence context** is the set of **managed entity instances** for one unit of work. In Spring it is usually **bound to the transaction**: it starts with the first `EntityManager` use inside the transaction and ends at commit/rollback.

### What it contains (Hibernate's `PersistenceContext`)

| Part | Purpose |
|---|---|
| **Identity map** (`EntityKey(type, id) → instance`) | One instance per row; `find()` returns the cached instance without SQL (first-level cache) |
| **Loaded-state snapshot** for each entity | Copy of column values at load time, used for **dirty checking** (Q19) |
| **Action queue** | Pending inserts, updates, deletes, collection changes; executed at flush in a safe order |
| Proxies and collection wrappers | `PersistentBag`, `PersistentSet` to track collection changes and lazy loading |
| Entity entries | Status (MANAGED, DELETED, READ_ONLY), version, lock mode |

### Behaviour

```java
@Transactional
public void identity() {
    Customer a = em.find(Customer.class, 1L);   // SELECT
    Customer b = em.find(Customer.class, 1L);   // no SQL: same instance
    assert a == b;
    List<Customer> all = em.createQuery("select c from Customer c", Customer.class)
                           .getResultList();     // SELECT runs, but row 1 maps to 'a'
}
```

- A JPQL query **always runs SQL**, but rows already in the context are returned as the **existing instances** (unflushed in-memory changes win over database values).
- The context **grows** with every loaded entity, which matters for large batch work (Q43).
- **Scope**: transaction-scoped (default in Spring) or **extended** (`@PersistenceContext(type = EXTENDED)`, rarely used: stateful beans).

## Q19. How does Hibernate dirty checking work?

### Mechanism (default, without bytecode enhancement)

1. When an entity is loaded, Hibernate stores a **snapshot** of its property values.
2. At **flush** time, for every managed entity, Hibernate compares current property values with the snapshot (property by property, using the type's `isDirty`).
3. For each changed entity it schedules an `UPDATE`.
4. By default the `UPDATE` sets **all columns** (statement reused from a cache); with `@DynamicUpdate` it sets only changed columns.

```java
@Transactional
public void rename(Long id, String name) {
    Customer c = customerRepository.findById(id).orElseThrow();
    c.setFullName(name);
    // no save() call needed: at commit -> flush -> dirty check -> UPDATE customer ...
}
```

### When flush happens

- Before **commit** (`FlushMode.AUTO`, the default).
- Before running a **query** whose results could be affected by pending changes (Hibernate checks table overlap for HQL/JPQL; for native SQL, Hibernate bootstrapped through JPA (as in Spring) flushes the whole session unless the query declares its synchronized tables).
- On explicit `em.flush()` / `saveAndFlush()`.

### Costs and controls

| Concern | Control |
|---|---|
| Cost proportional to **number of managed entities × properties** at each flush | Keep contexts small; `clear()` in batches |
| Snapshot memory (roughly doubles entity memory) | **Read-only**: `@Transactional(readOnly = true)` makes Spring set the Hibernate session to read-only and `FlushMode.MANUAL`, so no snapshots or dirty checks |
| Updating all columns | `@DynamicUpdate` for wide tables with small changes |
| Repeated scanning | **Bytecode enhancement** with dirty tracking (`hibernate-enhance-maven-plugin`, `enableDirtyTracking`): entities record their own changed fields |
| Unexpected updates | Mutable types (a `Date` or a JSON object mutated in place, `equals()` missing on a custom type) can look dirty; converters returning new instances every read cause updates on every flush |

## Q20. How do `persist()` and `merge()` differ, particularly in their treatment of the supplied entity instance?

| | `persist(entity)` | `merge(entity)` |
|---|---|---|
| Purpose | Make a **new** (transient) entity managed | Copy the state of a **detached** (or transient) entity into a managed one |
| The instance you pass | **Becomes managed** itself | **Stays as it was** (detached/transient); you must use the **returned** instance |
| Return value | `void` | The **managed** instance |
| SQL | `INSERT` at flush (immediately with `IDENTITY` IDs) | `SELECT` to load the current row (if not in context), then `UPDATE` at flush if different; or `INSERT` if no row exists |
| Detached entity passed | **Exception** (`EntityExistsException` / "detached entity passed to persist") | Normal use case |
| Cascade | `CascadeType.PERSIST` | `CascadeType.MERGE` |

### The classic bug

```java
@Transactional
public Order update(Order detached) {      // e.g. built from a request
    em.merge(detached);
    detached.setStatus(OrderStatus.PAID);   // BUG: change on the detached copy, NOT saved
    return detached;
}

@Transactional
public Order updateCorrect(Order detached) {
    Order managed = em.merge(detached);     // use the returned instance
    managed.setStatus(OrderStatus.PAID);    // tracked -> UPDATE
    return managed;
}
```

### Practical guidance

- New entity → `persist`.
- Changing existing data → **load it** (`find`), change fields on the managed instance. This is clearer and safer than merging a detached object built from a request (merge copies **every** field, including ones the client shouldn't change, and can overwrite concurrent changes unless `@Version` is used).
- `merge` is useful for long conversations where a detached entity was edited, with `@Version` to detect conflicts.

## Q21. How does Spring Data JPA's `save()` decide whether to persist or merge an entity?

`SimpleJpaRepository.save()`:

```java
@Transactional
public <S extends T> S save(S entity) {
    if (entityInformation.isNew(entity)) {
        entityManager.persist(entity);
        return entity;
    } else {
        return entityManager.merge(entity);
    }
}
```

### How `isNew()` is decided (`JpaMetamodelEntityInformation`)

1. If the entity implements **`Persistable`**, its own `isNew()` method decides.
2. Otherwise, if the entity has a **`@Version` attribute of a wrapper type** (`Integer`, `Long`): `version == null` → new.
3. Otherwise, by **ID**: `id == null` → new (for primitive IDs, `0` → new).

### Consequences

| Situation | Result |
|---|---|
| `@GeneratedValue Long id`, new object | `id == null` → `persist` → INSERT. Good |
| **Assigned ID** (UUID set in constructor, natural key) without version | ID not null → treated as existing → **`merge`** → extra `SELECT` first, then INSERT. Works, but slower; and the returned object is a different instance |
| Detached entity from a request with an ID | `merge`: copies all fields, overwriting columns with nulls if the DTO lacked them |

### Fix for assigned IDs

```java
@Entity
public class Payment implements Persistable<UUID> {
    @Id
    private UUID id = UUID.randomUUID();

    @Transient
    private boolean isNew = true;

    @Override public UUID getId() { return id; }
    @Override public boolean isNew() { return isNew; }

    @PostPersist @PostLoad
    void markNotNew() { this.isNew = false; }
}
```

Or add `@Version private Long version;` (wrapper type): `null` means new.

**Always use the return value** of `save()`: with merge it is a different, managed instance.

## Q22. How does `saveAndFlush()` differ from `save()`? How does flushing differ from committing?

| | `save()` | `saveAndFlush()` |
|---|---|---|
| Effect | `persist`/`merge`; SQL **may be delayed** until flush | Same, then **`flush()` immediately** |
| When SQL runs | At flush: before commit or before an affected query (with `IDENTITY` IDs the INSERT runs immediately anyway) | Right away |
| Errors (constraint violations) | Surface **later**, at commit, outside your try/catch | Surface **at this line**, so you can catch them |

### Flush vs commit

| | **Flush** | **Commit** |
|---|---|---|
| What | Sends pending SQL (INSERT/UPDATE/DELETE) to the database **within** the current transaction | Ends the transaction, making changes **permanent and visible** to others |
| Can be undone? | **Yes**, by rollback | No |
| Visible to other transactions? | No (except at READ UNCOMMITTED) | Yes |
| Locks | Row locks taken at flush are held until commit | Released |

```java
@Transactional
public void register(String email) {
    try {
        customerRepository.saveAndFlush(new Customer(email, "New"));
    } catch (DataIntegrityViolationException e) {        // unique email violated now
        throw new EmailAlreadyUsedException(email);
    }
    // ... later the transaction commits; flush doesn't commit anything
}
```

### When to use `saveAndFlush`

- To catch constraint violations at a known point.
- When a following **native query or stored procedure** must see the changes (if auto-flush wouldn't cover it).
- Avoid it in loops: flushing each entity prevents batching.

## Q23. In Hibernate versions that provide them, how do `save()` and `saveOrUpdate()` behave?

**Version note:** `Session.save()`, `saveOrUpdate()` and `update()` are Hibernate-native (not JPA). They were **deprecated in Hibernate 6.0** and **removed in Hibernate 7.0**. Use `persist()` and `merge()` (Q20). The description below applies to Hibernate 5.x/6.x.

### `session.save(entity)`

- Makes a **transient** instance persistent and **returns the generated identifier** (`Serializable`).
- May run the `INSERT` immediately to obtain the ID (with `IDENTITY`), otherwise at flush.
- Called outside a transaction it can still assign the ID (unlike JPA rules).
- **On a detached instance** it treats it as new: assigns a **new ID** and inserts a **duplicate row**. A dangerous difference from `persist()`, which throws.

### `session.update(entity)`

- **Reattaches a detached** instance: makes that same instance managed and schedules an `UPDATE` at flush (even if nothing changed, unless `select-before-update`).
- Throws `NonUniqueObjectException` if the session already holds another instance with the same ID.

### `session.saveOrUpdate(entity)`

- Decides by the identifier/version "unsaved-value": transient (null ID) → `save()`; detached → `update()`.
- Reattaches the **same instance** (unlike `merge`, which copies onto a managed instance).

### Comparison

| Method | API | Instance becomes managed? | Detached input | Status |
|---|---|---|---|---|
| `persist` | JPA | Yes | Exception | Current |
| `merge` | JPA | **No**, returns managed copy | Copies state | Current |
| `save` | Hibernate | Yes | Inserts a new row | Removed in 7 |
| `update` | Hibernate | Yes (reattach) | Reattaches | Removed in 7 |
| `saveOrUpdate` | Hibernate | Yes | Reattaches | Removed in 7 |

Migration to Hibernate 7: replace `save` with `persist`, `update`/`saveOrUpdate` with `merge` (and use its return value), or load-and-modify.

## Q24. In Hibernate versions that provide them, how do `get()` and `load()` differ?

**Version note:** in Hibernate 6.x both exist; `load()` is **deprecated** (6.0) and **removed in 7.0** (use `getReference()`); in 7.0 `get()` is **deprecated** in favour of `find()`. The JPA equivalents are `find()` and `getReference()`.

| | `get()` / JPA `find()` | `load()` / JPA `getReference()` |
|---|---|---|
| Database hit | **Immediately** (unless already in the persistence context or second-level cache) | **No query** at call time; returns a **proxy** with only the ID |
| Missing row | Returns **`null`** | Proxy is returned; **exception when first accessed** (`ObjectNotFoundException` in Hibernate / `EntityNotFoundException` in JPA) |
| Return | Real initialised entity | Uninitialised proxy (subclass generated by ByteBuddy) |
| Use case | You need the data or need to check existence | You only need a **reference** to set a foreign key |

### Example

```java
@Transactional
public void addLine(Long orderId, Long productId, int qty) {
    Order order = em.find(Order.class, orderId);                   // SELECT order
    if (order == null) throw new OrderNotFoundException(orderId);

    Product product = em.getReference(Product.class, productId);   // no SELECT
    order.addLine(new OrderLine(product, qty));  // INSERT uses product_id
}
```

If `productId` doesn't exist, the INSERT fails with a foreign key violation at flush rather than an early, clear error, so validate if the business needs a friendly message.

### Spring Data equivalents

`findById()` → `find()` wrapped in `Optional`; `getReferenceById()` → `getReference()`.

Accessing a proxy **after the session is closed** causes `LazyInitializationException` (Q38). Calling `getId()` on a proxy does **not** initialise it.

## Q25. How do JPQL and native SQL queries differ? When would you choose each?

| | JPQL (and Hibernate's HQL) | Native SQL |
|---|---|---|
| Operates on | **Entities and their fields** (`select o from Order o where o.customer.email = :e`) | **Tables and columns** |
| Portability | Database-independent; translated by the dialect | Database-specific |
| Result | Managed entities, DTO constructor results, scalars | Rows mapped to entities (if columns match), scalars, `Tuple`, interface projections, `@SqlResultSetMapping` |
| Validation | Parsed and checked against the entity model (Spring Data: at startup) | Checked only by the database at execution |
| Relationships | Navigate paths, `join fetch` | Manual joins |
| Features | Standard SQL subset; Hibernate 6 HQL adds a lot: window functions, CTEs (`with`), set operations, `limit/offset`, `insert ... select` | **Everything** the database supports: window functions, recursive CTEs, `LATERAL`, JSON operators, hints, `ON CONFLICT`, full-text |
| Flush/caching integration | Auto-flush knows the affected tables | Flush behaviour needs care (Q19); second-level cache doesn't know which entities changed after native updates |

### Examples

```java
// JPQL with DTO projection (no entity tracking cost)
List<OrderSummary> summaries = em.createQuery("""
        select new com.shop.OrderSummary(o.id, o.orderNumber, o.total, c.fullName)
        from Order o join o.customer c
        where o.status = :status
        order by o.createdAt desc""", OrderSummary.class)
    .setParameter("status", OrderStatus.PAID)
    .setMaxResults(50)
    .getResultList();

// Native SQL for a PostgreSQL-specific query
List<Object[]> ranked = em.createNativeQuery("""
        SELECT id, customer_id, total,
               rank() OVER (PARTITION BY customer_id ORDER BY total DESC) AS rnk
        FROM orders
        WHERE created_at >= :from""")
    .setParameter("from", from)
    .getResultList();
```

### Choosing

- **JPQL by default** for entity loading and typical queries: portable, validated, integrated with the persistence context.
- **Native SQL** when you need DB-specific features, query hints, highly tuned SQL, or bulk operations; for **reporting** consider `JdbcClient` instead of JPA entirely.
- Always use **parameters** (`:name`), never string concatenation: prevents SQL injection and lets the DB reuse plans.

## Q26. How would you use `@Query` when repository-derived methods are insufficient?

### JPQL with named parameters

```java
public interface OrderRepository extends JpaRepository<Order, Long> {

    @Query("""
           select o from Order o
           where o.customer.id = :customerId
             and o.status in :statuses
             and o.createdAt >= :from
           order by o.createdAt desc""")
    List<Order> findRecent(@Param("customerId") Long customerId,
                           @Param("statuses") Collection<OrderStatus> statuses,
                           @Param("from") Instant from);
}
```

(With the `-parameters` compiler flag, which Spring Boot's build plugins enable, `@Param` can be omitted.)

### Fetch join to avoid N+1

```java
@Query("select distinct o from Order o join fetch o.lines where o.id = :id")
Optional<Order> findWithLines(Long id);
```

(Hibernate 6+ de-duplicates root entities of a fetch join automatically; `distinct` is harmless and documents intent.)

### Projections (read only what you need)

```java
public record OrderRow(Long id, String orderNumber, BigDecimal total) { }

@Query("""
       select new com.shop.order.OrderRow(o.id, o.orderNumber, o.total)
       from Order o where o.customer.id = :customerId""")
List<OrderRow> findRows(Long customerId);
```

### Paging with a custom count query

```java
@Query(value = "select o from Order o join o.customer c where c.region = :region",
       countQuery = "select count(o) from Order o join o.customer c "
                  + "where c.region = :region")
Page<Order> findByRegion(String region, Pageable pageable);
```

### Native query

```java
@Query(value = """
        SELECT * FROM orders
        WHERE status = 'PAID' AND created_at < now() - interval '2 days'
        ORDER BY created_at
        LIMIT :limit
        FOR UPDATE SKIP LOCKED""", nativeQuery = true)
List<Order> lockStalePaidOrders(int limit);       // must be called in a transaction
```

### Bulk update/delete

```java
@Modifying(clearAutomatically = true, flushAutomatically = true)
@Query("update Order o set o.status = 'EXPIRED' where o.status = 'PENDING' "
     + "and o.createdAt < :cutoff")
int expireOld(Instant cutoff);
```

- `@Modifying` is required for update/delete queries; call them inside `@Transactional`.
- Bulk JPQL **bypasses the persistence context**: managed entities become stale, `@Version` isn't incremented automatically, lifecycle callbacks and cascades don't run. `clearAutomatically = true` clears the context afterwards; `flushAutomatically = true` flushes pending changes before.

### Good practice

- Keep queries in the repository; prefer text blocks for readability.
- Use SpEL `#{#entityName}` in generic base repositories.
- Test each `@Query` in a `@DataJpaTest` with Testcontainers (native queries aren't validated at startup).

## Q27. When would you use the Criteria API or Spring Data Specifications for dynamic queries?

**Dynamic query** = the `WHERE` clause depends on runtime input, e.g. an order search screen with optional filters (status, customer email, date range, min total). Writing every combination as a method or concatenating JPQL strings is unmanageable and unsafe.

### Spring Data Specifications (built on the Criteria API)

```java
public interface OrderRepository
        extends JpaRepository<Order, Long>, JpaSpecificationExecutor<Order> { }

public final class OrderSpecs {
    private OrderSpecs() { }

    public static Specification<Order> hasStatus(OrderStatus status) {
        return (root, query, cb) -> cb.equal(root.get("status"), status);
    }
    public static Specification<Order> customerEmail(String email) {
        return (root, query, cb) -> cb.equal(
                cb.lower(root.join("customer").get("email")), email.toLowerCase());
    }
    public static Specification<Order> createdBetween(Instant from, Instant to) {
        return (root, query, cb) -> cb.between(root.get("createdAt"), from, to);
    }
}

// service: add only the filters that were supplied
public Page<Order> search(OrderFilter f, Pageable pageable) {
    List<Specification<Order>> specs = new ArrayList<>();
    if (f.status() != null) specs.add(OrderSpecs.hasStatus(f.status()));
    if (f.email() != null)  specs.add(OrderSpecs.customerEmail(f.email()));
    if (f.from() != null && f.to() != null) {
        specs.add(OrderSpecs.createdBetween(f.from(), f.to()));
    }
    return orderRepository.findAll(Specification.allOf(specs), pageable);
}
```

### Plain Criteria API (when not using Spring Data, or for complex projections)

```java
CriteriaBuilder cb = em.getCriteriaBuilder();
CriteriaQuery<OrderRow> cq = cb.createQuery(OrderRow.class);
Root<Order> o = cq.from(Order.class);
List<Predicate> where = new ArrayList<>();
if (status != null) where.add(cb.equal(o.get(Order_.status), status));
if (minTotal != null) where.add(cb.ge(o.get(Order_.total), minTotal));
cq.select(cb.construct(OrderRow.class, o.get(Order_.id), o.get(Order_.orderNumber),
                       o.get(Order_.total)))
  .where(where.toArray(Predicate[]::new))
  .orderBy(cb.desc(o.get(Order_.createdAt)));
List<OrderRow> rows = em.createQuery(cq).setMaxResults(100).getResultList();
```

`Order_` is the **static metamodel** generated by the Hibernate annotation processor (`hibernate-jpamodelgen`, renamed `hibernate-processor` in newer versions): type-safe attribute names, so renaming a field breaks compilation instead of runtime.

### When to use what

| Need | Choice |
|---|---|
| Fixed query | Derived method or `@Query` |
| A few optional filters on one entity | **Specifications** (composable, reusable, testable) |
| Simple "filter by example object" | Query by Example (`Example.of(probe, matcher)`); limited (no ranges, no OR across fields) |
| Complex dynamic queries, projections, subqueries | Criteria API with metamodel, or **Querydsl / jOOQ / Blaze-Persistence** for more readable code |
| Full-text, fuzzy search across many fields | A search engine (OpenSearch/Elasticsearch), not Criteria |

Also: make sure each common filter combination has a suitable **index**; dynamic queries make it easy to create unindexable searches.

## Q28. How do lazy and eager fetching differ? What trade-offs arise when choosing between them?

| | **Lazy** | **Eager** |
|---|---|---|
| When the association loads | **On first access** (proxy or collection wrapper triggers a query) | **Immediately** with the owner (join or extra query) |
| JPA defaults | `@OneToMany`, `@ManyToMany` | `@ManyToOne`, `@OneToOne` |
| Risk | `LazyInitializationException` outside a session; **N+1** if accessed in loops | **Loads data you don't need, every time**; can't be turned off per query; cascades into big graphs; N+1 in JPQL queries (eager associations of query results are loaded with extra selects) |

### Recommendation: make everything LAZY, then fetch per use case

```java
@ManyToOne(fetch = FetchType.LAZY)          // override the EAGER default
@JoinColumn(name = "customer_id")
private Customer customer;
```

Then decide, **per query**, what to load:

| Technique | Example |
|---|---|
| Fetch join | `select o from Order o join fetch o.customer where o.id = :id` (Q30) |
| Entity graph | `@EntityGraph(attributePaths = {"customer", "lines"})` (Q31) |
| DTO projection | `select new OrderRow(o.id, c.fullName) ...` (no entities at all) |
| Batch fetching | `hibernate.default_batch_fetch_size=50` or `@BatchSize`: loads lazy proxies/collections in groups with `IN (...)` |

### Why not EAGER

EAGER is a **static** decision for **all** use cases. If `Order.customer` is EAGER, then a query for 1,000 orders also loads 1,000 customers (possibly with extra queries), even when the screen shows only order numbers. You can make a LAZY association eager for one query, but you **can't** make an EAGER association lazy for one query.

### Lazy loading details

- `@ManyToOne` lazy uses a **proxy**; `getId()` doesn't trigger loading.
- Lazy loading needs an **open persistence context**; outside it you get `LazyInitializationException` (Q38).
- Lazy basic fields (`@Basic(fetch = LAZY)` for a large text) and lazy inverse `@OneToOne` require **bytecode enhancement**.

## Q29. What is the N+1 query problem, and how can ordinary entity navigation trigger it?

### Meaning

The code runs **1 query** to load a list of N parents, then **N more queries**, one per parent, to load an association. With 500 orders that is 501 round-trips instead of 1 or 2.

### How ordinary code triggers it

```java
@Transactional(readOnly = true)
public List<OrderView> recentOrders() {
    List<Order> orders = orderRepository.findTop500ByOrderByCreatedAtDesc();  // 1 query
    return orders.stream()
        .map(o -> new OrderView(o.getOrderNumber(),
                                // lazy proxy -> 1 query each
                                o.getCustomer().getFullName(),
                                o.getLines().size()))  // lazy collection -> 1 query each
        .toList();
}
```

SQL log:

```text
select ... from orders order by created_at desc limit 500
select ... from customer where id=?        -- repeated for each distinct customer
select ... from order_line where order_id=? -- repeated 500 times
```

Up to **1 + 500 + 500 = 1,001 queries**. Nothing in the Java code looks like a query: a getter does it.

### Other triggers

- **EAGER** `@ManyToOne` on entities returned by a JPQL query: Hibernate runs a separate select per distinct association (the query doesn't join it automatically).
- **Jackson serialization** of entities: the serializer walks lazy associations (with OSIV on).
- `toString()`, `equals()`/`hashCode()` that touch associations.
- MapStruct/ModelMapper mapping entity graphs.

### Fixes

| Fix | Result |
|---|---|
| `join fetch` / `@EntityGraph` | 1 query with joins (Q30, Q31) |
| DTO projection query | 1 query, only needed columns |
| `@BatchSize(size = 50)` / `hibernate.default_batch_fetch_size` | 1 + N/50 queries using `IN (...)`: a good **global safety net** |
| `@Fetch(FetchMode.SUBSELECT)` on a collection | 2 queries: the second uses the original query as a subquery |

Detecting and proving the fix is Q39.

## Q30. How does a fetch join affect association loading?

A **fetch join** (`join fetch`) tells Hibernate to load the association **in the same SQL query** and **initialise** it in the returned entities. A plain `join` only joins for filtering; the association stays lazy.

```java
// Plain join: filter by customer, but customer is NOT initialised
select o from Order o join o.customer c where c.region = 'WEST'

// Fetch join: customer data selected in the same query and populated
select o from Order o join fetch o.customer c where c.region = 'WEST'
```

```sql
-- generated SQL for the fetch join
SELECT o.id, o.order_number, ..., c.id, c.full_name, ...
FROM orders o
JOIN customer c ON c.id = o.customer_id
WHERE c.region = 'WEST'
```

### Effects and pitfalls

| Aspect | Behaviour |
|---|---|
| Queries | N+1 replaced by **one** query |
| To-one fetch | Safe: one row per parent |
| **To-many fetch** (`join fetch o.lines`) | SQL returns one row per **child**: the parent is repeated. Hibernate 6+ de-duplicates root entities automatically (Hibernate 5 needed `distinct`) |
| **Pagination + collection fetch** | `setMaxResults` can't be applied in SQL (it would cut children), so Hibernate loads **all** rows and paginates **in memory**, logging warning HHH90003004. Set `hibernate.query.fail_on_pagination_over_collection_fetch=true` to make it an error. Fix: page the parent IDs first, then fetch join for those IDs |
| **Multiple bag fetches** | Fetching two `List` collections at once → `MultipleBagFetchException` (cartesian product). Use `Set`, or fetch one collection per query, or batch fetching |
| Cartesian explosion | Fetching two collections of 50 items each returns 2,500 rows per parent. Split into separate queries |
| Filtering a fetched collection | `join fetch o.lines l where l.qty > 5` returns entities with **partially loaded** collections: dangerous if modified. Don't filter on a fetched collection alias |
| `LEFT JOIN FETCH` | Includes parents without children/with null association |

### Safe pattern for paged parents with children

```java
@Query("select o.id from Order o where o.customer.id = :cid order by o.createdAt desc")
List<Long> findPageIds(Long cid, Pageable page);

@Query("select o from Order o left join fetch o.lines where o.id in :ids")
List<Order> findWithLines(Collection<Long> ids);       // then re-sort by ids order
```

## Q31. What is an entity graph, and how would you use `@EntityGraph` to control fetching?

### Meaning

An **entity graph** (JPA 2.1+) is a declarative description of **which associations to load** for a query, passed as a hint. It overrides lazy loading for that query only, without writing a fetch join.

- **Fetch graph** (`jakarta.persistence.fetchgraph`): listed attributes eager; others treated as lazy.
- **Load graph** (`jakarta.persistence.loadgraph`): listed attributes eager; others keep their mapped fetch type.

(In Hibernate, unlisted *basic* attributes are still loaded without bytecode enhancement.)

### Spring Data `@EntityGraph`

```java
public interface OrderRepository extends JpaRepository<Order, Long> {

    @EntityGraph(attributePaths = {"customer", "lines", "lines.product"})
    Optional<Order> findWithDetailsById(Long id);

    @EntityGraph(attributePaths = "customer")             // to-one only: safe to page
    Page<Order> findByStatus(OrderStatus status, Pageable pageable);

    @Override
    @EntityGraph(attributePaths = "customer")
    List<Order> findAll();
}
```

### Named entity graph on the entity

```java
@Entity
@NamedEntityGraph(name = "Order.details",
    attributeNodes = {
        @NamedAttributeNode("customer"),
        @NamedAttributeNode(value = "lines", subgraph = "lines")
    },
    subgraphs = @NamedSubgraph(name = "lines",
                               attributeNodes = @NamedAttributeNode("product")))
public class Order { ... }

@EntityGraph(value = "Order.details", type = EntityGraph.EntityGraphType.FETCH)
Optional<Order> findDetailedById(Long id);
```

### Programmatic

```java
EntityGraph<Order> graph = em.createEntityGraph(Order.class);
graph.addAttributeNodes("customer");
Order o = em.find(Order.class, id, Map.of("jakarta.persistence.fetchgraph", graph));
```

### Entity graph vs fetch join

| | Entity graph | Fetch join |
|---|---|---|
| Works with derived queries | **Yes** | No (needs `@Query`) |
| Reusable across queries | Yes (named graph) | Copy per query |
| Readability | Declarative | Explicit SQL-like |
| Same pitfalls (collections + paging, multiple bags) | Yes | Yes |

Hibernate implements entity graphs as SQL joins, so the to-many pagination warning from Q30 applies too.

## Q32. How do Hibernate's first-level and second-level caches differ in scope and behavior?

| | **First-level cache** | **Second-level cache (L2)** |
|---|---|---|
| Scope | **One persistence context** (`Session`/`EntityManager`, usually one transaction) | **`SessionFactory`**: shared by all sessions/threads in the JVM (or a cluster with a distributed provider) |
| Enabled | Always; can't be disabled | **Off by default**; configured per entity/collection |
| Stores | Entity **instances** | Entity **data** in a disassembled form (column values), not live objects |
| Lifetime | Until the context closes or is cleared | Until eviction/expiry/invalidation |
| Purpose | Identity guarantee (one instance per row), avoid repeated loads in a unit of work, write-behind | Avoid hitting the DB for frequently read, rarely changed data across requests |
| Consistency | Always consistent within the transaction | Needs a **concurrency strategy**; risk of stale data if the DB is changed outside Hibernate |
| Providers | Built in | JCache (`hibernate-jcache`) with Ehcache 3, Caffeine (via JCache), Infinispan, Hazelcast |

### Lookup order for `em.find(Product.class, 7L)`

```text
1. First-level cache (this persistence context)   -> hit: return the same instance
2. Second-level cache (if Product is cacheable)   -> hit: build entity from cached data
3. Database SELECT                                -> put into L1 (and L2)
```

### Important behaviours

- **Queries bypass L2** for the query itself: a JPQL query always runs SQL (it can still use L2 to assemble entities if only IDs are returned with the **query cache**, which must be enabled separately and is rarely worth it).
- Native SQL updates and bulk JPQL updates **invalidate** whole L2 regions (Hibernate can't know which rows changed).
- Collections are cached separately (only IDs of elements).

### Configuration (Hibernate 6/7 with JCache + Ehcache)

```yaml
spring:
  jpa:
    properties:
      hibernate:
        cache:
          use_second_level_cache: true
          region.factory_class: jcache
      jakarta.persistence.sharedCache.mode: ENABLE_SELECTIVE
```

```java
@Entity
@Cacheable
@org.hibernate.annotations.Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
public class Country { ... }
```

Choosing what to cache is Q33.

# Part 3: Advanced — Correctness, Caching, and Production Behavior

## Q33. How would you decide what to place in a second-level cache and evaluate its consistency and performance trade-offs?

### Good candidates

| Data | Why |
|---|---|
| **Reference data**: countries, currencies, tax codes, product categories, configuration | Read constantly, change rarely, small |
| Entities loaded **by ID** very often (`find`, `getReference`, to-one associations) | L2 serves `find` by ID; it does **not** speed up arbitrary queries |
| Read-mostly entities with tolerance for brief staleness | E.g. product descriptions |

### Bad candidates

- **Frequently updated** data (stock levels, balances, order status): constant invalidation, lock traffic, little benefit.
- Data **modified outside Hibernate** (other services, batch SQL, DBAs): L2 serves stale data.
- **Huge** tables with random access (low hit ratio, memory pressure).
- Data needing **strict consistency** across a cluster unless using a transactional distributed cache.

### Concurrency strategies

| Strategy | Behaviour | Use for |
|---|---|---|
| `READ_ONLY` | Never updated; modification throws | Immutable reference data |
| `NONSTRICT_READ_WRITE` | Invalidates after commit; brief stale window possible | Rarely updated, staleness acceptable |
| `READ_WRITE` | Soft locks during update; readers go to DB while locked | Read-mostly data needing consistency |
| `TRANSACTIONAL` | JTA-transactional caches (Infinispan) | Strict consistency in XA environments |

### Cluster considerations

With **several application instances**, a local cache (Ehcache/Caffeine per JVM) on one node doesn't see updates made by another node, so it becomes stale until expiry. Options: `READ_ONLY` data only, short TTLs, or a **distributed/replicated** provider (Infinispan, Hazelcast) with invalidation messages.

### How to evaluate

1. **Measure first**: are these lookups actually a bottleneck? (`pg_stat_statements` call counts, APM).
2. Enable `hibernate.generate_statistics` and watch per-region **hit/miss/put** counts: `SessionFactory.getStatistics().getDomainDataRegionStatistics("com.shop.Country")`.
3. Expose cache metrics via Micrometer (JCache/Ehcache metrics).
4. Load test with and without the cache: compare p99 latency, DB QPS, heap usage and GC.
5. Test **staleness**: update via another node or SQL and check what readers see.

### Alternatives

Often a **Spring Cache** (`@Cacheable` on a service method returning DTOs, backed by Caffeine or Redis) is simpler and more explicit than L2: you cache **exactly the view you need**, with clear keys and TTLs, and it works for query results too.

## Q34. How would you implement soft deletion while ensuring ordinary reads do not unexpectedly return deleted records?

### Option 1: Hibernate `@SoftDelete` (Hibernate 6.4+)

```java
@Entity
@SoftDelete(columnName = "deleted")                   // boolean column, default strategy
public class Customer { ... }

// Newer versions (available in Hibernate 7): store a timestamp instead
@SoftDelete(strategy = SoftDeleteType.TIMESTAMP, columnName = "deleted_at")
```

- `em.remove(customer)` / `repository.delete(customer)` becomes `UPDATE customer SET deleted = true WHERE id = ?`.
- **All** loads, queries, associations and collections automatically add `deleted = false`.
- Works on collections too (`@SoftDelete` on `@ElementCollection` / `@OneToMany`).

### Option 2: `@SQLDelete` + `@SQLRestriction` (Hibernate 6.3+; older: `@Where`)

```java
@Entity
@SQLDelete(sql = "UPDATE customer SET deleted_at = now() WHERE id = ? AND version = ?")
@SQLRestriction("deleted_at IS NULL")
public class Customer {
    private Instant deletedAt;
    @Version private int version;
}
```

`@SQLDelete` parameters must match what Hibernate binds (id, then version when versioned).

### Gaps to handle

| Gap | Handling |
|---|---|
| **Native SQL** queries | Not filtered: add the condition yourself, or query through a **database view** `active_customer` |
| **Unique constraints** (email unique, but a deleted customer has it) | **Partial unique index**: `CREATE UNIQUE INDEX ux_customer_email ON customer (lower(email)) WHERE deleted_at IS NULL` |
| **Foreign keys / associations** | A soft-deleted customer still referenced by orders: decide whether orders show it (with the restriction, `order.getCustomer()` may fail with `EntityNotFoundException`). Use `@NotFound` carefully, or don't soft-delete referenced master data; **anonymise** instead |
| **Admin/audit screens** needing deleted rows | Native query or a separate read-only entity mapped to the same table without the restriction; or Hibernate `@Filter` (can be enabled/disabled per session) instead of a fixed restriction |
| **Performance** | Partial indexes `WHERE deleted_at IS NULL` on the common lookups |
| **Bulk JPQL deletes** | `delete from Customer` is **not** converted by `@SQLDelete` (it is with `@SoftDelete`); test it |
| **GDPR / retention** | Soft delete isn't erasure; schedule hard delete or anonymisation |
| **Cascades** | Soft-deleting a parent doesn't automatically soft-delete children unless mapped with cascade remove + soft delete on children |

### Tests

Integration tests asserting that repository finders, associations and paged queries **don't return** deleted rows, and that re-creating a customer with a deleted customer's email works.

## Q35. How does a version column support optimistic locking in JPA?

### Mechanism

```java
@Entity
public class Product {
    @Id private Long id;
    private int stock;
    @Version private long version;       // int/long/short or wrapper, or Instant
}
```

1. Reading the entity also reads `version` (say 7).
2. On update, Hibernate adds the version to the `WHERE` clause and increments it (SQL below).
3. If another transaction already committed version 8, **0 rows** are updated. Hibernate throws `OptimisticLockException` (Spring translates it to `ObjectOptimisticLockingFailureException`). The transaction is rolled back.

```sql
UPDATE product SET stock = 4, version = 8 WHERE id = 101 AND version = 7;
```

```text
T1 reads product 101 (stock 5, v7)      T2 reads product 101 (stock 5, v7)
T1 sets stock 4, commits -> v8          T2 sets stock 3
                                        UPDATE ... WHERE version = 7 -> 0 rows
                                        -> OptimisticLockException (no lost update)
```

### Details

- No database lock is held between read and write: **high concurrency** when conflicts are rare.
- Version increments on any change of the entity's own columns. Changes to an owned collection also increment the owner's version by default (`@OptimisticLock(excluded = true)` to opt out for a field).
- `LockModeType.OPTIMISTIC_FORCE_INCREMENT` increments the root's version even without changes (useful to protect an aggregate when only its children change).
- **Detached entities / REST**: send the version to the client (`ETag: "7"` or a field); on update compare it (or `merge` a detached entity carrying the old version) so a user who edited stale data gets a **409/412** instead of overwriting.
- Bulk JPQL updates don't increment the version automatically: use `set e.version = e.version + 1` (or Hibernate's `update versioned`).
- `@Version` also helps Spring Data's `isNew()` (wrapper type, Q21).

## Q36. When would you choose optimistic versus pessimistic locking?

| | **Optimistic** (`@Version`) | **Pessimistic** (`SELECT ... FOR UPDATE`) |
|---|---|---|
| Assumption | Conflicts are **rare** | Conflicts are **likely** |
| Locks held | None while working; conflict detected at write | Row locks from read until commit |
| On conflict | Exception → **retry** or ask the user | Others **wait** (or fail fast with `NOWAIT`/timeout) |
| Throughput | High when conflicts are rare; wasted work and retries when frequent | Predictable under contention; lower concurrency, deadlock risk |
| Long user "think time" (edit form) | **Yes**: works across requests with the version in the form | **No**: can't hold DB locks across HTTP requests |
| Use cases | Editing a profile, product details, most CRUD | Hot counters, seat/stock allocation under heavy contention, sequential number allocation, queue processing (`SKIP LOCKED`) |

### Pessimistic locking in JPA / Spring Data

```java
public interface ProductRepository extends JpaRepository<Product, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)                    // SELECT ... FOR UPDATE
    @QueryHints(@QueryHint(name = "jakarta.persistence.lock.timeout", value = "2000"))
    @Query("select p from Product p where p.id = :id")
    Optional<Product> findForUpdate(Long id);
}
```

- `PESSIMISTIC_READ` → shared lock (`FOR SHARE` in PostgreSQL).
- `PESSIMISTIC_WRITE` → exclusive (`FOR UPDATE`).
- Lock timeout `0` → `NOWAIT`; Hibernate's `LockOptions.SKIP_LOCKED` (`-2`) → `SKIP LOCKED` for work queues.
- Always lock rows in a **consistent order** (e.g. by ID) to avoid deadlocks; keep the transaction **short**.

### A third option: atomic conditional updates

Often better than both for counters:

```sql
UPDATE product SET stock = stock - :qty WHERE id = :id AND stock >= :qty;
```

One statement, no read-modify-write, no retries (Q37).

## Q37. Multiple users update the same product's stock concurrently. How would you prevent lost updates and handle conflicts?

### The problem

```java
@Transactional
public void reserve(Long productId, int qty) {
    Product p = productRepository.findById(productId).orElseThrow();  // stock = 5
    if (p.getStock() < qty) throw new OutOfStockException();
    p.setStock(p.getStock() - qty);                                   // both write 4
}
```

Two concurrent calls both read 5 and both write 4: one sale is **lost** (or stock oversold).

### Solution 1: atomic conditional update (best for simple counters)

```java
@Modifying
@Query("""
       update Product p set p.stock = p.stock - :qty, p.version = p.version + 1
       where p.id = :id and p.stock >= :qty""")
int decrementStock(Long id, int qty);

@Transactional
public void reserve(Long productId, int qty) {
    if (productRepository.decrementStock(productId, qty) == 0) {
        throw new OutOfStockException(productId);      // not enough stock (or no product)
    }
}
```

The database serialises updates on the row; the condition guarantees stock never goes negative. Add a `CHECK (stock >= 0)` constraint as a safety net.

### Solution 2: optimistic locking with retry (when the logic is more complex)

```java
@Retryable(retryFor = ObjectOptimisticLockingFailureException.class,
           maxAttempts = 3, backoff = @Backoff(delay = 50, multiplier = 2))
@Transactional
public void reserveWithRules(Long productId, int qty) {
    Product p = productRepository.findById(productId).orElseThrow();
    p.reserve(qty);              // domain rules: limits per customer, bundles, etc.
}                                // UPDATE ... WHERE version = ? -> conflict -> retry
```

The retry must wrap the **whole transaction** (a new transaction per attempt): put `@Retryable` on an outer bean, or make sure the retry interceptor runs **outside** the transaction interceptor. (Spring Retry's `@Retryable`; Spring Framework 7 also adds its own `@Retryable` in `org.springframework.resilience.annotation`.)

### Solution 3: pessimistic lock (high contention, multi-row invariants)

```java
@Transactional
public void reserveBundle(List<Long> productIds, int qty) {
    List<Long> sorted = productIds.stream().sorted().toList();   // consistent lock order
    for (Long id : sorted) {
        Product p = productRepository.findForUpdate(id).orElseThrow();
        p.reserve(qty);
    }
}
```

### Handling conflicts for users

| Case | Response |
|---|---|
| Not enough stock | 409 Conflict / business error "only 2 left" |
| Optimistic conflict after retries | 409 with "please retry" |
| Admin editing a product form with a stale version | 412 Precondition Failed (ETag/If-Match), show latest values |

### At very high contention (flash sales)

A single hot row limits throughput (every update waits for the previous one's commit). Options: split stock into **N buckets** rows and pick one randomly; reserve in **Redis** (atomic `DECRBY` / Lua) and reconcile to the DB asynchronously; or queue reservations and process them sequentially per product.

## Q38. `LazyInitializationException` occurs in production but not locally. How would you investigate persistence-context boundaries and fetching differences?

### What the exception means

```text
org.hibernate.LazyInitializationException: could not initialize proxy
[com.shop.Customer#42] - no Session
```

A lazy proxy or collection was accessed **after its persistence context closed**: typically outside the `@Transactional` method, in a controller, a Jackson serializer, an `@Async` thread, a cache, or an event listener.

### Why production differs from local

| Difference | Effect |
|---|---|
| **`spring.jpa.open-in-view`** | Default `true` keeps the session open during view rendering/serialization. If prod sets it to `false` (good practice) but local doesn't, lazy access in controllers works locally only |
| **Profiles / config** | Different `default_batch_fetch_size`, `enable_lazy_load_no_trans` (an anti-pattern) set locally |
| **Data** | Locally the associated entity was **already in the persistence context** (loaded earlier in the same transaction, so no proxy), or the collection was empty/null in test data; prod data takes a different branch that touches an uninitialised association |
| **Second-level cache** | Enabled in one environment: entities come from cache with uninitialised associations |
| **Caching of entities** (`@Cacheable` storing entities) | Prod returns a **cached detached entity** from a previous request; first access to its lazy field fails. Locally the cache may be disabled |
| **Async / threads** | Prod path runs in `@Async`, a `CompletableFuture`, Kafka listener or virtual thread where the transaction isn't active |
| **Proxy vs self-invocation** | `@Transactional` method called from the same class → no transaction → context closed per repository call |
| **Exception paths** | Error handling or logging (`log.info("{}", order)` with `toString()` touching lazy fields) only in prod log level |

### Investigation steps

1. Read the **stack trace**: which entity and field, and which frame accessed it (controller? Jackson `BeanSerializer`? `@Async` executor? cache?).
2. Check where the transaction boundary is: log `TransactionSynchronizationManager.isActualTransactionActive()` at that point, or enable `logging.level.org.springframework.orm.jpa=DEBUG` / `org.springframework.transaction=DEBUG` to see open/close of the EntityManager.
3. Compare **effective configuration** in prod vs local: `/actuator/env` and `/actuator/configprops` for `spring.jpa.*`.
4. Reproduce with **production-like data** (the specific record IDs) in an integration test with Testcontainers and the prod profile settings.
5. Check whether the object came from a **cache** or across a **thread** boundary.

### Fixes (in order of preference)

- **Load what the use case needs inside the transaction**: fetch join / `@EntityGraph` / DTO projection in the service.
- **Map to DTOs inside the transactional service method**; don't return entities to controllers.
- Don't cache entities; cache DTOs.
- Fix self-invocation (move the method to another bean) and async boundaries (pass IDs, load inside the async transaction).
- Keep `open-in-view=false` everywhere, including local, so problems appear early (Q44).
- **Avoid** `hibernate.enable_lazy_load_no_trans=true`: it opens a new session per lazy load, hiding N+1 and consistency problems.

## Q39. An endpoint's query count grows with the number of returned records. How would you detect the N+1 pattern and verify that your fix removes it?

### Detect

**1. SQL logging in a test or local run**

```yaml
logging:
  level:
    org.hibernate.SQL: debug                 # statements
    org.hibernate.orm.jdbc.bind: trace       # bind values (Hibernate 6+)
spring:
  jpa:
    properties:
      hibernate.generate_statistics: true    # per-session summary in the log
```

The statistics log shows, per session, e.g. `1 JDBC statements prepared... 501 JDBC statements executed`. The repeated pattern `select ... from customer where id=?` with changing IDs is the signature.

**2. Production evidence**

- APM/OpenTelemetry traces: one HTTP span with hundreds of identical child DB spans.
- `pg_stat_statements`: a simple primary-key `select` with an enormous `calls` count, rising with traffic.
- Micrometer Hibernate metrics (`hibernate.statements`, `hibernate.entities.loads`).

**3. Make it measurable: count queries per request**

Use **datasource-proxy** (or p6spy) to count statements, or Hibernate `Statistics`.

### Verify the fix with a test that fails on regression

```java
@SpringBootTest
@Testcontainers
class OrderQueryCountTest {

    @Autowired OrderQueryService service;
    @Autowired EntityManagerFactory emf;

    @Test
    void recentOrdersUsesConstantNumberOfQueries() {
        Statistics stats = emf.unwrap(SessionFactory.class).getStatistics();
        stats.setStatisticsEnabled(true);

        seedOrders(10);
        stats.clear();
        service.recentOrders();
        long tenOrders = stats.getPrepareStatementCount();

        seedOrders(200);
        stats.clear();
        service.recentOrders();
        long manyOrders = stats.getPrepareStatementCount();

        assertThat(manyOrders).isEqualTo(tenOrders);   // no growth with N
        assertThat(manyOrders).isLessThanOrEqualTo(2);
    }
}
```

The key assertion is that **query count doesn't depend on N**. Libraries like Hypersistence Utils (`SQLStatementCountValidator`) or `datasource-proxy` assertions make this shorter.

### Typical fix and the evidence

| Before | After |
|---|---|
| `findTop500ByOrderByCreatedAtDesc()` + lazy `customer` and `lines` | `@EntityGraph(attributePaths = "customer")` on the query + DTO with line count via `size(o.lines)` in a JPQL projection |
| 1,001 statements, p95 1.8 s | 1 statement, p95 60 ms |

Also add `hibernate.default_batch_fetch_size=50` globally as a safety net, so any future N+1 becomes N/50.

## Q40. The same SQL runs quickly in a database client but slowly through Hibernate. What additional work or configuration differences would you investigate?

"Same SQL" is often **not really the same**. And even when it is, Hibernate does much more than run the SQL.

### 1. Is the executed SQL really identical?

| Difference | Why it matters |
|---|---|
| **Bind parameters vs literals** | The client ran `WHERE status = 'PAID'`; the app sends `WHERE status = $1`. The DB may use a **generic plan** for prepared statements (PostgreSQL after 5 executions; SQL Server parameter sniffing; Oracle bind peeking) that's bad for some values |
| **Parameter types** | Java `String` sent as `varchar`/`nvarchar` to a different column type → **implicit conversion → index not used**. Classic: SQL Server driver sends strings as `NVARCHAR` (`sendStringParametersAsUnicode=true`) to a `VARCHAR` column; PostgreSQL with `text` vs `uuid`, timestamps with/without time zone |
| Extra joins/columns | Hibernate selects **all mapped columns**, EAGER associations, discriminator joins (JOINED inheritance), `@SQLRestriction` filters |
| Pagination | `setMaxResults` with a collection fetch → applied **in memory** (Q30); `Page` adds a **count query** that can be slower than the data query |
| Session settings | Different `search_path`, isolation level, `statement_timeout`, collation/NLS settings in the app's connections |

Capture the real SQL and binds (`org.hibernate.SQL`, `org.hibernate.orm.jdbc.bind`, or `auto_explain` / `pg_stat_statements` on the server) and run `EXPLAIN ANALYZE` **with parameters** (`PREPARE ... EXECUTE` in psql) to compare.

### 2. Work around the SQL

| Work | Check |
|---|---|
| **Fetch size** | Oracle driver default fetches **10 rows** per round-trip; PostgreSQL fetches **all** rows into memory unless `fetchSize` is set **and** auto-commit is off. Set `hibernate.jdbc.fetch_size` or `@QueryHints(HINT_FETCH_SIZE)` |
| **Hydration** | Creating entity objects, proxies, collection wrappers, snapshots for each row; much slower than a client printing rows |
| **N+1** | Each row triggers more queries (Q39); the client ran only the first query |
| **Auto-flush before query** | Pending changes are flushed (with dirty checking of every managed entity) before the query runs |
| **Dirty checking at commit** | Thousands of managed entities scanned at flush even if only reading: use `readOnly = true` |
| **Connection acquisition** | Time waiting for a Hikari connection is counted as "query time" in app metrics |
| **Network** | App server far from DB; the client ran on the DB host |
| **Result size** | The client shows the first 200 rows (DBeaver, SQL Developer fetch lazily!), the app reads all 500,000 |
| Converters, `@Formula`, `@PostLoad` callbacks | Extra CPU or queries per row |

### 3. Approach

Measure each phase separately (Q41): DB execution time (server-side stats), time to first row, fetch time, hydration and app processing (profiler / Hibernate statistics `queryExecutionMaxTime`, JFR). Fix the dominant one.

## Q41. A JPA query works well with 100 rows but becomes very slow with one million. How would you separate SQL execution, fetching, hydration, and application-side processing costs?

### The phases

```text
[1 SQL execution in DB] -> [2 fetching rows over the network]
   -> [3 hydration into entities]
   -> [4 persistence-context overhead: snapshots, flush, dirty check]
   -> [5 app processing / JSON]
```

### Measure each phase

| Phase | How to measure |
|---|---|
| **1. SQL execution** | `EXPLAIN (ANALYZE, BUFFERS)` with the real parameters; server stats (`pg_stat_statements` mean time). Compare with total time seen by the app |
| **2. Fetching** | Run the same query with plain JDBC/`JdbcClient` reading all rows without mapping: time-to-first-row vs time-to-last-row. Check fetch size and number of round-trips (driver logging) |
| **3. Hydration** | Same query via JPA as a **DTO projection** vs as **entities**; JFR/async-profiler flame graph showing `org.hibernate...` (`EntityInitializer`, `ResultSetMapping`) |
| **4. Persistence context** | Hibernate statistics: entities loaded, flushes, `flushCount`; heap usage and GC logs (millions of entities + snapshots) |
| **5. App processing** | Profiler or tracing spans around mapping/serialization; JSON writing of a giant list |

A simple experiment table often settles it:

| Variant | 1M rows time |
|---|---|
| `EXPLAIN ANALYZE` on DB | 1.2 s |
| `JdbcClient` stream, no mapping | 2.0 s |
| JPA DTO projection | 3.1 s |
| JPA entities, read-write transaction | 38 s + 4 GB heap |
| JPA entities, `readOnly = true` | 21 s |

Here the database isn't the problem; **entity hydration and the persistence context** are.

### Fixes by phase

| Phase | Fix |
|---|---|
| SQL | Index, better query, avoid sorting 1M rows |
| Fetch | Proper `fetchSize` (e.g. 1,000), stream results, select fewer columns |
| Hydration | **DTO projections** instead of entities for read-only lists |
| Persistence context | `readOnly`, stream with periodic `clear()`, `StatelessSession` for batch |
| App | Don't load 1M rows for a request: **paginate** (keyset), aggregate in SQL, export asynchronously as a file |

```java
// Streaming a large export with bounded memory
@Transactional(readOnly = true)
public void export(Writer out) {
    // @QueryHints fetch size
    try (Stream<OrderRow> rows = orderRepository.streamAllRows()) {
        rows.forEach(r -> csv.write(out, r));
    }
}
```

Usually the real question is: **why does this use case need one million rows in the application at all?**

## Q42. Hibernate generates SQL statements that the developer did not expect. How would you trace them to entity access, dirty checking, flushing, or relationship loading?

### Make SQL visible with context

```yaml
logging:
  level:
    org.hibernate.SQL: debug
    org.hibernate.orm.jdbc.bind: trace
    org.hibernate.event.internal.AbstractFlushingEventListener: debug   # flush summaries
spring:
  jpa:
    properties:
      hibernate.use_sql_comments: true      # JPQL source as a comment
      hibernate.generate_statistics: true
```

- **Stack traces per statement**: datasource-proxy or p6spy with stack trace logging shows **which line of code** caused the SQL. In a debugger, put a breakpoint in the JDBC statement execution (`StatementPreparerImpl` / `JdbcCoordinator`) and inspect the stack.
- Name your transactions/spans so logs group by use case.

### Classify each unexpected statement by its trigger

| Unexpected SQL | Likely cause | How to confirm |
|---|---|---|
| `select ... where id=?` repeated | **Lazy loading** in loops (N+1), `toString()`/`equals()`, Jackson | Stack trace goes through a proxy (`ByteBuddyInterceptor`) or `PersistentBag.read` |
| `UPDATE` though you only read | **Dirty checking** found a change: mutable `Date`/JSON object, a converter that returns a new object, setter normalising a value, `@PostLoad` modifying state | Stack in `DefaultFlushEntityEventListener`; enable `@DynamicUpdate` temporarily to see which columns change |
| `UPDATE` at an odd point (before a query) | **Auto-flush** before a query | Flush log before the select |
| `select` before `insert` | `save()` → **merge** of an entity with an assigned ID (Q21) | Entity has non-null ID when saved |
| `delete` + many `insert`s on a collection | **Bag/List** `@ManyToMany` or `@ElementCollection` rewritten entirely on change | Use `Set` or `@OrderColumn` |
| Extra `update` setting FK after insert | **Unidirectional `@OneToMany`** with `@JoinColumn` | Make it bidirectional |
| `update ... set version` on parent | Collection change increments owner version | `@OptimisticLock(excluded = true)` if unwanted |
| `select` of a to-one when loading a list | **EAGER** `@ManyToOne`/`@OneToOne` (default) | Mapping review |
| Inverse `@OneToOne` select | Inverse one-to-one can't be lazy | `@MapsId` or remove inverse side |
| `select nextval` frequently | Sequence `allocationSize = 1` | Raise to 50 matching `INCREMENT BY` |
| Count query | `Page<T>` return type | Use `Slice`/`Window` if total not needed |

### Prevent

- Code reviews of mappings (LAZY everywhere, `Set` for many-to-many, bidirectional one-to-many).
- Query-count assertions in tests (Q39).
- `open-in-view=false` so stray lazy loads fail fast.

## Q43. A large read or update operation causes unexpected memory growth. How would you investigate persistence-context retention and control memory usage?

### Why memory grows

The persistence context keeps **every** loaded or persisted entity until it is cleared, plus a **snapshot** copy for dirty checking, plus action-queue entries for pending inserts. Processing 2 million rows in one transaction keeps 2 million entities (and snapshots) reachable: heap grows until `OutOfMemoryError`, and each flush scans all of them (slowing down quadratically).

### Investigate

1. **Heap dump** (`jcmd <pid> GC.heap_dump`) during the job; in Eclipse MAT/VisualVM look for a huge `StatefulPersistenceContext` → `entitiesByKey` map and many `EntityEntry`/`Object[]` snapshots.
2. Hibernate statistics: `entityLoadCount`, `entityInsertCount`, flush counts per session.
3. GC logs / JFR: allocation rate and old-gen growth during the job.
4. Check whether the transaction spans the whole job (one `@Transactional` method looping over everything).

### Control it

| Technique | Example |
|---|---|
| **Flush and clear in batches** | Every 1,000 entities: `em.flush(); em.clear();` |
| **JDBC batching** | `hibernate.jdbc.batch_size=50`, `order_inserts=true`, `order_updates=true` (not with `IDENTITY` IDs) |
| **Read-only loading** | `@Transactional(readOnly = true)` or query hint `org.hibernate.readOnly`: no snapshots |
| **Streaming with fetch size** | `Stream<T>` with `HINT_FETCH_SIZE`, detaching each entity after processing |
| **DTO projections** | No managed entities at all |
| **`StatelessSession`** | No persistence context, no dirty checking, no cascades or lazy loading: ideal for bulk ETL |
| **Bulk SQL** | `update ... where` in one statement instead of loading entities (Q26) |
| **Chunked transactions** | Spring Batch chunk-oriented steps, or keyset loops with a transaction per chunk (also releases locks, allows restart) |

```java
@Transactional
public void reprice(BigDecimal factor) {
    int i = 0;
    try (Stream<Product> products = productRepository.streamAllActive()) {
        for (Product p : (Iterable<Product>) products::iterator) {
            p.reprice(factor);
            if (++i % 1_000 == 0) {
                em.flush();      // send this batch of UPDATEs (JDBC batching)
                em.clear();      // drop managed entities and snapshots
            }
        }
    }
}

// StatelessSession for bulk insert (Hibernate 6/7)
try (StatelessSession ss = sessionFactory.openStatelessSession()) {
    Transaction tx = ss.beginTransaction();
    rows.forEach(r -> ss.insert(new AuditEntry(r)));
    tx.commit();
}
```

Caution with `clear()`: entities loaded before it become **detached**; don't keep using them (and unflushed changes are lost if you forget to `flush()` first).

Also watch the **query plan cache**: queries built with string concatenation of literal values (or `IN` lists of varying sizes) create many plans; use parameters and `hibernate.query.in_clause_parameter_padding=true`.

## Q44. How can Open Session in View conceal lazy-loading behavior and database work outside the intended service boundary? What trade-offs would you evaluate?

### What OSIV does

With `spring.jpa.open-in-view=true` (**the Spring Boot default**, which logs a warning at startup), `OpenEntityManagerInViewInterceptor` opens an `EntityManager` at the **start of the web request** and closes it **after the response is rendered**. Service transactions join it; after they commit, the persistence context stays open, so lazy associations can still be loaded in controllers and during JSON serialization.

```text
HTTP request ─┬─ EntityManager opened (OSIV)
              ├─ @Transactional service: queries, commit
              ├─ controller returns entity
              ├─ Jackson serializes -> touches order.lines
              │                      -> SELECT (outside any transaction!)
              │                      -> touches line.product -> SELECT x N
              └─ response written; EntityManager closed
```

### What it conceals

- **Hidden N+1 queries** in the view/serialization layer, invisible when reading the service code.
- **Database work outside the transaction**: lazy loads run in auto-commit mode, each a separate implicit transaction; data may be inconsistent with what the service read.
- **Connection held for the whole request**: once a lazy load (or the service) has acquired a connection, it's kept until the response is written, including slow serialization and slow clients. This reduces pool capacity (File 13, Q41).
- **Blurred architecture**: the service doesn't define what data the use case needs; any template or serializer can trigger queries.
- Problems surface only under load, or when someone turns OSIV off, or in non-web contexts (batch, messaging) where lazy access suddenly fails.

### Trade-offs

| Keep OSIV on | Turn OSIV off |
|---|---|
| Convenient for small apps, server-side templates, prototypes | **Explicit** data loading per use case; predictable SQL |
| No `LazyInitializationException` in web layer | `LazyInitializationException` appears where the service didn't load enough: forces fixing fetch plans |
| Hidden queries and longer connection hold | Connection released at end of service transaction |
| | Requires DTO mapping or fetch joins/entity graphs in services |

### Recommendation for production services

Set `spring.jpa.open-in-view=false`, return **DTOs** from services, load data with fetch joins/entity graphs/projections, and add query-count tests. When turning it off in an existing app, run the full test suite and watch for `LazyInitializationException` in staging to find hidden lazy loads.

## Q45. How would you validate data before persistence while still enforcing correctness when concurrent requests race? Which checks belong in application code, and which require database constraints?

### Two different goals

- **Validation in the application** gives **friendly, early feedback**: format, required fields, business rules with clear messages.
- **Constraints in the database** give **guarantees**: they hold even with concurrent requests, other applications, batch scripts and bugs.

A check-then-act in Java is a **race**:

```java
if (!customerRepository.existsByEmail(email)) {      // T1 and T2 both see "not exists"
    customerRepository.save(new Customer(email));    // both insert -> duplicate
}
```

### Where each check belongs

| Check | Application (Bean Validation / service) | Database |
|---|---|---|
| Required, length, format, range (`@NotBlank`, `@Size`, `@Email`, `@Positive`) | **Yes**: field messages | `NOT NULL`, column length, `CHECK` as backstop |
| Cross-field rules (`end > start`) | Yes (class-level constraint) | `CHECK (end_date > start_date)` |
| **Uniqueness** (email, order number) | Pre-check for a friendly message only | **`UNIQUE` index required** |
| **Referential integrity** | Validate existence for clear errors | **Foreign keys required** |
| **Invariants under concurrency** (stock ≥ 0, balance ≥ 0, one active subscription) | Domain logic | `CHECK`, partial unique index, conditional updates, locks |
| Complex rules across many rows (no overlapping bookings) | Domain logic + locking | Exclusion constraint (PostgreSQL `EXCLUDE USING gist`), serializable isolation, or pessimistic lock on a parent row |
| Workflow/authorization rules (who may approve) | **Yes** | Rarely |
| Lost updates | `@Version` | Version column condition in `UPDATE` |

### Implementation

```java
public record RegisterCustomer(
        @NotBlank @Email @Size(max = 320) String email,
        @NotBlank @Size(max = 200) String fullName) { }

@PostMapping
public ResponseEntity<CustomerDto> register(@Valid @RequestBody RegisterCustomer cmd) {
    return ResponseEntity.status(201).body(service.register(cmd));
}

@Transactional
public CustomerDto register(RegisterCustomer cmd) {
    try {
        Customer c = customerRepository.saveAndFlush(
                new Customer(cmd.email().toLowerCase(), cmd.fullName()));
        return CustomerDto.from(c);
    } catch (DataIntegrityViolationException e) {
        if (isUniqueViolation(e, "ux_customer_email")) {
            throw new EmailAlreadyUsedException(cmd.email());   // -> 409 Conflict
        }
        throw e;
    }
}
```

```sql
CREATE UNIQUE INDEX ux_customer_email ON customer (lower(email));
ALTER TABLE product ADD CONSTRAINT ck_product_stock CHECK (stock >= 0);
```

### Details to mention

- Hibernate runs Bean Validation automatically on `pre-persist`/`pre-update` (`jakarta.persistence.validation.mode=auto`), a second line of defence before SQL.
- `saveAndFlush` (or an explicit flush) makes the constraint violation happen **inside** your try block; otherwise it appears at commit in the proxy, outside your code.
- Identify the constraint by **name** (inspect the SQLState `23505` and constraint name from the root `SQLException`/`ConstraintViolationException`), not by message text.
- After a constraint violation the transaction is usually **rollback-only**; handle it at the boundary or retry in a new transaction.
- **Idempotency keys** for create operations prevent duplicates from client retries (unique constraint again).
- Validate **at the edge** (DTOs) and **in the domain** (entities/value objects enforce invariants in constructors and methods), and let the **database** be the final, race-proof guard.
