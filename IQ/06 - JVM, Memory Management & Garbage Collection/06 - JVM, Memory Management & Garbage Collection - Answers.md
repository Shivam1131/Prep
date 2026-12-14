# Java Interview Answers

**Category 6: JVM, Memory Management & Garbage Collection (50 Questions)**

# Questions

This set has **50 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic — JVM and memory fundamentals

**Q1.** What are the differences between the JVM, JRE, and JDK?

**Q2.** What are the main components of JVM architecture, and what responsibilities does each have?

**Q3.** How do heap memory and thread-stack memory differ?

**Q4.** What is Metaspace? How does it differ from the historical PermGen space?

**Q5.** What are the Young Generation and Old Generation in a generational garbage collector?

**Q6.** How does the JVM allocate memory for objects?

**Q7.** What is garbage collection, and what problem does it solve?

**Q8.** How does the JVM determine whether an object is eligible for garbage collection?

**Q9.** What are GC roots, and why are they important when analyzing object reachability?

**Q10.** How do strong, soft, weak, and phantom references differ?

**Q11.** How can a Java application leak memory despite automatic garbage collection?

**Q12.** How does a memory leak differ from legitimately high memory usage?

**Q13.** What is the difference between `OutOfMemoryError` and `StackOverflowError`?

**Q14.** What are Bootstrap, Platform, and Application ClassLoaders?

**Q15.** What is the JIT compiler, and how does it improve application performance?

## Intermediate — JVM internals, collectors, and diagnostic tools

**Q16.** Explain the class-loading lifecycle: loading, linking, and initialization.

**Q17.** How can class-loader boundaries cause class-identity or casting problems in a large application?

**Q18.** How can class loaders contribute to memory leaks?

**Q19.** What do Minor GC, Major GC, and Full GC mean? How does their interpretation depend on the collector?

**Q20.** What happens during a stop-the-world pause, and how can it affect request latency?

**Q21.** How do Serial GC, Parallel GC, G1 GC, and ZGC differ in their goals and trade-offs?

**Q22.** How does G1 organize the heap and choose regions to collect?

**Q23.** What can trigger a Full GC?

**Q24.** Which metrics would you examine to determine whether garbage collection is operating effectively?

**Q25.** How can GC tuning improve latency while reducing throughput, or vice versa?

**Q26.** Why can increasing the maximum heap size sometimes make performance worse?

**Q27.** What is escape analysis, and how can it reduce allocation or synchronization overhead?

**Q28.** Why can application performance change after JVM warm-up?

**Q29.** How can excessive creation of short-lived objects affect performance?

**Q30.** How can String objects contribute to memory pressure or `OutOfMemoryError`?

**Q31.** How can listeners and callbacks retain objects longer than intended?

**Q32.** How can static collections and unbounded caches cause memory retention?

**Q33.** How can Hibernate or JPA usage cause unexpected memory growth?

**Q34.** What is a heap dump, and how does it differ from a thread dump?

**Q35.** How would you capture a heap dump from a production JVM? What operational impact would you consider?

## Advanced — memory analysis and production scenarios

**Q36.** How would you analyze a heap dump to identify the objects consuming the most memory?

**Q37.** What is the difference between an object’s shallow size and retained size?

**Q38.** What is a dominator tree, and how does it help identify memory-retention problems?

**Q39.** How would you trace an unexpectedly retained object back to a GC root?

**Q40.** How can Java Flight Recorder help investigate allocations, garbage collection, and memory growth?

**Q41.** How would you investigate a suspected memory leak in a running application that has not yet crashed?

**Q42.** Old Generation usage rises continuously over several hours. How would you investigate?

**Q43.** Why might memory usage remain high after garbage collection?

**Q44.** How would you distinguish a memory leak from an application that simply needs more heap?

**Q45.** How can `OutOfMemoryError` occur even when some Java heap space remains available?

**Q46.** Metaspace usage keeps increasing. What hypotheses would you investigate?

**Q47.** How can memory fragmentation affect allocation and garbage-collection behavior?

**Q48.** GC behavior changes substantially after a small application release. How would you identify what changed?

**Q49.** How would you investigate JVM memory problems in Kubernetes, considering both JVM settings and container memory limits?

**Q50.** A service starts with modest memory usage, grows steadily, experiences frequent Full GC, and eventually crashes. Walk through your investigation, diagnosis, fix, and validation.

---

# Part 1: Basic — JVM and Memory Fundamentals

## Q1. What are the differences between the JVM, JRE, and JDK?

### The idea in one line

- **JVM** (Java Virtual Machine): **runs** Java bytecode.
- **JRE** (Java Runtime Environment): JVM **+ standard class libraries**: everything needed to **run** Java programs.
- **JDK** (Java Development Kit): JRE **+ development tools** (compiler, debugger, diagnostic tools): everything needed to **build** Java programs.

```text
JDK = JRE + tools (javac, jar, javadoc, jdb, jcmd, jstack, jmap, jfr, jlink, jpackage)
JRE = JVM + class libraries (java.lang, java.util, java.net, ...)
JVM = class loader + runtime memory areas + execution engine (interpreter, JIT, GC)
```

| | JVM | JRE | JDK |
|---|---|---|---|
| Purpose | Execute bytecode | Run applications | Develop, build, debug and run |
| Contains | Execution engine, GC, class loading | JVM + libraries | JRE + `javac` and tools |
| Platform specific? | Yes (one per OS/CPU) | Yes | Yes |
| Who needs it | — | Users running apps (historically) | Developers, build servers |

### How they work together

```text
OrderService.java --javac (JDK)--> OrderService.class (bytecode)
                                         |
                       java (JVM inside JRE/JDK) runs it on Windows, Linux, macOS
```

This is **"write once, run anywhere"**: the bytecode is the same everywhere, and each platform has its own JVM.

### Modern note

Since **Java 11**, Oracle and most vendors **no longer ship a separate JRE**. You install a **JDK**, or build a **small custom runtime** with **`jlink`** containing only the modules your application needs (good for small Docker images). Vendors such as Eclipse Temurin still publish JRE-only images for containers. There are also many JDK **distributions** (Temurin, Oracle, Amazon Corretto, Azul Zulu, Microsoft), all built from OpenJDK.

## Q2. What are the main components of JVM architecture, and what responsibilities does each have?

```text
            .class files / JARs
                    |
         +----------v-----------+
         |  Class Loader System | load, link, initialize
         +----------+-----------+
                    |
  +-----------------v--------------------------------------+
  |               Runtime Data Areas                       |
  | Shared by all threads:  Heap | Method Area (Metaspace) |
  | Per thread:  JVM Stack | PC Register | Native Stack    |
  +-----------------+--------------------------------------+
                    |
         +----------v-----------+      +-------------------+
         |   Execution Engine   |<---->| JNI / Native libs |
         | Interpreter, JIT, GC |      +-------------------+
         +----------------------+
```

### 1. Class Loader Subsystem

**Loads** `.class` files (from JARs, directories, network), **links** them (verifies bytecode, prepares static fields, resolves references) and **initializes** them (runs static initializers). See Q14, Q16.

### 2. Runtime Data Areas (memory)

| Area | Shared? | Holds |
|---|---|---|
| **Heap** | All threads | All **objects** and arrays; managed by the GC |
| **Method Area (Metaspace)** | All threads | **Class metadata**: class structure, method bytecode, runtime constant pool |
| **JVM Stack** | Per thread | **Frames** for each method call: local variables, operands, return address |
| **PC Register** | Per thread | Address of the current bytecode instruction |
| **Native Method Stack** | Per thread | Frames for native (C/C++) code |

Also: the **code cache** (compiled machine code from the JIT) and other native memory (thread stacks, direct buffers, GC structures).

### 3. Execution Engine

- **Interpreter:** executes bytecode one instruction at a time; starts fast, runs slower.
- **JIT compiler (C1, C2):** compiles **hot** methods to optimised native machine code (Q15).
- **Garbage Collector:** frees memory of unreachable objects (Q7).

### 4. Native Interface (JNI / FFM API) and native libraries

Lets Java call C/C++ code and OS functions (for example, file systems, networking, crypto).

**Why this matters for a lead:** most production problems map to one of these areas: `OutOfMemoryError: Java heap space` (heap), `Metaspace` errors (class metadata), `StackOverflowError` (stack), slow startup (class loading, interpreter/JIT warm-up), latency spikes (GC).

## Q3. How do heap memory and thread-stack memory differ?

| | Heap | Thread stack |
|---|---|---|
| What lives there | **Objects** and arrays (all `new` allocations) | **Method call frames**: local variables, method parameters, return addresses |
| Shared? | **Shared** by all threads | **Private** to each thread |
| Lifetime | Until the object is unreachable and the GC removes it | A frame is removed **when the method returns** |
| Managed by | **Garbage collector** | Automatic push/pop on method call/return |
| Size settings | `-Xms`, `-Xmx` (for example, several GB) | `-Xss` (often 512 KB to 1 MB per thread) |
| Speed | Allocation is fast, but GC has a cost | Very fast; no GC needed |
| Thread safety | Shared objects need synchronization | Local variables are naturally thread-safe |
| Error when full | `OutOfMemoryError: Java heap space` | `StackOverflowError` |

### Example

```java
void placeOrder(int qty) {                 // frame on the calling thread's stack
    int total = qty * 100;                  // primitive local: on the stack
    Order order = new Order(qty, total);    // reference 'order' on the stack,
                                            // the Order OBJECT on the heap
    repository.save(order);
}   // frame is removed; the Order object stays on the heap until no longer reachable
```

```text
Thread-1 stack                      Heap (shared)
+-----------------------+           +-------------------------+
| placeOrder frame      |           | Order {qty=2, total=200}|
|  qty = 2              |           +-------------------------+
|  total = 200          |                ^
|  order = ref ---------+----------------+
+-----------------------+
```

**Note:** primitive **fields** of an object live **with the object on the heap**, not on the stack. And thanks to **escape analysis** (Q27), the JIT can sometimes avoid heap allocation for objects that never leave a method.

## Q4. What is Metaspace? How does it differ from the historical PermGen space?

### The idea in one line

**Metaspace** (Java 8+) is the memory area that stores **class metadata**: class structure, method information, bytecode, the runtime constant pool. It lives in **native memory**, outside the Java heap.

### What PermGen was (Java 7 and earlier)

**PermGen** (Permanent Generation) stored class metadata **inside a fixed-size part of the heap**. Problems:

- Hard to size: `-XX:MaxPermSize` was often too small.
- **`OutOfMemoryError: PermGen space`** was very common, especially in app servers after **repeated redeployments** (class-loader leaks) or with many generated classes (Groovy, proxies).
- Interned strings and static fields were also stored there (moved to the heap in Java 7/8).

### Comparison

| | PermGen (Java 7 and before) | Metaspace (Java 8+) |
|---|---|---|
| Location | Inside the JVM heap | **Native memory** (outside the heap) |
| Default size | Fixed, small maximum | **Grows as needed** (unlimited by default) |
| Settings | `-XX:PermSize`, `-XX:MaxPermSize` | `-XX:MetaspaceSize` (first GC trigger), `-XX:MaxMetaspaceSize` |
| Typical error | `OutOfMemoryError: PermGen space` | `OutOfMemoryError: Metaspace` |
| Interned strings, static fields | (Moved to the heap in Java 7) | On the heap |
| Freed when | Class unloaded | Class loader unreachable and collected |

### Practical advice

- Metaspace still **can't free memory** for classes while their **class loader is alive**, so class-loader leaks still cause problems (Q18, Q46).
- **Set `-XX:MaxMetaspaceSize`** in containers (for example, 256m-512m depending on the app), so a leak fails clearly with an OOM instead of silently consuming the container's memory.
- Monitor it: `jcmd <pid> VM.metaspace`, `jstat -gc` (`MU`/`MC` columns), or the Micrometer metric `jvm.memory.used{area=nonheap, id=Metaspace}`.
- Related area: **Compressed Class Space** (part of Metaspace, `-XX:CompressedClassSpaceSize`, 1 GB by default).

## Q5. What are the Young Generation and Old Generation in a generational garbage collector?

### The idea behind generations

The **weak generational hypothesis**: **most objects die young**. Request objects, DTOs, temporary strings and iterators become garbage within milliseconds. A few objects (caches, Spring beans, connection pools) live for a long time.

So the heap is split, and each part is collected differently:

```text
+------------ Young Generation ------------+------ Old Generation ------+
|  Eden  |  Survivor S0  |  Survivor S1    |  Long-lived objects         |
+------------------------------------------+----------------------------+
  new objects -> survivors (S0/S1)          promoted after surviving N GCs
```

### Young Generation

- **Eden:** almost all new objects are created here.
- **Two Survivor spaces (S0, S1):** hold objects that survived a young GC. One is always empty.
- **Minor (young) GC:** when Eden is full, live objects are copied from Eden and the active survivor space into the other survivor space; everything else is discarded at once. Each survivor's **age** goes up.
- Fast, because it only copies the **few live objects**; dead objects cost nothing.

### Old Generation (Tenured)

- Objects that survive enough young GCs (the **tenuring threshold**, up to 15, adjusted dynamically) are **promoted** here.
- Large objects may go directly here (or into G1 "humongous" regions).
- Collected **less often**, and collections are more expensive (larger area, more live objects).

### Why it matters

- **Short-lived garbage is cheap**; objects that live "a bit too long" (survive several young GCs, then die in old gen) are expensive. This is called **premature promotion**.
- Too small a young gen gives very frequent minor GCs and premature promotion; too big gives longer young pauses.
- **G1** keeps generations but as sets of **regions** (Q22). **Generational ZGC** (Java 21+) also uses generations.

## Q6. How does the JVM allocate memory for objects?

### Step by step for `new Order()`

1. **Class check:** is `Order` loaded and initialized? If not, load it (Q16).
2. **Size:** the object size is known from the class layout (header + fields, rounded to 8 bytes).
3. **Allocate space** (usually in **Eden**).
4. **Zero the memory** (fields get default values: 0, false, null).
5. **Set the object header** (mark word: hash, lock and GC info; class pointer).
6. **Run the constructor** (`<init>`) to set the field values.
7. **Return the reference.**

### How allocation is so fast: TLABs and bump-the-pointer

- Each thread gets its own **TLAB** (Thread-Local Allocation Buffer), a private chunk of Eden.
- Allocating inside a TLAB is just **"bump the pointer"**: move a pointer forward by the object size. **No locking**, only a few CPU instructions.
- When a TLAB is full, the thread gets a new one (a slightly slower, synchronized path).

```text
TLAB of thread-1:  [obj][obj][obj][  free  ... ]
                                  ^ top pointer: next allocation goes here
```

### Special cases

- **Large objects** (for example, a huge array) may be allocated **directly in the old generation** or in G1 **humongous regions** (objects of at least half a region).
- **Escape analysis** (Q27) can **avoid heap allocation entirely** for objects that never leave a method (scalar replacement).
- If Eden is full, a **young GC** runs first; if memory still can't be found after GC, you get **`OutOfMemoryError`**.

### Object size example (64-bit JVM with compressed pointers)

```java
class Point { int x; int y; }
// header 12 bytes + 4 (x) + 4 (y) = 20 bytes, padded to 24 bytes
```

Tools like **JOL (Java Object Layout)** show the exact layout and size.

## Q7. What is garbage collection, and what problem does it solve?

### The idea in one line

**Garbage collection (GC)** automatically finds objects that the program **can no longer use** and **frees their memory**.

### The problem it solves

In languages like C/C++, developers must free memory themselves (`free`, `delete`). That causes:

- **Memory leaks:** forgetting to free memory.
- **Dangling pointers:** using memory after it was freed (crashes, security holes).
- **Double frees:** freeing the same memory twice.

Java's GC removes these whole classes of bugs. Developers just create objects; the JVM reclaims them when they're unreachable.

### How it works (simplified)

1. **Mark:** start from **GC roots** (Q9) and mark every object reachable from them.
2. **Sweep / Copy / Compact:** reclaim the unmarked (dead) objects. **Copying** moves live objects to a new area (used in the young gen); **compacting** slides live objects together to remove gaps (fragmentation).
3. Modern collectors (G1, ZGC, Shenandoah) do much of this **concurrently** while the application runs, with short **stop-the-world** pauses (Q20).

```java
void handleRequest() {
    List<String> temp = new ArrayList<>();
    temp.add("data");
}   // after return, 'temp' is unreachable: the GC will reclaim it
```

### What GC does NOT solve

- **Logical memory leaks:** objects you no longer need but **still reference** (for example, in a static map) are **never collected** (Q11).
- **Non-memory resources:** files, sockets, DB connections must be closed with **try-with-resources**; GC doesn't close them promptly.
- **Its own cost:** CPU time and pauses, which matter for latency-sensitive systems.

## Q8. How does the JVM determine whether an object is eligible for garbage collection?

### Reachability, not reference counting

An object is **eligible for GC** when it is **not reachable** from any **GC root** through a chain of **strong references**.

The JVM does **not** use reference counting (which can't handle cycles). It uses **tracing**: start from the roots and follow references; anything not reached is garbage.

### Examples

```java
Order a = new Order(1);
a = null;                          // Order 1: no references left: eligible

Order b = new Order(2);
b = new Order(3);                  // Order 2: eligible (reference overwritten)

void process() {
    Order c = new Order(4);
}                                  // Order 4: eligible after the method returns

// Cycles are fine:
Node x = new Node(); Node y = new Node();
x.next = y; y.next = x;            // x and y reference each other
x = null; y = null;                // both eligible: no path from any GC root
```

### Things to remember

- **"Eligible" doesn't mean "collected now":** the GC runs when it decides to (usually when a region fills up). You can't force it; `System.gc()` is only a hint (and often disabled).
- **Weak, soft and phantom references** don't keep an object strongly reachable (Q10).
- **Finalizers** (`finalize()`) are deprecated for removal: they delay collection and are unreliable. Use `try-with-resources` or `Cleaner`.
- Common reasons objects stay reachable unexpectedly: static collections, caches, listeners, ThreadLocals, inner classes holding the outer object, and long-lived sessions (Q11).

## Q9. What are GC roots, and why are they important when analyzing object reachability?

### The idea in one line

**GC roots** are the **starting points** the GC uses to find live objects. Anything reachable from a root is alive; everything else is garbage.

### Main kinds of GC roots

| GC root | Example |
|---|---|
| **Local variables and parameters** on the stacks of live threads | `Order order = ...` inside a running method |
| **Active threads** themselves | Every running `Thread` object |
| **Static fields** of loaded classes | `static Map<String, User> CACHE` |
| **JNI references** | Objects held by native code |
| **Monitors (locks) in use** | Objects used in active `synchronized` blocks |
| **Class objects** from the system class loader | Classes that are never unloaded |
| **JVM internal references** | Exceptions being thrown, system class loader, etc. |

### Why they matter for memory analysis

When something **leaks**, the question is: **"which GC root is keeping this object alive?"**

In a **heap dump** tool (Eclipse MAT, VisualVM, IntelliJ), you use **"Path to GC Roots"** (excluding weak/soft references) to see the chain, for example:

```text
static field  com.app.EventBus.LISTENERS          <- GC root (static field)
  -> ArrayList
    -> Object[]
      -> OrderScreenListener
        -> OrderScreen
          -> byte[] 50 MB image buffer             <- the memory you didn't expect to keep
```

This shows exactly **what to fix**: here, the listener was never unregistered.

**Common root types in leaks:** static fields (caches, registries), thread-local maps of pool threads, and long-running threads holding large local variables.

## Q10. How do strong, soft, weak, and phantom references differ?

| Type | Collected when | `get()` returns | Typical use |
|---|---|---|---|
| **Strong** (normal reference) | **Never** while reachable | The object | Normal code |
| **Soft** (`SoftReference`) | Only when the JVM is **low on memory** (before throwing OOM) | Object until cleared | Memory-sensitive caches |
| **Weak** (`WeakReference`) | At the **next GC** once no strong/soft references remain | Object until cleared | Metadata attached to objects, canonical maps, listeners |
| **Phantom** (`PhantomReference`) | After the object is finalized and ready to be freed | **Always `null`** | Cleanup of native resources after an object dies (`Cleaner`) |

### Examples

```java
// Strong
Order order = new Order(1);                       // stays as long as 'order' references it

// Soft: keep if memory allows
SoftReference<byte[]> imageCache = new SoftReference<>(loadImage());
byte[] img = imageCache.get();                    // may be null after memory pressure
if (img == null) { img = loadImage(); imageCache = new SoftReference<>(img); }

// Weak: don't keep the key alive just because of this map
WeakHashMap<Session, Metadata> extra = new WeakHashMap<>();
extra.put(session, meta);  // entry disappears once session is unreachable

// Phantom via Cleaner (Java 9+): run cleanup after the object becomes unreachable
private static final Cleaner CLEANER = Cleaner.create();
class NativeBuffer implements AutoCloseable {
    private final Cleaner.Cleanable cleanable;
    NativeBuffer(long address) { cleanable = CLEANER.register(this, () -> free(address)); }
    public void close() { cleanable.clean(); }   // explicit close is still preferred
}
```

**ReferenceQueue:** soft, weak and phantom references can be registered with a queue, so your code learns when the referent was collected (used for cleanup).

### Practical notes

- **SoftReference caches are hard to control:** the JVM clears them in bulk under memory pressure, which can cause GC thrashing and sudden cache misses. A **bounded cache** (Caffeine with a maximum size) is usually better.
- **`WeakHashMap` keys are weak, values are strong:** if the value references the key, the entry never goes away.
- **String literals and boxed small integers** are always strongly reachable (interned/cached), so weak references to them won't clear.

## Q11. How can a Java application leak memory despite automatic garbage collection?

### What a Java memory leak is

GC only frees **unreachable** objects. A leak happens when objects are **no longer needed by the application** but are **still reachable**, so they can never be collected. Memory grows until `OutOfMemoryError`.

### Common causes

**1. Static collections that only grow:**

```java
public class AuditService {
    private static final List<AuditEvent> EVENTS = new ArrayList<>();   // never cleared
    public void record(AuditEvent e) { EVENTS.add(e); }
}
```

**2. Unbounded caches:** a `HashMap` used as a cache, with no size limit or expiry (Q32).

**3. Listeners and callbacks never unregistered** (Q31).

**4. ThreadLocal values not removed** in thread pools (Cat 5, Q63).

**5. Non-static inner classes and lambdas** that keep a reference to a large outer object, and are themselves stored long-term.

**6. Keys with broken `equals`/`hashCode`** in a `HashMap`/`HashSet`: "the same" key is added again and again as a new entry.

```java
class Key { String id; }       // no equals/hashCode
map.put(new Key("A"), value);  // every call adds a NEW entry
```

**7. Unclosed resources:** streams, connections, `ResultSet`s keep native and heap memory (and DB connections).

**8. Class-loader leaks** in app servers or plugin systems (Q18).

**9. Hibernate/JPA persistence contexts** holding thousands of entities in long transactions or batch jobs (Q33).

**10. Large HTTP sessions** holding user data for long-lived sessions.

**11. Queues that grow** because consumers are slower than producers (unbounded executor queues).

### Detection

Old-gen usage that **keeps rising after each full GC** (a "sawtooth with a rising floor"), then **heap dump analysis** (Q36-Q41).

## Q12. How does a memory leak differ from legitimately high memory usage?

| | Memory leak | Legitimately high memory usage |
|---|---|---|
| Heap **after GC** over time | **Keeps rising**, never levels off | **Stable**: rises with load, then levels off or drops |
| Relation to load | Grows even with **constant** load, and doesn't fall when load drops | Follows load and data size; drops when load falls |
| Restart effect | Temporarily fixes it; problem returns after similar time | No change in pattern |
| Heap dump | One or a few object types/collections growing without limit, held by an unexpected root | Expected structures (caches at their max size, request data) |
| Fix | Code change (remove references, bound caches) | More heap or less data per instance (capacity planning, scaling) |

### How to tell them apart

**1. Look at the live data size after full GCs** (the floor of the sawtooth), not total heap use. Heap use is **normally** high before GC; that's how GCs work.

```text
Leak:                         Healthy:
  /|  /|  /|  /|                /|  /|  /|  /|
 / | / | / |/ |  floor rises   / | / | / | / |   floor stays flat
```

**2. Hold load constant** (load test) for hours: does the floor keep rising?

**3. Compare two heap dumps** taken some time apart: which object counts grew, and do they ever shrink?

**4. Check expectations:** a cache configured for 1 million entries of 1 KB legitimately needs about 1 GB.

**Example:** a service uses 3 GB after GC. If that stays at 3 GB for days, and a heap dump shows a 2.5 GB product catalog loaded on purpose, it is legitimate high usage; give it more heap or reduce the catalog in memory. If it grows from 1 GB to 3 GB over 6 hours under steady traffic, it is a leak.

## Q13. What is the difference between OutOfMemoryError and StackOverflowError?

| | OutOfMemoryError | StackOverflowError |
|---|---|---|
| Memory area | **Heap** (most often), Metaspace, native memory, direct buffers, threads | A **thread's stack** |
| Cause | Too many live objects, leak, too-small heap, too many threads, etc. | **Too deep a call chain**: usually unbounded or very deep **recursion** |
| Affects | Often the whole JVM | Usually just the thread that overflowed |
| Common messages | `Java heap space`, `GC overhead limit exceeded`, `Metaspace`, `unable to create native thread`, `Direct buffer memory` | `java.lang.StackOverflowError` with a repeating stack trace |
| Fix | Find leaks, size the heap, reduce data held | Fix recursion (base case), convert to iteration, or increase `-Xss` |

Both are `Error` subclasses of `VirtualMachineError`: don't catch them in normal code.

### Examples

```java
// StackOverflowError: no base case
int factorial(int n) { return n * factorial(n - 1); }

// Also common: toString()/equals()/hashCode() calling each other in bidirectional
// JPA relationships (Order.toString prints customer, Customer.toString prints orders)

// OutOfMemoryError: Java heap space
List<byte[]> hog = new ArrayList<>();
while (true) hog.add(new byte[10 * 1024 * 1024]);
```

### Production advice

- Run with **`-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps`** to capture evidence automatically, and usually **`-XX:+ExitOnOutOfMemoryError`** so a container restarts cleanly instead of running in a broken state.
- After an OOM, the JVM's state is unreliable (some threads may have died halfway through their work). Restart rather than try to continue.
- For `StackOverflowError`, the repeated frames in the stack trace usually point straight at the recursive cycle.

## Q14. What are Bootstrap, Platform, and Application ClassLoaders?

Java (9+) has three built-in class loaders in a **parent-child hierarchy**:

```text
Bootstrap ClassLoader      (native, part of the JVM)   java.base: java.lang, java.util ...
        ^
Platform ClassLoader       (was Extension in Java 8)   java.sql, java.xml, java.net.http ...
        ^
Application (System) ClassLoader          your classpath / module path
        ^
Custom loaders (Tomcat web-app loaders, Spring Boot LaunchedClassLoader, plugin loaders)
```

| Loader | Loads | Notes |
|---|---|---|
| **Bootstrap** | Core JDK modules (`java.base` etc.) | Written in native code; shows as `null` in `getClassLoader()` |
| **Platform** | Other JDK modules (`java.sql`, `java.xml`...) | Replaced the Java 8 **Extension** loader (`jre/lib/ext`) |
| **Application** | Classes from `-classpath` / `--module-path` | `ClassLoader.getSystemClassLoader()` |

```java
System.out.println(String.class.getClassLoader());          // null (bootstrap)
System.out.println(java.sql.Connection.class.getClassLoader()); // PlatformClassLoader
System.out.println(OrderService.class.getClassLoader());     // AppClassLoader
```

### Parent delegation model

When asked to load a class, a loader **first asks its parent**; it loads the class itself only if the parent can't. Benefits:

- **Security:** nobody can replace `java.lang.String` with their own version on the classpath.
- **Consistency:** core classes are loaded once and shared.

### Why it matters

- A class is identified by its **name + its class loader**. The same class loaded by two loaders gives **two different types** (Q17).
- **Application servers** (Tomcat) use a separate loader per web app (often **child-first** for web-app classes) to isolate applications.
- **Spring Boot fat JARs** use a custom loader to read nested JARs.
- Class loaders are central to **hot reload**, **plugins**, and **class-loader leaks** (Q18).

## Q15. What is the JIT compiler, and how does it improve application performance?

### The idea in one line

The **Just-In-Time (JIT) compiler** turns frequently executed (**hot**) bytecode into **optimised native machine code while the application runs**.

### Why it's needed

- The **interpreter** starts quickly but executes bytecode slowly, instruction by instruction.
- Compiling everything up front would make startup slow and couldn't use runtime information.
- The JIT compiles **only the hot code**, using **real runtime profiles** (which branches are taken, which types actually appear).

### Tiered compilation (default in HotSpot)

| Tier | Who | What |
|---|---|---|
| 0 | Interpreter | Runs code and collects profile data |
| 1-3 | **C1** (client compiler) | Fast compilation, basic optimisations, plus profiling |
| 4 | **C2** (server compiler) | Slow compilation, **aggressive optimisations** based on profiles |

A method moves up the tiers as it gets hotter (based on invocation and loop counters).

### Key optimisations

- **Inlining:** replace a method call with the method body (removes call overhead and enables further optimisations). The most important one.
- **Escape analysis:** remove allocations and locks for objects that don't escape (Q27).
- **Loop optimisations:** unrolling, removing range checks, **vectorisation** (SIMD).
- **Dead-code elimination**, constant folding.
- **Speculative optimisations:** for example, "this interface call always sees `ArrayList`", so call it directly. If the assumption breaks, the JVM **deoptimises** back to the interpreter and recompiles.

### Effects you'll see

- **Warm-up:** the first requests after startup are slower until hot code is compiled (Q28).
- After warm-up, Java code often runs close to C/C++ speed.
- **Code cache:** compiled code is stored in native memory (`-XX:ReservedCodeCacheSize`); if it fills up, compilation stops and performance drops ("CodeCache is full" warning).

### Related technologies

- **GraalVM** JIT compiler (an alternative to C2).
- **AOT / Native Image** (GraalVM): compile ahead of time for fast startup and low memory, giving up some peak performance and dynamic features.
- **CDS / AppCDS** and **Project Leyden** (AOT class loading and linking caches, JDK 24+): reduce startup and warm-up time.

# Part 2: Intermediate — JVM Internals, Collectors, and Diagnostic Tools

## Q16. Explain the class-loading lifecycle: loading, linking, and initialization.

```text
Loading --> Linking (Verification -> Preparation -> Resolution)
        --> Initialization --> Use --> Unloading
```

### 1. Loading

- A class loader **finds** the `.class` bytes (JAR, directory, network, generated at runtime).
- The JVM **parses** them and creates the class's internal representation in **Metaspace** and a `java.lang.Class` object on the heap.
- Triggered **lazily**: the first time the class is actually needed.

### 2. Linking

- **Verification:** checks that the bytecode is **valid and safe** (correct types, no stack overflow tricks, no jumps into the middle of instructions). Failure gives `VerifyError`.
- **Preparation:** allocates **static fields** and sets them to **default values** (0, false, null). No user code runs yet.
- **Resolution:** turns **symbolic references** (names like `com/app/Order`) into direct references. Usually done lazily when first used. Failure gives `NoClassDefFoundError`, `NoSuchMethodError`, etc.

### 3. Initialization

- Runs the class's **static initializer** (`<clinit>`): static field assignments and `static { }` blocks, **in source order**.
- Happens on **first active use**: creating an instance, calling a static method, reading/writing a non-constant static field, reflection (`Class.forName`), or initializing a subclass.
- The JVM guarantees initialization runs **exactly once**, and is **thread-safe** (other threads wait). That's why the **holder-class singleton** idiom works.

```java
class Config {
    static final int MAX = 10;  // compile-time constant: inlined, no init needed
    static final Map<String, String> PROPS = load();  // runs during initialization
    static { System.out.println("Config initialized"); }

    private static Map<String, String> load() { return Map.of("env", "prod"); }
}

int x = Config.MAX;        // does NOT trigger initialization (constant)
var p = Config.PROPS;      // triggers initialization: prints "Config initialized"
```

### Errors to recognise

| Error | Meaning |
|---|---|
| `ClassNotFoundException` | Explicit loading by name failed (`Class.forName`, `loadClass`): class not on the classpath |
| `NoClassDefFoundError` | Class was present at compile time but missing at runtime, **or** its static initialization failed earlier |
| `ExceptionInInitializerError` | An exception was thrown inside a static initializer (later uses then get `NoClassDefFoundError`) |
| `UnsupportedClassVersionError` | Class compiled for a newer Java version than the running JVM |
| `NoSuchMethodError` | Compiled against a different version of a library (dependency conflict) |

### Unloading

A class is unloaded only when its **class loader** becomes unreachable (and all its classes and instances too). Classes from the built-in loaders are effectively never unloaded.

## Q17. How can class-loader boundaries cause class-identity or casting problems in a large application?

### The rule

At runtime, a class's identity is **(fully qualified name + defining class loader)**. The same `com.app.User` class loaded by **two different loaders** is **two different, incompatible types**.

### The classic symptom

```text
java.lang.ClassCastException: class com.app.User cannot be cast to class com.app.User
(com.app.User is in unnamed module of loader 'app';
 com.app.User is in unnamed module of loader
   org.springframework.boot.devtools.restart.classloader.RestartClassLoader @6a5b)
```

The names are identical, but the loaders differ.

### Where it happens

- **Spring Boot DevTools:** your classes are loaded by a **restart loader**, but a library (or a cache such as Ehcache/Redis serialisation) created objects using the **base loader**. Casting cached objects fails after a restart.
- **Application servers:** two web apps (each with their own loader) share objects through a shared cache, JNDI or a static registry in a common library.
- **Plugin systems / OSGi:** a plugin passes its own copy of a shared interface type.
- **Duplicate JARs:** a library bundled both in the server's `lib` and in the application's `WEB-INF/lib`.
- **Deserialization** (Java serialisation, Jackson polymorphic typing) using the wrong loader: `ClassNotFoundException`, or objects of the "wrong" class.
- **`LinkageError: loader constraint violation`**: the JVM detects two loaders disagreeing on a shared type.

### How to avoid and fix

- **Share types through a common parent loader:** put shared interfaces/DTOs in **one** place (for example, the server's shared lib), and don't bundle them again.
- **Use the right context loader:** frameworks use `Thread.currentThread().getContextClassLoader()`; set it correctly in plugin or thread-pool code.
- **Exchange data, not objects,** across boundaries: JSON, `Map`s of JDK types, or interfaces loaded by the parent.
- **Remove duplicate dependencies:** `mvn dependency:tree`, the Maven Enforcer "banDuplicateClasses" rule.
- **Diagnose:** print `obj.getClass().getClassLoader()` and `Target.class.getClassLoader()`; use `-verbose:class` (or `-Xlog:class+load`) to see where each class was loaded from.
- For DevTools issues: exclude the library from restart (`spring-devtools.properties`), or disable DevTools.

## Q18. How can class loaders contribute to memory leaks?

### Why a class loader can't be collected

A class loader holds references to **all classes it loaded**, and each class holds its **static fields**. A loader (and **all its classes, their metadata in Metaspace, and everything their static fields reference**) can be collected only when **nothing outside** references:

- the loader itself,
- **any** class it loaded,
- **any instance** of those classes.

A **single stray reference** keeps the whole graph alive: possibly thousands of classes and lots of heap.

### Classic scenario: redeploying a web app in Tomcat

Each redeploy creates a **new** web-app class loader. The old one should be collected, but something outside the app still references it:

```text
Tomcat thread pool thread (lives forever)
  -> ThreadLocalMap
     -> value: com.myapp.UserContext instance   (loaded by old WebappClassLoader)
        -> its Class -> old WebappClassLoader -> ALL old classes + static data
```

After several redeploys: **`OutOfMemoryError: Metaspace`** (or `PermGen space` on old Java).

### Common causes

- **ThreadLocals** in server threads holding app objects.
- **Threads started by the app** and not stopped (timers, schedulers), whose context class loader is the app's loader.
- **JDBC drivers** registered in `DriverManager` (a JDK class) and not deregistered.
- **Static registries in shared/parent libraries** (logging frameworks, JMX MBeans, bean introspection caches, shutdown hooks) holding app classes.
- **Dynamically generated classes** with new loaders (scripting engines, Groovy, some proxy/serialization libraries, repeated `new URLClassLoader`) that are cached forever.

### Prevention and diagnosis

- Clean up on shutdown: stop threads and executors, deregister drivers, remove ThreadLocals, unregister MBeans (Spring does most of this if you use managed beans).
- Prefer **one app per JVM** (containers, Spring Boot fat JARs): redeploy means **restart the JVM**, so the problem disappears.
- **Diagnose:** Metaspace grows after each redeploy; `jcmd <pid> VM.classloader_stats` shows many loaders; in a heap dump, find **duplicate classes** loaded by several loaders and follow the **path to GC roots** of the old loader. Tomcat logs warnings like "appears to have started a thread... but has failed to stop it".

## Q19. What do Minor GC, Major GC, and Full GC mean? How does their interpretation depend on the collector?

### General meaning

| Term | Usual meaning |
|---|---|
| **Minor GC (Young GC)** | Collects only the **young generation** (Eden + survivors). Frequent, usually short |
| **Major GC** | Collects the **old generation**. Not a precise term: some people mean old-gen collection, others mean Full GC |
| **Full GC** | Collects the **whole heap** (young + old, often Metaspace too), usually **stop-the-world** and **compacting** |

### It depends on the collector

| Collector | What actually happens |
|---|---|
| **Serial / Parallel** | Minor GC = young, stop-the-world copying. "Major"/Full GC = whole heap, stop-the-world mark-compact (long pauses, several seconds on big heaps) |
| **CMS** (removed in Java 14) | Old gen mostly collected **concurrently**; a Full GC meant "concurrent mode failure": a long fallback pause |
| **G1** | **Young** GCs, then a **concurrent marking** cycle, then **Mixed** GCs (young + some old regions). A **Full GC** is a **fallback** when G1 can't keep up: a warning sign, not routine |
| **ZGC / Shenandoah** | Almost all work is **concurrent**; pauses are tiny and don't depend on heap size. Generational ZGC has minor (young) and major (whole heap) **cycles**, but both are mostly concurrent. "Allocation stall" is the warning sign instead of Full GC |

### Practical interpretation

- **Read GC logs in terms of your collector**, with unified logging (`-Xlog:gc*`):

```text
[12.3s][info][gc] GC(42) Pause Young (Normal) (G1 Evacuation Pause) 512M->128M(1024M) 8.1ms
[98.7s][info][gc] GC(97) Pause Young (Mixed) (G1 Evacuation Pause) 700M->420M(1024M) 15.2ms
[310.1s][info][gc] GC(150) Pause Full (G1 Compaction Pause) 1020M->980M(1024M) 2841.5ms
```

- The last line is a problem: a long Full GC that freed **very little** (heap almost full of live data): a leak, or a too-small heap.
- Frequent Full GCs in G1 usually mean: **heap too small**, **leak**, **humongous allocations**, **`System.gc()` calls**, or **Metaspace** pressure (Q23).

## Q20. What happens during a stop-the-world pause, and how can it affect request latency?

### What a stop-the-world (STW) pause is

The JVM **stops all application threads** at a **safepoint** (a point in the code where the thread's state is well defined), does work that needs a consistent view of the heap, then resumes them.

### Steps

1. **Safepoint request:** the JVM asks all threads to stop.
2. **Time to safepoint (TTSP):** each thread runs until it reaches a safepoint check (method return, loop back-edge). A thread in a long **counted loop** without safepoint checks can **delay everyone**.
3. **The work:** GC phases such as root scanning, copying live young objects, marking remarks, compaction. Also non-GC operations: deoptimisation, class redefinition, biased-lock revocation (older JVMs), thread dumps.
4. **Resume** all threads.

### Effect on request latency

During the pause **nothing in your application runs**: requests in progress freeze, nothing is accepted from sockets, timers are late.

- A **200 ms pause** adds up to 200 ms to **every request in flight** at that moment. Average latency barely moves, but **p99/p99.9 latency** jumps.
- **Timeouts:** a 3-second Full GC can make callers time out, trigger **retries** (more load), fail **health checks** (Kubernetes restarts the pod), or cause **session/heartbeat expiry** (Kafka consumer rebalances, ZooKeeper sessions, distributed lock losses).
- **Cascading failures** in microservices: one paused service slows all its callers.

### Measuring

```bash
-Xlog:gc*,safepoint:file=gc.log:time,uptime,level,tags
```

Look at pause times **and** safepoint times (the time to reach the safepoint is not always included in "GC pause" numbers). JFR records GC pauses and safepoints too.

### Reducing the impact

- Use a **low-pause collector** (G1 with a sensible `MaxGCPauseMillis`, or **ZGC** for sub-millisecond pauses).
- **Reduce allocation rate and live-set size** (less to scan and copy).
- Avoid **Full GCs** (right heap size, no leaks, no `System.gc()`).
- Size timeouts and health checks to tolerate occasional short pauses.

## Q21. How do Serial GC, Parallel GC, G1 GC, and ZGC differ in their goals and trade-offs?

| | Serial | Parallel | G1 (default since Java 9) | ZGC |
|---|---|---|---|---|
| Goal | Simplicity, small footprint | **Maximum throughput** | **Balance**: good throughput with **predictable pauses** | **Ultra-low latency** at any heap size |
| GC threads | One | Many (parallel), all STW | Parallel STW + concurrent marking | Mostly **concurrent** |
| Typical pauses | Long (proportional to heap) | Long-ish for Full GC (hundreds of ms to seconds) | Tens to a couple of hundred ms (target `MaxGCPauseMillis`, default 200) | **Under 1 ms**, independent of heap size |
| Heap layout | Contiguous generations | Contiguous generations | Equal-size **regions** | Regions (pages); **generational** since Java 21 (default in 23, only mode from 24) |
| Compaction | STW | STW | Incremental, during evacuation | **Concurrent** |
| CPU / memory overhead | Lowest | Low | Moderate | Higher (concurrent work, barriers; needs some headroom) |
| Heap sizes | Small (under ~100 MB) | Small to large | Medium to large (default choice) | Large to very large (multi-GB to TB), but works small too |
| Best for | Small containers, CLI tools, 1 CPU | Batch jobs, data processing where pauses don't matter | Most server applications | Latency-sensitive services (trading, payments, real-time APIs) |
| Flag | `-XX:+UseSerialGC` | `-XX:+UseParallelGC` | `-XX:+UseG1GC` | `-XX:+UseZGC` |

**Also:** **Shenandoah** (Red Hat, low pause, concurrent compaction) and **Epsilon** (no-op GC that never collects: for testing and very short-lived jobs).

### Key trade-off triangle

You can optimise two of **throughput**, **latency (pause time)**, and **memory footprint**, but rarely all three:

- **Parallel:** throughput + footprint, weak on latency.
- **ZGC:** latency, at the cost of some throughput and extra memory/CPU.
- **G1:** a compromise among all three.

### Note on the JVM's default choice

The JVM picks **Serial GC** automatically if it sees **fewer than 2 CPUs or less than about 1.8 GB of memory** ("not a server-class machine"). Small Kubernetes pods may silently run Serial GC. Set the collector explicitly.

## Q22. How does G1 organize the heap and choose regions to collect?

### Regions instead of fixed generations

G1 splits the heap into many **equal-sized regions** (1 MB to 32 MB, about 2,048 regions by default; `-XX:G1HeapRegionSize`). Each region has a role that can change over time:

```text
+---+---+---+---+---+---+---+---+---+---+
| E | E | S | O | O | H | H | E | O |   |
+---+---+---+---+---+---+---+---+---+---+
E = Eden   S = Survivor   O = Old   H = Humongous (one large object)   blank = free
```

- **Young generation** = the set of Eden + Survivor regions (its size is adjusted to meet the pause goal).
- **Humongous** regions hold objects of **at least half a region** (stored in one or more contiguous regions).

### The G1 cycle

**1. Young GC (STW):** evacuates (copies) live objects from all Eden/Survivor regions into new Survivor or Old regions. Freed regions return to the free list.

**2. Concurrent marking:** triggered when old-gen occupancy passes the **IHOP** threshold (initiating heap occupancy percent, adaptive, starting from 45%). It marks live objects in the **whole heap** while the application runs (with short STW initial-mark and remark pauses), and calculates **how much live data each old region has**.

**3. Mixed GCs:** young GC **plus a selection of old regions**. G1 picks the old regions with the **most garbage** (least live data) first, because they free the most memory for the least copying work. That's the "**Garbage-First**" name.

**4. Full GC (fallback):** only if evacuation fails or allocation can't be satisfied.

### How G1 chooses regions

- It keeps **statistics** of how long copying each kind of region takes.
- For each pause, it builds a **collection set (CSet)**: all young regions + as many of the **most profitable** old regions as fit within the **pause-time goal** (`-XX:MaxGCPauseMillis`, default 200 ms).
- **Remembered sets** track references **into** each region from other regions, so G1 can collect a few regions without scanning the whole heap.

### Tuning knobs (use sparingly)

`-XX:MaxGCPauseMillis`, `-Xmx`/`-Xms`, `-XX:G1HeapRegionSize` (for many humongous objects), `-XX:InitiatingHeapOccupancyPercent` (start marking earlier). **Avoid setting the young generation size** (`-Xmn`): it stops G1 from adapting to meet the pause target.

## Q23. What can trigger a Full GC?

### Common triggers

**1. Heap too full / leak:** the old generation fills up and the collector can't free space incrementally. In G1: **evacuation failure** ("to-space exhausted") or **allocation failure** after mixed GCs can't keep up.

**2. Concurrent collector losing the race:** G1 concurrent marking or CMS ("concurrent mode failure") doesn't finish before the heap fills up, because allocation rate is too high or marking started too late.

**3. Humongous allocations (G1):** many large objects (big arrays, huge strings, large JSON buffers) need **contiguous** free regions; fragmentation can force a Full GC.

**4. Explicit `System.gc()` calls:** from application code or libraries (some RMI and direct-buffer code paths). Disable with `-XX:+DisableExplicitGC` (careful with direct buffers), or make them concurrent with `-XX:+ExplicitGCInvokesConcurrent`.

**5. Metaspace threshold:** reaching `MetaspaceSize` (high-water mark) triggers a GC to unload classes; repeated Metaspace growth can cause Full GCs.

**6. Promotion failure:** a young GC can't promote surviving objects because the old gen has no space (Parallel/Serial).

**7. Diagnostic commands:** `jmap -histo:live`, `jcmd GC.class_histogram`, or a **heap dump of live objects** force a full collection.

**8. Heap resizing / too small `-Xms`** (in some collectors growing the heap involves a full collection).

### How to find which one

The GC log shows the **cause** in parentheses:

```text
Pause Full (Allocation Failure)
Pause Full (G1 Compaction Pause)
Pause Full (System.gc())
Pause Full (Metadata GC Threshold)
Pause Full (Heap Dump Initiated GC)
```

**Lead-level point:** for G1 and ZGC, **any Full GC in production is worth investigating**: it means the collector's normal, incremental mechanisms couldn't cope.

## Q24. Which metrics would you examine to determine whether garbage collection is operating effectively?

### Key metrics

| Metric | What healthy looks like | Warning signs |
|---|---|---|
| **GC pause time** (p50, p99, max) | Within your latency budget (for example, G1 p99 under 100-200 ms; ZGC under 1 ms) | Long or growing pauses, any Full GC |
| **Pause frequency** | Steady, consistent with allocation rate | Young GCs many times per second; back-to-back GCs |
| **GC overhead / throughput** (% of time in GC) | Typically under ~5% | Over 10%; "GC overhead limit exceeded" at ~98% |
| **Heap after GC (live set)** | **Stable** over time | **Rising floor**: leak (Q42) |
| **Allocation rate** (MB/s) | Consistent with load | Sudden increase after a release (Q48) |
| **Promotion rate** (young to old) | Low: most objects die young | High: premature promotion, old gen fills fast |
| **Old-gen occupancy trend** | Saw-tooth with a flat floor | Steadily rising |
| **Concurrent cycle duration** (G1 marking, ZGC cycles) | Finishes well before heap fills | Allocation stalls (ZGC), to-space exhausted (G1) |
| **Humongous allocations** (G1) | Rare | Frequent: consider larger regions or smaller objects |
| **Safepoint time / TTSP** | Small | Large: long time-to-safepoint |
| **Metaspace usage** | Flat after startup | Steady growth (Q46) |
| **Container memory (RSS)** | Below the limit with headroom | Close to the limit: OOMKilled risk (Q49) |

### Where to get them

- **GC logs:** `-Xlog:gc*:file=gc.log:time,uptime:filecount=5,filesize=20m`; analyse with **GCeasy**, **GCViewer**.
- **JFR / JDK Mission Control:** pauses, allocation by type and stack, heap after GC.
- **Micrometer + Prometheus/Grafana:** `jvm.gc.pause` (timer), `jvm.gc.memory.allocated`, `jvm.gc.memory.promoted`, `jvm.gc.live.data.size`, `jvm.memory.used`.
- **`jstat -gcutil <pid> 1000`** for a quick live view.

### Most importantly: tie GC metrics to business metrics

GC is "effective" if **application latency SLOs and throughput** are met with acceptable CPU and memory cost. Compare GC pauses with request p99 latency: if they line up, GC is the bottleneck; if not, look elsewhere.

## Q25. How can GC tuning improve latency while reducing throughput, or vice versa?

### Definitions

- **Throughput:** percentage of time spent running **application code** (not GC). High throughput = more work per CPU.
- **Latency:** how long **individual pauses** are (affects request response times).

### Why they pull against each other

**Option A: shorter pauses (better latency).**

- Do work **concurrently** (G1 marking, ZGC everything) or in **smaller pieces** (G1 collects fewer regions per pause).
- Costs: **GC threads compete with application threads for CPU**, plus **read/write barriers** that slow down every reference access a little, and more frequent collections. Total GC work goes **up**, so **throughput goes down**.

**Option B: fewer, longer pauses (better throughput).**

- Let garbage pile up and collect it in **big stop-the-world batches** with all cores (Parallel GC). Very efficient per byte collected.
- Costs: **long pauses** (latency spikes).

### Examples

| Change | Latency effect | Throughput effect |
|---|---|---|
| Switch Parallel to **G1** or **ZGC** | Better (shorter pauses) | Often somewhat lower; ZGC needs more CPU/memory |
| Lower G1 `MaxGCPauseMillis` (200 to 50 ms) | Shorter pauses | More frequent GCs, smaller young gen, more overhead |
| Raise `MaxGCPauseMillis` | Longer pauses | Fewer GCs, better throughput |
| Bigger young generation | Fewer GCs but possibly longer young pauses | Better (less copying overall, fewer promotions) |
| More concurrent GC threads | Concurrent cycles finish sooner (fewer stalls) | Less CPU left for the application |

### Choosing

- **Batch jobs, data pipelines, nightly reports:** throughput matters; pauses don't. **Parallel GC**.
- **User-facing APIs, payments, trading:** latency SLO matters. **G1** (tuned pause target) or **ZGC**.
- **Small containers:** footprint may matter most.

**Lead-level advice:** set **explicit goals** (for example, "p99 under 150 ms at 1,000 requests/s"), change **one parameter at a time**, and measure under **realistic load**. Often the best "GC tuning" is **reducing allocation** in the code.

## Q26. Why can increasing the maximum heap size sometimes make performance worse?

### Reasons

**1. Longer pauses for some collectors and some phases.**
With Parallel/Serial GC, Full GC time grows with the **live data** and heap size. With G1, a bigger heap means more regions and larger remembered sets; if Full GCs happen, they take longer. Bigger heaps can also mean **less frequent but bigger** collections.

**2. Leaks hidden for longer, then bigger failures.**
A leak that crashed in 2 hours now takes 10 hours, and the eventual Full GCs and heap dumps are much bigger and slower.

**3. Container memory limits (OOMKilled).**
JVM memory = heap **+ Metaspace + thread stacks + code cache + direct buffers + GC structures + native libraries**. Raising `-Xmx` to near the container limit leaves no room for the rest, so the kernel **kills the container** (exit code 137) without any Java error (Q49).

**4. Swapping on hosts.**
If the heap exceeds available physical RAM, the OS **swaps** heap pages to disk; GC then touches swapped pages and pauses become **seconds or minutes**.

**5. Losing compressed pointers above about 32 GB.**
Below roughly 32 GB the JVM uses **compressed ordinary object pointers** (4-byte references). Above that, references become 8 bytes: objects get bigger, cache efficiency drops. A 40 GB heap may hold **less** data than a 31 GB heap.

**6. Worse cache and memory locality** and longer marking: more memory to scan and track.

**7. Less memory for the OS page cache**, which databases, Kafka clients, or file I/O rely on.

**8. Masking the real problem:** high allocation rates or inefficient data structures stay unfixed.

### Right approach

- Size the heap from the **live data set**: a common rule of thumb is 3-4x the live set after full GC for G1.
- In containers, set `-XX:MaxRAMPercentage` (often 50-75%) rather than a fixed `-Xmx` equal to the limit.
- Stay **below ~31 GB** unless you really need more (then go well above, for example 48 GB+).
- Measure after each change.

## Q27. What is escape analysis, and how can it reduce allocation or synchronization overhead?

### The idea in one line

**Escape analysis** is a JIT (C2) optimisation that checks whether an object created in a method can be **seen outside** that method or thread. If it **doesn't escape**, the JIT can optimise it away.

### Escape states

| State | Meaning | Example |
|---|---|---|
| **No escape** | Used only inside the method (after inlining) | A temporary `Point` used for a calculation |
| **Argument escape** | Passed to a method but not stored | Passed to a small helper that only reads it |
| **Global escape** | Stored in a field, static, returned, or shared with another thread | Added to a list, returned to the caller |

### Optimisations it enables

**1. Scalar replacement (avoids heap allocation):** the object's fields become plain local variables (in registers); the object is **never allocated**.

```java
double distance(double x1, double y1, double x2, double y2) {
    Point a = new Point(x1, y1);      // doesn't escape
    Point b = new Point(x2, y2);
    return a.distanceTo(b);           // after inlining, no Point objects are created at all
}
```

**2. Lock elision:** locks on an object no other thread can see are **removed**.

```java
String build(String a, String b) {
    StringBuffer sb = new StringBuffer();   // synchronized methods, but sb never escapes
    sb.append(a).append(b);                 // the JIT removes the locking
    return sb.toString();
}
```

**3. Less GC pressure:** fewer allocations mean fewer young GCs.

### Limitations

- Works only **after JIT compilation** (hot code), and depends heavily on **inlining**: if a method is too big to inline, objects passed to it are considered escaping.
- **Arrays** that are large or of unknown size, and objects reaching complex control flow, often aren't replaced.
- You can't rely on it for correctness or guarantee it happens; it's an optimisation that varies between JVM versions (GraalVM's partial escape analysis is more aggressive).

**Practical takeaway:** small, short-lived helper objects (iterators, optionals, small value objects, lambdas in hot loops) are often **free** after JIT. Write clear code first; check allocation with a profiler (JFR, async-profiler `-e alloc`) before "optimising" by hand. Benchmark with **JMH**, not hand-written timing loops.

## Q28. Why can application performance change after JVM warm-up?

### What happens after startup

**1. Interpreted code first:** at startup, all code runs in the **interpreter** (slow).

**2. JIT compilation of hot code:** as methods get called often, C1 and then C2 compile them into optimised native code (Q15). This takes **seconds to minutes** under load, and the compiler threads use CPU meanwhile.

**3. Profile-guided optimisation:** C2 optimises using what it **observed** (types, branches, call targets). If traffic is unusual during warm-up, the code can be optimised for the wrong pattern.

**4. Lazy class loading and initialization:** the first request to each endpoint loads and initializes many classes (Spring proxies, Jackson serializers, Hibernate metadata).

**5. Caches and pools filling up:** connection pools opening connections, application caches (empty at first: all misses), DNS and TLS session caches, Hibernate query plan caches.

**6. GC and heap settling:** the heap grows from `-Xms` toward its working size; GC ergonomics adapt (G1 adjusts young gen size, IHOP).

So the **first requests are slow** (high latency spikes after each deployment or pod restart), and performance **improves** over time.

### It can also get worse later

- **Deoptimisation:** a new type or branch appears (for example, a rare code path), invalidating speculative assumptions; the method falls back to the interpreter and is recompiled.
- **Code cache full:** JIT compilation stops, so new hot code stays interpreted.
- **Memory growth** over hours (leaks, growing caches) increases GC cost.

### How to handle warm-up in production

- **Warm-up traffic** before the pod receives real traffic: Kubernetes **readiness probe** passes only after a warm-up routine calls the main endpoints.
- **Gradual traffic shift** (canary, slow-start in the load balancer).
- Set **`-Xms` equal to `-Xmx`** in containers to avoid heap resizing.
- **Class Data Sharing (AppCDS)**, **Project Leyden AOT cache** (JDK 24+), **CRaC** (checkpoint/restore of a warmed JVM), or **GraalVM Native Image** for faster startup.
- **Benchmark correctly:** use **JMH** with warm-up iterations; measure steady state separately from startup.

## Q29. How can excessive creation of short-lived objects affect performance?

Short-lived objects are **cheap but not free**. Young GC is efficient for objects that die young, but very high allocation rates still cost:

### Effects

**1. More frequent young GCs.** Eden fills faster, so young GCs happen more often. Each one is a stop-the-world pause (short, but frequent pauses add up in p99 latency).

**2. Premature promotion.** When GCs are very frequent, objects that are "medium-lived" (for example, request objects for a 500 ms request) are still alive during several GCs and get **promoted to old gen**, where they die later. Old gen fills with garbage: more mixed/Full GCs.

**3. CPU and memory bandwidth.** Allocating, zeroing and initialising objects uses CPU and memory bandwidth; more objects also mean worse **CPU cache** behaviour.

**4. GC overhead** shows up as reduced throughput (more time in GC).

### Typical sources

- **String concatenation** in loops, `String.format` in hot paths, **logging** that builds messages even when the level is disabled.
- **Autoboxing** (`List<Integer>`, `Map<Long, ...>` in hot loops, streams of boxed values).
- **Streams/lambdas** in very hot tight loops (usually fine; sometimes not).
- **Large temporary collections and byte arrays** (reading a whole file or response into memory, copying arrays).
- **JSON/XML (de)serialisation** of big payloads.
- **Exceptions used for control flow** (stack-trace capture is expensive).
- **Regex `Pattern.compile`** in a method called per request.

### Fixes (after measuring)

```java
// Avoid
log.debug("Order " + order + " total " + total);  // builds the string even if DEBUG is off
// Prefer
log.debug("Order {} total {}", order, total);            // formats only if enabled

// Avoid recompiling on every call
private static final Pattern SKU = Pattern.compile("[A-Z]{3}-\\d{4}");

// Avoid boxing in hot numeric code
long sum = orders.stream().mapToLong(Order::cents).sum();   // primitive stream
```

- **Stream** large payloads instead of loading them fully.
- Reuse **expensive** objects (formatters, compiled patterns, buffers) where safe; **don't** pool cheap objects (pooling small objects is usually slower and causes leaks).
- **Measure first** with JFR allocation profiling or async-profiler (`-e alloc`) to find the real hot spots.

## Q30. How can String objects contribute to memory pressure or OutOfMemoryError?

Strings are usually the **largest share of the heap** in Java applications (often 25%+), so they matter.

### Ways strings cause trouble

**1. Duplicate strings.** The same values ("ACTIVE", "USD", country codes, repeated JSON field values) stored as **separate objects** thousands of times. Fixes: enums, **interning** carefully, or G1 **string deduplication** (`-XX:+UseStringDeduplication`, which shares the underlying byte arrays of equal strings).

**2. Building big strings.** Concatenation in loops creates many intermediate strings; huge strings (multi-MB) may become **humongous** objects in G1.

```java
String report = "";
for (Order o : orders) report += o.toCsv() + "\n";  // copies the whole string every time

StringBuilder sb = new StringBuilder(orders.size() * 64);
for (Order o : orders) sb.append(o.toCsv()).append('\n');   // much better
```

**3. Loading whole files or responses as one String.** `Files.readString(hugeFile)` or reading a 500 MB HTTP body into a String needs that memory (and often a copy or two). Stream it line by line or use streaming JSON parsers.

**4. Unbounded caches or maps keyed by strings** (user IDs, URLs, session IDs) that never evict.

**5. Uncontrolled `String.intern()`.** Interning user input (IDs, URLs) fills the JVM's string table with unique values that stay forever (the table is collected only when strings become unreachable, but heavy use slows things down and wastes memory).

**6. Substring retention (historical).** Before Java 7u6, `substring()` shared the original `char[]`, so a small substring kept a huge string alive. Fixed long ago, but you may still see the advice.

**7. Logging.** Building large log messages (dumping entire payloads), especially at high volume.

**8. Exceptions with huge messages** (entire request bodies in exception messages).

### Helpful JVM features

- **Compact strings (Java 9+):** Latin-1 strings use **1 byte per character** instead of 2, often roughly halving string memory automatically.
- **String deduplication** in G1 (and in other collectors in newer JDKs).

### Diagnose

Heap dump in **Eclipse MAT**: "**Java Basics > Group by value**" on `java.lang.String` shows duplicate strings; check `byte[]` retained by strings.

## Q31. How can listeners and callbacks retain objects longer than intended?

### The problem: the "lapsed listener"

When you register a listener with a long-lived **subject** (an event bus, a singleton service, a static registry), the subject keeps a **strong reference** to the listener. If you **forget to unregister**, the listener, and **everything it references**, stays in memory as long as the subject lives.

```java
public class PriceTicker {                                   // singleton, lives forever
    private final List<PriceListener> listeners = new CopyOnWriteArrayList<>();
    public void register(PriceListener l) { listeners.add(l); }
    public void unregister(PriceListener l) { listeners.remove(l); }
}

public class DashboardSession {
    private final byte[] chartCache = new byte[5_000_000];   // 5 MB per session

    public DashboardSession(PriceTicker ticker) {
        ticker.register(price -> refresh(price));            // lambda captures 'this'
    }
    // session closes... but never unregisters: 5 MB leaked per session
}
```

### Hidden captures

- **Lambdas and anonymous/inner classes** capture `this` (the outer object) if they use any instance member, so the whole outer object is retained.
- **Callbacks in futures** (`CompletableFuture` that never completes) keep their captured objects alive.
- **Scheduled tasks** (`ScheduledExecutorService`, `Timer`) keep references to their task objects until cancelled.

### Fixes

- **Always unregister** in a lifecycle method: `close()`, `@PreDestroy`, `finally`, session-destroyed events. Make the registration return an `AutoCloseable` handle:

```java
public AutoCloseable register(PriceListener l) {
    listeners.add(l);
    return () -> listeners.remove(l);
}

try (AutoCloseable sub = ticker.register(this::refresh)) {
    runDashboard();
}   // unregistered automatically
```

- **Tie listeners to the right lifecycle:** in Spring, prefer `@EventListener` on beans (managed by the container) rather than manual registration from short-lived objects.
- **Weak listeners** (store listeners via `WeakReference`) as a safety net, but they can be collected too early if nothing else holds them (a common surprise with lambdas). Use with care.
- **Cancel** scheduled tasks and futures when the owner is closed.
- **Detection:** heap dump: many instances of a listener or session class; the path to GC roots goes through a listener list in a singleton.

## Q32. How can static collections and unbounded caches cause memory retention?

### Static collections

Static fields are **GC roots** (as long as their class is loaded). Everything in a static collection stays reachable **for the life of the application**.

```java
public class RequestTracker {
    private static final Map<String, RequestInfo> REQUESTS = new ConcurrentHashMap<>();

    public static void start(String id, RequestInfo info) { REQUESTS.put(id, info); }
    // skipped when an exception occurs
    public static void end(String id) { REQUESTS.remove(id); }
}
```

Any path that adds but doesn't remove (an exception, a timeout, a missing `finally`) slowly fills memory.

### Unbounded caches

```java
private final Map<String, Product> cache = new ConcurrentHashMap<>();

Product find(String sku) {
    // grows with every new SKU, forever
    return cache.computeIfAbsent(sku, repository::load);
}
```

- With a **large or unlimited key space** (user IDs, search queries, URLs with parameters), the cache grows without limit.
- Even with a limited key space, **stale data** stays forever (a correctness problem, not only memory).
- Hand-made "LRU" caches are easy to get wrong under concurrency.

### Fixes

- **Use a real cache library** with limits and expiry:

```java
Cache<String, Product> cache = Caffeine.newBuilder()
    .maximumSize(50_000)                           // size limit
    .expireAfterWrite(Duration.ofMinutes(10))      // freshness
    .recordStats()
    .build();
```

- Spring `@Cacheable` with **Caffeine or Redis** configured with size and TTL (the default `ConcurrentMapCacheManager` is **unbounded**).
- Ask "**what removes entries?**" for every collection that lives longer than a request. Use `try/finally` for add/remove pairs.
- Avoid static mutable state; prefer **Spring-managed beans** with clear lifecycles.
- **Monitor** cache size and hit rate (Micrometer cache metrics).
- For memory-sensitive data, **weak-keyed** maps (`WeakHashMap`, Caffeine `weakKeys()`), but remember values are strong.

## Q33. How can Hibernate or JPA usage cause unexpected memory growth?

### 1. The persistence context (first-level cache) grows in long transactions

Every entity loaded or saved inside a transaction stays in the **EntityManager / Session** until it ends, along with a **snapshot copy** for dirty checking. A batch job that loads 1 million rows in one transaction holds **all of them twice**.

```java
// Bad: everything stays in the persistence context
@Transactional
public void importAll(List<OrderDto> rows) {
    for (OrderDto dto : rows) {
        em.persist(toEntity(dto));            // 1,000,000 managed entities
    }
}

// Better: flush and clear in batches
@Transactional
public void importAll(List<OrderDto> rows) {
    for (int i = 0; i < rows.size(); i++) {
        em.persist(toEntity(rows.get(i)));
        if ((i + 1) % 500 == 0) {
            em.flush();                        // write the batch to the DB
            em.clear();                        // detach: memory freed
        }
    }
}
// plus: hibernate.jdbc.batch_size=500
```

### 2. Loading too much data

- `findAll()` on large tables; **EAGER** fetching pulls whole object graphs (`Order -> Customer -> all orders -> all items...`).
- **`JOIN FETCH` of collections with pagination**: Hibernate warns "firstResult/maxResults specified with collection fetch; applying in memory!" and loads **everything** into memory to paginate.
- **Cartesian products** when fetching several collections.

**Fixes:** pagination (prefer **keyset** pagination for large tables), **DTO projections** (select only needed columns), **LAZY** fetching by default, `@EntityGraph` for what's really needed, and **streaming** (`Stream<T>` query results with a fetch size, in a read-only transaction).

### 3. Open Session in View (OSIV)

Spring Boot enables `spring.jpa.open-in-view=true` by default: the persistence context stays open for the **whole web request**, including view rendering and JSON serialisation. Lazy loading during serialisation can load huge graphs. Set it to **false** and load what you need in the service layer.

### 4. Query plan cache

Queries built with **different literal values** or `IN` clauses with varying list sizes create **many distinct query plans** in Hibernate's plan cache (`hibernate.query.plan_cache_max_size`). Use bind parameters and `hibernate.query.in_clause_parameter_padding=true`.

### 5. Second-level cache and query cache

Unbounded or poorly configured caches (Ehcache, Infinispan) holding many entities, or the **query cache** invalidated and refilled constantly.

### 6. Long-lived sessions held in HTTP sessions or static fields

Storing entities (with their lazy proxies and session references) in HTTP sessions or caches keeps large graphs alive.

### Diagnose

Heap dump dominated by `org.hibernate.engine.internal.StatefulPersistenceContext`, `EntityEntry`, your entity classes, or `QueryPlanCache`. Enable Hibernate statistics (`hibernate.generate_statistics`) to see entity load counts.

## Q34. What is a heap dump, and how does it differ from a thread dump?

### Heap dump

A **snapshot of all objects in the heap** at one moment: each object's class, fields, values, and the references between objects (and GC roots). Saved as an **`.hprof`** binary file, roughly **the size of the used heap** (gigabytes).

**Used for:** memory problems: leaks, `OutOfMemoryError`, "what is using all this memory?", duplicate strings, oversized caches.

**Tools:** Eclipse MAT, VisualVM, IntelliJ IDEA profiler, JDK Mission Control (limited), YourKit.

### Thread dump

A **snapshot of all threads**: each thread's **name, state** (RUNNABLE, BLOCKED, WAITING...), **stack trace**, and **locks** held or waited for. A small **text** output (KB to a few MB).

**Used for:** hangs, slow responses, deadlocks, high CPU, thread-pool exhaustion, "what is the application doing right now?".

**Tools:** `jcmd <pid> Thread.print`, `jstack`, `kill -3` (prints to stdout), fastThread.io, IBM TMDA, IntelliJ.

### Comparison

| | Heap dump | Thread dump |
|---|---|---|
| Captures | **Objects** in memory | **Threads** and their stacks |
| Answers | "What is using memory, and why is it retained?" | "What is each thread doing or waiting for?" |
| Size | Large (GBs) | Small (KB-MB) |
| Cost to take | Expensive: **pauses the JVM** for seconds to minutes | Cheap: short safepoint pause |
| How often | Once or twice per investigation | **Several in a row** (for example, every 5 s) to see progress |
| Sensitive data | **Yes**: contains all data in memory (passwords, PII, tokens) | Mostly code locations; small risk (thread names, some values) |
| Command | `jcmd <pid> GC.heap_dump /tmp/heap.hprof` | `jcmd <pid> Thread.print` |

**Related:** a **class histogram** (`jcmd <pid> GC.class_histogram`) is a lightweight summary (object counts and sizes per class), useful as a quick first look without a full dump.

## Q35. How would you capture a heap dump from a production JVM? What operational impact would you consider?

### Ways to capture

**1. Automatically on OutOfMemoryError (set this up in advance):**

```bash
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/dumps/       # a mounted volume with enough space
-XX:+ExitOnOutOfMemoryError         # then restart cleanly
```

**2. On demand with jcmd (recommended):**

```bash
# live objects only (runs a full GC first)
jcmd <pid> GC.heap_dump /dumps/orders-$(date +%s).hprof
# include unreachable objects too
jcmd <pid> GC.heap_dump -all /dumps/orders-all.hprof
```

**3. Other options:** `jmap -dump:live,format=b,file=heap.hprof <pid>`, the `HotSpotDiagnosticMXBean` via JMX, Spring Boot Actuator's **`/actuator/heapdump`** endpoint (secure it!), or tools in APM agents.

**In Kubernetes:**

```bash
kubectl exec -it orders-7d9f -- jcmd 1 GC.heap_dump /dumps/heap.hprof
kubectl cp orders-7d9f:/dumps/heap.hprof ./heap.hprof
```

### Operational impact to consider

| Concern | Detail and mitigation |
|---|---|
| **Pause** | The JVM is **stopped** while the dump is written: seconds to **minutes** for large heaps. Requests time out; **health checks may fail and Kubernetes may restart the pod mid-dump**. Take the instance **out of the load balancer** first, and relax liveness probes temporarily |
| **Disk space** | File is about the used-heap size; may fill the disk or exceed ephemeral storage limits (pod eviction). Use a volume with enough space; compress afterwards (`gzip`, or `-gz` option in newer JDKs) |
| **Container memory** | Writing the dump uses extra native memory and page cache, which can push the pod over its memory limit (OOMKilled) |
| **"live" option** | Triggers a **Full GC** first (longer pause) but gives a smaller, cleaner dump. Skip it when investigating what is "garbage but not yet collected" |
| **Sensitive data** | The dump contains **everything in memory**: passwords, tokens, card data, PII. Treat it as **confidential**: restricted access, encrypted storage, delete after analysis, follow GDPR/PCI policies |
| **Choose the right instance** | Pick one instance that shows the problem (for example, high old-gen usage), while others keep serving traffic |
| **Timing** | Capture when the problem is **visible** (memory high), ideally two dumps some time apart to compare growth |
| **Analysis resources** | Analysing a 16 GB dump in MAT needs a machine with enough RAM; run MAT's headless parser on a server |

**Lighter alternatives first:** `jcmd <pid> GC.class_histogram` (fast, small) taken a few times to see which classes grow, and **JFR** with the `OldObjectSample` event (low overhead, shows likely leak candidates and their paths to roots).

# Part 3: Advanced — Memory Analysis and Production Scenarios

## Q36. How would you analyze a heap dump to identify the objects consuming the most memory?

Using **Eclipse Memory Analyzer (MAT)** as the example (VisualVM, IntelliJ and YourKit have similar views).

### Step 1: open the dump and read the overview

MAT parses the `.hprof` file and shows the **heap size**, number of objects and classes, and a pie chart of the **biggest objects by retained size**.

### Step 2: run the "Leak Suspects" report

MAT automatically finds objects or groups that hold a **large share of the heap**, and shows the **accumulation point** and the **path from GC roots**:

```text
Problem Suspect 1
One instance of "com.shop.cache.ProductCache"
loaded by "jdk.internal.loader.ClassLoaders$AppClassLoader"
occupies 1,612,403,224 (78.4%) bytes. The memory is accumulated in one instance of
"java.util.concurrent.ConcurrentHashMap$Node[]".
```

### Step 3: Histogram (by class)

Lists every class with **object count**, **shallow heap** and **retained heap** (Q37).

- Sort by **retained heap** to see which classes keep the most memory alive.
- Very common at the top: `byte[]`, `String`, `HashMap$Node`, `Object[]`. These are usually **symptoms**; you need to know **who holds them**. Use "**Merge Shortest Paths to GC Roots**" or "**Immediate Dominators**" on them.

### Step 4: Dominator tree

Shows the **largest individual objects** and what they keep alive (Q38). Expand the top entries to find the **owning collection or object** (a cache, a session, a persistence context, a queue).

### Step 5: find why it is retained

On the suspect object: **Path to GC Roots** (exclude weak/soft/phantom references) shows the reference chain, for example a static field, a thread's ThreadLocal, or a listener list (Q39).

### Step 6: inspect contents

- Look at the **actual data** in the collection: what kind of keys, how old, any pattern (all from one tenant, one endpoint, one batch job)?
- **OQL** (Object Query Language) queries, for example:

```sql
SELECT s.toString() FROM java.lang.String s WHERE s.@retainedHeapSize > 1000000
```

- "**Collections > Fill Ratio**" for mostly empty collections; "**Group by value**" for duplicate strings.

### Step 7: compare dumps (for leaks)

Take two dumps a few hours apart and compare histograms: the classes whose counts **keep growing** point to the leak.

### Step 8: connect to code

Map the holder object to the code path that adds to it and the missing removal / limit. Then fix, deploy and validate (Q50).

**Tip:** for large dumps, run MAT's headless parse on a server with enough memory (`ParseHeapDump.sh heap.hprof org.eclipse.mat.api:suspects`), and open the generated reports.

## Q37. What is the difference between an object's shallow size and retained size?

### Shallow size

The memory used by **the object itself**: its header plus its fields (primitive values and **references**, not the objects those references point to).

### Retained size

The memory that would be **freed if this object were garbage collected**: its shallow size **plus** the shallow sizes of all objects that are reachable **only through it** (its **retained set**).

### Example

```java
class Order {  // shallow: about 24 bytes (header + 2 references + padding)
    String id;                    // -> String "ORD-1" (about 24 + 24 bytes for its byte[])
    List<Item> items;             // -> ArrayList with 1,000 Item objects (~ 50 KB in total)
}
```

- **Shallow size of the `Order`:** about 24 bytes.
- **Retained size of the `Order`:** about 50 KB, **if nobody else** references the id string, the list or the items.
- If another object **also** references the `items` list, the list and items are **not** in Order's retained set (freeing the Order wouldn't free them), so the retained size drops to about 72 bytes.

### Why it matters

- **Shallow size** misleads: a `HashMap` object is tiny (about 48 bytes) even if it holds 2 GB of entries.
- **Retained size** answers "**how much memory does this object keep alive?**", which is what you need to find leaks and big consumers.
- In the histogram, `byte[]` may have the biggest **shallow** total, but the class with the biggest **retained** total (like `ProductCache`) is the real owner.

```text
Class              Objects     Shallow Heap     Retained Heap
ProductCache             1             32 B          1.6 GB    <- the owner
byte[]           2,400,512          1.1 GB          1.1 GB    <- the symptom
```

**Note:** retained sizes are computed from the **dominator tree** (Q38); MAT shows exact values for the dominator tree and approximations in the histogram until you compute them.

## Q38. What is a dominator tree, and how does it help identify memory-retention problems?

### Dominators

Object **A dominates** object **B** if **every path from a GC root to B goes through A**. In other words, if A were removed (became unreachable), B would become unreachable too.

The **immediate dominator** of B is the closest such object.

### The dominator tree

MAT turns the complicated object **graph** (with cycles and shared references) into a **tree** where each object's parent is its immediate dominator. Then:

- Each node's **retained size** = its own size + the sizes of all its descendants in the tree.
- The **top-level** entries are the objects that keep the **most memory** alive on their own.

```text
Dominator tree (sorted by retained heap)
+ com.shop.session.SessionRegistry           1.4 GB  (68%)
  + java.util.concurrent.ConcurrentHashMap   1.4 GB
    + ConcurrentHashMap$Node[]               1.4 GB
      + com.shop.session.UserSession         2.1 MB   (x 650 sessions)
        + java.util.ArrayList  (cartHistory) 2.0 MB
+ org.hibernate.internal.SessionImpl         210 MB  (10%)
```

### How it helps

- **Finds the accumulation point quickly:** instead of seeing "1.1 GB of `byte[]`", you see **one** `SessionRegistry` holding 1.4 GB.
- **Separates owners from contents:** collections and caches show up as single large nodes.
- **Shows patterns:** many similar children (650 sessions each holding 2 MB of cart history) suggest an unbounded per-user collection or sessions that never expire.
- **Groups by class loader** or package to see which component (your code, Hibernate, a library) owns memory.

### Limitation

Objects **shared** by several holders are dominated by a common ancestor (sometimes a GC root), not by any single holder, so shared structures can look "unowned". Use **Path to GC Roots** and "**Immediate Dominators**" for those cases.

## Q39. How would you trace an unexpectedly retained object back to a GC root?

### In MAT (similar in other tools)

1. Find a suspicious object (from the dominator tree, histogram, or by OQL).
2. Right-click: **Path to GC Roots > exclude weak/soft/phantom references** (those don't prevent collection, so they only add noise).
3. Read the chain **from the root down** to your object.
4. For many instances of the same class: **Merge Shortest Paths to GC Roots** on the class shows the common retention paths with counts.

### Example

```text
Path to GC roots (excluding weak references) for com.shop.report.ReportJob @ 0x7a1c...

java.lang.Thread @ 0x6f00 "scheduling-1"                       <- GC root: live thread
  .threadLocals  java.lang.ThreadLocal$ThreadLocalMap
    .table  ThreadLocal$ThreadLocalMap$Entry[16]
      [5]  ThreadLocal$ThreadLocalMap$Entry
        .value  com.shop.report.ReportContext
          .currentJob  com.shop.report.ReportJob               <- 300 MB of rows retained
```

**Interpretation:** a scheduler thread's **ThreadLocal** still holds the last `ReportContext`, which holds a finished `ReportJob` and all its rows. **Fix:** call `ThreadLocal.remove()` in a `finally` block after each job.

### Common root types and what they usually mean

| GC root at the top of the path | Usual cause |
|---|---|
| **Static field** (`class X, static CACHE`) | Unbounded static cache, registry or list |
| **Thread** (thread locals, local variables) | ThreadLocal not removed; long-running thread holding big locals |
| **System class / class loader** | Class-loader leak, JDBC driver registry, JMX |
| **JNI global** | Native library references |
| **Finalizer queue** | Objects waiting for slow finalizers |
| **Busy monitor** | Object used as a lock right now |

### Without a heap dump

**JFR's `OldObjectSample` event** (enabled with `jdk.OldObjectSample#cutoff=infinity` or the "profile" settings) records **sampled long-lived objects with their path to GC roots**, at low overhead, in production. View it in JDK Mission Control's "Memory Leak" view.

## Q40. How can Java Flight Recorder help investigate allocations, garbage collection, and memory growth?

### What JFR is

**Java Flight Recorder** is a **low-overhead** (typically around 1-2%) event recorder built into the JVM. It is safe to run **in production**, even continuously. Recordings are analysed with **JDK Mission Control (JMC)**.

```bash
# Start with the JVM
-XX:StartFlightRecording=duration=0,filename=/dumps/app.jfr,settings=profile,maxage=6h

# Or attach to a running JVM
jcmd <pid> JFR.start name=mem settings=profile duration=10m filename=/dumps/mem.jfr
jcmd <pid> JFR.dump name=mem filename=/dumps/now.jfr      # snapshot without stopping
```

### For allocations

- **Allocation profiling** (`jdk.ObjectAllocationSample`, plus TLAB events): **which classes** are allocated most and **from which stack traces**.
- Finds hot allocation sites: for example, 40% of allocation in `JsonMapper.writeValueAsString` called from a logging statement.
- **Allocation rate** over time: did it jump after a deployment?

### For garbage collection

- **Every GC event:** type (young, mixed, full), **cause**, pause duration, phases, heap before/after.
- **GC configuration** and heap summary.
- **Promotion, tenuring, humongous allocations**, evacuation failures (G1), allocation stalls (ZGC).
- **Safepoint** events and time-to-safepoint.

### For memory growth and leaks

- **Heap usage after GC** over time: rising live set means a possible leak.
- **`OldObjectSample` event:** samples objects that have lived a long time and records their **allocation stack trace** and **path to GC roots**. JMC's "**Memory Leak**" page points straight at candidates, without taking a heap dump.
- **Class loading/unloading** statistics and Metaspace usage (for Metaspace growth).
- **Native memory** via the Native Memory Tracking summary events (if NMT is enabled).

### Correlation

Because JFR also records **CPU, threads, locks, I/O and exceptions** on the same timeline, you can line up "p99 latency spike at 10:42" with "Full GC of 2.3 s caused by humongous allocation from `ReportService.export`".

### Good practices

- Keep a **continuous, rolling recording** in production (`maxage`/`maxsize`) and dump it when an incident happens.
- Use the **profile** settings for investigation windows; the **default** settings for always-on recording.
- **JFR Event Streaming** (Java 14+) can feed metrics live into monitoring.

## Q41. How would you investigate a suspected memory leak in a running application that has not yet crashed?

The advantage: **there's time** to collect evidence calmly, without a crash.

### Step 1: confirm the trend

- Look at **heap usage after GC** (live set) and **old-gen after GC** over hours/days in Grafana (`jvm.memory.used` after GC, `jvm.gc.live.data.size`), or in GC logs.
- A leak shows a **steadily rising floor**, even when traffic is stable. Rule out normal causes: cache warm-up, daily load patterns (Q12, Q44).
- Check **non-heap** too: Metaspace, direct buffers, thread count, container RSS. The leak may not be in the heap.

### Step 2: low-overhead evidence first

- **Class histograms** a few times, some time apart:

```bash
jcmd <pid> GC.class_histogram > histo-1.txt     # note: forces a full GC
# ... 1-2 hours later
jcmd <pid> GC.class_histogram > histo-2.txt
# compare: which classes' instance counts keep growing?
```

- **JFR** with `OldObjectSample` and allocation profiling: candidate leaking objects with allocation stacks and root paths (Q40).

### Step 3: heap dumps

- Take a heap dump from **one instance**, safely out of rotation (Q35). Ideally **two dumps** some hours apart.
- Analyse with MAT: **Leak Suspects**, **dominator tree**, **path to GC roots**, compare the two dumps (Q36-Q39).

### Step 4: form and test a hypothesis

- Identify **what** accumulates (for example, `UserSession` objects) and **which code** adds them without removing them.
- Correlate with **recent changes** (deployments, config changes, new features, traffic patterns such as a new client calling an endpoint).
- **Reproduce** in a test environment with a load test that runs long enough; confirm the same growth.

### Step 5: mitigate in production while fixing

- **Rolling restarts** on a schedule to buy time (temporary, document it).
- Increase heap temporarily only if it buys meaningful time and the container has room.
- Feature-flag off the suspected feature if possible.

### Step 6: fix and validate

- Fix the root cause (remove references, bound the cache, remove ThreadLocals, unregister listeners, close resources).
- Validate with a **long soak test** and production monitoring: the live set after GC should be **flat** (Q50).
- Add **alerts** on live-set growth and on old-gen-after-GC trends, so the next leak is caught early.

## Q42. Old Generation usage rises continuously over several hours. How would you investigate?

### First: is it really a problem?

Old-gen usage **naturally rises** between collections; objects are promoted, and the old gen is only cleaned during **mixed or full** collections. What matters is **old-gen usage after a collection that includes old regions** (G1 mixed GC or full GC; for ZGC, after a major cycle).

- **Rises, then drops after mixed/full GCs to the same level:** normal behaviour.
- **The level after each old collection keeps rising:** objects are **really staying alive** (leak, or growing working set).
- **No old collection has happened yet:** G1 starts concurrent marking only at the IHOP threshold; check whether marking cycles are running.

### Investigation steps

**1. GC logs / JFR:**

- Are concurrent marking cycles and **mixed GCs** happening? How much does each one reclaim?
- **Promotion rate:** a high rate of young-to-old promotion with objects dying later (premature promotion) looks like growth but gets reclaimed. Causes: young gen too small, very high allocation rate, medium-lived objects (long requests, batch processing).
- Humongous objects (G1) go **directly** into old regions; are there many?

**2. Correlate with application activity:**

- Load pattern: is traffic increasing over those hours (legitimate growth)?
- Scheduled jobs, batch imports, cache warm-up, reports.
- Session counts, queue lengths, cache sizes (Micrometer metrics).

**3. Histograms over time** (`GC.class_histogram`) to see which classes grow.

**4. Heap dump(s)** if the floor rises: dominator tree, path to GC roots (Q36-Q39).

**5. Check the configuration:**

- Heap too small for the real working set (constant mixed GCs, eventual Full GC).
- `-Xmn` or `NewRatio` fixed too small, causing premature promotion.
- IHOP too high, so marking starts too late (to-space exhausted, Full GC).

### Typical conclusions and fixes

| Finding | Fix |
|---|---|
| Floor rises; one structure keeps growing | **Leak**: fix code (Q11, Q32) |
| Floor stable; growth reclaimed by mixed GCs | Normal; maybe tune IHOP / pause target |
| High promotion of medium-lived objects | Reduce allocation, avoid holding request data long, let G1 size young gen (remove `-Xmn`) |
| Growth matches traffic or data volume | Legitimate: size heap for the live set (3-4x) or scale out |
| Many humongous objects | Avoid huge arrays/strings (stream data), or increase `G1HeapRegionSize` |

## Q43. Why might memory usage remain high after garbage collection?

### Heap reasons

**1. The objects are still reachable (live data):**

- A **legitimately large working set**: caches at their configured size, loaded reference data, many active sessions or in-flight requests.
- A **memory leak**: references that should have been dropped (Q11).

**2. The GC hasn't collected everything yet:**

- A **young GC** only cleans the young generation; old-gen garbage stays until a mixed/full/major collection.
- **Soft references** are kept until memory is tight.
- Objects with **finalizers** need an extra GC cycle (and a finalizer thread run) before their memory is freed.

### Process (OS-level) reasons: heap "used" vs "committed" vs RSS

**3. The JVM doesn't immediately return memory to the OS.** After GC, the **used** heap drops, but the **committed** heap (memory the JVM has reserved from the OS) often stays the same. Container/process memory (RSS) still looks high.

- G1 returns memory mainly after **full GCs** or, since Java 12, **periodically when idle** (`-XX:G1PeriodicGCInterval`); ZGC uncommits unused memory (`-XX:ZUncommitDelay`).
- With **`-Xms` equal to `-Xmx`**, the heap never shrinks, by design (common and fine in containers).

**4. Non-heap memory** isn't affected by heap GC:

- **Metaspace**, **code cache**, **thread stacks** (hundreds of threads x 1 MB), **direct ByteBuffers** (Netty, NIO), **memory-mapped files**, GC data structures, JNI/native libraries, glibc malloc arenas (fragmentation).

### How to tell which

- **Heap used after full GC** (GC logs / `jvm.memory.used` after GC): if high, it's live data (leak or legitimate).
- **Heap committed vs used:** if committed >> used, it's just not given back to the OS.
- **Native Memory Tracking:** `-XX:NativeMemoryTracking=summary`, then `jcmd <pid> VM.native_memory summary` shows heap, class, thread, code, GC, internal and other native usage.
- **RSS** vs the NMT total: a big gap suggests native allocations outside the JVM's tracking (native libraries, malloc fragmentation).

**Key message for interviews:** "high memory after GC" can mean **live data**, **lazy collection**, **memory not uncommitted**, or **non-heap usage**. Measure each before deciding it's a leak.

## Q44. How would you distinguish a memory leak from an application that simply needs more heap?

### The key question

**Does the live data set (heap used after a full/old collection) keep growing without limit, or does it level off at a stable size?**

### Tests

**1. Run a long test at constant load** (a soak test of several hours, or watch production during steady traffic):

- **Leak:** live set grows **steadily and without limit**, independent of load.
- **Needs more heap:** live set **rises to a plateau** and stays there; GCs are frequent or expensive simply because the heap is too tight for that plateau.

**2. Vary the load:**

- **Leak:** memory doesn't drop when load drops (objects from old requests are still held).
- **Needs more heap:** memory used scales **with load** (concurrent requests, batch size) and falls back when load falls.

**3. Give it more heap (in a test environment):**

- **Leak:** it just takes **longer** to fail; the growth slope is the same.
- **Needs more heap:** GC frequency and pauses drop, and the application **runs stably** indefinitely.

**4. Heap dump content:**

- **Leak:** an **unexpected** structure dominates and keeps growing between dumps (a static list, a map of sessions never removed, ThreadLocals).
- **Needs more heap:** dominant objects are **expected and bounded** (a product cache configured for 500,000 entries, in-flight request buffers).

**5. Compute the expected size:** for example, 2 million cached customers x ~1 KB = ~2 GB. If the dump shows 2 GB of customers, the heap is simply too small for the design.

### Summary

| Signal | Leak | Needs more heap |
|---|---|---|
| Live set over time at constant load | Keeps rising | Plateau |
| After a restart | Same growth again | Same plateau again |
| With a bigger heap | Fails later | Stable |
| Dominant objects | Unexpected, unbounded | Expected, bounded |
| Fix | Code change | Heap sizing, data reduction, or scale out |

**Lead-level note:** "needs more heap" can still be a design question: maybe the data shouldn't be in each JVM at all (move to Redis, load on demand, paginate, stream).

## Q45. How can OutOfMemoryError occur even when some Java heap space remains available?

Because `OutOfMemoryError` is not only about **free heap bytes**. The **message** tells you which limit was hit:

| Message | What ran out | Typical causes |
|---|---|---|
| **`Java heap space`** with free heap visible | A **single large allocation** couldn't fit | Allocating a huge array (for example, 1 GB `byte[]`) when no contiguous space of that size is available; G1 **humongous** allocation failing due to fragmentation |
| **`Requested array size exceeds VM limit`** | Array size limit | Array close to `Integer.MAX_VALUE` elements (for example, a `StringBuilder` or `ArrayList` growing to 2 billion) |
| **`GC overhead limit exceeded`** | Time, not space | JVM spends over 98% of time in GC and recovers under 2% of heap (Parallel GC): the heap is technically not full, but practically unusable |
| **`Metaspace`** | Class metadata (native) | Class-loader leak, too many generated classes, `MaxMetaspaceSize` too small |
| **`Compressed class space`** | Part of Metaspace for class pointers | Very many classes |
| **`unable to create native thread`** | OS threads / native memory | Too many threads, OS limits (`ulimit -u`, container PID limits), not enough native memory for stacks |
| **`Direct buffer memory`** | Off-heap direct buffers | Netty/NIO buffers not released, limit `-XX:MaxDirectMemorySize` reached |
| **`Map failed`** / mmap errors | Address space / memory maps | Too many memory-mapped files |
| **`Cannot reserve enough space for object heap`** | At startup | `-Xmx` larger than available memory |
| **Container OOMKilled** (no Java error at all) | Container memory limit | Heap + non-heap above the cgroup limit; the kernel kills the process (exit code 137) |

### Example: direct memory

```java
// Each call allocates off-heap memory; heap usage stays low
ByteBuffer buf = ByteBuffer.allocateDirect(64 * 1024 * 1024);
// If buffers are retained (or released only after GC), you eventually get:
// java.lang.OutOfMemoryError: Cannot reserve 67108864 bytes of direct buffer memory
```

### How to investigate

- **Read the exact message** and the stack trace (where did the allocation happen?).
- `-XX:+HeapDumpOnOutOfMemoryError` for heap cases; **Native Memory Tracking** (`jcmd <pid> VM.native_memory summary`) for non-heap cases.
- Thread count (`jcmd <pid> Thread.print | grep -c '^"'`), Metaspace (`jcmd <pid> VM.metaspace`), direct buffer pool metrics (`jvm.buffer.memory.used{id=direct}`).
- For containers: compare the pod's memory limit with heap + non-heap (Q49).

## Q46. Metaspace usage keeps increasing. What hypotheses would you investigate?

### Hypotheses

**1. Class-loader leak.** Old class loaders (after redeploy, plugin reload, script reload) can't be collected because something still references them (Q18). Each leaked loader keeps all its classes in Metaspace.

**2. Dynamically generated classes, created continuously:**

- **Reflection/proxy libraries** generating a **new class per call** instead of caching: CGLIB, ByteBuddy, Javassist proxies; Spring creating proxies for prototype beans or per request.
- **Scripting engines:** Groovy, JavaScript (Nashorn/GraalJS), JEXL/SpEL/OGNL expressions **compiled per evaluation** (each compile may define new classes).
- **Serialization/mapping libraries** generating accessor classes per type (usually bounded, but not if types are generated).
- **Lambdas/hidden classes** created through `LambdaMetafactory` or `MethodHandles.Lookup.defineHiddenClass` in a loop.
- **JAXB contexts** or similar created per request instead of reused.

**3. Legitimate growth:** a large application (many modules, big framework usage) simply needs more Metaspace than configured; it grows during warm-up and then **plateaus**.

**4. Fragmentation in Metaspace:** many small class loaders (each with its own chunks) waste space; improved by elastic Metaspace in Java 16+.

### Investigation

**Confirm growth continues** after warm-up, at stable load (not just startup).

```bash
jcmd <pid> VM.metaspace                       # usage, per-loader statistics
jcmd <pid> VM.classloader_stats               # number of loaders, classes per loader
jcmd <pid> VM.class_hierarchy                 # loaded classes
jstat -gc <pid> 5000                          # MU (Metaspace used) column over time
```

- **Class loading counts:** `jvm.classes.loaded` metric (or `jstat -class`). Is the **number of loaded classes** increasing steadily? Is `unloaded` near zero?
- **Log class loading** to see **which** classes appear over time:

```bash
-Xlog:class+load=info:file=classload.log
# look for repeating generated names, e.g.
#   com.app.Order$$EnhancerByCGLIB$$a1b2, $Proxy1234, Script145
```

- **Heap dump:** count `ClassLoader` instances by type; find **duplicate classes** loaded by several loaders; follow the path to GC roots of old loaders.
- **JFR:** class load/unload events and Metaspace statistics.

### Fixes

- **Cache** generated proxies, compiled scripts and expressions (compile once, reuse).
- Reuse JAXBContext / ObjectMapper and similar heavy objects.
- Fix class-loader leaks (stop threads, remove ThreadLocals, deregister drivers) or restart instead of hot redeploy.
- Set **`-XX:MaxMetaspaceSize`** so growth fails clearly instead of consuming all container memory; size it from observed plateau plus headroom.

## Q47. How can memory fragmentation affect allocation and garbage-collection behavior?

### What fragmentation is

**Fragmentation** means free memory exists, but it is split into **many small, non-contiguous gaps** between live objects. The **total** free space may be large, but there may be **no single block big enough** for a large allocation.

```text
Heap:  [live][free 2MB][live][free 1MB][live][free 3MB][live]
Total free = 6 MB, but a 4 MB array can't be allocated
```

### Effects in the Java heap

**1. Large allocations fail or trigger extra GCs.** A big array needs contiguous space; the JVM may run a GC (possibly a **Full GC with compaction**) just to make room, or throw `OutOfMemoryError` with free heap available (Q45).

**2. G1 humongous objects.** Objects of at least half a region need **contiguous free regions**. Many humongous allocations fragment the region space, causing early concurrent cycles, **evacuation failures** and **Full GCs**. Humongous regions also waste space (a 9 MB object in 8 MB regions takes 2 regions = 16 MB; the rest of the second region is unusable).

**3. Promotion failure (older collectors).** CMS didn't compact the old generation; over time, it fragmented, and promotion of young survivors failed, causing long **Full GCs**. That's one reason CMS was removed.

**4. Slower allocation.** Non-compacting collectors must use **free lists** instead of fast bump-the-pointer allocation.

### How modern collectors handle it

- **Compacting/copying collectors** (young-gen copying, G1 evacuation, ZGC/Shenandoah concurrent compaction) move live objects together, so fragmentation in the heap is mostly handled.
- G1 still suffers with **humongous** objects (they aren't moved during normal young/mixed GCs).

### Fragmentation outside the heap

- **Native memory (malloc arenas):** glibc creates many arenas for threads; fragmentation can make **RSS grow** beyond what NMT reports. Mitigations: `MALLOC_ARENA_MAX=2` (or a small number), or using jemalloc/tcmalloc.
- **Metaspace:** many small class loaders cause chunk fragmentation (improved in Java 16+).

### Detection and fixes

- GC logs: `Pause Full (G1 Compaction Pause)`, `to-space exhausted`, many `Humongous` allocations (`-Xlog:gc+humongous=debug` or JFR's humongous allocation events).
- **Fixes:** avoid huge arrays (stream data, process in chunks), increase `-XX:G1HeapRegionSize` so big objects aren't humongous, give the heap more headroom, or use ZGC.

## Q48. GC behavior changes substantially after a small application release. How would you identify what changed?

### Step 1: compare before and after with data

Use the same metrics for the old and new version (ideally both running side by side as a **canary**):

- **Allocation rate** (MB/s), **promotion rate**, GC frequency and **pause times**, **live set after GC**, humongous allocations, Full GC count and **causes**, CPU.
- **Request mix and traffic:** did traffic or the data change at the same time? Rule out coincidences.

### Step 2: check what changed besides the code

A "small release" often includes more than the diff shows:

- **Dependency upgrades** (transitive too): `mvn dependency:tree` diff. A new library version may allocate more, cache differently, or generate classes.
- **JVM/base image** change: a different JDK version, different GC defaults, **container memory or CPU limits** changed (which changes the JVM's ergonomic defaults: heap size, GC choice, GC thread count).
- **JVM flags** and environment variables (`JAVA_TOOL_OPTIONS`) in deployment manifests.
- **Configuration:** cache sizes, batch sizes, page sizes, logging level (DEBUG logging can multiply allocation), feature flags.

### Step 3: find the allocation difference

- **JFR allocation profiling** on old vs new: compare the **top allocation stack traces**. A new hot spot is usually obvious (for example, a new `objectMapper.writeValueAsString(request)` in a logging statement, `String.format` in a loop, a query now returning all columns).
- **Class histograms** or heap dumps from both versions: compare which classes grew.

### Step 4: review the diff with GC in mind

Look for:

- **New caching or collections** (unbounded, static).
- **Larger data loads:** `findAll()`, removed pagination, **EAGER** fetching, bigger DTOs.
- **Big temporary objects:** reading full files or responses into memory, large byte arrays (humongous in G1).
- **Changed object lifetimes:** data stored in sessions, ThreadLocals, or async callbacks that keep objects alive longer (causes promotion).
- Boxing, streams in hot loops, exceptions used for control flow, regex compiled per call.
- **New threads or executors** (more stacks, more roots).

### Step 5: confirm and fix

- Reproduce in a **load test** with the same traffic for both versions (a performance regression test).
- Fix the cause, or roll back if the impact is serious.
- **Prevent:** add allocation/GC metrics to **canary analysis** (automatic comparison before full rollout), and performance tests in CI for critical paths.

## Q49. How would you investigate JVM memory problems in Kubernetes, considering both JVM settings and container memory limits?

### The core idea: the container limit covers the whole process

```text
Container memory limit (e.g. 2 GiB)
+-----------------------------------------------------------+
| Java heap (-Xmx / MaxRAMPercentage)                       |
| Metaspace + compressed class space                        |
| Thread stacks (threads x -Xss)                            |
| Code cache (JIT)                                          |
| GC data structures (card tables, remembered sets...)      |
| Direct buffers (Netty, NIO), memory-mapped files          |
| Native libraries, malloc arenas, JNI                      |
+-----------------------------------------------------------+
```

If the **total** exceeds the limit, the kernel's OOM killer **kills the process**: the pod shows **`OOMKilled`, exit code 137**, with **no Java `OutOfMemoryError`** and no heap dump.

### Step 1: identify which failure it is

```bash
kubectl describe pod orders-7d9f
# Last State: Terminated, Reason: OOMKilled, Exit Code: 137
kubectl logs orders-7d9f --previous   # was there a java.lang.OutOfMemoryError before?
kubectl top pod orders-7d9f           # current memory usage
```

| Symptom | Meaning |
|---|---|
| `java.lang.OutOfMemoryError` in logs | The JVM hit one of **its own** limits (heap, Metaspace, direct memory...) |
| `OOMKilled` / exit 137 without Java errors | **Container limit** exceeded by total process memory |
| Evicted pod | Node under memory pressure (requests set too low) |

### Step 2: check JVM settings against the limit

```bash
kubectl exec orders-7d9f -- jcmd 1 VM.flags          # MaxHeapSize, GC chosen, etc.
kubectl exec orders-7d9f -- java -XX:+PrintFlagsFinal -version \
  | grep -E "MaxHeapSize|UseG1GC|UseSerialGC"
```

- Is the JVM **container-aware** (Java 10+, or 8u191+)? Old JVMs see the **host's** memory and size the heap far too big.
- **Heap sizing:** prefer **`-XX:MaxRAMPercentage=60` to `75`** (default is only **25%**, often too small) instead of a fixed `-Xmx`. A fixed `-Xmx` equal to the container limit **guarantees** OOMKilled eventually.
- **Leave headroom** for non-heap memory: often 25-40% of the limit, more with many threads, Netty, or big Metaspace.
- **GC choice:** with fewer than 2 CPUs or less than ~1.8 GB, the JVM picks **Serial GC** automatically; set the GC explicitly.
- **CPU limits** affect GC and JIT thread counts (`-XX:ActiveProcessorCount` to override).

### Step 3: measure where the memory goes

- **Native Memory Tracking:** start with `-XX:NativeMemoryTracking=summary`, then:

```bash
kubectl exec orders-7d9f -- jcmd 1 VM.native_memory summary
# Java Heap: reserved=1536MB committed=1536MB
# Class:     committed=180MB      Thread: committed=210MB (200 threads)
# Code:      committed=60MB       GC: committed=90MB      Internal/Other: ...
```

- Compare the NMT total with the container's **RSS** (`kubectl top`, or `container_memory_working_set_bytes` in Prometheus). A large gap suggests **native allocations outside the JVM** (native libraries, glibc arena fragmentation: try `MALLOC_ARENA_MAX=2`).
- Heap issues: heap dump (to a **mounted volume**, not the container's writable layer), JFR, GC logs (Q36-Q42).

### Step 4: set up for the next incident

- `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps` on a **persistent volume**, and `-XX:+ExitOnOutOfMemoryError`.
- **GC logs and JFR** written to a volume or shipped out.
- **Memory requests = limits** for predictable scheduling (Guaranteed QoS).
- Metrics: heap, non-heap, Metaspace, direct buffers, threads, container working set, OOMKilled count; alerts before the limit is reached.

### Example of a balanced configuration (2 GiB limit)

```yaml
resources:
  requests: { memory: "2Gi", cpu: "1" }
  limits:   { memory: "2Gi" }
env:
  - name: JAVA_TOOL_OPTIONS
    value: >-
      -XX:MaxRAMPercentage=65 -XX:+UseG1GC -XX:MaxMetaspaceSize=256m
      -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps -XX:+ExitOnOutOfMemoryError
```

## Q50. A service starts with modest memory usage, grows steadily, experiences frequent Full GC, and eventually crashes. Walk through your investigation, diagnosis, fix, and validation.

This is the classic **memory leak** story. A structured answer shows lead-level thinking.

### 1. Stabilise production first

- **Mitigate:** scale out, and schedule **rolling restarts** before instances reach the crash point (temporary). Roll back the latest release if the problem started with it.
- **Communicate:** incident channel, impact, next update time.
- **Make sure evidence will be captured:** `-XX:+HeapDumpOnOutOfMemoryError` with a dump path on a persistent volume, GC logging, and a continuous JFR recording.

### 2. Investigate: confirm the pattern

- Dashboards: **heap used after GC** rises steadily (the floor of the sawtooth goes up), old-gen after mixed/full GC rises, Full GC frequency increases, GC overhead rises, latency and errors rise toward the crash.
- The **crash type**: `OutOfMemoryError: Java heap space` / `GC overhead limit exceeded` in the logs (a heap leak), or `OOMKilled` (check non-heap and container limits, Q49).
- **When did it start?** Compare with deployments, config changes, traffic changes, new clients.
- Rate of growth: for example, 200 MB per hour; does it correlate with **requests to a particular endpoint**, a scheduled job, or the number of users?

### 3. Collect evidence

- **Class histograms** an hour apart to see which classes grow.
- **JFR** `OldObjectSample` for candidate objects and allocation stacks.
- **Heap dump** from an instance **in the late, grown state** (taken out of rotation first), plus the automatic dump from the OOM if available.

### 4. Diagnose with the heap dump

- **Leak Suspects** report: for example, "One instance of `com.shop.notify.NotificationService` occupies 1.9 GB (82%)".
- **Dominator tree:** `NotificationService.pendingCallbacks` (a `ConcurrentHashMap`) with 3.4 million entries.
- **Path to GC roots:** Spring singleton bean, so the map lives forever.
- **Inspect entries:** each holds a callback for an async email request; entries are added before sending but **removed only on success**; **failures and timeouts never remove them**.
- **Confirm with code and history:** a recent change added the map to track delivery status. In the previous version, failed sends simply weren't tracked.

### 5. Fix

```java
// Before
pendingCallbacks.put(requestId, callback);
emailClient.send(msg).thenAccept(r -> pendingCallbacks.remove(requestId));  // success only

// After: remove on every outcome, plus a safety limit
pendingCallbacks.put(requestId, callback);
emailClient.send(msg)
    .orTimeout(30, TimeUnit.SECONDS)
    .whenComplete((r, ex) -> pendingCallbacks.remove(requestId));  // always removed
```

- Better design: replace the map with a **bounded cache with expiry** (Caffeine `expireAfterWrite(5, MINUTES)`, `maximumSize`) so even future bugs can't grow it without limit.
- Add a **metric** for the map size.

### 6. Validate

- **Unit/integration tests** for the failure and timeout paths (the entry must be removed).
- **Soak test** in a performance environment: production-like load, **including failures** (fault injection for email failures), for several hours or longer. **Heap after GC must stay flat**; no Full GCs.
- **Canary release:** compare the new version's live-set trend with the old version's side by side.
- **Monitor after full rollout** for at least as long as it previously took to crash (and longer). Remove the scheduled restarts once confirmed.

### 7. Prevent recurrence (post-incident review)

- **Alerts** on rising heap-after-GC and on any Full GC / GC overhead threshold, so leaks are caught in hours, not at the crash.
- **Code review checklist:** every long-lived collection must have a **removal path for all outcomes** and a **bound**.
- **Regular soak tests** for critical services, and keep heap dump + JFR settings permanently in place.
- **Blameless write-up** and sharing of learnings with other teams (similar patterns may exist elsewhere).
