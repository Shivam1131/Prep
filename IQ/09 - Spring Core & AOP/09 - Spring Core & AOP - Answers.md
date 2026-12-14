# Java Interview Answers

**Category 9: Spring Core & AOP (50 Questions)**

# Questions

This set has **50 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic — containers, beans, and dependency injection

**Q1.** What problems does the Spring Framework solve?

**Q2.** What are Inversion of Control and Dependency Injection? How are they related?

**Q3.** What is a Spring bean? How does it differ from an object created outside the Spring container?

**Q4.** What is the difference between `BeanFactory` and `ApplicationContext`?

**Q5.** How do constructor, setter, and field injection differ? When would you choose each?

**Q6.** What does `@Autowired` do?

**Q7.** When can constructor injection work without `@Autowired`? When is explicitly identifying a constructor necessary?

**Q8.** How do `@Component`, `@Service`, `@Repository`, and `@Controller` differ?

**Q9.** When would you use `@Bean` instead of `@Component`?

**Q10.** What is the purpose of `@Configuration`, and how does it differ from an ordinary component class?

**Q11.** How does component scanning discover and register beans?

**Q12.** What bean scopes does Spring provide, and when would you use each?

**Q13.** What does `@Lazy` do?

**Q14.** What are the purposes of `@PostConstruct` and `@PreDestroy`?

**Q15.** What is Aspect-Oriented Programming? Explain aspects, advice, join points, and pointcuts with a practical example.

## Intermediate — lifecycle, scopes, and proxies

**Q16.** How does Spring resolve and inject dependencies internally?

**Q17.** Multiple beans implement the same interface. How does Spring choose one, and how do `@Primary` and `@Qualifier` affect that choice?

**Q18.** What happens when two bean definitions use the same name? Which configuration settings affect the outcome?

**Q19.** Explain the complete bean lifecycle, from registration and instantiation through initialization and destruction.

**Q20.** What is a `BeanPostProcessor`, and where does it participate in the bean lifecycle?

**Q21.** How does a `BeanFactoryPostProcessor` differ from a `BeanPostProcessor`?

**Q22.** What is a `FactoryBean`, and how does it differ from `BeanFactory`?

**Q23.** When you inject an interface, what object does Spring actually provide? When might that object be a proxy?

**Q24.** How can multiple instances of a singleton-scoped bean exist in one application?

**Q25.** Does singleton scope make a bean thread-safe? How would you design a bean that handles concurrent requests?

**Q26.** What happens when a prototype-scoped bean is injected into a singleton? How would you obtain a fresh instance when needed?

**Q27.** How would you inject request-scoped or session-scoped dependencies into a singleton? What role do scoped proxies play?

**Q28.** What is the self-invocation problem in proxy-based Spring AOP? How can it affect `@Transactional`, `@Async`, and `@Cacheable`?

**Q29.** How do JDK dynamic proxies and CGLIB proxies differ? What determines which mechanism is used?

**Q30.** How do private methods, final methods, and final classes affect proxy-based interception?

**Q31.** What happens when one `@Bean` method calls another? How can `@Configuration(proxyBeanMethods = false)` change the behavior?

**Q32.** What causes circular dependencies? How does the injection style affect detection and resolution?

**Q33.** Why can `@Lazy` allow startup to succeed but move a failure to the first use of a bean?

**Q34.** How does Spring’s application-event mechanism work? How do you publish and listen for an event?

**Q35.** What happens when an application-event listener throws an exception? How does synchronous versus asynchronous execution affect the outcome?

## Advanced — lifecycle interactions and troubleshooting

**Q36.** When would you use `@EventListener` versus `@TransactionalEventListener`?

**Q37.** An event is published inside a transaction that later rolls back. How would ordinary listeners and `AFTER_COMMIT` listeners behave differently?

**Q38.** What happens when a bean throws an exception during `@PostConstruct`?

**Q39.** What happens when a `BeanFactoryPostProcessor` fails during context initialization?

**Q40.** Changing bean initialization order appears to fix a production issue. How would you identify the underlying dependency or lifecycle problem?

**Q41.** How do `ApplicationContextInitializer`, `BeanFactoryPostProcessor`, and `BeanPostProcessor` participate at different stages of startup?

**Q42.** Why can declaring a `BeanFactoryPostProcessor` through a non-static `@Bean` method cause early initialization and interfere with dependency or property processing?

**Q43.** A custom `BeanPostProcessor` replaces a bean with a new object, and previously working AOP behavior disappears. How would you investigate?

**Q44.** A custom `FactoryBean` produces an object whose methods are not receiving expected advice. How would you investigate its creation and proxying?

**Q45.** How does `SmartInitializingSingleton` relate to application startup? Why might expensive work there delay readiness?

**Q46.** A developer creates `new MyService()` and finds that dependency injection and AOP annotations do not take effect. Explain the cause and possible corrections.

**Q47.** A request reaches code that depends on a bean that has not finished initializing. How would you investigate lazy initialization, lifecycle coordination, and readiness?

**Q48.** Implement method-level timing or logging using AOP. Explain how you select the intercepted methods and preserve return values and exception behavior.

**Q49.** When would you deliberately keep an object outside Spring’s dependency-injection container?

**Q50.** Within one application, inventory updates, payment handling, and invoice generation need to collaborate. How would you use dependency injection, events, and AOP while keeping business flow understandable and failures observable?

---

# Part 1: Basic — Containers, Beans, and Dependency Injection

Versions used in this file: **Spring Framework 6.x** with **Spring Boot 3.x** (Java 17+, `jakarta.*` packages). Differences in older versions are called out where they matter.

## Q1. What problems does the Spring Framework solve?

### The idea in one line

Spring **creates and connects your objects**, and gives you ready-made, consistent solutions for the plumbing every enterprise application needs (transactions, data access, web, security, messaging), so your code can focus on business logic.

### Problems it solves

| Problem without Spring | What Spring gives you |
|---|---|
| Classes create their own dependencies with `new`: tight coupling, hard to test | **IoC container + dependency injection**: objects receive their dependencies |
| Transaction code (`begin`, `commit`, `rollback`) repeated in every service | **Declarative transactions**: `@Transactional` |
| Boilerplate JDBC (open connection, statement, result set, close, handle `SQLException`) | `JdbcTemplate`, Spring Data repositories, a consistent `DataAccessException` hierarchy |
| Cross-cutting code (logging, security, caching, metrics) copied into every method | **AOP**: write it once, apply it by annotation or pointcut |
| Writing servlets and parsing requests by hand | **Spring MVC / WebFlux**: `@RestController`, data binding, validation, content negotiation |
| Each library configured differently | Consistent configuration, profiles, property sources, `Environment` |
| Integration with messaging, scheduling, caching, security | Uniform abstractions: `KafkaTemplate`, `@Scheduled`, `@Cacheable`, Spring Security |
| Hard-to-test code tied to servers | Plain objects (POJOs) testable without a container, plus a strong test framework |

### Simple before/after

**Before**

```java
public class OrderService {
    private final OrderRepository repo = new JdbcOrderRepository(
            new DataSource("jdbc:postgresql://prod-db/orders", "user", "pass"));

    public void place(Order o) {
        Connection c = null;
        try {
            c = repo.connection();
            c.setAutoCommit(false);
            repo.save(c, o);
            c.commit();
        } catch (SQLException e) {
            // rollback, wrap, log...
        } finally {
            // close...
        }
    }
}
```

**After**

```java
@Service
public class OrderService {
    private final OrderRepository repo;

    public OrderService(OrderRepository repo) { this.repo = repo; }   // injected

    @Transactional
    public void place(Order o) { repo.save(o); }                       // plumbing handled
}
```

### What a lead adds

- Spring's core value is **consistency**: one programming model for many technologies, which matters with large teams.
- **Spring Boot** sits on top of Spring and removes most configuration (auto-configuration, starters, embedded server). Spring is the engine; Boot is the ready-to-drive car.
- The cost: "magic" (proxies, auto-configuration) can hide behaviour. Leads must understand the mechanisms (this whole file) to debug production issues.

## Q2. What are Inversion of Control and Dependency Injection? How are they related?

### The idea in one line

- **Inversion of Control (IoC):** your code no longer controls the creation and wiring of its collaborators or the flow of the program; a **framework** does. "Don't call us, we'll call you."
- **Dependency Injection (DI):** a specific form of IoC where an object's **dependencies are given to it** (through the constructor, a setter, or a field) instead of the object creating or looking them up.

### Relationship

IoC is the **principle**; DI is the most common **technique** for applying it to object creation.

```text
IoC (general idea: the framework is in control)
 ├── Dependency Injection        <- Spring's main approach
 ├── Service Locator / lookup    (ctx.getBean(...), JNDI)
 ├── Template methods / callbacks (JdbcTemplate calls your RowMapper)
 └── Event-driven callbacks      (@EventListener, servlet lifecycle)
```

### Example

**Without IoC: the class controls everything**

```java
public class ReportService {
    private final EmailSender sender = new SmtpEmailSender("smtp.prod.local");
}
```

**With DI: the class just declares what it needs**

```java
public class ReportService {
    private final EmailSender sender;
    public ReportService(EmailSender sender) { this.sender = sender; }
}
```

Now:

- Tests pass a fake `EmailSender`.
- Production passes the SMTP one, configured externally.
- The container decides **which** implementation, **when** to create it, and **how long** it lives.

### DI vs Service Locator

```java
EmailSender sender = applicationContext.getBean(EmailSender.class);   // service locator
```

This also inverts creation, but the class now depends on the container and hides its dependencies. DI (constructor injection) is preferred because dependencies are **explicit** and the class has **no Spring dependency**.

## Q3. What is a Spring bean? How does it differ from an object created outside the Spring container?

### The idea in one line

A **bean** is an object **created, configured and managed by the Spring IoC container**, based on a **bean definition** (class, scope, dependencies, lifecycle callbacks).

### Comparison

| | Spring bean | Object created with `new` |
|---|---|---|
| Created by | The container | Your code |
| Dependencies | Injected automatically | You pass them (or the object makes them) |
| Lifecycle callbacks (`@PostConstruct`, `@PreDestroy`) | Called | Ignored |
| AOP (`@Transactional`, `@Async`, `@Cacheable`) | Applied through proxies | **Ignored**: annotations do nothing |
| Scope (singleton, prototype, request) | Managed | Whatever your code does |
| Can be injected into other beans | Yes | No (unless you register it) |
| Visible in the context (Actuator `/beans`) | Yes | No |

### Example: annotations only work on beans

```java
@Service
public class PaymentService {
    @Transactional
    public void pay(Order o) { /* ... */ }
}

// In some other class:
PaymentService s = new PaymentService();   // NOT a bean
s.pay(order);                              // no transaction, no injection: fields are null
```

The `@Transactional` annotation is just metadata. Something has to **read it and act on it**, and that something is the container (through a proxy). With `new`, nobody does (Q46).

### Ways to make an object a bean

- Annotate the class: `@Component`, `@Service`, `@Repository`, `@Controller` (found by component scanning).
- Return it from a `@Bean` method in a `@Configuration` class.
- Register it programmatically: `context.registerBean(...)` or a `BeanDefinitionRegistryPostProcessor`.
- (Legacy) XML `<bean>` definitions.

## Q4. What is the difference between `BeanFactory` and `ApplicationContext`?

### The idea in one line

`BeanFactory` is the **basic container** (create beans and inject dependencies). `ApplicationContext` **extends** it with everything an application needs: events, internationalisation, resource loading, environment and profiles, automatic post-processor registration, and eager creation of singletons.

### Comparison

| Feature | `BeanFactory` | `ApplicationContext` |
|---|---|---|
| Bean creation and DI | Yes | Yes |
| Singletons created | **Lazily** (on first `getBean`) | **Eagerly at startup** (errors found early) |
| `BeanPostProcessor` / `BeanFactoryPostProcessor` | Must be registered manually | **Detected and registered automatically** |
| Annotation processing (`@Autowired`, `@PostConstruct`) | Only if processors are added by hand | Built in |
| Application events (`publishEvent`, `@EventListener`) | No | Yes |
| `MessageSource` (i18n) | No | Yes |
| `Environment`, profiles, property sources | No | Yes |
| Resource loading (`classpath:`, `file:`) | Basic | Full `ResourceLoader` / pattern resolver |
| Typical use | Framework internals, very constrained environments | **Every real application** |

```text
BeanFactory
   └── ListableBeanFactory, HierarchicalBeanFactory
         └── ApplicationContext (+ EnvironmentCapable, MessageSource,
               ApplicationEventPublisher, ResourcePatternResolver)
               └── ConfigurableApplicationContext
                     └── AnnotationConfigApplicationContext,
                         (Boot) AnnotationConfigServletWebServerApplicationContext, ...
```

### Practical point

Inside an `ApplicationContext` there **is** a `BeanFactory` doing the actual work (`DefaultListableBeanFactory`). The context adds the startup sequence (`refresh()`) and the extra services. You will always use an `ApplicationContext`; know `BeanFactory` for interviews and for understanding post-processors.

## Q5. How do constructor, setter, and field injection differ? When would you choose each?

### Examples

```java
// Constructor injection
@Service
public class OrderService {
    private final OrderRepository repo;
    public OrderService(OrderRepository repo) { this.repo = repo; }
}

// Setter injection
@Service
public class ReportService {
    private Formatter formatter = new DefaultFormatter();   // sensible default
    @Autowired(required = false)
    public void setFormatter(Formatter f) { this.formatter = f; }
}

// Field injection
@Service
public class AuditService {
    @Autowired private AuditRepository repo;
}
```

### Comparison

| | Constructor | Setter | Field |
|---|---|---|---|
| Dependencies visible | **Yes**, in the signature | Partly | No, hidden |
| `final` fields / immutability | **Yes** | No | No |
| Object always complete | **Yes** | No (may be used before set) | No |
| Testing without Spring | `new Service(fake)` | Call setters | Needs reflection or Spring |
| Optional dependencies | Possible with `ObjectProvider` / `Optional` | **Natural fit** | Possible |
| Circular dependencies | Detected at startup (fails) | Can be resolved (hides design issues) | Can be resolved |
| Signals "too many dependencies" | **Yes**: long constructors are obvious | No | No |

### When to choose each

- **Constructor injection: the default** for all **required** dependencies. Recommended by the Spring team.
- **Setter injection:** truly **optional** dependencies with a sensible default, or dependencies that may be **reconfigured** later. Rare in modern code.
- **Field injection:** acceptable in **test classes** (`@Autowired MockMvc mockMvc`) and quick prototypes. Avoid in production code.

**Tip:** with Lombok, `@RequiredArgsConstructor` on a class with `private final` fields gives constructor injection without boilerplate.

## Q6. What does `@Autowired` do?

### The idea in one line

`@Autowired` tells Spring: "**find a matching bean and inject it here**", on a constructor, a setter or any method, or a field.

### How matching works

1. **By type:** find beans assignable to the required type.
2. If **exactly one** matches, inject it.
3. If **several** match: use `@Qualifier`, then `@Primary`, then fall back to matching the **parameter or field name** with a bean name.
4. If **none** match: fail at startup with `NoSuchBeanDefinitionException`, unless the injection is optional.

(Q17 covers the selection rules in detail.)

### Useful forms

```java
@Autowired
public OrderService(OrderRepository repo) { }                     // constructor

@Autowired(required = false)
public void setAuditor(Auditor auditor) { }                       // optional setter

@Autowired
private List<PaymentProcessor> processors;  // ALL beans of the type, ordered

@Autowired
private Map<String, PaymentProcessor> processorsByName;           // bean name -> bean

@Autowired
private Optional<MetricsPublisher> metrics;                       // empty if none

@Autowired
private ObjectProvider<ExpensiveClient> client;  // lazy, optional, or per call
```

### Who processes it

`AutowiredAnnotationBeanPostProcessor`. It runs during bean creation: it finds `@Autowired` (and `@Value`, and `@Inject`) points and resolves them through the bean factory. That is why `@Autowired` does nothing on objects created with `new`.

### Related annotations

- `@Inject` (Jakarta, JSR-330): the same as `@Autowired`, without `required`.
- `@Resource` (Jakarta): matches **by name first**, then by type.

## Q7. When can constructor injection work without `@Autowired`? When is explicitly identifying a constructor necessary?

### The rule (since Spring 4.3)

If a bean class has **exactly one constructor**, Spring uses it automatically. No `@Autowired` is needed.

```java
@Service
public class InvoiceService {
    private final InvoiceRepository repo;
    private final Clock clock;

    public InvoiceService(InvoiceRepository repo, Clock clock) {   // only constructor
        this.repo = repo;
        this.clock = clock;
    }
}
```

Records work the same way: a record bean has one canonical constructor.

### When you must mark the constructor

When a class has **more than one constructor**, Spring cannot guess. Without a marker, it tries the **no-argument** constructor if there is one, and fails if there is not.

```java
@Service
public class ExportService {
    private final Storage storage;
    private final int batchSize;

    @Autowired                                       // tell Spring which one to use
    public ExportService(Storage storage) {
        this(storage, 500);
    }

    ExportService(Storage storage, int batchSize) {  // used by tests
        this.storage = storage;
        this.batchSize = batchSize;
    }
}
```

### Other cases

- **Kotlin or Lombok** classes with generated constructors follow the same rules: one constructor = automatic.
- `@Bean` methods do not need `@Autowired` on their parameters; parameters are always injected.
- In **tests**, JUnit 5 constructor injection in a `@SpringBootTest` class needs `@Autowired` on the constructor (or `@TestConstructor(autowireMode = ALL)`), because the test class is created by JUnit, not by Spring's component scanning.

## Q8. How do `@Component`, `@Service`, `@Repository`, and `@Controller` differ?

### The idea in one line

All four make a class a **bean** through component scanning. `@Service`, `@Repository` and `@Controller` are **specialisations** of `@Component` that also express the class's **role**, and two of them add behaviour.

| Annotation | Layer / role | Extra behaviour |
|---|---|---|
| `@Component` | Generic bean | None |
| `@Service` | Business logic | None today (documentation, pointcut target) |
| `@Repository` | Data access | **Exception translation**: database-specific exceptions become Spring's `DataAccessException` (via `PersistenceExceptionTranslationPostProcessor`) |
| `@Controller` | Web (MVC) | Detected as a **request handler**; methods with `@RequestMapping` are mapped to URLs; return values are view names |
| `@RestController` | Web API | `@Controller` + `@ResponseBody`: return values are written to the response body (JSON) |

### Exception translation example

```java
@Repository
public class JdbcCustomerDao {
    public void insert(Customer c) {
        // a duplicate key in PostgreSQL throws PSQLException;
        // through the @Repository proxy, callers receive DuplicateKeyException
        // (a Spring DataAccessException), independent of the database vendor
    }
}
```

Spring Data JPA repositories get this behaviour automatically.

### Why use the specific ones

- **Readability:** the role is obvious from the annotation.
- **Targeting:** pointcuts and architecture tests can select layers (`@within(org.springframework.stereotype.Service)`).
- **Tools:** IDEs and Actuator group beans by role.

Using `@Component` on a service works, but it throws away information. Using `@Service` on a DAO loses exception translation.

## Q9. When would you use `@Bean` instead of `@Component`?

### The idea in one line

- `@Component` goes on **your own class**; Spring creates it by calling its constructor.
- `@Bean` goes on a **method** in a configuration class; **you write the creation code**, and Spring registers whatever the method returns.

### Use `@Bean` when

| Situation | Example |
|---|---|
| The class is from a **library** you cannot annotate | `ObjectMapper`, `RestClient`, `HikariDataSource`, `Clock` |
| Creation needs **logic** or configuration | Builder calls, timeouts, choosing an implementation by property |
| You need **several beans of the same class** with different settings | Two `DataSource`s, two `WebClient`s for two partners |
| You want to keep a domain class **free of Spring annotations** | Hexagonal architecture: the domain has no `@Component` |
| Conditional creation | `@Bean @ConditionalOnProperty(...)`, `@Profile("aws")` |

```java
@Configuration
public class ClientConfig {

    @Bean
    public Clock clock() {
        return Clock.systemUTC();
    }

    @Bean
    public RestClient paymentsClient(RestClient.Builder builder,
                                     @Value("${payments.url}") String url) {
        return builder.baseUrl(url)
                .requestFactory(timeoutFactory(Duration.ofSeconds(2)))
                .build();
    }

    @Bean
    public RestClient shippingClient(RestClient.Builder builder,
                                     @Value("${shipping.url}") String url) {
        return builder.baseUrl(url).build();          // same class, second bean
    }
}
```

### Use `@Component` when

It is your own class with a straightforward constructor. Component scanning is less code and keeps the creation next to the class.

### Comparison

| | `@Component` | `@Bean` |
|---|---|---|
| Placed on | Class | Method |
| Who writes creation code | Spring (constructor) | You |
| Third-party classes | No | **Yes** |
| Multiple instances with different config | Awkward | Easy |
| Discovery | Component scanning | The configuration class must be registered or scanned |
| Lifecycle methods | `@PostConstruct` / `@PreDestroy` | Those, or `@Bean(initMethod = ..., destroyMethod = ...)` |

**Note:** `@Bean` methods infer a destroy method by default: a public `close()` or `shutdown()` method on the returned object is called when the context closes.

## Q10. What is the purpose of `@Configuration`, and how does it differ from an ordinary component class?

### The idea in one line

`@Configuration` marks a class as a **source of bean definitions**, and (by default) Spring **subclasses it with CGLIB** so that calls between its `@Bean` methods return the **same singleton bean** instead of creating new objects.

### The difference in action

```java
@Configuration
public class AppConfig {
    @Bean
    public DataSource dataSource() { return new HikariDataSource(config()); }

    @Bean
    public JdbcTemplate jdbcTemplate() {
        return new JdbcTemplate(dataSource());     // looks like a new call...
    }

    @Bean
    public AuditDao auditDao() {
        return new AuditDao(dataSource());         // ...but both get the SAME DataSource
    }
}
```

The CGLIB subclass intercepts `dataSource()`: if the bean already exists, it returns it from the container.

With `@Component` instead of `@Configuration` (called **"lite mode"**), `@Bean` methods still work, but `dataSource()` is a **plain Java call**: you would get **three** connection pools. The same happens with `@Configuration(proxyBeanMethods = false)` (Q31).

### Comparison

| | `@Configuration` (full) | `@Component` with `@Bean` methods (lite) |
|---|---|---|
| CGLIB subclass | Yes | No |
| Inter-bean method calls | Return the container's bean | Create new objects |
| Class or methods can be `final` | No (must be subclassable) | Yes |
| Startup cost | Slightly higher | Lower; better for GraalVM native images |
| Recommended style | Call methods only if you understand proxying; prefer **parameter injection** | Use **parameter injection** between beans |

### The safest style (works in both modes)

```java
@Bean
public JdbcTemplate jdbcTemplate(DataSource dataSource) {   // inject as a parameter
    return new JdbcTemplate(dataSource);
}
```

This is why Spring Boot's own auto-configurations use `@Configuration(proxyBeanMethods = false)` with parameter injection.

## Q11. How does component scanning discover and register beans?

### The idea in one line

At startup, Spring **scans packages on the classpath** for classes annotated with `@Component` (or annotations meta-annotated with it), creates a **bean definition** for each, and registers it in the container.

### Step by step

1. `@ComponentScan` (included in `@SpringBootApplication`) names base packages. **Default: the package of the annotated class and all sub-packages.**
2. `ClassPathBeanDefinitionScanner` finds `.class` files in those packages, using `classpath*:com/shop/**/*.class`.
3. It reads class metadata with **ASM** (bytecode reading), **without loading the classes**. That is faster and avoids running static initialisers.
4. It applies **include and exclude filters**. The default include filter is "annotated with `@Component` or a meta-annotation of it" (`@Service`, `@Repository`, `@Controller`, `@Configuration`, custom stereotypes).
5. It evaluates **`@Conditional`** annotations (`@Profile`, Boot's `@ConditionalOn...`).
6. It generates a **bean name** (class name with a lower-case first letter: `OrderService` → `orderService`) unless one is given.
7. It registers a `BeanDefinition` (class, scope, lazy, primary, qualifiers). **No object is created yet.**
8. Later, during `refresh()`, non-lazy singletons are created from these definitions.

```text
@SpringBootApplication in com.shop
          |
scan com.shop.**  -> OrderService (@Service), OrderRepository (@Repository), ...
          |
filters + conditions -> BeanDefinitions registered
          |
refresh() -> instantiate singletons, inject, initialise
```

### Customising

```java
@ComponentScan(
    basePackages = "com.shop",
    excludeFilters = @ComponentScan.Filter(type = FilterType.REGEX,
                                           pattern = "com\\.shop\\.legacy\\..*"))
```

### Common problems

| Problem | Cause |
|---|---|
| `NoSuchBeanDefinitionException` for a class that has `@Service` | The class is **outside** the scanned packages (for example the main class is in `com.shop.app`, the service in `com.shop.orders`) |
| `ConflictingBeanDefinitionException` | Two classes in different packages with the **same simple name** produce the same bean name |
| Slow startup on huge classpaths | Scanning too broadly (for example from the root package); narrow the base packages |

**Faster startup option:** Spring's `spring-context-indexer` was deprecated in Spring 6.1; for fast startup, Spring now points to **AOT processing** and GraalVM native images, which compute bean definitions at build time.

## Q12. What bean scopes does Spring provide, and when would you use each?

### The scopes

| Scope | One instance per... | Typical use |
|---|---|---|
| **singleton** (default) | Bean definition per container | Stateless services, repositories, clients: 95% of beans |
| **prototype** | Every injection or `getBean()` call | Stateful, short-lived helpers (a builder, a parser with state) |
| **request** | HTTP request | Request-specific data: correlation context, per-request cache |
| **session** | HTTP session | User session data: shopping cart in a server-rendered app |
| **application** | `ServletContext` | Rarely: one per web app, visible to non-Spring servlet code |
| **websocket** | WebSocket session | Per-connection state in STOMP apps |
| Custom (for example `thread`, `refresh`) | Your rule | `SimpleThreadScope` (not registered by default), Spring Cloud's `@RefreshScope` |

### Declaring a scope

```java
@Component
@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
public class CsvParser { /* holds parsing state */ }

@Component
@RequestScope                              // proxyMode TARGET_CLASS by default
public class RequestContext {
    private String correlationId;
}
```

### Important behaviours

- **Singleton ≠ thread-safe** (Q25). It is shared by all request threads.
- **Prototype lifecycle:** Spring creates and initialises it, then **forgets it**. `@PreDestroy` is **not** called for prototypes; the caller must clean up.
- **Shorter-lived scope inside a longer-lived bean** (prototype or request inside a singleton) needs special handling, or you keep the first instance forever (Q26, Q27).
- In Spring Boot web apps, request and session scopes need a web application context.

## Q13. What does `@Lazy` do?

### The idea in one line

`@Lazy` delays creating a bean (or resolving a dependency) until it is **first needed**, instead of at startup.

### Two places to use it

**1. On the bean: create it on first use**

```java
@Service
@Lazy
public class HeavyReportEngine {
    public HeavyReportEngine() { /* loads large templates: slow */ }
}
```

**2. On an injection point: inject a proxy now, resolve the real bean later**

```java
@Service
public class ReportController {
    private final HeavyReportEngine engine;

    public ReportController(@Lazy HeavyReportEngine engine) {   // engine is a proxy
        this.engine = engine;          // the real bean is created on the first method call
    }
}
```

Note: if a lazy bean is injected **without** `@Lazy` into an eager singleton, it is created at startup anyway, because the eager bean needs it.

### Global lazy initialisation (Spring Boot)

```properties
spring.main.lazy-initialization=true
```

All beans become lazy. Faster startup (useful in development or for serverless cold starts), but:

### Trade-offs

| Benefit | Cost |
|---|---|
| Faster startup | **Errors move from startup to the first request** (misconfiguration found in production, not at deploy) (Q33) |
| Lower memory if a bean is never used | The **first request is slow** (it pays for creation) |
| Can break certain circular dependencies | Hides design problems instead of fixing them |

**Guideline:** keep eager initialisation for production services (fail fast, predictable latency), and use `@Lazy` selectively for genuinely expensive, rarely used beans.

## Q14. What are the purposes of `@PostConstruct` and `@PreDestroy`?

### The idea in one line

- `@PostConstruct`: run setup code **after** the bean is created **and all dependencies are injected**, before anyone uses it.
- `@PreDestroy`: run cleanup code **before** the container destroys the bean (on shutdown).

They come from `jakarta.annotation` (Spring 6 / Boot 3; previously `javax.annotation`).

### Example

```java
@Component
public class ExchangeRateCache {
    private final RatesClient client;
    private final Map<String, BigDecimal> rates = new ConcurrentHashMap<>();
    private ScheduledExecutorService refresher;

    public ExchangeRateCache(RatesClient client) {
        this.client = client;
        // client is available here, but other setup (proxies, @Value on fields) may not be
    }

    @PostConstruct
    void init() {
        rates.putAll(client.fetchAll());                    // dependencies are ready
        refresher = Executors.newSingleThreadScheduledExecutor();
        refresher.scheduleAtFixedRate(this::refresh, 5, 5, TimeUnit.MINUTES);
    }

    @PreDestroy
    void shutdown() {
        refresher.shutdown();                               // release threads cleanly
    }
}
```

### Why not just the constructor?

- With **field or setter injection**, dependencies are not set yet inside the constructor.
- `@PostConstruct` runs once the object is fully configured, so it is the right place for **validation of configuration** and **warm-up**.
- With constructor injection, simple setup can go in the constructor. Use `@PostConstruct` for work that needs the **fully initialised** bean.

### Things to know

- **Order of initialisation callbacks:** `@PostConstruct` → `InitializingBean.afterPropertiesSet()` → custom `initMethod`.
- **Order of destruction callbacks:** `@PreDestroy` → `DisposableBean.destroy()` → custom `destroyMethod`.
- `@PreDestroy` runs on **graceful** shutdown (`context.close()`, SIGTERM with a shutdown hook). It does **not** run on `kill -9` or a crash.
- **Prototype beans:** `@PreDestroy` is never called by the container.
- Exceptions in `@PostConstruct` **fail startup** (Q38). Do not put calls to slow or unreliable external systems there without timeouts; consider `ApplicationReadyEvent` or a `SmartLifecycle` instead.

## Q15. What is Aspect-Oriented Programming? Explain aspects, advice, join points, and pointcuts with a practical example.

### The idea in one line

**AOP** lets you write **cross-cutting concerns** (logging, security, transactions, metrics, retries) **once**, in one module, and apply them to many methods **without touching those methods**.

### The vocabulary

| Term | Meaning | In the example below |
|---|---|---|
| **Aspect** | The module containing the cross-cutting logic | `PerformanceAspect` |
| **Join point** | A point in execution where an aspect can run. In Spring AOP: **a method call on a bean** | A call to `OrderService.place(...)` |
| **Pointcut** | An expression that **selects** join points | "every public method in `@Service` classes in `com.shop`" |
| **Advice** | The code that runs at the selected join points, and **when** (before, after, around) | Measure time around the call |
| **Target** | The real object whose method is called | The `OrderService` bean |
| **Proxy** | The object Spring creates to apply advice | A JDK or CGLIB proxy around `OrderService` |
| **Weaving** | Linking aspects with targets | Spring: at runtime, by creating proxies |

### Practical example: log slow service methods

```java
@Aspect
@Component
public class PerformanceAspect {
    private static final Logger log = LoggerFactory.getLogger(PerformanceAspect.class);

    // Pointcut: public methods of classes annotated with @Service under com.shop
    @Pointcut("within(com.shop..*) && @within(org.springframework.stereotype.Service)")
    void serviceMethods() { }

    // Advice: runs AROUND each selected method call
    @Around("serviceMethods()")
    public Object time(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.nanoTime();
        try {
            return pjp.proceed();                       // call the real method
        } finally {
            long ms = (System.nanoTime() - start) / 1_000_000;
            if (ms > 500) {
                log.warn("Slow call {} took {} ms", pjp.getSignature().toShortString(), ms);
            }
        }
    }
}
```

```text
caller --> [ proxy: PerformanceAspect.time() --> proceed() --> OrderService.place() ] 
                     start timer                                  real work
                     <-- stop timer, log if slow <---------------------
```

`OrderService` contains no timing code at all.

### Kinds of advice

| Advice | Runs | Typical use |
|---|---|---|
| `@Before` | Before the method | Security checks, argument validation |
| `@AfterReturning` | After a normal return (can see the result) | Auditing successful operations |
| `@AfterThrowing` | After an exception | Error metrics, exception translation |
| `@After` | After, in both cases (like `finally`) | Releasing resources |
| `@Around` | Wraps the call; decides whether and how to proceed | Timing, retries, caching, transactions |

### Spring AOP vs AspectJ

| | Spring AOP | AspectJ |
|---|---|---|
| How | Runtime **proxies** | Bytecode weaving (compile-time or load-time) |
| Join points | Method calls on beans, **through the proxy** | Also fields, constructors, private methods, self-calls |
| Setup | Built in | Extra compiler or agent |
| Limits | No self-invocation, no private/final methods (Q28, Q30) | Few |

Spring's own features (`@Transactional`, `@Cacheable`, `@Async`, `@PreAuthorize`, `@Retryable`) are built on this same proxy-based AOP.

# Part 2: Intermediate — Lifecycle, Scopes, and Proxies

## Q16. How does Spring resolve and inject dependencies internally?

### The big picture

```text
1. Read configuration      -> BeanDefinitions (class, scope, dependencies, flags)
2. Post-process definitions -> BeanFactoryPostProcessors (resolve ${...}, add definitions)
3. Register BeanPostProcessors
4. For each non-lazy singleton: getBean(name)
      a. resolve the constructor and its arguments   (recursively getBean for each)
      b. instantiate
      c. populate properties: @Autowired fields/setters, @Value
      d. Aware callbacks, BeanPostProcessor "before", init callbacks, "after" (proxies)
      e. store in the singleton cache
```

### How one dependency is resolved

When Spring needs to inject `OrderRepository` into `OrderService`:

1. `AutowiredAnnotationBeanPostProcessor` (for fields and methods) or `ConstructorResolver` (for constructors) asks the factory: `resolveDependency(descriptor)`.
2. The factory finds **candidates**: all bean definitions whose type is assignable to `OrderRepository` (`getBeanNamesForType`). Generics are respected: `Repository<Order>` does not match `Repository<Customer>`.
3. Special types are handled: `List<T>`, `Map<String, T>`, `Optional<T>`, `ObjectProvider<T>`, arrays, `@Value` expressions.
4. If one candidate: use it. If several: narrow by `@Qualifier` → `@Primary` → `@Priority` → parameter/field **name** (Q17).
5. Call `getBean(candidateName)`, which **creates the dependency first** if it does not exist (depth-first creation).
6. Inject it.

### Singleton cache and circular references

The factory keeps three maps for singletons:

| Cache | Holds |
|---|---|
| `singletonObjects` | Fully initialised beans |
| `earlySingletonObjects` | Early references already handed out |
| `singletonFactories` | Factories that can produce an early reference (possibly an early AOP proxy) |

A bean "in creation" can be exposed **early** (after construction, before property injection), which lets field/setter circular references resolve. Constructor cycles cannot use this (the object does not exist yet), and Spring Boot **forbids circular references by default since 2.6** (Q32).

### Seeing it happen

- `--debug` or `logging.level.org.springframework.beans.factory=DEBUG` shows bean creation.
- Actuator `/actuator/beans` lists beans and their dependencies.
- The **startup failure analyzer** in Spring Boot prints a readable explanation for missing or ambiguous beans.

## Q17. Multiple beans implement the same interface. How does Spring choose one, and how do `@Primary` and `@Qualifier` affect that choice?

### The decision order for a single-valued injection point

1. Find all beans of the required type.
2. If an explicit **`@Qualifier`** is on the injection point, keep only beans with that qualifier (or bean name).
3. If more than one remains, pick the one marked **`@Primary`** (exactly one must be primary).
4. Else use **`@Priority`** (highest priority wins), if present.
5. Else match the **parameter or field name** against bean names.
6. Still ambiguous: startup fails with `NoUniqueBeanDefinitionException`.

### Example

```java
public interface PaymentGateway { }

@Component("stripe")
@Primary
class StripeGateway implements PaymentGateway { }

@Component("razorpay")
class RazorpayGateway implements PaymentGateway { }

@Service
class CheckoutService {
    CheckoutService(PaymentGateway gateway) { }                     // -> stripe (@Primary)
}

@Service
class IndiaCheckoutService {
    IndiaCheckoutService(@Qualifier("razorpay") PaymentGateway g) { }  // -> razorpay
}

@Service
class RefundService {
    RefundService(PaymentGateway razorpay) { }                       // name match? No:
}                                                                    // @Primary wins first
```

**Watch out:** in `RefundService`, the parameter name `razorpay` does **not** win, because `@Primary` is checked **before** name matching. Name matching is only a fallback. (Spring 6.2 added a fast path that tries a bean-name match first, but only when no qualifier or `@Primary` marker says otherwise, so the result is the same.)

**Spring 6.2 also added `@Fallback`:** the opposite of `@Primary`. A `@Fallback` bean is used only when no other candidate is available, which is handy for library defaults.

### `@Primary` vs `@Qualifier`

| | `@Primary` | `@Qualifier` |
|---|---|---|
| Placed on | The bean (provider side) | The injection point (consumer side), and optionally the bean |
| Meaning | "Use me when nobody says otherwise" | "I want exactly this one" |
| Good for | A sensible default, overriding a library bean in tests or config | Several beans that are all legitimately used |
| Strength | Weaker: an explicit qualifier overrides it | Stronger |

### Custom qualifier annotations (type-safe, no string typos)

```java
@Qualifier
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.TYPE, ElementType.PARAMETER, ElementType.FIELD, ElementType.METHOD})
public @interface Domestic { }

@Component @Domestic class RazorpayGateway implements PaymentGateway { }

IndiaCheckoutService(@Domestic PaymentGateway gateway) { }
```

### When you need all of them

Inject `List<PaymentGateway>` (ordered by `@Order` / `Ordered`) or `Map<String, PaymentGateway>` (bean name → bean), and choose at runtime (Strategy registry).

## Q18. What happens when two bean definitions use the same name? Which configuration settings affect the outcome?

### Two different situations

**1. Component scanning finds two classes that produce the same name**

```text
com.shop.orders.ReportService    -> "reportService"
com.shop.billing.ReportService   -> "reportService"
```

Startup fails with **`ConflictingBeanDefinitionException`**. Scanning does not override silently. Fix: give one an explicit name (`@Service("billingReportService")`), or rename the class.

**2. A definition is registered again with the same name (for example a `@Bean` method, or a second configuration)**

This is **bean definition overriding**. The outcome depends on a setting:

| Context | Default | Result |
|---|---|---|
| Plain Spring (`DefaultListableBeanFactory`) | `allowBeanDefinitionOverriding = true` | The **later** definition silently replaces the earlier one (logged) |
| **Spring Boot 2.1+** | `spring.main.allow-bean-definition-overriding=false` | Startup fails with **`BeanDefinitionOverrideException`** |

```properties
# Spring Boot: allow overriding (use with care)
spring.main.allow-bean-definition-overriding=true
```

### Why Spring Boot turned it off

Silent overriding causes very confusing production bugs: a library or a second configuration class replaces your bean, and the "winner" depends on **registration order**, which can change when classpath order or configuration imports change.

### Correct ways to replace a bean

- Use `@Primary` on your bean, so both exist but yours is chosen.
- Use Boot's `@ConditionalOnMissingBean` in library configuration, so a user bean naturally takes precedence (how auto-configuration works).
- In tests, use `@MockitoBean` / `@TestBean` (Spring Framework 6.2+), or `@TestConfiguration` with `@Primary`, rather than enabling overriding globally.

### Related: bean aliases

Several names can point to one bean (`@Bean(name = {"dataSource", "primaryDataSource"})`). Aliases are not conflicts.

## Q19. Explain the complete bean lifecycle, from registration and instantiation through initialization and destruction.

### The lifecycle in order

```text
CONTAINER STARTUP
 1. Bean definitions registered        (scanning, @Bean, @Import, auto-configuration)
 2. BeanFactoryPostProcessors run      (may change definitions, resolve ${placeholders})
 3. BeanPostProcessors registered

FOR EACH BEAN (non-lazy singletons at startup; others on demand)
 4. InstantiationAwareBeanPostProcessor.postProcessBeforeInstantiation
                                         (rare: may return a proxy)
 5. Instantiation                       (constructor or factory method,
                                         constructor injection)
 6. MergedBeanDefinitionPostProcessor   (finds @Autowired/@Value/@PostConstruct metadata)
 7. Early reference exposed             (for circular references, if allowed)
 8. Property population                 (@Autowired fields and setters, @Value)
 9. Aware callbacks                     (BeanNameAware, BeanClassLoaderAware,
                                         BeanFactoryAware; then via a post-processor:
                                         EnvironmentAware, ApplicationContextAware, ...)
10. BeanPostProcessor.postProcessBeforeInitialization   (this is where @PostConstruct runs)
11. InitializingBean.afterPropertiesSet()
12. Custom init method                  (@Bean(initMethod = "..."))
13. BeanPostProcessor.postProcessAfterInitialization    (AOP PROXIES are created here)
14. Bean ready; stored in the singleton cache

AFTER ALL SINGLETONS
15. SmartInitializingSingleton.afterSingletonsInstantiated()
16. Lifecycle / SmartLifecycle.start()  (message listeners, schedulers start)
17. ContextRefreshedEvent  (Boot: ApplicationStartedEvent, then ApplicationReadyEvent)

SHUTDOWN (context.close() / SIGTERM)
18. ContextClosedEvent, SmartLifecycle.stop()   (graceful phases)
19. Destruction, in reverse dependency order:
      @PreDestroy -> DisposableBean.destroy() -> custom destroy method
```

### Why the order matters (lead-level points)

- **Proxies appear at step 13.** Inside `@PostConstruct` (step 10) you are working with the **raw object**, so calling your own `@Transactional` method there runs **without a transaction**.
- A dependency is always **fully initialised** (steps 4-14) before it is injected into another bean, unless circular references force an early reference.
- **Destruction runs in reverse dependency order:** a bean is destroyed before the beans it depends on, so it can still use them in `@PreDestroy`.
- **Prototype beans** stop at step 14: the container never destroys them.

### Code that shows the order

```java
@Component
class LifecycleDemo implements BeanNameAware, InitializingBean, DisposableBean {
    LifecycleDemo(Dependency d) { log("1 constructor (dependency injected)"); }
    @Autowired void setOther(Other o) { log("2 setter injection"); }
    public void setBeanName(String n) { log("3 BeanNameAware: " + n); }
    @PostConstruct void post() { log("4 @PostConstruct"); }
    public void afterPropertiesSet() { log("5 afterPropertiesSet"); }
    @PreDestroy void pre() { log("6 @PreDestroy"); }
    public void destroy() { log("7 DisposableBean.destroy"); }
}
```

## Q20. What is a `BeanPostProcessor`, and where does it participate in the bean lifecycle?

### The idea in one line

A `BeanPostProcessor` is a hook that **sees every bean instance** during creation and can **modify it or replace it** (usually with a proxy), just before and just after initialisation.

```java
public interface BeanPostProcessor {
    default Object postProcessBeforeInitialization(Object bean, String beanName) {
        return bean;
    }
    default Object postProcessAfterInitialization(Object bean, String beanName) {
        return bean;
    }
}
```

### Where it runs

```text
instantiate -> inject properties -> Aware callbacks
   -> postProcessBeforeInitialization   (@PostConstruct runs here)
   -> afterPropertiesSet / init-method
   -> postProcessAfterInitialization    (proxies are usually created here)
   -> bean ready
```

### Spring features built on it

| Post-processor | What it does |
|---|---|
| `AutowiredAnnotationBeanPostProcessor` | `@Autowired`, `@Value`, `@Inject` |
| `CommonAnnotationBeanPostProcessor` | `@PostConstruct`, `@PreDestroy`, `@Resource` |
| `AnnotationAwareAspectJAutoProxyCreator` | Wraps beans in AOP proxies (`@Transactional`, `@Async`, aspects) |
| `PersistenceExceptionTranslationPostProcessor` | Exception translation for `@Repository` |
| `ConfigurationPropertiesBindingPostProcessor` (Boot) | Binds `@ConfigurationProperties` |
| `ApplicationContextAwareProcessor` | Calls `ApplicationContextAware`, `EnvironmentAware`, etc. |

### Example: a custom post-processor

```java
@Component
public class SlowBeanReporter implements BeanPostProcessor {
    private final Map<String, Long> starts = new ConcurrentHashMap<>();

    @Override
    public Object postProcessBeforeInitialization(Object bean, String name) {
        starts.put(name, System.nanoTime());
        return bean;
    }

    @Override
    public Object postProcessAfterInitialization(Object bean, String name) {
        Long start = starts.remove(name);
        if (start != null) {
            long ms = (System.nanoTime() - start) / 1_000_000;
            if (ms > 200) System.out.println("Slow init: " + name + " " + ms + " ms");
        }
        return bean;  // return the SAME bean unless you mean to wrap it
    }
}
```

### Rules and traps

- Post-processors are created **early**, before normal beans. Beans they depend on are created early too and may **miss post-processing** (Spring logs "Bean X is not eligible for getting processed by all BeanPostProcessors"). Keep post-processors free of heavy dependencies; declare them with **`static`** `@Bean` methods.
- **Ordering:** implement `PriorityOrdered` or `Ordered`. If your processor replaces a bean **after** the AOP proxy creator, it can throw away the proxy (Q43).
- Returning `null` was historically "skip"; always return the bean or a wrapper.

## Q21. How does a `BeanFactoryPostProcessor` differ from a `BeanPostProcessor`?

### The idea in one line

- `BeanFactoryPostProcessor` (BFPP) works on **bean definitions** (the recipes), **before any regular bean is created**.
- `BeanPostProcessor` (BPP) works on **bean instances** (the objects), **during each bean's creation**.

### Comparison

| | `BeanFactoryPostProcessor` | `BeanPostProcessor` |
|---|---|---|
| Works on | `BeanDefinition`s (metadata) | Bean objects |
| Runs | Once, early in `refresh()` | For every bean, at creation |
| Can | Change class, scope, properties, add or remove definitions | Wrap, proxy, configure instances |
| Typical examples | `PropertySourcesPlaceholderConfigurer` (`${...}`), `ConfigurationClassPostProcessor` (processes `@Configuration`, `@ComponentScan`, `@Import`, `@Bean`) | `AutowiredAnnotationBeanPostProcessor`, AOP auto-proxy creator |
| Sub-interface | `BeanDefinitionRegistryPostProcessor` (can **register** new definitions; runs first) | `InstantiationAwareBeanPostProcessor`, `SmartInstantiationAwareBeanPostProcessor` |
| Danger | Calling `getBean()` inside it creates beans too early | Heavy dependencies get created early |

### Example: changing a definition before creation

```java
public class LazyReportsPostProcessor implements BeanFactoryPostProcessor {
    @Override
    public void postProcessBeanFactory(ConfigurableListableBeanFactory factory) {
        for (String name : factory.getBeanDefinitionNames()) {
            BeanDefinition def = factory.getBeanDefinition(name);
            String cls = def.getBeanClassName();
            if (cls != null && cls.contains(".reports.")) {
                def.setLazyInit(true);          // change the recipe, no object exists yet
            }
        }
    }
}

@Configuration
class Config {
    @Bean
    static LazyReportsPostProcessor lazyReports() {   // static: see Q42
        return new LazyReportsPostProcessor();
    }
}
```

### Timeline

```text
refresh():
  invokeBeanFactoryPostProcessors   <- BFPPs: definitions are final after this
  registerBeanPostProcessors        <- BPPs are created and registered
  ... finishBeanFactoryInitialization <- regular beans created, each passing through BPPs
```

## Q22. What is a `FactoryBean`, and how does it differ from `BeanFactory`?

### The idea in one line

- `BeanFactory` is **the container** that creates all beans.
- A `FactoryBean<T>` is **a bean that is itself a factory**: when you ask the container for it, you receive the **object it produces** (`T`), not the factory.

### Example

```java
public class EncryptedPropertiesFactoryBean implements FactoryBean<Properties> {
    private final Resource location;
    private final Decryptor decryptor;

    public EncryptedPropertiesFactoryBean(Resource location, Decryptor decryptor) {
        this.location = location;
        this.decryptor = decryptor;
    }

    @Override
    public Properties getObject() throws Exception {      // complex creation logic
        Properties p = new Properties();
        try (InputStream in = location.getInputStream()) { p.load(in); }
        p.replaceAll((k, v) -> decryptor.decrypt((String) v));
        return p;
    }

    @Override
    public Class<?> getObjectType() { return Properties.class; }

    @Override
    public boolean isSingleton() { return true; }          // cache the produced object
}
```

```java
@Autowired Properties secrets;  // receives the produced Properties
// "&" prefix = the factory itself
@Autowired @Qualifier("&secrets") FactoryBean<?> factory;
```

### Where Spring uses `FactoryBean`

- `LocalContainerEntityManagerFactoryBean` → produces the JPA `EntityManagerFactory`.
- `SqlSessionFactoryBean` (MyBatis), `ProxyFactoryBean` (AOP), Spring Data's `RepositoryFactoryBeanSupport` (creates repository proxies from interfaces).
- Feign clients and similar "interface → implementation" generators.

### Comparison

| | `BeanFactory` | `FactoryBean<T>` |
|---|---|---|
| What it is | The IoC container interface | A bean implementing a factory contract |
| How many | One per context (plus parents) | As many as you define |
| Produces | Every bean | One type of object (`T`) |
| Access | `ctx.getBean(...)` | Inject `T`; `&name` for the factory |

**Today:** a `@Bean` method is usually simpler for custom creation logic. `FactoryBean` remains useful for **framework and library code**, especially when the produced type is determined at runtime (repository proxies), and for `getObjectType()`-driven type matching before creation.

## Q23. When you inject an interface, what object does Spring actually provide? When might that object be a proxy?

### The idea in one line

Spring injects **the bean registered in the container for that type**. Often that is your class's instance, but if any AOP feature applies to the bean, it is a **proxy** that wraps your instance.

### When you get a proxy

| Reason | Example |
|---|---|
| Declarative transactions | `@Transactional` on the class or a method |
| Async execution | `@Async` |
| Caching | `@Cacheable`, `@CacheEvict` |
| Method security | `@PreAuthorize`, `@Secured` |
| Retries / resilience | `@Retryable`, Resilience4j annotations |
| Your own aspects | An `@Aspect` whose pointcut matches the bean |
| Scoped proxies | Request or session beans injected into singletons (Q27) |
| Lazy resolution | `@Lazy` on the injection point |
| Repository interfaces | Spring Data creates the whole implementation as a proxy |
| `@Repository` exception translation | Persistence exception translation advice |

### Seeing it

```java
@Autowired PaymentService paymentService;

System.out.println(paymentService.getClass());
// class com.shop.PaymentService$$SpringCGLIB$$0          (CGLIB subclass proxy)
// or: class jdk.proxy2.$Proxy87                        (JDK interface proxy)

AopUtils.isAopProxy(paymentService);          // true
AopUtils.getTargetClass(paymentService);      // class com.shop.PaymentService
```

### Why it matters

- **`getClass()` checks and casting:** with a JDK proxy, injecting the **concrete class** fails (`BeanNotOfRequiredTypeException`), because the proxy only implements the interfaces.
- **Self-invocation** bypasses the proxy (Q28).
- **Final classes and methods** cannot be proxied or intercepted by CGLIB (Q30).
- **Equality and identity:** the proxy and the target are different objects.
- **Debugging:** stack traces show proxy frames (`CglibAopProxy`, `TransactionInterceptor`), which tells you which features are active.

Which proxy type is used is covered in Q29.

## Q24. How can multiple instances of a singleton-scoped bean exist in one application?

"Singleton" in Spring means **one instance per bean definition per container**, not one per class. So several instances can exist when:

| Cause | Example |
|---|---|
| **Several bean definitions of the same class** | Two `@Bean` methods returning `HikariDataSource`, or `@Component` + a `@Bean` method for the same class |
| **Several application contexts** | A parent and child context (Spring MVC root + servlet context, Spring Cloud bootstrap context, multiple `SpringApplicationBuilder` children). A bean defined in both contexts exists twice |
| **Lite-mode `@Bean` calls** | `@Configuration(proxyBeanMethods = false)` or `@Component` classes where one `@Bean` method calls another (Q31) |
| **Code calling `new`** | `new OrderService(...)` alongside the bean |
| **Tests** | Each distinct test context configuration creates its own context (cached, but different configurations = different contexts) |
| **Different class loaders** | DevTools restart class loader, app-server deployments: the "same" class loaded twice is two classes |
| **Prototype-scoped dependency mistakes** | Not a singleton duplication, but often mistaken for one |
| **`@RefreshScope` (Spring Cloud)** | A refresh destroys and recreates the bean: a new instance after each refresh |

### Why it matters

- Two caches or two connection pools double memory and connections.
- State kept in a singleton (a counter, an in-memory cache) is **split**, so different parts of the app see different values.
- Scheduled jobs in a bean defined twice run **twice**.

### How to detect

- Actuator `/actuator/beans`: look for the same class under several names or contexts.
- Log `System.identityHashCode(this)` in a constructor; more than one line means more than one instance.

## Q25. Does singleton scope make a bean thread-safe? How would you design a bean that handles concurrent requests?

### Short answer

**No.** Singleton scope means one **shared** instance. All request threads call it **at the same time**, so any **mutable state** in it is a race condition. Spring adds no locking.

### The bug

```java
@Service
public class PriceService {
    private BigDecimal discount;                       // shared by all threads!

    public BigDecimal price(Order order) {
        discount = discountFor(order.customer());      // thread A writes 10%
        // thread B writes 0% here...
        return order.subtotal().multiply(BigDecimal.ONE.subtract(discount));  // A uses 0%
    }
}
```

### Designing concurrency-safe beans

**1. Stateless (the default answer).** Only `final` dependencies; all per-request data in **local variables and parameters**, which live on each thread's own stack.

```java
@Service
public class PriceService {
    private final DiscountPolicy policy;               // immutable dependency

    public PriceService(DiscountPolicy policy) { this.policy = policy; }

    public BigDecimal price(Order order) {
        BigDecimal discount = policy.discountFor(order.customer());   // local: thread-safe
        return order.subtotal().multiply(BigDecimal.ONE.subtract(discount));
    }
}
```

**2. Immutable shared state.** Configuration loaded once into `final` fields or immutable collections (`List.copyOf`, records).

**3. Intentional shared mutable state: use concurrent tools**

| Need | Tool |
|---|---|
| Counter | `AtomicLong`, `LongAdder` (high contention) |
| In-memory cache | `ConcurrentHashMap`, Caffeine |
| Swap a whole config snapshot | `AtomicReference<Config>` |
| Complex invariants across fields | `synchronized` / `ReentrantLock` (keep the critical section small) |

**4. Per-request data:** pass it as parameters, or use request scope (Q27), or (carefully) `ThreadLocal` that is always cleared in a `finally` block. Note: `ThreadLocal` with thread pools leaks between requests if not cleared; with virtual threads prefer passing data explicitly or **`ScopedValue`** (final in Java 25).

**5. Non-thread-safe helpers:** `SimpleDateFormat`, `MessageDigest`, JAXB `Marshaller`. Use thread-safe alternatives (`DateTimeFormatter`), create them per call, or use prototype/pooled instances.

### Remember this

**A singleton bean should behave like a pure function with injected tools: no per-request data in fields.**

## Q26. What happens when a prototype-scoped bean is injected into a singleton? How would you obtain a fresh instance when needed?

### What happens

Injection happens **once**, when the singleton is created. The singleton receives **one** prototype instance and keeps it **forever**. The prototype scope is effectively lost.

```java
@Component
@Scope("prototype")
class ReportBuilder {                        // holds state while building ONE report
    private final List<String> lines = new ArrayList<>();
    void add(String l) { lines.add(l); }
}

@Service
class ReportService {
    private final ReportBuilder builder;     // injected ONCE
    ReportService(ReportBuilder builder) { this.builder = builder; }

    String build(Data d) {
        builder.add(d.toString());           // every request appends to the SAME builder
        return builder.toString();           // lines from all earlier reports leak in,
    }                                        // and concurrent requests corrupt it
}
```

### Ways to get a fresh instance each time

**1. `ObjectProvider<T>` (recommended)**

```java
@Service
class ReportService {
    private final ObjectProvider<ReportBuilder> builders;

    ReportService(ObjectProvider<ReportBuilder> builders) { this.builders = builders; }

    String build(Data d) {
        ReportBuilder b = builders.getObject();    // new prototype instance each call
        b.add(d.toString());
        return b.toString();
    }
}
```

`ObjectProvider` also offers `getIfAvailable()`, `getIfUnique()` and `stream()`. The standard alternative is `jakarta.inject.Provider<T>`.

**2. Lookup method injection (`@Lookup`)**

```java
@Service
abstract class ReportService {  // or a concrete class with a stub method
    @Lookup
    protected abstract ReportBuilder newBuilder();    // Spring overrides it with CGLIB

    String build(Data d) {
        ReportBuilder b = newBuilder();
        ...
    }
}
```

**3. Scoped proxy:** `@Scope(value = "prototype", proxyMode = ScopedProxyMode.TARGET_CLASS)`. **Usually a trap for prototypes:** every **method call** on the proxy creates a **new** instance, so `b.add(...)` and `b.toString()` operate on different objects.

**4. Plain factory:** if the "prototype" needs no Spring features, inject a factory or simply call `new ReportBuilder()`. Often the simplest design (Q49).

**5. `ApplicationContext.getBean()`:** works, but couples your class to the container (service-locator style). Avoid in business code.

### Remember

Prototype beans are **not destroyed** by Spring: no `@PreDestroy`. Whoever obtains one is responsible for releasing its resources.

## Q27. How would you inject request-scoped or session-scoped dependencies into a singleton? What role do scoped proxies play?

### The problem

A singleton is created once at startup, when **no HTTP request exists**. It cannot receive "the" request-scoped bean, because there is a different one per request.

### The solution: a scoped proxy

Spring injects a **proxy** into the singleton. On every method call, the proxy looks up **the real bean for the current request** (stored in request attributes) and delegates to it.

```java
@Component
@RequestScope  // = @Scope(value = "request", proxyMode = TARGET_CLASS)
public class RequestContext {
    private String tenantId;
    private String correlationId;
    // getters and setters
}

@Component
public class TenantFilter extends OncePerRequestFilter {
    private final RequestContext ctx;                          // a proxy
    TenantFilter(RequestContext ctx) { this.ctx = ctx; }

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res,
            FilterChain chain) throws ServletException, IOException {
        ctx.setTenantId(req.getHeader("X-Tenant-Id"));  // goes to THIS request's bean
        chain.doFilter(req, res);
    }
}

@Service
public class InvoiceService {
    private final RequestContext ctx;                          // the same proxy
    InvoiceService(RequestContext ctx) { this.ctx = ctx; }

    public List<Invoice> list() {
        return repo.findByTenant(ctx.getTenantId());           // current request's tenant
    }
}
```

```text
Request 1 thread: InvoiceService -> proxy -> RequestContext#1 (tenant A)
Request 2 thread: InvoiceService -> proxy -> RequestContext#2 (tenant B)
   one singleton, one proxy, a different target per request
```

### Proxy modes

| `proxyMode` | Proxy type | Requirement |
|---|---|---|
| `TARGET_CLASS` | CGLIB subclass | Class not final |
| `INTERFACES` | JDK proxy | Inject through an interface |
| `NO` / `DEFAULT` | No proxy | Inject only into same-or-shorter scopes, or use `ObjectProvider` |

`@RequestScope`, `@SessionScope` and `@ApplicationScope` default to `TARGET_CLASS`.

### Things to watch

- Calling the proxy **outside a request** (a `@Scheduled` job, an `@Async` thread, startup code) fails with "No thread-bound request found". `@Async` threads do not inherit request attributes unless you propagate them (a `TaskDecorator`).
- **Session-scoped beans** must be `Serializable` if sessions are replicated or persisted (Spring Session with Redis).
- **Alternative without proxies:** `ObjectProvider<RequestContext>` and call `getObject()` inside the method; or just pass the value as a method parameter, which is often clearest.

## Q28. What is the self-invocation problem in proxy-based Spring AOP? How can it affect `@Transactional`, `@Async`, and `@Cacheable`?

### The idea in one line

Advice runs only when a call goes **through the proxy**. A call from one method of a bean to **another method of the same bean** uses `this`, the **raw object**, so the second method's annotations are **ignored**.

```text
Controller --> [Proxy] --> OrderService.placeAll()      advice runs for placeAll()
                                  |
                                  +-- this.placeOne()    NO proxy: @Transactional on
                                                          placeOne() is ignored
```

### Effects on each feature

```java
@Service
public class OrderService {

    public void placeAll(List<Order> orders) {
        for (Order o : orders) {
            placeOne(o);                 // self-invocation
        }
        sendSummary();                   // self-invocation
        rates("INR");                    // self-invocation
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void placeOne(Order o) { ... }    // NO new transaction per order

    @Async
    public void sendSummary() { ... }        // runs SYNCHRONOUSLY in the caller's thread

    @Cacheable("rates")
    public Rates rates(String ccy) { ... }   // cache is NOT used; always computed
}
```

| Annotation | Expected | What actually happens on self-invocation |
|---|---|---|
| `@Transactional` | New or joined transaction, rollback rules | No transaction boundary for that method (or it silently runs in the caller's transaction, or none) |
| `@Async` | Runs on another thread | Runs synchronously and blocks the caller |
| `@Cacheable` | Returns the cached value | Always executes the method |
| `@PreAuthorize` | Security check | **Check skipped**: a security risk |
| `@Retryable` | Retries on failure | No retries |

### Fixes

**Fix 1: move the method to another bean** (best, and usually a design improvement too)

```java
@Service
class OrderPlacer {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void placeOne(Order o) { ... }
}

@Service
class OrderService {
    private final OrderPlacer placer;
    // via proxy
    public void placeAll(List<Order> orders) { orders.forEach(placer::placeOne); }
}
```

**Fix 2: inject the bean's own proxy** (works, but a code smell)

```java
@Service
class OrderService {
    private final OrderService self;
    // @Lazy avoids a cycle error
    OrderService(@Lazy OrderService self) { this.self = self; }
    public void placeAll(List<Order> os) { os.forEach(self::placeOne); }
}
```

**Fix 3: programmatic transactions** with `TransactionTemplate` for the inner unit

```java
transactionTemplate.executeWithoutResult(status -> repo.save(o));
```

**Fix 4:** `AopContext.currentProxy()` with `@EnableAspectJAutoProxy(exposeProxy = true)`: works, but couples code to AOP internals.
**Fix 5: AspectJ weaving** (`@EnableTransactionManagement(mode = AdviceMode.ASPECTJ)`): advice is woven into the bytecode, so self-calls are intercepted. More setup.

## Q29. How do JDK dynamic proxies and CGLIB proxies differ? What determines which mechanism is used?

### Comparison

| | JDK dynamic proxy | CGLIB proxy |
|---|---|---|
| How | Creates a class implementing the bean's **interfaces** (`java.lang.reflect.Proxy`) | Generates a **subclass** of the bean's class at runtime |
| Requires | At least one interface | Class not `final`; a constructor Spring can call (Objenesis avoids calling it in most cases) |
| Can intercept | Interface methods | Public and protected (and package-visible) non-final methods; Spring transactions apply only to public/protected/package methods on class-based proxies (6.0+) |
| Injectable as | The **interface** only | The interface **or** the concrete class |
| Class name | `jdk.proxy2.$Proxy87` | `MyService$$SpringCGLIB$$0` |
| Cannot intercept | Methods not on an interface | `final` methods, `private` methods, `static` methods |

### What decides the mechanism

**Plain Spring Framework** (`ProxyFactory` / `@EnableAspectJAutoProxy` defaults):

- Bean implements at least one (non-marker) interface → **JDK proxy**.
- No interfaces → **CGLIB**.
- `proxyTargetClass = true` → **always CGLIB**.

**Spring Boot (2.0+):** `spring.aop.proxy-target-class=true` by default → **CGLIB for everything**, even beans with interfaces. Reason: injecting the concrete class (`@Autowired OrderServiceImpl`) would otherwise fail with `BeanNotOfRequiredTypeException`, a frequent confusion.

```properties
# Boot: go back to JDK proxies where interfaces exist
spring.aop.proxy-target-class=false
```

Some features choose for themselves: scoped proxies use the `proxyMode` you set; `@Configuration` classes always use a CGLIB subclass (unless `proxyBeanMethods = false`); Spring Data repositories are JDK proxies of the repository interface.

### Practical consequences

- With CGLIB, the bean's **constructor is not run for the proxy object** in modern Spring (Objenesis), so side effects in constructors do not happen twice.
- Fields on the proxy are empty: always call **methods**, never read fields of an injected bean directly.
- Native images (GraalVM) need proxies generated at build time; Spring AOT handles this.

## Q30. How do private methods, final methods, and final classes affect proxy-based interception?

### Summary

| Case | JDK proxy | CGLIB proxy | What you see |
|---|---|---|---|
| `private` method | Not on the interface: not intercepted | Cannot be overridden: not intercepted | Annotation silently ignored |
| `final` method | Not on interface... | Cannot be overridden: **not intercepted** | Silently ignored; worse, the call runs on the **proxy instance**, whose fields are `null` → possible `NullPointerException` |
| `final` class | Fine if injected via interface | **Cannot subclass**: proxy creation fails at startup | `Could not generate CGLIB subclass of class ...` |
| `static` method | Not intercepted | Not intercepted | Ignored |
| `protected` / package-private method | Not on interface | Interceptable by CGLIB; `@Transactional` supports them on class-based proxies since Spring 6.0 | Works, but only when called from **outside** the bean |

### The dangerous `final` method case

```java
@Service
public class AccountService {
    private final AccountRepository repo;

    @Transactional
    public final void transfer(...) {     // final: CGLIB cannot override it
        repo.debit(...);                  // runs on the PROXY object: repo is null -> NPE
    }
}
```

The call reaches the proxy subclass, which inherited `transfer` but never had its fields set. You get a `NullPointerException` that seems impossible.

### Kotlin note

Kotlin classes and methods are **final by default**. Spring projects use the `kotlin-spring` (all-open) compiler plugin to open classes annotated with `@Component`, `@Transactional`, etc.

### Rules to follow

- Put AOP annotations on **public, non-final** methods.
- Do not make Spring beans with aspects `final` (records can be beans, but cannot be CGLIB-proxied: use an interface if they need AOP).
- Call advised methods **from another bean** (Q28).
- If you need interception of private or final methods, use **AspectJ weaving**.

## Q31. What happens when one `@Bean` method calls another? How can `@Configuration(proxyBeanMethods = false)` change the behavior?

### Default (`proxyBeanMethods = true`, "full" mode)

Spring creates a **CGLIB subclass** of the `@Configuration` class. It overrides every `@Bean` method: the override first checks the container and returns the **existing** bean if there is one.

```java
@Configuration
class AppConfig {
    @Bean Clock clock() { return Clock.systemUTC(); }
    @Bean TokenService tokens() { return new TokenService(clock()); }   // same Clock bean
    @Bean AuditService audit() { return new AuditService(clock()); }    // same Clock bean
}
```

### With `proxyBeanMethods = false` ("lite" mode)

No subclass. `clock()` is a **plain Java method call** and creates a **new** `Clock` each time: three clocks (one bean plus two unmanaged objects). The unmanaged ones get **no** lifecycle callbacks, no AOP, and are invisible to the container.

```text
full mode:   tokens() -> clock() -> [CGLIB: container has "clock"? yes] -> same instance
lite mode:   tokens() -> clock() -> new Clock                            -> extra instance
```

For a `DataSource` this would mean extra connection pools: a real production problem.

### Why use `proxyBeanMethods = false` at all

- **Faster startup** and less memory: no CGLIB subclass to generate.
- Required or preferred for **GraalVM native images**.
- The configuration class (and its methods) can be `final`.

### The rule that makes both modes safe: inject via parameters

```java
@Configuration(proxyBeanMethods = false)
class AppConfig {
    @Bean Clock clock() { return Clock.systemUTC(); }
    @Bean TokenService tokens(Clock clock) { return new TokenService(clock); }
    @Bean AuditService audit(Clock clock) { return new AuditService(clock); }
}
```

Spring Boot's own auto-configuration classes all use `proxyBeanMethods = false` with parameter injection. Do the same in your code.

## Q32. What causes circular dependencies? How does the injection style affect detection and resolution?

### What causes them

Bean A needs B, and B (directly or through others) needs A.

```text
OrderService -> PaymentService -> OrderService
```

The root cause is usually a **design problem**: two classes with tangled responsibilities, or a "callback" relationship expressed as a mutual dependency.

### Injection style and behaviour

| Style | What Spring can do |
|---|---|
| **Constructor injection on both** | Cannot create A without B and B without A. **Always fails** with `BeanCurrentlyInCreationException`. |
| **Setter or field injection** (at least one side) | Spring can create A, expose an **early reference** (three-level singleton cache, Q16), create B with that early A, then finish A. Works technically, if circular references are allowed. |
| **Prototype beans in a cycle** | Always fails (no caching of early references for prototypes). |

### Spring Boot's default since 2.6

```properties
spring.main.allow-circular-references=false     # default
```

Boot **fails at startup even for field/setter cycles**, printing the cycle:

```text
The dependencies of some of the beans in the application context form a cycle:
┌─────┐
|  orderService
↑     ↓
|  paymentService
└─────┘
```

You can set it to `true` to restore the old behaviour, but that hides the design problem.

### Early references and AOP: a subtle problem

If A is proxied (for example `@Transactional`) and B received an **early reference** to the raw A, B may end up holding a **non-proxied** A. Spring tries to create the early proxy, and fails with `BeanCurrentlyInCreationException: ... has been injected into other beans ... in its raw version` when it cannot guarantee consistency. This is one reason cycles are now forbidden by default.

### Fixing cycles properly

```text
Before: OrderService <-> PaymentService
After:  OrderService -> PricingCalculator <- PaymentService
```

1. **Extract the shared logic** into a third bean that both use (shown above).
2. **Use events** for the "call back" direction: PaymentService publishes `PaymentCompleted`; OrderService listens. No dependency from Payment to Order.
3. **Merge** the two classes if they are really one responsibility.
4. As a last resort: `@Lazy` on one constructor parameter (injects a proxy, breaking the creation-time cycle) or `ObjectProvider`. This hides the cycle rather than removing it.

## Q33. Why can `@Lazy` allow startup to succeed but move a failure to the first use of a bean?

### The idea in one line

Startup is where Spring **creates beans and finds problems**. A lazy bean is not created at startup, so its problems (missing dependency, bad configuration, failing `@PostConstruct`, unreachable external system) are discovered **only when the first request touches it**.

### Example

```java
@Service
@Lazy
public class FxRateClient {
    // property missing in prod
    public FxRateClient(@Value("${fx.api-key}") String apiKey) {
        ...
    }
}

@RestController
class PriceController {
    PriceController(@Lazy FxRateClient fx) { this.fx = fx; }  // a proxy, not resolved yet
}
```

```text
Deploy:       context starts fine, health check green, rollout completes
10:42 first   GET /prices -> proxy resolves FxRateClient -> property missing
request:      -> BeanCreationException -> HTTP 500 for real users
```

With eager initialisation, the deployment itself would have failed, and the rollout would have stopped on the first pod.

### Why `@Lazy` hides cycles too

`@Lazy` on an injection point injects a **proxy**, so the dependency is not needed during creation. A circular dependency "disappears" at startup, but the tangled design stays, and errors move to runtime.

### When lazy is acceptable

- Expensive beans used rarely (an admin report engine), where a slow first call is acceptable.
- Local development, tests and serverless cold starts (`spring.main.lazy-initialization=true`).

### How a lead mitigates the risk

- Keep production **eager** by default.
- If using lazy beans, **warm them up** in a readiness check or an `ApplicationReadyEvent` listener, so failures appear before the pod receives traffic.
- Validate configuration eagerly with `@ConfigurationProperties` + `@Validated`, even for lazy beans.
- Test the startup path in CI with the production profile.

## Q34. How does Spring's application-event mechanism work? How do you publish and listen for an event?

### The idea in one line

A bean **publishes** an event object through `ApplicationEventPublisher`; Spring's **event multicaster** finds all matching **listeners** and calls them (by default, **synchronously in the publisher's thread**).

### Publishing

```java
public record OrderPlaced(Long orderId, String customerEmail, BigDecimal total) {}

@Service
public class OrderService {
    private final ApplicationEventPublisher events;
    private final OrderRepository repo;

    public OrderService(ApplicationEventPublisher events, OrderRepository repo) {
        this.events = events;
        this.repo = repo;
    }

    @Transactional
    public Order place(Order order) {
        Order saved = repo.save(order);
        events.publishEvent(
                new OrderPlaced(saved.getId(), saved.getEmail(), saved.getTotal()));
        return saved;
    }
}
```

Since Spring 4.2, any object can be an event (no need to extend `ApplicationEvent`).

### Listening

```java
@Component
class OrderListeners {

    @EventListener
    void audit(OrderPlaced e) { auditLog.record("ORDER_PLACED", e.orderId()); }

    @EventListener(condition = "#e.total > 10000")          // SpEL filter
    void flagLargeOrder(OrderPlaced e) { riskTeam.review(e.orderId()); }

    @Order(1)
    @EventListener
    void first(OrderPlaced e) { ... }                        // ordering between listeners

    @EventListener
    InvoiceRequested chain(OrderPlaced e) {                  // returning an object
        return new InvoiceRequested(e.orderId());            // publishes it as a new event
    }

    @Async
    @EventListener
    void sendEmail(OrderPlaced e) { mailer.send(e.customerEmail()); }   // other thread

    @TransactionalEventListener                              // after commit (Q36)
    void publishToKafka(OrderPlaced e) { kafka.send("orders", e); }
}
```

### How it works inside

```text
publishEvent(event)
   -> ApplicationEventMulticaster (SimpleApplicationEventMulticaster)
        -> finds listeners whose parameter type matches (generics supported)
        -> for each: invoke (same thread, unless a TaskExecutor is configured
                     on the multicaster or the listener is @Async)
```

`@EventListener` methods are registered by `EventListenerMethodProcessor` as `ApplicationListener` adapters at startup.

### Built-in events worth knowing

`ContextRefreshedEvent`, `ContextClosedEvent`, and in Spring Boot: `ApplicationStartedEvent`, **`ApplicationReadyEvent`** (good for warm-up work), `ApplicationFailedEvent`, `AvailabilityChangeEvent` (liveness/readiness).

### Limits

In-process events are **not durable**: if the JVM crashes, queued or in-flight events are lost, and other services cannot see them. Use a broker (Kafka) with an outbox for cross-service or must-not-lose events.

## Q35. What happens when an application-event listener throws an exception? How does synchronous versus asynchronous execution affect the outcome?

### Synchronous listeners (the default)

The listener runs **inside** `publishEvent()`, in the publisher's thread. An exception:

1. **Propagates to the publisher**: `publishEvent()` throws.
2. **Stops the remaining listeners**: listeners after the failing one are **not called**.
3. If the publisher is inside a `@Transactional` method and does not catch it, the **transaction rolls back**: the order is not saved because an audit listener failed.

```text
place() [transaction]
   save order
   publishEvent(OrderPlaced)
       listener 1: audit      OK
       listener 2: loyalty    throws RuntimeException
       listener 3: analytics  NEVER CALLED
   <- exception propagates -> transaction ROLLS BACK -> order lost
```

### Asynchronous listeners (`@Async`, or a multicaster with a `TaskExecutor`)

- `publishEvent()` returns immediately; listeners run on other threads.
- An exception **does not reach the publisher** and does not roll anything back.
- With `@Async void` methods, the exception goes to the `AsyncUncaughtExceptionHandler` (by default it is **just logged**). Without configuration, failures are easy to miss.
- Listeners run **outside** the publisher's transaction. They may run **before the transaction commits**, and then read data that is not yet visible (or never will be, if it rolls back). Combine with `@TransactionalEventListener` to run after commit.

### Comparison

| | Synchronous `@EventListener` | `@Async @EventListener` | `@TransactionalEventListener` (AFTER_COMMIT) |
|---|---|---|---|
| Thread | Publisher's | Executor thread | Publisher's (after commit), unless also `@Async` |
| Exception reaches publisher | **Yes** | No | No (the transaction is already committed; the exception is logged) |
| Can roll back publisher's transaction | **Yes** | No | No |
| Later listeners still run | **No** | Yes (independent) | Each is invoked; failures logged |
| Sees committed data | Same transaction | Not guaranteed | **Yes** |

### Designing for failures

- Decide per listener: **must** this succeed for the business operation to succeed? If yes, it is part of the operation: call it directly or keep it synchronous. If no, make it asynchronous and after-commit.
- Wrap optional synchronous listeners in try/catch, or set an `ErrorHandler` on `SimpleApplicationEventMulticaster` (`setErrorHandler(TaskUtils.LOG_AND_SUPPRESS_ERROR_HANDLER)`), which logs and continues to the next listener.
- Configure an `AsyncUncaughtExceptionHandler` that logs with context and increments a metric.
- For listeners that must eventually succeed (emails, integrations), use **retries**, idempotency, and a durable queue (outbox + Kafka) instead of in-memory events.

# Part 3: Advanced — Lifecycle Interactions and Troubleshooting

## Q36. When would you use `@EventListener` versus `@TransactionalEventListener`?

### The idea in one line

- `@EventListener` runs **immediately** when the event is published, inside the publisher's transaction (if any).
- `@TransactionalEventListener` **waits for the publisher's transaction to finish** and runs in a chosen phase, by default **after a successful commit**.

### Phases of `@TransactionalEventListener`

| Phase | Runs | Typical use |
|---|---|---|
| `AFTER_COMMIT` (default) | After a successful commit | Send emails, publish to Kafka, call other services, evict caches |
| `AFTER_ROLLBACK` | After a rollback | Alert, record a failed attempt |
| `AFTER_COMPLETION` | After commit **or** rollback | Clean up, release resources |
| `BEFORE_COMMIT` | Just before commit, still inside the transaction | Last validations, writing related data in the **same** transaction |

### Choosing

| Use `@EventListener` when | Use `@TransactionalEventListener` when |
|---|---|
| The reaction is **part of the same unit of work** and must roll back with it (writing an audit row in the same transaction) | The reaction must happen **only if the data was really saved** |
| There is no transaction | You talk to the **outside world** (email, Kafka, HTTP, cache) |
| A failure in the listener **should** fail the operation | A listener failure must **not** undo the operation |

### Example

```java
@Component
class OrderEvents {

    @EventListener  // same transaction: rolls back together
    void writeAudit(OrderPlaced e) {
        auditRepository.save(AuditEntry.of("ORDER_PLACED", e.orderId()));
    }

    @TransactionalEventListener                      // AFTER_COMMIT
    void notifyCustomer(OrderPlaced e) {
        mailer.sendConfirmation(e.orderId());        // never for an order that rolled back
    }
}
```

### Important details

- **No transaction active → the listener is not called at all** (silently), unless you set `@TransactionalEventListener(fallbackExecution = true)`.
- In `AFTER_COMMIT`, the original transaction is finished. If the listener writes to the database, it needs its **own** transaction: `@Transactional(propagation = Propagation.REQUIRES_NEW)`. Since Spring 6.1, Spring **rejects** a `@Transactional` transactional event listener unless it uses `REQUIRES_NEW` or `NOT_SUPPORTED`, to prevent writes that are never committed.
- Exceptions in after-commit listeners do **not** affect the committed transaction; they are logged. Plan retries yourself.
- **Not durable:** if the JVM crashes after commit but before the listener runs, the reaction is lost. For must-happen side effects, use the **transactional outbox**: write an outbox row in the same transaction, and publish from it afterwards.
- Spring Modulith offers `@ApplicationModuleListener` (async + after commit + its own transaction) and an **event publication registry** that persists events until listeners complete.

## Q37. An event is published inside a transaction that later rolls back. How would ordinary listeners and `AFTER_COMMIT` listeners behave differently?

### Scenario

```java
@Transactional
public void placeOrder(Order o) {
    repo.save(o);
    events.publishEvent(new OrderPlaced(o.getId()));   // published here
    inventory.reserve(o);                              // throws OutOfStockException
}                                                      // -> transaction rolls back
```

### Timeline

```text
t1  BEGIN transaction
t2  INSERT order
t3  publishEvent(OrderPlaced)
       @EventListener (sync)  -> runs NOW, inside the transaction
       @Async @EventListener  -> starts NOW on another thread
       @TransactionalEventListener(AFTER_COMMIT)    -> registered, waiting
       @TransactionalEventListener(AFTER_ROLLBACK)  -> registered, waiting
t4  reserve() throws
t5  ROLLBACK
       AFTER_COMMIT listener   -> NEVER runs
       AFTER_ROLLBACK listener -> runs now
```

### Outcomes

| Listener type | Runs? | Effect |
|---|---|---|
| Synchronous `@EventListener` writing to the DB | Yes, at t3 | Its writes are in the same transaction, so they are **rolled back too**. Consistent. |
| Synchronous `@EventListener` sending an email | Yes, at t3 | **Email sent for an order that does not exist.** Cannot be undone. |
| `@Async @EventListener` | Yes, on another thread | Same problem, plus it may read the order **before** commit and not find it (or find it if isolation allows dirty reads, which it normally does not) |
| `@TransactionalEventListener` (AFTER_COMMIT) | **No** | Correct: nothing happens for a failed order |
| `@TransactionalEventListener(phase = AFTER_ROLLBACK)` | Yes | Good place to record "order failed" metrics or alerts |

### The lesson

Side effects that **cannot be rolled back** (email, SMS, HTTP calls, Kafka messages, cache updates) belong in **AFTER_COMMIT** listeners (or an outbox). Ordinary listeners are only safe for work that is part of the same transaction.

## Q38. What happens when a bean throws an exception during `@PostConstruct`?

### What happens

1. The exception is wrapped in a **`BeanCreationException`** ("Invocation of init method failed") naming the bean.
2. The bean is **not** put into the container.
3. Any bean that depends on it also fails to be created.
4. For a singleton created at startup, **context refresh fails**. Spring **destroys the singletons already created** (calling their `@PreDestroy` methods), closes the context, and rethrows.
5. Spring Boot: the application **does not start**. A **failure analyzer** prints a readable "APPLICATION FAILED TO START" report; the process exits with a non-zero code. In Kubernetes, the pod crash-loops and the rollout stalls, so **the old version keeps serving**.
6. For **lazy** or **prototype** beans, the same exception appears at the **first `getBean()` / first use**, inside a request.

```text
refresh()
  create beans A, B (ok)
  create C -> @PostConstruct throws IllegalStateException
     -> BeanCreationException: Error creating bean 'c': Invocation of init method failed
  destroy B, A (their @PreDestroy runs)
  context closed -> SpringApplication reports failure -> exit code 1
```

### Is failing fast good?

Usually **yes**: a misconfigured service should not start. But design `@PostConstruct` carefully:

| Do | Avoid |
|---|---|
| Validate configuration and throw a **clear message** | Calling slow or flaky **external systems** without timeouts |
| Build in-memory structures from local data | Long work that delays startup and probes |
| Fail fast on truly required resources | Swallowing exceptions and leaving a half-initialised bean |

### Better places for risky startup work

- An `ApplicationReadyEvent` listener or `SmartLifecycle.start()` for warm-ups that may retry.
- A **readiness** check that stays "not ready" until a dependency is reachable (Q45, Q47), rather than crashing.
- Lazy loading with retries and a circuit breaker for optional dependencies.

## Q39. What happens when a `BeanFactoryPostProcessor` fails during context initialization?

### What happens

`BeanFactoryPostProcessor`s run in `invokeBeanFactoryPostProcessors()`, **very early** in `refresh()`, before any normal bean exists.

```text
refresh()
  prepareRefresh, obtainFreshBeanFactory, prepareBeanFactory
  invokeBeanFactoryPostProcessors   <-- failure here
  (never reached: registerBeanPostProcessors, singletons, web server)
```

1. The exception propagates out of `refresh()` (often as `BeanDefinitionStoreException`, `BeanCreationException`, or the original exception).
2. The few objects created so far (other post-processors) are destroyed; the context is marked inactive.
3. The application fails to start. **No regular beans were ever created**, so `@PostConstruct` and `@PreDestroy` of your services never run.

### Common real causes

| Cause | Typical message |
|---|---|
| Unresolvable placeholder in a bean definition (`${db.url}` missing) | `Could not resolve placeholder 'db.url'` |
| `ConfigurationClassPostProcessor` (the biggest BFPP) cannot parse a configuration: missing class on the classpath in an `@Import`, invalid `@ComponentScan`, conflicting bean names | `BeanDefinitionStoreException`, `ConflictingBeanDefinitionException`, `ClassNotFoundException` |
| A custom BFPP or `BeanDefinitionRegistryPostProcessor` with a bug | The original exception |
| A BFPP calling `getBean()` and triggering early bean creation that fails | `BeanCreationException` with a surprising, early stack trace |

### How to investigate

- Read the **first "Caused by"** at the bottom of the stack trace: it names the configuration class or placeholder.
- Run with `--debug` to see the **condition evaluation report** and which configuration classes were processed.
- Check classpath changes (dependency upgrades) when the failure mentions `@Import` or missing classes.
- Keep custom BFPPs small, `static`, free of `getBean()` calls, and well-tested.

## Q40. Changing bean initialization order appears to fix a production issue. How would you identify the underlying dependency or lifecycle problem?

### Why "it works after reordering" is a warning sign

Spring creates beans in an order derived from **dependencies** and **registration order**. Registration order can change when someone adds a class, renames a package, upgrades a library, or changes classpath order. If correctness depends on it, the bug will come back. The real problem is usually a **hidden dependency** Spring does not know about.

### Typical hidden dependencies

| Pattern | Example |
|---|---|
| **Static state** filled by one bean and read by another | `ConfigHolder.CONFIG` set in a `@PostConstruct`, read by another bean's constructor |
| Work in a constructor or `@PostConstruct` that uses **another bean via the context** (`ctx.getBean`) or a static lookup | A cache warm-up that needs a client not yet created |
| **Side effects** at startup: database migrations, schema creation, registering with a registry | A bean reads tables before Flyway has migrated them |
| Listeners or schedulers **starting too early** | A Kafka consumer starts before the cache it writes to is loaded |
| **Post-processor timing** | A bean created early by a `BeanPostProcessor` dependency misses AOP proxying |
| Event listeners registered after the event | Listening to an event that fires during startup |

### How to investigate

1. **Reproduce deterministically:** start with different orderings or with `spring.main.lazy-initialization=true` (changes order drastically) to make the hidden dependency fail reliably.
2. **Log creation order:** `logging.level.org.springframework.beans.factory.support.DefaultListableBeanFactory=DEBUG`, or a small `BeanPostProcessor` logging bean names and timing (Q20). Spring Boot's `ApplicationStartup` (`BufferingApplicationStartup` + `/actuator/startup`) records each bean's creation step and timing.
3. **Search for indirect access:** `ApplicationContext.getBean`, `static` mutable fields, `ApplicationContextAware` helpers, `@DependsOn` already in the code.
4. **Look at what was "fixed":** which two beans moved relative to each other? The later one depends on something the earlier one does.

### Proper fixes (instead of relying on order)

| Hidden dependency | Fix |
|---|---|
| Bean B needs A to be ready | Inject A into B (constructor). Spring then orders them correctly |
| B needs A's **side effect**, not A itself (migrations) | `@DependsOn("flyway")`, or Boot's built-in ordering (`spring.flyway` initialises before JPA via `DatabaseInitializationDependencyConfigurer`) |
| Work must happen after **everything** is ready | `SmartInitializingSingleton`, `ApplicationReadyEvent`, or `SmartLifecycle` with phases |
| Consumers starting too early | `SmartLifecycle` phases, or `autoStartup=false` and start explicitly when ready |
| Static global state | Replace with an injected bean |

Then add a **test** that starts the context (and ideally with lazy-initialisation on) to prevent regressions.

## Q41. How do `ApplicationContextInitializer`, `BeanFactoryPostProcessor`, and `BeanPostProcessor` participate at different stages of startup?

### The timeline

```text
SpringApplication.run()
 1. create Environment (property sources, profiles)
 2. create ApplicationContext (empty)
 3. ApplicationContextInitializer.initialize(ctx)        <- BEFORE refresh, no beans
 4. load bean definitions from primary sources
 5. ctx.refresh():
      a. BeanDefinitionRegistryPostProcessors / BeanFactoryPostProcessors
                                                          <- definitions only
      b. register BeanPostProcessors
      c. create singletons; each passes through BeanPostProcessors
                                                          <- instances
      d. SmartInitializingSingleton, Lifecycle start (web server), ContextRefreshedEvent
 6. ApplicationStartedEvent, runners (CommandLineRunner), ApplicationReadyEvent
```

### Comparison

| | `ApplicationContextInitializer` | `BeanFactoryPostProcessor` | `BeanPostProcessor` |
|---|---|---|---|
| When | Before `refresh()` | Early in `refresh()`, before any bean | During every bean's creation |
| Works on | The context and its `Environment` | Bean **definitions** | Bean **instances** |
| Typical use | Add property sources (secrets from Vault), set active profiles, register custom scopes or early singletons | Resolve placeholders, register or modify definitions, process `@Configuration` | Inject annotations, wrap in proxies, validate beans |
| Registered via | `spring.factories` (`org.springframework.context.ApplicationContextInitializer`), `SpringApplication.addInitializers()`, `context.initializer.classes` | A `static` `@Bean`, or a `@Component` | A `@Bean` (preferably `static`) or `@Component` |
| Can use other beans? | No (none exist yet) | Should not | Carefully (creates them early) |

### Example: an initializer that adds a property source

```java
public class VaultSecretsInitializer
        implements ApplicationContextInitializer<ConfigurableApplicationContext> {

    @Override
    public void initialize(ConfigurableApplicationContext ctx) {
        Map<String, Object> secrets = VaultClient.fromEnv().read("secret/orders");
        ctx.getEnvironment().getPropertySources()
           .addFirst(new MapPropertySource("vault", secrets));     // highest precedence
    }
}
```

In Spring Boot, an `EnvironmentPostProcessor` (or the `spring.config.import` mechanism, for example `spring.config.import=vault://`) is usually the better hook for adding configuration, because it runs while the environment is being prepared and integrates with config data ordering.

## Q42. Why can declaring a `BeanFactoryPostProcessor` through a non-static `@Bean` method cause early initialization and interfere with dependency or property processing?

### The mechanism

BFPPs must be created **before** normal beans, and before `BeanPostProcessor`s are registered. To call a **non-static** `@Bean` method, Spring needs an **instance of the configuration class**, so it creates the configuration class **early**, before `AutowiredAnnotationBeanPostProcessor` and the other post-processors exist.

```java
@Configuration
public class AppConfig {

    @Value("${app.region}")                  // NOT injected: post-processors not ready yet
    private String region;

    @Autowired
    private DataSource dataSource;            // NOT injected: null

    @Bean                                     // non-static -> AppConfig created early
    public MyBeanFactoryPostProcessor myBfpp() {
        return new MyBeanFactoryPostProcessor(region);       // region is null
    }

    @Bean
    public ReportService reportService() {
        return new ReportService(dataSource);                // dataSource is null!
    }
}
```

### What goes wrong

- `@Autowired`, `@Value`, `@Resource` and `@PostConstruct` in that configuration class are **not processed**, because their post-processors did not exist when the instance was created.
- `${...}` values may stay unresolved, because the placeholder configurer is itself a BFPP and may not have run yet.
- Beans the configuration class pulls in early may **miss AOP proxying**.

Spring logs an INFO warning:

```text
@Bean method AppConfig.myBfpp is non-static and returns an object assignable to Spring's
BeanFactoryPostProcessor interface. This will result in a failure to process annotations
such as @Autowired, @Resource and @PostConstruct within the method's declaring
@Configuration class. Add the 'static' modifier to this method to avoid these container
lifecycle issues.
```

### The fix: make it `static`

```java
@Bean
public static MyBeanFactoryPostProcessor myBfpp() {     // no AppConfig instance needed
    return new MyBeanFactoryPostProcessor();
}
```

A static method can be called without creating the configuration class, so the class is created later, normally, with full annotation processing.

**Also:** a BFPP should not depend on property values through `@Value` in its declaring class. Read properties through `Environment` (implement `EnvironmentAware`) or bind them with `Binder` (Boot) inside the post-processor. The same `static` rule applies to `BeanPostProcessor` `@Bean` methods.

## Q43. A custom `BeanPostProcessor` replaces a bean with a new object, and previously working AOP behavior disappears. How would you investigate?

### Likely cause

AOP proxies are created by a `BeanPostProcessor` too: `AnnotationAwareAspectJAutoProxyCreator`, in `postProcessAfterInitialization`. Bean post-processors form a **chain**: each receives what the previous one returned.

```text
raw bean -> ... -> AutoProxyCreator: returns PROXY(raw) -> YourBPP: returns new Object()
                                                         (proxy thrown away!)
```

If your processor runs **after** the proxy creator and returns a **new object** (instead of wrapping or returning the given one), the proxy is discarded, and so are transactions, caching, security and async.

The other variant: your processor runs **before** the proxy creator and returns an object of a **different class**, so pointcuts based on the original class (for example `@within(Service)`) no longer match.

### Investigation steps

1. **Check what is injected:** `AopUtils.isAopProxy(bean)` and `bean.getClass()` at the injection point. A plain class name means no proxy.
2. **List post-processors and their order:** `((AbstractBeanFactory) ctx.getAutowireCapableBeanFactory()).getBeanPostProcessors()` prints them in order; or debug `PostProcessorRegistrationDelegate`. Note which implement `PriorityOrdered` / `Ordered`. The auto-proxy creator is registered with high precedence among `Ordered` processors.
3. **Read your processor's code:** does it `return new X(...)`, or copy fields into a new instance? Does it check the type with `bean instanceof MyClass` (which fails on JDK proxies) and then build a replacement?
4. **Enable debug logging:** `org.springframework.aop=DEBUG` shows which beans get proxies ("Creating implicit proxy for bean...").
5. **Reproduce in a small test:** a context with the bean, the aspect and your processor; assert `AopUtils.isAopProxy`.

### Fixes

- **Do not replace beans; modify or wrap them.** Return the same instance after configuring it, or wrap it in a delegate that keeps the original (proxy) inside:

```java
@Override
public Object postProcessAfterInitialization(Object bean, String name) {
    if (bean instanceof PaymentGateway gateway) {
        return new MeteredPaymentGateway(gateway, meterRegistry);   // wraps the PROXY
    }
    return bean;
}
```

- If you must change the object, do it **before** proxying (`postProcessBeforeInitialization`, or an order ahead of the auto-proxy creator), and keep the same type so pointcuts still match.
- For "wrap every X" requirements, prefer writing an **aspect** or using `ProxyFactory` with an `Advisor`, so Spring's proxy machinery handles stacking correctly.
- Use `SmartInstantiationAwareBeanPostProcessor.getEarlyBeanReference` consistently if you wrap beans that may be involved in circular references.

## Q44. A custom `FactoryBean` produces an object whose methods are not receiving expected advice. How would you investigate its creation and proxying?

### How proxying works with a `FactoryBean`

Two objects are involved:

- The **factory** (`&myClient`), which is a normal bean and passes through the post-processors.
- The **product** (`myClient`), returned by `getObject()`. For products, Spring calls **only** `postProcessAfterInitialization` (through `postProcessObjectFromFactoryBean`). It does **not** run dependency injection, `@PostConstruct`, or `postProcessBeforeInitialization` on the product.

So auto-proxying **can** apply to the product, but several things can stop it.

### Investigation checklist

1. **Is the injected object a proxy?** `AopUtils.isAopProxy(client)`, `client.getClass()`.
2. **What type does the pointcut expect?** Pointcuts like `@within(org.springframework.stereotype.Service)` or `execution(* com.shop.service..*(..))` match on the **product's class**. A product created by `new SomeLibraryClient()` in another package, without the annotation, simply does not match.
3. **Is the method interceptable?** If the product is a `final` class, has `final` methods, or the advice is on a method not exposed by its interface while a JDK proxy is used (Q29, Q30).
4. **Does `getObjectType()` return the right type?** If it returns `null` or a too-general type, type-based matching and injection can behave unexpectedly, and the factory may be initialised early just to discover the type.
5. **Is the product cached?** `isSingleton() = true` means Spring caches **one** product (and post-processes it once). `false` means a new, separately post-processed product on each request. Check which object you are looking at.
6. **Is the advice on the factory instead of the product?** Annotations on the `FactoryBean` class affect the factory, not what it produces.
7. **Self-invocation inside the product** (Q28) bypasses the proxy as usual.
8. **Early creation:** a factory needed by a post-processor or a `getBean()` during startup may be created before the auto-proxy creator is registered ("not eligible for getting processed by all BeanPostProcessors" in the logs).

### Example of the most common case

```java
public class PartnerClientFactoryBean implements FactoryBean<PartnerClient> {
    public PartnerClient getObject() { return new PartnerClient(url, timeout); }
    public Class<?> getObjectType() { return PartnerClient.class; }
}

// Aspect expects annotated beans:
@Around("@within(com.shop.Monitored)")  // PartnerClient is a library class: no @Monitored
```

### Fixes

- Write a pointcut that matches the **product's real type** (`execution(* com.partner.PartnerClient.*(..))` or `bean(partnerClient)`).
- Have the `FactoryBean` return an **already-advised** product with `ProxyFactory`:

```java
public PartnerClient getObject() {
    ProxyFactory pf = new ProxyFactory(new PartnerClient(url, timeout));
    pf.addAdvice(new MonitoringInterceptor(meterRegistry));
    pf.setProxyTargetClass(true);
    return (PartnerClient) pf.getProxy();
}
```

- Or replace the `FactoryBean` with a `@Bean` method and wrap the client explicitly (often clearer).

## Q45. How does `SmartInitializingSingleton` relate to application startup? Why might expensive work there delay readiness?

### What it is

```java
public interface SmartInitializingSingleton {
    void afterSingletonsInstantiated();
}
```

Spring calls it **once**, at the end of `preInstantiateSingletons()`, after **all** non-lazy singletons have been created and initialised. It is the right hook for "do something once every bean exists", for example scanning all beans for a custom annotation.

Spring uses it internally: `EventListenerMethodProcessor` registers `@EventListener` methods there, and `ScheduledAnnotationBeanPostProcessor` finishes scheduling setup around this stage.

### Where it sits

```text
refresh()
  ... create all non-lazy singletons
  SmartInitializingSingleton.afterSingletonsInstantiated()   <- runs on the main thread
  finishRefresh():
      SmartLifecycle.start()   <- embedded web server starts accepting connections
      ContextRefreshedEvent
SpringApplication: ApplicationStartedEvent -> runners -> ApplicationReadyEvent
                   (readiness state -> ACCEPTING_TRAFFIC)
```

### Why expensive work there delays readiness

It runs **synchronously on the startup thread**, **before** the web server starts and before readiness becomes `ACCEPTING_TRAFFIC`. Loading a 2 GB cache there means:

- Kubernetes **startup and liveness probes** may fail and **restart the pod** before it ever finishes.
- Rolling deployments become slow.
- Nothing else in startup can proceed meanwhile.

### Better options for heavy work

| Need | Option |
|---|---|
| Must finish before taking traffic, may take a while | Do it after the server starts, but keep **readiness = REFUSING_TRAFFIC** until done (publish `AvailabilityChangeEvent`), with a generous **startup probe** |
| Can happen in the background | `ApplicationReadyEvent` listener that starts async work; serve degraded results until ready |
| Must start and stop with the context, in phases | `SmartLifecycle` with a `getPhase()` and a graceful `stop()` |
| Should never block startup | Lazy loading with caching (first-use cost) |

Measure first: `BufferingApplicationStartup` + `/actuator/startup` shows how long each step and bean took.

## Q46. A developer creates `new MyService()` and finds that dependency injection and AOP annotations do not take effect. Explain the cause and possible corrections.

### Cause

Spring features are applied **by the container** to objects it creates:

- **Injection** is done by `AutowiredAnnotationBeanPostProcessor` during bean creation.
- **AOP** (`@Transactional`, `@Async`, `@Cacheable`) works by returning a **proxy** instead of the raw object.
- **Lifecycle callbacks** (`@PostConstruct`) are called by the container.

`new MyService()` bypasses all of this. Annotations are just metadata; nobody reads them. The object has `null` fields and no proxy.

```java
MyService s = new MyService();
s.process();   // NullPointerException on an @Autowired field, no transaction, no async
```

### Corrections (best first)

**1. Let Spring create it, and inject it where it is needed**

```java
@Service
public class Caller {
    private final MyService myService;
    public Caller(MyService myService) { this.myService = myService; }
}
```

**2. Need a new instance each time? Use `ObjectProvider` with prototype scope (Q26)**

```java
private final ObjectProvider<MyService> services;
MyService s = services.getObject();            // fully managed, with proxies
```

**3. Need runtime arguments? Use a factory bean that is itself managed**

```java
@Component
class ReportJobFactory {
    private final ReportRepository repo;          // injected into the factory
    ReportJob create(LocalDate day) { return new ReportJob(day, repo); }   // plain object
}
```

The created object gets its dependencies from the factory explicitly. If it also needs `@Transactional`, put the transactional logic in a managed bean that the job calls.

**4. Object created by a framework you do not control** (JPA entity listeners, a library instantiating your class): use `AutowireCapableBeanFactory`:

```java
beanFactory.autowireBean(obj);                                 // injects @Autowired fields
Object ready = beanFactory.initializeBean(obj, "myService");  // callbacks + post-processors
```

`initializeBean` returns the possibly **proxied** object, so use the returned reference. Many frameworks have Spring integration for this already (Hibernate uses `SpringBeanContainer` for entity listeners and converters).

**5. `@Configurable` with AspectJ weaving:** makes even `new` objects injectable through load-time weaving. Powerful but adds build complexity; rarely worth it today.

### Remember this

**If you want Spring features, let Spring create the object.** If you write `new`, you take full responsibility for its dependencies and get none of the annotations.

## Q47. A request reaches code that depends on a bean that has not finished initializing. How would you investigate lazy initialization, lifecycle coordination, and readiness?

### How can this happen at all?

The container normally hands out only **fully initialised** beans. A request seeing a "not ready" component usually means one of these:

| Cause | Example |
|---|---|
| **Readiness too early** | The bean is technically initialised, but its **real work** (cache load, connection) runs asynchronously and is not finished when traffic arrives |
| **Lazy bean** | First request triggers creation; creation is slow or fails (Q33) |
| **Background threads started in a constructor or `@PostConstruct`** | A thread uses the half-built object or other beans before the context is ready |
| **Message consumers or schedulers start before dependencies are ready** | A Kafka listener starts in an early `SmartLifecycle` phase and calls a service whose cache is still empty |
| **Early references in circular dependencies** | A bean received a reference to another bean **before** its initialisation finished |
| **Static access** | Code reads a static field set by a bean's `@PostConstruct`, before that bean is created |

### Investigation steps

1. **Get the exact timing:** log timestamps for "context refreshed", "web server started", `ApplicationReadyEvent`, the readiness state change, and the failing request. Did the request arrive before readiness?
2. **Check the probes:** is Kubernetes readiness pointed at `/actuator/health/readiness`? Or at a generic port check that passes as soon as Tomcat listens?
3. **Check for lazy beans:** `spring.main.lazy-initialization`, `@Lazy` on the bean or injection point.
4. **Check lifecycle phases:** which `SmartLifecycle` components (listeners, schedulers) start in which phase? Consumers should start **after** the things they depend on.
5. **Check startup threads:** search for threads or executors started in constructors / `@PostConstruct`.
6. **Use `/actuator/startup`** to see when each bean finished.

### Coordinating readiness properly (Spring Boot)

```java
@Component
class CatalogWarmup {
    private final CatalogCache cache;
    private final ApplicationEventPublisher events;

    @EventListener(ApplicationReadyEvent.class)
    void warmUp() {
        AvailabilityChangeEvent.publish(events, this, ReadinessState.REFUSING_TRAFFIC);
        cache.loadAll();                                         // may take a while
        AvailabilityChangeEvent.publish(events, this, ReadinessState.ACCEPTING_TRAFFIC);
    }
}
```

```properties
management.endpoint.health.probes.enabled=true      # on by default in Kubernetes
management.endpoint.health.group.readiness.include=readinessState,db,catalogCache
```

- **Liveness** should not depend on external systems (otherwise Kubernetes restarts healthy pods during a database blip).
- **Readiness** reflects "can serve requests now": include critical dependencies and warm-up state.
- **Startup probe** with a longer timeout for slow starts.
- Start consumers explicitly when ready (`autoStartup = false` on `@KafkaListener`, then `registry.getListenerContainer(id).start()`).

## Q48. Implement method-level timing or logging using AOP. Explain how you select the intercepted methods and preserve return values and exception behavior.

### Step 1: choose how methods are selected

| Selection style | Pointcut | When |
|---|---|---|
| **Opt-in annotation** (recommended) | `@annotation(com.shop.Timed)` | Only methods someone marked; explicit and predictable |
| By layer | `within(com.shop..*) && @within(org.springframework.stereotype.Service)` | All service methods |
| By package/signature | `execution(public * com.shop.orders..*(..))` | Everything in a module |
| By bean name | `bean(*Service)` | Spring-specific |

### Step 2: the annotation

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Timed {
    String value() default "";             // metric name; defaults to Class.method
    long warnAboveMs() default 500;
}
```

### Step 3: the aspect

```java
@Aspect
@Component
public class TimingAspect {
    private static final Logger log = LoggerFactory.getLogger(TimingAspect.class);
    private final MeterRegistry meters;

    public TimingAspect(MeterRegistry meters) { this.meters = meters; }

    @Around("@annotation(timed)")                          // binds the annotation instance
    public Object time(ProceedingJoinPoint pjp, Timed timed) throws Throwable {
        String name = timed.value().isEmpty()
                ? pjp.getSignature().getDeclaringType().getSimpleName() + "."
                  + pjp.getSignature().getName()
                : timed.value();
        long start = System.nanoTime();
        String outcome = "success";
        try {
            return pjp.proceed();                          // 1. return value passed through
        } catch (Throwable t) {
            outcome = t.getClass().getSimpleName();
            throw t;                                       // 2. SAME exception rethrown
        } finally {
            long nanos = System.nanoTime() - start;
            meters.timer("method.time", "method", name, "outcome", outcome)
                  .record(nanos, TimeUnit.NANOSECONDS);
            long ms = TimeUnit.NANOSECONDS.toMillis(nanos);
            if (ms > timed.warnAboveMs()) {
                // no argument values logged
                log.warn("{} took {} ms ({})", name, ms, outcome);
            }
        }
    }
}
```

```java
@Service
public class QuoteService {
    @Timed(warnAboveMs = 200)
    public Quote quote(QuoteRequest r) { ... }
}
```

### How behaviour is preserved

| Concern | How |
|---|---|
| **Return value** | `return pjp.proceed();` returns exactly what the method returned (including `null`) |
| **Exceptions** | Catch `Throwable`, record, and **rethrow the same object**. Never wrap or swallow, so callers and `@Transactional` rollback rules see the original exception |
| **Arguments** | Call `proceed()` with no arguments, so the originals are used unchanged |
| **Timing always recorded** | `finally` block |
| **Checked exceptions** | The advice signature declares `throws Throwable`; Spring rethrows checked exceptions correctly |
| **Async return types** | For `CompletableFuture` / `Mono`, the method returns immediately: measure completion with `whenComplete` / `doFinally` instead of `finally` |

### Things to remember

- **Self-invocation** and **private/final** methods are not intercepted (Q28, Q30).
- **Ordering with other aspects:** add `@Order` to decide whether timing includes the transaction (timing outside `@Transactional` includes commit time).
- **Don't log arguments** blindly: they may contain personal data or secrets.
- **Keep metric tags low-cardinality:** method name and outcome, not user IDs.
- **Micrometer already offers this:** `@Timed` with `TimedAspect`, and `@Observed` with `ObservedAspect` (metrics + traces). In production, prefer those; the custom aspect above shows how they work.

## Q49. When would you deliberately keep an object outside Spring's dependency-injection container?

### Rule of thumb

**Beans are for long-lived, shared services and infrastructure.** Objects that represent **data** or **one operation** should usually be plain Java objects.

### Keep these outside the container

| Kind of object | Why | Example |
|---|---|---|
| **Domain entities and value objects** | Many instances, created from data, have identity; containers are for services | `Order`, `Money`, `Address` (JPA entities are managed by Hibernate, not Spring) |
| **DTOs, records, commands, events** | Pure data, created per request | `PlaceOrderRequest`, `OrderPlaced` |
| **Per-operation helpers with state** | One instance per task; no Spring features needed | A `CsvWriter` for one export, a `StringBuilder`-like accumulator |
| **Pure functions / utilities** | No dependencies, no configuration | `TaxMath.roundHalfEven(...)` as a static method or a plain `new` |
| **Domain logic you want framework-free** | Keeps the core testable and portable (hexagonal architecture) | A `PricingEngine` constructed in a `@Bean` method but written without Spring annotations |
| **Objects with runtime-specific parameters** | Need values only known at call time | `new ReportJob(day, repo)` from a managed factory |
| **Very hot, short-lived objects** | Container overhead (proxies, lookups) is wasted | Objects created millions of times per second |

### The "plain class, wired by a `@Bean`" middle ground

```java
// framework-free domain service
public class PricingEngine {
    private final TaxPolicy taxPolicy;
    public PricingEngine(TaxPolicy taxPolicy) { this.taxPolicy = taxPolicy; }
    public Money price(Cart cart) { ... }
}

@Configuration
class DomainConfig {
    @Bean
    PricingEngine pricingEngine(TaxPolicy taxPolicy) {     // Spring manages it,
        return new PricingEngine(taxPolicy);  // but the class does not know Spring
    }
}
```

### When the object should be a bean

- It needs **other beans** injected, or configuration properties.
- It needs **AOP**: transactions, caching, security, async.
- It should be **shared** (a client with a connection pool, a cache).
- It has a **lifecycle** (start/stop, resources to close).
- You want to **replace** it in tests through the container.

### Remember this

**Services are beans; data is not.** Keeping entities, DTOs and per-operation objects outside the container keeps the design simple and fast.

## Q50. Within one application, inventory updates, payment handling, and invoice generation need to collaborate. How would you use dependency injection, events, and AOP while keeping business flow understandable and failures observable?

### The idea in one line

Use **direct, injected calls** for steps that must succeed together, **after-commit events** for follow-up work, and **AOP** only for cross-cutting concerns, so that the main business flow is readable in one place and every failure is visible.

### Step 1: Clarify requirements

- Placing an order must **reserve inventory** and **take payment**; either both succeed or the order fails.
- The **invoice** is generated after a successful order; it can be slightly delayed and retried.
- Failures must be **observable**: logs with an order ID, metrics, traces, and a way to find stuck work.
- All three are modules in **one** Spring Boot application (a modular monolith).

### Step 2: Estimate scale

- Say 50 orders per second at peak; invoice PDFs take ~300 ms each.
- **What this tells us:** invoice generation must not run inside the order request (it would add 300 ms and tie up threads). Inventory and payment are on the critical path.

### Step 3: High-level design

```text
OrderController
     |
OrderPlacementService  (@Transactional, orchestrates: the readable business flow)
     |-- InventoryService.reserve(...)        direct call (must succeed)
     |-- PaymentService.charge(...)           direct call (must succeed; idempotent)
     |-- publish OrderPlaced                  event
              |
   @TransactionalEventListener(AFTER_COMMIT) + @Async
              |
     InvoiceListener -> InvoiceService.generate(...)   retries, dead-letter, metrics

Cross-cutting (AOP): @Transactional, @Timed/@Observed, @Retryable on the invoice step
Observability: correlation ID (MDC), Micrometer metrics, tracing spans, outbox status table
```

### Step 4: Deep dive

**Rule 1: the main flow uses explicit, injected calls**

```java
@Service
public class OrderPlacementService {
    private final InventoryService inventory;
    private final PaymentService payments;
    private final OrderRepository orders;
    private final ApplicationEventPublisher events;

    // constructor injection: every collaborator is visible here

    @Transactional
    @Observed(name = "order.place")                       // metrics + trace span via AOP
    public OrderId place(PlaceOrder cmd) {
        Order order = orders.save(Order.create(cmd));
        // throws -> whole transaction rolls back
        inventory.reserve(order.id(), cmd.items());
        PaymentRef ref = payments.charge(order.id(), cmd.payment(), order.total());
        order.markPaid(ref);
        events.publishEvent(new OrderPlaced(order.id()));  // follow-up work
        return order.id();
    }
}
```

Anyone reading `place()` sees the **whole critical path** in order. Hiding "reserve inventory" inside an event listener would make the flow invisible and its failure semantics unclear.

**Rule 2: follow-up work uses events, after commit, asynchronously**

```java
@Component
class InvoiceListener {
    private final InvoiceService invoices;

    @Async("invoiceExecutor")
    @TransactionalEventListener                            // only for committed orders
    public void on(OrderPlaced e) {
        invoices.generate(e.orderId());
    }
}

@Service
class InvoiceService {
    @Retryable(retryFor = TransientException.class, maxAttempts = 3,
               backoff = @Backoff(delay = 2000, multiplier = 2))
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void generate(OrderId id) { ... }

    @Recover
    void giveUp(TransientException e, OrderId id) {
        failedInvoices.record(id, e);                      // visible, replayable
    }
}
```

Note that `InvoiceListener` calls `InvoiceService` as a **separate bean**, so `@Retryable` and `@Transactional` apply (no self-invocation).

**Rule 3: AOP only for cross-cutting concerns**

| Use AOP for | Do not use AOP for |
|---|---|
| Transactions, metrics, tracing, retries, security checks, auditing "who called what" | Business steps ("after payment, reserve inventory" hidden in an aspect) |

Business rules in aspects are invisible when reading the code and hard to test.

**Rule 4: make failures observable**

- **Correlation:** a filter puts the order or request ID into the MDC; propagate it to async threads with a `TaskDecorator` (Micrometer context propagation does this for traces).
- **Metrics:** `order.place` timer with an `outcome` tag; `invoice.generate` success/failure counters; a gauge of failed invoices waiting.
- **Tracing:** one trace shows the request, the payment call and, linked, the async invoice work.
- **Durability for important follow-ups:** in-memory events are lost on a crash. Use an **outbox/event publication table** (Spring Modulith's event publication registry does this) and a job that re-publishes incomplete events. Alert when entries are older than N minutes.
- **Health:** a custom health indicator or alert for "invoices failing for more than 5 minutes".

**Payment and the database transaction**

The payment call is an external call inside `@Transactional` above. That keeps the example readable, but it holds a database connection during the network call, and a rollback after a successful charge needs a **refund**. In a high-volume system, split it: save the order as `PENDING` and commit, charge payment with an idempotency key, then confirm in a second short transaction (or run a saga with compensation, as in Category 8, Q41).

### Step 5: Trade-offs and bottlenecks

| Choice | Benefit | Cost |
|---|---|---|
| Direct calls for the critical path | Readable, clear failure semantics | Tighter coupling between modules |
| Events for invoicing | Decoupled, fast response, independent retries | Eventual consistency; needs observability and durability |
| `@Async` executor for invoices | Order requests stay fast | Bounded queue needed; decide what happens when it is full (back-pressure) |
| AOP for metrics/retries/transactions | No boilerplate | Proxy rules (self-invocation, final methods) must be understood by the team |

Enforce module boundaries (Spring Modulith's `ApplicationModules.verify()` or ArchUnit), so inventory, payment and invoicing do not reach into each other's internals.

### Before/after: how an answer sounds

**Before**

> "Everything talks through events, and aspects handle the extra steps."

**After**

> "The critical path, reserve then pay, is explicit in one transactional service with injected collaborators. Invoicing reacts to an OrderPlaced event after commit, asynchronously, with retries and a recorded failure path. AOP is limited to transactions, metrics, tracing and retries. A correlation ID, metrics and an outbox table make every failure visible and recoverable."

### Remember this

**Calls for what must happen together, events for what happens next, aspects for what happens everywhere.**

### Quick self-check

Invoice generation starts failing because the PDF service is down. What does the customer see, and how does the team find out?

*(Answer: Customers still place orders successfully, because invoicing runs after commit and asynchronously. Retries run, then failed invoices are recorded; the failure counter and the "invoices waiting" gauge trigger an alert, and the recorded failures are replayed when the PDF service recovers.)*
