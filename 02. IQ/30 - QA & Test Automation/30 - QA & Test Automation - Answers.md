# Java Interview Answers

**Category 30: QA & Test Automation (35 Questions)**

# Questions

This set has **35 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic questions

**Q1.** What does a test plan contain, and how does it differ from a test strategy?

**Q2.** How would you create manual test cases using equivalence partitioning and boundary-value analysis?

**Q3.** What is defect leakage, and how would you calculate and interpret it?

**Q4.** Which Selenium 4 features have you used, and what problems did they solve?

**Q5.** How does the Page Object Model relate to Selenium PageFactory?

**Q6.** How would you choose between XPath and CSS selectors for locating elements?

**Q7.** How would you use XPath functions such as contains(), starts-with(), and normalize-space()?

**Q8.** What is the difference between Selenium's Action interface and Actions class?

**Q9.** What does TestNG's invocationCount do?

**Q10.** What are JMeter Thread Groups and Listeners, and how are they used in a performance test?

## Intermediate questions

**Q11.** How would you wait for an element to become visible, and when would you use a FluentWait with customized polling and ignored exceptions?

**Q12.** Write Selenium code to switch between multiple browser windows and return to the original window.

**Q13.** How would you locate and interact with elements inside a shadow DOM?

**Q14.** How would you handle elements whose attributes change dynamically?

**Q15.** What causes ElementClickInterceptedException, and how would you investigate and resolve it?

**Q16.** How would you handle a browser authentication prompt in a Selenium test?

**Q17.** How would you automate a file upload, and when might a tool such as AutoIt be needed?

**Q18.** How would you disable image loading for a Selenium test, and what effect could that have on test validity?

**Q19.** How would you use TestNG groups to execute only regression tests?

**Q20.** How would you rerun failed TestNG tests while preserving visibility into the original failures?

**Q21.** What is TestNG's IAnnotationTransformer, and how would you implement its transform method for a practical use case?

**Q22.** How do a Cucumber Scenario Outline with an Examples table and a step-level DataTable differ?

**Q23.** How would you use tagged conditional hooks and control the execution order of Cucumber hooks?

**Q24.** How would you add custom reports using Extent Reports or Allure, including useful failure evidence?

**Q25.** How would you configure Log4j2 levels and appenders to make an automation framework easier to troubleshoot?

**Q26.** What is the role of an ObjectMapper in REST Assured, and how would you serialize request objects and deserialize responses?

**Q27.** How would you write Postman assertions for response status codes and diagnose an unexpected 405 response?

## Advanced and scenario-based questions

**Q28.** How would you run Cucumber scenarios in parallel without sharing mutable test data or browser sessions?

**Q29.** Why is ThreadLocal used in some Selenium frameworks, and how would you manage WebDriver creation and cleanup safely?

**Q30.** Selenium tests fail intermittently. How would you distinguish synchronization problems, unstable locators, shared state, and environment failures?

**Q31.** How would you structure Playwright integration tests so they remain isolated, maintainable, and easy to diagnose?

**Q32.** Playwright tests pass locally but fail intermittently in CI. How would you use failure evidence to identify and fix the cause?

**Q33.** How have you used Java collections and streams in an automation framework, and why were those choices appropriate?

**Q34.** How would you estimate automation work and track testing progress and quality during an Agile release?

**Q35.** A defect escapes despite passing automated tests. How would you perform root-cause analysis and improve test coverage, test data, or the testing process?

---

# Part 1: Basic Questions

Versions used in this file: **Java 21**, **Selenium 4.x** (W3C WebDriver, Selenium Manager, relative locators, CDP/BiDi), **TestNG 7.x**, **Cucumber 7.x** (JVM), **REST Assured 5.x**, **Playwright** (Java and TypeScript), **Allure** and **Extent Reports**, **Log4j2**, **Apache JMeter 5.6**, and **Postman/Newman**. Running example: test automation for an online banking web application (login, accounts, transfers, statements) and its REST APIs.

## Q1. What does a test plan contain, and how does it differ from a test strategy?

### Meaning

- A **test strategy** is a **high-level, long-lived** document describing **how testing is done** across the organisation or product: approach, test levels and types, tools, environments, automation principles, risk approach, standards. It changes rarely.
- A **test plan** is **specific to a project or release**: **what** will be tested, by whom, when, with which resources, and what "done" means for that release.

| | Test strategy | Test plan |
|---|---|---|
| Scope | Organisation/product line | One project, release or feature set |
| Level | High-level approach and principles | Concrete scope, schedule, people, environments |
| Owner | QA lead/manager, test architect | Test lead for the project |
| Lifetime | Long; updated occasionally | Per release; updated as the project changes |
| Answers | "How do we test here?" | "What exactly do we test for release 4.2, and when?" |

### Typical test plan contents (IEEE 829 / ISO 29119 style, simplified)

1. Identifier, scope and objectives (features to be tested).
2. Features **not** tested (and why).
3. Approach: test levels and types for this release (functional, regression, API, performance, security, accessibility), manual vs automated.
4. Entry and exit criteria (e.g. exit: no open critical defects, 95% of planned tests executed, regression suite green).
5. Suspension and resumption criteria (e.g. stop if the build fails smoke tests).
6. Test environments and test data.
7. Deliverables: test cases, reports, defect reports, sign-off.
8. Schedule and milestones.
9. Roles and responsibilities, resources.
10. Risks and mitigations (e.g. third-party sandbox unavailability).
11. Tools (test management, automation, defect tracking).
12. Approvals.

### Example

The **strategy** says: "API tests with REST Assured run on every merge; UI regression with Selenium nightly; performance tests before major releases." The **test plan for release 4.2 (instant payments)** lists the new transfer screens and APIs, the limit rules to test, the sandbox of the payment scheme, a 2-week schedule, two testers, exit criteria, and the risk that the scheme's sandbox is only available in certain windows.

In Agile teams, the plan is often lightweight (a page in Confluence or the release ticket), but the same questions must be answered.

## Q2. How would you create manual test cases using equivalence partitioning and boundary-value analysis?

### Equivalence partitioning (EP)

Divide inputs into **classes** where the system should behave the **same**; test **one value per class** instead of every value.

### Boundary-value analysis (BVA)

Defects cluster at the **edges** of classes, so test values **at, just below and just above** each boundary.

### Example requirement

"A transfer amount must be between 1.00 and 10,000.00 EUR (inclusive). Amounts above 5,000.00 require OTP confirmation. Two decimal places maximum."

**Partitions**

| Partition | Range | Expected |
|---|---|---|
| P1 invalid: too low | < 1.00 (including 0, negative) | Error "minimum 1.00" |
| P2 valid, no OTP | 1.00 – 5,000.00 | Transfer accepted |
| P3 valid, OTP | 5,000.01 – 10,000.00 | OTP required |
| P4 invalid: too high | > 10,000.00 | Error "maximum 10,000.00" |
| P5 invalid format | More than 2 decimals, letters, empty | Validation error |

**Boundary values**

```text
Lower boundary:  0.99 -> invalid    1.00 -> ok         1.01 -> ok
OTP boundary:    4,999.99 -> ok     5,000.00 -> ok (no OTP)   5,000.01 -> OTP
Upper boundary:  9,999.99 -> OTP    10,000.00 -> OTP   10,000.01 -> invalid
```

### Resulting test cases (sample)

| ID | Input | Technique | Expected result |
|---|---|---|---|
| TC-01 | 0.99 | BVA (lower, below) | Error: minimum 1.00 |
| TC-02 | 1.00 | BVA (lower, on) | Accepted, no OTP |
| TC-03 | 2,500.00 | EP (P2) | Accepted, no OTP |
| TC-04 | 5,000.00 | BVA (OTP, on) | Accepted, no OTP |
| TC-05 | 5,000.01 | BVA (OTP, above) | OTP requested |
| TC-06 | 10,000.00 | BVA (upper, on) | OTP requested |
| TC-07 | 10,000.01 | BVA (upper, above) | Error: maximum 10,000.00 |
| TC-08 | -50.00 | EP (P1) | Error |
| TC-09 | 10.555 | EP (P5) | Error: max 2 decimals |
| TC-10 | "abc" / empty | EP (P5) | Validation error |

Each manual test case also contains: preconditions (logged-in user with sufficient balance), steps, test data, expected result, priority and traceability to the requirement.

These same tables translate directly into **data-driven automated tests** (TestNG `@DataProvider`, Cucumber Examples).

## Q3. What is defect leakage, and how would you calculate and interpret it?

### Meaning

**Defect leakage** measures how many defects **escaped** a testing phase and were found **later** (in a later phase or in production). It indicates the effectiveness of testing.

### Formula

```text
Defect leakage (%) = defects found after the phase / (defects found in the phase
                     + defects found after the phase) x 100
```

Example for system testing of release 4.2:

```text
Defects found in QA (system testing):           95
Defects found in UAT and production afterwards:   5
Defect leakage = 5 / (95 + 5) x 100 = 5%
```

The related **Defect Detection Effectiveness/Percentage (DDP)** is the complement: 95 / 100 = 95%.

### Interpreting it

- **Trend matters more than one number**: compare releases.
- **Weight by severity**: 5 cosmetic leaks are different from 1 critical payment defect in production. Track leakage per severity.
- **Analyse root causes** of leaked defects (Q35): missing requirement, missing test case, test data gap, environment difference, automation gap, poor regression selection.
- **Context**: a release with large scope or new technology may have higher leakage; low leakage combined with very few defects found may mean poor reporting rather than good testing.
- Don't use it to blame testers; use it to improve the process (requirements reviews, test design, environments).

## Q4. Which Selenium 4 features have you used, and what problems did they solve?

| Feature | Problem it solved | Example |
|---|---|---|
| **W3C WebDriver protocol** (fully standard) | Inconsistent behaviour across browsers with the old JSON Wire protocol | More stable cross-browser runs |
| **Selenium Manager** (built in) | Manually downloading and matching driver binaries (chromedriver versions) | `new ChromeDriver()` just works; drivers/browsers resolved automatically |
| **Relative locators** | Elements without good attributes, located by position | `driver.findElement(with(By.tagName("input")).below(By.id("amount-label")))` |
| **New window/tab API** | Awkward window handling | `driver.switchTo().newWindow(WindowType.TAB)` |
| **Element screenshots** | Evidence for one component instead of the full page | `element.getScreenshotAs(OutputType.FILE)` |
| **Chrome DevTools Protocol / WebDriver BiDi** | Network interception, console logs, geolocation, auth without hacks | Capture console errors, mock a slow API, basic auth (Q16) |
| **Shadow DOM support** | Elements inside web components | `host.getShadowRoot().findElement(...)` (Q13) |
| **Improved Selenium Grid** (standalone/hub-node/distributed, Docker images, observability) | Hard-to-operate Grid 3 | Parallel cross-browser execution in CI containers |
| **`Duration`-based timeouts** | Deprecated `TimeUnit` methods | `Duration.ofSeconds(10)` |
| **Actions API improvements** | Complex mouse/keyboard interactions | Drag and drop, scroll wheel actions |
| **Print page to PDF** | Verifying printable statements | `((PrintsPage) driver).print(new PrintOptions())` |

### Example answer in an interview

"In our banking UI suite, Selenium Manager removed driver-version failures after Chrome auto-updates on CI agents. Shadow DOM support let us automate the new date picker built as a web component. We used CDP/BiDi to capture browser console errors for every test and attach them to Allure reports, and network interception to simulate a slow payments API to test loading states. Grid 4 in Docker on Kubernetes cut regression time from 3 hours to 35 minutes by running tests in parallel."

## Q5. How does the Page Object Model relate to Selenium PageFactory?

### Page Object Model (POM)

A **design pattern**: each page (or component) of the UI is represented by a class that **encapsulates locators and actions**. Tests call meaningful methods (`loginPage.loginAs(user)`) instead of using locators directly.

Benefits: locators in one place (UI change → one fix), readable tests, reuse.

### PageFactory

A **Selenium support utility** for implementing POM: it initialises fields annotated with `@FindBy` as **lazy proxies** to elements.

```java
public class LoginPage {
    @FindBy(id = "username") private WebElement username;
    @FindBy(id = "password") private WebElement password;
    @FindBy(css = "button[type='submit']") private WebElement submit;

    public LoginPage(WebDriver driver) {
        PageFactory.initElements(driver, this);
    }

    public DashboardPage loginAs(String user, String pass) {
        username.sendKeys(user);
        password.sendKeys(pass);
        submit.click();
        return new DashboardPage(driver);
    }
}
```

### Relationship

- POM is the **pattern**; PageFactory is **one optional way** to implement it.
- You can implement POM **without** PageFactory, using `By` locators and finding elements when needed:

```java
public class LoginPage {
    private final WebDriver driver;
    private final WebDriverWait wait;
    private static final By USERNAME = By.id("username");
    private static final By PASSWORD = By.id("password");
    private static final By SUBMIT = By.cssSelector("button[type='submit']");

    public LoginPage(WebDriver driver) {
        this.driver = driver;
        this.wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    }

    public DashboardPage loginAs(String user, String pass) {
        wait.until(ExpectedConditions.visibilityOfElementLocated(USERNAME)).sendKeys(user);
        driver.findElement(PASSWORD).sendKeys(pass);
        driver.findElement(SUBMIT).click();
        return new DashboardPage(driver);
    }
}
```

### Why many teams prefer `By` locators over PageFactory

- PageFactory proxies can cause `StaleElementReferenceException` confusion with dynamic pages (cached lookups with `@CacheLookup`).
- Harder to combine with explicit waits on locators.
- The Selenium project itself recommends against relying on PageFactory for new code.

Good POM practice: pages return other pages (fluent navigation), no assertions inside page objects (keep them in tests), **component objects** for reusable parts (header, date picker, tables).

## Q6. How would you choose between XPath and CSS selectors for locating elements?

| | CSS selectors | XPath |
|---|---|---|
| Readability | Short, familiar to developers | More verbose |
| Performance | Generally fast (native browser support) | Slightly slower in some browsers; usually not significant |
| Traverse up (parent/ancestor) | No (`:has()` exists in modern browsers, limited use in tests) | Yes (`..`, `ancestor::`) |
| Match by visible text | No | Yes (`text()`, `contains(., 'Pay')`) |
| Axes (siblings, following, preceding) | Limited (`+`, `~` siblings only after) | Full (`following-sibling::`, `preceding::`) |
| Attribute partial matches | `^=` starts, `$=` ends, `*=` contains | `starts-with()`, `contains()` |
| Index/position | `:nth-child()` | `[2]`, `position()` |

### Choosing (priority order)

1. **Dedicated test attributes** (`data-testid="transfer-submit"`) agreed with developers: most stable, works with either syntax: `[data-testid='transfer-submit']`.
2. **IDs and stable names** (`#amount`, `[name='iban']`).
3. **CSS** for structure and attributes in general.
4. **XPath** when you need **text matching** or **traversing up/sideways**, e.g. "the delete button in the row that contains IBAN DE89...":

```text
//tr[td[normalize-space()='DE89 3704 0044 0532 0130 00']]//button[@aria-label='Delete']
```

### Avoid

Absolute XPaths (`/html/body/div[3]/div[2]/...`), auto-generated class names (`.css-1x2y3z`), and long position-based chains: they break with every UI change. Consider accessibility-based locators (role and accessible name), which Playwright makes first-class and which also encourage accessible UIs.

## Q7. How would you use XPath functions such as contains(), starts-with(), and normalize-space()?

| Function | Meaning | Example |
|---|---|---|
| `contains(a, b)` | True if string `a` contains `b` | `//button[contains(@class,'btn-primary')]` |
| `starts-with(a, b)` | True if `a` starts with `b` | `//input[starts-with(@id,'amount_')]` (dynamic suffix) |
| `normalize-space(s)` | Trims leading/trailing whitespace and collapses internal whitespace | `//span[normalize-space()='Available balance']` |
| `text()` | Text node of the element itself | `//a[text()='Statements']` |
| `.` (string value) | All text including descendants | `//button[contains(., 'Pay now')]` |

### Practical examples

```java
// Button whose text may include extra spaces/newlines or an icon element
By payButton = By.xpath("//button[normalize-space(.)='Pay now']");

// Element with a generated id like "txn_row_98213"
By firstTxnRow = By.xpath("(//tr[starts-with(@id,'txn_row_')])[1]");

// Class attribute with several classes: avoid exact match, use contains with spaces
By activeTab = By.xpath(
    "//li[contains(concat(' ', normalize-space(@class), ' '), ' active ')]");

// Row containing a specific reference, then its status cell
By status = By.xpath("//tr[td[contains(normalize-space(.),'REF-2026-0042')]]"
        + "/td[@data-col='status']");
```

### Tips

- `text()` fails when the text is split across child elements (`<button><i/> Pay now</button>`); use `normalize-space(.)` or `contains(., ...)`.
- `contains(@class,'active')` also matches `inactive`; use the `concat` pattern above or a CSS class selector (`li.active`).
- XPath 1.0 (what browsers support) has no `ends-with()` or regex; use CSS `[id$='_amount']` instead.
- Text-based locators break when the UI is translated; for multi-language apps prefer test IDs.

## Q8. What is the difference between Selenium's Action interface and Actions class?

| | `Action` (interface) | `Actions` (class) |
|---|---|---|
| What it is | Represents a **single, built composite action** that can be performed | A **builder** used to chain low-level user interactions |
| Main method | `perform()` | Chaining methods (`moveToElement`, `click`, `keyDown`, `dragAndDrop`, `scrollToElement`...), `build()` returns an `Action`, `perform()` builds and performs |
| Package | `org.openqa.selenium.interactions.Action` | `org.openqa.selenium.interactions.Actions` |

### Example

```java
Actions actions = new Actions(driver);

// Build a composite action and perform later (Action interface)
Action selectRange = actions
        .keyDown(Keys.SHIFT)
        .click(firstRow)
        .click(lastRow)
        .keyUp(Keys.SHIFT)
        .build();
selectRange.perform();

// Most common: chain and perform directly
actions.moveToElement(accountMenu).pause(Duration.ofMillis(300))
       .click(driver.findElement(By.linkText("Statements")))
       .perform();

actions.dragAndDrop(source, target).perform();
actions.scrollToElement(footer).perform();
actions.contextClick(row).perform();
```

`perform()` on `Actions` internally calls `build().perform()`, so in Selenium 4 calling `build()` explicitly is optional; it's useful when you want to store and reuse the composite action.

Don't confuse these with the `Action` used in other frameworks; in Selenium, `Actions` is the user-interaction builder and `Action` the resulting executable sequence.

## Q9. What does TestNG's invocationCount do?

### Meaning

`invocationCount` runs the **same test method several times**. Combined with `threadPoolSize`, the invocations can run **in parallel**; `invocationTimeOut` limits the total time.

```java
@Test(invocationCount = 5)
public void loginIsStable() {
    // runs 5 times sequentially
}

@Test(invocationCount = 50, threadPoolSize = 10, invocationTimeOut = 60_000)
public void transferEndpointHandlesConcurrentRequests() {
    given().spec(authSpec)
           .body(new TransferRequest("ACC-1", "ACC-2", new BigDecimal("1.00")))
    .when().post("/transfers")
    .then().statusCode(201);
}
```

### Uses

- **Detect flaky tests**: run a suspicious test 20 times to see whether it fails intermittently.
- **Simple concurrency checks**: run a request in parallel to look for race conditions (e.g. duplicate submission handling).
- **Repeating with the same data** where repetition itself is the point.

### Limits

- Not a replacement for load-testing tools (JMeter, Gatling, k6): no realistic ramp-up, metrics or reports.
- Each invocation is reported as a separate result; shared state between invocations must be thread-safe when `threadPoolSize` > 1.
- For **different data** per run, use a `@DataProvider` instead.

## Q10. What are JMeter Thread Groups and Listeners, and how are they used in a performance test?

### Thread Group

A **Thread Group** defines the **virtual users** and how they are started:

| Setting | Meaning | Example |
|---|---|---|
| Number of threads (users) | Concurrent virtual users | 200 |
| Ramp-up period | Time to start all threads | 120 s (≈ 1.7 new users/s) |
| Loop count / duration | How many iterations or for how long | Run for 30 minutes |
| Action on error | Continue, start next loop, stop thread/test | Continue |

Variants and plugins: **setUp/tearDown Thread Groups** (prepare and clean test data), **Concurrency/Ultimate Thread Groups** and **Arrivals Thread Group** (from plugins) for precise load shapes. To control **throughput** (requests/s) rather than users, add a **Constant Throughput Timer** or **Throughput Shaping Timer**.

Inside a thread group you add **samplers** (HTTP Request), **config elements** (HTTP Request Defaults, CSV Data Set Config for test data, HTTP Header Manager, Cookie Manager), **timers** (think time), **assertions** (response code, JSON assertions, duration), and **extractors** (JSON Extractor for tokens and IDs).

### Listeners

**Listeners** collect and display results: View Results Tree (debugging), Summary Report, Aggregate Report (average, median, 90/95/99th percentiles, error %, throughput), graphs, **Backend Listener** (send metrics live to InfluxDB/Prometheus for Grafana).

Listeners in the GUI consume memory and CPU, so in real runs:

```bash
jmeter -n -t transfers.jmx -l results.jtl -e -o report/    # non-GUI, HTML dashboard
```

### Example: transfer API load test

```text
Test plan
 |- setUp Thread Group: create 500 test users (CSV)
 |- Thread Group: 300 users, ramp-up 300 s, duration 30 min
 |    |- CSV Data Set Config (users.csv)
 |    |- HTTP Request: POST /auth/token     -> JSON Extractor: token
 |    |- HTTP Request: GET  /accounts        (Header Manager: Bearer ${token})
 |    |- HTTP Request: POST /transfers       -> Response assertion: 201
 |    |- Uniform Random Timer (think time 1-3 s)
 |- Backend Listener -> InfluxDB -> Grafana (live view)
 |- (results.jtl -> HTML report after the run)
```

### Good practice

Run from separate load generator machines (distributed mode for high load), monitor the system under test (CPU, DB, GC) at the same time, use realistic data and think times, and compare percentiles, error rates and throughput against defined targets.

# Part 2: Intermediate Questions

## Q11. How would you wait for an element to become visible, and when would you use a FluentWait with customized polling and ignored exceptions?

### Explicit wait (WebDriverWait)

```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
WebElement balance = wait.until(
        ExpectedConditions.visibilityOfElementLocated(
                By.cssSelector("[data-testid='balance']")));
```

`WebDriverWait` polls (default every 500 ms) until the condition is true or the timeout expires (`TimeoutException`). It ignores `NotFoundException` by default.

Useful conditions: `visibilityOfElementLocated`, `elementToBeClickable`, `invisibilityOfElementLocated` (spinners), `textToBePresentInElementLocated`, `urlContains`, `numberOfElementsToBe`, `frameToBeAvailableAndSwitchToIt`, `alertIsPresent`.

### FluentWait

`WebDriverWait` is a subclass of `FluentWait`. Use `FluentWait` directly when you need **custom polling intervals, ignored exceptions, messages**, or to wait on something other than the driver.

```java
Wait<WebDriver> wait = new FluentWait<>(driver)
        .withTimeout(Duration.ofSeconds(30))
        .pollingEvery(Duration.ofSeconds(2))            // slower polling for a long job
        .ignoring(NoSuchElementException.class)
        .ignoring(StaleElementReferenceException.class) // table re-renders while loading
        .withMessage("Statement generation did not finish in 30 s");

WebElement downloadLink = wait.until(d -> {
    WebElement status = d.findElement(By.cssSelector("[data-testid='statement-status']"));
    return status.getText().equals("READY")
            ? d.findElement(By.linkText("Download PDF")) : null;   // null -> keep waiting
});
```

### When FluentWait is useful

- Long-running operations (report generation) where polling every 500 ms is wasteful.
- Elements re-rendered repeatedly (React/Angular lists): ignore `StaleElementReferenceException`.
- Custom conditions (text value, count of rows, a JavaScript variable, a file appearing on disk).
- Better failure messages.

### Avoid

- `Thread.sleep()`: slow and still flaky.
- **Mixing implicit and explicit waits**: implicit waits make explicit waits behave unpredictably (waits multiply). Keep implicit wait at 0 and use explicit waits.

## Q12. Write Selenium code to switch between multiple browser windows and return to the original window.

### Approach

1. Store the **original window handle**.
2. Perform the action that opens a new window/tab.
3. **Wait** until the number of windows increases.
4. Find the new handle (the one not equal to the original) and switch to it.
5. Work in the new window; close it if needed.
6. Switch back to the original handle.

### Code

```java
public class WindowSwitchingTest {

    @Test
    public void opensTermsInNewWindowAndReturns() {
        WebDriver driver = DriverManager.get();
        WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));

        String original = driver.getWindowHandle();
        Set<String> before = driver.getWindowHandles();

        driver.findElement(By.linkText("Terms and conditions")).click();   // opens new tab

        wait.until(d -> d.getWindowHandles().size() > before.size());
        String newWindow = driver.getWindowHandles().stream()
                .filter(h -> !before.contains(h))
                .findFirst()
                .orElseThrow();

        driver.switchTo().window(newWindow);
        wait.until(ExpectedConditions.titleContains("Terms"));
        assertThat(driver.findElement(By.tagName("h1")).getText())
                .contains("Terms and conditions");

        driver.close();                          // close the new window only
        driver.switchTo().window(original);      // must switch back explicitly

        assertThat(driver.findElement(By.id("accept-terms")).isDisplayed()).isTrue();
    }
}
```

### Selenium 4: opening a new tab or window yourself

```java
driver.switchTo().newWindow(WindowType.TAB);
driver.get("https://bank.example.com/help");
```

### Helper for several windows (switch by title)

```java
public static void switchToWindowWithTitle(WebDriver driver, String title) {
    for (String handle : driver.getWindowHandles()) {
        driver.switchTo().window(handle);
        if (driver.getTitle().contains(title)) return;
    }
    throw new NoSuchWindowException("No window with title containing: " + title);
}
```

Note: after `driver.close()`, the driver has no current window until you switch; any command before switching fails with `NoSuchWindowException`.

## Q13. How would you locate and interact with elements inside a shadow DOM?

### Meaning

Web components can use a **shadow DOM**: an encapsulated DOM tree attached to a **host element**. Normal `driver.findElement` from the document **cannot see** inside it.

### Selenium 4 approach

```java
// <bank-date-picker id="value-date"> #shadow-root <input class="date-input"> ...
WebElement host = driver.findElement(By.cssSelector("bank-date-picker#value-date"));
SearchContext shadowRoot = host.getShadowRoot();
WebElement input = shadowRoot.findElement(By.cssSelector("input.date-input"));
input.sendKeys("2026-12-24");
```

Nested shadow roots: repeat step by step.

```java
SearchContext outer = driver.findElement(By.cssSelector("bank-transfer-form"))
        .getShadowRoot();
SearchContext inner = outer.findElement(By.cssSelector("bank-amount-field"))
        .getShadowRoot();
inner.findElement(By.cssSelector("input")).sendKeys("250.00");
```

### Limitations and tips

- Inside a shadow root, use **CSS selectors**; XPath is not supported in shadow root searches.
- **Closed** shadow roots (`mode: 'closed'`) are not accessible to Selenium; ask developers for test hooks or test the component at the unit level.
- Wrap shadow navigation in page/component objects so tests stay readable.
- Waiting: wait for the host, then poll the shadow root search with a `FluentWait` ignoring `NoSuchElementException`.
- **Playwright** pierces open shadow DOM automatically with its CSS and role locators, which is simpler for component-heavy apps.

Older alternative (Selenium 3 era): `executeScript("return arguments[0].shadowRoot", host)`; no longer needed.

## Q14. How would you handle elements whose attributes change dynamically?

### Typical dynamic attributes

Generated IDs (`id="txn_83921"`), framework class names (`css-1a2b3c`), changing `aria-*` states, positions in lists that reorder, text that includes changing values (balances, dates).

### Strategies (in order of preference)

| Strategy | Example |
|---|---|
| **Stable test attributes** added by developers | `[data-testid='transfer-submit']`: best long-term solution |
| **Stable parts of attributes** | `input[id^='amount_']` (starts with), `[id$='_iban']`, `//input[starts-with(@id,'amount_')]` |
| **Relationships to stable elements** | Label → input: `//label[normalize-space()='IBAN']/following-sibling::input` or `By.id(label.getAttribute("for"))` |
| **Accessibility attributes** | `button[aria-label='Close dialog']`, role-based locators (Playwright `getByRole`) |
| **Text-based** (if not translated) | `//button[normalize-space()='Pay now']` |
| **Row context** | Find the table row by a known value (reference number), then the cell within it |
| **Relative locators** (Selenium 4) | `with(By.tagName("input")).toRightOf(By.id("currency-label"))` |

### Handling changes over time (state changes, re-rendering)

- Wait for the **condition**, not for an attribute that may change: `attributeToBe(locator, "aria-expanded", "true")`, `textMatches(...)`.
- Re-find elements after the page updates to avoid `StaleElementReferenceException`; keep `By` locators in page objects rather than cached `WebElement`s.
- Use `FluentWait` ignoring `StaleElementReferenceException` for lists that re-render.

### Team practice

Agree a **test-ID convention** with developers (part of the definition of done for new UI components); it removes most locator maintenance.

## Q15. What causes ElementClickInterceptedException, and how would you investigate and resolve it?

### Meaning

Selenium tried to click an element, but **another element would receive the click** at that point: something is covering the target.

```text
ElementClickInterceptedException: element click intercepted: Element <button id="pay">
is not clickable at point (640, 712). Other element would receive the click:
<div class="cookie-banner">...</div>
```

The message names the **intercepting element**, which is the main clue.

### Common causes

| Cause | Fix |
|---|---|
| Cookie banner, chat widget, toast notification | Accept/close the banner in test setup (or set a consent cookie); wait for toasts to disappear |
| Loading overlay/spinner still visible | Wait for `invisibilityOfElementLocated(spinner)` before clicking |
| Modal dialog or backdrop animation | Wait for the dialog to finish opening/closing |
| Sticky header/footer covering the element after scrolling | Scroll the element to the centre (`scrollIntoView({block:'center'})`) or Actions `scrollToElement` |
| Element not yet in its final position (animations, layout shifts) | Wait for `elementToBeClickable` and for animations to end |
| Small window size in CI (responsive layout changes) | Set a consistent window size (e.g. 1920×1080) in headless runs |
| Wrong element (a duplicate hidden element matched) | Make the locator more specific |

### Investigation

1. Read the exception's "Other element would receive the click".
2. Take a **screenshot** at failure (framework listener) and look.
3. Reproduce with the same window size as CI.
4. Check timing: does adding an explicit wait for the overlay to disappear fix it?

### Avoid

Using JavaScript click (`executeScript("arguments[0].click()")`) as a default fix: it bypasses what a real user experiences, so the test may pass while users can't click the button. Use it only when you deliberately accept that trade-off, and document why.

## Q16. How would you handle a browser authentication prompt in a Selenium test?

### Problem

HTTP Basic/Digest authentication shows a **native browser dialog**, which WebDriver can't interact with as a normal page element.

### Options

**1. Selenium 4 `HasAuthentication` (Chromium-based browsers via CDP/BiDi)**

```java
((HasAuthentication) driver).register(
        uri -> uri.getHost().contains("staging.bank.example.com"),
        UsernameAndPassword.of(System.getenv("STAGING_USER"),
                               System.getenv("STAGING_PASS")));
driver.get("https://staging.bank.example.com/");
```

**2. BiDi network interception** (newer Selenium versions support adding auth handlers through the WebDriver BiDi `Network` module, working across browsers that support BiDi).

**3. Credentials in the URL** (old approach, increasingly blocked by browsers):

```text
https://user:password@staging.bank.example.com/
```

**4. Avoid the prompt**: ask for test environments to whitelist test agents by IP, use a proxy that adds the `Authorization` header, or authenticate via the application's own login page instead of basic auth.

**Playwright**: set `httpCredentials` in the browser context.

### Notes

- Never hard-code credentials: read them from environment variables or a secrets store in CI.
- For **application login pages** (forms), handle them like normal pages; for faster tests, log in via API and inject the session cookie/token into the browser.
- Windows authentication (NTLM/Kerberos) prompts may need browser policies or a proxy.

## Q17. How would you automate a file upload, and when might a tool such as AutoIt be needed?

### Standard approach: send the file path to the `<input type="file">`

```java
WebElement fileInput = driver.findElement(By.cssSelector("input[type='file']"));
fileInput.sendKeys(Paths.get("src/test/resources/files/kyc-passport.pdf")
        .toAbsolutePath().toString());
driver.findElement(By.id("upload-submit")).click();
wait.until(ExpectedConditions.textToBePresentInElementLocated(
        By.cssSelector("[data-testid='upload-status']"), "Uploaded"));
```

- Works without opening the native file dialog: **don't click** the "Browse" button.
- If the input is hidden (styled upload buttons), it can still accept `sendKeys` in most browsers; if not, make it visible via JavaScript (style change), or ask developers for a test hook.
- **Remote/Grid execution**: the file is on the test machine, not the browser node. Use a `LocalFileDetector` so Selenium uploads the file to the node:

```java
((RemoteWebDriver) driver).setFileDetector(new LocalFileDetector());
```

- Multiple files: join paths with `\n` if the input has `multiple`.

### When AutoIt (or similar) might be needed

AutoIt (Windows) and tools like Sikuli or `java.awt.Robot` automate **native OS dialogs**. They're only needed when:

- the application **forces** the native dialog with no accessible `<input type="file">` (rare in modern web apps; some legacy plug-ins, Flash-era components, or desktop integrations), or
- you must test OS-level interactions (desktop apps).

Downsides: Windows-only (AutoIt), depends on screen focus, breaks in headless and parallel runs, not suitable for CI containers. Prefer the `sendKeys` approach or API-level upload tests.

### Also test

File size limits, wrong file types, and the backend processing via API tests (faster and more thorough than the UI for edge cases).

## Q18. How would you disable image loading for a Selenium test, and what effect could that have on test validity?

### Chrome/Edge

```java
ChromeOptions options = new ChromeOptions();
options.addArguments("--headless=new", "--window-size=1920,1080");
options.setExperimentalOption("prefs",
        Map.of("profile.managed_default_content_settings.images", 2));   // 2 = block
WebDriver driver = new ChromeDriver(options);
```

### Firefox

```java
FirefoxOptions options = new FirefoxOptions();
options.addPreference("permissions.default.image", 2);
WebDriver driver = new FirefoxDriver(options);
```

Alternatively, block image requests with network interception (CDP/BiDi) by URL pattern.

### Why do it

Faster page loads and lower bandwidth for large functional suites where images are irrelevant (e.g. form validation checks).

### Effects on validity

| Risk | Example |
|---|---|
| **Layout changes** | Missing images change element sizes/positions → different scroll positions, overlapping elements, different click points |
| **Missing functionality** | Image-based controls (icons as `<img>`), CAPTCHA images, image maps |
| **Events not fired** | Code waiting for image `load` events (lazy loading, galleries) never proceeds |
| **Visual and accessibility checks** | Visual regression, `alt` text presence checks become meaningless or wrong |
| **Performance measurements** | Page load timings not representative |
| **Defects missed** | Broken images or wrong images in production would not be detected |

### Recommendation

Use it only for suites that test non-visual logic, keep **at least one regular run** (e.g. nightly full-fidelity regression and visual tests) with images enabled, and document it in the test strategy.

## Q19. How would you use TestNG groups to execute only regression tests?

### Tag tests with groups

```java
public class TransferTests {

    @Test(groups = {"smoke", "regression"})
    public void canTransferBetweenOwnAccounts() { ... }

    @Test(groups = {"regression"})
    public void rejectsTransferAboveDailyLimit() { ... }

    @Test(groups = {"regression", "slow"})
    public void scheduledTransferExecutesOnDueDate() { ... }
}
```

Groups can also be put on the class (`@Test(groups = "regression")` at class level applies to all methods).

### Select groups in testng.xml

```xml
<suite name="Regression" parallel="classes" thread-count="4">
  <test name="Regression tests">
    <groups>
      <run>
        <include name="regression"/>
        <exclude name="slow"/>
      </run>
    </groups>
    <packages>
      <package name="com.bank.tests.*"/>
    </packages>
  </test>
</suite>
```

### From Maven (Surefire) or the command line

```bash
mvn test -Dgroups=regression -DexcludedGroups=slow
```

### Notes

- **Configuration methods** (`@BeforeMethod`, `@BeforeClass`) must belong to the selected groups or use `alwaysRun = true`, otherwise they're skipped when you run by group.

```java
@BeforeMethod(alwaysRun = true)
public void openBrowser() { ... }
```

- `dependsOnGroups` lets tests depend on group success (use sparingly; independent tests are better).
- Groups help CI stages: `smoke` on every build, `regression` nightly, `slow`/`e2e` before releases.
- Keep group names consistent (documented list) and use them for reporting filters.

## Q20. How would you rerun failed TestNG tests while preserving visibility into the original failures?

### Options

**1. `testng-failed.xml`**: after a run, TestNG writes `test-output/testng-failed.xml` containing only failed tests; a CI step can run it again. Both runs produce separate reports.

**2. `IRetryAnalyzer`**: retries a failed test immediately, up to a limit.

```java
public class LimitedRetry implements IRetryAnalyzer {
    private static final int MAX = 1;
    private int attempts = 0;

    @Override
    public boolean retry(ITestResult result) {
        if (attempts < MAX && isRetryable(result.getThrowable())) {
            attempts++;
            result.setAttribute("retried", true);
            log.warn("Retrying {} (attempt {}) after: {}", result.getName(), attempts,
                     result.getThrowable().toString());
            return true;
        }
        return false;
    }

    private boolean isRetryable(Throwable t) {          // retry only infrastructure issues
        return t instanceof WebDriverException && !(t instanceof NoSuchElementException);
    }
}
```

Attach it globally with an `IAnnotationTransformer` (Q21) instead of on every test.

### Preserving visibility

- TestNG marks the first failed attempt as **SKIPPED** (retried) and the final result as passed/failed: make sure reports show **"passed after retry"** as a separate status, not as a normal pass. Allure shows retries in the test's history ("flaky" marker); Extent reports can log each attempt.
- Keep **evidence from the first failure**: screenshot, logs, video, browser console logs.
- Export a **flaky-test list** (tests that passed only after retry) from each run and track it over time; create tickets.
- Limit retries (1, at most 2), and retry only categories that are plausibly environmental (Grid disconnects, timeouts), never assertion failures on business values.
- Report the original failure count to the team, e.g. "412 passed, 3 failed, 5 passed after retry".

Retries are a temporary safety net for infrastructure noise, not a way to make red builds green (see Q30).

## Q21. What is TestNG's IAnnotationTransformer, and how would you implement its transform method for a practical use case?

### Meaning

`IAnnotationTransformer` is a TestNG **listener** that can **modify `@Test` annotations at runtime**, before tests run: enable/disable tests, set retry analyzers, invocation counts, timeouts, priorities, data providers, groups.

### Method signature

```java
void transform(ITestAnnotation annotation, Class testClass,
               Constructor testConstructor, Method testMethod);
```

### Practical use case 1: apply a retry analyzer to all tests

```java
public class GlobalRetryTransformer implements IAnnotationTransformer {
    @Override
    public void transform(ITestAnnotation annotation, Class testClass,
                          Constructor testConstructor, Method testMethod) {
        if (annotation.getRetryAnalyzerClass() == null
                || annotation.getRetryAnalyzerClass() == DisabledRetryAnalyzer.class) {
            annotation.setRetryAnalyzer(LimitedRetry.class);
        }
    }
}
```

### Practical use case 2: disable tests for a known defect or environment

```java
public class KnownIssuesTransformer implements IAnnotationTransformer {
    private final Set<String> quarantined = QuarantineList.load();   // e.g. from a file

    @Override
    public void transform(ITestAnnotation annotation, Class testClass,
                          Constructor testConstructor, Method testMethod) {
        if (testMethod == null) return;
        String id = testMethod.getDeclaringClass().getSimpleName()
                + "." + testMethod.getName();
        if (quarantined.contains(id)) {
            annotation.setEnabled(false);  // still listed in a report section
        }
        if ("prod-like".equals(System.getProperty("env"))
                && Arrays.asList(annotation.getGroups()).contains("destructive")) {
            annotation.setEnabled(false);  // never run destructive tests there
        }
    }
}
```

### Registering it

`IAnnotationTransformer` must be registered in `testng.xml` or via the command line/Surefire (not with `@Listeners` on a class, because annotations are transformed before classes are instantiated):

```xml
<suite name="Regression">
  <listeners>
    <listener class-name="com.bank.framework.GlobalRetryTransformer"/>
  </listeners>
  ...
</suite>
```

Other uses: setting `invocationCount` from a system property for stability runs, assigning timeouts to UI tests globally, attaching data providers by naming convention.

## Q22. How do a Cucumber Scenario Outline with an Examples table and a step-level DataTable differ?

### Scenario Outline + Examples: run the **whole scenario several times**

```gherkin
Scenario Outline: Transfer amount validation
  Given I am logged in as a retail customer
  When I transfer <amount> EUR from "Current" to "Savings"
  Then I should see "<message>"

  Examples:
    | amount   | message                    |
    | 0.99     | Minimum amount is 1.00     |
    | 1.00     | Transfer completed         |
    | 10000.01 | Maximum amount is 10,000.00 |
```

Each row produces **one scenario execution** (3 runs here), reported separately. Use it for **data-driven tests** of the same behaviour (boundaries, equivalence classes).

### DataTable: pass **structured data to one step**, in a single execution

```gherkin
Scenario: Create a standing order
  Given I am logged in as a retail customer
  When I create a standing order with:
    | from      | Current          |
    | to        | DE89370400440532013000 |
    | amount    | 250.00           |
    | frequency | MONTHLY          |
    | startDate | 2027-01-01       |
  Then the standing order should be listed as "Active"
```

```java
@When("I create a standing order with:")
public void createStandingOrder(Map<String, String> data) {
    standingOrderPage.create(new StandingOrder(
            data.get("from"), data.get("to"), new BigDecimal(data.get("amount")),
            Frequency.valueOf(data.get("frequency")),
            LocalDate.parse(data.get("startDate"))));
}
```

DataTables can be converted to `List<Map<String,String>>`, `List<List<String>>`, or custom objects via `@DataTableType`.

| | Scenario Outline + Examples | DataTable |
|---|---|---|
| Scope | Whole scenario | One step |
| Executions | One per row | One |
| Purpose | Same behaviour with different inputs/outputs | Pass complex or multi-row input to a step |
| Reporting | Each row is a separate scenario result | Part of a single scenario |

They can be combined: a Scenario Outline whose steps also use DataTables (with `<placeholders>` inside the table).

## Q23. How would you use tagged conditional hooks and control the execution order of Cucumber hooks?

### Tagged hooks

Hooks run only for scenarios with matching **tag expressions**:

```java
public class Hooks {

    @Before(value = "@ui", order = 10)
    public void startBrowser(Scenario scenario) {
        DriverManager.start();
    }

    @Before(value = "@api and not @no-auth", order = 20)
    public void obtainToken() {
        TestContext.get().setToken(AuthClient.tokenFor("retail-user"));
    }

    @Before(value = "@needs-funded-account", order = 30)
    public void createFundedAccount() {
        TestContext.get().setAccount(TestDataApi.createAccountWithBalance("5000.00"));
    }

    @After(value = "@ui", order = 10)
    public void closeBrowser(Scenario scenario) {
        if (scenario.isFailed()) {
            byte[] png = ((TakesScreenshot) DriverManager.get())
                    .getScreenshotAs(OutputType.BYTES);
            scenario.attach(png, "image/png", "failure-screenshot");
        }
        DriverManager.quit();
    }

    @After(value = "@needs-funded-account", order = 20)
    public void deleteTestAccount() {
        TestDataApi.delete(TestContext.get().account());
    }
}
```

```gherkin
@ui @needs-funded-account
Scenario: Pay a bill from a funded account
  ...
```

### Execution order

| Hook type | Order rule |
|---|---|
| `@Before`, `@BeforeStep` | **Lower `order` runs first** (default 10000) |
| `@After`, `@AfterStep` | **Higher `order` runs first** (reverse), so teardown mirrors setup |
| `@BeforeAll`/`@AfterAll` (static) | Once per test run; same ordering rules |

In the example: browser starts (10), then token (20), then account (30); after the scenario: account deletion (20) runs **before** closing the browser (10), and the screenshot is taken before quitting.

### Tips

- Keep hooks for **technical setup/teardown**; business preconditions belong in `Given` steps so readers see them.
- Tag expressions support `and`, `or`, `not` and parentheses.
- Avoid order dependencies between hooks of different classes unless explicitly ordered.

## Q24. How would you add custom reports using Extent Reports or Allure, including useful failure evidence?

### What useful evidence looks like

For each failed test: screenshot (full page and/or element), page source or DOM snapshot, browser console logs, network/API request and response (headers sanitised), test data used, environment (browser, version, build number, URL), framework logs for that test, and a video for UI tests if available. Plus links to the defect/ticket and test management IDs.

### Allure (TestNG or Cucumber)

```java
public class AllureListener implements ITestListener {
    @Override
    public void onTestFailure(ITestResult result) {
        WebDriver driver = DriverManager.getOrNull();
        if (driver != null) {
            Allure.addAttachment("Screenshot", "image/png",
                    new ByteArrayInputStream(((TakesScreenshot) driver)
                            .getScreenshotAs(OutputType.BYTES)), "png");
            Allure.addAttachment("Page source", "text/html",
                    driver.getPageSource(), "html");
            Allure.addAttachment("Browser console", "text/plain",
                    ConsoleLogs.collect(driver));
        }
        Allure.addAttachment("Test log", "text/plain", TestLogAppender.logsFor(result));
    }
}
```

```java
@Test
@Epic("Payments") @Feature("Transfers") @Story("Limits")
@Severity(SeverityLevel.CRITICAL) @TmsLink("TC-2041")
public void rejectsTransferAboveDailyLimit() {
    Allure.step("Log in as retail customer", () -> loginPage.loginAs(RETAIL));
    Allure.step("Submit transfer of 12,000 EUR", () -> transferPage.submit("12000.00"));
    Allure.step("Verify limit error", () ->
        assertThat(transferPage.error()).contains("daily limit"));
}
```

- REST Assured: `AllureRestAssured` filter attaches requests/responses automatically.
- `environment.properties` and `categories.json` (group failures by type: product defect, test defect, infrastructure).
- History and trends across CI runs (keep the `history` folder), flaky markers for retried tests.

### Extent Reports

```java
ExtentReports extent = new ExtentReports();
extent.attachReporter(new ExtentSparkReporter("target/extent/index.html"));
extent.setSystemInfo("Environment", System.getProperty("env"));

ExtentTest test = extent.createTest(result.getMethod().getMethodName())
        .assignCategory(result.getMethod().getGroups());
test.fail(result.getThrowable(),
        MediaEntityBuilder.createScreenCaptureFromBase64String(base64Screenshot).build());
extent.flush();
```

In parallel runs, keep the current `ExtentTest` in a `ThreadLocal` (Q29).

### Practical tips

Embed screenshots as Base64 or keep paths relative so reports work when downloaded from CI; mask secrets and personal data; publish reports as CI artifacts with links in notifications.

## Q25. How would you configure Log4j2 levels and appenders to make an automation framework easier to troubleshoot?

### Goals

- Enough detail to diagnose failures (which step, which data, which request) without drowning in noise.
- Logs **per test** (especially in parallel runs), attached to reports.
- Different verbosity locally vs in CI, changeable without code changes.

### Example `log4j2.xml`

```xml
<Configuration status="WARN">
  <Properties>
    <Property name="pattern">
      %d{HH:mm:ss.SSS} %-5level [%t] [%X{testName}] %c{1} - %msg%n
    </Property>
  </Properties>
  <Appenders>
    <Console name="Console">
      <PatternLayout pattern="${pattern}"/>
      <ThresholdFilter level="${sys:consoleLevel:-INFO}"/>
    </Console>
    <RollingFile name="File" fileName="target/logs/automation.log"
                 filePattern="target/logs/automation-%i.log.gz">
      <PatternLayout pattern="${pattern}"/>
      <Policies><SizeBasedTriggeringPolicy size="20 MB"/></Policies>
      <DefaultRolloverStrategy max="5"/>
    </RollingFile>
    <Routing name="PerTest">
      <Routes pattern="$${ctx:testName}">
        <Route>
          <File name="test-${ctx:testName}"
                fileName="target/logs/tests/${ctx:testName}.log">
            <PatternLayout pattern="${pattern}"/>
          </File>
        </Route>
      </Routes>
    </Routing>
  </Appenders>
  <Loggers>
    <Logger name="com.bank.framework" level="DEBUG"/>
    <Logger name="io.restassured" level="INFO"/>
    <Logger name="org.openqa.selenium" level="WARN"/>
    <Logger name="io.netty" level="WARN"/>
    <Root level="INFO">
      <AppenderRef ref="Console"/>
      <AppenderRef ref="File"/>
      <AppenderRef ref="PerTest"/>
    </Root>
  </Loggers>
</Configuration>
```

### Using it in the framework

```java
@BeforeMethod(alwaysRun = true)
public void setTestContext(Method method) {
    ThreadContext.put("testName", getClass().getSimpleName() + "." + method.getName());
}

@AfterMethod(alwaysRun = true)
public void clearTestContext() { ThreadContext.clearMap(); }
```

```java
private static final Logger log = LogManager.getLogger(TransferPage.class);
public void submit(String amount) {
    log.info("Submitting transfer of {} EUR", amount);
    log.debug("Locator: {}", SUBMIT);
}
```

### Level guidance

| Level | Use for |
|---|---|
| ERROR | Framework failures (driver could not start) |
| WARN | Retries, fallbacks, unexpected but tolerated situations |
| INFO | Test steps and key actions ("Logged in as retail user") |
| DEBUG | Locators, waits, request/response bodies (sanitised) |
| TRACE | Very detailed internals, only locally |

Override levels per run (`-DconsoleLevel=DEBUG`); attach the per-test log file to Allure/Extent on failure; never log passwords or tokens.

## Q26. What is the role of an ObjectMapper in REST Assured, and how would you serialize request objects and deserialize responses?

### Role

REST Assured uses an **ObjectMapper** abstraction to convert Java objects to request bodies (**serialization**) and response bodies to Java objects (**deserialization**). It detects Jackson, Gson, JSON-B or JAXB on the classpath (Jackson most commonly). You can configure the mapper (naming strategies, date formats, unknown properties).

### Request and response models

```java
public record TransferRequest(String fromAccount, String toAccount,
                              BigDecimal amount, String currency, String reference) {}

@JsonIgnoreProperties(ignoreUnknown = true)
public record TransferResponse(String transferId, String status,
                               BigDecimal amount, Instant createdAt) {}
```

### Serialize and deserialize

```java
TransferResponse response =
    given()
        .spec(authSpec)
        .contentType(ContentType.JSON)
        .body(new TransferRequest("ACC-1", "ACC-2",
                new BigDecimal("150.00"), "EUR", "rent"))
    .when()
        .post("/transfers")
    .then()
        .statusCode(201)
        .extract().as(TransferResponse.class);

assertThat(response.status()).isEqualTo("COMPLETED");
assertThat(response.amount()).isEqualByComparingTo("150.00");
```

Generic types:

```java
List<Account> accounts = given().spec(authSpec).get("/accounts")
        .then().statusCode(200)
        .extract().as(new TypeRef<List<Account>>() {});
```

### Customising the Jackson mapper

```java
ObjectMapper jackson = new ObjectMapper()
        .registerModule(new JavaTimeModule())
        .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS)
        .disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES)
        .configure(DeserializationFeature.USE_BIG_DECIMAL_FOR_FLOATS, true);

RestAssured.config = RestAssuredConfig.config().objectMapperConfig(
        ObjectMapperConfig.objectMapperConfig()
                .jackson2ObjectMapperFactory((type, charset) -> jackson));
```

### Tips

- Use `BigDecimal` for money to avoid floating-point surprises.
- For **negative tests** (invalid payloads), send raw JSON strings or maps; typed objects can't express invalid shapes.
- Validate structure with JSON Schema (`matchesJsonSchemaInClasspath("transfer-response.json")`) in addition to deserializing.
- Ignoring unknown properties keeps tests stable when the API adds fields (backward-compatible changes).

## Q27. How would you write Postman assertions for response status codes and diagnose an unexpected 405 response?

### Assertions

```javascript
pm.test("status is 201 Created", () => pm.response.to.have.status(201));

pm.test("Location header points to the new transfer", () => {
    pm.response.to.have.header("Location");
    pm.expect(pm.response.headers.get("Location")).to.match(/\/transfers\/[\w-]+$/);
});

pm.test("body has transferId and COMPLETED status", () => {
    const body = pm.response.json();
    pm.expect(body.transferId).to.be.a("string").and.not.empty;
    pm.expect(body.status).to.eql("COMPLETED");
});

pm.test("content type is JSON", () =>
    pm.expect(pm.response.headers.get("Content-Type")).to.include("application/json"));

pm.collectionVariables.set("transferId", pm.response.json().transferId);
```

Status class checks: `pm.expect(pm.response.code).to.be.oneOf([200, 201])`, `pm.response.to.be.success` (2xx), `pm.response.to.be.clientError` (4xx).

### Diagnosing 405 Method Not Allowed

405 means the server **recognised the URL** but **doesn't allow that HTTP method** on it.

| Check | Typical finding |
|---|---|
| **Method** | Sending `GET` instead of `POST`, or `PUT` where the API uses `PATCH` |
| **`Allow` response header** | Lists the allowed methods (e.g. `Allow: GET, POST`) |
| **URL path** | Trailing slash or wrong path matching a different endpoint (`/transfers/` vs `/transfers`), missing ID (`PUT /accounts` instead of `PUT /accounts/{id}`) |
| **Environment/base URL** | Pointing to the frontend server or a static host, which only allows GET |
| **Gateway/proxy rules** | API gateway or WAF allows only certain methods; CORS preflight (`OPTIONS`) not configured |
| **Method override** | Some proxies convert methods; `X-HTTP-Method-Override` misuse |
| **API version** | Endpoint method changed between versions |
| **Postman redirects** | Following a 301/302 redirect turns `POST` into `GET` (check "Automatically follow redirects" and the Console) |

Use the **Postman Console** (View → Show Postman Console) to see the actual request after variables and redirects, and compare with the OpenAPI specification.

# Part 3: Advanced and Scenario-Based Questions

## Q28. How would you run Cucumber scenarios in parallel without sharing mutable test data or browser sessions?

### Run in parallel

**JUnit Platform** (recommended with Cucumber 7):

```properties
# src/test/resources/junit-platform.properties
cucumber.execution.parallel.enabled=true
cucumber.execution.parallel.config.strategy=fixed
cucumber.execution.parallel.config.fixed.parallelism=4
cucumber.plugin=pretty, io.qameta.allure.cucumber7jvm.AllureCucumber7Jvm
```

**TestNG**: extend `AbstractTestNGCucumberTests` and override the data provider:

```java
public class ParallelRunner extends AbstractTestNGCucumberTests {
    @Override
    @DataProvider(parallel = true)
    public Object[][] scenarios() { return super.scenarios(); }
}
```

### Keep state isolated

| Shared thing | Isolation approach |
|---|---|
| **Scenario state** (IDs, responses, page objects) | Dependency injection with **PicoContainer** (or Spring/Guice): a new instance of each step-definition/context class **per scenario** |
| **Browser sessions** | One WebDriver per scenario (or per thread) created in a `@Before` hook and quit in `@After`; never a static driver |
| **Test data** | Unique data per scenario: create users/accounts via API with unique names (`UUID`), or allocate from a pool with locking; never two scenarios using the same account balance |
| **Static fields/singletons** | Avoid; or make them immutable (config) |
| **Files and downloads** | Separate download directory per scenario |
| **Reports and logs** | Thread-safe reporters; per-scenario log context |

### Example with PicoContainer

```java
public class ScenarioContext {                 // new instance per scenario
    private WebDriver driver;
    private String accountId;
    // getters/setters
}

public class Hooks {
    private final ScenarioContext ctx;
    public Hooks(ScenarioContext ctx) { this.ctx = ctx; }

    @Before("@ui")
    public void start() { ctx.setDriver(DriverFactory.create()); }

    @After("@ui")
    public void stop() { ctx.getDriver().quit(); }
}

public class TransferSteps {
    private final ScenarioContext ctx;
    public TransferSteps(ScenarioContext ctx) { this.ctx = ctx; }

    @Given("I have a funded account")
    public void fundedAccount() {
        ctx.setAccountId(TestDataApi.createAccount("5000.00", "auto-" + UUID.randomUUID()));
    }
}
```

### Also

- Mark scenarios that **can't** run in parallel (shared global settings) with a tag and run them in a separate sequential execution, or use JUnit Platform's exclusive resources.
- Size parallelism to the Grid/browser capacity and the test environment's capacity.
- Make scenarios **independent**: no ordering assumptions.

## Q29. Why is ThreadLocal used in some Selenium frameworks, and how would you manage WebDriver creation and cleanup safely?

### Why ThreadLocal

When tests run **in parallel threads** (TestNG `parallel="methods"`), each thread needs **its own WebDriver**. A single static `WebDriver` would be shared, causing tests to control each other's browsers. `ThreadLocal<WebDriver>` gives each thread its own driver while keeping a convenient static access point (`DriverManager.get()`).

### Implementation

```java
public final class DriverManager {
    private static final ThreadLocal<WebDriver> DRIVER = new ThreadLocal<>();

    private DriverManager() {}

    public static void start(String browser) {
        if (DRIVER.get() != null) {
            throw new IllegalStateException("Driver already started on this thread");
        }
        DRIVER.set(DriverFactory.create(browser));     // local or RemoteWebDriver (Grid)
    }

    public static WebDriver get() {
        WebDriver driver = DRIVER.get();
        if (driver == null) throw new IllegalStateException("No driver for this thread");
        return driver;
    }

    public static void quit() {
        WebDriver driver = DRIVER.get();
        try {
            if (driver != null) driver.quit();
        } finally {
            DRIVER.remove();                           // essential with thread pools
        }
    }
}
```

```java
public abstract class BaseTest {
    @BeforeMethod(alwaysRun = true)
    @Parameters({"browser"})
    public void setUp(@Optional("chrome") String browser) {
        DriverManager.start(browser);
    }

    @AfterMethod(alwaysRun = true)
    public void tearDown(ITestResult result) {
        if (!result.isSuccess()) Evidence.capture(DriverManager.get(), result);
        DriverManager.quit();
    }
}
```

### Safety rules

- **Always `quit()` in `@AfterMethod(alwaysRun = true)`** (or a listener), even when setup or the test fails; otherwise browsers leak on the Grid.
- **Always `remove()`** the ThreadLocal value: thread pools reuse threads, so a stale driver could be picked up by the next test.
- Don't create drivers in static initialisers or constructors of page objects; pass `DriverManager.get()` or inject the driver.
- Page objects shouldn't be shared between threads.
- Don't pass the driver to other threads (async code) unless designed for it.
- Add a JVM shutdown hook or Grid session timeouts as a safety net.

Alternative designs: dependency injection of a driver per test instance (e.g. with a test context object), or frameworks like Selenide that manage this for you. Playwright uses one `BrowserContext` per test, created and closed by the test fixture.

## Q30. Selenium tests fail intermittently. How would you distinguish synchronization problems, unstable locators, shared state, and environment failures?

### Collect evidence first

For every failure: exception type and message, screenshot, page source, browser console, network log, timing, test data used, node/browser, parallel neighbours. Track failures over many runs (Allure history, a flaky-test dashboard).

### Classify by signature

| Category | Typical signatures | Confirmation |
|---|---|---|
| **Synchronization** | `NoSuchElementException`/`ElementNotInteractable`/`ElementClickIntercepted` right after navigation or an action; screenshot shows a spinner or the old page; passes with a longer wait | Failures cluster at slow steps; adding the correct explicit wait fixes it consistently |
| **Unstable locators** | `NoSuchElementException` on the same locator, while the screenshot shows the element present; fails after UI changes or with certain data (dynamic IDs, index-based XPaths) | Locator matches zero or multiple elements in page source; inspect DOM differences between passing and failing runs |
| **Shared state / test interdependence** | Failures only in parallel or in certain orders; data conflicts ("account already exists", unexpected balance); stale sessions; passes when run alone | Run alone vs suite, random order, single thread vs parallel; check data reuse and static fields |
| **Environment** | Timeouts across many unrelated tests at the same time, 5xx errors, Grid session errors (`SessionNotCreated`, `UnreachableBrowser`), DNS/certificate issues, slow test environment, third-party sandbox outages | Correlate failure times across tests; check environment monitoring and Grid health |
| **Genuine application defects** (intermittent) | Race conditions in the app, wrong data occasionally | Reproduce manually or via API; check app logs; this is a real bug |

### Steps

1. **Rerun the single test many times** (`invocationCount`, Q9) in isolation: if it still flakes, it's synchronization/locator/app; if not, shared state or environment.
2. **Run with parallelism off** and in random order.
3. **Compare timestamps** of failures across tests: clustered = environment.
4. **Review the test code**: `Thread.sleep`, implicit+explicit wait mixing, cached `WebElement`s, absolute XPaths, static driver/data.

### Fixes

| Category | Fix |
|---|---|
| Synchronization | Explicit waits on the right condition (spinner gone, element clickable, network idle), no sleeps |
| Locators | Test IDs, robust selectors, component objects |
| Shared state | Unique data per test, ThreadLocal/DI for drivers, independent tests |
| Environment | Health checks before suites, dedicated test environments, service virtualisation for unstable third parties, Grid capacity |
| App defects | Raise bugs with evidence |

Quarantine known flaky tests with owners and deadlines; never let retries hide them permanently.

## Q31. How would you structure Playwright integration tests so they remain isolated, maintainable, and easy to diagnose?

### Isolation

- **New browser context per test** (Playwright Test does this by default): separate cookies, storage, sessions, at low cost.
- **Authentication once, reused safely**: a setup project logs in and saves `storageState` per role; tests start authenticated without sharing mutable state.
- **Test data via API** in fixtures, unique per test, cleaned up after.
- **Network control**: `page.route()` to mock or fail specific third-party calls when testing UI behaviour; real APIs for integration paths.

### Maintainability

```typescript
// fixtures.ts
type Fixtures = { transferPage: TransferPage; fundedAccount: Account };

export const test = base.extend<Fixtures>({
  fundedAccount: async ({ request }, use) => {
    const account = await createAccount(request, { balance: "5000.00" });
    await use(account);
    await deleteAccount(request, account.id);          // cleanup even on failure
  },
  transferPage: async ({ page }, use) => {
    await use(new TransferPage(page));
  },
});
```

```typescript
// transfer.spec.ts
test.describe("Transfers", () => {
  test.use({ storageState: "playwright/.auth/retail.json" });

  test("rejects amount above daily limit", async ({ transferPage, fundedAccount }) => {
    await transferPage.open();
    await transferPage.transfer({ from: fundedAccount.id, to: "DE89...", amount: "12000" });
    await expect(transferPage.error).toHaveText(/daily limit/i);
  });
});
```

```typescript
// transfer.page.ts
export class TransferPage {
  constructor(private page: Page) {}
  readonly error = this.page.getByRole("alert");
  async open() { await this.page.goto("/transfers/new"); }
  async transfer(t: { from: string; to: string; amount: string }) {
    await this.page.getByLabel("From account").selectOption(t.from);
    await this.page.getByLabel("IBAN").fill(t.to);
    await this.page.getByLabel("Amount").fill(t.amount);
    await this.page.getByRole("button", { name: "Transfer" }).click();
  }
}
```

Principles:

- **User-facing locators** (`getByRole`, `getByLabel`, `getByTestId`) instead of CSS/XPath chains.
- **Web-first assertions** (`await expect(locator).toHaveText(...)`) which auto-wait; no manual sleeps.
- Page objects/fixtures for reuse; tests read like user stories.
- Projects in `playwright.config.ts` for browsers, environments and roles.

### Diagnosability

```typescript
export default defineConfig({
  retries: process.env.CI ? 1 : 0,
  reporter: [["html"], ["junit", { outputFile: "results/junit.xml" }]],
  use: {
    trace: "on-first-retry",          // full trace: DOM snapshots, network, console
    screenshot: "only-on-failure",
    video: "retain-on-failure",
  },
});
```

`test.step()` for readable reports, meaningful test titles and annotations (issue links), and the **Trace Viewer** to replay failures step by step.

## Q32. Playwright tests pass locally but fail intermittently in CI. How would you use failure evidence to identify and fix the cause?

### Collect evidence in CI

Enable traces (`trace: "on-first-retry"` or `retain-on-failure`), screenshots, videos and the HTML report as CI artifacts; log browser console errors and failed network requests.

### Use the Trace Viewer

`npx playwright show-trace trace.zip` shows each action with DOM snapshots before/after, the network requests and responses, console messages, timing, and the locator Playwright tried to resolve.

### Common CI-only causes and how evidence reveals them

| Cause | Evidence | Fix |
|---|---|---|
| **Slower CI machines** (timing assumptions) | Actions wait close to the timeout; responses arrive late | Rely on web-first assertions; avoid `waitForTimeout`; increase specific timeouts sensibly; reduce workers |
| **Parallel workers sharing data** | Failures only with multiple workers; data from other tests visible | Unique data per test; `test.describe.configure({ mode: 'serial' })` only where truly needed |
| **Different viewport/locale/timezone** | Screenshots show mobile layout; dates formatted differently | Set `viewport`, `locale`, `timezoneId` in config |
| **Headless vs headed differences** | Fonts, animations, file downloads | Same mode locally (`--headed=false`), disable animations, wait for downloads with `page.waitForEvent('download')` |
| **Environment/backend instability** | 5xx or slow API responses in network tab | Health checks before tests, mock unstable third parties, report environment failures separately |
| **Missing dependencies in CI** | Browser launch errors | `npx playwright install --with-deps`, official Docker image matching the Playwright version |
| **Test order dependency** | Fails when run in a different order or shard | Make tests independent; run locally with `--shard` and `--repeat-each` |
| **Real race conditions in the app** | UI briefly shows wrong state; console errors | Raise a defect; add an assertion that catches it reliably |

### Reproduce locally

```bash
npx playwright test transfer.spec.ts --repeat-each=20 --workers=4
CI=1 npx playwright test --project=chromium      # same config branch as CI
```

Run inside the same Docker image as CI if differences persist.

### Process

Mark flaky tests as such in reports (Playwright reports "flaky" when passing on retry), track them, fix causes, and keep retries low (1 in CI) so they don't hide real problems.

## Q33. How have you used Java collections and streams in an automation framework, and why were those choices appropriate?

### Examples

| Need | Collection / stream use | Why appropriate |
|---|---|---|
| Test configuration (env URLs, credentials keys) | `Map<String, String>` loaded once, wrapped in an immutable `Map.copyOf` | Fast lookup by key; immutable so parallel tests can't change it |
| Data-driven test data | `List<Map<String, String>>` from CSV/Excel, converted to records via streams | Ordered rows, easy to map to typed objects |
| Unique window handles | `Set<String>` from `getWindowHandles()`, stream filter for the new one | Handles are unique; set difference is natural |
| Verifying table content | `List<WebElement>` → `stream().map(WebElement::getText).toList()` | Compare UI table to expected list in one assertion |
| Checking sort order | Compare list to a sorted copy | Simple, readable |
| Grouping results for reports | `Collectors.groupingBy(Result::status, counting())` | Summaries per status/category |
| Per-thread resources | `ThreadLocal`, `ConcurrentHashMap<Long, ...>` | Thread safety in parallel runs |
| Deduplicating failures | `LinkedHashSet` | Unique, keeps order for reports |
| Queue of test accounts | `BlockingQueue<Account>` pool shared by parallel tests | Thread-safe borrow/return of limited test data |

### Code examples

```java
// Verify transactions table is sorted by date descending
List<LocalDate> dates = transactionsPage.rows().stream()
        .map(row -> row.findElement(By.cssSelector("[data-col='date']")).getText())
        .map(LocalDate::parse)
        .toList();
assertThat(dates).isSortedAccordingTo(Comparator.reverseOrder());
```

```java
// Compare UI balances with API balances by account ID
Map<String, BigDecimal> apiBalances = accountsApi.list().stream()
        .collect(Collectors.toMap(Account::id, Account::balance));
Map<String, BigDecimal> uiBalances = dashboardPage.balancesByAccountId();
assertThat(uiBalances).containsExactlyInAnyOrderEntriesOf(apiBalances);
```

```java
// Test data pool shared by parallel tests
private static final BlockingQueue<TestUser> USERS =
        new LinkedBlockingQueue<>(TestUsers.loadAll());

TestUser user = USERS.poll(30, TimeUnit.SECONDS);   // borrow
try { ... } finally { USERS.offer(user); }           // return
```

### Cautions

- Streams over `WebElement`s re-read the DOM lazily; collect texts once to avoid `StaleElementReferenceException` in long pipelines.
- Avoid parallel streams with WebDriver (the driver isn't thread-safe).
- Prefer immutable collections for shared configuration; use concurrent collections only where shared mutation is truly needed.
- Compare `BigDecimal` with `compareTo`/`isEqualByComparingTo` (scale differences).

## Q34. How would you estimate automation work and track testing progress and quality during an Agile release?

### Estimating automation work

**Step 1: Break down by test type and scenario.** API tests, UI tests, data setup, framework changes. Use the story's acceptance criteria as the scope.

**Step 2: Classify complexity** using reference examples from past work (relative sizing), as in the table below.

| Size | Example | Typical effort |
|---|---|---|
| S | New API test for an existing endpoint pattern | Hours |
| M | New UI flow with existing page objects; data setup via API | 1–2 days |
| L | New component types (shadow DOM widget), new test data generator, new integration (third-party sandbox) | 3–5 days |

**Step 3: Include the hidden work.** Test data creation, environment setup, reviews, stabilisation, CI integration, maintenance of existing tests affected by UI changes.

**Step 4: Estimate as a team** (planning poker) with developers, since testability depends on them (test IDs, APIs for data setup).

**Step 5: Automate in the same sprint** as the feature where possible ("in-sprint automation"), prioritising by risk and regression value.

### Tracking progress

| Metric | Purpose |
|---|---|
| Acceptance criteria covered by tests (automated vs manual) per story | Scope progress |
| Test execution status (passed/failed/blocked/not run) per release scope | Readiness |
| Automation backlog burn-down | Automation progress |
| Defects found by severity, open vs closed, age | Quality and risk |
| Build/regression pass rate and flaky test count | Suite health |
| Requirement/risk coverage matrix | Gaps |

Tools: Jira/Xray/Zephyr/TestRail dashboards, Allure trends, CI dashboards.

### Tracking quality (not only progress)

- Defect trends and leakage (Q3), escaped defects per release.
- Time to feedback (suite duration), flakiness rate.
- Risk-based view: critical flows (payments, login) all covered and green.

### Communicating

A short release quality report for stakeholders: scope tested, results, open risks and defects with severity, recommendation (go/no-go) and known limitations. Raise risks early in stand-ups rather than at the end.

## Q35. A defect escapes despite passing automated tests. How would you perform root-cause analysis and improve test coverage, test data, or the testing process?

### Step 1: Understand the defect

Reproduce it, record impact, the exact conditions (data, environment, user path, timing), and when it was introduced (which change).

### Step 2: Ask "why didn't our tests catch it?" systematically

| Possible gap | Question |
|---|---|
| **Requirements** | Was the behaviour specified? Was the acceptance criterion ambiguous or missing? |
| **Test design** | Was there a test case for this scenario/boundary/combination at all? |
| **Test level** | Was it tested at a level that could catch it (unit vs API vs UI vs integration with the real third party)? |
| **Test data** | Did tests use data that triggers it (e.g. accounts with special characters, large histories, other currencies, leap-day dates)? |
| **Environment** | Did the test environment differ (config, versions, mocked third party, data volume, time zone)? |
| **Assertions** | Did a test exercise the path but not verify the outcome? |
| **Automation health** | Was the relevant test disabled, quarantined, skipped, or retried until it passed? |
| **Process** | Was the change reviewed? Did the regression selection exclude affected areas? Was there time pressure that cut testing? |

Use **5 Whys** or a fishbone diagram for bigger escapes; involve developers, QA and product (blameless).

### Step 3: Improve

- **Add the missing test** at the cheapest effective level (often unit or API), reproducing the defect first (it must fail before the fix).
- **Fix test data**: add representative or production-like data sets, edge-case generators.
- **Fix assertions** that were too weak.
- **Improve environments**: config parity, contract tests with third parties, service virtualisation with realistic responses.
- **Process changes**: clarify acceptance criteria with examples, risk-based regression selection, review checklist items, quarantine policy.
- **Monitoring**: production alerts or synthetic checks that would have detected it earlier.

### Step 4: Follow up

Track action items to completion; review escaped-defect trends per release to see whether improvements work.

### Example

A transfer to an IBAN with lowercase letters failed in production. All tests used uppercase IBANs from a fixed data file; the UI test passed and the API test data never included lowercase. Root causes: test data lacked variation; the acceptance criteria didn't mention normalisation. Actions: backend normalisation fix with unit tests, data-driven API tests with IBAN variations (spaces, lowercase, different countries), and a test-data guideline including formatting variations for identifiers.
