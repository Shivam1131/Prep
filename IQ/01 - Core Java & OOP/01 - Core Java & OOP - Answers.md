# Java Interview Answers

**Category 1: Core Java & OOP (65 Questions)**

# Questions

This set has **65 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic — foundations

**Q1.** What are the four pillars of OOP? Explain each with a practical example.

**Q2.** What is the difference between abstraction and encapsulation?

**Q3.** How do getters and setters support encapsulation? Does providing them automatically make a class well encapsulated?

**Q4.** What is the difference between an abstract class and an interface? When would you use each?

**Q5.** Can an abstract class contain constructors, fields, and concrete methods?

**Q6.** Can you directly instantiate an abstract class or an interface? Explain.

**Q7.** What is the difference between method overloading and method overriding?

**Q8.** What is the difference between an object’s identity and its state?

**Q9.** How do `==` and `equals()` differ? How does the behavior of `Object.equals()` differ from `String.equals()`?

**Q10.** What are the differences between `String`, `StringBuilder`, and `StringBuffer`?

**Q11.** Why is `String` immutable? What practical advantages does this provide?

**Q12.** What is the String Pool? How do string literals, `new String()`, and `intern()` relate to it?

**Q13.** Explain Java’s exception hierarchy.

**Q14.** What are checked and unchecked exceptions? Why does Java distinguish between them?

**Q15.** Explain the execution flow of `try`, `catch`, and `finally`.

**Q16.** What does `final` mean when applied to a variable, method, or class?

**Q17.** How do `final`, `finally`, and the historical `finalize()` method differ?

**Q18.** What is a marker interface? Give examples and explain its purpose.

**Q19.** What are serialization and deserialization? Where have you used them?

**Q20.** What is the Reflection API? Describe practical use cases.

## Intermediate — language behavior and implementation

**Q21.** How do default methods and static methods in interfaces differ? What problem does each solve?

**Q22.** Why would you make a constructor private?

**Q23.** What happens to the compiler-provided default constructor when you declare a parameterized constructor?

**Q24.** Why does superclass construction precede subclass initialization? What happens when a subclass constructor does not explicitly call `super()`?

**Q25.** Can constructors be inherited or overridden? Explain.

**Q26.** Can a class be declared `private`? How does the answer differ for top-level and nested classes?

**Q27.** What is the difference between a static nested class and a non-static inner class? Show how to instantiate each.

**Q28.** What is the difference between an IS-A relationship and a HAS-A relationship? When is composition preferable to inheritance?

**Q29.** Why does Java allow multiple interfaces but not multiple class inheritance? Can an interface extend multiple interfaces?

**Q30.** Why can’t private methods and final methods be overridden?

**Q31.** Can a class be both `abstract` and `final`? Explain.

**Q32.** What is method hiding? How does it differ from overriding, and how do static methods in classes and interfaces behave?

**Q33.** Can methods be overloaded by changing only the return type?

**Q34.** What is compile-time binding versus runtime binding? How does this apply to overloading and overriding?

**Q35.** Given `Parent p = new Child();`, which methods and fields can be accessed? What happens when both classes declare a field with the same name?

**Q36.** What is a covariant return type? How is it used in method overriding?

**Q37.** What restrictions apply when changing a method’s access level during overriding?

**Q38.** Can an overriding method declare a broader checked exception than the parent method?

**Q39.** Which methods inherited from `Object` can be overridden, and which cannot?

**Q40.** What is the contract between `equals()` and `hashCode()`? Implement both for a custom class and explain what breaks when the contract is violated.

**Q41.** Can two distinct objects have the same hash code? Does an equal hash code imply that the objects are equal?

**Q42.** What is the difference between a shallow copy and a deep copy?

**Q43.** Write an immutable class. How would you preserve immutability if it contains mutable fields?

**Q44.** What is the difference between `Serializable` and `Externalizable`? Demonstrate object serialization and deserialization.

**Q45.** How does try-with-resources work? Show a practical example.

**Q46.** When would you create a custom exception? Write an example showing how it is declared, thrown, and handled.

**Q47.** What are the roles of `BufferedInputStream` and `BufferedOutputStream`?

**Q48.** What are filter streams in Java I/O, and when would you use them?

**Q49.** Write a program that calculates the areas of different shapes using OOP and polymorphism.

**Q50.** Model a savings account or payment flow using encapsulation, abstraction, and polymorphism. Explain your class responsibilities.

## Advanced — edge cases and practical judgment

**Q51.** What happens when a class implements two interfaces containing conflicting default methods? How would you resolve the conflict?

**Q52.** How can an object have multiple interface types? Can you achieve polymorphic behavior without extending a shared concrete superclass?

**Q53.** Why is calling an overridable method from a constructor dangerous?

**Q54.** What happens when a constructor throws an exception? Does the caller receive a successfully constructed object?

**Q55.** Does a `finally` block always execute? Describe circumstances where it might not.

**Q56.** What happens when both the `try` block and the `finally` block throw exceptions?

**Q57.** What happens when both `try` and `finally` contain `return` statements?

**Q58.** In try-with-resources, what happens when both the operation and resource cleanup throw exceptions? How can you inspect both failures?

**Q59.** When is it appropriate to convert a checked exception into an unchecked exception?

**Q60.** What problems can arise from catching `Exception` or `Throwable` too broadly?

**Q61.** How would you log, wrap, or propagate an exception while preserving its original cause?

**Q62.** How would you optimize repeated string concatenation inside a loop?

**Q63.** When can autoboxing and unboxing create performance problems?

**Q64.** What does `System.out.println(Double.MIN_VALUE > 0.0d);` print, and why?

**Q65.** How would you use reflection to invoke a private method? What limitations and trade-offs would you consider?

---

# Part 1: Basic — Foundations

## Q1. What are the four pillars of OOP? Explain each with a practical example.

### The idea in one line

OOP (Object-Oriented Programming) is built on four ideas: **Encapsulation**, **Abstraction**, **Inheritance** and **Polymorphism**. Together they help us model real things as objects that are safe, reusable and easy to change.

### 1. Encapsulation: keep data safe inside the object

Put the data (fields) and the code that works on it (methods) together in one class, and **hide the data** behind `private`. Others can only change it through methods you control.

```java
public class BankAccount {
    private double balance;            // hidden, nobody can set it directly

    public void deposit(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("Amount must be positive");
        balance += amount;             // the only way to change balance
    }

    public double getBalance() { return balance; }
}
```

Nobody can do `account.balance = -5000`. Every change goes through the rules in `deposit()`.

### 2. Abstraction: show what it does, hide how it does it

The caller only knows **what** an object can do, not **how**. Think of a car: you press the brake pedal, you don't need to know how the hydraulic system works.

```java
public interface PaymentGateway {
    PaymentResult pay(String orderId, double amount);   // WHAT
}
// Razorpay, Stripe, PayPal classes each hide HOW they talk to their own servers
```

### 3. Inheritance: reuse common code from a parent

A child class gets the fields and methods of the parent, and adds or changes behaviour. It models an **IS-A** relationship.

```java
public class Account {
    protected double balance;
    public void deposit(double amt) { balance += amt; }
}

public class SavingsAccount extends Account {          // SavingsAccount IS-A Account
    private double interestRate = 0.04;
    public void addInterest() { balance += balance * interestRate; }
}
```

### 4. Polymorphism: one name, many forms

The same method call behaves differently depending on the actual object.

```java
List<PaymentGateway> gateways = List.of(new RazorpayGateway(), new StripeGateway());
for (PaymentGateway g : gateways) {
    g.pay("ORD-1", 500);       // each object runs its own version of pay()
}
```

- **Compile-time polymorphism** = method overloading (same name, different parameters).
- **Runtime polymorphism** = method overriding (child gives its own version of a parent method).

### Quick summary

| Pillar | What it means | Real-life example |
|---|---|---|
| Encapsulation | Hide data, control access | Bank balance changed only via deposit/withdraw |
| Abstraction | Show what, hide how | Car brake pedal |
| Inheritance | Reuse parent code (IS-A) | SavingsAccount IS-A Account |
| Polymorphism | Same call, different behaviour | `pay()` works differently for each gateway |

## Q2. What is the difference between abstraction and encapsulation?

### The idea in one line

- **Abstraction** is about **design**: decide what to **show** to the outside world (the "what").
- **Encapsulation** is about **protection**: decide what to **hide** and how to guard it (the "how is it kept safe").

### Example: a coffee machine

- **Abstraction:** the machine shows you buttons "Espresso", "Latte". You don't see the boiler, pump or grinder logic.
- **Encapsulation:** the water tank, temperature and pressure are locked inside the box. You can't touch the boiler directly; you can only press buttons.

### In Java

```java
// Abstraction: the interface tells WHAT the service does
public interface NotificationService {
    void send(String to, String message);
}

// Encapsulation: the class hides its data and internal steps
public class EmailService implements NotificationService {
    private final SmtpClient client;          // hidden
    private int retryCount = 3;               // hidden

    public void send(String to, String message) {
        String body = buildTemplate(message); // internal detail
        client.sendWithRetry(to, body, retryCount);
    }

    private String buildTemplate(String msg) { return "<html>" + msg + "</html>"; }
}
```

| | Abstraction | Encapsulation |
|---|---|---|
| Focus | What the object does | How data is protected |
| Level | Design level | Implementation level |
| Achieved by | Interfaces, abstract classes | `private` fields, getters/setters, access modifiers |
| Solves | Complexity (hides details) | Safety (prevents misuse of data) |

**Key point:** they work together. Abstraction decides the public face, encapsulation makes sure the private parts stay private.

## Q3. How do getters and setters support encapsulation? Does providing them automatically make a class well encapsulated?

### How they help

Getters and setters are the **gates** to private data. Because the field is private, every read and write goes through a method, so you can:

- **Validate** input (reject negative age).
- **Make a field read-only** (give only a getter).
- **Change the inside later** without breaking callers (for example, store age as birth date and calculate age in the getter).
- **Add logic** like logging, lazy loading or returning a copy.

```java
public class Employee {
    private int age;

    public int getAge() { return age; }

    public void setAge(int age) {
        if (age < 18 || age > 70) throw new IllegalArgumentException("Invalid age");
        this.age = age;
    }
}
```

### Do getters and setters automatically mean good encapsulation? No.

If you generate a getter and setter for **every** field with no rules, the field is basically public again. That is only "fake encapsulation".

```java
// Poor: anyone can set any balance
public class Account {
    private double balance;
    public double getBalance() { return balance; }
    public void setBalance(double balance) { this.balance = balance; }   // dangerous
}

// Good: expose behaviour, not raw data
public class Account {
    private double balance;
    public double getBalance() { return balance; }
    public void deposit(double amt) {
        if (amt <= 0) throw new IllegalArgumentException("Invalid amount");
        balance += amt;
    }
    public void withdraw(double amt) {
        if (amt > balance) throw new InsufficientFundsException();
        balance -= amt;
    }
}
```

Another common leak: returning a mutable internal object.

```java
private List<String> roles = new ArrayList<>();
public List<String> getRoles() { return roles; }          // caller can roles.clear()!
public List<String> getRoles() { return List.copyOf(roles); }   // safe, read-only copy
```

**Good encapsulation** means: keep the object always in a valid state, expose **meaningful actions** (`deposit`, `withdraw`) instead of raw setters, and never hand out your internal mutable objects.

## Q4. What is the difference between an abstract class and an interface? When would you use each?

### The idea in one line

- An **abstract class** is a **partially built parent**: it can hold state (fields), constructors and shared code. It says "you **are** one of these".
- An **interface** is a **contract**: a list of abilities. It says "you **can do** this".

### Comparison

| Point | Abstract class | Interface |
|---|---|---|
| Keyword | `abstract class`, used with `extends` | `interface`, used with `implements` |
| Multiple inheritance | A class can extend only **one** | A class can implement **many** |
| Fields | Any fields (instance, static, final or not) | Only `public static final` constants |
| Constructors | Yes | No |
| Methods | Abstract and concrete, any access modifier | Abstract, `default`, `static`, `private` (Java 9+) |
| State | Can hold object state | Cannot hold object state |
| Relationship | IS-A (strong family link) | CAN-DO (capability) |

### Example

```java
// Abstract class: shared state and shared code for a family of classes
public abstract class Vehicle {
    protected String registrationNo;
    protected Vehicle(String regNo) { this.registrationNo = regNo; }

    public void startEngine() { System.out.println("Engine started"); }  // shared
    public abstract int wheels();                    // each child decides
}

// Interfaces: abilities that unrelated classes can share
public interface Chargeable { void charge(); }
public interface GpsTrackable { Location currentLocation(); }

public class ElectricCar extends Vehicle implements Chargeable, GpsTrackable {
    public ElectricCar(String regNo) { super(regNo); }
    public int wheels() { return 4; }
    public void charge() { System.out.println("Charging"); }
    public Location currentLocation() { return new Location(18.52, 73.85); }
}
```

### When to use which

- **Use an interface** when you define a **contract** or capability that different, unrelated classes may share (`Comparable`, `Runnable`, `PaymentGateway`). This is the default choice, because it keeps classes loosely coupled and easy to mock in tests.
- **Use an abstract class** when closely related classes share **state and common code**, and you want to give a base implementation (for example, the Template Method pattern: `AbstractReportGenerator` with a fixed `generate()` flow and abstract steps).
- A common real design uses **both**: an interface for the contract and an abstract class that gives a helpful partial implementation (like `List` and `AbstractList` in the JDK).

## Q5. Can an abstract class contain constructors, fields, and concrete methods?

**Yes, all three.**

- **Constructors:** yes. You cannot call `new` on the abstract class directly, but the constructor runs when a **child** object is created (through `super(...)`). It is used to initialise the common fields.
- **Fields:** yes. Instance fields, static fields, final fields, with any access modifier.
- **Concrete methods:** yes. Normal methods with full bodies, which children inherit. It can even have **zero** abstract methods.

```java
public abstract class Shape {
    private final String name;              // field
    protected static int count = 0;         // static field

    protected Shape(String name) {          // constructor
        this.name = name;
        count++;
    }

    public String getName() { return name; }      // concrete method
    public abstract double area();                // abstract method
}

public class Circle extends Shape {
    private final double r;
    public Circle(double r) { super("Circle"); this.r = r; }   // calls Shape's constructor
    public double area() { return Math.PI * r * r; }
}
```

When you write `new Circle(2)`, Java first runs `Shape("Circle")`, then the rest of `Circle`'s constructor.

## Q6. Can you directly instantiate an abstract class or an interface? Explain.

**No.** Neither can be created with `new` directly, because they are **incomplete**: they may have methods with no body. Java won't let you create an object that has missing behaviour.

```java
Shape s = new Shape("x");          // compile error: Shape is abstract
Runnable r = new Runnable();       // compile error: Runnable is an interface
```

### What you can do

**1. Create an object of a concrete subclass and use the abstract type as the reference.**

```java
Shape s = new Circle(2);           // fine
```

**2. Use an anonymous class.** It looks like you are creating the interface, but Java actually creates a hidden, unnamed subclass for you.

```java
Runnable r = new Runnable() {
    @Override public void run() { System.out.println("Running"); }
};
```

**3. Use a lambda (for functional interfaces).**

```java
Runnable r = () -> System.out.println("Running");
```

In all cases the real object is of a **concrete class** that fills in all the missing methods.

## Q7. What is the difference between method overloading and method overriding?

### The idea in one line

- **Overloading:** same method name, **different parameters**, usually in the **same class**. Decided at **compile time**.
- **Overriding:** child class gives its **own version** of a parent method with the **same signature**. Decided at **runtime**.

### Example

```java
// Overloading: same name, different parameter lists
public class Calculator {
    int add(int a, int b)          { return a + b; }
    int add(int a, int b, int c)   { return a + b + c; }
    double add(double a, double b) { return a + b; }
}

// Overriding: child replaces parent behaviour
public class Animal {
    public String sound() { return "..."; }
}
public class Dog extends Animal {
    @Override
    public String sound() { return "Woof"; }
}

Animal a = new Dog();
a.sound();    // "Woof" -> decided at runtime by the actual object
```

| Point | Overloading | Overriding |
|---|---|---|
| Where | Same class (or parent and child) | Parent and child |
| Parameters | Must differ (number, type or order) | Must be the same |
| Return type | Can be anything | Same, or a subtype (covariant) |
| Access modifier | Any | Same or wider (not narrower) |
| Checked exceptions | Any | Same, narrower or none (not broader) |
| `static` / `private` / `final` | Can be overloaded | Cannot be overridden |
| Binding | Compile time (static) | Runtime (dynamic) |
| Also called | Compile-time polymorphism | Runtime polymorphism |

**Tip:** always put `@Override` on overriding methods. If you make a typo in the name or parameters, the compiler will catch it instead of silently creating a new overloaded method.

## Q8. What is the difference between an object's identity and its state?

- **Identity** = **which** object it is. It is unique for every object in memory, like an Aadhaar number for a person. Two objects can look exactly the same but still be different objects. In Java we compare identity with `==`.
- **State** = **what data** the object currently holds (the values of its fields). State can change over time. We compare state with `equals()` (if the class overrides it).

```java
Person p1 = new Person("Ravi", 30);
Person p2 = new Person("Ravi", 30);
Person p3 = p1;

p1 == p2;        // false -> different identity (two separate objects)
p1.equals(p2);   // true  -> same state (if equals() compares name and age)
p1 == p3;        // true  -> same identity (both point to the same object)

p1.setAge(31);   // state changed, identity is still the same object
p3.getAge();     // 31, because p3 is the same object
```

**Real-life view:** twins may have the same name, age and clothes (same state), but they are still two different people (different identity).

**Why it matters:**

- **Entities** (like a `Customer` with an ID) care about identity: same ID means same customer even if the address changed.
- **Value objects** (like `Money(100, "INR")`) care only about state: any two `Money(100, "INR")` are interchangeable.

## Q9. How do == and equals() differ? How does the behavior of Object.equals() differ from String.equals()?

### The idea in one line

- `==` checks if two references point to the **same object** (identity). For primitives (`int`, `double`) it compares the **values**.
- `equals()` checks if two objects are **meaningfully equal** (state), **if the class overrides it**.

### Object.equals() vs String.equals()

- `Object.equals()` (the default) is written as `return this == obj;`. So if a class does **not** override `equals()`, it behaves exactly like `==`.
- `String.equals()` is **overridden** to compare the **characters** one by one. Two different String objects with the same text are equal.

```java
String a = "hello";
String b = "hello";
String c = new String("hello");

a == b;          // true  -> both literals point to the same pooled object
a == c;          // false -> new String() creates a new object on the heap
a.equals(c);     // true  -> same characters

class Point { int x, y; Point(int x, int y) { this.x = x; this.y = y; } }
new Point(1, 2).equals(new Point(1, 2));   // false! Point uses Object.equals() (identity)
```

### Common traps

- **Never compare Strings with `==`** in business code. It may work for literals by luck and fail for strings read from a DB, file or request.
- **Wrapper caching trap:**

```java
Integer x = 127, y = 127;
x == y;          // true  (Integer cache from -128 to 127)
Integer m = 128, n = 128;
m == n;          // false (different objects)
m.equals(n);     // true
```

- To avoid `NullPointerException`, use `"ACTIVE".equals(status)` or `Objects.equals(a, b)`.

## Q10. What are the differences between String, StringBuilder, and StringBuffer?

| Point | String | StringBuilder | StringBuffer |
|---|---|---|---|
| Mutable? | No (immutable) | Yes | Yes |
| Thread-safe? | Yes (because immutable) | No | Yes (methods are `synchronized`) |
| Speed for many changes | Slow (new object each change) | Fastest | Slower than StringBuilder (locking cost) |
| Since | Java 1.0 | Java 5 | Java 1.0 |
| Use when | Text that does not change | Building text in one thread (most cases) | Rare: same builder shared by threads |

### Example

```java
String s = "Hi";
s = s + " there";        // creates a NEW String object; old "Hi" stays unchanged

StringBuilder sb = new StringBuilder("Hi");
sb.append(" there");     // changes the SAME object, no new object
sb.insert(0, ">> ").reverse();
String result = sb.toString();
```

### Why it matters in a loop

```java
// Bad: creates thousands of temporary String objects
String out = "";
for (int i = 0; i < 10_000; i++) out += i + ",";

// Good: one buffer that grows
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 10_000; i++) sb.append(i).append(',');
```

**Practical rule:** use `String` for normal values, `StringBuilder` when building text in loops, and almost never `StringBuffer` (if many threads really need to build one string together, the design usually needs a rethink).

## Q11. Why is String immutable? What practical advantages does this provide?

**Immutable** means once a String object is created, its content can never change. Any "change" (`concat`, `toUpperCase`, `replace`) returns a **new** String.

```java
String name = "ravi";
name.toUpperCase();          // returns "RAVI", but name is still "ravi"
name = name.toUpperCase();   // now name points to a new object "RAVI"
```

### Why Java made it immutable, and the benefits

**1. String Pool (memory saving).** Many variables can safely share one `"hello"` object in the pool. This is only safe because nobody can change it.

**2. Security.** Strings are used for usernames, passwords, file paths, URLs, DB connection strings and class names. If they were mutable, someone could change the value **after** a security check but **before** it is used.

```java
void openFile(String path) {
    checkPermission(path);   // check "/home/user/report.txt"
    // if String were mutable, another thread could change path to "/etc/passwd" here
    readFile(path);
}
```

**3. Thread safety.** Immutable objects can be shared between threads with no locking.

**4. Safe and fast HashMap keys.** A String's `hashCode()` is calculated once and **cached**. Because the content never changes, the hash never changes, so the key is always found in the right bucket.

**5. Class loading.** Class names are Strings; immutability ensures the JVM loads the class that was actually requested.

**Small side note:** for passwords, `char[]` is often preferred over `String`, because you can wipe a `char[]` after use, while a String stays in memory until garbage collection.

## Q12. What is the String Pool? How do string literals, new String(), and intern() relate to it?

### The idea in one line

The **String Pool** (String Constant Pool) is a special area in the **heap** where Java keeps **one shared copy** of each string literal, so the same text is not stored again and again.

### How each one behaves

```java
String a = "java";               // 1. literal -> taken from pool (added if missing)
String b = "java";               //    same literal -> reuses the SAME pooled object
String c = new String("java");   // 2. new -> always creates a NEW object on the heap
String d = c.intern();           // 3. intern -> returns the pooled copy of "java"

a == b;    // true   (same pooled object)
a == c;    // false  (c is a separate heap object)
a == d;    // true   (intern() gave back the pooled object)
```

**1. Literals:** the compiler puts them in the class file's constant pool. At runtime the JVM reuses the pooled copy.

**2. new String("java"):** always creates a **new** heap object. (The literal `"java"` itself also goes to the pool if not already there.) This is why `new String(...)` is almost never needed.

**3. intern():** "Give me the pool's copy of this text. If the pool doesn't have it yet, add it." Useful when you have **many duplicate strings created at runtime** (for example, millions of country codes read from a file) and want to save memory.

```java
String fromFile = reader.readLine();     // "IN" (a new object every time)
String code = fromFile.intern();         // all "IN" now share one object
```

### Extra points

- Since **Java 7**, the pool lives in the **main heap** (earlier it was in PermGen, which was small and could run out).
- Compile-time constants are joined at compile time: `"ja" + "va" == "java"` is `true`. But if one part is a variable, the result is a new object at runtime.
- Do not overuse `intern()`: interning unique values (like UUIDs) only fills the pool and adds lookup cost. Modern JVMs (G1) also offer **String deduplication** (`-XX:+UseStringDeduplication`) which removes duplicate character arrays automatically.

## Q13. Explain Java's exception hierarchy.

### The idea in one line

Everything that can be thrown in Java comes from one parent class: **`Throwable`**. It has two main children: **`Error`** (serious JVM problems you normally don't handle) and **`Exception`** (problems your program can handle).

```
                       Throwable
                 /                   \
            Error                     Exception
     (don't catch these)        /                  \
  - OutOfMemoryError     Checked exceptions     RuntimeException
  - StackOverflowError   - IOException          (unchecked)
  - NoClassDefFoundError - SQLException         - NullPointerException
                         - InterruptedException - IllegalArgumentException
                         - ClassNotFoundException - IllegalStateException
                                                - ArithmeticException
                                                - IndexOutOfBoundsException
                                                - ClassCastException
```

### The three groups

**1. Error:** something is badly wrong with the JVM or the environment, for example the heap is full (`OutOfMemoryError`) or the call stack is too deep (`StackOverflowError`). The application usually cannot fix this, so we don't catch it in normal code.

**2. Checked exceptions** (subclasses of `Exception` but **not** of `RuntimeException`): expected problems from the outside world, like a missing file or a DB that is down. The **compiler forces** you to either `catch` them or declare them with `throws`.

**3. Unchecked exceptions** (`RuntimeException` and its children): usually **programming bugs**, like calling a method on `null` or a wrong index. The compiler does **not** force you to handle them.

**Note:** `Error` is also unchecked (the compiler doesn't force handling).

## Q14. What are checked and unchecked exceptions? Why does Java distinguish between them?

### Checked exceptions

- Checked by the **compiler**. You must handle them with `try-catch` or declare them with `throws`, otherwise the code does not compile.
- They represent **recoverable situations outside your control**: file not found, network down, DB unavailable.

```java
public String readConfig(String path) throws IOException {    // must declare
    return Files.readString(Path.of(path));
}
```

### Unchecked exceptions

- Subclasses of `RuntimeException`. The compiler does **not** force handling.
- They usually mean a **bug** in the code or invalid input: `NullPointerException`, `IllegalArgumentException`, `ArrayIndexOutOfBoundsException`.

```java
public void setAge(int age) {
    // no "throws" clause needed for unchecked exceptions
    if (age < 0) throw new IllegalArgumentException("Age cannot be negative");
}
```

### Why the difference exists

Java's designers wanted two kinds of problems treated differently:

- **Checked:** "This can happen even when your code is perfect (the disk can fail). Think about it now." The compiler makes the caller aware.
- **Unchecked:** "This happens because the code is wrong. Fix the code instead of catching it everywhere." Forcing `try-catch` for every possible `NullPointerException` would make code unreadable.

### Real-world view

| | Checked | Unchecked |
|---|---|---|
| Parent | `Exception` (not Runtime) | `RuntimeException` |
| Compiler forces handling? | Yes | No |
| Typical cause | Outside world (I/O, network) | Bug or invalid input |
| Examples | `IOException`, `SQLException` | `NullPointerException`, `IllegalStateException` |

Modern frameworks like **Spring** mostly use unchecked exceptions (for example, it wraps `SQLException` into `DataAccessException`), because checked exceptions spread `throws` clauses through every layer, and in many cases the caller can't do anything useful with them anyway.

## Q15. Explain the execution flow of try, catch, and finally.

### The idea in one line

- **`try`**: code that might fail.
- **`catch`**: runs **only if** a matching exception is thrown in `try`.
- **`finally`**: runs **always** (success, exception or even `return`), used for cleanup.

### Flow

```java
public void process() {
    try {
        System.out.println("1. Start");
        int x = 10 / 0;                      // throws ArithmeticException
        System.out.println("2. Never printed");
    } catch (ArithmeticException e) {
        System.out.println("3. Caught: " + e.getMessage());
    } finally {
        System.out.println("4. Finally runs");
    }
    System.out.println("5. After try block");
}
// Output: 1, 3, 4, 5
```

### All cases

| What happens in try | Flow |
|---|---|
| No exception | try (full) -> finally -> code after |
| Exception, matching catch | try (until the error) -> catch -> finally -> code after |
| Exception, no matching catch | try (until the error) -> finally -> exception goes up to the caller |
| `return` inside try | value is prepared -> finally runs -> then the method returns |

### Rules to remember

- Multiple `catch` blocks are checked **top to bottom**. Put **specific** exceptions first and general ones (`Exception`) last, otherwise the code won't compile.
- **Multi-catch:** `catch (IOException | SQLException e)` handles both with one block.
- `try` must have at least one `catch` or a `finally` (or be a try-with-resources).
- `finally` is mainly for **cleanup** (closing files, releasing locks). For closing resources, **try-with-resources** is the better modern choice (see Q45).

## Q16. What does final mean when applied to a variable, method, or class?

`final` means **"cannot be changed after it is set"**. What exactly cannot change depends on where you use it.

### 1. final variable: value can be assigned only once

```java
final int MAX_RETRY = 3;
MAX_RETRY = 5;                       // compile error

final List<String> names = new ArrayList<>();
names.add("Ravi");                   // allowed! the list content can change
names = new ArrayList<>();           // compile error: the reference cannot change
```

**Important:** `final` on a reference means the **reference** can't point to another object. The **object itself** can still be changed. `final` is not the same as immutable.

- `final` fields must be set **once**: at declaration or in the constructor.
- `static final` is used for constants: `public static final double GST_RATE = 0.18;`
- Local variables used inside lambdas or anonymous classes must be `final` or **effectively final** (never reassigned).

### 2. final method: cannot be overridden

```java
public class Payment {
    public final void validate() { /* critical rule, children must not change it */ }
}
```

Used when a method contains logic that **must stay the same** in all subclasses (for example, security checks or the fixed steps of a template method).

### 3. final class: cannot be extended

```java
public final class String { ... }            // nobody can create a subclass of String
public final class Money { ... }
```

Used for **immutable classes** and security-sensitive classes, so nobody can create a subclass that changes their behaviour. Examples: `String`, `Integer`, `LocalDate`.

## Q17. How do final, finally, and the historical finalize() method differ?

They only look similar. They are completely different things.

| | `final` | `finally` | `finalize()` |
|---|---|---|---|
| What it is | Keyword (modifier) | Block used with `try` | Method of `Object` |
| Purpose | Stop change: variable, method, class | Cleanup code that always runs | Was meant for cleanup before GC removes an object |
| When it acts | Compile time | Right after try/catch | Whenever GC decides (maybe never) |
| Status today | Used everywhere | Used, but try-with-resources is often better | **Deprecated** (Java 9), marked for removal (Java 18) |

```java
final int x = 10;                          // final

try { riskyWork(); }
finally { lock.unlock(); }                 // finally

@Override
protected void finalize() { ... }          // finalize(): don't use in new code
```

### Why finalize() was a bad idea

- There is **no guarantee when** it runs, or that it runs at all.
- It **slows down** garbage collection (objects with `finalize()` need extra GC cycles).
- An object could "come back to life" inside `finalize()`, which causes strange bugs.

**Use instead:** `try-with-resources` with `AutoCloseable` for cleanup, or `java.lang.ref.Cleaner` (Java 9+) as a safety net.

## Q18. What is a marker interface? Give examples and explain its purpose.

### The idea in one line

A **marker interface** is an interface with **no methods**. It just "tags" a class so that the JVM or a library can check that tag and treat the class specially.

### Examples from the JDK

| Marker interface | What the tag means |
|---|---|
| `Serializable` | Objects of this class may be converted into bytes (serialized) |
| `Cloneable` | `Object.clone()` is allowed; otherwise it throws `CloneNotSupportedException` |
| `RandomAccess` | This List supports fast index access (like `ArrayList`), so algorithms can choose a faster path |
| `Remote` (RMI) | Methods may be called from another JVM |

### How it works

The code that cares simply checks `instanceof`:

```java
// Inside ObjectOutputStream (simplified)
if (!(obj instanceof Serializable)) {
    throw new NotSerializableException(obj.getClass().getName());
}

// Inside Collections utilities (simplified)
if (list instanceof RandomAccess) { /* use index loop */ } else { /* use iterator */ }
```

### Your own marker

```java
public interface Auditable { }                   // marker

public class Order implements Auditable { ... }

if (entity instanceof Auditable) auditLog.record(entity);
```

### Marker interface vs annotation

Today, **annotations** (like `@Entity`, `@Audited`) are more common for tagging, because they can carry extra data (`@Audited(level = HIGH)`) and can be put on methods and fields too.

The advantage of a marker interface: it is a real **type**, so the compiler can check it. For example, `void save(Auditable item)` will not compile if you pass a non-auditable object. An annotation can only be checked at runtime.

## Q19. What are serialization and deserialization? Where have you used them?

### The idea in one line

- **Serialization:** converting an object into a **stream of bytes** (or text like JSON), so it can be saved to a file, sent over the network, or stored in a cache.
- **Deserialization:** converting those bytes back into an **object**.

Think of it as packing furniture into a box for shipping (serialization) and assembling it again at the new house (deserialization).

### Java built-in serialization

```java
public class Employee implements Serializable {
    private static final long serialVersionUID = 1L;    // version tag
    private String name;
    private transient String password;                  // transient = NOT saved
    // constructor, getters...
}

// Serialize
try (ObjectOutputStream out = new ObjectOutputStream(new FileOutputStream("emp.ser"))) {
    out.writeObject(new Employee("Ravi", "secret"));
}

// Deserialize
try (ObjectInputStream in = new ObjectInputStream(new FileInputStream("emp.ser"))) {
    Employee e = (Employee) in.readObject();            // password will be null
}
```

### Key points

- The class must implement `Serializable`, otherwise you get `NotSerializableException`.
- **`transient`** fields are skipped (passwords, cached values, open connections).
- **`static`** fields are not saved (they belong to the class, not the object).
- **`serialVersionUID`**: a version number. If you change the class and the saved data has a different ID, deserialization fails with `InvalidClassException`. Always declare it explicitly.

### Where it is used in real projects

- **REST APIs:** Jackson converts Java objects to JSON and back (this is the most common form today).
- **Kafka / messaging:** events are serialized to JSON, Avro or Protobuf before sending.
- **Redis caching:** objects are serialized to store and read from Redis.
- **HTTP sessions:** session objects are serialized when sessions are shared or replicated across servers.
- **Deep copy** of objects (an old trick).

### Lead-level note: avoid native Java serialization for external data

Java's built-in `ObjectInputStream` has a long history of **security problems**: deserializing untrusted bytes can run harmful code (deserialization attacks). For anything crossing a system boundary, prefer **JSON, Avro or Protobuf**, which are also language-neutral and handle versioning better. If native deserialization can't be avoided, use **deserialization filters** (`ObjectInputFilter`, Java 9+) to allow only known classes.

## Q20. What is the Reflection API? Describe practical use cases.

### The idea in one line

**Reflection** lets Java code **look inside classes at runtime**: read their fields, methods, constructors and annotations, and even create objects and call methods **without knowing the class at compile time**.

### Small example

```java
Class<?> clazz = Class.forName("com.shop.Order");

for (Method m : clazz.getDeclaredMethods()) {
    System.out.println(m.getName());                   // list all methods
}

Object order = clazz.getDeclaredConstructor().newInstance();    // create object
Method setId = clazz.getMethod("setId", Long.class);
setId.invoke(order, 101L);                             // call method by name

Field status = clazz.getDeclaredField("status");
status.setAccessible(true);                            // open a private field
status.set(order, "NEW");
```

### Where it is used (you use it every day without writing it)

- **Spring:** scans classes for `@Component`, `@Autowired`, creates beans and injects dependencies.
- **Hibernate / JPA:** reads `@Entity`, `@Column` and sets private fields from DB rows.
- **Jackson:** reads fields and getters to convert objects to JSON and back.
- **JUnit:** finds methods marked `@Test` and runs them.
- **Dynamic proxies:** Spring AOP, `@Transactional` and Mockito mocks.
- **Plugin systems:** load a class by name from configuration.

### Downsides

- **Slower** than normal calls (much improved in modern JVMs, but still extra work).
- **No compile-time safety:** a typo in a method name fails only at runtime.
- **Breaks encapsulation:** it can access private members.
- **Module restrictions:** since Java 9 modules (and strongly since Java 16/17), deep reflection into JDK internals is blocked unless the module is explicitly opened.

**Rule:** reflection is great for **frameworks and tools**. In normal business code, prefer plain interfaces and polymorphism.

# Part 2: Intermediate — Language Behavior and Implementation

## Q21. How do default methods and static methods in interfaces differ? What problem does each solve?

Both were added to interfaces in **Java 8**, and both have method bodies, but they solve different problems.

### Default methods: add new behaviour without breaking old classes

Before Java 8, adding a new method to an interface broke **every** class that implemented it. Default methods give a ready-made body, so existing classes keep compiling.

This is how Java added `forEach()`, `stream()` and `removeIf()` to `Collection` and `Iterable` without breaking millions of existing classes.

```java
public interface PaymentGateway {
    PaymentResult pay(Order order);

    default boolean supportsRefund() {       // new method, old gateways still compile
        return false;
    }
}

public class StripeGateway implements PaymentGateway {
    public PaymentResult pay(Order o) { ... }
    @Override public boolean supportsRefund() { return true; }    // can override
}
```

### Static methods: helper methods that belong to the interface itself

They are **utility methods** related to the interface. They are called on the interface name and are **not inherited** by implementing classes.

```java
public interface Validator<T> {
    boolean validate(T value);

    static Validator<String> notBlank() {         // factory/helper method
        return s -> s != null && !s.isBlank();
    }
}

Validator<String> v = Validator.notBlank();       // called on the interface
```

Real JDK examples: `Comparator.comparing(...)`, `List.of(...)`, `Map.entry(...)`.

| | Default method | Static method |
|---|---|---|
| Called on | An object (`obj.method()`) | The interface (`Interface.method()`) |
| Inherited by classes? | Yes | No |
| Can be overridden? | Yes | No |
| Main purpose | Evolve interfaces without breaking them | Keep related helper/factory methods together |

## Q22. Why would you make a constructor private?

A **private constructor** means **nobody outside the class can call `new`**. You do this when you want to **control how objects are created**.

### Common reasons

**1. Singleton:** only one object should exist.

```java
public class AppConfig {
    private static final AppConfig INSTANCE = new AppConfig();
    private AppConfig() { }                         // nobody else can create it
    public static AppConfig getInstance() { return INSTANCE; }
}
```

**2. Utility classes:** classes that only have static methods (like `Math`, `Collections`) should never be created.

```java
public final class DateUtils {
    private DateUtils() { throw new AssertionError("No instances"); }
    public static boolean isWeekend(LocalDate d) { ... }
}
```

**3. Static factory methods:** give meaningful names, return cached objects, or return a subtype.

```java
public final class Money {
    private final BigDecimal amount;
    private Money(BigDecimal amount) { this.amount = amount; }

    public static Money of(String value) { return new Money(new BigDecimal(value)); }
    public static Money zero()           { return ZERO; }      // cached object
    private static final Money ZERO = new Money(BigDecimal.ZERO);
}
```

Example from the JDK: `Integer.valueOf(10)` returns a cached object instead of creating a new one.

**4. Builder pattern:** force creation through the builder only.

```java
User user = User.builder().name("Ravi").email("r@x.com").build();
```

**5. Constructor chaining:** a private constructor that only other constructors of the same class call.

## Q23. What happens to the compiler-provided default constructor when you declare a parameterized constructor?

**It disappears.** Java adds a no-argument constructor **only if you write no constructor at all**. As soon as you write **any** constructor, Java stops adding the default one.

```java
public class Employee {
    private String name;
    public Employee(String name) { this.name = name; }
}

new Employee("Ravi");    // OK
new Employee();          // compile error: no such constructor
```

### Why this matters in real projects

**1. Child classes break.** A child constructor calls `super()` (no arguments) automatically. If the parent has no no-arg constructor, the child won't compile.

```java
public class Manager extends Employee {
    public Manager() { }               // compile error: implicit super() not found
    public Manager(String n) { super(n); }    // fix: call the right parent constructor
}
```

**2. Frameworks need it.** JPA/Hibernate entities and (by default) Jackson need a **no-arg constructor** to create objects using reflection. If you add a parameterized constructor, **add a no-arg one too** (it can be `protected` for JPA).

```java
@Entity
public class Customer {
    protected Customer() { }                              // for JPA
    public Customer(String name) { this.name = name; }    // for our code
}
```

## Q24. Why does superclass construction precede subclass initialization? What happens when a subclass constructor does not explicitly call super()?

### Why the parent is built first

A child object **contains** the parent part inside it. The child's code may use the parent's fields and methods, so the parent part must be **ready first**. Like a house: the foundation is built before the walls.

### What happens if you don't call super()

The compiler **automatically inserts `super();`** (the no-argument parent constructor) as the **first line** of every child constructor that doesn't call `super(...)` or `this(...)` itself.

```java
class Vehicle {
    Vehicle() { System.out.println("1. Vehicle constructor"); }
}

class Car extends Vehicle {
    Car() {
        // compiler adds: super();
        System.out.println("2. Car constructor");
    }
}

new Car();
// Output:
// 1. Vehicle constructor
// 2. Car constructor
```

### Full creation order of new Child()

1. Static blocks of parent, then child (only once, when the class is first loaded).
2. Parent: field initializers and instance blocks, then the parent constructor body.
3. Child: field initializers and instance blocks, then the child constructor body.

### Rules

- `super(...)` or `this(...)` must be the **first statement** (Java 22+ is relaxing this as a preview feature, allowing simple statements before `super(...)` that don't touch `this`).
- If the parent has **no no-arg constructor**, the child **must** call `super(args)` explicitly, otherwise compile error.
- Every constructor chain eventually reaches `Object()`.

## Q25. Can constructors be inherited or overridden? Explain.

**No to both.**

### Not inherited

A constructor has the **same name as its class**. A `Car` cannot have a constructor named `Vehicle`, so inheriting it makes no sense. Each class must declare its own constructors. A child can only **call** the parent's constructor using `super(...)`.

```java
class Vehicle {
    Vehicle(String regNo) { ... }
}
class Car extends Vehicle {
    // Car does NOT get Vehicle(String) automatically
    Car(String regNo) { super(regNo); }      // must write its own and call the parent's
}
new Car("MH12AB1234");                       // works only because Car declared it
```

### Not overridden

Overriding needs the **same method signature in the child**, and the child's constructor will always have a different name. Constructors are also not called on an object (no polymorphism); they are called to **create** one.

### What you can do

- **Overload** constructors in the same class (different parameters).
- **Chain** them with `this(...)` inside the same class and `super(...)` to the parent.

```java
class Car extends Vehicle {
    Car(String regNo)              { this(regNo, "Petrol"); }   // chain to 2nd constructor
    Car(String regNo, String fuel) { super(regNo); this.fuel = fuel; }
}
```

## Q26. Can a class be declared private? How does the answer differ for top-level and nested classes?

### Top-level class: No

A top-level class (one in its own `.java` file) can only be **`public`** or **package-private** (no modifier). `private` or `protected` causes a compile error. "Private to what?" There is no outer class to be private inside.

```java
private class Helper { }        // compile error at top level
class Helper { }                // OK: visible only inside the same package
```

### Nested class: Yes

A class declared **inside another class** can be `private`, `protected`, package-private or `public`, just like a field. A `private` nested class is visible **only inside the outer class**. This is great for hiding helper types.

```java
public class LinkedList<E> {
    private static class Node<E> {     // private nested class: an internal detail
        E item;
        Node<E> next;
    }
    private Node<E> head;
}
```

`java.util.HashMap` does exactly this with its internal `Node` class: users of `HashMap` never see it.

## Q27. What is the difference between a static nested class and a non-static inner class? Show how to instantiate each.

### The idea in one line

- **Static nested class:** a normal class that just **lives inside** another class for grouping. It does **not** need an outer object.
- **Inner class (non-static):** **tied to an object** of the outer class. It holds a hidden reference to that outer object and can use its fields directly.

```java
public class Bank {
    private String bankName = "SBI";
    private static String country = "India";

    // Static nested class
    public static class Branch {
        void show() {
            System.out.println(country);      // OK: static member of outer class
            // System.out.println(bankName);  // ERROR: no outer object here
        }
    }

    // Inner class
    public class Account {
        void show() {
            System.out.println(bankName);     // OK: uses the outer object's field
        }
    }
}
```

### How to create them

```java
// Static nested: no outer object needed
Bank.Branch branch = new Bank.Branch();

// Inner: needs an outer object first
Bank bank = new Bank();
Bank.Account account = bank.new Account();
```

| | Static nested class | Inner class |
|---|---|---|
| Needs outer object? | No | Yes |
| Access outer instance fields? | No (only static ones) | Yes, directly |
| Hidden reference to outer object? | No | Yes |
| Create | `new Outer.Nested()` | `outer.new Inner()` |
| Typical use | Builders, helper/node classes | Iterators that read the outer object's data |

### Lead-level tip: prefer static nested classes

An inner class keeps a hidden reference to its outer object. If the inner object lives long (for example, it is passed to a cache, a thread or a listener), it keeps the **whole outer object alive**, which can cause a **memory leak**. So: **make nested classes `static` unless they truly need the outer object.** The `Builder` in the Builder pattern is a static nested class for exactly this reason.

## Q28. What is the difference between an IS-A relationship and a HAS-A relationship? When is composition preferable to inheritance?

### The idea in one line

- **IS-A (inheritance):** "a `Car` **is a** `Vehicle`". Created with `extends` / `implements`.
- **HAS-A (composition):** "a `Car` **has an** `Engine`". Created by keeping another object as a **field**.

```java
// IS-A
class Car extends Vehicle { }

// HAS-A
class Car {
    private final Engine engine;          // Car HAS-A Engine
    Car(Engine engine) { this.engine = engine; }
    void start() { engine.start(); }      // delegate the work
}
```

### Why "favour composition over inheritance"

Inheritance looks easy but creates **tight coupling**: the child depends on the parent's internal details. A change in the parent can silently break children (the "fragile base class" problem).

**Famous example of inheritance gone wrong:**

```java
// Want: a HashSet that counts how many items were added
class CountingSet<E> extends HashSet<E> {
    int count = 0;
    @Override public boolean add(E e) { count++; return super.add(e); }
    @Override public boolean addAll(Collection<? extends E> c) {
        count += c.size(); return super.addAll(c);
    }
}
// addAll(List.of(1,2,3)) gives count = 6, not 3!
// HashSet.addAll() internally calls add() for each item, so it counts twice.
```

**With composition:** wrap a `Set` and forward calls. No dependence on `HashSet` internals.

```java
class CountingSet<E> {
    private final Set<E> set = new HashSet<>();
    private int count = 0;
    public boolean add(E e) { count++; return set.add(e); }
    public boolean addAll(Collection<? extends E> c) {
        count += c.size();
        return set.addAll(c);
    }
}
```

### When to choose which

**Use inheritance when:**

- There is a **true, permanent IS-A** relationship, and the child can fully replace the parent everywhere (Liskov Substitution).
- You control both classes, or the parent is designed for extension (abstract base classes, template methods).

**Use composition when (most of the time):**

- You only want to **reuse some behaviour** ("I need its code" is not a reason to extend).
- Behaviour should be **changeable at runtime** (swap `EmailNotifier` for `SmsNotifier`).
- You want to **combine** multiple behaviours (Java allows only one parent class).
- You want to **test** easily: inject a mock dependency.

This is exactly how Spring works: services **have** repositories and clients injected (composition), rather than extending them.

## Q29. Why does Java allow multiple interfaces but not multiple class inheritance? Can an interface extend multiple interfaces?

### Why not multiple class inheritance: the Diamond Problem

If a class could extend two classes that both have the same method (or field) with **different code**, Java wouldn't know which one to use.

```
        Device
        start()
       /       \
 Printer       Scanner
 start()       start()      <- different code in each
       \       /
     PrintScanner           <- which start() should it get?
```

Classes also carry **state** (fields). Combining state from two parents creates confusion about which copy of a field to use and in which order to run constructors. Java avoided all of this by allowing only **one parent class**.

### Why multiple interfaces are fine

Interfaces traditionally had **no state and no code**, only method declarations. Implementing two interfaces that both declare `start()` just means "I promise to write `start()`", and there is only one implementation: yours.

Since Java 8 interfaces can have `default` methods, so a conflict is possible. Java handles it with a simple rule: **if two interfaces give the same default method, the class must override it** and choose (see Q51). Still no state is involved, so it stays simple.

### Can an interface extend multiple interfaces? Yes

```java
public interface Readable  { String read(); }
public interface Writable  { void write(String data); }
public interface ReadWrite extends Readable, Writable { }    // OK

public class FileChannel implements ReadWrite {
    public String read() { ... }
    public void write(String data) { ... }
}
```

**Summary:** a class `extends` only one class, but can `implement` many interfaces. An interface can `extend` many interfaces.

## Q30. Why can't private methods and final methods be overridden?

### Private methods: the child can't even see them

Overriding means the child **replaces** a method it inherited. A `private` method is **not inherited**: it is invisible outside its own class. So there is nothing to override. If the child writes a method with the same name, it is just a **new, unrelated method**.

```java
class Parent {
    private void log() { System.out.println("Parent log"); }
    public void run() { log(); }              // always calls Parent's log()
}
class Child extends Parent {
    private void log() { System.out.println("Child log"); }   // NOT an override
}

new Child().run();    // prints "Parent log"
// Adding @Override to Child.log() would give a compile error
```

### Final methods: the parent has locked them

`final` is the parent saying "**this behaviour must not change**". The compiler rejects any attempt to override it.

```java
class Payment {
    public final void validateAmount(double amt) {
        if (amt <= 0) throw new IllegalArgumentException();
    }
}
class UpiPayment extends Payment {
    public void validateAmount(double amt) { }   // compile error: method is final
}
```

### Why Java does this

- **Private:** keeps internal helper methods truly internal. The parent's own logic can never be hijacked by a child.
- **Final:** protects important logic (security checks, fixed algorithm steps) and lets the JVM call the method directly (no dynamic lookup needed).

Both are resolved at **compile time** (static binding), which is also why they behave this way.

## Q31. Can a class be both abstract and final? Explain.

**No. It's a compile error.** The two keywords mean opposite things:

- **`abstract`** = "I am incomplete. **Someone must extend me** and fill in the missing parts."
- **`final`** = "**Nobody may extend me.**"

A class that must be extended but can never be extended would be useless: it could never have objects.

```java
public abstract final class Shape { }   // compile error: illegal combination of modifiers
```

The same rule applies to methods: an `abstract` method must be overridden, a `final` method can't be, so `abstract final void draw();` is also illegal. Similarly, `abstract` can't be combined with `private` or `static` on a method, because those can't be overridden either.

**What you probably want instead:**

- A class that **can't be extended and can't be created** (a utility class): make it `final` with a **private constructor**.

```java
public final class StringUtils {
    private StringUtils() { }
    public static boolean isBlank(String s) { return s == null || s.isBlank(); }
}
```

- A class that **can be extended only by specific classes**: use a **sealed** class (Java 17).

## Q32. What is method hiding? How does it differ from overriding, and how do static methods in classes and interfaces behave?

### The idea in one line

When a child class declares a **static** method with the same signature as a static method in its parent, it doesn't override it. It **hides** it. Which method runs depends on the **reference type** (compile time), not the actual object.

```java
class Parent {
    static String who()   { return "Parent static"; }
    String name()         { return "Parent instance"; }
}
class Child extends Parent {
    static String who()   { return "Child static"; }      // HIDING
    @Override String name() { return "Child instance"; }  // OVERRIDING
}

Parent p = new Child();
p.who();      // "Parent static"   -> decided by reference type (Parent)
p.name();     // "Child instance"  -> decided by real object (Child)
```

| | Overriding | Hiding |
|---|---|---|
| Applies to | Instance methods | Static methods (and fields) |
| Decided by | Actual object type, at runtime | Reference type, at compile time |
| Polymorphism? | Yes | No |
| `@Override` allowed? | Yes | No (compile error) |

**Tip:** always call static methods using the **class name** (`Child.who()`), never through an object reference. Calling them through a reference is what makes hiding confusing.

### Rules to remember

- A static method **cannot** hide an instance method, and an instance method **cannot** override a static one. Both are compile errors.
- **Fields are also hidden, not overridden** (see Q35).

### Static methods in interfaces

Static methods in an interface are **not inherited at all** by implementing classes or sub-interfaces. You must call them through the interface name.

```java
interface Util { static void help() { } }
class Impl implements Util { }

Util.help();      // OK
Impl.help();      // compile error
new Impl().help(); // compile error
```

This avoids diamond-style confusion when a class implements many interfaces with static methods of the same name.

## Q33. Can methods be overloaded by changing only the return type?

**No.** Overloaded methods must differ in their **parameter list** (number, types or order). The return type is **not** part of the method signature that Java uses to pick a method.

```java
class Calculator {
    int    getValue() { return 1; }
    double getValue() { return 1.0; }     // compile error: method already defined
}
```

### Why

When you call a method, you are **allowed to ignore the return value**:

```java
calc.getValue();          // which one should Java call? It can't tell.
```

Java chooses the method only from the **name and the arguments you pass**. If two methods have the same name and parameters, the call is ambiguous no matter what they return.

### What works

```java
int    sum(int a, int b)       { return a + b; }
double sum(double a, double b) { return a + b; }    // OK: parameter types differ
long   sum(int a, int b, int c){ return a + b + c; } // OK: parameter count differs
```

Changing the return type is fine **as long as the parameters also differ**.

## Q34. What is compile-time binding versus runtime binding? How does this apply to overloading and overriding?

**Binding** = connecting a method **call** to the method **code** that will run.

### Compile-time (static, early) binding

The compiler decides which method to call, based on the **reference type** and the **argument types**.

Used for: **overloaded** methods, `static`, `private` and `final` methods, and **fields**.

### Runtime (dynamic, late) binding

The JVM decides **while the program runs**, based on the **actual object** in memory.

Used for: **overridden** instance methods.

### One example that shows both

```java
class Printer {
    void print(Object o) { System.out.println("Printer: Object"); }
    void print(String s) { System.out.println("Printer: String"); }
}
class ColorPrinter extends Printer {
    @Override void print(Object o) { System.out.println("ColorPrinter: Object"); }
    @Override void print(String s) { System.out.println("ColorPrinter: String"); }
}

Printer p = new ColorPrinter();
Object  msg = "hello";            // reference type is Object, real object is a String

p.print(msg);
// Step 1 (compile time, overloading): msg's declared type is Object -> print(Object) chosen
// Step 2 (runtime, overriding): real object is ColorPrinter -> ColorPrinter's version runs
// Output: "ColorPrinter: Object"
```

**Key takeaway:**

- **Overloading** looks at the **declared types** of the arguments (compile time).
- **Overriding** looks at the **real type** of the object the method is called on (runtime).

The JVM implements runtime binding using a **virtual method table (vtable)** per class: a lookup table from each method to the right implementation, so the lookup is fast.

## Q35. Given Parent p = new Child();, which methods and fields can be accessed? What happens when both classes declare a field with the same name?

### What you can call

The **reference type (`Parent`) decides what you are allowed to call**. The **object type (`Child`) decides which version of an overridden method actually runs**.

```java
class Parent {
    String name = "Parent field";
    void show()        { System.out.println("Parent show"); }
    static void stat() { System.out.println("Parent static"); }
}
class Child extends Parent {
    String name = "Child field";        // same field name: HIDES the parent's field
    @Override void show() { System.out.println("Child show"); }
    void childOnly()   { System.out.println("Only in child"); }
    static void stat() { System.out.println("Child static"); }
}

Parent p = new Child();
p.show();        // "Child show"     -> overridden method: runtime object wins
p.name;          // "Parent field"   -> fields: reference type wins
p.stat();        // "Parent static"  -> static: reference type wins
p.childOnly();   // compile error: Parent doesn't have this method

((Child) p).childOnly();   // OK after a cast
((Child) p).name;          // "Child field"
```

### Rules

| Member | Which one is used? |
|---|---|
| Instance method (overridden) | The **object's** (Child) |
| Field | The **reference type's** (Parent) |
| Static method | The **reference type's** (Parent) |
| Child-only method | Not visible without a cast |

### Same field name in both classes

Fields are **not polymorphic**. The child object actually contains **two separate fields**: `Parent.name` and `Child.name`. Which one you see depends on the reference type. Inside `Child`, you can reach the parent's one with `super.name`.

**Best practice:** never give a child field the same name as a parent field. Keep fields `private` and access them through methods, so polymorphism works the way you expect.

## Q36. What is a covariant return type? How is it used in method overriding?

### The idea in one line

When overriding a method, the child may return a **more specific type (a subtype)** than the parent's method returns. This is a **covariant return type** (allowed since Java 5).

```java
class Animal { }
class Dog extends Animal { }

class AnimalShelter {
    Animal adopt() { return new Animal(); }
}
class DogShelter extends AnimalShelter {
    @Override
    Dog adopt() { return new Dog(); }      // returns Dog instead of Animal: allowed
}

DogShelter shelter = new DogShelter();
Dog d = shelter.adopt();                   // no cast needed
```

### Why it is useful

Without it, the caller would have to cast: `Dog d = (Dog) shelter.adopt();`. Covariant returns give **type safety and cleaner code**.

### Real uses

- **`clone()`:** `Object.clone()` returns `Object`, but your class can override it to return its own type.

```java
@Override
public Employee clone() {                  // instead of returning Object
    try { return (Employee) super.clone(); }
    catch (CloneNotSupportedException e) { throw new AssertionError(e); }
}
```

- **Builders in a class hierarchy:** a child builder returns its own type so method chaining keeps working.

### Rules

- Works only for **reference types**. For primitives, the return type must be exactly the same (`int` can't become `short`).
- The new return type must be a **subtype** of the original, never a parent type or an unrelated type.

## Q37. What restrictions apply when changing a method's access level during overriding?

### The rule

An overriding method can keep the **same** access level or make it **wider (more visible)**. It can **never make it narrower**.

Order from narrowest to widest: `private` < package-private (default) < `protected` < `public`

| Parent method | Child override may be |
|---|---|
| `public` | `public` only |
| `protected` | `protected` or `public` |
| default (package-private) | default, `protected` or `public` |
| `private` | Not overridable (not inherited) |

```java
class Parent {
    protected void process() { }
}
class Child extends Parent {
    @Override public void process() { }      // OK: wider
}
class BadChild extends Parent {
    @Override void process() { }             // compile error: narrower than protected
}
```

### Why: Liskov Substitution

Code that uses a `Parent` reference expects to call `process()` wherever the parent allows it. If a child could make it `private`, then:

```java
Parent p = new BadChild();
p.process();     // allowed by Parent's rules, but the real object hides it
```

A child must be usable **everywhere** the parent is used, so it can't take away access that the parent promised. The same idea is behind the exception rule (Q38): a child may do **more** for callers, never less.

**Interface note:** all interface methods are implicitly `public`, so implementing methods **must** be `public`. A common beginner error is forgetting `public` when implementing an interface method.

## Q38. Can an overriding method declare a broader checked exception than the parent method?

**No.** An overriding method can throw:

- the **same** checked exceptions,
- **narrower** ones (subclasses),
- **fewer** ones, or **none**,
- **any unchecked** exceptions (`RuntimeException` and its children). These are not restricted.

It can **not** throw a **new or broader checked** exception.

```java
class FileReaderService {
    public String read() throws IOException { ... }
}

class GoodReader extends FileReaderService {
    @Override public String read() throws FileNotFoundException { ... }  // OK: narrower
}
class NoExceptionReader extends FileReaderService {
    @Override public String read() { ... }                               // OK: none
}
class BadReader extends FileReaderService {
    @Override public String read() throws Exception { ... }              // compile error
}
class AlsoBad extends FileReaderService {
    @Override public String read() throws SQLException { ... }           // compile error
}
```

### Why

The caller writes code for the **parent's** contract:

```java
FileReaderService r = getReader();        // could be any child at runtime
try {
    r.read();
} catch (IOException e) { ... }           // the caller only prepared for IOException
```

If a child could throw `SQLException` or a plain `Exception`, it would escape this `catch`, and the compiler's checked-exception guarantee would be broken.

**Practical tip:** when a child really needs to report a different checked failure (for example, a DB-based implementation throwing `SQLException`), **wrap it** in an allowed exception or in an unchecked one, keeping the original as the cause:

```java
catch (SQLException e) { throw new IOException("Failed to read from DB", e); }
```

## Q39. Which methods inherited from Object can be overridden, and which cannot?

Every class extends `java.lang.Object`. Here are its methods:

| Method | Can override? | Notes |
|---|---|---|
| `equals(Object)` | Yes | Override for value comparison |
| `hashCode()` | Yes | Must be overridden together with `equals()` |
| `toString()` | Yes | Override for readable logs and debugging |
| `clone()` | Yes (it is `protected`) | Usually made `public` with a covariant return type |
| `finalize()` | Yes, but deprecated | Do not use in new code |
| `getClass()` | **No** (`final`) | Returns the runtime class |
| `notify()` | **No** (`final`) | Thread coordination |
| `notifyAll()` | **No** (`final`) | Thread coordination |
| `wait()` (3 versions) | **No** (`final`) | Thread coordination |

### Why some are final

- **`getClass()`** must always tell the truth about the real class. Frameworks and the JVM itself depend on it. If you could override it, you could lie about an object's type.
- **`wait()`, `notify()`, `notifyAll()`** work closely with the JVM's built-in monitor (lock) for every object. Changing them could break thread synchronization for the whole program.

### What you should override in practice

- **`toString()`**: almost always (great for logs).
- **`equals()` and `hashCode()`**: for value-like objects and anything used as a `HashMap` key or in a `HashSet`. Use **records** (Java 16) to get all three generated automatically.
- **`clone()`**: rarely. Prefer a **copy constructor** or a static factory like `Employee.copyOf(other)`, which is simpler and safer.

## Q40. What is the contract between equals() and hashCode()? Implement both for a custom class and explain what breaks when the contract is violated.

### The contract

1. **If two objects are equal by `equals()`, they MUST have the same `hashCode()`.**
2. If two objects have the same `hashCode()`, they **may or may not** be equal (collisions are allowed).
3. `hashCode()` must return the **same value** every time for the same object, as long as the fields used in `equals()` don't change.

`equals()` itself must be:

- **Reflexive:** `a.equals(a)` is true.
- **Symmetric:** if `a.equals(b)` then `b.equals(a)`.
- **Transitive:** if `a.equals(b)` and `b.equals(c)`, then `a.equals(c)`.
- **Consistent:** gives the same answer each time, if nothing changed.
- **Null-safe:** `a.equals(null)` is false (never throws).

### Implementation

```java
public final class Employee {
    private final String empId;
    private final String name;

    public Employee(String empId, String name) { this.empId = empId; this.name = name; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;                          // same object
        if (!(o instanceof Employee other)) return false;    // null or another type
        return Objects.equals(empId, other.empId)
            && Objects.equals(name, other.name);
    }

    @Override
    public int hashCode() {
        return Objects.hash(empId, name);           // use the SAME fields as equals
    }
}
```

**Even simpler (Java 16+):** `public record Employee(String empId, String name) { }` generates correct `equals()`, `hashCode()` and `toString()`.

### What breaks if you violate it

**Case: equals() overridden, hashCode() NOT overridden**

```java
Set<Employee> set = new HashSet<>();
set.add(new Employee("E1", "Ravi"));
set.contains(new Employee("E1", "Ravi"));   // false!
set.add(new Employee("E1", "Ravi"));        // duplicate gets added, size = 2
```

**Why:** `HashSet`/`HashMap` first use `hashCode()` to pick a **bucket**, and only then call `equals()` inside that bucket. Two "equal" objects with different default hash codes go to **different buckets**, so `equals()` is never even called.

**Effects in real systems:**

- Duplicates in `HashSet`.
- `map.get(key)` returns `null` even though the "same" key was stored. This is a common cause of cache misses and memory leaks (entries are added but never found or removed).

**Case: hashCode() overridden, equals() NOT overridden:** the objects land in the same bucket, but `equals()` compares identity, so they are still treated as different. You get duplicates again.

**Case: a constant hashCode() such as return 42;** this is technically correct but every entry goes into one bucket, so lookups become slow, O(n) (or O(log n) after Java 8 treeification).

## Q41. Can two distinct objects have the same hash code? Does an equal hash code imply that the objects are equal?

### Yes, two different objects can have the same hash code

`hashCode()` returns an `int`, which has about **4.3 billion** possible values. The number of possible objects (all possible strings, for example) is **unlimited**. So by the **pigeonhole principle**, different objects **must** sometimes share a hash code. This is called a **collision**.

```java
"Aa".hashCode();    // 2112
"BB".hashCode();    // 2112   -> same hash code, different strings
"Aa".equals("BB");  // false
```

### No, an equal hash code does NOT mean the objects are equal

The rule only works in **one direction**:

- `a.equals(b)` is **true** -> `a.hashCode() == b.hashCode()` **must** be true.
- `a.hashCode() == b.hashCode()` -> `a.equals(b)` **might** be true or false.

Think of hash codes like **PIN codes (postal codes)**: everyone in the same house has the same PIN code, but having the same PIN code doesn't mean two people live in the same house.

### How HashMap deals with it

The hash code only selects a **bucket**. Inside the bucket, `HashMap` calls **`equals()`** to find the exact key. Collisions are normal and handled. Too many collisions only slow things down (that's why Java 8 turns a long bucket list into a **red-black tree** after 8 entries).

## Q42. What is the difference between a shallow copy and a deep copy?

### The idea in one line

- **Shallow copy:** creates a new outer object, but **inner objects are shared** with the original (only references are copied).
- **Deep copy:** creates a new outer object **and new copies of all inner objects**. Nothing is shared.

### Example

```java
class Address { String city; Address(String c) { city = c; } }

class Employee {
    String name;
    Address address;
    Employee(String n, Address a) { name = n; address = a; }
}

Employee original = new Employee("Ravi", new Address("Pune"));

// Shallow copy: shares the same Address object
Employee shallow = new Employee(original.name, original.address);
shallow.address.city = "Mumbai";
System.out.println(original.address.city);     // "Mumbai"  <- original changed too!

// Deep copy: new Address object
Employee deep = new Employee(original.name, new Address(original.address.city));
deep.address.city = "Delhi";
System.out.println(original.address.city);     // still "Mumbai"
```

```
Shallow copy:                          Deep copy:
original --> Address("Pune")           original --> Address("Pune")
shallow  ----^ (same object)           deep     --> Address("Pune") (separate copy)
```

**Note:** `String` fields are safe to share even in a shallow copy because Strings are immutable.

### Ways to make copies

| Method | Copy type |
|---|---|
| `Object.clone()` (default) | Shallow |
| `new ArrayList<>(list)`, `List.copyOf(list)` | Shallow (new list, same elements) |
| Copy constructor that copies inner objects too | Deep (you control it) |
| Serialize and deserialize (Jackson, etc.) | Deep (slower) |
| Immutable objects | No copy needed: nothing can change |

**Best practice:** prefer **copy constructors** or static factories over `clone()`. Better still, use **immutable** inner objects so sharing them is safe and copying is not needed.

## Q43. Write an immutable class. How would you preserve immutability if it contains mutable fields?

### Rules for an immutable class

1. Make the class **`final`** (no subclass can add mutable behaviour).
2. Make all fields **`private final`**.
3. **No setters.**
4. Initialise all fields in the **constructor**.
5. For mutable fields (`List`, `Date`, arrays, your own mutable classes): make a **defensive copy** coming **in** (constructor) and going **out** (getter).
6. Don't let `this` escape during construction.

### Example

```java
public final class Order {
    private final String orderId;
    private final BigDecimal amount;              // BigDecimal is immutable: safe to share
    private final List<String> items;             // List is mutable: must protect
    private final Date createdAt;                 // Date is mutable: must protect

    public Order(String orderId, BigDecimal amount, List<String> items, Date createdAt) {
        this.orderId = orderId;
        this.amount = amount;
        this.items = List.copyOf(items);                    // copy IN (and unmodifiable)
        this.createdAt = new Date(createdAt.getTime());     // copy IN
    }

    public String getOrderId()     { return orderId; }
    public BigDecimal getAmount()  { return amount; }
    public List<String> getItems() { return items; }        // already unmodifiable
    public Date getCreatedAt()     { return new Date(createdAt.getTime()); }   // copy OUT

    // "Change" = return a NEW object
    public Order withAmount(BigDecimal newAmount) {
        return new Order(orderId, newAmount, items, createdAt);
    }
}
```

### Why the copies matter

```java
List<String> list = new ArrayList<>(List.of("Pen"));
Order order = new Order("O1", BigDecimal.TEN, list, new Date());

list.add("Hacked");                   // without the copy IN, the order would change
order.getCreatedAt().setTime(0);      // without the copy OUT, the order would change
```

### Better choices

- Use **immutable types** for fields: `LocalDateTime` instead of `Date`, `List.copyOf` instead of `ArrayList`.
- Use a **record** (Java 16+) and add copies in the compact constructor:

```java
public record Order(String orderId, BigDecimal amount, List<String> items) {
    public Order {
        items = List.copyOf(items);   // defensive copy
    }
}
```

### Benefits of immutability

Thread-safe without locks, safe as `HashMap` keys, easy to cache and share, and easy to reason about (the object can never be in a half-changed state).

## Q44. What is the difference between Serializable and Externalizable? Demonstrate object serialization and deserialization.

### The idea in one line

- **`Serializable`:** a marker interface. Java **automatically** saves all non-`transient` fields. Easy, but you have less control.
- **`Externalizable`:** extends `Serializable` and **you write the code** for exactly what to save and how (`writeExternal` and `readExternal`). More control and can be faster, but more work.

| | Serializable | Externalizable |
|---|---|---|
| Methods to write | None (marker) | `writeExternal()` and `readExternal()` |
| Who controls the format | JVM (automatic) | You (manual) |
| `transient` | Respected | Not relevant: you choose what to write |
| No-arg constructor needed | No | **Yes, it must be public** |
| How the object is rebuilt | Without calling the class's constructor | Public no-arg constructor, then `readExternal()` |
| Performance | Slower (uses reflection, writes metadata) | Can be faster and smaller |

### Serializable example

```java
public class User implements Serializable {
    private static final long serialVersionUID = 1L;
    private String username;
    private transient String password;        // not saved
    public User(String u, String p) { username = u; password = p; }
}

// Save
try (var out = new ObjectOutputStream(new FileOutputStream("user.ser"))) {
    out.writeObject(new User("ravi", "secret"));
}
// Load
try (var in = new ObjectInputStream(new FileInputStream("user.ser"))) {
    User u = (User) in.readObject();          // username = "ravi", password = null
}
```

### Externalizable example

```java
public class Product implements Externalizable {
    private String code;
    private double price;
    private String cachedLabel;                    // we choose NOT to save this

    public Product() { }                           // REQUIRED public no-arg constructor
    public Product(String code, double price) { this.code = code; this.price = price; }

    @Override
    public void writeExternal(ObjectOutput out) throws IOException {
        out.writeUTF(code);
        out.writeDouble(price);
    }

    @Override
    public void readExternal(ObjectInput in) throws IOException {
        code = in.readUTF();                       // must read in the SAME order
        price = in.readDouble();
    }
}
```

**Customising Serializable without Externalizable:** you can also add `private void writeObject(ObjectOutputStream)` and `private void readObject(ObjectInputStream)` methods to a `Serializable` class to adjust just part of the process (for example, encrypt a field).

**In modern systems** both are used less. JSON (Jackson), Avro or Protobuf are preferred for data that leaves the JVM (see Q19 for the security reasons).

## Q45. How does try-with-resources work? Show a practical example.

### The idea in one line

**Try-with-resources** (Java 7) **automatically closes** resources (files, DB connections, streams) at the end of the `try` block, even if an exception happens. No more `finally` blocks full of `close()` calls.

Any class that implements **`AutoCloseable`** (or `Closeable`) can be used.

### Before (old style)

```java
BufferedReader br = null;
try {
    br = new BufferedReader(new FileReader("data.txt"));
    return br.readLine();
} finally {
    if (br != null) {
        try { br.close(); } catch (IOException e) { /* ignored, and easy to get wrong */ }
    }
}
```

### After (try-with-resources)

```java
try (BufferedReader br = new BufferedReader(new FileReader("data.txt"))) {
    return br.readLine();
}   // br.close() is called automatically here
```

### Practical example: JDBC with multiple resources

```java
String sql = "SELECT name FROM customer WHERE id = ?";
try (Connection con = dataSource.getConnection();
     PreparedStatement ps = con.prepareStatement(sql)) {
    ps.setLong(1, customerId);
    try (ResultSet rs = ps.executeQuery()) {
        return rs.next() ? rs.getString("name") : null;
    }
}   // closed in REVERSE order: rs, then ps, then con (returned to the pool)
```

### How it works

- Resources are closed **automatically** in **reverse order** of creation.
- `close()` runs **before** any `catch` or `finally` block attached to this `try`.
- If both the body and `close()` throw, the body's exception is thrown and the close exception is attached as a **suppressed** exception (see Q58).
- Since **Java 9**, you can use an existing effectively-final variable: `try (existingReader) { ... }`.

### Your own resource

```java
public class DistributedLock implements AutoCloseable {
    public DistributedLock(String key) { /* acquire */ }
    @Override public void close() { /* release */ }
}

try (var lock = new DistributedLock("order-42")) {
    processOrder();
}   // lock always released
```

## Q46. When would you create a custom exception? Write an example showing how it is declared, thrown, and handled.

### When a custom exception is worth it

- To represent a **business rule failure** clearly: `InsufficientBalanceException` says much more than `RuntimeException("error")`.
- When callers need to **handle that case differently** (for example, map it to a specific HTTP status).
- To **carry extra data** (account ID, error code) for logs and API responses.
- To **wrap low-level exceptions** (SQL, HTTP client) into a meaningful domain exception, keeping the original cause.

**Don't create one** if a standard exception already fits: `IllegalArgumentException`, `IllegalStateException`, `UnsupportedOperationException`.

### Checked or unchecked?

Most modern projects use **unchecked** (extend `RuntimeException`) for business exceptions, and handle them centrally (for example, with Spring's `@RestControllerAdvice`).

### 1. Declare

```java
public class InsufficientBalanceException extends RuntimeException {
    private final String accountId;
    private final BigDecimal requested;
    private final BigDecimal available;

    public InsufficientBalanceException(String accountId, BigDecimal requested,
                                        BigDecimal available) {
        super("Insufficient balance in account " + accountId
              + ": requested " + requested + ", available " + available);
        this.accountId = accountId;
        this.requested = requested;
        this.available = available;
    }

    public String getAccountId() { return accountId; }
    public BigDecimal getRequested() { return requested; }
    public BigDecimal getAvailable() { return available; }
}
```

### 2. Throw

```java
public void withdraw(String accountId, BigDecimal amount) {
    Account acc = repository.findById(accountId).orElseThrow();
    if (acc.getBalance().compareTo(amount) < 0) {
        throw new InsufficientBalanceException(accountId, amount, acc.getBalance());
    }
    acc.debit(amount);
}
```

### 3. Handle

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(InsufficientBalanceException.class)
    public ResponseEntity<ErrorResponse> handle(InsufficientBalanceException ex) {
        return ResponseEntity.status(HttpStatus.UNPROCESSABLE_ENTITY)
            .body(new ErrorResponse("INSUFFICIENT_BALANCE", ex.getMessage()));
    }
}
```

### Good practices

- Name it ending with **`Exception`**, and make the message useful (include the IDs and values).
- Always provide a constructor that accepts a **`cause`** (`super(message, cause)`) for wrapping.
- Don't put sensitive data (full card numbers, passwords) in messages: they end up in logs.
- In large systems, create a small **hierarchy** (for example, `BusinessException` as the base, with an error code) instead of hundreds of unrelated exception classes.

## Q47. What are the roles of BufferedInputStream and BufferedOutputStream?

### The idea in one line

They add an **in-memory buffer** (8 KB by default) around another stream, so data is read or written in **big chunks** instead of **one byte at a time**. This greatly reduces slow system calls (disk/network access).

Think of carrying water: instead of walking to the well for **every cup** (one byte at a time), you fill a **bucket** once and pour cups from it (buffered).

### BufferedInputStream

Reads a large block from the file into its buffer. Your `read()` calls are then served from memory until the buffer is empty.

### BufferedOutputStream

Collects your `write()` calls in memory and writes them to the file **in one go** when the buffer is full, when you call `flush()`, or on `close()`.

```java
try (InputStream in  = new BufferedInputStream(new FileInputStream("big-input.bin"));
     OutputStream out = new BufferedOutputStream(new FileOutputStream("copy.bin"))) {
    int b;
    while ((b = in.read()) != -1) {      // each read() comes from memory, not the disk
        out.write(b);                    // collected in memory, written in chunks
    }
}   // close() flushes the remaining bytes
```

### Things to remember

- **Always `flush()` or `close()`** a `BufferedOutputStream`, otherwise the last bytes still sitting in the buffer **are lost**.
- For text, use `BufferedReader` / `BufferedWriter` (they also give `readLine()` and `newLine()`).
- If you already read in large blocks yourself (`read(byte[8192])`), the extra buffer helps less.
- Modern helpers like `Files.copy()`, `InputStream.transferTo()` (Java 9) and `Files.newBufferedReader()` already handle buffering for you.

## Q48. What are filter streams in Java I/O, and when would you use them?

### The idea in one line

**Filter streams** wrap another stream and **add a feature** on top of it while data passes through: buffering, reading primitive types, compression, checksums, and so on. The base classes are `FilterInputStream` and `FilterOutputStream`.

This is the **Decorator design pattern**: each wrapper adds one feature, and you stack them like layers.

### Common filter streams

| Filter stream | What it adds |
|---|---|
| `BufferedInputStream` / `BufferedOutputStream` | Buffering for speed |
| `DataInputStream` / `DataOutputStream` | Read and write primitives (`int`, `double`, `UTF` strings) |
| `PushbackInputStream` | "Un-read" bytes (peek ahead, useful in parsers) |
| `PrintStream` | Easy text printing (`System.out` is one) |
| `CheckedInputStream` / `CheckedOutputStream` | Calculate a checksum (CRC32) while reading or writing |
| `DigestInputStream` | Calculate a hash (SHA-256) while reading |
| `GZIPOutputStream` / `GZIPInputStream`, `CipherOutputStream` | Compression, encryption (same wrapping idea) |

### Example: stacking layers

```java
// Write: data -> DataOutputStream -> Buffered -> GZIP -> File
try (DataOutputStream out = new DataOutputStream(
         new BufferedOutputStream(
             new GZIPOutputStream(new FileOutputStream("report.dat.gz"))))) {
    out.writeInt(42);
    out.writeDouble(99.5);
    out.writeUTF("Q4 Report");
}

// Read back in the same order
try (DataInputStream in = new DataInputStream(
         new BufferedInputStream(
             new GZIPInputStream(new FileInputStream("report.dat.gz"))))) {
    int id = in.readInt();
    double value = in.readDouble();
    String title = in.readUTF();
}
```

### When to use them

- To **add a feature** (speed, compression, checksum, encryption) **without changing** your reading or writing code.
- To verify the **integrity** of a file download: wrap it in a `DigestInputStream` and compare the SHA-256 at the end.
- To write simple binary formats with `DataOutputStream`.

## Q49. Write a program that calculates the areas of different shapes using OOP and polymorphism.

### Design

- An abstraction `Shape` with an `area()` method.
- Each shape provides **its own** formula (overriding).
- The calling code works with `Shape` only, so **adding a new shape needs no change** to existing code (Open/Closed Principle).

### Classic version (abstract class)

```java
public abstract class Shape {
    private final String name;
    protected Shape(String name) { this.name = name; }
    public String getName() { return name; }
    public abstract double area();
}

public class Circle extends Shape {
    private final double radius;
    public Circle(double radius) {
        super("Circle");
        if (radius <= 0) throw new IllegalArgumentException("Radius must be positive");
        this.radius = radius;
    }
    @Override public double area() { return Math.PI * radius * radius; }
}

public class Rectangle extends Shape {
    private final double length, width;
    public Rectangle(double length, double width) {
        super("Rectangle");
        this.length = length;
        this.width = width;
    }
    @Override public double area() { return length * width; }
}

public class Triangle extends Shape {
    private final double base, height;
    public Triangle(double base, double height) {
        super("Triangle");
        this.base = base;
        this.height = height;
    }
    @Override public double area() { return 0.5 * base * height; }
}

public class AreaCalculator {
    public static void main(String[] args) {
        List<Shape> shapes = List.of(
                new Circle(2), new Rectangle(4, 5), new Triangle(3, 6));

        for (Shape s : shapes) {
            System.out.printf("%s area = %.2f%n", s.getName(), s.area());   // polymorphism
        }

        double total = shapes.stream().mapToDouble(Shape::area).sum();
        System.out.printf("Total area = %.2f%n", total);
    }
}
// Circle area = 12.57
// Rectangle area = 20.00
// Triangle area = 9.00
// Total area = 41.57
```

### Modern version (Java 17+: sealed interface and records)

```java
public sealed interface Shape permits Circle, Rectangle, Triangle {
    double area();
}
public record Circle(double radius) implements Shape {
    public double area() { return Math.PI * radius * radius; }
}
public record Rectangle(double length, double width) implements Shape {
    public double area() { return length * width; }
}
public record Triangle(double base, double height) implements Shape {
    public double area() { return 0.5 * base * height; }
}
```

**Key point to say in the interview:** there is **no `if/else` or `switch` on the shape type**. Each object knows how to calculate its own area. To add a `Square`, you create one new class and nothing else changes.

## Q50. Model a savings account or payment flow using encapsulation, abstraction, and polymorphism. Explain your class responsibilities.

### Design overview

```
            <<abstract>> Account                      <<interface>> PaymentMethod
   - accountNo, balance (private)                     + pay(amount): PaymentResult
   + deposit(), withdraw() (final, with checks)              ^          ^          ^
   # canWithdraw(amount) (each child decides)             UpiPayment CardPayment NetBanking
        ^                         ^
  SavingsAccount            CurrentAccount
  (min balance, interest)   (overdraft limit)

PaymentService: uses PaymentMethod + Account; knows nothing about the concrete classes
```

### Encapsulation: the Account protects its own balance

```java
public abstract class Account {
    private final String accountNo;
    private BigDecimal balance;                        // private: changed only via methods

    protected Account(String accountNo, BigDecimal opening) {
        this.accountNo = accountNo;
        this.balance = opening;
    }

    public final void deposit(BigDecimal amount) {
        requirePositive(amount);
        balance = balance.add(amount);
    }

    public final void withdraw(BigDecimal amount) {    // final: the flow is fixed
        requirePositive(amount);
        if (!canWithdraw(amount)) {
            throw new InsufficientBalanceException(accountNo, amount, balance);
        }
        balance = balance.subtract(amount);
    }

    protected abstract boolean canWithdraw(BigDecimal amount);   // rule differs per type

    public BigDecimal getBalance() { return balance; }
    public String getAccountNo()   { return accountNo; }

    private void requirePositive(BigDecimal amt) {
        if (amt == null || amt.signum() <= 0) {
            throw new IllegalArgumentException("Invalid amount");
        }
    }
}
```

### Polymorphism: each account type has its own withdrawal rule

```java
public class SavingsAccount extends Account {
    private static final BigDecimal MIN_BALANCE = new BigDecimal("1000");
    private final BigDecimal annualRate;

    public SavingsAccount(String no, BigDecimal opening, BigDecimal annualRate) {
        super(no, opening);
        this.annualRate = annualRate;
    }

    @Override
    protected boolean canWithdraw(BigDecimal amount) {
        return getBalance().subtract(amount).compareTo(MIN_BALANCE) >= 0;
    }

    public void creditMonthlyInterest() {
        BigDecimal interest = getBalance().multiply(annualRate)
                .divide(BigDecimal.valueOf(12), 2, RoundingMode.HALF_EVEN);
        deposit(interest);
    }
}

public class CurrentAccount extends Account {
    private final BigDecimal overdraftLimit;
    public CurrentAccount(String no, BigDecimal opening, BigDecimal overdraftLimit) {
        super(no, opening);
        this.overdraftLimit = overdraftLimit;
    }
    @Override
    protected boolean canWithdraw(BigDecimal amount) {
        return getBalance().add(overdraftLimit).compareTo(amount) >= 0;
    }
}
```

### Abstraction: payment methods behind one interface

```java
public interface PaymentMethod {
    PaymentResult pay(String orderId, BigDecimal amount);
}

public class UpiPayment implements PaymentMethod {
    private final String vpa;
    public UpiPayment(String vpa) { this.vpa = vpa; }
    public PaymentResult pay(String orderId, BigDecimal amount) {
        // call the UPI provider using vpa ...
        return PaymentResult.success(orderId);
    }
}

public class CardPayment implements PaymentMethod {
    private final String cardToken;                  // a token, never the raw card number
    public CardPayment(String cardToken) { this.cardToken = cardToken; }
    public PaymentResult pay(String orderId, BigDecimal amount) {
        // call the card network using cardToken ...
        return PaymentResult.success(orderId);
    }
}

public class PaymentService {
    public PaymentResult checkout(String orderId, BigDecimal amount, PaymentMethod method) {
        return method.pay(orderId, amount);          // works for ANY payment method
    }
}
```

### Class responsibilities

| Class | Responsibility |
|---|---|
| `Account` | Owns the balance; enforces common rules (positive amounts, fixed withdraw flow) |
| `SavingsAccount` | Minimum-balance rule and interest calculation |
| `CurrentAccount` | Overdraft rule |
| `PaymentMethod` | Contract: "pay this amount for this order" |
| `UpiPayment`, `CardPayment` | Talk to their own provider; hide those details |
| `PaymentService` | Coordinates checkout; depends only on the abstraction |

### Design points worth mentioning

- **`BigDecimal`** for money, never `double` (`0.1 + 0.2` is not exactly `0.3` in `double`).
- **`final` template methods** (`withdraw`) keep the critical flow fixed; subclasses only change the rule (`canWithdraw`).
- **New payment type (wallet, EMI)?** Add one class. `PaymentService` doesn't change (Open/Closed).
- In a real system you would add **idempotency keys** on payments, **locking** (or optimistic versioning) on the balance for concurrent withdrawals, and an **audit trail / ledger** instead of only updating a balance.

# Part 3: Advanced — Edge Cases and Practical Judgment

## Q51. What happens when a class implements two interfaces containing conflicting default methods? How would you resolve the conflict?

### What happens

If two interfaces give a `default` method with the **same signature**, and the class doesn't override it, the code **does not compile**. Java refuses to guess.

```java
interface Camera { default String start() { return "Camera starting"; } }
interface Phone  { default String start() { return "Phone starting"; } }

class SmartPhone implements Camera, Phone { }
// compile error: class SmartPhone inherits unrelated defaults for start()
```

### How to resolve it

**Override the method** in the class. Inside it you can call either parent version with **`InterfaceName.super.method()`**, call both, or write completely new logic.

```java
class SmartPhone implements Camera, Phone {
    @Override
    public String start() {
        return Phone.super.start() + " + " + Camera.super.start();   // choose or combine
    }
}
```

### Java's resolution rules (in order)

1. **Class wins:** a method in the class or any superclass always beats an interface default.
2. **More specific interface wins:** if `B extends A` and both define the default, `B`'s version is used.
3. **Still a tie?** The class **must override** it explicitly.

```java
interface A { default String hi() { return "A"; } }
interface B extends A { default String hi() { return "B"; } }
class C implements A, B { }

new C().hi();     // "B": B is more specific, no error
```

**Note:** if one of the conflicting methods is **abstract** in either interface, the class must still provide an implementation.

## Q52. How can an object have multiple interface types? Can you achieve polymorphic behavior without extending a shared concrete superclass?

### One object, many types

A class can implement many interfaces, so **its object "is" all of those types at once**. Each piece of code sees the object only through the type it cares about.

```java
public interface Payable   { void pay(BigDecimal amt); }
public interface Refundable { void refund(String txnId); }
public interface Auditable  { String auditInfo(); }

public class CardPayment implements Payable, Refundable, Auditable {
    public void pay(BigDecimal amt)  { ... }
    public void refund(String txnId) { ... }
    public String auditInfo()        { return "CARD"; }
}

CardPayment card = new CardPayment();
Payable p    = card;      // the checkout code sees only pay()
Refundable r = card;      // the refund code sees only refund()
Auditable a  = card;      // the audit code sees only auditInfo()
```

This follows the **Interface Segregation Principle**: each client depends only on the small interface it needs.

### Polymorphism without a shared superclass: Yes

Polymorphism only needs a **common type**, and an **interface** is enough. The classes don't need to be related at all.

```java
public interface Notifier { void send(String msg); }

public class EmailNotifier implements Notifier { public void send(String m) { ... } }
public class SmsNotifier   implements Notifier { public void send(String m) { ... } }
public class SlackNotifier implements Notifier { public void send(String m) { ... } }

List<Notifier> notifiers =
        List.of(new EmailNotifier(), new SmsNotifier(), new SlackNotifier());
notifiers.forEach(n -> n.send("Order shipped"));   // each one behaves differently
```

`EmailNotifier` and `SlackNotifier` share **no parent class** (other than `Object`), yet the calling code treats them the same way.

### Even without writing a class: lambdas

```java
Notifier console = msg -> System.out.println(msg);   // a functional interface
```

**Lead-level view:** interface-based polymorphism is preferred in real systems. It avoids fragile class hierarchies, allows one class to play many roles, and makes it easy to inject mocks in tests. This is exactly how Spring dependency injection is designed.

## Q53. Why is calling an overridable method from a constructor dangerous?

### The problem

During `new Child()`, the **parent constructor runs first**. If it calls a method that the child overrides, Java calls the **child's version**, but the **child's fields are not set yet**. The child method sees default values (`null`, `0`, `false`).

```java
class Parent {
    Parent() {
        init();                                 // calls the overridable method
    }
    protected void init() { }
}

class Child extends Parent {
    private final List<String> items = new ArrayList<>();    // not set yet when init() runs
    private String name = "Report";

    @Override
    protected void init() {
        System.out.println(name);               // prints null
        items.add("first");                     // NullPointerException!
    }
}

new Child();
```

### Order of events

1. `new Child()` -> memory created, all fields at default values (`items = null`, `name = null`).
2. `Parent()` runs -> calls `init()` -> **Child's** `init()` runs -> fields still `null` -> **crash**.
3. Only now would Child's field initializers run (`items = new ArrayList<>()`).

Even `final` fields can be seen as `null` here, so the usual guarantee of `final` doesn't help.

### How to avoid it

- In constructors, call only **`private`**, **`final`** or **`static`** methods (they can't be overridden).
- Keep constructors simple: just assign fields.
- If you need set-up logic after construction, use a **factory method** or a lifecycle hook (for example, Spring's `@PostConstruct`, which runs after the object is fully built and injected).

```java
public static Child create() {
    Child c = new Child();
    c.init();                  // safe: the object is fully constructed
    return c;
}
```

The same danger applies to **leaking `this`** from a constructor (registering `this` as a listener, or starting a thread with it): another thread may see a half-built object.

## Q54. What happens when a constructor throws an exception? Does the caller receive a successfully constructed object?

**No.** If a constructor throws an exception, the `new` expression **fails**. The caller gets the **exception**, not an object, and the variable is **never assigned**.

```java
public class BankAccount {
    private final BigDecimal balance;
    public BankAccount(BigDecimal opening) {
        if (opening.signum() < 0) {
            throw new IllegalArgumentException("Negative opening balance");
        }
        this.balance = opening;
    }
}

BankAccount acc = null;
try {
    acc = new BankAccount(new BigDecimal("-100"));
} catch (IllegalArgumentException e) {
    System.out.println(e.getMessage());
}
System.out.println(acc);      // null: the assignment never happened
```

The partly built object becomes unreachable, and the garbage collector removes it.

### This is actually a good design tool

Throwing from a constructor is the **right way** to make sure an invalid object can **never exist** ("fail fast"). If it was created, it is valid.

### Things to watch out for

**1. Resources opened before the exception leak.** If the constructor opened a file or connection and then fails, `close()` is never called, because the caller never got the object.

```java
public ReportWriter(Path path) throws IOException {
    this.out = Files.newBufferedWriter(path);
    try {
        writeHeader();                         // may throw
    } catch (IOException e) {
        out.close();                           // clean up what we already opened
        throw e;
    }
}
```

**2. Leaking `this` before the exception:** if the constructor already registered `this` somewhere (a listener list, a static map), that half-built object stays reachable and can be used.

**3. Finalizer attack (security):** with old `finalize()`, an attacker's subclass could catch a half-built object. Making the class `final`, or doing the check before calling `super()` (through a static helper), prevents this. Since `finalize()` is deprecated, this mainly matters for older code.

**4. Static initializer failure:** if a **static** block throws, you get `ExceptionInInitializerError` the first time, and afterwards **`NoClassDefFoundError`** every time the class is used. The class stays unusable for the life of the JVM.

## Q55. Does a finally block always execute? Describe circumstances where it might not.

**Almost always**, which is why it is used for cleanup. It runs after a normal finish, after an exception (caught or not), and even after `return`, `break` or `continue` inside `try`.

```java
try {
    return "from try";
} finally {
    System.out.println("finally still runs before the method returns");
}
```

### When finally does NOT run

| Situation | Why |
|---|---|
| `System.exit()` (or `Runtime.halt()`) called in try/catch | The JVM shuts down immediately |
| JVM crash (native error, fatal `OutOfMemoryError` while running finally) | Nothing is left to run it |
| Process killed (`kill -9`, power cut, container OOMKilled) | The operating system stops the process |
| Infinite loop or deadlock inside try/catch | Control never reaches finally |
| A **daemon** thread when the JVM exits | Daemon threads are dropped without cleanup |
| An exception thrown **before** entering the try block | The try block was never entered |

```java
try {
    System.out.println("In try");
    System.exit(0);
} finally {
    System.out.println("Never printed");
}
```

### Practical lesson

- Don't rely on `finally` for **business-critical guarantees** (for example, "always mark the payment as failed"). A `kill -9` or a crash skips it.
- For such cases, design for **recovery**: store state in the DB, use idempotent retries, an outbox table, or reconciliation jobs.
- Also, code inside `finally` can itself throw and hide the original exception (see Q56).

## Q56. What happens when both the try block and the finally block throw exceptions?

**The exception from `finally` wins**, and the exception from `try` is **lost completely**. This is dangerous because the real cause of the failure disappears.

```java
public void process() throws Exception {
    try {
        throw new IllegalStateException("REAL problem: DB update failed");
    } finally {
        throw new IOException("Cleanup failed");          // this one escapes
    }
}

try {
    process();
} catch (Exception e) {
    System.out.println(e.getMessage());    // "Cleanup failed": the real problem is gone
}
```

### How to avoid losing the original exception

**1. Best: use try-with-resources.** It keeps the main exception and attaches the cleanup exception as **suppressed** (see Q58).

**2. Never throw from finally.** Catch the cleanup error inside `finally` and log it.

```java
} finally {
    try {
        resource.close();
    } catch (IOException closeEx) {
        log.warn("Close failed", closeEx);          // don't let it escape
    }
}
```

**3. Manual suppression, if you must handle it yourself:**

```java
Exception primary = null;
try {
    doWork();
} catch (Exception e) {
    primary = e;
    throw e;
} finally {
    try {
        cleanup();
    } catch (Exception cleanupEx) {
        if (primary != null) primary.addSuppressed(cleanupEx);
        else throw cleanupEx;
    }
}
```

The same "finally wins" rule applies to `return` in finally (Q57).

## Q57. What happens when both try and finally contain return statements?

**The `return` in `finally` wins.** It replaces the value returned by `try`, and it even **swallows any exception** thrown in `try`.

```java
static int getValue() {
    try {
        return 1;
    } finally {
        return 2;          // overrides the try's return
    }
}
getValue();     // 2
```

### It also hides exceptions

```java
static int risky() {
    try {
        throw new RuntimeException("Payment failed");
    } finally {
        return 0;          // the exception disappears silently!
    }
}
risky();        // returns 0, no exception at all
```

### A tricky related case: changing the variable in finally

```java
static int count() {
    int x = 10;
    try {
        return x;          // the value 10 is saved for return at this point
    } finally {
        x = 20;            // changes the variable, NOT the saved return value
    }
}
count();        // 10

static List<String> list() {
    List<String> l = new ArrayList<>();
    try {
        return l;          // the reference is saved
    } finally {
        l.add("added in finally");   // changes the SAME object
    }
}
list();         // ["added in finally"]
```

For primitives, the saved **value** is returned. For objects, the saved **reference** is returned, so changes to the object are visible.

### Rule

**Never put `return` (or `throw`) in a `finally` block.** It makes the code confusing and hides failures. Most IDEs and static analysis tools (SonarQube, javac `-Xlint:finally`) warn about it.

## Q58. In try-with-resources, what happens when both the operation and resource cleanup throw exceptions? How can you inspect both failures?

### What happens

Unlike plain `finally`, try-with-resources keeps the **important** one:

- The exception from the **try body** (the operation) is the **primary** exception that gets thrown.
- The exception from **`close()`** is **not lost**. It is attached to the primary one as a **suppressed exception**.
- If several resources fail to close, **all** of their exceptions are added as suppressed.

### Example

```java
class MyResource implements AutoCloseable {
    @Override
    public void close() throws Exception {
        throw new IllegalStateException("Close failed");
    }
}

try (MyResource r = new MyResource()) {
    throw new RuntimeException("Operation failed");
} catch (Exception e) {
    System.out.println("Primary: " + e.getMessage());          // Operation failed
    for (Throwable s : e.getSuppressed()) {
        System.out.println("Suppressed: " + s.getMessage());   // Close failed
    }
}
```

### How to inspect both

- **`e.getSuppressed()`** returns an array of the suppressed exceptions.
- **`e.printStackTrace()`** and logging frameworks (Logback, Log4j2) automatically print a **`Suppressed:`** section in the stack trace, as long as you log the exception object: `log.error("Failed", e)`.

### Other cases

| Body | close() | Result |
|---|---|---|
| Succeeds | Succeeds | Normal |
| Throws A | Succeeds | A is thrown |
| Succeeds | Throws B | **B is thrown** (it becomes the primary) |
| Throws A | Throws B | A is thrown, with B in `getSuppressed()` |

**Tip:** in logs, always pass the exception object, never just `e.getMessage()`. Otherwise the suppressed and cause information is lost.

## Q59. When is it appropriate to convert a checked exception into an unchecked exception?

### Good reasons to convert (wrap)

**1. The caller can't do anything useful about it.** If a config file that must exist is missing at startup, forcing every layer to declare `throws IOException` adds noise but no value.

**2. Inside lambdas and streams.** Standard functional interfaces (`Function`, `Consumer`) can't throw checked exceptions.

```java
List<String> contents = paths.stream()
    .map(p -> {
        try {
            return Files.readString(p);
        } catch (IOException e) {
            throw new UncheckedIOException("Failed to read " + p, e);   // keep the cause
        }
    })
    .toList();
```

**3. At a layer boundary, to hide technical details.** The service layer shouldn't leak `SQLException` (a JDBC detail) to the web layer. Spring does this for you: it converts `SQLException` into its unchecked **`DataAccessException`** hierarchy.

**4. The exception really means a bug.** For example, `UnsupportedEncodingException` for `"UTF-8"` can never happen in practice, so wrap it in an `AssertionError` or `IllegalStateException`.

**5. A central handler exists.** In a Spring Boot app, unchecked business exceptions travel up to `@RestControllerAdvice`, which turns them into proper HTTP responses in one place.

### When to keep it checked

- When the **direct caller can and should recover**: retry, choose a fallback, or ask the user for another file.
- In **library APIs** where you want to force callers to think about a failure case.

### How to convert properly

- **Always keep the original exception as the cause:** `new MyException("message", e)`. Losing the cause destroys the stack trace you need for debugging.
- Add **context** in the message (which file, which order ID).
- Use a **meaningful type** (`UncheckedIOException`, or a domain exception like `PaymentGatewayException`), not a bare `RuntimeException`.
- **Don't** catch, wrap and also log at every level: that produces the same stack trace many times in the logs. Log once, at the place where it is finally handled.

## Q60. What problems can arise from catching Exception or Throwable too broadly?

### 1. Hiding real bugs

```java
try {
    process(order);
} catch (Exception e) {
    // nothing here
}
```

A `NullPointerException` (a real bug) is now silently swallowed. The system looks healthy, but orders are not processed. These are the hardest production issues to find.

### 2. Catching things you can't handle

`catch (Throwable t)` also catches **`Error`**: `OutOfMemoryError`, `StackOverflowError`, `LinkageError`. After these the JVM is often in a broken state. Continuing as normal can corrupt data.

### 3. Breaking thread interruption

Catching `Exception` also catches **`InterruptedException`**. If you swallow it, a thread pool can't stop the thread, and graceful shutdown hangs.

```java
catch (InterruptedException e) {
    Thread.currentThread().interrupt();     // always restore the flag
    throw new IllegalStateException("Interrupted", e);
}
```

### 4. Wrong recovery for the wrong problem

One broad `catch` handles a timeout, a validation error and a bug **the same way**: for example, retrying a request that can never succeed, or returning "service unavailable" for bad input.

### 5. Breaking framework behaviour

- **Spring `@Transactional`** rolls back only if an exception **leaves** the method. Catching and ignoring it inside means the transaction **commits** partial data.
- Retry libraries, circuit breakers and global exception handlers never see the failure.

### 6. Losing information

`catch (Exception e) { log.error(e.getMessage()); }` loses the stack trace, the cause and the exception type.

### What to do instead

- Catch the **most specific** exceptions you can actually handle.
- If you can't handle it, **let it propagate**.
- Catch broadly **only at the top boundary**: a global exception handler, the main loop of a message consumer, or the run method of a scheduled job. There, log it with full context, record metrics, and keep the worker alive.

```java
@KafkaListener(topics = "orders")
public void onMessage(OrderEvent event) {
    try {
        orderService.process(event);
    } catch (ValidationException e) {
        deadLetter.send(event, e);                     // bad data: don't retry
    } catch (TransientException e) {
        throw e;                                       // let the retry mechanism handle it
    }
}
```

## Q61. How would you log, wrap, or propagate an exception while preserving its original cause?

### 1. Wrap: always pass the original as the cause

```java
try {
    gatewayClient.charge(request);
} catch (IOException e) {
    throw new PaymentGatewayException(
        "Charge failed for order " + request.orderId(), e);   // "e" keeps the cause
}
```

Your custom exception must have a constructor that accepts the cause:

```java
public class PaymentGatewayException extends RuntimeException {
    public PaymentGatewayException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

The stack trace will then show both, with a **`Caused by:`** section pointing to the real root problem.

### 2. Log: pass the exception object as the LAST argument

```java
log.error("Payment failed for order {}", orderId, e);       // full stack trace + causes
log.error("Payment failed: " + e.getMessage());             // BAD: stack trace lost
log.error("Payment failed for order {}", orderId, e.getMessage());   // BAD: same problem
```

SLF4J treats a final `Throwable` argument specially and prints the full stack trace, including `Caused by:` and `Suppressed:` sections.

### 3. Propagate: rethrow as it is when you can't add value

```java
public void process(Order o) throws IOException {
    writeToFile(o);              // just let it go up; don't catch it only to rethrow it
}
```

### Good practices

- **Log OR rethrow, not both** at every layer. Otherwise one failure shows up 5 times in the logs. Log **once**, where it is finally handled (for example, the global handler).
- **Add context when wrapping**: IDs, inputs, what was being attempted.
- **Never lose the cause**: `throw new XException(e.getMessage())` without passing `e` loses the stack trace.
- Use `e.getCause()` or a loop to find the **root cause** when needed (Apache Commons has `ExceptionUtils.getRootCause(e)`).
- Include a **correlation/trace ID** in log entries (through MDC), so you can follow one request across services.
- **Never log sensitive data** (passwords, card numbers, tokens) in exception messages.

## Q62. How would you optimize repeated string concatenation inside a loop?

### The problem

Strings are immutable. Each `+=` in a loop creates a **new String** and **copies all the previous characters** into it.

```java
String result = "";
for (int i = 0; i < 100_000; i++) {
    result += i + ",";       // copies the whole string each time -> O(n^2)
}
```

For 100,000 items, this copies billions of characters in total and creates a lot of garbage for the GC to clean up.

### The fix: StringBuilder

```java
StringBuilder sb = new StringBuilder(600_000);     // optional: set the expected size
for (int i = 0; i < 100_000; i++) {
    sb.append(i).append(',');
}
String result = sb.toString();                     // O(n) overall
```

**Why it's faster:** `StringBuilder` keeps one growing character buffer. Appending usually just writes at the end. When it's full, it grows by about double, so total copying stays small.

**Presizing** the builder with the expected capacity avoids even those resize copies.

### Cleaner alternatives for joining

```java
String csv = String.join(",", names);

String csv = names.stream().collect(Collectors.joining(", ", "[", "]"));

StringJoiner joiner = new StringJoiner(",");
names.forEach(joiner::add);
```

### What about + outside loops?

`String s = "Hello " + name + ", you have " + count + " messages";` is **fine**. The compiler optimizes a single expression (since Java 9 it uses `invokedynamic` / `StringConcatFactory`, which is very efficient). The problem is only **repeated** concatenation across **loop iterations**.

### Also avoid

- `StringBuffer` (unnecessary locking) unless several threads really share it.
- Building huge strings in memory when you could **stream directly** to a file or HTTP response with a `Writer`.

## Q63. When can autoboxing and unboxing create performance problems?

**Autoboxing** = automatic conversion from a primitive to its wrapper (`int` -> `Integer`). **Unboxing** = the reverse. It's convenient, but it creates hidden objects and hidden work.

### 1. Wrapper types in hot loops

```java
Long sum = 0L;                            // wrapper type
for (long i = 0; i < 10_000_000; i++) {
    sum += i;                             // unbox, add, box a NEW Long every time
}
// Millions of temporary objects -> much slower, heavy GC pressure

long sum = 0L;                            // primitive: fast, no objects
```

### 2. Collections of primitives

`List<Integer>` stores a **separate object** for every number. Each `Integer` takes about 16 bytes plus a 4-8 byte reference, compared to 4 bytes for an `int`. A list of 10 million numbers can use around **5 times more memory** than an `int[]`.

**Better:** use `int[]`, or a primitive collections library (Eclipse Collections, fastutil) for big data.

### 3. Streams of wrappers

```java
list.stream().map(x -> x * 2).reduce(0, Integer::sum);      // boxing at every step
list.stream().mapToInt(Integer::intValue).map(x -> x * 2).sum();   // primitive stream
```

Use `IntStream`, `LongStream` and `DoubleStream` for numeric work.

### 4. Maps used as counters

```java
Map<String, Integer> counts = new HashMap<>();
counts.put(word, counts.get(word) + 1);    // unbox, add, box: per word
counts.merge(word, 1, Integer::sum);       // cleaner, but still boxes
```

For very hot counters, use a `Map<String, int[]>` or an `AtomicInteger`/`LongAdder` value, or a primitive map.

### 5. Correctness traps (not just speed)

```java
Integer a = 1000, b = 1000;
a == b;                     // false: compares references (cache only covers -128 to 127)

Integer count = map.get("missing");   // null
int c = count;              // NullPointerException during unboxing!
```

### How to find it

Look for wrapper types in hot paths during code review, and use a **profiler** (JFR, async-profiler) with allocation profiling: lots of `Integer`/`Long` allocations is the tell-tale sign.

## Q64. What does System.out.println(Double.MIN_VALUE > 0.0d); print, and why?

**It prints `true`.**

### Why

The name is misleading. **`Double.MIN_VALUE` is not the most negative double.** It is the **smallest positive** value a `double` can hold, the number closest to zero:

```
Double.MIN_VALUE  = 4.9E-324     (a tiny POSITIVE number)
```

So the comparison is "is 4.9 x 10^-324 greater than 0?", which is **true**.

### The most negative double

```java
-Double.MAX_VALUE        // -1.7976931348623157E308  (the most negative finite double)
Double.NEGATIVE_INFINITY // even smaller
```

### Compare with integer types (a common confusion)

| Constant | Value | Meaning |
|---|---|---|
| `Integer.MIN_VALUE` | -2,147,483,648 | Most **negative** int |
| `Long.MIN_VALUE` | -9,223,372,036,854,775,808 | Most **negative** long |
| `Double.MIN_VALUE` | 4.9E-324 | Smallest **positive** double |
| `Float.MIN_VALUE` | 1.4E-45 | Smallest **positive** float |

### Real bug this causes

```java
double max = Double.MIN_VALUE;              // BUG: meant "start from the lowest value"
for (double v : List.of(-5.0, -2.0, -9.0)) max = Math.max(max, v);
System.out.println(max);                    // 4.9E-324, not -2.0!
```

**Fix:** start with `Double.NEGATIVE_INFINITY` or `-Double.MAX_VALUE`, or simply the first element.

**Related point:** for **money**, don't use `double` at all. Use `BigDecimal`, because binary floating point can't represent values like 0.1 exactly.

## Q65. How would you use reflection to invoke a private method? What limitations and trade-offs would you consider?

### How

```java
public class PricingService {
    private BigDecimal applyDiscount(BigDecimal price, int percent) {
        return price.multiply(BigDecimal.valueOf(100 - percent))
                    .divide(BigDecimal.valueOf(100));
    }
}

PricingService service = new PricingService();

Method m = PricingService.class.getDeclaredMethod(
        "applyDiscount", BigDecimal.class, int.class);   // finds private methods too
m.setAccessible(true);                                      // switch off the access check
BigDecimal result = (BigDecimal) m.invoke(service, new BigDecimal("200"), 10);
// result = 180
```

**Key steps:**

1. `getDeclaredMethod(name, parameterTypes...)`: `getMethod()` only finds **public** methods.
2. `setAccessible(true)`: tells the JVM to skip the `private` check.
3. `invoke(object, args...)`: use `null` as the object for **static** methods.

**Exception handling:** if the private method itself throws, you get an **`InvocationTargetException`**. The real exception is in `e.getCause()`.

### Limitations

- **Java modules (Java 9+):** `setAccessible(true)` fails with `InaccessibleObjectException` for classes in modules that are not **opened** to your code. JDK internals are strongly encapsulated since **Java 16/17**. You would need `--add-opens` JVM flags.
- **Security Manager** (now deprecated) could block it in older setups.
- **No compile-time checking:** renaming the method or changing its parameters breaks this code **only at runtime** (`NoSuchMethodException`).
- **Performance:** slower than a direct call, especially the lookup. Cache the `Method` object if you call it repeatedly, or use `MethodHandle` (`java.lang.invoke`) for better speed.
- **Generics and overloads:** you must give the exact parameter types (`int.class` is not `Integer.class`).

### Trade-offs: should you do it at all?

**It breaks encapsulation.** A private method is private for a reason: the class author can change or remove it at any time without notice.

**Testing private methods this way is a design smell.** Better options:

- Test it **through the public method** that uses it.
- If the logic is complex enough to need its own tests, **move it to a separate class** (for example, a `DiscountCalculator`) with a public method. That's usually a better design anyway.
- At most, make it **package-private** so a test in the same package can call it.

**Legitimate uses** are mainly in **frameworks and tools**: dependency injection, ORM, serialization libraries, test frameworks, and debugging or working around a third-party library bug as a temporary fix (documented, with a plan to remove it).
