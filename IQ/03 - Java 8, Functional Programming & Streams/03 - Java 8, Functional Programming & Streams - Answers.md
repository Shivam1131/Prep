# Java Interview Answers

**Category 3: Java 8, Functional Programming & Streams (75 Questions)**

# Questions

This set has **75 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

For coding exercises, use the **Stream API** unless the question asks for a comparison.

## Basic — functional programming and API foundations

**Q1.** Why were lambda expressions introduced in Java? What problems do they solve?

**Q2.** What is a functional interface? Is the `@FunctionalInterface` annotation mandatory?

**Q3.** Can a functional interface contain default and static methods?

**Q4.** Can a lambda expression be used without a functional interface? Explain its target type.

**Q5.** What are `Predicate`, `Function`, `Consumer`, and `Supplier`? Give a practical example of each.

**Q6.** How does a lambda expression differ from an anonymous class?

**Q7.** What is a method reference? What does the `::` operator mean?

**Q8.** Refactor a pre–Java 8 anonymous-class implementation into a lambda expression and, where appropriate, a method reference.

**Q9.** What is the Stream API? How does a stream differ from a collection?

**Q10.** What is the difference between intermediate and terminal operations? Give examples.

**Q11.** How do `filter()` and `map()` differ?

**Q12.** How do `map()` and `flatMap()` differ? Give a practical example.

**Q13.** What does lazy evaluation mean in a stream pipeline?

**Q14.** Can a stream be reused after a terminal operation?

**Q15.** How do `limit()` and `skip()` work?

**Q16.** What problem does `Optional` solve? How does an empty `Optional` differ from a null reference?

**Q17.** What is the difference between `Optional.isPresent()` and `Optional.ifPresent()`?

**Q18.** How do `orElse()` and `orElseGet()` differ?

**Q19.** How do `Date`, `LocalDate`, and `LocalDateTime` differ?

**Q20.** When would you use `ZonedDateTime`?

**Q21.** How would you convert a date string into a `LocalDate`?

**Q22.** What makes the Java date/time API suitable for concurrent use?

**Q23.** Filter even or odd numbers from a list, transform the selected numbers, and calculate their sum.

**Q24.** Remove duplicate numbers from a list and sort the result in ascending or descending order.

**Q25.** Calculate the sum, minimum, maximum, average, and count of a list of numbers.

## Intermediate — operations, collectors, and coding

**Q26.** How do `findFirst()` and `findAny()` differ? When would you choose each?

**Q27.** What is the difference between `forEach()` and `forEachOrdered()`?

**Q28.** What is `peek()` intended for? How would you use it while investigating a stream pipeline?

**Q29.** How does `reduce()` work? Demonstrate it with a numerical aggregation.

**Q30.** How does `collect()` work, and how does it differ from `reduce()`?

**Q31.** What is the difference between `groupingBy()` and `partitioningBy()`?

**Q32.** Where should `Optional` be used in an API, and when should it be avoided—for example, in fields or parameters?

**Q33.** Is `Optional` serializable? What implications does this have for its use?

**Q34.** Find duplicate elements in a list and return each duplicate only once.

**Q35.** Calculate character frequencies in a string and word frequencies in a sentence.

**Q36.** Find the first repeated and first non-repeated character in a string while preserving encounter order.

**Q37.** Find the longest string in a list.

**Q38.** Reverse a string, and separately reverse each word in a sentence while preserving word order.

**Q39.** Determine whether two strings are anagrams.

**Q40.** Remove duplicate characters from a string while preserving their original order.

**Q41.** Sort the characters in a string.

**Q42.** Count vowels and consonants in a string.

**Q43.** Find all numbers in a list whose decimal representation starts with `1`.

**Q44.** Find the nth-highest distinct number in a list. Handle duplicates and insufficient distinct values.

**Q45.** Retrieve the second and third elements of a stream.

**Q46.** Find the common elements between two lists.

**Q47.** Merge two lists or arrays into a sorted result containing unique elements.

**Q48.** Flatten a nested list and remove duplicates from the flattened result.

**Q49.** Partition a list of integers into even and odd numbers.

**Q50.** Filter palindrome words from a list.

**Q51.** Find employees whose salary exceeds a threshold, and retrieve the first matching employee.

**Q52.** Sort employees by salary and then by name using a stream pipeline.

**Q53.** Convert employee names into a comma-separated string.

**Q54.** Find the youngest and oldest employees.

**Q55.** Group employees by department and calculate each department’s employee count and salary statistics.

**Q56.** Find groups of employees who have the same salary.

**Q57.** Partition employees according to whether their salary exceeds a specified threshold.

**Q58.** Convert `List<Employee>` into a map keyed by employee ID. Define how duplicate IDs should be handled.

**Q59.** Group names by their first letter and count the names in each group.

**Q60.** Calculate total revenue per customer or total transaction value per category.

**Q61.** Find employees who joined after a specified date.

## Advanced — nested aggregation, correctness, and performance

**Q62.** Find the highest-paid and lowest-paid employee in each department.

**Q63.** Find the nth-highest-paid employee in each department. Explain how you handle equal salaries.

**Q64.** Find employees whose salary exceeds their own department’s average.

**Q65.** Find the department with the highest average salary and, separately, the department with the most employees.

**Q66.** Group employees by department and then by designation or gender using nested collectors.

**Q67.** Flatten nested employee/project lists and produce a consolidated result.

**Q68.** Find the top three most frequently occurring elements in a list, with an explicit rule for ties.

**Q69.** Implement a custom collector. Explain its supplier, accumulator, combiner, finisher, and characteristics.

**Q70.** How do sequential and parallel streams differ? When should parallel streams be avoided?

**Q71.** A parallel-stream pipeline produces inconsistent results. How would you investigate shared mutable state, side effects, and ordering assumptions?

**Q72.** How would you choose between `parallelStream()` and `ExecutorService` for parallel processing?

**Q73.** How would you process a large dataset using streams without creating excessive intermediate objects or retaining unnecessary results?

**Q74.** How would you compare a stream implementation with a traditional loop for readability, allocation, and execution performance?

**Q75.** Calculate total employee salaries efficiently. Compare a boxed stream, a primitive stream, and sequential versus parallel execution.

---

# Part 1: Basic — Functional Programming and API Foundations

## Q1. Why were lambda expressions introduced in Java? What problems do they solve?

### The idea in one line

A **lambda** is a short way to write **a piece of behaviour (a function) and pass it around like a value**. Java 8 added them to make code **shorter, clearer and easier to run in parallel**.

### Problems before Java 8

**1. Too much boilerplate.** To pass a small piece of logic, you had to write a whole anonymous class:

```java
// Before Java 8: 6 lines to say "compare by name"
Collections.sort(employees, new Comparator<Employee>() {
    @Override
    public int compare(Employee a, Employee b) {
        return a.getName().compareTo(b.getName());
    }
});

// Java 8: one line
employees.sort((a, b) -> a.getName().compareTo(b.getName()));
employees.sort(Comparator.comparing(Employee::getName));    // even clearer
```

**2. No functional style.** You couldn't easily say "filter these, transform those, then sum them". Everything was manual loops with temporary variables.

**3. Hard to use multi-core CPUs.** Writing parallel loops by hand was error-prone. Lambdas made the **Stream API** possible, where `.parallel()` can split work across cores.

**4. Libraries couldn't accept behaviour easily.** APIs like `forEach`, `removeIf`, `computeIfAbsent` and `CompletableFuture.thenApply` all depend on passing behaviour as an argument.

### What lambdas give us

- **Less code, more intent:** the code reads like the requirement.
- **Behaviour as a parameter:** strategies, callbacks and event handlers become one-liners.
- **The foundation** for streams, `Optional`, `CompletableFuture` and the functional interfaces.

```java
// "Names of active customers from Pune, sorted"
List<String> names = customers.stream()
    .filter(c -> c.isActive() && c.getCity().equals("Pune"))
    .map(Customer::getName)
    .sorted()
    .toList();
```

## Q2. What is a functional interface? Is the @FunctionalInterface annotation mandatory?

### The idea in one line

A **functional interface** is an interface with **exactly one abstract method** (a "SAM": Single Abstract Method). A lambda or method reference can be used wherever one is expected.

```java
@FunctionalInterface
public interface DiscountRule {
    BigDecimal apply(BigDecimal price);        // the single abstract method
}

DiscountRule tenPercent = price -> price.multiply(new BigDecimal("0.90"));
tenPercent.apply(new BigDecimal("1000"));    // 900.00
```

Examples from the JDK: `Runnable`, `Callable`, `Comparator`, and everything in `java.util.function` (`Predicate`, `Function`, `Consumer`, `Supplier`).

### What it may also contain

- Any number of **default** methods.
- Any number of **static** methods.
- Abstract methods that just repeat public methods of **`Object`** (like `equals(Object)`); these don't count. That's why `Comparator` is a functional interface even though it declares `equals()`.

### Is @FunctionalInterface mandatory? No

Any interface with one abstract method works with lambdas, with or without the annotation. But it is **recommended**, because:

- The **compiler checks** it: if someone later adds a second abstract method, the build fails immediately instead of breaking every lambda that uses the interface.
- It **documents the intent** for other developers.

```java
@FunctionalInterface
interface Validator {
    boolean validate(String s);
    boolean other(String s);     // compile error: not a functional interface
}
```

## Q3. Can a functional interface contain default and static methods?

**Yes.** Only the number of **abstract** methods is limited (exactly one). Default and static methods are allowed in any number, and they are very useful for **combining** behaviours.

```java
@FunctionalInterface
public interface Validator<T> {
    boolean validate(T value);                              // the one abstract method

    default Validator<T> and(Validator<T> other) {          // default: combine rules
        return v -> this.validate(v) && other.validate(v);
    }

    default Validator<T> negate() {
        return v -> !validate(v);
    }

    static <T> Validator<T> not(Validator<T> v) {           // static: helper/factory
        return v.negate();
    }
}

Validator<String> notBlank = s -> s != null && !s.isBlank();
Validator<String> shortText = s -> s.length() <= 50;
Validator<String> nameRule = notBlank.and(shortText);

nameRule.validate("Ravi");          // true
```

The JDK does exactly this:

- `Predicate`: `and()`, `or()`, `negate()` (defaults), `Predicate.not()` and `isEqual()` (static).
- `Function`: `andThen()`, `compose()` (defaults), `Function.identity()` (static).
- `Comparator`: `reversed()`, `thenComparing()` (defaults), `comparing()`, `naturalOrder()` (static).

## Q4. Can a lambda expression be used without a functional interface? Explain its target type.

**No.** A lambda has **no type of its own**. Java decides its type from the **context** where it is used. That expected type is called the **target type**, and it **must be a functional interface**.

```java
Object o = () -> System.out.println("hi");     // compile error: Object is not functional
var r = () -> System.out.println("hi");        // compile error: no target type for var
```

### The same lambda can become different types

```java
Runnable r = () -> System.out.println("hi");           // target type: Runnable
Callable<String> c = () -> "hi";                       // target type: Callable

Predicate<String> p = s -> s.isEmpty();                // target: Predicate<String>
Function<String, Boolean> f = s -> s.isEmpty();        // target: Function<String, Boolean>
```

The lambda `s -> s.isEmpty()` is the same text in both cases, but it becomes a different object type.

### Where the target type comes from

- **Assignment:** `Predicate<String> p = s -> ...`
- **Method argument:** `list.removeIf(s -> s.isBlank())` (the parameter type is `Predicate<? super E>`)
- **Return statement:** `return s -> s.length();` in a method returning `Function<String, Integer>`
- **Cast:** `Object o = (Runnable) () -> work();`

### How Java checks it

The lambda's parameters and return value must **match the single abstract method** of the target interface. Java also uses the target type to **infer the parameter types**, which is why we can write `s -> s.isEmpty()` without writing `String s`.

**Ambiguity:** when a method is overloaded with two different functional interfaces that both fit (for example, `submit(Runnable)` and `submit(Callable)`), the compiler picks based on whether the lambda returns a value. Sometimes you need a cast to make it clear.

## Q5. What are Predicate, Function, Consumer, and Supplier? Give a practical example of each.

These are the four core functional interfaces in `java.util.function`:

| Interface | Method | Takes | Returns | Think of it as |
|---|---|---|---|---|
| `Predicate<T>` | `test(T)` | T | `boolean` | A **yes/no check** |
| `Function<T, R>` | `apply(T)` | T | R | A **converter** |
| `Consumer<T>` | `accept(T)` | T | nothing | An **action** with side effects |
| `Supplier<T>` | `get()` | nothing | T | A **factory / provider** |

### Predicate: a condition

```java
Predicate<Order> isHighValue = o -> o.getAmount().compareTo(new BigDecimal("10000")) > 0;
Predicate<Order> isPaid = Order::isPaid;

List<Order> toReview = orders.stream().filter(isHighValue.and(isPaid)).toList();
```

### Function: a transformation

```java
Function<Employee, EmployeeDto> toDto = e -> new EmployeeDto(e.getId(), e.getName());
Function<String, String> trim = String::trim;
Function<String, String> clean = trim.andThen(String::toLowerCase);

clean.apply("  Ravi@Mail.COM ");     // "ravi@mail.com"
```

### Consumer: do something with a value

```java
Consumer<Order> sendEmail = o -> emailService.sendConfirmation(o);
Consumer<Order> audit = o -> auditLog.record("ORDER_CREATED", o.getId());

orders.forEach(sendEmail.andThen(audit));
```

### Supplier: provide a value, often lazily

```java
Supplier<String> requestId = () -> UUID.randomUUID().toString();

// Lazy: Log4j2 accepts Suppliers, so the text is built only if debug logging is on
log.debug("Payload: {}", () -> expensiveToString(payload));

Customer c = repo.findById(id)
    .orElseThrow(() -> new CustomerNotFoundException(id));   // Supplier of an exception
```

### Useful related interfaces

- `BiFunction<T, U, R>`, `BiPredicate<T, U>`, `BiConsumer<T, U>`: two inputs (`map.forEach((k, v) -> ...)` uses a `BiConsumer`).
- `UnaryOperator<T>` (T to T) and `BinaryOperator<T>` ((T, T) to T, used by `reduce`).
- Primitive versions like `IntPredicate`, `ToIntFunction`, `IntSupplier` avoid boxing.

## Q6. How does a lambda expression differ from an anonymous class?

| Point | Lambda | Anonymous class |
|---|---|---|
| Can implement | Only a **functional interface** (one abstract method) | Any interface (many methods) or an **abstract/concrete class** |
| Meaning of `this` | The **enclosing** object | The **anonymous class object** itself |
| Own state (fields) | No | Yes, can have fields |
| Variable shadowing | Cannot redeclare a local variable from the enclosing scope | Can declare its own variables with the same names |
| Compiled into | A private method + `invokedynamic` (no extra `.class` file) | A separate class file (`Outer$1.class`) |
| Object creation | Often **reused** (non-capturing lambdas can be a singleton) | A **new object** every time it runs |
| Syntax | Short | Verbose |

### The `this` difference in practice

```java
public class OrderService {
    private final String name = "OrderService";

    void run() {
        Runnable lambda = () -> System.out.println(this.name);   // "OrderService"

        Runnable anon = new Runnable() {
            private final String name = "Anonymous";
            public void run() { System.out.println(this.name); } // "Anonymous"
        };
    }
}
```

### What they share

Both can use local variables from the enclosing method only if they are **final or effectively final** (never reassigned).

```java
int limit = 10;
list.removeIf(x -> x > limit);      // OK
limit = 20;                          // now the lambda above won't compile
```

### When to still use an anonymous class

- The interface has **more than one** abstract method.
- You need to extend an **abstract class** (for example, some older listener adapters).
- You need **state** inside the implementation, or need `this` to refer to the implementation itself.

## Q7. What is a method reference? What does the :: operator mean?

### The idea in one line

A **method reference** is a **shorter lambda** that just calls an existing method. The `::` operator means "**use this method as the implementation**".

```java
names.forEach(name -> System.out.println(name));   // lambda
names.forEach(System.out::println);                // method reference: same thing
```

### The four kinds

| Kind | Syntax | Lambda equivalent |
|---|---|---|
| Static method | `Integer::parseInt` | `s -> Integer.parseInt(s)` |
| Instance method of a **specific object** | `printer::print` | `x -> printer.print(x)` |
| Instance method of an **arbitrary object of a type** | `String::toUpperCase` | `s -> s.toUpperCase()` |
| Constructor | `ArrayList::new` | `() -> new ArrayList<>()` |

### Examples

```java
List<Integer> nums = Stream.of("1", "2", "3").map(Integer::parseInt).toList();   // static

EmailService email = new EmailService();
orders.forEach(email::sendConfirmation);  // specific object

List<String> upper = names.stream().map(String::toUpperCase).toList();  // arbitrary object

Map<String, List<Order>> byCustomer = orders.stream()
    .collect(Collectors.groupingBy(Order::getCustomerId, TreeMap::new,
                                   Collectors.toList()));  // constructor

String[] arr = names.stream().toArray(String[]::new);  // array constructor
```

### The "arbitrary object" kind with two parameters

`String::compareToIgnoreCase` used as a `Comparator<String>` means `(a, b) -> a.compareToIgnoreCase(b)`: the **first** parameter becomes the object the method is called on.

**When to prefer a method reference:** when the lambda only forwards its arguments to one method. If there is extra logic, keep the lambda; it's clearer.

## Q8. Refactor a pre–Java 8 anonymous-class implementation into a lambda expression and, where appropriate, a method reference.

### Example 1: sorting

```java
// Before
Collections.sort(employees, new Comparator<Employee>() {
    @Override
    public int compare(Employee e1, Employee e2) {
        return Double.compare(e1.getSalary(), e2.getSalary());
    }
});

// Lambda
employees.sort((e1, e2) -> Double.compare(e1.getSalary(), e2.getSalary()));

// Method reference via a comparator factory
employees.sort(Comparator.comparingDouble(Employee::getSalary));
```

### Example 2: running a task

```java
// Before
executor.submit(new Runnable() {
    @Override
    public void run() {
        reportService.generateDailyReport();
    }
});

// Lambda
executor.submit(() -> reportService.generateDailyReport());

// Method reference
executor.submit(reportService::generateDailyReport);
```

### Example 3: filtering and transforming a list

```java
// Before
List<String> activeEmails = new ArrayList<>();
for (Customer c : customers) {
    if (c.isActive()) {
        activeEmails.add(c.getEmail().toLowerCase());
    }
}

// Java 8+
List<String> activeEmails = customers.stream()
    .filter(Customer::isActive)
    .map(Customer::getEmail)
    .map(String::toLowerCase)
    .toList();
```

### Example 4: an event listener

```java
// Before
button.addActionListener(new ActionListener() {
    @Override
    public void actionPerformed(ActionEvent e) {
        handleSave(e);
    }
});

// After
button.addActionListener(this::handleSave);
```

### Checklist when refactoring

- The interface must have **one abstract method** (otherwise keep the anonymous class).
- Check for uses of **`this`**: inside the anonymous class it meant the anonymous object; inside a lambda it means the outer object.
- Captured local variables must be **effectively final**.
- Use a method reference only when it is **as clear or clearer** than the lambda.

## Q9. What is the Stream API? How does a stream differ from a collection?

### The idea in one line

A **stream** is a **pipeline for processing data**: take elements from a source, pass them through steps (filter, map, sort), and produce a result. It describes **what** to compute, not **how** to loop.

```java
double avgItSalary = employees.stream()              // source
    .filter(e -> e.department().equals("IT"))        // intermediate step
    .mapToDouble(Employee::salary)                   // intermediate step
    .average()                                       // terminal step: runs the pipeline
    .orElse(0);
```

### Stream vs collection

| Point | Collection | Stream |
|---|---|---|
| Purpose | **Stores** data | **Processes** data |
| Data | Held in memory | Flows through; not stored |
| Evaluation | Elements exist up front (eager) | **Lazy**: nothing runs until a terminal operation |
| Reuse | Read as many times as you like | **Single use**: consumed once |
| Modification | You add/remove elements | Never changes its source; produces a new result |
| Iteration | **External** (you write the loop) | **Internal** (the library loops for you) |
| Size | Finite | Can be **infinite** (`Stream.iterate`, `Stream.generate`) |
| Parallelism | Manual | `.parallel()` / `parallelStream()` |

**Analogy:** a collection is a **DVD** (all the content is stored, and you can replay it). A stream is **live streaming**: data flows past once while you watch.

### Ways to create a stream

```java
list.stream();
Stream.of("a", "b", "c");
Arrays.stream(intArray);                       // IntStream
IntStream.rangeClosed(1, 100);
Files.lines(Path.of("orders.csv"));            // lazily reads lines (close it!)
Stream.iterate(1, n -> n * 2).limit(10);       // infinite, made finite with limit
map.entrySet().stream();
```

## Q10. What is the difference between intermediate and terminal operations? Give examples.

### Intermediate operations

- **Return a new stream**, so you can chain them.
- Are **lazy**: they only **describe** the work. Nothing runs yet.
- Examples: `filter`, `map`, `flatMap`, `distinct`, `sorted`, `limit`, `skip`, `peek`, `mapToInt`, `boxed`, `takeWhile`, `dropWhile`.

Some are **stateful** (they need to see other elements): `sorted`, `distinct`, `limit`, `skip`. Others are **stateless**: `filter`, `map`.

### Terminal operations

- **Start the processing** and produce a **result** or a **side effect**.
- After a terminal operation, the stream is **consumed** and can't be used again.
- Examples: `collect`, `toList`, `forEach`, `reduce`, `count`, `sum`, `min`, `max`, `anyMatch`, `allMatch`, `noneMatch`, `findFirst`, `findAny`, `toArray`.

Some are **short-circuiting**: they can stop early (`anyMatch`, `findFirst`, `limit`).

### Example

```java
List<String> result = Stream.of("pune", "delhi", "goa", "mumbai", "agra")
    .filter(c -> c.length() > 3)        // intermediate (lazy)
    .map(String::toUpperCase)           // intermediate (lazy)
    .sorted()                           // intermediate (stateful)
    .toList();                          // terminal: everything runs now
// [AGRA, DELHI, MUMBAI, PUNE]
```

### Proof that intermediate operations are lazy

```java
Stream<String> s = Stream.of("a", "b").peek(x -> System.out.println("seen " + x));
// nothing printed yet
s.count();    // since Java 9, count() may even skip peek() if the size is already known
s.toList();   // IllegalStateException: stream has already been operated upon or closed
```

## Q11. How do filter() and map() differ?

- **`filter(Predicate)`:** **keeps or drops** elements. The elements themselves don't change. The output can be **smaller** than the input.
- **`map(Function)`:** **transforms** each element into something else (possibly a different type). The output has the **same count** as the input.

```java
List<Employee> emps = ...;

// filter: which employees? (still Employee objects)
List<Employee> seniors = emps.stream()
    .filter(e -> e.age() > 40)
    .toList();

// map: turn each employee into something else (String)
List<String> names = emps.stream()
    .map(Employee::name)
    .toList();

// Together: names of senior employees, uppercase
List<String> seniorNames = emps.stream()
    .filter(e -> e.age() > 40)            // 100 employees -> 30 employees
    .map(e -> e.name().toUpperCase())     // 30 employees  -> 30 names
    .toList();
```

| | `filter` | `map` |
|---|---|---|
| Takes | `Predicate<T>` (returns boolean) | `Function<T, R>` |
| Output type | Same type `T` | New type `R` (can be the same) |
| Output size | Same or fewer | Same |
| Question it answers | "Which ones?" | "Turn each into what?" |

**Tip:** filter **before** map when possible, so you don't transform elements you'll throw away.

## Q12. How do map() and flatMap() differ? Give a practical example.

- **`map`:** one input -> **exactly one** output.
- **`flatMap`:** one input -> **a stream of zero or more** outputs, and all those streams are **flattened** into one stream.

### The problem flatMap solves

```java
record Order(String id, List<String> items) { }

List<Order> orders = List.of(
    new Order("O1", List.of("pen", "book")),
    new Order("O2", List.of("bag")),
    new Order("O3", List.of("pen", "lamp")));

// map: gives a stream of LISTS
List<List<String>> nested = orders.stream()
    .map(Order::items)
    .toList();
// [[pen, book], [bag], [pen, lamp]]

// flatMap: gives a stream of ITEMS
List<String> allItems = orders.stream()
    .flatMap(o -> o.items().stream())
    .toList();
// [pen, book, bag, pen, lamp]

Set<String> uniqueItems = orders.stream()
    .flatMap(o -> o.items().stream())
    .collect(Collectors.toSet());
// [pen, book, bag, lamp]
```

```
map:      [O1, O2, O3]  ->  [ [pen, book], [bag], [pen, lamp] ]
flatMap:  [O1, O2, O3]  ->  [ pen, book, bag, pen, lamp ]
```

### Other practical uses

```java
// Split sentences into words
List<String> words = lines.stream()
    .flatMap(line -> Arrays.stream(line.split("\\s+")))
    .toList();

// Skip empty Optionals (Java 9+)
List<Customer> found = ids.stream()
    .map(repo::findById)          // Stream<Optional<Customer>>
    .flatMap(Optional::stream)    // keep only the present ones
    .toList();
```

**Java 16+ alternative:** `mapMulti` can be faster than `flatMap` when each element produces only a few results, because it doesn't create a small stream for each one.

`Optional` also has `map` and `flatMap` with the same idea: use `flatMap` when your function already returns an `Optional`, to avoid `Optional<Optional<T>>`.

## Q13. What does lazy evaluation mean in a stream pipeline?

### The idea in one line

**Lazy** means the intermediate steps (`filter`, `map`, ...) **do nothing when you write them**. Work starts only when a **terminal operation** asks for a result, and then each element is processed **only as far as needed**.

### Example: watch the order of execution

```java
Stream.of("apple", "banana", "cherry", "date")
    .filter(s -> { System.out.println("filter " + s); return s.length() > 4; })
    .map(s -> { System.out.println("map " + s); return s.toUpperCase(); })
    .findFirst()
    .ifPresent(System.out::println);

// Output:
// filter apple
// map apple
// APPLE
```

Two things to notice:

1. Elements go through the pipeline **one at a time, vertically** (apple goes through filter, then map), not "filter everything, then map everything".
2. `findFirst()` got its answer from the **first** element, so `banana`, `cherry` and `date` were **never touched**.

### Why laziness matters

- **Performance:** no wasted work on elements that aren't needed (short-circuiting with `findFirst`, `anyMatch`, `limit`).
- **No intermediate collections:** no temporary list after `filter` and another after `map`.
- **Infinite streams become usable:**

```java
List<Integer> firstTenEvenSquares = Stream.iterate(1, n -> n + 1)   // infinite
    .map(n -> n * n)
    .filter(n -> n % 2 == 0)
    .limit(10)                                                      // makes it finite
    .toList();
```

- **Large files:** `Files.lines(path)` reads lines only as the pipeline needs them.

### A trap

Forgetting the terminal operation means **nothing happens**:

```java
orders.stream().peek(o -> audit(o));     // no terminal operation: audit() never runs
```

**Exception:** stateful steps like `sorted()` must see **all** elements before passing any on, so they act as a barrier in the middle of the pipeline.

## Q14. Can a stream be reused after a terminal operation?

**No.** A stream can be consumed **only once**. After a terminal operation, using it again throws:

```
java.lang.IllegalStateException: stream has already been operated upon or closed
```

```java
Stream<String> names = employees.stream().map(Employee::name);

long count = names.count();                 // terminal: stream consumed
List<String> list = names.toList();         // IllegalStateException
```

### Why

A stream is not a data container. It is a **one-way pipeline** from a source, like an iterator. Some sources can't be replayed at all (a file being read, a network socket, a generator).

### How to work with the same data more than once

**1. Create a new stream from the source each time:**

```java
long count = employees.stream().count();
double avg = employees.stream().mapToDouble(Employee::salary).average().orElse(0);
```

**2. Use a Supplier that builds the stream:**

```java
Supplier<Stream<Employee>> itStaff =
    () -> employees.stream().filter(e -> e.department().equals("IT"));

long count = itStaff.get().count();
double total = itStaff.get().mapToDouble(Employee::salary).sum();
```

**3. Compute several results in one pass:**

```java
DoubleSummaryStatistics stats = employees.stream()
    .mapToDouble(Employee::salary)
    .summaryStatistics();                  // count, sum, min, max, average together

// Java 12+: two collectors in one pass
var result = employees.stream().collect(Collectors.teeing(
    Collectors.counting(),
    Collectors.averagingDouble(Employee::salary),
    (cnt, avg) -> "count=" + cnt + ", avg=" + avg));
```

**4. Collect into a list first** if the source is expensive to read again (for example, a file or a remote call).

## Q15. How do limit() and skip() work?

- **`limit(n)`:** keep only the **first n** elements, then stop.
- **`skip(n)`:** **throw away** the first n elements and pass on the rest.

```java
List<Integer> nums = List.of(10, 20, 30, 40, 50, 60);

nums.stream().limit(3).toList();          // [10, 20, 30]
nums.stream().skip(2).toList();           // [30, 40, 50, 60]
nums.stream().skip(2).limit(2).toList();  // [30, 40]   (3rd and 4th elements)
```

### Simple in-memory pagination

```java
int page = 2, size = 10;                  // page numbers start at 0
List<Product> pageItems = products.stream()
    .sorted(Comparator.comparing(Product::getName))
    .skip((long) page * size)
    .limit(size)
    .toList();
```

(For a database, page in the **query** instead: `Pageable`, `LIMIT/OFFSET` or keyset pagination. Don't load a whole table and then skip.)

### Behaviour details

- `limit` is **short-circuiting**: it stops pulling elements after n, which makes infinite streams finite.
- Both are **stateful** (they must count elements).
- On **ordered parallel** streams, `limit` and `skip` can be **expensive**, because "the first n" must respect encounter order across threads. If order doesn't matter, call `.unordered()` first.
- `limit(0)` gives an empty stream; skipping more elements than exist also gives an empty stream (no exception).

**Related (Java 9):** `takeWhile(pred)` keeps elements **while** a condition is true, and `dropWhile(pred)` drops them while it's true. Useful for sorted data:

```java
Stream.of(1, 3, 5, 8, 9, 11).takeWhile(n -> n % 2 == 1).toList();   // [1, 3, 5]
```

## Q16. What problem does Optional solve? How does an empty Optional differ from a null reference?

### The problem: null is ambiguous and dangerous

A method returning `null` gives **no hint** that the value may be missing. Callers forget to check, and the program fails later with a **`NullPointerException`**, often far from where the `null` came from.

### What Optional does

`Optional<T>` is a **box that may or may not contain a value**. A method that returns `Optional` **tells the caller clearly**: "this might be empty, deal with it". It also offers methods to handle the empty case cleanly.

```java
public Optional<Customer> findByEmail(String email) { ... }

String city = customerRepo.findByEmail(email)
    .map(Customer::getAddress)
    .map(Address::getCity)
    .orElse("Unknown");
```

Compared with null checks:

```java
String city = "Unknown";
Customer c = repo.findByEmail(email);
if (c != null && c.getAddress() != null && c.getAddress().getCity() != null) {
    city = c.getAddress().getCity();
}
```

### Empty Optional vs null

| | `null` | `Optional.empty()` |
|---|---|---|
| Is it an object? | No: a missing reference | Yes: a real object that holds nothing |
| Calling a method on it | `NullPointerException` | Safe: `isPresent()`, `orElse()`, `map()` |
| Shows "may be absent" in the API | No | **Yes**, in the method signature |
| Forces the caller to think | No | Yes |

```java
Optional<String> empty = Optional.empty();
empty.isPresent();             // false
empty.orElse("default");       // "default"

String s = null;
s.length();                    // NullPointerException
```

### Creating Optionals

```java
Optional.of(value);            // value must NOT be null (throws NPE otherwise)
Optional.ofNullable(value);    // null becomes empty
Optional.empty();
```

**Important:** an `Optional` variable must itself **never be null**. Returning `null` from a method declared to return `Optional` defeats the whole purpose.

## Q17. What is the difference between Optional.isPresent() and Optional.ifPresent()?

- **`isPresent()`** is a **question**: it returns `true` or `false`.
- **`ifPresent(Consumer)`** is an **action**: it **runs your code** with the value only if it exists, and does nothing otherwise.

```java
Optional<Customer> customer = repo.findById(id);

// isPresent: old style, you still need get()
if (customer.isPresent()) {
    sendWelcome(customer.get());
}

// ifPresent: cleaner, no get()
customer.ifPresent(c -> sendWelcome(c));
customer.ifPresent(this::sendWelcome);

// Java 9: handle both cases
customer.ifPresentOrElse(
    this::sendWelcome,
    () -> log.warn("Customer {} not found", id));
```

| | `isPresent()` | `ifPresent(Consumer)` |
|---|---|---|
| Returns | `boolean` | `void` |
| Purpose | Check | Run an action if a value exists |
| Usually paired with | `get()` (easy to misuse) | Nothing else needed |

### Good practice

- Prefer `ifPresent`, `map`, `orElse`, `orElseThrow` over the `isPresent()` + `get()` pattern. That pattern is just a null check in disguise.
- `get()` on an empty Optional throws `NoSuchElementException`. Java 10 added **`orElseThrow()`** (no arguments) as a clearer name for the same thing.
- Java 11 added **`isEmpty()`**, the opposite of `isPresent()`.

## Q18. How do orElse() and orElseGet() differ?

Both return the value if present, otherwise a fallback. The difference is **when the fallback is created**.

- **`orElse(value)`**: the fallback is **always evaluated**, even when the Optional has a value (it's a normal method argument).
- **`orElseGet(supplier)`**: the fallback is created **only if the Optional is empty** (lazy).

```java
Optional<Customer> cached = cache.get(id);       // suppose it IS present

Customer c1 = cached.orElse(loadFromDatabase(id));        // DB call happens anyway!
Customer c2 = cached.orElseGet(() -> loadFromDatabase(id)); // DB call skipped
```

### Proof

```java
String fallback() { System.out.println("fallback called"); return "default"; }

Optional.of("value").orElse(fallback());          // prints "fallback called"
Optional.of("value").orElseGet(this::fallback);   // prints nothing
```

### When to use which

- **`orElse`:** the fallback is a **constant** or already computed: `orElse("Unknown")`, `orElse(0)`, `orElse(Collections.emptyList())`.
- **`orElseGet`:** the fallback is **expensive** or has **side effects**: a DB call, a remote call, creating a large object, generating an ID.

```java
// Real bug: creates a new user record every time, even for existing users
User user = repo.findByEmail(email).orElse(repo.save(new User(email)));

// Correct
User user = repo.findByEmail(email).orElseGet(() -> repo.save(new User(email)));
```

Related: **`orElseThrow(() -> new NotFoundException(id))`** for a missing value that is an error, and **`or(() -> otherOptional)`** (Java 9) to try another source that also returns an Optional.

## Q19. How do Date, LocalDate, and LocalDateTime differ?

| Point | `java.util.Date` (old) | `LocalDate` | `LocalDateTime` |
|---|---|---|---|
| Represents | An **instant** (milliseconds since 1970 UTC), despite the name | A **date only**: 2026-12-07 | Date **and time**, no time zone: 2026-12-07T10:15:30 |
| Mutable? | **Yes** (`setTime()`) | No (immutable) | No (immutable) |
| Thread-safe? | No | Yes | Yes |
| Time zone | Hidden: `toString()` uses the JVM's default zone, causing confusion | None | None |
| API quality | Months start at 0, years offset from 1900, mostly deprecated | Clear: `plusDays`, `getDayOfWeek` | Clear |
| Package | `java.util` | `java.time` (Java 8) | `java.time` |

### Examples

```java
LocalDate dob = LocalDate.of(1995, Month.AUGUST, 15);
LocalDate today = LocalDate.now();
int age = Period.between(dob, today).getYears();
LocalDate dueDate = today.plusDays(30);
boolean isWeekend = today.getDayOfWeek().getValue() >= 6;

LocalDateTime meeting = LocalDateTime.of(2026, 12, 10, 15, 30);
LocalDateTime reminder = meeting.minusMinutes(15);
```

### Which to use

- **`LocalDate`:** birthdays, holidays, due dates, statement dates: anything where the **time of day doesn't matter**.
- **`LocalDateTime`:** a date and time **without a zone**, for example a local appointment shown on a calendar. It is **not** a specific moment worldwide: "10:00" happens at different moments in India and the US.
- **`Instant`:** an exact **moment on the timeline (UTC)**. Best for timestamps in databases, logs and events (`createdAt`).
- **`ZonedDateTime` / `OffsetDateTime`:** a moment **with** a zone or offset (Q20).
- **`Date`:** only for legacy APIs. Convert with `date.toInstant()` and `Date.from(instant)`.

## Q20. When would you use ZonedDateTime?

Use **`ZonedDateTime`** when the **time zone rules** matter: when you need to know the exact moment **and** how it looks in a specific region, including **daylight saving time (DST)** changes.

### Typical uses

**1. Scheduling for users in different regions**

```java
ZonedDateTime meetingIndia = ZonedDateTime.of(
    LocalDateTime.of(2026, 3, 10, 18, 30), ZoneId.of("Asia/Kolkata"));

ZonedDateTime sameMomentInNewYork =
    meetingIndia.withZoneSameInstant(ZoneId.of("America/New_York"));
// 2026-03-10T09:00-04:00[America/New_York]   (DST already started there)
```

**2. "Run at 9 AM local time every day" jobs**, where DST shifts the UTC time twice a year.

**3. Business rules tied to a region:** bank cut-off times ("NEFT cut-off is 6 PM IST"), market opening hours, end-of-day processing in a branch's zone.

**4. Showing timestamps to users** in their own time zone.

### Zone vs offset

- **`ZoneId`** like `"Europe/London"` knows **rules** (DST, historical changes).
- **`ZoneOffset`** like `+05:30` is a fixed number. `OffsetDateTime` uses it.

### Practical guideline

- **Store** moments as **`Instant`** (or `OffsetDateTime`/`TIMESTAMP WITH TIME ZONE` in UTC) in the database.
- **Convert to `ZonedDateTime`** at the edges: when displaying to users or applying regional business rules.
- Store the **user's `ZoneId`** separately if you need to rebuild their local time later.
- Never rely on the **server's default time zone**; pass the zone explicitly. Servers in containers usually run in UTC, and code that works on a laptop in IST breaks there.

## Q21. How would you convert a date string into a LocalDate?

### ISO format (yyyy-MM-dd): no formatter needed

```java
LocalDate d = LocalDate.parse("2026-12-07");
```

### Custom format: use DateTimeFormatter

```java
DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd/MM/yyyy");
LocalDate d = LocalDate.parse("07/12/2026", fmt);          // 2026-12-07

DateTimeFormatter monthName = DateTimeFormatter.ofPattern("dd-MMM-yyyy", Locale.ENGLISH);
LocalDate d2 = LocalDate.parse("07-Dec-2026", monthName);
```

### Handling invalid input

```java
public Optional<LocalDate> parseDate(String text) {
    try {
        return Optional.of(LocalDate.parse(text, fmt));
    } catch (DateTimeParseException e) {
        return Optional.empty();           // or throw a validation error for the API
    }
}
```

### Things to be careful about

- **`yyyy` vs `uuuu`:** with **strict** resolving you must use `uuuu` (year), because `yyyy` means "year of era". For normal parsing, `yyyy` works.
- **Strict validation:** by default, `"31/02/2026"` is silently changed to **28 Feb**. To reject impossible dates:

```java
DateTimeFormatter strict = DateTimeFormatter.ofPattern("dd/MM/uuuu")
                                            .withResolverStyle(ResolverStyle.STRICT);
LocalDate.parse("31/02/2026", strict);     // DateTimeParseException
```

- **`MM` vs `mm`:** `MM` = month, `mm` = minutes. A very common bug.
- **Locale:** month names like "Dec" depend on the locale; set it explicitly.
- **Formatters are immutable and thread-safe**: create them once as `static final` constants (unlike the old `SimpleDateFormat`, which is not thread-safe).
- From a timestamp string with time: `LocalDateTime.parse(...).toLocalDate()`, or `OffsetDateTime.parse("2026-12-07T10:15:30+05:30").toLocalDate()`.

## Q22. What makes the Java date/time API suitable for concurrent use?

### 1. All core types are immutable

`LocalDate`, `LocalDateTime`, `Instant`, `ZonedDateTime`, `Duration`, `Period` and `DateTimeFormatter` **can never change** after creation. Methods like `plusDays()` return a **new object**.

```java
LocalDate start = LocalDate.of(2026, 1, 1);
LocalDate end = start.plusDays(30);      // start is still 2026-01-01
```

Immutable objects can be **shared freely between threads** without any locking, and no thread can ever see a half-updated value.

### 2. Formatters are thread-safe

```java
// Safe to share across all request threads
private static final DateTimeFormatter FMT = DateTimeFormatter.ofPattern("dd-MM-yyyy");
```

### The contrast with the old API

- **`java.util.Date`** is **mutable** (`setTime()`), so a shared `Date` can be changed by another thread.
- **`SimpleDateFormat`** is **not thread-safe**: it keeps internal state while parsing. Sharing one `static` instance across threads gives **wrong dates or exceptions** under load. People worked around it with `ThreadLocal<SimpleDateFormat>` or creating a new one per call.

```java
// Classic production bug (old API)
private static final SimpleDateFormat SDF = new SimpleDateFormat("yyyy-MM-dd");
// two threads calling SDF.parse() at the same time -> corrupted results
```

### 3. Clear, testable "now"

`LocalDate.now(clock)` accepts a **`Clock`**, so you can inject a fixed clock in tests instead of depending on the real system time.

```java
Clock fixed = Clock.fixed(Instant.parse("2026-12-07T00:00:00Z"), ZoneOffset.UTC);
LocalDate today = LocalDate.now(fixed);
```

## Q23. Filter even or odd numbers from a list, transform the selected numbers, and calculate their sum.

```java
List<Integer> nums = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

// Even numbers
List<Integer> evens = nums.stream().filter(n -> n % 2 == 0).toList();  // [2, 4, 6, 8, 10]

// Odd numbers
List<Integer> odds = nums.stream().filter(n -> n % 2 != 0).toList();      // [1, 3, 5, 7, 9]

// Square the even numbers
List<Integer> evenSquares = nums.stream()
    .filter(n -> n % 2 == 0)
    .map(n -> n * n)
    .toList();  // [4, 16, 36, 64, 100]

// Sum of the squares of even numbers
int sum = nums.stream()
    .filter(n -> n % 2 == 0)
    .mapToInt(n -> n * n)          // IntStream: no boxing, has sum()
    .sum();                                                               // 220
```

### Notes

- **Use `n % 2 != 0` for odd numbers**, not `n % 2 == 1`: for **negative** odd numbers `-3 % 2` is `-1`, so `== 1` would miss them.
- `mapToInt(...).sum()` avoids boxing. The alternative `reduce(0, Integer::sum)` works but boxes every value.
- For big values, sum into a `long` to avoid overflow: `.mapToLong(n -> (long) n * n).sum()`.

## Q24. Remove duplicate numbers from a list and sort the result in ascending or descending order.

```java
List<Integer> nums = List.of(5, 3, 9, 3, 1, 5, 7, 9);

// Ascending
List<Integer> asc = nums.stream()
    .distinct()
    .sorted()
    .toList();                                    // [1, 3, 5, 7, 9]

// Descending
List<Integer> desc = nums.stream()
    .distinct()
    .sorted(Comparator.reverseOrder())
    .toList();                                    // [9, 7, 5, 3, 1]
```

### Alternative: TreeSet (removes duplicates and sorts in one step)

```java
List<Integer> asc2 = new ArrayList<>(new TreeSet<>(nums));                // [1, 3, 5, 7, 9]

TreeSet<Integer> set = new TreeSet<>(nums);
List<Integer> desc2 = new ArrayList<>(set.descendingSet());               // [9, 7, 5, 3, 1]
```

### Notes

- `distinct()` uses `equals()`/`hashCode()`; for custom objects make sure they are implemented.
- Doing `distinct()` **before** `sorted()` means sorting fewer elements.
- With primitive arrays: `Arrays.stream(arr).distinct().sorted().toArray()`. For descending order with `int[]`, box first (`.boxed().sorted(Comparator.reverseOrder())`) or sort ascending and reverse.

## Q25. Calculate the sum, minimum, maximum, average, and count of a list of numbers.

### One pass with summaryStatistics (best)

```java
List<Integer> nums = List.of(12, 45, 7, 23, 56, 89, 34);

IntSummaryStatistics stats = nums.stream()
    .mapToInt(Integer::intValue)
    .summaryStatistics();

stats.getSum();        // 266
stats.getMin();        // 7
stats.getMax();        // 89
stats.getAverage();    // 38.0
stats.getCount();      // 7
```

It walks the list **once** and computes all five values together.

### Individually

```java
int sum = nums.stream().mapToInt(Integer::intValue).sum();
int min = nums.stream().mapToInt(Integer::intValue).min().orElseThrow();
int max = nums.stream().max(Integer::compare).orElseThrow();
double avg = nums.stream().mapToInt(Integer::intValue).average().orElse(0.0);
long count = nums.stream().count();
```

### With a collector (useful inside groupingBy)

```java
IntSummaryStatistics s =
        nums.stream().collect(Collectors.summarizingInt(Integer::intValue));
```

### Notes

- `min()`, `max()` and `average()` return **`Optional`** types, because an **empty list** has no minimum. Decide what an empty list should give: a default value, or an exception.
- An empty `IntSummaryStatistics` returns `min = Integer.MAX_VALUE` and `max = Integer.MIN_VALUE`, which can be misleading. Check `getCount() > 0` first.
- `getSum()` on `IntSummaryStatistics` returns a **`long`**, so it doesn't overflow for normal lists.
- For **money**, use `BigDecimal` with `reduce(BigDecimal.ZERO, BigDecimal::add)`, not `double`.

# Part 2: Intermediate — Operations, Collectors, and Coding

## Q26. How do findFirst() and findAny() differ? When would you choose each?

- **`findFirst()`:** returns the **first** element in the stream's **encounter order** (for example, list order). Always the same result.
- **`findAny()`:** returns **any** element. In a sequential stream it usually returns the first, but this is **not guaranteed**. In a **parallel** stream it returns whichever element a thread finds first.

Both return an `Optional` and are **short-circuiting** (they stop as soon as they have a result).

```java
List<Integer> nums = List.of(4, 7, 10, 13, 16);

nums.stream().filter(n -> n > 5).findFirst();             // Optional[7], always
nums.parallelStream().filter(n -> n > 5).findAny();       // could be 7, 10, 13 or 16
```

### When to choose

| Use | When |
|---|---|
| `findFirst()` | The order matters: "the **earliest** order", "the first matching rule in priority order" |
| `findAny()` | Any match is fine: "is there **some** available driver?", "give me any free slot" |

### Why findAny exists

In **parallel** streams, `findFirst()` must coordinate across threads to respect order, which costs performance. `findAny()` can return the moment **any** thread finds a match. In sequential streams the difference is negligible.

**Tip:** if you only need to know **whether** a match exists, use `anyMatch()` instead; it returns a `boolean` directly.

## Q27. What is the difference between forEach() and forEachOrdered()?

- **`forEach()`:** runs the action for each element, but in a **parallel** stream, the order is **not guaranteed**.
- **`forEachOrdered()`:** runs the action in the stream's **encounter order**, even in a parallel stream.

```java
List<Integer> nums = List.of(1, 2, 3, 4, 5, 6, 7, 8);

nums.parallelStream().forEach(n -> System.out.print(n + " "));
// e.g. 6 5 8 7 2 1 4 3   (random)

nums.parallelStream().forEachOrdered(n -> System.out.print(n + " "));
// 1 2 3 4 5 6 7 8         (always)
```

In a **sequential** stream both behave the same.

### Trade-off

`forEachOrdered` on a parallel stream forces the threads to **wait for each other** to keep the order, which removes much of the parallel benefit for that step. (The earlier steps like `map` can still run in parallel.)

### Good practice

- Both are for **side effects** (printing, sending, writing). If you are building a result, use **`collect()`** or **`toList()`** instead. They keep order correctly and are thread-safe.

```java
// Bad: shared mutable list from a parallel stream (race condition)
List<String> out = new ArrayList<>();
names.parallelStream().forEach(out::add);       // may lose elements or throw

// Good
List<String> out2 = names.parallelStream().map(String::trim).toList();
```

- `Iterable.forEach` (on a list) is not the same as `Stream.forEach`; the list version always follows list order.

## Q28. What is peek() intended for? How would you use it while investigating a stream pipeline?

### What it's for

`peek(Consumer)` is an **intermediate** operation that lets you **look at each element as it flows past**, without changing it. The Javadoc says it exists **mainly for debugging**.

```java
List<String> result = Stream.of("pune", "goa", "delhi", "agra")
    .peek(s -> System.out.println("source:   " + s))
    .filter(s -> s.length() > 3)
    .peek(s -> System.out.println("filtered: " + s))
    .map(String::toUpperCase)
    .peek(s -> System.out.println("mapped:   " + s))
    .toList();
```

Output shows how each element moves through the steps (one element at a time):

```
source:   pune
filtered: pune
mapped:   PUNE
source:   goa
source:   delhi
filtered: delhi
mapped:   DELHI
...
```

### Using it to investigate

- **"Why is this element missing?"** Put a `peek` before and after each `filter` to see where it disappears.
- **"Why is the output wrong?"** Log values after each `map`.
- **Use a logger at DEBUG level** rather than `System.out`, and remove the peeks after debugging.

```java
.peek(o -> log.debug("after status filter: {}", o.getId()))
```

### Cautions

- **It's lazy:** without a terminal operation, `peek` never runs.
- **It may be skipped:** since Java 9, `count()` can skip the whole pipeline if the size is known from the source, so `peek` doesn't run. Short-circuiting operations also mean `peek` doesn't see every element.
- **Don't use it for business logic** (changing elements, saving to the DB, sending messages). Whether and how often it runs depends on the pipeline. Use `map` for transformations and `forEach` for side effects at the end.
- In an IDE, the **Stream Debugger** (IntelliJ "Trace Current Stream Chain") shows the same information visually without code changes.

## Q29. How does reduce() work? Demonstrate it with a numerical aggregation.

### The idea in one line

**`reduce`** combines all elements into **one value** by applying a function **repeatedly**: take a running result and the next element, produce a new running result.

```
[3, 5, 2, 8]  with (a, b) -> a + b, starting at 0

0 + 3 = 3
3 + 5 = 8
8 + 2 = 10
10 + 8 = 18   -> result
```

### The three forms

**1. With identity (starting value): returns a value**

```java
List<Integer> nums = List.of(3, 5, 2, 8);

int sum = nums.stream().reduce(0, (a, b) -> a + b);          // 18
int sum2 = nums.stream().reduce(0, Integer::sum);             // 18
int product = nums.stream().reduce(1, (a, b) -> a * b);       // 240
```

**2. Without identity: returns an Optional (the stream could be empty)**

```java
Optional<Integer> max = nums.stream().reduce(Integer::max);   // Optional[8]
Optional<Integer> none = Stream.<Integer>empty().reduce(Integer::sum);   // Optional.empty
```

**3. With identity, accumulator and combiner: when the result type differs from the element type**

```java
// Total order value: elements are Orders, result is BigDecimal
BigDecimal total = orders.stream().reduce(
    BigDecimal.ZERO,                                   // identity
    (subtotal, order) -> subtotal.add(order.amount()), // accumulator
    BigDecimal::add);                                  // combiner (merges parallel parts)
```

Simpler and clearer for the same result: `orders.stream().map(Order::amount).reduce(BigDecimal.ZERO, BigDecimal::add)`.

### Rules for correct results

- The **identity** must be truly neutral: `0` for sum, `1` for product, an empty string for concatenation. Using `10` as the identity for a sum would add 10 **once per parallel chunk**.
- The function must be **associative**: `(a + b) + c == a + (b + c)`, so parallel streams can combine partial results in any grouping. Subtraction is **not** associative, so `reduce(0, (a, b) -> a - b)` gives different answers in parallel.
- The function must be **stateless** and have no side effects.

**Prefer specialised methods when they exist:** `mapToInt(...).sum()`, `max()`, `count()`, and `collect(Collectors.joining())` for strings (reducing strings with `+` is O(n^2)).

## Q30. How does collect() work, and how does it differ from reduce()?

### collect: mutable reduction

`collect()` builds the result by **adding elements into a mutable container** (a list, map, `StringBuilder`). It uses a **`Collector`**, which describes four things:

1. **supplier:** create a new empty container (`ArrayList::new`)
2. **accumulator:** add one element to a container (`List::add`)
3. **combiner:** merge two containers (needed for parallel streams)
4. **finisher:** optional final conversion (for example, make it unmodifiable)

```java
// Explicit three-argument form
ArrayList<String> names = employees.stream()
    .map(Employee::name)
    .collect(ArrayList::new, ArrayList::add, ArrayList::addAll);

// Usually you use ready-made collectors
List<String> list = stream.collect(Collectors.toList());
Map<String, List<Employee>> byDept =
        stream.collect(Collectors.groupingBy(Employee::department));
String csv = stream.collect(Collectors.joining(", "));
```

### reduce: immutable reduction

`reduce()` combines values by **creating a new value** each step (`a + b` produces a new number). It's meant for **immutable** results like numbers or `BigDecimal`.

### Why not use reduce to build a list?

```java
// Wrong: creates a new list at every step, O(n^2), and broken in parallel
List<String> bad = names.stream().reduce(new ArrayList<>(),
    (acc, n) -> { acc.add(n); return acc; },  // mutates the identity: wrong in parallel
    (a, b) -> { a.addAll(b); return a; });
```

In a parallel stream, the **same identity list** would be shared and changed by several threads, giving corrupted results. `collect` gives **each thread its own container** (via the supplier) and merges them safely.

| | `reduce` | `collect` |
|---|---|---|
| Style | Immutable: produces a new value each step | Mutable: adds into a container |
| Best for | Numbers, `BigDecimal`, combining immutable values | Lists, sets, maps, strings, grouping |
| Parallel safety | Needs associative, side-effect-free functions | Built in: separate containers + combiner |
| Typical calls | `reduce(0, Integer::sum)` | `toList()`, `groupingBy`, `joining` |

## Q31. What is the difference between groupingBy() and partitioningBy()?

- **`groupingBy(classifier)`:** splits elements into **any number of groups**, keyed by whatever the function returns. Result: `Map<K, List<T>>`.
- **`partitioningBy(predicate)`:** splits elements into **exactly two groups**, `true` and `false`. Result: `Map<Boolean, List<T>>`.

```java
// groupingBy: one group per department
Map<String, List<Employee>> byDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::department));
// {IT=[...], HR=[...], Finance=[...]}

// partitioningBy: two groups
Map<Boolean, List<Employee>> highEarners = employees.stream()
    .collect(Collectors.partitioningBy(e -> e.salary() > 80_000));
// {false=[...], true=[...]}
```

### Key differences

| | `groupingBy` | `partitioningBy` |
|---|---|---|
| Input | `Function<T, K>` (classifier) | `Predicate<T>` |
| Number of groups | As many as distinct keys | Always 2 |
| Empty groups | **Absent**: keys appear only if some element has them | **Both keys always present**, even if a list is empty |
| Map type | `HashMap` by default (can choose another) | Special 2-entry map |

### Both accept a downstream collector

```java
Map<String, Long> countByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::department, Collectors.counting()));

Map<Boolean, Double> avgByAbove40 = employees.stream()
    .collect(Collectors.partitioningBy(e -> e.age() > 40,
             Collectors.averagingDouble(Employee::salary)));

// Sorted keys for reports
Map<String, Long> sorted = employees.stream()
    .collect(Collectors.groupingBy(Employee::department, TreeMap::new,
                                   Collectors.counting()));
```

**Choose `partitioningBy`** for a yes/no split; it's clearer and guarantees both keys exist, so `result.get(true)` never returns `null`.

## Q32. Where should Optional be used in an API, and when should it be avoided—for example, in fields or parameters?

### Use Optional for

**Method return values** where "no result" is a normal outcome:

```java
Optional<Customer> findByEmail(String email);
Optional<Discount> bestDiscountFor(Cart cart);
```

This is what `Optional` was designed for: making "might be missing" visible in the return type.

### Avoid Optional for

**1. Fields**

```java
class Customer {
    private Optional<String> middleName;     // avoid
    private String middleName;               // nullable field is fine
    public Optional<String> getMiddleName() { return Optional.ofNullable(middleName); }
}
```

Reasons: `Optional` is **not `Serializable`** (Q33), it adds an extra object per field, and frameworks like JPA and older Jackson versions don't handle it well.

**2. Method parameters**

```java
void sendInvoice(Order o, Optional<String> email);    // avoid: callers must wrap values
                                                      // and can still pass null!

void sendInvoice(Order o);                            // better: overloads
void sendInvoice(Order o, String email);
```

**3. Collections**

Return an **empty collection**, not `Optional<List<T>>`. An empty list already means "nothing".

```java
List<Order> findOrders(String customerId);            // return List.of() when none
```

**4. Inside collections or map values:** `List<Optional<T>>` or `Map<K, Optional<V>>` is confusing; filter out the empty ones or leave the key out.

**5. Performance-critical code:** each `Optional` is an extra object (the JIT often removes it, but not always).

**6. Just to avoid a simple null check inside one method:** `Optional.ofNullable(x).ifPresent(...)` instead of `if (x != null)` adds noise.

### Other rules

- **Never return `null`** from a method declared to return `Optional`.
- Avoid `get()`; use `orElse`, `orElseGet`, `orElseThrow`, `map`, `ifPresent`.
- Use `OptionalInt`, `OptionalLong`, `OptionalDouble` for primitives.

## Q33. Is Optional serializable? What implications does this have for its use?

**No.** `Optional` does **not** implement `Serializable`. This was a **deliberate decision** by the Java designers, because `Optional` was intended only as a **return type**, not as something stored in objects.

### Implications

**1. Fields of type Optional break Java serialization**

```java
public class Customer implements Serializable {
    private Optional<String> nickname;       // NotSerializableException when serialized
}
```

This affects anything relying on Java serialization: HTTP session replication, some distributed caches, RMI, older messaging systems.

**2. JSON frameworks need extra support**

Jackson needs the `jdk8` module (`jackson-datatype-jdk8`, included by default in Spring Boot) to read and write `Optional` fields properly. Without it you get odd JSON like `{"present": true}`.

**3. JPA entities**

JPA providers don't map `Optional` fields. Keep the field as a plain nullable type and return `Optional` from the getter if you like.

### The recommended pattern

```java
public class Customer implements Serializable {
    private String nickname;                              // plain, nullable, serializable

    public Optional<String> getNickname() {  // Optional only at the API surface
        return Optional.ofNullable(nickname);
    }
}
```

## Q34. Find duplicate elements in a list and return each duplicate only once.

```java
List<Integer> nums = List.of(4, 7, 2, 4, 9, 7, 4, 1);
```

### Approach 1: Set.add() returns false for a repeat (single pass)

```java
Set<Integer> seen = new HashSet<>();
Set<Integer> duplicates = nums.stream()
    .filter(n -> !seen.add(n))                     // add() fails -> already seen
    .collect(Collectors.toCollection(LinkedHashSet::new));
// [4, 7]
```

Note: this uses an external mutable set, so it must run **sequentially** (not with `parallelStream()`).

### Approach 2: count, then keep counts > 1 (pure, works in parallel)

```java
List<Integer> duplicates = nums.stream()
    .collect(Collectors.groupingBy(Function.identity(), LinkedHashMap::new,
                                   Collectors.counting()))
    .entrySet().stream()
    .filter(e -> e.getValue() > 1)
    .map(Map.Entry::getKey)
    .toList();
// [4, 7]   (LinkedHashMap keeps first-appearance order)
```

### Approach 3: Collections.frequency (simple but O(n^2))

```java
List<Integer> dup = nums.stream()
    .filter(n -> Collections.frequency(nums, n) > 1)
    .distinct()
    .toList();
```

Fine for tiny lists only.

**Complexity:** approaches 1 and 2 are **O(n)** time and O(n) extra space.

## Q35. Calculate character frequencies in a string and word frequencies in a sentence.

### Character frequency

```java
String text = "programming";

Map<Character, Long> charFreq = text.chars()
    .mapToObj(c -> (char) c)
    .collect(Collectors.groupingBy(Function.identity(), LinkedHashMap::new,
                                   Collectors.counting()));
// {p=1, r=2, o=1, g=2, a=1, m=2, i=1, n=1}
```

Variations:

```java
text.toLowerCase().chars()
    .filter(Character::isLetter)                 // ignore spaces, digits, punctuation
    ...
```

Using `TreeMap::new` instead of `LinkedHashMap::new` gives alphabetical order.

### Word frequency

```java
String sentence = "the cat and the hat and the bat";

Map<String, Long> wordFreq = Arrays.stream(sentence.toLowerCase().split("\\W+"))
    .filter(w -> !w.isBlank())
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
// {the=3, and=2, cat=1, hat=1, bat=1}
```

`split("\\W+")` splits on any run of non-word characters, so punctuation and multiple spaces are handled.

### Most frequent word

```java
Map.Entry<String, Long> top = wordFreq.entrySet().stream()
    .max(Map.Entry.comparingByValue())
    .orElseThrow();                              // the=3
```

### Non-stream version (useful to mention for performance)

```java
int[] counts = new int[26];
for (char c : text.toCharArray()) {
    if (c >= 'a' && c <= 'z') counts[c - 'a']++;
}
```

An array of 26 counters is faster than a `Map<Character, Long>` (no boxing), when the input is known to be lowercase English letters.

## Q36. Find the first repeated and first non-repeated character in a string while preserving encounter order.

```java
String s = "swiss";
```

### First non-repeated character

Count with a **`LinkedHashMap`** (keeps the original order), then pick the first count of 1:

```java
Optional<Character> firstUnique = s.chars()
    .mapToObj(c -> (char) c)
    .collect(Collectors.groupingBy(Function.identity(), LinkedHashMap::new,
                                   Collectors.counting()))
    .entrySet().stream()
    .filter(e -> e.getValue() == 1)
    .map(Map.Entry::getKey)
    .findFirst();
// Optional[w]
```

### First repeated character

"First repeated" usually means **the first character whose second occurrence comes earliest** while scanning:

```java
Set<Character> seen = new HashSet<>();
Optional<Character> firstRepeat = s.chars()
    .mapToObj(c -> (char) c)
    .filter(c -> !seen.add(c))                 // add() fails on the 2nd occurrence
    .findFirst();
// Optional[s]   ("s" at index 3 is the first repeat seen)
```

If instead it means **"the first character (by first position) that appears more than once"**, use the counting map and filter `count > 1`. The two definitions can differ: for `"abba"`, the scanning approach gives `b` (its second occurrence comes first), while the first-position approach gives `a`. Clarify the definition with the interviewer.

### Plain loop version (O(n), clear for interviews)

```java
public static Character firstNonRepeated(String s) {
    Map<Character, Integer> counts = new LinkedHashMap<>();
    for (char c : s.toCharArray()) counts.merge(c, 1, Integer::sum);
    for (Map.Entry<Character, Integer> e : counts.entrySet()) {
        if (e.getValue() == 1) return e.getKey();
    }
    return null;          // none found
}
```

**Edge cases:** empty string, all characters repeated (return empty/`null`), case sensitivity (`"Aa"`), spaces.

## Q37. Find the longest string in a list.

```java
List<String> words = List.of("java", "stream", "lambda", "optional", "api");

Optional<String> longest = words.stream()
    .max(Comparator.comparingInt(String::length));
// Optional[optional]
```

### Handling ties

When several strings share the maximum length, `max` (in a sequential stream) keeps the **first** one it met. That is an implementation detail, so if the rule matters, make it explicit with a tie-breaker:

```java
// Longest, and alphabetically first among equals
Optional<String> longest = words.stream()
    .max(Comparator.comparingInt(String::length)
                   .thenComparing(Comparator.reverseOrder()));
```

### All strings with the maximum length

```java
int maxLen = words.stream().mapToInt(String::length).max().orElse(0);
List<String> allLongest = words.stream().filter(w -> w.length() == maxLen).toList();
```

Or in one pass, group by length and take the largest key:

```java
List<String> allLongest2 = words.stream()
    .collect(Collectors.groupingBy(String::length, TreeMap::new, Collectors.toList()))
    .lastEntry().getValue();
```

### Edge cases

- **Empty list:** `max` returns `Optional.empty()`; decide whether to return a default or throw.
- **Null elements:** `String::length` throws `NullPointerException`; filter them out first with `.filter(Objects::nonNull)`.

## Q38. Reverse a string, and separately reverse each word in a sentence while preserving word order.

### 1. Reverse the whole string

```java
String s = "hello world";

String r1 = new StringBuilder(s).reverse().toString();         // "dlrow olleh"

// With streams (for practice; StringBuilder is simpler and faster)
String r2 = IntStream.range(0, s.length())
    .mapToObj(i -> String.valueOf(s.charAt(s.length() - 1 - i)))
    .collect(Collectors.joining());                              // "dlrow olleh"
```

### 2. Reverse each word, keep the word order

```java
String sentence = "Java streams are powerful";

String result = Arrays.stream(sentence.split(" "))
    .map(w -> new StringBuilder(w).reverse().toString())
    .collect(Collectors.joining(" "));
// "avaJ smaerts era lufrewop"
```

### 3. Reverse the word order, keep each word (often asked as a follow-up)

```java
List<String> words = Arrays.asList(sentence.trim().split("\\s+"));
Collections.reverse(words);
String reversedOrder = String.join(" ", words);
// "powerful are streams Java"
```

### Edge cases

- **Multiple spaces:** `split(" ")` creates empty strings for double spaces. Use `split("\\s+")` after `trim()` if spacing doesn't need to be preserved. If it must be preserved, use `split(" ", -1)` and rejoin with a single space.
- **Unicode:** `StringBuilder.reverse()` correctly handles surrogate pairs (like emoji), but a manual `charAt` loop does not.
- `null` or empty input: return it unchanged.

## Q39. Determine whether two strings are anagrams.

**Anagrams** contain the **same characters with the same counts**, in any order: "listen" and "silent".

### Approach 1: sort and compare (simple)

```java
public static boolean isAnagram(String a, String b) {
    if (a == null || b == null) return false;
    String x = a.replaceAll("\\s", "").toLowerCase();
    String y = b.replaceAll("\\s", "").toLowerCase();
    if (x.length() != y.length()) return false;

    char[] c1 = x.toCharArray();
    char[] c2 = y.toCharArray();
    Arrays.sort(c1);
    Arrays.sort(c2);
    return Arrays.equals(c1, c2);
}
```

Time **O(n log n)**.

### Approach 2: count characters (faster, O(n))

```java
public static boolean isAnagramCount(String a, String b) {
    if (a.length() != b.length()) return false;
    int[] counts = new int[26];                       // lowercase English letters
    for (int i = 0; i < a.length(); i++) {
        counts[a.charAt(i) - 'a']++;
        counts[b.charAt(i) - 'a']--;
    }
    for (int c : counts) if (c != 0) return false;
    return true;
}
```

For any characters (Unicode), use a `Map<Character, Integer>` instead of the array.

### Stream version

```java
public static boolean isAnagramStream(String a, String b) {
    return frequency(a).equals(frequency(b));
}

private static Map<Integer, Long> frequency(String s) {
    return s.toLowerCase().chars()
            .filter(Character::isLetter)
            .boxed()
            .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
}

isAnagramStream("Dormitory", "Dirty room");    // true
```

**Clarify with the interviewer:** case sensitivity, spaces and punctuation, Unicode characters.

## Q40. Remove duplicate characters from a string while preserving their original order.

```java
String s = "programming";
```

### Stream with distinct()

```java
String result = s.chars()
    .distinct()                                    // keeps the first occurrence, in order
    .mapToObj(c -> String.valueOf((char) c))
    .collect(Collectors.joining());
// "progamin"
```

### LinkedHashSet

```java
Set<Character> set = new LinkedHashSet<>();
for (char c : s.toCharArray()) set.add(c);

StringBuilder sb = new StringBuilder();
set.forEach(sb::append);
String result2 = sb.toString();                    // "progamin"
```

### Plain loop with a boolean array (fast, for ASCII input)

```java
boolean[] seen = new boolean[128];
StringBuilder sb = new StringBuilder();
for (char c : s.toCharArray()) {
    if (!seen[c]) {
        seen[c] = true;
        sb.append(c);
    }
}
```

All three are **O(n)** time. Clarify whether uppercase and lowercase count as the same character (`"Aa"`), and whether spaces should be kept.

## Q41. Sort the characters in a string.

```java
String s = "stream";
```

### Simplest: char array

```java
char[] chars = s.toCharArray();
Arrays.sort(chars);
String sorted = new String(chars);                 // "aemrst"
```

### Stream version

```java
String sorted2 = s.chars()
    .sorted()
    .collect(StringBuilder::new, StringBuilder::appendCodePoint, StringBuilder::append)
    .toString();                                   // "aemrst"

String sorted3 = Stream.of(s.split(""))
    .sorted()
    .collect(Collectors.joining());                // "aemrst"
```

### Variations

```java
// Descending
String desc = Stream.of(s.split(""))
    .sorted(Comparator.reverseOrder())
    .collect(Collectors.joining());                // "tsrmea"

// Case-insensitive
String ci = Stream.of("JavaStream".split(""))
    .sorted(String.CASE_INSENSITIVE_ORDER)
    .collect(Collectors.joining());                // "aaaeJmrStv"
```

### Sort by frequency (a common follow-up): most frequent first

```java
String byFreq = s.chars().mapToObj(c -> (char) c)
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()))
    .entrySet().stream()
    .sorted(Map.Entry.<Character, Long>comparingByValue().reversed()
            .thenComparing(Map.Entry.comparingByKey()))
    .map(e -> String.valueOf(e.getKey()).repeat(e.getValue().intValue()))
    .collect(Collectors.joining());
```

`Arrays.sort` on a `char[]` is O(n log n). For lowercase letters only, a **counting sort** with an `int[26]` is O(n).

## Q42. Count vowels and consonants in a string.

```java
String text = "Java Streams 2026!";
String lower = text.toLowerCase();
```

### Using partitioningBy (one pass)

```java
Map<Boolean, Long> counts = lower.chars()
    .filter(Character::isLetter)                          // ignore digits, spaces, symbols
    .mapToObj(c -> (char) c)
    .collect(Collectors.partitioningBy(c -> "aeiou".indexOf(c) >= 0,
                                       Collectors.counting()));

long vowels = counts.get(true);          // 4  (a, a, e, a)
long consonants = counts.get(false);     // 7  (j, v, s, t, r, m, s)
```

### Simple filters

```java
long vowels2 = lower.chars().filter(c -> "aeiou".indexOf(c) >= 0).count();
long consonants2 = lower.chars()
    .filter(c -> Character.isLetter(c) && "aeiou".indexOf(c) < 0)
    .count();
```

### Points to mention

- **Only count letters:** digits, spaces and punctuation are neither vowels nor consonants.
- **Case:** convert to lowercase first (or check both cases).
- **The letter "y"** is sometimes treated as a vowel; follow the stated requirement.
- `Character.isLetter` also accepts letters from other alphabets (like accented characters). For English-only input, check `c >= 'a' && c <= 'z'`.

## Q43. Find all numbers in a list whose decimal representation starts with 1.

```java
List<Integer> nums = List.of(10, 15, 22, 1, 31, 100, 199, -12, 7);

List<Integer> startsWith1 = nums.stream()
    .filter(n -> String.valueOf(n).startsWith("1"))
    .toList();
// [10, 15, 1, 100, 199]
```

### Negative numbers

`String.valueOf(-12)` is `"-12"`, which does not start with `"1"`. If **-12 should count**, use the absolute value:

```java
List<Integer> incl = nums.stream()
    .filter(n -> String.valueOf(Math.abs((long) n)).startsWith("1"))
    .toList();
// [10, 15, 1, 100, 199, -12]
```

(`(long) n` avoids the overflow of `Math.abs(Integer.MIN_VALUE)`.)

### Without converting to a String (pure arithmetic)

```java
static int leadingDigit(int n) {
    long x = Math.abs((long) n);
    while (x >= 10) x /= 10;
    return (int) x;
}

List<Integer> result = nums.stream().filter(n -> leadingDigit(n) == 1).toList();
```

This avoids creating a String for every number, which helps for very large lists.

## Q44. Find the nth-highest distinct number in a list. Handle duplicates and insufficient distinct values.

```java
public static Optional<Integer> nthHighest(List<Integer> nums, int n) {
    if (n <= 0) throw new IllegalArgumentException("n must be >= 1");
    return nums.stream()
        .filter(Objects::nonNull)
        .distinct()                                 // handle duplicates
        .sorted(Comparator.reverseOrder())
        .skip(n - 1)
        .findFirst();                               // empty if not enough distinct values
}

List<Integer> nums = List.of(50, 90, 70, 90, 30, 70);
nthHighest(nums, 1);    // Optional[90]
nthHighest(nums, 2);    // Optional[70]   (the duplicate 90 is ignored)
nthHighest(nums, 5);    // Optional.empty (only 4 distinct values)
```

### Why each step matters

- **`distinct()`:** without it, the 2nd highest of `[90, 90, 70]` would wrongly be 90.
- **Returning `Optional`:** makes the "not enough values" case explicit instead of throwing or returning a fake number.

### Faster for large lists: keep only the top n (O(N log n))

Sorting is O(N log N). With a **min-heap of size n**, you only keep the n largest distinct values:

```java
public static OptionalInt nthHighestHeap(int[] nums, int n) {
    PriorityQueue<Integer> heap = new PriorityQueue<>();     // min-heap
    Set<Integer> inHeap = new HashSet<>();
    for (int x : nums) {
        if (inHeap.contains(x)) continue;
        heap.offer(x);
        inHeap.add(x);
        if (heap.size() > n) inHeap.remove(heap.poll());     // drop the smallest
    }
    return heap.size() == n ? OptionalInt.of(heap.peek()) : OptionalInt.empty();
}
```

A `TreeSet` limited to n elements works the same way.

## Q45. Retrieve the second and third elements of a stream.

```java
List<String> cities = List.of("Pune", "Delhi", "Goa", "Mumbai", "Agra");

List<String> secondAndThird = cities.stream()
    .skip(1)          // skip the 1st
    .limit(2)         // take the next 2
    .toList();
// [Delhi, Goa]
```

### Generalised: elements from position a to b (1-based, inclusive)

```java
static <T> List<T> range(Stream<T> s, int from, int to) {
    return s.skip(from - 1L).limit(to - from + 1L).toList();
}
```

### Edge cases

- **Fewer than 3 elements:** you simply get fewer results (`[Delhi]` or `[]`); no exception. Check the size if exactly two are required.
- **"Second and third" only makes sense with a defined order:** a stream from a `List` is ordered. A stream from a `HashSet` has **no meaningful order**, so the result could be any two elements. Sort first if needed.
- **Parallel streams:** `skip` and `limit` on ordered parallel streams are more expensive, because they must respect order across threads.

If you already have a `List`, `list.subList(1, 3)` is simpler, but it throws `IndexOutOfBoundsException` when the list is too short.

## Q46. Find the common elements between two lists.

```java
List<Integer> a = List.of(1, 2, 3, 4, 5, 3);
List<Integer> b = List.of(3, 4, 5, 6, 7, 4);
```

### Using a Set for fast lookup: O(n + m)

```java
Set<Integer> setB = new HashSet<>(b);
List<Integer> common = a.stream()
    .filter(setB::contains)
    .distinct()
    .toList();
// [3, 4, 5]
```

**Don't** write `a.stream().filter(b::contains)` for large lists: `List.contains` is O(m), so the whole thing becomes **O(n x m)**.

### Using retainAll

```java
Set<Integer> common2 = new LinkedHashSet<>(a);
common2.retainAll(new HashSet<>(b));        // [3, 4, 5]
```

### Keeping duplicates (multiset intersection)

If `a` has two 3s and `b` has one, should the result have one 3? Count occurrences:

```java
Map<Integer, Long> countB = b.stream()
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));

List<Integer> commonWithDup = new ArrayList<>();
for (Integer x : a) {
    Long c = countB.get(x);
    if (c != null && c > 0) {
        commonWithDup.add(x);
        countB.put(x, c - 1);
    }
}
// a = [1,2,3,4,5,3], b = [3,4,5,6,7,4] -> [3, 4, 5]
```

For custom objects, matching depends on `equals()`/`hashCode()`, or on a key you choose (for example, common customers **by email**).

## Q47. Merge two lists or arrays into a sorted result containing unique elements.

```java
List<Integer> a = List.of(5, 1, 9, 3);
List<Integer> b = List.of(3, 7, 1, 8);

List<Integer> merged = Stream.concat(a.stream(), b.stream())
    .distinct()
    .sorted()
    .toList();
// [1, 3, 5, 7, 8, 9]
```

### With arrays

```java
int[] x = {5, 1, 9, 3};
int[] y = {3, 7, 1, 8};

int[] merged = IntStream.concat(Arrays.stream(x), Arrays.stream(y))
    .distinct()
    .sorted()
    .toArray();                                  // [1, 3, 5, 7, 8, 9]
```

### With a TreeSet

```java
TreeSet<Integer> set = new TreeSet<>(a);
set.addAll(b);                                   // unique + sorted automatically
```

### If both inputs are already sorted: two-pointer merge, O(n + m)

```java
static List<Integer> mergeSortedUnique(int[] x, int[] y) {
    List<Integer> out = new ArrayList<>();
    int i = 0, j = 0;
    while (i < x.length || j < y.length) {
        int next;
        if (j >= y.length || (i < x.length && x[i] <= y[j])) next = x[i++];
        else next = y[j++];
        if (out.isEmpty() || out.get(out.size() - 1) != next) out.add(next);
    }
    return out;
}
```

This avoids sorting again (O((n + m) log(n + m))) when the inputs are already sorted, as with sorted database results or log files.

## Q48. Flatten a nested list and remove duplicates from the flattened result.

```java
List<List<String>> nested = List.of(
    List.of("java", "spring"),
    List.of("kafka", "java"),
    List.of("spring", "redis", "docker"));

List<String> flat = nested.stream()
    .flatMap(List::stream)               // flatten
    .distinct()                          // remove duplicates, keep first-seen order
    .toList();
// [java, spring, kafka, redis, docker]

Set<String> flatSorted = nested.stream()
    .flatMap(List::stream)
    .collect(Collectors.toCollection(TreeSet::new));
// [docker, java, kafka, redis, spring]
```

### Deeper nesting

For `List<List<List<Integer>>>`, apply `flatMap` twice:

```java
List<Integer> all = deep.stream()
    .flatMap(List::stream)
    .flatMap(List::stream)
    .distinct()
    .toList();
```

For **unknown depth** (lists containing lists or values), use recursion:

```java
static Stream<Object> flatten(Object o) {
    return (o instanceof List<?> list)
        ? list.stream().flatMap(Main::flatten)
        : Stream.of(o);
}
```

### Null safety

If some inner lists may be `null`:

```java
nested.stream()
    .filter(Objects::nonNull)
    .flatMap(List::stream)
    .filter(Objects::nonNull)
    ...
```

## Q49. Partition a list of integers into even and odd numbers.

```java
List<Integer> nums = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

Map<Boolean, List<Integer>> parts = nums.stream()
    .collect(Collectors.partitioningBy(n -> n % 2 == 0));

List<Integer> evens = parts.get(true);     // [2, 4, 6, 8, 10]
List<Integer> odds  = parts.get(false);    // [1, 3, 5, 7, 9]
```

### With a downstream collector

```java
Map<Boolean, Long> countEvenOdd = nums.stream()
    .collect(Collectors.partitioningBy(n -> n % 2 == 0, Collectors.counting()));
// {false=5, true=5}

Map<Boolean, Integer> sumEvenOdd = nums.stream()
    .collect(Collectors.partitioningBy(n -> n % 2 == 0,
                                       Collectors.summingInt(Integer::intValue)));
// {false=25, true=30}
```

### Readable labels instead of true/false

```java
Map<String, List<Integer>> labelled = nums.stream()
    .collect(Collectors.groupingBy(n -> n % 2 == 0 ? "EVEN" : "ODD"));
```

**Why `partitioningBy`:** both keys (`true` and `false`) are **always present**, even when one group is empty, so `get(true)` never returns `null`.

## Q50. Filter palindrome words from a list.

A **palindrome** reads the same forwards and backwards: "level", "madam", "racecar".

```java
List<String> words = List.of("level", "java", "Madam", "noon", "stream", "a", "");

static boolean isPalindrome(String s) {
    if (s == null || s.isEmpty()) return false;       // decide how to treat empty strings
    String w = s.toLowerCase();
    int i = 0, j = w.length() - 1;
    while (i < j) {
        if (w.charAt(i++) != w.charAt(j--)) return false;
    }
    return true;
}

List<String> palindromes = words.stream()
    .filter(Main::isPalindrome)
    .toList();
// [level, Madam, noon, a]
```

### Shorter (but creates an extra string per word)

```java
.filter(w -> !w.isEmpty() && w.equalsIgnoreCase(new StringBuilder(w).reverse().toString()))
```

### Phrases ("A man, a plan, a canal: Panama")

Clean the text first, keeping only letters and digits:

```java
String cleaned = phrase.replaceAll("[^A-Za-z0-9]", "").toLowerCase();
```

The two-pointer check is **O(n)** time and **O(1)** extra space, which is why it's preferred over building a reversed copy.

## Employee model used in the following questions

```java
public record Employee(int id, String name, String department, String designation,
                       String gender, int age, double salary, LocalDate joiningDate,
                       List<String> projects) { }

List<Employee> employees = List.of(
    new Employee(1, "Ravi",  "IT",      "Developer", "M", 30, 90_000,
                 LocalDate.of(2019, 3, 1),  List.of("Payments", "Wallet")),
    new Employee(2, "Anita", "HR",      "Manager",   "F", 41, 75_000,
                 LocalDate.of(2016, 7, 15), List.of("Hiring")),
    new Employee(3, "Kiran", "IT",      "Lead",      "M", 36, 120_000,
                 LocalDate.of(2015, 1, 10), List.of("Payments", "Ledger")),
    new Employee(4, "Meera", "Finance", "Analyst",   "F", 28, 65_000,
                 LocalDate.of(2022, 9, 5),  List.of("Ledger")),
    new Employee(5, "Arjun", "IT",      "Developer", "M", 26, 90_000,
                 LocalDate.of(2023, 2, 20), List.of("Wallet")),
    new Employee(6, "Sara",  "Finance", "Manager",   "F", 45, 110_000,
                 LocalDate.of(2012, 11, 1), List.of("Budget", "Ledger")));
```

(In real code, use `BigDecimal` for salaries. `double` keeps these examples short.)

## Q51. Find employees whose salary exceeds a threshold, and retrieve the first matching employee.

```java
double threshold = 85_000;

List<Employee> highEarners = employees.stream()
    .filter(e -> e.salary() > threshold)
    .toList();
// Ravi, Kiran, Arjun, Sara

Optional<Employee> first = employees.stream()
    .filter(e -> e.salary() > threshold)
    .findFirst();
// Optional[Ravi]   (first in list order)
```

### Using the result

```java
String name = first.map(Employee::name).orElse("No one");

Employee e = first.orElseThrow(() ->
    new IllegalStateException("No employee earns more than " + threshold));
```

### Notes

- `findFirst()` **stops at the first match**; it doesn't scan the rest of the list.
- "First" depends on order. If it should mean "the **highest-paid** above the threshold" or "the **earliest joiner**", say so in code:

```java
Optional<Employee> earliestJoiner = employees.stream()
    .filter(e -> e.salary() > threshold)
    .min(Comparator.comparing(Employee::joiningDate));       // Kiran (2015)
```

- If you only need a yes/no answer, use `anyMatch(e -> e.salary() > threshold)`.

## Q52. Sort employees by salary and then by name using a stream pipeline.

```java
// Salary ascending, then name ascending
List<Employee> sorted = employees.stream()
    .sorted(Comparator.comparingDouble(Employee::salary)
                      .thenComparing(Employee::name))
    .toList();
// Meera 65k, Anita 75k, Arjun 90k, Ravi 90k, Sara 110k, Kiran 120k

// Salary descending, then name ascending
List<Employee> sortedDesc = employees.stream()
    .sorted(Comparator.comparingDouble(Employee::salary).reversed()
                      .thenComparing(Employee::name))
    .toList();
// Kiran 120k, Sara 110k, Arjun 90k, Ravi 90k, Anita 75k, Meera 65k
```

**Key detail:** `.reversed()` applies to **everything built so far**. Calling it **before** `thenComparing` reverses only the salary. Calling it at the end would reverse the names too.

### Top 3 highest paid

```java
List<String> top3 = employees.stream()
    .sorted(Comparator.comparingDouble(Employee::salary).reversed())
    .limit(3)
    .map(Employee::name)
    .toList();                                   // [Kiran, Sara, Ravi]
```

Ravi and Arjun both earn 90k. Ravi comes third only because `sorted()` is **stable** and Ravi appears first in the list. Add a tie-breaker (`thenComparing(Employee::name)`) when the result must be **deterministic** by rule, not by input order.

`sorted()` returns a new stream and does **not** change the original list. To sort the list itself: `list.sort(comparator)` (only on a mutable list).

## Q53. Convert employee names into a comma-separated string.

```java
String names = employees.stream()
    .map(Employee::name)
    .collect(Collectors.joining(", "));
// "Ravi, Anita, Kiran, Meera, Arjun, Sara"
```

### With prefix and suffix

```java
String json = employees.stream()
    .map(e -> "\"" + e.name() + "\"")
    .collect(Collectors.joining(", ", "[", "]"));
// ["Ravi", "Anita", "Kiran", "Meera", "Arjun", "Sara"]
```

### Sorted, filtered, unique

```java
String itNames = employees.stream()
    .filter(e -> e.department().equals("IT"))
    .map(Employee::name)
    .sorted()
    .collect(Collectors.joining(", "));
// "Arjun, Kiran, Ravi"
```

### Without streams

```java
String s = String.join(", ", List.of("Ravi", "Anita"));
```

### Notes

- `joining` uses a `StringBuilder` internally, so it's efficient (unlike `reduce` with `+`).
- `null` names become the text `"null"`. Filter them out or map them: `.map(n -> Objects.requireNonNullElse(n, "N/A"))`.
- For **real CSV files**, values containing commas or quotes must be **escaped/quoted**. Use a CSV library (OpenCSV, Apache Commons CSV) instead of plain `joining(",")`.

## Q54. Find the youngest and oldest employees.

```java
Optional<Employee> youngest = employees.stream()
    .min(Comparator.comparingInt(Employee::age));        // Arjun (26)

Optional<Employee> oldest = employees.stream()
    .max(Comparator.comparingInt(Employee::age));        // Sara (45)
```

### Both in one pass (Java 12+ teeing)

```java
record AgeRange(Employee youngest, Employee oldest) { }

AgeRange range = employees.stream().collect(Collectors.teeing(
    Collectors.minBy(Comparator.comparingInt(Employee::age)),
    Collectors.maxBy(Comparator.comparingInt(Employee::age)),
    (min, max) -> new AgeRange(min.orElse(null), max.orElse(null))));
```

### By date of joining (most junior and most senior by tenure)

```java
Optional<Employee> newestJoiner = employees.stream()
    .max(Comparator.comparing(Employee::joiningDate));   // Arjun (2023)
```

### Ties and empty lists

- If two employees share the youngest age, `min` returns one of them. To get **all** of them:

```java
int minAge = employees.stream().mapToInt(Employee::age).min().orElseThrow();
List<Employee> allYoungest = employees.stream().filter(e -> e.age() == minAge).toList();
```

- On an empty list, `min`/`max` return `Optional.empty()`.

**Real-world note:** store **date of birth**, not age, and calculate age when needed; a stored age becomes wrong every year.

## Q55. Group employees by department and calculate each department's employee count and salary statistics.

### Count per department

```java
Map<String, Long> countByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::department, TreeMap::new,
                                   Collectors.counting()));
// {Finance=2, HR=1, IT=3}
```

### Full salary statistics per department

```java
Map<String, DoubleSummaryStatistics> statsByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::department, TreeMap::new,
                                   Collectors.summarizingDouble(Employee::salary)));

statsByDept.forEach((dept, s) -> System.out.printf(
    "%-8s count=%d  total=%.0f  avg=%.0f  min=%.0f  max=%.0f%n",
    dept, s.getCount(), s.getSum(), s.getAverage(), s.getMin(), s.getMax()));

// Finance  count=2  total=175000  avg=87500   min=65000  max=110000
// HR       count=1  total=75000   avg=75000   min=75000  max=75000
// IT       count=3  total=300000  avg=100000  min=90000  max=120000
```

### Individual values

```java
Map<String, Double> avgSalary = employees.stream()
    .collect(Collectors.groupingBy(Employee::department,
                                   Collectors.averagingDouble(Employee::salary)));

Map<String, Double> totalSalary = employees.stream()
    .collect(Collectors.groupingBy(Employee::department,
                                   Collectors.summingDouble(Employee::salary)));
```

### Into a custom report object

```java
record DeptReport(String dept, long count, double avg, double max) { }

List<DeptReport> report = statsByDept.entrySet().stream()
    .map(e -> new DeptReport(e.getKey(), e.getValue().getCount(),
                             e.getValue().getAverage(), e.getValue().getMax()))
    .toList();
```

`summarizingDouble` computes everything in **one pass** per group.

## Q56. Find groups of employees who have the same salary.

```java
Map<Double, List<String>> sameSalary = employees.stream()
    .collect(Collectors.groupingBy(Employee::salary,
             Collectors.mapping(Employee::name, Collectors.toList())))
    .entrySet().stream()
    .filter(e -> e.getValue().size() > 1)                  // only real "groups"
    .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue,
                              (a, b) -> a, TreeMap::new));
// {90000.0=[Ravi, Arjun]}
```

### Steps

1. **Group** by salary, collecting only names (`mapping`).
2. **Keep** groups with more than one employee.
3. Collect into a `TreeMap` for sorted output.

### Notes

- **Don't group by `double`** in real money code: values like `90000.0` and `89999.99999` (from calculations) are different keys. Use **`BigDecimal`** with a fixed scale, or salary in **paise/cents as `long`**.
- With `BigDecimal` keys in a `HashMap`, `90000.0` and `90000.00` are **different** keys (`equals()` checks scale). Normalise with `stripTrailingZeros()` or `setScale(2)`, or use a `TreeMap`, which compares with `compareTo()`.

## Q57. Partition employees according to whether their salary exceeds a specified threshold.

```java
double threshold = 80_000;

Map<Boolean, List<Employee>> parts = employees.stream()
    .collect(Collectors.partitioningBy(e -> e.salary() > threshold));

List<Employee> above = parts.get(true);     // Ravi, Kiran, Arjun, Sara
List<Employee> atOrBelow = parts.get(false); // Anita, Meera
```

### Only the names, or only the counts

```java
Map<Boolean, List<String>> namesByBand = employees.stream()
    .collect(Collectors.partitioningBy(e -> e.salary() > threshold,
             Collectors.mapping(Employee::name, Collectors.toList())));
// {false=[Anita, Meera], true=[Ravi, Kiran, Arjun, Sara]}

Map<Boolean, Long> countByBand = employees.stream()
    .collect(Collectors.partitioningBy(e -> e.salary() > threshold, Collectors.counting()));
// {false=2, true=4}
```

### More than two bands: use groupingBy

```java
Map<String, List<String>> bands = employees.stream()
    .collect(Collectors.groupingBy(
        e -> e.salary() < 70_000 ? "LOW" : e.salary() < 100_000 ? "MID" : "HIGH",
        TreeMap::new,
        Collectors.mapping(Employee::name, Collectors.toList())));
// {HIGH=[Kiran, Sara], LOW=[Meera], MID=[Ravi, Anita, Arjun]}
```

**Be explicit about the boundary:** "exceeds" means `>`. Someone earning exactly the threshold goes to `false`.

## Q58. Convert List<Employee> into a map keyed by employee ID. Define how duplicate IDs should be handled.

### Basic version

```java
Map<Integer, Employee> byId = employees.stream()
    .collect(Collectors.toMap(Employee::id, Function.identity()));
```

**Duplicate IDs throw** `IllegalStateException: Duplicate key 1 (attempted merging values ...)`. This is the safe default: it **fails loudly** instead of silently losing data.

### Decide explicitly what duplicates mean

```java
// Keep the first one
Map<Integer, Employee> keepFirst = employees.stream()
    .collect(Collectors.toMap(Employee::id, Function.identity(), (first, second) -> first));

// Keep the latest one (for example, the most recent joining date)
Map<Integer, Employee> keepLatest = employees.stream()
    .collect(Collectors.toMap(Employee::id, Function.identity(),
             (a, b) -> a.joiningDate().isAfter(b.joiningDate()) ? a : b));

// Keep all of them
Map<Integer, List<Employee>> all = employees.stream()
    .collect(Collectors.groupingBy(Employee::id));

// Fail with a clear business message
Map<Integer, Employee> strict = employees.stream()
    .collect(Collectors.toMap(Employee::id, Function.identity(), (a, b) -> {
        throw new IllegalArgumentException("Duplicate employee id " + a.id());
    }));
```

### Choose the map type

```java
Map<Integer, Employee> ordered = employees.stream()
    .collect(Collectors.toMap(Employee::id, Function.identity(),
                              (a, b) -> a, LinkedHashMap::new));   // keeps list order
```

### Watch out: null values

`Collectors.toMap` throws `NullPointerException` if a **value** is `null` (it uses `HashMap.merge` internally). If values can be null, filter them first or build the map with a loop.

**Which strategy is right** is a **business decision**: duplicate IDs often indicate a data problem that should be **reported**, not hidden.

## Q59. Group names by their first letter and count the names in each group.

```java
List<String> names =
        List.of("Ravi", "rahul", "Anita", "Arjun", "Kiran", "Meera", "amit", "");

Map<Character, Long> countByLetter = names.stream()
    .filter(n -> n != null && !n.isBlank())                     // skip empty names
    .collect(Collectors.groupingBy(
        n -> Character.toUpperCase(n.charAt(0)),  // "rahul" and "Ravi" together
        TreeMap::new,
        Collectors.counting()));
// {A=3, K=1, M=1, R=2}
```

### Names in each group (sorted)

```java
Map<Character, List<String>> namesByLetter = names.stream()
    .filter(n -> !n.isBlank())
    .collect(Collectors.groupingBy(
        n -> Character.toUpperCase(n.charAt(0)),
        TreeMap::new,
        Collectors.collectingAndThen(Collectors.toList(),
            list -> list.stream().sorted(String.CASE_INSENSITIVE_ORDER).toList())));
// {A=[amit, Anita, Arjun], K=[Kiran], M=[Meera], R=[rahul, Ravi]}
```

### Edge cases to mention

- **Empty or null names:** `charAt(0)` would throw; filter them out.
- **Case:** decide whether "rahul" and "Ravi" belong together (usually yes).
- **Leading spaces:** `trim()` first.

## Q60. Calculate total revenue per customer or total transaction value per category.

```java
record Transaction(String id, String customerId, String category,
                   BigDecimal amount, LocalDate date) { }

List<Transaction> txns = List.of(
    new Transaction("T1", "C1", "Electronics", new BigDecimal("25000.00"), LocalDate.now()),
    new Transaction("T2", "C2", "Groceries",   new BigDecimal("1800.50"),  LocalDate.now()),
    new Transaction("T3", "C1", "Groceries",   new BigDecimal("950.25"),   LocalDate.now()),
    new Transaction("T4", "C3", "Electronics", new BigDecimal("60000.00"), LocalDate.now()),
    new Transaction("T5", "C2", "Fashion", new BigDecimal("3200.00"), LocalDate.now()));
```

### Total per customer (BigDecimal: correct for money)

```java
Map<String, BigDecimal> revenueByCustomer = txns.stream()
    .collect(Collectors.groupingBy(Transaction::customerId, TreeMap::new,
             Collectors.reducing(BigDecimal.ZERO, Transaction::amount, BigDecimal::add)));
// {C1=25950.25, C2=5000.50, C3=60000.00}
```

### Total per category

```java
Map<String, BigDecimal> valueByCategory = txns.stream()
    .collect(Collectors.groupingBy(Transaction::category, TreeMap::new,
             Collectors.reducing(BigDecimal.ZERO, Transaction::amount, BigDecimal::add)));
// {Electronics=85000.00, Fashion=3200.00, Groceries=2750.75}
```

### Top customers by revenue

```java
List<Map.Entry<String, BigDecimal>> top = revenueByCustomer.entrySet().stream()
    .sorted(Map.Entry.<String, BigDecimal>comparingByValue().reversed())
    .limit(2)
    .toList();                                  // [C3=60000.00, C1=25950.25]
```

### Why BigDecimal

`summingDouble` would give results like `5000.499999999` because binary floating point can't represent most decimal amounts exactly. For money, always use `BigDecimal` (or integer paise/cents in a `long`).

**At scale:** for millions of rows, do this aggregation **in the database** (`SELECT customer_id, SUM(amount) ... GROUP BY customer_id`) rather than loading all transactions into the JVM.

## Q61. Find employees who joined after a specified date.

```java
LocalDate cutoff = LocalDate.of(2018, 12, 31);

List<Employee> recentJoiners = employees.stream()
    .filter(e -> e.joiningDate().isAfter(cutoff))
    .sorted(Comparator.comparing(Employee::joiningDate))
    .toList();
// Ravi (2019-03-01), Meera (2022-09-05), Arjun (2023-02-20)
```

### Variations

```java
// Joined in a given year
List<Employee> joined2022 = employees.stream()
    .filter(e -> e.joiningDate().getYear() == 2022)
    .toList();

// Joined in the last 3 years (relative to today)
LocalDate threeYearsAgo = LocalDate.now().minusYears(3);
List<Employee> lastThreeYears = employees.stream()
    .filter(e -> !e.joiningDate().isBefore(threeYearsAgo))      // on or after
    .toList();

// Count joiners per year
Map<Integer, Long> joinersPerYear = employees.stream()
    .collect(Collectors.groupingBy(e -> e.joiningDate().getYear(), TreeMap::new,
                                   Collectors.counting()));
```

### Points to mention

- **`isAfter` is exclusive:** someone joining exactly on the cutoff date is **not** included. Use `!isBefore(cutoff)` for "on or after".
- Compare dates with `isAfter`/`isBefore`/`isEqual`, not by converting to strings.
- For testable code, get "today" from an injected **`Clock`** (`LocalDate.now(clock)`).
- If the date comes as text from an API, parse it with a `DateTimeFormatter` and validate it first.

# Part 3: Advanced — Nested Aggregation, Correctness, and Performance

(These answers use the same `Employee` record and sample data introduced before Q51.)

## Q62. Find the highest-paid and lowest-paid employee in each department.

### Using maxBy / minBy

```java
Map<String, Optional<Employee>> highestByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::department, TreeMap::new,
             Collectors.maxBy(Comparator.comparingDouble(Employee::salary))));
// {Finance=Optional[Sara], HR=Optional[Anita], IT=Optional[Kiran]}
```

`maxBy` returns an `Optional` because, in general, a collector could see no elements. Inside `groupingBy` every group has at least one element, so remove the `Optional` with **`collectingAndThen`**:

```java
Map<String, Employee> highest = employees.stream()
    .collect(Collectors.groupingBy(Employee::department, TreeMap::new,
             Collectors.collectingAndThen(
                 Collectors.maxBy(Comparator.comparingDouble(Employee::salary)),
                 Optional::get)));

Map<String, Employee> lowest = employees.stream()
    .collect(Collectors.groupingBy(Employee::department, TreeMap::new,
             Collectors.collectingAndThen(
                 Collectors.minBy(Comparator.comparingDouble(Employee::salary)),
                 Optional::get)));
// highest: {Finance=Sara, HR=Anita, IT=Kiran}
// lowest:  {Finance=Meera, HR=Anita, IT=Ravi}  (Ravi and Arjun tie at 90k; first one kept)
```

### Alternative: toMap with BinaryOperator.maxBy

```java
Map<String, Employee> highest2 = employees.stream()
    .collect(Collectors.toMap(Employee::department, Function.identity(),
             BinaryOperator.maxBy(Comparator.comparingDouble(Employee::salary)),
             TreeMap::new));
```

### Both in one pass (Java 12+ teeing)

```java
record Range(Employee lowest, Employee highest) { }

Comparator<Employee> bySalary = Comparator.comparingDouble(Employee::salary);

Map<String, Range> ranges = employees.stream()
    .collect(Collectors.groupingBy(Employee::department, TreeMap::new,
             Collectors.teeing(
                 Collectors.minBy(bySalary),
                 Collectors.maxBy(bySalary),
                 (min, max) -> new Range(min.orElseThrow(), max.orElseThrow()))));
```

### Ties

Several people can share the top salary. To return **all** of them, see the ranking approach in Q63, or group and then filter by the max value.

## Q63. Find the nth-highest-paid employee in each department. Explain how you handle equal salaries.

### First decide what "nth highest" means when salaries tie

Example salaries in one department: 120k, 90k, 90k, 70k.

| Rule | 2nd highest | 3rd highest |
|---|---|---|
| **Dense rank** (distinct salary values: 120, 90, 70) | Both 90k employees | The 70k employee |
| **Row number** (just position after sorting) | One 90k employee (which one depends on the tie-breaker) | The other 90k employee |
| **Rank** (SQL `RANK()`: 1, 2, 2, 4) | Both 90k employees | Nobody |

Most business questions mean **dense rank**: "who has the 2nd highest salary level?" Clarify this in the interview.

### Dense rank: all employees with the nth-highest distinct salary

```java
static Map<String, List<Employee>> nthHighestPaid(List<Employee> emps, int n) {
    return emps.stream()
        .collect(Collectors.groupingBy(Employee::department, TreeMap::new,
                 Collectors.collectingAndThen(Collectors.toList(), list -> {
                     // distinct salaries, highest first
                     List<Double> salaries = list.stream()
                         .map(Employee::salary)
                         .distinct()
                         .sorted(Comparator.reverseOrder())
                         .toList();
                     // not enough levels
                     if (salaries.size() < n) return List.<Employee>of();
                     double target = salaries.get(n - 1);
                     return list.stream()
                         .filter(e -> e.salary() == target)
                         .sorted(Comparator.comparing(Employee::name))
                         .toList();
                 })));
}

nthHighestPaid(employees, 2);
// {Finance=[Meera], HR=[], IT=[Arjun, Ravi]}
```

Departments with fewer than n distinct salaries get an **empty list** (another option is to leave them out of the result).

### Row-number style: exactly one employee per department

```java
Map<String, Optional<Employee>> secondByPosition = employees.stream()
    .collect(Collectors.groupingBy(Employee::department, TreeMap::new,
             Collectors.collectingAndThen(Collectors.toList(), list -> list.stream()
                 .sorted(Comparator.comparingDouble(Employee::salary).reversed()
                                   .thenComparing(Employee::id))  // deterministic tie-break
                 .skip(1)
                 .findFirst())));
```

### In SQL (often the better place for this)

```sql
SELECT * FROM (
  SELECT e.*, DENSE_RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS rnk
  FROM employee e
) t
WHERE rnk = 2;
```

## Q64. Find employees whose salary exceeds their own department's average.

Two passes: first compute each department's average, then filter.

```java
Map<String, Double> avgByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::department,
                                   Collectors.averagingDouble(Employee::salary)));
// {IT=100000.0, HR=75000.0, Finance=87500.0}

List<Employee> aboveAvg = employees.stream()
    .filter(e -> e.salary() > avgByDept.get(e.department()))
    .toList();
// Kiran (IT, 120k > 100k), Sara (Finance, 110k > 87.5k)
```

### Grouped result

```java
Map<String, List<String>> aboveAvgByDept = employees.stream()
    .filter(e -> e.salary() > avgByDept.get(e.department()))
    .collect(Collectors.groupingBy(Employee::department, TreeMap::new,
             Collectors.mapping(Employee::name, Collectors.toList())));
// {Finance=[Sara], IT=[Kiran]}
```

### Why two passes

The average isn't known until **all** employees of a department have been seen, so a single simple pass can't decide. The cost is **O(n)** for each pass, **O(n)** total, with a small map of averages.

### Notes

- A one-person department (HR) never qualifies, since nobody exceeds their own average.
- In **SQL**, a window function does this in one query:

```sql
SELECT * FROM (
  SELECT e.*, AVG(salary) OVER (PARTITION BY department) AS dept_avg FROM employee e
) t WHERE salary > dept_avg;
```

## Q65. Find the department with the highest average salary and, separately, the department with the most employees.

### Highest average salary

```java
Optional<Map.Entry<String, Double>> topAvg = employees.stream()
    .collect(Collectors.groupingBy(Employee::department,
                                   Collectors.averagingDouble(Employee::salary)))
    .entrySet().stream()
    .max(Map.Entry.comparingByValue());
// IT=100000.0
```

### Most employees

```java
Optional<Map.Entry<String, Long>> biggest = employees.stream()
    .collect(Collectors.groupingBy(Employee::department, Collectors.counting()))
    .entrySet().stream()
    .max(Map.Entry.comparingByValue());
// IT=3
```

### Getting just the name

```java
String deptName = biggest.map(Map.Entry::getKey).orElse("No departments");
```

### Handling ties

If two departments have the same count, `max` returns one of them, chosen by the map's iteration order (a `HashMap` order is effectively random). Make it deterministic:

```java
.max(Map.Entry.<String, Long>comparingByValue()
     .thenComparing(Map.Entry.comparingByKey(Comparator.reverseOrder())))
// on equal counts, picks the alphabetically first department
```

Or return **all** departments sharing the top value:

```java
Map<String, Long> counts = employees.stream()
    .collect(Collectors.groupingBy(Employee::department, Collectors.counting()));
long maxCount = Collections.max(counts.values());
List<String> largest = counts.entrySet().stream()
    .filter(e -> e.getValue() == maxCount)
    .map(Map.Entry::getKey)
    .sorted()
    .toList();
```

## Q66. Group employees by department and then by designation or gender using nested collectors.

### Department -> designation -> employees

```java
Map<String, Map<String, List<String>>> byDeptAndRole = employees.stream()
    .collect(Collectors.groupingBy(Employee::department, TreeMap::new,
             Collectors.groupingBy(Employee::designation, TreeMap::new,
                 Collectors.mapping(Employee::name, Collectors.toList()))));
// {Finance={Analyst=[Meera], Manager=[Sara]},
//  HR={Manager=[Anita]},
//  IT={Developer=[Ravi, Arjun], Lead=[Kiran]}}
```

### Department -> gender -> count

```java
Map<String, Map<String, Long>> genderCount = employees.stream()
    .collect(Collectors.groupingBy(Employee::department, TreeMap::new,
             Collectors.groupingBy(Employee::gender, Collectors.counting())));
// {Finance={F=2}, HR={F=1}, IT={M=3}}
```

### Department -> gender -> average salary

```java
Map<String, Map<String, Double>> avgByDeptGender = employees.stream()
    .collect(Collectors.groupingBy(Employee::department,
             Collectors.groupingBy(Employee::gender,
                 Collectors.averagingDouble(Employee::salary))));
```

### Alternative: a composite key (flatter and easier to read)

```java
record DeptGender(String department, String gender) { }

Map<DeptGender, Long> flat = employees.stream()
    .collect(Collectors.groupingBy(e -> new DeptGender(e.department(), e.gender()),
                                   Collectors.counting()));
```

Records make good composite keys because they implement `equals()`/`hashCode()` automatically.

**Readability tip:** more than two levels of nesting gets hard to read and maintain. Use a composite key, or build a small report class instead.

## Q67. Flatten nested employee/project lists and produce a consolidated result.

### All distinct projects

```java
Set<String> allProjects = employees.stream()
    .flatMap(e -> e.projects().stream())
    .collect(Collectors.toCollection(TreeSet::new));
// [Budget, Hiring, Ledger, Payments, Wallet]
```

### Employees per project (inverting the relationship)

Turn each (employee, project) pair into an entry, then group by project:

```java
Map<String, List<String>> employeesByProject = employees.stream()
    .flatMap(e -> e.projects().stream().map(p -> Map.entry(p, e.name())))
    .collect(Collectors.groupingBy(Map.Entry::getKey, TreeMap::new,
             Collectors.mapping(Map.Entry::getValue, Collectors.toList())));
// {Budget=[Sara], Hiring=[Anita], Ledger=[Kiran, Meera, Sara],
//  Payments=[Ravi, Kiran], Wallet=[Ravi, Arjun]}
```

### Headcount per project, largest first

```java
List<Map.Entry<String, Long>> headcount = employees.stream()
    .flatMap(e -> e.projects().stream())
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()))
    .entrySet().stream()
    .sorted(Map.Entry.<String, Long>comparingByValue().reversed()
            .thenComparing(Map.Entry.comparingByKey()))
    .toList();
// [Ledger=3, Payments=2, Wallet=2, Budget=1, Hiring=1]
```

### Salary cost per project (if each employee is shared equally across their projects)

```java
Map<String, Double> costByProject = employees.stream()
    .flatMap(e -> e.projects().stream()
        .map(p -> Map.entry(p, e.salary() / e.projects().size())))
    .collect(Collectors.groupingBy(Map.Entry::getKey, TreeMap::new,
             Collectors.summingDouble(Map.Entry::getValue)));
```

**Java 16+:** `mapMulti` can replace `flatMap` here and avoids creating a small stream per employee.

## Q68. Find the top three most frequently occurring elements in a list, with an explicit rule for ties.

```java
List<String> events = List.of("login", "view", "click", "view", "login", "buy",
                              "view", "click", "logout", "buy", "login");
```

### Rule: higher count first; for equal counts, alphabetical order

```java
List<Map.Entry<String, Long>> top3 = events.stream()
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()))
    .entrySet().stream()
    .sorted(Map.Entry.<String, Long>comparingByValue().reversed()
            .thenComparing(Map.Entry.comparingByKey()))
    .limit(3)
    .toList();
// [login=3, view=3, buy=2]      (buy and click both have 2; "buy" wins alphabetically)
```

### Other valid tie rules (state which one you use)

- **First occurrence wins:** count into a `LinkedHashMap` and use a **stable** sort on count only.
- **Include all ties at the boundary:** return every element whose count is at least the 3rd-highest count (`[login, view, buy, click]` here).

### For large inputs: a min-heap of size k

Sorting all distinct elements is O(d log d). With a heap of size k, it's **O(d log k)**:

```java
Map<String, Long> counts = events.stream()
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));

Comparator<Map.Entry<String, Long>> order =
    Map.Entry.<String, Long>comparingByValue()
             .thenComparing(Map.Entry.comparingByKey(Comparator.reverseOrder()));

PriorityQueue<Map.Entry<String, Long>> heap = new PriorityQueue<>(order);  // weakest on top
for (Map.Entry<String, Long> e : counts.entrySet()) {
    heap.offer(e);
    if (heap.size() > 3) heap.poll();          // drop the weakest
}
List<Map.Entry<String, Long>> result = new ArrayList<>(heap);
result.sort(order.reversed());                 // strongest first
```

For a **continuous stream** of events, see Category 7, Q57 (top-k in a stream).

## Q69. Implement a custom collector. Explain its supplier, accumulator, combiner, finisher, and characteristics.

### The five parts of a Collector

| Part | Type | Job |
|---|---|---|
| **supplier** | `Supplier<A>` | Create a new, empty **container** (the accumulator object) |
| **accumulator** | `BiConsumer<A, T>` | Add one element into a container |
| **combiner** | `BinaryOperator<A>` | **Merge two containers** (used by parallel streams) |
| **finisher** | `Function<A, R>` | Convert the container into the final result |
| **characteristics** | `Set<Characteristics>` | Hints: `IDENTITY_FINISH`, `UNORDERED`, `CONCURRENT` |

### Example: a collector that computes salary statistics including the median

```java
public final class SalaryStats {
    private final List<Double> values = new ArrayList<>();

    void add(double v)               { values.add(v); }
    SalaryStats merge(SalaryStats o) { values.addAll(o.values); return this; }

    Report toReport() {
        if (values.isEmpty()) return new Report(0, 0, 0);
        List<Double> sorted = values.stream().sorted().toList();
        int n = sorted.size();
        double median = n % 2 == 1 ? sorted.get(n / 2)
                                   : (sorted.get(n / 2 - 1) + sorted.get(n / 2)) / 2;
        double avg = sorted.stream().mapToDouble(Double::doubleValue).average().orElse(0);
        return new Report(n, avg, median);
    }

    public record Report(int count, double average, double median) { }

    public static Collector<Employee, SalaryStats, Report> collector() {
        return Collector.of(
            SalaryStats::new,                         // supplier
            (stats, e) -> stats.add(e.salary()),      // accumulator
            SalaryStats::merge,                       // combiner
            SalaryStats::toReport);                   // finisher
            // no characteristics: order doesn't matter, but finisher is not identity
    }
}

SalaryStats.Report all = employees.stream().collect(SalaryStats.collector());

Map<String, SalaryStats.Report> byDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::department, SalaryStats.collector()));
```

### How the parts are used

- **Sequential stream:** one container is created; every element goes through the accumulator; the finisher runs once.
- **Parallel stream:** **each chunk** gets its **own container** from the supplier, the chunks are filled at the same time, then the **combiner** merges them pairwise, and finally the finisher runs.

### Characteristics

- **`IDENTITY_FINISH`:** the container **is** the result (the finisher is skipped). For example, a collector into a `List`.
- **`UNORDERED`:** the result doesn't depend on element order (for example, a `Set` or a sum), which lets parallel streams skip order bookkeeping.
- **`CONCURRENT`:** the accumulator can be called from many threads on **one shared container** (needs a thread-safe container such as `ConcurrentHashMap`); used together with `UNORDERED`.

### Simpler option

Often you don't need a custom collector: combining built-ins (`groupingBy`, `mapping`, `teeing`, `collectingAndThen`) is usually enough. Write a custom one when the logic is **reused** in many places or can't be expressed cleanly otherwise.

## Q70. How do sequential and parallel streams differ? When should parallel streams be avoided?

### How they differ

- **Sequential:** one thread processes elements one after another.
- **Parallel** (`parallelStream()` or `.parallel()`): the source is **split** into chunks (using a `Spliterator`), the chunks are processed on **multiple threads** from the **common `ForkJoinPool`**, and partial results are **combined**.

```java
long count = LongStream.rangeClosed(1, 50_000_000)
    .parallel()
    .filter(n -> n % 7 == 0)
    .count();
```

The common pool has (number of CPU cores - 1) worker threads by default, and the **calling thread also helps**.

### When parallel helps

- **Large data** (often hundreds of thousands of elements or more) and **CPU-heavy** work per element.
- Sources that **split well**: arrays, `ArrayList`, `IntStream.range`.
- **Independent** work per element, and cheap combining (sum, count, max).

### When to avoid parallel streams

**1. Small data or cheap operations:** splitting, thread coordination and merging cost more than the work itself.

**2. Blocking I/O** (DB calls, HTTP calls, file reads) inside the pipeline: the few common-pool threads block, and **every other parallel stream and `CompletableFuture` in the JVM** that uses the common pool slows down.

**3. Shared mutable state / side effects:**

```java
List<Integer> out = new ArrayList<>();
nums.parallelStream().forEach(out::add);     // race condition: lost elements or exceptions
```

**4. Sources that split badly:** `LinkedList`, `Stream.iterate`, `BufferedReader.lines()`, and other sequential sources.

**5. Order-dependent operations:** `findFirst`, `limit`, `skip`, `forEachOrdered` and `sorted` on ordered streams require coordination that reduces the benefit.

**6. Inside a web server or app server under load:** request threads already use all cores. Parallel streams just add contention, and one heavy request can starve the others through the shared common pool.

**7. Code needing ThreadLocal context** (security context, MDC logging, transactions): worker threads don't have it.

**8. Boxed streams:** `Stream<Integer>` with heavy boxing may be slower than a sequential `IntStream`.

### Rule of thumb

Start **sequential**. Go parallel only after **measuring** (JMH or a realistic load test) that it helps, and the work is CPU-bound, large and side-effect-free.

## Q71. A parallel-stream pipeline produces inconsistent results. How would you investigate shared mutable state, side effects, and ordering assumptions?

### Step 1: confirm it's parallel-related

Run the same pipeline **sequentially** (remove `.parallel()` or use `.sequential()`). If the result becomes stable, the cause is almost certainly one of the problems below.

### Step 2: look for shared mutable state

Anything **outside** the lambda that the lambda **changes**:

```java
// Bug: non-thread-safe collection shared across threads
List<Order> result = new ArrayList<>();
orders.parallelStream().filter(Order::isPaid).forEach(result::add);

// Bug: shared counter
int[] total = {0};
orders.parallelStream().forEach(o -> total[0] += o.qty());     // lost updates

// Bug: non-thread-safe helpers
SimpleDateFormat fmt = new SimpleDateFormat("yyyy-MM-dd");
rows.parallelStream().map(r -> fmt.parse(r.date()))...         // corrupted dates
```

**Fix:** let the stream build the result.

```java
List<Order> result = orders.parallelStream().filter(Order::isPaid).toList();
int total = orders.parallelStream().mapToInt(Order::qty).sum();
```

### Step 3: look for side effects

- Lambdas that **update the database, call APIs, write files or log in order**. In parallel they run in an unpredictable order and possibly concurrently.
- Stateful lambdas, for example a `filter` that depends on a set being filled during the stream (`seen.add(x)` with a plain `HashSet`).

### Step 4: check the reduce / collector logic

- **Non-associative** operations: `reduce(0, (a, b) -> a - b)` gives different results depending on how chunks are grouped.
- **Wrong identity:** `reduce(10, Integer::sum)` adds 10 **per chunk**.
- **Mutating the identity** in `reduce` instead of using `collect`.
- **Floating-point sums** differ slightly between runs because addition order changes. For money use `BigDecimal`; for doubles accept tiny differences or use compensated summation.

### Step 5: check ordering assumptions

- `forEach` output order is **not** guaranteed in parallel. Use `forEachOrdered` or collect first.
- `findAny` can return different elements each run; use `findFirst` if order matters.
- A source with **no defined order** (`HashSet`) gives different results with `limit`, `skip`, `findFirst`.
- `Collectors.toMap` merging duplicates may keep a **different** "first" value depending on timing, unless the merge function itself is deterministic.

### Step 6: verify the fix

Write a test that runs the pipeline **many times** (for example, 1,000 iterations with large input) in parallel and compares every result with the sequential result. Concurrency bugs often appear only under repetition and load.

## Q72. How would you choose between parallelStream() and ExecutorService for parallel processing?

| Point | `parallelStream()` | `ExecutorService` |
|---|---|---|
| Best for | **CPU-bound** data processing over a collection | **I/O-bound** tasks, independent jobs, anything needing control |
| Thread pool | The shared **common `ForkJoinPool`** | **Your own** pool, sized for the workload |
| Pool size control | Not per pipeline (only a JVM-wide setting) | Full control: core size, max size, queue |
| Blocking calls | Harmful: starves the shared pool | Fine with a correctly sized pool |
| Timeouts / cancellation | No | Yes: `Future.get(timeout)`, `cancel()`, `invokeAll(tasks, timeout)` |
| Error handling per task | First exception fails the whole pipeline | Per task, through `Future` or `CompletableFuture` |
| Backpressure / queueing | No | Bounded queues, rejection policies |
| Monitoring | Hard | Easy: named threads, metrics on queue size and active threads |
| Code style | Short and declarative | More code, more control |

### Use parallelStream when

- You have **in-memory data** and **pure CPU work**: calculations, transformations, aggregations over a large list.
- No I/O, no shared state, no need for timeouts.

```java
double risk = portfolios.parallelStream()
    .mapToDouble(RiskModel::computeValueAtRisk)      // pure CPU calculation
    .sum();
```

### Use ExecutorService (often with CompletableFuture) when

- The tasks **call databases, REST APIs or files**.
- You need **timeouts**, **partial results**, **retries**, or **limits** on concurrency (for example, max 10 calls to a partner API).
- Tasks should be **isolated** from the rest of the JVM's work.

```java
ExecutorService pool = Executors.newFixedThreadPool(20);          // sized for I/O
List<CompletableFuture<Price>> futures = skus.stream()
    .map(sku -> CompletableFuture.supplyAsync(() -> pricingClient.price(sku), pool)
                                 .orTimeout(2, TimeUnit.SECONDS))
    .toList();
List<Price> prices = futures.stream().map(CompletableFuture::join).toList();
```

### Java 21: virtual threads

For many blocking I/O tasks, `Executors.newVirtualThreadPerTaskExecutor()` lets you write simple blocking code with one cheap thread per task. You still need limits (for example a `Semaphore`) to protect downstream systems.

## Q73. How would you process a large dataset using streams without creating excessive intermediate objects or retaining unnecessary results?

### 1. Stream from the source; don't load everything first

```java
// Bad: loads the whole file into memory
List<String> lines = Files.readAllLines(path);

// Good: reads lazily, line by line; always close it
try (Stream<String> lines = Files.lines(path)) {
    long errors = lines.filter(l -> l.contains("ERROR")).count();
}
```

For databases, use **paging** or a streaming query (`Stream<T>` from Spring Data with a fetch size, inside a read-only transaction, or JDBC with `setFetchSize`), instead of `findAll()`.

### 2. Don't collect in the middle of a pipeline

```java
// Bad: two full intermediate lists
List<Order> paid = orders.stream().filter(Order::isPaid).toList();
List<OrderDto> dtos = paid.stream().map(this::toDto).toList();

// Good: one pass, no intermediate list
orders.stream().filter(Order::isPaid).map(this::toDto).forEach(writer::write);
```

### 3. Aggregate on the fly instead of keeping all elements

```java
// Bad: keeps every transaction in memory only to sum them
// Good:
BigDecimal total = txnStream.map(Txn::amount).reduce(BigDecimal.ZERO, BigDecimal::add);

Map<String, Long> countByStatus = txnStream
    .collect(Collectors.groupingBy(Txn::status, Collectors.counting()));   // small result
```

Use `counting()`, `summingLong()`, `summarizingDouble()` instead of `groupingBy(...)` with full lists, when only totals are needed.

### 4. Use primitive streams to avoid boxing

```java
long sum = records.stream().mapToLong(Rec::bytes).sum();     // no Long objects
```

### 5. Be careful with stateful operations

`sorted()` and `distinct()` must **hold all elements** (or all distinct ones) in memory. On huge datasets, sort in the database, use external sorting, or bound the problem (for example, top-k with a heap instead of sorting everything).

### 6. Write results out incrementally, in batches

```java
try (Stream<Row> rows = repo.streamAll()) {
    Iterator<Row> it = rows.iterator();
    List<Row> batch = new ArrayList<>(1_000);
    while (it.hasNext()) {
        batch.add(it.next());
        if (batch.size() == 1_000) { sink.writeBatch(batch); batch.clear(); }
    }
    if (!batch.isEmpty()) sink.writeBatch(batch);
}
```

With JPA, also **detach/clear** entities as you go, or the persistence context keeps them all in memory.

### 7. Keep only what you need

Map to **small projections** early (`map(r -> new Summary(r.id(), r.amount()))`) so large objects can be garbage-collected quickly. Close streams backed by I/O (`try-with-resources`).

## Q74. How would you compare a stream implementation with a traditional loop for readability, allocation, and execution performance?

### Readability

- **Streams** read like the requirement for **transform / filter / group** logic ("group paid orders by customer and sum the amounts"). They avoid temporary variables and index bugs.
- **Loops** are clearer for: complex control flow (`break`, `continue`, early returns with several conditions), **checked exceptions**, updating several variables at once, and index-based algorithms (two pointers, sliding windows).
- Very long chains with nested collectors can be **harder** to read than a loop; split them into well-named methods.

### Allocation

- Streams create a few **pipeline objects** and **lambda objects** (non-capturing lambdas are often reused). For a pipeline over a big collection, this overhead is small.
- **Boxing** is the main allocation cost: `Stream<Integer>` creates objects; use `IntStream`/`mapToInt`.
- Collectors such as `groupingBy` allocate maps and lists, just as a hand-written loop would.

### Execution performance

- For **large data**, a well-written stream is usually **close to** a loop once the JIT has optimised it.
- For **small, very hot** code paths (called millions of times per second on tiny collections), a plain loop is often **faster** because of lower fixed overhead.
- **Short-circuiting** (`anyMatch`, `findFirst`, `limit`) gives the same early exit as `break`.
- Parallel streams can be much faster for big CPU-bound work, or slower otherwise (Q70).

### How to compare properly

Use **JMH**, not `System.currentTimeMillis()` around a loop. JMH handles JIT warm-up, dead-code elimination and statistics.

```java
@State(Scope.Benchmark)
public class SumBenchmark {
    List<Integer> data;

    @Setup public void setup() {
        data = IntStream.range(0, 1_000_000).boxed().toList();
    }

    @Benchmark public long loop() {
        long sum = 0;
        for (int x : data) if (x % 2 == 0) sum += x;
        return sum;
    }

    @Benchmark public long stream() {
        return data.stream().filter(x -> x % 2 == 0).mapToLong(Integer::longValue).sum();
    }
}
```

Run it with the **GC profiler** (`-prof gc`) to see allocation per operation, and test with **realistic data sizes**.

### Practical guideline

Default to **streams** for collection processing in business code (clarity, fewer bugs). Switch to a **loop** where profiling shows a hot spot, or where the logic is naturally imperative.

## Q75. Calculate total employee salaries efficiently. Compare a boxed stream, a primitive stream, and sequential versus parallel execution.

### 1. Boxed stream

```java
double total1 = employees.stream()
    .map(Employee::salary)              // Stream<Double>: each salary boxed into a Double
    .reduce(0.0, Double::sum);          // unbox, add, box again at every step
```

Works, but creates a `Double` object per element (and per intermediate result). Slowest and most allocation-heavy.

### 2. Primitive stream

```java
double total2 = employees.stream()
    .mapToDouble(Employee::salary)      // DoubleStream: no boxing
    .sum();
```

**No boxing**, and `sum()` is built in. Usually several times faster than the boxed version for large lists. For doubles, `DoubleStream.sum()` also uses compensated (Kahan) summation, which reduces rounding error.

### 3. Collector

```java
double total3 = employees.stream().collect(Collectors.summingDouble(Employee::salary));
```

Similar to the primitive stream; most useful **inside `groupingBy`** (salary total per department).

### 4. Parallel primitive stream

```java
double total4 = employees.parallelStream()
    .mapToDouble(Employee::salary)
    .sum();
```

- For **small lists** (hundreds or thousands of employees), it is usually **slower** than sequential: the work per element is a single addition, so thread coordination dominates.
- It may help only for **millions of elements** in an array-backed list, and on a machine with free cores.
- Floating-point results can differ in the last digits between runs, because the order of additions changes.

### 5. The correct choice for money: BigDecimal

```java
BigDecimal total5 = employees.stream()
    .map(e -> BigDecimal.valueOf(e.salary()))       // in real code the field is BigDecimal
    .reduce(BigDecimal.ZERO, BigDecimal::add);
```

Exact decimal results, at the cost of more allocation. For high-volume money sums, store amounts as **`long` paise/cents** and use `mapToLong(...).sum()`: exact **and** fast.

### Summary

| Approach | Boxing | Speed (large list) | Exactness | Use when |
|---|---|---|---|---|
| Boxed `reduce` | Yes | Slowest | Floating point | Avoid |
| `mapToDouble().sum()` | No | Fast | Floating point (compensated) | Non-money numbers |
| `summingDouble` | No | Fast | Floating point | Inside `groupingBy` |
| Parallel primitive | No | Faster only for very large data | Floating point, order-dependent | Measured benefit, huge data |
| `BigDecimal` reduce | Objects | Slower | **Exact** | Money |
| `mapToLong` on paise | No | Fastest | **Exact** | High-volume money |

**And at real scale:** the most efficient option is often `SELECT SUM(salary) FROM employee` in the **database**, instead of loading all employees into the JVM just to add up one column.
