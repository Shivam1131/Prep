# Java Interview Answers

**Category 4: Modern Java Features (35 Questions)**

# Questions

This set has **35 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

**Version clarification:** Some posts mix feature availability with finalization. Pattern matching for `switch` became permanent in Java 21; unnamed patterns and variables were preview features there. The Foreign Function & Memory API was finalized in Java 22. These distinctions matter when answering version-specific questions. Java 21 language changes (https://docs.oracle.com/en/java/javase/21/language/java-language-changes-release.html), JDK 22 release notes (https://www.oracle.com/java/technologies/javase/22-relnote-issues.html).

## Basic — features and their purpose

**Q1.** Which important features became available between Java 8, Java 11, Java 17, and Java 21? Which have you used?

**Q2.** What are text blocks, and when would you use them instead of ordinary string literals?

**Q3.** What is a Java record? How does it differ from a traditional POJO?

**Q4.** Which fields, constructors, accessors, and methods does Java generate for a record?

**Q5.** When would you choose a record for a DTO, API response, or event message?

**Q6.** What are sealed classes, and what problem do they solve?

**Q7.** How does a sealed class differ from a final class?

**Q8.** What is pattern matching for `instanceof`? How does it simplify type checks and casts?

**Q9.** How does pattern matching improve `switch`?

**Q10.** What are record patterns, and how do they simplify extracting record components?

**Q11.** What are sequenced collections? What problem do they address?

**Q12.** What benefits do sequenced maps provide?

**Q13.** What are virtual threads, and how do they differ from platform threads?

**Q14.** What capabilities did the Java 11 HTTP Client introduce?

**Q15.** Which newer String and File APIs have you used to simplify older Java code?

## Intermediate — implementation and feature selection

**Q16.** Convert a conventional data-carrier class into a record. What boilerplate disappears, and what behavior must you preserve?

**Q17.** Does a record guarantee deep immutability when its components refer to mutable objects?

**Q18.** When should you avoid using a record—for example, for mutable models, inheritance requirements, or lifecycle-driven objects?

**Q19.** Can a record be used as a JPA entity? What language and persistence requirements must you consider?

**Q20.** Given classes `A`, `B`, `C`, and `D`, where `B` and `C` extend `A`, and `D` extends `C`, implement a sealed hierarchy that expresses these relationships.

**Q21.** How would you use sealed classes to represent a restricted set of domain states or outcomes?

**Q22.** Refactor business logic containing repeated type checks and casts using pattern matching.

**Q23.** Demonstrate a record pattern that extracts components from a record and uses them in a `switch`.

**Q24.** What are unnamed patterns and variables? When would ignoring a component or variable improve readability?

**Q25.** Demonstrate accessing the first and last elements and obtaining a reversed view through sequenced collection APIs.

**Q26.** How was random-number generation enhanced in Java 17? When would the additional algorithm choices matter?

## Advanced — adoption, limitations, and migration

**Q27.** Where would virtual threads improve an existing backend application, and where would you avoid them?

**Q28.** Why do virtual threads not eliminate the need for synchronization?

**Q29.** What is virtual-thread pinning in Java 21? How would you identify its effect on an application?

**Q30.** What is the Vector API intended to do? What kinds of computations could benefit from it?

**Q31.** What problems does the Foreign Function & Memory API solve? Describe a practical interaction with native code or memory.

**Q32.** Which garbage-collection improvements would you evaluate when upgrading a Java application, and how would you measure their effect?

**Q33.** How would you refactor a legacy Java 7 or Java 8 application to use Java 17 or later while preserving behavior?

**Q34.** How would you justify a Java-version upgrade to your team? Consider compatibility, maintainability, performance, dependencies, and migration effort.

**Q35.** How would you distinguish finalized, preview, and incubating features when deciding what to adopt in production?

---

# Part 1: Basic — Features and Their Purpose

## Q1. Which important features became available between Java 8, Java 11, Java 17, and Java 21? Which have you used?

Java 8, 11, 17 and 21 are **LTS (Long-Term Support)** releases, the versions most companies run in production. (Java 25, released in September 2025, is the newest LTS.)

### Java 8 (2014): the functional revolution

- **Lambdas, method references, functional interfaces**
- **Stream API**, **Optional**
- **Default and static methods** in interfaces
- New **Date/Time API** (`java.time`)
- `CompletableFuture`, `ConcurrentHashMap` improvements

### Java 9-11 (Java 11 LTS, 2018)

- **Module system** (Java 9, Project Jigsaw)
- **Factory methods for collections:** `List.of`, `Set.of`, `Map.of` (Java 9)
- **JShell**: an interactive Java console (Java 9)
- `Optional.ifPresentOrElse`, `or`, `stream`; `Stream.takeWhile`, `dropWhile`, `iterate` with a condition (Java 9)
- **`var`** for local variables (Java 10)
- **HTTP Client** (`java.net.http`): HTTP/2, async (Java 11)
- **String methods:** `isBlank`, `strip`, `lines`, `repeat` (Java 11)
- `Files.readString`, `Files.writeString` (Java 11)
- Run a single source file: `java Hello.java` (Java 11)

### Java 12-17 (Java 17 LTS, 2021)

- **Switch expressions** with `->` and `yield` (Java 14)
- **Text blocks** (Java 15)
- **Helpful NullPointerExceptions** that name the null variable (Java 14)
- **Records** (Java 16)
- **Pattern matching for `instanceof`** (Java 16)
- `Stream.toList()` (Java 16)
- **Sealed classes** (Java 17)
- New random number generator API (Java 17)
- Strong encapsulation of JDK internals (Java 16/17)
- **ZGC** and **Shenandoah** ready for production (Java 15)

### Java 18-21 (Java 21 LTS, 2023)

- UTF-8 as the default charset (Java 18)
- **Virtual threads** (Project Loom, Java 21)
- **Pattern matching for `switch`** (Java 21)
- **Record patterns** (Java 21)
- **Sequenced collections** (Java 21)
- **Generational ZGC** (Java 21)
- Preview features in 21: string templates (later withdrawn), unnamed patterns and variables, structured concurrency, scoped values

### How to answer "which have you used?"

Give concrete examples from your work, for example:

- "**Records** for DTOs and Kafka event payloads."
- "**Switch expressions and pattern matching** to replace long `if-else instanceof` chains."
- "**Text blocks** for SQL queries and JSON in tests."
- "**Virtual threads** in a Spring Boot 3.2+ service with heavy I/O, using `spring.threads.virtual.enabled=true`."
- "We upgraded from Java 8 to 17 and then 21; the main work was dependency upgrades and the `javax` to `jakarta` change for Spring Boot 3."

## Q2. What are text blocks, and when would you use them instead of ordinary string literals?

### The idea in one line

A **text block** (Java 15) is a **multi-line string** written between **three double quotes** (`"""`). You can paste SQL, JSON, HTML or XML **as it looks**, without `\n`, `+` and escaped quotes.

### Before and after

```java
// Before: hard to read, easy to break
String json = "{\n" +
              "  \"name\": \"Ravi\",\n" +
              "  \"city\": \"Pune\"\n" +
              "}";

// Text block
String json = """
    {
      "name": "Ravi",
      "city": "Pune"
    }
    """;
```

```java
String sql = """
    SELECT o.id, o.amount, c.name
    FROM orders o
    JOIN customer c ON c.id = o.customer_id
    WHERE o.status = 'PAID'
      AND o.created_at >= ?
    ORDER BY o.created_at DESC
    """;
```

### How indentation works

Java removes the **common leading whitespace** (the "incidental" indentation), based on the least-indented line, **including the closing `"""`**. So you can indent the block to match your code and the content still starts at column 0.

### Useful escapes

- `\` at the end of a line: **join** with the next line (no newline added).
- `\s`: a single space that won't be stripped (trailing spaces are removed otherwise).

```java
String oneLine = """
    This is a very long sentence that we want \
    to keep on a single line.""";
```

### When to use them

- **SQL** in repositories (`@Query`) and JDBC code.
- **JSON/XML** payloads in **tests** and mocks.
- **HTML/email templates** (small ones), log messages with several lines.

### Notes

- A text block is just a normal `String`: same type, same String pool behaviour.
- Insert values with **`formatted()`**: `"""...%s...""".formatted(name)`. For SQL, still use **bind parameters (`?`)**, never string formatting, to avoid SQL injection.
- The opening `"""` must be followed by a **line break**.

## Q3. What is a Java record? How does it differ from a traditional POJO?

### The idea in one line

A **record** (Java 16) is a special class for **immutable data carriers**. You declare the fields in one line, and Java generates the constructor, accessors, `equals()`, `hashCode()` and `toString()`.

```java
public record Money(BigDecimal amount, String currency) { }

Money m = new Money(new BigDecimal("100.00"), "INR");
m.amount();                 // accessor (no "get" prefix)
m.equals(new Money(new BigDecimal("100.00"), "INR"));   // true: compares the fields
System.out.println(m);      // Money[amount=100.00, currency=INR]
```

### The equivalent POJO needs about 40 lines

Private final fields, a constructor, getters, `equals()`, `hashCode()` and `toString()`, all written (or generated by Lombok) and maintained by hand.

### Record vs POJO

| Point | Record | Traditional POJO |
|---|---|---|
| Boilerplate | Generated by the compiler | Written by hand or by Lombok |
| Fields | Always `private final` | Any |
| Mutability | **Shallowly immutable** (no setters) | Usually mutable (setters) |
| Inheritance | **Cannot extend** another class (implicitly extends `java.lang.Record`); is implicitly `final` | Can extend and be extended |
| Interfaces | Can implement interfaces | Can implement interfaces |
| Accessor names | `amount()` | `getAmount()` |
| `equals`/`hashCode` | Based on **all** components | Whatever you write |
| Extra instance fields | Not allowed (only static fields) | Allowed |
| No-arg constructor | No (unless you add one that calls the canonical one) | Usually present |
| Meaning | "This is **just data**" | Anything |

### When the difference matters

- Records are ideal for **values**: DTOs, API responses, events, composite map keys, query results.
- POJOs are still needed for **mutable** objects, **JPA entities**, and classes that need inheritance.

## Q4. Which fields, constructors, accessors, and methods does Java generate for a record?

For `public record Employee(String id, String name, double salary) { }` the compiler generates:

**1. Fields:** one **`private final`** field per component: `id`, `name`, `salary`.

**2. Canonical constructor:** takes all components in declaration order and assigns them.

```java
public Employee(String id, String name, double salary) { ... }
```

**3. Accessor methods:** one **public** method per component, with the **same name** as the component (no `get` prefix): `id()`, `name()`, `salary()`.

**4. `equals(Object)`:** true if the other object is the same record type and **all components are equal** (using `equals` for objects and the `compare` methods for primitives).

**5. `hashCode()`:** computed from **all** components.

**6. `toString()`:** `Employee[id=E1, name=Ravi, salary=90000.0]`.

The record class itself is **implicitly `final`** and extends `java.lang.Record`.

### What you can add or customise

```java
public record Employee(String id, String name, double salary) {

    // Compact constructor: validation / normalisation, no parameter list needed
    public Employee {
        Objects.requireNonNull(id, "id is required");
        if (salary < 0) throw new IllegalArgumentException("salary must be >= 0");
        name = name.trim();                        // reassigns the parameter before storing
    }

    // Extra constructor: must call the canonical one
    public Employee(String id, String name) { this(id, name, 0.0); }

    // Extra methods
    public double annualSalary() { return salary * 12; }

    // Static fields and factory methods
    public static final double MIN_WAGE = 15_000;
    public static Employee intern(String id, String name) {
        return new Employee(id, name, MIN_WAGE);
    }

    // You may override accessors, equals, hashCode, toString (keep the contract!)
    // e.g. hide salary
    @Override public String toString() { return "Employee[" + id + "]"; }
}
```

**Not allowed:** extra **instance** fields, `extends`, and setters that change fields (fields are final).

## Q5. When would you choose a record for a DTO, API response, or event message?

### Records fit well when the object is just data that should not change

**1. API request / response DTOs**

```java
public record CreateOrderRequest(@NotBlank String customerId,
                                 @NotEmpty List<@Valid OrderLine> lines) { }

public record OrderResponse(String orderId, String status, BigDecimal total) { }
```

Jackson (2.12+) and Spring Boot support records directly, and Bean Validation annotations work on components.

**2. Event messages (Kafka, RabbitMQ)**

```java
public record OrderPlacedEvent(String eventId, String orderId,
                               BigDecimal amount, Instant occurredAt) { }
```

Events describe something that **already happened**, so they should never change after creation. Records express exactly that.

**3. Query projections**

```java
public record DeptSalary(String department, BigDecimal total) { }

@Query("select new com.shop.DeptSalary(e.department, sum(e.salary)) " +
       "from Employee e group by e.department")
List<DeptSalary> totals();
```

**4. Composite keys and value objects:** `record OrderKey(String tenantId, long orderId)` for maps and caches, `record Money(BigDecimal amount, Currency currency)`.

**5. Method results with several values:** instead of `Object[]` or `Map<String, Object>`.

### Benefits

- **Less code** and fewer bugs (no forgotten field in `equals()`).
- **Immutability:** thread-safe and safe to cache or share.
- **Clear intent:** readers immediately know it's a data carrier.

### When not to use a record

- The object must be **changed over time** (a shopping cart being edited).
- **JPA entities** (Q19).
- You need **inheritance** between DTO types.
- You must hide some fields from `equals`/`toString` (possible by overriding, but it fights the design).
- **Schema evolution in events:** adding a component changes the constructor; plan for compatible JSON handling (ignore unknown fields, give defaults) on the consumer side.

## Q6. What are sealed classes, and what problem do they solve?

### The idea in one line

A **sealed class or interface** (Java 17) lets you say **exactly which classes are allowed to extend or implement it**. Nobody else can.

```java
public sealed interface PaymentResult permits Success, Failure, Pending { }

public record Success(String txnId, BigDecimal amount) implements PaymentResult { }
public record Failure(String code, String reason)    implements PaymentResult { }
public record Pending(String referenceId)            implements PaymentResult { }
```

### The problem it solves

Before Java 17 you had two choices:

- **`final`:** no subclasses at all.
- **Open:** **anyone** can subclass, anywhere.

There was no way to say "these **three** types, and **only** these". That matters when a type models a **fixed set of possibilities**: a payment is a success, a failure or pending; a shape is a circle, rectangle or triangle.

### Benefits

**1. The compiler knows all the cases** -> **exhaustive `switch`** with no `default` needed:

```java
String message = switch (result) {
    case Success s -> "Paid: " + s.txnId();
    case Failure f -> "Failed: " + f.reason();
    case Pending p -> "Waiting for bank: " + p.referenceId();
};   // if someone adds a new permitted type, this switch stops compiling until updated
```

**2. A clear, controlled domain model:** like an enum, but each case can carry **different data**.

**3. Safer libraries:** API authors control the hierarchy, so clients can't add unexpected implementations.

### Rules

- Permitted subclasses must be in the **same module** (or the same package if not using modules).
- Each permitted subclass must be **`final`**, **`sealed`** or **`non-sealed`** (explicitly opening that branch again).
- Records are implicitly `final`, so they fit perfectly.
- If the subclasses are in the **same file**, `permits` can be left out.

## Q7. How does a sealed class differ from a final class?

| Point | `final` class | `sealed` class |
|---|---|---|
| Who can extend it | **Nobody** | **Only** the classes listed in `permits` |
| Number of subclasses | 0 | A fixed, known set |
| Typical use | Complete, closed types (`String`, value objects, utility classes) | A **closed family** of variants (results, states, shapes, commands) |
| Enables exhaustive `switch` over subtypes | Not applicable | **Yes** |
| Rules for children | No children | Each child must be `final`, `sealed` or `non-sealed` |

```java
public final class Money { ... }                       // no subclasses ever

public sealed abstract class Shape permits Circle, Square { ... }
public final class Circle extends Shape { ... }
public final class Square extends Shape { ... }
public class Triangle extends Shape { }                 // compile error: not permitted
```

**In short:** `final` closes the door completely. `sealed` keeps a **guest list**: the class can be extended, but only by the types you name.

## Q8. What is pattern matching for instanceof? How does it simplify type checks and casts?

### The idea in one line

Pattern matching (Java 16) lets you **check the type and declare a typed variable in one step**, so you don't need a separate cast.

```java
// Before: check, then cast (repeating the type)
if (obj instanceof String) {
    String s = (String) obj;
    System.out.println(s.length());
}

// Java 16+
if (obj instanceof String s) {
    System.out.println(s.length());       // s is already a String
}
```

### It works with conditions too

```java
if (obj instanceof String s && !s.isBlank()) {
    process(s);
}

// Negated form: s is in scope after the if, because the if returns otherwise
if (!(obj instanceof Order order)) {
    throw new IllegalArgumentException("Not an order");
}
order.ship();
```

### Cleaner equals()

```java
@Override
public boolean equals(Object o) {
    return o instanceof Point p && x == p.x && y == p.y;
}
```

### Benefits

- **Less code:** no repeated type name, no explicit cast.
- **Fewer bugs:** no risk of checking one type and casting to another.
- **Safer scope:** the variable exists only where the match is known to be true.

**Note:** `obj instanceof String s` is `false` for `null`, so `s` is never null inside the block.

## Q9. How does pattern matching improve switch?

Java 21 made `switch` work with **types and patterns**, not just constants. Combined with **switch expressions** (Java 14) it replaces long `if-else instanceof` chains.

### Before: an if-else chain

```java
String describe(Object o) {
    if (o instanceof Integer i)      return "int " + i;
    else if (o instanceof String s)  return "string of length " + s.length();
    else if (o instanceof List<?> l) return "list of size " + l.size();
    else                             return "unknown";
}
```

### Java 21: switch with type patterns

```java
String describe(Object o) {
    return switch (o) {
        case null                -> "null value";              // null can be handled
        case Integer i when i > 100 -> "big int " + i;         // guard with "when"
        case Integer i           -> "int " + i;
        case String s            -> "string of length " + s.length();
        case List<?> l           -> "list of size " + l.size();
        default                  -> "unknown";
    };
}
```

### What's new

- **Type patterns** in `case` (`case String s`).
- **Guards** with `when` for extra conditions.
- **`case null`**: before Java 21, a `null` switch value always threw `NullPointerException`.
- **Exhaustiveness checks:** with **sealed** types, the compiler knows all cases and no `default` is needed. Adding a new subtype makes non-updated switches **fail to compile**, which is a big safety win.
- **Arrow form (`->`)** has **no fall-through**, so no forgotten `break` bugs.
- **Switch expressions return a value** (`yield` returns a value from a block).

```java
BigDecimal fee = switch (payment) {          // payment is a sealed interface
    case UpiPayment u    -> BigDecimal.ZERO;
    case CardPayment c   -> c.amount().multiply(new BigDecimal("0.02"));
    case NetBanking n    -> new BigDecimal("10");
};
```

**Order matters:** more specific cases must come before general ones (`Integer i when i > 100` before `Integer i`), otherwise the compiler reports a "dominated" case.

## Q10. What are record patterns, and how do they simplify extracting record components?

### The idea in one line

A **record pattern** (Java 21) matches a record **and pulls its components out into variables** in one step, including **nested** records. It's called **deconstruction**.

```java
record Point(int x, int y) { }

// Java 16 type pattern: still need accessors
if (obj instanceof Point p) {
    int sum = p.x() + p.y();
}

// Java 21 record pattern: components extracted directly
if (obj instanceof Point(int x, int y)) {
    int sum = x + y;
}
```

### Nested deconstruction

```java
record Address(String city, String pin) { }
record Customer(String name, Address address) { }

if (obj instanceof Customer(String name, Address(String city, String pin))) {
    System.out.println(name + " lives in " + city);
}
```

### In switch: very readable data processing

```java
sealed interface Shape permits Circle, Rect { }
record Circle(double r) implements Shape { }
record Rect(double w, double h) implements Shape { }

double area(Shape s) {
    return switch (s) {
        case Circle(double r)          -> Math.PI * r * r;
        case Rect(double w, double h)  -> w * h;
    };
}
```

You can use **`var`** for component types: `case Rect(var w, var h) -> w * h;`.

### Benefits

- No accessor calls; the **structure of the data** is visible in the code.
- Works with nesting, guards (`when`) and sealed types (exhaustiveness).
- Great for handling **events, commands, API results and ASTs** in a type-safe way.

## Q11. What are sequenced collections? What problem do they address?

### The problem

Before Java 21, collections **with a defined order** had **no common API** for "first", "last" or "reversed":

| Collection | Get the first element | Get the last element |
|---|---|---|
| `List` | `list.get(0)` | `list.get(list.size() - 1)` |
| `Deque` | `deque.getFirst()` | `deque.getLast()` |
| `SortedSet` | `set.first()` | `set.last()` |
| `LinkedHashSet` | `set.iterator().next()` | **No simple way** (loop to the end) |

Reversing was also inconsistent, and `LinkedHashSet` / `LinkedHashMap` had no reverse view at all.

### The solution (Java 21)

New interfaces: **`SequencedCollection`**, **`SequencedSet`** and **`SequencedMap`**. They are implemented by `List`, `Deque`, `LinkedHashSet`, `SortedSet`, `LinkedHashMap` and `SortedMap`.

```java
interface SequencedCollection<E> extends Collection<E> {
    SequencedCollection<E> reversed();
    void addFirst(E e);
    void addLast(E e);
    E getFirst();
    E getLast();
    E removeFirst();
    E removeLast();
}
```

### Benefits

- **One consistent API** across all ordered collections.
- **Code can accept "any ordered collection"** as a parameter type.
- **`reversed()` returns a view**, not a copy, so it's cheap, and changes show through in both directions.

## Q12. What benefits do sequenced maps provide?

`SequencedMap` (Java 21) gives ordered maps (`LinkedHashMap`, `TreeMap` and other `SortedMap`s) a common set of methods for working with **both ends**:

```java
SequencedMap<String, Integer> scores = new LinkedHashMap<>();
scores.put("Ravi", 80);
scores.put("Anita", 95);
scores.put("Kiran", 70);

scores.firstEntry();               // Ravi=80
scores.lastEntry();                // Kiran=70
scores.pollFirstEntry();           // removes and returns Ravi=80
scores.putFirst("Meera", 88);      // insert at the front (LinkedHashMap)
scores.putLast("Anita", 99);       // move/insert at the end
scores.reversed();                 // reverse-order VIEW of the map

scores.sequencedKeySet();          // ordered key set (with getFirst/getLast/reversed)
scores.sequencedValues();
scores.sequencedEntrySet();
```

### Benefits

- **`LinkedHashMap` finally has easy first/last access.** Before, getting the **last** entry meant iterating over the whole map.
- **Simple LRU/FIFO logic:** `pollFirstEntry()` removes the oldest entry in insertion order.
- **Reverse iteration** without copying: `map.reversed().forEach(...)`.
- **One API** for `LinkedHashMap` and `TreeMap`, so methods can accept `SequencedMap` regardless of the implementation.

**Note:** `putFirst`/`putLast` are supported by `LinkedHashMap` but throw `UnsupportedOperationException` on `TreeMap`/`SortedMap`, because their order comes from sorting, not from insertion position.

## Q13. What are virtual threads, and how do they differ from platform threads?

### The idea in one line

**Virtual threads** (Java 21, Project Loom) are **very lightweight threads managed by the JVM**, not by the operating system. You can have **millions** of them, so you can write simple **blocking, one-thread-per-request** code that still scales like asynchronous code.

### Platform threads (the classic kind)

- Each Java thread is a **wrapper around an OS thread**.
- Each one reserves a large stack (often **1 MB** of address space by default) and is expensive to create and switch.
- A server can realistically run **thousands**, not millions. That's why we use **thread pools**.
- When a platform thread **blocks** (waiting on DB or HTTP), the OS thread sits **idle**, doing nothing.

### Virtual threads

- Run **on top of** a small pool of platform threads called **carrier threads** (by default, one per CPU core, in a `ForkJoinPool`).
- When a virtual thread **blocks on I/O** (socket read, `sleep`, `BlockingQueue.take`, `Lock`), the JVM **unmounts** it: saves its stack to the heap and frees the carrier to run another virtual thread.
- When the I/O completes, it is **mounted** again on any free carrier and continues.
- Creating one costs about as much as creating a small object, and its stack grows as needed.

```java
// One virtual thread per task: 10,000 concurrent blocking calls, no pool tuning
try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 10_000; i++) {
        executor.submit(() -> {
            Thread.sleep(Duration.ofSeconds(1));      // blocking is cheap now
            return callInventoryService();
        });
    }
}   // waits for all tasks to finish

Thread.ofVirtual().start(() -> handle(request));
Thread.startVirtualThread(() -> handle(request));
```

### Comparison

| Point | Platform thread | Virtual thread |
|---|---|---|
| Managed by | Operating system | JVM |
| Memory | ~1 MB stack reserved | A few KB, grows on the heap |
| How many | Thousands | Millions |
| Creation cost | Expensive: pool them | Cheap: **don't pool them**, create one per task |
| Blocking I/O | Wastes an OS thread | Releases the carrier thread |
| Good for | CPU-heavy work, long-running tasks | **Many concurrent I/O-bound tasks** |
| Daemon | Configurable | Always daemon |

**In Spring Boot 3.2+:** `spring.threads.virtual.enabled=true` makes Tomcat and `@Async` run tasks on virtual threads.

**They don't make code faster.** They give **more throughput** for I/O-bound workloads by letting many more tasks wait at the same time. CPU-bound work gets no benefit (see Q27).

## Q14. What capabilities did the Java 11 HTTP Client introduce?

`java.net.http.HttpClient` (incubator in Java 9, standard in **Java 11**) replaced the old, awkward `HttpURLConnection`.

### Capabilities

- **HTTP/2** support (and HTTP/1.1), negotiated automatically.
- **Synchronous** (`send`) and **asynchronous** (`sendAsync`, returning `CompletableFuture`) calls.
- **Builder-style, immutable** objects: `HttpClient`, `HttpRequest`; the client is **thread-safe** and meant to be reused.
- **Body handlers** to read the response as a String, bytes, a file, a stream of lines, or reactively.
- **Timeouts** (connect and per request), **redirect** policies, **proxy** and **authenticator** support, custom `SSLContext`.
- **WebSocket** client.
- Request/response body **streaming** with Reactive Streams (`Flow` API) for large payloads.

### Example

```java
HttpClient client = HttpClient.newBuilder()
    .version(HttpClient.Version.HTTP_2)
    .connectTimeout(Duration.ofSeconds(3))
    .followRedirects(HttpClient.Redirect.NORMAL)
    .build();

HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/orders/42"))
    .header("Accept", "application/json")
    .timeout(Duration.ofSeconds(5))
    .GET()
    .build();

// Synchronous
HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
System.out.println(response.statusCode() + " " + response.body());

// Asynchronous
client.sendAsync(request, HttpResponse.BodyHandlers.ofString())
      .thenApply(HttpResponse::body)
      .thenAccept(System.out::println);

// POST with a JSON body
HttpRequest post = HttpRequest.newBuilder(URI.create("https://api.example.com/orders"))
    .header("Content-Type", "application/json")
    .POST(HttpRequest.BodyPublishers.ofString("""
        {"customerId": "C1", "amount": 499}
        """))
    .build();
```

### In real Spring projects

Spring often wraps an HTTP library through `RestClient` / `WebClient` / Feign. The JDK client is a good choice when you want **no extra dependency**, and it can be used as the underlying engine for Spring's `RestClient` (`JdkClientHttpRequestFactory`).

## Q15. Which newer String and File APIs have you used to simplify older Java code?

### String methods

| Method | Since | What it does | Replaces |
|---|---|---|---|
| `isBlank()` | 11 | True if empty or only whitespace | `s.trim().isEmpty()` |
| `strip()`, `stripLeading()`, `stripTrailing()` | 11 | Unicode-aware trimming | `trim()` (ASCII spaces only) |
| `lines()` | 11 | Stream of lines | `split("\n")` / `BufferedReader` |
| `repeat(n)` | 11 | Repeat a string | Loops with `StringBuilder` |
| `indent(n)` | 12 | Indent each line | Manual loops |
| `transform(f)` | 12 | Apply a function to the string | Wrapping calls |
| `formatted(args)` | 15 | `"Hi %s".formatted(name)` | `String.format(...)` |
| `stripIndent()`, `translateEscapes()` | 15 | Text block helpers | Manual processing |
| `chars()` | 8 | `IntStream` of characters | `toCharArray()` loops |
| `String.join(",", list)` | 8 | Join with a delimiter | `StringBuilder` loops |

```java
if (input == null || input.isBlank()) throw new ValidationException("Name required");
String divider = "-".repeat(40);
long nonEmptyLines = text.lines().filter(l -> !l.isBlank()).count();
String msg = "Order %s total %s".formatted(orderId, total);
```

### File APIs (java.nio.file)

| Method | Since | Use |
|---|---|---|
| `Files.readString(path)` / `Files.writeString(path, text)` | 11 | Read or write a whole small text file in one line |
| `Files.readAllLines(path)` | 7 | All lines into a `List` |
| `Files.lines(path)` | 8 | **Lazy** stream of lines for big files (close it) |
| `Files.newBufferedReader/Writer(path)` | 7 | Buffered I/O with UTF-8 by default |
| `Files.walk(dir)`, `Files.list(dir)`, `Files.find(...)` | 8 | Traverse directories as streams |
| `Files.copy`, `Files.move`, `Files.deleteIfExists`, `Files.createDirectories` | 7 | File operations without manual streams |
| `Files.mismatch(p1, p2)` | 12 | Compare two files |
| `Path.of(...)` | 11 | Create paths (instead of `Paths.get`) |
| `InputStream.transferTo(out)` | 9 | Copy a stream in one call |
| `InputStream.readAllBytes()` | 9 | Read a whole stream |

```java
// Before (Java 6): ~15 lines with BufferedReader, try/finally, close()
String config = Files.readString(Path.of("config/app.json"));

try (Stream<Path> files = Files.walk(Path.of("logs"))) {
    files.filter(p -> p.toString().endsWith(".log"))
         .filter(p -> isOlderThan(p, Duration.ofDays(30)))
         .forEach(this::deleteQuietly);
}
```

**Reminder:** `readString`/`readAllLines` load the **whole file into memory**; use `Files.lines` or a buffered reader for large files. Since Java 18, the default charset is **UTF-8** everywhere, which removes many platform-dependent encoding bugs.

# Part 2: Intermediate — Implementation and Feature Selection

## Q16. Convert a conventional data-carrier class into a record. What boilerplate disappears, and what behavior must you preserve?

### Before: a traditional class

```java
public final class Customer {
    private final String id;
    private final String email;
    private final LocalDate joinedOn;

    public Customer(String id, String email, LocalDate joinedOn) {
        if (id == null || id.isBlank()) throw new IllegalArgumentException("id required");
        this.id = id;
        this.email = email.toLowerCase();
        this.joinedOn = joinedOn;
    }

    public String getId()          { return id; }
    public String getEmail()       { return email; }
    public LocalDate getJoinedOn() { return joinedOn; }

    @Override public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Customer c)) return false;
        return id.equals(c.id) && email.equals(c.email)
            && Objects.equals(joinedOn, c.joinedOn);
    }
    @Override public int hashCode() { return Objects.hash(id, email, joinedOn); }
    @Override public String toString() {
        return "Customer{id=" + id + ", email=" + email + ", joinedOn=" + joinedOn + "}";
    }
}
```

### After: a record

```java
public record Customer(String id, String email, LocalDate joinedOn) {
    public Customer {                                     // compact constructor
        if (id == null || id.isBlank()) throw new IllegalArgumentException("id required");
        email = email.toLowerCase();                      // normalisation kept
    }
}
```

### What disappears

- Field declarations, the constructor's assignments, getters, `equals()`, `hashCode()` and `toString()`.

### Behaviour you must check and preserve

**1. Validation and normalisation:** move it into the **compact constructor** (as above).

**2. Accessor names change:** `getId()` becomes `id()`. This breaks:

- callers in your code (easy to fix),
- **frameworks that look for getters**: older Jackson versions, JSP/EL, some mappers (MapStruct supports records), BeanUtils, template engines. Check them.
- **JSON field names** stay the same with Jackson 2.12+, but verify with a test.

**3. equals/hashCode semantics:** a record uses **all** components. If the old class compared only `id`, the behaviour changes. Either keep that rule by overriding `equals`/`hashCode`, or confirm the new rule is acceptable (it matters for `HashSet`, caches and maps).

**4. `toString()` format changes:** logs, tests or parsers relying on the old text may break. Also check for **sensitive data** now printed by the generated `toString()`.

**5. Mutability:** if anything called setters, records can't support that. Use `withX` methods that return a new record.

**6. Serialization:** Java serialization of records uses the canonical constructor; old serialized data of the class won't deserialize into the record. JSON contracts need a quick compatibility test.

**7. Inheritance:** if the class extended another class or was extended, it can't become a record.

## Q17. Does a record guarantee deep immutability when its components refer to mutable objects?

**No. Records are only shallowly immutable.** The **fields** are final, so a record can't be pointed at **another** object, but the objects it refers to can still be changed if they are mutable.

```java
public record Order(String id, List<String> items) { }

List<String> items = new ArrayList<>(List.of("pen"));
Order order = new Order("O1", items);

items.add("book");                 // changes the order's contents from outside
order.items().add("bag");          // the accessor returns the same mutable list
System.out.println(order.items()); // [pen, book, bag]
```

This can also break `hashCode()`: if the record is a `HashMap` key and its list changes, the key gets "lost" (see Category 2, Q39).

### How to make it effectively deeply immutable

**1. Defensive copies in the compact constructor:**

```java
public record Order(String id, List<String> items) {
    public Order {
        items = List.copyOf(items);      // immutable copy; also rejects null elements
    }
}
```

Now `order.items().add(...)` throws `UnsupportedOperationException`, and the caller's original list is disconnected.

**2. Use immutable component types:** `String`, `BigDecimal`, `LocalDate`, `Instant`, enums, other records, `List.copyOf` / `Map.copyOf`.

**3. Avoid mutable types** like `Date`, arrays, `StringBuilder` or mutable entities as components. For arrays, copy both in the constructor **and** in an overridden accessor:

```java
public record Hash(byte[] value) {
    public Hash { value = value.clone(); }
    @Override public byte[] value() { return value.clone(); }
    // also override equals/hashCode with Arrays.equals/Arrays.hashCode:
    // the generated ones compare array references, not contents
}
```

## Q18. When should you avoid using a record—for example, for mutable models, inheritance requirements, or lifecycle-driven objects?

### Avoid records when

**1. The object's state must change over time**

A shopping cart, an order going through states, a game board. Records have no setters. You'd create a new record for every change, which is fine for small values but awkward for objects that are updated constantly.

**2. You need inheritance**

Records can't extend a class and can't be extended. If you need a base class with shared fields (like `AuditableEntity` with `createdAt` and `updatedBy`), use normal classes. (Records **can** implement interfaces, including sealed ones.)

**3. Lifecycle-driven or framework-managed objects**

- **JPA entities:** need a no-arg constructor, mutable fields, proxies (subclassing) and dirty checking (Q19).
- **Spring beans / services:** they have dependencies and behaviour, not "just data".
- Objects that need **lazy initialisation** or identity-based behaviour.

**4. Identity matters more than value**

Two records with equal data are **equal**. If two objects with identical data must be treated as **different** (two separate customers who happen to share all fields), a record's value-based `equals` is wrong.

**5. You need to hide internal representation**

Every component is exposed through a public accessor and appears in `toString()`. If the internal fields should stay hidden (an encrypted value, a cached computation), a normal class gives better encapsulation.

**6. Very large numbers of fields / optional fields**

A record with 20 components has a huge constructor with no named parameters. A class with a **builder** is easier to use. (Some teams add a builder to records with Lombok `@Builder`, which works.)

**7. Binary compatibility in public libraries**

Adding a component changes the canonical constructor and breaks existing callers. Records in public APIs are harder to evolve than classes with builders.

## Q19. Can a record be used as a JPA entity? What language and persistence requirements must you consider?

**No, not as an `@Entity`.** Records conflict with what JPA requires:

| JPA requirement | Record |
|---|---|
| A **no-arg constructor** (public or protected) | Only the canonical constructor (with all fields) |
| **Non-final** class, so the provider can create **proxies** for lazy loading | Records are implicitly **final** |
| **Mutable fields**: the provider sets fields after loading, and dirty checking updates them | All fields are **final** |
| **Identity-based** equality (an entity is the same row even when its data changes) | Value-based `equals()` on all fields |
| Ability to set a generated `@Id` after `persist()` | The ID would be fixed at construction |

### Where records work well with JPA and Spring Data

**1. Query projections / DTOs**

```java
public record OrderSummary(Long id, String customerName, BigDecimal total) { }

@Query("""
    select new com.shop.OrderSummary(o.id, c.name, o.total)
    from Order o join o.customer c
    where o.status = :status
    """)
List<OrderSummary> findSummaries(@Param("status") Status status);
```

Spring Data JPA also supports **interface-based and class-based (record) projections** directly from derived query methods.

**2. Embeddables (Hibernate 6.2+)**

Records can be used as `@Embeddable` value objects in Hibernate 6.2+ (for example, `Money` or `Address`), because embeddables don't need identity or proxies.

**3. Composite keys:** `@IdClass` with a record works in recent Hibernate versions; check your version.

**4. Spring Data JDBC** and jOOQ handle records more naturally, since they don't use proxies or dirty checking.

**Recommended design:** keep **entities as classes**, and use **records for DTOs, projections, events and value objects** at the boundaries.

## Q20. Given classes A, B, C, and D, where B and C extend A, and D extends C, implement a sealed hierarchy that expresses these relationships.

```
        A  (sealed)
       / \
      B   C  (sealed)
          |
          D
```

### Implementation

```java
public sealed class A permits B, C { }

public final class B extends A { }            // leaf: no further subclasses

public sealed class C extends A permits D { } // C is extended only by D

public final class D extends C { }            // leaf
```

### Rules being applied

- `A` lists its **direct** subclasses only: `B` and `C` (not `D`).
- Every permitted subclass must declare one of: **`final`** (no subclasses), **`sealed`** (its own permitted list) or **`non-sealed`** (open to anyone again).
- `C` has a subclass, so it can't be `final`; making it `sealed ... permits D` keeps the hierarchy closed.
- All classes must be in the **same module**, or the **same package** in an unnamed module.

### Variation: allow anyone to extend C

```java
public non-sealed class C extends A { }      // C's branch is open again
public class D extends C { }                 // allowed; other classes may extend C too
```

### Exhaustive switch over this hierarchy

```java
static String name(A a) {
    return switch (a) {
        case B b -> "B";
        case D d -> "D";       // must come before C, because D is a subtype of C
        case C c -> "C";
        case A x -> "A";       // A is a concrete class, so a plain A instance is possible
    };
}
```

If `A` were **abstract** (or an interface) and `C` too, the `A` and `C` cases could be dropped, and the compiler would check that `B` and `D` cover everything.

## Q21. How would you use sealed classes to represent a restricted set of domain states or outcomes?

### Example 1: payment outcomes, each carrying different data

```java
public sealed interface PaymentOutcome
        permits PaymentOutcome.Approved, PaymentOutcome.Declined, PaymentOutcome.Pending {

    record Approved(String txnId, BigDecimal amount, Instant at)
        implements PaymentOutcome { }
    record Declined(String reasonCode, String message)        implements PaymentOutcome { }
    record Pending(String bankReference, Duration retryAfter)  implements PaymentOutcome { }
}

public ResponseEntity<?> toResponse(PaymentOutcome outcome) {
    return switch (outcome) {
        case PaymentOutcome.Approved a -> ResponseEntity.ok(a);
        case PaymentOutcome.Declined d -> ResponseEntity.unprocessableEntity().body(d);
        case PaymentOutcome.Pending p  -> ResponseEntity.accepted().body(p);
    };     // no default: adding a 4th outcome breaks compilation here until handled
}
```

**Why not an enum?** Enum constants all share the same fields. Here each outcome has **different data**. **Why not exceptions?** A decline is a **normal business result**, not an error, so modelling it as a return value is clearer.

### Example 2: order states with state-specific data

```java
public sealed interface OrderState {
    record Created(Instant at)                          implements OrderState { }
    record Paid(Instant at, String paymentId)           implements OrderState { }
    record Shipped(Instant at, String trackingNo)       implements OrderState { }
    record Cancelled(Instant at, String reason)         implements OrderState { }
}

OrderState next(OrderState current, OrderEvent event) {
    return switch (current) {
        case OrderState.Created c when event instanceof PaymentReceived p ->
                new OrderState.Paid(Instant.now(), p.paymentId());
        case OrderState.Paid p when event instanceof ShipmentCreated s ->
                new OrderState.Shipped(Instant.now(), s.trackingNo());
        case OrderState.Created c when event instanceof CancelRequested r ->
                new OrderState.Cancelled(Instant.now(), r.reason());
        default -> throw new IllegalStateException(
                "Event " + event + " not allowed in state " + current);
    };
}
```

### Benefits

- **Impossible states can't be represented**: a `Shipped` state always has a tracking number.
- **Exhaustive handling** enforced by the compiler.
- **Self-documenting domain model**: all possible outcomes are listed in one place.

This is the Java version of "algebraic data types" (sum types) found in functional languages.

## Q22. Refactor business logic containing repeated type checks and casts using pattern matching.

### Before: if-else chain with casts

```java
public BigDecimal calculateFee(Object payment) {
    if (payment instanceof CardPayment) {
        CardPayment card = (CardPayment) payment;
        if (card.isInternational()) {
            return card.getAmount().multiply(new BigDecimal("0.035"));
        }
        return card.getAmount().multiply(new BigDecimal("0.02"));
    } else if (payment instanceof UpiPayment) {
        return BigDecimal.ZERO;
    } else if (payment instanceof NetBankingPayment) {
        NetBankingPayment nb = (NetBankingPayment) payment;
        return nb.getBank().equals("PARTNER_BANK") ? BigDecimal.ZERO : new BigDecimal("10");
    } else {
        throw new IllegalArgumentException("Unknown payment type: " + payment);
    }
}
```

### Step 1: pattern matching for instanceof (Java 16)

```java
if (payment instanceof CardPayment card) { ... }     // removes the casts
```

### Step 2: sealed types + records + pattern-matching switch (Java 21)

```java
public sealed interface Payment permits CardPayment, UpiPayment, NetBankingPayment { }
public record CardPayment(BigDecimal amount, boolean international) implements Payment { }
public record UpiPayment(BigDecimal amount, String vpa)             implements Payment { }
public record NetBankingPayment(BigDecimal amount, String bank)      implements Payment { }

private static final BigDecimal INTL_RATE = new BigDecimal("0.035");
private static final BigDecimal CARD_RATE = new BigDecimal("0.02");

public BigDecimal calculateFee(Payment payment) {
    return switch (payment) {
        case CardPayment c when c.international() -> c.amount().multiply(INTL_RATE);
        case CardPayment c                        -> c.amount().multiply(CARD_RATE);
        case UpiPayment u                         -> BigDecimal.ZERO;
        case NetBankingPayment n when n.bank().equals("PARTNER_BANK") -> BigDecimal.ZERO;
        case NetBankingPayment n                  -> new BigDecimal("10");
    };
}
```

### What improved

- **No casts**, no repeated type names.
- **Exhaustive:** the `else throw` branch is gone; the compiler guarantees all payment types are handled.
- **Rules are visible at a glance**, including conditions (`when`).
- **The parameter type is `Payment`**, not `Object`, so wrong types are rejected at compile time.

### Design note

Pattern matching is great when the **set of types is fixed** and operations vary (fees, validation, reporting). If **new types are added often** and each type owns its behaviour, plain **polymorphism** (`payment.fee()`) may be the better design. Choose based on which axis changes more.

## Q23. Demonstrate a record pattern that extracts components from a record and uses them in a switch.

```java
// Domain
public record Address(String city, String country) { }
public sealed interface Shipment permits Domestic, International { }
public record Domestic(String orderId, Address to, double weightKg) implements Shipment { }
public record International(String orderId, Address to, double weightKg, boolean express)
        implements Shipment { }

// Shipping cost with record patterns (including a nested pattern for Address)
public BigDecimal shippingCost(Shipment s) {
    return switch (s) {
        case Domestic(var id, Address(var city, var country), var kg) when kg <= 1
                -> new BigDecimal("40");

        case Domestic(var id, Address(var city, var country), var kg)
                -> BigDecimal.valueOf(40 + (kg - 1) * 20);

        case International(var id, Address(var city, var country), var kg, var express)
                when express
                -> BigDecimal.valueOf(1500 + kg * 400);

        case International(var id, Address(var city, var country), var kg, var express)
                -> BigDecimal.valueOf(900 + kg * 250);
    };
}

shippingCost(new Domestic("O1", new Address("Pune", "IN"), 2.5));          // 70.0
shippingCost(new International("O2", new Address("Paris", "FR"), 1, true)); // 1900.0
```

### What the record pattern does

- `Domestic(var id, Address(var city, var country), var kg)` checks that `s` is a `Domestic`, **and** extracts `orderId`, the nested `Address` components and `weightKg` into local variables.
- `var` lets the compiler infer the component types.
- **Guards** (`when kg <= 1`) add extra conditions.
- Because `Shipment` is **sealed**, the switch is **exhaustive** with no `default`.

### Simpler example

```java
record Point(int x, int y) { }

String quadrant(Object o) {
    return switch (o) {
        case Point(int x, int y) when x > 0 && y > 0 -> "Q1";
        case Point(int x, int y) when x < 0 && y > 0 -> "Q2";
        case Point(int x, int y)                     -> "other";
        default                                      -> "not a point";
    };
}
```

Unused components like `id` and `city` above can be replaced by the unnamed pattern `_` in Java 22+ (Q24).

## Q24. What are unnamed patterns and variables? When would ignoring a component or variable improve readability?

### The idea in one line

The **underscore `_`** can be used for a variable or pattern component that you **must declare but don't use**. It was a **preview in Java 21** and became **final in Java 22**.

### Unnamed pattern components

```java
// Without: unused variables add noise
case International(String id, Address(String city, String country), double kg, boolean exp)
        -> handle(country);

// With _ : only the parts that matter have names
case International(_, Address(_, var country), _, _) -> handle(country);
```

### Unnamed variables

```java
// Exception you don't need to inspect
try {
    Integer.parseInt(text);
} catch (NumberFormatException _) {
    return false;
}

// Loop counter you don't use
for (int i = 0, _ = sideEffect(); i < n; i++) { ... }

int total = 0;
for (Order _ : orders) total++;              // only counting

// Lambda parameter you don't need
map.forEach((_, value) -> process(value));

// Result you must receive but ignore
var _ = queue.poll();
```

### Several patterns in one case

```java
return switch (shape) {
    case Circle _, Square _ -> "regular";     // several types, no variables needed
    case Rectangle r        -> "rectangle " + r.w() + "x" + r.h();
};
```

### Why it helps readability

- **Shows intent:** "this value is intentionally ignored", so reviewers don't wonder whether something was forgotten.
- **Removes noise** in nested record patterns, where you often need just one component.
- **Avoids fake names** like `ignored`, `unused`, `e1`.
- Linters stop warning about unused variables.

Note: `_` can be used **many times** in the same scope, and it can't be read: it's not a real variable name.

## Q25. Demonstrate accessing the first and last elements and obtaining a reversed view through sequenced collection APIs.

```java
// List
List<String> steps = new ArrayList<>(List.of("validate", "reserve", "pay", "ship"));
steps.getFirst();                 // "validate"   (before: steps.get(0))
steps.getLast();                  // "ship"       (before: steps.get(steps.size() - 1))
steps.addFirst("authenticate");
steps.removeLast();
List<String> reversed = steps.reversed();     // a VIEW, not a copy
// [pay, reserve, validate, authenticate]

// LinkedHashSet: previously had no easy way to get the last element
LinkedHashSet<String> recentSearches =
    new LinkedHashSet<>(List.of("java", "kafka", "redis"));
recentSearches.getFirst();        // "java"
recentSearches.getLast();         // "redis"
recentSearches.reversed().forEach(System.out::println);   // redis, kafka, java

// Deque
Deque<Integer> deque = new ArrayDeque<>(List.of(1, 2, 3));
deque.reversed().getFirst();      // 3

// TreeSet (SortedSet)
TreeSet<Integer> scores = new TreeSet<>(List.of(40, 90, 70));
scores.getFirst();                // 40
scores.getLast();                 // 90

// LinkedHashMap via SequencedMap
LinkedHashMap<String, Integer> stock = new LinkedHashMap<>();
stock.put("pen", 10); stock.put("book", 5); stock.put("bag", 2);
stock.firstEntry();               // pen=10
stock.lastEntry();                // bag=2
stock.reversed();                 // {bag=2, book=5, pen=10}
stock.sequencedKeySet().getLast(); // "bag"
```

### Things to know

- **`reversed()` is a live view:** changes to the original are visible in the view, and (where supported) changes through the view affect the original.

```java
List<Integer> nums = new ArrayList<>(List.of(1, 2, 3));
List<Integer> rev = nums.reversed();
nums.add(4);
System.out.println(rev);          // [4, 3, 2, 1]
```

- `getFirst()`/`getLast()` on an **empty** collection throw `NoSuchElementException` (unlike `peekFirst()` on a deque, which returns `null`).
- **Unmodifiable** collections (`List.of`) support `getFirst`/`reversed` but throw on `addFirst`/`removeLast`.
- `addFirst`/`addLast` on a `TreeSet` throw `UnsupportedOperationException`: its order is defined by sorting.

## Q26. How was random-number generation enhanced in Java 17? When would the additional algorithm choices matter?

### What changed (JEP 356)

- A new interface **`RandomGenerator`** that all generators implement: `Random`, `ThreadLocalRandom`, `SplittableRandom` and the new algorithms. Code can depend on the interface and switch the algorithm without changes.
- A **`RandomGeneratorFactory`** to choose an algorithm **by name**.
- **New algorithm families**, mainly **LXM** generators (like `L64X128MixRandom`) and Xoshiro/Xoroshiro, with better statistical quality and speed than the old `Random`.
- Special generator types: **splittable** (create independent child generators for parallel work), **jumpable/leapable** (jump far ahead in the sequence to create non-overlapping streams).
- Helpful default methods on the interface, such as `nextInt(origin, bound)` and `doubles()`.

```java
RandomGenerator rng = RandomGenerator.getDefault();           // currently L32X64MixRandom
int dice = rng.nextInt(1, 7);

RandomGenerator fast = RandomGeneratorFactory.of("L64X128MixRandom").create(42L);  // seeded

RandomGenerator.SplittableGenerator root =
    RandomGeneratorFactory.<RandomGenerator.SplittableGenerator>of("L64X256MixRandom")
                          .create();
root.splits(8).forEach(g -> runSimulation(g));               // independent streams per task
```

### When the algorithm choice matters

**1. Simulations, Monte Carlo, games, large-scale testing:** you need **good statistical quality**, **long periods** and **reproducible** results (fixed seeds). The old `Random` has a short period and weaker quality for heavy use.

**2. Parallel computations:** each thread needs its **own independent** generator. Splittable or jumpable generators avoid correlated sequences between threads, and avoid contention on one shared `Random`.

**3. Performance-critical code:** some algorithms are noticeably faster.

### When it doesn't matter

- **Everyday code** (random delays, sampling, shuffling a list): `ThreadLocalRandom.current()` is fine and fast across threads.
- **Security:** none of these are suitable for tokens, passwords, keys or OTPs. Always use **`SecureRandom`** for anything security-related.

```java
SecureRandom secure = new SecureRandom();
byte[] token = new byte[32];
secure.nextBytes(token);           // e.g. a session or reset token
```

# Part 3: Advanced — Adoption, Limitations, and Migration

## Q27. Where would virtual threads improve an existing backend application, and where would you avoid them?

### Where they help: lots of waiting, little CPU

Virtual threads shine when **many requests spend most of their time blocked** on I/O:

- **REST services that call databases and other services** (the typical Spring MVC microservice): each request thread mostly waits on JDBC or HTTP.
- **API gateways / aggregators** that fan out to several downstream services per request.
- **Message consumers** that call external systems for each message.
- **Batch jobs** that make many independent remote calls (fetching prices, sending notifications).
- **Replacing reactive code** (WebFlux) that was written only for scalability: you can go back to simple, readable blocking code with similar throughput.

**What you gain:** the number of concurrent requests is no longer limited by the thread pool size (for example, Tomcat's 200 threads), so throughput rises under I/O-heavy load, and thread-pool tuning becomes much less important.

```properties
# Spring Boot 3.2+ (Java 21)
spring.threads.virtual.enabled=true
```

### Where to avoid them or expect no gain

**1. CPU-bound work** (image processing, encryption, heavy calculations): there's no waiting to hide. The number of cores is the limit. Use a fixed platform-thread pool sized to the cores.

**2. Code that pins carrier threads** (Q29): long blocking operations inside `synchronized` blocks (in Java 21-23) or native calls can block the carrier and reduce throughput.

**3. Heavy use of `ThreadLocal`** with large objects: with millions of virtual threads, per-thread caches multiply memory use. Libraries that cache expensive objects in `ThreadLocal` (thinking threads are pooled and few) behave badly.

**4. When the bottleneck is a limited downstream resource:** virtual threads don't create more DB connections. 10,000 virtual threads competing for a pool of 20 connections just queue up (see Q28).

**5. Already well-tuned reactive code:** rewriting it brings little benefit.

### Adoption approach

1. Upgrade to **Java 21+** and libraries that are **virtual-thread friendly** (recent JDBC drivers, HikariCP, Spring Boot 3.2+).
2. Turn it on in one service, **load test**, and compare throughput, latency and resource use.
3. Check for **pinning** with JFR (`jdk.VirtualThreadPinned` events) and fix hot spots.
4. **Keep limits on scarce resources** with semaphores, bulkheads and connection pools.

## Q28. Why do virtual threads not eliminate the need for synchronization?

Because virtual threads are still **real threads** from the Java language's point of view. Many of them run **at the same time** on different carrier threads (on different CPU cores), and the JVM can switch between them at blocking points. **Shared mutable data** is exposed to exactly the same problems:

- **Race conditions:** two virtual threads doing `count++` on a shared field still lose updates.
- **Visibility:** without `volatile` or locks, one thread may not see another's write.
- **Check-then-act** bugs: "if not exists then insert" still needs atomic operations.

```java
class Counter { int value; }
Counter c = new Counter();

try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 10_000; i++) exec.submit(() -> c.value++);   // race condition
}
System.out.println(c.value);        // usually less than 10,000
```

### What changes and what doesn't

| | Same as before | Changed |
|---|---|---|
| Java Memory Model, happens-before | Yes | No |
| Need for locks, atomics, concurrent collections | Yes | No |
| Cost of blocking while waiting for a lock | | Cheap: a virtual thread waiting on a `ReentrantLock` unmounts and frees the carrier |
| `synchronized` | Still works for correctness | In Java 21-23 a virtual thread **pins** its carrier while blocked inside `synchronized`; fixed in Java 24 |
| Thread pools as a way to **limit** concurrency | | Don't use pools for that; use a **`Semaphore`** |

### Also: limiting concurrency is now your job

With platform threads, a pool of 50 threads **accidentally** limited concurrency to 50. With virtual threads, 10,000 tasks may run at once and overwhelm a database or partner API. Use **semaphores, rate limiters, bulkheads and bounded connection pools** to protect shared resources.

```java
Semaphore partnerApiLimit = new Semaphore(20);

void callPartner() throws InterruptedException {
    partnerApiLimit.acquire();
    try { partnerClient.call(); }
    finally { partnerApiLimit.release(); }
}
```

## Q29. What is virtual-thread pinning in Java 21? How would you identify its effect on an application?

### What pinning is

Normally, when a virtual thread blocks, it **unmounts** from its carrier (platform) thread, so the carrier can run other virtual threads. **Pinning** means the virtual thread **can't unmount**: while it is blocked, it keeps the carrier thread busy.

### When it happens in Java 21

1. Blocking **inside a `synchronized` block or method** (for example, doing a JDBC call or `Thread.sleep` while holding a monitor lock).
2. Blocking inside a **native method** or a foreign function call.

```java
synchronized (this) {
    Thread.sleep(1000);              // virtual thread pins its carrier for 1 second
    repository.save(entity);         // I/O while pinned
}
```

### Why it hurts

There are only a few carriers (one per CPU core by default). If, for example, 8 virtual threads are pinned waiting on slow I/O inside `synchronized` blocks on an 8-core machine, **no other virtual thread can run**. Throughput collapses, latency rises sharply, and in extreme cases the application appears to **hang** (deadlock-like behaviour when the thread holding a needed lock can't get a carrier).

### How to identify it

**1. JDK Flight Recorder (JFR):** the **`jdk.VirtualThreadPinned`** event is recorded when a virtual thread blocks while pinned for longer than a threshold (20 ms by default), with a **stack trace** showing where.

```bash
jcmd <pid> JFR.start duration=120s filename=pinning.jfr
# then open pinning.jfr in JDK Mission Control and look for VirtualThreadPinned events
```

**2. System property (Java 21-23 diagnostics):**

```bash
-Djdk.tracePinnedThreads=full     # prints a stack trace when a pinned thread blocks
```

**3. Symptoms in metrics:** throughput lower than expected under load, low CPU but high latency, and thread dumps (`jcmd <pid> Thread.dump_to_file -format=json dump.json`) showing carrier threads stuck inside `synchronized` code.

### How to fix

- Replace `synchronized` around blocking code with **`ReentrantLock`**, which lets virtual threads unmount while waiting.
- **Move I/O outside** of synchronized sections.
- **Upgrade libraries** (many JDBC drivers and frameworks removed `synchronized` around I/O for Loom).
- **Upgrade the JDK:** **Java 24 (JEP 491)** removed pinning for `synchronized`; native frames can still pin.
- Short `synchronized` blocks with **no blocking inside** are fine; pinning only matters when the thread blocks while pinned.

## Q30. What is the Vector API intended to do? What kinds of computations could benefit from it?

### The idea in one line

The **Vector API** (`jdk.incubator.vector`, an **incubator** module since Java 16 and still incubating in recent releases) lets Java code **explicitly use SIMD instructions**: the CPU's ability to apply **one operation to many numbers at once** (for example, AVX on Intel/AMD and NEON on ARM).

### Why it exists

The JIT compiler already "auto-vectorizes" some simple loops, but only in limited cases, and you can't rely on it. The Vector API lets you write vector code **directly and portably**, and the JIT turns it into the best SIMD instructions available on the running CPU (falling back to scalar code if needed).

### Example: add two float arrays

```java
import jdk.incubator.vector.*;

static final VectorSpecies<Float> SPECIES = FloatVector.SPECIES_PREFERRED;  // e.g. 8 floats

static void add(float[] a, float[] b, float[] out) {
    int i = 0;
    int upper = SPECIES.loopBound(a.length);
    for (; i < upper; i += SPECIES.length()) {
        FloatVector va = FloatVector.fromArray(SPECIES, a, i);
        FloatVector vb = FloatVector.fromArray(SPECIES, b, i);
        va.add(vb).intoArray(out, i);                  // 8 additions in one instruction
    }
    for (; i < a.length; i++) out[i] = a[i] + b[i];    // leftover elements
}
// run with: --add-modules jdk.incubator.vector
```

### Computations that benefit

- **Machine learning / AI:** dot products, matrix multiplication, vector similarity search (embeddings).
- **Image, audio and video processing:** pixel transformations, filters.
- **Scientific and financial computing:** large numeric arrays, risk calculations, simulations.
- **Data processing:** checksums, hashing, compression, encoding/decoding, searching bytes in large buffers, columnar analytics.
- **Cryptography** primitives.

### Not useful for

Typical business code (CRUD, REST, JSON mapping), where the time is spent on I/O and object handling, not tight numeric loops.

**Production note:** because it is still an **incubator** API, it can change between releases and needs `--add-modules`. Most teams use it only in specialised, performance-critical libraries.

## Q31. What problems does the Foreign Function & Memory API solve? Describe a practical interaction with native code or memory.

### The problems with the old ways

**JNI (Java Native Interface)** was the traditional way to call C libraries:

- You had to write **C glue code**, compile it for every platform, and ship native binaries.
- It was **error-prone**: crashes, memory leaks, and no safety checks.
- Hard to maintain and slow to develop.

**Off-heap memory** used `ByteBuffer.allocateDirect` (limited to 2 GB per buffer, freed only by GC, awkward API) or the internal, unsupported **`sun.misc.Unsafe`** (no safety, being removed).

### What the FFM API provides (final in Java 22, JEP 454)

**1. Calling native functions directly from Java**, without writing any C:

- **`Linker`**: links Java code to native functions.
- **`SymbolLookup`**: finds functions in a native library.
- **`FunctionDescriptor`**: describes the C function signature.

**2. Safe off-heap memory:**

- **`MemorySegment`**: a region of memory (on-heap or off-heap) with **bounds checks**.
- **`Arena`**: controls the **lifetime** of memory: when the arena closes, its memory is freed **deterministically** (no waiting for GC), and later access throws an exception instead of crashing.
- **`MemoryLayout`**: describes C structs and arrays.

### Practical example: call C's strlen

```java
import java.lang.foreign.*;
import java.lang.invoke.MethodHandle;

Linker linker = Linker.nativeLinker();
MethodHandle strlen = linker.downcallHandle(
    linker.defaultLookup().find("strlen").orElseThrow(),
    FunctionDescriptor.of(ValueLayout.JAVA_LONG, ValueLayout.ADDRESS));

try (Arena arena = Arena.ofConfined()) {
    MemorySegment cString = arena.allocateFrom("Hello FFM");    // copy into native memory
    long len = (long) strlen.invokeExact(cString);              // 9
}   // native memory freed here
```

### Practical example: large off-heap buffer

```java
try (Arena arena = Arena.ofShared()) {
    MemorySegment buffer = arena.allocate(8L * 500_000_000);    // 4 GB, outside the heap
    for (long i = 0; i < 500_000_000; i++) {
        buffer.setAtIndex(ValueLayout.JAVA_LONG, i, i * 2);
    }
}
```

### Real use cases

- Using **native libraries** without JNI: compression (zstd), databases (RocksDB, SQLite), ML runtimes, GPU libraries, OS system calls.
- **Large off-heap data structures** and caches, without GC pauses, and without the 2 GB `ByteBuffer` limit.
- **Memory-mapped files** for fast access to huge files.
- The **`jextract`** tool generates Java bindings automatically from C header files.

**Note:** native code can still crash the JVM. Since Java 24, calling native code prints warnings unless you allow it with `--enable-native-access`.

## Q32. Which garbage-collection improvements would you evaluate when upgrading a Java application, and how would you measure their effect?

### Improvements worth evaluating (Java 8 -> 17 -> 21+)

| Area | What changed | Why it matters |
|---|---|---|
| **G1 as the default** (Java 9) | Replaced Parallel GC as the default | Lower, more predictable pauses for typical services |
| **G1 improvements** (Java 10-21) | Parallel Full GC, faster region handling, returning unused memory to the OS, lower memory overhead | Fewer long pauses, smaller footprint, better behaviour in containers |
| **ZGC** (production in Java 15, **generational in Java 21**, default in Java 23, the only mode from Java 24) | Mostly concurrent; pauses typically **under 1 ms**, independent of heap size | Low-latency services, very large heaps |
| **Shenandoah** (production in Java 15) | Concurrent compaction, low pauses | Low-latency alternative (availability depends on the JDK vendor) |
| **Container awareness** (Java 10, backported to 8u191) | JVM reads cgroup CPU and memory limits | Correct heap and thread sizing in Kubernetes |
| **`-XX:MaxRAMPercentage`** | Heap sized as a percentage of container memory | Easier, safer container configuration |
| **String deduplication, compact strings** (Java 9) | Strings stored as Latin-1 bytes when possible | Often noticeably lower heap use |
| **Unified GC logging** (Java 9) | `-Xlog:gc*` replaces old flags | Old `-XX:+PrintGCDetails` options no longer work |
| **Removed collectors** | CMS removed in Java 14 | Must move CMS users to G1 or ZGC |

### How to measure the effect

**1. Define goals first:** for example "p99 latency under 200 ms", "throughput of 2,000 requests/second", "heap under 2 GB". Pick the GC that matches: **throughput** (Parallel), **balanced** (G1), or **low latency** (ZGC).

**2. Measure before and after with the same load:**

- A **realistic load test** (Gatling, JMeter, k6) with production-like traffic and data, long enough to reach steady state (including old-generation activity).
- Compare: **p50/p95/p99 latency**, **throughput**, **CPU use**, **memory footprint (RSS)**, **GC pause times and frequency**, allocation rate.

**3. Collect GC evidence:**

```bash
-Xlog:gc*,safepoint:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20m
```

Analyse with **GCeasy**, **GCViewer** or **JDK Mission Control**. Record **JFR** during the test for allocation hot spots and pause details.

**4. Watch production after rollout** with metrics (Micrometer: `jvm.gc.pause`, `jvm.memory.used`), using a **canary** release so you can compare old and new versions side by side.

**5. Change one thing at a time:** first upgrade the JDK with the same GC, then evaluate a different GC, then tune flags. Remove old tuning flags copied from Java 8 days; they often hurt on newer JVMs.

## Q33. How would you refactor a legacy Java 7 or Java 8 application to use Java 17 or later while preserving behavior?

### Phase 1: prepare a safety net

- **Tests first:** make sure there are enough unit and integration tests around critical flows (payments, calculations, integrations). Add **characterization tests** (tests that record current behaviour) where coverage is weak.
- A **baseline** of performance and memory metrics for later comparison.
- **Inventory:** list the frameworks and libraries and their minimum versions for Java 17 support.

### Phase 2: make it compile and run on Java 17 (no refactoring yet)

**1. Upgrade the build tools:** Maven 3.8+ / Gradle 7.3+, `maven-compiler-plugin` with `<release>17</release>`, Surefire, JaCoCo, Lombok, Mockito, ByteBuddy and other bytecode tools.

**2. Upgrade libraries** that break on new JDKs: Spring (5.3+, or Spring Boot 3 / Spring 6 which **requires** Java 17), Hibernate, Jackson, logging, etc.

**3. Fix removed and encapsulated APIs:**

- **Java EE modules removed in Java 11:** JAXB, JAX-WS, `javax.activation`, CORBA. Add them as dependencies (`jakarta.xml.bind-api` and an implementation).
- **Strong encapsulation (Java 16/17):** code or libraries using JDK internals (`sun.misc.*`, reflection into `java.*`) fail with `InaccessibleObjectException`. Upgrade the library; use `--add-opens` only as a temporary workaround.
- Use **`jdeps --jdk-internals`** to find internal API usage, and **`jdeprscan`** for deprecated/removed APIs.

**4. JVM flags:** remove obsolete ones (`-XX:PermSize`, CMS flags, old GC logging flags). The JVM may refuse to start with them.

**5. Run the full test suite** and fix the differences.

### Phase 3: watch for behaviour changes

- **Default GC** changed from Parallel to **G1**: check latency and throughput.
- **Default charset** is **UTF-8** from Java 18: files and string conversions without an explicit charset may behave differently on Windows servers.
- **Locale data** (CLDR became the default in Java 9): date and number formatting can change. Check reports, invoices and parsing of dates.
- **`HashMap` iteration order** can differ: code that accidentally relied on it may break.
- **TLS:** old protocols (TLS 1.0/1.1) and weak ciphers are disabled; old partner systems may fail to connect.
- **Security Manager** is deprecated for removal.

### Phase 4: adopt new features gradually (separate, reviewable changes)

- `var` where it helps readability, **records** for DTOs, **switch expressions**, **text blocks**, **pattern matching**, `List.of`, the `java.net.http` client, `Stream.toList()`.
- Do this **module by module**, with tests, not as one huge commit. Tools like **OpenRewrite** automate many migrations (Java version upgrades, JUnit 4 to 5, `javax` to `jakarta`).

### Phase 5: deploy safely

**Canary** or blue-green deployment, compare metrics with the baseline, and keep a **rollback** path (the old build and JDK image) until the new version is proven.

## Q34. How would you justify a Java-version upgrade to your team? Consider compatibility, maintainability, performance, dependencies, and migration effort.

Frame it as a **business and risk decision**, with evidence, not as "new is better".

### 1. Security and support (usually the strongest argument)

- Old versions stop receiving **free public updates** (vendor support timelines vary). Running unsupported JDKs means **unpatched security vulnerabilities** and audit/compliance findings (important for banking and payment systems).
- Newer TLS, cryptography and security fixes come only in supported versions.

### 2. Dependencies force the move

- **Spring Boot 3 / Spring 6 require Java 17.** Spring Boot 2.x has reached the end of its open-source support. Staying on Java 8 means staying on unsupported framework versions too.
- Many libraries (Hibernate 6, Jakarta EE 10, newer drivers and SDKs) are **dropping Java 8**. Every month on the old version adds to the future upgrade cost.

### 3. Performance and cost

- **Better GCs** (G1 improvements, generational ZGC), **compact strings**, JIT improvements and faster startup often give lower latency and **lower memory and CPU** use with no code changes. That can mean fewer or smaller servers.
- **Virtual threads** (Java 21) can increase throughput for I/O-heavy services.
- Support this with **numbers from a load test** of your own service, not general claims.

### 4. Maintainability and developer productivity

- **Records, switch expressions, text blocks, pattern matching, `var`**: less boilerplate, clearer code, fewer bugs.
- **Helpful NullPointerExceptions** speed up debugging.
- Easier **hiring and retention**: engineers prefer modern stacks.

### 5. Compatibility and migration effort (be honest)

- Show an **assessment**: `jdeps` results, library compatibility list, number of modules, estimated effort per module.
- Identify **risky areas**: internal API use, old libraries without upgrades, `javax` to `jakarta` changes, behaviour changes (charset, locale, TLS).
- Propose an **incremental plan**: pilot with one low-risk service, automate with OpenRewrite, then roll out.

### 6. The cost of waiting

Each skipped version makes the eventual jump **bigger and riskier**. Regular LTS upgrades (8 -> 17 -> 21 -> 25) keep each step manageable.

### Present it as

A short document with: **why now** (security, support end dates, dependency deadlines), **expected benefits** (measured where possible), **costs and risks**, **plan and timeline**, and **rollback strategy**.

## Q35. How would you distinguish finalized, preview, and incubating features when deciding what to adopt in production?

### The three maturity levels

| Level | What it means | How to use it | Production? |
|---|---|---|---|
| **Final (standard)** | Complete, permanent part of the Java SE platform. Fully supported and backward compatible. | Just use it | **Yes** |
| **Preview** | A **fully specified** language or JVM feature that is **not yet permanent**. It may change or be **removed** in the next release based on feedback. | Compile and run with `--enable-preview` (and `--release N`); classes only run on that exact Java version | **Generally no** |
| **Incubator** | An **experimental API** in a `jdk.incubator.*` module. The API may change significantly or be dropped. | `--add-modules jdk.incubator.xyz` | **No** (except carefully isolated, specialist cases) |

### How to tell which is which

- **JEP status and release notes:** each JEP title says "(Preview)", "(Second Preview)", "(Incubator)" or nothing (final). Check the JEP for **the exact release** you use.
- **Compiler behaviour:** preview features **fail to compile** without `--enable-preview`; incubator modules need `--add-modules` and print a warning at startup.
- **Package names:** incubator APIs live in `jdk.incubator.*`.

### Real examples (useful to quote)

- **Pattern matching for switch:** preview in 17-20, **final in 21**.
- **Record patterns:** preview in 19-20, **final in 21**.
- **Virtual threads:** preview in 19-20, **final in 21**.
- **Unnamed variables and patterns (`_`):** preview in 21, **final in 22**.
- **Foreign Function & Memory API:** incubator in 14-16, preview in 19-21, **final in 22**.
- **String templates:** preview in 21 and 22, then **withdrawn** in 23. This shows why preview features are risky.
- **Structured concurrency** and **scoped values:** previews for several releases.
- **Vector API:** still an **incubator** after many releases.

### Decision guidelines for production

- **Adopt final features** freely (after normal testing).
- **Avoid preview features** in production code: they lock you to one exact JDK version, may change syntax, and complicate builds, IDE support and tooling. It's fine to **experiment** with them in prototypes or internal tools to prepare for adoption.
- **Avoid incubator APIs**, unless a specialised, isolated component really needs them and the team accepts rewriting it when the API changes.
- **Use LTS releases** (17, 21, 25) for production, and track features that become final in the next LTS.
- Write the policy down (for example, in the team's engineering standards), so these decisions are consistent across services.
