# Java Interview Answers

**Category 26: Backend Testing & Code Quality (15 Questions)**

# Questions

This set has **15 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic questions

**Q1.** What is a unit test, and how does it differ from an integration test?

**Q2.** What is the test pyramid, and how does it guide the balance between unit, integration, and end-to-end tests?

**Q3.** What is code coverage, and what does line coverage measure?

**Q4.** How does dependency injection make backend code easier to test?

**Q5.** How would you write a unit test for a Java service method, including setup, execution, and assertions?

## Intermediate questions

**Q6.** How would you use Mockito to verify that a dependency method was called exactly twice?

**Q7.** In what situations has PowerMock been used, and what alternatives or design changes would you consider before introducing it?

**Q8.** Would you use reflection to test a private method? What trade-offs and alternatives would you consider?

**Q9.** A build fails because code coverage is below the required threshold. How would you identify meaningful missing tests and improve coverage?

**Q10.** How would you perform functional testing of a newly developed API before handing it over to QA?

**Q11.** How would you perform data-driven API testing in Postman using multiple inputs and expected outcomes?

## Advanced and scenario-based questions

**Q12.** A service has high line coverage but still contains important business-logic defects. What weaknesses would you look for in its tests?

**Q13.** How would you test a distributed transaction or Saga, including partial failures, compensating actions, retries, and idempotency?

**Q14.** How would you test a file-upload API for large files, malformed input, interrupted uploads, and resource limits?

**Q15.** How would you maintain code quality across a backend team through reviews, automated checks, testing practices, and shared standards?

---

# Part 1: Basic Questions

Versions used in this file: **Java 21/25**, **Spring Boot 3.5 / 4.0** (`spring-boot-starter-test`, `@MockitoBean` replaces the deprecated `@MockBean`), **JUnit Jupiter 5.x/6.x** (same programming model), **Mockito 5**, **AssertJ**, **Testcontainers**, **WireMock**, **JaCoCo** and **PIT** (mutation testing). Running example: an `orders-service` with an `OrderService` that prices orders, reserves stock, takes payment and publishes events.

## Q1. What is a unit test, and how does it differ from an integration test?

### Meaning

- A **unit test** checks **one small unit of behaviour** (usually one class or method) **in isolation**. Its collaborators are replaced with test doubles (mocks, stubs, fakes). It runs in milliseconds, with no database, network, or Spring context.
- An **integration test** checks that **several real parts work together**: your code with the database, the Spring context, a message broker, an HTTP client and a real (or realistic) external service. It is slower but catches problems unit tests can't see (SQL errors, mapping mistakes, configuration, serialization, transactions).

| | Unit test | Integration test |
|---|---|---|
| Scope | One class/method | Several components, infrastructure |
| Dependencies | Mocked/stubbed | Real or containerised (Testcontainers), or HTTP stubs (WireMock) for third parties |
| Speed | Milliseconds | Seconds |
| Failure tells you | Exactly which logic is wrong | Something in the collaboration is wrong (needs investigation) |
| Typical tools | JUnit, Mockito, AssertJ | `@SpringBootTest`, `@DataJpaTest`, Testcontainers, MockMvc/WebTestClient, WireMock |
| Maven phase | `test` (Surefire, `*Test`) | `verify` (Failsafe, `*IT`) |

### Example: the same feature, two kinds of test

```java
// Unit test: discount logic only
class PriceCalculatorTest {
    @Test
    void appliesTenPercentForGoldCustomers() {
        var calc = new PriceCalculator();
        assertThat(calc.total(new BigDecimal("200.00"), Tier.GOLD))
                .isEqualByComparingTo("180.00");
    }
}
```

```java
// Integration test: repository + real PostgreSQL in a container
@DataJpaTest
@Testcontainers
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class OrderRepositoryIT {
    @Container @ServiceConnection
    static PostgreSQLContainer<?> db = new PostgreSQLContainer<>("postgres:17");

    @Autowired OrderRepository repository;

    @Test
    void findsOpenOrdersOfCustomerNewestFirst() {
        repository.save(order("C1", OPEN, "2026-12-01"));
        repository.save(order("C1", OPEN, "2026-12-05"));
        repository.save(order("C1", CLOSED, "2026-12-06"));

        assertThat(repository.findOpenByCustomer("C1"))
                .extracting(Order::getCreatedAt)
                .containsExactly(date("2026-12-05"), date("2026-12-01"));
    }
}
```

The unit test proves the discount rule; the integration test proves the JPQL query, mapping and ordering work on real PostgreSQL. Neither can replace the other.

## Q2. What is the test pyramid, and how does it guide the balance between unit, integration, and end-to-end tests?

### Meaning

The **test pyramid** is a guideline for the **proportion** of test types: many fast, cheap tests at the bottom; fewer slow, expensive tests at the top.

```text
              /\        End-to-end / UI tests: few, critical user journeys only
             /  \       (slow, brittle, expensive to diagnose)
            /----\
           /      \     Integration / component / contract tests: a good number
          /        \    (DB, messaging, HTTP layer, service boundaries)
         /----------\
        /            \  Unit tests: many
       /              \ (fast, precise, run on every change)
      /________________\
```

### How it guides decisions

| Level | What to test there | Example for orders-service |
|---|---|---|
| **Unit** | Business rules, calculations, validation, state transitions, edge cases | Pricing, discount rules, order state machine, refund limits |
| **Integration / component** | Persistence, queries, transactions, serialization, Spring wiring, messaging, HTTP controllers | Repository queries on PostgreSQL, Kafka publishing through outbox, controller validation and error format |
| **Contract** | API agreements between services | Spring Cloud Contract/Pact tests between orders and payments |
| **End-to-end** | A handful of critical journeys across the deployed system | Place order → pay → order confirmed |

### Why the shape matters

- Fast feedback: thousands of unit tests run in seconds; developers run them constantly.
- Precise failures: a unit test failure points at the faulty rule.
- E2E tests catch integration gaps but are slow and flaky; using them for every edge case creates an "ice-cream cone" (inverted pyramid) with long, unreliable pipelines.

### Modern nuance

For microservices that are mostly "glue" (little logic, lots of integration), a **testing honeycomb/trophy** shape (more integration and component tests, fewer pure unit tests) can be better. The principle stays: **test each behaviour at the lowest level that can prove it**, and keep slow tests for what only they can prove.

## Q3. What is code coverage, and what does line coverage measure?

### Meaning

**Code coverage** measures **which parts of the code were executed while the tests ran**. Tools like **JaCoCo** instrument bytecode and produce reports per package, class and method.

| Metric | Measures |
|---|---|
| **Line coverage** | Percentage of executable source lines executed at least once |
| **Branch coverage** | Percentage of decision outcomes (`if` true/false, `switch` cases, each side of `&&` and OR conditions) executed |
| **Instruction coverage** (JaCoCo) | Bytecode instructions executed |
| **Method/class coverage** | Methods/classes invoked at least once |
| **Complexity coverage** (JaCoCo) | Covered paths relative to cyclomatic complexity |

### Example: line coverage can mislead

```java
BigDecimal fee(BigDecimal amount, boolean express) {
    BigDecimal fee = amount.compareTo(new BigDecimal("100")) > 0 ? BigDecimal.ZERO : FIVE;
    if (express) fee = fee.add(TEN);
    return fee;
}
```

One test with `amount = 50, express = true` executes **every line** (100% line coverage), but the "free above 100" branch and the "not express" branch never ran: branch coverage is 50%.

### What coverage tells you, and what it doesn't

- **Low coverage** reliably shows **untested code**.
- **High coverage** does **not** prove the tests check anything: a test that calls a method without assertions still covers it (Q12).
- Use coverage to **find gaps**, combined with branch coverage and **mutation testing** (PIT) to measure whether tests actually detect wrong behaviour.

### Configuration example (JaCoCo gate)

```xml
<execution>
  <id>check</id>
  <goals><goal>check</goal></goals>
  <configuration>
    <rules>
      <rule>
        <element>BUNDLE</element>
        <limits>
          <limit><counter>BRANCH</counter><value>COVEREDRATIO</value>
                 <minimum>0.75</minimum></limit>
        </limits>
      </rule>
    </rules>
  </configuration>
</execution>
```

## Q4. How does dependency injection make backend code easier to test?

### Meaning

With **dependency injection (DI)**, a class **receives** its collaborators (through its constructor) instead of **creating** them itself. In a test you can pass in test doubles; in production, Spring passes in the real beans.

### Without DI: hard to test

```java
class OrderService {
    private final PaymentClient payments = new HttpPaymentClient("https://pay.example.com");
    private final Clock clock = Clock.systemUTC();
    // test would call the real payment API and depend on the real time
}
```

### With constructor injection: easy to test

```java
@Service
class OrderService {
    private final PaymentClient payments;
    private final OrderRepository orders;
    private final Clock clock;

    OrderService(PaymentClient payments, OrderRepository orders, Clock clock) {
        this.payments = payments;
        this.orders = orders;
        this.clock = clock;
    }
}
```

```java
var payments = mock(PaymentClient.class);
var orders = new InMemoryOrderRepository();                    // a fake
var clock = Clock.fixed(Instant.parse("2026-12-14T10:00:00Z"), ZoneOffset.UTC);
var service = new OrderService(payments, orders, clock);
```

### Benefits for testing

| Benefit | Explanation |
|---|---|
| **Isolation** | Replace slow or external dependencies (payment API, DB) with mocks, stubs or fakes |
| **Control** | Inject a fixed `Clock`, a deterministic ID generator, a fake random source |
| **No framework needed** | Plain unit tests: `new OrderService(...)`, no Spring context, millisecond runs |
| **Explicit dependencies** | The constructor shows what a class needs; too many parameters is a design smell |
| **Swap per test type** | Integration tests use real beans; slices replace a single bean with `@MockitoBean` |

Prefer **constructor injection** over field injection (`@Autowired` on fields), which forces reflection or a Spring context in tests and hides dependencies.

## Q5. How would you write a unit test for a Java service method, including setup, execution, and assertions?

### Structure: Arrange, Act, Assert (Given, When, Then)

1. **Arrange**: create the object under test with test doubles and prepare input data.
2. **Act**: call the one method being tested.
3. **Assert**: check the result and important side effects (interactions, state, events).

### Code under test

```java
@Service
class OrderService {
    private final InventoryClient inventory;
    private final PaymentClient payments;
    private final OrderRepository orders;

    OrderService(InventoryClient inventory, PaymentClient payments,
                 OrderRepository orders) {
        this.inventory = inventory; this.payments = payments; this.orders = orders;
    }

    Order place(PlaceOrder cmd) {
        if (!inventory.reserve(cmd.sku(), cmd.quantity())) {
            throw new OutOfStockException(cmd.sku());
        }
        var order = Order.create(cmd);
        var result = payments.charge(cmd.customerId(), order.total());
        order.markPaid(result.paymentId());
        return orders.save(order);
    }
}
```

### Test

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock InventoryClient inventory;
    @Mock PaymentClient payments;
    @Mock OrderRepository orders;
    @InjectMocks OrderService service;

    @Test
    void placesAndPaysOrderWhenStockIsAvailable() {
        // Arrange
        var cmd = new PlaceOrder("C1", "SKU-1", 2, new BigDecimal("25.00"));
        when(inventory.reserve("SKU-1", 2)).thenReturn(true);
        when(payments.charge(eq("C1"), any())).thenReturn(new PaymentResult("P-9"));
        when(orders.save(any())).thenAnswer(inv -> inv.getArgument(0));

        // Act
        Order order = service.place(cmd);

        // Assert
        assertThat(order.status()).isEqualTo(OrderStatus.PAID);
        assertThat(order.paymentId()).isEqualTo("P-9");
        verify(payments).charge("C1", new BigDecimal("50.00"));
    }

    @Test
    void rejectsOrderAndDoesNotChargeWhenOutOfStock() {
        when(inventory.reserve("SKU-1", 2)).thenReturn(false);

        assertThatThrownBy(() -> service.place(
                new PlaceOrder("C1", "SKU-1", 2, new BigDecimal("25.00"))))
            .isInstanceOf(OutOfStockException.class)
            .hasMessageContaining("SKU-1");

        verifyNoInteractions(payments, orders);
    }
}
```

### Good habits

- One behaviour per test; descriptive names (`rejectsOrder...WhenOutOfStock`).
- Assert **outcomes** first (returned value, state); verify only the interactions that matter (payment must be charged the right amount; nothing charged on failure).
- Cover edge cases with `@ParameterizedTest` (`@CsvSource` for quantities 0, 1, max).
- Avoid logic in tests (no loops/ifs); use builders or test data factories for readable setup.
- Tests must be deterministic: no real time, random values or network.

# Part 2: Intermediate Questions

## Q6. How would you use Mockito to verify that a dependency method was called exactly twice?

### Answer

```java
verify(notificationClient, times(2)).send(any(Notification.class));
```

`times(2)` fails the test if the method was called **fewer or more** than two times with matching arguments.

### Full example

Business rule: when an order is shipped in two parcels, the customer gets one notification per parcel.

```java
@ExtendWith(MockitoExtension.class)
class ShippingServiceTest {

    @Mock NotificationClient notificationClient;
    @InjectMocks ShippingService shippingService;

    @Captor ArgumentCaptor<Notification> captor;

    @Test
    void sendsOneNotificationPerParcel() {
        shippingService.ship(orderWithParcels("PX-1", "PX-2"));

        verify(notificationClient, times(2)).send(captor.capture());
        assertThat(captor.getAllValues())
                .extracting(Notification::trackingNumber)
                .containsExactly("PX-1", "PX-2");
        verifyNoMoreInteractions(notificationClient);
    }
}
```

### Related verification modes

| Mode | Meaning |
|---|---|
| `times(n)` | Exactly n calls (`verify(mock)` = `times(1)`) |
| `never()` | Not called |
| `atLeast(n)`, `atLeastOnce()`, `atMost(n)` | Ranges |
| `only()` | The only method called on the mock |
| `inOrder(a, b).verify(...)` | Order of calls across mocks |
| `timeout(500).times(2)` | Waits for asynchronous calls (up to 500 ms) |

### Cautions

- Matchers: if you use one matcher (`any()`), all arguments must be matchers (`eq("C1")`).
- Verify behaviour that **matters** to the requirement; verifying every call makes tests brittle and couples them to implementation details.
- Use `ArgumentCaptor` to check **what** was sent, not just how often.

## Q7. In what situations has PowerMock been used, and what alternatives or design changes would you consider before introducing it?

### What PowerMock was used for

PowerMock extended Mockito/EasyMock with a custom class loader and bytecode manipulation to mock things standard Mockito couldn't:

- **static methods** (`LocalDateTime.now()`, `SomeUtil.calculate()`),
- **constructors** (`new HttpClient()` inside a method),
- **final classes and methods**,
- **private methods**,
- static initialisers (suppressing them).

It was typically used to test **legacy code** that wasn't designed for testing.

### Why to avoid it today

- PowerMock is effectively **unmaintained** and does not work reliably with modern Java (module system, Java 17+) or JUnit 5.
- Its custom class loader causes conflicts with other tools (JaCoCo, Spring) and slow tests.
- Needing it is usually a **design signal**: hidden dependencies.

### Alternatives

| Need | Alternative |
|---|---|
| Final classes/methods | **Mockito 5** uses the inline mock maker by default, so finals can be mocked |
| Static methods | `Mockito.mockStatic(...)` in a try-with-resources block (scoped to the test thread), as a temporary measure for legacy code |
| Constructors | `Mockito.mockConstruction(...)` (legacy code only) |
| Current time | Inject a `java.time.Clock`; use `Clock.fixed(...)` in tests |
| Static utility with side effects | Wrap it behind an interface/bean (`TaxRateProvider`) and inject it |
| `new` of collaborators inside methods | Constructor injection or a factory bean |
| Private methods | Test through the public behaviour; extract complex private logic into its own class (Q8) |
| Static singletons | Turn into Spring beans |

### Example refactoring

```java
// Before: untestable without PowerMock
boolean isExpired(Coupon c) { return c.expiresAt().isBefore(LocalDateTime.now()); }

// After: inject a Clock
private final Clock clock;
boolean isExpired(Coupon c) { return c.expiresAt().isBefore(LocalDateTime.now(clock)); }
```

```java
// Legacy code you can't change yet
try (MockedStatic<LegacyRates> rates = mockStatic(LegacyRates.class)) {
    rates.when(() -> LegacyRates.vat("DE")).thenReturn(new BigDecimal("0.19"));
    assertThat(service.gross(new BigDecimal("100"), "DE")).isEqualByComparingTo("119");
}
```

As a lead, I'd allow `mockStatic` only as a bridge with a ticket to refactor, and I wouldn't introduce PowerMock into a modern codebase.

## Q8. Would you use reflection to test a private method? What trade-offs and alternatives would you consider?

### Short answer

Generally **no**. Private methods are **implementation details**; tests should verify **behaviour** through the public API. Reflection-based tests break when you refactor (rename, inline, split methods) even though behaviour is unchanged, which discourages refactoring.

### Trade-offs

| Reflection on private methods | Testing through public methods |
|---|---|
| Can target tricky logic directly | Tests what callers rely on |
| Brittle: renames and signature changes break tests (strings in reflection calls) | Survives refactoring |
| Bypasses encapsulation; may test states impossible in real use | Only realistic inputs and states |
| `setAccessible` may be restricted by the module system | No special access needed |

### Alternatives

**1. Test through the public method** with inputs that exercise the private logic's branches (parameterised tests).

**2. Extract the logic into its own class** if it's complex enough to deserve direct tests. A large private method is often a hidden responsibility:

```java
// Before: OrderService has a private 60-line "calculateShipping" method
// After:
@Component
class ShippingCostCalculator {
    BigDecimal cost(Address to, Weight weight, ShippingSpeed speed) { ... }
}
```

Now `ShippingCostCalculator` has its own public API and focused unit tests; `OrderService` gets simpler.

**3. Package-private visibility** with a `@VisibleForTesting` comment: acceptable in some codebases, but weaker than extraction.

### When reflection might be acceptable

- Temporary characterisation tests around legacy code before refactoring it.
- Framework or library code where testing a hook directly is the only option.
- Setting a private field in a third-party class (Spring's `ReflectionTestUtils`) when there's no other way, ideally rare.

## Q9. A build fails because code coverage is below the required threshold. How would you identify meaningful missing tests and improve coverage?

### Step 1: Don't game the number

Writing tests that call code without meaningful assertions, or excluding classes to pass the gate, makes the metric useless. The goal is **confidence in behaviour**.

### Step 2: Find what's uncovered and whether it matters

- Open the **JaCoCo HTML report** (`target/site/jacoco/index.html`): red lines = never executed, yellow = partially covered branches.
- Focus on **changed code** first: many teams gate on **coverage of new code** (SonarQube "new code" quality gate, or `diff-cover`) instead of the whole codebase.
- Rank uncovered code by **risk**: business rules, money calculations, security checks, error handling and state transitions matter most; generated code, DTOs and configuration matter least.

| Uncovered code | Action |
|---|---|
| Business rule branch (e.g. refund limit exceeded) | Write a unit test for that rule: high value |
| Error handling (`catch`, fallbacks, retries) | Test failure scenarios with mocks throwing exceptions or WireMock faults |
| Validation paths | Parameterised tests with boundary values |
| Generated code (Lombok, MapStruct, records), DTOs | Exclude from coverage via configuration, justified and reviewed |
| Dead code | Delete it: coverage rises and the code gets simpler |
| Main class/configuration | Covered by a context-loading integration test, or excluded |

### Step 3: Write the missing tests well

Example: the report shows `RefundService.refund()` lacks coverage for "refund exceeds captured amount" and "payment provider timeout".

```java
@Test
void rejectsRefundLargerThanCapturedAmount() {
    var payment = capturedPayment("P-1", "100.00");
    when(payments.find("P-1")).thenReturn(payment);

    assertThatThrownBy(() -> refunds.refund("P-1", new BigDecimal("120.00")))
            .isInstanceOf(RefundLimitExceededException.class);
    verify(provider, never()).refund(any(), any());
}

@Test
void marksRefundPendingWhenProviderTimesOut() {
    when(payments.find("P-1")).thenReturn(capturedPayment("P-1", "100.00"));
    when(provider.refund(any(), any())).thenThrow(new ProviderTimeoutException());

    var result = refunds.refund("P-1", new BigDecimal("40.00"));

    assertThat(result.status()).isEqualTo(RefundStatus.PENDING_CONFIRMATION);
}
```

### Step 4: Check the tests' strength

Run **PIT mutation testing** on the module: surviving mutants show places where code is executed but behaviour isn't actually checked (Q12).

### Step 5: Improve the process

Coverage gate on new code; tests as part of the definition of done; review asks "which test proves this?"; testable design (DI, small classes) so writing tests is easy.

## Q10. How would you perform functional testing of a newly developed API before handing it over to QA?

### Goal

Hand QA an API that already works for the specified behaviour, so QA focuses on exploratory, end-to-end and edge-case testing rather than finding basic defects.

### Developer checklist

**1. Automated tests in the build**

- Unit tests for business rules.
- **Controller/web-layer tests** (`@WebMvcTest` + MockMvc) for request mapping, validation, status codes, error format (Problem Details), security rules.
- **Integration tests** (`@SpringBootTest` + Testcontainers) for the full flow with the real database and broker; **WireMock** for third-party APIs (including errors and timeouts).
- **Contract tests** if other teams consume the API.

```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {
    @Autowired MockMvc mvc;
    @MockitoBean OrderService service;

    @Test
    void returns400WithProblemDetailsWhenQuantityIsZero() throws Exception {
        mvc.perform(post("/orders").contentType(APPLICATION_JSON)
                .content("""
                    {"customerId":"C1","sku":"SKU-1","quantity":0}
                    """))
           .andExpect(status().isBadRequest())
           .andExpect(jsonPath("$.title").value("Bad Request"))
           .andExpect(jsonPath("$.errors[0].field").value("quantity"));
    }
}
```

**2. Manual and exploratory checks** against a running instance (local with Docker Compose or a dev environment), using Postman/Bruno/HTTP files in the IDE:

| Area | Examples |
|---|---|
| Happy paths | Each acceptance criterion from the story |
| Validation | Missing fields, wrong types, boundaries, very long strings, Unicode |
| Business errors | Out of stock, duplicate request (idempotency key), invalid state transitions |
| Security | No token (401), wrong role (403), accessing another customer's order (IDOR) |
| HTTP semantics | Correct status codes (201 + `Location`, 404, 409), content negotiation, pagination |
| Resilience | Downstream timeout/failure (WireMock faults or a stopped container) |
| Observability | Logs with correlation ID, metrics emitted, no sensitive data logged |
| Performance sanity | Response times under small load; no N+1 queries (SQL logging) |

**3. Documentation and handover**

- OpenAPI spec updated (springdoc), with examples.
- A Postman collection or HTTP file with example requests and environment variables.
- Test data setup instructions; known limitations; deployed version and environment.
- Notes on what was tested (automated and manual) so QA can avoid duplicating it.

The handover is a conversation as well: walk QA through the acceptance criteria and risky areas.

## Q11. How would you perform data-driven API testing in Postman using multiple inputs and expected outcomes?

### Approach

1. Write **one request** that uses **variables** for inputs (`{{amount}}`, `{{currency}}`).
2. Write **tests** in the request's script that compare the response with **expected values from the data** (`pm.iterationData`).
3. Provide a **CSV or JSON data file** with one row per test case.
4. Run it with the **Collection Runner** (or **Newman** in CI): one iteration per row.

### Data file (`refund-cases.json`)

```json
[
  { "case": "valid partial refund", "paymentId": "P-100", "amount": 40,
    "expectedStatus": 201, "expectedRefundStatus": "COMPLETED" },
  { "case": "refund exceeds captured", "paymentId": "P-100", "amount": 500,
    "expectedStatus": 422, "expectedError": "REFUND_LIMIT_EXCEEDED" },
  { "case": "unknown payment", "paymentId": "P-404", "amount": 10,
    "expectedStatus": 404, "expectedError": "PAYMENT_NOT_FOUND" },
  { "case": "zero amount", "paymentId": "P-100", "amount": 0,
    "expectedStatus": 400, "expectedError": "VALIDATION_FAILED" }
]
```

### Request

`POST {{baseUrl}}/payments/{{paymentId}}/refunds` with body:

```json
{ "amount": {{amount}}, "currency": "EUR" }
```

### Test script (Post-response)

```javascript
const data = pm.iterationData;

pm.test(`${data.get("case")}: status ${data.get("expectedStatus")}`, () => {
    pm.response.to.have.status(Number(data.get("expectedStatus")));
});

if (data.has("expectedRefundStatus")) {
    pm.test(`${data.get("case")}: refund status`, () => {
        pm.expect(pm.response.json().status).to.eql(data.get("expectedRefundStatus"));
    });
}
if (data.has("expectedError")) {
    pm.test(`${data.get("case")}: error code`, () => {
        pm.expect(pm.response.json().code).to.eql(data.get("expectedError"));
    });
}
pm.test("responds within 800 ms", () =>
    pm.expect(pm.response.responseTime).to.be.below(800));
```

### Running in CI with Newman

```bash
newman run refunds.postman_collection.json \
  -e staging.postman_environment.json \
  -d refund-cases.json \
  --reporters cli,junit --reporter-junit-export target/newman/refunds.xml
```

### Good practices

- Include a `case` name in each row so failures are readable.
- Cover equivalence classes and boundaries (valid, limits, invalid types, missing fields, unauthorised).
- Set up test data deterministically (pre-request scripts or a setup request that creates the payment), and clean up.
- Keep secrets in environment variables, never in collections committed to Git.
- For larger suites, the same idea works in code: REST Assured with JUnit `@ParameterizedTest` + `@CsvFileSource`, which runs in the normal build.

# Part 3: Advanced and Scenario-Based Questions

## Q12. A service has high line coverage but still contains important business-logic defects. What weaknesses would you look for in its tests?

### Why this happens

Coverage measures **execution**, not **verification**. Code can be executed by tests that would still pass if the code were wrong.

### Weaknesses to look for

| Weakness | Example |
|---|---|
| **Missing or weak assertions** | Test calls `service.calculate()` and asserts `isNotNull()` |
| **Asserting the mock, not the outcome** | Only `verify(repo).save(any())`, never checking the saved values |
| **Happy-path only** | No tests for boundaries, invalid input, error handling |
| **Branch gaps** hidden by line coverage | `if (a && b)` with `b` never false |
| **Wrong expected values copied from the implementation** | Expected value computed with the same formula as the code (bug reproduced in the test) |
| **Over-mocking** | Everything mocked, so the test checks wiring, not behaviour; real collaboration bugs missed |
| **Boundary values untested** | `>` vs `>=` on limits (refund equal to captured amount) |
| **Rounding and money** | `double` in tests, `BigDecimal` scale/rounding mode not checked, currencies ignored |
| **Time-dependent logic** | Month end, leap years, time zones, DST never tested |
| **Concurrency** | Double submission, parallel updates, idempotency not tested |
| **Integration semantics** | Transactions, constraints, query correctness only tested with mocks |
| **Tests mirror the implementation** | Tests break on refactoring but don't express requirements |
| **Requirements not traced** | Acceptance criteria with no matching test |

### Tools and techniques to expose them

- **Mutation testing (PIT)**: changes the code (`>` to `>=`, removes calls, flips conditions) and reruns tests. **Surviving mutants** show code that is covered but not really tested.

```text
>> Line 42: changed conditional boundary  -> SURVIVED
   if (amount.compareTo(captured) > 0) throw new RefundLimitExceededException();
   (no test uses amount == captured)
```

- **Branch coverage** alongside line coverage.
- **Property-based testing** (jqwik) for invariants: "sum of refunds never exceeds captured amount" over generated inputs.
- **Review tests against acceptance criteria**, with examples from domain experts (specification by example).
- **Defect analysis**: for each escaped bug, ask why no test caught it and add the missing kind of test.

### Example

`InterestCalculator` had 95% line coverage, yet production computed wrong interest for leap years. Tests used fixed dates in 2025 only, and the expected values were computed using the same `days / 365` formula as the code. Fix: tests with domain-provided expected values for leap and non-leap years, day-count convention made explicit (ACT/365 vs ACT/ACT), plus PIT in CI for the module.

## Q13. How would you test a distributed transaction or Saga, including partial failures, compensating actions, retries, and idempotency?

### The Saga under test

```text
Order Saga (orchestrated):
  1 Order CREATED -> 2 Reserve stock (inventory) -> 3 Charge payment (payments)
  -> 4 Confirm order
Compensation: payment fails -> release stock -> mark order CANCELLED
All steps via Kafka commands/events; each step idempotent
```

### Testing layers

**1. Unit tests of the saga state machine (most cases, fast)**

Treat the orchestrator as a pure state machine: given state + event → new state + commands.

```java
@Test
void paymentFailureReleasesStockAndCancelsOrder() {
    var saga = OrderSaga.start(orderId, items);
    saga.on(new StockReserved(orderId));
    List<Command> cmds = saga.on(new PaymentFailed(orderId, "CARD_DECLINED"));

    assertThat(saga.state()).isEqualTo(SagaState.COMPENSATING);
    assertThat(cmds).containsExactly(new ReleaseStock(orderId, items));

    saga.on(new StockReleased(orderId));
    assertThat(saga.state()).isEqualTo(SagaState.CANCELLED);
}

@Test
void duplicatePaymentCompletedEventIsIgnored() {
    var saga = sagaInState(SagaState.CONFIRMED);
    assertThat(saga.on(new PaymentCompleted(orderId, "P-1"))).isEmpty();
    assertThat(saga.state()).isEqualTo(SagaState.CONFIRMED);
}
```

Cover: every step failing, compensation failing (retry, then manual intervention state), duplicate events, out-of-order events, timeouts (no reply within N minutes).

**2. Participant tests (idempotency and compensation)**

Each service handles the same command twice and produces one effect:

```java
@Test
void reservingTwiceWithSameSagaIdReservesOnce() {
    inventory.handle(new ReserveStock(sagaId, "SKU-1", 2));
    inventory.handle(new ReserveStock(sagaId, "SKU-1", 2));
    assertThat(stockOf("SKU-1").reserved()).isEqualTo(2);
}
```

Also: release without a prior reservation (no-op), release twice, compensation after partial success.

**3. Integration tests with real infrastructure**

`@SpringBootTest` + Testcontainers (Kafka, PostgreSQL); stubs for other services (WireMock or test consumers that reply with chosen events). Test that the outbox publishes, consumers commit offsets correctly, and DLTs receive poison messages. Use **Awaitility** for asynchronous assertions.

**4. Failure injection**

| Failure | How to simulate | Expected |
|---|---|---|
| Payment service down | Stop container / WireMock 503 | Retries with backoff, then compensation or pending state |
| Timeout after payment actually succeeded | WireMock delay longer than client timeout | Status inquiry; no double charge; saga completes correctly |
| Crash between DB write and publish | Kill app between steps (or test the outbox directly) | Outbox ensures the event is still published |
| Duplicate delivery | Re-publish the same event | No duplicate effects |
| Out-of-order events | Publish `PaymentCompleted` before `StockReserved` | Saga handles or buffers correctly |
| Compensation fails | Inventory returns errors | Retries, alert, saga in `COMPENSATION_FAILED` for manual action |

**5. End-to-end and contract tests**

Few E2E tests in staging for the main success and compensation paths; contract tests for commands and events between services (schema compatibility).

**6. Observability checks**

Assert that saga state, correlation IDs and metrics (`saga.compensated.count`) are recorded, so production issues are diagnosable.

## Q14. How would you test a file-upload API for large files, malformed input, interrupted uploads, and resource limits?

### Test areas

| Area | Cases |
|---|---|
| **Happy path** | Small and typical files; correct metadata stored; checksum matches; file retrievable |
| **Large files** | Files at, just below and just above the size limit; multi-GB files through multipart/resumable uploads; memory usage stays flat (streaming, not loaded into heap) |
| **Malformed input** | Wrong content type, extension/content mismatch (`.pdf` that is actually an executable), corrupted files, zero-byte files, missing multipart parts, invalid boundaries, huge filenames, path traversal names (`../../etc/passwd`), Unicode names |
| **Security** | Malware test file (EICAR) quarantined; zip bombs; unauthenticated/unauthorised uploads; uploading to another user's resource |
| **Interrupted uploads** | Network cut mid-upload; client resumes; parts retried; abandoned uploads cleaned up |
| **Concurrency** | Many simultaneous uploads; same file uploaded twice (idempotency/deduplication) |
| **Resource limits** | Request size limits (`spring.servlet.multipart.max-file-size`, gateway limits), timeouts, disk space for temp files, rate limits per user |
| **Downstream failures** | Object storage unavailable, virus scanner down: correct status and no orphaned records |

### Integration test examples

```java
@SpringBootTest(webEnvironment = RANDOM_PORT)
@Testcontainers
class DocumentUploadIT {
    @Container static LocalStackContainer s3 = new LocalStackContainer(
            DockerImageName.parse("localstack/localstack")).withServices(S3);
    @Autowired WebTestClient client;

    @Test
    void rejectsFileLargerThanLimit() {
        var tooBig = new byte[(int) DataSize.ofMegabytes(11).toBytes()];   // limit 10 MB
        client.post().uri("/documents")
              .contentType(MediaType.MULTIPART_FORM_DATA)
              .body(BodyInserters.fromMultipartData(multipart("big.pdf", tooBig)))
              .exchange()
              .expectStatus().isEqualTo(HttpStatus.CONTENT_TOO_LARGE);       // 413
    }

    @Test
    void rejectsExecutableDisguisedAsPdf() {
        client.post().uri("/documents")
              .contentType(MediaType.MULTIPART_FORM_DATA)
              .body(BodyInserters.fromMultipartData(multipart("invoice.pdf", exeBytes())))
              .exchange()
              .expectStatus().isEqualTo(HttpStatus.UNSUPPORTED_MEDIA_TYPE);
    }

    @Test
    void sanitisesPathTraversalFileNames() {
        var id = upload("../../etc/passwd.pdf", validPdf());
        assertThat(storedKeyOf(id)).doesNotContain("..").startsWith("documents/");
    }
}
```

### Large files and memory

- Generate large files on the fly (streams) rather than committing them to the repository.
- Run upload tests with a **small heap** (`-Xmx256m`) to prove streaming: uploading 2 GB must not cause `OutOfMemoryError`.
- Measure throughput and temp disk usage; check that temp files are deleted.

### Interrupted and resumable uploads

- For multipart/presigned uploads: upload some parts, "crash" the client, call the resume endpoint, verify only missing parts are requested and the final object checksum matches.
- For proxied uploads: use **Toxiproxy** to cut the connection mid-stream; the server must clean up partial temp files and records.
- Verify the lifecycle cleanup job for abandoned uploads.

### Load and limits

A k6/Gatling test with concurrent uploads verifies rate limits, thread/connection usage, and that a few huge uploads don't starve other requests (separate thread pools or async handling).

## Q15. How would you maintain code quality across a backend team through reviews, automated checks, testing practices, and shared standards?

### 1. Shared standards (written down, short, agreed)

- Coding conventions: formatter configured once (Spotless with Google Java Format or Palantir), import order, naming.
- Architecture rules: layering, package-by-feature, no controller → repository shortcuts, error handling and API conventions (Problem Details, pagination, versioning), logging and metrics conventions.
- **Architecture Decision Records (ADRs)** for significant decisions.
- A service template (starter repository) with these defaults built in.

### 2. Automated checks (machines enforce the boring rules)

| Check | Tool |
|---|---|
| Formatting | Spotless (fails the build or auto-fixes) |
| Static analysis | SonarQube quality gate on new code, Error Prone, SpotBugs, Checkstyle/PMD |
| Architecture rules | **ArchUnit** tests (e.g. "domain must not depend on web") |
| Null safety | JSpecify annotations + NullAway |
| Tests and coverage | JUnit + JaCoCo gate on new code; PIT for critical modules |
| Dependencies | Dependabot/Renovate updates, vulnerability and licence scanning |
| Secrets | Secret detection in CI and pre-commit |
| API compatibility | OpenAPI diff, contract tests |

```java
@AnalyzeClasses(packages = "com.example.orders")
class ArchitectureTest {
    @ArchTest
    static final ArchRule domainIsIndependent = noClasses()
            .that().resideInAPackage("..domain..")
            .should().dependOnClassesThat()
            .resideInAnyPackage("..web..", "..persistence..");
}
```

### 3. Code reviews (humans focus on what machines can't)

- Small merge requests (under ~400 changed lines) reviewed within a day.
- Review checklist: correctness and edge cases, tests that prove behaviour, design and naming, security, performance (N+1, unbounded queries), observability, backward compatibility.
- Respectful, specific comments; distinguish blocking issues from suggestions ("nit:").
- CODEOWNERS for critical areas; rotate reviewers so knowledge spreads.

### 4. Testing practices

Test pyramid guidance (Q2), tests part of the definition of done, Testcontainers for realistic integration tests, flaky-test policy (fix or quarantine with an owner), and defect retrospectives that add missing tests.

### 5. Continuous improvement and culture

- Track a few trends: escaped defects, build time, flaky tests, Sonar debt on new code, review turnaround time.
- Reserve capacity for technical debt each sprint.
- Pair programming and mob sessions for tricky areas; internal tech talks; mentoring juniors through reviews.
- Leads model the behaviour: write tests, accept review feedback, explain decisions.

### Balance

Too many gates slow delivery and create workarounds; too few let quality decay. Automate everything objective, keep human review for design and intent, and revisit standards regularly with the team so they are owned, not imposed.
