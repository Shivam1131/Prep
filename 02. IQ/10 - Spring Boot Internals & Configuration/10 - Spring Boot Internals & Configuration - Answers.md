# Java Interview Answers

**Category 10: Spring Boot Internals & Configuration (50 Questions)**

# Questions

This set has **50 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic — Spring Boot fundamentals

**Q1.** How does Spring Boot differ from the Spring Framework?

**Q2.** What does “convention over configuration” mean in Spring Boot?

**Q3.** How does Spring Boot reduce the need for manual and XML-based configuration?

**Q4.** What is a Spring Boot starter, and what problem does it solve?

**Q5.** Which annotations does `@SpringBootApplication` combine, and what does each contribute?

**Q6.** How do `application.properties` and `application.yml` differ? When might you prefer one format?

**Q7.** What is externalized configuration, and why is it useful?

**Q8.** What are Spring profiles? How would you use them for development, testing, and production?

**Q9.** What is an executable or “fat” JAR? How does it differ from an ordinary JAR?

**Q10.** What is an embedded web server, and how does it simplify application deployment?

**Q11.** How does Spring Boot manage dependency versions without requiring a version for every dependency?

**Q12.** What is `CommandLineRunner`, and when would you use it?

**Q13.** What is Spring Boot Actuator, and what capabilities does it provide?

**Q14.** How does Spring Boot configure logging?

**Q15.** How do `@Value` and `@ConfigurationProperties` differ?

## Intermediate — startup, auto-configuration, and property resolution

**Q16.** Walk through what happens after `SpringApplication.run()` is called.

**Q17.** What happens when you add `spring-boot-starter-web` to an application?

**Q18.** How does Spring Boot decide which auto-configurations to apply? What role do conditional annotations play?

**Q19.** How has auto-configuration discovery changed across Spring Boot versions, and where does `SpringFactoriesLoader` fit?

**Q20.** How does `@EnableAutoConfiguration` differ from `@Import`?

**Q21.** How can you exclude an auto-configuration, and what consequences should you consider?

**Q22.** What happens when you define your own bean for a component that Spring Boot would otherwise auto-configure?

**Q23.** How does Spring Boot decide whether and how to configure a `DataSource`?

**Q24.** How are configuration files, environment variables, system properties, and command-line arguments combined?

**Q25.** What happens when `application.properties` and `application.yml` both exist in the same location?

**Q26.** How is the effective server port determined when several configuration sources specify different values?

**Q27.** How are profile-specific configuration files loaded? What happens when multiple profiles are active?

**Q28.** How would you bind a nested configuration structure to a Java object?

**Q29.** How would you validate required configuration and provide sensible defaults for optional values?

**Q30.** Why might logging levels or output destinations differ between local and production environments?

**Q31.** How would you decide which Actuator endpoints to expose and how to restrict access?

**Q32.** How would you implement and manage feature toggles safely?

**Q33.** What is configuration hot reload? Which settings can realistically change without restarting the application?

**Q34.** How does Spring Boot detect, configure, and start an embedded server such as Tomcat?

**Q35.** An application repeatedly attempts database connections during startup. How would you identify which component is responsible and configure its behavior?

## Advanced — conflicting configuration, diagnosis, and upgrades

**Q36.** How does Spring Boot determine auto-configuration ordering? How does that differ from bean initialization order?

**Q37.** Two auto-configurations attempt to provide the same component under overlapping conditions. How would you investigate the outcome?

**Q38.** Replacing an auto-configured bean causes metrics or health checks to disappear. How would you identify which supporting configuration was affected?

**Q39.** A property is present, but `@Value` does not inject the expected value. What would you check?

**Q40.** A `@ConfigurationProperties` object contains defaults or missing values instead of the expected configuration. How would you investigate registration, binding, naming, and validation?

**Q41.** You edit `application.properties`, but production behavior does not change. How would you trace the effective property value and its source?

**Q42.** An application unexpectedly uses development settings in production. How would you investigate profile activation and configuration precedence?

**Q43.** An application runs correctly from an IDE but fails as an executable JAR. How would you investigate packaging, dependencies, resources, and class loading?

**Q44.** Startup time increases from 15 seconds to several minutes. How would you identify expensive initialization and verify an improvement?

**Q45.** Startup succeeds, but the first request fails because an external dependency is unavailable. How would you design startup checks and readiness behavior?

**Q46.** How would you choose a Spring Boot major version for an existing application, considering compatibility, support, dependencies, and migration effort?

**Q47.** What would you investigate when migrating from Spring Boot 2 to Spring Boot 3, including Java requirements and Jakarta-related changes?

**Q48.** What would you verify when migrating from Spring Boot 3 to Spring Boot 4, particularly around dependency compatibility, serialization, and configuration modules?

**Q49.** How would you migrate an application’s tracing setup when its existing Spring Cloud Sleuth integration is no longer appropriate for the target Spring Boot version?

**Q50.** How would you plan, test, and roll out a Spring Boot upgrade while detecting configuration regressions and preserving a rollback path?

---

# Part 1: Basic — Spring Boot Fundamentals

Versions used in this file: answers apply to **Spring Boot 3.x** (Spring Framework 6, Java 17+, `jakarta.*`) and **Spring Boot 4.x** (Spring Framework 7, released November 2025). Where the two differ, both are named. Spring Boot 2.x is mentioned only where it helps explain history or migration.

## Q1. How does Spring Boot differ from the Spring Framework?

### The idea in one line

The **Spring Framework** gives you the building blocks (container, dependency injection, MVC, transactions, data access). **Spring Boot** is an opinionated layer on top that **assembles and configures** those blocks for you, so you get a running, production-ready application with very little setup.

### Comparison

| Topic | Spring Framework | Spring Boot |
|---|---|---|
| What it is | The core libraries | A way to build and run Spring applications quickly |
| Configuration | You declare beans yourself (`DataSource`, `DispatcherServlet`, `ObjectMapper`, transaction manager) | **Auto-configuration** creates sensible beans based on the classpath and properties |
| Dependencies | You choose and align every library version | **Starters** + a managed **BOM** of tested versions |
| Server | Build a WAR, deploy to an external Tomcat | **Embedded server**, run with `java -jar` |
| Settings | Your own property loading | **Externalized configuration** with a clear precedence order, profiles, type-safe binding |
| Production features | Build yourself | **Actuator**: health, metrics, info, loggers, probes |
| Packaging | Ordinary JAR or WAR | **Executable (fat) JAR**, container images (`bootBuildImage`) |

### Example: a REST endpoint

**Plain Spring Framework** needs a `web.xml` or `WebApplicationInitializer`, a `DispatcherServlet` registration, `@EnableWebMvc`, a JSON converter, a WAR file and an external server.

**Spring Boot:**

```java
@SpringBootApplication
public class ShopApplication {
    public static void main(String[] args) {
        SpringApplication.run(ShopApplication.class, args);
    }
}

@RestController
class HelloController {
    @GetMapping("/hello")
    String hello() { return "hello"; }
}
```

Add `spring-boot-starter-web` (Boot 4: `spring-boot-starter-webmvc`), run `java -jar shop.jar`, and the endpoint works.

### Important point for interviews

Spring Boot **does not replace** Spring. Everything it creates is a normal Spring bean, and you can **override any of it** by declaring your own bean or setting a property. Boot is "Spring with good defaults", not a different framework.

## Q2. What does "convention over configuration" mean in Spring Boot?

### Meaning

The framework assumes **sensible defaults** for common choices. You write configuration **only where your needs differ** from the default.

### Examples of Spring Boot conventions

| Convention | Default | Override when needed |
|---|---|---|
| Component scanning | Scans the package of the `@SpringBootApplication` class and its sub-packages | `scanBasePackages` |
| Server port | `8080` | `server.port=9090` |
| Configuration file | `application.properties` / `application.yml` on the classpath | `spring.config.location`, extra files |
| Static web content | `/static`, `/public`, `/resources`, `/META-INF/resources` | `spring.web.resources.static-locations` |
| JSON | Jackson, with a pre-configured `ObjectMapper` (Boot 4: Jackson 3 `JsonMapper`) | `spring.jackson.*` properties or your own bean |
| Connection pool | HikariCP | `spring.datasource.type` |
| Logging | Logback, INFO level, console output | `logging.level.*`, `logback-spring.xml` |
| Embedded DB | H2 in memory if it is on the classpath and no URL is set | `spring.datasource.url` |
| Templates | `src/main/resources/templates` | `spring.thymeleaf.prefix` |

### Why it matters

- **New services start quickly** and look the same across teams, so people can move between projects easily.
- **Less code to maintain**: no boilerplate configuration classes.
- The risk is **hidden behaviour**: a lead should know how to see which defaults were applied (`--debug` condition report, `/actuator/conditions`, `/actuator/configprops`).

## Q3. How does Spring Boot reduce the need for manual and XML-based configuration?

Four mechanisms work together:

| Mechanism | What it replaces |
|---|---|
| **Auto-configuration** | Hand-written `@Bean` methods (or XML `<bean>` entries) for `DataSource`, `EntityManagerFactory`, `DispatcherServlet`, `ObjectMapper`, `KafkaTemplate`, etc. |
| **Starters** | Long, hand-aligned dependency lists |
| **Externalized, type-safe properties** | XML placeholders and custom property loaders |
| **Java configuration + component scanning** (from Spring Framework) | XML bean definitions |

### Before (Spring XML)

```xml
<bean id="dataSource" class="com.zaxxer.hikari.HikariDataSource">
    <property name="jdbcUrl" value="${db.url}"/>
    <property name="username" value="${db.user}"/>
    <property name="password" value="${db.password}"/>
</bean>
<bean id="transactionManager"
      class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
    <property name="dataSource" ref="dataSource"/>
</bean>
<tx:annotation-driven/>
<context:component-scan base-package="com.shop"/>
```

### After (Spring Boot)

```properties
spring.datasource.url=jdbc:postgresql://db:5432/shop
spring.datasource.username=shop
spring.datasource.password=${DB_PASSWORD}
```

The `DataSource`, transaction manager and transaction support are created by auto-configuration.

### Can you still use XML?

Yes: `@ImportResource("classpath:legacy-context.xml")`. Useful during a gradual migration of an old application. New code should use Java configuration.

## Q4. What is a Spring Boot starter, and what problem does it solve?

### What it is

A **starter** is a dependency descriptor (a small POM with almost no code) that pulls in **everything needed for one capability**, with versions known to work together. It usually also brings the matching auto-configuration.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```

This one dependency brings Spring Data JPA, Hibernate, the JDBC layer, HikariCP, transaction support and the related auto-configuration.

### The problem it solves

Without starters, a team must:

- Know **which libraries** a feature needs.
- Pick **compatible versions** of each (Hibernate vs Spring Data vs Jakarta Persistence).
- Repeat this in every service, and keep it aligned on every upgrade.

Starters plus the Boot BOM turn this into **one line**.

### Common starters

| Starter | Brings |
|---|---|
| `spring-boot-starter-web` (Boot 4: `spring-boot-starter-webmvc`) | Spring MVC, embedded Tomcat, Jackson |
| `spring-boot-starter-webflux` | Reactive web, Reactor Netty |
| `spring-boot-starter-data-jpa` | JPA, Hibernate, HikariCP |
| `spring-boot-starter-security` | Spring Security |
| `spring-boot-starter-actuator` | Health, metrics, management endpoints |
| `spring-boot-starter-validation` | Jakarta Bean Validation (Hibernate Validator) |
| `spring-boot-starter-test` | JUnit 5, AssertJ, Mockito, Spring Test |

### Spring Boot 4 change

Boot 4 split the large `spring-boot-autoconfigure` jar into **smaller, technology-specific modules**, and some starters were renamed (for example `spring-boot-starter-webmvc`) with **per-technology test starters** (for example `spring-boot-starter-webmvc-test`). Deprecated "classic" starters exist as a short-term bridge during migration (see Q48).

### Custom starters

Platform teams often build an internal starter (`acme-spring-boot-starter-observability`) that adds company defaults: logging format, tracing, security headers. It contains an auto-configuration module plus a starter POM, and is a strong way to standardise many services.

## Q5. Which annotations does `@SpringBootApplication` combine, and what does each contribute?

```java
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan(excludeFilters = { ... })
public @interface SpringBootApplication { }
```

| Annotation | What it contributes |
|---|---|
| `@SpringBootConfiguration` | Marks the class as a `@Configuration` (it can declare `@Bean` methods). It is also how **tests find the main configuration**: `@SpringBootTest` searches up the package tree for it |
| `@EnableAutoConfiguration` | Imports the **auto-configuration** classes listed by all jars on the classpath, filtered by their conditions |
| `@ComponentScan` | Scans the **class's package and its sub-packages** for `@Component`, `@Service`, `@Repository`, `@Controller`, `@Configuration`. Its default filters skip other auto-configuration classes and test-only configurations |

### Useful attributes

```java
@SpringBootApplication(
    scanBasePackages = "com.shop",
    exclude = DataSourceAutoConfiguration.class)
public class ShopApplication { }
```

### Practical advice

- **Put the main class in the root package** (`com.shop`), never in the default package. Otherwise scanning either misses classes or scans the whole classpath.
- If you split the three annotations, remember that tests rely on `@SpringBootConfiguration` being found.

## Q6. How do `application.properties` and `application.yml` differ? When might you prefer one format?

Both are loaded the same way, end up as entries in the `Environment`, and bind to the same objects. The differences are **syntax and tooling**.

### Same configuration in both formats

```properties
server.port=8081
spring.datasource.url=jdbc:postgresql://db:5432/shop
spring.datasource.hikari.maximum-pool-size=20
shop.allowed-origins[0]=https://shop.com
shop.allowed-origins[1]=https://admin.shop.com
```

```yaml
server:
  port: 8081
spring:
  datasource:
    url: jdbc:postgresql://db:5432/shop
    hikari:
      maximum-pool-size: 20
shop:
  allowed-origins:
    - https://shop.com
    - https://admin.shop.com
```

### Comparison

| Point | `.properties` | `.yml` |
|---|---|---|
| Structure | Flat keys, repeated prefixes | Hierarchical, easy to read for deep trees and lists |
| Errors | Hard to make indentation mistakes | **Indentation errors** silently create wrong keys |
| Multiple documents in one file | Supported with `#---` (since Boot 2.4) | Native `---` separator |
| `@PropertySource` | Supported | **Not supported** by default |
| Typing surprises | Everything is a string | YAML may interpret values: `on`/`off`/`yes`/`no` become booleans, `010` may be read as octal, `1.10` becomes `1.1`. Quote such values |
| Same location, both present | `.properties` **wins** for the same key (Q25) | |

### When to prefer which

- **YAML** for large, nested configurations (many datasources, lists of routes) and when the team already uses YAML for Kubernetes.
- **Properties** for small services, when you use `@PropertySource`, or when you want to avoid indentation and type surprises.
- Most importantly: **pick one per project**. Mixing both causes confusion about which value wins.

## Q7. What is externalized configuration, and why is it useful?

### Meaning

Settings live **outside the code**, so the **same build artifact** can run in every environment with different values.

```text
same shop.jar
   + dev:  SPRING_DATASOURCE_URL=jdbc:postgresql://localhost/shop
   + prod: SPRING_DATASOURCE_URL=jdbc:postgresql://prod-db/shop  (from a Secret)
```

### Sources Spring Boot reads (summary)

- `application.properties` / `.yml` inside and outside the JAR, plus profile-specific files.
- **Environment variables** (`SERVER_PORT`, `SPRING_DATASOURCE_URL`).
- **Java system properties** (`-Dserver.port=9090`).
- **Command-line arguments** (`--server.port=9090`).
- `SPRING_APPLICATION_JSON`.
- **Config trees** (`spring.config.import=configtree:/etc/config/`), ideal for Kubernetes Secrets mounted as files.
- Imports from other systems (`spring.config.import=optional:configserver:` for Spring Cloud Config, Vault, AWS Parameter Store through integrations).

The full precedence order is in Q24.

### Why it is useful

| Benefit | Explanation |
|---|---|
| **Build once, deploy many** | The JAR that was tested is the one that goes to production |
| **Security** | Passwords and keys come from a secret store, not from Git |
| **Operations without rebuilds** | Change a timeout or pool size by changing configuration |
| **Twelve-Factor App** practice | Configuration in the environment, code in the artifact |

### Lead-level advice

- Keep **defaults in `application.yml`**, and only **differences** in environment-specific sources.
- **Never commit secrets.** Use config trees or a secret manager.
- Make every important setting **visible**: `@ConfigurationProperties` + validation (Q29), and `/actuator/env` with sanitised values for diagnosis.

## Q8. What are Spring profiles? How would you use them for development, testing, and production?

### Meaning

A **profile** is a named group of configuration and beans that is active only in certain environments.

### Two things profiles control

**1. Which properties apply**

```text
application.yml              common defaults
application-dev.yml          local database, debug logging
application-test.yml         test containers, fast timeouts
application-prod.yml         production-only settings (no secrets)
```

**2. Which beans exist**

```java
@Configuration
class PaymentConfig {
    @Bean
    @Profile("dev")
    PaymentGateway fakeGateway() { return new FakePaymentGateway(); }

    @Bean
    @Profile("!dev")
    PaymentGateway realGateway(PaymentProperties p) { return new StripeGateway(p); }
}
```

### Activating profiles

```bash
java -jar shop.jar --spring.profiles.active=prod
SPRING_PROFILES_ACTIVE=prod java -jar shop.jar
```

In tests: `@ActiveProfiles("test")`. If nothing is set, the `default` profile is active (`application-default.yml`, change with `spring.profiles.default`).

### A sensible setup

| Environment | Profile | Typical contents |
|---|---|---|
| Developer machine | `dev` | Local or Docker database, DevTools, verbose logs, fake external services |
| Automated tests | `test` | Testcontainers, random ports, no schedulers |
| Staging / production | `prod` (or `staging`) | JSON logs, strict Actuator exposure; real values come from environment variables and secrets |

### Good practices

- **Production configuration should not depend on remembering a profile.** Make safe settings the default, and put developer conveniences in `dev`. Then a missing profile fails safe (see Q42).
- Avoid **one profile per customer or per feature**. That leads to an explosion of combinations; use properties or feature flags instead.
- Use **profile groups** for combinations: `spring.profiles.group.prod=prod-db,prod-observability`.
- Don't put **secrets** in profile files committed to Git.

## Q9. What is an executable or "fat" JAR? How does it differ from an ordinary JAR?

### Ordinary JAR

Contains **only your compiled classes and resources**. To run it, you must put every dependency on the classpath yourself:

```bash
java -cp shop.jar:lib/spring-core.jar:lib/jackson.jar:... com.shop.ShopApplication
```

### Spring Boot executable JAR

Contains **your code, all dependency JARs, and a launcher**, so one command runs it:

```bash
java -jar shop.jar
```

### Inside a Boot JAR

```text
shop.jar
 |-- META-INF/MANIFEST.MF
 |      Main-Class:  org.springframework.boot.loader.launch.JarLauncher   (Boot 3.2+)
 |      Start-Class: com.shop.ShopApplication
 |-- org/springframework/boot/loader/...     the launcher classes
 |-- BOOT-INF/classes/                       your classes and application.yml
 |-- BOOT-INF/lib/                           dependency JARs, kept as nested JARs
 |-- BOOT-INF/classpath.idx                  classpath order
 |-- BOOT-INF/layers.idx                     layers for container images
```

### How it runs

1. The JVM starts `JarLauncher` (the `Main-Class`).
2. The launcher creates a class loader that can read **JARs nested inside the JAR** (standard Java cannot do this).
3. It calls your `Start-Class` `main` method.

### Differences that matter in practice

| Point | Ordinary JAR | Boot fat JAR |
|---|---|---|
| Dependencies | External | Nested inside |
| Run | `java -cp ...` | `java -jar` |
| Size | Small | Larger (tens of MB) |
| Resources | Plain files | Inside a JAR: read with `getResourceAsStream` / `Resource`, **not** `new File(...)` (see Q43) |
| As a library | Can be used as a dependency | **Cannot** be used as a library by other projects (classes are under `BOOT-INF/classes`) |

### Version notes

- **Boot 3.2** introduced a rewritten loader; the launcher class moved to `org.springframework.boot.loader.launch.JarLauncher`. Scripts that referenced the old class name need updating.
- **Boot 3.3+**: `java -Djarmode=tools -jar shop.jar extract` unpacks the JAR (useful for faster startup and Class Data Sharing). The older `layertools` mode is deprecated.
- For container images, use **layered JARs** (dependencies in a separate layer that changes rarely) or `mvn spring-boot:build-image` (Buildpacks).

## Q10. What is an embedded web server, and how does it simplify application deployment?

### Meaning

The web server (Tomcat, Jetty, or Netty for WebFlux) is a **library inside your application**, started by your `main` method, instead of a separate installed server that you deploy a WAR file into.

```text
Traditional:   [ Tomcat installed on server ] <- deploy shop.war
Spring Boot:   java -jar shop.jar  ->  the app starts its own Tomcat on port 8080
```

### How it simplifies deployment

| Before | With an embedded server |
|---|---|
| Install and patch Tomcat on every machine | Server version comes from the build, same everywhere |
| Server configuration (`server.xml`) separate from the app | Configured with `server.*` properties in the app |
| Several WARs share one server and its JVM | **One process per service**, isolated |
| "Works on my machine" differences between server versions | Same artifact from laptop to production |
| Hard to containerise | `FROM eclipse-temurin:21-jre` + `java -jar` |

### Choosing the server

| Server | Default for | Notes |
|---|---|---|
| **Tomcat** | `spring-boot-starter-web` / `-webmvc` | Most common |
| **Jetty** | Exclude Tomcat, add `spring-boot-starter-jetty` | |
| **Undertow** | Boot 2.x and 3.x | **Removed in Boot 4**, because it has no Servlet 6.1 release |
| **Reactor Netty** | WebFlux | Non-blocking |

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jetty</artifactId>
</dependency>
```

### Still need a WAR?

Supported: extend `SpringBootServletInitializer` and package as `war`. Use it only when an organisation requires a shared application server.

## Q11. How does Spring Boot manage dependency versions without requiring a version for every dependency?

### Mechanism: a managed BOM

Spring Boot publishes `spring-boot-dependencies`, a **Bill of Materials** that lists tested versions for hundreds of libraries (Jackson, Hibernate, Netty, Micrometer, Kafka clients, Testcontainers, and so on).

**Maven, using the parent**

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.5.8</version>
</parent>

<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>   <!-- no version: comes from the BOM -->
</dependency>
```

**Maven, with your own corporate parent**

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.5.8</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

**Gradle**

```groovy
plugins {
    id 'org.springframework.boot' version '3.5.8'
    id 'io.spring.dependency-management' version '1.1.7'
}
// or, without the dependency-management plugin:
// implementation platform(SpringBootPlugin.BOM_COORDINATES)
```

(The version numbers above are examples; use the current patch release.)

### Overriding a single version (for a security fix)

```xml
<properties>
    <jackson-bom.version>2.19.2</jackson-bom.version>
</properties>
```

The property names are listed in the Boot reference documentation ("Dependency Versions"). Override only with a reason, and remove the override at the next Boot upgrade.

### Why this matters at lead level

- **One version number to upgrade**: change the Boot version, and all managed libraries move together, already tested together.
- **Fewer conflicts**: transitive dependencies are aligned.
- **Watch out:** libraries **not** in the BOM (internal libraries, some SDKs) still need explicit versions, and may pull in conflicting transitive versions. Check with `mvn dependency:tree` or `gradle dependencyInsight`.

## Q12. What is `CommandLineRunner`, and when would you use it?

### What it is

A callback that runs **once, after the application context has started**, just before the application is reported as ready.

```java
@Component
class AdminSeeder implements CommandLineRunner {
    private final UserRepository users;

    AdminSeeder(UserRepository users) { this.users = users; }

    @Override
    public void run(String... args) {
        if (users.count() == 0) {
            users.save(User.admin("admin@shop.com"));
        }
    }
}
```

`ApplicationRunner` is the same idea, but receives parsed `ApplicationArguments` (`--name=value` options and plain arguments).

### Where it runs in startup

```text
context refreshed -> web server started -> ApplicationStartedEvent
-> CommandLineRunner / ApplicationRunner beans (ordered with @Order)
-> ApplicationReadyEvent -> readiness ACCEPTING_TRAFFIC
```

### Good uses

- **Command-line tools and batch jobs** built with Boot (the runner is the program).
- One-off checks or **small seed data** in development.
- Printing helpful startup information.

### Be careful

| Risk | Why |
|---|---|
| **Slow work delays readiness** | The application is not "ready" until runners finish |
| **An exception stops the application** | Startup fails. This is good for a batch job, bad for a web service with optional work |
| **Runs on every instance** | With 10 pods, the seeding runs 10 times. Use database migrations (Flyway/Liquibase) or a lock (ShedLock) for one-time work |
| **Schema changes** | Use Flyway or Liquibase, not a runner |

For background warm-up in a web service, prefer an `ApplicationReadyEvent` listener with explicit readiness control (Category 9, Q47).

## Q13. What is Spring Boot Actuator, and what capabilities does it provide?

### What it is

Actuator adds **production management and monitoring** endpoints to the application. Add `spring-boot-starter-actuator`.

### Main endpoints

| Endpoint | Shows or does |
|---|---|
| `/actuator/health` | Up or down, with components (database, disk, Kafka, custom checks) |
| `/actuator/health/liveness`, `/readiness` | **Kubernetes probes** |
| `/actuator/metrics`, `/actuator/prometheus` | Micrometer metrics: JVM, HTTP, pools, custom |
| `/actuator/info` | Build version, Git commit, Java info |
| `/actuator/env`, `/actuator/configprops` | Effective properties and their sources (values sanitised) |
| `/actuator/conditions` | Which auto-configurations matched and why |
| `/actuator/beans` | All beans and their dependencies |
| `/actuator/loggers` | View and **change log levels at runtime** |
| `/actuator/mappings` | All request mappings |
| `/actuator/threaddump`, `/actuator/heapdump` | Diagnostics (sensitive) |
| `/actuator/startup` | Startup steps and timings (needs `BufferingApplicationStartup`) |
| `/actuator/scheduledtasks`, `/actuator/caches`, `/actuator/flyway` | Feature-specific details |

Plus **observability**: Micrometer metrics and Micrometer Tracing / OpenTelemetry integration, with exporters to Prometheus, OTLP and others.

### Defaults (Boot 3.x and 4.x)

- Only **`health`** is exposed over HTTP by default. Others must be exposed explicitly (Q31).
- Health details are hidden from unauthenticated users unless configured.
- Values in `env` and `configprops` are **masked by default** (Boot 3+: `show-values=never`).

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
  endpoint:
    health:
      probes:
        enabled: true
```

### Custom health indicator

```java
@Component
class PaymentGatewayHealth implements HealthIndicator {
    private final PaymentClient client;

    PaymentGatewayHealth(PaymentClient client) { this.client = client; }

    @Override
    public Health health() {
        return client.ping()
                ? Health.up().build()
                : Health.down().withDetail("gateway", "unreachable").build();
    }
}
```

Note: in Boot 4 the health API moved to its own module and package (`org.springframework.boot.health.contributor`). The idea is the same; imports change.

## Q14. How does Spring Boot configure logging?

### Defaults

- Uses **Commons Logging** API internally, with **Logback** as the default implementation (through `spring-boot-starter-logging`). SLF4J is the API your code uses.
- Logs to the **console** at **INFO** level, with a default pattern (time, level, PID, thread, logger, message).
- **No log file** unless you set `logging.file.name` or `logging.file.path`.

### Common settings

```yaml
logging:
  level:
    root: INFO
    com.shop: DEBUG
    org.hibernate.SQL: DEBUG
  file:
    name: /var/log/shop/app.log
  logback:
    rollingpolicy:
      max-file-size: 50MB
      max-history: 7
  structured:
    format:
      console: ecs        # Boot 3.4+: structured JSON logs (ecs, gelf, logstash)
```

### Log groups

```yaml
logging:
  group:
    web: org.springframework.web, org.springframework.http
  level:
    web: DEBUG
```

### Full control

Use `logback-spring.xml` (not `logback.xml`), so Boot can process it and you can use `<springProfile>` and `<springProperty>`:

```xml
<configuration>
    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>
    <springProfile name="dev">
        <include resource="org/springframework/boot/logging/logback/console-appender.xml"/>
        <root level="INFO"><appender-ref ref="CONSOLE"/></root>
    </springProfile>
    <springProfile name="prod">
        <!-- JSON appender for the log platform -->
    </springProfile>
</configuration>
```

### Other points

- Switch to **Log4j2** by excluding `spring-boot-starter-logging` and adding `spring-boot-starter-log4j2`.
- Change levels **at runtime** through `/actuator/loggers` (useful during an incident, no restart).
- With tracing, Boot adds **trace and span IDs** to log lines automatically (Micrometer Tracing), so logs and traces can be linked.

## Q15. How do `@Value` and `@ConfigurationProperties` differ?

### `@Value`: one value, injected directly

```java
@Service
class QuoteService {
    @Value("${shop.quote.timeout:2s}")
    private Duration timeout;
}
```

### `@ConfigurationProperties`: a typed group of settings

```java
@ConfigurationProperties(prefix = "shop.quote")
@Validated
public record QuoteProperties(
        @NotNull URI baseUrl,
        @DefaultValue("2s") Duration timeout,
        @DefaultValue("3") @Min(1) int retries) { }

@SpringBootApplication
@ConfigurationPropertiesScan
public class ShopApplication { }
```

```yaml
shop:
  quote:
    base-url: https://quotes.partner.com
    timeout: 1500ms
    retries: 5
```

### Comparison

| Feature | `@Value` | `@ConfigurationProperties` |
|---|---|---|
| Scope | Single value | Group of related values under a prefix |
| **Relaxed binding** (`base-url`, `baseUrl`, `SHOP_QUOTE_BASEURL`) | Limited (use the canonical kebab-case form in the placeholder) | Full |
| **Validation** (`@Validated` + Jakarta constraints) | No | Yes, fails at startup |
| Complex types: lists, maps, nested objects | Awkward | Natural |
| SpEL expressions (`#{...}`) | Yes | No |
| Metadata for IDE auto-complete | No | Yes (with `spring-boot-configuration-processor`) |
| Shown in `/actuator/configprops` | No | Yes |
| Immutable (records, constructor binding) | No | Yes |
| Testability | Need reflection or a context | Construct the record directly |

### Recommendation

- Use **`@ConfigurationProperties`** for anything beyond a single trivial value: it is typed, validated, documented and visible.
- Use **`@Value`** for a quick one-off value, or when you need a SpEL expression.
- Avoid spreading `@Value("${...}")` strings across many classes: they are hard to find, rename and validate.

# Part 2: Intermediate — Startup, Auto-configuration, and Property Resolution

## Q16. Walk through what happens after `SpringApplication.run()` is called.

### The big picture

```text
SpringApplication.run(ShopApplication.class, args)
 1. Create SpringApplication: detect app type, load initializers and listeners
 2. Start listeners                          -> ApplicationStartingEvent
 3. Prepare the Environment                  -> ApplicationEnvironmentPreparedEvent
      (config files, env vars, system props, args, profiles; EnvironmentPostProcessors)
 4. Print banner
 5. Create the ApplicationContext (servlet, reactive or plain)
 6. Prepare the context: apply initializers  -> ApplicationContextInitializedEvent
      register the main class as a source     -> ApplicationPreparedEvent
 7. refresh() the context  (the Spring Framework part)
      a. BeanFactoryPostProcessors: parse @Configuration, component scan,
         @EnableAutoConfiguration imports, evaluate conditions
      b. Register BeanPostProcessors
      c. onRefresh(): create and start the EMBEDDED WEB SERVER (it starts listening later)
      d. Instantiate all non-lazy singletons
      e. finishRefresh(): SmartLifecycle beans start (web server accepts connections)
                          -> ContextRefreshedEvent
 8. ApplicationStartedEvent        (liveness = CORRECT)
 9. Call CommandLineRunner / ApplicationRunner beans
10. ApplicationReadyEvent           (readiness = ACCEPTING_TRAFFIC)
    If anything fails: ApplicationFailedEvent, FailureAnalyzers print a helpful report
```

### Step details

**1. Creating `SpringApplication`**

- **Deduce the web application type**: `SERVLET` if Spring MVC and a servlet API are on the classpath, `REACTIVE` if only WebFlux, else `NONE`.
- Load `BootstrapRegistryInitializer`, `ApplicationContextInitializer` and `ApplicationListener` implementations listed in `META-INF/spring.factories` using `SpringFactoriesLoader`.
- Find the main class (for logging).

**3. Preparing the Environment**

- Adds property sources in precedence order (Q24): command-line arguments, `SPRING_APPLICATION_JSON`, system properties, environment variables, random values, then **config data** (`application.yml`, profile files, `spring.config.import`).
- Determines **active profiles**.
- Runs **`EnvironmentPostProcessor`** implementations (for example, decrypting values or adding a custom source).

**7. Refresh**

This is the normal Spring container lifecycle (Category 9, Q16). Boot adds:

- **Auto-configuration**: imported through `@EnableAutoConfiguration`, sorted, and filtered by `@Conditional...` checks.
- The **embedded server** is created in `onRefresh()` and begins accepting requests when the `WebServerStartStopLifecycle` starts near the end of refresh.

**9–10. Runners and readiness**

Runners run on the main thread. Only afterwards is the application **ready**; Kubernetes readiness probes then pass.

### Why a lead should know this

| Problem | Where to look |
|---|---|
| A property is not what you expect | Step 3: property sources and profiles |
| A bean you expected is missing | Step 7a: condition evaluation report (`--debug`) |
| Port already in use | Step 7c/7e |
| Slow startup | Step 7d (bean creation) and 9 (runners); `/actuator/startup` |
| Pod restarts during startup | Probes configured against steps 8–10 |

## Q17. What happens when you add `spring-boot-starter-web` to an application?

(In Boot 4 the preferred name is `spring-boot-starter-webmvc`; the old name still exists but is deprecated.)

### Dependencies it brings

- `spring-webmvc` and `spring-web`
- `spring-boot-starter-tomcat` (embedded Tomcat)
- `spring-boot-starter-json` (Jackson; Jackson 3 in Boot 4)
- `spring-boot-starter` (core, logging, YAML support)

### What auto-configuration then does

Because these classes are now on the classpath, conditions match and Boot configures:

| Auto-configuration | Creates |
|---|---|
| `ServletWebServerFactoryAutoConfiguration` | `TomcatServletWebServerFactory`, applies `server.*` properties |
| `DispatcherServletAutoConfiguration` | `DispatcherServlet`, registered at `/` |
| `WebMvcAutoConfiguration` | Message converters, static resource handling, content negotiation, `WebMvcConfigurer` support, formatters |
| `JacksonAutoConfiguration` | A configured `ObjectMapper` (Boot 4: `JsonMapper`), uses `spring.jackson.*` |
| `HttpEncodingAutoConfiguration` | UTF-8 character encoding filter |
| `ErrorMvcAutoConfiguration` | `/error` endpoint and the default error page / JSON |
| `MultipartAutoConfiguration` | File upload support |
| `ValidationAutoConfiguration` | Only if a validator (Hibernate Validator) is present, which needs `spring-boot-starter-validation` |
| `RestTemplateAutoConfiguration`, `RestClientAutoConfiguration` | `RestTemplateBuilder`, `RestClient.Builder` |

### Visible effect

- The application type becomes **SERVLET**.
- On startup: "Tomcat started on port 8080 (http)".
- `@RestController` methods are mapped and return JSON.

### Important detail

If you **also** add WebFlux, Boot still chooses **Servlet (MVC)** when both are present. Force reactive with `spring.main.web-application-type=reactive`.

## Q18. How does Spring Boot decide which auto-configurations to apply? What role do conditional annotations play?

### Two phases

**Phase 1: find the candidates**

`@EnableAutoConfiguration` imports `AutoConfigurationImportSelector`, which reads every
`META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` file on the classpath (Boot 2.7+; see Q19). That gives a list of a few hundred candidate classes.

**Phase 2: filter them with conditions**

Each auto-configuration class is guarded by **conditions**. Only those whose conditions match become active.

### Main conditional annotations

| Annotation | Matches when |
|---|---|
| `@ConditionalOnClass(DataSource.class)` | A class is on the classpath |
| `@ConditionalOnMissingClass` | A class is absent |
| `@ConditionalOnBean(DataSource.class)` | A bean of that type already exists |
| `@ConditionalOnMissingBean(ObjectMapper.class)` | **No such bean exists**: this is how user beans win |
| `@ConditionalOnProperty(prefix="shop.cache", name="enabled", havingValue="true")` | A property has a value |
| `@ConditionalOnBooleanProperty("shop.cache.enabled")` | Boot 3.5+: shorter form for boolean flags |
| `@ConditionalOnWebApplication(type = SERVLET)` | It is a servlet web app |
| `@ConditionalOnResource("classpath:banner.txt")` | A resource exists |
| `@ConditionalOnSingleCandidate(DataSource.class)` | Exactly one candidate (or one primary) |
| `@ConditionalOnExpression`, `@ConditionalOnJava`, `@ConditionalOnCloudPlatform`, `@ConditionalOnThreading` | Other environment checks |

### Example: a simplified auto-configuration

```java
@AutoConfiguration(after = DataSourceAutoConfiguration.class)
@ConditionalOnClass(JdbcTemplate.class)
@ConditionalOnSingleCandidate(DataSource.class)
@EnableConfigurationProperties(JdbcProperties.class)
public class JdbcTemplateAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean(JdbcOperations.class)
    JdbcTemplate jdbcTemplate(DataSource ds, JdbcProperties props) {
        JdbcTemplate t = new JdbcTemplate(ds);
        t.setQueryTimeout((int) props.getTemplate().getQueryTimeout().toSeconds());
        return t;
    }
}
```

Reads as: "If `JdbcTemplate` is on the classpath, and there is one `DataSource`, and the user has not defined their own `JdbcOperations`, create a `JdbcTemplate`."

### How the filtering is fast

- Class-level conditions (`@ConditionalOnClass`) are checked **early** using pre-computed metadata (`META-INF/spring-autoconfigure-metadata.properties`), **without loading** the classes, so most candidates are skipped cheaply.
- Bean conditions are evaluated later, when bean definitions are registered. That is why auto-configurations are processed **after** user configuration: so `@ConditionalOnMissingBean` can see user beans.

### Seeing the decisions

```bash
java -jar shop.jar --debug
```

prints the **Condition Evaluation Report**: "Positive matches", "Negative matches" (with the reason), "Exclusions". The same is available at `/actuator/conditions`.

## Q19. How has auto-configuration discovery changed across Spring Boot versions, and where does `SpringFactoriesLoader` fit?

### Timeline

| Version | How auto-configurations are listed |
|---|---|
| **Boot 1.x – 2.6** | In `META-INF/spring.factories` under the key `org.springframework.boot.autoconfigure.EnableAutoConfiguration`, read by `SpringFactoriesLoader` |
| **Boot 2.7** | New file `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` (one class per line) and the new `@AutoConfiguration` annotation. `spring.factories` still supported, deprecated for this use |
| **Boot 3.0+** | **Only** the `.imports` file. Auto-configurations listed in `spring.factories` are **ignored** |
| **Boot 4.0** | Same `.imports` mechanism. Boot's own auto-configurations are spread over many smaller modules, each with its own `.imports` file, and package names changed (for example `org.springframework.boot.jdbc.autoconfigure.DataSourceAutoConfiguration`) |

### The two formats

```properties
# Boot 2.6 and earlier: META-INF/spring.factories
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
  com.acme.observability.AcmeTracingAutoConfiguration,\
  com.acme.observability.AcmeLoggingAutoConfiguration
```

```text
# Boot 2.7+ (required in 3.x/4.x):
# META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
com.acme.observability.AcmeTracingAutoConfiguration
com.acme.observability.AcmeLoggingAutoConfiguration
```

```java
@AutoConfiguration(after = JacksonAutoConfiguration.class)   // replaces @Configuration
public class AcmeLoggingAutoConfiguration { ... }
```

### Where `SpringFactoriesLoader` still fits

`SpringFactoriesLoader` (in Spring Framework) is a general **service-loading mechanism** reading `META-INF/spring.factories`. Boot still uses it for many **extension points**:

- `ApplicationContextInitializer`, `ApplicationListener`
- `EnvironmentPostProcessor` (in Boot 4 the interface moved to `org.springframework.boot.EnvironmentPostProcessor`)
- `FailureAnalyzer`
- `SpringApplicationRunListener`, `BootstrapRegistryInitializer`
- `TemplateAvailabilityProvider`, `AutoConfigurationImportFilter`

Only the **auto-configuration list** moved to the `.imports` file (read by `ImportCandidates`).

### Practical impact

**Classic upgrade bug:** an internal starter that still uses `spring.factories` silently stops working after moving to Boot 3. Nothing fails; the beans are simply missing (Q47). Check internal starters first in any 2.x → 3.x migration.

### Why the change

- Cleaner: one file per purpose, simple format.
- `@AutoConfiguration` makes intent clear and supports `before`/`after` ordering directly.
- Excludes auto-configuration classes from component scanning by convention.
- Better suited for AOT and native images.

## Q20. How does `@EnableAutoConfiguration` differ from `@Import`?

| Point | `@Import(SomeConfig.class)` | `@EnableAutoConfiguration` |
|---|---|---|
| What is imported | **Exactly the classes you name** | **All candidates** found in `.imports` files across the classpath |
| Who decides | You, explicitly | The classpath and conditions |
| When processed | Immediately, with your configuration | **Deferred** (`DeferredImportSelector`): after all user configuration is parsed |
| Ordering | Declaration order | `@AutoConfiguration(before/after)`, `@AutoConfigureOrder` |
| Exclusions | Remove the import | `exclude`, `excludeName`, `spring.autoconfigure.exclude` |
| Typical use | Modular application configuration, `@EnableXxx` annotations | Boot applications (through `@SpringBootApplication`) |

### Why "deferred" matters

Because auto-configuration is processed **after** your own `@Configuration` classes and component scan, an auto-configured bean with `@ConditionalOnMissingBean` **can see your beans** and back off. If auto-configurations were imported like normal `@Import`, conditions could run before your beans were registered, and you could get two beans.

### Related: `@ImportAutoConfiguration`

```java
@ImportAutoConfiguration({ JacksonAutoConfiguration.class,
                           ValidationAutoConfiguration.class })
```

Imports **specific** auto-configurations with the same deferred handling and ordering. Used in test slices (`@WebMvcTest`, `@DataJpaTest` are built on it) and in apps that want tight control without enabling everything.

## Q21. How can you exclude an auto-configuration, and what consequences should you consider?

### Ways to exclude

```java
@SpringBootApplication(exclude = { DataSourceAutoConfiguration.class })
```

```java
@SpringBootApplication(excludeName =
        "org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration")
// excludeName when the class may not be on the classpath
```

```yaml
spring:
  autoconfigure:
    exclude:
      - org.springframework.boot.autoconfigure.security.servlet.SecurityAutoConfiguration
```

The property form is useful **per profile or per environment**, without code changes.

**Boot 4 note:** auto-configuration classes moved to module-specific packages (for example `org.springframework.boot.jdbc.autoconfigure.DataSourceAutoConfiguration`), so string-based exclusions must be updated during the upgrade. An exclusion that names a class which no longer exists is **silently ignored**, so the auto-configuration you meant to exclude comes back under its new name. Check the "Exclusions" section of the condition report after upgrading.

### Better alternatives first

Often you do not need to exclude anything:

| Goal | Simpler option |
|---|---|
| Use my own `ObjectMapper` | Define the bean; auto-configuration backs off |
| Disable a feature | Many have a property: `management.health.db.enabled=false`, `spring.cache.type=none` |
| Remove the dependency | If you don't need the library, remove it from the classpath |

### Consequences to consider

| Consequence | Example |
|---|---|
| **Related beans disappear too** | Excluding `DataSourceAutoConfiguration` also stops `JdbcTemplate`, the transaction manager, Flyway, the DB health indicator and pool metrics, which depend on a `DataSource` |
| **Hidden supporting configuration is lost** | Metrics binders, health contributors, customizers (see Q38) |
| **Upgrade fragility** | Auto-configuration classes are renamed or split between versions (Boot 4) |
| **Surprise for teammates** | Document why it is excluded (a comment near the exclusion) |
| **Tests may behave differently** | Test slices import their own auto-configurations |

After excluding, check `/actuator/conditions`, `/actuator/beans`, `/actuator/health` and metrics to confirm nothing important vanished.

## Q22. What happens when you define your own bean for a component that Spring Boot would otherwise auto-configure?

### Usually: Boot backs off

Most auto-configured beans are guarded by `@ConditionalOnMissingBean`. Because auto-configuration runs **after** user configuration (Q20), your bean is seen and **Boot does not create its own**.

```java
@Configuration
class JsonConfig {
    @Bean
    ObjectMapper objectMapper() {
        return JsonMapper.builder()
                .addModule(new JavaTimeModule())
                .build();
    }
}
```

Now Spring MVC, `RestClient`, and anything else that needs an `ObjectMapper` uses yours.

### Side effects to watch

**1. You lose the Boot defaults that were applied to its bean**

Your `ObjectMapper` above **ignores** all `spring.jackson.*` properties and every `Jackson2ObjectMapperBuilderCustomizer` (including ones from other libraries). Better: **customise instead of replacing**:

```java
@Bean
Jackson2ObjectMapperBuilderCustomizer jsonCustomizer() {      // Boot 3.x
    return b -> b.featuresToDisable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
}
// Boot 4 (Jackson 3): JsonMapperBuilderCustomizer
```

**2. The back-off is by type, sometimes by name**

`@ConditionalOnMissingBean(DataSource.class)` backs off for **any** `DataSource`. Some conditions check a specific name or type, so a bean with a different type (for example a sub-interface) may **not** stop the auto-configuration, and you end up with two beans and an "expected single matching bean but found 2" error.

**3. Other auto-configurations may now skip, or bind to yours**

Defining your own `DataSource` means `spring.datasource.*` properties are **not applied** to it (unless you bind them yourself), and pool metrics apply only if your type is supported.

**4. Bean overriding is not what happens**

Back-off means the auto-configured definition is **never registered**. True overriding (same name registered twice) is **disabled by default** since Boot 2.1 and fails startup with a clear message (`spring.main.allow-bean-definition-overriding=true` turns it on, but avoid it).

### Recommended order of preference

1. **Set properties** (`spring.jackson.*`, `spring.datasource.hikari.*`).
2. **Register a customizer** bean (`*Customizer` beans such as `RestClientCustomizer`, or `WebMvcConfigurer`).
3. **Replace the bean** only when you truly need full control, and then verify the side effects with `/actuator/conditions`.

## Q23. How does Spring Boot decide whether and how to configure a `DataSource`?

### Decision flow (Boot 3.x / 4.x)

```text
Is a JDBC DataSource class + spring-jdbc on the classpath?   (@ConditionalOnClass)
  no  -> no DataSource auto-configuration
  yes
   |
Did the user define their own DataSource bean?   (@ConditionalOnMissingBean)
  yes -> back off, use the user's bean
  no
   |
Is spring.datasource.url set (or connection details from Docker Compose /
Testcontainers @ServiceConnection)?
  no  -> Is an embedded DB (H2, HSQLDB, Derby) on the classpath?
           yes -> create an in-memory embedded database
           no  -> startup FAILS: "Failed to configure a DataSource: 'url' attribute
                  is not specified and no embedded datasource could be configured."
  yes
   |
Pick a connection pool (first found):
   HikariCP -> Tomcat JDBC -> Commons DBCP2 -> Oracle UCP
   (or the type in spring.datasource.type)
   |
Bind spring.datasource.* and spring.datasource.hikari.* to it
Driver class: detected from the URL if not set
```

### Typical configuration

```yaml
spring:
  datasource:
    url: jdbc:postgresql://db:5432/shop
    username: shop
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: 20
      connection-timeout: 3s
      pool-name: shop-pool
```

### What follows from having a `DataSource`

Other auto-configurations depend on it: `JdbcTemplate`, the transaction manager, JPA `EntityManagerFactory`, Flyway/Liquibase migrations, the database **health indicator** and **pool metrics**.

### Related settings

| Setting | Meaning |
|---|---|
| `spring.sql.init.mode=embedded` (default) / `always` / `never` | Run `schema.sql`/`data.sql` scripts |
| `spring.jpa.hibernate.ddl-auto` | Default `create-drop` for embedded DBs, `none` otherwise. Use Flyway/Liquibase in real systems |
| `spring.datasource.generate-unique-name` | Random embedded DB name (default true), so tests do not share it |

### More than one database

Boot creates only one. For two, define them yourself:

```java
@Configuration
class DataSources {
    @Bean
    @Primary
    @ConfigurationProperties("app.datasource.orders")
    DataSourceProperties ordersProps() { return new DataSourceProperties(); }

    @Bean
    @Primary
    @ConfigurationProperties("app.datasource.orders.hikari")
    HikariDataSource ordersDataSource(DataSourceProperties ordersProps) {
        return ordersProps.initializeDataSourceBuilder()
                .type(HikariDataSource.class).build();
    }

    @Bean
    @ConfigurationProperties("app.datasource.reporting")
    DataSourceProperties reportingProps() { return new DataSourceProperties(); }

    @Bean
    @ConfigurationProperties("app.datasource.reporting.hikari")
    HikariDataSource reportingDataSource(
            @Qualifier("reportingProps") DataSourceProperties p) {
        return p.initializeDataSourceBuilder().type(HikariDataSource.class).build();
    }
}
```

Mark one `@Primary`, so auto-configurations that need a single candidate (JPA, health, Flyway) still work. Spring Boot 3.4+ also supports `defaultCandidate = false` on `@Bean` for secondary beans.

## Q24. How are configuration files, environment variables, system properties, and command-line arguments combined?

### Everything becomes one `Environment`

Each source is a `PropertySource` in an ordered list. When code asks for `server.port`, Spring checks the sources **from highest to lowest priority** and returns the first value found. Sources are **merged**: a key missing in a high-priority source falls through to lower ones.

### Precedence (Boot 3.x / 4.x), highest first

1. DevTools global settings (`~/.config/spring-boot/`), only when DevTools is active
2. `@TestPropertySource` and `@DynamicPropertySource` in tests, and `properties` on `@SpringBootTest`
3. **Command-line arguments** (`--server.port=9000`)
4. `SPRING_APPLICATION_JSON` (inline JSON in an environment variable or system property)
5. `ServletConfig` / `ServletContext` init parameters, JNDI attributes
6. **Java system properties** (`-Dserver.port=9000`)
7. **OS environment variables** (`SERVER_PORT=9000`)
8. `random.*` values
9. **Config data files** (see the order below)
10. `@PropertySource` on `@Configuration` classes
11. Default properties (`SpringApplication.setDefaultProperties`)

### Order inside config data (highest first)

1. Profile-specific files **outside** the JAR (`./config/application-prod.yml`)
2. Application files **outside** the JAR (`./config/application.yml`, `./application.yml`)
3. Profile-specific files **inside** the JAR (`classpath:application-prod.yml`)
4. Application files **inside** the JAR (`classpath:application.yml`)

Locations searched: `classpath:/`, `classpath:/config/`, `./`, `./config/`, `./config/*/`; later locations in this list win. Change with `spring.config.location` (replaces defaults) or `spring.config.additional-location` (adds).

### Picture

```text
key: server.port
  command line --server.port=9000        -> 9000  <- WINS
  -Dserver.port=8500                      ignored
  SERVER_PORT=8200                        ignored
  application-prod.yml: 8100              ignored
  application.yml: 8080                   ignored

key: shop.timeout (only in application.yml)  -> taken from application.yml
```

### Environment variable naming (relaxed binding)

`spring.datasource.hikari.maximum-pool-size` becomes `SPRING_DATASOURCE_HIKARI_MAXIMUMPOOLSIZE`: replace `.` with `_`, remove `-`, use upper case. List index: `shop.allowed-origins[0]` becomes `SHOP_ALLOWEDORIGINS_0`.

### Note on `@PropertySource`

It has **low priority**, and is added too late for properties that are read early (`logging.*`, `spring.main.*`). Prefer `spring.config.import`.

## Q25. What happens when `application.properties` and `application.yml` both exist in the same location?

**Both are loaded.** Keys are merged. For a key defined in **both**, the **`.properties` value wins** (Boot 2.4+).

```text
src/main/resources/application.properties   server.port=8081
src/main/resources/application.yml          server: port: 9090
                                             shop: name: demo

Result:  server.port = 8081   (.properties wins)
         shop.name   = demo   (only in .yml, still used)
```

### Why this is a problem in practice

- Someone edits `application.yml`, nothing changes, and they lose an hour.
- Reviewers cannot see the effective value from one file.

### Recommendation

- **Use one format** per project, and add a build check (or ArchUnit-like test) that fails if both exist.
- Debug with `/actuator/env/server.port`, which lists the value from **each** source, and marks which one is used.

## Q26. How is the effective server port determined when several configuration sources specify different values?

### Normal rule

`server.port` is resolved like any other property: **the highest-precedence source wins** (Q24).

```text
--server.port=9000 (command line)   wins over
-Dserver.port=8500 (system property)
SERVER_PORT=8200   (environment)
application-prod.yml / application.yml
default 8080
```

### Special cases a lead should know

| Case | Effect |
|---|---|
| `server.port=0` | A **random free port**. Read the real one with `@LocalServerPort` in tests, or a `WebServerInitializedEvent` listener |
| `server.port=-1` | No HTTP listener; the context still starts (useful for workers) |
| A `WebServerFactoryCustomizer` bean calling `factory.setPort(...)` | Runs **after** Boot's own customizer that applies `server.port`, so **code wins over properties** |
| `@SpringBootTest(webEnvironment = RANDOM_PORT)` | Overrides to a random port |
| `management.server.port` | Actuator on a **separate** port; different from `server.port` |
| Platform variables | Cloud platforms set `PORT`; map it with `server.port=${PORT:8080}` |
| Container port mapping | The app may listen on 8080 while the outside sees 80. The app knows only its own setting |

### How to verify

- Log line: "Tomcat started on port 9000 (http)".
- `/actuator/env/server.port` shows every source and the winner.
- In code: `ApplicationListener<WebServerInitializedEvent>` gives `event.getWebServer().getPort()`.

## Q27. How are profile-specific configuration files loaded? What happens when multiple profiles are active?

### Loading

For each active profile `X`, Boot loads `application-X.properties` / `.yml` from the same locations as `application.*`. Profile-specific files **override** the non-profile file (Q24).

```text
spring.profiles.active=prod,eu

Loaded (lowest -> highest priority):
  application.yml
  application-prod.yml
  application-eu.yml       <- last active profile wins on conflicts
```

### Multiple profiles: last one wins

When two profile files define the same key, the profile listed **later** in `spring.profiles.active` wins. Order is meaningful, so write it consistently.

### Multi-document files

```yaml
shop:
  region: default
---
spring:
  config:
    activate:
      on-profile: prod
shop:
  region: eu-west
---
spring:
  config:
    activate:
      on-profile: "prod & eu"        # profile expressions: &, |, !
shop:
  tax-mode: vat
```

Documents lower in the file override earlier ones when their profile is active.

### Other profile features

| Feature | Use |
|---|---|
| `spring.profiles.include` | Always add certain profiles (only in non-profile documents) |
| `spring.profiles.group.prod=prod-db,prod-mq` | Activating `prod` also activates the group members |
| `spring.profiles.default` | Profile used when none is set (default: `default`) |
| `@Profile("prod & !eu")` | Bean-level profile expressions |

### Rules since Boot 2.4 (still true in 3.x/4.x)

- `spring.profiles.active` and `spring.profiles.include` **cannot** be set in a profile-specific file or a profile-activated document. Boot fails with an error if you try. This prevents confusing "profile activates profile" chains.
- The old `spring.profiles: prod` key in YAML documents was replaced by `spring.config.activate.on-profile`.

## Q28. How would you bind a nested configuration structure to a Java object?

### Configuration

```yaml
shop:
  payment:
    provider: stripe
    timeout: 2s
    retry:
      max-attempts: 3
      backoff: 500ms
    endpoints:
      charge: https://api.pay.com/charge
      refund: https://api.pay.com/refund
    merchants:
      - id: eu-1
        currency: EUR
      - id: us-1
        currency: USD
```

### Immutable binding with records (Boot 3+, recommended)

```java
@ConfigurationProperties(prefix = "shop.payment")
@Validated
public record PaymentProperties(
        @NotBlank String provider,
        @DefaultValue("2s") Duration timeout,
        @Valid @DefaultValue Retry retry,  // empty @DefaultValue: create with defaults
        Map<String, URI> endpoints,
        @Valid List<Merchant> merchants) {

    public record Retry(@DefaultValue("3") @Min(1) int maxAttempts,
                        @DefaultValue("500ms") Duration backoff) { }

    public record Merchant(@NotBlank String id, @NotNull Currency currency) { }
}
```

```java
@SpringBootApplication
@ConfigurationPropertiesScan          // registers all @ConfigurationProperties classes
public class ShopApplication { }
```

### What Boot does for you

| Feature | Example |
|---|---|
| **Relaxed names** | `max-attempts`, `maxAttempts`, `MAX_ATTEMPTS` all bind to `maxAttempts` |
| **Type conversion** | `2s` to `Duration`, `10MB` to `DataSize`, `EUR` to `Currency`, strings to enums (case-insensitive), URLs to `URI` |
| **Nested objects** | `retry` to the inner record |
| **Lists** | YAML list or `merchants[0].id=eu-1` in properties |
| **Maps** | `endpoints.charge` to map key `charge`. Use `[...]` for keys with dots: `"[eu.west]"` |
| **Validation** | `@Validated` + `@Valid` on nested properties |

### Mutable JavaBean style (also fine)

```java
@ConfigurationProperties("shop.payment")
public class PaymentProperties {
    private String provider;
    private Duration timeout = Duration.ofSeconds(2);     // default
    private final Retry retry = new Retry();               // nested object
    // getters and setters required
    public static class Retry { private int maxAttempts = 3; /* getters, setters */ }
}
```

### Good practices

- Add `spring-boot-configuration-processor` so IDEs auto-complete your keys and show their documentation (from Javadoc).
- Keep one properties class **per feature**, owned by that feature's package.
- Inject `PaymentProperties` where needed, not the raw `Environment`.

## Q29. How would you validate required configuration and provide sensible defaults for optional values?

### Principle: fail fast at startup

A wrong configuration should stop the application **at startup with a clear message**, not cause a `NullPointerException` at 2 a.m. on the first payment.

### Validation

```java
@ConfigurationProperties("shop.partner")
@Validated
public record PartnerProperties(
        @NotNull URI baseUrl,                                      // required
        @NotBlank String apiKey,                                   // required secret
        @DefaultValue("3s") @DurationMin(millis = 100) Duration timeout,
        @DefaultValue("5") @Min(1) @Max(20) int maxConnections,
        @DefaultValue("false") boolean sandbox) {

    @AssertTrue(message = "sandbox must be true outside https")      // cross-field rule
    boolean isSchemeValid() {
        return sandbox || "https".equals(baseUrl.getScheme());
    }
}
```

Needs `spring-boot-starter-validation`. If `shop.partner.base-url` is missing, startup fails with:

```text
***************************
APPLICATION FAILED TO START
***************************
Binding to target ... PartnerProperties failed:
    Property: shop.partner.baseUrl
    Value: "null"
    Reason: must not be null
Action: Update your application's configuration
```

### Defaults: where to put them

| Option | When |
|---|---|
| `@DefaultValue` on record components, or field initialisers | Default belongs to the code; visible in one place |
| `application.yml` in the JAR | Default that operators may want to see next to other settings |
| `${KEY:default}` in `@Value` | Single values only |

Avoid putting the same default in **both** code and YAML; they drift apart.

### Other practices

- **Required secrets have no default.** A default API key or password is a security risk.
- Use **typed values** (`Duration`, `DataSize`, enums), not strings to parse later.
- Mark **optional** integrations clearly: `@ConditionalOnProperty("shop.partner.base-url")` to create the client only when configured.
- Write a small **test** that binds the production `application.yml` with test values for secrets, to catch typos before deployment.
- Use the configuration processor metadata to document every key, its default and description.

## Q30. Why might logging levels or output destinations differ between local and production environments?

### The needs are different

| Concern | Local development | Production |
|---|---|---|
| **Reader** | A developer in a terminal | A log platform (ELK, Loki, Splunk, Datadog) and on-call engineers searching |
| **Format** | Human-readable, coloured, single line | **Structured JSON**, one event per line, machine-parseable |
| **Level** | DEBUG for your packages, maybe SQL logging | INFO (WARN for noisy libraries); DEBUG only temporarily |
| **Destination** | Console | Console (stdout) collected by the container platform; files only on VMs |
| **Volume and cost** | Irrelevant | Log storage costs money; DEBUG in production can multiply volume and slow the app |
| **Sensitive data** | Test data | Real personal data: must be masked, never log tokens or card numbers |
| **Context** | Not needed | Trace ID, span ID, request ID, tenant, version for correlation |

### Example setup (Boot 3.4+)

```yaml
# application.yml
logging:
  level:
    root: INFO
    org.apache.kafka: WARN
---
spring:
  config:
    activate:
      on-profile: "!dev"        # every environment except a developer machine
logging:
  structured:
    format:
      console: ecs              # JSON in Elastic Common Schema
---
spring:
  config:
    activate:
      on-profile: dev
logging:
  level:
    com.shop: DEBUG
    org.hibernate.SQL: DEBUG
```

### Why not run production on DEBUG "just in case"?

- Huge volume, higher cost, and important lines get lost in noise.
- Synchronous logging **slows** request handling; disks can fill.
- More chance of logging **secrets or personal data**.

### Changing levels during an incident

- `/actuator/loggers/com.shop.payment` with `{"configuredLevel":"DEBUG"}` changes the level at runtime **on that instance only**, and the change is lost on restart. Secure this endpoint, and turn it back after the investigation.
- Or change configuration and roll out, if central configuration supports refresh.

### Remember this

**Logs are for humans locally and for machines in production.** Keep the format structured, the level sensible, and the content safe.

## Q31. How would you decide which Actuator endpoints to expose and how to restrict access?

### Classify the endpoints by risk

| Risk | Endpoints | Why |
|---|---|---|
| **Low** | `health` (without details), `info` (version only) | Needed by load balancers and probes |
| **Medium** | `metrics`, `prometheus` | Reveal internal names and load, needed by monitoring |
| **High** | `env`, `configprops`, `beans`, `conditions`, `mappings`, `loggers`, `startup` | Reveal configuration and internal structure; `loggers` can change behaviour |
| **Very high** | `heapdump`, `threaddump`, `shutdown` | A heap dump contains **passwords, tokens and personal data in memory**; `shutdown` stops the app |

### Decision rules

1. **Expose only what an actual consumer needs** (probes, Prometheus).
2. Put management endpoints on a **separate port**, not reachable from the internet.
3. **Authenticate and authorise** everything except basic health.
4. Keep **values masked** in `env` and `configprops`.

### Example configuration

```yaml
management:
  server:
    port: 9090                       # internal port, not exposed by the ingress
  endpoints:
    web:
      exposure:
        include: health,info,prometheus,loggers
  endpoint:
    health:
      probes:
        enabled: true
      show-details: when-authorized
      roles: OPS
    env:
      show-values: never             # default in Boot 3+
    heapdump:
      access: none                   # Boot 3.4+ (older: enabled: false)
```

Boot 3.4 introduced `management.endpoint.<id>.access` (`none`, `read-only`, `unrestricted`) and `management.endpoints.access.default`, replacing the older `enabled` flags.

### Security rules for the management endpoints

```java
@Bean
@Order(1)
SecurityFilterChain actuatorSecurity(HttpSecurity http) throws Exception {
    http.securityMatcher(EndpointRequest.toAnyEndpoint())
        .authorizeHttpRequests(auth -> auth
            .requestMatchers(EndpointRequest.to(HealthEndpoint.class, InfoEndpoint.class))
                .permitAll()
            .requestMatchers(EndpointRequest.to("prometheus")).hasRole("MONITORING")
            .anyRequest().hasRole("OPS"))
        .httpBasic(Customizer.withDefaults());
    return http.build();
}
```

### Lead-level points

- Make secure Actuator settings part of the **internal starter**, so every service is safe by default.
- Add a **test** that calls `/actuator/env` without credentials and expects 401/404.
- Remember JMX: in Boot 3+ only `health` is exposed over JMX by default; keep it that way unless JMX is secured.

## Q32. How would you implement and manage feature toggles safely?

### Kinds of toggles

| Type | Lifetime | Example |
|---|---|---|
| **Release toggle** | Days to weeks | Hide an unfinished checkout flow |
| **Ops toggle (kill switch)** | Long | Turn off recommendations if the service is overloaded |
| **Experiment toggle** | Weeks | A/B test a pricing page |
| **Permission toggle** | Long | Beta features for some customers |

### Option 1: configuration properties (simple, restart or refresh needed)

```yaml
shop:
  features:
    new-checkout: false
```

```java
@ConfigurationProperties("shop.features")
public record Features(@DefaultValue("false") boolean newCheckout) { }

@Bean
@ConditionalOnBooleanProperty("shop.features.new-checkout")      // Boot 3.5+
CheckoutFlow newCheckoutFlow() { return new NewCheckoutFlow(); }
```

Bean-level conditions are decided **at startup**; changing the value needs a restart.

### Option 2: a feature-flag service (runtime changes, targeting)

Use OpenFeature with a provider (flagd, LaunchDarkly, Unleash, Flagsmith) or a library like Togglz:

```java
@Service
class CheckoutService {
    private final Client flags;                         // OpenFeature client

    Receipt checkout(Cart cart, User user) {
        EvaluationContext ctx = new ImmutableContext(user.id(),
                Map.of("country", new Value(user.country())));
        if (flags.getBooleanValue("new-checkout", false, ctx)) {   // default = safe path
            return newFlow.checkout(cart);
        }
        return oldFlow.checkout(cart);
    }
}
```

### Safety practices

| Practice | Why |
|---|---|
| **Safe default** when the flag service is unreachable (usually "off") | Flag outage must not break checkout |
| **Check the flag in one place** (a strategy or router), not in 30 `if` statements | Easier to remove later |
| **Test both paths** in CI | The "off" path rots otherwise |
| **Audit who changed what and when** | Flags are production changes |
| **Owner and expiry date** for each release toggle; remove it after full rollout | Toggle debt makes code unreadable |
| **Metrics tagged by flag variant** | Compare error rates and latency of old vs new |
| **Gradual rollout** (1%, 10%, 50%, 100%) with a kill switch | Limits the blast radius |
| Don't use a toggle for **database schema** changes that cannot be switched back | Use expand/contract migrations |

## Q33. What is configuration hot reload? Which settings can realistically change without restarting the application?

### Meaning

Changing configuration in a **running** application and having it take effect without a restart.

### Mechanisms

| Mechanism | What it does | Where used |
|---|---|---|
| **Spring Boot DevTools** | Restarts the application context quickly (two class loaders) on classpath changes; LiveReload for browsers | **Development only**; disabled in a fat JAR run with `java -jar` |
| **`/actuator/loggers`** | Change log levels at runtime | Production (secured) |
| **Spring Cloud Context `@RefreshScope` + `/actuator/refresh`** (or Spring Cloud Bus) | Re-reads property sources, **rebinds `@ConfigurationProperties`**, recreates `@RefreshScope` beans on next use | Production with Spring Cloud Config, Kubernetes ConfigMaps |
| **Feature-flag service** | Values read at call time | Production |
| **Your own code** reading a value per request from a dynamic source | Full control | Production |

### What can change at runtime realistically

| Usually safe to change live | Needs a restart (or careful design) |
|---|---|
| Log levels | `server.port`, SSL setup, embedded server settings |
| Feature flags, kill switches | `DataSource` URL and pool size (the pool is already built) |
| Business limits read per request (discount caps, thresholds) | Which beans exist (`@ConditionalOnProperty` is evaluated at startup) |
| Timeouts / rate limits, **if** the code reads them each time | Thread pool sizes (unless the pool supports resizing and you wire it) |
| Allow lists, routing rules | Security filter chain structure, Kafka consumer group and topics |
| | Anything copied into a field in a constructor |

### Example: a value that really changes

```java
@Component
@RefreshScope                        // Spring Cloud: bean is rebuilt after a refresh
class DiscountPolicy {
    private final BigDecimal maxDiscount;

    DiscountPolicy(@Value("${shop.discount.max}") BigDecimal maxDiscount) {
        this.maxDiscount = maxDiscount;
    }
}
```

A `@ConfigurationProperties` bean is rebound on refresh; code that reads `properties.maxDiscount()` **each time** sees the new value. Code that copied the value into its own field at startup does not.

### Cautions

- **Instances drift**: after a refresh on some pods only, different instances behave differently. Use a bus or roll out refreshes everywhere.
- **Audit and review** live changes like code changes.
- Many teams prefer **immutable configuration + rolling restart**: simpler, predictable, and fast in Kubernetes. Reserve live changes for log levels and flags.

## Q34. How does Spring Boot detect, configure, and start an embedded server such as Tomcat?

### 1. Detect

- `SpringApplication` decides the web type is **SERVLET** because Spring MVC and the Servlet API classes are present.
- It creates a `ServletWebServerApplicationContext` (Boot 3: `AnnotationConfigServletWebServerApplicationContext`).
- `ServletWebServerFactoryAutoConfiguration` imports the embedded server configuration, which uses `@ConditionalOnClass(Tomcat.class)` (or Jetty classes) and `@ConditionalOnMissingBean(ServletWebServerFactory.class)` to create a `TomcatServletWebServerFactory`.

### 2. Configure

```text
TomcatServletWebServerFactory
  <- ServletWebServerFactoryCustomizer         (server.port, address, context-path, ssl)
  <- TomcatServletWebServerFactoryCustomizer   (server.tomcat.* : threads, timeouts, ...)
  <- your WebServerFactoryCustomizer beans     (applied in order)
```

```yaml
server:
  port: 8080
  shutdown: graceful
  tomcat:
    threads:
      max: 200
    connection-timeout: 5s
    max-connections: 8192
```

```java
@Bean
WebServerFactoryCustomizer<TomcatServletWebServerFactory> tomcatCustomizer() {
    return f -> f.addConnectorCustomizers(c -> c.setProperty("relaxedQueryChars", "[]"));
}
```

### 3. Start

```text
refresh()
  onRefresh() -> createWebServer()
       factory.getWebServer(ServletContextInitializer...)
         - creates Tomcat, Connector, Context
         - registers DispatcherServlet, filters, listeners
           (ServletRegistrationBean, FilterRegistrationBean, @Component Filters)
         - Tomcat is started, but the connector does not accept requests yet
  ... all singletons are created ...
  finishRefresh() -> WebServerStartStopLifecycle.start()
         - connector starts listening: "Tomcat started on port 8080 (http)"
         - ServletWebServerInitializedEvent published
```

So the server **does not accept requests until all beans are ready**.

### 4. Stop

On shutdown, `server.shutdown=graceful` (default since Boot 3.4) stops accepting new requests and waits for active ones (`spring.lifecycle.timeout-per-shutdown-phase`), then stops Tomcat.

### Virtual threads (Boot 3.2+, Java 21+)

`spring.threads.virtual.enabled=true` makes Tomcat handle requests on virtual threads; the `server.tomcat.threads.max` limit then matters much less, but **downstream limits** (DB pool size) still apply.

## Q35. An application repeatedly attempts database connections during startup. How would you identify which component is responsible and configure its behavior?

### Step 1: read the logs with logger names and threads

Each component logs with its own logger name. Typical candidates:

| Logger / component | Why it connects at startup |
|---|---|
| `com.zaxxer.hikari.pool.HikariPool` | Pool initialisation; `initialization-fail-timeout` controls retries |
| `org.hibernate.engine.jdbc.env` / dialect resolution | Hibernate reads database metadata to pick the dialect |
| `org.flywaydb` / `liquibase` | Migrations run at startup; Flyway has `connect-retries` |
| `o.s.boot.sql.init` | `schema.sql` / `data.sql` initialisation |
| Spring Batch, Quartz, Spring Session JDBC | Check/initialise their tables |
| `DataSourceHealthIndicator` | Health checks from probes call the DB repeatedly (after startup) |
| Your own `@PostConstruct` / runner | Cache warm-up queries |
| Spring Cloud / service connections, Testcontainers | Wait-and-retry loops while a container starts |

Enable more detail temporarily:

```yaml
logging:
  level:
    com.zaxxer.hikari: DEBUG
    org.flywaydb: DEBUG
    org.hibernate.engine.jdbc: DEBUG
```

### Step 2: find the caller in the stack trace

The exception stack trace (or a **thread dump** while it hangs, `jstack <pid>` or `/actuator/threaddump`) shows which bean is being created: look for `createBean(...)` frames and class names like `FlywayMigrationInitializer` or `EntityManagerFactoryBuilder`.

`/actuator/startup` (with `BufferingApplicationStartup`) shows which bean's creation took the time.

### Step 3: configure the behaviour deliberately

```yaml
spring:
  datasource:
    hikari:
      connection-timeout: 3s
      initialization-fail-timeout: 1     # >0: fail startup if no connection in time
                                         # -1: start without a connection, connect later
  flyway:
    connect-retries: 5
    connect-retries-interval: 5s
  jpa:
    properties:
      hibernate.boot.allow_jdbc_metadata_access: false   # Hibernate 6.5+: no DB at boot
      # then set the dialect explicitly
```

### Step 4: decide the policy (lead-level)

| Option | When |
|---|---|
| **Fail fast** (no retries, startup fails) | Kubernetes will restart the pod with back-off; simple and visible |
| **Bounded retries** at startup (Flyway `connect-retries`) | Database starts at the same time (Docker Compose, local) |
| **Start without the DB**, report **not ready** until it connects | App has other functions; readiness probe includes `db` (Q45) |

Avoid **unbounded retry loops in several components at once**: they hide the real problem, flood the logs and can overload a recovering database. One clear policy, documented in the service's runbook, is better.

# Part 3: Advanced — Conflicting Configuration, Diagnosis, and Upgrades

## Q36. How does Spring Boot determine auto-configuration ordering? How does that differ from bean initialization order?

### Two different orders

| | **Auto-configuration order** | **Bean initialisation order** |
|---|---|---|
| What is ordered | The order in which auto-configuration **classes are processed**, so their **bean definitions are registered** | The order in which **bean objects are created** |
| When | While reading configuration, before any bean is created | During `refresh()`, when singletons are instantiated |
| Controlled by | `@AutoConfiguration(before/after)`, `@AutoConfigureBefore/After`, `@AutoConfigureOrder` | **Dependencies** (a bean is created before beans that need it), `@DependsOn`, registration order for the rest |
| Why it matters | Conditions like `@ConditionalOnMissingBean` / `@ConditionalOnBean` only see definitions **already registered** | Correct wiring; startup side effects |

### How auto-configuration order is computed

1. Start **alphabetically** by class name.
2. Apply `@AutoConfigureOrder` (like `@Order`; default `0`).
3. Apply `before` / `after` constraints (topological sort). These win over the numeric order.

```java
@AutoConfiguration(after = DataSourceAutoConfiguration.class)
@ConditionalOnBean(DataSource.class)  // safe: DataSource definitions already registered
public class AuditJdbcAutoConfiguration { ... }
```

Without `after`, this class might be processed **before** `DataSourceAutoConfiguration`, the condition would see no `DataSource`, and the auto-configuration would silently be skipped.

### Why it is not bean order

Even if `A` auto-configuration is processed before `B`, a bean from `B` can be **created earlier** if a bean from `A` depends on it. Bean creation follows the **dependency graph**.

```text
Auto-config processing order:   CacheAutoConfig  ->  RedisAutoConfig
Bean creation order:            redisConnectionFactory  ->  cacheManager
                                (because cacheManager needs the connection factory)
```

### Rules for library authors

- Use `@ConditionalOnBean` only in **auto-configurations** (never in normal user `@Configuration` classes), with a correct `after`.
- Never rely on alphabetical order.
- Never use `@ComponentScan` inside an auto-configuration.
- Don't use `@AutoConfigureOrder` / `after` to influence **bean creation**; use dependencies or `SmartLifecycle` phases for runtime order.

## Q37. Two auto-configurations attempt to provide the same component under overlapping conditions. How would you investigate the outcome?

### Possible outcomes

| Outcome | Symptom |
|---|---|
| The **first processed** registers its bean; the second backs off via `@ConditionalOnMissingBean` | Works, but which one you got depends on **ordering**, maybe on alphabetical class names |
| **Both** register beans (different names, no back-off) | `NoUniqueBeanDefinitionException`: "expected single matching bean but found 2" |
| Same bean **name** registered twice | Startup fails: "bean could not be registered ... overriding is disabled" |
| Both back off (each waits for the other) | The component is missing entirely |

### Investigation steps

1. **Condition report:** `--debug` or `/actuator/conditions`. Find both auto-configurations; see which matched, which did not, and why ("@ConditionalOnMissingBean found bean 'meterRegistry'").
2. **Which bean won:** `/actuator/beans` shows each bean's **type, scope and the resource (class) that defined it**.
3. **Order:** check `@AutoConfiguration(before/after)` on both classes (open the source in the IDE). If neither declares an order, the outcome is effectively accidental.
4. **Classpath:** why are both present? `mvn dependency:tree -Dincludes=...` or `gradle dependencyInsight`. Often a transitive dependency brought a second library (two JSON libraries, two metrics registries, Jedis and Lettuce).
5. **Reproduce in a test** with `ApplicationContextRunner`:

```java
new ApplicationContextRunner()
    .withConfiguration(AutoConfigurations.of(
            VendorACacheAutoConfiguration.class, VendorBCacheAutoConfiguration.class))
    .run(ctx -> {
        assertThat(ctx).hasSingleBean(CacheManager.class);
        assertThat(ctx.getBean(CacheManager.class)).isInstanceOf(VendorACacheManager.class);
    });
```

### Fixes

- **Remove the unwanted library** from the classpath (best: the decision becomes explicit).
- **Exclude** one auto-configuration (Q21).
- Use the **selection property** if one exists (`spring.cache.type=redis`, `spring.data.redis.client-type=lettuce`).
- **Define the bean yourself**, so both back off.
- If you own one of the auto-configurations: add `before`/`after` and a **specific** `@ConditionalOnMissingBean`.

## Q38. Replacing an auto-configured bean causes metrics or health checks to disappear. How would you identify which supporting configuration was affected?

### Why this happens

Auto-configured beans often come with **companions** that are conditional on the **type** or **properties** of the original bean:

| You replaced | What silently disappeared |
|---|---|
| `DataSource` with a custom wrapper type | Hikari pool metrics (`hikaricp.*`) need a `HikariDataSource` (or unwrap support); `spring.datasource.*` properties no longer applied |
| `RestTemplate` / `RestClient` built with `new` | HTTP client metrics and trace propagation, which are added through the **auto-configured builder** |
| `ObjectMapper` | Customizers from other libraries |
| `MeterRegistry` defined by hand | Common tags, `MeterFilter`s, binders configured by Boot |
| `CacheManager` | Cache metrics binders for the original type |
| `TaskExecutor` | Executor metrics, context propagation, graceful shutdown settings |

### Investigation steps

1. **Compare the condition reports** before and after the change (`/actuator/conditions` from both builds, or `--debug` output). Look for auto-configurations that moved from "positive" to "negative", for example `DataSourcePoolMetricsAutoConfiguration`, `DataSourceHealthContributorAutoConfiguration`. The reason text tells you which condition failed.
2. **Compare `/actuator/beans`**: which beans exist now that did not before, and vice versa.
3. **Compare `/actuator/metrics`** names and `/actuator/health` components.
4. **Read the auto-configuration source** of the replaced component and its companions (search for `@ConditionalOnBean(<YourType>.class)` and `ObjectProvider<...Customizer>`).
5. **Write a test** that asserts the important metrics and health components exist, so it does not regress again:

```java
@SpringBootTest
class ObservabilityContractTest {
    @Autowired MeterRegistry registry;
    @Autowired HealthEndpoint health;

    @Test
    void poolMetricsAndDbHealthExist() {
        assertThat(registry.find("hikaricp.connections.active").gauge()).isNotNull();
        assertThat(health.healthForPath("db")).isNotNull();
    }
}
```

### Fixes

- **Customise instead of replacing**: use builders and customizers (`RestClient.Builder` injected, `HikariDataSource` from `DataSourceProperties.initializeDataSourceBuilder()`).
- If you must replace, **register the companions yourself** (for example a `DataSourcePoolMetadataProvider`, a `HealthContributor`).
- Keep the **original type** when wrapping, or let the wrapper expose the original (`unwrap`).

## Q39. A property is present, but `@Value` does not inject the expected value. What would you check?

### Checklist

| # | Check | Example of the mistake |
|---|---|---|
| 1 | **Is the class a Spring bean?** | Object created with `new`: no injection at all (field is `null`) |
| 2 | **Placeholder syntax** | `@Value("shop.timeout")` injects the literal text. Must be `"${shop.timeout}"`. `#{...}` is SpEL, not a property |
| 3 | **Exact key name** | `@Value` supports less relaxed binding: use the canonical kebab-case form, `${shop.max-items}`, as in the file |
| 4 | **Is the property in the active configuration?** | It is in `application-prod.yml` but `prod` is not active; or the file is not on the classpath (wrong folder, not packaged) |
| 5 | **Is a higher-priority source overriding it?** | An environment variable `SHOP_MAXITEMS=10` from an old deployment (Q24) |
| 6 | **When is it read?** | Field injection happens **after** the constructor: reading the field in the constructor gives `null`/default. Use constructor injection or `@PostConstruct` |
| 7 | **Static field** | `@Value` on a `static` field is not injected |
| 8 | **Default hides the problem** | `${shop.timeout:5s}` silently uses `5s` when the key is misspelled |
| 9 | **YAML typing** | `version: 1.10` arrives as `1.1`; `code: 010` may arrive as `8`. Quote values |
| 10 | **Bean created too early** | `@Value` in a `BeanFactoryPostProcessor`, or in a `@Configuration` class that defines one through a non-static `@Bean`, may not be resolved. Make such `@Bean` methods `static` |
| 11 | **Profile-specific bean or test overrides** | `@TestPropertySource`, `@SpringBootTest(properties=...)` win in tests |
| 12 | **`@PropertySource` with YAML** | `@PropertySource("classpath:x.yml")` does not read YAML by default |

### How to find the truth quickly

- `/actuator/env/shop.max-items` lists the value in **each** property source and which one wins.
- In code: `environment.getProperty("shop.max-items")` in a debugger.
- If it is unresolvable, startup fails with "Could not resolve placeholder 'shop.max-items'" (unless a default is given).

### The longer-term fix

Move to a validated `@ConfigurationProperties` class (Q15, Q29): misspelled keys are visible in IDE metadata, required values fail at startup, and values appear in `/actuator/configprops`.

## Q40. A `@ConfigurationProperties` object contains defaults or missing values instead of the expected configuration. How would you investigate registration, binding, naming, and validation?

### 1. Registration: is the class actually bound by Spring?

- Registered through `@ConfigurationPropertiesScan`, `@EnableConfigurationProperties(MyProps.class)`, or `@Component` on the class? If not, nothing binds it.
- Created with **`new MyProps()`** somewhere (in a test or a `@Bean` method without `@ConfigurationProperties`): you get plain defaults.
- Check `/actuator/configprops`: is the bean listed with its prefix? If not, it is not registered.

### 2. Binding: can the binder set the values?

| Problem | Effect |
|---|---|
| JavaBean style **without setters** | Values cannot be set; defaults remain |
| Nested object field is `null` and has no setter | Nested values lost. Initialise it (`private final Retry retry = new Retry();`) |
| Record / constructor binding with **more than one constructor** | Use `@ConstructorBinding` on the right one |
| Wrong type, e.g. `int` for `"5s"` | Startup fails with a conversion error (good) |
| `ignoreUnknownFields = true` (default) | Misspelled keys are **ignored silently** |

### 3. Naming: does the key match?

- **Prefix** exactly as written in the annotation: `@ConfigurationProperties("shop.payment")` vs `shop.payments` in YAML.
- Prefix must be **kebab-case** in the annotation (`shop.payment-gateway`, not `shop.paymentGateway`).
- YAML **indentation**: a property indented under the wrong parent creates a different key.
- **Map keys** with dots need brackets: `"[eu.west]": ...`.
- Environment variables: `SHOP_PAYMENT_MAXATTEMPTS` (no dashes, upper case, underscores for dots).

### 4. Validation: is it checked at all?

- `@Validated` present on the class, and `spring-boot-starter-validation` on the classpath?
- Nested objects need **`@Valid`** to be validated.
- Without validation, a missing required value is silently `null` or default.

### 5. Is the value coming from the source you think?

`/actuator/configprops` shows each property **with its origin** (for example `"origin": "class path resource [application.yml] - 12:15"` or `"System Environment Property \"SHOP_PAYMENT_TIMEOUT\""`), when `show-values` permits.

### A test that catches this early

```java
class PaymentPropertiesTest {
    private final ApplicationContextRunner runner = new ApplicationContextRunner()
            .withUserConfiguration(TestConfig.class);

    @EnableConfigurationProperties(PaymentProperties.class)
    static class TestConfig { }

    @Test
    void bindsNestedValues() {
        runner.withPropertyValues("shop.payment.provider=stripe",
                                  "shop.payment.retry.max-attempts=7")
              .run(ctx -> assertThat(ctx.getBean(PaymentProperties.class)
                      .retry().maxAttempts()).isEqualTo(7));
    }
}
```

Consider `ignoreUnknownFields = false` for critical properties, so a misspelled key **fails** startup.

## Q41. You edit `application.properties`, but production behavior does not change. How would you trace the effective property value and its source?

### Step 1: did your edit reach production at all?

| Question | How to check |
|---|---|
| Was the file **inside the JAR** edited, and was a **new build deployed**? | Compare `/actuator/info` build version and Git commit with your change |
| Is production even reading that file? | Many deployments use an **external** file (`./config/application.properties`), ConfigMap or Config Server that overrides the packaged one |
| Was the pod / process **restarted**? | Properties are read at startup unless refresh is in place (Q33) |
| Did you edit the right **module** or the test resources? | `src/test/resources/application.properties` is not in the JAR |

### Step 2: find the effective value and its source

```bash
curl -u ops https://shop-internal:9090/actuator/env/shop.discount.max
```

```json
{
  "property": { "source": "systemEnvironment", "value": "******" },
  "propertySources": [
    { "name": "systemEnvironment",
      "property": { "value": "******",
                    "origin": "System Environment Property \"SHOP_DISCOUNT_MAX\"" } },
    { "name": "Config resource 'class path resource [application.properties]' ...",
      "property": { "value": "******",
                    "origin": "class path resource [application.properties] - 14:19" } }
  ]
}
```

(Values are masked unless `show-values` allows them for authorised users.) This shows that an **environment variable** wins over your file.

### Common culprits

- An **environment variable** set in the Kubernetes Deployment or Helm values (`SHOP_DISCOUNT_MAX`).
- `--` **command-line arguments** in the container `args`.
- **Profile-specific** file (`application-prod.properties`) defines the same key.
- **`application.yml`** and **`application.properties`** both present: `.properties` wins (Q25), or the other way round when they are in different locations.
- `spring.config.location` set, which **replaces** default locations.
- **Spring Cloud Config / Vault** value overriding local files.
- The code reads the value **once** and caches it, or the bean is `@ConditionalOnProperty` (needs restart).

### Step 3: prevent it

- Make the **effective configuration visible** in deployment manifests (one place per environment).
- Log important resolved settings at startup (without secrets).
- Keep `/actuator/env` and `/actuator/configprops` available to on-call engineers (secured).

## Q42. An application unexpectedly uses development settings in production. How would you investigate profile activation and configuration precedence?

### Step 1: which profiles are actually active?

- Startup log: "The following 1 profile is active: "dev"" or "No active profile set, falling back to 1 default profile: "default"".
- `/actuator/env`: the `activeProfiles` field.

### Step 2: where did the profile come from?

Profile settings follow normal precedence. Check every source:

| Source | Example |
|---|---|
| Command line | `--spring.profiles.active=dev` in a start script or container `args` |
| Environment | `SPRING_PROFILES_ACTIVE=dev` in the Dockerfile, Helm chart, CI/CD template |
| System property | `-Dspring.profiles.active=dev` in `JAVA_TOOL_OPTIONS` |
| **Packaged `application.yml`** | `spring.profiles.active: dev` committed for convenience: **active everywhere unless overridden** |
| `spring.profiles.include` / groups | `include: dev-tools` in the base file |
| Build tools | Maven profile filtering that writes `dev` into resources at build time |
| Test config leaked | `@ActiveProfiles` only in tests, but `application.yml` copied from test resources |

### Step 3: which settings are "development" ones?

Even with `prod` active, dev values appear when:

- **`prod` file does not define the key**, so the base file's **dev-oriented default** is used (for example `spring.datasource.url=jdbc:h2:mem:...` in `application.yml`).
- Both `dev` and `prod` are active, and `dev` is **listed later**, so it wins (Q27).
- An **H2 or DevTools** dependency is on the production classpath (H2 in `compile` scope triggers the embedded DataSource when no URL is set).
- A `@Profile("!prod")` bean active because the profile name is actually `production`.

### Step 4: fix it structurally

1. **Base `application.yml` contains production-safe defaults** only; developer conveniences go to `application-dev.yml`.
2. **Never set `spring.profiles.active` in a packaged file.** Set it in the deployment.
3. Make production **fail if critical settings are missing** (validated properties without dev defaults).
4. Add a **startup guard** that fails if a development profile is active in a production cluster (example below).
5. Keep H2 and DevTools in **test/developmentOnly** scopes.
6. Add a deployment **smoke test** that calls `/actuator/info` or `/actuator/env` and asserts the expected profile.

```java
// Not a @Component: this event fires before the context exists. Register it with
// app.addListeners(new ProfileGuard()) or under ApplicationListener in spring.factories.
class ProfileGuard implements ApplicationListener<ApplicationEnvironmentPreparedEvent> {
    @Override
    public void onApplicationEvent(ApplicationEnvironmentPreparedEvent e) {
        var env = e.getEnvironment();
        boolean prodCluster = "prod".equals(env.getProperty("platform.environment"));
        if (prodCluster && env.matchesProfiles("dev")) {
            throw new IllegalStateException("dev profile active in production");
        }
    }
}
```

## Q43. An application runs correctly from an IDE but fails as an executable JAR. How would you investigate packaging, dependencies, resources, and class loading?

### Why the two differ

| In the IDE | As `java -jar app.jar` |
|---|---|
| Classes and resources are **plain files** in `target/classes` | Everything is **inside a JAR**, dependencies are **nested JARs** |
| Classpath built by the IDE (may include `provided`, `test` or `developmentOnly` items) | Classpath built from the packaged `BOOT-INF/lib` only |
| Working directory = project folder | Working directory = wherever the JAR is started |
| IDE's JDK | The server's JDK |

### Investigation by category

**1. Resources**

```java
// Works in IDE, fails in JAR: a resource inside a JAR is not a File
// FileNotFoundException
File f = new ClassPathResource("templates/invoice.html").getFile();

// Works in both:
Resource tpl = new ClassPathResource("templates/invoice.html");
try (InputStream in = tpl.getInputStream()) { ... }
```

Also check:

- Is the resource in `src/main/resources` (not `src/test/resources` or a folder only the IDE marks as a resource root)? `jar tf app.jar | grep invoice` shows what is packaged.
- **Case sensitivity**: `Invoice.html` vs `invoice.html` works on Windows/macOS, fails inside a JAR and on Linux.
- Paths built with `\` on Windows.
- Files expected **next to the project** (`./config/app.yml`) that do not exist where the JAR runs.

**2. Dependencies**

- `provided` / `compileOnly` / `developmentOnly` dependencies are on the IDE classpath but **not packaged**. `jar tf app.jar | grep BOOT-INF/lib` lists what is.
- **Version differences**: the IDE resolved one version, the build another (stale IDE import). Run `mvn dependency:tree` and compare.
- **Duplicate classes** in two JARs: the IDE classpath order differs from `BOOT-INF/classpath.idx`, so a different copy wins. Find duplicates with the Maven Enforcer `banDuplicateClasses` rule.

**3. Class loading**

- Code that uses `ClassLoader.getSystemClassLoader()` or assumes a `URLClassLoader` fails: in a Boot JAR, application classes are loaded by Boot's `LaunchedClassLoader`. Use `Thread.currentThread().getContextClassLoader()` or the class's own loader.
- Libraries that **scan the classpath as a file system** or need a real file (some native libraries, old JasperReports, JRuby) may need the JAR unpacked: configure `requiresUnpack` in the Boot Maven/Gradle plugin.
- Old launcher class names in scripts (Boot 3.2 moved `JarLauncher`, see Q9).

**4. Packaging and runtime**

- Was the JAR **repackaged** by the Boot plugin? A plain JAR gives "no main manifest attribute".
- Is the right **main class** chosen (several `main` methods)? Set `mainClass` in the plugin.
- Different **JDK version** or missing JVM options (`--add-opens`, `-Xmx`) compared with the IDE run configuration.
- **Active profile** set in the IDE run configuration but not in production (Q42).

### Useful tools

```bash
jar tf app.jar | less                         # what is inside
java -jar app.jar --debug                     # condition report
java -verbose:class -jar app.jar | grep Foo   # which JAR a class came from
java -Djarmode=tools -jar app.jar extract     # unpack (Boot 3.3+), then run the result
```

Best prevention: **CI runs integration tests against the packaged JAR or container image**, not only from the IDE or `mvn test`.

## Q44. Startup time increases from 15 seconds to several minutes. How would you identify expensive initialization and verify an improvement?

### Step 1: measure, don't guess

**Startup timeline from Spring itself**

```java
public static void main(String[] args) {
    SpringApplication app = new SpringApplication(ShopApplication.class);
    app.setApplicationStartup(new BufferingApplicationStartup(10_000));
    app.run(args);
}
```

`GET /actuator/startup` returns each step (`spring.beans.instantiate` with the bean name, `spring.context.config-classes.parse`, and so on) with its **duration**. Sort by duration to find the slowest beans.

**Other tools**

| Tool | Shows |
|---|---|
| Log timestamps (`--debug` off, INFO on) | Long gaps between lines |
| **Thread dumps** taken every few seconds during startup (`jcmd <pid> Thread.print`) | What the main thread is waiting on: network, lock, DNS, SQL |
| **Java Flight Recorder** (`-XX:StartFlightRecording`) | CPU hot spots, I/O, class loading, GC |
| `-Xlog:class+load` count | Huge increase in classes loaded (new dependency) |
| Git history | What changed between the 15 s and the slow version |

### Step 2: typical causes

| Cause | Sign |
|---|---|
| **Remote calls in bean creation**: config server, secrets manager, partner API, with timeouts and retries | Thread dump: waiting on a socket read; gaps of exactly 30 s or 60 s = timeouts |
| **Database at startup**: Flyway migrations, Hibernate metadata/schema validation, cache warm-up queries | Long `entityManagerFactory` or `flywayInitializer` step |
| **DNS / network issues** (unresolvable host, IPv6 tried first) | Delays in `InetAddress` |
| **Large classpath scanning**: `@ComponentScan` of a huge package, Hibernate entity scanning | Long `config-classes.parse` step |
| **New dependency** bringing many auto-configurations | Condition report shows new positive matches |
| **Expensive `@PostConstruct` / `SmartInitializingSingleton` / runners** | One bean dominates |
| **Lock contention or slow disk**, JIT warm-up on few CPUs | CPU limits in containers (0.5 CPU makes startup very slow) |
| Kafka / messaging clients waiting for brokers | Waiting in client metadata fetch |

### Step 3: improvements

- Remove or make **lazy/async** the expensive work; move warm-up after readiness control (Category 9, Q45 and Q47).
- Set **short timeouts** for remote calls at startup.
- Limit scanning to the right packages; remove unused starters.
- Use `spring.main.lazy-initialization=true` carefully (moves cost to first requests; good for dev, risky for production).
- Give the container **more CPU during startup** (CPU requests vs limits).
- JVM-level speedups: **Class Data Sharing** (Boot 3.3+ supports CDS training runs), **AOT cache** on Java 24+ (Boot 3.5+), **CRaC** checkpoint/restore, or **GraalVM native image** for very fast starts (with build-time trade-offs).

### Step 4: verify the improvement

- Measure **several runs** in the **same environment** (same CPU limits, same data), and compare medians, not one run.
- Compare `/actuator/startup` before and after for the targeted bean.
- Add a **startup-time budget** check in CI or in the deployment pipeline (fail or alert if startup goes above, say, 30 s), so regressions are caught early.
- Track `application.started.time` and `application.ready.time` metrics (Boot publishes both) on dashboards.

## Q45. Startup succeeds, but the first request fails because an external dependency is unavailable. How would you design startup checks and readiness behavior?

### Step 1: Clarify requirements

- Which dependencies are **critical** (the service is useless without them: its own database) and which are **optional** (recommendations, a partner quote API)?
- Should the service **refuse traffic** or **serve degraded responses** when a dependency is down?
- How does traffic reach the service: Kubernetes Service with readiness probes, a load balancer health check?
- What happens during a dependency outage **after** startup? (Startup and runtime behaviour should be consistent.)

### Step 2: Estimate scale

- Say 20 pods, a probe every 5 seconds: 4 health requests per second per pod type, and each readiness check might touch the database and two partners.
- **What this tells us:** readiness checks must be **cheap and cached** (no heavy queries), and a shared dependency outage must not make **all 20 pods unready at once** unless the service truly cannot work.

### Step 3: High-level design

```text
                 Kubernetes
   startupProbe  ->  /actuator/health/liveness   (generous: allows slow start)
   livenessProbe ->  /actuator/health/liveness   (app internals only: NO external deps)
   readinessProbe->  /actuator/health/readiness  (readinessState + critical deps)

App startup:
   context ready -> warm-up / connectivity checks (bounded time)
                 -> ReadinessState.ACCEPTING_TRAFFIC

Runtime:
   critical dep down  -> readiness DOWN -> removed from load balancing
   optional dep down  -> still ready; circuit breaker + fallback; metric + alert
```

### Step 4: Deep dive

**Health groups (Boot 3.x / 4.x)**

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true
      group:
        liveness:
          include: livenessState
        readiness:
          include: readinessState,db,paymentGateway
```

**Critical dependency check, cheap and cached**

```java
@Component("paymentGateway")
class PaymentGatewayHealth implements HealthIndicator {
    private final PaymentClient client;
    private volatile Health last = Health.unknown().build();

    PaymentGatewayHealth(PaymentClient client) { this.client = client; }

    @Scheduled(fixedDelay = 10_000)        // background check (needs @EnableScheduling)
    void refresh() {
        last = client.ping(Duration.ofMillis(500))
                ? Health.up().build()
                : Health.down().withDetail("reason", "ping failed").build();
    }

    @Override
    public Health health() { return last; }             // probe never waits on the network
}
```

(Boot 3.x imports `org.springframework.boot.actuate.health.*`; Boot 4 moved these to `org.springframework.boot.health.contributor`.)

**Warm-up before taking traffic**

```java
@Component
class Warmup {
    private final ApplicationEventPublisher events;
    private final PaymentClient payments;
    // constructor omitted

    @EventListener(ApplicationReadyEvent.class)
    void warmUp() {
        AvailabilityChangeEvent.publish(events, this, ReadinessState.REFUSING_TRAFFIC);
        payments.openConnections();                     // TLS handshakes, connection pool
        AvailabilityChangeEvent.publish(events, this, ReadinessState.ACCEPTING_TRAFFIC);
    }
}
```

**Optional dependencies: degrade, don't fail**

- Short timeouts, a **circuit breaker** (Resilience4j) and a **fallback** ("recommendations unavailable").
- Not part of readiness; visible through metrics and alerts.

**Rules**

1. **Liveness never checks external systems.** If it did, a database outage would make Kubernetes **restart every pod**, making things worse.
2. **Readiness includes only truly critical dependencies.** Otherwise one partner's outage removes all pods from service, even for requests that don't need that partner.
3. **First-request failures** after readiness usually mean the check did not exercise the real path (DNS, TLS, credentials). Make the check use the same client and credentials.
4. Use **retries with back-off** for idempotent calls, so a brief blip does not fail the request.

### Step 5: Trade-offs and bottlenecks

| Choice | Benefit | Cost |
|---|---|---|
| Readiness includes the DB | No traffic to pods that cannot serve | DB outage = full outage (it already is, honestly) |
| Readiness excludes optional partners | Service stays up in degraded mode | Need fallback logic and clear UX |
| Cached health checks | Probes are cheap | Up to 10 s stale |
| Fail startup if critical dep is down | Simple | Crash loops during dependency outages; slower recovery |
| Start anyway, readiness DOWN until connected | Pods ready as soon as dep recovers | More states to reason about |

### Before/after: how an answer sounds

**Before**

> "I'd add a health check for the external service."

**After**

> "Liveness checks only the app itself. Readiness includes the critical dependencies, using cached background checks with short timeouts, and the app publishes REFUSING_TRAFFIC until warm-up finishes. Optional dependencies are behind circuit breakers with fallbacks and alerts, not in readiness, so one partner outage does not take the whole service out."

### Remember this

**Liveness = "am I broken?", readiness = "can I serve now?". Never let an external dependency decide liveness.**

### Quick self-check

The database is down for 2 minutes. What should happen to the pods?

*(Answer: Readiness goes DOWN, so they stop receiving traffic, but liveness stays UP, so Kubernetes does not restart them. When the database recovers, readiness goes UP and traffic returns without restarts.)*

## Q46. How would you choose a Spring Boot major version for an existing application, considering compatibility, support, dependencies, and migration effort?

### Decision factors

| Factor | Questions to ask |
|---|---|
| **Support window** | Is our current line still getting **free (OSS) security fixes**? Spring Boot gives each minor release about **13 months** of OSS support; commercial support lasts longer. Example: Boot **3.5** OSS support ended in **June 2026**; Boot **4.0** (November 2025) has a short OSS window, and **4.1** is the newer 4.x line. Always check the official support page before deciding |
| **Java version** | Boot 3.x and 4.x need **Java 17+**; Boot 4 is tested with up to Java 25. Can our runtime platform and build images move? |
| **Jakarta EE** | Boot 3 moved to `jakarta.*` (EE 10); Boot 4 to **EE 11** (Servlet 6.1). Does our server/library list support that? |
| **Dependencies** | Do all key libraries have compatible versions: Spring Cloud release train (2025.0 for Boot 3.5, 2025.1 for Boot 4.0), Jackson 3 readiness, Hibernate 7, Kafka, internal starters, vendor SDKs, Undertow (gone in Boot 4)? |
| **Platform** | Does the company's internal starter / platform BOM support the target? |
| **Migration effort** | Size of codebase, test coverage, number of services, team capacity |
| **Benefits** | Virtual threads, observability, structured logging, AOT/CDS, API versioning, newer Hibernate features |
| **Risk appetite** | A `.0` release vs a release that has had a few patch versions |

### Typical recommendation

1. **Never stay on an unsupported line** for internet-facing services; security fixes matter more than features.
2. **Move to the latest minor of your current major first** (for example 3.5.x), fix all **deprecation warnings**: those are exactly what the next major removes.
3. Choose the **newest generally available major** that all critical dependencies support, preferably after its first few patch releases.
4. For a large estate, **pilot** on one or two representative services, produce a migration playbook, then roll out.
5. If dependencies block the move, buy time with **commercial support** for the old line, and track the blockers with owners and dates.

### Present it as a decision record

```text
Decision: Upgrade order-service from Boot 3.5 to Boot 4.1
Why: 3.5 OSS support ended June 2026; Spring Cloud 2025.1 available;
     our libraries already support Jackson 3
Blockers: internal audit-starter (Boot 4 build ready in sprint 42),
          Undertow -> Tomcat switch
Effort: 2 sprints for pilot, then ~3 days per service with the playbook
Rollback: previous image + config kept for 2 weeks (see Q50)
```

## Q47. What would you investigate when migrating from Spring Boot 2 to Spring Boot 3, including Java requirements and Jakarta-related changes?

### Preparation

1. **Upgrade to Boot 2.7.x first** and fix every deprecation warning.
2. Move to **Java 17** while still on 2.7 (separates the two risks).
3. Inventory **third-party libraries** for Jakarta-compatible versions.
4. Add `spring-boot-properties-migrator` (temporarily) to report renamed properties at startup.
5. Use **OpenRewrite** recipes (`UpgradeSpringBoot_3_0`) to automate most mechanical changes.

### Main areas to investigate

| Area | What changed | What to do |
|---|---|---|
| **Java baseline** | Java 17 minimum | Update build images, CI, runtime, `--add-opens` flags |
| **Jakarta EE 9/10** | `javax.persistence`, `javax.servlet`, `javax.validation`, `javax.annotation` became **`jakarta.*`** | Change imports; upgrade libraries (Hibernate 6, Tomcat 10, Jetty 11+). Libraries still on `javax.*` **will not work** (old Springfox Swagger: move to springdoc-openapi 2) |
| **Spring Framework 6** | Many deprecated APIs removed | Fix compile errors; `HttpMethod` became a class |
| **Spring Security 6** | `WebSecurityConfigurerAdapter` removed; `authorizeRequests` to `authorizeHttpRequests`; `antMatchers` to `requestMatchers` | Rewrite security configuration as `SecurityFilterChain` beans; test every endpoint's access rules |
| **Hibernate 6** | New query engine, changed type handling, ID generator defaults, `org.hibernate.orm` group | Run integration tests on real queries; check native queries and custom types |
| **Auto-configuration registration** | `spring.factories` key for auto-configuration **ignored** | Move internal starters to `AutoConfiguration.imports` (Q19) |
| **Properties** | Renames, e.g. `spring.redis.*` to `spring.data.redis.*`, metrics export under `management.<product>.metrics.export.*` | Properties migrator reports them |
| **Web** | **Trailing slash matching disabled**: `/orders/` no longer matches `/orders` | Fix clients or add explicit mappings |
| **Observability** | Spring Cloud Sleuth **not supported**; Micrometer Tracing + Observation API | See Q49 |
| **Actuator** | `httptrace` renamed `httpexchanges`; values in `env`/`configprops` masked by default; JMX exposes only `health` | Update dashboards and scripts |
| **HTTP clients** | `RestTemplate` uses **Apache HttpClient 5** (4.x dropped) | Update client customisation code |
| **Logging** | Default date format became ISO-8601 | Check log parsers |
| **Spring Cloud** | Needs release train 2022.0+ | Upgrade together |
| **Native / AOT** | New optional support (GraalVM) | Only if you want it |

### Verification

- Full test suite plus **contract tests** for APIs (trailing slashes, JSON format, error responses).
- **Security tests** for each role and endpoint.
- Compare **metrics, health and logs** between old and new in staging (names changed).
- Canary release (Q50).

## Q48. What would you verify when migrating from Spring Boot 3 to Spring Boot 4, particularly around dependency compatibility, serialization, and configuration modules?

Spring Boot 4.0 was released in **November 2025**, built on **Spring Framework 7** and **Jakarta EE 11**. The official migration guide (on the Spring Boot GitHub wiki) is the reference; the main areas are below.

### Preparation

1. Upgrade to the **latest Boot 3.5.x**, remove all deprecation warnings (APIs deprecated in 3.x are removed in 4.0).
2. Check **Spring Cloud** (2025.1 release train for Boot 4.0) and every major library for Boot 4 / Framework 7 support.
3. Use OpenRewrite recipes and the properties migrator again.

### 1. Dependency compatibility and modular configuration

| Change | Verify |
|---|---|
| **Modular Boot**: the large `spring-boot-autoconfigure` jar is split into **focused modules** (for example `spring-boot-webmvc`, `spring-boot-data-jpa`), with new package names for auto-configuration classes | Imports of Boot classes in your code and tests; `exclude`/`excludeName` strings (Q21); internal starters that reference Boot auto-configurations in `after = ...` |
| **Starter renames**: technology-specific starters (for example `spring-boot-starter-webmvc`), and **test starters per technology** (`spring-boot-starter-webmvc-test`) | Build files. Deprecated **"classic" starters** can bridge the migration, but plan to move off them |
| **Jakarta EE 11** (Servlet 6.1, JPA 3.2, Bean Validation 3.1) | Server and library compatibility |
| **Undertow removed** (no Servlet 6.1 version) | Switch to Tomcat or Jetty; retest server tuning |
| **Hibernate 7**, newer Kafka, Micrometer, etc. | Integration tests for persistence and messaging |
| **Test changes**: `@MockBean`/`@SpyBean` (deprecated in 3.4) are **removed**; use `@MockitoBean`/`@MockitoSpyBean`. Some test helpers (MockMvc, `TestRestTemplate`, `WebTestClient`) need an explicit `@AutoConfigure...` annotation with `@SpringBootTest` | Test compilation and test context setup |
| **Null-safety**: JSpecify annotations across Spring APIs | Kotlin code and null-checking tools may report new issues |
| **Build tools**: newer minimum Gradle and Kotlin versions | CI images |

### 2. Serialization (Jackson 3)

Boot 4 uses **Jackson 3** by default:

- New Maven group **`tools.jackson`** and package **`tools.jackson.databind`**. The **annotations** (`@JsonProperty`, `@JsonIgnore`) keep the old `com.fasterxml.jackson.annotation` package, so annotated DTOs mostly keep working.
- `ObjectMapper` usage moves towards the immutable **`JsonMapper`** built with a builder; customizer types change (`JsonMapperBuilderCustomizer`).
- **Default behaviours changed** in Jackson 3 (for example date/time handling and some features' defaults). These change the **JSON on the wire**, which can break clients silently.
- Custom serializers, deserializers and modules must be ported.
- A **temporary Jackson 2 bridge** (`spring-boot-jackson2` module) exists for gradual migration; treat it as short-term.

**Verify with contract tests:** record JSON responses and events from the Boot 3 version (golden files, Pact or Spring Cloud Contract), and compare them byte-for-byte with Boot 4 output. Also check **messages in Kafka, Redis caches, and stored JSON columns**: old data must still deserialize.

### 3. Configuration

- Run with `spring-boot-properties-migrator` to list **renamed or removed properties**.
- Compare `/actuator/configprops` and `/actuator/env` (effective configuration) between the old and new versions in staging.
- Check `EnvironmentPostProcessor` implementations (moved to `org.springframework.boot.EnvironmentPostProcessor`) and other `spring.factories` entries.
- Check Actuator and health imports (health moved to its own module and package).

### 4. Other Framework 7 changes worth checking

- **Spring Security 7**: older configuration styles removed; lambda DSL only.
- New built-in **API versioning**, **HTTP service clients** (`@ImportHttpServices`), and **resilience annotations** (`@Retryable`, `@ConcurrencyLimit`) in the core framework: opportunities, not obligations.
- Observability: the new `spring-boot-starter-opentelemetry` (Q49).

### Remember this

**For Boot 4, the riskiest change is the one that compiles fine: JSON output.** Protect it with contract tests before you upgrade.

## Q49. How would you migrate an application's tracing setup when its existing Spring Cloud Sleuth integration is no longer appropriate for the target Spring Boot version?

### Background

- **Spring Cloud Sleuth** works only with **Boot 2.x** (its last line is 3.1.x). It is **not supported on Boot 3+**.
- Its replacement is **Micrometer Tracing** (a tracing facade) plus the **Micrometer Observation API**, auto-configured by Spring Boot Actuator. It uses a **bridge** to a tracer (OpenTelemetry or Brave) and an **exporter** (OTLP, Zipkin).

### Step 1: inventory what Sleuth did for you

| Sleuth feature | Check in your code / config |
|---|---|
| Automatic HTTP server/client spans | Which clients: `RestTemplate`, `WebClient`, Feign, Kafka, JDBC? |
| Trace IDs in logs (MDC) | Log patterns and log parsing rules |
| Propagation format (**B3** by default in Sleuth) | Which other services read the headers? |
| Baggage fields | `spring.sleuth.baggage.*` |
| Manual spans: `Tracer`, `@NewSpan`, `@ContinueSpan` | Code imports `org.springframework.cloud.sleuth` |
| Async propagation (`@Async`, executors) | Custom executors |
| Sampling | `spring.sleuth.sampler.probability` |

### Step 2: new dependencies (Boot 3.x)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-otel</artifactId>   <!-- or -bridge-brave -->
</dependency>
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-otlp</artifactId>       <!-- or zipkin reporter -->
</dependency>
```

In **Boot 4**, the new `spring-boot-starter-opentelemetry` brings the OpenTelemetry API, the Micrometer OTel bridge and the OTLP export pieces in one starter.

### Step 3: map the configuration

```yaml
management:
  tracing:
    sampling:
      probability: 0.1            # was spring.sleuth.sampler.probability (default 0.1)
    propagation:
      type: w3c,b3                # produce both during the transition (see below)
    baggage:
      remote-fields: tenant-id
      correlation:
        fields: tenant-id         # copy baggage into the MDC for logs
  otlp:
    tracing:
      endpoint: http://otel-collector:4318/v1/traces
```

### Step 4: handle the propagation format (the risky part)

Sleuth defaulted to **B3** headers; Micrometer Tracing defaults to **W3C `traceparent`**. In a fleet where services migrate one by one, traces **break into pieces** if one side sends W3C and the other only reads B3.

**Plan:** configure migrated services to **send both** (`type: w3c,b3`) and accept both, until all services are migrated, then switch to W3C only.

### Step 5: update code

| Sleuth | Micrometer |
|---|---|
| `org.springframework.cloud.sleuth.Tracer` | `io.micrometer.tracing.Tracer` |
| `@NewSpan` / `@ContinueSpan` | Same annotations exist in Micrometer Tracing (needs the aspect), or prefer **`@Observed`** for metrics + traces |
| Manual span | `Observation.createNotStarted("order.place", registry).observe(() -> ...)` |
| Clients instrumented automatically | Clients must be built from **Boot's builders** (`RestTemplateBuilder`, `RestClient.Builder`, `WebClient.Builder`); `new RestTemplate()` is **not** instrumented |
| Kafka | `spring.kafka.template.observation-enabled=true`, `spring.kafka.listener.observation-enabled=true` |
| `@Async` / custom executors | Use Boot's auto-configured executor, or a `ContextPropagatingTaskDecorator` (needs `io.micrometer:context-propagation`) |
| Reactor | `Hooks.enableAutomaticContextPropagation()` or `spring.reactor.context-propagation=auto` |

### Step 6: logs

Boot 3.2+ adds trace and span IDs to the default log pattern automatically (`logging.pattern.correlation`). Update log-parsing rules if the format differs from Sleuth's `[app,traceId,spanId]`.

### Step 7: verify

- In staging, follow one request across services in the tracing UI: one trace, no gaps.
- Check async paths: Kafka consumers, `@Async` methods, scheduled jobs.
- Compare span counts and sampling rate with before.
- Confirm log lines carry trace IDs, and the log platform links to traces.

## Q50. How would you plan, test, and roll out a Spring Boot upgrade while detecting configuration regressions and preserving a rollback path?

### Step 1: Clarify requirements

- **Scope:** how many services, which versions (for example 3.5 to 4.1), shared internal starters?
- **Constraints:** zero downtime? Release freeze windows? Regulated change process?
- **Rollback promise:** within minutes, without data loss.
- **Success criteria:** same error rate and latency, same metrics/health/logs available, no API contract change.

### Step 2: Estimate scale

- Say 40 services, 4 teams, shared platform starter.
- A pilot takes about two sprints; with a playbook, each further service takes a few days.
- **What this tells us:** upgrade the **platform starter and BOM first**, pilot on 2 representative services, then roll out in waves; automation (OpenRewrite) pays off at this size.

### Step 3: High-level plan

```text
Phase 0  Prepare     latest 3.5.x, zero deprecations, Java version ready,
                     dependency inventory, contract tests and config snapshots added
Phase 1  Platform    internal starters + BOM released for the new Boot version
Phase 2  Pilot       2 services: upgrade, full test, canary in production
Phase 3  Waves       remaining services, low-risk first, using the playbook
Phase 4  Clean up    remove bridges (classic starters, Jackson 2 module),
                     properties migrator, B3 propagation, etc.
```

### Step 4: Deep dive

**Testing**

| Test type | Catches |
|---|---|
| Unit + integration tests (Testcontainers for DB, Kafka) | Code and persistence behaviour |
| **API contract tests / golden JSON files** | Serialization changes (Jackson 3), error format, trailing slashes |
| **Security tests per endpoint and role** | Changed security defaults |
| **Message compatibility tests** | New version reads messages and cached/stored JSON written by the old one, and vice versa |
| **Performance smoke test** | Startup time, latency, memory |
| Test against the **packaged image**, not just the IDE | Packaging and class loading (Q43) |

**Detecting configuration regressions**

1. **Snapshot effective configuration** from the old version in staging: `/actuator/configprops`, `/actuator/env` (keys and sources; mask secrets), `/actuator/conditions` positive matches, `/actuator/beans` names, `/actuator/metrics` names, health components.
2. Take the same snapshots from the new version and **diff them** automatically (example below).
3. Run with `spring-boot-properties-migrator` in staging to report renamed/removed keys, then remove it.
4. **Observability contract test** (Q38): required metrics and health components must exist.

Example diff output:

```text
configprops: spring.data.redis.timeout  2s -> (missing)   <- renamed, not migrated
conditions:  DataSourcePoolMetricsAutoConfiguration  matched -> not matched
metrics:     hikaricp.connections.*  present -> missing
health:      components [db, redis, diskSpace] -> [db, diskSpace]
```

**Rollout**

- **Canary**: deploy the new version to 1 pod (or 5% traffic); compare error rate, latency percentiles, GC/memory, and business metrics (orders per minute) against the old pods for a defined period.
- Then 25%, 50%, 100%, with **automatic rollback** on alert thresholds (Argo Rollouts / Flagger style analysis).
- Old and new versions **run side by side** during the canary, so everything they share (database schema, messages, caches) must work for **both**.

**Preserving the rollback path**

| Risk to rollback | Protection |
|---|---|
| Old image deleted | Keep previous image and Helm values/manifests versioned and deployable |
| **Database migrations** incompatible with the old version | Use **expand/contract**: only additive changes during the upgrade; destructive changes in a later release |
| **New serialization format** written to Kafka / Redis / DB | Ensure the old version can read it (contract tests in both directions), or keep the format unchanged until rollback is no longer needed |
| Config changed for the new version only | Keep configuration **backward compatible** or versioned with the release |
| Session or cache data | Namespace caches by version if formats differ |

### Step 5: Trade-offs and bottlenecks

| Choice | Benefit | Cost |
|---|---|---|
| Upgrade many services at once | Fast | Large blast radius, hard to find which change broke what |
| Waves with a pilot | Learn first, playbook | Takes longer; two versions coexist for a while |
| Bridges (classic starters, Jackson 2) | Smaller first step | Must be removed later: technical debt with a deadline |
| Long canary | More confidence | Slower delivery, longer dual-version period |

Bottleneck: the **shared platform starter**. If it is late, every team is blocked. Upgrade it first, with its own tests on the new Boot version.

### Before/after: how an answer sounds

**Before**

> "We bump the Boot version, fix compile errors, run tests and deploy."

**After**

> "We first reach the latest 3.5 with zero deprecations, upgrade the platform starter, and pilot on two services. Contract tests guard the JSON and messages; snapshots of configprops, conditions, metrics and health are diffed between versions to catch silent configuration regressions. Rollout is canary with automatic rollback, and we keep the rollback path open by keeping database changes additive and serialization backward compatible."

### Remember this

**An upgrade is safe when you can prove nothing changed that you didn't intend (diffs and contract tests), and you can go back in minutes (compatible data, kept images).**

### Quick self-check

After the upgrade, everything is green, but the Grafana pool dashboard is empty. Which part of the plan should have caught it?

*(Answer: The configuration-regression diff of metrics names and conditions, and the observability contract test that requires `hikaricp.*` metrics, both run in staging before the canary.)*
