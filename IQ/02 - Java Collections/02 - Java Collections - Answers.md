# Java Interview Answers

**Category 2: Java Collections (55 Questions)**

# Questions

This set has **55 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic — collection types and everyday usage

**Q1.** What is the difference between `Collection` and `Collections` in Java?

**Q2.** When would you use an array instead of an `ArrayList`, and vice versa?

**Q3.** How do `List` and `Set` differ in their handling of duplicates and ordering?

**Q4.** What are the differences between `ArrayList` and `LinkedList`? When would you choose each?

**Q5.** Does `ArrayList` maintain insertion order? How does that differ from maintaining sorted order?

**Q6.** How do `HashMap`, `LinkedHashMap`, and `TreeMap` differ?

**Q7.** What is the difference between `HashSet` and `TreeSet`?

**Q8.** How does `HashMap` differ from `Hashtable`?

**Q9.** What is the difference between `Comparable` and `Comparator`? Give a practical example.

**Q10.** What are the different ways to iterate over a `HashMap`?

**Q11.** How would you remove duplicates from a collection while preserving insertion order?

**Q12.** Which collection would you use to process tasks by priority rather than arrival time?

**Q13.** What is a `BlockingQueue`, and how does it differ from a regular `Queue`?

**Q14.** What are concurrent collections, and when would you use them?

## Intermediate — internal behavior and implementation

**Q15.** How does an `ArrayList` grow internally? What costs are associated with its growth?

**Q16.** How do `HashMap.put()` and `HashMap.get()` work internally?

**Q17.** How does `HashMap` handle collisions? What changed with Java 8, and when can a bucket become a tree?

**Q18.** What are capacity, load factor, and resize threshold in a `HashMap`? What does the default load factor of `0.75` mean?

**Q19.** What happens during a `HashMap` resize, and why can resizing be expensive?

**Q20.** How do `HashMap`, `Hashtable`, and `ConcurrentHashMap` differ in their treatment of null keys and values?

**Q21.** How does `HashSet` work internally, and how does it determine whether an element is a duplicate?

**Q22.** How does `TreeMap` maintain sorted keys?

**Q23.** What is `EnumMap`? When might it be preferable to a `HashMap`?

**Q24.** How does `IdentityHashMap` differ from `HashMap` in its treatment of keys?

**Q25.** How does `WeakHashMap` handle keys that are no longer strongly referenced? What limitations matter when considering it for a cache?

**Q26.** Write code to sort custom objects using `Comparable`, then provide an alternative ordering using `Comparator`.

**Q27.** How would you sort employees by salary and then by name?

**Q28.** How would you sort a map by its keys? How would sorting by values differ?

**Q29.** What happens when a `TreeSet` comparison returns zero for two different objects?

**Q30.** Why can subtracting numeric values inside `compare()` or `compareTo()` produce incorrect ordering?

**Q31.** What do interviewers mean by “fail-fast” and “fail-safe” iterators? Distinguish fail-fast, snapshot, and weakly consistent iteration.

**Q32.** How can `ConcurrentModificationException` occur in a single-threaded application?

**Q33.** How can you safely remove elements while iterating over a collection?

**Q34.** How does `Collections.synchronizedList()` work? What precautions are needed when iterating over it?

**Q35.** How does `ConcurrentHashMap` achieve thread safety internally? How did its implementation change in Java 8?

**Q36.** How does `Collections.synchronizedMap()` differ from `ConcurrentHashMap`? Does synchronizing a normal map make them equivalent?

**Q37.** How does `CopyOnWriteArrayList` work? Which read/write patterns make it suitable or unsuitable?

**Q38.** How can a bounded `BlockingQueue` help when producers generate work faster than consumers process it?

## Advanced — correctness, performance, and practical scenarios

**Q39.** What can go wrong if you modify an object after using it as a `HashMap` key?

**Q40.** What happens if every key in a `HashMap` returns the same hash code? How does this affect performance?

**Q41.** A `HashSet` appears to contain duplicate business objects. How would you investigate?

**Q42.** What can happen when multiple threads read and modify the same ordinary `HashMap`?

**Q43.** Does using `ConcurrentHashMap` automatically make a sequence such as “check whether a key exists, then insert” atomic? How would you implement it safely?

**Q44.** Two threads call `computeIfAbsent()` for the same key. What behavior would you expect from `ConcurrentHashMap`, and how does this relate to avoiding duplicate expensive computations?

**Q45.** Does storing a mutable object in `ConcurrentHashMap` make subsequent changes to that object thread-safe? Explain the remaining risks.

**Q46.** Which collection would you choose when you need sorted key-value data with concurrent access?

**Q47.** Which collection would you choose for a non-blocking, thread-safe queue?

**Q48.** A `HashMap` containing millions of entries becomes slow. How would you investigate collisions, resizing, key behavior, and memory usage?

**Q49.** You know that a collection will hold approximately ten million records. How would you choose its implementation and initial capacity?

**Q50.** You need to remove millions of matching elements from an `ArrayList`. How would you do this efficiently?

**Q51.** A developer claims that `LinkedList` is always faster for insertion. How would you evaluate that claim for a real workload?

**Q52.** A `CopyOnWriteArrayList` causes high allocation rates and garbage-collection pressure. What would you investigate and change?

**Q53.** How would you organize collections to retain only the latest 100 events for each user?

**Q54.** A collection holding millions of objects causes `OutOfMemoryError`. How would you investigate retention, unnecessary data, and collection overhead?

**Q55.** How would you choose collections for a high-volume application when lookup speed, ordering, memory usage, update frequency, and concurrent access impose competing requirements?

---

# Part 1: Basic — Collection Types and Everyday Usage

## Q1. What is the difference between Collection and Collections in Java?

### The idea in one line

- **`Collection`** (singular) is an **interface**: the root of the collection family (`List`, `Set`, `Queue` all extend it).
- **`Collections`** (plural) is a **utility class** full of **static helper methods** that work on collections (sort, reverse, make unmodifiable, and so on).

Think of it like this: `Collection` is the **type of container** (a box), and `Collections` is the **toolbox** you use on those boxes.

### Collection: the interface

```
                 Iterable
                    |
                Collection
           /        |        \
        List       Set       Queue
         |          |          |
    ArrayList    HashSet    ArrayDeque
    LinkedList   TreeSet    PriorityQueue
```

It declares the common methods: `add()`, `remove()`, `contains()`, `size()`, `isEmpty()`, `iterator()`, `stream()`.

**Note:** `Map` is part of the Collections Framework but does **not** extend `Collection`, because it stores key-value pairs, not single elements.

### Collections: the utility class

```java
List<Integer> nums = new ArrayList<>(List.of(5, 2, 8, 1));

Collections.sort(nums);                          // [1, 2, 5, 8]
Collections.reverse(nums);                       // [8, 5, 2, 1]
Collections.shuffle(nums);
int max = Collections.max(nums);                 // 8
int freq = Collections.frequency(nums, 2);       // 1

List<Integer> readOnly = Collections.unmodifiableList(nums);
List<Integer> safe     = Collections.synchronizedList(nums);
List<String> empty     = Collections.emptyList();
```

| | `Collection` | `Collections` |
|---|---|---|
| What it is | Interface | Final class with a private constructor |
| Package | `java.util` | `java.util` |
| Purpose | Defines what a group of elements can do | Gives static helper methods for collections |
| You use it as | A type: `Collection<String> c` | A tool: `Collections.sort(list)` |

## Q2. When would you use an array instead of an ArrayList, and vice versa?

### Quick comparison

| Point | Array | ArrayList |
|---|---|---|
| Size | **Fixed** once created | **Grows automatically** |
| Primitives | Can hold `int`, `double` directly | Only objects (`Integer`): boxing needed |
| Memory | Very compact | Extra overhead (object headers, spare capacity) |
| Speed | Slightly faster (no bounds wrapper, no boxing) | Very fast, but boxing costs for numbers |
| Features | Only `length` and index access | `add`, `remove`, `contains`, `sort`, streams, and more |
| Generics | Not well supported (`new T[]` not allowed) | Full generics support |
| Type safety | Checked at runtime (`ArrayStoreException`) | Checked at compile time |

### Use an array when

- The **size is fixed and known**: days of the week, a 3x3 matrix, a fixed buffer.
- You store **lots of primitive numbers** and care about memory and speed (image pixels, counters, scientific data).

```java
int[] monthlySales = new int[12];              // fixed size, primitives, compact
byte[] buffer = new byte[8192];                // I/O buffer
```

- You are writing **low-level, performance-critical** code (inside algorithms, buffers).

### Use an ArrayList when

- The **size changes** or is not known in advance (records loaded from DB, items in a cart).
- You want convenient methods and **stream** support.
- It is part of an **API** (return `List<T>`, not arrays). Lists work better with generics and frameworks.

```java
List<Order> orders = new ArrayList<>();
orders.add(order);
orders.removeIf(o -> o.isCancelled());
```

**Practical rule:** use `List`/`ArrayList` by default in business code. Use arrays for fixed-size data, primitives in bulk, or low-level performance-sensitive code.

## Q3. How do List and Set differ in their handling of duplicates and ordering?

| Point | List | Set |
|---|---|---|
| Duplicates | **Allowed** | **Not allowed** (uses `equals()`/`hashCode()` or `compareTo()`) |
| Order | Keeps **insertion order**, accessible by index | Depends on the implementation |
| Index access | Yes: `get(0)`, `set(2, x)` | No index |
| Typical use | Ordered sequence: order lines, history | Unique items: user IDs, tags, permissions |

### Ordering in different Sets

| Set | Order |
|---|---|
| `HashSet` | **No guaranteed order** |
| `LinkedHashSet` | **Insertion order** |
| `TreeSet` | **Sorted order** (natural or by a `Comparator`) |

```java
List<String> list = new ArrayList<>(List.of("b", "a", "b", "c"));
// [b, a, b, c]   -> duplicates kept, insertion order kept

Set<String> hash = new HashSet<>(list);          // [a, b, c] (order NOT guaranteed)
Set<String> linked = new LinkedHashSet<>(list);  // [b, a, c] (insertion order)
Set<String> tree = new TreeSet<>(list);          // [a, b, c] (sorted)

boolean added = hash.add("a");                   // false: duplicate rejected
```

**Tip:** `Set.add()` returns `false` when the element already exists. That's an easy way to detect duplicates.

## Q4. What are the differences between ArrayList and LinkedList? When would you choose each?

### How they store data

- **`ArrayList`:** a **resizable array**. Elements sit next to each other in memory.
- **`LinkedList`:** a **doubly linked list**. Each element is a separate **node** holding the value plus pointers to the previous and next nodes.

```
ArrayList:   [ A | B | C | D | _ | _ ]        one block of memory

LinkedList:  null <- [A] <-> [B] <-> [C] <-> [D] -> null    separate nodes
```

### Performance

| Operation | ArrayList | LinkedList |
|---|---|---|
| `get(index)` | **O(1)** | O(n): must walk from one end |
| Add at end | **O(1)** amortized | O(1) |
| Add/remove at start | O(n): shifts all elements | **O(1)** |
| Add/remove in the middle (by index) | O(n): shift | O(n): walk to find the node, then O(1) to link |
| Remove using an iterator at current position | O(n): shift | **O(1)** |
| Memory per element | ~4-8 bytes (one reference) | ~24-40 bytes (node object + 2 extra pointers) |
| CPU cache friendliness | **Excellent** (contiguous) | Poor (nodes scattered in memory) |

### When to choose

**ArrayList: almost always.** Reading by index and adding at the end are by far the most common operations. Thanks to contiguous memory and CPU caches, it is usually faster than `LinkedList` even for many insertions (shifting memory with `System.arraycopy` is very fast).

**LinkedList: rarely.** Only if you truly add or remove a lot at **both ends** or through an iterator while traversing. Even then, **`ArrayDeque` is usually better** as a queue or stack.

```java
List<Order> orders = new ArrayList<>();    // default choice
Deque<Task> queue = new ArrayDeque<>();    // better than LinkedList for queue/stack use
```

## Q5. Does ArrayList maintain insertion order? How does that differ from maintaining sorted order?

**Yes.** `ArrayList` keeps elements in exactly the order you **add** them. Element 0 is the first one added (unless you insert at a specific index or sort the list).

### Insertion order vs sorted order

- **Insertion order:** the order in which elements were **added**. It says nothing about their values.
- **Sorted order:** the order based on the **values** (smallest to largest, alphabetical, or by a `Comparator`).

```java
List<Integer> list = new ArrayList<>();
list.add(30); list.add(10); list.add(20);
System.out.println(list);          // [30, 10, 20]   -> insertion order

Collections.sort(list);            // or list.sort(null)
System.out.println(list);          // [10, 20, 30]   -> sorted, but only right now
list.add(5);
System.out.println(list);          // [10, 20, 30, 5] -> NOT kept sorted automatically
```

### Collections that keep each kind of order

| Need | Use |
|---|---|
| Insertion order, duplicates allowed | `ArrayList` |
| Insertion order, unique elements | `LinkedHashSet` |
| Insertion order of keys | `LinkedHashMap` |
| **Always sorted**, unique | `TreeSet` |
| **Always sorted** keys | `TreeMap` |
| Only the smallest (or largest) quickly | `PriorityQueue` |

**Key point:** a `List` is sorted only **when you sort it**. A `TreeSet`/`TreeMap` keeps itself sorted **after every insert**, at O(log n) cost per operation.

## Q6. How do HashMap, LinkedHashMap, and TreeMap differ?

| Point | HashMap | LinkedHashMap | TreeMap |
|---|---|---|---|
| Internal structure | Hash table (array of buckets) | Hash table **+ doubly linked list** | **Red-black tree** |
| Key order | **No order** | **Insertion order** (or access order) | **Sorted** by key |
| `get` / `put` | **O(1)** average | O(1) average | **O(log n)** |
| Null key | One allowed | One allowed | **Not allowed** with natural ordering (`NullPointerException`) |
| Key needs | `equals()` + `hashCode()` | `equals()` + `hashCode()` | `Comparable` or a `Comparator` |
| Extra features | None | Access order: easy **LRU cache** | `firstKey`, `floorKey`, `headMap`, `subMap` (range queries) |

### Example

```java
Map<String, Integer> hash = new HashMap<>();
Map<String, Integer> linked = new LinkedHashMap<>();
Map<String, Integer> tree = new TreeMap<>();

for (String k : List.of("banana", "apple", "cherry")) {
    hash.put(k, k.length()); linked.put(k, k.length()); tree.put(k, k.length());
}
// hash   -> {banana=6, cherry=6, apple=5}   (any order)
// linked -> {banana=6, apple=5, cherry=6}   (insertion order)
// tree   -> {apple=5, banana=6, cherry=6}   (sorted)
```

### When to use which

- **`HashMap`:** the default when you only need fast lookup by key.
- **`LinkedHashMap`:** when order matters for output (JSON responses, reports) or you need an **LRU cache**.
- **`TreeMap`:** when you need **sorted keys** or **range queries**: "all transactions between 10:00 and 11:00", "the price slab just below this amount".

```java
TreeMap<Integer, String> slabs =
        new TreeMap<>(Map.of(0, "5%", 50_000, "10%", 100_000, "15%"));
slabs.floorEntry(75_000).getValue();      // "10%": the largest key <= 75000
```

## Q7. What is the difference between HashSet and TreeSet?

| Point | HashSet | TreeSet |
|---|---|---|
| Backed by | `HashMap` | `TreeMap` (red-black tree) |
| Order | **No order** | **Sorted** (natural or `Comparator`) |
| `add` / `remove` / `contains` | **O(1)** average | O(log n) |
| Null | One `null` allowed | Not allowed with natural ordering |
| Duplicate check uses | `hashCode()` + `equals()` | `compareTo()` / `compare()` (**not** `equals`) |
| Extra methods | None | `first()`, `last()`, `floor()`, `ceiling()`, `headSet()`, `tailSet()`, `subSet()` |

```java
Set<Integer> hs = new HashSet<>(List.of(50, 10, 40, 20));   // e.g. [50, 20, 40, 10]
TreeSet<Integer> ts = new TreeSet<>(List.of(50, 10, 40, 20));  // [10, 20, 40, 50]

ts.first();          // 10
ts.ceiling(25);      // 40: smallest element >= 25
ts.headSet(40);      // [10, 20]
```

### When to use which

- **`HashSet`:** fastest way to keep unique items and check "is it present?".
- **`TreeSet`:** when you need the unique items **sorted**, or need "nearest value" lookups (time slots, price ranges, leaderboards).

**Important:** `TreeSet` treats two elements as duplicates if `compareTo()` returns **0**, even if `equals()` says they are different (see Q29).

## Q8. How does HashMap differ from Hashtable?

| Point | HashMap | Hashtable |
|---|---|---|
| Thread-safe | **No** | Yes: **every method is `synchronized`** |
| Performance | Fast | Slower: one lock for the whole table |
| Null key / values | **One null key, many null values** | **No nulls at all** (`NullPointerException`) |
| Since | Java 1.2 (Collections Framework) | Java 1.0 (legacy) |
| Iteration | Fail-fast `Iterator` | `Enumeration` (not fail-fast) and fail-fast `Iterator` |
| Parent class | `AbstractMap` | `Dictionary` (obsolete) |
| Collision handling | Linked list, then **tree** after 8 entries (Java 8) | Linked list only |

```java
Map<String, String> hm = new HashMap<>();
hm.put(null, "ok");               // allowed

Map<String, String> ht = new Hashtable<>();
ht.put(null, "x");                // NullPointerException
```

### Which to use today

- **Single thread:** `HashMap`.
- **Multiple threads:** **`ConcurrentHashMap`**, not `Hashtable`. It is much faster under concurrency because it does not lock the whole map for every operation.
- **`Hashtable` is legacy.** Use it only when old APIs require it.

## Q9. What is the difference between Comparable and Comparator? Give a practical example.

### The idea in one line

- **`Comparable`:** the class defines its **own natural order** inside itself (`compareTo`). **One** order per class.
- **`Comparator`:** a **separate object** that defines an order from the outside (`compare`). You can have **many** orders.

| Point | Comparable | Comparator |
|---|---|---|
| Package | `java.lang` | `java.util` |
| Method | `compareTo(T other)` | `compare(T a, T b)` |
| Where written | Inside the class itself | Outside the class (lambda, separate class) |
| Number of orders | One (the natural order) | As many as you need |
| Changes the class? | Yes | No: works even for classes you can't edit |
| Used by | `Collections.sort(list)`, `TreeSet`, `TreeMap` by default | `list.sort(cmp)`, `new TreeSet<>(cmp)` |

### Return value rule

Negative if the first is **smaller**, zero if **equal**, positive if **bigger**.

### Example

```java
public class Employee implements Comparable<Employee> {
    private final int id;
    private final String name;
    private final double salary;
    // constructor and getters ...

    @Override
    public int compareTo(Employee other) {
        return Integer.compare(this.id, other.id);    // natural order: by id
    }
}

List<Employee> emps = new ArrayList<>(loadEmployees());

Collections.sort(emps);                                       // by id (Comparable)

emps.sort(Comparator.comparing(Employee::getName));           // by name
emps.sort(Comparator.comparingDouble(Employee::getSalary).reversed());   // salary high->low
emps.sort(Comparator.comparing(Employee::getDepartment)
          .thenComparing(Employee::getName));                 // dept, then name
```

**Practical guideline:** give a class a `Comparable` only if it has one **obvious** natural order (IDs, dates, money). For everything else (sort by name for a report, by salary for a dashboard), use a `Comparator`.

## Q10. What are the different ways to iterate over a HashMap?

```java
Map<String, Integer> stock = new HashMap<>(Map.of("pen", 10, "book", 5, "bag", 2));
```

### 1. entrySet() with for-each: the most common and efficient

```java
for (Map.Entry<String, Integer> e : stock.entrySet()) {
    System.out.println(e.getKey() + " = " + e.getValue());
}
```

### 2. keySet(): when you only need keys

```java
for (String item : stock.keySet()) { System.out.println(item); }
```

Avoid `keySet()` + `get(key)` when you need values too: it does a second lookup for every key.

### 3. values(): when you only need values

```java
int total = 0;
for (int qty : stock.values()) total += qty;
```

### 4. forEach with a lambda (Java 8)

```java
stock.forEach((item, qty) -> System.out.println(item + " -> " + qty));
```

### 5. Iterator: when you need to remove while iterating

```java
Iterator<Map.Entry<String, Integer>> it = stock.entrySet().iterator();
while (it.hasNext()) {
    if (it.next().getValue() < 3) it.remove();       // safe removal
}
// Simpler in Java 8+: stock.entrySet().removeIf(e -> e.getValue() < 3);
```

### 6. Streams: for filtering, transforming and collecting

```java
List<String> lowStock = stock.entrySet().stream()
    .filter(e -> e.getValue() < 5)
    .map(Map.Entry::getKey)
    .sorted()
    .toList();
```

**Note:** `HashMap` iteration order is **not guaranteed**. Use `LinkedHashMap` or `TreeMap` if order matters.

## Q11. How would you remove duplicates from a collection while preserving insertion order?

### Option 1: LinkedHashSet (simplest)

```java
List<String> input = List.of("pune", "delhi", "pune", "goa", "delhi");

List<String> unique = new ArrayList<>(new LinkedHashSet<>(input));
// [pune, delhi, goa]
```

`LinkedHashSet` rejects duplicates **and** remembers the insertion order. O(n) time.

### Option 2: Streams with distinct()

```java
List<String> unique = input.stream().distinct().toList();
// [pune, delhi, goa]   distinct() keeps the first occurrence, in encounter order
```

### Option 3: Remove duplicates based on one field (for example, the same email)

`distinct()` uses `equals()`. To de-duplicate by a field, keep a set of keys already seen:

```java
Set<String> seenEmails = new HashSet<>();
List<Customer> uniqueCustomers = customers.stream()
    .filter(c -> seenEmails.add(c.getEmail()))      // add() returns false for duplicates
    .toList();
```

Or with a `LinkedHashMap` (also allows "keep the last one" with a merge function):

```java
Collection<Customer> unique = customers.stream()
    .collect(Collectors.toMap(Customer::getEmail, c -> c,
                              (first, second) -> first,   // keep the first one
                              LinkedHashMap::new))
    .values();
```

**Remember:** for custom objects, `HashSet`/`distinct()` need a correct `equals()` and `hashCode()`.

## Q12. Which collection would you use to process tasks by priority rather than arrival time?

**`PriorityQueue`.** It always gives you the element with the **highest priority first** (by default, the **smallest** value), no matter when it was added.

### How it works

Internally it is a **binary heap** stored in an array:

- `offer()` / `add()`: O(log n)
- `poll()` (remove the top): O(log n)
- `peek()` (look at the top): O(1)

```java
record Task(String name, int priority) { }      // 1 = most urgent

PriorityQueue<Task> queue = new PriorityQueue<>(
    Comparator.comparingInt(Task::priority));

queue.offer(new Task("Send newsletter", 5));
queue.offer(new Task("Fix payment outage", 1));
queue.offer(new Task("Generate report", 3));

while (!queue.isEmpty()) {
    System.out.println(queue.poll().name());
}
// Fix payment outage
// Generate report
// Send newsletter
```

### Things to know

- **Iterating** a `PriorityQueue` (for-each or `toString()`) does **not** give sorted order. Only `poll()` gives elements in priority order.
- **Equal priorities** come out in no guaranteed order. If you need first-come-first-served within the same priority, add a **sequence number** as a tie-breaker:

```java
Comparator.comparingInt(Task::priority).thenComparingLong(Task::sequenceNo)
```

- **Max-heap** (largest first): `new PriorityQueue<>(Comparator.reverseOrder())`.
- **Not thread-safe.** For multiple threads, use **`PriorityBlockingQueue`**. For tasks that run at a certain time, use **`DelayQueue`** or a `ScheduledExecutorService`.
- **Starvation:** low-priority tasks may never run if high-priority ones keep coming. Solutions include **aging** (raise priority over time); see Category 7, Q75.

## Q13. What is a BlockingQueue, and how does it differ from a regular Queue?

### The idea in one line

A **`BlockingQueue`** is a **thread-safe** queue that can **make threads wait**: a consumer waits when the queue is **empty**, and a producer waits when the queue is **full**. It's the standard tool for the **producer-consumer** pattern.

### Difference from a normal Queue

| Situation | Regular `Queue` (`ArrayDeque`, `LinkedList`) | `BlockingQueue` |
|---|---|---|
| Thread-safe | No | **Yes** |
| Take from empty queue | `poll()` returns `null` immediately | `take()` **waits** until an element arrives |
| Add to full queue | No capacity limit (or exception) | `put()` **waits** until there is space |
| Timeouts | No | `offer(e, timeout)`, `poll(timeout)` |
| Null elements | Some allow it | **Not allowed** |

### The four styles of methods

| | Throws exception | Returns special value | Blocks | Times out |
|---|---|---|---|---|
| Insert | `add(e)` | `offer(e)` | `put(e)` | `offer(e, time, unit)` |
| Remove | `remove()` | `poll()` | `take()` | `poll(time, unit)` |

### Example: producer and consumer

```java
BlockingQueue<Order> queue = new ArrayBlockingQueue<>(100);     // bounded: max 100

// Producer thread
executor.submit(() -> {
    for (Order o : incomingOrders()) queue.put(o);   // waits if 100 orders are pending
    return null;
});

// Consumer thread
executor.submit(() -> {
    while (!Thread.currentThread().isInterrupted()) {
        Order o = queue.take();                     // waits if empty: no busy loop
        process(o);
    }
    return null;
});
```

### Common implementations

| Class | Notes |
|---|---|
| `ArrayBlockingQueue` | Bounded, array-based, one lock |
| `LinkedBlockingQueue` | Optionally bounded (**unbounded by default**: be careful), separate locks for put and take |
| `PriorityBlockingQueue` | Unbounded, priority order |
| `DelayQueue` | An element becomes available only after its delay expires |
| `SynchronousQueue` | Capacity zero: each `put` waits for a `take` (direct hand-off) |
| `LinkedTransferQueue` | The producer can wait until a consumer actually receives the element |

`ThreadPoolExecutor` uses a `BlockingQueue` internally to hold tasks waiting for a worker thread.

## Q14. What are concurrent collections, and when would you use them?

### The idea in one line

**Concurrent collections** (in `java.util.concurrent`) are collections designed to be used by **many threads at the same time**, safely and with **good performance**, without wrapping everything in one big lock.

### Why not just use synchronized wrappers?

`Collections.synchronizedMap(map)` and `Hashtable` put **one lock on the whole collection**. Only one thread can work at a time, so they become a bottleneck under load. You also still need manual locking for iteration and for "check-then-act" steps.

Concurrent collections use smarter techniques: **lock-free CAS operations**, **fine-grained locks**, or **copy-on-write**, plus **atomic compound methods** (`putIfAbsent`, `computeIfAbsent`, `merge`).

### The main ones

| Collection | Use it for |
|---|---|
| `ConcurrentHashMap` | Shared key-value data: caches, counters, sessions, registries |
| `ConcurrentSkipListMap` / `ConcurrentSkipListSet` | Shared data that must stay **sorted** |
| `CopyOnWriteArrayList` / `CopyOnWriteArraySet` | **Read-heavy, rarely changed** lists: listeners, config, feature flags |
| `ConcurrentLinkedQueue` / `ConcurrentLinkedDeque` | **Non-blocking** thread-safe queue |
| `BlockingQueue` family | Producer-consumer hand-off with waiting |

### Example

```java
ConcurrentHashMap<String, LongAdder> hitsPerApi = new ConcurrentHashMap<>();

// Called from many request threads at once
public void recordHit(String api) {
    hitsPerApi.computeIfAbsent(api, k -> new LongAdder()).increment();
}
```

### When to use them

- Data is **shared between threads** and **changed** while being read: in-memory caches, request counters, rate-limiter buckets, session registries, work queues.

### Things to remember

- Their iterators are **weakly consistent** (or snapshot-based): they never throw `ConcurrentModificationException`, but they may not show the latest changes.
- They make **single operations** thread-safe. A **sequence** of operations is not automatically atomic; use the built-in atomic methods (see Q43).
- If data is **not shared** between threads, normal collections are faster and simpler.

# Part 2: Intermediate — Internal Behavior and Implementation

## Q15. How does an ArrayList grow internally? What costs are associated with its growth?

### How it works

An `ArrayList` keeps its elements in an internal array called **`elementData`**. It has two numbers:

- **size:** how many elements you added.
- **capacity:** how many slots the internal array has.

When the array is full and you add one more element:

1. A **new, bigger array** is created: **1.5 times** the old capacity (`newCapacity = old + old / 2`).
2. All existing elements are **copied** into the new array (`Arrays.copyOf`, which uses `System.arraycopy`).
3. The old array becomes garbage.

```
capacity 10:  [1 2 3 4 5 6 7 8 9 10]      add(11) -> full!
capacity 15:  [1 2 3 4 5 6 7 8 9 10 11 _ _ _ _]   new array, everything copied
```

**Default capacity:** `new ArrayList<>()` starts with an **empty** array and allocates **10** slots on the first `add()` (lazy allocation, since Java 8).

### The costs

- **Copying:** each resize copies **all** elements, which is O(n). It happens rarely, so `add()` is still **O(1) amortized** (on average).
- **Memory spikes:** during a resize, **both** the old and the new array exist at the same time. For a list of 10 million references, that's a temporary jump of roughly 1.5 times the memory.
- **Garbage:** every old array must be collected. Large arrays may go directly to the old generation and stress the GC.
- **Unused space:** after growth, up to a third of the array can be empty. The list **never shrinks by itself**, even after `remove()` or `clear()`.

### How to reduce the cost

```java
List<Order> orders = new ArrayList<>(expectedCount);   // presize when you know the size

list.ensureCapacity(1_000_000);                        // grow once before bulk adds
((ArrayList<Order>) list).trimToSize();                // free unused space
```

## Q16. How do HashMap.put() and HashMap.get() work internally?

### The structure

A `HashMap` is an **array of buckets** (`Node<K,V>[] table`). Each bucket holds a **linked list** (or a **red-black tree**) of entries. Each node stores `hash`, `key`, `value` and `next`.

```
table (size 16)
[0] -> null
[1] -> (key "pen", 10) -> (key "cap", 4)       <- collision: same bucket
[2] -> null
[3] -> (key "book", 5)
...
[15] -> null
```

### put(key, value): step by step

1. **Calculate the hash:** `hash = key.hashCode() ^ (key.hashCode() >>> 16)`. The extra XOR mixes the high bits into the low bits, so keys spread better.
2. **Find the bucket index:** `index = (table.length - 1) & hash`. Because the table size is always a **power of 2**, this is a fast version of `hash % length`.
3. **If the bucket is empty:** create a new node there.
4. **If the bucket has nodes:** walk them. For each node, check `node.hash == hash && (node.key == key || key.equals(node.key))`.
   - **Match found:** **replace** the value and return the old value.
   - **No match:** add a new node at the **end** of the list (or into the tree).
5. If the list in that bucket becomes long (8 or more), it may be **converted into a tree** (Q17).
6. Increase `size`. If `size > threshold` (capacity x load factor), **resize** (Q19).

`null` keys are allowed: their hash is treated as 0, so they always go to bucket 0.

### get(key): step by step

1. Calculate the same `hash`.
2. Find the bucket with the same `index` formula.
3. Check the first node, then walk the list (or search the tree), comparing **hash first** (cheap), then `==`, then **`equals()`**.
4. Return the value, or `null` if not found.

```java
Map<String, Integer> stock = new HashMap<>();
stock.put("pen", 10);      // hash("pen") -> bucket i -> new node
stock.put("pen", 12);      // same bucket, equals() matches -> value replaced, returns 10
stock.get("pen");          // 12
```

### Performance

- **Average:** O(1) for both, if `hashCode()` spreads keys well.
- **Worst case:** O(n) with a long linked list, improved to **O(log n)** in Java 8 when the bucket becomes a tree.

**Note:** `get()` returning `null` can mean "key not present" **or** "key mapped to `null`". Use `containsKey()` when that difference matters.

## Q17. How does HashMap handle collisions? What changed with Java 8, and when can a bucket become a tree?

### What is a collision?

Two different keys land in the **same bucket**. This happens when their hash codes are equal, or when different hash codes map to the same index.

### How it's handled: chaining

Entries in the same bucket are kept in a **linked list**. On lookup, the map walks the list and uses `equals()` to find the right key.

**Before Java 8:** the bucket was **always** a linked list. If many keys collided, lookups became **O(n)**. Attackers could exploit this by sending many keys with the same hash (for example, HTTP parameters), causing a **denial of service (hash-flooding attack)**.

### Java 8 change: treeification

A long list in a bucket is converted into a **red-black tree** (`TreeNode`), so the worst case becomes **O(log n)**.

### When a bucket becomes a tree

Both conditions must be true:

| Constant | Value | Meaning |
|---|---|---|
| `TREEIFY_THRESHOLD` | **8** | A bucket's list reaches 8 or more nodes |
| `MIN_TREEIFY_CAPACITY` | **64** | The table has at least 64 buckets |
| `UNTREEIFY_THRESHOLD` | **6** | A tree shrinks back to a list at 6 or fewer nodes (during resize) |

If the table is **smaller than 64**, the map **resizes** instead of treeifying, because a bigger table will usually spread the keys out anyway.

### How the tree orders keys

The tree is ordered by **hash value** first. If hashes are equal and the keys are **`Comparable`**, it uses `compareTo()`. Otherwise it uses a tie-breaking rule (class name, then identity hash). So making keys `Comparable` helps a badly-hashed map perform better.

### Other Java 8 changes

- New nodes are added at the **tail** of the list (Java 7 added at the head, which could create an infinite loop if several threads resized at once).
- A simpler hash function (one XOR shift instead of several).

**In practice:** treeification is a **safety net**. With a good `hashCode()`, buckets rarely have more than one or two entries.

## Q18. What are capacity, load factor, and resize threshold in a HashMap? What does the default load factor of 0.75 mean?

### The three terms

- **Capacity:** the number of **buckets** (the length of the internal array). Default **16**. Always a **power of 2**.
- **Load factor:** how **full** the map may get before it grows. Default **0.75**.
- **Threshold:** `capacity x load factor`. When the number of entries (`size`) goes **above** this, the map **doubles** its capacity.

```
capacity 16 x load factor 0.75 = threshold 12
-> adding the 13th entry triggers a resize to 32 buckets (new threshold 24)
```

### What 0.75 means

When the map is **75% full**, it grows. It is a **balance between memory and speed**:

| Load factor | Effect |
|---|---|
| Lower (e.g. 0.5) | Fewer collisions, faster lookups, but **more memory** (more empty buckets) and more frequent resizes |
| **0.75 (default)** | Good balance: the expected chain length stays very short |
| Higher (e.g. 1.0 or more) | Less memory, but **more collisions** and slower lookups |

With 0.75 and a good hash function, the chance of a bucket having 8 entries is tiny (statistically about 1 in 10 million), which is why 8 was chosen as the tree threshold.

### Choosing the initial capacity

If you know you will store about `n` entries, size the map so it never resizes:

```java
int expected = 10_000;
Map<String, User> users = new HashMap<>((int) (expected / 0.75f) + 1);

// Java 19+: does the calculation for you
Map<String, User> users2 = HashMap.newHashMap(expected);
```

Note: `new HashMap<>(10_000)` does **not** mean "room for 10,000 entries". It means about 10,000 buckets (rounded up to 16,384), which holds about 12,288 entries before resizing.

## Q19. What happens during a HashMap resize, and why can resizing be expensive?

### What happens

When `size > threshold`:

1. A **new array**, **twice** as big, is created.
2. **Every entry** is moved into the new array (**rehashing**).
3. The threshold doubles.

### The Java 8 shortcut: no need to recompute the bucket from scratch

Because the size doubles (a power of 2), each entry either:

- **stays** at the same index `i`, or
- **moves** to index `i + oldCapacity`.

The map checks just **one bit**: `(hash & oldCapacity) == 0` -> stays, otherwise moves. Each old bucket is split into a "low" list and a "high" list, keeping the relative order.

```
old capacity 16: key with hash ...0 0101 -> bucket 5
new capacity 32: check bit 16:
   hash ...0 0101 -> bit is 0 -> stays at bucket 5
   hash ...1 0101 -> bit is 1 -> moves to bucket 21 (5 + 16)
```

### Why it can be expensive

- **O(n) work:** every entry is visited and moved. With millions of entries, one `put()` call can suddenly take much longer than usual (a **latency spike**).
- **Memory spike:** the old and new arrays exist **at the same time**.
- **GC pressure:** the large old array becomes garbage. Big arrays may be allocated straight into the old generation.
- **Repeated resizes:** growing from 16 to 1 million entries resizes about **17 times**.
- **Not thread-safe:** if threads modify a plain `HashMap` during a resize, entries can be **lost**. In Java 7 the resize could even create a **cycle**, causing an infinite loop at 100% CPU.

### How to avoid it

- **Presize** the map when the expected size is known (Q18).
- Use **`ConcurrentHashMap`** for shared maps: it resizes safely and lets multiple threads help move the buckets.

## Q20. How do HashMap, Hashtable, and ConcurrentHashMap differ in their treatment of null keys and values?

| | Null key | Null value |
|---|---|---|
| `HashMap` | **Allowed (one)** | **Allowed (many)** |
| `LinkedHashMap` | Allowed (one) | Allowed |
| `TreeMap` | **Not allowed** with natural ordering (a custom `Comparator` may allow it) | Allowed |
| `Hashtable` | **Not allowed** (`NullPointerException`) | **Not allowed** |
| `ConcurrentHashMap` | **Not allowed** | **Not allowed** |

### Why ConcurrentHashMap rejects nulls: ambiguity

In a single-threaded `HashMap`, `get(key)` returning `null` is ambiguous, but you can check:

```java
if (map.containsKey(key)) { /* the value really is null */ }
```

In a **concurrent** map, this check is **not reliable**: another thread can add or remove the key **between** `get()` and `containsKey()`. So the map couldn't tell you whether `null` means "absent" or "present with a null value".

By forbidding nulls, **`null` from `get()` always means "no mapping"**. This also makes atomic methods like `putIfAbsent`, `computeIfAbsent` and `merge` unambiguous.

```java
ConcurrentHashMap<String, String> chm = new ConcurrentHashMap<>();
chm.put("k", null);                    // NullPointerException
chm.get("missing");                    // null -> definitely absent
```

**Hashtable** rejects nulls simply because it calls `key.hashCode()` and `value.equals()` directly (it's a design from Java 1.0).

### Practical advice

Avoid storing `null` values even in a `HashMap`. Use `Optional`, a special marker value, or simply leave the key out. Code is clearer, and switching to a `ConcurrentHashMap` later won't break.

## Q21. How does HashSet work internally, and how does it determine whether an element is a duplicate?

### Internally, it is a HashMap

A `HashSet` holds a private **`HashMap`**. Each element is stored as a **key**, and every value is the same dummy object called **`PRESENT`**.

```java
// Simplified from the JDK source
public class HashSet<E> {
    private transient HashMap<E, Object> map = new HashMap<>();
    private static final Object PRESENT = new Object();

    public boolean add(E e)         { return map.put(e, PRESENT) == null; }
    public boolean contains(Object o) { return map.containsKey(o); }
    public boolean remove(Object o) { return map.remove(o) == PRESENT; }
}
```

### How a duplicate is detected

Exactly like a `HashMap` key lookup:

1. Compute `hashCode()` of the new element and find its **bucket**.
2. Compare it with elements already in that bucket: first the **hash**, then `==`, then **`equals()`**.
3. If any match, it's a **duplicate**: `add()` returns **`false`** and the set is unchanged (the original element stays).

```java
Set<String> set = new HashSet<>();
set.add("java");     // true
set.add("java");     // false: duplicate
```

### For custom objects

You **must** override **both** `equals()` and `hashCode()`, using the same fields. Otherwise two "equal" objects end up in different buckets and both get added.

```java
record Customer(String email) { }          // records generate equals/hashCode
Set<Customer> s = new HashSet<>();
s.add(new Customer("a@x.com"));
s.add(new Customer("a@x.com"));             // rejected: size stays 1
```

Related: `LinkedHashSet` is backed by a `LinkedHashMap` (keeps insertion order), and `TreeSet` by a `TreeMap` (uses `compareTo()` instead of `equals()`).

## Q22. How does TreeMap maintain sorted keys?

### It's a red-black tree

`TreeMap` stores entries in a **red-black tree**: a **self-balancing binary search tree**.

- **Binary search tree rule:** for every node, keys in the **left** subtree are **smaller**, keys in the **right** subtree are **larger**.
- **Self-balancing:** after each insert or delete, the tree **recolors** nodes (red/black) and **rotates** branches so it never gets too tall. Its height stays around **log n**.

```
              [40]
            /      \
         [20]      [60]
         /  \      /  \
      [10] [30] [50] [70]
```

### How a put works

1. Start at the root. **Compare** the new key with the node's key, using `compareTo()` (natural order) or the `Comparator` given in the constructor.
2. Go **left** if smaller, **right** if larger.
3. If the comparison returns **0**, the key already exists: **replace** the value.
4. Otherwise, attach a new node at the empty spot, then **rebalance**.

Because the tree is always ordered, an **in-order walk** (left, node, right) gives the keys in **sorted order**. That's why iterating a `TreeMap` gives sorted output.

### Performance

`get`, `put`, `remove`, `firstKey`, `floorKey`, `ceilingKey`: all **O(log n)**.

### Important points

- Keys are compared with **`compareTo()`/`compare()`**, **not** `equals()`. Keep the comparison consistent with `equals()` to avoid surprises (Q29).
- Keys must be `Comparable` or you must pass a `Comparator`, otherwise you get a `ClassCastException`.
- Natural ordering does not allow `null` keys.

```java
TreeMap<LocalTime, String> schedule = new TreeMap<>();
schedule.put(LocalTime.of(14, 0), "Design review");
schedule.put(LocalTime.of(9, 30), "Standup");
schedule.put(LocalTime.of(11, 0), "Interview");

schedule.firstEntry();                         // 09:30 Standup
schedule.ceilingEntry(LocalTime.of(10, 0));    // 11:00 Interview: next meeting after 10:00
schedule.headMap(LocalTime.NOON);              // all meetings before noon
```

## Q23. What is EnumMap? When might it be preferable to a HashMap?

### The idea in one line

**`EnumMap`** is a `Map` whose keys are **enum constants**. Internally it is just an **array indexed by the enum's ordinal number**, which makes it extremely fast and compact.

```java
enum OrderStatus { CREATED, PAID, SHIPPED, DELIVERED, CANCELLED }

Map<OrderStatus, Long> countByStatus = new EnumMap<>(OrderStatus.class);
countByStatus.put(OrderStatus.PAID, 120L);
countByStatus.put(OrderStatus.CREATED, 45L);

System.out.println(countByStatus);
// {CREATED=45, PAID=120}   -> always in the order the enum constants are declared
```

### Why it can be better than HashMap for enum keys

| Point | EnumMap | HashMap |
|---|---|---|
| Lookup | Array index by `ordinal()`: no hashing, no collisions | Hash, bucket, `equals()` |
| Memory | One small array, no entry objects | Node object for every entry |
| Iteration order | **Enum declaration order** (predictable) | No order |
| Null key | Not allowed | Allowed |
| Type safety | Only keys of that enum type | Any key |

### When to use it

- Counting or grouping by an enum: orders by status, tickets by priority.
- Strategy or handler lookup by type:

```java
Map<PaymentType, PaymentHandler> handlers = new EnumMap<>(PaymentType.class);
handlers.put(PaymentType.UPI, upiHandler);
handlers.put(PaymentType.CARD, cardHandler);
handlers.get(order.paymentType()).process(order);
```

- With streams:

```java
Map<OrderStatus, Long> counts = orders.stream().collect(
    Collectors.groupingBy(Order::status,
        () -> new EnumMap<>(OrderStatus.class), Collectors.counting()));
```

The matching set type is **`EnumSet`**, which is stored as a **bit vector**: very fast and small, ideal for flags and permissions.

`EnumMap` is **not thread-safe**; wrap it with `Collections.synchronizedMap()` if it is shared and changed by several threads.

## Q24. How does IdentityHashMap differ from HashMap in its treatment of keys?

### The idea in one line

- **`HashMap`** compares keys with **`equals()`** and `hashCode()`: two **equal** objects are the **same key**.
- **`IdentityHashMap`** compares keys with **`==`** and `System.identityHashCode()`: only the **very same object** is the same key.

```java
String a = new String("id");
String b = new String("id");          // equal content, different objects

Map<String, Integer> hash = new HashMap<>();
hash.put(a, 1);
hash.put(b, 2);
hash.size();          // 1: a.equals(b), so b replaced a

Map<String, Integer> identity = new IdentityHashMap<>();
identity.put(a, 1);
identity.put(b, 2);
identity.size();      // 2: different objects, so two keys
```

### Other internal differences

- Uses **linear probing** in a single array (keys and values stored next to each other) instead of buckets of nodes. That makes it faster and smaller for its use cases.
- It deliberately **breaks the general `Map` contract**, which says to use `equals()`. The Javadoc warns about this.

### When it is used

- **Object graph algorithms:** deep copy, serialization, or graph traversal, where you need to remember "have I already visited **this exact object**?" even if another object is `equals()` to it.
- **Proxies and frameworks** that track specific object instances (for example, Hibernate's persistence context tracks entity instances by identity).
- **Topology-preserving copies:** knowing that two references point to the same object.

```java
Map<Object, Object> visited = new IdentityHashMap<>();   // avoid infinite loops on cycles
```

It is **rarely** needed in business code. Using it by mistake causes "my key is there but I can't find it" bugs.

## Q25. How does WeakHashMap handle keys that are no longer strongly referenced? What limitations matter when considering it for a cache?

### How it works

`WeakHashMap` holds its **keys** through **weak references**. A weak reference does **not** keep an object alive. When **no other part of the program** holds a normal (strong) reference to a key, the garbage collector may remove the key object. The map then **automatically drops** that entry.

```java
Map<Object, String> map = new WeakHashMap<>();
Object key = new Object();
map.put(key, "metadata");

key = null;          // the only strong reference is gone
System.gc();         // only a hint, but after a GC...
// ...the entry will be removed the next time the map is used
```

Internally, the GC puts the cleared references into a **`ReferenceQueue`**. Every time you call `get`, `put`, `size`, and so on, the map checks that queue and removes ("expunges") the dead entries.

### Good use case

Attaching extra data to objects **whose lifetime is controlled by someone else**, without keeping those objects alive. For example, metadata for class loaders, listeners, or UI components. When the owner is gone, the extra data disappears too.

### Why it is usually a poor cache

**1. Entries are removed based on the key's reachability, not memory pressure or age.** Something like `cache.put(new String(id), value)` may be removed at the very next GC, because nobody else holds that key object. Your hit rate becomes unpredictable.

**2. Some keys are never removed.** String literals and interned strings, boxed small integers, and enum constants stay strongly reachable forever, so those entries never leave.

**3. Values can keep their own keys alive.** If the value refers to the key (directly or indirectly), the key never becomes weakly reachable, and the entry **leaks**.

**4. Keys are matched with `equals()`, not identity.** This mismatch with "weak identity" can surprise you.

**5. Not thread-safe.** Use `Collections.synchronizedMap()` if it is shared.

**6. No size limit, no TTL, no statistics.**

### What to use instead for caching

A real cache library such as **Caffeine**: size limits, time-based expiry, LRU/LFU-style eviction (W-TinyLFU), statistics and async loading. Or a distributed cache like **Redis** when data must be shared across instances.

```java
Cache<String, Product> cache = Caffeine.newBuilder()
    .maximumSize(10_000)
    .expireAfterWrite(Duration.ofMinutes(10))
    .recordStats()
    .build();
```

## Q26. Write code to sort custom objects using Comparable, then provide an alternative ordering using Comparator.

```java
public class Product implements Comparable<Product> {
    private final String sku;
    private final String name;
    private final BigDecimal price;
    private final int rating;

    public Product(String sku, String name, BigDecimal price, int rating) {
        this.sku = sku;
        this.name = name;
        this.price = price;
        this.rating = rating;
    }

    // Natural order: by SKU
    @Override
    public int compareTo(Product other) {
        return this.sku.compareTo(other.sku);
    }

    public String getSku()        { return sku; }
    public String getName()       { return name; }
    public BigDecimal getPrice()  { return price; }
    public int getRating()        { return rating; }

    @Override public String toString() { return sku + ":" + name + ":" + price; }
}
```

### Sorting with Comparable (natural order)

```java
List<Product> products = new ArrayList<>(List.of(
    new Product("P3", "Mouse", new BigDecimal("599"), 4),
    new Product("P1", "Keyboard", new BigDecimal("1299"), 5),
    new Product("P2", "Monitor", new BigDecimal("8999"), 4)));

Collections.sort(products);          // or products.sort(null)
// [P1:Keyboard:1299, P2:Monitor:8999, P3:Mouse:599]
```

### Alternative orders with Comparator

```java
// By price, low to high
products.sort(Comparator.comparing(Product::getPrice));

// By price, high to low
products.sort(Comparator.comparing(Product::getPrice).reversed());

// By rating (high first), then by name A-Z
products.sort(Comparator.comparingInt(Product::getRating).reversed()
                        .thenComparing(Product::getName));

// Case-insensitive name, with products having a null name last
products.sort(Comparator.comparing(Product::getName,
        Comparator.nullsLast(String.CASE_INSENSITIVE_ORDER)));
```

### Comparator as a reusable constant

```java
public static final Comparator<Product> BY_PRICE_THEN_NAME =
    Comparator.comparing(Product::getPrice).thenComparing(Product::getName);

TreeSet<Product> catalog = new TreeSet<>(BY_PRICE_THEN_NAME);
```

**Notes:**

- `Collections.sort` and `List.sort` use **TimSort**: O(n log n), and **stable** (equal elements keep their original order).
- Use `comparingInt` / `comparingDouble` for primitives to avoid boxing.

## Q27. How would you sort employees by salary and then by name?

```java
record Employee(String name, String department, BigDecimal salary) { }

List<Employee> emps = new ArrayList<>(List.of(
    new Employee("Ravi",  "IT", new BigDecimal("90000")),
    new Employee("Anita", "HR", new BigDecimal("75000")),
    new Employee("Kiran", "IT", new BigDecimal("90000")),
    new Employee("Bala",  "IT", new BigDecimal("75000"))));
```

### Salary ascending, then name ascending

```java
emps.sort(Comparator.comparing(Employee::salary)
                    .thenComparing(Employee::name));
// Anita 75000, Bala 75000, Kiran 90000, Ravi 90000
```

### Salary descending (highest first), then name ascending

```java
emps.sort(Comparator.comparing(Employee::salary, Comparator.reverseOrder())
                    .thenComparing(Employee::name));
// Kiran 90000, Ravi 90000, Anita 75000, Bala 75000
```

**Watch out:** `Comparator.comparing(Employee::salary).thenComparing(Employee::name).reversed()` would reverse **both** keys (names Z-A too). Put the reverse order only on the key that needs it, as above.

### With streams (returns a new list, original unchanged)

```java
List<Employee> sorted = emps.stream()
    .sorted(Comparator.comparing(Employee::salary).reversed()
                      .thenComparing(Employee::name))
    .toList();
```

Here `.reversed()` is called **before** `thenComparing`, so it only affects salary.

### Before Java 8 (for understanding)

```java
Collections.sort(emps, new Comparator<Employee>() {
    public int compare(Employee a, Employee b) {
        int bySalary = b.salary().compareTo(a.salary());      // descending
        return bySalary != 0 ? bySalary : a.name().compareTo(b.name());
    }
});
```

**Tips:**

- Use `BigDecimal.compareTo()` (not `equals()`) for amounts: `equals()` treats `75000.0` and `75000.00` as different.
- For names in real apps, consider case-insensitive or locale-aware sorting (`Collator`).

## Q28. How would you sort a map by its keys? How would sorting by values differ?

A `HashMap` has no order, so "sorting a map" really means producing a **sorted view or a new ordered map**.

```java
Map<String, Integer> sales = new HashMap<>(Map.of(
    "pune", 450, "delhi", 900, "goa", 120, "mumbai", 900));
```

### Sort by keys

**Option 1: TreeMap.** It sorts keys automatically and **stays sorted**.

```java
Map<String, Integer> byKey = new TreeMap<>(sales);
// {delhi=900, goa=120, mumbai=900, pune=450}

Map<String, Integer> byKeyDesc = new TreeMap<>(Comparator.reverseOrder());
byKeyDesc.putAll(sales);
```

**Option 2: Streams into a LinkedHashMap** (a one-time sorted copy).

```java
Map<String, Integer> byKey2 = sales.entrySet().stream()
    .sorted(Map.Entry.comparingByKey())
    .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue,
                              (a, b) -> a, LinkedHashMap::new));
```

### Sort by values

There is **no map type that keeps itself sorted by value**, because values can repeat and change. You sort the **entries** and collect them into a **`LinkedHashMap`** (to keep that order).

```java
Map<String, Integer> byValueDesc = sales.entrySet().stream()
    .sorted(Map.Entry.<String, Integer>comparingByValue().reversed()
            .thenComparing(Map.Entry.comparingByKey()))     // tie-break on key
    .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue,
                              (a, b) -> a, LinkedHashMap::new));
// {delhi=900, mumbai=900, pune=450, goa=120}
```

### Key differences

| | Sort by key | Sort by value |
|---|---|---|
| Built-in sorted map | Yes: `TreeMap` | No |
| Stays sorted after updates | Yes, with `TreeMap` | No: it's a snapshot; re-sort after changes |
| Duplicates | Keys are unique | Values may repeat: add a **tie-breaker** for stable output |
| Result type | `TreeMap` or `LinkedHashMap` | `LinkedHashMap` (or a `List` of entries) |

**Common mistakes:**

- Collecting into a plain `HashMap` with `toMap(...)` without `LinkedHashMap::new`: the sort order is lost.
- **Don't** build a `TreeMap` with a comparator that compares **values** (looking them up in the original map). Equal values then compare as 0, so entries get silently dropped.
- If you only need the **top N** by value, use `.limit(n)`, or a `PriorityQueue` of size N for very large maps.

## Q29. What happens when a TreeSet comparison returns zero for two different objects?

**`TreeSet` treats them as the same element**, so the second one is **not added**. `TreeSet` (and `TreeMap`) use **only** `compareTo()`/`compare()` to decide equality. They never call `equals()`.

```java
record Employee(String id, String name, int salary) { }

Set<Employee> set = new TreeSet<>(Comparator.comparingInt(Employee::salary));
set.add(new Employee("E1", "Ravi", 50000));
set.add(new Employee("E2", "Anita", 50000));    // compare() = 0 -> seen as duplicate

System.out.println(set.size());                // 1: Anita silently lost!
```

The same happens in a `TreeMap`: the second `put` **replaces the value** but keeps the old key.

### Why this is dangerous

It's a **silent data loss** bug. No exception, no warning. Records just disappear from reports.

### Rule: make the comparator "consistent with equals"

If two objects are different (by `equals()`), the comparator should **not** return 0 for them. Add tie-breakers until each object is unique:

```java
Set<Employee> set = new TreeSet<>(
    Comparator.comparingInt(Employee::salary)
              .thenComparing(Employee::id));     // unique tie-breaker
// now both employees are kept, ordered by salary, then id
```

### Other places this shows up

- `HashSet` vs `TreeSet` giving **different sizes** for the same data.
- `BigDecimal`: `new BigDecimal("2.0").equals(new BigDecimal("2.00"))` is **false**, but `compareTo` returns **0**. A `HashSet` keeps both; a `TreeSet` keeps one.

```java
new HashSet<>(List.of(new BigDecimal("2.0"), new BigDecimal("2.00"))).size();  // 2
new TreeSet<>(List.of(new BigDecimal("2.0"), new BigDecimal("2.00"))).size();  // 1
```

**If you only need sorting with duplicates allowed**, don't use a `TreeSet`. Use a `List` and sort it, or a `PriorityQueue`.

## Q30. Why can subtracting numeric values inside compare() or compareTo() produce incorrect ordering?

### The common shortcut

```java
Comparator<Account> byBalance = (a, b) -> a.getBalance() - b.getBalance();   // DANGEROUS
```

It looks fine: negative if `a < b`, positive if `a > b`. But it breaks because of **integer overflow**.

### What goes wrong

An `int` can only hold values from **-2,147,483,648** to **2,147,483,647**. If the true difference is bigger than that, it **wraps around** and the **sign flips**.

```java
int a = Integer.MIN_VALUE;   // -2147483648
int b = 1;
int result = a - b;          // should be negative...
System.out.println(result);  // 2147483647: POSITIVE! So a is treated as "bigger" than b

int x = 2_000_000_000, y = -2_000_000_000;
System.out.println(x - y);   // -294967296: says x < y, which is wrong
```

The sort then gives **wrong order**. Even worse, the comparator becomes **inconsistent** (it breaks transitivity), and `TimSort` may throw:

```
java.lang.IllegalArgumentException: Comparison method violates its general contract!
```

### Problems with floating point too

```java
(a, b) -> (int) (a.getPrice() - b.getPrice())     // 0.3 - 0.1 = 0.2 -> cast to int = 0
```

The cast to `int` **cuts off** the decimals, so different prices are treated as **equal**. It also mishandles `NaN` and `-0.0`.

### The correct way

```java
(a, b) -> Integer.compare(a.getBalance(), b.getBalance())
(a, b) -> Long.compare(a.getId(), b.getId())
(a, b) -> Double.compare(a.getPrice(), b.getPrice())     // handles NaN and -0.0 too

Comparator.comparingInt(Account::getBalance)               // best: clear and safe
Comparator.comparingDouble(Product::getPrice)
```

These methods compare with `<` and `>`, so they never overflow.

## Q31. What do interviewers mean by "fail-fast" and "fail-safe" iterators? Distinguish fail-fast, snapshot, and weakly consistent iteration.

### Fail-fast

The iterator **throws `ConcurrentModificationException`** as soon as it notices the collection was **structurally changed** (an element added or removed) by anything other than the iterator itself.

**How:** the collection keeps a counter, **`modCount`**, that increases on every structural change. The iterator remembers the value when it was created (`expectedModCount`) and checks it on each `next()`.

**Used by:** `ArrayList`, `HashMap`, `HashSet`, `LinkedList` and most `java.util` collections.

```java
List<String> list = new ArrayList<>(List.of("a", "b", "c"));
for (String s : list) {
    if (s.equals("a")) list.remove(s);   // ConcurrentModificationException on the next step
}
```

**Important:** fail-fast is **best-effort**, a bug detector. It is **not** a thread-safety guarantee and may not detect every concurrent change.

### "Fail-safe": an informal term with two different meanings

"Fail-safe" is not an official Java term. It usually refers to iterators that **don't throw** when the collection changes. There are two different kinds:

**1. Snapshot iterators**

The iterator works on a **copy (snapshot)** of the data taken when it was created. Later changes are **never seen**.

- **Used by:** `CopyOnWriteArrayList`, `CopyOnWriteArraySet`.
- Can't remove through the iterator (`UnsupportedOperationException`).

```java
List<String> cow = new CopyOnWriteArrayList<>(List.of("a", "b"));
for (String s : cow) {
    cow.add("x");             // fine, but this loop never sees "x"
}
```

**2. Weakly consistent iterators**

The iterator walks the **live** collection. It never throws, and each element is returned at most once, but it **may or may not show** changes made after it was created.

- **Used by:** `ConcurrentHashMap`, `ConcurrentLinkedQueue`, `ConcurrentSkipListMap`, most `java.util.concurrent` collections.

### Comparison

| | Fail-fast | Snapshot | Weakly consistent |
|---|---|---|---|
| Throws on concurrent change | Yes (`ConcurrentModificationException`) | No | No |
| Sees changes after creation | Not applicable (it fails) | **Never** | **Maybe** |
| Extra memory | None | Full copy on each write | None |
| Examples | `ArrayList`, `HashMap` | `CopyOnWriteArrayList` | `ConcurrentHashMap` |

## Q32. How can ConcurrentModificationException occur in a single-threaded application?

The name suggests threads, but the most common cause is **one thread changing a collection while looping over it** with a for-each loop or iterator.

### Example 1: removing inside a for-each loop

```java
List<Integer> nums = new ArrayList<>(List.of(1, 2, 3, 4));
for (Integer n : nums) {
    if (n % 2 == 0) nums.remove(n);     // ConcurrentModificationException
}
```

The for-each loop uses a hidden `Iterator`. `nums.remove()` changes `modCount`, and the iterator's next `next()` call detects the mismatch.

### Example 2: modifying a map while iterating its keys

```java
for (String key : map.keySet()) {
    if (key.startsWith("tmp")) map.remove(key);      // CME
}
```

### Example 3: modifying through a callback

A loop calls a method, which (maybe deep inside another class) adds to the same list. For example, an event listener list where a listener unregisters itself during `notifyAll()`.

### Example 4: sub-list views

```java
List<Integer> sub = list.subList(0, 2);
list.add(99);              // change the parent list
sub.size();                // ConcurrentModificationException
```

### A tricky edge case: sometimes it does NOT throw

```java
List<String> l = new ArrayList<>(List.of("a", "b", "c"));
for (String s : l) {
    if (s.equals("b")) l.remove(s);     // removing the SECOND-TO-LAST element
}
System.out.println(l);                  // [a, c]: no exception, but "c" was never checked!
```

After removal, `size` becomes 2 and the cursor is at 2, so `hasNext()` returns `false` and the loop just ends. The check happens in `next()`, which is never called. This is why fail-fast is called **best-effort**: you can't rely on it to catch bugs.

**Fixes:** see Q33.

## Q33. How can you safely remove elements while iterating over a collection?

### 1. removeIf (Java 8): the simplest and fastest

```java
orders.removeIf(o -> o.getStatus() == Status.CANCELLED);
map.entrySet().removeIf(e -> e.getValue() == 0);
map.values().removeIf(v -> v.isExpired());
```

For `ArrayList`, `removeIf` is **O(n)**: it marks the elements first and then compacts the array once.

### 2. Iterator.remove()

```java
Iterator<Order> it = orders.iterator();
while (it.hasNext()) {
    Order o = it.next();
    if (o.isCancelled()) {
        it.remove();          // removes the current element, iterator stays in sync
    }
}
```

Use it when you need extra logic per element (logging, counting) along with removal. Note: on an `ArrayList`, each `it.remove()` shifts elements, so removing many items this way is O(n^2).

### 3. ListIterator: when you also need to add or replace

```java
ListIterator<String> it = names.listIterator();
while (it.hasNext()) {
    String n = it.next();
    if (n.isBlank()) it.remove();
    else it.set(n.trim());
}
```

### 4. Build a new collection (a functional style)

```java
List<Order> active = orders.stream().filter(o -> !o.isCancelled()).toList();
```

Good when you don't need to change the original list in place.

### 5. Index loop going backwards

```java
for (int i = list.size() - 1; i >= 0; i--) {
    if (shouldRemove(list.get(i))) list.remove(i);
}
```

Going **backwards** means the removal doesn't shift the elements you haven't checked yet. (Going forwards, you would skip the element after each removal.)

### 6. Concurrent collections

`ConcurrentHashMap` and `CopyOnWriteArrayList` allow modification during iteration without an exception (with the visibility rules from Q31).

## Q34. How does Collections.synchronizedList() work? What precautions are needed when iterating over it?

### How it works

It returns a **wrapper** around your list. **Every method** of the wrapper is wrapped in a `synchronized` block on one lock object (the **mutex**, which is the wrapper itself by default) and then delegates to the real list.

```java
// Simplified from the JDK source
static class SynchronizedList<E> implements List<E> {
    final List<E> list;
    final Object mutex;

    public boolean add(E e)    { synchronized (mutex) { return list.add(e); } }
    public E get(int index)    { synchronized (mutex) { return list.get(index); } }
    public int size()          { synchronized (mutex) { return list.size(); } }
    public Iterator<E> iterator() { return list.iterator(); }   // NOT synchronized!
}

List<String> safe = Collections.synchronizedList(new ArrayList<>());
```

So **each single call** is thread-safe. Only one thread at a time can use the list.

### Precaution 1: iteration must be locked manually

The `iterator()` is **not** protected, and iterating means **many** calls (`hasNext`, `next`). Another thread can change the list in between, causing `ConcurrentModificationException` or wrong results. The Javadoc says you **must** lock it yourself:

```java
synchronized (safe) {                 // lock on the WRAPPER object
    for (String s : safe) {
        process(s);
    }
}
```

This also applies to `forEach` on its streams (`safe.stream()`), and to iterating views such as `keySet()` of a `synchronizedMap` (lock on the **map**, not the key set).

### Precaution 2: compound actions are not atomic

```java
if (!safe.contains(x)) {     // thread A checks
    safe.add(x);             // thread B may add x in between -> duplicate
}

synchronized (safe) {        // fix: lock around the whole check-then-act
    if (!safe.contains(x)) safe.add(x);
}
```

### Precaution 3: never use the original list directly

All access must go through the wrapper. Keeping and using a reference to the inner `ArrayList` bypasses the lock.

### Performance

One lock for everything means **all threads queue up**, even for reads. Under heavy concurrency, prefer `CopyOnWriteArrayList` (read-heavy) or a concurrent queue or map, depending on the access pattern. Also, holding the lock during a long iteration blocks every other thread for the whole loop.

## Q35. How does ConcurrentHashMap achieve thread safety internally? How did its implementation change in Java 8?

### Java 7: segment locking

- The map was split into **segments** (16 by default). Each segment was like a small hash table with its **own `ReentrantLock`**.
- A write locked **only one segment**, so up to 16 threads could write at the same time (if they hit different segments).
- **Reads** usually didn't lock, thanks to `volatile` fields.
- **Limits:** concurrency was fixed by the segment count, and there was extra memory per segment.

```
Java 7:  [Segment 0 + lock] [Segment 1 + lock] ... [Segment 15 + lock]
              |  buckets          |  buckets              |  buckets
```

### Java 8 and later: per-bucket locking + CAS

Segments were removed. Now there is **one array of buckets**, like `HashMap`, and locking happens at the level of **a single bucket**:

1. **Reads (`get`) are lock-free.** The table and node fields are `volatile`, so a reader always sees completely written nodes.
2. **Inserting into an empty bucket uses CAS** (compare-and-swap): an atomic CPU instruction. No lock at all.
3. **Inserting into a non-empty bucket** uses `synchronized` on the **first node of that bucket only**. Threads working on different buckets never block each other.
4. **Long buckets become red-black trees** (same thresholds as `HashMap`).
5. **Size counting** uses a `LongAdder`-style approach (`baseCount` + `CounterCell[]`), so many threads updating the count don't fight over one variable. `size()` is therefore an **estimate** during concurrent updates. Use `mappingCount()` for large maps.
6. **Resizing is cooperative:** while a resize is in progress, other threads that try to write **help move buckets**. Moved buckets are marked with a `ForwardingNode`, so readers know to look in the new table.

```java
// Simplified idea of putVal() in Java 8
if (bucket is empty)       -> CAS the new node in (no lock)
else if (bucket is moving) -> help with the resize, then retry
else synchronized (firstNodeOfBucket) {
    walk the list or tree, update or append
}
```

### Atomic compound operations

```java
map.putIfAbsent(k, v);
map.computeIfAbsent(k, key -> loadValue(key));
map.compute(k, (key, old) -> old == null ? 1 : old + 1);
map.merge(word, 1, Integer::sum);
```

These run **atomically per key**.

### What it doesn't give you

- No locking of the **whole map**: operations across **several keys** are not atomic together.
- Iterators are **weakly consistent**; `size()` and `isEmpty()` are approximate under concurrent updates.

## Q36. How does Collections.synchronizedMap() differ from ConcurrentHashMap? Does synchronizing a normal map make them equivalent?

| Point | `Collections.synchronizedMap(map)` | `ConcurrentHashMap` |
|---|---|---|
| Locking | **One lock** for the whole map | Lock-free reads; locking **per bucket** for writes |
| Concurrent reads | Block each other | Fully parallel |
| Concurrent writes | One at a time | Parallel on different buckets |
| Iteration | **Fail-fast**: must lock manually | **Weakly consistent**: no lock, never throws |
| Atomic compound ops | Only if you lock around them | Built-in: `putIfAbsent`, `compute`, `merge` (atomic) |
| Null keys / values | Allowed (if the inner map allows) | **Not allowed** |
| Ordering | Keeps the inner map's order (`TreeMap`, `LinkedHashMap`) | No order |
| Scalability | Poor under contention | Very good |

### Are they equivalent? No

Both are "thread-safe" for single calls, but they behave very differently:

**1. Performance under load:** with 50 threads, `synchronizedMap` forces them to take turns, even for reads. `ConcurrentHashMap` lets them work in parallel.

**2. Compound operations:**

```java
// synchronizedMap: get-then-put from your own code is NOT atomic without a lock
synchronized (syncMap) {
    syncMap.put(k, syncMap.getOrDefault(k, 0) + 1);
}

// ConcurrentHashMap: atomic per key, no external lock
chm.merge(k, 1, Integer::sum);
```

(Since Java 8 the synchronized wrapper also overrides `compute`, `merge` and similar methods to run under its single lock, so those calls are atomic too, but every one of them locks the **whole** map.)

**3. Iteration:** `synchronizedMap` needs `synchronized (map) { ... }` around every loop, which blocks all other threads for the duration. `ConcurrentHashMap` needs no lock, but you might not see changes made during the loop.

**4. Nulls:** code that relies on `null` values breaks after switching to `ConcurrentHashMap`.

### When synchronizedMap is still reasonable

- **Low contention** and you need a specific map type's behaviour (ordering from `LinkedHashMap`/`TreeMap`, or `null` values).
- You need to lock the **entire map** for a consistent multi-key operation anyway.

For a **sorted** concurrent map, use `ConcurrentSkipListMap` instead of `synchronizedMap(new TreeMap<>())`.

## Q37. How does CopyOnWriteArrayList work? Which read/write patterns make it suitable or unsuitable?

### How it works

- Internally it holds a `volatile` array.
- **Reads** (`get`, iteration) just read the current array: **no locking at all**.
- **Every write** (`add`, `set`, `remove`) takes a lock, **copies the entire array**, changes the copy, and then **swaps** the reference to the new array.
- **Iterators** keep a reference to the array that existed when they were created, a **snapshot**. They never throw `ConcurrentModificationException` and never see later changes.

```
Before add("D"):  ref -> [A, B, C]
add("D"):         copy -> [A, B, C, D], then ref -> new array
Old iterators still read [A, B, C]
```

### Suitable when

- **Reads vastly outnumber writes** (hundreds or thousands of reads per write).
- The list is **small to medium** in size.
- You iterate often and want iteration **without locking** while other threads may add items.

**Classic examples:**

- **Event listener / observer lists:** listeners are added once and notified millions of times.
- **Configuration, routing rules, feature flags, allow lists:** loaded at startup and rarely refreshed.

```java
private final List<OrderListener> listeners = new CopyOnWriteArrayList<>();

public void register(OrderListener l) { listeners.add(l); }     // rare

public void publish(OrderEvent e) {                             // very frequent
    for (OrderListener l : listeners) l.onEvent(e);             // no lock, no CME
}
```

### Unsuitable when

- **Frequent writes:** each write is **O(n)** and creates a whole new array. 10,000 adds to a list of 10,000 items copies about 50 million references and creates a lot of garbage.
- **Large lists:** every copy is big; memory and GC pressure increase sharply (see Q52).
- You need iterators to see **the latest data**, or need to **remove through the iterator** (not supported).
- **Bulk loading item by item:** use `addAll` once instead of many `add` calls.

**Alternatives for write-heavy cases:** `ConcurrentLinkedQueue`, `ConcurrentHashMap` (or its key set via `ConcurrentHashMap.newKeySet()`), or a `synchronizedList` with careful locking.

## Q38. How can a bounded BlockingQueue help when producers generate work faster than consumers process it?

### The problem

If producers add work faster than consumers can handle it, an **unbounded** queue just keeps growing:

- Memory grows until **`OutOfMemoryError`**.
- Each new task waits behind millions of others, so **latency becomes huge**.
- On a crash, **all queued work is lost**.

### What a bounded queue gives you: backpressure

A **bounded** queue has a fixed capacity. When it's full, producers **can't add more** and must slow down. This is called **backpressure**: the slow consumer pushes back on the fast producer.

```java
BlockingQueue<Event> queue = new ArrayBlockingQueue<>(10_000);    // fixed limit
```

### Choose what happens when the queue is full

| Method | Behaviour when full | When to use |
|---|---|---|
| `put(e)` | Producer **waits** until there is space | Internal pipelines where slowing the producer is fine |
| `offer(e, 100, MILLISECONDS)` | Waits a short time, then returns `false` | Request threads that must not hang |
| `offer(e)` | Returns `false` immediately | Reject or shed load quickly |
| `add(e)` | Throws `IllegalStateException` | When "full" should never happen |

```java
// Inside an HTTP request handler
boolean accepted = queue.offer(event, 50, TimeUnit.MILLISECONDS);
if (!accepted) {
    metrics.counter("events.rejected").increment();
    throw new ServiceUnavailableException("System busy, retry later");   // e.g. HTTP 503
}
```

### With a thread pool

`ThreadPoolExecutor` with a bounded queue plus a rejection policy gives the same protection:

```java
ExecutorService pool = new ThreadPoolExecutor(
    8, 8, 0L, TimeUnit.MILLISECONDS,
    new ArrayBlockingQueue<>(1_000),                 // bounded task queue
    new ThreadPoolExecutor.CallerRunsPolicy());      // when full, the caller runs the task
```

`CallerRunsPolicy` slows down the producer naturally, because the submitting thread is busy running a task itself.

**Watch out:** `Executors.newFixedThreadPool()` uses an **unbounded** `LinkedBlockingQueue`. That's a common cause of production `OutOfMemoryError`.

### Choosing the capacity

- Size = **acceptable waiting time x consumer throughput**. If consumers handle 1,000 events per second and 5 seconds of delay is acceptable, a capacity of about 5,000 makes sense.
- **Monitor queue depth.** A queue that is always near full means you need **more consumers** or faster processing, not a bigger queue.

**Lead-level view:** for durable work that must not be lost (orders, payments), use a persistent broker like **Kafka or RabbitMQ** instead of an in-memory queue. An in-memory bounded queue protects the JVM, but its contents disappear on a restart.

# Part 3: Advanced — Correctness, Performance, and Practical Scenarios

## Q39. What can go wrong if you modify an object after using it as a HashMap key?

### The problem

When you `put` a key, `HashMap` places it in a **bucket chosen from its `hashCode()` at that moment**. If you later change a field that is used in `hashCode()`, the key's hash changes, but the entry **stays in the old bucket**. The map can no longer find it.

```java
class Employee {
    String id;
    Employee(String id) { this.id = id; }
    @Override public boolean equals(Object o) {
        return o instanceof Employee e && e.id.equals(id);
    }
    @Override public int hashCode() { return id.hashCode(); }
}

Map<Employee, String> roles = new HashMap<>();
Employee emp = new Employee("E1");
roles.put(emp, "Admin");

emp.id = "E2";                            // key mutated after insertion

roles.get(emp);                     // null: looks in E2's bucket, entry is in E1's
roles.get(new Employee("E1"));            // null: right bucket, but equals() now fails
roles.containsKey(emp);                   // false
roles.size();                             // 1: the entry is still there, unreachable
roles.remove(emp);                        // does nothing
```

### Consequences

- **Lookups fail:** data seems to "disappear".
- **Memory leaks:** the entry can never be removed (except by `clear()` or iterating), so long-lived maps and caches keep growing.
- **Duplicates:** putting the key again creates a **second** entry for what is logically the same object.
- The same problem affects **`HashSet`** (`contains` and `remove` stop working) and `TreeMap`/`TreeSet` if fields used in `compareTo()` change (the tree order becomes broken).

### How to prevent it

- Use **immutable keys**: `String`, `Integer`, `UUID`, `LocalDate`, or **records** with immutable fields.
- Build `equals()`/`hashCode()` only from fields that **never change** (for example, a business ID).
- If a key really must change: **remove** it first, change it, then **put** it again.

```java
record EmployeeKey(String id) { }        // immutable key: safe
```

**JPA tip:** don't use auto-generated IDs in `hashCode()` of entities stored in a `HashSet` **before** saving. The ID changes from `null` to a value on `persist()`, which is exactly this bug.

## Q40. What happens if every key in a HashMap returns the same hash code? How does this affect performance?

### What happens

Every key goes into the **same bucket**. The map still **works correctly** (it uses `equals()` to tell the keys apart), but it becomes very **slow**.

```java
class BadKey {
    final String id;
    BadKey(String id) { this.id = id; }
    @Override public int hashCode() { return 42; }          // same for everyone
    @Override public boolean equals(Object o) {
        return o instanceof BadKey k && k.id.equals(id);
    }
}
```

### Performance impact

| | Good hash | All keys same hash, before Java 8 | All keys same hash, Java 8+ |
|---|---|---|---|
| Bucket structure | Spread over many buckets | One long **linked list** | One **red-black tree** (after 8 entries, once the table has 64+ buckets) |
| `get` / `put` | O(1) | **O(n)** | **O(log n)** if keys are `Comparable`; can still be close to **O(n)** if they are not |
| Inserting n keys | O(n) | **O(n^2)** | O(n log n) |

**Why `Comparable` matters:** inside the tree, Java orders nodes by hash first. If all hashes are equal, it uses `compareTo()` when keys implement `Comparable`. If they don't, it can't decide left or right reliably and may have to **search both sides** of the tree, so lookups can degrade towards O(n).

### Real-world impact

- **CPU spikes and slow responses** in services that use such keys in caches or lookups.
- **Hash-flooding (DoS) attacks:** before Java 8, attackers sent thousands of request parameters with colliding string hashes, causing web servers to burn CPU. Treeification was partly a defence against this.

### Fix

Write a proper `hashCode()` using the same fields as `equals()`: `Objects.hash(id, type)`, or use a **record**. If you suspect collisions, measure the distribution (Q48).

## Q41. A HashSet appears to contain duplicate business objects. How would you investigate?

"Duplicates" in a `HashSet` mean the set believes the objects are **different**. So check **why `equals()`/`hashCode()` don't agree** with what the business thinks is "the same".

### Investigation checklist

**1. Are `equals()` and `hashCode()` both overridden?** Overriding only `equals()` is the most common cause.

**2. Is `equals()` really overriding?** A frequent mistake is **overloading** it:

```java
public boolean equals(Employee other) { ... }   // WRONG: HashSet calls equals(Object)
@Override public boolean equals(Object o) { ... }    // correct; @Override checks it
```

**3. Do both methods use the same fields?** If `equals()` compares `email` but `hashCode()` uses `id`, equal objects can land in different buckets.

**4. Were objects changed after being added?** A mutated field changes the hash; the old entry becomes "lost" and the same object can be added again (Q39).

**5. Is the data really identical?** Print the exact values. Look for:

- **Case and whitespace:** `"Ravi@x.com"` vs `"ravi@x.com "`.
- **BigDecimal scale:** `2.0` vs `2.00` are not `equals()`.
- **Floating point:** `0.1 + 0.2` vs `0.3`.
- **Dates and time zones:** `LocalDateTime` with different nanoseconds.

**6. Different classes?** An `equals()` that uses `getClass() != o.getClass()` fails for **Hibernate proxies** or subclasses, even when the data is the same. Use `instanceof` checks (carefully) for entities.

**7. Lombok and generated IDs:** `@Data` / `@EqualsAndHashCode` on a JPA entity can include a generated `id` that is `null` before saving, or lazy collections.

### How to check quickly

```java
Employee a = ..., b = ...;                     // the two "duplicates"
System.out.println(a.equals(b));               // expected true
System.out.println(a.hashCode() == b.hashCode());   // expected true
System.out.println(a.getClass() + " / " + b.getClass());
```

Write a **unit test** for the equality contract (or use the **EqualsVerifier** library), and decide with the business what makes two objects "the same" (for example, normalised email). Then build `equals()`/`hashCode()` on exactly that.

## Q42. What can happen when multiple threads read and modify the same ordinary HashMap?

`HashMap` is **not thread-safe**. Using one from several threads without synchronization can cause:

### 1. Lost updates

Two threads `put` into the same empty bucket at the same time. Both create a node, and one overwrites the other. **An entry silently disappears.**

```java
// Two threads counting events
map.put(key, map.getOrDefault(key, 0) + 1);   // read-modify-write: increments get lost
```

### 2. Wrong size and corrupted internal state

`size++` is not atomic, so `size()` becomes wrong. During a **resize**, entries can be dropped or placed in the wrong buckets.

### 3. Infinite loop (Java 7 and earlier)

Concurrent resizes could make a bucket's linked list point back to itself (a **cycle**). A later `get()` then looped forever, taking a CPU core to **100%**. This was a famous production problem. Java 8 changed the resize to avoid cycles, but corruption is still possible.

### 4. Visibility problems

Without synchronization, the Java Memory Model doesn't guarantee that one thread sees another's writes. A reader may see **stale data**, a `null` for an existing key, or (rarely) partly built objects.

### 5. ConcurrentModificationException

One thread iterates while another modifies, so the iterator throws (or silently skips elements).

### 6. Exceptions inside tree buckets

In Java 8+, concurrent changes during treeification can leave the tree inconsistent: exceptions such as `ClassCastException` (`Node` cannot be cast to `TreeNode`) or more infinite loops have been reported.

### Why it's dangerous

These bugs are **rare, timing-dependent and hard to reproduce**. They appear under production load, not in local tests.

### Fixes

- **`ConcurrentHashMap`**: the standard choice for shared mutable maps.
- **Don't share:** keep the map local to one thread, or confined to one request.
- **Immutable maps** (`Map.copyOf`, `Map.of`) if the data only needs to be **read** after it is built. Publish them safely (for example, through a `volatile` field).

## Q43. Does using ConcurrentHashMap automatically make a sequence such as "check whether a key exists, then insert" atomic? How would you implement it safely?

**No.** Each **single** method call is thread-safe, but a **sequence** of calls is not. Another thread can act **between** your calls.

```java
ConcurrentHashMap<String, Session> sessions = new ConcurrentHashMap<>();

// NOT atomic: check-then-act race
if (!sessions.containsKey(userId)) {          // Thread A: not present
                                              // Thread B: not present, puts its session
    sessions.put(userId, new Session(userId)); // Thread A: overwrites B's session!
}

// NOT atomic: read-modify-write race
Integer count = counts.get(page);
counts.put(page, count == null ? 1 : count + 1);   // two threads can both write "5"
```

### Safe ways: use the built-in atomic methods

```java
// Insert only if absent; returns the existing value if there was one
Session existing = sessions.putIfAbsent(userId, new Session(userId));

// Create lazily, only once per key (Q44)
Session s = sessions.computeIfAbsent(userId, id -> new Session(id));

// Atomic counter update
counts.merge(page, 1, Integer::sum);
counts.compute(page, (k, v) -> v == null ? 1 : v + 1);

// Update only if the current value is what we expect (optimistic update)
boolean updated = prices.replace(sku, oldPrice, newPrice);

// Remove only if it still has this value
sessions.remove(userId, expiredSession);
```

### Choosing

| Need | Method |
|---|---|
| Insert if missing, value is cheap to create | `putIfAbsent` |
| Insert if missing, value is expensive or has side effects | `computeIfAbsent` (creates only when needed) |
| Counters / sums | `merge`, or a `LongAdder` value |
| Change based on the current value | `compute`, `computeIfPresent` |
| Compare-and-set style update | `replace(key, oldValue, newValue)` |

**Note:** `putIfAbsent(k, new Session(k))` **always creates** the `Session` object, even if it is thrown away. Use `computeIfAbsent` when creation is expensive.

**Across several keys** (for example, move money from account A to account B), `ConcurrentHashMap` cannot help. You need a lock, a database transaction, or a different design.

## Q44. Two threads call computeIfAbsent() for the same key. What behavior would you expect from ConcurrentHashMap, and how does this relate to avoiding duplicate expensive computations?

### Expected behaviour

- The mapping function runs **at most once** for that key.
- The **first** thread locks that key's bucket and runs the function.
- The **second** thread **waits (blocks)** until the first finishes, then simply **receives the same value**. It does not run the function.
- Both threads get the **same object**.

```java
ConcurrentHashMap<String, ExchangeRate> rates = new ConcurrentHashMap<>();

ExchangeRate r = rates.computeIfAbsent("USD-INR",
        pair -> rateClient.fetch(pair));     // slow remote call: done only once
```

This makes it a good tool to **avoid duplicate expensive work** (the "thundering herd" or "cache stampede" problem) inside one JVM: 100 threads asking for the same missing key cause **one** remote call, not 100.

### Edge cases to know

- **If the function returns `null`**, nothing is stored, and the next caller will run it again.
- **If the function throws**, nothing is stored and the exception goes to the caller. Other waiting threads then try again themselves.
- **Fast path:** if the key already exists, `computeIfAbsent` usually returns it without taking the lock (Java 9+ checks the bucket's first entry before locking). For hot keys, a plain `get()` first is still a cheap optimisation.

### Pitfalls

**1. Long computations block other keys too.** The lock is on the **bucket**, not just the key. Other keys that happen to share that bucket must wait, and all threads asking for this key wait for the whole remote call.

**2. Never modify the same map inside the function.**

```java
map.computeIfAbsent("a", k -> map.computeIfAbsent("b", k2 -> 1));
// Java 9+: may throw IllegalStateException("Recursive update")
// Java 8:  could hang forever in some cases
```

**3. Holding a lock during I/O** reduces concurrency and can tie up threads.

### Better pattern for slow loads: store a future

Keep the locked section tiny by storing a **`CompletableFuture`**, and do the real work outside the lock:

```java
ConcurrentHashMap<String, CompletableFuture<ExchangeRate>> cache =
        new ConcurrentHashMap<>();

public CompletableFuture<ExchangeRate> getRate(String pair) {
    CompletableFuture<ExchangeRate> f = cache.computeIfAbsent(pair,
        p -> CompletableFuture.supplyAsync(() -> rateClient.fetch(p), ioExecutor));
    f.whenComplete((v, ex) -> {
        if (ex != null) cache.remove(pair, f);        // don't cache failures
    });
    return f;
}
```

All callers share one future, so the fetch still happens once. In real systems, a library like **Caffeine** (`AsyncLoadingCache`) provides this, plus expiry and size limits.

**Across many instances** of a service, this only stops duplicates **within one JVM**. To stop duplicate loads across the cluster, you need a distributed lock or request coalescing in a shared cache layer.

## Q45. Does storing a mutable object in ConcurrentHashMap make subsequent changes to that object thread-safe? Explain the remaining risks.

**No.** `ConcurrentHashMap` protects **the map's own structure** (which keys exist and which value object each key points to). It does **nothing** for the **inside** of the value objects.

```java
class Cart {
    List<String> items = new ArrayList<>();       // not thread-safe
    double total;
}

ConcurrentHashMap<String, Cart> carts = new ConcurrentHashMap<>();
Cart cart = carts.computeIfAbsent(userId, id -> new Cart());

// Two request threads for the same user:
cart.items.add("Book");          // race: ArrayList can be corrupted
cart.total += 499;               // race: lost update
```

### What the map does guarantee

- Putting and getting the **reference** is thread-safe.
- **Safe publication:** a thread that gets a value from the map sees the object as it was when it was **put** (a happens-before relationship).

### Remaining risks

- **Races** on the object's fields: lost updates, wrong totals.
- **Corrupted internal collections** inside the value (`ArrayList`, `HashMap`).
- **Visibility:** changes made **after** the put may not be visible to other threads.
- **Inconsistent reads:** a reader may see `items` updated but `total` not yet updated.

### Safe options

**1. Immutable values, replaced atomically (preferred)**

```java
record Cart(List<String> items, BigDecimal total) {
    Cart add(String item, BigDecimal price) {
        List<String> copy = new ArrayList<>(items);
        copy.add(item);
        return new Cart(List.copyOf(copy), total.add(price));
    }
}

carts.compute(userId, (id, old) ->
    (old == null ? new Cart(List.of(), BigDecimal.ZERO) : old).add("Book", price));
```

**2. Thread-safe value types**

```java
ConcurrentHashMap<String, LongAdder> counters = new ConcurrentHashMap<>();
counters.computeIfAbsent(api, k -> new LongAdder()).increment();
```

**3. Do all changes inside `compute()`**, which runs atomically per key. Readers must also avoid reading the mutable object outside the lock, so this works best with immutable values (option 1).

**4. Synchronize on the value object** (or give it its own lock) for every read and write of its fields.

## Q46. Which collection would you choose when you need sorted key-value data with concurrent access?

**`ConcurrentSkipListMap`** (and `ConcurrentSkipListSet` for sorted unique elements without values).

### Why

- It is the concurrent version of a sorted map: implements `ConcurrentNavigableMap`.
- Keys stay **sorted** (natural order or a `Comparator`).
- **Lock-free**, based on CAS. Many threads can read and write at the same time.
- Supports the same **navigation and range** methods as `TreeMap`: `firstKey`, `ceilingEntry`, `floorKey`, `headMap`, `tailMap`, `subMap`, `pollFirstEntry`.
- Iterators are **weakly consistent**: no `ConcurrentModificationException`.

### How a skip list works (simple view)

A sorted linked list with extra "express lanes" on top. Higher levels skip over many nodes, so a search can jump ahead quickly, giving about **O(log n)** time without needing tree rebalancing.

```
Level 2:  1 --------------------> 50 -----------------> 90
Level 1:  1 -------> 20 --------> 50 -------> 70 -----> 90
Level 0:  1 -> 10 -> 20 -> 30 -> 50 -> 60 -> 70 -> 80 -> 90
```

### Example: an order book or time-ordered events

```java
ConcurrentSkipListMap<BigDecimal, Order> sellOrders = new ConcurrentSkipListMap<>();

// Many threads add orders
sellOrders.put(new BigDecimal("101.50"), order);

// Best (lowest) ask price, from any thread
Map.Entry<BigDecimal, Order> best = sellOrders.firstEntry();

// Everything at or below my limit price
ConcurrentNavigableMap<BigDecimal, Order> affordable =
        sellOrders.headMap(new BigDecimal("102.00"), true);
```

### Alternatives and trade-offs

- **`Collections.synchronizedSortedMap(new TreeMap<>())`**: one lock for everything; fine for low contention.
- `ConcurrentSkipListMap` uses more memory than `TreeMap`, and `size()` is **O(n)** (it walks the list).
- **No null** keys or values.

## Q47. Which collection would you choose for a non-blocking, thread-safe queue?

**`ConcurrentLinkedQueue`** (FIFO), or **`ConcurrentLinkedDeque`** if you need both ends.

### Why

- **Non-blocking:** it uses **CAS** operations (the Michael-Scott lock-free queue algorithm). Threads never wait on a lock.
- **Unbounded:** grows as needed.
- `offer()` always succeeds; `poll()` returns **`null`** immediately if the queue is empty (it doesn't wait).
- Iterators are weakly consistent.

```java
Queue<LogEvent> buffer = new ConcurrentLinkedQueue<>();

// Many producer threads
buffer.offer(new LogEvent("user login"));

// A background flusher thread
LogEvent e;
while ((e = buffer.poll()) != null) {
    writer.write(e);
}
```

### Things to know

- **`size()` is O(n)** (it counts the nodes) and only approximate while other threads are changing the queue. Use `isEmpty()` to check for emptiness.
- **No backpressure:** it's unbounded, so a slow consumer can lead to `OutOfMemoryError`.
- **No waiting:** consumers must poll in a loop or be triggered somehow. Busy-polling wastes CPU.

### Blocking or non-blocking?

| Need | Use |
|---|---|
| Never block, maximum throughput, consumers do other work when empty | `ConcurrentLinkedQueue` |
| Consumers should **wait** for work, or producers should be **limited** | `ArrayBlockingQueue` / `LinkedBlockingQueue` |
| Ultra-low-latency messaging between threads | A ring buffer like the **LMAX Disruptor**, or the JCTools queues |

## Q48. A HashMap containing millions of entries becomes slow. How would you investigate collisions, resizing, key behavior, and memory usage?

### Step 1: measure before guessing

- Use a **profiler** (Java Flight Recorder, async-profiler) to see where CPU time goes. If `HashMap.getNode`, `putVal`, `resize` or your key's `hashCode()`/`equals()` dominate, the map is the problem.
- Check **GC logs**: long or frequent GC pauses may be the real cause of the slowness.

### Step 2: collisions (hash quality)

- Review the key's `hashCode()`. Typical bad patterns:
  - returning a constant or a small range (`return type.ordinal();`),
  - summing fields (`a + b` collides for `(1,2)` and `(2,1)`),
  - using only a few low-variety fields.
- **Measure the distribution** in a test: hash a sample of real keys and count distinct hash values or the bucket sizes.

```java
Map<Integer, Long> hashCounts = sampleKeys.stream()
    .collect(Collectors.groupingBy(Object::hashCode, Collectors.counting()));
long distinct = hashCounts.size();        // should be close to the number of keys
long worst = Collections.max(hashCounts.values());
```

- Treeification (Java 8) helps, but only well if keys are `Comparable`.

### Step 3: resizing

- If the map grows from empty to millions, it resizes about 20 times. Each resize copies all entries and can cause **latency spikes** and memory jumps.
- Look for `HashMap.resize` in profiles and for large array allocations in allocation profiles.
- **Fix:** presize with `HashMap.newHashMap(expected)` (Java 19+) or `new HashMap<>((int) (expected / 0.75f) + 1)`.

### Step 4: key behaviour

- **Expensive `hashCode()` / `equals()`**: hashing a long string or a big object on every call. `String` caches its hash; your own classes may not. Consider caching the hash in **immutable** keys.
- **Mutable keys** changed after insertion cause "missing" entries and growing maps (Q39).
- **Boxing**: `Map<Long, ...>` lookups with `long` values create `Long` objects on every call.

### Step 5: memory

- Each entry costs roughly **32-48 bytes for the node**, plus about 4-8 bytes for its table slot, plus the **key and value objects** themselves. 10 million entries can easily use **1 GB or more**.
- Take a **heap histogram** (`jcmd <pid> GC.class_histogram`) or a heap dump and look at `HashMap$Node`, `String`, `Long` counts.
- A huge heap means **longer GC work**, which shows up as general slowness.

### Possible fixes

- Better `hashCode()`, immutable keys, records.
- Presize the map.
- **Smaller keys:** a `long` ID instead of a long `String`.
- **Primitive maps** (fastutil, Eclipse Collections, Koloboke): no boxing, no node objects, often 3-5 times less memory.
- **Question the design:** does all of this need to be in memory? Maybe use a cache with a size limit (Caffeine), a database index, or Redis.
- Verify each change with a **benchmark (JMH)** or a load test, not intuition.

## Q49. You know that a collection will hold approximately ten million records. How would you choose its implementation and initial capacity?

### Step 1: decide what you'll do with the data

The access pattern decides the collection:

| Main operation | Choice |
|---|---|
| Sequential processing, index access | `ArrayList` (or a primitive array) |
| Lookup by key | `HashMap` |
| Sorted / range queries | `TreeMap`, or sort an array once and binary-search it |
| Uniqueness checks | `HashSet` (or a **Bloom filter** if approximate is acceptable) |
| Concurrent access | `ConcurrentHashMap`, presized |
| Numbers only | `int[]`, `long[]`, or primitive collections |

### Step 2: set the initial capacity to avoid resizes

```java
List<Txn> txns = new ArrayList<>(10_000_000);                  // exact capacity

Map<Long, Txn> byId = HashMap.newHashMap(10_000_000);          // Java 19+
Map<Long, Txn> byId2 = new HashMap<>((int) (10_000_000 / 0.75f) + 1);  // older Java
// ConcurrentHashMap treats the argument as the expected number of entries
Map<Long, Txn> shared = new ConcurrentHashMap<>(10_000_000);
```

Presizing avoids around 20 resizes and the memory spikes and copying that come with them.

### Step 3: estimate the memory

Roughly, for a `HashMap<Long, Txn>` with 10 million entries:

- Table array: ~16 million slots x 4 bytes = **~64 MB**
- Nodes: 10 million x ~32 bytes = **~320 MB**
- `Long` keys: 10 million x ~16 bytes = **~160 MB**
- `Txn` objects: depends on fields; say 10 million x 80 bytes = **~800 MB**

That's **well over 1 GB**. Check that the heap (and the container memory limit) can hold this **plus** headroom for GC.

### Step 4: reduce memory where possible

- **Primitive keys** (`Long2ObjectOpenHashMap` from fastutil) avoid `Long` objects and node objects.
- **Compact records:** store only the fields you need; use `int` instead of `Integer`, enums instead of strings, dates as `long` epoch values if needed.
- **Arrays of columns** (one array per field) for analytics-style processing.

### Step 5: question whether it should be in memory at all

- Can you **stream** it (process record by record) instead of loading everything?
- Should it live in a **database** with indexes, a **cache** with a size limit, or a distributed store (Redis), especially if several instances need it?
- If it's rebuilt at startup, how long does that take, and what happens on restart?

## Q50. You need to remove millions of matching elements from an ArrayList. How would you do this efficiently?

### The slow way: O(n^2)

```java
for (int i = 0; i < list.size(); i++) {
    if (shouldRemove(list.get(i))) {
        list.remove(i);        // shifts ALL elements after i, every time
        i--;
    }
}
```

Each `remove(i)` copies all later elements one position left. Removing millions of items from a list of millions means **trillions** of element moves. This can take minutes.

Iterator-based removal (`it.remove()`) has the **same** problem for `ArrayList`.

### The fast way: removeIf, O(n)

```java
list.removeIf(this::shouldRemove);
```

`ArrayList.removeIf` first **marks** which elements to remove (using a bit set), then **compacts** the array in **one pass**, moving each kept element at most once. For 10 million elements this takes milliseconds.

### Build a new list (also O(n))

```java
List<Order> kept = list.stream()
    .filter(o -> !shouldRemove(o))
    .collect(Collectors.toCollection(() -> new ArrayList<>(list.size())));
```

Useful when you want to keep the original unchanged, or when **most** elements are removed (copying the few survivors is cheaper).

### Removing a given set of elements

```java
list.removeAll(toRemove);    // calls toRemove.contains() for EVERY element of list
```

If `toRemove` is a `List`, each `contains` is O(m), so the total is **O(n x m)**. Pass a **`HashSet`** instead:

```java
list.removeAll(new HashSet<>(toRemove));          // O(n) total
// or
Set<Long> idsToRemove = new HashSet<>(ids);
list.removeIf(o -> idsToRemove.contains(o.getId()));
```

### Afterwards

- If the list will stay much smaller for a long time, call **`trimToSize()`** to release the unused part of the internal array.
- Avoid `LinkedList` "because removals are O(1)": finding each element is still a walk, and its memory and cache costs are much worse.

## Q51. A developer claims that LinkedList is always faster for insertion. How would you evaluate that claim for a real workload?

### Start with the theory

The claim is only partly true:

- `LinkedList` inserts in **O(1)** only when you are **already at the position** (at the head or tail, or through a `ListIterator`).
- Inserting at an **index** (`add(i, x)`) first needs to **walk** to that node: **O(n)**.
- `ArrayList` inserts at the end in **O(1) amortized**. Inserting in the middle shifts elements with `System.arraycopy`, which is O(n) but **extremely fast** because the memory is contiguous.

### Then consider the hardware

- `ArrayList` data sits in one block of memory, which works perfectly with **CPU caches** and prefetching.
- `LinkedList` nodes are **scattered** across the heap. Walking them causes **cache misses**, often much slower than shifting an array.
- Every `LinkedList` insert **allocates a node** (24+ bytes), which adds GC work. Per element it uses about **4-8 times more memory** than an `ArrayList`.

### Then measure with the real workload

Write a **JMH benchmark** (not a hand-written `System.nanoTime()` loop, which suffers from JIT warm-up and dead-code elimination). Test the operations the application actually performs:

```java
@State(Scope.Thread)
public class ListInsertBenchmark {
    @Param({"1000", "100000"}) int size;

    @Benchmark public List<Integer> arrayListAppend() {
        List<Integer> l = new ArrayList<>();
        for (int i = 0; i < size; i++) l.add(i);
        return l;
    }

    @Benchmark public List<Integer> linkedListAppend() {
        List<Integer> l = new LinkedList<>();
        for (int i = 0; i < size; i++) l.add(i);
        return l;
    }

    @Benchmark public List<Integer> arrayListInsertMiddle() {
        List<Integer> l = new ArrayList<>();
        for (int i = 0; i < size; i++) l.add(l.size() / 2, i);
        return l;
    }

    @Benchmark public List<Integer> linkedListInsertMiddle() {
        List<Integer> l = new LinkedList<>();
        for (int i = 0; i < size; i++) l.add(l.size() / 2, i);
        return l;
    }
}
```

Also include realistic **reads** after the inserts, because the list is usually read more than it is written. Measure **memory and allocation rate** too (JMH's `-prof gc`).

### Typical results

`ArrayList` wins for appending and usually for middle inserts too. `LinkedList` wins mainly for many inserts/removes at the **front** (and even there, **`ArrayDeque`** usually beats it).

### Conclusion to give the team

Decide with **data from the actual access pattern**, not general rules. For most real workloads, `ArrayList` (or `ArrayDeque` for queues) is the right default.

## Q52. A CopyOnWriteArrayList causes high allocation rates and garbage-collection pressure. What would you investigate and change?

### Why it happens

Every `add`, `set` or `remove` **copies the whole internal array**. With a list of 50,000 items and 1,000 writes per second, that's 50 million references copied per second, and an equally large array becoming garbage every time.

### Investigate

**1. Confirm the source.** Use **JFR allocation profiling** or async-profiler in allocation mode. Look for `Object[]` allocations coming from `CopyOnWriteArrayList.add` / `set` / `remove`. GC logs will show a high allocation rate and frequent young collections.

**2. Measure the write rate and list size.** How often is it written, compared with how often it's read? How large is it?

**3. Find who writes.** Is it a hot path (per request, per message)? Common culprits:

- Adding items **one at a time in a loop** (each one copies the array).
- Using it as a **queue** or a **buffer** for events or metrics.
- Per-request registration and removal of listeners.

### Change

**1. Batch the writes:** `addAll(batch)` copies once instead of once per element.

**2. Pick a structure that fits the access pattern:**

| Actual usage | Better choice |
|---|---|
| Producer/consumer buffer, queue | `ConcurrentLinkedQueue` or a bounded `ArrayBlockingQueue` |
| Set of unique items, frequently changed | `ConcurrentHashMap.newKeySet()` |
| Key-based lookup | `ConcurrentHashMap` |
| Rare bulk refresh, very frequent reads | An **immutable list in a `volatile` field**, replaced in one go |
| Moderate reads and writes | `Collections.synchronizedList` with proper locking, or a `ReadWriteLock` |

**3. Immutable snapshot pattern** for periodically refreshed data:

```java
private volatile List<Rule> rules = List.of();

public void refresh(List<Rule> newRules) {      // e.g. every minute
    rules = List.copyOf(newRules);              // one allocation per refresh
}

public void evaluate(Order o) {
    for (Rule r : rules) r.apply(o);            // lock-free reads
}
```

**4. Validate** with the same profiling after the change: the allocation rate and GC frequency should drop, and latency should improve.

## Q53. How would you organize collections to retain only the latest 100 events for each user?

### Single-threaded / simple version

A **map from user to a bounded deque**: add new events at the end and drop from the front once it holds 100.

```java
public class RecentEvents {
    private static final int LIMIT = 100;
    private final Map<String, Deque<Event>> byUser = new HashMap<>();

    public void add(String userId, Event e) {
        Deque<Event> q = byUser.computeIfAbsent(userId, id -> new ArrayDeque<>(LIMIT));
        if (q.size() == LIMIT) q.pollFirst();      // drop the oldest: O(1)
        q.addLast(e);                              // add the newest: O(1)
    }

    public List<Event> latest(String userId) {
        Deque<Event> q = byUser.get(userId);
        return q == null ? List.of() : List.copyOf(q);
    }
}
```

`ArrayDeque` works as a **ring buffer**: O(1) at both ends, compact memory.

### Thread-safe version

Use a `ConcurrentHashMap` and do each user's update **atomically inside `compute`**, so two events for the same user can't race:

```java
private final ConcurrentHashMap<String, Deque<Event>> byUser = new ConcurrentHashMap<>();

public void add(String userId, Event e) {
    byUser.compute(userId, (id, q) -> {
        if (q == null) q = new ArrayDeque<>(LIMIT);
        if (q.size() == LIMIT) q.pollFirst();
        q.addLast(e);
        return q;
    });
}

public List<Event> latest(String userId) {
    List<Event> result = new ArrayList<>();
    byUser.computeIfPresent(userId, (id, q) -> {      // read under the per-key lock
        result.addAll(q);
        return q;
    });
    return result;
}
```

Different users don't block each other; only events for the **same** user are serialized.

### If events arrive out of order

If "latest" means by **event timestamp**, not arrival order, keep a sorted structure per user (for example, a `TreeMap` keyed by timestamp, or a min-heap of size 100), and drop the oldest by timestamp.

### Memory and inactive users

- Memory = number of users x 100 x event size. One million users x 100 x 200 bytes is about **20 GB**: too much for one heap.
- **Evict inactive users:** use **Caffeine** with `expireAfterAccess` and `maximumSize` for the outer map.
- Store **small event objects** (IDs, type, timestamp), not full payloads.

### In a distributed system

Keep it in **Redis**, shared by all instances:

```
LPUSH events:{userId} <eventJson>
LTRIM events:{userId} 0 99          # keep only the latest 100
EXPIRE events:{userId} 604800       # optional: drop inactive users after 7 days
```

(Run `LPUSH` and `LTRIM` together in a pipeline or a Lua script.)

## Q54. A collection holding millions of objects causes OutOfMemoryError. How would you investigate retention, unnecessary data, and collection overhead?

### Step 1: capture evidence

- Run with **`-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps`** so a heap dump is written when the error happens.
- Read the **error message**: `Java heap space`, `GC overhead limit exceeded`, `Metaspace` and `Direct buffer memory` mean very different things. This question is about **heap space**.
- Check **GC logs** and memory metrics: did memory grow steadily (a **leak**) or jump suddenly (one **huge load**)?

### Step 2: analyze the heap dump (Eclipse MAT, VisualVM, IntelliJ)

- **Dominator tree / retained size:** find which object keeps the most memory alive (for example, one `HashMap` retaining 3 GB).
- **Path to GC roots:** find **who holds** that collection: a static field, a singleton cache, a `ThreadLocal`, a listener list.
- **Histogram:** which classes have the most instances (`HashMap$Node`, `String`, `byte[]`, your entity classes)?

### Step 3: classify the problem

**A. Retention (a leak): objects that should be gone are still referenced**

- Static maps or caches **without eviction** (only `put`, never `remove`).
- **Mutable keys** making entries unremovable (Q39).
- **Listeners/callbacks** registered but never unregistered.
- `ThreadLocal` values in thread pools that are never cleared.
- **JPA persistence context** growing during a big batch (no `flush()`/`clear()`).

**B. Unnecessary data: loading too much at once**

- `findAll()` on a huge table instead of **pagination or streaming**.
- Loading **whole entities** when only two fields are needed (use **projections/DTOs**).
- Building a giant list in memory before writing a file or response, instead of **streaming** it.

**C. Collection overhead: the right data, stored wastefully**

- **Boxing:** `List<Long>` uses about 4-5 times the memory of `long[]`.
- `HashMap` nodes: ~32-48 bytes of overhead **per entry**.
- **Duplicate strings** (status values, country codes): intern them, use enums, or enable G1 string deduplication.
- **Oversized backing arrays** after removals (`trimToSize()`).

### Step 4: fix

| Cause | Fix |
|---|---|
| Unbounded cache | Caffeine with `maximumSize` / `expireAfterWrite`, or move to Redis |
| Loading everything | Pagination, `Stream<T>` from the repository, batch processing with chunks |
| Big objects | Projections, smaller DTOs, compact field types |
| Boxing / node overhead | Primitive arrays or primitive collections |
| Leaked listeners / ThreadLocals | Unregister; `remove()` in `finally` |
| JPA batch growth | `flush()` and `clear()` every N records, or a stateless session |

### Step 5: validate

Run the same workload in a **load test**. Watch the **old generation after each full GC**: it should become **flat** instead of rising. Add **alerts** on heap usage after GC, and add the fixed scenario to regression tests.

## Q55. How would you choose collections for a high-volume application when lookup speed, ordering, memory usage, update frequency, and concurrent access impose competing requirements?

### Step 1: write down the real requirements, with numbers

For each data set, answer:

- **Size:** thousands or hundreds of millions?
- **Operations and their frequency:** lookups per second, writes per second, iterations, range queries.
- **Ordering:** none, insertion order, sorted, or "top N"?
- **Concurrency:** single thread, many readers, many writers?
- **Consistency:** must readers see the latest write immediately?
- **Memory budget** and **latency targets** (p99).

### Step 2: map needs to structures

| Requirement | Good fit | Trade-off |
|---|---|---|
| Fast lookup by key | `HashMap` / `ConcurrentHashMap` | No ordering; per-entry overhead |
| Insertion order + lookup | `LinkedHashMap` | Extra memory for links |
| Sorted + range queries | `TreeMap` / `ConcurrentSkipListMap` | O(log n), more memory |
| Top N / priority | `PriorityQueue` / bounded heap | Only the top is cheap to read |
| Read-mostly, shared | Immutable copies (`List.copyOf`) or `CopyOnWriteArrayList` | Writes are expensive |
| Write-heavy, shared | `ConcurrentHashMap`, `LongAdder`, `ConcurrentLinkedQueue` | Weakly consistent views |
| Producer/consumer | Bounded `BlockingQueue` | Producers may wait or be rejected |
| Huge numeric data | Primitive arrays / primitive collections | Less convenient APIs |
| Enum keys | `EnumMap` / `EnumSet` | Only for enums |

### Step 3: combine structures when one can't do everything

Real systems often keep **two structures** for one data set, each serving one need:

- **LRU cache** = `HashMap` (fast lookup) + linked list (recency order), which is what `LinkedHashMap` with access order does.
- **Leaderboard** = `HashMap<userId, score>` (lookup) + `TreeSet`/skip list ordered by (score, userId) for top-N.
- **Order book** = `ConcurrentHashMap<orderId, Order>` + `ConcurrentSkipListMap<price, queue>`.

Keep both in sync **in one place** (one class, one lock or one `compute` call) so they never disagree.

### Step 4: reduce contention and memory

- **Partition** data (by user ID or tenant) so threads mostly touch different parts.
- Use **immutable snapshots** for data that is read constantly but changes rarely (config, rules).
- Use **primitive collections** and compact objects for very large data sets.
- **Presize** collections when sizes are known.

### Step 5: decide when it shouldn't be an in-memory collection

If the data must survive restarts, be shared across instances, or doesn't fit in one heap, use **Redis, a database or Kafka** and keep only a bounded **local cache** in memory.

### Step 6: prove it

Benchmark the candidates with **JMH** and a **load test** using production-like data. Monitor in production: **latency percentiles, GC pauses, heap after GC, allocation rate, contention** (JFR lock profiling). Revisit the choice when the traffic pattern changes.

**Lead-level message:** there is no single best collection. Choose from **measured access patterns**, keep the choice **hidden behind a small interface** so it can change later, and document why it was chosen.
