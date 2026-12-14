# Java Interview Answers

**Category 8: Design Principles, Design Patterns & Low-Level Design (50 Questions)**

# Questions

This set has **50 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic — principles and pattern fundamentals

**Q1.** What is the difference between a design principle and a design pattern?

**Q2.** What is the Single Responsibility Principle? How do you identify a class’s reasons to change?

**Q3.** What is the Open/Closed Principle? Explain it with a practical example.

**Q4.** What is the Liskov Substitution Principle? What makes an inheritance hierarchy violate it?

**Q5.** What is the Interface Segregation Principle?

**Q6.** What is the Dependency Inversion Principle? How does it relate to dependency injection?

**Q7.** What do DRY and KISS mean? How do they influence everyday design decisions?

**Q8.** What problem does the Singleton pattern solve, and what are its drawbacks?

**Q9.** How do Factory Method and Abstract Factory differ?

**Q10.** When would you use the Builder pattern?

**Q11.** What is the Strategy pattern? Give a practical use case.

**Q12.** What is the Observer pattern, and how does it support event-driven behavior?

**Q13.** What problem does the Adapter pattern solve?

**Q14.** How does the Decorator pattern add behavior without creating many subclasses?

**Q15.** What problem does the Proxy pattern solve?

**Q16.** When would you introduce a Facade over several components?

**Q17.** What is the Command pattern, and when is representing an operation as an object useful?

**Q18.** What is the State pattern, and how does it organize state-dependent behavior?

## Intermediate — choosing patterns and refactoring code

**Q19.** How does Template Method differ from Strategy? What trade-offs arise from inheritance versus composition?

**Q20.** How do Adapter, Decorator, and Proxy differ despite their similar wrapping structures?

**Q21.** A large `UserService` handles registration, payments, email, and reporting. How would you identify responsibilities and refactor it?

**Q22.** A payment system must support UPI, cards, and net banking without repeatedly changing existing payment logic. How would you design it?

**Q23.** A subclass throws `UnsupportedOperationException` for an operation inherited from its parent. What would you investigate and redesign?

**Q24.** An interface declares 15 methods, but each implementation uses only four or five. How would you split it?

**Q25.** A service directly creates `new MySQLRepository()`. How would you apply Dependency Inversion?

**Q26.** How can constructor injection help make dependencies explicit and support Dependency Inversion?

**Q27.** Design notification components supporting email, SMS, WhatsApp, and future delivery channels.

**Q28.** How would you implement a factory without an expanding chain of `if/else` statements?

**Q29.** How can Builder support the construction of immutable objects? What responsibilities should remain in the constructed object?

**Q30.** Compare eager, lazy, and other thread-safe Singleton implementations. What trade-offs would guide your choice?

**Q31.** How does a traditional Java Singleton differ from a Spring singleton-scoped bean?

**Q32.** Should a database `Connection` object be a Singleton? Explain the lifecycle and resource-management implications.

**Q33.** A service depends directly on a third-party SDK. How would you isolate that dependency and accommodate an incompatible legacy interface?

**Q34.** Authentication mechanisms or processing algorithms must be selected at runtime. How would you separate selection from execution?

**Q35.** Business users need to add, remove, and combine discount rules without modifying checkout logic. How would you design this?

**Q36.** An event must notify many interested components or clients. How would you structure registration, notification, and failure handling?

**Q37.** An object is expensive to initialize, but most requests use only part of it. How would you design its creation and access?

**Q38.** Several components share configuration that must refresh without restarting the application. Would you use a Singleton? What alternatives or safeguards would you consider?

**Q39.** An order moves through `CREATED`, `APPROVED`, `REJECTED`, `CANCELLED`, and `COMPLETED`. How would you organize valid transitions and permitted operations?

**Q40.** A payment passes through fraud checks, limit validation, risk scoring, and authorization. Any stage may reject it. How would you structure this processing chain?

## Advanced — integrated design and machine coding

**Q41.** Clients need a simple interface over inventory, payment, shipping, and notification components. Design that interface and explain where orchestration belongs.

**Q42.** Operations such as `CREATE_ORDER`, `CANCEL_ORDER`, and `REFUND_ORDER` must be independently executable. How would you model and dispatch them?

**Q43.** Which design patterns can you identify in Spring? Explain how their actual use differs from merely matching a pattern name.

**Q44.** Can applying SOLID or introducing design patterns make a system unnecessarily complicated? Give an example and justify a simpler design.

**Q45.** Design an Order–Payment–Notification application using the five SOLID principles. Explain responsibilities, interfaces, dependencies, and extension points.

**Q46.** Design a parking lot system that tracks available spaces, allocates a suitable space, and makes released spaces available again.

**Q47.** Design a reservation system supporting availability searches, temporary seat holds, booking confirmation, and prevention of double-booking.

**Q48.** Implement a per-user rate limiter allowing five requests per minute. Define the window semantics, handle concurrent requests, and compare sliding-window and token-bucket approaches.

**Q49.** Build a cricket scoreboard that processes ball-by-ball input, handles runs, extras, wickets, and strike changes, and reports player and team statistics after each over.

**Q50.** Create a low-level design for a library management system. Define the scope, model the main objects and relationships, and specify borrowing, returning, and availability rules.

---

# Part 1: Basic — Principles and Pattern Fundamentals

## Q1. What is the difference between a design principle and a design pattern?

### The idea in one line

- A **design principle** is a **guideline** for writing good code: "each class should have one reason to change".
- A **design pattern** is a **proven solution** to a common problem in a given context: "use Strategy when you need to swap algorithms at runtime".

Principles tell you **what good looks like**. Patterns give you **a known way to get there** in a specific situation.

### Comparison

| | Design principle | Design pattern |
|---|---|---|
| What it is | A rule of thumb, a value | A reusable solution template with a name |
| Level | Abstract, applies everywhere | Concrete, applies to a specific problem |
| Examples | SOLID, DRY, KISS, YAGNI, "composition over inheritance" | Strategy, Factory, Observer, Decorator, Builder |
| Tells you | **Why** and **what** to aim for | **How** to structure classes for one problem |
| Can be "applied wrongly"? | Rarely, but can be over-applied | Often: using a pattern where no problem exists |

### Example: one problem, both ideas

**Problem:** a checkout supports card payments. Now the business wants UPI and wallets.

- **Principle** (Open/Closed): "Adding a payment type should not require editing tested checkout code."
- **Pattern** (Strategy): define `PaymentMethod` with `pay(amount)`, and add `CardPayment`, `UpiPayment`, `WalletPayment` classes. Checkout calls `method.pay(...)` and never changes.

```java
public interface PaymentMethod {
    PaymentResult pay(Money amount);
}

public class CheckoutService {
    public PaymentResult checkout(Cart cart, PaymentMethod method) {
        return method.pay(cart.total());     // new methods plug in without edits here
    }
}
```

The principle explains **why** the design is good; the pattern is **how** we achieved it.

### What a lead adds

- Patterns are a **shared vocabulary**. Saying "this is a Decorator" in a code review explains a design in two words.
- **Principles come first.** Start from the problem and the principle you are protecting; reach for a pattern only when it simplifies the code. "Pattern-first" design leads to needless layers (see Q44).
- Many classic patterns are now **built into the language or frameworks**: lambdas replace small Strategy and Command classes, Spring gives you Singleton, Proxy and Template Method out of the box.

## Q2. What is the Single Responsibility Principle? How do you identify a class's reasons to change?

### The idea in one line

**A class should have one reason to change**, meaning it should serve **one actor** (one group of people who request changes).

"One responsibility" does not mean "one method". It means all the code in the class changes for the same kind of reason.

### How to find a class's reasons to change

Ask these questions:

1. **Who asks for changes to this code?** Finance, marketing, the security team, operations? Each different requester is a separate reason.
2. **Describe the class in one sentence without "and".** "It calculates the invoice total **and** sends the email **and** writes the PDF" shows three responsibilities.
3. **Look at the imports.** A class importing JDBC, an SMTP client and a PDF library is doing too much.
4. **Look at git history.** If unrelated features keep editing the same file, it has several reasons to change.
5. **Look at the tests.** If testing tax logic needs a fake mail server, the responsibilities are tangled.

### Example

**Before:** one class, three reasons to change.

```java
public class InvoiceService {
    public void process(Order order) {
        BigDecimal total = order.items().stream()           // 1. pricing rules (finance)
                .map(i -> i.price().multiply(BigDecimal.valueOf(i.qty())))
                .reduce(BigDecimal.ZERO, BigDecimal::add)
                .multiply(new BigDecimal("1.18"));           // tax hard-coded
        String html = "<h1>Invoice</h1>" + total;            // 2. layout (marketing)
        smtpClient.send(order.email(), html);                // 3. delivery (operations)
    }
}
```

**After:** one class per reason.

```java
public class InvoiceCalculator {  // changes when pricing or tax rules change
    public Invoice calculate(Order order) { /* ... */ }
}

public class InvoiceRenderer {                         // changes when the layout changes
    public String toHtml(Invoice invoice) { /* ... */ }
}

public class InvoiceSender {                           // changes when delivery changes
    public void send(Invoice invoice, String html) { /* ... */ }
}

public class InvoiceService {                          // only coordinates the steps
    public void process(Order order) {
        Invoice invoice = calculator.calculate(order);
        sender.send(invoice, renderer.toHtml(invoice));
    }
}
```

Now a tax change touches one small class with focused tests, and cannot break email delivery.

### Common mistakes

- **Over-splitting:** a class per method (`InvoiceTotalAdder`, `InvoiceTaxMultiplier`). Things that **always change together** belong together. SRP is about cohesion, not size.
- Confusing SRP with "do one thing" for functions. That is a good rule for **methods**; SRP is about **actors and change**.

### Remember this

**Group code by who asks for changes.** Split when two different reasons to change live in one class, not before.

## Q3. What is the Open/Closed Principle? Explain it with a practical example.

### The idea in one line

Software should be **open for extension** but **closed for modification**: you add new behaviour by adding new code, not by editing code that already works.

### Practical example: shipping cost

**Before:** every new courier means editing this method, retesting all couriers, and risking a regression.

```java
public BigDecimal shippingCost(Order order, String courier) {
    switch (courier) {
        case "BLUEDART": return order.weightKg().multiply(new BigDecimal("40"));
        case "DELHIVERY": return order.weightKg().multiply(new BigDecimal("35"));
        // a new courier = another case in this tested method
        default: throw new IllegalArgumentException(courier);
    }
}
```

**After:** each courier is a class. A new courier is a **new class**, and existing code is not touched.

```java
public interface ShippingRate {
    String courier();
    BigDecimal cost(Order order);
}

@Component
class BlueDartRate implements ShippingRate {
    public String courier() { return "BLUEDART"; }
    public BigDecimal cost(Order o) { return o.weightKg().multiply(new BigDecimal("40")); }
}

@Service
class ShippingCalculator {
    private final Map<String, ShippingRate> rates;

    ShippingCalculator(List<ShippingRate> all) {               // Spring injects every rate
        this.rates = all.stream().collect(Collectors.toMap(ShippingRate::courier, r -> r));
    }

    BigDecimal cost(Order order, String courier) {
        ShippingRate rate = rates.get(courier);
        if (rate == null) throw new IllegalArgumentException("Unknown courier " + courier);
        return rate.cost(order);
    }
}
```

Adding `EcomExpressRate` needs **no change** to `ShippingCalculator`.

### Ways to stay "open for extension"

| Technique | Example |
|---|---|
| Interfaces + polymorphism (Strategy) | `ShippingRate`, `PaymentMethod` |
| Decorators | Add caching or logging around a service |
| Events / Observer | New listeners react without changing the publisher |
| Configuration and rules data | Discount rules stored in a table (Q35) |
| Plugins via DI or `ServiceLoader` | Spring collects all beans of a type |

### When not to apply it

OCP has a cost: more types and indirection. If a `switch` has two cases and **has not changed in a year**, leave it. Apply OCP where change is **frequent or expected** ("we add a new payment method every quarter"). A good rule: refactor toward OCP the **second or third** time the same code needs editing for the same kind of change.

**Note on modern Java:** a `switch` over a **sealed interface** is a reasonable alternative. Adding a type causes a **compile error** in every switch that does not handle it, so nothing is forgotten. Use it when the set of types is closed and owned by you.

## Q4. What is the Liskov Substitution Principle? What makes an inheritance hierarchy violate it?

### The idea in one line

**A subclass must be usable anywhere its parent is used, without surprising the caller.** If code works with a `Bird`, it must still work when given any subclass of `Bird`.

### The classic example: Rectangle and Square

Mathematically, a square **is** a rectangle. In code, it can break callers:

```java
class Rectangle {
    protected int width, height;
    void setWidth(int w) { width = w; }
    void setHeight(int h) { height = h; }
    int area() { return width * height; }
}

class Square extends Rectangle {
    @Override void setWidth(int w) { width = w; height = w; }    // keeps it square
    @Override void setHeight(int h) { width = h; height = h; }
}

void resize(Rectangle r) {
    r.setWidth(5);
    r.setHeight(4);
    assert r.area() == 20;      // fails for Square: area is 16
}
```

The caller's reasonable expectation ("setting the height does not change the width") breaks. That is an LSP violation.

### What makes a hierarchy violate LSP

A subclass violates LSP when it:

| Violation | Example |
|---|---|
| **Strengthens preconditions** (accepts less) | Parent accepts any amount; subclass throws for amounts above 10,000 |
| **Weakens postconditions** (promises less) | Parent always returns a non-null list; subclass returns `null` |
| **Breaks invariants** | Square changes width when height is set |
| **Throws new unchecked exceptions** for normal calls | `UnsupportedOperationException` from an inherited method (Q23) |
| **Changes the meaning** of a method | `save()` in a subclass only caches instead of persisting |
| Needs `instanceof` checks in callers | `if (bird instanceof Penguin) ... else bird.fly()` |

### The fix: model behaviour, not real-world categories

```java
interface Shape { int area(); }
record Rectangle(int width, int height) implements Shape {
    public int area() { return width * height; }
}
record Square(int side) implements Shape {
    public int area() { return side * side; }
}
```

Both are shapes; neither pretends to be the other. Making them **immutable** also removes the setter conflict.

### A real-world example from Java itself

`List.of(...)` returns a `List` whose `add()` throws `UnsupportedOperationException`. Strictly, this breaks LSP: code written for "a `List`" can fail. Java documents these methods as **optional operations**, which is a known, deliberate compromise. A lead should recognise it and prefer read-only interfaces in their own APIs.

### Remember this

**"Is-a" in the real world is not enough. A subclass must keep every promise its parent makes.**

## Q5. What is the Interface Segregation Principle?

### The idea in one line

**Clients should not be forced to depend on methods they do not use.** Prefer several small, focused interfaces over one large "do everything" interface.

### Example

**Before:** one fat interface.

```java
interface Worker {
    void work();
    void eat();
    void attendTraining();
}

class Robot implements Worker {
    public void work() { /* ... */ }
    public void eat() { throw new UnsupportedOperationException(); }       // forced
    public void attendTraining() { throw new UnsupportedOperationException(); }
}
```

**After:** small role-based interfaces.

```java
interface Workable { void work(); }
interface Feedable { void eat(); }
interface Trainable { void attendTraining(); }

class Human implements Workable, Feedable, Trainable { /* ... */ }
class Robot implements Workable { /* ... */ }
```

### Why it matters

- **Fewer fake implementations:** no empty methods or `UnsupportedOperationException` (which also breaks LSP).
- **Smaller blast radius:** if `attendTraining()` changes its signature, `Robot` does not need recompiling or retesting.
- **Easier testing:** a test double implements two methods, not twenty.
- **Clearer dependencies:** a method that takes a `Readable` shows it only reads.

### A practical pattern: read and write interfaces

```java
interface OrderReader { Optional<Order> findById(OrderId id); }
interface OrderWriter { void save(Order order); }

class OrderRepository implements OrderReader, OrderWriter { /* ... */ }

class ReportService {
    ReportService(OrderReader orders) { /* can never write by mistake */ }
}
```

### Where you see ISP in Java and Spring

- `java.util.function`: `Supplier`, `Consumer`, `Function`, `Predicate` are tiny single-method interfaces.
- Spring Data: `CrudRepository`, `PagingAndSortingRepository` and `ListCrudRepository` let you choose only what you need. Extending the plain `Repository` and declaring only the needed methods is ISP in action.

### Remember this

**Design interfaces from the client's point of view.** If an implementer has to stub methods it does not need, the interface is too big.

## Q6. What is the Dependency Inversion Principle? How does it relate to dependency injection?

### The idea in one line

- **High-level business code should not depend on low-level details** (databases, HTTP clients, file systems). **Both should depend on abstractions.**
- And the **abstraction belongs to the business side**: the business defines the interface it needs; the infrastructure implements it.

### Before and after

**Before:** the business service is welded to MySQL.

```java
public class OrderService {
    // concrete detail
    private final MySqlOrderRepository repo = new MySqlOrderRepository();
}
```

```text
OrderService  ---->  MySqlOrderRepository  ---->  MySQL
(high level)          (low level)
```

**After:** the arrow is **inverted**. The detail now depends on the business's interface.

```java
public interface OrderRepository {                 // owned by the business/domain layer
    void save(Order order);
    Optional<Order> findById(OrderId id);
}

public class OrderService {
    private final OrderRepository repo;
    public OrderService(OrderRepository repo) { this.repo = repo; }
}

public class JpaOrderRepository implements OrderRepository { /* ... */ }   // infrastructure
```

```text
OrderService  ---->  OrderRepository (interface)  <----  JpaOrderRepository
(domain)              (domain owns it)                    (infrastructure)
```

### DIP vs DI vs IoC

| Term | What it is | Level |
|---|---|---|
| **DIP** (Dependency Inversion Principle) | A **design rule**: depend on abstractions; the dependency arrows point toward the business | Architecture |
| **DI** (Dependency Injection) | A **technique**: objects receive their dependencies (constructor, setter) instead of creating them | Code |
| **IoC** (Inversion of Control) | A broader idea: a framework calls your code and manages object creation | Framework |

**How they connect:** DIP says "depend on `OrderRepository`, not `MySqlOrderRepository`". DI is **how** the concrete object gets into `OrderService` without `OrderService` creating it. Spring's IoC container performs the DI for you.

You can use DI **without** DIP: injecting a concrete `MySqlOrderRepository` class through the constructor is DI, but the business code still depends on a detail.

### Benefits

- Swap implementations (MySQL to PostgreSQL, a real gateway to a fake one) without touching business code.
- Unit tests use an in-memory fake repository: fast and reliable.
- This is the core of **Hexagonal / Clean Architecture** ("ports and adapters"): the domain defines **ports** (interfaces), and infrastructure provides **adapters**.

### Remember this

**Business code owns the interfaces. Details plug into them. DI is the delivery mechanism.**

## Q7. What do DRY and KISS mean? How do they influence everyday design decisions?

### The idea in one line

- **DRY (Don't Repeat Yourself):** every piece of **knowledge** (a business rule, a format, a calculation) should have **one** authoritative place in the code.
- **KISS (Keep It Simple):** choose the simplest design that meets today's needs.

### DRY is about knowledge, not identical-looking code

```java
// Two copies of the same RULE -> violation of DRY
if (customer.age() >= 18 && customer.kycVerified()) { /* allow loan */ }      // LoanService
if (customer.age() >= 18 && customer.kycVerified()) { /* allow card */ }      // CardService

// One home for the rule
public boolean isEligibleAdult() { return age >= 18 && kycVerified; }        // in Customer
```

When the rule changes (age 21 for loans in one country), there is one place to change.

**But:** two pieces of code that **look** the same may represent **different knowledge** that will change for different reasons. For example, a 30-day "return window" and a 30-day "password expiry" are both `30`, but they are unrelated rules. Merging them into one constant couples them wrongly. The saying: **"Duplication is cheaper than the wrong abstraction."**

### KISS in practice

| Situation | Simple choice | Over-complicated choice |
|---|---|---|
| Two payment types, no plans for more | An `if` or a `switch` | Abstract factory + strategy registry + plugin loader |
| 100 requests per day | One service and one database | Microservices + Kafka + CQRS |
| Read a config value | `@ConfigurationProperties` | A custom config framework |

### Related principle: YAGNI

**"You Aren't Gonna Need It":** do not build features or extension points for imagined future needs. Build for today, keep code **easy to change**, and add flexibility when a real need appears.

### How they guide daily decisions

- **Code review:** "This tax rule exists in three services. Let's move it to one place" (DRY). "This adds a factory for one implementation. Can we use the class directly?" (KISS).
- **Rule of three:** duplicate once if you must; on the **third** copy, extract a shared abstraction. By then you understand what really varies.
- **Balance:** DRY pushes toward shared abstractions; KISS and YAGNI push back against premature ones. Good design sits between them.

## Q8. What problem does the Singleton pattern solve, and what are its drawbacks?

### The idea in one line

Singleton ensures a class has **exactly one instance** and provides **one global access point** to it.

### The problem it solves

Some things should exist only once in a process:

- An expensive shared resource: a connection pool, a thread pool, a cache.
- A coordinator: a registry, an ID generator, a metrics registry.
- Configuration loaded once at startup.

### The simplest correct Java Singleton

```java
public enum IdGenerator {
    INSTANCE;

    private final AtomicLong counter = new AtomicLong();

    public long next() { return counter.incrementAndGet(); }
}

long id = IdGenerator.INSTANCE.next();
```

The **enum** version is thread-safe, cannot be duplicated by reflection, and stays single after serialization. Q30 compares the other implementations.

### Drawbacks

| Drawback | Why it hurts |
|---|---|
| **Global state** | Any code can read or change it; bugs become hard to trace |
| **Hidden dependencies** | `OrderService` calling `Config.getInstance()` does not show the dependency in its constructor |
| **Hard to test** | You cannot easily replace it with a fake; state leaks between tests |
| **Concurrency** | Shared mutable state must be thread-safe |
| **Breaks SRP** | The class manages its own lifecycle **and** does its job |
| **"One per JVM" is not "one per system"** | With 5 pods, there are 5 "singletons". Never use it for cluster-wide uniqueness (use a database sequence or a distributed lock) |
| **Class loaders** | In app servers, each class loader can have its own copy |

### The modern answer

In Spring applications, **let the container manage single instances**. A Spring bean is a singleton **by default** (one per application context), but it is injected through the constructor, so dependencies are visible and tests can pass a fake. This keeps the benefit (one instance) without the drawbacks (global access). See Q31.

Use a hand-written Singleton only for truly stateless utilities or when there is no container.

## Q9. How do Factory Method and Abstract Factory differ?

### The idea in one line

- **Factory Method:** one method decides **which class of one product** to create. Subclasses (or a parameter) choose the concrete type.
- **Abstract Factory:** an object that creates a **family of related products** that must be used together.

### Factory Method example

```java
public abstract class NotificationSender {
    // the factory method: subclasses decide which channel to create
    protected abstract Channel createChannel();

    public void send(String to, String message) {
        Channel channel = createChannel();
        channel.deliver(to, message);
    }
}

public class EmailSender extends NotificationSender {
    protected Channel createChannel() { return new SmtpChannel(); }
}

public class SmsSender extends NotificationSender {
    protected Channel createChannel() { return new TwilioSmsChannel(); }
}
```

In everyday Java, "factory method" often means a **static creation method**: `List.of(...)`, `LocalDate.of(2026, 12, 8)`, `Integer.valueOf(42)`, `Executors.newFixedThreadPool(4)`. They have names, can return cached instances or subtypes, and hide the constructor.

### Abstract Factory example

A UI or cloud SDK must create products that **match each other**:

```java
public interface CloudFactory {                 // creates one consistent family
    BlobStore blobStore();
    Queue queue();
    SecretStore secrets();
}

public class AwsFactory implements CloudFactory {
    public BlobStore blobStore() { return new S3BlobStore(); }
    public Queue queue() { return new SqsQueue(); }
    public SecretStore secrets() { return new AwsSecretsManager(); }
}

public class AzureFactory implements CloudFactory {
    public BlobStore blobStore() { return new AzureBlobStore(); }
    public Queue queue() { return new ServiceBusQueue(); }
    public SecretStore secrets() { return new KeyVaultSecrets(); }
}
```

The application picks **one** factory at startup and can never accidentally mix an S3 store with an Azure queue.

### Comparison

| | Factory Method | Abstract Factory |
|---|---|---|
| Creates | One product | A family of related products |
| How it varies | Subclass overrides a method, or a parameter picks the type | You swap the whole factory object |
| Main goal | Hide **which** class is created | Keep products **consistent** with each other |
| Adding a new product type | Easy | Hard: every factory must add a method |
| Adding a new family | — | Easy: add one factory class |
| Java examples | `Calendar.getInstance()`, `List.of()` | `DocumentBuilderFactory`, JDBC `Connection` creating matching `Statement`s |

### In Spring

A `@Bean` method is a factory method. Choosing a whole family of beans by profile or condition (`@Profile("aws")` on a configuration class) is an Abstract Factory chosen by the container.

## Q10. When would you use the Builder pattern?

### The idea in one line

Use a **Builder** when an object has **many fields, several optional ones**, or must be built step by step, and you want readable, valid, usually **immutable** results.

### The problem: the "telescoping constructor"

```java
new Order("O-1", "C-9", items, null, null, true, false, "INR", null);
// What is true? What is false? Which null is which?
```

### The solution

```java
Order order = Order.builder()
        .id("O-1")
        .customerId("C-9")
        .items(items)
        .currency("INR")
        .giftWrap(true)
        .build();
```

Each value is labelled, optional fields can be skipped, and `build()` can validate everything at once.

### When to use it

| Use a Builder when | Do not bother when |
|---|---|
| 4 or more parameters, several optional | 1-3 required fields: a constructor or a record is clearer |
| Several fields of the same type (easy to swap by mistake) | All fields are required and distinct |
| The object must be immutable but built in steps | A simple data carrier: use a `record` |
| Validation needs several fields together (start before end) | — |
| Test data with sensible defaults | — |

### Java and library examples

- `StringBuilder`, `HttpRequest.newBuilder()`, `HttpClient.newBuilder()`, `Stream.builder()`.
- Spring: `ResponseEntity.ok().header(...).body(...)`, `WebClient.builder()`, `UriComponentsBuilder`.
- Lombok's `@Builder` generates one (see Q29 for a hand-written version and its responsibilities).

### Common mistakes

- Builders that allow building an **invalid** object (no validation in `build()`).
- Builders for every small class: needless code. Records with a **compact constructor** cover most simple cases.

## Q11. What is the Strategy pattern? Give a practical use case.

### The idea in one line

**Strategy** defines a family of interchangeable algorithms behind one interface, so the caller can **choose or swap the algorithm at runtime** without `if/else` chains.

### Practical use case: delivery-fee calculation

Different rules apply for standard, express and same-day delivery, and marketing keeps adding new ones.

```java
public interface DeliveryFeeStrategy {
    DeliveryType type();
    Money fee(Order order);
}

@Component
class StandardFee implements DeliveryFeeStrategy {
    public DeliveryType type() { return DeliveryType.STANDARD; }
    public Money fee(Order o) {
        return o.total().isAtLeast(Money.inr(500)) ? Money.ZERO : Money.inr(40);
    }
}

@Component
class ExpressFee implements DeliveryFeeStrategy {
    public DeliveryType type() { return DeliveryType.EXPRESS; }
    public Money fee(Order o) { return Money.inr(99); }
}

@Service
class DeliveryFeeService {
    private final Map<DeliveryType, DeliveryFeeStrategy> strategies;

    DeliveryFeeService(List<DeliveryFeeStrategy> all) {
        this.strategies = all.stream()
                .collect(Collectors.toMap(DeliveryFeeStrategy::type, s -> s));
    }

    Money feeFor(Order order) {
        return strategies.get(order.deliveryType()).fee(order);
    }
}
```

```text
DeliveryFeeService --uses--> DeliveryFeeStrategy (interface)
                                  ^          ^          ^
                            StandardFee  ExpressFee  SameDayFee
```

### Benefits

- Each rule is a small class with its own tests.
- New rules plug in without editing the service (Open/Closed).
- The rule can be chosen from data: customer tier, country, feature flag.

### With lambdas

For small algorithms, a functional interface is enough. `Comparator` is the classic Strategy:

```java
orders.sort(Comparator.comparing(Order::createdAt));            // one strategy
orders.sort(Comparator.comparing(Order::total).reversed());     // another
```

### Other common uses

Payment methods, compression or encryption algorithms, retry policies, pricing rules, routing algorithms, export formats (CSV, PDF, Excel).

## Q12. What is the Observer pattern, and how does it support event-driven behavior?

### The idea in one line

An object (the **subject** or **publisher**) keeps a list of **observers** (subscribers) and **notifies them automatically** when something happens. The publisher does not know what the observers do.

### Example: order placed

Without Observer, `OrderService` calls everyone directly and grows with every new feature:

```java
orderRepository.save(order);
emailService.sendConfirmation(order);
inventoryService.reserve(order);
loyaltyService.addPoints(order);      // every new reaction = edit OrderService
```

With Observer, `OrderService` announces the fact; interested parts react.

```java
public record OrderPlaced(OrderId id, CustomerId customer, Money total) {}

public interface OrderListener {
    void onOrderPlaced(OrderPlaced event);
}

public class OrderService {
    private final List<OrderListener> listeners = new CopyOnWriteArrayList<>();

    public void register(OrderListener l) { listeners.add(l); }

    public void place(Order order) {
        repository.save(order);
        OrderPlaced event = new OrderPlaced(order.id(), order.customer(), order.total());
        for (OrderListener l : listeners) {
            l.onOrderPlaced(event);
        }
    }
}
```

```text
                 OrderPlaced
OrderService  -------------->  EmailListener
 (publisher)         |------>  InventoryListener
                     |------>  LoyaltyListener      new ones register, no edits
```

### How it supports event-driven behaviour

- **Loose coupling:** the publisher depends only on the listener interface.
- **Easy extension:** a new reaction is a new listener.
- **Natural path to async:** listeners can run on other threads, or the event can go to a message broker so other **services** react.

### Same idea at different scales

| Scale | Mechanism |
|---|---|
| Inside one object model | Plain Observer (listener lists), Java `PropertyChangeListener` |
| Inside one Spring app | `ApplicationEventPublisher` + `@EventListener` / `@TransactionalEventListener` |
| Reactive streams | Project Reactor `Flux`, `java.util.concurrent.Flow` |
| Between services | Kafka, RabbitMQ topics (publish/subscribe) |

### Things to watch out for

- **Failure handling:** if one listener throws, do the others still run? (Q36 covers this.)
- **Ordering:** listeners should not depend on running in a particular order.
- **Memory leaks:** listeners that are never unregistered keep objects alive.
- **Hidden flow:** with many listeners, it is harder to see "what happens when an order is placed". Good naming, documentation and tracing help.

## Q13. What problem does the Adapter pattern solve?

### The idea in one line

**Adapter** lets two classes work together when their **interfaces do not match**, by wrapping one of them and translating calls. Think of a travel plug adapter.

### Example: a third-party SMS library

Our code expects:

```java
public interface SmsSender {
    void send(PhoneNumber to, String text);
}
```

The vendor SDK offers something different:

```java
// vendor class we cannot change
public class AcmeSmsClient {
    public AcmeResponse dispatch(String msisdn, String body, int priority) { /* ... */ }
}
```

The adapter translates between them:

```java
public class AcmeSmsAdapter implements SmsSender {
    private final AcmeSmsClient client;

    public AcmeSmsAdapter(AcmeSmsClient client) { this.client = client; }

    @Override
    public void send(PhoneNumber to, String text) {
        AcmeResponse r = client.dispatch(to.e164(), text, 1);     // translate the call
        if (!r.isOk()) {
            throw new SmsDeliveryException("Acme error " + r.code());   // translate errors
        }
    }
}
```

```text
NotificationService --> SmsSender (our interface)
                            ^
                     AcmeSmsAdapter --wraps--> AcmeSmsClient (vendor)
```

### What an adapter typically translates

- Method names and parameter shapes.
- Data types (our `PhoneNumber` to their `String`).
- Errors (their codes to our exceptions).
- Units and formats (paise to rupees, epoch to `Instant`).

### Where you see it

- `Arrays.asList(array)` adapts an array to the `List` interface.
- `InputStreamReader` adapts a byte stream to a character `Reader`.
- Spring MVC `HandlerAdapter` lets the dispatcher call very different handler types the same way.
- **Anti-corruption layer** in Domain-Driven Design: a larger adapter that keeps a legacy system's model out of your domain (Q33).

## Q14. How does the Decorator pattern add behavior without creating many subclasses?

### The idea in one line

A **Decorator** wraps an object that has the **same interface**, adds behaviour before or after delegating, and can be **stacked** with other decorators at runtime.

### The subclass explosion it avoids

Suppose a `Notifier` may need any combination of retry, logging and metrics. With inheritance you need `RetryNotifier`, `LoggingNotifier`, `RetryLoggingNotifier`, `RetryLoggingMetricsNotifier`, and so on: up to 2³ = 8 classes, doubling with each new feature. With decorators, you need **one class per feature** and combine them freely.

### Example

```java
public interface Notifier {
    void send(Message m);
}

public class EmailNotifier implements Notifier {
    public void send(Message m) { /* real email */ }
}

public class RetryingNotifier implements Notifier {
    private final Notifier inner;
    private final int attempts;
    public RetryingNotifier(Notifier inner, int attempts) {
        this.inner = inner;
        this.attempts = attempts;
    }
    public void send(Message m) {
        for (int i = 1; ; i++) {
            try { inner.send(m); return; }
            catch (RuntimeException e) { if (i == attempts) throw e; }
        }
    }
}

public class LoggingNotifier implements Notifier {
    private final Notifier inner;
    public LoggingNotifier(Notifier inner) { this.inner = inner; }
    public void send(Message m) {
        log.info("Sending {}", m.id());
        inner.send(m);
        log.info("Sent {}", m.id());
    }
}

// compose at runtime, in any order
Notifier notifier = new LoggingNotifier(new RetryingNotifier(new EmailNotifier(), 3));
```

```text
call -> LoggingNotifier -> RetryingNotifier -> EmailNotifier
          (log)              (retry loop)        (real work)
```

### Where you see it

- **Java I/O:** `new BufferedReader(new InputStreamReader(new FileInputStream(f)))`.
- `Collections.unmodifiableList(list)` and `Collections.synchronizedMap(map)`.
- Spring: `TransactionAwareDataSourceProxy`, `LazyConnectionDataSourceProxy`; Resilience4j decorators: `Decorators.ofSupplier(...).withRetry(...).withCircuitBreaker(...)`.

### Things to remember

- **Order matters:** logging outside retry logs once per call; logging inside retry logs every attempt.
- Each decorator should add **one** concern (SRP).
- Decorators break `equals`/identity checks and can make stack traces deeper.

## Q15. What problem does the Proxy pattern solve?

### The idea in one line

A **Proxy** stands in front of a real object with the **same interface** and **controls access** to it: when it is created, who may call it, or what happens around each call.

### Kinds of proxy

| Kind | What it controls | Example |
|---|---|---|
| **Virtual proxy** | Creates the expensive object only when first needed | Hibernate lazy-loaded entity, `@Lazy` bean |
| **Protection proxy** | Checks permissions before calling | Spring Security `@PreAuthorize` |
| **Remote proxy** | Hides a network call behind a local interface | Feign clients, gRPC stubs, RMI |
| **Caching proxy** | Returns a stored result instead of calling | Spring `@Cacheable` |
| **Smart proxy** | Adds work around calls | Spring `@Transactional`, `@Async`, metrics |

### Example: a virtual proxy for an expensive report

```java
public interface Report { String render(); }

public class HeavyReport implements Report {
    public HeavyReport() { /* loads 2 GB of data: slow */ }
    public String render() { /* ... */ return "..."; }
}

public class LazyReportProxy implements Report {
    private final Supplier<Report> factory;
    private Report real;                                   // created on first use

    public LazyReportProxy(Supplier<Report> factory) { this.factory = factory; }

    public synchronized String render() {
        if (real == null) real = factory.get();
        return real.render();
    }
}
```

### How Spring uses proxies

When you write `@Transactional` on a method, Spring injects a **proxy** in place of your bean:

```text
controller -> [ proxy: begin transaction -> call real bean -> commit/rollback ] -> real bean
```

That is why **self-invocation** (`this.otherTransactionalMethod()`) skips the proxy and loses the transaction: the call never goes through the proxy. A lead should know this trap.

### Proxy vs Decorator

The structure is the same. The **intent** differs: a decorator **adds features** the client chooses to stack; a proxy **controls access** and is usually invisible to the client. See Q20.

## Q16. When would you introduce a Facade over several components?

### The idea in one line

A **Facade** gives clients **one simple entry point** over a group of components, hiding the order of calls and the details of each one.

### When to introduce one

- Clients repeat the **same multi-step sequence** (call A, then B, then C) in many places.
- A subsystem is **complex or unstable**, and you want to protect clients from changes inside it.
- You expose functionality to **another team or service**, and they should not know the internals.
- You are migrating: the facade keeps the client API stable while the internals are replaced (a "strangler" approach).

### Example

Without a facade, every caller does this:

```java
inventory.reserve(items);
Payment p = payments.charge(card, total);
Shipment s = shipping.schedule(address, items);
notifications.sendConfirmation(customer, s);
```

With a facade:

```java
public class CheckoutFacade {
    private final InventoryService inventory;
    private final PaymentService payments;
    private final ShippingService shipping;
    private final NotificationService notifications;

    public OrderConfirmation checkout(CheckoutRequest req) {
        inventory.reserve(req.items());
        Payment payment = payments.charge(req.card(), req.total());
        Shipment shipment = shipping.schedule(req.address(), req.items());
        notifications.sendConfirmation(req.customer(), shipment);
        return new OrderConfirmation(payment.id(), shipment.trackingId());
    }
}
```

### Facade vs other patterns

| Pattern | Purpose |
|---|---|
| **Facade** | Simplify: one easy interface over **many** components |
| **Adapter** | Translate: make **one** incompatible interface fit |
| **Mediator** | Coordinate peers that talk to each other through it |
| **API Gateway** | A facade at the network edge for many microservices |

### Cautions

- A facade should **simplify**, not become a "god class" holding all business logic.
- Do not **force** all access through it; advanced clients may still use the subsystems directly.
- Failure handling (what if payment succeeds but shipping fails?) needs care. Q41 covers orchestration and compensation.

## Q17. What is the Command pattern, and when is representing an operation as an object useful?

### The idea in one line

**Command** turns a request ("cancel order 42") into an **object** that holds everything needed to perform it. You can then **store, queue, log, retry, undo or send** it like data.

### Example

```java
public interface Command {
    void execute();
    default void undo() { throw new UnsupportedOperationException("not undoable"); }
}

public record AddItemCommand(Cart cart, Item item) implements Command {
    public void execute() { cart.add(item); }
    public void undo() { cart.remove(item); }
}

public class Editor {
    private final Deque<Command> history = new ArrayDeque<>();

    public void run(Command c) {
        c.execute();
        history.push(c);
    }

    public void undoLast() {
        if (!history.isEmpty()) history.pop().undo();
    }
}
```

### When representing an operation as an object is useful

| Need | Why a command object helps |
|---|---|
| **Undo/redo** | Each command knows how to reverse itself |
| **Queueing and scheduling** | Commands wait in a queue and run later or on other threads |
| **Retry** | A failed command can run again, often with an idempotency key |
| **Audit log** | Store each command: who did what, when, with what data |
| **Remote execution** | Serialise the command as a message (Kafka, REST body) |
| **Macros / batching** | Combine several commands into one composite command |
| **Decoupling** | The invoker (button, scheduler, API) does not know the receiver's details |

### Where you see it

- `Runnable` and `Callable` submitted to an `ExecutorService` are commands.
- CQRS: write requests such as `PlaceOrderCommand` are handled by command handlers (Q42).
- Message-driven systems: each message is a command for a consumer.

## Q18. What is the State pattern, and how does it organize state-dependent behavior?

### The idea in one line

With **State**, an object's behaviour changes when its internal state changes, and each state's behaviour lives in its **own class**, instead of `if (status == ...)` checks scattered everywhere.

### The problem

```java
public void ship() {
    if (status == PENDING) throw new IllegalStateException("not paid");
    else if (status == PAID) { status = SHIPPED; }
    else if (status == SHIPPED) throw new IllegalStateException("already shipped");
    else if (status == CANCELLED) throw new IllegalStateException("cancelled");
}
// ... the same chain again in pay(), cancel(), deliver()
```

Every new state means editing every method.

### The State pattern

```java
public interface OrderState {
    default OrderState pay(Order o) { throw invalid("pay"); }
    default OrderState ship(Order o) { throw invalid("ship"); }
    default OrderState cancel(Order o) { throw invalid("cancel"); }
    String name();

    default IllegalStateException invalid(String action) {
        return new IllegalStateException("Cannot " + action + " when " + name());
    }
}

public class Pending implements OrderState {
    public OrderState pay(Order o) { return new Paid(); }
    public OrderState cancel(Order o) { return new Cancelled(); }
    public String name() { return "PENDING"; }
}

public class Paid implements OrderState {
    public OrderState ship(Order o) { return new Shipped(); }
    public OrderState cancel(Order o) { o.refund(); return new Cancelled(); }
    public String name() { return "PAID"; }
}

public class Order {
    private OrderState state = new Pending();
    public void pay() { state = state.pay(this); }
    public void ship() { state = state.ship(this); }
    public void cancel() { state = state.cancel(this); }
}
```

```text
PENDING --pay--> PAID --ship--> SHIPPED --deliver--> DELIVERED
   |               |
   +--cancel--+    +--cancel (refund)--+
              v                        v
          CANCELLED                CANCELLED
```

### How it organises behaviour

- Each state class answers "what can happen **from here**?" in one place.
- Invalid actions fail with a clear message by default.
- Adding a state means adding a class and adjusting only the states that lead to it.

### Simpler alternatives

For small, stable workflows, an **enum with a transition table** is often clearer than a class per state (Q39 shows it). For long-running, persisted workflows with many states, use a state-machine library (Spring State Machine) or a workflow engine (Temporal, Camunda).

# Part 2: Intermediate — Choosing Patterns and Refactoring Code

## Q19. How does Template Method differ from Strategy? What trade-offs arise from inheritance versus composition?

### The idea in one line

- **Template Method** (inheritance): a base class fixes the **steps of an algorithm** and lets subclasses fill in some steps.
- **Strategy** (composition): the whole algorithm (or one step) is a **separate object** passed in, and can be swapped at runtime.

### Template Method example

```java
public abstract class DataImporter {
    // the template: the order of steps is fixed and final
    public final ImportResult importFile(Path file) {
        List<String> lines = read(file);
        List<Record> records = parse(lines);       // varies
        validate(records);                         // varies
        return save(records);
    }

    protected abstract List<Record> parse(List<String> lines);
    protected void validate(List<Record> records) { }        // optional hook
    private List<String> read(Path f) { /* common */ return List.of(); }
    private ImportResult save(List<Record> r) { /* common */ return null; }
}

public class CsvImporter extends DataImporter {
    protected List<Record> parse(List<String> lines) { /* CSV rules */ return List.of(); }
}
```

### Strategy version of the same idea

```java
public class DataImporter {
    private final Parser parser;            // injected strategy
    private final Validator validator;

    public DataImporter(Parser parser, Validator validator) {
        this.parser = parser;
        this.validator = validator;
    }

    public ImportResult importFile(Path file) {
        List<Record> records = parser.parse(read(file));
        validator.validate(records);
        return save(records);
    }
}
```

### Comparison

| | Template Method | Strategy |
|---|---|---|
| Mechanism | Inheritance | Composition |
| What varies | Some **steps** inside a fixed skeleton | The whole algorithm, or chosen steps |
| Chosen at | Compile time (which subclass) | Runtime (which object is passed) |
| Combining variations | Hard: CSV + strict validation + ... = many subclasses | Easy: mix any parser with any validator |
| Testing | Need a subclass to test the base | Test each strategy alone; pass fakes |
| Coupling | Subclass depends on base-class internals | Only on a small interface |

### Inheritance vs composition trade-offs

- **Fragile base class:** a change in the base class can silently break subclasses that rely on its internal call order.
- **Single inheritance:** a class can extend only one base, so you cannot combine two templates.
- **But** inheritance is simpler when the skeleton is truly fixed and there are only a few variants, and it **forces** the order of steps (the `final` template method).

**Guideline: "Prefer composition over inheritance."** Use Template Method for small, stable frameworks; use Strategy when variations multiply or must be chosen at runtime.

**Spring examples:** `JdbcTemplate`, `RestTemplate` and `TransactionTemplate` are named "template" but use **callbacks** (a Strategy-like lambda) for the varying part. That is composition giving Template Method's benefits without subclassing.

## Q20. How do Adapter, Decorator, and Proxy differ despite their similar wrapping structures?

### The idea in one line

All three **wrap** another object. The difference is **intent**:

- **Adapter** changes the **interface** (translates).
- **Decorator** keeps the interface and **adds behaviour**.
- **Proxy** keeps the interface and **controls access**.

### Side by side

```text
Adapter:    Client --(Target interface)--> Adapter --(Adaptee interface)--> Adaptee
            different interfaces on each side

Decorator:  Client --(Component)--> Decorator --(Component)--> ... --> Real component
            same interface, stackable, client chooses the layers

Proxy:      Client --(Subject)--> Proxy --(Subject)--> Real subject
            same interface, usually one layer, often invisible to the client
```

| | Adapter | Decorator | Proxy |
|---|---|---|---|
| Interface | **Different** from the wrapped object | Same | Same |
| Purpose | Make incompatible things work together | Add responsibilities | Control access, creation, location |
| Who composes it | Integration code | The client, often in layers | A framework or factory; the client may not know |
| Stacking | Rarely | Commonly (logging + retry + metrics) | Usually one |
| Creates the real object? | No, receives it | No, receives it | Sometimes (virtual proxy creates it lazily) |
| Java example | `InputStreamReader` | `BufferedInputStream` | Spring `@Transactional` proxy, Hibernate lazy proxy |

### A quick way to tell them apart in an interview

Ask: **"Would the client code compile against the real object without the wrapper?"**

- No: it is an **Adapter** (the interface is different).
- Yes, and the wrapper adds a feature the client asked for: **Decorator**.
- Yes, and the wrapper decides **whether, when or how** the real call happens: **Proxy**.

## Q21. A large `UserService` handles registration, payments, email, and reporting. How would you identify responsibilities and refactor it?

### Step 1: understand before changing

1. **List the public methods** and group them by **who asks for changes** (actors): onboarding/product, finance, marketing/communications, analytics.
2. **Look at the dependencies:** `PasswordEncoder` and `UserRepository` (registration), `PaymentGateway` (payments), `JavaMailSender` (email), `JdbcTemplate` with heavy SQL (reporting).
3. **Read git history:** which methods change together? Those belong together.
4. **Find the callers** of each method, so you know what must keep working.

### Step 2: protect behaviour with tests

Before moving code, add **characterisation tests** around the current behaviour (especially for the payment paths). They tell you if the refactoring changes anything.

### Step 3: target design

```text
Before:                              After:
+------------------------------+     UserRegistrationService  (account creation, validation)
|         UserService          |     BillingService           (payments, invoices)
| register() changePassword()  |     UserNotificationService  (emails, templates)
| chargeCard() refund()        | --> UserReportService        (read-only queries, exports)
| sendWelcomeEmail() ...       |
| monthlyReport() exportCsv()  |     Events: UserRegistered -> welcome email listener
+------------------------------+
```

### Step 4: refactor in small, safe steps

1. **Extract class** for one responsibility at a time, starting with the least risky (reporting is read-only).
2. Keep the old `UserService` methods as **thin delegates** for now, so callers do not break.
3. Move callers to the new services gradually, then delete the delegates.
4. **Replace direct calls with events** where the caller does not need the result: registration publishes `UserRegistered`; the notification service listens and sends the welcome email. Registration no longer depends on email at all.
5. Give each new service **only the dependencies it needs** (ISP, smaller constructors).

```java
@Service
public class UserRegistrationService {
    private final UserRepository users;
    private final PasswordEncoder encoder;
    private final ApplicationEventPublisher events;

    @Transactional
    public UserId register(RegistrationRequest req) {
        User user = User.create(req.email(), encoder.encode(req.password()));
        users.save(user);
        events.publishEvent(new UserRegistered(user.id(), user.email()));
        return user.id();
    }
}

@Component
class WelcomeEmailListener {
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    void on(UserRegistered e) { notifications.sendWelcome(e.email()); }
}
```

### Step 5: think beyond classes

- **Reporting** often belongs on a **read replica** or in a separate reporting module, so heavy queries do not slow down sign-ups.
- **Payments** may belong in a separate bounded context (or service) with its own data, because its change rate, compliance needs and risk are very different.
- Measure success: smaller classes, faster focused tests, fewer merge conflicts, changes touching fewer files.

## Q22. A payment system must support UPI, cards, and net banking without repeatedly changing existing payment logic. How would you design it?

### Requirements to clarify

- Common flow: create a payment, authorise or redirect, receive a callback, confirm, refund.
- Differences: cards need 3-D Secure, UPI uses collect requests or intents and asynchronous callbacks, net banking redirects to the bank.
- Non-functional: **idempotency** (no double charges), audit, timeouts, reconciliation.

### Design: Strategy + registry + common orchestration

```text
PaymentController
      |
PaymentService (orchestrates the common flow: validate, idempotency, persist, audit)
      |
PaymentProcessorRegistry --> PaymentProcessor (interface)
                                 ^          ^              ^
                       CardProcessor  UpiProcessor  NetBankingProcessor
                             |             |                |
                         Card gateway   UPI PSP        Bank gateway   (adapters)
```

```java
public enum PaymentMethodType { CARD, UPI, NET_BANKING }

public interface PaymentProcessor {
    PaymentMethodType type();
    InitiationResult initiate(PaymentRequest request);          // may return a redirect
    PaymentStatus handleCallback(GatewayCallback callback);
    RefundResult refund(Payment payment, Money amount);
}

@Component
class PaymentProcessorRegistry {
    private final Map<PaymentMethodType, PaymentProcessor> processors;

    PaymentProcessorRegistry(List<PaymentProcessor> all) {
        processors = all.stream().collect(Collectors.toUnmodifiableMap(
                PaymentProcessor::type, p -> p));
    }

    PaymentProcessor get(PaymentMethodType type) {
        PaymentProcessor p = processors.get(type);
        if (p == null) throw new UnsupportedPaymentMethodException(type);
        return p;
    }
}

@Service
class PaymentService {
    private final PaymentProcessorRegistry registry;
    private final PaymentRepository payments;

    @Transactional
    public InitiationResult pay(PaymentRequest req) {
        Optional<Payment> existing = payments.findByIdempotencyKey(req.idempotencyKey());
        if (existing.isPresent()) return existing.get().lastResult();   // no double charge

        Payment payment = payments.save(Payment.pending(req));
        InitiationResult result = registry.get(req.method()).initiate(req);
        payment.recordInitiation(result);
        return result;
    }
}
```

### Why this meets the requirement

- **Adding wallets** later = a new `WalletProcessor` class. `PaymentService` does not change (Open/Closed).
- **Common rules live once** in `PaymentService`: idempotency, persistence, audit, state transitions (DRY).
- Each processor wraps its gateway SDK behind our interface (Adapter), so a gateway change stays inside one class.
- **Payment state** (`PENDING → AUTHORISED → CAPTURED / FAILED / REFUNDED`) is managed in one place with valid transitions (Q39).

### Production details a lead should mention

- Callbacks can arrive **twice or out of order**: process them idempotently, keyed by gateway transaction ID.
- **Timeouts:** an unknown result must become "pending", then be resolved by a status query or reconciliation job, never assumed failed.
- Store amounts as integer minor units (or `BigDecimal` with fixed scale), never `double`.
- Per-method **feature flags** let you switch a failing gateway off quickly.

## Q23. A subclass throws `UnsupportedOperationException` for an operation inherited from its parent. What would you investigate and redesign?

### What it tells you

The subclass **cannot keep its parent's promise**, so it violates the **Liskov Substitution Principle**. Code written for the parent can crash when it receives this subclass. Often the parent interface is also too big (**Interface Segregation** problem).

### What to investigate

1. **Who calls the method?** Search for callers of the parent method. Do any receive this subclass? Are there `instanceof` checks around them (a sign callers already work around the problem)?
2. **Is the operation truly impossible, or just not built yet?** "Not yet" is a backlog item; "impossible" is a design problem.
3. **Is the hierarchy based on real behaviour or on naming?** `ReadOnlyAccount extends Account` with `withdraw()` is a naming-based hierarchy.
4. **Is the parent a library type** (for example `List`) that you cannot change? Then you may need composition instead of implementing it.

### Example and redesign

```java
// Problem
abstract class Account {
    abstract void deposit(Money m);
    abstract void withdraw(Money m);
}
class FixedDeposit extends Account {
    void deposit(Money m) { /* ... */ }
    void withdraw(Money m) { throw new UnsupportedOperationException(); }  // breaks callers
}
```

**Redesign options:**

**1. Split the interface by capability (ISP)**

```java
interface Depositable { void deposit(Money m); }
interface Withdrawable { void withdraw(Money m); }

class SavingsAccount implements Depositable, Withdrawable { /* ... */ }
class FixedDeposit implements Depositable { /* no withdraw at all */ }

void payBill(Withdrawable source, Money amount) { source.withdraw(amount); }
// The compiler now refuses to pass a FixedDeposit here.
```

**2. Use composition instead of inheritance:** wrap the parent type and expose only what makes sense.

**3. Model the rule as a state, not a type:** if withdrawal is allowed sometimes (after maturity), keep one type and return a clear business result, such as `WithdrawalResult.rejected("not matured")`. Document it as part of the contract.

### Remember this

A thrown `UnsupportedOperationException` moves an error from **compile time** to **runtime in production**. Good design lets the compiler catch it.

## Q24. An interface declares 15 methods, but each implementation uses only four or five. How would you split it?

### Step 1: find the natural groups

1. List the 15 methods.
2. For each **implementation** and each **client** (caller), mark which methods they actually implement or call.
3. Look for clusters: methods that are always used together form a role.

```text
                      Client A   Client B   Client C   Impl X   Impl Y
findById, findAll        x          x                    x        x
save, delete                        x                    x
exportCsv, exportPdf                           x                  x
audit, history                      x          x         x
```

### Step 2: create role interfaces named after what clients need

```java
interface CustomerQueries {
    Optional<Customer> findById(CustomerId id);
    List<Customer> findAll();
}
interface CustomerCommands { void save(Customer c); void delete(CustomerId id); }
interface CustomerExporter { byte[] exportCsv(); byte[] exportPdf(); }
interface CustomerAudit    { List<AuditEntry> history(CustomerId id); }
```

### Step 3: migrate without breaking everyone at once

Keep the old big interface for now, but make it **extend** all the new ones, so existing code still compiles:

```java
@Deprecated(forRemoval = true)
interface CustomerManager extends CustomerQueries, CustomerCommands,
        CustomerExporter, CustomerAudit { }
```

Then:

1. Change each client to depend on the **smallest** interface it needs.
2. Change implementations to implement only the roles they support; remove stub methods.
3. Delete the old interface when nothing uses it.

### Watch out for

- **Over-splitting** into one-method interfaces that are always used together. Group by real usage.
- Library or public APIs: removal needs a deprecation period and a migration note.

## Q25. A service directly creates `new MySQLRepository()`. How would you apply Dependency Inversion?

### What is wrong

```java
public class OrderService {
    private final MySQLRepository repo = new MySQLRepository();
}
```

- Business code depends on a **database detail**.
- It cannot be unit-tested without MySQL.
- Changing the database means editing business code.
- The dependency is **hidden** inside the class.

### Step-by-step fix

**1. Define an abstraction from the business point of view**, in the domain package:

```java
public interface OrderRepository {
    Optional<Order> findById(OrderId id);
    void save(Order order);
}
```

Name methods after business needs (`findOpenOrdersFor(customer)`), not SQL.

**2. Make the MySQL class implement it**, in the infrastructure package:

```java
@Repository
class MySqlOrderRepository implements OrderRepository { /* JDBC or JPA */ }
```

**3. Inject it through the constructor:**

```java
@Service
public class OrderService {
    private final OrderRepository repo;
    public OrderService(OrderRepository repo) { this.repo = repo; }
}
```

**4. Let Spring wire it** (or wire it by hand in a `main` method or a test).

**5. Test with a fake:**

```java
class InMemoryOrderRepository implements OrderRepository {
    private final Map<OrderId, Order> data = new HashMap<>();
    public Optional<Order> findById(OrderId id) {
        return Optional.ofNullable(data.get(id));
    }
    public void save(Order o) { data.put(o.id(), o); }
}

OrderService service = new OrderService(new InMemoryOrderRepository());
```

### Package structure that enforces the direction

```text
com.shop.order.domain          Order, OrderService, OrderRepository (interface)
com.shop.order.infrastructure  MySqlOrderRepository (implements the interface)
```

The domain package must not import anything from infrastructure. Tools like **ArchUnit** can check this rule in a unit test.

## Q26. How can constructor injection help make dependencies explicit and support Dependency Inversion?

### The idea in one line

With constructor injection, **everything a class needs appears in its constructor**. You cannot create the object without supplying them, and you can supply **any implementation** of each interface.

### Benefits

| Benefit | Why |
|---|---|
| **Explicit dependencies** | The constructor is a complete list of what the class needs |
| **Always valid objects** | No half-built object with a `null` dependency |
| **Immutability** | Fields can be `final`; safe to share between threads |
| **Easy testing** | `new OrderService(fakeRepo, fakeClock)` with no Spring and no reflection |
| **Supports DIP** | Parameters are interfaces, so any implementation can be passed |
| **Design feedback** | A constructor with 8 parameters is a visible warning that the class does too much (SRP) |
| **Fails fast** | Spring reports missing beans and constructor cycles at startup |

### Example

```java
@Service
public class InvoiceService {
    private final InvoiceRepository invoices;
    private final TaxPolicy taxPolicy;
    private final Clock clock;            // inject time too: makes tests deterministic

    public InvoiceService(InvoiceRepository invoices, TaxPolicy taxPolicy, Clock clock) {
        this.invoices = invoices;
        this.taxPolicy = taxPolicy;
        this.clock = clock;
    }
}
```

With a single constructor, Spring needs no `@Autowired` annotation.

### Compared with field injection

```java
@Autowired private InvoiceRepository invoices;  // hidden, mutable, needs reflection to test
```

Field injection hides dependencies, allows `null` in tests, and lets a class quietly grow to 15 dependencies. Use constructor injection by default; setter injection only for truly **optional** dependencies.

## Q27. Design notification components supporting email, SMS, WhatsApp, and future delivery channels.

### Requirements

- Send a notification through one or more channels, based on user preferences and message type.
- Add channels (push, Slack) without changing existing code.
- Handle provider failures: retries, fallback to another channel, no duplicates.
- Templates per channel and language.

### Design

```text
Callers (OrderService, Auth, ...)
        |  NotificationRequest(userId, type=ORDER_SHIPPED, data)
        v
NotificationService
   1. look up user preferences and contact details
   2. pick channels (policy)
   3. render a template per channel
   4. send through the channel, with retry / fallback
   5. record delivery status
        |
        v
NotificationChannel (interface)  <-- Strategy
   ^          ^            ^              ^
 EmailChannel SmsChannel  WhatsAppChannel  (future) PushChannel
   |          |            |
 SES adapter  SMS vendor   WhatsApp Business API     <-- Adapters
```

```java
public enum ChannelType { EMAIL, SMS, WHATSAPP, PUSH }

public interface NotificationChannel {
    ChannelType type();
    boolean canReach(Recipient r);                    // e.g. has a phone number
    DeliveryResult send(Recipient r, RenderedMessage message);
}

@Service
public class NotificationService {
    private final Map<ChannelType, NotificationChannel> channels;
    private final PreferenceService preferences;
    private final TemplateRenderer renderer;
    private final DeliveryLog deliveryLog;

    public NotificationService(List<NotificationChannel> all, PreferenceService preferences,
                               TemplateRenderer renderer, DeliveryLog deliveryLog) {
        this.channels = all.stream()
                .collect(Collectors.toMap(NotificationChannel::type, c -> c));
        this.preferences = preferences;
        this.renderer = renderer;
        this.deliveryLog = deliveryLog;
    }

    public void notify(NotificationRequest req) {
        Recipient r = preferences.recipient(req.userId());
        for (ChannelType type : preferences.channelsFor(req.userId(), req.type())) {
            NotificationChannel ch = channels.get(type);
            if (ch == null || !ch.canReach(r)) continue;
            if (deliveryLog.alreadySent(req.id(), type)) continue;      // idempotency
            RenderedMessage msg = renderer.render(req.type(), type, r.locale(), req.data());
            deliveryLog.record(req.id(), type, ch.send(r, msg));
        }
    }
}
```

### Design decisions to explain

- **Strategy** per channel; **Adapter** per provider; **Observer/events** for triggering ("order shipped" event → notification).
- **Asynchronous by default:** callers publish a request to a queue; the notification service sends in the background. A slow SMS provider must not slow down checkout.
- **Retries with backoff** and a **dead-letter queue** for messages that keep failing.
- **Fallback policy:** if WhatsApp fails, try SMS for critical messages (OTP), but not for marketing.
- **User preferences and legal rules:** opt-outs, quiet hours, regulatory DND lists.
- **Rate limits** per provider; **observability:** per channel success rate and latency.

## Q28. How would you implement a factory without an expanding chain of `if/else` statements?

### The problem

```java
public Exporter create(String format) {
    if (format.equals("CSV")) return new CsvExporter();
    else if (format.equals("PDF")) return new PdfExporter();
    else if (format.equals("XLSX")) return new ExcelExporter();
    // grows forever, edited for every new format
    throw new IllegalArgumentException(format);
}
```

### Option 1: a map registry (Spring collects implementations)

```java
public interface Exporter {
    String format();
    byte[] export(Report report);
}

@Component
public class ExporterFactory {
    private final Map<String, Exporter> byFormat;

    public ExporterFactory(List<Exporter> exporters) {
        this.byFormat = exporters.stream()
                .collect(Collectors.toUnmodifiableMap(
                        e -> e.format().toUpperCase(), e -> e));
    }

    public Exporter get(String format) {
        Exporter e = byFormat.get(format.toUpperCase());
        if (e == null) {
            throw new IllegalArgumentException("Unsupported format " + format
                    + ". Supported: " + byFormat.keySet());
        }
        return e;
    }
}
```

A new format is a new `@Component`. `toUnmodifiableMap` also fails at startup if two exporters claim the same format, which is a useful safety check.

### Option 2: an enum with suppliers (no framework)

```java
public enum ExportFormat {
    CSV(CsvExporter::new),
    PDF(PdfExporter::new),
    XLSX(ExcelExporter::new);

    private final Supplier<Exporter> creator;
    ExportFormat(Supplier<Exporter> creator) { this.creator = creator; }
    public Exporter create() { return creator.get(); }
}

Exporter e = ExportFormat.valueOf("PDF").create();
```

The enum gives a closed, type-safe list and compile-time checking. Adding a format still edits the enum, but only one line.

### Option 3: Spring's named-bean map

Spring can inject `Map<String, Exporter>` keyed by **bean name**: `@Component("csv")`. Convenient, but it ties your keys to bean names, so the explicit `format()` method is usually clearer.

### Option 4: `ServiceLoader` (plugins in separate JARs)

Each JAR declares implementations in `META-INF/services`; `ServiceLoader.load(Exporter.class)` finds them at runtime. Useful for true plugin systems.

### Choosing

| Situation | Choice |
|---|---|
| Spring app, implementations in the codebase | Map registry from `List<Exporter>` |
| Closed set, no framework | Enum with suppliers |
| Third-party plugins | `ServiceLoader` |
| Two stable types | A plain `switch` is fine (KISS) |

## Q29. How can Builder support the construction of immutable objects? What responsibilities should remain in the constructed object?

### How Builder supports immutability

The builder is **mutable** and collects values step by step. `build()` creates the target object in **one call** to a private constructor, and the object's fields are all `final`. The object is never seen half-built.

```java
public final class Shipment {
    private final String id;
    private final Address destination;
    private final List<Parcel> parcels;
    private final Instant pickupAfter;
    private final boolean insured;

    private Shipment(Builder b) {
        this.id = Objects.requireNonNull(b.id, "id");
        this.destination = Objects.requireNonNull(b.destination, "destination");
        this.parcels = List.copyOf(b.parcels);             // defensive, unmodifiable copy
        this.pickupAfter = b.pickupAfter;
        this.insured = b.insured;
        if (parcels.isEmpty()) {
            throw new IllegalArgumentException("A shipment needs at least one parcel");
        }
    }

    public static Builder builder() { return new Builder(); }

    public static final class Builder {
        private String id;
        private Address destination;
        private final List<Parcel> parcels = new ArrayList<>();
        private Instant pickupAfter = Instant.EPOCH;        // sensible default
        private boolean insured;

        public Builder id(String id) { this.id = id; return this; }
        public Builder destination(Address a) { this.destination = a; return this; }
        public Builder addParcel(Parcel p) { parcels.add(p); return this; }
        public Builder pickupAfter(Instant t) { this.pickupAfter = t; return this; }
        public Builder insured(boolean v) { this.insured = v; return this; }
        public Shipment build() { return new Shipment(this); }
    }

    // getters only, and "with" methods that return NEW objects
    public Shipment withInsurance() { return toBuilder().insured(true).build(); }

    public Builder toBuilder() {
        Builder b = new Builder().id(id).destination(destination)
                .pickupAfter(pickupAfter).insured(insured);
        parcels.forEach(b::addParcel);
        return b;
    }
}
```

### Keys to real immutability

- All fields `private final`; the class is `final` (no subclass can add mutable state).
- **Defensive copies** of collections and mutable inputs (`List.copyOf`), and no setters.
- Mutable types like `Date` replaced with `Instant` / `LocalDate`.

### What stays in the object, and what goes in the builder

| Responsibility | Where | Why |
|---|---|---|
| Collecting values, defaults | Builder | Convenience only |
| **Invariants** (required fields, "at least one parcel", start before end) | **The object's constructor** | Every creation path (builder, `toBuilder`, deserialization, tests) must pass through them |
| Business behaviour (`totalWeight()`, `isOverweight()`) | The object | The object owns its data and rules |
| Derived "changes" (`withInsurance()`) | The object, returning a new instance | Keeps immutability |

A common mistake is putting validation only in `build()`. Then another creation path (a static factory, Jackson) can create invalid objects. **Validate where the object is constructed.**

### With records

For simple cases, a record with a **compact constructor** gives immutability and validation in a few lines:

```java
public record DateRange(LocalDate start, LocalDate end) {
    public DateRange {
        if (end.isBefore(start)) throw new IllegalArgumentException("end before start");
    }
}
```

## Q30. Compare eager, lazy, and other thread-safe Singleton implementations. What trade-offs would guide your choice?

### The options

**1. Eager initialisation**

```java
public final class Registry {
    // created when the class loads
    private static final Registry INSTANCE = new Registry();
    private Registry() { }
    public static Registry getInstance() { return INSTANCE; }
}
```

Thread-safe because the JVM initialises classes safely. The instance is created even if never used.

**2. Lazy, synchronized method**

```java
public static synchronized Registry getInstance() {
    if (instance == null) instance = new Registry();
    return instance;
}
```

Correct, but every call takes a lock, even after creation.

**3. Double-checked locking (needs `volatile`)**

```java
private static volatile Registry instance;

public static Registry getInstance() {
    Registry r = instance;                    // one volatile read on the fast path
    if (r == null) {
        synchronized (Registry.class) {
            r = instance;
            if (r == null) {
                instance = r = new Registry();
            }
        }
    }
    return r;
}
```

Without `volatile`, another thread may see a **non-null reference to a half-constructed object**, because the JVM may reorder the write of the reference before the constructor finishes.

**4. Initialisation-on-demand holder (lazy, no locks)**

```java
public final class Registry {
    private Registry() { }
    private static final class Holder {
        static final Registry INSTANCE = new Registry();  // runs on first access to Holder
    }
    public static Registry getInstance() { return Holder.INSTANCE; }
}
```

The nested class is loaded only when `getInstance()` first runs, and class initialisation is thread-safe by JVM rules.

**5. Enum**

```java
public enum Registry {
    INSTANCE;
    public void register(String key) { /* ... */ }
}
```

### Comparison

| Approach | Lazy? | Thread-safe? | Cost per call | Reflection/serialization safe? | Notes |
|---|---|---|---|---|---|
| Eager static field | No | Yes | None | No (needs extra code) | Simplest; fine if creation is cheap |
| `synchronized` method | Yes | Yes | Lock each call | No | Simple but slower under contention |
| Double-checked + `volatile` | Yes | Yes | One volatile read | No | Easy to get wrong |
| **Holder class** | **Yes** | **Yes** | **None** | No | Best lazy option for normal classes |
| **Enum** | No (on class load) | Yes | None | **Yes** | Best overall if you do not need to extend a class |

### What guides the choice

- **Is creation expensive, and might it never be needed?** Use the holder (lazy). Otherwise eager or enum.
- **Serialization or reflection attacks matter?** Enum: the JVM guarantees one instance.
- **Does the singleton need to extend a class?** Enums cannot extend classes, so use the holder.
- **Creation can fail?** With eager or holder initialisation, an exception becomes `ExceptionInInitializerError` and then `NoClassDefFoundError` on every later call. Make construction safe or handle the failure explicitly.
- **In a Spring application:** none of these. Make it a Spring bean (Q31).

## Q31. How does a traditional Java Singleton differ from a Spring singleton-scoped bean?

### The idea in one line

- A **Java Singleton** is "one instance per **class loader**", enforced **by the class itself** with a private constructor and a static accessor.
- A **Spring singleton bean** is "one instance per **bean definition** in a **container**", enforced **by Spring**. The class itself is an ordinary class.

### Comparison

| | Classic Java Singleton | Spring singleton bean |
|---|---|---|
| Who enforces "one" | The class (private constructor) | The `ApplicationContext` |
| Scope | Per class loader | Per bean definition per context |
| Can you create more? | No (by design) | Yes: `new MyService()`, another `@Bean` method, another context, a test |
| Access | `Registry.getInstance()` (global, hidden) | Constructor injection (explicit) |
| Testability | Hard to replace | Easy: pass a fake, or `@MockitoBean` |
| Lifecycle | Created on first use, never destroyed | Created at startup (default), `@PreDestroy` on shutdown |
| Proxies (transactions, AOP) | None | Spring can wrap it in a proxy |
| Thread safety | Your job | **Still your job** |

### Example: two "singletons" of the same class in Spring

```java
@Configuration
class Config {
    @Bean DataSource primaryDb() { return new HikariDataSource(primaryConfig()); }
    @Bean DataSource reportingDb() { return new HikariDataSource(reportingConfig()); }
}
```

Both beans are singleton-scoped, yet there are **two** `HikariDataSource` instances, because singleton scope is about the **bean name**, not the class.

### The important shared point

Spring beans are shared across all request threads, exactly like a classic singleton. **Do not keep request-specific data in fields** of a singleton bean:

```java
@Service
class PriceService {
    private Customer currentCustomer;             // BUG: shared by every request thread
}
```

Keep beans **stateless** (only `final` dependencies), or use thread-safe structures for intended shared state.

## Q32. Should a database `Connection` object be a Singleton? Explain the lifecycle and resource-management implications.

### Short answer

**No.** A single shared `Connection` is a classic mistake. The **pool** (`DataSource`) should be a single shared object; **connections** are borrowed briefly and returned.

### Why a singleton connection is wrong

| Problem | What happens |
|---|---|
| **Not built for concurrent use** | JDBC connections carry state: the current transaction, auto-commit mode, isolation level, open result sets. Two threads sharing one connection mix their transactions: thread A's rollback undoes thread B's work. |
| **No parallelism** | Even if synchronised, every request waits for the one connection: the app is effectively single-threaded at the database. |
| **Connections die** | The database restarts, a firewall drops idle connections, a failover happens. A singleton holds a dead connection forever. |
| **No timeouts or limits** | No way to cap usage, detect leaks, or validate health. |

### The correct lifecycle

```text
Application start:  create ONE DataSource (HikariCP pool) -> opens N connections
Each unit of work:  borrow a connection -> run SQL / transaction -> close() = return to pool
Pool background:    validates and replaces dead connections, closes idle ones,
                    enforces the maximum size
Application stop:   close the DataSource -> closes all physical connections
```

```java
try (Connection c = dataSource.getConnection();               // borrow
     PreparedStatement ps = c.prepareStatement("SELECT ...")) {
    // use it
}  // close() returns it to the pool
```

In Spring, you rarely touch `Connection` at all: `@Transactional` with `JdbcTemplate` or JPA borrows a connection for the transaction, binds it to the **current thread**, and returns it when the transaction ends.

### Resource-management points a lead should cover

- **Pool size** is a capacity decision: roughly the number of concurrent queries the database can serve well, not "as many as threads". Total connections = pool size × number of app instances, which must fit under the database's `max_connections`.
- **Leaks:** a connection borrowed and never closed shrinks the pool until requests time out. Use try-with-resources; enable HikariCP `leakDetectionThreshold` in lower environments.
- **Timeouts:** `connectionTimeout` (how long to wait for a free connection), statement and transaction timeouts.
- **Long transactions** hold connections; keep remote calls (HTTP, Kafka) **outside** database transactions.
- **Virtual threads** do not create more database capacity: thousands of virtual threads still share the same small pool, so the pool or a semaphore remains the limit.

## Q33. A service depends directly on a third-party SDK. How would you isolate that dependency and accommodate an incompatible legacy interface?

### Why isolate it

- SDK versions change, vendors get replaced, and SDK types leak into business code (their exceptions, their enums).
- Tests should not call the real vendor.
- The vendor's model may not match your domain.

### Step 1: define your own port (interface) in business terms

```java
public interface AddressVerifier {
    VerificationResult verify(Address address);
}

public record VerificationResult(boolean valid, Optional<Address> suggestion) {}
```

Your domain uses only these types. No SDK class appears in the domain.

### Step 2: write an adapter around the SDK

```java
@Component
class VendorXAddressVerifier implements AddressVerifier {
    private final VendorXClient client;                      // the SDK

    VendorXAddressVerifier(VendorXClient client) { this.client = client; }

    @Override
    public VerificationResult verify(Address a) {
        try {
            VxResponse r = client.validate(new VxAddress(a.line1(), a.city(), a.pin()));
            return new VerificationResult(r.getStatus() == VxStatus.OK, toSuggestion(r));
        } catch (VxTimeoutException e) {
            throw new AddressServiceUnavailable(e);          // translate to OUR exception
        }
    }
}
```

### Step 3: accommodate an incompatible legacy interface

Suppose a legacy module exposes:

```java
// legacy: uses a string format, returns error codes, cannot be changed
public class LegacyAddressChecker {
    public int check(String pipeDelimitedAddress) { /* 0 = ok, 7 = unknown pin */ }
}
```

Write a second adapter for the **same port**:

```java
@Component
@Profile("legacy")
class LegacyAddressVerifierAdapter implements AddressVerifier {
    private final LegacyAddressChecker legacy;

    public VerificationResult verify(Address a) {
        String raw = String.join("|", a.line1(), a.city(), a.pin());
        int code = legacy.check(raw);
        return new VerificationResult(code == 0, Optional.empty());
    }
}
```

```text
Domain (OrderService) --> AddressVerifier (port)
                               ^                       ^
              VendorXAddressVerifier       LegacyAddressVerifierAdapter
                     |                                |
               VendorX SDK                     LegacyAddressChecker
```

### Step 4: harden the integration

- **Resilience:** timeouts, retries and a circuit breaker **inside** the adapter (Resilience4j), with a fallback such as "accept the address and verify later".
- **Contract tests** for the adapter against the vendor's sandbox; unit tests of the domain with a fake `AddressVerifier`.
- **Anti-corruption layer:** when the legacy model is large (whole customer records), put a translation layer in front of it so its naming and rules do not spread into new code.
- **Migration:** both adapters behind one port lets you switch with a flag, or run both and compare results ("shadow mode") before switching.

## Q34. Authentication mechanisms or processing algorithms must be selected at runtime. How would you separate selection from execution?

### The idea in one line

Split the work into two roles: a **selector** decides **which** strategy applies, and the **strategies** know **how** to do the work. Neither knows the other's details.

### Design

```java
public interface Authenticator {
    boolean supports(AuthRequest request);       // can I handle this request?
    AuthResult authenticate(AuthRequest request);
}

@Component @Order(1)
class JwtAuthenticator implements Authenticator {
    public boolean supports(AuthRequest r) {
        String h = r.header("Authorization");
        return h != null && h.startsWith("Bearer ");
    }
    public AuthResult authenticate(AuthRequest r) { /* verify the token */ return null; }
}

@Component @Order(2)
class ApiKeyAuthenticator implements Authenticator {
    public boolean supports(AuthRequest r) { return r.header("X-API-Key") != null; }
    public AuthResult authenticate(AuthRequest r) { /* look up the key */ return null; }
}

@Component
class AuthenticationManager {                    // the selector
    private final List<Authenticator> authenticators;     // injected in @Order order

    AuthenticationManager(List<Authenticator> authenticators) {
        this.authenticators = authenticators;
    }

    AuthResult authenticate(AuthRequest request) {
        return authenticators.stream()
                .filter(a -> a.supports(request))
                .findFirst()
                .orElseThrow(() -> new UnsupportedAuthException("No authenticator"))
                .authenticate(request);
    }
}
```

This is exactly how **Spring Security** works: `ProviderManager` loops over `AuthenticationProvider`s and calls the first one whose `supports(...)` returns true.

### Selection strategies

| Selection style | Use when |
|---|---|
| `supports()` on each strategy (chain style) | The request itself shows which one applies |
| Map lookup by key (`Map<Type, Strategy>`) | The caller names the type (payment method, file format) |
| Rules or configuration | Business chooses per tenant or country (from a database or feature flag) |
| Scoring | Several strategies could apply; pick the best (cheapest route) |

### Benefits

- Adding OAuth2 or mTLS is a new class; the manager does not change.
- Selection rules are tested separately from execution.
- Execution strategies stay small and focused.

## Q35. Business users need to add, remove, and combine discount rules without modifying checkout logic. How would you design this?

### Requirements to clarify

- Rule types: percentage off, flat amount, buy X get Y, category discount, coupon codes, first-order discount.
- **Combination policy:** can discounts stack? Is there a maximum total discount? Which applies first?
- Who edits rules: business users through an admin screen, with **start and end dates**.
- Audit: which rules applied to each order, and why.

### Design: rules as data + rule types as code (Strategy + Composite)

```text
Admin UI --> discount_rules table (type, parameters JSON, priority, stackable,
                                   valid_from, valid_to, active)
                    |
              RuleLoader (cached, refreshed on change)
                    |
Checkout --> DiscountEngine.apply(cart)
                    |
     +--------------+---------------+-------------------+
     | PercentOff   | FlatOff       | BuyXGetY          |   DiscountRule implementations
     +--------------+---------------+-------------------+   (one class per rule TYPE)
```

**Key idea:** developers write a class per **rule type** (rarely). Business users create **rule instances** (often) by choosing a type and filling in parameters: "10% off electronics, 1-7 Dec, max ₹500".

```java
public interface DiscountRule {
    String id();
    int priority();
    boolean stackable();
    boolean appliesTo(Cart cart, Instant now);
    Money discount(Cart cart);                        // never negative
}

public record PercentOffCategory(String id, int priority, boolean stackable,
                                 String category, int percent, Money cap,
                                 Instant from, Instant to) implements DiscountRule {
    public boolean appliesTo(Cart c, Instant now) {
        return !now.isBefore(from) && now.isBefore(to) && c.hasCategory(category);
    }
    public Money discount(Cart c) {
        return c.subtotal(category).percent(percent).min(cap);
    }
}

@Service
public class DiscountEngine {
    private final RuleRepository rules;
    private final Clock clock;

    public DiscountResult apply(Cart cart) {
        Instant now = clock.instant();
        List<DiscountRule> eligible = rules.activeRules().stream()
                .filter(r -> r.appliesTo(cart, now))
                .sorted(Comparator.comparingInt(DiscountRule::priority))
                .toList();

        List<AppliedDiscount> applied = new ArrayList<>();
        Money total = Money.ZERO;
        for (DiscountRule r : eligible) {
            if (!r.stackable() && !applied.isEmpty()) continue;    // combination policy
            Money d = r.discount(cart);
            applied.add(new AppliedDiscount(r.id(), d));
            total = total.plus(d);
            if (!r.stackable()) break;
        }
        return new DiscountResult(total.min(cart.subtotal()), applied);  // never below zero
    }
}
```

Checkout only calls `discountEngine.apply(cart)` and never changes when rules change.

### Combining rules

- **Composite rules:** an `AllOf(rule1, rule2)` or `BestOf(rules...)` rule that is itself a `DiscountRule`.
- **Policy object:** "best single discount" vs "stack all stackable" as a pluggable `CombinationPolicy` strategy.

### Production concerns

- **Validation in the admin UI:** a percent between 0 and 100, a cap required for percentage rules, dates in order.
- **Preview / simulation:** test a new rule on sample carts before activation.
- **Versioning and audit:** store which rule versions applied to each order, for customer support and finance.
- **Performance:** cache active rules; reload on change events.
- **When rules get very complex**, consider a rules engine (Drools, Easy Rules) or an expression language (SpEL with a safe, restricted context). Do not expose arbitrary code execution to business users.

## Q36. An event must notify many interested components or clients. How would you structure registration, notification, and failure handling?

### Registration

- **Explicit interface** for listeners: `void on(OrderPlaced event)`.
- Register at startup through DI (Spring collects all `@EventListener` methods) or at runtime with `subscribe(listener)` returning a **subscription handle** for `unsubscribe()`. Unremoved listeners are a classic memory leak.
- Store listeners in a thread-safe list: `CopyOnWriteArrayList` suits "many reads, few changes".

### Notification: synchronous or asynchronous?

| | Synchronous | Asynchronous |
|---|---|---|
| Caller waits? | Yes | No |
| Listener failure affects caller? | Yes, unless caught | No |
| Shares the caller's transaction? | Can | No |
| Order of listeners | Predictable | Not guaranteed |
| Use for | Validation, things that must happen together | Emails, analytics, cache refresh, webhooks |

### Failure handling: one listener must not break the others

```java
public class EventBus<E> {
    private final List<Consumer<E>> listeners = new CopyOnWriteArrayList<>();
    private final Executor executor;
    private final DeadLetterStore<E> deadLetters;

    public Runnable subscribe(Consumer<E> listener) {
        listeners.add(listener);
        return () -> listeners.remove(listener);             // unsubscribe handle
    }

    public void publish(E event) {
        for (Consumer<E> l : listeners) {
            executor.execute(() -> deliver(l, event));       // isolate each listener
        }
    }

    private void deliver(Consumer<E> l, E event) {
        for (int attempt = 1; attempt <= 3; attempt++) {
            try {
                l.accept(event);
                return;
            } catch (RuntimeException e) {
                log.warn("Listener {} failed (attempt {})", l, attempt, e);
                sleepBackoff(attempt);
            }
        }
        deadLetters.save(l, event);                          // keep it for replay
    }
}
```

### Rules for reliability

- **Isolate** listeners: catch per listener, so one failure does not stop the loop.
- **Retry** with backoff for temporary failures; **dead-letter** after the limit, with alerting and a replay tool.
- **Idempotent listeners:** retries mean a listener may see an event twice. Track processed event IDs.
- **Do not lose events on crash:** in-memory buses lose queued events if the process dies. For important events, use the **transactional outbox** (save the event in the same database transaction, then publish it to Kafka) and a durable broker.
- **Remote clients (webhooks, WebSockets):** each client gets its own queue or delivery attempt, with timeouts, so one slow client does not delay others.
- **Observability:** metrics per listener (success, failures, latency) and the event ID in logs for tracing.

## Q37. An object is expensive to initialize, but most requests use only part of it. How would you design its creation and access?

### First, measure and split

1. **Profile** what is expensive: loading data, opening connections, parsing a large file?
2. Ask whether it is really **one** object. If requests use only part of it, it probably holds several responsibilities. **Split it** so each part can be created independently (SRP).

### Design options

| Technique | How | Good for |
|---|---|---|
| **Lazy initialisation per part** | Create each part on first use | Parts used rarely |
| **Virtual proxy** | A stand-in with the same interface creates the real object on first call | Hiding laziness from callers |
| **Memoised supplier** | `Supplier<T>` that computes once | Simple lazy values |
| **Cache with eviction** | Load parts on demand, evict unused ones | Large data; memory limits |
| **Warm-up at startup** | Create eagerly before taking traffic (readiness probe) | Parts every request needs; predictable latency |
| **Background preloading** | Start loading at startup, serve when ready | Large reference data |

### Example: lazy parts with thread-safe memoisation

```java
public class ProductCatalog {
    private final Lazy<Map<String, Product>> products = Lazy.of(this::loadProducts);
    private final Lazy<SearchIndex> searchIndex = Lazy.of(this::buildIndex);   // expensive

    public Product byId(String id) { return products.get().get(id); }     // index not built
    public List<Product> search(String q) { return searchIndex.get().query(q); }
}

public final class Lazy<T> implements Supplier<T> {
    private final Supplier<T> loader;
    private volatile T value;

    private Lazy(Supplier<T> loader) { this.loader = loader; }
    public static <T> Lazy<T> of(Supplier<T> loader) { return new Lazy<>(loader); }

    @Override
    public T get() {
        T v = value;
        if (v == null) {
            synchronized (this) {
                v = value;
                if (v == null) value = v = loader.get();      // created exactly once
            }
        }
        return v;
    }
}
```

### Trade-offs

- **Lazy moves the cost to the first user's request.** That request is slow (and may time out). For latency-sensitive services, warm up before the readiness probe reports "ready".
- Failures during lazy loading happen at **runtime**, not at startup. Decide whether to retry, or fail fast at startup.
- **Thread safety:** two threads must not build the object twice. Use the holder idiom, double-checked locking with `volatile`, or `ConcurrentHashMap.computeIfAbsent`.
- In Spring: `@Lazy` on a bean or injection point gives a virtual proxy; Caffeine's `LoadingCache` handles per-key lazy loading with eviction and refresh.

## Q38. Several components share configuration that must refresh without restarting the application. Would you use a Singleton? What alternatives or safeguards would you consider?

### Short answer

Not a hand-written global Singleton. Use a **container-managed configuration holder** that exposes an **immutable snapshot** and swaps it **atomically** when configuration changes.

### Why a classic Singleton is risky here

- Global access hides which components depend on which settings.
- Mutable fields updated field by field can expose a **half-updated** config: a new URL with an old timeout.
- Tests share global state.

### Safe design: immutable snapshot + atomic swap

```java
public record PricingConfig(BigDecimal taxRate, Duration quoteTtl, int maxItems) {
    public PricingConfig {
        if (taxRate.signum() < 0) throw new IllegalArgumentException("negative tax rate");
        if (maxItems <= 0) throw new IllegalArgumentException("maxItems must be positive");
    }
}

@Component
public class PricingConfigHolder {
    private final AtomicReference<PricingConfig> current;
    private final List<Consumer<PricingConfig>> listeners = new CopyOnWriteArrayList<>();

    public PricingConfigHolder(PricingConfig initial) {
        this.current = new AtomicReference<>(initial);
    }

    public PricingConfig get() { return current.get(); }  // read ONE snapshot per request

    public void update(PricingConfig next) {  // called by the refresh source
        PricingConfig old = current.getAndSet(next);          // validated by the record
        listeners.forEach(l -> l.accept(next));
        log.info("Pricing config changed from {} to {}", old, next);
    }

    public void onChange(Consumer<PricingConfig> listener) { listeners.add(listener); }
}
```

**Usage rule:** read the snapshot **once** at the start of an operation and use it throughout, so one request never mixes old and new values.

```java
PricingConfig cfg = holder.get();
Money tax = subtotal.times(cfg.taxRate());
```

### Where refreshes come from

| Source | Mechanism |
|---|---|
| Spring Cloud Config / Consul | `@RefreshScope` beans, or `EnvironmentChangeEvent` listeners |
| Kubernetes ConfigMap | Mounted file watched for changes, or a reload endpoint |
| Feature-flag service | SDK pushes changes (LaunchDarkly, Unleash, Flagsmith) |
| Database table | Periodic poll with a version number |

### Safeguards

- **Validate before swapping;** keep the old config if the new one is invalid, and alert.
- **Know what cannot refresh:** thread-pool sizes, connection-pool sizes and server ports usually need recreation or a restart. Document which settings are "hot".
- **Audit and roll back:** log who changed what and when; keep the previous version for quick rollback.
- **Consistency across instances:** all pods will not switch at the same moment. Design so that a few seconds of mixed versions are harmless.
- **`@RefreshScope` caution:** it recreates beans lazily on the next call, which can cause latency spikes and surprises with stateful beans. An explicit holder is often easier to reason about.

## Q39. An order moves through `CREATED`, `APPROVED`, `REJECTED`, `CANCELLED`, and `COMPLETED`. How would you organize valid transitions and permitted operations?

### Step 1: draw the state machine

```text
              approve               complete
 CREATED --------------> APPROVED --------------> COMPLETED
  |   |                     |
  |   |  cancel             |  cancel
  |   +---------------------+---------> CANCELLED
  |
  |  reject
  v
 REJECTED

Final states: REJECTED, CANCELLED, COMPLETED (no way out)
```

| From \ Action | approve | reject | cancel | complete |
|---|---|---|---|---|
| CREATED | APPROVED | REJECTED | CANCELLED | — |
| APPROVED | — | — | CANCELLED | COMPLETED |
| REJECTED | — | — | — | — |
| CANCELLED | — | — | — | — |
| COMPLETED | — | — | — | — |

### Step 2: put the rules in one place (enum + transition table)

```java
public enum OrderStatus {
    CREATED, APPROVED, REJECTED, CANCELLED, COMPLETED;

    private static final Map<OrderStatus, Set<OrderStatus>> ALLOWED = Map.of(
            CREATED, EnumSet.of(APPROVED, REJECTED, CANCELLED),
            APPROVED, EnumSet.of(CANCELLED, COMPLETED),
            REJECTED, EnumSet.noneOf(OrderStatus.class),
            CANCELLED, EnumSet.noneOf(OrderStatus.class),
            COMPLETED, EnumSet.noneOf(OrderStatus.class));

    public boolean canMoveTo(OrderStatus next) { return ALLOWED.get(this).contains(next); }
    public boolean isFinal() { return ALLOWED.get(this).isEmpty(); }
}
```

### Step 3: the entity guards every change

```java
@Entity
public class Order {
    @Enumerated(EnumType.STRING) private OrderStatus status = OrderStatus.CREATED;
    @Version private long version;                    // optimistic locking

    public void approve(UserId by) {
        moveTo(OrderStatus.APPROVED);
        this.approvedBy = by;
    }

    public void cancel(String reason) {
        moveTo(OrderStatus.CANCELLED);
        this.cancelReason = Objects.requireNonNull(reason);
    }

    private void moveTo(OrderStatus next) {
        if (!status.canMoveTo(next)) {
            throw new InvalidTransitionException(id, status, next);
        }
        this.status = next;
    }
}
```

Nobody can call `setStatus(...)` from outside: the only way to change state is through business methods.

### Production concerns

- **Concurrency:** two admins approve and cancel at the same moment. `@Version` (optimistic locking) makes the second update fail instead of silently overwriting.
- **Audit history:** store each transition in an `order_status_history` table (from, to, who, when, reason), or publish an event per transition.
- **Side effects:** emit `OrderApproved`, `OrderCancelled` events after commit; listeners handle refunds or notifications.
- **API:** expose actions (`POST /orders/42/approve`), not a "set status" endpoint. Return `409 Conflict` for an invalid transition.
- When states carry **very different behaviour**, use the State pattern (Q18). For long-running, multi-step workflows with timers, use a workflow engine.

## Q40. A payment passes through fraud checks, limit validation, risk scoring, and authorization. Any stage may reject it. How would you structure this processing chain?

### Pattern: Chain of Responsibility (a pipeline of steps)

Each step looks at the payment and either **passes it on** or **stops** with a reason. Steps do not know about each other.

```text
Payment --> [FraudCheck] --> [LimitCheck] --> [RiskScore] --> [Authorize] --> Approved
                |                 |               |               |
             Rejected          Rejected        Rejected/Review   Declined
```

### Design

```java
public sealed interface StepResult {
    record Continue(PaymentContext ctx) implements StepResult {}
    record Reject(String step, String reason) implements StepResult {}
    record Review(String step, String reason) implements StepResult {}   // manual check
}

public interface PaymentStep {
    String name();
    StepResult apply(PaymentContext ctx);
}

@Component @Order(10)
class FraudCheckStep implements PaymentStep {
    public String name() { return "fraud"; }
    public StepResult apply(PaymentContext ctx) {
        return fraudService.isBlacklisted(ctx.card())
                ? new StepResult.Reject(name(), "card blacklisted")
                : new StepResult.Continue(ctx);
    }
}

@Component @Order(20)
class LimitCheckStep implements PaymentStep { /* daily and per-transaction limits */ }

@Component @Order(30)
class RiskScoringStep implements PaymentStep {
    public StepResult apply(PaymentContext ctx) {
        int score = riskModel.score(ctx);
        if (score > 90) return new StepResult.Reject(name(), "risk " + score);
        if (score > 70) return new StepResult.Review(name(), "risk " + score);
        return new StepResult.Continue(ctx.withRiskScore(score));     // enrich the context
    }
}

@Component @Order(40)
class AuthorizationStep implements PaymentStep { /* calls the gateway */ }

@Service
class PaymentPipeline {
    private final List<PaymentStep> steps;          // Spring injects them in @Order order

    PaymentPipeline(List<PaymentStep> steps) { this.steps = steps; }

    public StepResult process(PaymentContext ctx) {
        for (PaymentStep step : steps) {
            StepResult r = step.apply(ctx);
            audit(step.name(), ctx, r);                     // record every decision
            if (!(r instanceof StepResult.Continue next)) {
                return r;                                   // stop at the first rejection
            }
            ctx = next.ctx();
        }
        return new StepResult.Continue(ctx);
    }
}
```

### Design decisions to explain

- **Order matters and costs money:** cheap, fast checks first (limits, blacklists); the expensive external authorisation **last**, so rejected payments never reach the bank.
- **Context object** carries data between steps (risk score, customer profile) without steps calling each other.
- **Explicit results** (`Continue` / `Reject` / `Review`) instead of exceptions for business rejections: rejections are normal outcomes, not errors.
- **Audit every step:** regulators and support teams need to know why a payment was rejected.
- **Timeouts and fallbacks per step:** if the risk service is down, decide by policy (fail closed for large amounts, fail open with a limit for small ones).
- **Configurable chains:** different steps per merchant, country or amount, built from configuration.

Servlet filters, Spring Security's filter chain and Spring MVC interceptors use the same pattern.

# Part 3: Advanced — Integrated Design and Machine Coding

## Q41. Clients need a simple interface over inventory, payment, shipping, and notification components. Design that interface and explain where orchestration belongs.

### Step 1: the client-facing interface (Facade)

Clients should express **intent**, not call four services in the right order.

```java
public interface OrderPlacement {
    PlacementResult placeOrder(PlaceOrderCommand command);
}

public record PlaceOrderCommand(String idempotencyKey, CustomerId customer,
                                List<LineItem> items, PaymentDetails payment,
                                Address shippingAddress) {}

public sealed interface PlacementResult {
    record Placed(OrderId orderId, String trackingId) implements PlacementResult {}
    record Rejected(String reason) implements PlacementResult {}
    record Pending(OrderId orderId) implements PlacementResult {}    // finishes later
}
```

### Step 2: where orchestration belongs

Orchestration (the **order of steps** and **what to do when a step fails**) belongs in **one application-service layer**, the facade's implementation. Not in:

- **the controller** (it should only map HTTP to commands),
- **the domain entities** (they should not call payment gateways),
- **the individual services** (inventory should not know about shipping).

```text
Controller / Kafka consumer
        |  PlaceOrderCommand
        v
OrderPlacementService   <-- orchestration lives here (application layer)
   |        |          |            |
Inventory  Payment   Shipping   Notification     <-- each does one job and
                                                   knows nothing of the others
```

### Step 3: the orchestrator, with compensation

In a single database, one transaction can cover everything. Here, payment and shipping are **external**, so there is no single transaction. We use a **saga**: each step has a **compensating action** that undoes it if a later step fails.

| Step | Action | Compensation if a later step fails |
|---|---|---|
| 1 | Reserve inventory | Release the reservation |
| 2 | Charge payment | Refund |
| 3 | Create shipment | Cancel the shipment |
| 4 | Send notification | None (best effort, async) |

```java
@Service
public class OrderPlacementService implements OrderPlacement {
    private final InventoryService inventory;
    private final PaymentService payments;
    private final ShippingService shipping;
    private final ApplicationEventPublisher events;
    private final OrderRepository orders;

    @Override
    public PlacementResult placeOrder(PlaceOrderCommand cmd) {
        Optional<Order> existing = orders.findByIdempotencyKey(cmd.idempotencyKey());
        if (existing.isPresent()) return existing.get().toResult();        // safe retry

        Order order = orders.save(Order.create(cmd));
        Reservation reservation = null;
        PaymentId paymentId = null;
        try {
            reservation = inventory.reserve(order.id(), cmd.items());
            paymentId = payments.charge(order.id(), cmd.payment(), order.total());
            String trackingId = shipping.createShipment(order.id(), cmd.shippingAddress());
            order.markPlaced(paymentId, trackingId);
            orders.save(order);
            events.publishEvent(new OrderPlaced(order.id()));     // notification is async
            return new PlacementResult.Placed(order.id(), trackingId);
        } catch (OutOfStockException e) {
            order.markRejected("out of stock");
            orders.save(order);
            return new PlacementResult.Rejected("Some items are out of stock");
        } catch (RuntimeException e) {
            compensate(order, reservation, paymentId);
            return new PlacementResult.Rejected("Order could not be completed");
        }
    }

    private void compensate(Order order, Reservation reservation, PaymentId paymentId) {
        if (paymentId != null) payments.refund(paymentId);           // reverse order
        if (reservation != null) inventory.release(reservation);
        order.markFailed();
        orders.save(order);
    }
}
```

### Step 4: what a lead adds

- **Idempotency key** on the command: client retries after a timeout must not charge twice.
- **Compensations can fail too.** Record the saga's state in the database (`PAYMENT_CHARGED`, `REFUND_PENDING`) and retry compensations from a background job. Never lose track of money.
- **Timeouts with unknown outcome:** if the payment call times out, the charge may or may not have happened. Mark it "unknown", then query the gateway or reconcile; do not blindly refund or re-charge.
- **Orchestration vs choreography:**

| | Orchestration (this design) | Choreography (events only) |
|---|---|---|
| Flow visible in | One class / one workflow | Spread across many event listeners |
| Coupling | Orchestrator knows every step | Services only know events |
| Good for | Business-critical flows with compensation | Simple reactions, many independent consumers |
| Tools | Plain code + saga table, Temporal, Camunda | Kafka events, outbox |

For a money-moving flow, orchestration is usually easier to understand, monitor and fix.

## Q42. Operations such as `CREATE_ORDER`, `CANCEL_ORDER`, and `REFUND_ORDER` must be independently executable. How would you model and dispatch them?

### Model: each operation is a Command with its own handler

```java
public sealed interface OrderCommand permits CreateOrder, CancelOrder, RefundOrder {
    String commandId();                    // for idempotency and tracing
}

public record CreateOrder(String commandId, CustomerId customer, List<LineItem> items)
        implements OrderCommand {}
public record CancelOrder(String commandId, OrderId orderId, String reason)
        implements OrderCommand {}
public record RefundOrder(String commandId, OrderId orderId, Money amount)
        implements OrderCommand {}

public interface CommandHandler<C extends OrderCommand> {
    Class<C> commandType();
    CommandResult handle(C command);
}

@Component
class CancelOrderHandler implements CommandHandler<CancelOrder> {
    public Class<CancelOrder> commandType() { return CancelOrder.class; }

    @Transactional
    public CommandResult handle(CancelOrder cmd) {
        Order order = orders.findById(cmd.orderId()).orElseThrow();
        order.cancel(cmd.reason());          // the entity enforces valid transitions (Q39)
        return CommandResult.ok(order.id());
    }
}
```

### Dispatch: a registry keyed by command type

```java
@Component
public class CommandDispatcher {
    private final Map<Class<?>, CommandHandler<?>> handlers;
    private final ProcessedCommands processed;

    public CommandDispatcher(List<CommandHandler<?>> all, ProcessedCommands processed) {
        this.handlers = all.stream()
                .collect(Collectors.toUnmodifiableMap(CommandHandler::commandType, h -> h));
        this.processed = processed;
    }

    @SuppressWarnings("unchecked")
    public <C extends OrderCommand> CommandResult dispatch(C command) {
        Optional<CommandResult> earlier = processed.find(command.commandId());
        if (earlier.isPresent()) return earlier.get();                     // idempotent

        CommandHandler<C> handler = (CommandHandler<C>) handlers.get(command.getClass());
        if (handler == null) {
            throw new IllegalArgumentException("No handler for " + command);
        }
        CommandResult result = handler.handle(command);
        processed.save(command.commandId(), result);
        return result;
    }
}
```

```text
REST / Kafka / CLI / scheduler
        |  OrderCommand
        v
CommandDispatcher --(idempotency check)--> handler registry
        |
        +--> CreateOrderHandler
        +--> CancelOrderHandler
        +--> RefundOrderHandler
```

### Why this structure works

- **Independent:** each handler can be built, tested, deployed behind a flag, and run on its own.
- **Same entry for every channel:** a REST endpoint, a Kafka consumer and an admin tool all create the same command objects.
- **Cross-cutting concerns in one place:** idempotency, logging, metrics, authorisation, and validation can wrap the dispatcher (decorators or AOP), instead of being copied into every handler.
- **Async-ready:** commands are plain data, so they can be queued (Kafka) and retried.
- **Alternative with pattern matching:** for a closed set, a `switch (command) { case CancelOrder c -> ... }` over the sealed interface is short and compiler-checked. The registry wins when handlers are many or added by different teams.

## Q43. Which design patterns can you identify in Spring? Explain how their actual use differs from merely matching a pattern name.

### Patterns inside Spring

| Pattern | Where in Spring | What it actually does |
|---|---|---|
| **Singleton** (container-scoped) | Default bean scope | One instance per bean definition per context, not per class loader. Shared across threads, so it must be stateless. |
| **Factory** | `BeanFactory`, `@Bean` methods, `FactoryBean` | Creates and wires objects; `FactoryBean<T>` lets complex creation logic produce a bean |
| **Proxy** | AOP: `@Transactional`, `@Async`, `@Cacheable`, `@PreAuthorize` | JDK or CGLIB proxies intercept calls. Self-invocation skips them. |
| **Template Method** (via callbacks) | `JdbcTemplate`, `RestTemplate`, `TransactionTemplate` | Fixed workflow (get connection, handle errors, release); you supply a callback |
| **Strategy** | `PlatformTransactionManager`, `ResourceLoader`, `PasswordEncoder`, `HttpMessageConverter` | Swappable algorithms behind interfaces chosen by configuration |
| **Observer** | `ApplicationEventPublisher`, `@EventListener` | In-process publish/subscribe |
| **Front Controller** | `DispatcherServlet` | One entry point routes all HTTP requests |
| **Adapter** | `HandlerAdapter` | Lets the dispatcher call different handler types uniformly |
| **Chain of Responsibility** | Security `FilterChain`, `HandlerInterceptor` | Each filter can pass on or stop a request |
| **Decorator** | `BeanPostProcessor` wrapping beans, `TransactionAwareDataSourceProxy` | Adds behaviour around existing objects |
| **Builder** | `UriComponentsBuilder`, `WebClient.builder()`, `MockMvc` request builders | Fluent construction |
| **Dependency Injection / IoC** | The container itself | Creates objects and gives them their dependencies |

### "Matching a name" vs understanding the actual use

Naming the pattern is not enough in a lead-level interview. Show you know **how it behaves** and **where it bites**:

- **"Spring beans are Singletons."** True by name, but: they are **per container**, they are **not** protected against `new`, and two `@Bean` methods of the same type make two instances. More importantly, they are **shared across request threads**, so mutable fields are race conditions.
- **"`@Transactional` uses Proxy."** The real knowledge: only **public calls through the proxy** are intercepted. `this.method()` inside the same class, `private` methods and `final` methods are not. Checked exceptions do **not** roll back by default. The proxy commits only when the outermost transactional method returns.
- **"`JdbcTemplate` is Template Method."** Not by subclassing: it uses **callbacks** (`RowMapper`, lambdas), which is composition. It also translates `SQLException` into Spring's `DataAccessException` hierarchy, which is a separate, valuable design decision.
- **"Events are Observer."** By default, `@EventListener` runs **synchronously, in the publisher's thread and transaction**. A failing listener can roll back the publisher. `@TransactionalEventListener(AFTER_COMMIT)` and `@Async` change that behaviour.
- **"`DispatcherServlet` is a Front Controller."** And it is itself built from **many** patterns: strategy interfaces (`HandlerMapping`, `ViewResolver`), adapters and chains. Real frameworks combine patterns.

### Remember this

Patterns are a vocabulary. The interview signal is knowing the **behaviour, limits and failure modes** of each use, not reciting names.

## Q44. Can applying SOLID or introducing design patterns make a system unnecessarily complicated? Give an example and justify a simpler design.

### Yes

Principles and patterns solve **specific problems**. Applied where those problems do not exist, they add indirection, more files and more concepts, while delivering nothing. This is called **over-engineering** or **speculative generality**.

### Example: an over-engineered greeting service

A team needs to send one fixed welcome email after sign-up.

**Over-engineered version**

```text
WelcomeEmailService
  -> MessageStrategyFactory (Abstract Factory)
       -> MessageStrategy (interface) -> WelcomeMessageStrategy (only implementation)
  -> TemplateEngineAdapter (Adapter over a library used nowhere else)
  -> NotificationChannelRegistry (Map with one channel: EMAIL)
  -> MessageBuilderDirector + MessageBuilder (Builder for a 3-field object)
  -> EmailSenderDecorator chain (one decorator, which only calls the next one)
11 types, 3 config classes, all for one email.
```

Problems:

- **Reading cost:** a new developer jumps through 8 files to see what is sent.
- **Change cost:** a new field passes through 4 layers.
- **No flexibility used:** there is still one strategy, one channel, one template.
- **Debugging:** stack traces are deep and filled with plumbing.

**Simpler version**

```java
@Component
class WelcomeEmailListener {
    private final JavaMailSender mail;
    private final TemplateEngine templates;

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    void onRegistered(UserRegistered e) {
        String body = templates.process("welcome", new Context(Locale.ENGLISH,
                Map.of("name", e.name())));
        MimeMessage msg = mail.createMimeMessage();
        // set to, subject, body ...
        mail.send(msg);
    }
}
```

### Justification

- It still follows the principles that **matter here**: one responsibility, the dependencies are injected (testable), and it is decoupled from registration through an event.
- **YAGNI:** we do not have SMS or multiple templates yet. When the **second channel** really arrives, introduce a `NotificationChannel` interface then. The refactoring is small, and by then we know what actually varies.
- **KISS:** fewer moving parts, fewer bugs.

### Other common over-engineering signs

| Sign | Simpler choice |
|---|---|
| An interface with one implementation and no test double need | Use the class; extract an interface later if needed |
| A factory that always returns the same class | `new` or DI |
| Layers that only pass calls through (`Service -> Manager -> Helper -> Repository`) | Remove the empty layers |
| Microservices for a small team and a small domain | A modular monolith |
| Generic frameworks built "for reuse" before a second user exists | Build for the first user; extract on the third |

### How a lead decides

- **Cost of change now vs later:** if adding the abstraction later is cheap (internal code, good tests), wait. If it is expensive (a public API, a database schema, a contract with other teams), design for extension earlier.
- **Evidence of variation:** two real implementations, or a roadmap item with a date, justify an abstraction. "Someday" does not.
- **Team context:** a design the whole team understands beats a "perfect" one only its author understands.

## How the design exercises (Q45-Q50) are answered

Each design exercise follows the **5-step framework**, the same order you should use in the interview:

| Step | What you do | Time in a 45-60 min round |
|---|---|---|
| 1. **Clarify requirements** | Functional (what it does) and non-functional (how well), plus what is out of scope | ~5 min |
| 2. **Estimate scale** | Rough numbers that change the design: users, requests per second, data size | ~3-5 min |
| 3. **High-level design** | Main components and the core objects (class diagram) | ~10 min |
| 4. **Deep dive** | The hard parts: key algorithms, concurrency, code for the core classes | ~20 min |
| 5. **Trade-offs and bottlenecks** | What can break, what you would change at larger scale | ~5-10 min |

In a **low-level design (machine coding)** round, Step 4 is the longest: the interviewer expects clean, runnable classes. Say the steps out loud at the start; it shows you have a plan.

## Q45. Design an Order–Payment–Notification application using the five SOLID principles. Explain responsibilities, interfaces, dependencies, and extension points.

### The idea in one line

Place an order, take payment through a pluggable payment method, and notify the customer through pluggable channels, with each class having one job and every dependency pointing at an interface.

### Step 1: Clarify requirements

**Functional**

- A customer places an order with items and a payment method (card, UPI, wallet).
- The system calculates the total, takes payment, and confirms the order.
- The customer is notified (email, SMS) when the order is confirmed or fails.
- Orders can be cancelled before shipping (with a refund).

**Non-functional**

- New payment methods and channels must be added without editing existing classes.
- A notification failure must never fail or roll back a paid order.
- A retried request must never charge twice (idempotency).
- Everything should be unit-testable without real gateways.

**Out of scope (say it):** inventory, shipping, the UI.

### Step 2: Estimate scale

- Say 100,000 orders per day → 100,000 ÷ 100,000 s ≈ **1-2 orders per second** on average, ~10/s at sale peaks.
- One order record ≈ 2 KB → 200 MB per day, ~70 GB per year.

**What this tells us:** a single service with one relational database handles this easily. The design challenge is **correctness and extensibility**, not scale. Notifications should still be asynchronous so a slow SMS provider never slows checkout.

### Step 3: High-level design

```text
OrderController
     |  PlaceOrderRequest
     v
OrderService  (application layer: coordinates, no business rules of its own)
  |-- PricingService        -> computes the total
  |-- PaymentService        -> picks a PaymentMethod and charges
  |      |-- PaymentMethod (interface) <- CardPayment, UpiPayment, WalletPayment
  |-- OrderRepository (interface)      <- JpaOrderRepository
  |-- DomainEventPublisher (interface) -> OrderConfirmed / OrderFailed events
                                               |
                          NotificationListener (async)
                               |-- NotificationChannel (interface) <- Email, Sms, Push
```

**Core objects**

```text
Order (entity)       id, customerId, items, total, status, paymentRef
OrderItem (value)    productId, quantity, unitPrice
Money (value)        amount (minor units), currency
Payment (entity)     id, orderId, amount, method, status, idempotencyKey
OrderStatus (enum)   CREATED, PAID, CONFIRMED, FAILED, CANCELLED
```

### Step 4: Deep dive — SOLID applied, with code

**S — Single Responsibility: one reason to change per class**

| Class | Its single job | Changes when |
|---|---|---|
| `Order` | Holds order data and enforces its state rules | Order rules change |
| `PricingService` | Calculates totals, tax, discounts | Pricing rules change |
| `PaymentService` | Chooses a method and records the payment | Payment flow changes |
| `CardPayment` etc. | Talks to one gateway | That gateway changes |
| `NotificationListener` | Decides who to notify and how | Notification rules change |
| `OrderService` | Orders the steps | The checkout flow changes |

**O — Open/Closed: extension points**

```java
public interface PaymentMethod {
    PaymentType type();
    PaymentResult charge(Money amount, PaymentDetails details, String idempotencyKey);
    RefundResult refund(String paymentRef, Money amount);
}

public interface NotificationChannel {
    ChannelType type();
    void send(Customer customer, Notification notification);
}
```

Adding **wallets** = one new `WalletPayment` class. Adding **WhatsApp** = one new `WhatsAppChannel` class. No existing class is edited.

**L — Liskov Substitution: every implementation keeps the contract**

The `PaymentMethod` contract, written down:

- `charge` returns a result for business declines (it does **not** throw for "insufficient funds").
- It throws `PaymentUnavailableException` only for technical failures.
- The same `idempotencyKey` never charges twice.

Every implementation must honour this, so `PaymentService` never needs `instanceof` checks. A method that cannot refund (some wallets) must not throw `UnsupportedOperationException`; instead, return `RefundResult.manualRequired()`, which is part of the contract.

**I — Interface Segregation: small interfaces**

Notification channels do not implement payment methods; repositories split reading from writing where clients differ:

```java
public interface OrderReader { Optional<Order> findById(OrderId id); }
public interface OrderRepository extends OrderReader { Order save(Order order); }
```

A reporting component depends only on `OrderReader`.

**D — Dependency Inversion: business code owns the interfaces**

```java
@Service
public class OrderService {
    private final PricingService pricing;
    private final PaymentService payments;
    private final OrderRepository orders;            // interface owned by the domain
    private final DomainEventPublisher events;  // interface, not Kafka or Spring directly

    public OrderService(PricingService pricing, PaymentService payments,
                        OrderRepository orders, DomainEventPublisher events) {
        this.pricing = pricing;
        this.payments = payments;
        this.orders = orders;
        this.events = events;
    }

    public OrderResult placeOrder(PlaceOrderRequest req) {
        Optional<Order> existing = orders.findByIdempotencyKey(req.idempotencyKey());
        if (existing.isPresent()) return OrderResult.from(existing.get());

        Order order = Order.create(req.customerId(), req.items(), req.idempotencyKey());
        order.priceAt(pricing.total(order));
        orders.save(order);

        PaymentResult result = payments.pay(order, req.paymentType(), req.paymentDetails());
        if (result.successful()) {
            order.confirm(result.paymentRef());
            orders.save(order);
            events.publish(new OrderConfirmed(order.id(), order.customerId(),
                    order.total()));
        } else {
            order.fail(result.declineReason());
            orders.save(order);
            events.publish(new OrderFailed(order.id(), order.customerId(),
                    result.declineReason()));
        }
        return OrderResult.from(order);
    }
}
```

**Payment selection (Strategy + registry):**

```java
@Service
public class PaymentService {
    private final Map<PaymentType, PaymentMethod> methods;
    private final PaymentRepository paymentRecords;

    public PaymentService(List<PaymentMethod> all, PaymentRepository paymentRecords) {
        this.methods = all.stream()
                .collect(Collectors.toUnmodifiableMap(PaymentMethod::type, m -> m));
        this.paymentRecords = paymentRecords;
    }

    public PaymentResult pay(Order order, PaymentType type, PaymentDetails details) {
        PaymentMethod method = Optional.ofNullable(methods.get(type))
                .orElseThrow(() -> new UnsupportedPaymentTypeException(type));
        PaymentResult result =
                method.charge(order.total(), details, order.idempotencyKey());
        paymentRecords.save(Payment.from(order, type, result));
        return result;
    }
}
```

**Notifications (Observer, asynchronous, isolated):**

```java
@Component
class OrderNotificationListener {
    private final List<NotificationChannel> channels;
    private final CustomerDirectory customers;

    @Async
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void on(OrderConfirmed e) {
        Customer c = customers.find(e.customerId());
        for (NotificationChannel ch : channels) {
            if (!c.prefers(ch.type())) continue;
            try {
                ch.send(c, Notification.orderConfirmed(e.orderId(), e.total()));
            } catch (RuntimeException ex) {
                log.warn("Channel {} failed for order {}", ch.type(), e.orderId(), ex);
                // retry queue / dead letter; never affects the order
            }
        }
    }
}
```

`AFTER_COMMIT` means customers are never told about an order that later rolled back.

**Extension points summary**

| To add | Do this | Edits to existing classes |
|---|---|---|
| A payment method | New `PaymentMethod` bean | None |
| A notification channel | New `NotificationChannel` bean | None |
| A pricing rule | New rule in `PricingService`'s rule list (Strategy) | None |
| A reaction to orders (loyalty points) | New event listener | None |
| A different database | New `OrderRepository` implementation | None |

### Step 5: Trade-offs and bottlenecks

- **Payment call inside the request:** the customer waits for the gateway (1-3 s). Acceptable for checkout; for slow methods (UPI collect), return `PENDING` and confirm through a callback.
- **Unknown payment outcome on timeout:** mark the order `PAYMENT_PENDING` and reconcile by querying the gateway; never mark it failed and let the customer pay again blindly.
- **In-process events are lost if the app crashes** between commit and notification. For guaranteed delivery, write events to an **outbox table** in the same transaction and publish them from there.
- **Too many abstractions?** If there will only ever be cards, `PaymentMethod` still earns its place because it makes testing easy with a fake gateway. A `PricingRule` chain may be premature until a second rule exists (Q44).

### Before/after: how an answer sounds

**Before**

> "I'll make an OrderService that calls Stripe and sends an email."

**After**

> "OrderService only coordinates. Payment methods sit behind a PaymentMethod interface, chosen from a registry, so UPI or wallets are new classes. Notifications listen to an OrderConfirmed event after commit, run asynchronously, and can never roll back a paid order. Every dependency is an interface the domain owns, so tests use fakes."

### Remember this

**One job per class, interfaces at every boundary, new features as new classes, and side effects through events after commit.**

### Quick self-check

The business wants to give loyalty points for every confirmed order. Which classes change?

*(Answer: None of the existing ones. Add a `LoyaltyPointsListener` for `OrderConfirmed`. That is Open/Closed through the Observer pattern.)*

## Q46. Design a parking lot system that tracks available spaces, allocates a suitable space, and makes released spaces available again.

### The idea in one line

Vehicles enter, get the **nearest suitable free spot** in O(log n) or better, receive a ticket, and on exit pay and **free the spot**, with no two cars ever given the same spot.

### Step 1: Clarify requirements

**Functional**

- Multiple floors; each floor has spots of types: **MOTORCYCLE, COMPACT, LARGE, EV** (with charger), **ACCESSIBLE**.
- Vehicle types: motorcycle, car, van/truck, EV car.
- On entry: find a suitable free spot, issue a **ticket** (spot, entry time).
- On exit: calculate the **fee**, take payment, free the spot.
- Show **available counts** per floor and type on display boards.

**Questions to ask**

- Can a car use a LARGE spot when COMPACT spots are full? (Here: yes, "fit up".)
- Is the nearest spot to the entrance preferred? (Here: lowest floor first, then lowest spot number.)
- Multiple entry and exit gates at the same time? (Yes: **concurrency** matters.)
- Pricing: hourly, with different rates per vehicle type; first 15 minutes free?

**Non-functional**

- No double allocation, even with 10 gates operating at once.
- Entry decision in under ~100 ms.
- Data survives a restart (open tickets must not be lost).

### Step 2: Estimate scale

- A large mall: 5 floors × 400 spots = **2,000 spots**.
- Peak: ~1,000 entries per hour ≈ **0.3 per second**.
- Open tickets at most 2,000; ticket history ~5,000 per day.

**What this tells us:** tiny numbers. Everything fits in memory on one server; a single database is plenty. The real challenges are **correct allocation under concurrent gates**, clean extensible **types and pricing**, and **recovery** after a restart.

### Step 3: High-level design

```text
Entry gate ---\                                   /--- Exit gate
Entry gate ----> ParkingLotService ---------------<---- Exit gate
                   |        |          |
          SpotAllocator  TicketService  FeeCalculator (Strategy per vehicle/plan)
                   |        |
            SpotInventory   TicketRepository (DB)
           (per floor, per type: ordered free sets)
                   |
           DisplayBoard listeners (Observer: counts changed)
```

**Class diagram (core)**

```text
ParkingLot 1 --- * Floor 1 --- * ParkingSpot
ParkingSpot: id, floor, number, type(SpotType), occupiedBy(Ticket?)
Vehicle: plate, type(VehicleType)
Ticket: id, plate, vehicleType, spotId, entryTime, exitTime, fee, status
SpotType: MOTORCYCLE, COMPACT, LARGE, EV, ACCESSIBLE
VehicleType -> allowed SpotTypes in preference order
FeeCalculator (interface) <- HourlyFee, FlatDailyFee, ...
```

### Step 4: Deep dive

**Which spot types fit which vehicle (preference order)**

```java
public enum SpotType { MOTORCYCLE, COMPACT, LARGE, EV, ACCESSIBLE }

public enum VehicleType {
    MOTORCYCLE(List.of(SpotType.MOTORCYCLE, SpotType.COMPACT, SpotType.LARGE)),
    CAR(List.of(SpotType.COMPACT, SpotType.LARGE)),
    EV_CAR(List.of(SpotType.EV, SpotType.COMPACT, SpotType.LARGE)),
    VAN(List.of(SpotType.LARGE));

    private final List<SpotType> fits;
    VehicleType(List<SpotType> fits) { this.fits = fits; }
    public List<SpotType> fits() { return fits; }
}
```

Accessible spots are allocated only when the entry request has an accessibility permit (a separate rule, not a "fit").

**Fast "nearest free spot": one ordered set per spot type**

Each spot gets a sortable key `(floor, number)`. For each `SpotType`, keep a `TreeSet` (or `ConcurrentSkipListSet`) of **free** spots ordered by that key. The nearest free spot is `first()`, and allocation is `pollFirst()`, O(log n).

```text
free COMPACT:  [(0,3), (0,7), (1,2), (2,15)]
free LARGE:    [(0,40), (3,1)]

CAR arrives -> try COMPACT: pollFirst -> (0,3)   ticket T1, spot 0-3
CAR arrives -> COMPACT: pollFirst -> (0,7)
... COMPACT empty -> try LARGE: pollFirst -> (0,40)

T1 exits -> (0,3) added back to free COMPACT -> it is the nearest again
```

```java
public record ParkingSpot(String id, int floor, int number, SpotType type)
        implements Comparable<ParkingSpot> {
    public int compareTo(ParkingSpot o) {
        int c = Integer.compare(floor, o.floor);
        return c != 0 ? c : Integer.compare(number, o.number);
    }
}

public class SpotInventory {
    private final Map<SpotType, ConcurrentSkipListSet<ParkingSpot>> free =
            new EnumMap<>(SpotType.class);

    public SpotInventory(Collection<ParkingSpot> all) {
        for (SpotType t : SpotType.values()) free.put(t, new ConcurrentSkipListSet<>());
        all.forEach(s -> free.get(s.type()).add(s));
    }

    /** Atomically takes the nearest free spot that fits, or empty if the lot is full. */
    public Optional<ParkingSpot> take(VehicleType vehicle) {
        for (SpotType type : vehicle.fits()) {
            ParkingSpot s = free.get(type).pollFirst();  // atomic remove: no double booking
            if (s != null) return Optional.of(s);
        }
        return Optional.empty();
    }

    public void release(ParkingSpot spot) {
        free.get(spot.type()).add(spot);
    }

    public Map<SpotType, Integer> availableCounts() {
        Map<SpotType, Integer> counts = new EnumMap<>(SpotType.class);
        free.forEach((t, set) -> counts.put(t, set.size()));
        return counts;
    }
}
```

**Why this is safe with many gates:** `pollFirst()` on a `ConcurrentSkipListSet` **removes and returns** in one atomic step. Two gates calling it at once always get **different** spots. There is no "check then mark" gap.

**Tickets and fees**

```java
public interface FeeCalculator {
    Money fee(VehicleType type, Duration parked);
}

public class HourlyFeeCalculator implements FeeCalculator {
    private final Map<VehicleType, Money> hourlyRate;
    private final Duration freePeriod = Duration.ofMinutes(15);

    public Money fee(VehicleType type, Duration parked) {
        if (parked.compareTo(freePeriod) <= 0) return Money.ZERO;
        long hours = (parked.toMinutes() + 59) / 60;          // round up to whole hours
        return hourlyRate.get(type).times(hours);
    }
}

@Service
public class ParkingLotService {
    private final SpotInventory inventory;
    private final TicketRepository tickets;
    private final FeeCalculator fees;
    private final Clock clock;
    private final List<AvailabilityListener> boards;      // display boards (Observer)

    public Ticket enter(String plate, VehicleType type) {
        if (tickets.findOpenByPlate(plate).isPresent()) {
            throw new IllegalStateException("Vehicle " + plate + " is already inside");
        }
        ParkingSpot spot = inventory.take(type)
                .orElseThrow(() -> new LotFullException(type));
        try {
            Ticket t = tickets.save(Ticket.open(plate, type, spot, clock.instant()));
            notifyBoards();
            return t;
        } catch (RuntimeException e) {
            inventory.release(spot);                      // do not leak the spot on failure
            throw e;
        }
    }

    public Receipt exit(String ticketId, PaymentDetails payment) {
        Ticket t = tickets.findOpen(ticketId)
                .orElseThrow(() -> new UnknownTicketException(ticketId));
        Duration parked = Duration.between(t.entryTime(), clock.instant());
        Money fee = fees.fee(t.vehicleType(), parked);
        // idempotent key
        PaymentResult paid = paymentGateway.charge(fee, payment, ticketId);
        if (!paid.successful()) throw new PaymentFailedException(paid.reason());
        tickets.save(t.close(clock.instant(), fee));
        inventory.release(t.spot());
        notifyBoards();
        return new Receipt(ticketId, fee, paid.reference());
    }

    private void notifyBoards() {
        Map<SpotType, Integer> counts = inventory.availableCounts();
        boards.forEach(b -> b.onAvailabilityChanged(counts));
    }
}
```

**Recovery after restart:** the database is the source of truth. On startup, build `SpotInventory` from all spots **minus** spots referenced by open tickets.

**Database tables (short)**

```text
parking_spot(id PK, floor, number, type, active)
ticket(id PK, plate, vehicle_type, spot_id FK, entry_time, exit_time, fee, status)
-- the DB also refuses double booking
UNIQUE index on ticket(spot_id) WHERE status = 'OPEN'
-- one open ticket per vehicle
UNIQUE index on ticket(plate)   WHERE status = 'OPEN'
```

The partial unique indexes are a **second safety net**: even if two servers run, the database rejects a second open ticket for the same spot.

### Step 5: Trade-offs and bottlenecks

| Topic | Choice | Trade-off |
|---|---|---|
| Allocation state | In-memory ordered sets, rebuilt from DB | Very fast; needs a rebuild on restart. With several app servers, use DB row locking (`SELECT ... FOR UPDATE SKIP LOCKED` on free spots) or one allocator service |
| "Nearest" | Floor then number | Simple; real "nearest to the lift" needs a distance per spot as the sort key |
| Fit-up (car in LARGE) | Allowed | Vans may find LARGE spots taken by cars. Fix: reserve a percentage of LARGE spots for large vehicles during peaks |
| Pricing | Strategy | Easy to add weekend or monthly-pass pricing |
| Display boards | Observer | Boards can lag slightly; acceptable |

**Failure cases to mention:** a gate loses network (allow offline ticket printing with a local spot range); a car parks in the wrong spot (sensors per spot can correct the inventory); a lost ticket (fee for the maximum duration, or look up by plate with ANPR cameras).

### Before/after: how an answer sounds

**Before**

> "I'll loop through all the spots and find an empty one."

**After**

> "Each spot type has an ordered set of free spots. Allocation is an atomic pollFirst, so two gates can never get the same spot, and the database has a unique index on open tickets per spot as a safety net. Fees are a Strategy, and display boards observe availability changes."

### Remember this

**Ordered free sets per spot type + atomic take + database uniqueness = fast, nearest-first and never double-booked.**

### Quick self-check

Two cars arrive at two gates at the same moment, and one COMPACT spot is left. What happens in this design?

*(Answer: Both gates call `pollFirst()` on the same concurrent set. Exactly one gets the spot; the other gets `null` for COMPACT, then tries LARGE, and if nothing fits, the lot is reported full for that vehicle.)*

## Q47. Design a reservation system supporting availability searches, temporary seat holds, booking confirmation, and prevention of double-booking.

### The idea in one line

Users search for free seats, place a **short hold** (for example 10 minutes) while they pay, and **confirm** the booking; the database guarantees that a seat can belong to only one active hold or booking.

### Step 1: Clarify requirements

**Functional**

- Search availability for an event or show (movie, flight, concert): which seats are free.
- **Hold** one or more seats for a user for a fixed time (10 minutes).
- **Confirm** a hold after successful payment → booking.
- Holds **expire** automatically; expired seats become free again.
- Cancel a booking (with refund rules).

**Questions to ask**

- Seat-level (specific seat 12C) or count-level (any 3 tickets in "general admission")? Here: **specific seats**, the harder case.
- Must a multi-seat hold be all-or-nothing? (Yes: a family wants 4 seats together or none.)
- How hot can demand get? (A popular concert: 100,000 users when sales open.)

**Non-functional**

- **No double booking, ever.** This is the most important rule.
- Search can be slightly stale (a seat shown free may be taken a second later), but **holding** must be exact.
- Holds must be released even if the user closes the browser.
- Highly available during on-sale peaks.

### Step 2: Estimate scale

- Normal day: 1 million searches, 50,000 bookings → searches ~12/s, bookings < 1/s.
- **On-sale peak** for a big concert: 100,000 users try to hold seats from 20,000 seats in the first minutes → **~1,000-5,000 hold attempts per second**, heavily concentrated on the best seats.
- Data: 10,000 shows × 300 seats = 3 million seat rows; small.

**What this tells us:** storage is small; the hard part is **contention on the same rows** during peaks. Reads (searches) far outnumber writes, so cache availability; protect the write path with atomic conditional updates and a **waiting room** for extreme peaks.

### Step 3: High-level design

```text
Client
  |
API Gateway (rate limits, auth)  --  Waiting room / queue (only at on-sale peaks)
  |
Reservation Service
  |-- search():   availability cache (Redis) -> falls back to DB
  |-- hold():     atomic conditional UPDATE in DB (the source of truth)
  |-- confirm():  verify hold, take payment, mark BOOKED (idempotent)
  |-- expirer:    background job releases expired holds
  |
PostgreSQL (seat_inventory, hold, booking)    Payment Service    Events -> notifications
```

**Core objects**

```text
Show(id, venue, startTime)
Seat(showId, seatNo, section, price, status, holdId, holdExpiresAt, version)
     status: AVAILABLE -> HELD -> BOOKED   (HELD -> AVAILABLE on expiry or cancel)
Hold(id, userId, showId, seats, expiresAt, status: ACTIVE/CONFIRMED/EXPIRED/RELEASED)
Booking(id, holdId, userId, showId, seats, paymentRef, status)
```

### Step 4: Deep dive

**Seat state machine**

```text
           hold (atomic)            confirm (payment ok)
AVAILABLE ---------------> HELD ------------------------> BOOKED
    ^                        |                               |
    |   expire / release     |                               | cancel (refund policy)
    +------------------------+                               |
    +--------------------------------------------------------+
```

**The key: an atomic conditional update (no "check then act")**

The wrong way is "SELECT to check the seat is free, then UPDATE it". Two users can both pass the check. The right way puts the condition **inside** the UPDATE:

```sql
UPDATE seat
SET status = 'HELD', hold_id = :holdId, hold_expires_at = now() + interval '10 minutes'
WHERE show_id = :showId
  AND seat_no IN (:seats)
  AND (status = 'AVAILABLE'
       -- an expired hold counts as free
       OR (status = 'HELD' AND hold_expires_at < now()));
```

The database locks each row while updating it, so only **one** transaction can change a seat from available to held. If the number of updated rows is smaller than the number of requested seats, someone else got at least one seat: **roll back** the whole transaction (all-or-nothing).

```text
User A and User B both want seats 12C and 12D at the same moment

A: UPDATE ... seats (12C, 12D) -> locks 12C, 12D -> 2 rows -> COMMIT -> hold OK
B: UPDATE ... seats (12C, 12D) -> waits for A's locks -> condition now false -> 0 rows
   -> 0 < 2 -> ROLLBACK -> "Sorry, those seats were just taken"
```

```java
@Service
public class ReservationService {
    private static final Duration HOLD_TIME = Duration.ofMinutes(10);

    @Transactional
    public HoldResult hold(UserId user, ShowId show, List<String> seats) {
        // same lock order: no deadlocks
        List<String> sorted = seats.stream().sorted().toList();
        HoldId holdId = HoldId.random();
        int updated = seatRepository.holdIfFree(show, sorted, holdId, HOLD_TIME);
        if (updated != sorted.size()) {
            TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
            return HoldResult.unavailable();
        }
        Instant expiresAt = Instant.now().plus(HOLD_TIME);
        holdRepository.save(Hold.active(holdId, user, show, sorted, expiresAt));
        return HoldResult.held(holdId, HOLD_TIME);
    }
}
```

Sorting seat numbers means every transaction locks rows in the **same order**, which prevents deadlocks between two users holding overlapping seat sets.

**Confirming a booking (idempotent, payment outside the lock)**

1. Check the hold exists, is ACTIVE, belongs to the user and has not expired.
2. **Charge payment** using the hold ID as the idempotency key. Do this **outside** a database transaction: never hold row locks during a slow network call.
3. In a short transaction: mark seats `BOOKED` **only if** they are still held by this hold (`WHERE hold_id = :holdId AND status = 'HELD'`), create the booking, mark the hold `CONFIRMED`.
4. If step 3 updates fewer rows (the hold expired during a slow payment and someone else took a seat), **refund automatically** and tell the user.

```sql
UPDATE seat SET status = 'BOOKED'
WHERE hold_id = :holdId AND status = 'HELD';    -- rows must equal the held seat count
```

**Expiring holds**

- A scheduled job every 30 seconds: `UPDATE seat SET status='AVAILABLE', hold_id=NULL WHERE status='HELD' AND hold_expires_at < now()`.
- Correctness does **not** depend on the job's timing, because the hold query already treats an expired hold as free. The job just keeps search results tidy.

**Search (read path)**

- Availability per show cached in Redis (a bitmap or hash of seat → status), updated by events on hold/book/expire, with a short TTL as a safety net.
- Search may be a few seconds stale; the hold step is the real check, and the UI handles "just taken" gracefully.

**Database safety net**

```text
booking_seat(show_id, seat_no, booking_id)   PRIMARY KEY (show_id, seat_no)
```

Even if application code has a bug, the database refuses two bookings for one seat.

### Step 5: Trade-offs and bottlenecks

| Topic | Options | Choice and reason |
|---|---|---|
| Concurrency control | Pessimistic `SELECT ... FOR UPDATE`; optimistic `@Version`; **conditional UPDATE** | Conditional update: one round trip, atomic, simple |
| Where holds live | Database rows; Redis keys with TTL (`SET seat:12C hold NX PX 600000`) | DB for correctness; Redis holds are faster at extreme peaks but then Redis and DB must stay consistent |
| Hot shows | All users hit the same rows | **Virtual waiting room** that admits users in batches; shard by show; seat maps per section |
| Hold length | Short = fairer; long = fewer failed payments | 8-10 min with a visible countdown |
| Payment slower than hold | Payment succeeds after expiry | Auto-refund, or extend the hold once when payment starts |
| Count-based inventory (general admission) | Decrement a counter: `UPDATE show SET left = left - :n WHERE id = :id AND left >= :n` | Much simpler: one row per show |

**Bots and fairness:** per-user hold limits (max 6 seats, one active hold), CAPTCHAs at the waiting room, and rate limits at the gateway.

### Before/after: how an answer sounds

**Before**

> "First I check whether the seat is free, and if it is, I book it."

**After**

> "Holding is one conditional UPDATE that succeeds only if the seat is free or its hold has expired, so the database guarantees one winner. Multi-seat holds are all-or-nothing with sorted lock order. Payment runs outside the transaction with the hold ID as an idempotency key, and confirmation re-checks the hold. A unique key on (show, seat) is the last line of defence."

### Remember this

**Never "check then book". Put the condition inside one atomic write, keep payment outside locks, and let a unique constraint guard the final state.**

### Quick self-check

A user's payment succeeds 30 seconds after their hold expired, and another user has already held one of the seats. What should happen?

*(Answer: The confirm UPDATE finds fewer rows still held by this hold, so the booking is not created. The system refunds the payment automatically (idempotently) and tells the user the seat was released.)*

## Q48. Implement a per-user rate limiter allowing five requests per minute. Define the window semantics, handle concurrent requests, and compare sliding-window and token-bucket approaches.

### The idea in one line

For each user, decide in O(1) whether a request is allowed under "5 per minute", in a way that is **atomic under concurrency** and does not let users burst far above the limit at window edges.

### Step 1: Clarify requirements

**Functional**

- `boolean tryAcquire(userId)`: true = allowed, false = rejected (the API returns **HTTP 429** with a `Retry-After` header).
- Limit: **5 requests per 60 seconds per user**.

**Questions to ask (window semantics)**

- **"Per minute" meaning:** calendar minute (12:00:00-12:00:59) or **any rolling 60 seconds**? These behave very differently at the edges (see below).
- Is a short **burst** acceptable (5 requests in one second, then nothing)?
- One server, or many servers sharing the limit?
- If the limiter's store (Redis) is down: **fail open** (allow) or **fail closed** (reject)?

**Non-functional**

- Thread-safe: concurrent requests from the same user must not exceed the limit.
- Very low overhead: < 1 ms per check.
- Memory must not grow forever with the number of users.

### Step 2: Estimate scale

- 1 million active users, 2,000 requests per second across the API.
- Per-user state: a few numbers (~50-100 bytes with map overhead) → 1M users ≈ 100 MB in memory, or one small Redis key each.

**What this tells us:** a single node can do it in memory, but with many API servers behind a load balancer the counts must be **shared** (Redis), or each node enforces a share of the limit.

### Step 3: High-level design and algorithm comparison

```text
Client -> API Gateway / Filter -> RateLimiter.tryAcquire(user)
                                      |  allowed -> controller
                                      |  rejected -> 429 Too Many Requests + Retry-After
                            store: in-memory map (one node) or Redis (cluster)
```

**The edge problem with fixed windows**

```text
limit 5/min, fixed calendar windows

12:00:00 ............... 12:00:59 | 12:01:00 ............... 12:01:59
                    5 requests at 12:00:59 | 5 requests at 12:01:00
                    -> 10 requests within 2 seconds, both windows "OK"
```

**Algorithms compared**

| Algorithm | How it works | Burst behaviour | Memory per user | Accuracy |
|---|---|---|---|---|
| Fixed window counter | Count per calendar minute | Up to 2× limit at edges | 1 counter | Poor at edges |
| **Sliding-window log** | Store each request time; count those in the last 60 s | Never above 5 in any 60 s | Up to 5 timestamps | **Exact** |
| Sliding-window counter | Weighted mix of the current and previous window counts | Close to exact | 2 counters | Approximate |
| **Token bucket** | Bucket of 5 tokens refills at 5/min (1 per 12 s); each request takes one | Allows a burst of up to 5, then a steady rate | 2 numbers | Exact for its own definition |
| Leaky bucket | Requests queue and drain at a fixed rate | Smooths bursts completely | Queue | Shapes traffic rather than rejecting |

### Step 4: Deep dive with code

**Option A: sliding-window log (exact "5 in any 60 seconds")**

For a limit of 5, storing at most 5 timestamps per user is cheap, so this is the most precise choice.

```text
limit 5, window 60 s, user U

t=0   [0]                     allowed (1)
t=10  [0,10]                  allowed (2)
t=20  [0,10,20]               allowed (3)
t=30  [0,10,20,30]            allowed (4)
t=40  [0,10,20,30,40]         allowed (5)
t=50  window = (-10, 50]: 5 inside -> REJECT, retry after 0 + 60 - 50 = 10 s
t=61  drop 0 (older than 1)   [10,20,30,40,61] allowed
```

```java
public class SlidingWindowLimiter {
    private final int limit;
    private final long windowNanos;
    private final Map<String, Deque<Long>> logs = new ConcurrentHashMap<>();
    private final LongSupplier clock;                 // System::nanoTime, fakeable in tests

    public SlidingWindowLimiter(int limit, Duration window, LongSupplier clock) {
        this.limit = limit;
        this.windowNanos = window.toNanos();
        this.clock = clock;
    }

    public boolean tryAcquire(String userId) {
        Deque<Long> log = logs.computeIfAbsent(userId, k -> new ArrayDeque<>(limit));
        synchronized (log) {  // per-user lock: users do not block each other
            long now = clock.getAsLong();
            while (!log.isEmpty() && now - log.peekFirst() >= windowNanos) {
                log.pollFirst();                      // expire old requests
            }
            if (log.size() < limit) {
                log.addLast(now);
                return true;
            }
            return false;
        }
    }

    public Duration retryAfter(String userId) {
        Deque<Long> log = logs.get(userId);
        if (log == null) return Duration.ZERO;
        synchronized (log) {
            if (log.size() < limit) return Duration.ZERO;
            long wait = log.peekFirst() + windowNanos - clock.getAsLong();
            return Duration.ofNanos(Math.max(0, wait));
        }
    }
}
```

**Concurrency:** the check and the insert happen inside **one** `synchronized` block on that user's deque, so two simultaneous requests cannot both see "4 used" and both pass. Different users use different locks, so there is no global bottleneck.

**Option B: token bucket (allows controlled bursts, O(1) memory)**

```text
capacity 5, refill 1 token per 12 s

t=0   tokens 5 -> 5 requests at once -> tokens 0     (burst allowed)
t=6   refill 0.5 -> 0.5 < 1 -> REJECT
t=12  tokens 1 -> allowed -> 0
t=60  tokens refilled to 4 (capped at 5)
```

```java
public class TokenBucketLimiter {
    private record Bucket(double tokens, long lastRefillNanos) {}

    private final int capacity;
    private final double refillPerNano;
    private final ConcurrentHashMap<String, Bucket> buckets = new ConcurrentHashMap<>();
    private final LongSupplier clock;

    public TokenBucketLimiter(int capacity, Duration period, LongSupplier clock) {
        this.capacity = capacity;
        this.refillPerNano = (double) capacity / period.toNanos();   // 5 per minute
        this.clock = clock;
    }

    public boolean tryAcquire(String userId) {
        boolean[] allowed = new boolean[1];
        buckets.compute(userId, (id, b) -> {          // compute() is atomic per key
            long now = clock.getAsLong();
            double tokens = (b == null) ? capacity
                    : Math.min(capacity,
                               b.tokens() + (now - b.lastRefillNanos()) * refillPerNano);
            allowed[0] = tokens >= 1.0;
            return new Bucket(allowed[0] ? tokens - 1.0 : tokens, now);
        });
        return allowed[0];
    }
}
```

`ConcurrentHashMap.compute` runs the update **atomically for that key**, which makes "refill, check, take" one indivisible step.

**Distributed version (many API servers): Redis + Lua**

Every server must see the same count. A Lua script runs **atomically** inside Redis:

```lua
-- KEYS[1] = "rl:{userId}", ARGV: now_ms, window_ms, limit, request_id
redis.call('ZREMRANGEBYSCORE', KEYS[1], 0, ARGV[1] - ARGV[2])   -- drop old entries
if redis.call('ZCARD', KEYS[1]) < tonumber(ARGV[3]) then
  redis.call('ZADD', KEYS[1], ARGV[1], ARGV[4])
  redis.call('PEXPIRE', KEYS[1], ARGV[2])                       -- idle users cost nothing
  return 1
end
return 0
```

Use the Redis server time (or a single time source) to avoid clock differences between app servers.

**Memory cleanup:** in-memory maps grow with every user ever seen. Use a cache with expiry (Caffeine `expireAfterAccess(2 minutes)`) instead of a plain map, or rely on Redis key TTLs.

**Where to put it:** a servlet filter / Spring `HandlerInterceptor`, or at the API gateway (Spring Cloud Gateway's `RequestRateLimiter` uses a Redis token bucket). Libraries: **Bucket4j**, **Resilience4j RateLimiter**.

### Step 5: Trade-offs and bottlenecks

| Concern | Decision |
|---|---|
| Exactness vs memory | Sliding log is exact and cheap **because the limit is 5**. For limits like 10,000/min, use a sliding-window counter or token bucket |
| Bursts | Token bucket allows a burst of 5, then smooths; sliding log never allows more than 5 in any 60 s. Choose based on the product rule you stated in Step 1 |
| Redis outage | Usually **fail open** for normal APIs (availability first) with a local fallback limiter; **fail closed** for abuse-sensitive endpoints (login, OTP) |
| Latency | Redis adds ~0.5-1 ms per request; batch or use local limiters with a share of the quota for very hot paths |
| Fairness across servers | Without shared state, 10 servers × 5 = 50 requests per minute. Shared Redis or sticky routing fixes this |
| User identity | Rate-limit by user ID when authenticated, by IP or API key otherwise; watch for many users behind one corporate IP |

**Response contract:** HTTP 429 with `Retry-After`, plus `RateLimit-Limit` / `RateLimit-Remaining` headers so well-behaved clients slow down.

### Before/after: how an answer sounds

**Before**

> "I'll keep a counter per user and reset it every minute."

**After**

> "I'll define the rule as at most 5 in any rolling 60 seconds. With a limit this small, a per-user log of 5 timestamps is exact and tiny; the check and insert happen under a per-user lock. If we want to allow short bursts instead, a token bucket with atomic compute() works. Across servers I'd use the same logic in a Redis Lua script, and decide fail-open or fail-closed per endpoint."

### Remember this

**Define the window first. Make "check and record" one atomic step. Fixed windows leak at the edges; sliding logs are exact; token buckets allow controlled bursts.**

### Quick self-check

With a fixed calendar-minute window and a limit of 5, what is the most requests a user can make within any 2-second period?

*(Answer: **10**: 5 in the last second of one minute and 5 in the first second of the next.)*

## Q49. Build a cricket scoreboard that processes ball-by-ball input, handles runs, extras, wickets, and strike changes, and reports player and team statistics after each over.

### The idea in one line

Feed each delivery as an event into a small **state machine** (current batters, bowler, balls in the over), update batting, bowling and team statistics, and print a summary when an over ends.

### Step 1: Clarify requirements

**Functional**

- Input: the batting order, then deliveries one by one, for example `1`, `4`, `W`, `Wd`, `Nb+4`, `B2`, `Lb1`, `0`.
- Track per batter: runs, balls faced, 4s, 6s, strike rate, out or not out.
- Track per bowler: overs, runs conceded, wickets, economy.
- Track per team: total, wickets, overs, extras, run rate.
- **Strike changes:** after odd runs off a ball, and at the end of every over.
- After each over: print the scorecard.
- The innings ends at 10 wickets or the overs limit.

**Rules to confirm (cricket has many)**

| Delivery | Counts as a legal ball? | Runs to batter? | Runs to bowler? | Extra |
|---|---|---|---|---|
| `0`-`6` | Yes | Yes | Yes | No |
| `Wd` (wide) + n runs | **No** (re-bowled) | No | Yes (1 + n) | 1 + n wides |
| `Nb` (no-ball) + n off the bat | **No** | Yes (n) | Yes (1 + n) | 1 no-ball |
| `B n` (byes), `Lb n` (leg byes) | Yes | No | **No** | n |
| `W` (bowled/caught/LBW) | Yes | No | Wicket to bowler | — |
| Run out | Yes | Runs completed | — | Not the bowler's wicket |

Strike rotates on **odd runs actually run**, including byes and leg byes (and the runs on wides or no-balls beyond the 1-run penalty). For this exercise: support runs, wides, no-balls, byes, leg byes and the common wicket types; run-outs on a specific end are a stated extension.

**Non-functional:** correct rules, easy to add new delivery types, testable without a UI.

### Step 2: Estimate scale

- One match: 2 innings × 20 overs × ~6.5 deliveries ≈ **260 events**. Tiny.
- A live-score platform might run 50 matches at once with millions of viewers, but that is a **read/fan-out** problem (cache + push), not a scoring problem.

**What this tells us:** all state fits in memory; focus on **correct domain modelling** and clean extension. If asked about scale, the scorer publishes events and a separate read side serves viewers.

### Step 3: High-level design

```text
Input (console / API) --"Nb+4"--> DeliveryParser --> Delivery (value object)
                                                        |
                                                  Innings.record(delivery)
                                       updates: BattingStats, BowlingStats, TeamScore,
                                                strike, balls in over
                                                        |
                                             overCompleted? --> ScoreboardPrinter (Observer)
```

**Core classes**

```text
Match       teams, oversLimit, innings[2]
Innings     battingTeam, bowlingTeam, striker, nonStriker, currentBowler,
            legalBallsInOver, completedOvers, wickets, extras, total,
            Map<Player, BattingStats>, Map<Player, BowlingStats>, listeners
Delivery    type (RUNS, WIDE, NO_BALL, BYE, LEG_BYE, WICKET), batRuns, extraRuns
BattingStats  runs, balls, fours, sixes, out
BowlingStats  legalBalls, runsConceded, wickets
```

### Step 4: Deep dive with code

**Delivery as a value object, parsed from text**

```java
public enum DeliveryType { RUNS, WIDE, NO_BALL, BYE, LEG_BYE, WICKET }

public record Delivery(DeliveryType type, int batRuns, int extraRuns) {

    public static Delivery parse(String raw) {
        String s = raw.trim().toUpperCase();
        if (s.equals("W")) return new Delivery(DeliveryType.WICKET, 0, 0);
        if (s.startsWith("WD")) return new Delivery(DeliveryType.WIDE, 0, 1 + plus(s));
        if (s.startsWith("NB")) return new Delivery(DeliveryType.NO_BALL, plus(s), 1);
        if (s.startsWith("LB")) {
            return new Delivery(DeliveryType.LEG_BYE, 0, num(s.substring(2)));
        }
        if (s.startsWith("B")) {
            return new Delivery(DeliveryType.BYE, 0, num(s.substring(1)));
        }
        int runs = num(s);
        if (runs < 0 || runs > 6) {
            throw new IllegalArgumentException("Bad delivery: " + raw);
        }
        return new Delivery(DeliveryType.RUNS, runs, 0);
    }

    public boolean isLegal() {
        return type != DeliveryType.WIDE && type != DeliveryType.NO_BALL;
    }

    /** Runs the batters actually ran: decides the strike change. */
    public int runsRun() {
        return switch (type) {
            case RUNS, NO_BALL -> batRuns;
            case BYE, LEG_BYE -> extraRuns;
            case WIDE -> extraRuns - 1;            // the 1-run penalty is not run
            case WICKET -> 0;
        };
    }

    public int bowlerConceded() {
        return switch (type) {
            case BYE, LEG_BYE, WICKET -> 0;
            default -> batRuns + extraRuns;
        };
    }

    private static int plus(String s) {             // "WD+2" -> 2, "NB" -> 0
        int i = s.indexOf('+');
        return i < 0 ? 0 : num(s.substring(i + 1));
    }

    private static int num(String s) {
        try { return Integer.parseInt(s); }
        catch (NumberFormatException e) {
            throw new IllegalArgumentException("Bad number: " + s);
        }
    }
}
```

**Statistics classes**

```java
public class BattingStats {
    int runs, balls, fours, sixes;
    boolean out;
    double strikeRate() { return balls == 0 ? 0 : runs * 100.0 / balls; }
}

public class BowlingStats {
    int legalBalls, runsConceded, wickets;
    String overs() { return legalBalls / 6 + "." + legalBalls % 6; }
    double economy() { return legalBalls == 0 ? 0 : runsConceded * 6.0 / legalBalls; }
}
```

**The innings state machine**

```java
public class Innings {
    private final List<Player> battingOrder;
    private final int oversLimit;
    private final Map<Player, BattingStats> batting = new LinkedHashMap<>();
    private final Map<Player, BowlingStats> bowling = new LinkedHashMap<>();
    private final List<OverListener> listeners = new ArrayList<>();

    private Player striker, nonStriker, bowler;
    private int nextBatterIndex = 2;
    private int total, wickets, extras, completedOvers, legalBallsInOver;

    public Innings(List<Player> battingOrder, int oversLimit) {
        this.battingOrder = List.copyOf(battingOrder);
        this.oversLimit = oversLimit;
        this.striker = battingOrder.get(0);
        this.nonStriker = battingOrder.get(1);
        batting.put(striker, new BattingStats());
        batting.put(nonStriker, new BattingStats());
    }

    public void startOver(Player newBowler) {
        if (newBowler.equals(bowler)) {
            throw new IllegalArgumentException("A bowler cannot bowl two overs in a row");
        }
        this.bowler = newBowler;
        bowling.computeIfAbsent(newBowler, b -> new BowlingStats());
    }

    public void record(Delivery d) {
        if (isOver()) throw new IllegalStateException("Innings is over");
        if (bowler == null) throw new IllegalStateException("Call startOver() first");

        BattingStats bat = batting.get(striker);
        BowlingStats bowl = bowling.get(bowler);

        total += d.batRuns() + d.extraRuns();
        if (d.type() != DeliveryType.RUNS) extras += d.extraRuns();
        bowl.runsConceded += d.bowlerConceded();

        if (d.type() == DeliveryType.RUNS || d.type() == DeliveryType.NO_BALL) {
            bat.runs += d.batRuns();
            if (d.batRuns() == 4) bat.fours++;
            if (d.batRuns() == 6) bat.sixes++;
        }
        if (d.type() != DeliveryType.WIDE) bat.balls++;     // a no-ball counts as faced

        if (d.type() == DeliveryType.WICKET) {
            wickets++;
            bowl.wickets++;
            bat.out = true;
            if (wickets < 10 && nextBatterIndex < battingOrder.size()) {
                striker = battingOrder.get(nextBatterIndex++);
                batting.put(striker, new BattingStats());
            }
        }

        if (d.runsRun() % 2 == 1) swapStrike();

        if (d.isLegal()) {
            bowl.legalBalls++;
            legalBallsInOver++;
            if (legalBallsInOver == 6) endOver();
        }
    }

    private void endOver() {
        completedOvers++;
        legalBallsInOver = 0;
        swapStrike();                                       // ends change at the over break
        Player lastBowler = bowler;
        bowler = null;                                      // next over needs startOver()
        listeners.forEach(l -> l.onOverCompleted(snapshot(lastBowler)));
    }

    private void swapStrike() {
        Player t = striker;
        striker = nonStriker;
        nonStriker = t;
    }

    public boolean isOver() { return wickets == 10 || completedOvers == oversLimit; }

    public void addListener(OverListener l) { listeners.add(l); }

    private ScoreSnapshot snapshot(Player lastBowler) {
        return new ScoreSnapshot(total, wickets, completedOvers, extras,
                Collections.unmodifiableMap(new LinkedHashMap<>(batting)),   // keeps order
                Collections.unmodifiableMap(new LinkedHashMap<>(bowling)),
                striker, nonStriker, lastBowler);
    }
}
```

**Walking through an over**

```text
Striker A, non-striker B, bowler X

ball  input   A(r/b)  B(r/b)  total  strike  legal balls  note
1     1       1/1     0/0     1      B       1            odd run -> swap
2     4       1/1     4/1     5      B       2            B hits a four
3     Wd      1/1     4/1     6      B       2            wide: not legal, re-bowl
4     Nb+2    1/1     6/2     9      B       2            1 + 2, not legal, 2 run: no swap
5     B1      1/1     6/3     10     A       3            bye: B faces, 1 run -> swap
6     W       1/2 out 6/3     10/1   C       4            A out, C comes in on strike
7     0       C 0/1           10/1   C       5
8     2       C 2/2           12/1   C       6            over ends -> swap -> B on strike

Over 1: 12/1   extras: Wd 1, Nb 1, B 1 = 3   X: 1-0-11-1 (byes not counted)
```

**Printing after each over (Observer)**

```java
public interface OverListener { void onOverCompleted(ScoreSnapshot s); }

public class ConsoleScoreboard implements OverListener {
    public void onOverCompleted(ScoreSnapshot s) {
        System.out.printf("After %d overs: %d/%d (extras %d)%n",
                s.overs(), s.total(), s.wickets(), s.extras());
        s.batting().forEach((p, b) -> System.out.printf(
                "  %-12s %3d (%d) 4s:%d 6s:%d SR %.1f%s%n",
                p.name(), b.runs, b.balls, b.fours, b.sixes, b.strikeRate(),
                b.out ? "" : (p.equals(s.striker()) ? " *" : "")));
        s.bowling().forEach((p, w) -> System.out.printf("  %-12s %s-%d-%d econ %.2f%n",
                p.name(), w.overs(), w.runsConceded, w.wickets, w.economy()));
    }
}
```

### Step 5: Trade-offs and bottlenecks

- **Rule variations:** wicket types (run-out at the non-striker's end, retired hurt), free hits after no-balls, the bowler-overs limit in T20. Model wicket detail as `WicketType` + `dismissedPlayer` + `runsCompleted`, rather than one `W`.
- **Undo:** scorers make mistakes. Keep the list of deliveries and **rebuild the state by replaying** all but the last one (event sourcing). That also gives full ball-by-ball history.
- **Mutable stats objects** are fine inside one innings on one thread. Listeners here run on the scoring thread right after the over. If a display runs on another thread, copy each stats object into an immutable record in `snapshot()`, so it never sees a half-updated state.
- **Live platform scale:** the scorer emits each delivery as an event (Kafka); a read service builds scorecards and pushes updates over WebSockets/SSE through a CDN. The scoring core stays the same.

### Before/after: how an answer sounds

**Before**

> "I'll keep a total and add runs on every ball."

**After**

> "Each delivery is a parsed value object that knows whether it is legal, how many runs were actually run, and what the bowler conceded. The innings is a state machine that updates batting, bowling and team stats, swaps strike on odd runs and at the over end, and notifies listeners with an immutable snapshot after each over. Replaying deliveries gives undo for free."

### Remember this

**Separate "what happened on this ball" (Delivery) from "how the state changes" (Innings). Legal-ball counting and strike rotation are where the bugs hide.**

### Quick self-check

The striker hits a no-ball for 1 run. Who faces the next ball, and how many legal balls are left in the over?

*(Answer: 2 runs are added (1 no-ball + 1 off the bat). The batters ran 1, an odd number, so the strike changes. The no-ball is not legal, so the number of legal balls left does not change.)*

## Q50. Create a low-level design for a library management system. Define the scope, model the main objects and relationships, and specify borrowing, returning, and availability rules.

### The idea in one line

Members borrow physical **copies** of **books** under clear rules (limits, due dates, holds, fines), and the system always knows which copy is where.

### Step 1: Clarify requirements and scope

**In scope (functional)**

- Catalogue: search books by title, author, ISBN, subject.
- A book (title) has many physical **copies** (book items), each with a barcode.
- Members borrow and return copies; renew loans.
- **Reservations (holds)**: when all copies are out, a member joins a queue; the next returned copy is held for them.
- Fines for late returns; members with unpaid fines above a limit cannot borrow.
- Librarians add and retire copies, and mark copies lost or damaged.

**Out of scope:** e-books, inter-library loans, acquisitions and budgets.

**Business rules (state them)**

| Rule | Value |
|---|---|
| Max active loans per member | 5 (STUDENT), 10 (FACULTY) |
| Loan period | 14 days (STUDENT), 28 days (FACULTY) |
| Renewals | Up to 2, only if nobody has a hold on the book |
| Fine | ₹10 per day late, capped at the book's price |
| Borrowing blocked when | Unpaid fines over ₹200, or membership expired |
| Hold pickup window | 3 days, then the copy goes to the next person in the queue |

**Non-functional:** no copy lent to two members at once, a full audit trail of loans, correct with several librarian desks working at the same time.

### Step 2: Estimate scale

- A university library: 200,000 titles, 500,000 copies, 30,000 members.
- ~5,000 loans and returns per day → under 1 per second at peak.
- Data: well under 1 GB.

**What this tells us:** one service and one relational database. The design effort goes into **a clean domain model, correct rules and concurrency at the desks**, not scale.

### Step 3: High-level design

```text
Member app / Librarian desk
        |
LibraryService (application layer)
   |-- CatalogService      search (DB full-text or a search index)
   |-- LoanService         borrow / return / renew
   |-- HoldService         reservation queues
   |-- FineService         FinePolicy (Strategy)
   |-- NotificationService due reminders, hold ready (events)
        |
Repositories -> PostgreSQL
Scheduler: daily overdue reminders, hold expiry
```

**Domain model and relationships**

```text
Book (title)       1 ---- * BookCopy (physical item)
  isbn, title, authors, subjects        barcode, status, location
Member             1 ---- * Loan * ---- 1 BookCopy
  id, type, expiresAt                   borrowedAt, dueDate, returnedAt, renewals
Member             1 ---- * Hold  * ---- 1 Book      (a hold is for the TITLE, not a copy)
  createdAt, status, readyCopy, pickupBy
Member             1 ---- * Fine
  amount, reason, paid

BookCopy.status: AVAILABLE, ON_LOAN, ON_HOLD_SHELF, LOST, DAMAGED, RETIRED
```

**Key modelling decision:** separate **`Book`** (the title, with ISBN) from **`BookCopy`** (a physical item with a barcode). Loans attach to copies; holds attach to titles ("any copy of *Clean Code*").

### Step 4: Deep dive

**Copy state machine**

```text
              borrow                    return (no holds)
AVAILABLE -------------> ON_LOAN -----------------------> AVAILABLE
    ^                       |
    |                       | return (holds waiting)
    | pickup window expires v
    +-------------- ON_HOLD_SHELF --- pickup (borrow by hold owner) ---> ON_LOAN

Any state --librarian--> LOST / DAMAGED / RETIRED
```

**Member policies (Strategy by member type)**

```java
public interface MemberPolicy {
    int maxLoans();
    Period loanPeriod();
    int maxRenewals();
}

public enum MemberType implements MemberPolicy {
    STUDENT(5, Period.ofDays(14), 2),
    FACULTY(10, Period.ofDays(28), 2);

    private final int maxLoans;
    private final Period loanPeriod;
    private final int maxRenewals;

    MemberType(int maxLoans, Period loanPeriod, int maxRenewals) {
        this.maxLoans = maxLoans;
        this.loanPeriod = loanPeriod;
        this.maxRenewals = maxRenewals;
    }
    public int maxLoans() { return maxLoans; }
    public Period loanPeriod() { return loanPeriod; }
    public int maxRenewals() { return maxRenewals; }
}
```

**Borrowing: check every rule, then change state atomically**

```java
@Service
public class LoanService {
    private static final Money FINE_BLOCK_LIMIT = Money.inr(200);

    @Transactional
    public Loan borrow(MemberId memberId, String barcode) {
        Member member = members.findById(memberId).orElseThrow();
        // row lock: one desk at a time
        BookCopy copy = copies.findByBarcodeForUpdate(barcode)
                .orElseThrow(() -> new UnknownCopyException(barcode));

        LocalDate today = LocalDate.now(clock);
        if (member.isExpired(today)) throw new BorrowRefused("Membership expired");
        if (fines.unpaidTotal(memberId).isGreaterThan(FINE_BLOCK_LIMIT)) {
            throw new BorrowRefused("Unpaid fines above limit");
        }
        if (loans.countActive(memberId) >= member.type().maxLoans()) {
            throw new BorrowRefused("Loan limit reached");
        }
        // entity rule: AVAILABLE, or ON_HOLD_SHELF held for THIS member
        copy.checkOutTo(member);

        holds.findReadyHold(copy.bookId(), memberId).ifPresent(Hold::fulfil);
        return loans.save(Loan.start(member, copy, today, member.type().loanPeriod()));
    }
}
```

```java
@Entity
public class BookCopy {
    @Enumerated(EnumType.STRING) private CopyStatus status;
    private MemberId heldFor;                  // set while ON_HOLD_SHELF
    @Version private long version;

    public void checkOutTo(Member m) {
        boolean free = status == CopyStatus.AVAILABLE;
        boolean heldForThisMember =
                status == CopyStatus.ON_HOLD_SHELF && m.id().equals(heldFor);
        if (!free && !heldForThisMember) {
            throw new BorrowRefused("Copy is not available (" + status + ")");
        }
        status = CopyStatus.ON_LOAN;
        heldFor = null;
    }
}
```

**Returning: close the loan, charge a fine, and serve the hold queue**

```java
@Transactional
public ReturnReceipt returnCopy(String barcode) {
    BookCopy copy = copies.findByBarcodeForUpdate(barcode).orElseThrow();
    Loan loan = loans.findActiveByCopy(copy.id())
            .orElseThrow(() -> new IllegalStateException("Copy not on loan: " + barcode));
    LocalDate today = LocalDate.now(clock);
    loan.close(today);

    Money fine = finePolicy.fineFor(loan, copy.book().price(), today);   // Strategy
    if (fine.isPositive()) fines.save(Fine.late(loan, fine));

    Optional<Hold> next = holds.nextWaiting(copy.bookId());  // FIFO by createdAt
    if (next.isPresent()) {
        copy.putOnHoldShelf(next.get().memberId());
        next.get().markReady(copy, today.plusDays(3));
        events.publish(new HoldReady(next.get().memberId(), copy.bookId()));   // notify
    } else {
        copy.markAvailable();
    }
    return new ReturnReceipt(loan.id(), fine);
}
```

**Fine policy**

```java
public class PerDayFinePolicy implements FinePolicy {
    private final Money perDay = Money.inr(10);

    public Money fineFor(Loan loan, Money bookPrice, LocalDate returnedOn) {
        long daysLate = ChronoUnit.DAYS.between(loan.dueDate(), returnedOn);
        if (daysLate <= 0) return Money.ZERO;
        return perDay.times(daysLate).min(bookPrice);              // capped at the price
    }
}
```

**Renewal rule**

Renew only if: the loan is not overdue, renewals < max, and **no member is waiting** for this title. The new due date = today + loan period (not old due date + period). State whichever rule you choose.

**Availability for search results**

"3 of 5 copies available, 2 holds waiting" = count copies by status for the title. For speed, keep a small `book_availability` summary updated in the same transaction, or compute it with an indexed query.

**Database safety nets**

```text
loan: UNIQUE (copy_id) WHERE returned_at IS NULL     -- one active loan per copy
hold: UNIQUE (member_id, book_id) WHERE status IN ('WAITING','READY')  -- no duplicate holds
```

**Scheduled jobs:** daily due-date reminders, overdue notices, and hold expiry (a READY hold not picked up in 3 days → offer the copy to the next member, or make it AVAILABLE).

### Step 5: Trade-offs and bottlenecks

| Topic | Choice | Trade-off |
|---|---|---|
| Concurrency at desks | Row lock on the copy (`FOR UPDATE`) + unique index | Simple and safe at this scale; optimistic locking (`@Version`) also works |
| Holds on titles vs copies | Titles | Fair and flexible; needs the "assign copy on return" step |
| Fines | Calculated at return, stored as rows | Simple; daily accrual would show running fines but costs a batch job |
| Search | DB full-text first | Move to Elasticsearch/OpenSearch when search relevance or volume demands it |
| Policies | Enum per member type | Easy; move to a database table if librarians must change limits without a release |

**Edge cases to mention:** a copy returned that was never checked out (log it, mark available after inspection); a lost book (charge the price, retire the copy, close the loan); a member with a READY hold who also borrows another copy elsewhere (fulfil the hold anyway, release the shelf copy to the next member).

### Before/after: how an answer sounds

**Before**

> "A Book has a boolean isAvailable, and a Member has a list of books."

**After**

> "Book is the title; BookCopy is the physical item with its own state machine. Loans link members to copies, holds link members to titles and form a FIFO queue. Borrowing checks member limits, fines and copy state under a row lock, with a unique index guaranteeing one active loan per copy. Fines and member limits are strategies, so policy changes do not touch the core flow."

### Remember this

**Title vs copy is the key modelling decision. Every copy has a clear state machine, every rule has one home, and the database backs up the most important rule: one active loan per copy.**

### Quick self-check

A member tries to renew a book while another member has a hold on that title. What happens, and why?

*(Answer: The renewal is refused. Renewing would keep a requested title away from the waiting member, so the rule "no renewal when holds exist" gives the copy back to the queue on return.)*
