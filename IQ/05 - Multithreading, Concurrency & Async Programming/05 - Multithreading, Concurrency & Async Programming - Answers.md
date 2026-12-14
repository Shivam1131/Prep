# Java Interview Answers

**Category 5: Multithreading, Concurrency & Async Programming (75 Questions)**

# Questions

This set has **75 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic — threads and concurrency fundamentals

**Q1.** What is multithreading, and when is it useful?

**Q2.** What is the difference between a process and a thread?

**Q3.** How does concurrency differ from parallelism?

**Q4.** How do extending `Thread` and implementing `Runnable` differ?

**Q5.** What is the difference between `Runnable` and `Callable`?

**Q6.** Explain the Java thread lifecycle. How do `NEW`, `RUNNABLE`, `BLOCKED`, `WAITING`, and `TIMED_WAITING` differ?

**Q7.** How are threads scheduled? Does a thread being `RUNNABLE` mean it is currently executing?

**Q8.** What is the difference between a daemon thread and a user thread?

**Q9.** What is thread safety? What approaches can make shared code or data thread-safe?

**Q10.** What is a race condition? Demonstrate one with a shared counter.

**Q11.** How can immutable objects simplify concurrent programming?

**Q12.** What is synchronization, and why is it needed?

**Q13.** What is an intrinsic lock? How does Java associate it with an object?

**Q14.** How does a synchronized method differ from a synchronized block?

**Q15.** What does `volatile` guarantee, and what does it not guarantee?

**Q16.** What is `AtomicInteger`, and when would you use it?

**Q17.** How do `wait()`, `sleep()`, and `join()` differ?

**Q18.** What are the roles of `wait()`, `notify()`, and `notifyAll()`?

**Q19.** What is a deadlock? How does it differ from livelock and starvation?

**Q20.** What is a thread pool, and why use one instead of creating a thread for every task?

**Q21.** What is `ExecutorService`?

**Q22.** What is a `Future`? Does calling `Future.get()` block?

**Q23.** What additional capabilities does `CompletableFuture` provide compared with `Future`?

**Q24.** What is `ThreadLocal`, and where would you use it?

## Intermediate — synchronization, executors, and asynchronous composition

**Q25.** What is the Java Memory Model, and how does it affect visibility and ordering between threads?

**Q26.** What is a happens-before relationship? Give practical examples.

**Q27.** Why does declaring a counter `volatile` not make `count++` thread-safe?

**Q28.** What is compare-and-swap, and how do atomic operations use it?

**Q29.** When would you choose an atomic variable over synchronization?

**Q30.** What does reentrancy mean? How does `ReentrantLock` support it?

**Q31.** How does `ReentrantLock` differ from `synchronized`? When would its additional controls be useful?

**Q32.** When would you use `tryLock()` instead of waiting indefinitely for a lock?

**Q33.** What is lock fairness, and what trade-offs does it introduce?

**Q34.** How do coarse-grained and fine-grained locking differ?

**Q35.** How does `ReentrantReadWriteLock` differ from `ReentrantLock`? When might a read/write lock hurt performance?

**Q36.** What is `StampedLock`, and how does optimistic reading work?

**Q37.** What are condition variables, and how do they support coordination between threads?

**Q38.** How does `CountDownLatch` differ from `CyclicBarrier`?

**Q39.** What is a `Semaphore`, and how would you use it to limit concurrent access?

**Q40.** What is a `Phaser`, and when would you choose it?

**Q41.** Implement two threads that print odd and even numbers alternately.

**Q42.** Implement a producer–consumer workflow with correct coordination and shutdown behavior.

**Q43.** Explain the main components of `ThreadPoolExecutor`: core size, maximum size, work queue, keep-alive time, and rejection policy.

**Q44.** How do fixed, cached, and single-thread executors differ? What workload suits each?

**Q45.** What happens when an executor’s queue fills up? How would you choose a rejection policy?

**Q46.** How do `execute()` and `submit()` differ, particularly when a task throws an exception?

**Q47.** How would you shut down an executor safely while accounting for queued and running tasks?

**Q48.** What is `ForkJoinPool`, and how does work stealing operate?

**Q49.** How would you choose between fork/join tasks and a `CompletableFuture` pipeline?

**Q50.** How do `thenApply()` and `thenCompose()` differ?

**Q51.** How do `thenCombine()` and `allOf()` differ when coordinating asynchronous results?

**Q52.** How do `CompletableFuture.get()` and `join()` differ?

**Q53.** How would you handle and propagate exceptions through a `CompletableFuture` chain?

**Q54.** How would you apply timeouts to asynchronous operations?

**Q55.** How would you control which executor runs `CompletableFuture` tasks and continuations?

## Advanced — correctness, workload design, and production diagnosis

**Q56.** How would you size an executor differently for CPU-bound and I/O-bound workloads?

**Q57.** What happens when blocking operations run inside a shared `ForkJoinPool` or `CompletableFuture` executor? How would you isolate such work?

**Q58.** An API receives 100 records, but its executor has eight worker threads. How would you process every record and return only after all required work completes?

**Q59.** Five downstream API calls must complete within a two-second overall deadline. How would you coordinate them and handle partial failures?

**Q60.** What happens when a thread is interrupted but the code ignores the interruption? How should cancellation-aware code behave?

**Q61.** A thread acquires a `ReentrantLock` and throws an exception before unlocking it. What happens, and how should the code be structured?

**Q62.** Why does double-checked locking require `volatile`?

**Q63.** How can `ThreadLocal` cause memory retention or leak data between tasks in a thread pool? How would you prevent this?

**Q64.** What is false sharing, and how can it affect otherwise independent concurrent operations?

**Q65.** What does lock-free programming mean? How does it differ from merely avoiding an explicit `synchronized` block?

**Q66.** How would you implement a thread-safe in-memory cache while keeping contention low?

**Q67.** How would you choose between a bounded platform-thread pool, virtual threads, and `CompletableFuture` composition for a workload?

**Q68.** After adopting virtual threads, how would you limit access to scarce resources such as database connections or external APIs?

**Q69.** Adding a synchronized block causes a major throughput drop. How would you identify the bottleneck and reduce contention?

**Q70.** Increasing a thread pool from 50 to 500 threads makes the application slower. What possible causes would you investigate?

**Q71.** An executor’s queue keeps growing while CPU usage remains low. How would you distinguish blocked workers, downstream bottlenecks, and pool-configuration issues?

**Q72.** A submitted task never appears to run, and no error is logged. How would you investigate rejection, queuing, task dependencies, and hidden exceptions?

**Q73.** A thread dump shows hundreds of `BLOCKED` threads. What can you conclude, and what additional evidence would you need?

**Q74.** How would you detect a production deadlock and change the locking design to prevent recurrence?

**Q75.** CPU usage suddenly reaches 100%. How would you identify the responsible threads and distinguish useful computation from spinning or excessive contention?

---

# Part 1: Basic — Threads and Concurrency Fundamentals

## Q1. What is multithreading, and when is it useful?

### The idea in one line

**Multithreading** means one program runs **several threads** (independent paths of execution) at the same time, sharing the same memory.

### Everyday picture

A restaurant with one cook does every order one after the other. With four cooks working in the same kitchen, several orders are prepared at once. The cooks share the same fridge and stove (shared memory), so they must coordinate.

### When it is useful

- **Handling many users at once:** a web server handles each request on its own thread, so one slow request doesn't block the others.
- **Waiting on I/O:** while one thread waits for a database or remote API, other threads keep working.
- **Using all CPU cores:** heavy calculations (report generation, image processing) can be split across cores.
- **Keeping an application responsive:** a background thread does long work while the main/UI thread stays free.
- **Background jobs:** scheduled tasks, cache refresh, sending emails, writing audit logs.

```java
Thread worker = new Thread(() ->
    System.out.println("Running in " + Thread.currentThread().getName()));
worker.start();     // runs at the same time as main
System.out.println("Main continues");
```

### The cost

Threads bring **complexity**: race conditions, deadlocks, visibility problems, and harder debugging. They also use memory (each platform thread has its own stack, often around 1 MB). Use them when the benefit is real, and prefer high-level tools (`ExecutorService`, `CompletableFuture`, virtual threads) over raw threads.

## Q2. What is the difference between a process and a thread?

| | Process | Thread |
|---|---|---|
| What it is | A running program with its own resources | A path of execution **inside** a process |
| Memory | **Own, separate** address space | **Shares** the heap with other threads of the same process; has its own stack |
| Creation cost | Heavy (OS allocates memory and resources) | Lighter |
| Communication | Needs IPC: sockets, pipes, files, shared memory | Direct: read and write shared objects |
| Isolation | A crash usually affects only that process | An uncaught error can affect the whole process (for example, `OutOfMemoryError`) |
| Context switch | More expensive | Cheaper |

### Example

Starting your Spring Boot application with `java -jar app.jar` creates **one JVM process**. Inside it run **many threads**: request-handling threads (Tomcat), GC threads, JIT compiler threads, scheduler threads. They all share the same heap (the same Spring beans, caches), but each has its own call stack.

Running two instances of the application (two pods) gives **two processes** that share nothing; they communicate over the network or through a database.

**Lead-level point:** shared memory makes threads fast to communicate but dangerous: every shared mutable object is a possible bug. Processes give isolation but cost more to communicate.

## Q3. How does concurrency differ from parallelism?

### The idea in one line

- **Concurrency** is about **dealing with** many things at once (structuring work so tasks can make progress in overlapping time).
- **Parallelism** is about **doing** many things at **exactly the same moment** (on multiple CPU cores).

### Everyday picture

- **Concurrency:** one person cooking dinner: puts rice on, chops vegetables while it boils, checks the rice, stirs the curry. Several tasks are in progress, but only one action happens at any instant.
- **Parallelism:** two people cooking: one chops while the other stirs, literally at the same time.

### In Java

- On a **single-core** machine, threads are **concurrent but not parallel**: the CPU switches between them quickly.
- On a **multi-core** machine, threads can run **in parallel**.

| | Concurrency | Parallelism |
|---|---|---|
| Goal | Responsiveness, handling many tasks (often waiting on I/O) | Speed, finishing CPU-heavy work faster |
| Needs multiple cores? | No | Yes |
| Typical Java tools | Thread pools for request handling, `CompletableFuture`, virtual threads | Parallel streams, `ForkJoinPool`, splitting work across cores |
| Example | A server handling 1,000 requests that mostly wait on the DB | Sorting a huge array using all 8 cores |

```java
// Parallelism: use all cores for CPU work
long count = LongStream.rangeClosed(1, 50_000_000)
    .parallel()
    .filter(n -> n % 7 == 0)
    .count();
```

## Q4. How do extending Thread and implementing Runnable differ?

### Two ways to define a thread's work

```java
// 1. Extend Thread
class ReportThread extends Thread {
    @Override public void run() { System.out.println("Generating report"); }
}
new ReportThread().start();

// 2. Implement Runnable (the task), pass it to a Thread
class ReportTask implements Runnable {
    @Override public void run() { System.out.println("Generating report"); }
}
new Thread(new ReportTask()).start();

// Runnable as a lambda
new Thread(() -> System.out.println("Generating report")).start();
```

### Differences

| | Extend Thread | Implement Runnable |
|---|---|---|
| Inheritance | Uses up your only superclass | Class can still extend something else |
| Design | Mixes **the task** with **the thread mechanism** | Separates **what to do** (task) from **how it runs** (thread) |
| Reuse with executors | Awkward | Works directly with `ExecutorService`, `CompletableFuture`, virtual threads |
| Sharing one task across threads | Not natural | Same `Runnable` object can be given to several threads |
| Lambdas | Not possible | Yes (functional interface) |

### Recommendation

**Prefer `Runnable` (or `Callable`)** and submit it to an **executor**. Extending `Thread` is only reasonable when you really need to customise thread behaviour itself, which is rare.

**Common mistake:** calling `run()` instead of `start()`. `run()` just executes the method on the **current** thread; only `start()` creates a new thread.

## Q5. What is the difference between Runnable and Callable?

| | Runnable | Callable<V> |
|---|---|---|
| Method | `void run()` | `V call() throws Exception` |
| Returns a result | No | **Yes** |
| Checked exceptions | Can't throw them (must catch inside) | **Can throw** them |
| Used with | `Thread`, `execute()`, `submit()` | `submit()`, `invokeAll()`, `invokeAny()` |
| Since | Java 1.0 | Java 5 |

```java
ExecutorService pool = Executors.newFixedThreadPool(2);

Runnable logTask = () -> System.out.println("Audit log written");
pool.submit(logTask);                                   // Future<?>, result is null

Callable<Integer> countTask = () -> orderRepository.countPendingOrders();  // may throw
Future<Integer> future = pool.submit(countTask);
Integer pending = future.get();                         // e.g. 42

pool.shutdown();
```

**Exception handling:** if a `Callable` throws, the exception is stored in the `Future`, and `future.get()` throws an `ExecutionException` wrapping it.

**Rule of thumb:** need a result or checked exceptions? Use `Callable`. Fire-and-forget? Use `Runnable`.

## Q6. Explain the Java thread lifecycle. How do NEW, RUNNABLE, BLOCKED, WAITING, and TIMED_WAITING differ?

A thread's state is given by `Thread.getState()`, which returns one of six values of `Thread.State`:

| State | Meaning | How it gets there |
|---|---|---|
| **NEW** | Created, not started yet | `new Thread(...)` |
| **RUNNABLE** | Running **or ready to run** (waiting for CPU) | `start()` was called |
| **BLOCKED** | Waiting to **enter a `synchronized`** block/method because another thread holds the monitor lock | Trying to enter a locked `synchronized` section |
| **WAITING** | Waiting **indefinitely** for another thread to do something | `wait()`, `join()`, `LockSupport.park()` (also used by `ReentrantLock`, queues) |
| **TIMED_WAITING** | Waiting **with a time limit** | `sleep(ms)`, `wait(ms)`, `join(ms)`, `parkNanos` |
| **TERMINATED** | Finished (normally or with an exception) | `run()` ended |

### Lifecycle flow

```text
NEW --start()--> RUNNABLE --run() ends--> TERMINATED
                   |  ^
   waits for lock  |  |  gets lock / is notified / time passes
                   v  |
        BLOCKED / WAITING / TIMED_WAITING
```

### Example

```java
Object lock = new Object();
Thread t = new Thread(() -> {
    synchronized (lock) {
        try { lock.wait(); }
        catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
});
System.out.println(t.getState());   // NEW
t.start();
Thread.sleep(100);
System.out.println(t.getState());   // WAITING (inside lock.wait())
```

### Key differences

- **BLOCKED** is **only** about waiting for a **monitor lock** (`synchronized`).
- A thread waiting for a **`ReentrantLock`** appears as **WAITING** (it is parked), not BLOCKED.
- **WAITING** needs another thread to act (`notify`, the joined thread finishing, `unpark`); **TIMED_WAITING** also ends when time runs out.
- A finished thread **can't be restarted**: calling `start()` again throws `IllegalThreadStateException`.

## Q7. How are threads scheduled? Does a thread being RUNNABLE mean it is currently executing?

### Who schedules threads

Java platform threads are mapped **one-to-one to operating-system threads**. The **OS scheduler** decides which thread runs on which CPU core and for how long (time slices, usually milliseconds). The JVM doesn't control the exact order.

- **Thread priorities** (`setPriority(1..10)`) are only **hints**; most OSes largely ignore them. Never rely on them for correctness.
- **`Thread.yield()`** is a hint that the thread is willing to give up the CPU; also not guaranteed.
- **Virtual threads** (Java 21) are scheduled by the **JVM** onto a small pool of carrier (platform) threads.

### Does RUNNABLE mean "running"?

**No.** `RUNNABLE` means "**running or ready to run**". Java does not have a separate "running" state.

- On a 4-core machine with 100 RUNNABLE threads, only 4 are actually executing at any instant; the rest wait for a CPU.
- A thread doing **blocking socket I/O** (for example, reading from a database connection) is also shown as **RUNNABLE**, because from the JVM's point of view it is inside native code, even though it is really waiting on the network.

**Practical impact:** in a thread dump, many RUNNABLE threads doesn't automatically mean high CPU. Check the stack: `socketRead0` or `epollWait` means waiting on I/O; your own business code at the top of the stack across several dumps means real CPU work.

## Q8. What is the difference between a daemon thread and a user thread?

| | User (non-daemon) thread | Daemon thread |
|---|---|---|
| Keeps the JVM alive? | **Yes**: the JVM waits for all user threads to finish | **No**: the JVM exits when only daemon threads remain |
| When the JVM exits | — | Daemon threads are **stopped abruptly**: `finally` blocks may not run |
| Typical use | Main application work | Background helpers: GC, cache cleanup, monitoring |
| Default | Threads created by a user thread | Threads created by a daemon thread |

```java
Thread cleaner = new Thread(() -> {
    while (true) { cache.evictExpired(); sleepQuietly(60_000); }
});
cleaner.setDaemon(true);    // must be set BEFORE start()
cleaner.start();
// When main() and other user threads finish, the JVM exits; cleaner doesn't keep it alive
```

### Things to remember

- `setDaemon(true)` after `start()` throws `IllegalThreadStateException`.
- **Never** use daemon threads for work that **must complete** (writing files, committing transactions, sending messages): they can be killed mid-operation.
- Threads in `Executors` thread pools are user threads by default, which is why a forgotten `executor.shutdown()` keeps the JVM from exiting. You can supply a `ThreadFactory` that creates daemon threads.
- Virtual threads are always daemon threads.

## Q9. What is thread safety? What approaches can make shared code or data thread-safe?

### The idea in one line

Code is **thread-safe** when it behaves **correctly** when used by many threads at the same time, **without** callers needing extra coordination.

### Approaches (from simplest to most complex)

**1. Don't share (confinement):** keep data local to a method or a single thread. Local variables live on each thread's own stack, so they are always safe.

```java
String format(Order o) {
    StringBuilder sb = new StringBuilder();   // local: no sharing, no problem
    return sb.append(o.id()).append(':').append(o.amount()).toString();
}
```

**2. Make it immutable:** objects that can't change can be shared freely (records, `String`, `List.of`). See Q11.

**3. Use thread-safe library classes:** `ConcurrentHashMap`, `CopyOnWriteArrayList`, `BlockingQueue`, `AtomicInteger`, `LongAdder`.

**4. Synchronize access:** `synchronized` or `ReentrantLock` so only one thread updates the data at a time.

```java
class Account {
    private long balance;
    public synchronized void deposit(long amount) { balance += amount; }
    public synchronized long balance() { return balance; }
}
```

**5. Use `volatile`** for simple flags that one thread writes and others read.

**6. Use `ThreadLocal`** to give each thread its own copy (for example, a non-thread-safe formatter).

### Design advice

- **Prefer the top of the list:** confinement and immutability avoid locking entirely.
- Keep **shared mutable state small** and **well encapsulated**: make fields `private` so all access goes through synchronized methods.
- **Document** thread-safety guarantees on classes (for example, "this class is thread-safe" or "not thread-safe; confine to one thread").
- In Spring, singleton beans are shared by all request threads: **keep them stateless**.

## Q10. What is a race condition? Demonstrate one with a shared counter.

### The idea in one line

A **race condition** happens when the result depends on the **timing** of threads: two or more threads access shared data at the same time, at least one writes, and the operations interleave in an unlucky way.

### Demonstration

```java
class Counter {
    private int count = 0;
    void increment() { count++; }          // NOT atomic
    int get() { return count; }
}

Counter counter = new Counter();
Runnable task = () -> { for (int i = 0; i < 100_000; i++) counter.increment(); };

Thread t1 = new Thread(task);
Thread t2 = new Thread(task);
t1.start(); t2.start();
t1.join();  t2.join();

System.out.println(counter.get());   // expected 200000, often prints something like 137452
```

### Why it happens

`count++` is really **three steps**: **read** count, **add 1**, **write** it back.

| Time | Thread 1 | Thread 2 | count |
|---|---|---|---|
| 1 | reads 5 | | 5 |
| 2 | | reads 5 | 5 |
| 3 | writes 6 | | 6 |
| 4 | | writes 6 | 6 |

Two increments happened, but the value only went up by 1: **a lost update**.

### Fixes

```java
// Option 1: synchronized
synchronized void increment() { count++; }

// Option 2: atomic variable (lock-free, usually faster)
private final AtomicInteger count = new AtomicInteger();
void increment() { count.incrementAndGet(); }

// Option 3: LongAdder for very high contention counters (metrics)
private final LongAdder count = new LongAdder();
void increment() { count.increment(); }
```

### Other common race conditions

- **Check-then-act:** `if (!map.containsKey(k)) map.put(k, v);` Two threads both see "missing" and both insert. Fix: `map.putIfAbsent(k, v)` or `computeIfAbsent`.
- **Lazy initialization:** two threads both create a "singleton".
- **Database level:** two requests read a balance of 100, both withdraw 80. Fix with transactions, row locks or optimistic locking (`@Version`).

## Q11. How can immutable objects simplify concurrent programming?

### Why immutability helps

Race conditions need **shared data that changes**. If an object **can never change** after it is created, there is nothing to race on:

- **No locks needed** to read it, from any number of threads.
- **No visibility problems:** Java guarantees that `final` fields are seen correctly by other threads once the constructor finishes (as long as `this` doesn't escape during construction).
- **No defensive copies** when sharing, and safe as map keys and cache values.
- **Easier reasoning:** the object you checked is the object you use.

### How to make a class immutable

```java
public final class Money {                       // final: no mutable subclasses
    private final BigDecimal amount;             // all fields private final
    private final String currency;

    public Money(BigDecimal amount, String currency) {
        this.amount = amount;
        this.currency = currency;
    }

    public Money add(Money other) {              // "changes" return a NEW object
        return new Money(amount.add(other.amount), currency);
    }
    public BigDecimal amount() { return amount; }
}

// Or simply:
public record Price(BigDecimal amount, String currency) { }
```

- No setters; "modifying" methods return new objects (like `String`, `BigDecimal`, `LocalDate`).
- **Copy mutable inputs** (for example, `List.copyOf(items)`) and never return internal mutable objects.

### Sharing changing state with immutable snapshots

When state must change, **replace the whole immutable object** atomically instead of modifying it:

```java
private final AtomicReference<Config> config = new AtomicReference<>(Config.load());

void reload() { config.set(Config.load()); }        // writer swaps the snapshot
Config current() { return config.get(); }  // readers always see a consistent Config
```

Readers never see a half-updated configuration, and no lock is needed.

**Trade-off:** creating new objects for every change adds allocation, but modern GCs handle short-lived objects very well; the simplicity is usually worth it.

## Q12. What is synchronization, and why is it needed?

### The idea in one line

**Synchronization** coordinates threads that access shared data so that they don't corrupt it and so that they **see each other's changes**.

### Why it's needed: three problems

**1. Atomicity:** operations that look like one step (`count++`, check-then-act) are really several steps. Without synchronization, threads interleave and lose updates (Q10).

**2. Visibility:** a thread may keep values in CPU caches or registers. Without synchronization, another thread may **never see** an update.

```java
private boolean running = true;    // without volatile/synchronization...

void stop() { running = false; }   // called by thread A
void work() { while (running) { /* ... */ } }   // thread B may loop forever
```

**3. Ordering:** the compiler and CPU may **reorder** instructions for speed. Without synchronization, another thread may see writes in an unexpected order (for example, seeing an object reference before its fields are set).

### What `synchronized` provides

- **Mutual exclusion:** only one thread at a time runs the code guarded by the same lock.
- **Visibility and ordering:** everything a thread did before **releasing** a lock is visible to the next thread that **acquires** the same lock (a happens-before relationship, Q26).

```java
class Inventory {
    private int stock = 10;

    public synchronized boolean reserve(int qty) {   // check and update as one step
        if (stock >= qty) { stock -= qty; return true; }
        return false;
    }
}
```

### Tools for synchronization in Java

`synchronized`, `volatile`, atomic classes, `ReentrantLock` / `ReadWriteLock` / `StampedLock`, concurrent collections, and coordinators like `CountDownLatch` and `Semaphore`.

**Cost:** synchronization limits parallelism (threads wait for each other). Keep synchronized sections **small**, and avoid slow work (I/O, remote calls) while holding a lock.

## Q13. What is an intrinsic lock? How does Java associate it with an object?

### The idea in one line

Every Java object has a built-in lock called its **intrinsic lock** (or **monitor**). The `synchronized` keyword acquires and releases it.

### How Java ties it to an object

- The lock information lives in the **object header** (the "mark word" that every object has). When there's no contention it is very cheap; under contention, the JVM inflates it into a full monitor structure that keeps a queue of waiting threads.
- Which object's lock is used depends on how you write `synchronized`:

| Code | Lock used |
|---|---|
| `synchronized` instance method | `this` (the current object) |
| `static synchronized` method | The **`Class` object** (for example, `Account.class`) |
| `synchronized (obj) { ... }` | `obj` |

```java
class Account {
    private final Object lock = new Object();
    private long balance;

    public synchronized void deposit(long amt) { balance += amt; }    // locks this
    public static synchronized void audit() { }                       // locks Account.class

    public void withdraw(long amt) {
        synchronized (lock) { balance -= amt; }                       // locks 'lock'
    }
}
```

### Important properties

- **Mutual exclusion per object:** two threads can run `deposit()` on **different** `Account` objects at the same time; they only block each other on the **same** object.
- **Reentrant:** a thread holding the lock can enter other `synchronized` code on the same object again (Q30).
- **Released automatically** when the block exits, even with an exception.
- The same monitor supports **`wait()`, `notify()`, `notifyAll()`** (Q18).
- Waiting threads show as **BLOCKED** in thread dumps, with "waiting to lock <0x...>" pointing at the object.

**Good practice:** lock on a **private final** object rather than `this`, so outside code can't accidentally (or deliberately) use the same lock and cause contention or deadlock. Never lock on `String` literals or boxed `Integer` values: they may be shared across the whole JVM.

## Q14. How does a synchronized method differ from a synchronized block?

```java
// Synchronized method: whole method holds the lock on 'this'
public synchronized void placeOrder(Order o) {
    validate(o);             // no shared state, but still locked
    stock -= o.qty();        // shared state
    emailService.send(o);    // slow I/O, still locked!
}

// Synchronized block: lock only the critical section, on a chosen object
private final Object stockLock = new Object();

public void placeOrder(Order o) {
    validate(o);
    synchronized (stockLock) {
        stock -= o.qty();    // only this part is locked
    }
    emailService.send(o);
}
```

| | Synchronized method | Synchronized block |
|---|---|---|
| Scope | Whole method | Only the statements inside the block |
| Lock object | `this` (or the `Class` for static methods) | **Any object you choose** |
| Contention | Higher (longer hold time) | Lower (lock held only as long as needed) |
| Multiple locks | One per object | Can use different locks for independent data |
| Readability | Very clear | Slightly more code |
| Visibility | Part of the method signature | Hidden inside the implementation |

### When to use each

- **Synchronized method:** small methods where the whole body is the critical section (simple getters/setters of shared state).
- **Synchronized block:** when only part of the method touches shared state, when you want a **private lock object**, or when **independent data** should have **separate locks** (for example, `stockLock` and `statsLock`).

**Lead-level point:** never hold a lock while doing I/O, remote calls or other slow operations. That's the most common cause of throughput collapse with `synchronized`.

## Q15. What does volatile guarantee, and what does it not guarantee?

### What volatile guarantees

**1. Visibility:** a write to a `volatile` variable is **immediately visible** to all threads that read it afterwards. Reads always go to main memory, not a stale cached value.

**2. Ordering (happens-before):** everything a thread wrote **before** writing a volatile variable is visible to another thread **after** it reads that volatile variable. The compiler and CPU can't reorder across it.

**3. Atomic reads and writes of `long` and `double`** (non-volatile 64-bit values may be written in two halves on some platforms).

```java
class Worker implements Runnable {
    private volatile boolean running = true;

    public void stop() { running = false; }          // thread A

    @Override public void run() {
        while (running) { processNextBatch(); }      // thread B sees the change promptly
    }
}
```

### What volatile does NOT guarantee

**1. Atomicity of compound operations:** `count++`, `x = x + 5`, and check-then-act are still **race conditions** (Q27).

```java
private volatile int count;
void increment() { count++; }    // still loses updates: use AtomicInteger
```

**2. Mutual exclusion:** it doesn't stop two threads from running the same code at once.

**3. Safety of the object's contents:** a `volatile List<String> list` makes the **reference** visible; calls like `list.add()` on a non-thread-safe list are still unsafe.

### Good uses

- **Status flags** (`running`, `shutdownRequested`) written by one thread and read by others.
- **Publishing an immutable object** (for example, a config snapshot): `volatile Config config;` and readers see a fully built object.
- **Double-checked locking** (Q62).

**Rule:** `volatile` is enough when **one thread writes** (or writes don't depend on the current value) and others read. Otherwise use atomics or locks.

## Q16. What is AtomicInteger, and when would you use it?

### The idea in one line

`AtomicInteger` (in `java.util.concurrent.atomic`) is an `int` wrapper whose operations, like increment and compare-and-set, are **atomic and thread-safe without locks**. It uses the CPU's **compare-and-swap (CAS)** instruction (Q28).

### Common methods

```java
AtomicInteger counter = new AtomicInteger(0);

counter.incrementAndGet();                // ++counter, returns 1
counter.getAndIncrement();                // counter++, returns 1 (now 2)
counter.addAndGet(5);                     // 7
counter.compareAndSet(7, 100);            // true: was 7, now 100
counter.updateAndGet(x -> x * 2);         // 200
counter.accumulateAndGet(10, Math::max);  // 200
counter.get();                            // read
```

### When to use it

- **Counters** shared between threads: request counts, sequence numbers, retry counts.
- **Simple state machines:** `compareAndSet(IDLE, RUNNING)` lets exactly one thread start a job.
- **Generating IDs** within one JVM.

```java
class RequestStats {
    private final AtomicInteger active = new AtomicInteger();

    void onStart() { active.incrementAndGet(); }
    void onEnd()   { active.decrementAndGet(); }
    int active()   { return active.get(); }
}

// Only one thread wins the right to run initialization
private final AtomicBoolean started = new AtomicBoolean(false);
void startOnce() {
    if (started.compareAndSet(false, true)) { initialize(); }
}
```

### Related classes

- `AtomicLong`, `AtomicBoolean`, `AtomicReference<V>` (swap whole immutable objects), `AtomicIntegerArray`.
- **`LongAdder`**: better than `AtomicLong` for counters updated by **many threads very often** (it spreads updates over several cells and sums them on read).

### When NOT to use it

When **several variables must change together** (for example, debit one account and credit another), separate atomics can't keep them consistent. Use a lock, or put the values in one immutable object inside an `AtomicReference`.

## Q17. How do wait(), sleep(), and join() differ?

| | `wait()` | `sleep(ms)` | `join()` |
|---|---|---|---|
| Defined in | `Object` | `Thread` (static) | `Thread` |
| Purpose | Wait until **another thread signals** a condition | **Pause** the current thread for a time | Wait until **another thread finishes** |
| Must hold a lock? | **Yes**: must be called inside `synchronized` on that object, else `IllegalMonitorStateException` | No | No |
| Releases the lock? | **Yes**, releases the monitor while waiting | **No**, keeps any locks it holds | Releases nothing you hold (it internally waits on the thread object) |
| Wakes up when | `notify()` / `notifyAll()`, timeout, interrupt (or a spurious wakeup) | Time passes or interrupt | Target thread terminates, timeout, or interrupt |
| Thread state | WAITING / TIMED_WAITING | TIMED_WAITING | WAITING / TIMED_WAITING |

```java
// sleep: pause for a retry back-off
Thread.sleep(500);

// join: main waits for workers to finish
Thread loader = new Thread(this::loadData);
loader.start();
loader.join();                     // main continues only after loader finishes

// wait: wait for a condition signalled by another thread
synchronized (queue) {
    while (queue.isEmpty()) {
        queue.wait();              // releases the lock on queue while waiting
    }
    process(queue.poll());
}
```

**Key points:**

- All three throw **`InterruptedException`** when the thread is interrupted.
- `sleep()` while holding a lock is a classic performance bug: other threads are blocked for the whole sleep.
- In modern code, prefer higher-level tools: `CountDownLatch`, `BlockingQueue`, `CompletableFuture`, `ExecutorService.invokeAll()` instead of raw `wait()` and `join()`.

## Q18. What are the roles of wait(), notify(), and notifyAll()?

### The idea in one line

They let threads **wait for a condition** and **signal** each other using an object's monitor. They are the low-level building blocks of thread coordination.

- **`wait()`**: release the lock and sleep until notified.
- **`notify()`**: wake **one** waiting thread (which one is not specified).
- **`notifyAll()`**: wake **all** waiting threads; each re-checks its condition.

All three must be called while **holding the lock** of that object (inside `synchronized`).

### Example: a simple bounded buffer

```java
class BoundedBuffer<T> {
    private final Queue<T> items = new LinkedList<>();
    private final int capacity;

    BoundedBuffer(int capacity) { this.capacity = capacity; }

    public synchronized void put(T item) throws InterruptedException {
        while (items.size() == capacity) {     // ALWAYS a while loop, not if
            wait();
        }
        items.add(item);
        notifyAll();                           // wake consumers
    }

    public synchronized T take() throws InterruptedException {
        while (items.isEmpty()) {
            wait();
        }
        T item = items.poll();
        notifyAll();                           // wake producers
        return item;
    }
}
```

### Rules that prevent bugs

1. **Always call `wait()` in a `while` loop** that checks the condition. **Spurious wakeups** can happen (a thread wakes with no notify), and another thread may have **taken the item first** between the notify and this thread re-acquiring the lock.
2. **Prefer `notifyAll()`** when different threads wait for **different conditions** (producers wait for "not full", consumers for "not empty"). `notify()` might wake the wrong kind of thread, and the right one sleeps forever.
3. Change the shared state **before** notifying, inside the same synchronized block.

### Modern alternative

Use **`BlockingQueue`** (`ArrayBlockingQueue`, `LinkedBlockingQueue`) for producer-consumer, or **`Lock` + `Condition`** (Q37) when you need separate wait sets. Raw `wait`/`notify` is mostly an interview and legacy-code topic.

## Q19. What is a deadlock? How does it differ from livelock and starvation?

### Deadlock

Two or more threads wait **forever** for each other's locks. Nobody can proceed.

```java
// Thread 1: transfer(a, b)  locks a, then wants b
// Thread 2: transfer(b, a)  locks b, then wants a
void transfer(Account from, Account to, long amt) {
    synchronized (from) {
        synchronized (to) {          // each thread holds one lock and waits for the other
            from.debit(amt);
            to.credit(amt);
        }
    }
}
```

**Four conditions** must all hold for a deadlock: mutual exclusion, hold-and-wait, no preemption, and **circular wait**. Break any one to prevent it. The usual fix is a **consistent lock order**:

```java
void transfer(Account from, Account to, long amt) {
    Account first  = from.id() < to.id() ? from : to;     // always lock lower id first
    Account second = from.id() < to.id() ? to : from;
    synchronized (first) {
        synchronized (second) { from.debit(amt); to.credit(amt); }
    }
}
```

Other fixes: `tryLock` with a timeout (Q32), fewer nested locks, or a single lock.

### Livelock

Threads are **not blocked**; they keep **actively responding to each other** but make **no progress**.

**Picture:** two people in a corridor both step aside the same way, then both step back, forever.

**Code example:** two threads using `tryLock`, both fail, both release and retry at exactly the same moment, again and again. **Fix:** add **random back-off** before retrying.

### Starvation

A thread **never gets** the resource it needs because others keep getting it first, for example:

- An unfair lock keeps being grabbed by other threads.
- Low-priority tasks in a priority queue never run because high-priority tasks keep arriving.
- One long-running task holds a lock for a long time.

**Fix:** fair locks or queues, time limits, and keeping lock hold times short.

| | Deadlock | Livelock | Starvation |
|---|---|---|---|
| Threads blocked? | Yes, permanently | No, busy | Some wait a long time |
| CPU use | Low | High | Normal |
| Any progress? | None for those threads | None | Others progress; victim doesn't |
| Typical fix | Lock ordering, timeouts | Random back-off | Fairness, shorter lock holding |

## Q20. What is a thread pool, and why use one instead of creating a thread for every task?

### The idea in one line

A **thread pool** keeps a set of **reusable worker threads** and a **queue of tasks**. Tasks are submitted to the queue, and free workers pick them up.

### Problems with one thread per task

```java
// Bad: a new thread for every request
for (Request r : requests) {
    new Thread(() -> handle(r)).start();
}
```

- **Creation cost:** creating and destroying OS threads is slow (system calls, stack allocation).
- **No limit:** 10,000 requests create 10,000 threads, each with about 1 MB of stack, leading to `OutOfMemoryError: unable to create native thread` or heavy context switching.
- **No control:** no queueing, no back-pressure, no central shutdown, no metrics.

### Benefits of a pool

- **Reuse:** threads are created once and reused for many tasks.
- **Bounded resource use:** at most N threads; extra work waits in the queue.
- **Back-pressure:** a bounded queue plus a rejection policy protects the system when overloaded.
- **Management:** graceful shutdown, monitoring (active threads, queue size), named threads for easier debugging.

```java
ExecutorService pool = Executors.newFixedThreadPool(10);
for (Request r : requests) {
    pool.submit(() -> handle(r));       // only 10 run at a time; the rest queue
}
pool.shutdown();
```

### Real-world examples

Tomcat's request thread pool (200 threads by default), HikariCP's connection pool (the same idea for DB connections), Spring's `@Async` executor, Kafka consumer threads.

**Note on virtual threads (Java 21):** virtual threads are cheap, so you **don't pool them**; you create one per task. Pools are still the right tool for **CPU-bound work** and for platform threads.

## Q21. What is ExecutorService?

### The idea in one line

`ExecutorService` (`java.util.concurrent`) is the standard Java interface for **running tasks asynchronously on managed threads**. It separates **submitting tasks** from **how and where they run**.

### Main methods

| Method | Purpose |
|---|---|
| `execute(Runnable)` | Run a task, no result (inherited from `Executor`) |
| `submit(Runnable / Callable)` | Run a task, returns a **`Future`** |
| `invokeAll(tasks)` | Run all tasks, wait for **all** to finish, return their Futures |
| `invokeAny(tasks)` | Return the result of the **first** successful task, cancel the rest |
| `shutdown()` | Stop accepting new tasks; finish queued and running ones |
| `shutdownNow()` | Try to stop: interrupt running tasks, return the queued tasks that never ran |
| `awaitTermination(time)` | Wait for shutdown to complete |
| `close()` (Java 19+) | `shutdown()` and wait; works with try-with-resources |

### Creating one

```java
ExecutorService fixed   = Executors.newFixedThreadPool(8);
ExecutorService single  = Executors.newSingleThreadExecutor();
ExecutorService cached  = Executors.newCachedThreadPool();
ScheduledExecutorService sched = Executors.newScheduledThreadPool(2);
ExecutorService virtual = Executors.newVirtualThreadPerTaskExecutor();   // Java 21
```

For production, prefer a **`ThreadPoolExecutor`** with explicit settings (bounded queue, named threads, rejection policy, Q43).

### Example: fetch prices in parallel

```java
try (ExecutorService pool = Executors.newFixedThreadPool(4)) {
    List<Callable<BigDecimal>> calls = List.of(
        () -> priceService.get("AAPL"),
        () -> priceService.get("MSFT"),
        () -> priceService.get("GOOG"));

    for (Future<BigDecimal> f : pool.invokeAll(calls)) {
        System.out.println(f.get());
    }
}   // close() shuts down and waits
```

**Always shut executors down**, otherwise their non-daemon threads keep the JVM running and leak resources (Q47). In Spring, define executors as beans so Spring manages their lifecycle.

## Q22. What is a Future? Does calling Future.get() block?

### The idea in one line

A **`Future<V>`** is a placeholder for a result that will be available **later**, returned when you submit a task to an executor.

### Methods

| Method | Meaning |
|---|---|
| `get()` | Wait for the result (**blocks**) |
| `get(timeout, unit)` | Wait at most this long, else `TimeoutException` |
| `isDone()` | Finished (normally, with exception, or cancelled)? Doesn't block |
| `cancel(mayInterrupt)` | Try to cancel the task |
| `isCancelled()` | Was it cancelled? |
| `resultNow()`, `exceptionNow()`, `state()` | Java 19+: non-blocking access once done |

### Yes, get() blocks

```java
ExecutorService pool = Executors.newFixedThreadPool(2);
Future<Report> future = pool.submit(() -> reportService.generate());   // takes 3 seconds

doOtherWork();                         // runs while the report is being built

Report report = future.get();          // blocks here until the report is ready
Report r2 = future.get(5, TimeUnit.SECONDS);   // better: never wait forever
```

`get()` can throw:

- **`ExecutionException`**: the task threw; the real cause is in `getCause()`.
- **`InterruptedException`**: the waiting thread was interrupted.
- **`TimeoutException`**: the timed version ran out of time.
- **`CancellationException`**: the task was cancelled.

### Limitations of Future

- You can only **block** to get the result; there's no callback ("when done, do X").
- You can't **chain** steps or **combine** several futures easily.
- You can't **complete** it manually.
- Exception handling is clumsy.

These limits led to **`CompletableFuture`** (Q23).

## Q23. What additional capabilities does CompletableFuture provide compared with Future?

`CompletableFuture<T>` (Java 8) implements both `Future` and **`CompletionStage`**. It adds **non-blocking composition**.

| Capability | Future | CompletableFuture |
|---|---|---|
| Get result | Only blocking `get()` | Blocking `get()`/`join()` **or callbacks** |
| Callbacks when done | No | `thenApply`, `thenAccept`, `thenRun` |
| Chain dependent async steps | No | `thenCompose` |
| Combine independent results | No | `thenCombine`, `allOf`, `anyOf` |
| Exception handling in the pipeline | No | `exceptionally`, `handle`, `whenComplete` |
| Complete manually | No | `complete(value)`, `completeExceptionally(ex)` |
| Timeouts without blocking | No | `orTimeout`, `completeOnTimeout` (Java 9) |
| Choose executor per step | No | `...Async(fn, executor)` versions |

### Example: build an order summary

```java
ExecutorService io = Executors.newFixedThreadPool(10);

CompletableFuture<Customer> customerF =
    CompletableFuture.supplyAsync(() -> customerApi.get(customerId), io);
CompletableFuture<List<Order>> ordersF =
    CompletableFuture.supplyAsync(() -> orderApi.forCustomer(customerId), io);

CompletableFuture<Summary> summaryF = customerF
    .thenCombine(ordersF, Summary::new)                      // both in parallel
    .orTimeout(2, TimeUnit.SECONDS)                          // overall time limit
    .exceptionally(ex -> Summary.empty(customerId));         // fallback

Summary summary = summaryF.join();
```

The customer and order calls run **in parallel**, results are **combined** without blocking threads in between, and failures and timeouts are handled **inside the pipeline**.

### Manual completion

```java
CompletableFuture<String> reply = new CompletableFuture<>();
messageListener.onReply(msg -> reply.complete(msg.body()));   // completed by a callback
```

**Note:** without an explicit executor, `...Async` methods use the shared **`ForkJoinPool.commonPool()`**. Pass your own executor for blocking I/O (Q55, Q57).

## Q24. What is ThreadLocal, and where would you use it?

### The idea in one line

`ThreadLocal<T>` gives **each thread its own separate copy** of a variable. One thread's value is invisible to other threads, so there is no sharing and no locking.

```java
private static final ThreadLocal<SimpleDateFormat> FORMAT =
    ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd"));

String format(Date d) {
    return FORMAT.get().format(d);      // each thread uses its own formatter
}
```

### Common uses

- **Per-request context** in web applications: user ID, tenant ID, correlation/trace ID. Frameworks use it a lot:
  - Spring Security's `SecurityContextHolder`
  - Spring's transaction management (the current connection/transaction)
  - SLF4J/Logback **MDC** (adds the trace ID to every log line)
- **Non-thread-safe objects that are expensive to create**: `SimpleDateFormat` (old code; prefer the thread-safe `DateTimeFormatter`), `MessageDigest`, random number generators.

```java
public final class RequestContext {
    private static final ThreadLocal<String> TENANT = new ThreadLocal<>();

    public static void setTenant(String t) { TENANT.set(t); }
    public static String tenant() { return TENANT.get(); }
    public static void clear() { TENANT.remove(); }
}

// In a servlet filter
try {
    RequestContext.setTenant(request.getHeader("X-Tenant-Id"));
    chain.doFilter(request, response);
} finally {
    RequestContext.clear();              // essential with thread pools
}
```

### Dangers

- **Thread pools reuse threads:** if you don't call `remove()`, the next request on that thread sees the **previous user's data** (a security bug) and the object stays in memory (a leak). Always clear in `finally` (Q63).
- **Doesn't cross threads:** work handed to `CompletableFuture`, `@Async` or another executor **doesn't see** the caller's ThreadLocal. You must pass the context explicitly or use a decorator (for example, Spring's `TaskDecorator`).
- **Virtual threads:** with millions of threads, ThreadLocal caches multiply memory use. Java 21+ **Scoped Values** (preview at first) are a safer alternative for passing immutable context.

# Part 2: Intermediate — Synchronization, Executors, and Asynchronous Composition

## Q25. What is the Java Memory Model, and how does it affect visibility and ordering between threads?

### The idea in one line

The **Java Memory Model (JMM)** is the set of rules (JLS chapter 17) that defines **when a write by one thread is guaranteed to be seen by another thread**, and which instruction reorderings are allowed.

### Why it's needed

For speed, modern hardware and compilers:

- Keep values in **CPU caches and registers**, so one core may not see another core's latest write.
- **Reorder instructions** when that doesn't change the result **for a single thread**.

That's fine for one thread, but between threads it produces surprises.

### Example: visibility and reordering problems

```java
class Config {
    int port;                  // plain fields
    boolean ready;

    void writer() {            // thread A
        port = 8080;
        ready = true;          // may be reordered before port = 8080
    }

    void reader() {            // thread B
        if (ready) {
            System.out.println(port);   // may print 0!
        }
        // or B may never see ready == true at all
    }
}
```

Without synchronization, thread B may: never see `ready = true` (**visibility**), or see `ready = true` but `port = 0` (**ordering**).

### What the JMM promises

The JMM gives guarantees only through **happens-before** relationships (Q26), created by `synchronized`, `volatile`, `final` fields, thread `start`/`join`, and `java.util.concurrent` classes.

```java
volatile boolean ready;      // fixes both problems above:
// the write to port happens-before the volatile write to ready,
// which happens-before the read of ready that sees true, so port is 8080
```

### Key takeaways

- If shared mutable data is accessed by several threads without happens-before, you have a **data race** and results are unpredictable.
- Correctly synchronized programs behave as if instructions run in a simple sequential order ("sequential consistency for data-race-free programs").
- You rarely reason about the JMM directly: **use the concurrency tools correctly**, and they provide the guarantees.

## Q26. What is a happens-before relationship? Give practical examples.

### The idea in one line

If action **A happens-before** action **B**, then everything A (and the steps before it in its thread) did is **visible** to B, and appears in that order. It is the JMM's rule for "B is guaranteed to see A's results".

### The main happens-before rules

| Rule | Meaning |
|---|---|
| **Program order** | Within one thread, each action happens-before the next one |
| **Monitor lock** | **Unlocking** a monitor happens-before every later **lock** of the same monitor |
| **Volatile** | A **write** to a volatile variable happens-before every later **read** of it |
| **Thread start** | `t.start()` happens-before any action in thread `t` |
| **Thread join** | All actions in `t` happen-before `t.join()` returns in another thread |
| **Final fields** | Values set in the constructor are visible once the object is properly published |
| **Transitivity** | If A hb B and B hb C, then A hb C |
| **Concurrency utilities** | E.g. putting into a `BlockingQueue` / `ConcurrentHashMap` hb taking/reading it; `Future` completion hb `get()` returns; `countDown()` hb `await()` returns |

### Practical examples

**1. Locks:**

```java
synchronized (lock) { balance = 500; }     // thread A, then unlock
synchronized (lock) { print(balance); }    // thread B locks later: sees 500
```

**2. Thread start and join:**

```java
int[] result = new int[1];
config = loadConfig();                       // before start(): visible to t
Thread t = new Thread(() -> result[0] = compute(config));
t.start();
t.join();
System.out.println(result[0]);               // safe: join gives happens-before
```

**3. Executor and Future:**

```java
Future<Order> f = pool.submit(() -> buildOrder());   // submit hb task runs
Order o = f.get();                                    // task finished hb get() returns
```

**4. Safe publication via a concurrent collection:**

```java
queue.put(new Order(42, "NEW"));     // producer
Order o = queue.take();              // consumer sees fully built Order
```

**Important:** "happens-before" is about **visibility and ordering**, not about wall-clock time. Two actions without a happens-before relationship are **unordered** in the JMM's view, even if one "obviously" happened first.

## Q27. Why does declaring a counter volatile not make count++ thread-safe?

Because `volatile` guarantees **visibility**, not **atomicity**. `count++` is three separate steps:

1. **Read** `count` (volatile read: gets the latest value)
2. **Add** 1 (in the thread's own register)
3. **Write** the result (volatile write: visible to all)

Another thread can run its own read **between** steps 1 and 3:

```java
private volatile int count = 0;

void increment() { count++; }   // two threads both read 10, both write 11: one update lost
```

```java
// Demonstration: usually prints less than 200000
ExecutorService pool = Executors.newFixedThreadPool(2);
for (int t = 0; t < 2; t++) {
    pool.submit(() -> { for (int i = 0; i < 100_000; i++) increment(); });
}
pool.shutdown();
pool.awaitTermination(10, TimeUnit.SECONDS);
System.out.println(count);
```

### Fixes

```java
private final AtomicInteger count = new AtomicInteger();
void increment() { count.incrementAndGet(); }          // atomic read-modify-write (CAS)

private int count2;
synchronized void increment2() { count2++; }           // mutual exclusion

private final LongAdder hits = new LongAdder();  // best for heavily contended counters
void hit() { hits.increment(); }
```

**Rule:** `volatile` is enough when the new value **doesn't depend on the old value** (like setting a flag). For read-modify-write, use **atomics or locks**.

## Q28. What is compare-and-swap, and how do atomic operations use it?

### The idea in one line

**Compare-and-swap (CAS)** is a single **CPU instruction** that says: "if the value at this memory location is still **X**, change it to **Y**; otherwise, do nothing and tell me it failed". It happens **atomically**, without locks.

### How atomic classes use it

`AtomicInteger.incrementAndGet()` works roughly like this:

```java
public int incrementAndGet() {
    while (true) {
        int current = get();             // 1. read current value
        int next = current + 1;          // 2. compute new value
        if (compareAndSet(current, next)) {
            return next;                 // 3. success: nobody changed it in between
        }
        // 4. another thread changed it first: retry with the fresh value
    }
}
```

No thread ever **blocks**; a thread that loses the race simply **retries**. (The JDK implements this with native instructions such as `LOCK CMPXCHG` on x86, or a single atomic add instruction where available.)

### Example: lock-free maximum tracking

```java
AtomicLong maxLatency = new AtomicLong();

void record(long latencyMs) {
    maxLatency.accumulateAndGet(latencyMs, Math::max);     // CAS loop inside
}
```

### Pros and cons

| Pros | Cons |
|---|---|
| No blocking, no deadlocks | Under **heavy contention**, many retries waste CPU |
| Very fast with low/moderate contention | Works only on **one variable** at a time |
| No context switches | **ABA problem**: value changes A to B and back to A; CAS can't tell it changed |

**Solutions:** `LongAdder` for hot counters (less contention); `AtomicStampedReference` (value plus version number) for the ABA problem; locks when several variables must change together.

CAS is the foundation of most `java.util.concurrent` classes: `ConcurrentHashMap`, `ConcurrentLinkedQueue`, `AbstractQueuedSynchronizer` (used by `ReentrantLock`, `Semaphore`, `CountDownLatch`).

## Q29. When would you choose an atomic variable over synchronization?

### Choose an atomic variable when

- The shared state is a **single variable** (counter, flag, reference, sequence number).
- The update is a **simple operation** on that variable (increment, set, compare-and-set, `updateAndGet`).
- You want **no blocking** and good performance with low-to-moderate contention.

```java
private final AtomicLong orderSeq = new AtomicLong(1000);
long nextOrderId() { return orderSeq.incrementAndGet(); }

private final AtomicReference<Config> config = new AtomicReference<>(Config.load());
void refresh() { config.set(Config.load()); }     // swap an immutable snapshot
```

### Choose synchronization (or a lock) when

- **Several variables must change together** consistently (an invariant across fields).
- The operation involves **check-then-act across multiple fields or collections**.
- You need to **wait for a condition** (`wait`/`notify`, `Condition`).
- The update logic is **long or has side effects**: a CAS retry loop might run it many times.

```java
class Transfer {
    private long balanceA, balanceB;      // the total must stay constant

    synchronized void move(long amt) {    // both fields change together
        balanceA -= amt;
        balanceB += amt;
    }
}
```

With two separate `AtomicLong`s, another thread could see the moment when money has left A but not arrived in B.

### Quick guide

| Situation | Best choice |
|---|---|
| Counter with low/moderate contention | `AtomicInteger` / `AtomicLong` |
| Counter updated by many threads constantly (metrics) | `LongAdder` |
| Flag | `volatile boolean` or `AtomicBoolean` (if you need compare-and-set) |
| Replace an immutable object | `AtomicReference` |
| Several related fields, invariants | `synchronized` / `ReentrantLock` |
| Wait until a condition is true | Lock + `Condition`, or a `BlockingQueue` |

## Q30. What does reentrancy mean? How does ReentrantLock support it?

### The idea in one line

A lock is **reentrant** if the **thread that already holds it** can **acquire it again** without blocking itself.

### Why it matters

```java
class Inventory {
    public synchronized void reserve(String sku) {
        check(sku);  // calls another synchronized method on the same object
        // ...
    }
    public synchronized void check(String sku) { /* ... */ }
}
```

`reserve()` already holds the lock on `this`. When it calls `check()`, it needs the same lock again. If locks weren't reentrant, the thread would **deadlock with itself**. Both `synchronized` and `ReentrantLock` are reentrant.

### How ReentrantLock does it

It records the **owner thread** and a **hold count**:

- `lock()` by the owner: the count goes up (1 to 2).
- `unlock()`: the count goes down; the lock is **released only when the count reaches 0**.
- So **every `lock()` needs a matching `unlock()`**.

```java
private final ReentrantLock lock = new ReentrantLock();

void outer() {
    lock.lock();
    try {
        inner();                                     // re-acquires: hold count 2
    } finally {
        lock.unlock();                               // count 0: released
    }
}

void inner() {
    lock.lock();
    try {
        System.out.println(lock.getHoldCount());     // 2
    } finally {
        lock.unlock();                               // count back to 1
    }
}
```

Useful diagnostic methods: `isHeldByCurrentThread()`, `getHoldCount()`, `getQueueLength()`, `isLocked()`.

## Q31. How does ReentrantLock differ from synchronized? When would its additional controls be useful?

| Feature | synchronized | ReentrantLock |
|---|---|---|
| Reentrant | Yes | Yes |
| Release | **Automatic** when the block exits | **Manual** `unlock()` in `finally` |
| Try without waiting | No | `tryLock()` |
| Wait with timeout | No | `tryLock(timeout, unit)` |
| Interruptible waiting | No (a BLOCKED thread ignores interrupts) | `lockInterruptibly()` |
| Fairness option | No | `new ReentrantLock(true)` |
| Multiple wait conditions | One wait set per object | Many `Condition` objects (`newCondition()`) |
| Lock across methods | No: must be block-structured | Yes: lock in one method, unlock in another (use with care) |
| Introspection | Limited | `isLocked()`, `getQueueLength()`, `hasQueuedThreads()` |
| Virtual threads (Java 21-23) | **Pins** the carrier while blocked | Virtual thread unmounts while waiting |
| Risk | Can't forget to unlock | Forgetting `unlock()` leaks the lock forever |

```java
private final ReentrantLock lock = new ReentrantLock();

public boolean reserveSeat(String seat) throws InterruptedException {
    if (!lock.tryLock(200, TimeUnit.MILLISECONDS)) {
        return false;                    // busy: fail fast instead of hanging
    }
    try {
        return seats.reserve(seat);
    } finally {
        lock.unlock();
    }
}
```

### When the extra controls help

- **Timeouts:** an API that must answer quickly (fail or retry instead of waiting forever).
- **Deadlock avoidance:** `tryLock` on several locks, back off if one isn't available (Q32).
- **Cancellation:** `lockInterruptibly()` lets a shutting-down task stop waiting.
- **Several conditions:** a bounded buffer with separate `notFull` and `notEmpty` conditions (Q37).
- **Fairness:** first-come-first-served ordering when starvation is a concern.
- **Virtual threads on Java 21-23:** avoids pinning when blocking under a lock.

**Default choice:** `synchronized` for simple critical sections (shorter, safer, well optimised by the JVM). Use `ReentrantLock` when you need one of the features above.

## Q32. When would you use tryLock() instead of waiting indefinitely for a lock?

`tryLock()` returns **immediately** (or after a timeout) with `true` or `false`, instead of blocking forever.

### Good situations for tryLock

**1. Avoiding deadlocks when several locks are needed:**

```java
boolean transfer(Account from, Account to, long amt) throws InterruptedException {
    long deadline = System.nanoTime() + TimeUnit.SECONDS.toNanos(1);
    while (System.nanoTime() < deadline) {
        if (from.lock.tryLock()) {
            try {
                if (to.lock.tryLock()) {
                    try {
                        from.debit(amt); to.credit(amt);
                        return true;
                    } finally { to.lock.unlock(); }
                }
            } finally { from.lock.unlock(); }
        }
        // random back-off avoids livelock
        Thread.sleep(ThreadLocalRandom.current().nextInt(1, 10));
    }
    return false;    // couldn't get both locks in time
}
```

**2. Response-time limits:** a request handler shouldn't hang; it can return "busy, try again" (HTTP 429/503) after 200 ms.

**3. Optional work:** "if nobody else is refreshing the cache, refresh it; otherwise skip and use the current value".

```java
if (refreshLock.tryLock()) {
    try { cache.refresh(); }
    finally { refreshLock.unlock(); }
}   // else: another thread is already refreshing; don't wait
```

**4. Scheduled jobs:** if the previous run still holds the lock, skip this run instead of queuing behind it.

### Things to watch

- Always `unlock()` **only if** `tryLock()` returned `true`.
- Plain `tryLock()` (no timeout) **ignores fairness**: it grabs the lock if free, even if others are waiting.
- Have a clear plan for the **failure path** (retry with back-off, fallback, error response).

## Q33. What is lock fairness, and what trade-offs does it introduce?

### The idea in one line

A **fair** lock gives the lock to waiting threads **in the order they asked** (first come, first served). An **unfair** lock (the default) lets a newly arriving thread **jump the queue** if the lock happens to be free.

```java
ReentrantLock unfair = new ReentrantLock();        // default
ReentrantLock fair   = new ReentrantLock(true);    // FIFO-ish ordering
```

`synchronized` is always unfair. `Semaphore` and `ReentrantReadWriteLock` also have a fairness option.

### Trade-offs

| | Unfair (default) | Fair |
|---|---|---|
| Throughput | **Higher**, often much higher | Lower |
| Why | A running thread can grab a just-released lock immediately, with no context switch to wake a sleeping waiter | Every handoff must wake the next queued thread (an expensive context switch) |
| Starvation | Possible: a thread can be overtaken many times | Prevented |
| Predictable latency | Less (some requests wait much longer) | More even wait times |

### When to use a fair lock

- When **starvation is a real problem**: some threads must not wait forever (for example, a background writer starved by many readers).
- When **predictable ordering** matters more than raw throughput.

**Default:** keep locks **unfair** and keep critical sections short; that usually solves latency issues better than fairness. Measure before switching. Also note that fairness doesn't guarantee **thread scheduling** fairness, and untimed `tryLock()` doesn't respect it.

## Q34. How do coarse-grained and fine-grained locking differ?

### The idea in one line

- **Coarse-grained:** **one lock** protects a large amount of data or a big operation.
- **Fine-grained:** **many smaller locks**, each protecting a smaller piece of data.

### Example

```java
// Coarse: one lock for all accounts
class Bank {
    private final Map<String, Account> accounts = new HashMap<>();
    public synchronized void deposit(String id, long amt) { accounts.get(id).add(amt); }
}
// A deposit to account A blocks a deposit to account Z

// Fine: one lock per account
class Account {
    private final ReentrantLock lock = new ReentrantLock();
    private long balance;
    void deposit(long amt) {
        lock.lock();
        try { balance += amt; } finally { lock.unlock(); }
    }
}
// Deposits to different accounts run in parallel
```

| | Coarse-grained | Fine-grained |
|---|---|---|
| Simplicity | Simple, easy to get right | More complex |
| Concurrency | Low: threads wait even for unrelated data | High: threads only wait for the same piece |
| Deadlock risk | Low (one lock) | Higher (multiple locks: need consistent order) |
| Overhead | Few lock operations | More locks, more memory |
| Multi-item operations | Easy (already hold everything) | Hard (must lock several items safely) |

### Real-world example

`Hashtable` and `Collections.synchronizedMap` use **one lock for the whole map** (coarse). **`ConcurrentHashMap`** locks **individual bins** and uses CAS (fine), so threads updating different keys don't block each other.

### Advice

Start **coarse** for correctness, **measure** contention (JFR, thread dumps), and move to finer locking or lock-free structures only where profiling shows a bottleneck. Often a better solution is **reducing shared state** (partitioning, immutability, per-thread data) rather than more locks.

## Q35. How does ReentrantReadWriteLock differ from ReentrantLock? When might a read/write lock hurt performance?

### The difference

- **`ReentrantLock`:** one thread at a time, whether reading or writing.
- **`ReentrantReadWriteLock`:** two locks:
  - **Read lock:** **many readers** can hold it **at the same time**.
  - **Write lock:** **exclusive**: no other readers or writers.

```java
class ProductCatalog {
    private final Map<String, Product> products = new HashMap<>();
    private final ReadWriteLock rw = new ReentrantReadWriteLock();

    public Product find(String sku) {
        rw.readLock().lock();                 // many threads can read together
        try { return products.get(sku); }
        finally { rw.readLock().unlock(); }
    }

    public void update(Product p) {
        rw.writeLock().lock();                // exclusive
        try { products.put(p.sku(), p); }
        finally { rw.writeLock().unlock(); }
    }
}
```

Other features: reentrant; a writer can **downgrade** to a read lock (take the read lock, then release the write lock); **upgrading** read to write is **not allowed** (it deadlocks).

### When it helps

**Many reads, few writes**, and reads that take **some time** (not just one map lookup).

### When it can hurt performance

1. **Short critical sections:** the read lock itself has bookkeeping (CAS on a shared counter of readers). For a quick `map.get`, that overhead can make it **slower** than a plain lock, and all readers still contend on the same counter (cache-line traffic).
2. **Write-heavy workloads:** no benefit; just extra overhead.
3. **Writer starvation** (non-fair mode): a steady stream of readers can delay writers for a long time. Fair mode fixes this but lowers throughput.
4. **Long reads block writers**, and pending writers then block new readers: latency spikes.

### Better alternatives often

- **`ConcurrentHashMap`** for maps (no read locking at all).
- **Immutable snapshot + `volatile`/`AtomicReference`** for read-mostly data: readers don't lock at all; writers build a new copy.
- **`StampedLock`** optimistic reads (Q36).
- **`CopyOnWriteArrayList`** for rarely changed lists (listeners).

## Q36. What is StampedLock, and how does optimistic reading work?

### The idea in one line

**`StampedLock`** (Java 8) is a lock with three modes, **write**, **read**, and **optimistic read**, where every lock operation returns a **stamp** (a `long`) used to unlock or validate.

### Optimistic reading

An optimistic read **takes no lock at all**. It:

1. Gets a stamp (`tryOptimisticRead()`).
2. Reads the fields into local variables.
3. Checks the stamp (`validate(stamp)`): "did any writer get the lock since I started?"
4. If valid, uses the values. If not, **falls back** to a real read lock and reads again.

```java
class Point {
    private double x, y;
    private final StampedLock sl = new StampedLock();

    void move(double dx, double dy) {
        long stamp = sl.writeLock();
        try { x += dx; y += dy; }
        finally { sl.unlockWrite(stamp); }
    }

    double distanceFromOrigin() {
        long stamp = sl.tryOptimisticRead();     // no locking
        double cx = x, cy = y;                   // copy to locals
        if (!sl.validate(stamp)) {               // a writer intervened?
            stamp = sl.readLock();               // fall back to a real read lock
            try { cx = x; cy = y; }
            finally { sl.unlockRead(stamp); }
        }
        return Math.sqrt(cx * cx + cy * cy);
    }
}
```

### Why it is fast

Readers **don't write anything** to shared memory (no reader counter to update), so they don't slow down each other or writers. Great for **read-mostly** data with **short reads**.

### Cautions

- **Not reentrant:** taking it again in the same thread deadlocks.
- **No `Condition` support.**
- During an optimistic read, data may be **inconsistent**; only use the copied values **after** `validate()` succeeds, and never do things like following a reference that may be invalid.
- More complex and error-prone than `ReentrantReadWriteLock`. Use it in performance-critical code, after measuring.
- Interrupting a thread blocked on `readLock()`/`writeLock()` doesn't stop it (use the `Interruptibly` versions if needed).

## Q37. What are condition variables, and how do they support coordination between threads?

### The idea in one line

A **condition variable** (`java.util.concurrent.locks.Condition`) lets threads **wait until some condition becomes true**, while holding a `Lock`. It is the `Lock` version of `wait()`/`notify()`, but you can have **several conditions per lock**.

### Methods

- `await()`: release the lock and wait (re-acquires the lock before returning).
- `await(time, unit)`, `awaitNanos()`: wait with a timeout.
- `signal()`: wake one waiting thread. `signalAll()`: wake all.

### Example: bounded buffer with two conditions

```java
class BoundedBuffer<T> {
    private final Object[] items;
    private int putIdx, takeIdx, count;
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition notFull  = lock.newCondition();
    private final Condition notEmpty = lock.newCondition();

    BoundedBuffer(int capacity) { items = new Object[capacity]; }

    public void put(T item) throws InterruptedException {
        lock.lock();
        try {
            while (count == items.length) notFull.await();    // wait for space
            items[putIdx] = item;
            putIdx = (putIdx + 1) % items.length;
            count++;
            notEmpty.signal();                                // wake ONE consumer
        } finally { lock.unlock(); }
    }

    @SuppressWarnings("unchecked")
    public T take() throws InterruptedException {
        lock.lock();
        try {
            while (count == 0) notEmpty.await();               // wait for items
            T item = (T) items[takeIdx];
            items[takeIdx] = null;
            takeIdx = (takeIdx + 1) % items.length;
            count--;
            notFull.signal();                                  // wake ONE producer
            return item;
        } finally { lock.unlock(); }
    }
}
```

### Advantage over wait/notify

With `wait`/`notify`, producers and consumers share **one wait set**, so you need `notifyAll()` (waking everyone, wasteful). With separate conditions, `signal()` wakes **exactly the right kind of thread**. This is how `ArrayBlockingQueue` is implemented.

**Same rules apply:** call `await()` in a **`while` loop** (spurious wakeups) and only while holding the lock.

## Q38. How does CountDownLatch differ from CyclicBarrier?

### CountDownLatch: "wait until N things have happened"

- Created with a **count**. Threads call `countDown()`; waiting threads call `await()` and continue when the count reaches **zero**.
- **One-time use:** can't be reset.
- The threads that count down **don't wait**; usually **one thread waits for others**.

```java
CountDownLatch ready = new CountDownLatch(3);

for (String svc : List.of("db", "cache", "kafka")) {
    pool.submit(() -> {
        connect(svc);
        ready.countDown();               // signal and continue
    });
}
ready.await(30, TimeUnit.SECONDS);      // main waits for all three connections
System.out.println("Application ready");
```

### CyclicBarrier: "wait for each other at a meeting point"

- Created with a number of **parties**. Each thread calls `await()` and **blocks** until **all parties have arrived**; then all are released together.
- **Reusable (cyclic):** after releasing, it resets for the next round.
- Optional **barrier action** runs once when everyone arrives.

```java
CyclicBarrier barrier = new CyclicBarrier(4,
    () -> System.out.println("Phase done, merging results"));

for (int w = 0; w < 4; w++) {
    pool.submit(() -> {
        for (int step = 0; step < 3; step++) {
            computeChunk(step);
            barrier.await();             // wait for the other 3 workers each step
        }
        return null;
    });
}
```

### Comparison

| | CountDownLatch | CyclicBarrier |
|---|---|---|
| Who waits | Usually one (or some) threads wait for events | **All** participating threads wait for each other |
| Reusable | No | **Yes** |
| Trigger | Count reaches 0 (`countDown` calls, can be from any thread) | All N parties call `await()` |
| Extra action | No | Barrier action when tripped |
| If a thread fails | Count may never reach 0: use `await` with a timeout | Barrier **breaks**: others get `BrokenBarrierException` |
| Typical use | Startup checks, waiting for N tasks, tests | Iterative parallel algorithms, simulations in phases |

**Modern note:** for "wait for N tasks", `invokeAll()` or `CompletableFuture.allOf()` is often simpler than a latch.

## Q39. What is a Semaphore, and how would you use it to limit concurrent access?

### The idea in one line

A **`Semaphore`** holds a number of **permits**. A thread must `acquire()` a permit before using a resource and `release()` it afterwards. If no permits are left, threads wait.

**Picture:** a car park with 20 spaces and a display board. Cars enter only when a space is free.

### Example: limit calls to a partner API

```java
class PartnerClient {
    private final Semaphore permits = new Semaphore(10);    // max 10 concurrent calls

    public Quote getQuote(String sku) throws InterruptedException {
        if (!permits.tryAcquire(500, TimeUnit.MILLISECONDS)) {
            throw new TooBusyException("Partner API limit reached");
        }
        try {
            return http.getQuote(sku);
        } finally {
            permits.release();                 // always release in finally
        }
    }
}
```

### Common uses

- **Limiting concurrency** to a downstream service, DB or expensive operation (a **bulkhead**).
- **Very important with virtual threads**: thousands of virtual threads need a semaphore to avoid overloading a resource (Q68).
- Implementing **resource pools** (permits = number of pooled objects).
- `new Semaphore(1)` works like a mutex, but **without ownership**: any thread can release it.

### Things to know

- `acquire()` (waits, interruptible), `tryAcquire()` (no wait), `tryAcquire(timeout)`, `acquire(n)` for several permits.
- **Fairness option:** `new Semaphore(10, true)`.
- **No ownership:** releasing more than you acquired **increases** permits beyond the limit, which is a bug. Always pair acquire and release with `try/finally`.
- A semaphore limits **concurrency** (how many at the same time), not **rate** (how many per second). For rate limiting, use a rate limiter (for example, Resilience4j `RateLimiter`, Guava `RateLimiter`).

## Q40. What is a Phaser, and when would you choose it?

### The idea in one line

A **`Phaser`** (Java 7) is a reusable synchronization barrier, like `CyclicBarrier` plus `CountDownLatch`, but the **number of participants can change** dynamically, and it works in numbered **phases**.

### Key operations

- `register()` / `bulkRegister(n)`: add parties (even while running).
- `arriveAndAwaitAdvance()`: arrive and wait for the others (like a barrier).
- `arrive()`: arrive **without waiting** (like `countDown`).
- `arriveAndDeregister()`: arrive and leave; future phases need one fewer party.
- `onAdvance(phase, parties)`: override to run code between phases, or return `true` to terminate.

### Example: multi-stage processing where workers can drop out

```java
Phaser phaser = new Phaser(1);               // 1 = the coordinating main thread

for (String region : List.of("EU", "US", "APAC")) {
    phaser.register();
    pool.submit(() -> {
        loadData(region);
        phaser.arriveAndAwaitAdvance();      // phase 0: everyone loaded

        if (!hasDataToProcess(region)) {
            phaser.arriveAndDeregister();    // drops out of later phases
            return;
        }
        transform(region);
        phaser.arriveAndAwaitAdvance();      // phase 1: everyone transformed

        publish(region);
        phaser.arriveAndDeregister();        // done
    });
}

phaser.arriveAndAwaitAdvance();              // main waits for phase 0
phaser.arriveAndAwaitAdvance();              // main waits for phase 1
phaser.arriveAndDeregister();
```

### When to choose it

| Need | Tool |
|---|---|
| Wait once for N events | `CountDownLatch` |
| Fixed group of threads meeting repeatedly | `CyclicBarrier` |
| **Number of participants changes** over time, or **many phases**, or tasks that spawn subtasks | **`Phaser`** |

Phasers also support **tiering** (a tree of phasers) to reduce contention with very many parties.

**In practice:** Phaser is rarely needed in business applications. Higher-level tools (`CompletableFuture` pipelines, structured concurrency, workflow engines) are usually clearer. Know it for interviews and for complex parallel algorithms.

## Q41. Implement two threads that print odd and even numbers alternately.

### Approach 1: wait/notify on a shared monitor

```java
public class OddEvenPrinter {
    private final int max;
    private int current = 1;                       // shared, guarded by 'this'

    public OddEvenPrinter(int max) { this.max = max; }

    private synchronized void print(boolean printOdd) throws InterruptedException {
        while (current <= max) {
            boolean isOdd = current % 2 == 1;
            if (isOdd != printOdd) {
                wait();                            // not my turn
                continue;                          // re-check after waking
            }
            System.out.println(Thread.currentThread().getName() + ": " + current);
            current++;
            notifyAll();                           // let the other thread go
        }
        notifyAll();                               // wake the other so it can exit too
    }

    public static void main(String[] args) throws InterruptedException {
        OddEvenPrinter p = new OddEvenPrinter(10);
        Thread odd  = new Thread(() -> run(() -> p.print(true)),  "odd");
        Thread even = new Thread(() -> run(() -> p.print(false)), "even");
        odd.start(); even.start();
        odd.join();  even.join();
    }

    interface Action { void run() throws InterruptedException; }
    static void run(Action a) {
        try { a.run(); }
        catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

**Output:** `odd: 1`, `even: 2`, `odd: 3`, ... `even: 10`.

**Why it works:** both threads share one counter guarded by the same lock. Each waits **in a loop** until it's its turn, prints, increments and notifies. The final `notifyAll()` makes sure the thread still waiting wakes up and sees the loop has ended.

### Approach 2: two semaphores (cleaner hand-off)

```java
Semaphore oddTurn  = new Semaphore(1);    // odd starts
Semaphore evenTurn = new Semaphore(0);
int max = 10;

Thread odd = new Thread(() -> {
    for (int i = 1; i <= max; i += 2) {
        oddTurn.acquireUninterruptibly();
        System.out.println("odd: " + i);
        evenTurn.release();                // pass the turn
    }
});
Thread even = new Thread(() -> {
    for (int i = 2; i <= max; i += 2) {
        evenTurn.acquireUninterruptibly();
        System.out.println("even: " + i);
        oddTurn.release();
    }
});
odd.start(); even.start();
```

Each thread waits for its own semaphore and releases the other's: a strict ping-pong. Other options: `ReentrantLock` with two `Condition`s, or two `SynchronousQueue`s.

**Interview tip:** mention that this is a **coordination** exercise. In real systems, strict alternation between threads gives no speed-up; it's a single sequence of work.

## Q42. Implement a producer–consumer workflow with correct coordination and shutdown behavior.

### Design

- A **bounded `BlockingQueue`**: producers block when it is full (**back-pressure**), consumers block when it is empty.
- **Shutdown with a "poison pill"**: after producers finish, put one special marker per consumer; a consumer that takes it stops.
- Handle **interruption** properly and make sure **all items are processed** before stopping.

```java
public class OrderPipeline {
    private static final Order POISON = new Order(-1, "POISON");

    record Order(long id, String status) { }

    public static void main(String[] args) throws InterruptedException {
        BlockingQueue<Order> queue = new ArrayBlockingQueue<>(100);
        int consumers = 3;
        ExecutorService pool = Executors.newFixedThreadPool(consumers + 1);

        // Producer
        Future<?> producer = pool.submit(() -> {
            try {
                for (long id = 1; id <= 1_000; id++) {
                    queue.put(new Order(id, "NEW"));       // blocks if queue is full
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();          // stop producing
            } finally {
                for (int i = 0; i < consumers; i++) {
                    queue.offer(POISON);                     // see note below
                }
            }
        });

        // Consumers
        for (int c = 0; c < consumers; c++) {
            pool.submit(() -> {
                try {
                    while (true) {
                        Order o = queue.take();              // blocks if empty
                        if (o == POISON) break;              // clean exit
                        process(o);
                    }
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            });
        }

        pool.shutdown();                                     // no new tasks
        if (!pool.awaitTermination(1, TimeUnit.MINUTES)) {
            pool.shutdownNow();                              // interrupt stragglers
        }
    }

    static void process(Order o) {
        try {
            // business logic; one bad item must not kill the consumer
        } catch (RuntimeException e) {
            System.err.println("Failed order " + o.id() + ": " + e);   // log / dead-letter
        }
    }
}
```

### Points an interviewer looks for

- **Bounded queue** (`ArrayBlockingQueue(100)`) so a fast producer can't fill memory.
- **`put`/`take`** (blocking) instead of busy loops.
- **One poison pill per consumer**, sent in `finally` so consumers stop even if the producer fails. (`offer` can fail if the queue is full; in production use `put` with a timeout, or use a separate "done" flag plus `poll(timeout)`.)
- **Interruption** is respected: restore the flag and exit.
- **Errors per item** are caught so one bad message doesn't stop the consumer thread.
- **Graceful shutdown:** `shutdown()`, then `awaitTermination`, then `shutdownNow()` as the last resort.

**Alternative stop mechanism:** a `volatile boolean done` flag plus `queue.poll(500, MILLISECONDS)` in the consumer loop: stop when `done` is true and the queue is empty.

**In real systems** the "queue" is often Kafka, RabbitMQ or SQS, but the same ideas apply: bounded buffers, back-pressure, idempotent processing, graceful shutdown, and dead-letter handling.

## Q43. Explain the main components of ThreadPoolExecutor: core size, maximum size, work queue, keep-alive time, and rejection policy.

```java
ThreadPoolExecutor executor = new ThreadPoolExecutor(
    10,                                   // corePoolSize
    50,                                   // maximumPoolSize
    60, TimeUnit.SECONDS,                 // keepAliveTime for extra threads
    new ArrayBlockingQueue<>(500),        // workQueue
    new NamedThreadFactory("order-worker"),        // thread names for dumps and logs
    new ThreadPoolExecutor.CallerRunsPolicy());    // rejection policy
```

### Components

| Component | Meaning |
|---|---|
| **corePoolSize** | Threads kept alive even when idle (unless `allowCoreThreadTimeOut(true)`) |
| **maximumPoolSize** | Upper limit on threads |
| **workQueue** | Holds tasks waiting for a free thread |
| **keepAliveTime** | How long threads **above core** may stay idle before being removed |
| **ThreadFactory** | Creates threads: set names, daemon flag, uncaught-exception handler |
| **RejectedExecutionHandler** | What to do when the pool **and** queue are full |

### How a new task is handled (the order matters)

1. Fewer than **core** threads running: **create a new thread**, even if others are idle.
2. Core is full: **put the task in the queue**.
3. Queue is **full**: create a **new thread up to maximum**.
4. Maximum reached **and** queue full: **reject** the task.

**Surprising consequence:** with an **unbounded queue** (`LinkedBlockingQueue()` with no capacity), step 3 never happens: the pool **never grows beyond core size**, and `maximumPoolSize` is ignored. The queue grows without limit instead (possible `OutOfMemoryError`).

### Rejection policies

| Policy | Behaviour |
|---|---|
| `AbortPolicy` (default) | Throws `RejectedExecutionException` |
| `CallerRunsPolicy` | Runs the task **on the submitting thread**: natural back-pressure (the producer slows down) |
| `DiscardPolicy` | Silently drops the task (dangerous) |
| `DiscardOldestPolicy` | Drops the oldest queued task and retries |
| Custom | Log, emit metrics, save to a DB/queue for retry, return HTTP 503 |

### Production advice

- Use **bounded queues** and an explicit rejection policy.
- **Name threads** (`order-worker-3`), so thread dumps and logs are readable.
- **Monitor:** `getActiveCount()`, `getQueue().size()`, `getCompletedTaskCount()`, rejections (Micrometer `ExecutorServiceMetrics` does this).
- Spring's `ThreadPoolTaskExecutor` wraps the same settings (`corePoolSize`, `maxPoolSize`, `queueCapacity`).

## Q44. How do fixed, cached, and single-thread executors differ? What workload suits each?

| | `newFixedThreadPool(n)` | `newCachedThreadPool()` | `newSingleThreadExecutor()` |
|---|---|---|---|
| Threads | Exactly **n** | 0 to **unlimited**; idle threads removed after 60 s | **1** |
| Queue | **Unbounded** `LinkedBlockingQueue` | `SynchronousQueue` (no storage: hand-off) | **Unbounded** `LinkedBlockingQueue` |
| Under overload | Queue grows (memory risk) | **Thread count explodes** (native memory, context switching) | Queue grows |
| Order | No ordering guarantee across tasks | No ordering | **Strict submission order**, one at a time |
| If a thread dies from an exception | Replaced | Replaced | Replaced, order kept |

### Suitable workloads

- **Fixed:** steady, **predictable** load and **CPU-bound** work (size near the number of cores), or a known limit on concurrency (for example, 20 calls to a partner).
- **Cached:** **many short-lived tasks** with bursty but **bounded** arrival; mostly for small tools and tests. Dangerous on servers: a traffic spike can create thousands of threads.
- **Single-thread:** tasks that must run **sequentially in order**: writing to a file, processing events for one entity in order, a simple background job. Also a way to get thread confinement for non-thread-safe state.

Others: `newScheduledThreadPool(n)` for delayed/periodic tasks; `newWorkStealingPool()` (a `ForkJoinPool`) for many small CPU tasks; `newVirtualThreadPerTaskExecutor()` (Java 21) for I/O-bound tasks.

### Lead-level advice

The `Executors` factory methods hide **unbounded** queues or thread counts. In production, prefer **`new ThreadPoolExecutor(...)`** with a **bounded queue**, named threads and an explicit rejection policy, so overload is visible and controlled instead of becoming an `OutOfMemoryError`.

## Q45. What happens when an executor's queue fills up? How would you choose a rejection policy?

### What happens

With a bounded queue (Q43):

1. The queue is full: the pool **adds threads up to `maximumPoolSize`**.
2. Threads at maximum **and** queue full: the **`RejectedExecutionHandler`** is called.
3. With the default `AbortPolicy`, `execute()`/`submit()` throws **`RejectedExecutionException`** to the caller.

Tasks are also rejected after `shutdown()`.

### Choosing a policy: ask "what should happen to extra work?"

| Situation | Good policy | Why |
|---|---|---|
| Request handling where the client can retry | **AbortPolicy** + convert to **HTTP 429/503** | Fail fast; protect the system; clear signal to the caller |
| Internal pipeline where slowing the producer is fine (batch import, Kafka consumer) | **CallerRunsPolicy** | **Back-pressure**: the producer thread runs the task itself, so it slows down naturally |
| Work that **must not be lost** (payments, orders) | **Custom**: persist to a durable queue/DB for retry, alert | Never drop silently |
| Non-essential, latest-value-wins (metrics samples, UI refresh, cache warm-up) | **DiscardOldestPolicy** / **DiscardPolicy** (with a metric) | Old data is worthless anyway |

```java
RejectedExecutionHandler handler = (task, exec) -> {
    rejectedCounter.increment();                       // always make rejections visible
    log.warn("Pool saturated: active={}, queued={}",
             exec.getActiveCount(), exec.getQueue().size());
    throw new RejectedExecutionException("Order pool is full");
};
```

### Caution with CallerRunsPolicy

If the caller is a **Tomcat request thread** or an event-loop thread, running heavy tasks there can slow down or block request handling. It's best when the caller is a producer that can afford to slow down.

**Most importantly:** rejection is a **symptom**. Always **alert** on it and find out why the pool is saturated (slow downstream, too small a pool, traffic spike) rather than just hiding it.

## Q46. How do execute() and submit() differ, particularly when a task throws an exception?

| | `execute(Runnable)` | `submit(Runnable/Callable)` |
|---|---|---|
| Defined in | `Executor` | `ExecutorService` |
| Returns | `void` | **`Future`** |
| Accepts Callable | No | Yes |
| Exception in task | Thrown out of `run()`, **kills the worker thread**; goes to the thread's **`UncaughtExceptionHandler`** (by default printed to stderr) | **Caught and stored in the Future**; **nothing is printed** |
| How you see the error | Logs / uncaught handler | Only when you call **`future.get()`** (wrapped in `ExecutionException`) |

```java
ExecutorService pool = Executors.newFixedThreadPool(2);

pool.execute(() -> { throw new IllegalStateException("boom-1"); });
// stderr: Exception in thread "pool-1-thread-1" java.lang.IllegalStateException: boom-1
// (the pool replaces the dead thread)

Future<?> f = pool.submit(() -> { throw new IllegalStateException("boom-2"); });
// nothing printed at all!

try {
    f.get();
} catch (ExecutionException e) {
    System.out.println("Cause: " + e.getCause());   // IllegalStateException: boom-2
}
```

### The hidden-exception trap

The most common production bug: code calls `submit()` and **never calls `get()`**. The task fails **silently**: no logs, no alert (Q72).

### Fixes

- Use `execute()` for fire-and-forget tasks, with an `UncaughtExceptionHandler` in the `ThreadFactory` that logs properly.
- Or **catch and log inside the task**:

```java
pool.submit(() -> {
    try { processBatch(); }
    catch (Exception e) { log.error("Batch failed", e); throw e; }
    return null;
});
```

- Or override `ThreadPoolExecutor.afterExecute(Runnable r, Throwable t)` to log failures, including those stored in Futures.
- With `CompletableFuture`, always end the chain with `exceptionally`/`whenComplete` to log errors.

## Q47. How would you shut down an executor safely while accounting for queued and running tasks?

### The tools

| Method | What it does |
|---|---|
| `shutdown()` | Stop accepting new tasks; **queued and running tasks still complete** |
| `awaitTermination(t)` | Wait until all tasks finish, or the timeout passes |
| `shutdownNow()` | **Interrupt** running tasks; **remove and return** queued tasks that never started |
| `close()` (Java 19+) | `shutdown()` and wait until done (used by try-with-resources) |

### The standard pattern (from the `ExecutorService` Javadoc)

```java
void shutdownGracefully(ExecutorService pool) {
    pool.shutdown();                                         // 1. no new tasks
    try {
        if (!pool.awaitTermination(30, TimeUnit.SECONDS)) {  // 2. let work finish
            List<Runnable> neverRan = pool.shutdownNow();    // 3. force: interrupt
            log.warn("{} queued tasks were not executed", neverRan.size());
            if (!pool.awaitTermination(10, TimeUnit.SECONDS)) {
                log.error("Executor did not terminate");
            }
        }
    } catch (InterruptedException e) {
        pool.shutdownNow();
        Thread.currentThread().interrupt();                  // keep the interrupt status
    }
}
```

### Accounting for tasks

- **Queued tasks:** `shutdownNow()` returns them. Decide what to do: **persist** them for later, re-publish to a message queue, or log them.
- **Running tasks:** `shutdownNow()` only **interrupts**. Tasks must **respond to interruption** (check `Thread.interrupted()`, use interruptible blocking calls) or they keep running (Q60).
- **Idempotency:** tasks interrupted halfway may be retried after restart, so make them idempotent or transactional.

### In real applications

- **Spring:** `ThreadPoolTaskExecutor` with `setWaitForTasksToCompleteOnShutdown(true)` and `setAwaitTerminationSeconds(30)`; Spring Boot's **graceful shutdown** (`server.shutdown=graceful`) stops accepting HTTP requests first.
- **Kubernetes:** keep total shutdown time within `terminationGracePeriodSeconds` (default 30 s), or the pod is killed with SIGKILL.
- **Order of shutdown:** stop taking new work (HTTP, message consumers) first, then drain executors, then close DB pools.

## Q48. What is ForkJoinPool, and how does work stealing operate?

### The idea in one line

**`ForkJoinPool`** (Java 7) is an executor designed for **divide-and-conquer** tasks: a big task **forks** (splits) into smaller subtasks, which run in parallel, and their results are **joined** (combined).

### Example: sum a large array

```java
class SumTask extends RecursiveTask<Long> {
    private static final int THRESHOLD = 10_000;
    private final long[] data; private final int from, to;

    SumTask(long[] data, int from, int to) {
        this.data = data; this.from = from; this.to = to;
    }

    @Override
    protected Long compute() {
        if (to - from <= THRESHOLD) {                 // small enough: do it directly
            long sum = 0;
            for (int i = from; i < to; i++) sum += data[i];
            return sum;
        }
        int mid = (from + to) >>> 1;
        SumTask left = new SumTask(data, from, mid);
        SumTask right = new SumTask(data, mid, to);
        left.fork();                                  // run left asynchronously
        long rightSum = right.compute();              // do right in this thread
        return left.join() + rightSum;                // wait for left, combine
    }
}

long total = ForkJoinPool.commonPool().invoke(new SumTask(numbers, 0, numbers.length));
```

### How work stealing works

- Each worker thread has its **own double-ended queue (deque)** of tasks.
- A worker **pushes and pops its own tasks at one end** (LIFO: newest first, good for cache locality).
- When a worker's deque is **empty**, it **steals** a task from the **other end** of another worker's deque (FIFO: the oldest, usually the **biggest** chunk of work).
- When a worker calls `join()` on an unfinished task, it doesn't just sit idle: it **helps** by running other tasks.

**Result:** all cores stay busy, even when subtasks have uneven sizes, with little contention (owners and thieves work at opposite ends).

### Where it is used

- **Parallel streams** (`list.parallelStream()`) use the **common pool**.
- **`CompletableFuture.supplyAsync()`** without an executor uses the common pool.
- `Arrays.parallelSort`.
- Virtual threads' default scheduler is a `ForkJoinPool` (a separate one).

### Cautions

- Meant for **CPU-bound**, non-blocking tasks. **Blocking I/O** in the common pool starves everything else that shares it (Q57).
- The common pool has **(cores - 1)** threads by default.
- Choose a sensible **threshold**: too small and task overhead dominates; too large and parallelism is lost.

## Q49. How would you choose between fork/join tasks and a CompletableFuture pipeline?

| | Fork/Join (`RecursiveTask`) | `CompletableFuture` pipeline |
|---|---|---|
| Problem shape | **Divide and conquer**: one big computation split recursively | **Workflow**: a few separate steps, often independent calls combined |
| Work type | **CPU-bound**, in-memory data | Often **I/O-bound**: remote calls, DB queries |
| Number of tasks | Thousands of small, similar subtasks | A handful of different tasks |
| Blocking | Should **not block** | Steps may block if run on a suitable executor |
| Composition | `fork()` / `join()` | `thenApply`, `thenCompose`, `thenCombine`, `allOf`, error handling, timeouts |
| Error handling | Exceptions rethrown on `join()` | Rich: `exceptionally`, `handle`, fallbacks |
| Typical examples | Sum or sort huge arrays, process a big tree or image, recursive search | Call pricing, inventory and customer services in parallel and build a response |

### Decision

- **Splitting a big computation** across cores: **fork/join**, or more simply a **parallel stream** (which uses fork/join internally).
- **Orchestrating asynchronous operations** (calls to services, combining results, handling timeouts and failures): **`CompletableFuture`** with a dedicated executor, or (Java 21+) **virtual threads** with plain blocking code, and **structured concurrency** where available.

```java
// CompletableFuture: orchestration of I/O
CompletableFuture<Price> price = supplyAsync(() -> pricing.get(sku), ioPool);
CompletableFuture<Stock> stock = supplyAsync(() -> inventory.get(sku), ioPool);
ProductView view = price.thenCombine(stock, ProductView::new).join();

// Fork/join (via parallel stream): CPU work on a big data set
double avg = transactions.parallelStream().mapToDouble(Txn::amount).average().orElse(0);
```

## Q50. How do thenApply() and thenCompose() differ?

### The idea in one line

- **`thenApply`**: transform the result with a function that returns a **plain value** (like `map`).
- **`thenCompose`**: chain a function that returns **another `CompletableFuture`** (like `flatMap`): used when the next step is **itself asynchronous**.

```java
CompletableFuture<User> userF =
    CompletableFuture.supplyAsync(() -> userService.find(id), pool);

// thenApply: synchronous transformation
CompletableFuture<String> nameF = userF.thenApply(User::name);

// The async next step: getOrdersAsync returns CompletableFuture<List<Order>>
CompletableFuture<CompletableFuture<List<Order>>> nested =
    userF.thenApply(u -> orderService.getOrdersAsync(u));     // awkward nesting

CompletableFuture<List<Order>> ordersF =
    userF.thenCompose(u -> orderService.getOrdersAsync(u));   // flat
```

| | thenApply | thenCompose |
|---|---|---|
| Function returns | `U` | `CompletionStage<U>` |
| Result type | `CompletableFuture<U>` | `CompletableFuture<U>` (flattened) |
| Use when | The next step is a quick, in-memory calculation | The next step is **another async call** that depends on this result |
| Stream analogy | `map` | `flatMap` |

**Rule:** if your function returns a `CompletableFuture`, use `thenCompose`. Using `thenApply` with such a function gives a nested future that is hard to work with.

Both have `...Async` variants (`thenApplyAsync`, `thenComposeAsync`) that run the function on another executor.

## Q51. How do thenCombine() and allOf() differ when coordinating asynchronous results?

### thenCombine: exactly two futures, with their results

Waits for **two** independent futures and combines their **results** with a `BiFunction`.

```java
CompletableFuture<Customer> customerF = supplyAsync(() -> crm.getCustomer(id), pool);
CompletableFuture<Account> accountF  = supplyAsync(() -> bank.getAccount(id), pool);

CompletableFuture<Dashboard> dashboardF =
    customerF.thenCombine(accountF, (c, a) -> new Dashboard(c, a));    // typed results
```

### allOf: any number of futures, no combined result

Returns a `CompletableFuture<Void>` that completes when **all** given futures complete. You then read each result yourself (safe with `join()`, because they are already done).

```java
List<String> skus = List.of("A1", "B2", "C3", "D4");
List<CompletableFuture<Price>> futures = skus.stream()
    .map(sku -> supplyAsync(() -> pricing.get(sku), pool))
    .toList();

CompletableFuture<List<Price>> allPrices =
    CompletableFuture.allOf(futures.toArray(new CompletableFuture[0]))
        .thenApply(v -> futures.stream().map(CompletableFuture::join).toList());
```

| | thenCombine | allOf |
|---|---|---|
| How many futures | Exactly **2** (chain for more) | **Any number** |
| Result | Combined value from your `BiFunction` | `Void`: you collect results yourself |
| Different types | Yes, naturally typed | Possible, but awkward (results read individually) |
| On failure | Fails if either fails | Completes exceptionally if **any** fails, but only **after all** have completed |

### Related

- **`anyOf`**: completes when the **first** future completes (returns `Object`): useful for "fastest replica wins".
- For **partial results** (keep what succeeded), handle each future's exception first, for example `f.exceptionally(ex -> null)` or wrapping results, before `allOf` (see Q59).

## Q52. How do CompletableFuture.get() and join() differ?

Both **block** until the result is available. They differ in **exceptions**:

| | `get()` | `join()` |
|---|---|---|
| Declared in | `Future` interface | `CompletableFuture` only |
| Checked exceptions | Throws **`InterruptedException`** and **`ExecutionException`** (checked: must catch or declare) | **None declared** |
| Failure wrapped in | `ExecutionException` | **`CompletionException`** (unchecked) |
| Cancellation | `CancellationException` | `CancellationException` |
| Responds to interrupt while waiting | **Yes** (throws `InterruptedException`) | **No**: keeps waiting |
| Timeout version | `get(timeout, unit)` | None (use `orTimeout()` on the future) |

```java
CompletableFuture<Integer> f = supplyAsync(() -> 10 / 0);

try {
    f.get();
} catch (ExecutionException e) {
    System.out.println(e.getCause());       // ArithmeticException
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
}

try {
    f.join();
} catch (CompletionException e) {
    System.out.println(e.getCause());       // ArithmeticException
}
```

### When to use which

- **`join()`** inside **lambdas and streams** (for example, `futures.stream().map(CompletableFuture::join)`), because checked exceptions don't work there. Safe after `allOf` (results are ready).
- **`get(timeout, unit)`** at the **boundary** where you must wait with a limit and handle interruption.
- Best of all: **avoid blocking** in the middle of a pipeline; compose with `then...` methods and block once at the edge (or return the future, as Spring MVC allows).

## Q53. How would you handle and propagate exceptions through a CompletableFuture chain?

### How exceptions flow

If a stage throws, every following `thenApply`/`thenAccept`/`thenCompose` stage is **skipped**, and the exception travels down to the first **error-handling** stage, wrapped in a `CompletionException`.

### The three error-handling methods

| Method | Called when | Can change the result? | Use for |
|---|---|---|---|
| `exceptionally(ex -> value)` | Only on **failure** | Yes: returns a fallback | Fallback / default value |
| `handle((value, ex) -> result)` | **Always** | Yes | Turn success or failure into one result type |
| `whenComplete((value, ex) -> {})` | **Always** | No: passes the original result/exception on | Logging, metrics, cleanup |

Java 12 added `exceptionallyCompose` (fallback that is itself async).

```java
CompletableFuture<Quote> quoteF = supplyAsync(() -> pricingApi.quote(sku), ioPool)
    .thenApply(this::applyDiscount)                          // skipped if quote fails
    .whenComplete((q, ex) -> {
        if (ex != null) log.warn("Quote failed for {}", sku, ex);
    })
    .exceptionally(ex -> {
        Throwable cause = unwrap(ex);
        if (cause instanceof TimeoutException) return Quote.cached(sku);
        throw new QuoteUnavailableException(sku, cause);     // re-throw as domain error
    });

static Throwable unwrap(Throwable ex) {
    return (ex instanceof CompletionException || ex instanceof ExecutionException)
            && ex.getCause() != null ? ex.getCause() : ex;
}
```

### Good practices

- **Unwrap** `CompletionException` to reach the real cause before deciding what to do.
- Put fallbacks **where they make sense**: per call (so one failing service doesn't break the whole result) or at the end (one place for errors).
- **Never swallow silently**: log once, with context, and propagate or return a meaningful fallback.
- **Always end the chain** with error handling or have someone `join()` it; otherwise failures disappear unnoticed.
- At the API edge, convert to the right response (Spring maps exceptions from a returned `CompletableFuture` through `@ExceptionHandler`).
- **Cancellation:** `cancel(true)` on a `CompletableFuture` does **not** interrupt the running task; it only completes the future with `CancellationException`.

## Q54. How would you apply timeouts to asynchronous operations?

### 1. Timeout on the CompletableFuture itself (Java 9+)

```java
CompletableFuture<Price> price = supplyAsync(() -> pricing.get(sku), ioPool)
    .orTimeout(800, TimeUnit.MILLISECONDS);           // fails with TimeoutException

CompletableFuture<Price> withDefault = supplyAsync(() -> pricing.get(sku), ioPool)
    .completeOnTimeout(Price.unknown(sku), 800, TimeUnit.MILLISECONDS);   // fallback value
```

**Important:** these complete the **future**, but the underlying task **keeps running** and holding its thread. They don't cancel the work.

### 2. Timeout at the source (most important)

Set timeouts on the **actual I/O**, so threads are really freed:

```java
HttpClient client = HttpClient.newBuilder()
    .connectTimeout(Duration.ofMillis(300)).build();
HttpRequest req = HttpRequest.newBuilder(uri)
    .timeout(Duration.ofMillis(800)).build();          // per-request timeout
```

- JDBC: query timeout (`@Transactional(timeout = 2)`, `statement.setQueryTimeout`), HikariCP `connectionTimeout`.
- RestTemplate/WebClient/Feign: connect and read timeouts.
- Kafka/Redis clients: request timeouts.

### 3. Blocking wait with a limit

```java
try {
    Report r = future.get(2, TimeUnit.SECONDS);
} catch (TimeoutException e) {
    future.cancel(true);                  // for FutureTask this interrupts the worker
    return Report.partial();
}
```

### 4. Overall deadline for several calls

Compute one **deadline** and give each call the remaining time, or put `orTimeout` on the `allOf(...)` result (Q59).

### 5. Resilience libraries

**Resilience4j `TimeLimiter`** together with retries, circuit breakers and bulkheads, so timeouts lead to fallbacks and failing services get isolated.

### Good practices

- Every remote call needs a timeout; **no infinite waits**.
- **Inner timeouts shorter than outer ones** (a client's 2 s budget can't wait for a 5 s DB timeout).
- **Retries multiply time**: 3 retries of 1 s each don't fit in a 2 s budget.
- Record timeouts as **metrics** and alert on them.

## Q55. How would you control which executor runs CompletableFuture tasks and continuations?

### The rules

| Method | Runs on |
|---|---|
| `supplyAsync(fn)` / `runAsync(fn)` | **`ForkJoinPool.commonPool()`** |
| `supplyAsync(fn, executor)` | **The executor you pass** |
| `thenApply`, `thenAccept`, `thenCompose`... (no Async) | **Whichever thread completes the previous stage**, or the **calling thread** if the stage is already complete |
| `thenApplyAsync(fn)` | Common pool |
| `thenApplyAsync(fn, executor)` | The executor you pass |

The non-Async case is the surprising one: a quick `thenApply` might run on an HTTP client's I/O thread, or on your request thread, depending on timing.

### Example with explicit executors

```java
ExecutorService ioPool  = Executors.newFixedThreadPool(50, named("io"));   // blocking calls
ExecutorService cpuPool = Executors.newFixedThreadPool(
    Runtime.getRuntime().availableProcessors(), named("cpu"));             // computation

CompletableFuture<Report> report = CompletableFuture
    .supplyAsync(() -> repository.loadTransactions(accountId), ioPool)     // I/O
    .thenApplyAsync(txns -> riskEngine.score(txns), cpuPool)               // CPU heavy
    .thenApply(Report::new);  // tiny: any thread
```

### Guidelines

- **Always pass an executor** for blocking work; never block the common pool (it is shared with parallel streams and other libraries in the JVM).
- Use **`...Async(fn, executor)`** when the next step is heavy or blocking, to avoid running it on a thread that shouldn't be blocked (for example, a Netty event-loop thread).
- Use the **non-Async** variant for small, quick transformations (cheaper: no hand-off).
- **Separate pools** by type of work (bulkheads): a slow partner API can't exhaust threads used by other features.
- **Propagate context** (MDC trace IDs, security context) with a wrapping executor or Spring's `TaskDecorator`, since ThreadLocals don't follow the task.
- **Java 21+:** for I/O-bound async work, `Executors.newVirtualThreadPerTaskExecutor()` is a simple, scalable choice of executor.
- In Spring, define executors as **beans** (`ThreadPoolTaskExecutor`) so they are monitored and shut down properly.

# Part 3: Advanced — Correctness, Workload Design, and Production Diagnosis

## Q56. How would you size an executor differently for CPU-bound and I/O-bound workloads?

### CPU-bound work (calculations, compression, parsing, encryption)

Threads are busy using the CPU all the time. More threads than cores only add **context switching**.

```text
threads = number of cores   (or cores + 1)
```

```java
int cores = Runtime.getRuntime().availableProcessors();    // container-aware since Java 10
ExecutorService cpuPool = Executors.newFixedThreadPool(cores);
```

### I/O-bound work (DB queries, REST calls, file and network I/O)

Threads spend most of their time **waiting**. While one waits, another can use the CPU, so you need **more threads than cores**.

A common formula (from *Java Concurrency in Practice*):

```text
threads = cores x target CPU utilisation x (1 + wait time / compute time)
```

**Example:** 8 cores, target 100% utilisation (1.0), each request waits 90 ms on the DB and computes 10 ms:

```text
threads = 8 x 1.0 x (1 + 90/10) = 8 x 10 = 80 threads
```

### Other limits matter more in practice

- **Downstream capacity:** 80 threads calling a DB with a pool of 20 connections means 60 threads just wait for connections. The pool size should **match the resource** it uses.
- **Memory:** each platform thread has a stack (often around 1 MB of reserved memory).
- **Latency goals and queue size:** a big queue in front of a small pool hides overload and adds waiting time.
- **Little's Law:** concurrent requests = arrival rate x time in system. For example, 200 requests/s x 0.1 s = 20 requests in flight on average; size for peaks with some headroom.

### Practical approach

1. Start from the formula as an estimate.
2. **Load test** and watch CPU, latency (p99), queue length, pool active count, and downstream metrics.
3. Adjust; keep **separate pools** for CPU and I/O work.
4. **Java 21+:** for I/O-bound work, **virtual threads** remove most of this sizing; then limit concurrency with **semaphores** that match the downstream capacity (Q68).

## Q57. What happens when blocking operations run inside a shared ForkJoinPool or CompletableFuture executor? How would you isolate such work?

### The problem

`ForkJoinPool.commonPool()` is **shared by the whole JVM**: parallel streams, `CompletableFuture.supplyAsync()` without an executor, and many libraries. It has only **(cores - 1)** threads, for example **7 threads on an 8-core machine**.

```java
// Every call blocks a common-pool thread for 2 seconds
List<CompletableFuture<Rate>> futures = currencies.stream()
    .map(c -> CompletableFuture.supplyAsync(() -> slowRateApi.get(c)))   // no executor!
    .toList();
```

With 7 threads, the first 7 calls occupy the whole pool. Everything else using the common pool, **including unrelated parallel streams in other parts of the application**, waits. Results:

- **Throughput collapses:** only 7 blocking calls at a time across the JVM.
- **Latency spikes** in unrelated features.
- **Possible deadlock-like stalls** if tasks in the pool wait for other tasks queued in the same pool.

(The ForkJoinPool can add compensating threads in some blocking cases, `ManagedBlocker`, but ordinary JDBC or HTTP calls don't use that.)

### How to isolate

**1. Pass a dedicated executor for blocking work:**

```java
ExecutorService ratePool = new ThreadPoolExecutor(20, 20, 0, TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(200), named("rate-api"), new ThreadPoolExecutor.AbortPolicy());

CompletableFuture.supplyAsync(() -> slowRateApi.get(c), ratePool);
```

**2. Bulkheads:** a separate pool (or semaphore) **per downstream dependency**, so a slow partner can only exhaust its own pool.

**3. Virtual threads (Java 21+)** for blocking I/O: `Executors.newVirtualThreadPerTaskExecutor()`, combined with a semaphore to limit load on the dependency.

**4. Keep the common pool for short CPU work** only (parallel streams on in-memory data).

**5. Don't block inside `thenApply`** on a future completed by an I/O event-loop thread (Netty, WebClient); use `thenApplyAsync(fn, executor)`.

**Detecting the problem:** thread dumps showing `ForkJoinPool.commonPool-worker-*` threads stuck in socket reads or JDBC calls.

## Q58. An API receives 100 records, but its executor has eight worker threads. How would you process every record and return only after all required work completes?

Eight threads can easily handle 100 tasks: the executor's **queue** holds the rest, and the workers process them **eight at a time**. The design questions are: **wait for all**, **collect results and failures**, and **don't wait forever**.

### Approach 1: CompletableFuture + allOf

```java
public BatchResult process(List<Record> records) {
    List<CompletableFuture<RecordResult>> futures = records.stream()
        .map(r -> CompletableFuture
            .supplyAsync(() -> processOne(r), recordPool)           // the 8-thread pool
            .exceptionally(ex -> RecordResult.failed(r.id(), ex)))  // keep going on failure
        .toList();

    CompletableFuture.allOf(futures.toArray(new CompletableFuture[0]))
        .orTimeout(30, TimeUnit.SECONDS)                             // overall limit
        .join();

    List<RecordResult> results = futures.stream().map(CompletableFuture::join).toList();
    return BatchResult.of(results);          // e.g. 97 succeeded, 3 failed with reasons
}
```

### Approach 2: invokeAll

```java
List<Callable<RecordResult>> tasks = records.stream()
    .<Callable<RecordResult>>map(r -> () -> processOne(r))
    .toList();

List<Future<RecordResult>> futures = recordPool.invokeAll(tasks, 30, TimeUnit.SECONDS);
// invokeAll waits for all; unfinished tasks are cancelled at the timeout
for (Future<RecordResult> f : futures) {
    try { results.add(f.get()); }
    catch (ExecutionException | CancellationException e) {
        results.add(RecordResult.failed(e));
    }
}
```

### Design points to mention

- **Bounded queue large enough** for the batch (100 here), or the rejection policy decides what happens to extra tasks.
- **Per-record error handling:** one bad record shouldn't fail the whole request, unless the business rule says "all or nothing" (then use a transaction or a compensation step).
- **Timeouts:** an overall deadline plus timeouts on each I/O call.
- **Don't block the request thread on the common pool**; use a dedicated pool, sized for the downstream system.
- **Response:** report successes and failures per record (for example, HTTP 207-style results), or if processing takes long, return **202 Accepted** with a job ID and process asynchronously.
- **Idempotency** for retries of failed records.
- **Many concurrent API calls** of this kind share the 8 threads: consider a semaphore per request or a separate pool to avoid one large batch starving others.
- **Java 21+:** a virtual thread per record plus a `Semaphore(8)` gives the same limit with simpler code; **structured concurrency** makes "wait for all, cancel on failure" explicit.

## Q59. Five downstream API calls must complete within a two-second overall deadline. How would you coordinate them and handle partial failures?

### Steps

1. **Start all five in parallel** (not one after another: 5 x 600 ms would be 3 s).
2. Give **each call its own timeout** (shorter than 2 s) and a **fallback**.
3. Apply an **overall deadline** of 2 s to the combined result.
4. Decide which calls are **required** and which are **optional**.

```java
record Section<T>(String name, T value, boolean ok) { }

<T> CompletableFuture<Section<T>> call(String name, Supplier<T> s, T fallback) {
    return CompletableFuture.supplyAsync(s, ioPool)
        .orTimeout(1500, TimeUnit.MILLISECONDS)                    // per-call limit
        .thenApply(v -> new Section<>(name, v, true))
        .exceptionally(ex -> {
            log.warn("{} failed: {}", name, ex.toString());
            return new Section<>(name, fallback, false);           // partial failure
        });
}

public ProductPage buildPage(String sku) {
    var product = call("product", () -> catalog.get(sku), null);    // required
    var price   = call("price",   () -> pricing.get(sku), null);    // required
    var stock   = call("stock",   () -> inventory.get(sku), Stock.UNKNOWN);
    var reviews = call("reviews", () -> reviewsApi.get(sku), List.of());
    var recs    = call("recs",    () -> recommender.get(sku), List.of());

    CompletableFuture.allOf(product, price, stock, reviews, recs)
        .completeOnTimeout(null, 2, TimeUnit.SECONDS)               // overall deadline
        .join();

    // Anything not finished by now gets its fallback
    var p = product.getNow(new Section<>("product", null, false));
    var pr = price.getNow(new Section<>("price", null, false));
    if (!p.ok() || !pr.ok()) {
        throw new ServiceUnavailableException("Required data missing for " + sku);
    }
    return new ProductPage(p.value(), pr.value(),
        stock.getNow(new Section<>("stock", Stock.UNKNOWN, false)).value(),
        reviews.getNow(new Section<>("reviews", List.of(), false)).value(),
        recs.getNow(new Section<>("recs", List.of(), false)).value());
}
```

### Handling partial failures

| Call type | On failure or timeout |
|---|---|
| **Required** (product, price) | Fail the request with a clear error (503), or serve **cached** data if acceptable |
| **Optional** (reviews, recommendations) | Return the page **without** that section, an empty list, or cached data |

### Lead-level points

- **Timeouts at the I/O level** (HTTP client timeouts) so late calls really stop using threads; `orTimeout` alone doesn't cancel the work.
- **Deadline propagation:** pass the remaining time to downstream services (for example, in a header) so they don't keep working after the caller gave up.
- **Circuit breakers** (Resilience4j) on each dependency: a failing service is skipped quickly instead of using up the 2 s every time.
- **Retries** only if they fit inside the remaining budget, and only for idempotent calls.
- **Observability:** record per-dependency latency, timeout and fallback counts; tell the client when data is partial (a flag in the response).
- **Java 21+ alternative:** virtual threads with **structured concurrency** (`StructuredTaskScope`, preview in Java 21) to fork the calls, join with a deadline, and cancel the unfinished ones automatically.

## Q60. What happens when a thread is interrupted but the code ignores the interruption? How should cancellation-aware code behave?

### What interruption is

`thread.interrupt()` doesn't stop a thread. It only **sets a flag** that asks the thread to stop. The thread must **cooperate**:

- Blocking methods (`sleep`, `wait`, `join`, `BlockingQueue.take`, `Future.get`, `lockInterruptibly`) **throw `InterruptedException`** and **clear the flag**.
- Code that is running normally must **check** `Thread.currentThread().isInterrupted()`.

### What happens if it's ignored

```java
// BAD: swallows the interrupt
while (true) {
    try {
        Task t = queue.take();
        process(t);
    } catch (InterruptedException e) {
        // ignored: the flag is now cleared, and the loop continues forever
    }
}
```

- `shutdownNow()` and `future.cancel(true)` **can't stop** the task. The application **hangs on shutdown** until Kubernetes kills it, possibly mid-transaction.
- Code higher up the stack (which may also want to stop) never learns about the interruption.
- Timeouts built on cancellation don't free threads; the pool fills with "zombie" tasks.

### How cancellation-aware code should behave

**1. Either propagate `InterruptedException`** (declare `throws InterruptedException`):

```java
void processAll() throws InterruptedException {
    while (true) {
        process(queue.take());        // let it propagate: the caller decides
    }
}
```

**2. Or, if you can't throw it (for example, in `Runnable.run()`), restore the flag and exit:**

```java
public void run() {
    try {
        while (!Thread.currentThread().isInterrupted()) {
            Task t = queue.poll(1, TimeUnit.SECONDS);
            if (t != null) process(t);
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();     // restore the flag
    } finally {
        cleanup();                              // release resources, leave data consistent
    }
}
```

**3. Long CPU loops should check the flag** periodically:

```java
for (Row row : millionRows) {
    if (Thread.currentThread().isInterrupted()) {
        throw new CancellationException("Import cancelled");
    }
    importRow(row);
}
```

### Further points

- **Never swallow** `InterruptedException` silently. If you really must continue, at least restore the flag.
- Some blocking I/O (classic `java.io` socket reads, JDBC) **doesn't respond to interrupts**; use timeouts on those calls, or close the resource to unblock them.
- Stop at **safe points** (between records, between transactions), so the data stays consistent.
- `CompletableFuture.cancel(true)` **doesn't interrupt** the running task; `FutureTask.cancel(true)` does.

## Q61. A thread acquires a ReentrantLock and throws an exception before unlocking it. What happens, and how should the code be structured?

### What happens

Unlike `synchronized`, a `ReentrantLock` is **not released automatically**. If an exception skips `unlock()`:

- The lock stays **held by that thread forever** (or until it calls `unlock()`, which it won't).
- **Every other thread** that calls `lock()` waits **forever**: the feature (or the whole application) hangs.
- In a thread pool, the worker thread goes back to the pool **still holding the lock**. Later it may even enter the lock again (it's reentrant), hiding the problem further.
- Thread dumps show many threads **WAITING (parking)** on the same `ReentrantLock$NonfairSync`, with an owner thread that's idle somewhere else.

```java
// BAD
lock.lock();
updateBalance(account, amount);     // throws InsufficientFundsException
lock.unlock();                      // never runs: lock leaked
```

### Correct structure: lock, then try/finally

```java
lock.lock();                        // outside the try
try {
    updateBalance(account, amount);
} finally {
    lock.unlock();                  // always runs
}
```

**Why `lock()` goes before `try`:** if `lock()` itself failed (for example, `lockInterruptibly()` throws `InterruptedException`), the `finally` would call `unlock()` on a lock we don't hold, throwing `IllegalMonitorStateException` and hiding the original error.

With `tryLock`:

```java
if (lock.tryLock(1, TimeUnit.SECONDS)) {
    try {
        updateBalance(account, amount);
    } finally {
        lock.unlock();
    }
} else {
    throw new BusyException("Account is busy");
}
```

### Also keep data consistent

The lock is released, but the **protected data** may be **half updated** when the exception happened. Validate first and make changes at the end, or roll back in a `catch` block, so that the invariant holds when other threads enter.

**Tip:** static analysis tools (SonarQube, SpotBugs, IntelliJ inspections) flag `lock()` calls without a matching `unlock()` in `finally`.

## Q62. Why does double-checked locking require volatile?

### The pattern

Lazy initialization that avoids locking after the object is created:

```java
public class ConfigHolder {
    private static volatile Config instance;        // volatile is essential

    public static Config get() {
        Config result = instance;                   // 1st check, no lock
        if (result == null) {
            synchronized (ConfigHolder.class) {
                result = instance;                  // 2nd check, with lock
                if (result == null) {
                    instance = result = new Config();
                }
            }
        }
        return result;
    }
}
```

### Why volatile is needed

`instance = new Config()` is not a single step. It is roughly:

1. Allocate memory.
2. Run the constructor (set the fields).
3. Write the reference into `instance`.

Without `volatile`, the compiler or CPU may **reorder** steps 2 and 3. Then:

- Thread A has done step 3 (`instance` is not null) but not finished step 2.
- Thread B does the **first check without the lock**, sees `instance != null`, and **returns a half-constructed object** (fields still 0 or null).

Thread B never takes the lock, so the lock doesn't give it any happens-before guarantee.

**With `volatile`:** the write to `instance` happens-before any read that sees it, so all constructor writes are visible first. (This works correctly since Java 5's memory model.)

The local variable `result` is an optimisation: it reads the volatile field only once in the common path.

### Simpler alternatives (often better)

```java
// Holder class idiom: lazy and thread-safe thanks to class initialization rules
public class ConfigHolder {
    private static class Holder { static final Config INSTANCE = new Config(); }
    public static Config get() { return Holder.INSTANCE; }
}

// Enum singleton
public enum AppConfig { INSTANCE; }
```

In Spring applications, let the **container** manage singletons instead.

## Q63. How can ThreadLocal cause memory retention or leak data between tasks in a thread pool? How would you prevent this?

### Why pools make ThreadLocal dangerous

A `ThreadLocal` value lives **as long as the thread**. In a thread pool, threads **live for the whole application lifetime** and run **many different tasks**.

### Problem 1: data leaking between tasks (security bug)

```java
static final ThreadLocal<String> CURRENT_USER = new ThreadLocal<>();

// Request 1 (user "alice") on thread http-nio-1
CURRENT_USER.set("alice");
handle();                     // forgot to remove()

// Request 2 (anonymous) later reuses thread http-nio-1
String user = CURRENT_USER.get();    // "alice"! request 2 acts as alice
```

The next task on that thread sees **someone else's tenant, user, or transaction**: wrong data, wrong permissions, or audit records with the wrong user.

### Problem 2: memory retention

- Each thread holds a `ThreadLocalMap`. The **key** is a weak reference to the `ThreadLocal`, but the **value is a strong reference**. Values stay reachable as long as the thread lives.
- Large values (caches, big buffers, request objects) stay in memory for every pool thread.
- **Classloader leaks** in app servers: a value whose class comes from a web app keeps the **whole classloader** (all classes, static data) alive after redeployment, eventually causing `OutOfMemoryError: Metaspace`.

### Prevention

**1. Always `remove()` in `finally`:**

```java
try {
    CURRENT_USER.set(userFrom(request));
    chain.doFilter(request, response);
} finally {
    CURRENT_USER.remove();
}
```

**2. Set and clear in one central place** (a servlet filter, an interceptor, a task wrapper), not scattered in business code.

**3. Wrap tasks submitted to executors** so context is set **and cleared** around each task:

```java
class ContextAwareExecutor implements Executor {
    private final Executor delegate;
    ContextAwareExecutor(Executor delegate) { this.delegate = delegate; }

    public void execute(Runnable task) {
        String user = CURRENT_USER.get();            // capture on submitting thread
        delegate.execute(() -> {
            CURRENT_USER.set(user);
            try { task.run(); }
            finally { CURRENT_USER.remove(); }       // clean up on the worker
        });
    }
}
```

Spring's `TaskDecorator`, and Micrometer's context propagation library, do the same for MDC and security context.

**4. Keep values small**, and avoid storing large caches in ThreadLocals.

**5. Java 21+:** **Scoped Values** (preview, finalised in Java 25) bind an immutable value for a well-defined scope and are cleared automatically when the scope ends; they also work better with virtual threads.

## Q64. What is false sharing, and how can it affect otherwise independent concurrent operations?

### Background: cache lines

CPUs don't load single variables into their caches; they load **cache lines**, usually **64 bytes**. When one core **writes** to a cache line, the copies of that line in **other cores' caches are invalidated**, and they must reload it.

### False sharing

Two threads update **different variables** that happen to sit **in the same cache line**. Logically they share nothing, but every write by one thread invalidates the other core's cache line. The line keeps bouncing between cores, and both threads run **much slower**, sometimes several times slower.

```java
class Counters {
    volatile long requestsA;     // updated only by thread A
    volatile long requestsB;     // updated only by thread B
}   // both fields are likely in the same 64-byte line: constant invalidation
```

### Example of the effect

Two threads each increment their own counter 100 million times. With the fields next to each other, it can take several times longer than with the fields on separate cache lines, even though there's no lock and no logical sharing.

### Fixes

**1. Padding** so the hot fields are on different cache lines:

```java
class PaddedCounter {
    volatile long value;
    // 56 bytes of padding (fragile: JVM may reorder fields)
    long p1, p2, p3, p4, p5, p6, p7;
}
```

**2. `@jdk.internal.vm.annotation.Contended`** (used inside the JDK; for application code it needs `--add-exports` and `-XX:-RestrictContended`).

**3. Use JDK classes that already handle it:** **`LongAdder`** / `LongAccumulator` (cells are padded with `@Contended`), `ConcurrentHashMap`'s counter cells, `ForkJoinPool`'s work queues.

**4. Design:** give each thread its **own local accumulator** and combine results at the end (as parallel streams and fork/join do).

### When it matters

Only in **very hot code paths** with heavy writes from multiple cores: metrics counters, queues, ring buffers (the LMAX Disruptor is known for padding against it), high-frequency trading. Find it with profilers that show cache misses (Linux `perf c2c`, async-profiler, Intel VTune). For typical business applications, it rarely matters.

## Q65. What does lock-free programming mean? How does it differ from merely avoiding an explicit synchronized block?

### Definitions

- **Lock-free:** an algorithm where, even if some threads are delayed or suspended, **at least one thread always makes progress**. It is usually built on **CAS** (Q28): threads that lose a race **retry** instead of blocking.
- **Wait-free** (stronger): **every** thread finishes its operation in a bounded number of steps.
- **Blocking** (locks): if the thread holding the lock is suspended (for example, by the OS or a long GC), **everyone waiting on it stops**.

### Example: a lock-free stack (Treiber stack)

```java
class LockFreeStack<T> {
    private record Node<T>(T value, Node<T> next) { }
    private final AtomicReference<Node<T>> top = new AtomicReference<>();

    public void push(T value) {
        Node<T> oldTop, newTop;
        do {
            oldTop = top.get();
            newTop = new Node<>(value, oldTop);
        } while (!top.compareAndSet(oldTop, newTop));  // retry if someone else changed top
    }

    public T pop() {
        Node<T> oldTop;
        do {
            oldTop = top.get();
            if (oldTop == null) return null;
        } while (!top.compareAndSet(oldTop, oldTop.next()));
        return oldTop.value();
    }
}
```

### Why "no `synchronized` keyword" isn't the same thing

Code without a `synchronized` block can still be **blocking**:

- `ReentrantLock`, `Semaphore`, `BlockingQueue.put()`: no `synchronized` keyword, but they **block** threads.
- `Collections.synchronizedMap` hides locks inside its methods.
- **Spin-locks** written with an `AtomicBoolean` (`while (!flag.compareAndSet(false, true)) {}`) are **still locks**: if the holder is descheduled, everyone else spins uselessly. Not lock-free.
- And code with **no coordination at all** isn't lock-free either; it's simply **not thread-safe**.

Lock-free is a **progress guarantee**, not a syntax choice.

### Trade-offs

| Benefits | Costs |
|---|---|
| No deadlocks, no priority inversion | **Very hard to design correctly** (ABA problem, memory ordering) |
| Good scalability with moderate contention | Retry loops waste CPU under heavy contention |
| No context switches | Only simple structures are practical |

**Practical advice:** don't write your own; use the JDK's: `AtomicXxx`, `LongAdder`, `ConcurrentLinkedQueue`, `ConcurrentHashMap` (mostly lock-free reads), `ConcurrentSkipListMap`, or libraries like JCTools and the LMAX Disruptor.

## Q66. How would you implement a thread-safe in-memory cache while keeping contention low?

### Simple, low-contention version with ConcurrentHashMap

```java
public class PriceCache {
    private record Entry(Price price, long expiresAt) { }

    private final ConcurrentHashMap<String, Entry> map = new ConcurrentHashMap<>();
    private final PriceClient client;
    private final long ttlMillis;

    public PriceCache(PriceClient client, Duration ttl) {
        this.client = client;
        this.ttlMillis = ttl.toMillis();
    }

    public Price get(String sku) {
        Entry e = map.get(sku);                                 // lock-free read
        long now = System.currentTimeMillis();
        if (e != null && e.expiresAt() > now) return e.price();

        return map.compute(sku, (k, old) ->                     // only this key is locked
            (old != null && old.expiresAt() > now)
                ? old  // another thread refreshed it
                : new Entry(client.fetch(k), now + ttlMillis)
        ).price();
    }
}
```

### Why contention stays low

- **Reads don't lock** (`ConcurrentHashMap.get`), and most cache traffic is reads.
- **Writes lock only one bin**, so different keys update in parallel.
- **One load per key (no "cache stampede"):** `compute`/`computeIfAbsent` make concurrent callers for the same missing key wait for **a single load** instead of all calling the backend.
- **Immutable entries** (a record), so readers never see half-updated values.

### Caution about compute

The loader runs **while holding that bin's lock**. A **slow** loader blocks other updates to keys in the same bin, and it **must not** modify the same map (that can deadlock or throw). For slow loaders, store a **future** instead:

```java
private final ConcurrentHashMap<String, CompletableFuture<Price>> futures =
    new ConcurrentHashMap<>();

CompletableFuture<Price> getAsync(String sku) {
    return futures.computeIfAbsent(sku,
        k -> CompletableFuture.supplyAsync(() -> client.fetch(k), ioPool));
}   // the lock is held only to insert the future; the slow fetch runs outside
```

(Remove failed futures so errors aren't cached forever.)

### What a production cache also needs

- **Size limit and eviction** (LRU / LFU), otherwise memory grows without bound.
- **Expiry** (TTL), and **refresh-ahead** for hot keys.
- **Statistics:** hit rate, evictions, load time.

### Recommendation: use Caffeine

```java
LoadingCache<String, Price> cache = Caffeine.newBuilder()
    .maximumSize(100_000)
    .expireAfterWrite(Duration.ofMinutes(5))
    .refreshAfterWrite(Duration.ofMinutes(1))        // refresh in the background
    .recordStats()
    .build(client::fetch);

Price p = cache.get("SKU-1");
```

**Caffeine** is the standard high-performance Java cache (used by Spring Cache): lock-free reads, near-optimal eviction (W-TinyLFU), per-key loading, async refresh. Write your own only for very simple needs.

**Multi-instance note:** an in-memory cache is **per JVM**. With several pods, decide whether stale data between instances is acceptable, or use Redis or invalidation messages.

## Q67. How would you choose between a bounded platform-thread pool, virtual threads, and CompletableFuture composition for a workload?

### Quick comparison

| | Bounded platform-thread pool | Virtual threads (Java 21+) | CompletableFuture composition |
|---|---|---|---|
| Best for | **CPU-bound** work; limiting concurrency by design | **Many blocking I/O tasks** (thousands+) | **Orchestrating** several async steps: parallel calls, combining, fallbacks |
| Code style | Simple blocking code | Simple blocking code | Callback/pipeline style |
| Scalability for I/O | Limited by pool size (hundreds) | Very high (millions possible) | High if the underlying calls are non-blocking; otherwise limited by its executor |
| Built-in limit | **Yes** (pool size, queue) | **No**: you add semaphores/bulkheads | Depends on the executor |
| Debugging | Easy stack traces | Easy stack traces | Harder (stack traces split across stages) |
| Main risks | Too small = queueing; too big = overhead | Pinning (Java 21-23), ThreadLocal memory, overloading downstream systems | Blocking the common pool, lost exceptions, complex chains |

### Decision guide

**1. Is the work CPU-heavy?** Use a **bounded platform pool** of about the number of cores (or parallel streams / fork-join). Virtual threads don't add CPU.

**2. Is it mostly waiting on I/O with high concurrency** (a REST service calling DBs and APIs)? On Java 21+, use **virtual threads** with plain blocking code, plus **semaphores/connection pools** to protect dependencies. On older Java: a bounded I/O pool sized for the downstream capacity.

**3. Do you need to coordinate several independent operations** (call 5 services in parallel, combine, apply timeouts and fallbacks)? Use **`CompletableFuture`** (with a dedicated or virtual-thread executor), or **structured concurrency** where the team accepts preview APIs.

**4. Do you need a hard limit by design** (for example, only 4 concurrent report generations because each uses 1 GB)? A **bounded pool** expresses that clearly.

### They combine well

```java
ExecutorService vexec = Executors.newVirtualThreadPerTaskExecutor();
CompletableFuture<Price> p = CompletableFuture.supplyAsync(() -> pricing.get(sku), vexec);
CompletableFuture<Stock> s = CompletableFuture.supplyAsync(() -> inventory.get(sku), vexec);
ProductView view = p.thenCombine(s, ProductView::new).orTimeout(2, TimeUnit.SECONDS).join();
```

Virtual threads run the blocking calls cheaply; `CompletableFuture` handles composition and timeouts.

**Lead-level point:** the choice is also about **team skills and maintainability**. Virtual threads let teams keep simple, readable, debuggable code; heavy reactive or callback chains have a real maintenance cost.

## Q68. After adopting virtual threads, how would you limit access to scarce resources such as database connections or external APIs?

### Why this becomes important

With platform-thread pools, a pool of 200 threads **accidentally** limited concurrency: at most 200 calls to the DB at once. With virtual threads, **10,000 concurrent requests mean 10,000 concurrent attempts** to reach the database or partner API. The scarce resource becomes the bottleneck, or gets overloaded.

**Rule:** don't pool virtual threads to limit concurrency; **limit access to the resource itself**.

### Tools

**1. Semaphore around the resource:**

```java
@Component
class PartnerApiClient {
    // the partner allows 25 concurrent calls
    private final Semaphore permits = new Semaphore(25);

    Quote quote(String sku) throws InterruptedException {
        if (!permits.tryAcquire(300, TimeUnit.MILLISECONDS)) {
            throw new TooManyRequestsException("Partner API busy");    // fail fast, 429/503
        }
        try {
            return http.getQuote(sku);
        } finally {
            permits.release();
        }
    }
}
```

A virtual thread waiting on a semaphore **unmounts**, so waiting is cheap.

**2. Connection pools (HikariCP):** the pool size **is** the DB limit. Set `maximumPoolSize` to what the database can handle, and a short `connectionTimeout` (for example, 1-2 s), so requests fail quickly instead of piling up.

**3. Bulkheads** (Resilience4j `Bulkhead`): the same as a semaphore, plus metrics and configuration.

**4. Rate limiters** when the limit is **per second** (for example, "100 requests/second" in the partner's contract), not concurrency.

**5. Admission control at the edge:** limit the total number of in-flight requests in the server (or at the API gateway), so the system **sheds load** gracefully instead of building huge internal waiting lines.

**6. Circuit breakers:** stop calling a dependency that is failing or very slow.

### Other things to check

- **Timeouts everywhere:** waiting virtual threads are cheap, but waiting **requests** still use memory and frustrate users.
- **Memory:** each in-flight request holds its objects; 50,000 waiting requests can still exhaust the heap.
- **Metrics:** semaphore wait time and rejections, Hikari's `pending` connections, downstream latency.
- **Pinning** (Java 21-23): the JDBC driver and pool should be versions that don't block inside `synchronized`.

## Q69. Adding a synchronized block causes a major throughput drop. How would you identify the bottleneck and reduce contention?

### Step 1: confirm it's lock contention

- **Symptoms:** throughput drops, latency rises, but **CPU is not high** (threads wait instead of working).
- **Thread dumps** (`jcmd <pid> Thread.print`, 3-5 dumps a few seconds apart): many threads **BLOCKED**, "waiting to lock <0x000000071ab2c3d8>", all on the **same object**, and one thread "locked <0x000000071ab2c3d8>" showing **what it's doing while holding the lock**.
- **JFR:** the **`jdk.JavaMonitorEnter`** event shows which monitors threads wait on, for how long, with stack traces (in JDK Mission Control: "Lock Instances").
- **async-profiler** in lock mode (`-e lock`) shows the contended locks as a flame graph.

### Step 2: find out why the lock is hot

- **What is inside the block?** I/O, remote calls, logging, DB access, big loops while holding the lock are the most common causes.
- **How wide is the lock?** One lock for everything (a `synchronized` service method in a Spring singleton) makes **every request** wait in line.
- **How often is it taken?** A lock in a hot path (every request, every message).

### Step 3: reduce contention

| Technique | Example |
|---|---|
| **Move slow work outside the lock** | Compute and call APIs first; lock only to update shared state |
| **Shrink the critical section** | Synchronized block on a few lines instead of the whole method |
| **Finer-grained locks** | Lock per account / per key instead of one global lock; lock striping |
| **Concurrent data structures** | `ConcurrentHashMap`, `LongAdder`, `ConcurrentLinkedQueue` instead of locked `HashMap`/counters |
| **Immutability / copy-on-write** | Readers use an immutable snapshot; writers swap it with `AtomicReference` |
| **Read/write separation** | `ReadWriteLock` or `StampedLock` for read-mostly data |
| **Avoid sharing** | Per-thread state, partitioning work by key |
| **Remove the need for the lock** | Make the bean stateless; let the DB handle consistency (constraints, optimistic locking) |

```java
// Before: everything serialised, including the remote call
public synchronized Receipt pay(Order o) {
    Receipt r = gateway.charge(o);       // 300 ms remote call while holding the lock
    totals.add(o.amount());
    return r;
}

// After: no lock around I/O; counter is lock-free
private final LongAdder totalCents = new LongAdder();

public Receipt pay(Order o) {
    Receipt r = gateway.charge(o);
    totalCents.add(o.amountCents());
    return r;
}
```

### Step 4: verify

Load test before and after, compare throughput, p99 latency, and the JFR lock statistics. Also check that **correctness** still holds (the lock was probably added for a reason; write a concurrent test).

## Q70. Increasing a thread pool from 50 to 500 threads makes the application slower. What possible causes would you investigate?

More threads only help if threads were **waiting** and the work **can** run in parallel. Possible causes when it gets worse:

### 1. The real bottleneck is a shared resource

- **DB connection pool** is still 20: 480 threads now wait for a connection, adding latency and timeouts.
- The **database itself** is overloaded by more concurrent queries (more lock contention, more disk I/O).
- A **downstream API** is rate-limited or slowed down by the extra load.
- **How to check:** Hikari metrics (`hikaricp.connections.pending`), DB metrics (active sessions, lock waits), downstream latency.

### 2. CPU-bound work

If tasks use CPU, 500 threads on 8 cores just **fight for CPU**: more **context switching**, cache misses, and longer time for each task.

- **How to check:** CPU usage near 100%, high **context switch** rate (`vmstat`, `pidstat -w`), high run-queue length.

### 3. Lock contention

More threads competing for the same `synchronized` block or lock: longer queues, and the overhead of parking and waking threads.

- **How to check:** thread dumps with many BLOCKED/WAITING threads on the same lock; JFR monitor events.

### 4. Memory and GC pressure

- Each thread has a **stack** (about 1 MB reserved) and **holds its in-flight objects**: 10x threads means up to 10x live data, so **more frequent and longer GCs**.
- More threads also means more **GC root scanning**.
- **How to check:** GC logs (pause times, frequency), heap after GC, RSS of the container, `OutOfMemoryError: unable to create native thread`.

### 5. Container limits

The pod may have only **1-2 CPUs** (CPU quota): 500 threads get **CPU-throttled** by the cgroup.

- **How to check:** `container_cpu_cfs_throttled_seconds_total` metric.

### 6. Shared caches, false sharing and other hardware effects

More threads cause more cache-line bouncing for shared counters and data.

### What to do

- **Measure where time goes** (JFR, async-profiler in wall-clock mode, APM traces).
- Size the pool to the **bottleneck** (Q56): for example, near the DB pool size for DB-bound work.
- Fix the bottleneck itself: query optimisation, caching, batching, more DB capacity.
- Separate pools for different kinds of work; use semaphores for shared resources.
- For I/O-heavy work on Java 21+, consider **virtual threads**, but still limit access to the bottleneck resource.

## Q71. An executor's queue keeps growing while CPU usage remains low. How would you distinguish blocked workers, downstream bottlenecks, and pool-configuration issues?

**Low CPU + growing queue** means tasks are **not being processed fast enough**, but not because the CPU is busy. Workers are **waiting** for something, or there are **too few** of them.

### Step 1: collect evidence

- **Executor metrics:** `activeCount`, `poolSize`, `corePoolSize`/`maxPoolSize`, `queue.size()`, completed tasks per second.
- **Thread dumps** of the worker threads (named threads make this easy: `order-worker-*`), 3-5 dumps a few seconds apart.
- **Downstream metrics:** DB and HTTP client latency, connection-pool waits, error rates.

### Step 2: interpret

| What you see | Diagnosis |
|---|---|
| All workers active; stacks show **`socketRead`, JDBC `executeQuery`, HTTP client calls**; downstream latency is high | **Downstream bottleneck**: workers wait on a slow DB or API |
| Workers **WAITING on `HikariPool.getConnection`** | **Connection-pool exhaustion**: too few DB connections for the worker count, or connections held too long (leak, long transactions) |
| Workers **BLOCKED / WAITING on a lock** held by one thread | **Blocked workers / lock contention**, or a **deadlock** (`jstack` reports "Found one Java-level deadlock") |
| Workers waiting on `Future.get()` for tasks **in the same pool** | **Self-deadlock / thread starvation**: tasks wait for subtasks that can't run because all threads are busy waiting |
| Only **core-size** threads running (for example, 10), `maxPoolSize` 100 never reached, **unbounded queue** | **Pool configuration**: the pool never grows past core with an unbounded queue (Q43) |
| Few workers, mostly **idle (waiting on `queue.take`)** while queue grows | Unusual: check whether tasks go to a **different executor** than you think, or a paused/broken consumer |
| Workers sleeping (`Thread.sleep` in retry back-off) | Aggressive **retry logic** holding threads |

### Step 3: fix according to the cause

- **Downstream bottleneck:** timeouts, circuit breakers, caching, batching, ask for more downstream capacity; **don't just add threads** (it makes the downstream worse).
- **Connection pool:** fix leaks, shorten transactions (no remote calls inside `@Transactional`), size the pool to match the workers.
- **Lock contention / deadlock:** see Q69 and Q74.
- **Self-deadlock:** never block a pool's thread waiting for a task in the **same** pool; use separate pools or compose asynchronously.
- **Configuration:** bounded queue with sensible core/max sizes, `allowCoreThreadTimeOut` if needed, and alerts on queue size.
- **In all cases:** a **bounded queue** with a rejection policy so the backlog can't grow until `OutOfMemoryError`.

## Q72. A submitted task never appears to run, and no error is logged. How would you investigate rejection, queuing, task dependencies, and hidden exceptions?

Work through the possibilities systematically. Add **logging at the start of the task** first, so you know whether it ever started.

### 1. Hidden exception (the most common cause)

The task **did run**, but failed immediately, and the exception was **stored in the `Future`** returned by `submit()` that nobody calls `get()` on (Q46). The same happens with `CompletableFuture` chains with no error handling.

- **Check:** wrap the task body in try/catch with logging; inspect the Future (`future.isDone()`, `future.state()` in Java 19+).
- **Fix:** log inside tasks, use `execute()` with an `UncaughtExceptionHandler`, override `afterExecute`, end `CompletableFuture` chains with `whenComplete`/`exceptionally`.

### 2. Rejection that was swallowed

- `DiscardPolicy` / `DiscardOldestPolicy` drop tasks **silently**.
- `AbortPolicy` throws `RejectedExecutionException` to the **submitter**, which may be catching and ignoring it (for example, inside an `@Async` method or a `catch (Exception e) {}` block).
- Submitting **after `shutdown()`** also rejects tasks.
- **Check:** the configured rejection handler; add a custom handler that logs and counts; check whether the executor was shut down (`isShutdown()`).

### 3. The task is still queued

- All workers are busy with **long-running or stuck tasks**, so the task waits in the queue, possibly forever.
- **Check:** queue size and contents (`executor.getQueue()`), active count; **thread dump** to see what the workers are doing.
- With a **single-thread executor**, one stuck task blocks **everything** behind it.

### 4. Task dependencies and starvation deadlock

- The task waits for another task that **can't run** because all threads are taken by tasks waiting for it.
- A `CompletableFuture` stage **never runs** because the stage it depends on **never completes** (a future nobody completes, an `allOf` waiting on a hung call).
- **Check:** thread dumps for workers waiting on `Future.get()`/`join()`; inspect the dependency chain; add timeouts (`orTimeout`) so hangs become visible errors.

### 5. Scheduling and configuration mistakes

- `ScheduledExecutorService`: a **periodic task that throws once is silently cancelled**; all future runs are suppressed.
- Wrong delay units, or a scheduler that never started.
- Spring `@Async` / `@Scheduled` not working: missing `@EnableAsync`, calling the method **from the same class** (bypasses the proxy), or the method isn't public.
- The task went to a **different executor** than expected (for example, the common pool).

### Tools

- Thread dumps (`jcmd <pid> Thread.print`), executor metrics (Micrometer), JFR, a debugger in a lower environment, and distributed tracing to see where the request stopped.

### Prevention

Named threads, bounded queues with **logging rejection handlers**, error handling in every task, **timeouts** on every wait, and **alerts** on queue size and rejected-task counts.

## Q73. A thread dump shows hundreds of BLOCKED threads. What can you conclude, and what additional evidence would you need?

### What BLOCKED means

**BLOCKED** = waiting to **enter a `synchronized` block or method** whose monitor another thread holds. (Threads waiting on `ReentrantLock` show as WAITING/parking, not BLOCKED.)

### What you can conclude

- There is **monitor contention**: many threads want the same lock(s).
- Throughput is limited by that critical section: requests **queue up behind one lock**.

### What you can't conclude yet

- **Whether it's a deadlock** or just a slow lock holder.
- **Why** the lock holder is slow.
- **Whether it's permanent** or a short burst captured at an unlucky moment.

### Additional evidence needed

**1. Which lock?** Group the BLOCKED threads by "waiting to lock <0x...>". Usually most wait on **one or a few** objects.

**2. Who holds it, and what is it doing?** Find the thread that shows "**locked <0x...>**" for that address and read its stack:

- Doing **I/O** (socket read, JDBC, file write, logging to a slow appender) while holding the lock?
- **Waiting for another lock**? Then check for a **deadlock** (`jstack`/`jcmd` print "Found one Java-level deadlock" automatically).
- Running a **long computation**?
- **GC or safepoint** pauses (check GC logs) can make everyone appear stuck.

**3. Several dumps over time** (for example, 5 dumps, 5 seconds apart):

- **Same holder, same stack** every time: stuck (deadlock, hung I/O without timeout).
- **Different holders** each time: heavy contention on a hot lock, but progress is happening.

**4. Correlation with metrics:** CPU, latency, GC, DB/downstream latency at the same time.

**5. Code location:** which class and method own the lock (for example, a `synchronized` method in a Spring singleton, `Hashtable`, a legacy logging appender, a synchronized `SimpleDateFormat` wrapper).

### Tools

`jcmd <pid> Thread.print -l` (includes `java.util.concurrent` lock owners), **fastThread.io** or **IBM TMDA** for analysing dumps, **JFR** `jdk.JavaMonitorEnter` events, and APM tools.

### Typical fixes

Remove I/O from the critical section, shrink or split the lock, replace shared synchronized structures with concurrent ones, add timeouts to calls made under locks, and fix deadlocks with consistent lock ordering.

## Q74. How would you detect a production deadlock and change the locking design to prevent recurrence?

### Detecting it

**Symptoms:** some requests or jobs **hang forever**, thread count or queue size keeps growing, **CPU is low**, health checks may still pass.

**1. Thread dump** (`jcmd <pid> Thread.print` or `jstack <pid>`): the JVM **detects deadlocks** in both `synchronized` monitors and `java.util.concurrent` locks and prints them at the end:

```text
Found one Java-level deadlock:
=============================
"transfer-worker-3":
  waiting to lock monitor 0x00007f... (object 0x000000071a..., a com.bank.Account),
  which is held by "transfer-worker-7"
"transfer-worker-7":
  waiting to lock monitor 0x00007f... (object 0x000000071b..., a com.bank.Account),
  which is held by "transfer-worker-3"
```

**2. Programmatic detection** for automatic alerts:

```java
ThreadMXBean mx = ManagementFactory.getThreadMXBean();
long[] ids = mx.findDeadlockedThreads();          // monitors and ownable synchronizers
if (ids != null) {
    for (ThreadInfo info : mx.getThreadInfo(ids, true, true)) {
        log.error("Deadlock: {}", info);
    }
    alerting.raise("JVM deadlock detected");
}
```

Run this from a scheduled health check and **capture a thread dump** automatically.

**3. Database deadlocks** are separate: the DB detects them and aborts one transaction (for example, PostgreSQL "deadlock detected", MySQL error 1213). Check DB logs as well.

**Recovery:** a deadlocked JVM usually needs a **restart**. Capture the thread dump **before** restarting.

### Preventing it: redesign the locking

**1. Consistent global lock order** (the most common fix): always acquire locks in the same order, for example by account ID.

```java
void transfer(Account a, Account b, long amt) {
    Account first  = a.id() < b.id() ? a : b;
    Account second = first == a ? b : a;
    synchronized (first) {
        synchronized (second) {
            a.debit(amt);
            b.credit(amt);
        }
    }
}
```

**2. Timed lock attempts:** `tryLock(timeout)` and back off (with random jitter) instead of waiting forever (Q32).

**3. Hold one lock at a time:** avoid nested locks, and **never call unknown or external code** (callbacks, listeners, remote calls) **while holding a lock**.

**4. Coarser single lock** for operations that touch several objects, if contention allows.

**5. Avoid locking entirely:** immutable data, message passing (actor-like design, one thread per partition), concurrent collections, or let the **database** handle consistency with transactions, row ordering and optimistic locking.

**6. Avoid thread-starvation deadlocks:** don't wait in a pool for tasks submitted to the same pool.

### Make it stick

- Document the **lock ordering rule** in the code.
- Add a **concurrency test** that runs opposing transfers in parallel many times.
- Keep the **deadlock detector** health check and alert.
- Do a **post-incident review** to find similar patterns elsewhere.

## Q75. CPU usage suddenly reaches 100%. How would you identify the responsible threads and distinguish useful computation from spinning or excessive contention?

### Step 1: find the hot threads

**On Linux:**

```bash
top -H -p <pid>                 # per-thread CPU; note the busy thread IDs (decimal)
printf '%x\n' 12345             # convert to hex, e.g. 3039
jcmd <pid> Thread.print > dump1.txt
grep -A 30 'nid=0x3039' dump1.txt     # the Java stack of that thread
```

Take **several dumps** a few seconds apart: a thread that's always in the same method is your hot spot.

**Better tools:**

- **async-profiler** (CPU mode) gives a **flame graph** of where CPU time goes, with low overhead.
- **JFR** (`jcmd <pid> JFR.start duration=60s filename=cpu.jfr`), then the "Method Profiling" and "Threads" views in JDK Mission Control.
- `jcmd <pid> Thread.print` plus `ps -eLo pid,tid,pcpu` in containers without `top`.

**Check GC first:** if the hot threads are named `GC Thread#`, `G1 Conc#` or similar, the CPU is spent on **garbage collection**: heap almost full or a memory leak (check GC logs: back-to-back full GCs).

### Step 2: classify what the hot threads are doing

| Pattern in stacks and profile | Likely cause | Useful work? |
|---|---|---|
| Business code (calculations, JSON serialisation, regex), throughput **also** high | Real load increase | **Yes** (scale out or optimise) |
| Same tight loop, `while` with no blocking, throughput low | **Infinite loop or busy-wait** (for example, polling a flag, a loop whose exit condition is never met) | No |
| `HashMap.put/get` stuck in loops (old Java versions, unsynchronized concurrent use) | **Corrupted `HashMap`** from concurrent modification | No |
| `AtomicXxx.compareAndSet`, `Unsafe`/`VarHandle` CAS, `Thread.onSpinWait` very frequent | **CAS retry storm / spin-lock contention** | Mostly no |
| `LockSupport.park/unpark`, `AbstractQueuedSynchronizer`, high **system** CPU | **Lock contention** with constant context switching | No |
| Regex with nested quantifiers on large input | **Catastrophic backtracking** | No |
| GC threads | Memory pressure / leak | No |
| Logging framework, string building | Excessive logging (DEBUG enabled in production) | Mostly no |
| Retry loops without back-off | **Retry storm** against a failing dependency | No |

### Step 3: separate user CPU from system CPU

- **High user CPU:** your code (computation or spinning).
- **High system (kernel) CPU:** context switching, lock contention (futex calls), excessive thread creation, or heavy I/O syscalls. Check `vmstat` (cs column), `pidstat -w`.

### Step 4: correlate

- Did it start after a **deployment**, a config change, or a traffic change?
- Throughput vs CPU: **CPU up and throughput up** means real work; **CPU up and throughput flat or down** means waste (spinning, contention, GC).
- A particular **request type or input** (an unusually large payload, a regex input)?

### Step 5: mitigate and fix

- **Immediate:** roll back the deployment, scale out, apply rate limiting, or disable the feature with a flag; capture evidence (dumps, JFR) **before** restarting.
- **Fix the cause:** correct the loop condition; replace busy-waits with blocking waits (`BlockingQueue`, `Condition`); add back-off to retries; use `ConcurrentHashMap` instead of a shared `HashMap`; fix the regex; reduce contention (Q69); fix memory leaks.
- **Prevent:** alerts on CPU and GC time, continuous profiling in production (for example, async-profiler, Pyroscope, or JFR streaming), load tests for new features.
