# Java Interview Questions: All Topics

## How to read this file

- The number in brackets is how many times the question appears in your two files. Example: `[6]` means it was asked 6 times. Reposts of the same post are counted too.
- Each question is written once. Questions with the same meaning are joined.
- Every topic goes Easy, Medium, Advanced, and then its scenario questions, which also go from easy to advanced.
- Inside each level, the most repeated questions come first.
- Number 24 lists all scenario questions again in one place. They are counted only once in the totals.
- "needs check" means the post was not clear, so the wording is a best guess.

## Summary

| No | Topic | Easy | Medium | Advanced | Scenario | Total |
|---:|---|---:|---:|---:|---:|---:|
| 1 | [Core Java](#1-core-java) | 17 | 20 | 2 | 1 | 40 |
| 2 | [OOP](#2-oop) | 14 | 27 | 7 | 2 | 50 |
| 3 | [Collections](#3-collections) | 20 | 25 | 6 | 15 | 66 |
| 4 | [Java 8 and Newer Versions](#4-java-8-and-newer-versions) | 26 | 49 | 9 | 0 | 84 |
| 5 | [Multithreading and Concurrency](#5-multithreading-and-concurrency) | 30 | 99 | 30 | 36 | 195 |
| 6 | [JVM, Memory and Garbage Collection](#6-jvm-memory-and-garbage-collection) | 10 | 44 | 16 | 26 | 96 |
| 7 | [Design Patterns and SOLID](#7-design-patterns-and-solid) | 3 | 19 | 2 | 21 | 45 |
| 8 | [SQL and Databases](#8-sql-and-databases) | 19 | 28 | 15 | 32 | 94 |
| 9 | [Hibernate and JPA](#9-hibernate-and-jpa) | 15 | 21 | 7 | 6 | 49 |
| 10 | [Spring and Spring Boot](#10-spring-and-spring-boot) | 47 | 114 | 41 | 16 | 218 |
| 11 | [Spring Security and Login](#11-spring-security-and-login) | 13 | 29 | 3 | 10 | 55 |
| 12 | [REST APIs](#12-rest-apis) | 15 | 23 | 2 | 32 | 72 |
| 13 | [Microservices](#13-microservices) | 29 | 58 | 12 | 31 | 130 |
| 14 | [Kafka and Messaging](#14-kafka-and-messaging) | 19 | 54 | 14 | 23 | 110 |
| 15 | [Caching and Redis](#15-caching-and-redis) | 7 | 23 | 3 | 6 | 39 |
| 16 | [Cloud, Docker, Kubernetes and CI/CD](#16-cloud-docker-kubernetes-and-cicd) | 20 | 51 | 2 | 31 | 104 |
| 17 | [Logging and Monitoring](#17-logging-and-monitoring) | 9 | 16 | 5 | 12 | 42 |
| 18 | [Testing (JUnit, Mockito, Selenium)](#18-testing-junit-mockito-selenium) | 25 | 27 | 0 | 0 | 52 |
| 19 | [Spring AI](#19-spring-ai) | 10 | 26 | 2 | 0 | 38 |
| 20 | [Frontend (Angular, React)](#20-frontend-angular-react) | 0 | 3 | 0 | 3 | 6 |
| 21 | [System Design](#21-system-design) | 6 | 60 | 26 | 10 | 102 |
| 22 | [Projects and HR](#22-projects-and-hr) | 17 | 37 | 6 | 0 | 60 |
| 23 | [Coding Questions](#23-coding-questions) | 114 | 98 | 17 | 0 | 229 |
| | **Total** | **485** | **951** | **227** | **313** | **1976** |
| 24 | [All scenario questions (repeated)](#24-all-scenario-questions-in-one-place) | | | | 313 | |

---

## 1. Core Java

40 questions

### Easy

- **[9]** What is the difference between checked and unchecked exceptions? Give examples.
- **[6]** What is the difference between == and .equals()? When can both return true?
- **[4]** What is try-with-resources? Give a practical example.
- **[3]** Which Java version are you using in your current project?
- **[3]** What is the difference between String, StringBuilder and StringBuffer?
- **[2]** What is the difference between final, finally and finalize()?
- **[2]** Deep copy vs shallow copy: what is the difference?
- **[2]** What is the output of System.out.println(Double.MIN_VALUE > 0.0d)?
- **[2]** In a given try/catch/finally block, which blocks run and what is the output?
- **[1]** How many String objects are created by: String s1 = new String("ankit"); ?
- **[1]** Explain the exception hierarchy in Java.
- **[1]** What is the difference between the final keyword and final variables?
- **[1]** What are annotations in Java?
- **[1]** What is Serialization, and where have you used it?
- **[1]** What happens if both try and finally have a return statement? Which one wins?
- **[1]** What are filter streams (Java I/O)?
- **[1]** What is the difference between BufferedInputStream and BufferedOutputStream?

### Medium

- **[14]** Why is String immutable in Java? What real problem does it solve?
- **[3]** What are the types of exceptions and the best practices for handling them?
- **[3]** What are the use cases of the Reflection API, and have you used it in your project?
- **[1]** What is object immutability?
- **[1]** Why is char[] safer than String for passwords and other secure data?
- **[1]** When would you create a custom exception in a real project?
- **[1]** When should checked exceptions be converted into unchecked exceptions?
- **[1]** Why is catching Exception or Throwable considered a bad practice?
- **[1]** Will a finally block always execute? When will it not?
- **[1]** What happens if an exception is thrown inside a finally block?
- **[1]** Explain Try-with-Resources. What happens when both the try block and close() throw exceptions?
- **[1]** What happens if an exception is thrown in both try and finally?
- **[1]** What are the differences between serialization and externalization in Java?
- **[1]** How does AutoCloseable work internally?
- **[1]** Why use BigDecimal instead of double for monetary calculations?
- **[1]** How would you optimize heavy string concatenation inside loops?
- **[1]** When does autoboxing kill performance?
- **[1]** Why does String override equals() but Object doesn't compare content?
- **[1]** What is the Reflection API in Java?
- **[1]** LocalDateTime vs Date in distributed systems: which one do you use, and why?

### Advanced

- **[1]** How do you decide whether a service layer should throw a checked or an unchecked exception?
- **[1]** Why does ClassCastException appear in modular systems?

### Scenario questions (1)

#### Medium

- **[1]** How can poor exception handling crash long-running services?

---

## 2. OOP

50 questions

### Easy

- **[6]** What are the main OOP concepts (inheritance, polymorphism, abstraction, encapsulation)? Explain with examples.
- **[6]** Abstract class vs interface: what is the difference?
- **[5]** Can we override a static method? What actually happens?
- **[4]** What is method hiding, and how is it different from method overriding?
- **[3]** What is IS-A vs HAS-A? Why is composition often preferred over inheritance?
- **[2]** What is the difference between abstraction and encapsulation?
- **[1]** What is method overloading?
- **[1]** What is method overriding?
- **[1]** Why do we use a private constructor?
- **[1]** If a class has a parameterized constructor, what happens to the default constructor?
- **[1]** What are marker interfaces? Give a few examples.
- **[1]** Can you create an object of an interface or an abstract class?
- **[1]** What is the diamond problem?
- **[1]** Why does Java support multiple interfaces but not multiple class inheritance?

### Medium

- **[3]** Can you override a static method in an interface?
- **[2]** Why can a child class return a more specific type when overriding a method?
- **[1]** Why is method overriding runtime polymorphism while overloading is compile-time polymorphism?
- **[1]** What is compile-time binding vs runtime binding?
- **[1]** What happens if a child class does not call super() explicitly inside its constructor?
- **[1]** Why is the parent constructor called before the child constructor?
- **[1]** Can a constructor be inherited? Why or why not?
- **[1]** Why can't constructors be overridden?
- **[1]** Why can't a private method be overridden?
- **[1]** Why can't a final method be overridden?
- **[1]** Can an abstract class have constructors, fields, and concrete methods? Why?
- **[1]** Can an object belong to multiple types in Java? Explain using interfaces.
- **[1]** Why does Java allow an interface to extend multiple interfaces?
- **[1]** Can you overload a method by changing only its return type?
- **[1]** Can an overriding method throw a broader checked exception than the parent method?
- **[1]** Why does changing a method's visibility during overriding have restrictions?
- **[1]** If parent and child have a variable with the same name, which one is accessed?
- **[1]** If a parent reference points to a child object, which methods and fields can you access?
- **[1]** Can we make a class static?
- **[1]** Can we make a class private? Why?
- **[1]** Why do we make methods private?
- **[1]** How do you call a static nested class?
- **[1]** How do you call a non-static inner class?
- **[1]** Can an abstract class be final? Explain the contradiction.
- **[1]** Can you achieve polymorphism without inheritance?
- **[1]** If Java supports encapsulation, why do we still need getters and setters?
- **[1]** Show how you used OOP principles to solve a real feature in a project.

### Advanced

- **[2]** If a parent class constructor calls an overridable method, what potential problem can occur?
- **[1]** What happens if a constructor throws an exception?
- **[1]** Which methods of the Object class can be overridden?
- **[1]** Why can excessive inheritance make a system difficult to maintain?
- **[1]** Where would you deliberately avoid inheritance in a real production application, and why?
- **[1]** What is the difference between object identity and object state?
- **[1]** How can you identify an incorrect inheritance hierarchy in a Spring Boot application?

### Scenario questions (2)

#### Easy

- **[1]** In a payment system with card, UPI and cash payments, where would you use abstraction, encapsulation and polymorphism?

#### Medium

- **[1]** A subclass throws UnsupportedOperationException for a method inherited from its parent. What design problem does this indicate?

---

## 3. Collections

66 questions

### Easy

- **[16]** What is the difference between fail-fast and fail-safe iterators? Name real collections for both.
- **[11]** Comparable vs Comparator: what is the difference? Give a real example.
- **[10]** ArrayList vs LinkedList: what is the difference, and when would you use each?
- **[6]** What is the difference between HashMap and Hashtable? Why is HashMap preferred today?
- **[3]** How does HashSet work internally, and why does it not allow duplicates?
- **[3]** If you add a null value to an empty Set, what will be its size?
- **[2]** What is the difference between HashMap and TreeMap? When would you choose TreeMap?
- **[2]** Why does List allow duplicates but Set doesn't?
- **[2]** What is the load factor in a HashMap?
- **[1]** What is the difference between Collection and Collections in Java?
- **[1]** What are the main methods of the Collections framework, and how do they differ?
- **[1]** Where would you use an array and where an ArrayList?
- **[1]** Does ArrayList maintain insertion order?
- **[1]** HashMap vs LinkedHashMap: what is the difference?
- **[1]** What is the difference between HashSet and TreeSet?
- **[1]** How can a HashSet be used to find duplicate elements?
- **[1]** What are buckets in a HashMap?
- **[1]** How does hashing work?
- **[1]** Can a HashMap have a null key?
- **[1]** Which sorting algorithms do you know?

### Medium

- **[19]** How does HashMap work internally? Explain get() and put().
- **[10]** How does HashMap handle collisions internally?
- **[7]** Why must equals() and hashCode() follow a contract? Explain with a real example.
- **[6]** What breaks if you override equals() but not hashCode()?
- **[5]** How do equals() and hashCode() work, and why are they important?
- **[4]** When does LinkedList perform better than ArrayList, and why is it rarely used in real projects?
- **[4]** When is CopyOnWriteArrayList a good idea, and when is it a terrible one?
- **[4]** What happens when two keys have the same hashCode?
- **[4]** Can a HashMap key be mutable? What happens if the key changes later?
- **[3]** Why can a HashSet fail to detect duplicates if equals() and hashCode() are implemented badly?
- **[3]** Why is the default load factor of HashMap 0.75?
- **[3]** What is the initial capacity of a HashMap, and how does resizing work?
- **[3]** What happens if you modify a collection while iterating over it?
- **[2]** How does ArrayList grow internally?
- **[2]** How does TreeMap maintain sorted order?
- **[2]** HashMap vs LinkedHashMap vs TreeMap: how do they differ?
- **[2]** Difference between IdentityHashMap and HashMap?
- **[2]** Why is EnumMap faster than HashMap?
- **[2]** How do you choose the right collection in high-scale systems?
- **[1]** What is the purpose of LinkedHashMap, and have you used it?
- **[1]** If you create objects of the same Person class, how can you tell whether they are equal?
- **[1]** Can we use a custom object as a key in HashMap? What needs to be overridden?
- **[1]** What happens when the load factor of a HashMap is exceeded?
- **[1]** Why does Hashtable not allow null keys or values?
- **[1]** Why is HashMap so fast?

### Advanced

- **[6]** What happens to HashMap performance if hashCode() is poor or always returns the same value?
- **[5]** How does a HashMap work internally, and what changed in Java 8?
- **[3]** When does a HashMap bucket turn into a tree?
- **[2]** What is the cost of resizing a HashMap?
- **[1]** What is the time complexity of HashMap before and after the Java 8 collision handling?
- **[1]** How can improper equals/hashCode affect system stability?

### Scenario questions (15)

#### Easy

- **[2]** You must remove duplicates while preserving insertion order. Which collection would you use?
- **[1]** You need to safely remove elements while iterating. What approaches can you use?
- **[1]** Your API needs fast lookup, insertion order, and predictable iteration. Which collection would you choose?
- **[1]** You need sorted data and also fast lookup. Which map would you choose?
- **[1]** You need to process tasks by priority instead of arrival time. Which collection fits?

#### Medium

- **[1]** You need to keep the latest 100 events per user. How would you structure the collections?
- **[1]** A developer says LinkedList is always faster for insertion. Is that actually true in production?
- **[1]** Why can an ArrayList become a performance problem with a large dataset?
- **[1]** A cache should release entries on its own when nobody uses the key any more. What would you use?
- **[1]** You sort millions of objects. Would you use Comparable or Comparator, and why?
- **[1]** Your service knows it will store 10 million records. How would you initialize the collection efficiently?
- **[1]** You need to remove millions of matching elements from an ArrayList. How would you do it efficiently?

#### Advanced

- **[6]** Why can HashMap become slow under heavy load?
- **[1]** You used a HashMap as a cache key, and entries disappear. Why?
- **[1]** A collection holding millions of objects is causing OutOfMemoryError. How would you investigate and optimize it?

---

## 4. Java 8 and Newer Versions

84 questions

### Easy

- **[8]** What are default methods in interfaces, and why were they introduced?
- **[7]** What are the major features introduced in Java 8, and how are they used in practice?
- **[6]** What are functional interfaces, and why do we use them?
- **[6]** What is the Optional class, why was it introduced, and where does it help?
- **[5]** What are lambda expressions, and why were they introduced?
- **[4]** What is the Stream API, and what are its use cases?
- **[4]** What is a method reference (the :: operator)?
- **[4]** What are intermediate operations in Streams? Give examples.
- **[3]** Optional: isPresent() vs ifPresent()?
- **[3]** What is the purpose of static methods in interfaces? Give a real use case.
- **[2]** Name the main functional interfaces and their methods.
- **[2]** Intermediate vs terminal operations: what is the difference?
- **[2]** orElse() vs orElseGet(): what is the difference?
- **[2]** What is the difference between findFirst() and findAny()?
- **[2]** Date vs LocalDate vs LocalDateTime: what is the difference?
- **[2]** What is a record in Java, and where have you used one?
- **[2]** Can we use lambda expressions without a functional interface?
- **[1]** What are the types of predefined functional interfaces?
- **[1]** Stream vs Collection: what is the difference?
- **[1]** filter() vs map(): what is the difference?
- **[1]** limit() vs skip(): what is the difference?
- **[1]** What is the difference between default methods and static methods in interfaces?
- **[1]** What are the changes in the Stream API? *(needs check: the post does not say which Java version it means)*
- **[1]** Can we reuse a stream?
- **[1]** What does Collectors.groupingBy() do?
- **[1]** Explain reduce() with an example.

### Medium

- **[10]** What is the difference between map() and flatMap()? Give a real use case.
- **[6]** When would you use Optional, and when does it become an anti-pattern?
- **[6]** Which Java 8, 11, 17 and 21 features have you used in production?
- **[4]** How does pattern matching for switch work in Java 17+, and how does it improve switch statements?
- **[3]** Can a functional interface have default and static methods?
- **[3]** A class implements two interfaces with the same default method. How does Java resolve it?
- **[3]** What is lazy evaluation in Streams, and why are Streams lazy?
- **[3]** Streams vs traditional loops: when is a traditional loop the better choice?
- **[3]** When should you not use parallel streams? What problems can they cause in production?
- **[3]** When should Streams not be used?
- **[3]** When should you use records, and when should you avoid them?
- **[3]** groupingBy() vs partitioningBy(): what is the difference?
- **[2]** Sequential stream vs parallel stream: which one should you use, and when?
- **[2]** What is a parallel stream in Java?
- **[2]** What are the major features introduced in Java 17?
- **[2]** What are sealed classes in Java 17, and what problem do they solve?
- **[2]** What are text blocks in Java, and how do they improve readability?
- **[1]** How do you convert code written before Java 8 into lambda expressions? Give an example.
- **[1]** Lambda vs anonymous class: what is the difference?
- **[1]** How do Optional.map(), flatMap(), orElse(), and orElseGet() differ?
- **[1]** Can Optional be null?
- **[1]** Is Optional Serializable?
- **[1]** What are the best practices for using Optional in APIs?
- **[1]** Why is Optional not recommended as a class field?
- **[1]** How do you handle null values in Java 8+ codebases?
- **[1]** Can default method be overridden?
- **[1]** Default methods in interfaces vs abstract classes: how do they differ?
- **[1]** What is a real use case for peek()?
- **[1]** What is a real use case for ZonedDateTime?
- **[1]** How does collect() work internally?
- **[1]** How are duplicate keys handled in toMap()?
- **[1]** forEach() vs forEachOrdered(): what is the difference?
- **[1]** Explain Stream intermediate and terminal operations. What are common performance pitfalls?
- **[1]** Why should we prefer Streams over traditional loops?
- **[1]** How does Stream performance compare with a for-loop?
- **[1]** When do parallel streams improve performance?
- **[1]** Where have you used Java Streams in your framework?
- **[1]** How do Java 8 features improve code readability and performance?
- **[1]** Why did your organization migrate from Java 8 to Java 17?
- **[1]** Can you explain one new feature of Java 21 and where it can be used?
- **[1]** What are Sequenced Collections in Java 21?
- **[1]** What are the benefits of Sequenced Maps?
- **[1]** How are sealed classes different from final classes?
- **[1]** When would you use a Java "record" instead of a standard "class", and what are its limitations?
- **[1]** Can we use a record class as a JPA entity?
- **[1]** What is the difference between a record, a sealed class and a traditional POJO?
- **[1]** How do Records improve code quality and reduce bugs?
- **[1]** What are records and sealed classes, and where would you use them in a backend application?
- **[1]** How does pattern matching for instanceof work in Java 17?

### Advanced

- **[2]** How do parallel streams work internally?
- **[1]** How do you handle large data with Streams?
- **[1]** Explain Record Patterns in Java 21.
- **[1]** What are Unnamed Patterns and Variables in Java 21?
- **[1]** How does Pattern Matching simplify business logic?
- **[1]** Why are Sealed classes useful in domain-driven design?
- **[1]** How do you refactor legacy Java 7 code to Java 17+?
- **[1]** How was random number generation improved in Java 17?
- **[1]** What changed in the Vector API in Java 17?

---

## 5. Multithreading and Concurrency

195 questions

### Easy

- **[11]** Runnable vs Callable: what is the difference, and when would you choose each?
- **[9]** What is the volatile keyword in Java?
- **[7]** What is ExecutorService in Java?
- **[6]** What is a Race Condition?
- **[5]** What is multithreading in Java? What are threads?
- **[5]** What is ThreadLocal, and where is it used?
- **[4]** Thread vs Runnable: what is the difference?
- **[4]** What does thread-safe mean?
- **[4]** Synchronized method vs synchronized block: what is the difference?
- **[4]** What is ReentrantLock, and when should you use it?
- **[4]** What is a deadlock?
- **[3]** What is the difference between a process and a thread?
- **[3]** What is a Daemon Thread?
- **[3]** wait() vs sleep(): what is the difference?
- **[3]** What is CompletableFuture?
- **[3]** What are atomic variables (atomic classes) in Java?
- **[2]** What is the difference between the NEW and RUNNABLE thread states?
- **[2]** What is synchronization, and why do we need it?
- **[2]** What is a Thread Pool?
- **[2]** What is a Semaphore, and where would you use it?
- **[2]** What is a BlockingQueue, and where is it used in real applications?
- **[1]** What is multithreading? Explain the thread lifecycle.
- **[1]** When would you use Thread vs Runnable vs Callable in real code?
- **[1]** Explain how synchronization and locks work in Java.
- **[1]** Daemon thread vs user thread: what is the difference?
- **[1]** What is a Future?
- **[1]** Is Future.get() synchronous or asynchronous?
- **[1]** What is CountDownLatch?
- **[1]** What is AtomicInteger?
- **[1]** BlockingQueue vs Queue: what is the difference?

### Medium

- **[22]** HashMap vs ConcurrentHashMap: what is the difference, and when would you use each?
- **[13]** synchronized vs volatile: what is the difference, and when would you use each?
- **[10]** synchronized vs ReentrantLock (and other locks): when would you use each?
- **[10]** How do you detect and fix a deadlock in a running Java application?
- **[9]** How do you size a thread pool for CPU-bound tasks and for I/O-bound tasks?
- **[8]** How do deadlocks happen, and how do you prevent them?
- **[7]** What are the different ways to make Java code thread-safe?
- **[6]** Why is HashMap not thread-safe? What happens when several threads change the same HashMap?
- **[6]** Future vs CompletableFuture: what is the difference?
- **[5]** Why is volatile not enough for thread safety? For example, why is count++ still not safe?
- **[5]** What are the types of thread pools in Java, and how do you choose the right one?
- **[5]** thenApply vs thenCompose vs thenCombine: when do you use each?
- **[5]** What is a ForkJoinPool?
- **[5]** How do you prevent race conditions in a multithreaded program?
- **[5]** Virtual threads vs platform threads: what is the difference?
- **[4]** How does ConcurrentHashMap stay thread-safe without locking the whole map?
- **[4]** Why is ConcurrentHashMap faster than Hashtable or a synchronized map?
- **[4]** How does ExecutorService work internally?
- **[4]** What problem does CompletableFuture solve in asynchronous programming?
- **[4]** What is CompletableFuture chaining?
- **[4]** Deadlock vs livelock vs starvation: what is the difference?
- **[4]** What are virtual threads in Java 21, and what problem do they solve?
- **[3]** When does synchronized hurt performance more than it helps?
- **[3]** What are concurrent collections in Java?
- **[3]** Why would you use "ExecutorService" instead of creating threads manually?
- **[3]** What happens when the ThreadPoolExecutor queue is full?
- **[3]** Should you always increase the thread pool size? Why can more threads make performance worse?
- **[3]** What happens if an exception is thrown inside a thread?
- **[3]** How do you handle exceptions in CompletableFuture? What is the difference between get() and join()?
- **[3]** CountDownLatch vs CyclicBarrier: what is the difference?
- **[3]** What is thread starvation?
- **[3]** When should you use virtual threads, and when do they not help?
- **[3]** Thread pools vs virtual threads: how do they compare?
- **[3]** How can ThreadLocal cause a memory leak?
- **[3]** How have you used multithreading in your project? Explain a real use case.
- **[3]** How do you handle concurrent updates to the same object?
- **[3]** Why does double-checked locking in a singleton need volatile?
- **[3]** What is CAS (compare-and-swap), and how does it work?
- **[3]** Why does ConcurrentModificationException occur, and how do you avoid it?
- **[3]** Fixed thread pool vs cached thread pool: what is the difference?
- **[2]** What is an intrinsic lock? How is it different from an explicit lock, and when does fairness matter?
- **[2]** What is the difference between HashMap, ConcurrentHashMap and Collections.synchronizedMap()?
- **[2]** What is ReadWriteLock?
- **[2]** What is StampedLock?
- **[2]** Why does ConcurrentHashMap not allow null keys or values, when HashMap does?
- **[2]** What is the difference between Runnable, Callable and Future?
- **[2]** How does a fixed thread pool work internally?
- **[2]** Core pool size vs maximum pool size: how do you choose them?
- **[2]** How does ThreadPoolExecutor work? Explain its main parts.
- **[2]** What happens when a thread pool is completely exhausted?
- **[2]** How can thread pools silently reduce performance?
- **[2]** What happens if a task throws an exception inside an ExecutorService?
- **[2]** If two threads use shared resources, how do wait() and run() differ?
- **[2]** How do you control which Executor a CompletableFuture uses, and why would you use a custom one?
- **[2]** How can CompletableFuture still block your application?
- **[2]** ExecutorService vs ForkJoinPool: what is the difference?
- **[2]** volatile vs AtomicInteger: what is the difference?
- **[2]** How does Collections.synchronizedList work internally?
- **[2]** What problems can ThreadLocal cause if it is used badly?
- **[2]** How do you debug multithreading issues?
- **[1]** What is Reactive Programming in Java?
- **[1]** Explain memory consistency effects in Java; how does volatile differ from synchronized in guarantees?
- **[1]** volatile vs atomic variables: what is the difference?
- **[1]** Explain the difference between synchronized, volatile, and Lock implementations.
- **[1]** When would you use synchronized, ReentrantLock, ConcurrentHashMap or atomic operations?
- **[1]** How can synchronization cause latency instead of safety?
- **[1]** ReentrantReadWriteLock vs ReentrantLock?
- **[1]** If we synchronize all methods of a normal HashMap for thread safety, does it become the same as a ConcurrentHashMap?
- **[1]** Where have you used ConcurrentHashMap in your project?
- **[1]** Why is Collections.synchronizedMap() not always better than ConcurrentHashMap?
- **[1]** How do you tune a thread pool?
- **[1]** What happens internally when 100 tasks are submitted to a ThreadPoolExecutor with only 8 worker threads?
- **[1]** What happens if a thread is interrupted but the code ignores it?
- **[1]** What is the difference between wait(), sleep(), and join() in multithreading?
- **[1]** wait() vs notify() vs notifyAll(): what is the difference?
- **[1]** thenCombine vs allOf: what is the difference?
- **[1]** When does CompletableFuture make code clearer, and when does it hide complexity?
- **[1]** How do deadlocks happen in production, not just in theory?
- **[1]** How does the JVM detect deadlocks?
- **[1]** How do you detect and resolve deadlocks and other performance bottlenecks?
- **[1]** Atomic classes vs synchronized: which one would you use?
- **[1]** When would you use AtomicInteger instead of synchronized?
- **[1]** What is a livelock?
- **[1]** What is Lock Contention?
- **[1]** What is immutability, and how does it help concurrency?
- **[1]** Is the Java 8 date and time API thread-safe?
- **[1]** Can asynchronous processing help? When should it not be used?
- **[1]** How do you analyze a thread dump?
- **[1]** Have you used ExecutorService in your current project? Explain how.
- **[1]** How do you deal with concurrent updates in an application?
- **[1]** What is Lock-Free programming?
- **[1]** How is Java 8 used in multithreading? What improvements were introduced?
- **[1]** A ConcurrentModificationException occurs in a single-threaded application. How is that possible?
- **[1]** wait() vs sleep(): where would each one cause a deadlock?
- **[1]** How do you shut down a thread pool safely?
- **[1]** Real-world use cases of multithreading in Spring Boot applications.
- **[1]** How can blocking operations affect application throughput?
- **[1]** How do blocking calls impact non-blocking designs?
- **[1]** What happens if you call start() twice on the same thread?

### Advanced

- **[13]** How does ConcurrentHashMap work internally, and what changed in Java 8?
- **[8]** When should you not use virtual threads? What are their limitations?
- **[4]** CompletableFuture vs parallel streams vs virtual threads vs ForkJoinPool: how do you choose?
- **[4]** When would you use async code, and when reactive programming? How does CompletableFuture compare with reactive streams?
- **[3]** What is the happens-before relationship? How does Java guarantee memory visibility?
- **[3]** How do virtual threads work internally, and how do they handle blocking I/O?
- **[3]** What is false sharing, why does it slow a system down, and how do you avoid it?
- **[2]** What can go wrong when you migrate from platform threads to virtual threads?
- **[2]** What is a Phaser?
- **[2]** Can you design thread-safe code without killing performance?
- **[2]** How do you detect thread and lock contention in a running production system?
- **[1]** How does Java handle instruction reordering?
- **[1]** How do Virtual Threads (Project Loom) change the traditional "thread-per-request" model?
- **[1]** How do you handle blocking operations with Virtual Threads?
- **[1]** How do you identify Virtual Thread pinning issues in Java 21?
- **[1]** Why don't Virtual Threads eliminate the need for synchronization?
- **[1]** How does CompletableFuture work internally?
- **[1]** Compare parallelStream() vs ExecutorService for parallelism.
- **[1]** How does Work Stealing work?
- **[1]** How would you handle high-concurrency read/write scenarios on a shared object without blocking threads?
- **[1]** How does JVM schedule threads?
- **[1]** What are memory visibility issues that still exist even after using ConcurrentHashMap?
- **[1]** Why do some bugs appear only under concurrent execution?
- **[1]** Give an example where concurrency improved performance, and one where it caused trouble.
- **[1]** How do you handle shared mutable state in high-traffic microservices?
- **[1]** When would you use CompletableFuture, @Async, a message queue, or reactive programming?
- **[1]** How would you avoid thread contention in a high-throughput service using Java concurrency utilities?
- **[1]** Why does parallel processing reduce throughput sometimes?
- **[1]** How does ReadWriteLock improve throughput, and when can it backfire?
- **[1]** How do you ensure thread safety in large-scale systems?

### Scenario questions (36)

#### Easy

- **[1]** Multiple threads read and update the same map. Which collection would you choose, and why?
- **[1]** You need sorted key-value data with concurrent access. Which collection fits?
- **[1]** You need a non-blocking thread-safe queue. Which collection would you choose?
- **[1]** If 100 threads increment a counter, what will be the output?
- **[1]** For heavy file processing, would you make the user wait or process asynchronously in the background?

#### Medium

- **[4]** Your thread pool gets exhausted under load. How do you find out, and what do you do?
- **[4]** Multiple threads are updating shared data incorrectly. How will you fix it?
- **[4]** Two threads or payments update the same account balance at the same time. How do you keep it correct?
- **[2]** A thread is stuck in the BLOCKED state. How do you find the cause and fix it?
- **[2]** Your logs show different behaviour for the same kind of request. Could concurrency be the reason?
- **[1]** You are reviewing production code that uses Collections.synchronizedMap(). Would you keep it or replace it, and what decides that?
- **[1]** Your application has thousands of blocked threads. How would you investigate?
- **[1]** Your application has 100 threads reading data and only one occasional writer. Which collection would you consider?
- **[1]** Your application creates thousands of threads and CPU usage spikes. What would you do?
- **[1]** A service call blocks threads and causes timeouts under load. What is your approach?
- **[1]** A thread acquires a ReentrantLock and throws an exception before unlocking it. What happens next?
- **[1]** Producers create messages faster than consumers process them. How can a BlockingQueue help?

#### Advanced

- **[3]** Thread pools become exhausted even though CPU usage looks normal. Why?
- **[3]** One synchronized block makes throughput drop heavily. How do you find the problem and fix it?
- **[2]** CPU usage suddenly reaches 100%. How would you identify the problematic threads?
- **[2]** You increase the thread pool size from 50 to 500, expecting better performance. Instead, the API gets slower. Why?
- **[1]** A thread dump shows hundreds of threads in the BLOCKED state. What does it tell you, and what does it not tell you?
- **[1]** How do you debug a race condition that appears only in production?
- **[1]** Two threads call computeIfAbsent() for the same key. What behavior do you expect?
- **[1]** A ThreadPoolExecutor has idle threads, but tasks are still waiting in the queue. How is that possible?
- **[1]** ConcurrentHashMap is used, but duplicate expensive computations occur. Why?
- **[1]** AtomicInteger is used, but a counter is still incorrect under load. Why?
- **[1]** A HashMap works perfectly in testing but causes unexpected behaviour under concurrent access. Why?
- **[1]** Your HashMap is used by several threads. What problems can occur, and how would you fix them?
- **[1]** Your production service suddenly has 10,000 threads. CPU usage is low, but response times are terrible. What's your first hypothesis?
- **[1]** Thread count keeps increasing while CPU remains low. What would you investigate?
- **[1]** Your thread pool queue keeps growing, but CPU utilization stays below 30%. Where would you start your investigation?
- **[1]** How would you handle 10,000 concurrent requests in a Java backend?
- **[1]** A production bug disappears when extra logging is enabled. What do you suspect?
- **[1]** A task submitted to an ExecutorService never runs. The application is healthy, there are no exceptions, and nothing shows up in the logs. What could be the reason?
- **[1]** Your service has 200 threads, but throughput is still low. What could be causing the bottleneck?

---

## 6. JVM, Memory and Garbage Collection

96 questions

### Easy

- **[10]** What is the difference between heap and stack memory? What is stored where?
- **[9]** What is garbage collection in Java, and why is it needed?
- **[7]** What are the types of class loaders in Java (Bootstrap, Platform, Application) and their hierarchy?
- **[4]** What is a memory leak in Java?
- **[4]** How does the JVM manage memory?
- **[3]** What is Metaspace, and how is it different from PermGen?
- **[3]** What is a heap dump, and when would you analyze it?
- **[2]** What is the difference between JVM, JRE and JDK?
- **[2]** What is the difference between OutOfMemoryError and StackOverflowError?
- **[1]** What is the JIT compiler?

### Medium

- **[12]** How do you find a memory leak in a production Java application?
- **[6]** Explain the JVM memory model (heap, stack, Metaspace).
- **[6]** How can Java have a memory leak even though it has garbage collection?
- **[5]** What happens during a stop-the-world full GC, and why does it slow down an API?
- **[4]** How does garbage collection work inside the JVM?
- **[4]** What are the most common causes of memory leaks in Java?
- **[4]** Which tools do you use for JVM performance and memory analysis?
- **[4]** What triggers a full GC?
- **[4]** How does the String pool work, and why is String immutable?
- **[3]** How does excessive object creation affect application performance?
- **[3]** What causes OutOfMemoryError, and how do you fix it?
- **[3]** Explain the class loading lifecycle in Java.
- **[3]** What are the different garbage collectors in Java, and when would you use each?
- **[3]** How do you capture and analyze a heap dump in production?
- **[3]** How does the JIT compiler improve performance and optimize hot code?
- **[2]** Heap dump vs thread dump: what is the difference?
- **[2]** How do you capture heap/thread dumps?
- **[2]** How does the JVM allocate memory for objects?
- **[2]** What is the difference between strong, weak, soft, and phantom references?
- **[2]** How does WeakHashMap help in memory management?
- **[2]** How would you upload large files without causing memory issues?
- **[1]** How would you use a Heap Dump and Thread Dump during troubleshooting?
- **[1]** What are the Young Generation, Old Generation and Metaspace?
- **[1]** How can static collections cause memory leaks?
- **[1]** What is the difference between a memory leak and high memory usage?
- **[1]** How can you reduce memory usage in a Java application?
- **[1]** How does Java Flight Recorder help with memory analysis?
- **[1]** Can we stop garbage collection manually in Java?
- **[1]** What are the improvements in Garbage Collection in Java 17?
- **[1]** Why can memory remain high even after Garbage Collection?
- **[1]** Why can "OutOfMemoryError" happen even when Garbage Collection is enabled?
- **[1]** Minor GC vs major GC vs full GC: what is the difference?
- **[1]** How can String objects contribute to memory pressure?
- **[1]** How does class loading work in large Java apps?
- **[1]** How do you ensure Garbage Collection is working correctly?
- **[1]** How does the JVM determine whether an object is eligible for Garbage Collection?
- **[1]** What are GC Roots?
- **[1]** How do you identify objects consuming most of the heap?
- **[1]** How do class loaders cause memory leaks?
- **[1]** How can listeners and callbacks cause memory leaks?
- **[1]** Why is finalize() deprecated and dangerous?
- **[1]** Why doesn't JVM exit after main() finishes?
- **[1]** Why does increasing heap size sometimes make performance worse?
- **[1]** Which GC tuning parameters do you usually monitor and change?

### Advanced

- **[9]** G1 vs ZGC vs Parallel vs Shenandoah: which garbage collector would you choose, and why?
- **[6]** What is the Java Memory Model, and how does it affect visibility and ordering?
- **[6]** What is escape analysis, and how does it improve JVM performance?
- **[3]** What causes classloader issues in fat JARs?
- **[2]** How do you tell a memory leak apart from a heap that is simply too small?
- **[2]** What is the Foreign Function and Memory API in Java 17? Give an example.
- **[1]** How would you use Java Flight Recorder to investigate performance issues?
- **[1]** How does G1 GC choose regions to clean?
- **[1]** Why does OutOfMemoryError happen even with free heap?
- **[1]** Why does GC behavior change drastically after a minor release?
- **[1]** What is a Retained Heap?
- **[1]** What is a Dominator Tree?
- **[1]** How to fix memory fragmentation?
- **[1]** Why does application behave differently after JVM warm-up?
- **[1]** Why does GC tuning improve latency but reduce throughput?
- **[1]** When is an OutOfMemoryError a GC tuning issue vs an application architecture problem?

### Scenario questions (26)

#### Easy

- **[3]** Your application suddenly has high CPU or memory usage. What will you check?
- **[1]** Your application suddenly starts consuming 90% memory. What would you check first?

#### Medium

- **[14]** Memory usage keeps increasing until the application crashes. How do you find the root cause?
- **[13]** Your application throws OutOfMemoryError in production. How would you debug and fix it?
- **[8]** How would you troubleshoot high CPU usage in a JVM application?
- **[4]** Why does a Java application slow down gradually without throwing errors?
- **[4]** CPU usage is high but traffic is low. What could be the reason?
- **[3]** How would you process a 5 GB CSV file without causing an OutOfMemoryError?
- **[2]** You suspect a memory leak. How will you confirm it?
- **[1]** How would you optimize a slow Java service under production load?
- **[1]** Your application throws OutOfMemoryError due to Strings. Why does this happen?

#### Advanced

- **[6]** How would you troubleshoot frequent full GCs or long GC pauses?
- **[3]** The application ran fine for 30 days, then crashed with OutOfMemoryError. There were no code changes. What happened?
- **[3]** JVM memory slowly increases after every release or deployment. Why, and how would you investigate it?
- **[1]** You have 10 minutes to debug a production Java performance issue. What is your first move?
- **[1]** How would you troubleshoot a ThreadLocal memory leak in production?
- **[1]** How would you investigate continuously increasing Old Generation usage?
- **[1]** Metaspace keeps growing. What is your first hypothesis?
- **[1]** Your service has high CPU and long GC pauses. How would you investigate?
- **[1]** GC runs every 30 seconds and pauses the application for 2 seconds each time. How do you fix it?
- **[1]** JVM heap usage spikes under load, but GC runs normally. How do you find memory leaks?
- **[1]** Under high traffic, your service crashes even though CPU is low. What is wrong?
- **[1]** Your CopyOnWriteArrayList is creating high memory usage and GC pressure. Why?
- **[1]** A Spring Boot service has high GC activity but relatively low traffic. What could be happening?
- **[1]** How would you profile and reduce GC pause times in a low-latency Java service?
- **[1]** Memory usage looks normal, but application throughput drops heavily. What could be happening internally?

---

## 7. Design Patterns and SOLID

45 questions

### Easy

- **[15]** What are the SOLID principles? Explain each one with a real example.
- **[6]** What is the Singleton design pattern, and what are its advantages?
- **[1]** What are the DRY and KISS principles?

### Medium

- **[4]** Explain the Strategy pattern with a real-world example.
- **[4]** What problem does the Factory pattern solve?
- **[3]** Which design patterns have you used in your project? Give real examples.
- **[3]** What is the Observer pattern, and when would you use it?
- **[3]** What is the Builder pattern, and when should you use it?
- **[2]** What are the drawbacks of Singleton?
- **[2]** Factory pattern vs Abstract Factory pattern: what is the difference?
- **[2]** Why is Builder preferred for immutable objects?
- **[2]** Adapter pattern vs Decorator pattern: what is the difference?
- **[2]** What problem does the Proxy Pattern solve?
- **[2]** How is the Template Method Pattern different from Strategy?
- **[2]** How is the Observer pattern used in event-driven systems?
- **[1]** Explain the Open/Closed Principle with a practical example.
- **[1]** Which design patterns can help you implement the Open/Closed Principle?
- **[1]** Where have you used the Singleton Design Pattern in your project?
- **[1]** Should a database Connection object be Singleton? Why or why not?
- **[1]** How does Singleton ensure only one object is created?
- **[1]** What is the Adapter design pattern?
- **[1]** When should business logic live inside a service, domain object, database, or event consumer?

### Advanced

- **[1]** What does Liskov Substitution Principle actually mean in a Java inheritance hierarchy?
- **[1]** Can following SOLID principles ever make a system unnecessarily complex? Give an example.

### Scenario questions (21)

#### Easy

- **[1]** An interface has 15 methods, but each implementation uses only 4 or 5. How would you redesign it?
- **[1]** You need to add behavior to objects dynamically at runtime without creating dozens of subclasses. Which pattern fits?
- **[1]** You need a simple interface over inventory, payment, shipping, and notification services. Which pattern would help?
- **[1]** A UserService handles registration, payment, email, and reporting. Which SOLID principle is being violated?
- **[1]** A service directly creates new MySQLRepository(). How would you apply Dependency Inversion?
- **[1]** You need to add UPI, Card, and Net Banking without modifying existing payment logic. How would you design it?

#### Medium

- **[1]** How would you split a large EmployeeService interface used by multiple clients?
- **[1]** A product can have multiple discount rules, and business wants to add/remove strategies without changing the checkout service. Which pattern would you use?
- **[1]** Sorting, filtering, and customer-processing algorithms must change based on runtime configuration. Which pattern fits?
- **[1]** Multiple components need shared configuration, but the configuration must refresh without restarting the application. Would Singleton still be your choice? Why?
- **[1]** Your application receives commands like CREATE_ORDER, CANCEL_ORDER, REFUND_ORDER, and UPDATE_ORDER. Each command should be independently executable. Which pattern fits?
- **[1]** You inherit a 5,000-line service class. Which SOLID principle would you investigate first and why?
- **[1]** Your application supports OAuth, JWT, API Key, and SAML. The authentication mechanism must be selected dynamically. How would you design it?
- **[1]** A payment request passes through fraud detection, limit validation, risk scoring, and authorization. Any step can reject it. Which pattern would you consider?
- **[1]** A large object has expensive initialization, but most requests don't need all its components. How would you design its creation?
- **[1]** A legacy system returns data in a format your new service doesn't understand, and you can't modify the legacy system. How would you integrate it?
- **[1]** A critical event must notify thousands of connected clients. How would you design the notification mechanism?
- **[1]** Your service directly depends on a third-party SDK, but you want to make the application independent of that vendor. What design approach would you use?
- **[1]** You have Bird, FlyingBird and Penguin. How would you design the classes so that Penguin does not break the behaviour of a flying bird?
- **[1]** An order has states like CREATED, APPROVED, REJECTED, CANCELLED and COMPLETED, each with different operations. How would you design it cleanly?
- **[1]** Your business rules change often. How would you design the code to follow the Open/Closed Principle?

---

## 8. SQL and Databases

94 questions

### Easy

- **[8]** What is a database index, and how does it improve query performance?
- **[7]** INNER JOIN vs LEFT JOIN: what is the difference? Give an example.
- **[5]** Explain the ACID properties of a database.
- **[4]** What are joins in SQL, and what types are there?
- **[4]** What is connection pooling, and why is it needed?
- **[3]** What is the difference between WHERE and HAVING?
- **[2]** What is the difference between LEFT JOIN and RIGHT JOIN? When do you use LEFT JOIN?
- **[2]** What is a self join, and where is it used (for example, manager and employee)?
- **[2]** Primary key vs unique key: what is the difference?
- **[2]** Explain the database schemas used in your project.
- **[1]** What is the difference between UNION and UNION ALL?
- **[1]** How do you define a primary key and a composite key?
- **[1]** DDL vs DML: what is the difference?
- **[1]** DELETE vs TRUNCATE: what is the difference?
- **[1]** What are subqueries, and where do you use them?
- **[1]** How does a Java application connect to a database?
- **[1]** What are database views?
- **[1]** What are stored procedures?
- **[1]** What is normalization (1NF, 2NF, 3NF)?

### Medium

- **[12]** How do you find and optimize a slow SQL query?
- **[6]** What is transaction isolation? Explain the 4 isolation levels.
- **[6]** What are the pros and cons of indexes? When can an index hurt performance?
- **[4]** What are common database indexing mistakes, and what is a good index strategy?
- **[3]** SQL vs NoSQL: what is the difference, and when would you choose each?
- **[3]** What causes dirty reads?
- **[3]** What causes phantom reads, and which isolation level prevents them?
- **[3]** What is the difference between optimistic and pessimistic locking? How does @Version help?
- **[3]** Explain indexing, composite indexes and query execution plans.
- **[2]** How do you debug transaction issues?
- **[2]** How does optimistic locking work with a version column?
- **[2]** What are the trade-offs of denormalization?
- **[2]** How do you scale a database (sharding, replicas, partitioning)?
- **[1]** What is MongoDB? When would you choose MongoDB over a relational database?
- **[1]** SQL vs Couchbase: when would you choose one over the other?
- **[1]** Would you choose optimistic locking or pessimistic locking for an inventory system? Why?
- **[1]** Can we create an index on every column of a table? Is it correct to do so?
- **[1]** How do you maintain consistency within a single database transaction?
- **[1]** Are code changes also needed during a database migration?
- **[1]** If the database changes from MySQL/SQL Server to Oracle, what all changes would be required?
- **[1]** How do you implement soft delete?
- **[1]** OLTP vs OLAP workloads: what is the difference?
- **[1]** How do you identify missing indexes?
- **[1]** What is a read replica?
- **[1]** How did you improve database performance (indexes, query tuning, pagination, caching, connection pooling)?
- **[1]** What is database sharding?
- **[1]** Database replication vs sharding: what is the difference?
- **[1]** How would you include employees who do not have a department in a SQL result?

### Advanced

- **[3]** How do you change a large database schema with zero downtime?
- **[2]** Why can columnar storage (Parquet, Snowflake) still scan more data than expected, even with filters?
- **[2]** What is write amplification in data lakes and warehouses, and how does it show up in merge-heavy tables?
- **[2]** How do you guarantee deterministic results in SQL when data has ties and ordering isn't stable?
- **[2]** You join as the first data engineer. Which schemas and layers do you create, and why?
- **[2]** Why can a query become slower after adding a filter in a distributed query engine?
- **[2]** How do you design data contracts so that upstream teams cannot silently break downstream pipelines?
- **[2]** Why do "exact counts" become expensive at scale and when would you accept approximate answers?
- **[2]** Why does compaction improve read performance but can hurt data freshness?
- **[1]** Which query optimization techniques do you use for high-load systems?
- **[1]** In a high-traffic system, how do you keep reads and writes consistent across database replicas?
- **[1]** What are Global Secondary Indexes (GSI)?
- **[1]** What strategies can be used to avoid database hot spots?
- **[1]** How does DynamoDB partition data?
- **[1]** How do you handle hot partitions / skewed keys in distributed databases like Cassandra or DynamoDB?

### Scenario questions (32)

#### Medium

- **[22]** Your database connection pool is exhausted. What could be the reasons, and what would you check first?
- **[14]** Two users update the same record at the same time. How do you handle it?
- **[7]** A database query becomes very slow in production. How do you find the cause and fix it?
- **[4]** A query is fast in development but slow in production. Why, and how would you investigate?
- **[3]** Your application creates duplicate records even though you check whether they already exist. How would you fix it?
- **[3]** At high traffic, your single database becomes the bottleneck. How do you fix it?
- **[3]** Database CPU usage suddenly reaches 100%. What steps would you take first?
- **[3]** Money is deducted from the sender, but the database crashes before the receiver gets it. How do you handle this partial failure?
- **[3]** How do you handle pagination for a table with billions of records?
- **[2]** Database connections are running out, but traffic has not increased. What could be the reason?
- **[2]** How would you optimize a slow query that runs on millions of records?
- **[1]** A database update happens only partially. How do you keep it atomic without hurting performance?
- **[1]** A query takes 3 seconds. How do you bring it below 100 ms?
- **[1]** What happens if your database goes down mid-transaction?
- **[1]** A transaction commits, but the user receives an error. How could this happen?
- **[1]** A table has grown to hundreds of millions of records. How would you improve performance?
- **[1]** A table has millions of rows and is read very often. Which design decisions will you take?
- **[1]** You are designing an order system. How will you structure the tables so it can scale later?

#### Advanced

- **[6]** Would you use optimistic or pessimistic locking for concurrent updates on the same row?
- **[2]** One slow query starts affecting the entire application. Why, and how would you find it?
- **[1]** Two services update the same record with different decisions. How would you prevent inconsistency?
- **[1]** A batch job processes 10 million records but fails after 9 million. How would you design recovery?
- **[1]** How do you handle concurrent updates for limited-stock items in carts and orders?
- **[1]** How would you investigate database bottlenecks in production?
- **[1]** A database connection pool is exhausted while the database itself is healthy. Why?
- **[1]** A transaction fails midway because of a network error. What should happen, and why?
- **[1]** An indexed query becomes slow after massive data growth. Why?
- **[1]** Two requests both withdraw money from the same balance, even though a transaction is used. How is that possible?
- **[1]** Database writes succeed, but search results stay stale. How would you handle eventual consistency?
- **[1]** Database CPU is low, but queries are slow. What would you check before scaling the database?
- **[1]** How would you migrate a large database (billions of rows) without downtime?
- **[1]** Add a new column to a live table with 300 million rows, with no downtime. How do you do it?

---

## 9. Hibernate and JPA

49 questions

### Easy

- **[8]** What are the types of relationships in JPA/Hibernate (one-to-one, one-to-many, many-to-many), and how do you map them?
- **[4]** What is the difference between CrudRepository and JpaRepository?
- **[3]** What is JPA?
- **[3]** What is the @GeneratedValue annotation?
- **[2]** Have you used @Query or native SQL queries in Spring Data JPA? Give an example.
- **[2]** What are the common JPA repository methods?
- **[2]** What is a many-to-one mapping in JPA, and which attributes does it use?
- **[2]** What is an entity, and how does it relate to a database table row?
- **[1]** What is Hibernate?
- **[1]** JPA vs Hibernate: what is the difference?
- **[1]** Why use JPA? What are its advantages over JDBC?
- **[1]** Which JPA annotations have you used in your project?
- **[1]** What did you use to work with your database? What is the difference between ORM and JPA?
- **[1]** What are the ID generation strategies in JPA?
- **[1]** How do you create a composite primary key in an entity class?

### Medium

- **[17]** What is the N+1 query problem in JPA/Hibernate, and how do you fix it?
- **[8]** What is the difference between lazy loading and eager loading?
- **[7]** First-level cache vs second-level cache in Hibernate: what is the difference?
- **[6]** What is the difference between SessionFactory and EntityManager? Which one do Hibernate and Spring JPA use?
- **[5]** How does HikariCP connection pooling work internally in Spring Boot?
- **[4]** What is the difference between save(), persist(), merge(), saveOrUpdate() and saveAndFlush()?
- **[3]** Why does Hibernate generate unexpected queries?
- **[2]** Explain Entity lifecycle states (Transient, Persistent, Detached, Removed).
- **[2]** How do you write custom queries when the default repository methods are not enough (JPQL, native, Specifications, Criteria API)?
- **[2]** How does Spring Data JPA create queries from method names?
- **[2]** How does Spring communicate with the database, and how does Spring Data JPA do it?
- **[2]** How do you improve slow JPA/Hibernate queries?
- **[2]** What is the difference between get() and load() in Hibernate?
- **[2]** How does an @Entity class become a database table at startup? Explain the full flow.
- **[1]** Explain @EntityGraph and how it solves N+1 query problems.
- **[1]** When would you choose lazy fetching over eager fetching, and what goes wrong with each?
- **[1]** How do you tune Hibernate caching?
- **[1]** How did you use Spring Data JPA in your project?
- **[1]** How would you tune HikariCP?
- **[1]** How can Fetch Join improve performance?
- **[1]** Explain Hibernate's dirty checking mechanism.

### Advanced

- **[2]** How do you find and solve the N+1 problem at scale, beyond @EntityGraph and JOIN FETCH?
- **[1]** What causes LazyInitializationException, and what are 3 ways to fix it?
- **[1]** How can Hibernate/JPA cause unexpected memory growth?
- **[1]** Why is @Repository optional in Spring Data JPA, and how do the proxies work internally?
- **[1]** Why does exposing JPA entities directly from REST APIs eventually become a production problem?
- **[1]** Why can an N+1 query problem remain completely hidden while using Spring Data JPA repositories?
- **[1]** How can Open Session in View hide performance bottlenecks until your database connection pool gets exhausted?

### Scenario questions (6)

#### Easy

- **[4]** LazyInitializationException appears in production but not locally. Why?

#### Medium

- **[2]** A JPA query is fine with 100 rows but takes 45 seconds with 1 million. What is wrong?
- **[1]** A single API call triggers dozens of database queries. How will you find and fix the pattern?
- **[1]** Several users can update product stock at the same time. How would you use JPA locking to prevent race conditions?

#### Advanced

- **[1]** How would you diagnose N+1 queries in production?
- **[1]** Hibernate makes a query slow while the same SQL is fast manually. What differs?

---

## 10. Spring and Spring Boot

218 questions

### Easy

- **[14]** @Component vs @Service vs @Repository vs @Controller: what is the difference?
- **[8]** What are the bean scopes in Spring? Explain singleton, prototype, request and session.
- **[7]** What is dependency injection, and why do we use it?
- **[6]** Spring vs Spring Boot: what is the difference?
- **[6]** @Primary vs @Qualifier: what is the difference, and how do they resolve bean conflicts?
- **[6]** What is @Transactional, and why do we use it?
- **[5]** Which Spring Boot annotations do you use most, and what are they for?
- **[4]** What is the difference between @Bean, @Component and @Configuration?
- **[4]** What is the difference between @RestController and @Controller?
- **[3]** Explain IoC (Inversion of Control) and dependency injection.
- **[3]** What is the @Component annotation?
- **[3]** What is Component Scanning?
- **[3]** What is the difference between @PathVariable and @RequestParam?
- **[2]** Which annotation injects values from application.properties or application.yml?
- **[2]** What is Spring, and why do we use it?
- **[2]** What is Spring Boot?
- **[2]** What does @Autowired do, and how does autowiring work?
- **[2]** What is @Qualifier, and how does it work with @Autowired?
- **[2]** What is @RestController?
- **[2]** What is @SpringBootApplication, and which annotations does it combine?
- **[2]** What are Spring Profiles, and why do we use them?
- **[2]** What is the difference between application.properties and application.yml?
- **[2]** What is @RequestMapping, and when do we use it?
- **[2]** What is @RequestParam?
- **[2]** What is @RequestBody?
- **[2]** What is a Spring bean, and how is it created?
- **[2]** Fat JAR vs normal JAR: what is the difference?
- **[2]** How do you use values from application.properties inside the service layer?
- **[1]** Spring vs Spring Boot vs Spring Cloud: what is the difference?
- **[1]** What is Spring Cloud?
- **[1]** What are the different types of Dependency Injection?
- **[1]** What happens if you do not use @Autowired in Spring?
- **[1]** Difference between @ComponentScan and @SpringBootApplication?
- **[1]** What is the purpose of Spring Boot Starters?
- **[1]** How do you read values from application.properties?
- **[1]** What is @PathVariable?
- **[1]** What is the difference between @RequestParam and @RequestBody?
- **[1]** Class-level vs method-level mapping (@RequestMapping, @PostMapping): what is the difference?
- **[1]** What is @PatchMapping and when should it be used?
- **[1]** What is Spring MVC?
- **[1]** How do you validate input with @Valid?
- **[1]** What are @ControllerAdvice and @RestControllerAdvice?
- **[1]** Which Spring Boot and Spring Framework versions are you using?
- **[1]** What is the database layer in Spring Boot applications?
- **[1]** How do you create a primary key in an entity in Spring Boot?
- **[1]** In /employee/details/123, how do you read 123 as an employeeId in a Spring Boot controller?
- **[1]** What is config hot reload?

### Medium

- **[27]** How do you handle exceptions globally in Spring Boot (@ControllerAdvice)?
- **[19]** How does @Transactional work internally (proxies)?
- **[16]** Explain the complete Spring bean lifecycle, from creation to destruction (@PostConstruct, @PreDestroy, BeanPostProcessor).
- **[14]** How does Spring Boot auto-configuration work internally?
- **[11]** Why does calling an annotated method (such as @Transactional or @Async) from another method in the same class not work as expected?
- **[11]** What exactly happens when a Spring Boot application starts?
- **[10]** Why does @Transactional sometimes silently not work?
- **[10]** RestTemplate vs WebClient vs RestClient: which one would you use?
- **[9]** Two beans of the same type exist. How does Spring decide which one to inject, and how do you fix a conflict?
- **[8]** Which exceptions trigger rollback by default, and which do not?
- **[8]** How does dependency injection work internally in Spring?
- **[7]** REQUIRED vs REQUIRES_NEW: what is the difference, and what happens to the outer transaction?
- **[7]** Explain all 7 transaction propagation types.
- **[6]** How does Spring Boot decide which auto-configurations and beans to apply?
- **[6]** How does Spring Boot handle externalized configuration?
- **[5]** Constructor injection vs field injection: which is preferred, and why?
- **[5]** How does Spring Boot load profile-specific configuration for dev, QA, UAT and production?
- **[5]** What happens when application.yml and application.properties both exist? Which source has the highest priority?
- **[5]** How do you manage different configurations for dev, test and production?
- **[4]** What does the @Lazy annotation do?
- **[4]** How does Spring Boot manage dependency versions automatically?
- **[4]** How does @RequestBody work internally in Spring Boot?
- **[4]** Why can @Async still run synchronously, and how do you fix it?
- **[4]** How does Spring Boot detect and start embedded Tomcat?
- **[4]** How can you reduce the startup time of a Spring Boot application?
- **[4]** What is the difference between BeanFactory and ApplicationContext?
- **[4]** What happens if @PostConstruct throws an exception?
- **[3]** Why do custom exception handlers sometimes not trigger?
- **[3]** Which design patterns are used in the Spring Framework?
- **[3]** How do you handle circular dependencies in Spring Boot?
- **[3]** Why does @Value sometimes fail to inject properties?
- **[3]** What happens internally when you add the spring-boot-starter-web dependency?
- **[3]** Is a Spring singleton bean thread-safe? What happens when several threads use it?
- **[3]** Why does Spring Boot prefer convention over configuration?
- **[3]** How does centralized configuration work with Spring Cloud Config?
- **[3]** How do you safely reload configs without restarting?
- **[3]** How do you control thread usage in Spring Boot applications?
- **[3]** How does Spring Boot handle classpath scanning internally?
- **[3]** How do you avoid startup failure due to missing configs?
- **[3]** Filter vs interceptor: what is the difference?
- **[3]** How does Spring Boot remove the need for XML configuration?
- **[3]** Explain the complete Spring MVC request flow (DispatcherServlet to controller).
- **[3]** What are the most common Spring Boot mistakes that hurt performance or break production?
- **[3]** Why does Spring Boot retry DB connections on startup?
- **[3]** How do you implement multi-tenancy (tenant isolation, separate databases) in Spring Boot?
- **[2]** Why does a self-invocation silently skip the Spring proxy?
- **[2]** What happens during nested transactions?
- **[2]** How do you manage transactions in Spring Boot?
- **[2]** How does Spring Boot handle request lifecycle internally?
- **[2]** What happens internally when @SpringBootApplication runs?
- **[2]** How does Spring Boot load application.properties and application.yml?
- **[2]** How does Spring Boot create a DataSource automatically?
- **[2]** Why does @Transactional not work on private methods?
- **[2]** @ConfigurationProperties vs @Value: what is the difference, and which is better?
- **[2]** What will happen if you define @Controller, @Service, and @Repository over the same class?
- **[2]** How does Spring treat @Service and @Repository internally? What is exception translation in @Repository?
- **[2]** What is the difference between a @Configuration class and a normal class?
- **[2]** Is @FunctionalInterface mandatory? What happens if you leave it out?
- **[2]** Is singleton the recommended bean scope? Which scope is preferred, and why?
- **[2]** What happens when a prototype-scoped bean is injected into a singleton bean?
- **[2]** What is the difference between @RequestMapping and @PathVariable?
- **[2]** Why does Spring prefer interfaces and proxies?
- **[2]** How does Spring Boot choose the server port?
- **[2]** How does exception translation work in Spring Data?
- **[2]** How do you fetch customer details by customer ID from the database in Spring Boot? Is the repository layer enough?
- **[1]** What is the difference between constructor injection and setter injection?
- **[1]** Why is constructor injection preferred when applying Dependency Inversion?
- **[1]** Why can constructor injection make circular dependencies easier to detect?
- **[1]** What is the role of HandlerMapping and HandlerAdapter in Spring MVC?
- **[1]** What happens if an ApplicationEvent listener throws an exception?
- **[1]** How do you perform database validation before saving data?
- **[1]** How do you perform constructor injection without @Autowired?
- **[1]** What happens if two Spring beans have the same name but different implementations?
- **[1]** What's the difference between synchronous and asynchronous processing in Spring Boot?
- **[1]** How do you customize or exclude an auto-configuration?
- **[1]** What happens when you exclude an auto-configuration class?
- **[1]** What happens when your Spring Boot application has multiple DataSource beans?
- **[1]** What happens to a transaction when an exception is caught inside the @Transactional method?
- **[1]** How do Spring Boot dependency injection and interfaces help achieve SOLID principles?
- **[1]** What happens when a configuration property is missing but the application uses @Value("${some.property}")?
- **[1]** What happens if @Component is used instead of @Repository?
- **[1]** What is the purpose of Prototype scope?
- **[1]** What is the difference between the Java Singleton pattern and the Spring singleton bean scope?
- **[1]** What happens if a request-scoped bean is injected into a singleton?
- **[1]** How do you make a prototype-scoped bean behave as a prototype inside a singleton bean?
- **[1]** How do you manage sessions in Spring Boot?
- **[1]** What are session bean types in Spring Boot?
- **[1]** How does @Async work internally? Does it use threads?
- **[1]** How does @Async work, and why is the default thread pool risky in production?
- **[1]** CompletableFuture vs @Async: when and why would you use each?
- **[1]** An @Async method throws an exception and nobody catches it. What happens?
- **[1]** How does thread pool configuration affect Spring Boot performance?
- **[1]** How would you configure multiple databases in a Spring Boot application?
- **[1]** How would Virtual Threads improve a Spring Boot application?
- **[1]** How would you measure Spring Boot application performance?
- **[1]** Explain @Transactional propagation and isolation levels with a practical example.
- **[1]** What happens when you call a Spring Boot API (controller, service, repository)?
- **[1]** What is Flux?
- **[1]** When you inject an interface instead of a concrete class, what is Spring actually injecting?
- **[1]** When would you use @EventListener versus @TransactionalEventListener?
- **[1]** What happens if two @Scheduled methods trigger at exactly the same time?
- **[1]** What actually happens when one @Bean method calls another @Bean method?
- **[1]** Does @Transactional(readOnly = true) actually prevent database writes?
- **[1]** What is AOP (Aspect-Oriented Programming)? Explain with a real use case.
- **[1]** What are the use cases of Spring AOP?
- **[1]** What is a view resolver, and where is it used?
- **[1]** How does Spring Boot serialize Java objects into JSON?
- **[1]** What is the real use of CommandLineRunner?
- **[1]** Difference between @EnableAutoConfiguration and @Import?
- **[1]** What does the NESTED propagation type use internally?
- **[1]** How would you optimize a Spring Boot REST API?
- **[1]** Why is Spring Boot preferred for cloud-native apps?
- **[1]** How does Garbage Collection affect Spring Boot performance?
- **[1]** How does Spring Boot handle logging by default?

### Advanced

- **[5]** Why should you avoid calling an external API inside a database transaction?
- **[3]** How do you detect bean initialization issues in large applications?
- **[3]** How does Spring Boot decide the order of auto-configurations?
- **[3]** Why does @ConfigurationProperties fail silently?
- **[3]** What happens if a BeanFactoryPostProcessor fails?
- **[3]** What is the role of SpringFactoriesLoader?
- **[3]** What causes duplicate bean registration in multi-module projects?
- **[3]** What is the real impact of using too many interceptors?
- **[3]** When would you choose WebFlux over Spring MVC, and when would WebFlux make things worse?
- **[2]** What is transaction synchronization?
- **[2]** Why can the order of beans or configuration classes change how an application behaves?
- **[1]** What is TransactionSynchronizationManager, and when would you use it?
- **[1]** Why can SmartInitializingSingleton trigger expensive database calls before your application is actually ready?
- **[1]** Why can an event published inside a transaction be processed even when the transaction eventually rolls back?
- **[1]** What do read-only transactions actually optimize?
- **[1]** Why do circular dependencies sometimes work, and sometimes stop Spring Boot from starting?
- **[1]** When would you deliberately avoid Spring's dependency injection?
- **[1]** Why does declaring a BeanFactoryPostProcessor as a non-static @Bean sometimes break @Value placeholder injection?
- **[1]** How do ApplicationContextInitializer, BeanFactoryPostProcessor, and BeanPostProcessor execute during the Spring lifecycle?
- **[1]** How does @Configuration(proxyBeanMethods = false) improve startup performance, and what trade-offs does it introduce?
- **[1]** Why can @Lazy fix a startup problem but introduce a runtime failure later?
- **[1]** Why can Spring's default singleton scope still result in multiple instances of a bean?
- **[1]** Why does Spring use scoped proxies for request/session-scoped dependencies?
- **[1]** How does backpressure matter in a reactive Spring application?
- **[1]** Why can reactive programming still block and destroy the performance benefits of WebFlux?
- **[1]** A bean is successfully created, but Spring injects a proxy instead of the actual object. Why?
- **[1]** What happens when @TransactionalEventListener(phase = AFTER_COMMIT) is used but the transaction never commits?
- **[1]** Why can @TransactionalEventListener(AFTER_COMMIT) silently stop working in asynchronous event processing?
- **[1]** What happens if a request arrives while a required Spring bean is still initializing?
- **[1]** How can a custom FactoryBean accidentally bypass Spring AOP proxy creation?
- **[1]** How do frameworks like Spring use Reflection internally?
- **[1]** Why does a manually instantiated bean (new MyService()) never receive dependency injection or AOP advice?
- **[1]** How does Spring decide between JDK Dynamic Proxy and CGLIB, and what production issues can that choice introduce?
- **[1]** What happens when two auto-configurations define the same bean with conflicting conditions?
- **[1]** How do you process millions of records efficiently using Spring Batch?
- **[1]** How would you design a maintainable Spring Boot application?
- **[1]** Spring Boot 2 vs 3 vs 4: which one should you choose?
- **[1]** How do you implement API versioning at scale in Spring Boot?
- **[1]** Why can graceful shutdown still leave some requests or background tasks incomplete?
- **[1]** Why can a poorly written OncePerRequestFilter execute multiple times for a single request?
- **[1]** Why can returning a new object from a custom BeanPostProcessor silently remove @Transactional, @Cacheable, and @Secured proxies?

### Scenario questions (16)

#### Easy

- **[3]** You changed application.properties, but nothing changed in production. Why?
- **[2]** A method marked with @Transactional updates only part of the data before an exception. Will everything roll back?

#### Medium

- **[17]** Your scheduled Spring Boot job executes twice. How would you prevent duplicate execution?
- **[9]** @Transactional is present, but the transaction does not roll back. Why?
- **[6]** A Spring Boot service starts returning random 500 errors. Where do you begin?
- **[4]** Spring Boot startup time jumps from 15 seconds to several minutes. How would you investigate?
- **[2]** How would you scale a Spring Boot application handling increased traffic?
- **[1]** Your Spring Boot application starts successfully, but the first API request fails because a required external service is unavailable. How would you design startup and dependency checks?
- **[1]** @RequestBody validation works on one endpoint but not on another. Why?
- **[1]** If you had to review a Spring Boot application before it went into production, what are the first 10 things you would inspect?
- **[1]** How would you handle 50,000 requests per second on a Spring Boot service?
- **[1]** What steps would you take before scaling a Spring Boot application?

#### Advanced

- **[3]** How do you debug a deadlock in a Spring Boot service?
- **[2]** Your Spring Boot application receives SIGTERM while requests are still running. What should happen?
- **[1]** @Transactional boundaries of a microservice are not working in production. How do you debug proxy and propagation issues?
- **[1]** Your application is receiving 5,000 requests at the same time. How does Spring Boot handle them?

---

## 11. Spring Security and Login

55 questions

### Easy

- **[6]** Authentication vs authorization: what is the difference?
- **[3]** What is a JWT, and how does it work?
- **[2]** How do you store passwords in the database?
- **[1]** What is Spring Security?
- **[1]** What are the parts of a JWT token?
- **[1]** What is the difference between encryption and decryption?
- **[1]** How does Single Sign-On (SSO) work?
- **[1]** How do you authenticate an API?
- **[1]** What is the difference between OAuth and OAuth 2.0?
- **[1]** What is zero trust security?
- **[1]** JWT vs OAuth vs SAML: what is the difference?
- **[1]** What is RSA, and where is it used?
- **[1]** What is mTLS?

### Medium

- **[10]** How do you secure microservices (JWT, OAuth2, API Gateway)?
- **[9]** How do you implement JWT authentication in Spring Security? Explain the full flow.
- **[7]** OAuth2 vs JWT: what is the difference?
- **[7]** How do you secure REST APIs with Spring Security, JWT and OAuth2?
- **[7]** How do you handle token expiry and refresh tokens?
- **[6]** How did you implement authentication and authorization in your project?
- **[5]** How do you secure service-to-service calls (JWT, OAuth2 or mTLS)?
- **[4]** How do you manage secrets and keep them safe across environments?
- **[3]** How does the Spring Security filter chain work?
- **[2]** How is a JWT generated, used and stored in your project?
- **[2]** What is method-level security, and how do you use @PreAuthorize and @PostAuthorize?
- **[2]** Have you implemented RBAC using Spring Security?
- **[2]** How do you make sure no external person can call the health-check URL of your service?
- **[2]** What are the challenges of stateless authentication?
- **[1]** How do you secure your Java application?
- **[1]** Explain how Spring Security, JWT and OAuth2 work together.
- **[1]** JWT vs session-based authentication: what is the difference?
- **[1]** Explain OAuth2 Authorization Code Flow end-to-end.
- **[1]** Where should authentication happen in a microservices architecture?
- **[1]** What information is stored in the Authentication object?
- **[1]** How is CSRF protection implemented?
- **[1]** JWT vs opaque tokens: what is the difference?
- **[1]** What happens at the /token endpoint?
- **[1]** What happens at the /authorize endpoint?
- **[1]** What is token introspection and when should it be used?
- **[1]** How do you debug CORS issues?
- **[1]** How do you secure client secrets and sensitive user data?
- **[1]** What is the role of AuthenticationManager and AuthenticationProvider?
- **[1]** How do Resource Servers validate tokens?

### Advanced

- **[1]** Stateless Auth: How do you secure microservices using OAuth2/JWT with Spring Security 6 without creating bottlenecks?
- **[1]** How do you optimize token validation in high-traffic microservices?
- **[1]** How do you secure service-to-service communication in a zero-trust architecture?

### Scenario questions (10)

#### Easy

- **[1]** How do you debug authentication failures?
- **[1]** What do you do if JWT tokens expire too often?
- **[1]** A secret is exposed in application logs. What should happen immediately?

#### Medium

- **[2]** APIs randomly return 401 or 403 errors, although the logic has not changed. What could be the reason?
- **[1]** Your login API is attacked with repeated requests. What will you do?
- **[1]** If a secured API starts rejecting valid tokens, what steps will you take to diagnose the issue?

#### Advanced

- **[1]** Authentication succeeds, but authorization fails only on certain pods. What would you compare?
- **[1]** How would you design authorization when permissions can change without redeploying the application?
- **[1]** How would you stop one customer from seeing another customer's data, even when both are logged in?
- **[1]** An API receives valid requests from an unexpected client. How would you investigate?

---

## 12. REST APIs

72 questions

### Easy

- **[3]** What is HTTP status code 204?
- **[3]** What is the difference between REST and gRPC?
- **[2]** What is a path variable (@PathVariable)?
- **[2]** What is the difference between PUT and PATCH?
- **[2]** For creating an Order API, which HTTP method and endpoint would you use?
- **[2]** What is API throttling?
- **[1]** What is a RESTful API?
- **[1]** Which HTTP status codes would you return from an API, and when?
- **[1]** What is the difference between HTTP and HTTPS?
- **[1]** What is the difference between REST and SOAP?
- **[1]** What is the difference between the HEAD and OPTIONS methods?
- **[1]** What is API versioning and why is it important?
- **[1]** Which HTTP methods are idempotent by definition (GET, PUT, DELETE and so on)?
- **[1]** PUT vs PATCH vs DELETE: which ones are idempotent in real systems?
- **[1]** Content-Type vs Accept headers: what is the difference, and who sets each one?

### Medium

- **[17]** How do you design an idempotent REST API, for example for payments or order creation?
- **[5]** Explain the complete request flow in a Spring Boot application, from client to database and back.
- **[3]** How do you version a REST API without breaking existing clients?
- **[3]** How do you change an API or add a new field without breaking existing clients?
- **[3]** How do you integrate third-party APIs or data in your project?
- **[2]** How does pagination work in Spring Boot, and how does the database know to fetch only 10 records?
- **[2]** How does JSON serialization and deserialization work, and how does it affect API performance?
- **[2]** What changed when you moved from the V1 API to the V2 API?
- **[2]** How do you handle API versioning in microservices, including V1 and V2 at the same time?
- **[2]** How do you send a message to a REST API endpoint, and what is the difference between HttpClient and RestTemplate?
- **[1]** What are HTTP/2 and HTTP/3?
- **[1]** What are common mistakes in REST API design?
- **[1]** What are the most common causes of slow API response times?
- **[1]** How does connection pool exhaustion affect API performance?
- **[1]** Jackson vs alternative JSON serialization approaches?
- **[1]** Pagination vs fetching the full dataset: when do you use each?
- **[1]** What functional and non-functional requirements would you clarify before developing a new REST API?
- **[1]** What do you do if one API depends on the response of another API?
- **[1]** exchange() vs execute() in RestTemplate: what is the difference?
- **[1]** How would you optimize a high-throughput REST API?
- **[1]** How do you design scalable REST APIs?
- **[1]** How would you design a REST endpoint like /employee/details/123?city=kolkata?
- **[1]** What are the best practices for REST APIs?

### Advanced

- **[1]** What happens when both V1 and V2 APIs need to be supported permanently?
- **[1]** consumes vs produces: what is the difference, and how does content negotiation work?

### Scenario questions (32)

#### Easy

- **[11]** A customer clicks Submit twice and two requests reach the backend. How do you prevent a duplicate transaction?
- **[8]** Your API or application works locally but fails in production or after deployment. What would you check first?
- **[2]** How do you improve the performance of an existing application?

#### Medium

- **[28]** Your API suddenly becomes slow in production (for example from 200 ms to 5 seconds). How do you find the bottleneck?
- **[13]** How do you handle duplicate API requests (request deduplication) in Spring Boot?
- **[9]** Your API or service is slow, but CPU and memory look normal or low. Where do you start?
- **[7]** Your API is fast locally but slow in production. How do you trace the cause?
- **[7]** The client gets a timeout, but the server may already have finished the work. How do you make a retry safe?
- **[6]** Your API suddenly receives 10 times more traffic. What will you do?
- **[5]** The database query is fast, but the API is slow. Where else could the bottleneck be?
- **[4]** Your REST API returns 200 OK, but the database update never happens. How is that possible?
- **[4]** An API is normally fast but very slow under heavy traffic. How do you debug it?
- **[4]** An API returns correct data, but its response time keeps changing. Why?
- **[3]** Two requests create the same order at almost the same time. How do you prevent duplicates?
- **[3]** How do you handle large payloads without hurting performance?
- **[2]** How would you support large file uploads with async processing and an instant success response?
- **[2]** Users are reporting timeouts, but your server doesn't show high CPU usage. What would you investigate?
- **[2]** Your API returns 502 or 503 errors in production. What would you investigate first?
- **[1]** Design a transactional money transfer API that is idempotent.
- **[1]** The API response size suddenly grows 20 times. How would you find the cause?
- **[1]** If multiple API calls are causing latency, how would you optimize them?
- **[1]** A background job affects API response time. How do you isolate it?
- **[1]** A REST API takes 30 seconds because it calls three downstream services. How would you optimize it?
- **[1]** A very large number of requests hit your API at the same time. What could become the bottleneck?
- **[1]** How would you optimize an API that returns millions of database records?
- **[1]** A banking application in production loads slowly. How will you debug it?

#### Advanced

- **[7]** How do you find out whether latency comes from Java code, the database, the network or an external service?
- **[5]** An API works internally but fails behind the API gateway. What would you investigate?
- **[2]** The p99 latency of your service suddenly doubles while CPU stays normal. Where do you investigate first?
- **[1]** Your application response time increases every evening at the same time. How would you debug this pattern?
- **[1]** An API slows down every 15 minutes. What could cause a periodic spike?
- **[1]** Only large payloads fail under load. What limits would you investigate?

---

## 13. Microservices

130 questions

### Easy

- **[21]** What is an API gateway, and why do we need it in microservices?
- **[11]** What is the difference between monolithic and microservices architecture, and when would you choose each?
- **[11]** What is the Saga pattern? Explain it with an example.
- **[10]** What is idempotency, and why is it important in distributed systems?
- **[10]** How do microservices communicate with each other?
- **[7]** What is the Circuit Breaker pattern, and why is it important?
- **[6]** What is service discovery, and why do we use it?
- **[5]** What is load balancing?
- **[5]** What is CQRS?
- **[4]** What are microservices?
- **[3]** What are the main challenges and disadvantages of microservices?
- **[3]** What is the Retry pattern, and what is exponential backoff?
- **[3]** What is eventual consistency, and how do you handle it?
- **[2]** What are the advantages of microservices?
- **[2]** How does the frontend communicate with the backend services?
- **[2]** What are synchronous and asynchronous communication in microservices?
- **[2]** What is a fallback mechanism, and how do you design one?
- **[2]** What are the core components of a microservices architecture?
- **[1]** What is a distributed transaction?
- **[1]** What is Eureka Server?
- **[1]** What is OpenFeign?
- **[1]** What is fault tolerance?
- **[1]** What is a timeout in microservices communication?
- **[1]** What is event sourcing?
- **[1]** What are cascading failures?
- **[1]** What is an idempotency key and why is it used?
- **[1]** What is two-phase commit?
- **[1]** What is graceful degradation?
- **[1]** What is chaos engineering?

### Medium

- **[15]** How do you implement a circuit breaker with Resilience4j?
- **[11]** When would you use synchronous and when asynchronous communication between microservices?
- **[11]** Circuit breaker vs retry vs timeout vs bulkhead: when should you use each?
- **[10]** How do you keep data consistent across services?
- **[8]** How do you handle distributed transactions across microservices?
- **[7]** How do services find each other at runtime (client-side vs server-side service discovery)?
- **[6]** How do you handle failures between microservices?
- **[6]** Which design patterns are most used in microservices? Give examples.
- **[6]** How do you achieve fault tolerance in microservices?
- **[5]** How do you give several services one common configuration (config server vs local configuration)?
- **[5]** How do you prevent cascading failures?
- **[4]** How do you retry safely without creating duplicates (idempotency)?
- **[4]** Saga pattern vs two-phase commit (2PC): what are the trade-offs?
- **[3]** Database per service vs a shared database: when would you choose each?
- **[3]** How do you implement distributed locking in Spring Boot?
- **[3]** How does load balancing work with Spring Cloud LoadBalancer, and how is it different from Ribbon?
- **[3]** What belongs inside an API gateway, and what should stay out of it?
- **[3]** Explain the circuit breaker with a real failure scenario.
- **[3]** How do you set up service discovery with Eureka?
- **[3]** Where would you store idempotency keys, and how do you handle two requests with the same key at once?
- **[3]** How do you handle partial failures in dependent services?
- **[3]** What is backpressure, and how do you handle it?
- **[2]** What is the Database per Service pattern?
- **[2]** What are compensating transactions?
- **[2]** What are distributed locks, and why are they needed in microservices?
- **[2]** How do you reduce latency between microservices?
- **[2]** What is the difference between an API gateway, service discovery and a load balancer?
- **[2]** What is Client-Side vs Server-Side Load Balancing?
- **[2]** How does Saga maintain data consistency across multiple microservices?
- **[2]** When would you choose the Saga pattern instead of a distributed database transaction?
- **[2]** When would you use the Saga pattern, and what do you do if a compensation step fails?
- **[2]** What is the Bulkhead Pattern?
- **[2]** CQRS and event sourcing: when and why would you use them?
- **[2]** What happens when a downstream service times out?
- **[2]** How do you design a microservice from scratch?
- **[2]** How would you design a scalable and reliable microservices application?
- **[1]** What is eventual vs strong consistency?
- **[1]** What is the sidecar pattern?
- **[1]** What is Spring Cloud Sleuth?
- **[1]** Which fault tolerance library have you used in Spring Boot?
- **[1]** Why is Spring Boot perfect for microservices?
- **[1]** How does an API gateway handle authentication, authorization, routing, rate limiting, load balancing and request aggregation?
- **[1]** When should you choose Microservices?
- **[1]** When would you choose NoSQL over SQL for a microservice?
- **[1]** How would you design resilient communication between microservices?
- **[1]** How do you implement service discovery, central configuration and load balancing together?
- **[1]** How long should idempotency data be retained?
- **[1]** How do payment gateways use idempotency?
- **[1]** Who should generate the request ID or idempotency key: the frontend or the backend?
- **[1]** What problems occur if APIs are not idempotent?
- **[1]** What is a retry storm?
- **[1]** How would you design retry logic for a failing downstream service without creating a retry storm?
- **[1]** How do filters, interceptors, and API gateways complement each other?
- **[1]** How can filters or interceptors be used for idempotency?
- **[1]** How do microservices interact with external legacy systems?
- **[1]** How do timeouts prevent resource exhaustion?
- **[1]** How do you aggregate responses from multiple services?
- **[1]** What are common production issues in microservices?

### Advanced

- **[4]** How would you implement the Outbox pattern in Spring Boot, and why does it exist?
- **[4]** How do you implement Saga orchestration vs choreography in Spring Boot microservices?
- **[1]** In an event aggregator, where would you store intermediate events, and why?
- **[1]** How do you implement CQRS in Spring Boot, and what trade-offs come with it?
- **[1]** How would you safely migrate a large Spring Boot application from a monolith toward microservices?
- **[1]** How would you implement distributed locking without creating a bottleneck?
- **[1]** When would you choose optimistic locking, pessimistic locking, or an application-level distributed lock?
- **[1]** How do you test distributed transactions (Saga, failure cases, idempotency)?
- **[1]** How would you build an idempotency layer handling millions of requests daily?
- **[1]** Retry vs circuit breaker: how can wrong settings hurt performance?
- **[1]** How would you scale a microservice to handle millions of requests per minute while maintaining consistency?
- **[1]** How would you implement the Saga pattern for an order flow that spans several services?

### Scenario questions (31)

#### Easy

- **[2]** The port or IP of a microservice changes. How do other services still find the correct instance?
- **[1]** What do you do if a third-party API fails?
- **[1]** One microservice must talk to another. Would you choose REST, Kafka or gRPC, and why?

#### Medium

- **[24]** One downstream service becomes slow. How do you stop it from affecting your entire application?
- **[14]** A request passes through many microservices. How would you trace it end to end and find where the delay or loss is?
- **[7]** One microservice goes down and others start failing. How do you protect the system?
- **[6]** A retry mechanism starts creating duplicate transactions. What is wrong, and how do you fix it?
- **[5]** Health checks pass, but users still get failures or timeouts. How would you troubleshoot it?
- **[3]** One microservice goes down in the middle of an order transaction. How should the system behave?
- **[3]** Users face intermittent timeouts and failures between services. How would you troubleshoot it?
- **[3]** Two microservices must save related data together, but there is no distributed transaction and one call can fail. How would you design it?
- **[2]** One service suddenly receives much more traffic than the others. How would you handle it?
- **[2]** A service crashes only under heavy load. How would you find the real cause?
- **[2]** A payment succeeds, but the order service never gets the confirmation (or your service crashes before replying). How do you handle this?
- **[2]** A service randomly stops responding. What could be happening?
- **[2]** How would you limit which users, or how many users, can access your microservice?
- **[1]** A failure happens in the middle of a multi-step operation. How would you make sure the system doesn't end up in a broken state?
- **[1]** Payment succeeds, but the database transaction later rolls back. What happens?
- **[1]** createOrder() has 3 steps: save the order, call the payment service, update the payment status. What happens if one step fails?
- **[1]** Your API depends on another service that fails from time to time. How do you add resilience and retries?
- **[1]** Your service suddenly starts timing out under load. What's the first thing you'd investigate?
- **[1]** If a team is stuck on a monolith, how will you identify if microservices are worth adopting?
- **[1]** Two microservices need to talk reliably. Which patterns will you apply?

#### Advanced

- **[7]** Retries are making an outage worse. What happened, and how do you fix it?
- **[3]** Circuit breakers are configured, but cascading failures still happen. Why?
- **[1]** In an order system, inventory, payment and invoice run as separate services. How would you use Spring Events or AOP to build this?
- **[1]** How would you maintain consistency in a globally distributed Spring Boot system?
- **[1]** Two requests hit two different servers at the same time. How do you make sure only one succeeds?
- **[1]** Your microservices have become tightly dependent on each other. How would you identify and prevent a Distributed Monolith?
- **[1]** A distributed lock expires while work is still running. What risks exist?
- **[1]** A rate limiter works on one instance but fails across 20 instances. Why?

---

## 14. Kafka and Messaging

110 questions

### Easy

- **[6]** What is Apache Kafka, and why is it used?
- **[6]** What is a partition in Kafka, and why are partitions used?
- **[5]** What is the replication factor? What does replication factor 3 mean?
- **[4]** What is a consumer group in Kafka, and why is it needed?
- **[3]** What is an offset in Kafka?
- **[2]** What is event-driven architecture?
- **[2]** What is a topic in Kafka?
- **[2]** What is a Kafka broker?
- **[2]** What is consumer lag, and how do you monitor it?
- **[2]** Have you worked with Kafka or RabbitMQ?
- **[1]** What is an event/message in Kafka?
- **[1]** What is the difference between a topic and a partition?
- **[1]** What is a Kafka cluster?
- **[1]** What is a Kafka producer?
- **[1]** What is a Kafka consumer?
- **[1]** What are broker, topic, partition, producer, consumer and consumer group?
- **[1]** What is RabbitMQ?
- **[1]** What happens when a consumer consumes a message from a queue?
- **[1]** What is the difference between a Kafka topic and a queue?

### Medium

- **[13]** REST vs messaging (Kafka or RabbitMQ): when would you choose each for communication between services?
- **[12]** How do you prevent duplicate message processing in Kafka consumers (idempotent consumer)?
- **[9]** How does Kafka guarantee message ordering?
- **[7]** At-most-once vs at-least-once vs exactly-once delivery: what is the difference?
- **[6]** Kafka vs RabbitMQ (and ActiveMQ): what is the difference, and why choose Kafka?
- **[5]** How do you build an event-driven architecture with Kafka?
- **[5]** What happens if a consumer processes a message but crashes before committing the offset?
- **[5]** What is a dead letter queue or dead letter topic, and when do you use it?
- **[4]** What happens if a Kafka consumer crashes while processing a message?
- **[4]** Why use the order ID as the Kafka message key?
- **[3]** Why is Kafka so fast compared with other messaging systems?
- **[3]** Explain the Kafka architecture and its main components.
- **[3]** Auto offset commit vs manual offset commit: what is the difference?
- **[3]** What is consumer rebalancing?
- **[3]** How are partitions assigned to consumers?
- **[3]** What is the difference between leader and follower replicas?
- **[3]** What are producer acknowledgements? Explain acks=0, acks=1 and acks=all.
- **[3]** What is log compaction, and how is it different from log retention?
- **[2]** How does Kafka work, and how does it deliver messages?
- **[2]** What is \_\_consumer_offsets, and how are consumer offsets stored?
- **[2]** How do you avoid duplicate messages from the producer, for example during retries?
- **[2]** Consumer groups vs partitions in Kafka: how do they work together, and how is rebalancing handled?
- **[2]** How do you configure Kafka producers and consumers in Spring Boot?
- **[2]** What is the purpose of a message key in Kafka?
- **[2]** What is an idempotent producer?
- **[2]** What happens when a Kafka broker fails?
- **[2]** What happens when a partition leader fails?
- **[2]** What is an in-sync replica (ISR)?
- **[2]** How does Kafka ensure fault tolerance?
- **[2]** How do you handle poison messages (messages that always fail)?
- **[2]** What is producer batching? What do batch.size and linger.ms do?
- **[2]** How would you publish a Kafka event only after a successful DB commit?
- **[2]** What problems did Kafka solve in your project?
- **[2]** How do you scale Kafka consumers for high traffic?
- **[1]** How do you build asynchronous communication using Spring Cloud Stream?
- **[1]** What happens to message processing during a consumer rebalance?
- **[1]** When does a consumer rebalance happen?
- **[1]** How does a Kafka Consumer read messages?
- **[1]** How does a Kafka Producer send messages?
- **[1]** How do you create a Kafka Consumer using @KafkaListener?
- **[1]** How does a producer choose a partition?
- **[1]** What happens when messages are sent without a key?
- **[1]** Can Kafka guarantee global ordering with 6 partitions?
- **[1]** What happens when a topic has multiple partitions?
- **[1]** What is min.insync.replicas?
- **[1]** How do you handle retries in Spring Kafka?
- **[1]** How do you implement a dead letter queue and retries?
- **[1]** Trade-offs between Kafka vs Redis Pub/Sub for event streaming.
- **[1]** Why does Kafka use a pull model?
- **[1]** When can Kafka lose messages?
- **[1]** How are messages stored on disk?
- **[1]** What are log segments in Kafka?
- **[1]** How do you prevent duplicate processing during a consumer rebalance?
- **[1]** What is the difference between point-to-point and publish-subscribe messaging?

### Advanced

- **[2]** How does Kafka ensure message ordering and exactly-once delivery?
- **[1]** What are Kafka transactions?
- **[1]** Design a Kafka-based microservice architecture; handle ordering guarantees, duplicates, and scaling consumers.
- **[1]** How does leader election work in Kafka?
- **[1]** What is unclean leader election?
- **[1]** How does Kafka use sequential disk I/O?
- **[1]** How does Kafka use OS page cache?
- **[1]** What is KRaft, and why was ZooKeeper removed?
- **[1]** How can you reduce unnecessary rebalancing?
- **[1]** What is Cooperative Rebalancing?
- **[1]** Why is traditional rebalancing considered expensive?
- **[1]** How would you design an order, payment and inventory flow using Kafka?
- **[1]** How do you handle Kafka schema evolution without breaking consumers?
- **[1]** How do you achieve exactly-once business processing? *(needs check: the question is cut off in the source file)*

### Scenario questions (23)

#### Easy

- **[5]** A topic has 6 partitions but the group has more consumers (8 or 10). What happens?
- **[3]** A consumer dies. Is only that consumer's partition reassigned?
- **[2]** A topic has 6 partitions. How many consumers should you have?
- **[2]** A topic has 6 partitions but only 2 consumers. Will some partitions stay unused?
- **[2]** Service A posts a message to a Kafka topic of service B. How does B read it and post it to the REST API of service C?

#### Medium

- **[13]** Kafka consumer lag keeps increasing, even though the consumers look healthy. How would you investigate and fix it?
- **[4]** The same Kafka message is processed twice. How would you handle it?
- **[2]** Message ordering breaks between asynchronous services. Why, and how would you fix it?
- **[2]** You read an XML message from Kafka, convert it, save it to the database, but publishing it to the next topic fails. How do you roll back or handle this?
- **[2]** One message must be read asynchronously by 5 different microservices. Which approaches can you take, and why?
- **[1]** Messages are coming into your queue faster than your application can process them. What would you do?
- **[1]** An order is saved in the database, but its Kafka event is missing. How do you solve this?
- **[1]** What happens if a transaction publishes a Kafka event but the database commit fails?
- **[1]** A message is consumed successfully, but the business operation executes twice. Where do you investigate?
- **[1]** How do you prevent duplicate payment processing with Kafka?

#### Advanced

- **[2]** A consumer fails in the middle of a batch or transaction. How do you safely reprocess the messages?
- **[1]** Event A arrives before Event B. How would you implement the Aggregator pattern?
- **[1]** One Kafka partition has much higher traffic than others. How would you fix it?
- **[1]** What would you do if a Kafka region goes down?
- **[1]** One consumer goes down and the whole group takes 15 seconds to recover. How would you cut this to 5 seconds?
- **[1]** Kafka shows zero lag, yet customers report delayed processing. How is that possible?
- **[1]** Messages are processed out of order after retries. How would you preserve ordering?
- **[1]** How do you handle thousands of events reaching an aggregator every second?

---

## 15. Caching and Redis

39 questions

### Easy

- **[2]** Have you worked with Redis or caching? What was your role?
- **[1]** Is Redis inside Spring Boot or an external system?
- **[1]** Does Redis automatically update when DB data changes?
- **[1]** When should you introduce caching?
- **[1]** What should you cache, and which entities should you cache?
- **[1]** What is Hazelcast?
- **[1]** What are the use cases of Redis caching?

### Medium

- **[5]** How do you handle cache invalidation when several application instances are running?
- **[4]** Why does @Cacheable sometimes not cache?
- **[4]** What caching strategies do you know (for example with Redis)?
- **[2]** Why use Redis instead of a local cache or ConcurrentHashMap?
- **[2]** How does caching improve database performance and reduce database load?
- **[2]** What is a cache stampede, and how do you prevent it?
- **[2]** How can unbounded or badly configured caches cause OutOfMemoryError?
- **[1]** Why does @Cacheable fail when the cached method is called from the same class?
- **[1]** Explain the Redis lifecycle. *(needs check: "Redis lifecycle" is not a standard term; it may mean how a key is stored, read and expired)*
- **[1]** How does Spring Boot communicate with Redis?
- **[1]** What properties/configuration are required for Redis integration?
- **[1]** Cache miss vs cache stampede: what is the difference?
- **[1]** When can caching actually make an application slower?
- **[1]** How does Spring Boot caching work? Explain with annotations.
- **[1]** @Cacheable vs @CachePut vs @CacheEvict: what is the difference?
- **[1]** Caffeine vs Redis: which would you choose?
- **[1]** What is API rate limiting with Redis?
- **[1]** What is a write-behind cache, and where is it useful?
- **[1]** What is a write-through cache?
- **[1]** What is cache breakdown?
- **[1]** What is a cache avalanche?
- **[1]** What is cache penetration?
- **[1]** What is TTL jitter in caching, and why do you use it?

### Advanced

- **[2]** Design a distributed caching strategy (invalidation, consistency, write-through vs write-behind, several regions).
- **[1]** What is distributed cache coherence?
- **[1]** How do you handle Hot Keys in Redis?

### Scenario questions (6)

#### Easy

- **[1]** The cache is not working. What do you check?

#### Medium

- **[13]** Users see stale data even though the database has been updated. How would you debug it?
- **[5]** Redis goes down. Should your application go down too? How would you design the fallback?
- **[2]** Redis is working, but database load is still 100%. What is wrong?
- **[1]** How do you debug Redis issues?
- **[1]** Why does a cache start returning stale data after a deployment?

---

## 16. Cloud, Docker, Kubernetes and CI/CD

104 questions

### Easy

- **[5]** Which AWS services do you use in your project (deployment, database, Java applications)?
- **[3]** What is blue-green deployment?
- **[2]** What is Docker?
- **[2]** What is the difference between a Docker image and a Docker container?
- **[2]** What is Amazon S3, and what are its use cases?
- **[1]** How do you check the memory of a server?
- **[1]** What are Security Groups?
- **[1]** What is the difference between Docker and Kubernetes?
- **[1]** What is Kubernetes?
- **[1]** What is the difference between continuous integration and continuous deployment?
- **[1]** What is a CI/CD pipeline?
- **[1]** What is feature toggle?
- **[1]** What is Amazon EventBridge?
- **[1]** What is Amazon CloudWatch?
- **[1]** What are the S3 storage classes?
- **[1]** When do you use the git cherry-pick command?
- **[1]** What is your branching strategy in Git?
- **[1]** What is containerization, and what are its use cases?
- **[1]** What is an Auto Scaling Group (ASG)?
- **[1]** IAM role vs IAM user: what is the difference?

### Medium

- **[6]** Blue-green vs canary vs rolling deployment: what is the difference?
- **[6]** How do you deploy a new version with zero downtime, and roll back if needed?
- **[4]** What happens to in-flight requests when a pod stops, and how do you do a graceful shutdown?
- **[3]** How do you deploy microservices with Docker?
- **[3]** How do you manage feature toggles safely?
- **[3]** How do you prevent breaking changes during deployments?
- **[3]** How would you design a highly available, fault-tolerant application on AWS (for example 99.9% availability)?
- **[3]** Explain a complete CI/CD pipeline for a Spring Boot microservice.
- **[3]** RDS vs Aurora vs DynamoDB: what is the difference, and when would you choose each?
- **[2]** What is your disaster recovery strategy?
- **[2]** How would you deploy a Spring Boot application using Docker and Kubernetes?
- **[2]** How do you deploy a Java application to production?
- **[2]** What is a multi-stage Docker build, and how does it reduce image size?
- **[2]** How do you store user details and passwords in AWS?
- **[2]** Kubernetes Deployment vs StatefulSet vs DaemonSet: what is the difference?
- **[2]** How does AWS Auto Scaling work?
- **[2]** What are S3 pre-signed URLs, and how do you use them for secure file uploads?
- **[2]** What happens from git push until the code is running in production?
- **[2]** What are liveness and readiness probes in Kubernetes?
- **[2]** How should you set JVM heap limits in Kubernetes so the pod is not OOMKilled?
- **[2]** EC2 vs ECS vs EKS vs Lambda: what is the difference?
- **[1]** What is Elastic Beanstalk, and when would you use it?
- **[1]** Security Group vs Network ACL?
- **[1]** How do you manage secrets securely in AWS?
- **[1]** How do you rollback safely?
- **[1]** How do you store application data in AWS?
- **[1]** How do you monitor a Spring Boot application on AWS?
- **[1]** How do you deploy a Spring Boot application on AWS?
- **[1]** How would you deploy Kubernetes on AWS?
- **[1]** How do you secure APIs using AWS services?
- **[1]** How do microservices communicate in AWS?
- **[1]** How do you process asynchronous events in AWS?
- **[1]** How does Amazon S3 achieve 99.999999999% durability?
- **[1]** How do you upload large files to S3?
- **[1]** S3 vs EBS vs EFS: what is the difference?
- **[1]** How would you deploy and scale a Java microservice on GCP?
- **[1]** How would you design a GitLab pipeline for build, test, and deployment?
- **[1]** How would you implement safe deployments through CI/CD?
- **[1]** How does a Jenkins pipeline work?
- **[1]** How to validate canary release?
- **[1]** How do you improve DynamoDB performance?
- **[1]** How does your Spring Boot application connect to the database hosted on AWS?
- **[1]** How would you migrate an on-premise Java application to AWS?
- **[1]** When would you choose Lambda over EC2?
- **[1]** ALB vs NLB: what is the difference?
- **[1]** SQS vs SNS: what is the difference?
- **[1]** When would you use Amazon MQ instead of SQS?
- **[1]** Standard queue vs FIFO queue: what is the difference?
- **[1]** What is AWS App Mesh?
- **[1]** How do you reduce AWS infrastructure costs?
- **[1]** What is autoscaling strategy?

### Advanced

- **[2]** How do you reduce long-term platform cost without reducing performance?
- **[1]** How would you design disaster recovery with almost no data loss?

### Scenario questions (31)

#### Easy

- **[1]** Why does a Java application behave differently in production than on your local machine?
- **[1]** CPU usage is high after a deployment. What will you check?
- **[1]** How do you debug network latency?
- **[1]** What do you do if the disk is full?

#### Medium

- **[8]** You add more pods, but response time does not improve or gets worse. What could be the bottleneck?
- **[6]** A Kubernetes pod keeps restarting, and the logs show nothing useful. How do you debug it?
- **[5]** Your service works in staging but randomly fails in production. Where do you start?
- **[4]** Response time increases right after a deployment. What do you check first, and how do you roll back safely?
- **[4]** A new deployment fails or breaks production. How would you troubleshoot it?
- **[3]** Why does your application behave differently after you scale the pods?
- **[3]** Your production server or application is down. What do you do first, and how do you stop it from happening again?
- **[1]** How would you troubleshoot a failing GitLab CI/CD pipeline?
- **[1]** Pods are Ready, but users still get errors. What does readiness actually guarantee?
- **[1]** An EC2 instance needs to access S3 securely. How would you configure it without storing credentials?
- **[1]** Your application behaves differently inside Docker than locally. Why?
- **[1]** One Kubernetes pod keeps crashing while the others work fine. How would you troubleshoot it?
- **[1]** A feature works in one pod but fails in another. What differences could exist?
- **[1]** Spring Boot API returns 500 only after deployment. How will you debug?
- **[1]** Users still hit old behavior after a new deployment. What went wrong?
- **[1]** A feature was deployed on Friday evening. On Monday everything is slow and nobody touched the code. What happened?
- **[1]** Restarting pods fixes performance temporarily. What does that tell you?
- **[1]** Why does a deployment suddenly increase 4xx errors instead of 5xx?
- **[1]** A circular dependency error appears after deployment. How would you resolve it?
- **[1]** How would you troubleshoot a production service running on GCP?

#### Advanced

- **[1]** Rollback fixes production, but root cause is unknown. How would you investigate safely?
- **[1]** A deployment passes health checks but causes production errors. What signals determine rollback?
- **[1]** Pods are healthy, CPU is low, but users get intermittent 504s. Where do you investigate?
- **[1]** How would you investigate memory issues in a Java application running inside Kubernetes?
- **[1]** One region works perfectly while another intermittently fails with identical code. What differs?
- **[1]** Only one customer experiences failures. How would you isolate a tenant-specific issue?
- **[1]** Different regions return different results. How would you isolate the cause?

---

## 17. Logging and Monitoring

42 questions

### Easy

- **[7]** What is Spring Boot Actuator, and how does it help in production monitoring?
- **[3]** What is Distributed Tracing?
- **[2]** How do you configure a health check in a Spring Boot application?
- **[2]** What is centralized logging, and how is it used in microservices?
- **[2]** What are health checks and heartbeats?
- **[1]** What are appenders in Log4j2?
- **[1]** What are the log levels in Log4j2?
- **[1]** What are correlation IDs?
- **[1]** What is p95 vs p99 latency?

### Medium

- **[11]** How do you handle logging and monitoring in microservices?
- **[8]** Which metrics do you monitor in production for a Spring Boot application and microservices?
- **[3]** What are the risks of enabling too many Actuator endpoints?
- **[3]** Why does logging behave differently in prod vs local?
- **[3]** Prometheus and Grafana vs the ELK stack: what is each used for in monitoring?
- **[2]** How do you find the slowest API endpoints?
- **[2]** How does distributed tracing work, and how do you implement it (Zipkin, Jaeger)?
- **[2]** How does Spring Boot Actuator work internally, and how does it expose health and metrics endpoints?
- **[1]** How do you propagate trace IDs across multiple microservices?
- **[1]** What is Zipkin?
- **[1]** How do you integrate ELK / EFK for centralized logging and faster incident diagnosis?
- **[1]** How to improve observability?
- **[1]** Why does logging become a performance killer in production?
- **[1]** How do you log exceptions without losing the root cause?
- **[1]** What are API SLAs, and how do you enforce them at runtime (Prometheus and Grafana)?
- **[1]** What if logs are not sufficient?

### Advanced

- **[2]** Why can distributed tracing disappear exactly during production incidents?
- **[2]** Propose a data observability framework: freshness SLOs, anomaly checks, lineage, and incident triage.
- **[1]** Why can overriding an auto-configured bean unintentionally disable metrics, tracing, or health checks?
- **[1]** Spring Boot 3.x Migration: How do you handle distributed tracing using Micrometer Tracing (replacing Spring Cloud Sleuth)?
- **[1]** Spring Boot Actuator: How do you expose custom metrics via Micrometer and secure Actuator endpoints in Kubernetes environments?

### Scenario questions (12)

#### Easy

- **[1]** How do you investigate application failures?

#### Medium

- **[6]** Logs exist everywhere, but following one request across services is still hard. What is missing?
- **[5]** A production issue appears only under heavy traffic and cannot be reproduced locally. How do you debug it?
- **[3]** Your Java API suddenly becomes slow in production. What JVM-level metrics would you check first?
- **[2]** Logs are missing in production but fine locally. What do you check first?
- **[2]** Users report failures, but the logs show no clear errors. How do you debug it?
- **[2]** Your application crashes without any clear error. How will you debug it?
- **[1]** Your API becomes slow only during peak traffic. Which metrics would you check?
- **[1]** You need to log every API request and response. What is the best approach?
- **[1]** Error rates are normal, but customer complaints increase. What metrics would you check?

#### Advanced

- **[1]** No exceptions appear in logs, but requests disappear. What observability gaps could hide the failure?
- **[1]** You see latency spikes from time to time. How do you design monitoring, alerts and dashboards to find the pattern?

---

## 18. Testing (JUnit, Mockito, Selenium)

52 questions

### Easy

- **[1]** What is ElementClickInterceptedException, and how do you resolve it?
- **[1]** What is the purpose of page objects in a framework?
- **[1]** Where do you use LinkedList concepts in automation?
- **[1]** What are the new features in Selenium 4?
- **[1]** Action vs Actions in Selenium: what is the difference?
- **[1]** How do you disable images in selenium ?
- **[1]** How do you wait for an element to become visible in Selenium?
- **[1]** Why do you use logging (Log4j2) in a Selenium framework?
- **[1]** Do you use XPath or CSS selectors in your framework, or both?
- **[1]** What is the normalize-space function in XPath, and what is it used for?
- **[1]** Which XPath functions do you know?
- **[1]** What is the difference between the Page Object Model and Page Factory?
- **[1]** What is ObjectMapper in REST Assured?
- **[1]** What does the 405 status code mean in Postman, and how do you fix it?
- **[1]** What is defect leakage?
- **[1]** How do you calculate defect leakage?
- **[1]** How do you run only the regression tests in TestNG?
- **[1]** What is invocationCount used for in TestNG?
- **[1]** Explain a test plan document.
- **[1]** Explain the test pyramid.
- **[1]** How do you use AutoIT to upload a file?
- **[1]** What is a Maven build?
- **[1]** What is code coverage?
- **[1]** What is line coverage?
- **[1]** What does mvn clean install do?

### Medium

- **[1]** How do you test private methods?
- **[1]** Should private methods be tested directly?
- **[1]** Have you ever used Reflection to invoke a private method during testing?
- **[1]** How can private method functionality be covered through public methods?
- **[1]** Have you worked with JMeter? What are thread groups and listeners?
- **[1]** What is the Page Factory design pattern?
- **[1]** Explain your test framework. Which design patterns do you use in it?
- **[1]** Test plan vs test strategy: what is the difference?
- **[1]** How would you handle flaky Playwright tests in CI/CD?
- **[1]** How do you handle elements whose attributes change dynamically in Selenium?
- **[1]** What causes flaky Selenium scripts, and how many ways are there to fix them?
- **[1]** Why do you use the ThreadLocal class in Selenium?
- **[1]** How do you handle elements inside a shadow DOM?
- **[1]** How do you write a Postman test to check the status code?
- **[1]** How do you re-run failed test cases in TestNG?
- **[1]** How do you read data from a table in Cucumber without a Scenario Outline?
- **[1]** How do you run tests in parallel in Cucumber?
- **[1]** Conditional hooks vs directional hooks in Cucumber: what is the difference? *(needs check: "directional hooks" is not a standard Cucumber term; it may mean tagged hooks)*
- **[1]** How do you run Selenium tests from Jenkins (CI/CD)?
- **[1]** How do you prepare manual test cases, and which test design techniques do you use?
- **[1]** How would you structure integration tests using Playwright?
- **[1]** How do you do data-driven testing in Postman?
- **[1]** How do you perform functional testing before handing over to QA?
- **[1]** How do you improve code coverage when the build fails?
- **[1]** How do you verify a method is called twice in Mockito?
- **[1]** How would you test a critical banking workflow end to end?
- **[1]** In which situations do you use PowerMock?

---

## 19. Spring AI

38 questions

### Easy

- **[2]** What is Spring AI, and why was it introduced?
- **[1]** What are AI Tools?
- **[1]** What is an AI Agent?
- **[1]** What is Model Context Protocol (MCP)?
- **[1]** What AI providers are supported by Spring AI?
- **[1]** What is ChatClient?
- **[1]** What are System and User prompts?
- **[1]** What is prompt injection?
- **[1]** What is Retrieval-Augmented Generation (RAG)?
- **[1]** What is a Vector Database?

### Medium

- **[2]** How do you monitor AI applications and LLM calls?
- **[1]** How do you stream AI responses?
- **[1]** What is Conversation Memory?
- **[1]** How do you reduce token usage?
- **[1]** How do you implement structured JSON output?
- **[1]** How do you cache AI responses?
- **[1]** How do you secure AI applications?
- **[1]** How does Tool Calling work?
- **[1]** How do AI agents invoke external APIs?
- **[1]** Spring AI vs LangChain4j?
- **[1]** How does Spring AI support MCP?
- **[1]** How do you integrate OpenAI with Spring AI?
- **[1]** Spring AI vs direct OpenAI SDK?
- **[1]** How would you integrate Spring AI into an existing microservice?
- **[1]** How does Spring AI manage chat history?
- **[1]** How do you handle rate limiting from AI providers?
- **[1]** How does PromptTemplate work?
- **[1]** When should you use RAG instead of fine-tuning?
- **[1]** How do embeddings work?
- **[1]** How do you ingest documents into a vector store?
- **[1]** PGVector vs Chroma vs Milvus: which vector store would you choose?
- **[1]** How does semantic search work?
- **[1]** How would you build an AI-powered document search system?
- **[1]** How do you build a multi-step AI workflow?
- **[1]** How do you prevent hallucinations?
- **[1]** What production challenges have you faced while integrating LLMs?

### Advanced

- **[1]** Design a scalable AI application using Spring AI and explain your architecture.
- **[1]** How would you design an enterprise AI chatbot?

---

## 20. Frontend (Angular, React)

6 questions

### Medium

- **[1]** What are Observables and Subscribers in Angular?
- **[1]** How do closures or the JavaScript event loop create real production bugs?
- **[1]** Why does useEffect() execute multiple times?

### Scenario questions (3)

#### Easy

- **[1]** API calls are firing twice after the page loads. Why?
- **[1]** Your React component keeps re-rendering without stopping. What is causing it?
- **[1]** The state changes, but the UI does not update. Why?

---

## 21. System Design

102 questions

### Easy

- **[4]** What is rate limiting, and how does a rate limiter work?
- **[3]** Horizontal scaling vs vertical scaling: what is the difference, and when do you use each?
- **[2]** Design an in-memory key-value store.
- **[2]** What is the difference between latency, throughput and response time?
- **[2]** What is a CDN?
- **[1]** Explain the microservices in an online shopping application.

### Medium

- **[14]** Design a rate limiter for an API used by millions of users (one server and many servers).
- **[11]** Design a notification system (email, SMS, push, retries) for millions of messages.
- **[10]** Design a payment processing system that handles millions of transactions (like UPI or NEFT).
- **[7]** Design a URL shortener (database, routing, collisions, scaling).
- **[5]** Design a distributed cache or key-value store like Redis.
- **[4]** Design a video streaming platform.
- **[4]** Design a real-time chat application.
- **[4]** Design a ride-hailing system like Uber.
- **[3]** Design a file and object storage system.
- **[3]** Design a scalable user authentication system.
- **[3]** Token bucket vs leaky bucket vs sliding window: how do these rate limiting methods differ?
- **[3]** Design a collaborative document editor.
- **[3]** Design a recommendation engine ("customers also viewed or bought").
- **[2]** Design a search indexing pipeline.
- **[2]** Design a multi-region database.
- **[2]** Design a database for a ride-sharing app.
- **[2]** Should we choose consistency or availability?
- **[2]** Design an API gateway with rate limiting.
- **[2]** Design a distributed messaging platform.
- **[2]** Design a global CDN with cache invalidation.
- **[2]** Design an audit logging system that records every database change.
- **[2]** Design a library management system.
- **[2]** Design an e-commerce inventory system.
- **[2]** Design a hotel booking system.
- **[2]** Design an online quiz platform.
- **[2]** Design a food delivery platform.
- **[2]** Design an expense sharing application.
- **[2]** Design Pastebin (text sharing).
- **[2]** Design a voting or polling platform.
- **[1]** How would you handle many concurrent user sessions?
- **[1]** Reverse proxy vs forward proxy: what is the difference?
- **[1]** Design a feature flag configuration system.
- **[1]** Design an API gateway and a distributed lock service.
- **[1]** Design distributed transactions with eventual consistency.
- **[1]** Design a payment or checkout service with idempotency and fault tolerance.
- **[1]** Break a monolith into microservices (catalog, orders, payments, search, notifications).
- **[1]** What should be cached, partitioned or replicated?
- **[1]** Design a logging and monitoring platform.
- **[1]** Design an alert monitoring system.
- **[1]** Design a metrics platform for SLO monitoring.
- **[1]** Design a monitoring and real-time analytics system.
- **[1]** Design a scalable frontend architecture.
- **[1]** Design a system that keeps Postman collections in sync between several people (like Google Docs).
- **[1]** Design an in-app inbox or alerts system (publish-subscribe, like chat).
- **[1]** Design an order management system like Amazon.
- **[1]** Design a rules management system.
- **[1]** Design an e-commerce order tracking system.
- **[1]** Design an e-commerce checkout system.
- **[1]** Design a search system for a large e-commerce platform (search, filters, facets).
- **[1]** Design a search autocomplete system.
- **[1]** Design a search engine and web crawler.
- **[1]** Design a real-time friend or connection request system.
- **[1]** Design a news aggregator.
- **[1]** How would you design a scalable, robust and highly available Java system?
- **[1]** SQL vs NoSQL for orders, inventory and catalog: which would you choose, and why?
- **[1]** Design a file upload system.
- **[1]** "Design a system for X." Which database would you use, and why?
- **[1]** Design an EV charging system.
- **[1]** Design a data warehouse for an online retailer.
- **[1]** How do you design a system for high throughput and low latency?

### Advanced

- **[7]** Design a distributed job scheduler, similar to cron at scale.
- **[4]** Design a ticket booking system like BookMyShow (with seat locking).
- **[3]** Design a fraud detection model for transactions.
- **[3]** Design a leader election or consensus system (Raft, Paxos).
- **[2]** Build an ingestion system that can safely replay data (idempotency, deduplication, watermarks, late arrivals).
- **[2]** Design an ad-serving and bidding platform.
- **[2]** Design a unified system for batch + near-real-time analytics without duplicating business logic.
- **[2]** Design a flash-sale system for millions of users at the same time.
- **[2]** How do you design your "single source of truth" layer so dashboards don't implement business logic?
- **[1]** What is consistent hashing?
- **[1]** Compare SQL vs NoSQL for different services in a food delivery platform; justify your choices.
- **[1]** Design a food delivery order tracking system for millions of concurrent users: API, DB schema, caching, eventual consistency.
- **[1]** How would you design reliable cloud infrastructure for a banking application?
- **[1]** Explain ways to reduce network latency between services deployed in several regions.
- **[1]** You need to store billions of API request logs. How would you design the database and storage?
- **[1]** Design a live score update system like Dream11 that handles millions of updates per second.
- **[1]** Design a near real-time data pipeline with less than one second of delay.
- **[1]** Design a pipeline that takes in match data from several providers.
- **[1]** Design a highly available and consistent database schema for order history with millions of reads/writes per day.
- **[1]** Design a scalable contest and team service that stays consistent.
- **[1]** Design an Order/Payment/Notification system using all five SOLID principles and explain your decisions.
- **[1]** Design an Instagram-style feed system.
- **[1]** Design a transaction feed service.
- **[1]** Design a write-heavy server that supports both reads and writes, and explain the trade-offs.
- **[1]** How do you manage live player stats with latency under 100 ms?
- **[1]** How would you optimize large reports for real-time dashboards?

### Scenario questions (10)

#### Medium

- **[3]** How would you design an application to handle 1 million requests per minute?
- **[2]** How would you handle more than 1 million transactions a day?
- **[1]** What happens to your system when traffic grows 100 times?
- **[1]** Your application handles 1,000 requests/sec today. Tomorrow it needs to handle 10,000. What changes would you consider?
- **[1]** What happens when your application receives 100,000 requests but can process only 10,000?
- **[1]** How would you process very large files efficiently?

#### Advanced

- **[4]** An API works perfectly with 100 users but fails with 10,000 concurrent users. What would you check first?
- **[2]** Why do jobs suddenly slow down badly at scale (fine at 50 GB, failing at 1 TB) without any code change?
- **[1]** How do you stop a user from joining the same contest twice during peak traffic?
- **[1]** Failures begin only after traffic crosses a threshold. How would you find the capacity limit?

---

## 22. Projects and HR

60 questions

### Easy

- **[8]** Explain your project and its architecture from end to end.
- **[5]** Tell me about yourself and the projects you worked on.
- **[2]** What is your notice period, and can you relocate?
- **[2]** What are your roles and day-to-day responsibilities in your current project?
- **[2]** How do you take part in Agile ceremonies, and which estimation techniques do you use?
- **[1]** How soon can you join?
- **[1]** How much time does your API normally take to respond?
- **[1]** Approximately how many APIs have you designed or developed?
- **[1]** Have you worked on file-based APIs?
- **[1]** How many microservices have you worked on?
- **[1]** Have you worked on HLD and LLD?
- **[1]** How do you get your requirements?
- **[1]** What are the data structures used in your current project?
- **[1]** How do you prioritize tasks?
- **[1]** Explain your previous banking project.
- **[1]** Why do you want to join this company (for example Bloomberg)?
- **[1]** What tools do you use for debugging?

### Medium

- **[4]** Describe a real concurrency problem you faced in production. How did you find the cause and fix it?
- **[4]** Which production issue did you face with Spring Boot, and how did you fix it?
- **[4]** How do you do root cause analysis, and how do you stop the same issue from happening again?
- **[4]** How do you handle a production issue? Explain your approach step by step.
- **[4]** Tell me about the biggest production issue or bug you handled, and how you fixed it.
- **[3]** Explain the complete flow of your project from request to database.
- **[3]** Explain how microservices are used in your project.
- **[3]** Which specific services have you built or worked on?
- **[2]** Which Java decision once caused a serious production issue, and what did you learn?
- **[2]** Tell me about a recent project or feature you built end to end.
- **[2]** Tell me about a performance issue or bottleneck you found, and how you fixed it.
- **[1]** What makes the FinTech domain technically different from other domains?
- **[1]** Explain a production issue you solved using Java internals.
- **[1]** In a payment system, to whom do you send the transaction request? *(needs check: the post gives no more detail)*
- **[1]** Have you faced a case where APIs worked fine but response times suddenly increased?
- **[1]** What challenges did you face while working on a microservices-based project?
- **[1]** Explain a real microservices architecture you have worked on.
- **[1]** How are downstream APIs integrated in your RTGS/payment flow?
- **[1]** Explain your role from requirement gathering to production deployment.
- **[1]** You get a requirement for a new REST API endpoint. Explain every step until it is in production.
- **[1]** What were the biggest technical challenges in your project, and how did you solve them?
- **[1]** What challenges did you face while working with your framework?
- **[1]** What challenges did you face while testing file uploads?
- **[1]** Describe a conflict with a team member and how you resolved it.
- **[1]** Which delivery guarantee have you used in your project and why?
- **[1]** Describe a time you took initiative beyond your core responsibilities.
- **[1]** What was your contribution in LLD (Low Level Design)?
- **[1]** How do you manage deadlines and pressure during a release cycle?
- **[1]** How does your work align with business outcomes?
- **[1]** How do you ensure code quality across the team?
- **[1]** Tell me about a mistake you made and what you learned from it.
- **[1]** Can you explain your controller code line by line?
- **[1]** Tell me about a system you built and the trade-offs you made.
- **[1]** Can you explain how UPI, NEFT, RTGS, and FASTag work?
- **[1]** How does money get transferred from one bank (ICICI) to another bank (HDFC)?
- **[1]** What is the payment switch?
- **[1]** Which metrics do you use to track project progress in Agile?

### Advanced

- **[2]** Tell me about a time your system was correct, but business users still reported "wrong numbers." How did you fix trust?
- **[2]** How do you push back when stakeholders demand real-time pipelines for non-real-time requirements?
- **[2]** How do you handle "too many priorities" when reliability work is ignored but incidents keep happening?
- **[2]** How do you enforce consistency in data modeling across multiple engineers and teams?
- **[1]** How have you mentored junior engineers while keeping code quality and architecture standards high?
- **[1]** How would you handle a critical production incident while coordinating with stakeholders?

---

## 23. Coding Questions

229 questions

### 23.1 Data Structures & Algorithms (93)

#### Easy

- **[10]** Find the first non-repeating character in a string. (One post asks the same for a list of 1 million integers.)
- **[9]** Find the duplicate elements in an array or list (numbers or strings).
- **[7]** Count how many times each character appears in a string. (One post says: without using a HashMap.)
- **[6]** Move all zeroes to the end of an array and keep the order of the other numbers.
- **[5]** Reverse a string without using built-in reverse methods.
- **[5]** Reverse the order of the words in a sentence, but keep the letters inside each word as they are.
- **[4]** Find the second largest number in an array or list.
- **[4]** Find the missing number in an array of consecutive numbers (1 to n).
- **[4]** Check whether two strings are anagrams (same letters, different order).
- **[4]** Find the first repeating character in a string.
- **[3]** Check whether a string is a palindrome (reads the same both ways).
- **[3]** Find the longest common prefix of a list of strings.
- **[3]** Remove duplicates from a list. (One post says: keep the original order.)
- **[3]** Remove duplicate characters from a string.
- **[2]** Check whether a number is prime.
- **[2]** Check whether one string is a rotation of another (example: "ajith" and "thaji"). *(needs check: the post only says "String Rotation (ajith - thaji)"; it could also mean "rotate a string by k")*
- **[2]** Find the highest number in a list.
- **[2]** Best time to buy and sell a stock: find the biggest profit from one buy and one later sell.
- **[2]** Find the second non-repeating character in a string.
- **[2]** Two Sum: find the first two numbers in an array that add up to a target. *(needs check: one of the posts words it as "find the first two pair sum in a given array")*
- **[2]** Merge two sorted arrays into one sorted array.
- **[2]** Check whether the brackets in a string are balanced.
- **[1]** Take a number, reverse its digits and add the two together. Repeat until the result is a palindrome. *(needs check: the post only says "Reverse-add palindrome problem")*
- **[1]** Check whether a string contains only digits.
- **[1]** Make the first letter of every word in a sentence a capital letter.
- **[1]** Given "FIRSTNAME#MIDDLENAME#LASTNAME@AGE": count the "#" characters, replace "#" with "$", make the first name uppercase, make the last name lowercase, and reverse the first name.
- **[1]** Find the minimum and the maximum of an array in one loop.
- **[1]** Sort an array without using the built-in sort().
- **[1]** Count how many times each number appears in an array.
- **[1]** Find the intersection of two arrays (the values that are in both).
- **[1]** Find the last non-repeating character in a string.
- **[1]** Given an order history, find the most recent order for each user.
- **[1]** Loop through an array and answer a lookup question about its values. *(needs check: the post only says "Array traversal and lookup-based problem"; the exact problem is not given)*
- **[1]** Move all even numbers to the left side of an array and all odd numbers to the right.
- **[1]** Numbers arrive one by one. Find the window of k numbers with the largest sum. *(needs check: the post does not say whether the window size is fixed; a fixed size k is assumed)*
- **[1]** Reverse a linked list.
- **[1]** Merge two sorted linked lists.
- **[1]** Detect whether a linked list has a cycle.

#### Medium

- **[11]** Find the longest substring without repeating characters.
- **[8]** Implement an LRU cache with O(1) get and put.
- **[6]** Find all pairs in an array that add up to a target. (One post adds: once a number is used in a pair, it cannot be used again.)
- **[5]** 3Sum: find all unique triplets in an array that add up to a target.
- **[4]** Search for a target in a rotated sorted array in O(log n). (One post only says "Rotated & sorted array".)
- **[3]** Merge overlapping intervals (for example, meeting times).
- **[3]** Keep the top K most frequent items while events keep arriving.
- **[2]** Merge two sorted arrays in O(m+n) without using extra space.
- **[2]** Find the longest substring that has at most K different characters. (Follow-ups: make it O(n); what changes if K = 2?)
- **[2]** Reverse a linked list in pairs (1->2->3->4->5 becomes 2->1->4->3->5).
- **[2]** Check whether a string of {, } and \* can be made balanced, where \* is a wildcard.
- **[2]** Find the kth largest element in an unsorted array.
- **[2]** Return the k most frequent words, sorted by frequency and then alphabetically.
- **[2]** Build an autocomplete search that suggests words for a typed prefix.
- **[2]** Print all permutations of a string. (One post only says "Permutation-based coding problem".)
- **[2]** Detect a cycle in a directed graph. (One post asks it for service dependencies and also wants invalid references found.)
- **[1]** Find how many zeroes are at the end of n! (n factorial) without calculating the factorial.
- **[1]** Rotate an ArrayList of integers to the right by k positions and print it (example: [1,2,3,4,5], k=2 gives [4,5,1,2,3]).
- **[1]** Given a list of city names, return the city with the highest number of repeated characters. *(needs check: the post shows the input but not the expected output, so how to count "repeated" is unclear)*
- **[1]** Rearrange an array so positive and negative numbers alternate and each group keeps its order (input [2,5,7,-1,3,-6,-8,4,7]). *(needs check: the expected output in the post has one number fewer than the input (the 3 is missing), so it is probably a typo)*
- **[1]** Keep a live count of orders in the last minute (a rolling window over time). *(needs check: the post says "dynamic window aggregation (rolling order count per minute)" without exact input or output)*
- **[1]** Find the largest sum of any continuous subarray.
- **[1]** Find the longest subarray whose sum is exactly K.
- **[1]** Find the first and last position of a target in a sorted array in O(log n). Return [-1,-1] if it is not there.
- **[1]** Detect a cycle in a linked list and return the node where the cycle starts.
- **[1]** Separate the odd and even integers of a linked list. *(needs check: the post says "separate/find odd and even integers"; it could mean by value or by position)*
- **[1]** Design a stack where push, pop and getMin all take O(1) time.
- **[1]** Build an iterator that flattens a nested list of integers.
- **[1]** Given a matrix, a position and a value k, return the sum of that cell and all its neighbours within distance k, including diagonals.
- **[1]** Rotate an N x N matrix by 90 degrees in place.
- **[1]** Print a matrix in spiral order.
- **[1]** Given overlapping promotion time windows, find the total time covered by discounts.
- **[1]** Given login and logout times of players, find the highest number of players active at the same time.
- **[1]** Find the kth largest element in a stream of numbers.
- **[1]** Design a live leaderboard that always gives the top K players.
- **[1]** Task Scheduler: order tasks by priority (or with a waiting time between equal tasks) so the work finishes as early as possible. *(needs check: the post says "Task Scheduler / Priority-Based Scheduling", which can mean either version)*
- **[1]** Print a binary tree level by level (level-order traversal).
- **[1]** Find the lowest common ancestor of two nodes in a binary tree.
- **[1]** Check whether a binary tree has a duplicate subtree.
- **[1]** Combination Sum II: find all unique combinations that add up to a target, using each number once.
- **[1]** Find duplicate or fake user accounts by linking accounts that share details. *(needs check: the post only says "Detect fraud or duplicate user accounts across contests")*
- **[1]** Dijkstra's algorithm: find the shortest path from one node to the others in a weighted graph.
- **[1]** Coin Change: find the fewest coins needed to make an amount.
- **[1]** Find the length of the longest increasing subsequence.
- **[1]** Design a structure with insert, delete, search and getRandom, all in O(1).
- **[1]** Design a time-based key-value store: save values with a timestamp and read the value as it was at a given time.
- **[1]** Design a transit system with entry(rider, station), exit(rider, station) and getAverageTransitTime(from, to).
- **[1]** Design a phonebook that changes over time and supports lookup by name, by number and by prefix.

#### Advanced

- **[2]** Merge K sorted lists into one sorted list. (One post describes it as merging many live player-stat streams in global order.)
- **[2]** Implement an LFU cache (remove the least frequently used item) with O(1) operations. *(needs check: one post says "least-used items", which could also mean LRU)*
- **[1]** Trapping Rain Water: given bar heights, find how much water stays between the bars.
- **[1]** Given a stream of request response times, find the longest period where every request stayed under X ms. Events can arrive out of order.
- **[1]** Find the median of a stream of numbers at any time.
- **[1]** Turn a binary tree into a string and rebuild the same tree from it (serialize and deserialize).
- **[1]** Word Ladder: change one word into another, one letter at a time, using the fewest steps.

### 23.2 Java Streams (73)

#### Easy

- **[11]** Group employees by department.
- **[7]** Remove duplicates from a list using streams.
- **[7]** Sort employees by one field, such as salary (or name), using Comparator and streams.
- **[7]** Find the second highest number in a list.
- **[7]** Count how many times each character appears in a string using streams.
- **[6]** Convert a list into a map (for example, employee ID -> employee).
- **[5]** Find the second-highest salary (or the employee who earns it).
- **[4]** Flatten a list of lists into one list with flatMap(). (One post also asks you to remove duplicates.)
- **[4]** Sort employees by more than one field, for example salary and then name.
- **[4]** Find the maximum and minimum number in a list.
- **[3]** Find the employees whose salary is above a given value.
- **[3]** Combine two lists into one and keep only the unique values. (One post asks only for the combined list.)
- **[3]** Find the sum, average, minimum and maximum (and count) of a list of numbers or salaries in one go.
- **[3]** Find the employee with the highest salary.
- **[3]** Find the top N highest-paid employees or salaries.
- **[3]** Count the employees in each department.
- **[2]** Find the first 3 odd numbers in a list.
- **[2]** Keep only the even numbers, multiply each by a constant (for example 5), then print them. (One post asks for the sum instead.)
- **[2]** Find the employees who joined after a given year.
- **[2]** Find the common elements of two lists.
- **[2]** Sort numbers in ascending and descending order.
- **[2]** Find the longest string in a list (or the longest word in a sentence).
- **[2]** Find the average salary of all employees.
- **[2]** Split a list of numbers into even and odd.
- **[2]** Count how many times each word appears in a list or a sentence.
- **[1]** Filter the even numbers from a list.
- **[1]** Take the odd numbers from a list and square them.
- **[1]** Get the 2nd and 3rd elements of a list.
- **[1]** Find the numbers that start with 1.
- **[1]** From a list of car names, capitalise every name longer than 3 letters.
- **[1]** Filter the palindrome words from a list.
- **[1]** Join all employee names into one comma-separated string.
- **[1]** Find the first employee whose salary is above 50,000.
- **[1]** Find the missing number(s) in a list of consecutive numbers.
- **[1]** Remove duplicates from a list and sort it in descending order.
- **[1]** Merge two integer arrays into one sorted array.
- **[1]** Filter employees by experience and salary, then print them in ascending or descending order.
- **[1]** Find the sum of a list with reduce().
- **[1]** Count how many numbers are even and how many are odd.
- **[1]** Find the total salary of all employees as efficiently as possible.
- **[1]** Find the youngest and the oldest employee.
- **[1]** Find the second-highest salary in the IT department.
- **[1]** Reverse a string using streams.
- **[1]** Sort the characters of a string.
- **[1]** Remove duplicate characters from a string using streams.
- **[1]** Reverse each word in a sentence but keep the word order.
- **[1]** Count the vowels and consonants in a string.
- **[1]** Check whether two strings are anagrams using streams.
- **[1]** Split employees into those who earn more than 50,000 and the rest.
- **[1]** Group names by their first letter and count them.
- **[1]** Print all employee names using a parallel stream.

#### Medium

- **[11]** Find the duplicate elements in a list using streams. (Follow-ups in the posts: keep the original order; also get the first duplicate.)
- **[7]** Find the first non-repeated character in a string using streams.
- **[6]** Sort a map by its values (or by its keys).
- **[5]** Find the highest-paid employee in each department.
- **[3]** Find the 3rd-highest (or Nth-highest) salary.
- **[3]** Find the average salary in each department.
- **[3]** Group employees by two keys, for example department and then designation or gender. (One post also wants a count.)
- **[2]** Find the first repeated character in a string using streams.
- **[2]** Find the second non-repeated character in a string using streams.
- **[2]** Find the total amount per group (transactions per category, or revenue per customer).
- **[2]** Find the department with the most employees.
- **[1]** Flatten nested employee and project lists into one list of projects.
- **[1]** Remove duplicates from a list of custom objects based on one field.
- **[1]** Convert a list into a map when some keys are repeated.
- **[1]** Find both the highest-paid and the lowest-paid employee in each department.
- **[1]** Find the employees who have the same salary.
- **[1]** Find the 3 elements that appear most often in a list.
- **[1]** Find the department with the highest average salary.
- **[1]** Find the bug in code that uses parallel streams. *(needs check: the post does not include the code)*

#### Advanced

- **[2]** Find the second-highest-paid employee in each department.
- **[1]** Find the employees who earn more than the average of their own department.
- **[1]** Write your own custom Collector.

### 23.3 Core Java & OOP (15)

#### Easy

- **[4]** Sort custom objects using Comparable and Comparator, with example code.
- **[2]** Write equals() and hashCode() correctly for a class.
- **[1]** Loop through a HashMap and read its keys and values.
- **[1]** Convert a String to a LocalDate.
- **[1]** Use Optional to avoid a NullPointerException.
- **[1]** Create and throw a custom exception.
- **[1]** Calculate the area of different shapes using OOP.
- **[1]** B and C are children of A, and D is a child of C. Write this hierarchy with Java 17 sealed classes.

#### Medium

- **[10]** Write an immutable class.
- **[10]** Write a Singleton class and make it thread-safe. (One post asks for all versions.)
- **[2]** Implement the Factory pattern without a long if-else chain.
- **[1]** Write code to serialize an object to a file and read it back.
- **[1]** Model a savings bank account using OOP concepts.
- **[1]** Implement the Strategy pattern. *(needs check: the post only gives the pattern name)*
- **[1]** Implement the Builder pattern. *(needs check: the post only gives the pattern name)*

### 23.4 Concurrency & Multithreading (12)

#### Easy

- **[2]** Show a case where HashMap fails with several threads and ConcurrentHashMap works. *(needs check: the post only says "ConcurrentHashMap vs HashMap scenario")*

#### Medium

- **[5]** Solve the Producer-Consumer problem.
- **[4]** Implement a thread-safe in-memory cache without third-party libraries.
- **[3]** Use CompletableFuture to call several services in parallel and combine the results. *(needs check: two of the three mentions only say "CompletableFuture real-time scenario")*
- **[2]** Write a program that creates a deadlock.
- **[2]** Print odd and even numbers in order using two threads.
- **[2]** Add a time limit to CompletableFuture calls (example: 5 downstream calls must finish within 2 seconds).
- **[1]** Write a program to show whether two threads can run two synchronized methods at the same time, and explain why. *(needs check: the post describes the topic but not the exact code)*
- **[1]** Process 100 records with a pool of 8 threads and return the response only after all records are done.
- **[1]** Implement a blocking queue. *(needs check: the post only says "BlockingQueue implementation")*

#### Advanced

- **[3]** Implement a thread-safe LRU cache. (One post asks for a lock-free version.)
- **[1]** Build a fast in-memory queue with many producers, many consumers and task priorities.

### 23.5 SQL (21)

#### Easy

- **[6]** Find duplicate rows in a table (one post: customers with the same email more than once).
- **[5]** Read one page of rows, for example first and last name for 20 users starting from the 5th row.
- **[4]** Write an INNER JOIN between two tables of your choice. (One post only says "basic join-based queries".)
- **[4]** Group employees by department and count them.
- **[2]** Turn codes into names (A -> Apple, B -> Banana) and handle NULL values in a query.
- **[2]** Find the highest salary in each department.
- **[1]** List all tables in a database and their columns.
- **[1]** Show all employees with their department. Follow-up: also include employees who have no department.
- **[1]** Get employee details for a given project name, using Employee and Project tables.
- **[1]** Find records in one table that have no matching record in another table.
- **[1]** From 100K insurance policies, find the total premium for each state.
- **[1]** Write a query that uses GROUP BY with HAVING. *(needs check: the post does not give a specific table or condition)*

#### Medium

- **[14]** Find the second-highest salary. (Four posts say: without LIMIT or TOP.)
- **[3]** Remove duplicate records from a table but keep one copy.
- **[2]** Find employees who have the same salary.
- **[2]** Find the Nth-highest salary.
- **[2]** Rank rows with RANK(), for example players on a leaderboard by score. *(needs check: one post only says "application of the RANK() function"; the other asks for an efficient leaderboard query)*
- **[2]** Find employees who earn more than the average salary of their department.
- **[1]** Find employees who earn more than their manager, from one Employee table with a manager_id.

#### Advanced

- **[2]** Write a query for user retention after 1, 7 and 30 days (D1/D7/D30) without counting a user twice.
- **[1]** Find the second-highest salary in each department.

### 23.6 Low-Level Design (with code) (5)

#### Medium

- **[13]** Implement a rate limiter, for example 5 requests per user per minute. (One post also wants fairness between users and short bursts allowed.)
- **[3]** Design a parking lot: how users know a slot is empty, how the first user gets a slot, and how the next free slot is found after someone leaves.
- **[1]** Design a reservation system: search availability, hold a seat, confirm a booking and prevent double booking.

#### Advanced

- **[1]** Implement rate limiting (token bucket or leaky bucket) that works across many service instances.
- **[1]** Machine coding: build a cricket scoreboard. Read ball-by-ball input (runs, wides, no-balls, wickets), print player and team scores after each over, change strike and decide the winner.

### 23.7 Backend Coding (Spring Boot, REST, Kafka) (5)

#### Easy

- **[3]** Implement pagination (and sorting) in a Spring Boot API.
- **[1]** Write a complete Spring Boot REST controller for /employee/details/123?city=kolkata.

#### Medium

- **[3]** Retry failed REST API calls, with a growing wait between tries.
- **[3]** Handle duplicate Kafka messages so that each event is processed only once.

#### Advanced

- **[1]** Process event streams in batches and write the combined results to a database. *(needs check: the post gives one line without input or output)*

### 23.8 Test Automation Code (Selenium / TestNG) (5)

#### Easy

- **[1]** Write Selenium code to handle multiple browser windows.
- **[1]** Write the syntax of a fluent wait and give one case where you would use it.

#### Medium

- **[1]** Write Selenium code to handle an authentication pop-up.
- **[1]** Write the method of TestNG's IAnnotationTransformer interface.
- **[1]** Write code for custom test reports (Extent Report and Allure).

---

## 24. All Scenario Questions in One Place

313 questions. These are the same scenario questions that are shown under each topic above.

### Core Java (1)

#### Medium

- **[1]** How can poor exception handling crash long-running services?

### OOP (2)

#### Easy

- **[1]** In a payment system with card, UPI and cash payments, where would you use abstraction, encapsulation and polymorphism?

#### Medium

- **[1]** A subclass throws UnsupportedOperationException for a method inherited from its parent. What design problem does this indicate?

### Collections (15)

#### Easy

- **[2]** You must remove duplicates while preserving insertion order. Which collection would you use?
- **[1]** You need to safely remove elements while iterating. What approaches can you use?
- **[1]** Your API needs fast lookup, insertion order, and predictable iteration. Which collection would you choose?
- **[1]** You need sorted data and also fast lookup. Which map would you choose?
- **[1]** You need to process tasks by priority instead of arrival time. Which collection fits?

#### Medium

- **[1]** You need to keep the latest 100 events per user. How would you structure the collections?
- **[1]** A developer says LinkedList is always faster for insertion. Is that actually true in production?
- **[1]** Why can an ArrayList become a performance problem with a large dataset?
- **[1]** A cache should release entries on its own when nobody uses the key any more. What would you use?
- **[1]** You sort millions of objects. Would you use Comparable or Comparator, and why?
- **[1]** Your service knows it will store 10 million records. How would you initialize the collection efficiently?
- **[1]** You need to remove millions of matching elements from an ArrayList. How would you do it efficiently?

#### Advanced

- **[6]** Why can HashMap become slow under heavy load?
- **[1]** You used a HashMap as a cache key, and entries disappear. Why?
- **[1]** A collection holding millions of objects is causing OutOfMemoryError. How would you investigate and optimize it?

### Multithreading and Concurrency (36)

#### Easy

- **[1]** Multiple threads read and update the same map. Which collection would you choose, and why?
- **[1]** You need sorted key-value data with concurrent access. Which collection fits?
- **[1]** You need a non-blocking thread-safe queue. Which collection would you choose?
- **[1]** If 100 threads increment a counter, what will be the output?
- **[1]** For heavy file processing, would you make the user wait or process asynchronously in the background?

#### Medium

- **[4]** Your thread pool gets exhausted under load. How do you find out, and what do you do?
- **[4]** Multiple threads are updating shared data incorrectly. How will you fix it?
- **[4]** Two threads or payments update the same account balance at the same time. How do you keep it correct?
- **[2]** A thread is stuck in the BLOCKED state. How do you find the cause and fix it?
- **[2]** Your logs show different behaviour for the same kind of request. Could concurrency be the reason?
- **[1]** You are reviewing production code that uses Collections.synchronizedMap(). Would you keep it or replace it, and what decides that?
- **[1]** Your application has thousands of blocked threads. How would you investigate?
- **[1]** Your application has 100 threads reading data and only one occasional writer. Which collection would you consider?
- **[1]** Your application creates thousands of threads and CPU usage spikes. What would you do?
- **[1]** A service call blocks threads and causes timeouts under load. What is your approach?
- **[1]** A thread acquires a ReentrantLock and throws an exception before unlocking it. What happens next?
- **[1]** Producers create messages faster than consumers process them. How can a BlockingQueue help?

#### Advanced

- **[3]** Thread pools become exhausted even though CPU usage looks normal. Why?
- **[3]** One synchronized block makes throughput drop heavily. How do you find the problem and fix it?
- **[2]** CPU usage suddenly reaches 100%. How would you identify the problematic threads?
- **[2]** You increase the thread pool size from 50 to 500, expecting better performance. Instead, the API gets slower. Why?
- **[1]** A thread dump shows hundreds of threads in the BLOCKED state. What does it tell you, and what does it not tell you?
- **[1]** How do you debug a race condition that appears only in production?
- **[1]** Two threads call computeIfAbsent() for the same key. What behavior do you expect?
- **[1]** A ThreadPoolExecutor has idle threads, but tasks are still waiting in the queue. How is that possible?
- **[1]** ConcurrentHashMap is used, but duplicate expensive computations occur. Why?
- **[1]** AtomicInteger is used, but a counter is still incorrect under load. Why?
- **[1]** A HashMap works perfectly in testing but causes unexpected behaviour under concurrent access. Why?
- **[1]** Your HashMap is used by several threads. What problems can occur, and how would you fix them?
- **[1]** Your production service suddenly has 10,000 threads. CPU usage is low, but response times are terrible. What's your first hypothesis?
- **[1]** Thread count keeps increasing while CPU remains low. What would you investigate?
- **[1]** Your thread pool queue keeps growing, but CPU utilization stays below 30%. Where would you start your investigation?
- **[1]** How would you handle 10,000 concurrent requests in a Java backend?
- **[1]** A production bug disappears when extra logging is enabled. What do you suspect?
- **[1]** A task submitted to an ExecutorService never runs. The application is healthy, there are no exceptions, and nothing shows up in the logs. What could be the reason?
- **[1]** Your service has 200 threads, but throughput is still low. What could be causing the bottleneck?

### JVM, Memory and Garbage Collection (26)

#### Easy

- **[3]** Your application suddenly has high CPU or memory usage. What will you check?
- **[1]** Your application suddenly starts consuming 90% memory. What would you check first?

#### Medium

- **[14]** Memory usage keeps increasing until the application crashes. How do you find the root cause?
- **[13]** Your application throws OutOfMemoryError in production. How would you debug and fix it?
- **[8]** How would you troubleshoot high CPU usage in a JVM application?
- **[4]** Why does a Java application slow down gradually without throwing errors?
- **[4]** CPU usage is high but traffic is low. What could be the reason?
- **[3]** How would you process a 5 GB CSV file without causing an OutOfMemoryError?
- **[2]** You suspect a memory leak. How will you confirm it?
- **[1]** How would you optimize a slow Java service under production load?
- **[1]** Your application throws OutOfMemoryError due to Strings. Why does this happen?

#### Advanced

- **[6]** How would you troubleshoot frequent full GCs or long GC pauses?
- **[3]** The application ran fine for 30 days, then crashed with OutOfMemoryError. There were no code changes. What happened?
- **[3]** JVM memory slowly increases after every release or deployment. Why, and how would you investigate it?
- **[1]** You have 10 minutes to debug a production Java performance issue. What is your first move?
- **[1]** How would you troubleshoot a ThreadLocal memory leak in production?
- **[1]** How would you investigate continuously increasing Old Generation usage?
- **[1]** Metaspace keeps growing. What is your first hypothesis?
- **[1]** Your service has high CPU and long GC pauses. How would you investigate?
- **[1]** GC runs every 30 seconds and pauses the application for 2 seconds each time. How do you fix it?
- **[1]** JVM heap usage spikes under load, but GC runs normally. How do you find memory leaks?
- **[1]** Under high traffic, your service crashes even though CPU is low. What is wrong?
- **[1]** Your CopyOnWriteArrayList is creating high memory usage and GC pressure. Why?
- **[1]** A Spring Boot service has high GC activity but relatively low traffic. What could be happening?
- **[1]** How would you profile and reduce GC pause times in a low-latency Java service?
- **[1]** Memory usage looks normal, but application throughput drops heavily. What could be happening internally?

### Design Patterns and SOLID (21)

#### Easy

- **[1]** An interface has 15 methods, but each implementation uses only 4 or 5. How would you redesign it?
- **[1]** You need to add behavior to objects dynamically at runtime without creating dozens of subclasses. Which pattern fits?
- **[1]** You need a simple interface over inventory, payment, shipping, and notification services. Which pattern would help?
- **[1]** A UserService handles registration, payment, email, and reporting. Which SOLID principle is being violated?
- **[1]** A service directly creates new MySQLRepository(). How would you apply Dependency Inversion?
- **[1]** You need to add UPI, Card, and Net Banking without modifying existing payment logic. How would you design it?

#### Medium

- **[1]** How would you split a large EmployeeService interface used by multiple clients?
- **[1]** A product can have multiple discount rules, and business wants to add/remove strategies without changing the checkout service. Which pattern would you use?
- **[1]** Sorting, filtering, and customer-processing algorithms must change based on runtime configuration. Which pattern fits?
- **[1]** Multiple components need shared configuration, but the configuration must refresh without restarting the application. Would Singleton still be your choice? Why?
- **[1]** Your application receives commands like CREATE_ORDER, CANCEL_ORDER, REFUND_ORDER, and UPDATE_ORDER. Each command should be independently executable. Which pattern fits?
- **[1]** You inherit a 5,000-line service class. Which SOLID principle would you investigate first and why?
- **[1]** Your application supports OAuth, JWT, API Key, and SAML. The authentication mechanism must be selected dynamically. How would you design it?
- **[1]** A payment request passes through fraud detection, limit validation, risk scoring, and authorization. Any step can reject it. Which pattern would you consider?
- **[1]** A large object has expensive initialization, but most requests don't need all its components. How would you design its creation?
- **[1]** A legacy system returns data in a format your new service doesn't understand, and you can't modify the legacy system. How would you integrate it?
- **[1]** A critical event must notify thousands of connected clients. How would you design the notification mechanism?
- **[1]** Your service directly depends on a third-party SDK, but you want to make the application independent of that vendor. What design approach would you use?
- **[1]** You have Bird, FlyingBird and Penguin. How would you design the classes so that Penguin does not break the behaviour of a flying bird?
- **[1]** An order has states like CREATED, APPROVED, REJECTED, CANCELLED and COMPLETED, each with different operations. How would you design it cleanly?
- **[1]** Your business rules change often. How would you design the code to follow the Open/Closed Principle?

### SQL and Databases (32)

#### Medium

- **[22]** Your database connection pool is exhausted. What could be the reasons, and what would you check first?
- **[14]** Two users update the same record at the same time. How do you handle it?
- **[7]** A database query becomes very slow in production. How do you find the cause and fix it?
- **[4]** A query is fast in development but slow in production. Why, and how would you investigate?
- **[3]** Your application creates duplicate records even though you check whether they already exist. How would you fix it?
- **[3]** At high traffic, your single database becomes the bottleneck. How do you fix it?
- **[3]** Database CPU usage suddenly reaches 100%. What steps would you take first?
- **[3]** Money is deducted from the sender, but the database crashes before the receiver gets it. How do you handle this partial failure?
- **[3]** How do you handle pagination for a table with billions of records?
- **[2]** Database connections are running out, but traffic has not increased. What could be the reason?
- **[2]** How would you optimize a slow query that runs on millions of records?
- **[1]** A database update happens only partially. How do you keep it atomic without hurting performance?
- **[1]** A query takes 3 seconds. How do you bring it below 100 ms?
- **[1]** What happens if your database goes down mid-transaction?
- **[1]** A transaction commits, but the user receives an error. How could this happen?
- **[1]** A table has grown to hundreds of millions of records. How would you improve performance?
- **[1]** A table has millions of rows and is read very often. Which design decisions will you take?
- **[1]** You are designing an order system. How will you structure the tables so it can scale later?

#### Advanced

- **[6]** Would you use optimistic or pessimistic locking for concurrent updates on the same row?
- **[2]** One slow query starts affecting the entire application. Why, and how would you find it?
- **[1]** Two services update the same record with different decisions. How would you prevent inconsistency?
- **[1]** A batch job processes 10 million records but fails after 9 million. How would you design recovery?
- **[1]** How do you handle concurrent updates for limited-stock items in carts and orders?
- **[1]** How would you investigate database bottlenecks in production?
- **[1]** A database connection pool is exhausted while the database itself is healthy. Why?
- **[1]** A transaction fails midway because of a network error. What should happen, and why?
- **[1]** An indexed query becomes slow after massive data growth. Why?
- **[1]** Two requests both withdraw money from the same balance, even though a transaction is used. How is that possible?
- **[1]** Database writes succeed, but search results stay stale. How would you handle eventual consistency?
- **[1]** Database CPU is low, but queries are slow. What would you check before scaling the database?
- **[1]** How would you migrate a large database (billions of rows) without downtime?
- **[1]** Add a new column to a live table with 300 million rows, with no downtime. How do you do it?

### Hibernate and JPA (6)

#### Easy

- **[4]** LazyInitializationException appears in production but not locally. Why?

#### Medium

- **[2]** A JPA query is fine with 100 rows but takes 45 seconds with 1 million. What is wrong?
- **[1]** A single API call triggers dozens of database queries. How will you find and fix the pattern?
- **[1]** Several users can update product stock at the same time. How would you use JPA locking to prevent race conditions?

#### Advanced

- **[1]** How would you diagnose N+1 queries in production?
- **[1]** Hibernate makes a query slow while the same SQL is fast manually. What differs?

### Spring and Spring Boot (16)

#### Easy

- **[3]** You changed application.properties, but nothing changed in production. Why?
- **[2]** A method marked with @Transactional updates only part of the data before an exception. Will everything roll back?

#### Medium

- **[17]** Your scheduled Spring Boot job executes twice. How would you prevent duplicate execution?
- **[9]** @Transactional is present, but the transaction does not roll back. Why?
- **[6]** A Spring Boot service starts returning random 500 errors. Where do you begin?
- **[4]** Spring Boot startup time jumps from 15 seconds to several minutes. How would you investigate?
- **[2]** How would you scale a Spring Boot application handling increased traffic?
- **[1]** Your Spring Boot application starts successfully, but the first API request fails because a required external service is unavailable. How would you design startup and dependency checks?
- **[1]** @RequestBody validation works on one endpoint but not on another. Why?
- **[1]** If you had to review a Spring Boot application before it went into production, what are the first 10 things you would inspect?
- **[1]** How would you handle 50,000 requests per second on a Spring Boot service?
- **[1]** What steps would you take before scaling a Spring Boot application?

#### Advanced

- **[3]** How do you debug a deadlock in a Spring Boot service?
- **[2]** Your Spring Boot application receives SIGTERM while requests are still running. What should happen?
- **[1]** @Transactional boundaries of a microservice are not working in production. How do you debug proxy and propagation issues?
- **[1]** Your application is receiving 5,000 requests at the same time. How does Spring Boot handle them?

### Spring Security and Login (10)

#### Easy

- **[1]** How do you debug authentication failures?
- **[1]** What do you do if JWT tokens expire too often?
- **[1]** A secret is exposed in application logs. What should happen immediately?

#### Medium

- **[2]** APIs randomly return 401 or 403 errors, although the logic has not changed. What could be the reason?
- **[1]** Your login API is attacked with repeated requests. What will you do?
- **[1]** If a secured API starts rejecting valid tokens, what steps will you take to diagnose the issue?

#### Advanced

- **[1]** Authentication succeeds, but authorization fails only on certain pods. What would you compare?
- **[1]** How would you design authorization when permissions can change without redeploying the application?
- **[1]** How would you stop one customer from seeing another customer's data, even when both are logged in?
- **[1]** An API receives valid requests from an unexpected client. How would you investigate?

### REST APIs (32)

#### Easy

- **[11]** A customer clicks Submit twice and two requests reach the backend. How do you prevent a duplicate transaction?
- **[8]** Your API or application works locally but fails in production or after deployment. What would you check first?
- **[2]** How do you improve the performance of an existing application?

#### Medium

- **[28]** Your API suddenly becomes slow in production (for example from 200 ms to 5 seconds). How do you find the bottleneck?
- **[13]** How do you handle duplicate API requests (request deduplication) in Spring Boot?
- **[9]** Your API or service is slow, but CPU and memory look normal or low. Where do you start?
- **[7]** Your API is fast locally but slow in production. How do you trace the cause?
- **[7]** The client gets a timeout, but the server may already have finished the work. How do you make a retry safe?
- **[6]** Your API suddenly receives 10 times more traffic. What will you do?
- **[5]** The database query is fast, but the API is slow. Where else could the bottleneck be?
- **[4]** Your REST API returns 200 OK, but the database update never happens. How is that possible?
- **[4]** An API is normally fast but very slow under heavy traffic. How do you debug it?
- **[4]** An API returns correct data, but its response time keeps changing. Why?
- **[3]** Two requests create the same order at almost the same time. How do you prevent duplicates?
- **[3]** How do you handle large payloads without hurting performance?
- **[2]** How would you support large file uploads with async processing and an instant success response?
- **[2]** Users are reporting timeouts, but your server doesn't show high CPU usage. What would you investigate?
- **[2]** Your API returns 502 or 503 errors in production. What would you investigate first?
- **[1]** Design a transactional money transfer API that is idempotent.
- **[1]** The API response size suddenly grows 20 times. How would you find the cause?
- **[1]** If multiple API calls are causing latency, how would you optimize them?
- **[1]** A background job affects API response time. How do you isolate it?
- **[1]** A REST API takes 30 seconds because it calls three downstream services. How would you optimize it?
- **[1]** A very large number of requests hit your API at the same time. What could become the bottleneck?
- **[1]** How would you optimize an API that returns millions of database records?
- **[1]** A banking application in production loads slowly. How will you debug it?

#### Advanced

- **[7]** How do you find out whether latency comes from Java code, the database, the network or an external service?
- **[5]** An API works internally but fails behind the API gateway. What would you investigate?
- **[2]** The p99 latency of your service suddenly doubles while CPU stays normal. Where do you investigate first?
- **[1]** Your application response time increases every evening at the same time. How would you debug this pattern?
- **[1]** An API slows down every 15 minutes. What could cause a periodic spike?
- **[1]** Only large payloads fail under load. What limits would you investigate?

### Microservices (31)

#### Easy

- **[2]** The port or IP of a microservice changes. How do other services still find the correct instance?
- **[1]** What do you do if a third-party API fails?
- **[1]** One microservice must talk to another. Would you choose REST, Kafka or gRPC, and why?

#### Medium

- **[24]** One downstream service becomes slow. How do you stop it from affecting your entire application?
- **[14]** A request passes through many microservices. How would you trace it end to end and find where the delay or loss is?
- **[7]** One microservice goes down and others start failing. How do you protect the system?
- **[6]** A retry mechanism starts creating duplicate transactions. What is wrong, and how do you fix it?
- **[5]** Health checks pass, but users still get failures or timeouts. How would you troubleshoot it?
- **[3]** One microservice goes down in the middle of an order transaction. How should the system behave?
- **[3]** Users face intermittent timeouts and failures between services. How would you troubleshoot it?
- **[3]** Two microservices must save related data together, but there is no distributed transaction and one call can fail. How would you design it?
- **[2]** One service suddenly receives much more traffic than the others. How would you handle it?
- **[2]** A service crashes only under heavy load. How would you find the real cause?
- **[2]** A payment succeeds, but the order service never gets the confirmation (or your service crashes before replying). How do you handle this?
- **[2]** A service randomly stops responding. What could be happening?
- **[2]** How would you limit which users, or how many users, can access your microservice?
- **[1]** A failure happens in the middle of a multi-step operation. How would you make sure the system doesn't end up in a broken state?
- **[1]** Payment succeeds, but the database transaction later rolls back. What happens?
- **[1]** createOrder() has 3 steps: save the order, call the payment service, update the payment status. What happens if one step fails?
- **[1]** Your API depends on another service that fails from time to time. How do you add resilience and retries?
- **[1]** Your service suddenly starts timing out under load. What's the first thing you'd investigate?
- **[1]** If a team is stuck on a monolith, how will you identify if microservices are worth adopting?
- **[1]** Two microservices need to talk reliably. Which patterns will you apply?

#### Advanced

- **[7]** Retries are making an outage worse. What happened, and how do you fix it?
- **[3]** Circuit breakers are configured, but cascading failures still happen. Why?
- **[1]** In an order system, inventory, payment and invoice run as separate services. How would you use Spring Events or AOP to build this?
- **[1]** How would you maintain consistency in a globally distributed Spring Boot system?
- **[1]** Two requests hit two different servers at the same time. How do you make sure only one succeeds?
- **[1]** Your microservices have become tightly dependent on each other. How would you identify and prevent a Distributed Monolith?
- **[1]** A distributed lock expires while work is still running. What risks exist?
- **[1]** A rate limiter works on one instance but fails across 20 instances. Why?

### Kafka and Messaging (23)

#### Easy

- **[5]** A topic has 6 partitions but the group has more consumers (8 or 10). What happens?
- **[3]** A consumer dies. Is only that consumer's partition reassigned?
- **[2]** A topic has 6 partitions. How many consumers should you have?
- **[2]** A topic has 6 partitions but only 2 consumers. Will some partitions stay unused?
- **[2]** Service A posts a message to a Kafka topic of service B. How does B read it and post it to the REST API of service C?

#### Medium

- **[13]** Kafka consumer lag keeps increasing, even though the consumers look healthy. How would you investigate and fix it?
- **[4]** The same Kafka message is processed twice. How would you handle it?
- **[2]** Message ordering breaks between asynchronous services. Why, and how would you fix it?
- **[2]** You read an XML message from Kafka, convert it, save it to the database, but publishing it to the next topic fails. How do you roll back or handle this?
- **[2]** One message must be read asynchronously by 5 different microservices. Which approaches can you take, and why?
- **[1]** Messages are coming into your queue faster than your application can process them. What would you do?
- **[1]** An order is saved in the database, but its Kafka event is missing. How do you solve this?
- **[1]** What happens if a transaction publishes a Kafka event but the database commit fails?
- **[1]** A message is consumed successfully, but the business operation executes twice. Where do you investigate?
- **[1]** How do you prevent duplicate payment processing with Kafka?

#### Advanced

- **[2]** A consumer fails in the middle of a batch or transaction. How do you safely reprocess the messages?
- **[1]** Event A arrives before Event B. How would you implement the Aggregator pattern?
- **[1]** One Kafka partition has much higher traffic than others. How would you fix it?
- **[1]** What would you do if a Kafka region goes down?
- **[1]** One consumer goes down and the whole group takes 15 seconds to recover. How would you cut this to 5 seconds?
- **[1]** Kafka shows zero lag, yet customers report delayed processing. How is that possible?
- **[1]** Messages are processed out of order after retries. How would you preserve ordering?
- **[1]** How do you handle thousands of events reaching an aggregator every second?

### Caching and Redis (6)

#### Easy

- **[1]** The cache is not working. What do you check?

#### Medium

- **[13]** Users see stale data even though the database has been updated. How would you debug it?
- **[5]** Redis goes down. Should your application go down too? How would you design the fallback?
- **[2]** Redis is working, but database load is still 100%. What is wrong?
- **[1]** How do you debug Redis issues?
- **[1]** Why does a cache start returning stale data after a deployment?

### Cloud, Docker, Kubernetes and CI/CD (31)

#### Easy

- **[1]** Why does a Java application behave differently in production than on your local machine?
- **[1]** CPU usage is high after a deployment. What will you check?
- **[1]** How do you debug network latency?
- **[1]** What do you do if the disk is full?

#### Medium

- **[8]** You add more pods, but response time does not improve or gets worse. What could be the bottleneck?
- **[6]** A Kubernetes pod keeps restarting, and the logs show nothing useful. How do you debug it?
- **[5]** Your service works in staging but randomly fails in production. Where do you start?
- **[4]** Response time increases right after a deployment. What do you check first, and how do you roll back safely?
- **[4]** A new deployment fails or breaks production. How would you troubleshoot it?
- **[3]** Why does your application behave differently after you scale the pods?
- **[3]** Your production server or application is down. What do you do first, and how do you stop it from happening again?
- **[1]** How would you troubleshoot a failing GitLab CI/CD pipeline?
- **[1]** Pods are Ready, but users still get errors. What does readiness actually guarantee?
- **[1]** An EC2 instance needs to access S3 securely. How would you configure it without storing credentials?
- **[1]** Your application behaves differently inside Docker than locally. Why?
- **[1]** One Kubernetes pod keeps crashing while the others work fine. How would you troubleshoot it?
- **[1]** A feature works in one pod but fails in another. What differences could exist?
- **[1]** Spring Boot API returns 500 only after deployment. How will you debug?
- **[1]** Users still hit old behavior after a new deployment. What went wrong?
- **[1]** A feature was deployed on Friday evening. On Monday everything is slow and nobody touched the code. What happened?
- **[1]** Restarting pods fixes performance temporarily. What does that tell you?
- **[1]** Why does a deployment suddenly increase 4xx errors instead of 5xx?
- **[1]** A circular dependency error appears after deployment. How would you resolve it?
- **[1]** How would you troubleshoot a production service running on GCP?

#### Advanced

- **[1]** Rollback fixes production, but root cause is unknown. How would you investigate safely?
- **[1]** A deployment passes health checks but causes production errors. What signals determine rollback?
- **[1]** Pods are healthy, CPU is low, but users get intermittent 504s. Where do you investigate?
- **[1]** How would you investigate memory issues in a Java application running inside Kubernetes?
- **[1]** One region works perfectly while another intermittently fails with identical code. What differs?
- **[1]** Only one customer experiences failures. How would you isolate a tenant-specific issue?
- **[1]** Different regions return different results. How would you isolate the cause?

### Logging and Monitoring (12)

#### Easy

- **[1]** How do you investigate application failures?

#### Medium

- **[6]** Logs exist everywhere, but following one request across services is still hard. What is missing?
- **[5]** A production issue appears only under heavy traffic and cannot be reproduced locally. How do you debug it?
- **[3]** Your Java API suddenly becomes slow in production. What JVM-level metrics would you check first?
- **[2]** Logs are missing in production but fine locally. What do you check first?
- **[2]** Users report failures, but the logs show no clear errors. How do you debug it?
- **[2]** Your application crashes without any clear error. How will you debug it?
- **[1]** Your API becomes slow only during peak traffic. Which metrics would you check?
- **[1]** You need to log every API request and response. What is the best approach?
- **[1]** Error rates are normal, but customer complaints increase. What metrics would you check?

#### Advanced

- **[1]** No exceptions appear in logs, but requests disappear. What observability gaps could hide the failure?
- **[1]** You see latency spikes from time to time. How do you design monitoring, alerts and dashboards to find the pattern?

### Frontend (Angular, React) (3)

#### Easy

- **[1]** API calls are firing twice after the page loads. Why?
- **[1]** Your React component keeps re-rendering without stopping. What is causing it?
- **[1]** The state changes, but the UI does not update. Why?

### System Design (10)

#### Medium

- **[3]** How would you design an application to handle 1 million requests per minute?
- **[2]** How would you handle more than 1 million transactions a day?
- **[1]** What happens to your system when traffic grows 100 times?
- **[1]** Your application handles 1,000 requests/sec today. Tomorrow it needs to handle 10,000. What changes would you consider?
- **[1]** What happens when your application receives 100,000 requests but can process only 10,000?
- **[1]** How would you process very large files efficiently?

#### Advanced

- **[4]** An API works perfectly with 100 users but fails with 10,000 concurrent users. What would you check first?
- **[2]** Why do jobs suddenly slow down badly at scale (fine at 50 GB, failing at 1 TB) without any code change?
- **[1]** How do you stop a user from joining the same contest twice during peak traffic?
- **[1]** Failures begin only after traffic crosses a threshold. How would you find the capacity limit?
