# Java Interview Answers

**Category 11: HTTP, REST APIs & Spring MVC (55 Questions)**

# Questions

This set has **55 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic — HTTP and REST fundamentals

**Q1.** What makes an API RESTful? Explain the main REST architectural constraints.

**Q2.** How does REST differ from SOAP?

**Q3.** What is the difference between HTTP and HTTPS?

**Q4.** When would you use `GET`, `POST`, `PUT`, `PATCH`, and `DELETE`?

**Q5.** What does idempotency mean for an HTTP operation? Which methods are defined as idempotent?

**Q6.** How do `HEAD` and `OPTIONS` differ?

**Q7.** What do HTTP status codes `200`, `400`, `403`, `405`, and `410` mean?

**Q8.** What does `204 No Content` mean, and when would you return it?

**Q9.** How does `@RestController` differ from `@Controller`?

**Q10.** How do class-level and method-level request mappings combine?

**Q11.** How do `@PathVariable`, `@RequestParam`, and `@RequestBody` differ?

**Q12.** What is the difference between the `Content-Type` and `Accept` headers?

**Q13.** What do `consumes` and `produces` specify in a Spring MVC mapping?

**Q14.** What is a webhook, and how does it differ from polling an API?

**Q15.** How does REST differ from gRPC? What factors would influence your choice?

## Intermediate — request handling and API implementation

**Q16.** Explain the complete Spring MVC request lifecycle, including `DispatcherServlet`, `HandlerMapping`, and `HandlerAdapter`.

**Q17.** What is a `ViewResolver`, and when does it participate in request handling?

**Q18.** How does `@RequestBody` convert incoming JSON into a Java object? Explain the role of message converters and Jackson.

**Q19.** How does Spring MVC convert a controller’s return value into a JSON response?

**Q20.** Why would you use request and response DTOs instead of exposing JPA entities directly?

**Q21.** How would you validate an incoming request body and return useful validation errors?

**Q22.** How do `@ExceptionHandler`, `@ControllerAdvice`, and `@RestControllerAdvice` differ?

**Q23.** How would you design a consistent error-response format across multiple controllers?

**Q24.** How do servlet filters and Spring MVC interceptors differ in scope and execution?

**Q25.** How would you choose between `RestTemplate`, `WebClient`, Feign, and Java’s HTTP client for an integration?

**Q26.** How do `RestTemplate.exchange()` and `execute()` differ?

**Q27.** Implement a controller for `/employee/details/123?city=kolkata`, binding the employee ID and city appropriately.

**Q28.** Design an order-creation endpoint. Specify its HTTP method, URL, request body, response body, and status codes.

**Q29.** Implement partial updates with `@PatchMapping`. How would you distinguish an omitted field from an explicitly supplied null value?

**Q30.** Explain how pagination flows from controller parameters through the service and repository to the database.

**Q31.** How would you combine pagination, sorting, and filtering in an API contract?

**Q32.** What API-versioning approaches would you consider, and what trade-offs does each introduce?

**Q33.** How would you add a response field without breaking existing clients?

**Q34.** How would you log requests and responses while controlling payload size and protecting sensitive data?

**Q35.** How do HTTP/2 and HTTP/3 differ from earlier HTTP versions, and what implications can this have for API communication?

## Advanced — correctness, compatibility, and production scenarios

**Q36.** Request-body validation works on one endpoint but not another. How would you investigate?

**Q37.** An endpoint returns `405 Method Not Allowed`. How would you diagnose its mappings and the incoming request?

**Q38.** A client sends valid JSON but receives an unsupported-media-type or unacceptable-response error. How would you investigate content negotiation?

**Q39.** An API works from Postman but fails from a browser because of CORS. How would you investigate the request and preflight behavior?

**Q40.** An API works locally but fails behind a production gateway. How would you investigate paths, forwarded headers, routing, and timeouts?

**Q41.** A `OncePerRequestFilter` appears to execute multiple times for one logical request. What dispatch paths and registrations would you inspect?

**Q42.** An application has many filters and interceptors. How would you assess their ordering, overlapping responsibilities, and performance impact?

**Q43.** What is an idempotency key? How would you define its scope and retention period?

**Q44.** Where would you store idempotency records, and how would you coordinate concurrent requests arriving at different server instances?

**Q45.** A request completes successfully, but the client times out and retries. How would you prevent duplicate processing and return an appropriate result?

**Q46.** What parts of idempotency handling belong in a filter or interceptor, and what parts require coordination with business logic and persistence?

**Q47.** Design an idempotent money-transfer endpoint. Explain how you would handle concurrent duplicate requests and partial failures.

**Q48.** How would you design pagination for a dataset containing billions of records?

**Q49.** How would you serve old and new API versions simultaneously and safely retire the older version?

**Q50.** Design a webhook receiver that verifies the sender, handles duplicate deliveries, and supports safe retries.

**Q51.** How would you support large file uploads without buffering the entire file in application memory?

**Q52.** A large upload requires lengthy processing. How would you acknowledge acceptance and let the client track processing status?

**Q53.** How could presigned object-storage URLs change the design of a file-upload API?

**Q54.** JSON serialization becomes a significant part of endpoint latency. How would you investigate payload structure, object mapping, and serialization costs?

**Q55.** An API returns correct data but has inconsistent response times. How would you separate request processing, downstream calls, serialization, and network time when investigating?

---

# Part 1: Basic — HTTP and REST Fundamentals

Versions used in this file: **Spring Boot 3.x / 4.x** with **Spring Framework 6.x / 7.x** (Java 17+, `jakarta.*`). Version-specific behaviour is called out where it matters, for example Spring Framework 7's built-in API versioning and the deprecation of `RestTemplate` in Spring Framework 7.1.

## Q1. What makes an API RESTful? Explain the main REST architectural constraints.

### The idea in one line

REST (Representational State Transfer) is an **architectural style**: you model your system as **resources** identified by URLs, and clients work with **representations** of those resources (usually JSON) through the **standard HTTP methods**.

### The six constraints (from Roy Fielding's dissertation)

| Constraint | Meaning | Example |
|---|---|---|
| **Client–server** | UI and data storage are separated and evolve independently | A mobile app and a web app use the same order API |
| **Stateless** | Each request carries everything needed to process it; the server keeps no client session between requests | The JWT or API key is sent on every call |
| **Cacheable** | Responses say whether they can be cached | `Cache-Control: max-age=60`, `ETag` on product details |
| **Uniform interface** | Same rules for every resource (see below) | `GET /orders/42`, `DELETE /orders/42` |
| **Layered system** | The client cannot tell if it talks to the server or a proxy, gateway, CDN | API gateway + load balancer in front of services |
| **Code on demand** (optional) | Server can send executable code | JavaScript to a browser; rarely used in APIs |

### The uniform interface in practice

1. **Resources are identified by URIs**: `/customers/7/orders`, nouns not verbs (`/createOrder` is not RESTful).
2. **Manipulation through representations**: the client sends a JSON representation to create or change a resource.
3. **Self-descriptive messages**: method, status code, and headers (`Content-Type`, `Cache-Control`) explain how to handle the message.
4. **Hypermedia (HATEOAS)**: responses contain links to related actions.

```json
{
  "id": 42,
  "status": "PLACED",
  "total": 120.50,
  "_links": {
    "self":   { "href": "/orders/42" },
    "cancel": { "href": "/orders/42/cancellation" }
  }
}
```

### Practical view for interviews

Most "REST APIs" in industry are **resource-oriented HTTP APIs**: they follow resources, methods, status codes and statelessness, but skip full hypermedia. That is fine; be honest about it. The **Richardson Maturity Model** describes the levels:

| Level | Description |
|---|---|
| 0 | One URL, one method (RPC over HTTP, `POST /api`) |
| 1 | Resources (`/orders/42`) |
| 2 | Resources + correct HTTP methods and status codes (most good APIs) |
| 3 | Level 2 + hypermedia links (HATEOAS) |

## Q2. How does REST differ from SOAP?

| Point | REST | SOAP |
|---|---|---|
| Type | Architectural **style** | **Protocol** with a strict specification |
| Message format | Any (usually JSON) | **XML only** (SOAP envelope) |
| Transport | HTTP | Usually HTTP, can be JMS, SMTP |
| Contract | Optional: OpenAPI | **Required**: WSDL |
| Operations | HTTP methods on resources | Named operations (`getOrderDetails`) via `POST` |
| Caching | Uses HTTP caching (`GET`, `ETag`) | Not cacheable at HTTP level |
| Error handling | HTTP status codes + error body | SOAP Fault in a `200`/`500` response |
| Standards for security / transactions | TLS, OAuth 2.0, JWT | **WS-Security**, WS-ReliableMessaging, WS-AtomicTransaction |
| Payload size and speed | Smaller, faster | Larger XML, more parsing |
| Typical use | Public APIs, mobile, microservices | Banking, telecom, government integrations, legacy enterprise systems |

### Same call in both styles

```http
GET /accounts/1001/balance HTTP/1.1
Accept: application/json
```

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Header> <!-- WS-Security token --> </soap:Header>
  <soap:Body>
    <acc:GetBalance xmlns:acc="http://bank.com/accounts">
      <acc:AccountId>1001</acc:AccountId>
    </acc:GetBalance>
  </soap:Body>
</soap:Envelope>
```

### When SOAP still makes sense

When a partner **requires** it, when you need message-level security (signed and encrypted parts of the message passing through intermediaries), or when strict WSDL-generated contracts are mandated. In Spring, use **Spring Web Services** for SOAP endpoints and clients.

## Q3. What is the difference between HTTP and HTTPS?

**HTTPS = HTTP over TLS.** The HTTP messages are the same; TLS adds a secure channel underneath.

| Point | HTTP | HTTPS |
|---|---|---|
| Port | 80 | 443 |
| Confidentiality | Anyone on the network can read the data | **Encrypted** |
| Integrity | Data can be changed in transit | Tampering is detected |
| Server identity | Not verified | **Certificate** proves the server's identity |
| Client identity | No | Optional with **mutual TLS (mTLS)** |

### What happens in a TLS 1.3 handshake (simplified)

```text
Client                                         Server
  | ClientHello (TLS versions, ciphers, key share) -->|
  |<-- ServerHello (key share) + Certificate        |
  |    + signature proving it owns the private key   |
  |    + Finished                                    |
  | verify certificate chain to a trusted CA         |
  | both sides derive the same session keys          |
  | Finished -->                                     |
  |==== encrypted HTTP requests and responses =======|
```

- **Asymmetric cryptography** (ECDHE key exchange, certificate signatures) is used to agree on keys and prove identity.
- **Symmetric encryption** (AES-GCM, ChaCha20) protects the actual data, because it is fast.

### Practical points

- **Always HTTPS** for APIs, also internally (zero trust; see Category 12).
- TLS often **terminates at the load balancer or gateway**; the app then sees `X-Forwarded-Proto: https` (Q40).
- Add **HSTS** (`Strict-Transport-Security`) so browsers never fall back to HTTP.
- In Spring Boot: `server.ssl.*` or, since Boot 3.1, **SSL bundles** (`spring.ssl.bundle.*`) shared by the server and clients.

## Q4. When would you use `GET`, `POST`, `PUT`, `PATCH`, and `DELETE`?

| Method | Purpose | Safe? | Idempotent? | Example | Typical success |
|---|---|---|---|---|---|
| `GET` | Read a resource or collection | Yes | Yes | `GET /orders/42` | `200 OK` |
| `POST` | Create a resource in a collection, or run a non-idempotent action | No | **No** | `POST /orders` | `201 Created` + `Location` |
| `PUT` | **Replace** the whole resource (or create at a known URI) | No | Yes | `PUT /users/7/address` with the full address | `200` or `204` |
| `PATCH` | **Partially** update | No | Not guaranteed | `PATCH /orders/42` `{"note":"leave at door"}` | `200` or `204` |
| `DELETE` | Remove | No | Yes | `DELETE /orders/42` | `204 No Content` |

"**Safe**" means the method does not change server state (read-only from the client's point of view).

### Example in Spring MVC

```java
@RestController
@RequestMapping("/orders")
class OrderController {

    @GetMapping("/{id}")
    OrderResponse get(@PathVariable long id) { return service.get(id); }

    @PostMapping
    ResponseEntity<OrderResponse> create(@Valid @RequestBody CreateOrderRequest req) {
        OrderResponse created = service.create(req);
        URI location = URI.create("/orders/" + created.id());
        return ResponseEntity.created(location).body(created);
    }

    @PutMapping("/{id}/shipping-address")
    OrderResponse replaceAddress(@PathVariable long id, @Valid @RequestBody Address a) {
        return service.replaceAddress(id, a);
    }

    @PatchMapping("/{id}")
    OrderResponse patch(@PathVariable long id, @RequestBody OrderPatch patch) {
        return service.patch(id, patch);
    }

    @DeleteMapping("/{id}")
    ResponseEntity<Void> cancel(@PathVariable long id) {
        service.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

### Common mistakes

- Using `GET` for actions with side effects (`GET /orders/42/cancel`): crawlers, prefetching and retries can trigger it.
- Using `POST` for everything.
- Using `PUT` with a partial body: fields not sent would be wiped by a true replace.
- Actions that don't fit CRUD: model them as **sub-resources** (`POST /orders/42/cancellation`, `POST /payments/9/refunds`).

## Q5. What does idempotency mean for an HTTP operation? Which methods are defined as idempotent?

### Meaning

An operation is **idempotent** if doing it **once or many times** leaves the server in the **same state**. The response may differ (first `DELETE` returns `204`, the second may return `404`), but the **effect** is the same.

### Defined by the HTTP specification (RFC 9110)

| Idempotent | Not idempotent |
|---|---|
| `GET`, `HEAD`, `OPTIONS`, `TRACE` (also safe) | `POST` |
| `PUT`, `DELETE` | `PATCH` (unless designed to be) |

### Examples

```text
PUT /users/7/email  {"email":"a@x.com"}   x3  -> email is a@x.com          (idempotent)
DELETE /orders/42                          x3  -> order 42 is gone          (idempotent)
POST /payments {"amount":100}              x3  -> THREE payments of 100     (not idempotent)
PATCH /accounts/1 {"op":"increment","by":10} x3 -> +30                      (not idempotent)
PATCH /accounts/1 {"nickname":"Main"}       x3 -> nickname Main  (idempotent by design)
```

### Why it matters

Networks fail. A client that times out does not know whether the server processed the request. For idempotent methods, **retrying is safe**: gateways, HTTP clients and service meshes retry them automatically. For `POST`, retrying can create **duplicates** (double payments).

### Making `POST` safe to retry

Use an **idempotency key** (Q43–Q47):

```http
POST /payments
Idempotency-Key: 6f1c2a7e-0b9d-4a8e-9c55-2d1f0f9b3e11
```

The server stores the key with the result and returns the **same result** for a repeated key instead of charging again.

## Q6. How do `HEAD` and `OPTIONS` differ?

| | `HEAD` | `OPTIONS` |
|---|---|---|
| Question it asks | "What would `GET` return, **without the body**?" | "What can I do with this resource / server?" |
| Response | Same status and headers as `GET` (`Content-Length`, `ETag`, `Last-Modified`), no body | `Allow: GET, POST, OPTIONS`, and CORS headers |
| Typical use | Check existence, size or freshness of a file before downloading; cache validation; link checking | **CORS preflight** from browsers; discovering allowed methods |
| Spring MVC | Supported automatically for every `@GetMapping` | Handled automatically; returns `Allow` header; CORS preflight processed by CORS configuration |

### Examples

```http
HEAD /files/report.pdf HTTP/1.1

HTTP/1.1 200 OK
Content-Type: application/pdf
Content-Length: 52428800
ETag: "a1b2c3"
```

```http
OPTIONS /orders HTTP/1.1
Origin: https://shop.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: content-type, authorization

HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://shop.com
Access-Control-Allow-Methods: GET, POST
Access-Control-Allow-Headers: content-type, authorization
Access-Control-Max-Age: 3600
```

The second example is a **CORS preflight** (Q39). If security rules block `OPTIONS` requests, browsers fail even though Postman works.

## Q7. What do HTTP status codes `200`, `400`, `403`, `405`, and `410` mean?

| Code | Name | Meaning | Example |
|---|---|---|---|
| `200` | OK | Request succeeded; the body has the result | `GET /orders/42` returns the order |
| `400` | Bad Request | The request itself is invalid: malformed JSON, failed validation, wrong parameter type | `quantity: -3` |
| `403` | Forbidden | Client **is authenticated** (or identity doesn't matter) but **not allowed** | A customer calls an admin endpoint |
| `405` | Method Not Allowed | The URL exists but not with this method; response must include `Allow` | `DELETE /products` when only `GET` is supported |
| `410` | Gone | The resource **existed** and is **permanently removed**, deliberately | Retired API version, deleted promo page |

### Related codes worth knowing

| Code | Use |
|---|---|
| `201 Created` | New resource; include `Location` |
| `202 Accepted` | Accepted for async processing (Q52) |
| `204 No Content` | Success, no body (Q8) |
| `401 Unauthorized` | **Not authenticated** (missing or invalid credentials). Despite the name, it means "unauthenticated" |
| `404 Not Found` | Resource doesn't exist (also used to **hide** existence from unauthorised users) |
| `409 Conflict` | State conflict: version mismatch, duplicate, idempotency key in progress |
| `412 Precondition Failed` | `If-Match` ETag did not match |
| `415 Unsupported Media Type` | Request `Content-Type` not supported (Q38) |
| `422 Unprocessable Content` | Syntax fine but business validation failed (some APIs use it instead of 400) |
| `429 Too Many Requests` | Rate limited; add `Retry-After` |
| `500`, `502`, `503`, `504` | Server error, bad gateway, unavailable, gateway timeout |

### 401 vs 403 (frequently asked)

- `401`: "I don't know who you are." Send credentials (response includes `WWW-Authenticate`).
- `403`: "I know who you are, and you can't do this."

## Q8. What does `204 No Content` mean, and when would you return it?

### Meaning

The request **succeeded**, and there is **intentionally no response body**. The client should not expect content (and must not parse a body).

### When to return it

| Situation | Example |
|---|---|
| Successful `DELETE` | `DELETE /orders/42` |
| `PUT` / `PATCH` where the client already has the new state | `PUT /users/7/preferences` |
| Actions that produce no data | `POST /sessions/current/logout` |
| Webhook receivers acknowledging | Provider only needs a 2xx |

```java
@DeleteMapping("/{id}")
@ResponseStatus(HttpStatus.NO_CONTENT)
void delete(@PathVariable long id) {
    service.delete(id);
}
```

### Things to keep in mind

- Do **not** use `204` for "search found nothing". An empty collection is still content: return `200` with `[]` (or an empty page), so clients don't need a special case.
- Do not use `204` for "not found": that is `404`.
- If clients need the updated resource (computed fields, new version/ETag), return `200` with the body instead; or include an `ETag` header with the `204`.

## Q9. How does `@RestController` differ from `@Controller`?

```java
@Controller
@ResponseBody
public @interface RestController { }       // simplified: it is @Controller + @ResponseBody
```

| | `@Controller` | `@RestController` |
|---|---|---|
| Return value means | A **view name** (`"orders/list"`) resolved by a `ViewResolver` into HTML | The **response body**, written by an `HttpMessageConverter` (JSON) |
| Typical use | Server-side pages (Thymeleaf, JSP) | REST / JSON APIs |
| To return data | Add `@ResponseBody` on the method | Default for every method |

### Example

```java
@Controller
class OrderPageController {
    @GetMapping("/orders")
    String list(Model model) {
        model.addAttribute("orders", service.findAll());
        return "orders/list";                      // templates/orders/list.html
    }
}

@RestController
class OrderApiController {
    @GetMapping("/api/orders")
    List<OrderResponse> list() {
        return service.findAll();                   // written as JSON
    }
}
```

### Common mistake

Using `@Controller` for an API and returning an object without `@ResponseBody`: Spring tries to find a **view** with that name and fails (often a confusing 404 or "Circular view path" error).

## Q10. How do class-level and method-level request mappings combine?

The class-level `@RequestMapping` sets **shared** conditions; method-level mappings **add** to them.

```java
@RestController
@RequestMapping(path = "/api/v1/customers", produces = "application/json")
class CustomerController {

    @GetMapping                                  // GET  /api/v1/customers
    List<CustomerDto> list() { ... }

    @GetMapping("/{id}")                         // GET  /api/v1/customers/{id}
    CustomerDto get(@PathVariable long id) { ... }

    @PostMapping(consumes = "application/json")  // POST /api/v1/customers
    ResponseEntity<CustomerDto> create(@RequestBody NewCustomer c) { ... }

    // only when ?status=... is present
    @GetMapping(path = "/{id}/orders", params = "status")
    List<OrderDto> ordersByStatus(@PathVariable long id,
                                  @RequestParam String status) { ... }
}
```

### Combination rules

| Attribute | How class and method combine |
|---|---|
| `path` | **Concatenated**: `/api/v1/customers` + `/{id}` |
| `method` | Method-level narrows it (`@GetMapping` = `GET`) |
| `params`, `headers` | **Both** must match (AND) |
| `consumes`, `produces` | Method-level **overrides** the class-level value |

### When two mappings could match

Spring picks the **most specific** one: a literal path beats a pattern (`/customers/me` beats `/customers/{id}`), fewer wildcards beat more, and more conditions (params, headers) beat fewer. If two are equally specific, startup fails with "Ambiguous mapping".

### Path matching notes (Spring 6+)

- **`PathPatternParser`** is the default matcher (faster than the old `AntPathMatcher`).
- **Trailing slash** matching is **off** since Spring Framework 6: `/customers/` does **not** match `/customers`.

## Q11. How do `@PathVariable`, `@RequestParam`, and `@RequestBody` differ?

| Annotation | Reads from | Typical use | Example |
|---|---|---|---|
| `@PathVariable` | The **URL path** | **Identity** of a resource | `/orders/{id}` |
| `@RequestParam` | The **query string** (or form fields) | **Filtering, sorting, paging, options** | `/orders?status=PAID&page=2` |
| `@RequestBody` | The **request body**, converted by a message converter | **Data** to create or update | JSON in `POST`/`PUT`/`PATCH` |

```java
@GetMapping("/customers/{customerId}/orders")
Page<OrderDto> orders(
        @PathVariable long customerId,
        @RequestParam(defaultValue = "ALL") OrderStatus status,
        @RequestParam(required = false) LocalDate from) { ... }

@PostMapping("/customers/{customerId}/orders")
OrderDto create(@PathVariable long customerId,
                @Valid @RequestBody CreateOrderRequest body) { ... }
```

### Details that matter

- **Type conversion**: `"42"` to `long`, `"PAID"` to an enum, `"2026-12-01"` to `LocalDate`. A failure gives `400` (`MethodArgumentTypeMismatchException`).
- **Required by default**: a missing `@RequestParam` gives `400` unless `required = false`, a `defaultValue`, or the type is `Optional<...>`.
- **Names**: compile with `-parameters` (Spring Boot's build plugins do this), or give names explicitly: `@PathVariable("id")`. Spring Framework 6.1 removed the fallback that read names from debug information.
- **Only one `@RequestBody`** per method: the body is a stream and can be read once.
- **Never put secrets or personal data in the URL** (path or query): URLs end up in logs, browser history, proxies.
- Many query parameters? Bind them to an object without an annotation (`OrderFilter filter`): Spring populates fields from request parameters (`@ModelAttribute` semantics).

## Q12. What is the difference between the `Content-Type` and `Accept` headers?

| Header | Who sets it | Describes | Server's reaction if unsupported |
|---|---|---|---|
| `Content-Type` | Whoever **sends a body** (client in a request, server in a response) | The format of **this body** | `415 Unsupported Media Type` |
| `Accept` | The **client** in a request | Formats the client **can receive** in the response | `406 Not Acceptable` |

```http
POST /orders HTTP/1.1
Content-Type: application/json            <- "my body is JSON"
Accept: application/json                  <- "please answer in JSON"

{"productId": 7, "quantity": 2}
```

```http
HTTP/1.1 201 Created
Content-Type: application/json            <- "my body is JSON"
Location: /orders/42
```

### Extras

- `Accept` can list several types with preferences: `Accept: application/json, application/xml;q=0.8`.
- `Content-Type` can include charset or boundary: `text/plain; charset=UTF-8`, `multipart/form-data; boundary=...`.
- Problem responses use `application/problem+json` (RFC 9457, Q23).
- Spring uses these headers to choose the **message converter** (Q18, Q19, Q38).

## Q13. What do `consumes` and `produces` specify in a Spring MVC mapping?

| Attribute | Matches against | Meaning |
|---|---|---|
| `consumes` | Request **`Content-Type`** | "This method accepts bodies of these types" |
| `produces` | Request **`Accept`** | "This method can return these types"; also sets the response `Content-Type` |

```java
@PostMapping(path = "/invoices",
             consumes = MediaType.APPLICATION_JSON_VALUE,
             produces = { MediaType.APPLICATION_JSON_VALUE, "application/pdf" })
ResponseEntity<?> createInvoice(@RequestBody InvoiceRequest r,
                                @RequestHeader(HttpHeaders.ACCEPT) String accept) { ... }

@PostMapping(path = "/invoices/import", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
ImportResult importCsv(@RequestPart("file") MultipartFile file) { ... }
```

### Effects

- **Routing**: two methods can share a path and differ only by `consumes` or `produces` (for example JSON vs multipart upload).
- **Errors**: no method matches `consumes` → `415`; no method can produce what `Accept` asks for → `406`.
- Negation is possible: `consumes = "!text/plain"`.
- Without these attributes, the method accepts any type for which a converter exists. Declaring them makes the contract explicit and gives clearer errors.

## Q14. What is a webhook, and how does it differ from polling an API?

### Meaning

A **webhook** is an HTTP callback: when an event happens, the **provider calls your URL** with the event data.

```text
Polling:                                Webhook:
Client --GET /payments/9/status--> P    Provider --POST /webhooks/payments--> Your app
Client <-- "PENDING" ---------------    (only when something happens)
Client --GET ... (every 10 s) ----> P
Client <-- "PENDING"
Client --GET ... -----------------> P
Client <-- "SUCCEEDED"
```

### Comparison

| Point | Polling | Webhook |
|---|---|---|
| Who starts the call | Consumer | Provider |
| Latency | Up to the polling interval | Near real time |
| Wasted calls | Many ("nothing changed") | None |
| Consumer must expose an endpoint | No | **Yes**, reachable from the provider, secured |
| Reliability | Consumer controls retries | Depends on provider retries; deliveries can be **duplicated, delayed or out of order** |
| Security | Consumer authenticates to provider | Consumer must **verify the sender** (signature, Q50) |
| Works behind strict firewalls | Yes | Needs inbound access |

### Good practice: use both

Webhooks for speed, plus a **periodic reconciliation poll** to catch any missed events (for example, check all payments still `PENDING` after 15 minutes).

## Q15. How does REST differ from gRPC? What factors would influence your choice?

| Point | REST (JSON over HTTP) | gRPC |
|---|---|---|
| Contract | Optional (OpenAPI) | **Required** `.proto` file; code generated for client and server |
| Payload | JSON text: readable, larger | **Protocol Buffers**: binary, compact, fast to parse |
| Transport | HTTP/1.1 or HTTP/2 | **HTTP/2** (multiplexed streams) |
| Style | Resources + HTTP methods | **Remote procedure calls** (`GetOrder`, `PlaceOrder`) |
| Streaming | Limited (SSE, chunked) | **Client, server and bidirectional streaming** built in |
| Browser support | Native | Needs gRPC-Web + proxy |
| Tooling / debugging | `curl`, Postman, browser | `grpcurl`, special tools; binary on the wire |
| Caching | HTTP caching works | No HTTP caching |
| Errors | HTTP status codes | gRPC status codes (`NOT_FOUND`, `DEADLINE_EXCEEDED`) |
| Deadlines | Timeouts set per client | **Deadlines propagate** across calls |

### Example `.proto`

```protobuf
syntax = "proto3";
service OrderService {
  rpc GetOrder (GetOrderRequest) returns (Order);
  rpc StreamOrderUpdates (GetOrderRequest) returns (stream OrderUpdate);
}
message GetOrderRequest { int64 id = 1; }
message Order { int64 id = 1; string status = 2; int64 total_cents = 3; }
```

### Choosing

| Choose REST when | Choose gRPC when |
|---|---|
| Public or partner APIs, browsers and mobile clients | **Internal service-to-service** calls with high volume and low latency needs |
| Many different consumers, easy onboarding matters | Strong typed contracts across many languages |
| HTTP caching, simple tooling, readability matter | Streaming (telemetry, live updates) |
| Teams new to the technology | Teams ready for proto management and versioning rules |

A common architecture: **REST at the edge** (gateway, public clients), **gRPC inside** between services. In Spring, the **Spring gRPC** project provides Spring Boot integration for gRPC servers and clients.

# Part 2: Intermediate — Request Handling and API Implementation

## Q16. Explain the complete Spring MVC request lifecycle, including `DispatcherServlet`, `HandlerMapping`, and `HandlerAdapter`.

### The flow

```text
HTTP request
  |
Servlet container (Tomcat): picks a thread, builds HttpServletRequest
  |
Servlet FILTERS (in order): security, CORS, logging, tracing, encoding ...
  |
DispatcherServlet.doDispatch()
  1. HandlerMapping      -> which handler? (RequestMappingHandlerMapping finds the
                            @GetMapping method) + the interceptor chain
  2. HandlerAdapter      -> how to call it? (RequestMappingHandlerAdapter)
  3. Interceptors preHandle()          (return false = stop here)
  4. Adapter invokes the controller method:
       - HandlerMethodArgumentResolvers build the arguments
         (@PathVariable, @RequestParam, @RequestBody via HttpMessageConverter,
          validation with @Valid)
       - your controller method runs
       - HandlerMethodReturnValueHandlers handle the result
         (@ResponseBody -> HttpMessageConverter writes JSON;
          String view name -> ModelAndView)
  5. Interceptors postHandle()          (only if no exception; before view render)
  6. Exception? -> HandlerExceptionResolvers (@ExceptionHandler / @ControllerAdvice,
                   ResponseStatusExceptionResolver, DefaultHandlerExceptionResolver)
  7. View rendering if there is a ModelAndView (ViewResolver -> View.render)
  8. Interceptors afterCompletion()     (always, even after exceptions)
  |
Filters (on the way out)
  |
HTTP response
```

### The main components

| Component | Responsibility | Default implementation |
|---|---|---|
| `DispatcherServlet` | **Front controller**: one servlet receives all requests and coordinates the rest | Auto-configured by Boot at `/` |
| `HandlerMapping` | Maps the request (path, method, headers, params, media types) to a handler | `RequestMappingHandlerMapping` (annotations), `RouterFunctionMapping` (functional), `SimpleUrlHandlerMapping` (static resources) |
| `HandlerAdapter` | Knows **how to invoke** a type of handler | `RequestMappingHandlerAdapter`, `HandlerFunctionAdapter` |
| `HandlerInterceptor` | Cross-cutting logic around handlers (Q24) | Your beans via `WebMvcConfigurer` |
| `HttpMessageConverter` | Converts bodies to/from Java (Q18, Q19) | Jackson, String, byte array, resources |
| `HandlerExceptionResolver` | Turns exceptions into responses (Q22) | `ExceptionHandlerExceptionResolver` first |
| `ViewResolver` | View name → `View` (Q17) | Thymeleaf, etc. |

### Why adapter and mapping are separate

The `DispatcherServlet` does not care **what kind** of handler it gets: annotated methods, functional routes, or an old `Controller` interface. Mapping finds it; an adapter that supports that type calls it. This is the **Strategy/Adapter** pattern, and it is why new handler styles can be added without changing the dispatcher.

### Debugging tips

- `logging.level.org.springframework.web=DEBUG` logs the chosen handler, converters and resolved exceptions.
- `/actuator/mappings` lists all mappings with their conditions.

## Q17. What is a `ViewResolver`, and when does it participate in request handling?

### Meaning

A `ViewResolver` turns a **logical view name** returned by a controller (`"orders/list"`) into a **`View`** object that renders the response (HTML from a Thymeleaf template, a PDF, a redirect).

```java
@Controller
class OrderPageController {
    @GetMapping("/orders")
    String list(Model model) {
        model.addAttribute("orders", service.findAll());
        return "orders/list";  // -> ThymeleafViewResolver -> templates/orders/list.html
    }

    @PostMapping("/orders")
    String create(OrderForm form) {
        service.create(form);
        return "redirect:/orders";  // special prefix -> RedirectView
    }
}
```

### When it participates

| Situation | ViewResolver used? |
|---|---|
| `@Controller` method returns a `String` view name or `ModelAndView` | **Yes** |
| `@RestController` / `@ResponseBody` / `ResponseEntity` | **No**: the message converter writes the body directly |
| An exception handled by `@ExceptionHandler` that returns a view name | Yes |
| Boot's default `/error` page for browsers (Whitelabel) | Yes (an error view) |

### Common resolvers

- `ThymeleafViewResolver` (auto-configured with `spring-boot-starter-thymeleaf`).
- `ContentNegotiatingViewResolver`: chooses a view by requested media type.
- `BeanNameViewResolver`: a bean named like the view.
- `InternalResourceViewResolver`: JSP (rare in Boot apps).

For REST APIs, view resolution is effectively unused.

## Q18. How does `@RequestBody` convert incoming JSON into a Java object? Explain the role of message converters and Jackson.

### Steps

```text
POST /orders   Content-Type: application/json   {"productId":7,"quantity":2}
  |
RequestResponseBodyMethodProcessor (argument resolver for @RequestBody)
  |
Loop over HttpMessageConverters: canRead(CreateOrderRequest.class, application/json)?
  ByteArray...  no
  String...     no (target type is not String)
  Jackson converter -> YES
    (Boot 3: MappingJackson2HttpMessageConverter; Boot 4: JacksonJsonHttpMessageConverter)
  |
Jackson ObjectMapper/JsonMapper reads the stream -> new CreateOrderRequest(7, 2)
  |
RequestBodyAdvice (optional hooks) -> @Valid validation -> controller method
```

### Jackson's role

- Creates the object: through a **constructor** (records, `@JsonCreator`) or a no-arg constructor + setters / fields.
- Matches JSON property names to Java properties (configurable naming strategy).
- Converts types: numbers, strings to enums, ISO strings to `LocalDate`/`Instant` (Java time module is registered by Boot).
- Applies annotations: `@JsonProperty`, `@JsonIgnore`, `@JsonFormat`, `@JsonAlias`.

```java
public record CreateOrderRequest(
        @NotNull Long productId,
        @Min(1) int quantity,
        @JsonProperty("delivery_note") String note) { }
```

### Configuration (Boot)

```yaml
spring:
  jackson:
    deserialization:
      fail-on-unknown-properties: false   # Boot's default: unknown fields are ignored
    default-property-inclusion: non_null
```

### Errors

| Problem | Result |
|---|---|
| Malformed JSON | `HttpMessageNotReadableException` → `400` |
| Wrong type (`"quantity":"two"`) | `400` (also `HttpMessageNotReadableException`) |
| `Content-Type` not JSON, no converter | `HttpMediaTypeNotSupportedException` → `415` |
| Missing body when required | `400` |

### Version note

Spring Boot 4 uses **Jackson 3** by default (`tools.jackson` packages, `JsonMapper`, new converter class names), while annotations like `@JsonProperty` keep their package. Spring Boot 3.x uses Jackson 2.

## Q19. How does Spring MVC convert a controller's return value into a JSON response?

### Steps

```text
Controller returns OrderResponse (or ResponseEntity<OrderResponse>)
  |
RequestResponseBodyMethodProcessor / HttpEntityMethodProcessor (return value handlers)
  |
Content negotiation:
   acceptable types   = from the Accept header (e.g. application/json)
   producible types   = from produces= or from converters able to write the class
   pick the best match -> application/json      (none -> 406 Not Acceptable)
  |
ResponseBodyAdvice hooks (optional: wrap, sign, filter)
  |
Jackson converter: write object -> JSON bytes into the response stream
  |
Headers: Content-Type: application/json, status (200 or from ResponseEntity/@ResponseStatus)
```

### Controlling the response

```java
@GetMapping("/{id}")
ResponseEntity<OrderResponse> get(@PathVariable long id) {
    OrderResponse body = service.get(id);
    return ResponseEntity.ok()
            .eTag("\"" + body.version() + "\"")
            .cacheControl(CacheControl.maxAge(Duration.ofSeconds(30)))
            .body(body);
}
```

### Details

- `String` return values in a `@RestController` are written by the **String converter** as `text/plain`, not as JSON strings (a common surprise).
- `void` with `@ResponseStatus(NO_CONTENT)` gives an empty body.
- Large results: stream with `StreamingResponseBody` or `ResponseBodyEmitter`/SSE instead of building a huge list in memory.
- Jackson **views** (`@JsonView`) or separate DTOs control which fields are written.
- **Serialization errors happen after the controller returned** (for example lazy-loading exceptions from entities, Q20). If the response is already partly written, the client receives a broken body.

## Q20. Why would you use request and response DTOs instead of exposing JPA entities directly?

### Problems with returning entities

| Problem | Example |
|---|---|
| **Leaking data** | `User` entity has `passwordHash`, `internalRiskScore`, `deletedAt` |
| **Mass assignment** | Client sends `"role":"ADMIN"` or `"balance":1000000` and it is bound into the entity |
| **Lazy-loading surprises** | Serialising `order.customer.addresses` triggers extra queries or `LazyInitializationException` |
| **Infinite recursion** | `Order → Customer → orders → Order ...` |
| **API tied to the schema** | Renaming a column breaks clients; you cannot change the database freely |
| **Different shapes per use case** | Create request needs 5 fields, list view needs 3, detail view needs 15 |
| **Validation rules differ** | "required on create, optional on update" is awkward on one class |

### With DTOs

```java
public record CreateCustomerRequest(@NotBlank String name, @Email String email) { }

public record CustomerResponse(long id, String name, String email, Instant createdAt) {
    static CustomerResponse from(Customer c) {
        return new CustomerResponse(c.getId(), c.getName(), c.getEmail(), c.getCreatedAt());
    }
}

@PostMapping
ResponseEntity<CustomerResponse> create(@Valid @RequestBody CreateCustomerRequest req) {
    Customer saved = service.create(req.name(), req.email());   // service decides the rest
    return ResponseEntity.created(URI.create("/customers/" + saved.getId()))
                         .body(CustomerResponse.from(saved));
}
```

### Benefits

- The API is a **stable contract**, independent of the persistence model.
- Only **intended fields** come in and go out.
- Mapping happens **inside the transaction** (in the service), so lazy fields are loaded deliberately, or you query DTOs directly with JPQL constructor expressions / projections.

### Costs and how to manage them

- More classes and mapping code. Use records and simple static factory methods, or **MapStruct** for large models (compile-time generated, fast).
- Keep DTOs in the **web/API layer** package; don't let them spread into the domain.

## Q21. How would you validate an incoming request body and return useful validation errors?

### Step 1: declare constraints on the DTO

```java
public record CreateOrderRequest(
        @NotNull Long customerId,
        @NotEmpty @Size(max = 50) List<@Valid OrderLine> lines,
        @Valid @NotNull Address shippingAddress,
        @Size(max = 200) String note) {

    public record OrderLine(@NotNull Long productId, @Min(1) @Max(100) int quantity) { }
    public record Address(@NotBlank String street,
                          @Pattern(regexp = "\\d{6}") String pin) { }
}
```

Needs `spring-boot-starter-validation` (Hibernate Validator).

### Step 2: trigger validation

```java
@PostMapping("/orders")
ResponseEntity<OrderResponse> create(@Valid @RequestBody CreateOrderRequest req) { ... }
```

`@Valid` (or `@Validated` for groups) on the parameter. Nested objects and list elements need `@Valid` too.

For `@PathVariable` / `@RequestParam` constraints (`@Min(1) long id`), Spring Framework 6.1+ validates them **built-in** when the method has constraint annotations, raising `HandlerMethodValidationException`. Older versions needed `@Validated` on the class.

### Step 3: return a clear error (RFC 9457 Problem Details)

```java
@RestControllerAdvice
class ValidationErrors {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    ProblemDetail onInvalidBody(MethodArgumentNotValidException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(
                HttpStatus.BAD_REQUEST, "Request has invalid fields");
        pd.setTitle("Validation failed");
        pd.setProperty("errors", ex.getBindingResult().getFieldErrors().stream()
                .map(e -> Map.of("field", e.getField(),
                                 "message", String.valueOf(e.getDefaultMessage())))
                .toList());
        return pd;
    }
}
```

Response:

```json
{
  "type": "about:blank",
  "title": "Validation failed",
  "status": 400,
  "detail": "Request has invalid fields",
  "instance": "/orders",
  "errors": [
    { "field": "lines[0].quantity", "message": "must be greater than or equal to 1" },
    { "field": "shippingAddress.pin", "message": "must match \"\\d{6}\"" }
  ]
}
```

### Good practices

- Report **all** field errors at once, with the **path** (`lines[0].quantity`), not just the first.
- Don't echo back **sensitive input values**.
- Keep **syntax/shape validation** in DTOs; **business rules** (stock available, customer active) in the service, returning `409`/`422` with a clear code.
- Use **validation groups** or separate DTOs when create and update rules differ.
- Use error **codes** (`"code": "QUANTITY_TOO_LOW"`) if clients need to translate messages.

## Q22. How do `@ExceptionHandler`, `@ControllerAdvice`, and `@RestControllerAdvice` differ?

| Annotation | Scope | Return value meaning |
|---|---|---|
| `@ExceptionHandler` method **inside a controller** | Only exceptions from **that controller** | Like a handler method: view name or body |
| `@ControllerAdvice` class with `@ExceptionHandler` methods | **All controllers** (or a subset) | View name by default; add `@ResponseBody` for data |
| `@RestControllerAdvice` | All controllers (or a subset) | `@ControllerAdvice` + `@ResponseBody`: returns become the **response body** |

### Example

```java
@RestControllerAdvice(basePackages = "com.shop.api")      // limit to API controllers
class ApiExceptionHandler extends ResponseEntityExceptionHandler {

    @ExceptionHandler(OrderNotFoundException.class)
    ProblemDetail notFound(OrderNotFoundException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    }

    @ExceptionHandler(OptimisticLockingFailureException.class)
    ProblemDetail conflict() {
        return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT,
                "The order was changed by someone else. Reload and try again.");
    }
}
```

Extending **`ResponseEntityExceptionHandler`** gives Problem Details responses for Spring MVC's own exceptions (`405`, `415`, `400` for unreadable bodies, validation). Or enable `spring.mvc.problemdetails.enabled=true` in Boot.

### Resolution order

1. `@ExceptionHandler` in the **same controller**.
2. `@ControllerAdvice` beans, in `@Order` order; within one class, the **closest matching exception type** wins.
3. `ResponseStatusExceptionResolver` (`@ResponseStatus` on the exception, `ResponseStatusException`).
4. `DefaultHandlerExceptionResolver` (standard Spring MVC exceptions).
5. Otherwise the servlet container's error handling → Boot's `/error` endpoint.

### Limits to remember

- Advice handles exceptions **from controllers** (and argument resolution). Exceptions thrown in **servlet filters** (including Spring Security's filter chain) are **not** handled by `@ControllerAdvice`; Security uses its own `AuthenticationEntryPoint` / `AccessDeniedHandler`.
- Use `assignableTypes`, `basePackages` or `annotations` to scope advice when an app has both HTML and API controllers.

## Q23. How would you design a consistent error-response format across multiple controllers?

### Use a standard: RFC 9457 "Problem Details for HTTP APIs"

Spring Framework 6+ supports it natively (`ProblemDetail`, `ErrorResponse`, `application/problem+json`).

```json
{
  "type": "https://api.shop.com/problems/insufficient-stock",
  "title": "Insufficient stock",
  "status": 409,
  "detail": "Only 2 units of product 7 are available.",
  "instance": "/orders",
  "code": "INSUFFICIENT_STOCK",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "errors": []
}
```

| Field | Purpose |
|---|---|
| `type` | Stable URI identifying the problem kind (can link to docs) |
| `title` | Short, human-readable summary of the type |
| `status` | HTTP status, repeated for convenience |
| `detail` | Explanation for **this** occurrence |
| `instance` | The request path (or an ID of this occurrence) |
| Extensions: `code`, `traceId`, `errors` | Machine-readable code, correlation ID, field errors |

### Implementation

**1. Domain exceptions carry the meaning, not HTTP details**

```java
public abstract class BusinessException extends RuntimeException {
    private final String code;
    protected BusinessException(String code, String message) {
        super(message);
        this.code = code;
    }
    public String code() { return code; }
}
public class InsufficientStockException extends BusinessException {
    public InsufficientStockException(long productId, int available) {
        super("INSUFFICIENT_STOCK",
              "Only " + available + " units of product " + productId + " are available.");
    }
}
```

**2. One global handler maps them**

```java
@RestControllerAdvice
class ProblemHandler extends ResponseEntityExceptionHandler {
    private static final Map<Class<?>, HttpStatus> STATUS = Map.of(
            InsufficientStockException.class, HttpStatus.CONFLICT,
            OrderNotFoundException.class, HttpStatus.NOT_FOUND);

    @ExceptionHandler(BusinessException.class)
    ProblemDetail business(BusinessException ex, HttpServletRequest req) {
        HttpStatus status =
                STATUS.getOrDefault(ex.getClass(), HttpStatus.UNPROCESSABLE_ENTITY);
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(status, ex.getMessage());
        pd.setType(URI.create("https://api.shop.com/problems/"
                + ex.code().toLowerCase().replace('_', '-')));
        pd.setProperty("code", ex.code());
        pd.setProperty("traceId", MDC.get("traceId"));
        return pd;
    }

    @ExceptionHandler(Exception.class)
    ProblemDetail unexpected(Exception ex) {
        log.error("Unhandled error", ex);                  // full detail in logs only
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(
                HttpStatus.INTERNAL_SERVER_ERROR, "Unexpected error");
        pd.setProperty("traceId", MDC.get("traceId"));
        return pd;
    }
}
```

**3. Cover the paths that bypass `@ControllerAdvice`**

- **Security errors** (401/403) are produced in filters: configure `AuthenticationEntryPoint` and `AccessDeniedHandler` to write the same format.
- **Errors before or outside MVC** (filters, 404 for unmapped paths, container errors) go to Boot's `/error`: set `spring.mvc.problemdetails.enabled=true` or customise `ErrorAttributes`.
- **Gateway errors** (502, 504) are produced by the gateway: align its error body too.

### Rules of thumb

- **Never** expose stack traces, SQL, class names or internal hostnames (`server.error.include-stacktrace=never`, the default).
- Error **codes are part of the API contract**: document them in OpenAPI, never rename them casually.
- Put this in a **shared library/starter** so every service answers the same way.

## Q24. How do servlet filters and Spring MVC interceptors differ in scope and execution?

```text
Request -> [Filter 1] -> [Filter 2 (Security)] -> DispatcherServlet
                                                  -> HandlerMapping
                                                  -> [Interceptor.preHandle]
                                                  -> Controller
                                                  -> [Interceptor.postHandle]
                                                  -> view / body written
                                                  -> [Interceptor.afterCompletion]
        <- [Filter 2] <- [Filter 1] <- response
```

| Point | Servlet `Filter` | `HandlerInterceptor` |
|---|---|---|
| Defined by | Servlet specification | Spring MVC |
| Runs for | **Every request** reaching the container: static files, `/error`, actuator, non-Spring servlets | Only requests dispatched to a **Spring MVC handler** |
| Knows the handler (controller method) | No | **Yes**: `handler` parameter (`HandlerMethod` with annotations) |
| Can wrap / replace request and response | **Yes** (wrappers for caching bodies, compression) | No |
| Can stop the request | Yes (don't call `chain.doFilter`) | Yes (`preHandle` returns `false`) |
| Sees exceptions | Yes, if it wraps the chain in try/finally | `afterCompletion` receives the exception |
| Registered via | `@Component` (applies to all URLs), `FilterRegistrationBean` (URL patterns, order) | `WebMvcConfigurer.addInterceptors` with path patterns |
| Typical use | Security, CORS, request logging, tracing/MDC, compression, request ID | Per-handler concerns: checking a custom annotation, tenant resolution, timing per endpoint, adding model attributes |

### Example: interceptor using handler metadata

```java
@Component
class RequiresFeatureInterceptor implements HandlerInterceptor {
    private final FeatureFlags flags;

    RequiresFeatureInterceptor(FeatureFlags flags) { this.flags = flags; }

    @Override
    public boolean preHandle(HttpServletRequest req, HttpServletResponse res,
                             Object handler)
            throws IOException {
        if (handler instanceof HandlerMethod hm) {
            RequiresFeature rf = hm.getMethodAnnotation(RequiresFeature.class);
            if (rf != null && !flags.isOn(rf.value())) {
                res.sendError(HttpServletResponse.SC_NOT_FOUND);
                return false;
            }
        }
        return true;
    }
}

@Configuration
class WebConfig implements WebMvcConfigurer {
    private final RequiresFeatureInterceptor interceptor;
    WebConfig(RequiresFeatureInterceptor interceptor) { this.interceptor = interceptor; }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(interceptor).addPathPatterns("/api/**");
    }
}
```

### Notes

- `postHandle` is **not very useful** for `@ResponseBody` methods: the body is already written. Use `ResponseBodyAdvice` to change bodies.
- For **async** requests (`DeferredResult`, `CompletableFuture`), `afterCompletion` runs later on another thread; use `AsyncHandlerInterceptor` if needed.
- Spring Security is a **filter** (`DelegatingFilterProxy` → `FilterChainProxy`), so it runs before any interceptor.

## Q25. How would you choose between `RestTemplate`, `WebClient`, Feign, and Java's HTTP client for an integration?

### The options today

| Client | Style | Status (Spring Framework 6/7) |
|---|---|---|
| `RestTemplate` | Synchronous, template methods | In maintenance mode; **deprecated in Spring Framework 7.1**, removal planned for 8.0 |
| **`RestClient`** (Spring 6.1+) | Synchronous, **fluent** API, same infrastructure as `RestTemplate` | **Recommended** synchronous client |
| `WebClient` | **Reactive**, non-blocking, fluent | Recommended for WebFlux apps, streaming, many concurrent calls |
| **HTTP interface clients** (`@HttpExchange`) | **Declarative** interfaces backed by `RestClient` or `WebClient` | Spring-native alternative to Feign; Spring Framework 7 adds `@ImportHttpServices` for easy registration |
| OpenFeign (Spring Cloud OpenFeign) | Declarative interfaces | Spring Cloud OpenFeign is **feature-complete** (maintenance); Spring recommends HTTP interfaces for new code |
| Java `HttpClient` (Java 11+) | Low-level, sync and async, HTTP/2 | No Spring integration of its own (but can be the **engine** under `RestClient`) |

### Examples

```java
// RestClient (recommended synchronous)
@Bean
RestClient partnerClient(RestClient.Builder builder) {  // Boot's builder: metrics, tracing
    return builder.baseUrl("https://partner.example.com")
                  .requestFactory(new JdkClientHttpRequestFactory())
                  .build();
}

Quote q = partnerClient.get().uri("/quotes/{id}", id)
        .retrieve()
        .onStatus(HttpStatusCode::is4xxClientError,
                  (req, res) -> { throw new QuoteNotFoundException(id); })
        .body(Quote.class);
```

```java
// Declarative HTTP interface
@HttpExchange("/quotes")
interface QuoteApi {
    @GetExchange("/{id}")
    Quote get(@PathVariable String id);

    @PostExchange
    Quote create(@RequestBody QuoteRequest r);
}

@Bean
QuoteApi quoteApi(RestClient partnerClient) {
    return HttpServiceProxyFactory
            .builderFor(RestClientAdapter.create(partnerClient))
            .build()
            .createClient(QuoteApi.class);
}
```

### Decision guide

| Situation | Choose |
|---|---|
| Spring MVC app (blocking, or virtual threads), one or a few calls per request | **`RestClient`**, optionally behind an **HTTP interface** |
| Many typed partner endpoints, want clean interfaces | **HTTP interface clients** |
| WebFlux / reactive app, streaming, fan-out to many services in parallel | **`WebClient`** |
| Existing Feign code that works | Keep it; migrate gradually to HTTP interfaces |
| Existing `RestTemplate` code | Plan migration to `RestClient` (similar concepts, `RestClient.create(restTemplate)` helps) |
| Library without Spring, or need very low-level control | Java `HttpClient` |

### Whatever you choose, configure

- **Timeouts** (connect, read/response), never infinite.
- **Connection pooling** (Apache HttpClient 5 or Jetty/Reactor Netty pools).
- **Retries** only for idempotent calls, with back-off; **circuit breaker** (Resilience4j).
- **Observability**: build clients from Boot's **auto-configured builders**, so metrics and trace propagation are applied.
- **Error mapping** from HTTP status to domain exceptions.

## Q26. How do `RestTemplate.exchange()` and `execute()` differ?

| | `exchange()` | `execute()` |
|---|---|---|
| Level | **High-level**, general-purpose | **Lowest-level**: all other methods are built on it |
| Input | URL, method, `HttpEntity` (headers + body), response type | URL, method, a **`RequestCallback`** (you write the request) and a **`ResponseExtractor`** (you read the response) |
| Output | `ResponseEntity<T>` with status, headers and converted body | Whatever your extractor returns |
| Conversion | Done by message converters | **You** control reading the stream |
| Typical use | Any method with custom headers; generic types via `ParameterizedTypeReference` | **Streaming** large downloads/uploads without loading them into memory; custom protocols |

### `exchange()` example: headers and generic response

```java
HttpHeaders headers = new HttpHeaders();
headers.setBearerAuth(token);
headers.setAccept(List.of(MediaType.APPLICATION_JSON));

ResponseEntity<List<OrderDto>> resp = restTemplate.exchange(
        "https://api.shop.com/orders?status={s}", HttpMethod.GET,
        new HttpEntity<>(headers),
        new ParameterizedTypeReference<List<OrderDto>>() { },
        "PAID");

List<OrderDto> orders = resp.getBody();
String etag = resp.getHeaders().getETag();
```

### `execute()` example: stream a large file to disk

```java
Path target = Path.of("/data/export.csv");
restTemplate.execute(
        "https://reports.example.com/export", HttpMethod.GET,
        request -> request.getHeaders().setBearerAuth(token),         // RequestCallback
        response -> {                                                 // ResponseExtractor
            Files.copy(response.getBody(), target, StandardCopyOption.REPLACE_EXISTING);
            return target;
        });
```

The body is copied as a **stream**; a 5 GB file never sits in memory.

### Modern equivalent

With `RestClient`: `.retrieve().toEntity(...)` replaces `exchange()`, and `.exchange((req, res) -> ...)` gives low-level access like `execute()`. New code should use `RestClient`, because `RestTemplate` is deprecated in Spring Framework 7.1.

## Q27. Implement a controller for `/employee/details/123?city=kolkata`, binding the employee ID and city appropriately.

### Approach

- `123` identifies **which employee**, so it is a **path variable**.
- `city=kolkata` is an **option/filter**, so it is a **request parameter**.
- Validate both; decide what happens when `city` is missing.

### Implementation

```java
@RestController
@RequestMapping("/employee")
@Validated
class EmployeeController {

    private final EmployeeService service;

    EmployeeController(EmployeeService service) { this.service = service; }

    @GetMapping("/details/{employeeId}")
    EmployeeDetailsResponse details(
            @PathVariable @Positive long employeeId,
            @RequestParam(required = false) @Size(max = 50) String city) {

        return service.findDetails(employeeId, Optional.ofNullable(city))
                .orElseThrow(() -> new EmployeeNotFoundException(employeeId));
    }
}

public record EmployeeDetailsResponse(long id, String name,
                                      String department, String city) { }
```

```java
@Service
class EmployeeService {
    private final EmployeeRepository repo;

    EmployeeService(EmployeeRepository repo) { this.repo = repo; }

    @Transactional(readOnly = true)
    Optional<EmployeeDetailsResponse> findDetails(long id, Optional<String> city) {
        return repo.findById(id)
                .filter(e -> city.map(c -> c.equalsIgnoreCase(e.getCity())).orElse(true))
                .map(e -> new EmployeeDetailsResponse(
                        e.getId(), e.getName(), e.getDepartment(), e.getCity()));
    }
}
```

### Behaviour

| Request | Result |
|---|---|
| `GET /employee/details/123?city=kolkata` | `200` with the employee if they are in Kolkata |
| `GET /employee/details/123` | `200`, city filter not applied |
| `GET /employee/details/abc` | `400` (type mismatch) |
| `GET /employee/details/-5` | `400` (`@Positive` failed, via method validation) |
| Employee not found or not in that city | `404` (via `@ExceptionHandler`) |

### Design comment for the interview

A more RESTful URL would be `GET /employees/123` for one employee, and `GET /employees?city=kolkata` to **search** by city. The given URL mixes both ideas; it is worth mentioning while still implementing what is asked.

## Q28. Design an order-creation endpoint. Specify its HTTP method, URL, request body, response body, and status codes.

### Contract

```http
POST /api/v1/orders HTTP/1.1
Content-Type: application/json
Accept: application/json
Authorization: Bearer eyJ...
Idempotency-Key: 9b2d6f1e-3c0a-4c5e-8f77-1a2b3c4d5e6f
```

```json
{
  "customerId": 501,
  "items": [
    { "productId": 7, "quantity": 2 },
    { "productId": 12, "quantity": 1 }
  ],
  "shippingAddressId": 88,
  "paymentMethodId": "pm_123",
  "couponCode": "WELCOME10"
}
```

Note what the client does **not** send: prices, totals, status. The **server calculates** them, so clients cannot change prices.

### Success response

```http
HTTP/1.1 201 Created
Location: /api/v1/orders/90017
ETag: "1"
```

```json
{
  "id": 90017,
  "status": "PENDING_PAYMENT",
  "items": [
    { "productId": 7, "name": "Mug", "quantity": 2,
      "unitPrice": 250.00, "lineTotal": 500.00 },
    { "productId": 12, "name": "Tea", "quantity": 1,
      "unitPrice": 400.00, "lineTotal": 400.00 }
  ],
  "subtotal": 900.00,
  "discount": 90.00,
  "total": 810.00,
  "currency": "INR",
  "createdAt": "2026-12-08T10:15:30Z",
  "_links": { "self": "/api/v1/orders/90017", "pay": "/api/v1/orders/90017/payments" }
}
```

### Status codes

| Status | When |
|---|---|
| `201 Created` | Order created; `Location` header points to it |
| `200 OK` | **Same `Idempotency-Key` repeated**: return the original result (some APIs return 201 again with the same body) |
| `202 Accepted` | If creation is asynchronous (then return a status URL) |
| `400 Bad Request` | Malformed JSON, validation errors (`quantity: 0`, empty items) |
| `401 Unauthorized` | Missing or invalid token |
| `403 Forbidden` | Caller may not create orders for `customerId` 501 |
| `404 Not Found` | Product or address does not exist (or `422`, by convention) |
| `409 Conflict` | Insufficient stock; idempotency key reused with a **different** body; same key still processing |
| `415`, `406` | Wrong `Content-Type` / `Accept` |
| `422 Unprocessable Content` | Coupon expired, address not deliverable (business rule failure), if you separate it from 400 |
| `429 Too Many Requests` | Rate limit |
| `503 Service Unavailable` | Dependency down; include `Retry-After` |

### Controller sketch

```java
@PostMapping(path = "/api/v1/orders",
             consumes = MediaType.APPLICATION_JSON_VALUE,
             produces = MediaType.APPLICATION_JSON_VALUE)
ResponseEntity<OrderResponse> create(
        @RequestHeader("Idempotency-Key") UUID idempotencyKey,
        @Valid @RequestBody CreateOrderRequest req,
        @AuthenticationPrincipal Jwt jwt) {

    OrderResult result = orders.create(idempotencyKey, jwt.getSubject(), req);
    return ResponseEntity
            .status(result.replayed() ? HttpStatus.OK : HttpStatus.CREATED)
            .location(URI.create("/api/v1/orders/" + result.order().id()))
            .eTag("\"" + result.order().version() + "\"")
            .body(result.order());
}
```

### Design points to mention

- **Idempotency key** makes retries safe (Q43–Q45).
- **Authorization**: the caller can create orders only for themselves (or with an admin scope).
- **Prices and stock checked server-side** inside a transaction; stock reserved atomically.
- **Versioned URL** or header (Q32); **Problem Details** errors (Q23).
- Return enough data that clients do not need an extra `GET`.

## Q29. Implement partial updates with `@PatchMapping`. How would you distinguish an omitted field from an explicitly supplied null value?

### The problem

With a normal DTO, these two requests look **identical** after deserialisation:

```json
{ "phone": null }        <- "remove my phone number"
{ }                      <- "don't touch the phone number"
```

In both cases `dto.phone() == null`.

### Option 1: JSON Merge Patch (RFC 7386) with a `JsonNode`

Media type `application/merge-patch+json`. Rules: **field present with value** = set it; **present with `null`** = remove it; **absent** = leave unchanged.

```java
@PatchMapping(path = "/customers/{id}", consumes = "application/merge-patch+json")
CustomerResponse patch(@PathVariable long id, @RequestBody JsonNode patch) {
    return service.patch(id, patch);
}
```

```java
@Transactional
public CustomerResponse patch(long id, JsonNode patch) {
    Customer c = repo.findById(id).orElseThrow(() -> new CustomerNotFoundException(id));

    if (patch.has("name")) {
        String name = patch.get("name").asText();
        if (patch.get("name").isNull() || name.isBlank()) {
            throw new ValidationException("name cannot be removed");
        }
        c.rename(name);
    }
    if (patch.has("phone")) {
        c.changePhone(patch.get("phone").isNull() ? null : patch.get("phone").asText());
    }
    // unknown or read-only fields (id, createdAt, role) are ignored or rejected explicitly
    return CustomerResponse.from(c);        // dirty checking saves the changes
}
```

### Option 2: a typed DTO with a "maybe present" wrapper

```java
public record CustomerPatch(JsonNullable<String> name, JsonNullable<String> phone) { }
// JsonNullable from org.openapitools:jackson-databind-nullable:
//   JsonNullable.undefined()   -> field omitted
//   JsonNullable.of(null)      -> explicit null
//   JsonNullable.of("123")     -> new value
```

```java
if (patch.phone().isPresent()) {           // present, maybe null
    c.changePhone(patch.phone().get());
}
```

Typed, works with validation and OpenAPI generators; needs the Jackson module registered.

### Option 3: JSON Patch (RFC 6902)

A list of operations, media type `application/json-patch+json`:

```json
[
  { "op": "replace", "path": "/name", "value": "Asha" },
  { "op": "remove",  "path": "/phone" },
  { "op": "test",    "path": "/version", "value": 7 }
]
```

Precise, supports array edits and `test` preconditions; more complex for clients.

### Safety rules for any PATCH

- **Allow-list** the fields that can change; never bind a patch onto an entity blindly (mass assignment).
- **Validate the result** after applying the patch (bean validation on the updated object or domain invariants).
- Use **optimistic concurrency**: `If-Match: "7"` (ETag/version) → `412 Precondition Failed` if the resource changed.
- Return `200` with the updated resource (or `204`).

## Q30. Explain how pagination flows from controller parameters through the service and repository to the database.

### The flow

```text
GET /orders?page=2&size=20&sort=createdAt,desc
  |
Controller: Pageable argument resolver builds
            PageRequest(page=2, size=20, sort=createdAt DESC)
  |
Service: applies business rules (max size, allowed sort fields, current user's filter)
  |
Repository (Spring Data JPA): findByCustomerId(customerId, pageable)
  |
SQL 1 (data):  SELECT ... FROM orders WHERE customer_id = ? ORDER BY created_at DESC
               OFFSET 40 ROWS FETCH NEXT 20 ROWS ONLY
               (dialect-specific, e.g. LIMIT 20 OFFSET 40)
SQL 2 (count): SELECT count(*) FROM orders WHERE customer_id = ?    (only for Page<T>)
  |
Page<Order> -> mapped to Page<OrderDto> -> JSON with content + page metadata
```

### Code

```java
@GetMapping("/orders")
PagedModel<OrderDto> list(
        @PageableDefault(size = 20, sort = "createdAt", direction = Sort.Direction.DESC)
        Pageable pageable,
                          @AuthenticationPrincipal Jwt jwt) {
    return new PagedModel<>(service.list(jwt.getSubject(), pageable));
}
```

```java
@Transactional(readOnly = true)
Page<OrderDto> list(String customerId, Pageable requested) {
    Pageable safe = PageRequest.of(requested.getPageNumber(),
            Math.min(requested.getPageSize(), 100),                  // cap page size
            SortGuard.allowOnly(requested.getSort(), "createdAt", "total"));
    return repo.findByCustomerId(customerId, safe).map(OrderDto::from);
}
```

```java
interface OrderRepository extends JpaRepository<Order, Long> {
    Page<Order> findByCustomerId(String customerId, Pageable pageable);
    Slice<Order> findByStatus(OrderStatus status, Pageable pageable);   // no count query
}
```

### Response (stable JSON via `PagedModel`, Spring Data 3.3+)

```json
{
  "content": [ { "id": 901, "total": 810.0 } ],
  "page": { "size": 20, "number": 2, "totalElements": 1312, "totalPages": 66 }
}
```

Returning a raw `PageImpl` gives an unstable JSON structure (Spring Data warns about it); use `PagedModel`, or enable `@EnableSpringDataWebSupport(pageSerializationMode = VIA_DTO)`.

### Points to know

- `Page<T>` runs a **count query**: expensive on big tables. Use `Slice<T>` ("is there a next page?") when total counts are not needed.
- Pages are **zero-based** by default (`spring.data.web.pageable.one-indexed-parameters=true` to change).
- `spring.data.web.pageable.max-page-size` (default 2000) caps requests globally; set it lower.
- **Deterministic order**: add a unique tie-breaker (`sort=createdAt,desc&sort=id,desc`), otherwise rows can repeat or vanish between pages.
- **Fetch joins + pagination** on collections make Hibernate paginate in memory (warning `HHH90003004`); fetch IDs first, then details.
- Offset pagination gets slower for deep pages; see keyset pagination in Q48.

## Q31. How would you combine pagination, sorting, and filtering in an API contract?

### Example contract

```http
GET /api/v1/orders?status=PAID,SHIPPED&createdFrom=2026-11-01&minTotal=500
                  &q=mug&sort=-createdAt,id&limit=50&cursor=eyJjcmVhdGVk...
```

| Concern | Parameter style | Rules |
|---|---|---|
| **Filtering** | One parameter per field: `status`, `createdFrom`, `createdTo`, `minTotal`; free text `q` | Only **documented, indexed** fields; validate types and ranges |
| **Sorting** | `sort=-createdAt,id` (minus = descending) or Spring style `sort=createdAt,desc` | **Allow-list** of sortable fields; always append a **unique tie-breaker** |
| **Pagination** | `cursor` + `limit` (or `page` + `size` for small datasets) | Max `limit` (e.g. 100); default value |

### Response

```json
{
  "data": [ { "id": 901, "status": "PAID", "total": 810.0, "createdAt": "..." } ],
  "page": {
    "limit": 50,
    "nextCursor": "eyJjcmVhdGVkQXQiOiIyMDI2LTEyLTAxVDEwOjAwOjAwWiIsImlkIjo5MDF9",
    "hasMore": true
  }
}
```

### Implementation with Spring Data Specifications

```java
public record OrderFilter(Set<OrderStatus> status, LocalDate createdFrom,
                          BigDecimal minTotal, String q) { }

static Specification<Order> matches(OrderFilter f) {
    return (root, query, cb) -> {
        List<Predicate> p = new ArrayList<>();
        if (f.status() != null && !f.status().isEmpty()) {
            p.add(root.get("status").in(f.status()));
        }
        if (f.createdFrom() != null) {
            p.add(cb.greaterThanOrEqualTo(root.get("createdAt"),
                    f.createdFrom().atStartOfDay(ZoneOffset.UTC).toInstant()));
        }
        if (f.minTotal() != null) p.add(cb.ge(root.get("total"), f.minTotal()));
        if (f.q() != null) {
            p.add(cb.like(cb.lower(root.get("note")), "%" + f.q().toLowerCase() + "%"));
        }
        return cb.and(p.toArray(Predicate[]::new));
    };
}
```

### Contract rules worth stating

- **Filters combine with AND**; values within one filter (`status=PAID,SHIPPED`) combine with OR.
- **Cursor encodes the sort position**: if the client changes filters or sort, the old cursor is invalid (`400`).
- **Dates in ISO-8601 with time zone** (UTC).
- Document every filter and sort field in **OpenAPI**, with indexes to support the common combinations.
- For complex search (full text, facets, many optional filters), use a **search engine** (Elasticsearch/OpenSearch) rather than ever-growing SQL.

## Q32. What API-versioning approaches would you consider, and what trade-offs does each introduce?

### Approaches

| Approach | Example | Pros | Cons |
|---|---|---|---|
| **URI path** | `/api/v1/orders`, `/api/v2/orders` | Very visible, easy routing in gateways, easy caching and docs | Version is not really part of the resource identity; whole-API version bumps |
| **Request header** | `API-Version: 2` | Clean URLs; can version per endpoint | Less visible; caches need `Vary: API-Version`; harder in browsers |
| **Media type** | `Accept: application/vnd.shop.order.v2+json` | Most "RESTful"; versions the representation | Complex for clients and tools |
| **Query parameter** | `/orders?version=2` | Simple | Mixes with filters; caching issues |
| **No explicit version**: evolve compatibly | Add fields only (Q33) | No version management | Needs discipline; breaking changes still need a plan |

### Spring Framework 7 built-in API versioning

Spring Framework 7 (Spring Boot 4) adds first-class support:

```java
@Configuration
class ApiVersionConfig implements WebMvcConfigurer {
    @Override
    public void configureApiVersioning(ApiVersionConfigurer configurer) {
        // or usePathSegment(1), useQueryParam, media type
        configurer.useRequestHeader("API-Version")
                  .addSupportedVersions("1.0", "1.1", "2.0")
                  .setDefaultVersion("1.0");
    }
}

@RestController
@RequestMapping("/orders")
class OrderController {
    @GetMapping(path = "/{id}", version = "1.0")
    OrderV1 getV1(@PathVariable long id) { ... }

    @GetMapping(path = "/{id}", version = "2.0+")       // 2.0 and later
    OrderV2 getV2(@PathVariable long id) { ... }
}
```

Boot 4 also exposes properties (`spring.mvc.apiversion.*`), and versions can be marked **deprecated** so responses carry `Deprecation` and `Sunset` headers. In Spring Boot 3.x, the same is done with path prefixes, `headers = "API-Version=2"` conditions, or custom `RequestCondition`s.

### Recommendation

- **Public APIs**: URI major version (`/v1`) is the most practical; evolve **compatibly** within a major version; create `v2` only for real breaking changes.
- **Internal APIs**: prefer compatible evolution + contract tests; versions only when unavoidable.
- Version **majors only**; minor improvements must be backward compatible.
- Every version has an **owner, documentation and a sunset plan** (Q49).

## Q33. How would you add a response field without breaking existing clients?

### Adding a field is usually safe, if clients are tolerant

The rule for both sides is the **tolerant reader**: ignore unknown fields. Spring Boot's Jackson setup does this by default (`FAIL_ON_UNKNOWN_PROPERTIES = false`), but **other clients may not**: strictly generated SDKs, Swift/Kotlin decoders with strict settings, schema validation in partner systems.

### Checklist

| Step | Why |
|---|---|
| Add the field as **optional**, with clear meaning when absent | Old servers in a rolling deployment won't send it |
| Don't change **existing** fields' names, types, formats or meaning | That is a breaking change |
| Don't make a previously **always-present** field null or missing | Clients may depend on it |
| New **enum values** are risky | Clients with exhaustive `switch` may fail: document "unknown values must be handled" from day one |
| Update **OpenAPI** and changelog | Consumers learn about it |
| Run **consumer-driven contract tests** (Pact, Spring Cloud Contract) | Proves existing consumers still pass |
| Watch error rates per client after release | Detects intolerant clients early |

### Example

```java
public record OrderResponse(
        long id,
        String status,
        BigDecimal total,
        @JsonInclude(JsonInclude.Include.NON_NULL)
        Instant estimatedDelivery     // NEW, optional: older clients simply ignore it
) { }
```

### When the change is not additive

Renaming `total` to `grandTotal`: **add** `grandTotal`, keep `total` (marked deprecated in docs) for a transition period, track usage, then remove it in the next major version.

## Q34. How would you log requests and responses while controlling payload size and protecting sensitive data?

### Decide what to log

| Always (access log style) | Only when needed / sampled | Never |
|---|---|---|
| Method, path template, status, duration, response size, client ID, trace ID | Request and response **bodies**, truncated and masked, for specific endpoints or debug sessions | Passwords, tokens, `Authorization` / `Cookie` headers, card numbers, CVV, secrets, full personal data |

### Implementation: a filter with caching wrappers

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE + 10)
class HttpLoggingFilter extends OncePerRequestFilter {
    private static final int MAX_BODY = 2_048;
    private static final Logger log = LoggerFactory.getLogger("http");
    private final Masker masker;

    HttpLoggingFilter(Masker masker) { this.masker = masker; }

    @Override
    protected boolean shouldNotFilter(HttpServletRequest req) {
        return req.getRequestURI().startsWith("/actuator");
    }

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res,
            FilterChain chain) throws ServletException, IOException {
        var request = new ContentCachingRequestWrapper(req, MAX_BODY);  // caps cached bytes
        var response = new ContentCachingResponseWrapper(res);
        long start = System.nanoTime();
        try {
            chain.doFilter(request, response);
        } finally {
            long ms = (System.nanoTime() - start) / 1_000_000;
            log.info("{} {} -> {} in {} ms", req.getMethod(), req.getRequestURI(),
                     response.getStatus(), ms);
            if (log.isDebugEnabled() && isJson(request.getContentType())) {
                log.debug("req={} res={}",
                        masker.mask(truncate(request.getContentAsByteArray())),
                        masker.mask(truncate(response.getContentAsByteArray())));
            }
            response.copyBodyToResponse();  // IMPORTANT: otherwise client gets no body
        }
    }
}
```

### Controlling size and cost

- **Cap** cached and logged bytes (`MAX_BODY`); never log binary or multipart bodies.
- Log bodies only at **DEBUG**, for **selected endpoints**, or **sampled** (1%).
- Prefer **structured JSON logs** with fields, so masking and searching are reliable.

### Protecting sensitive data

- **Allow-list** fields to log (safer than deny-list).
- **Mask** known keys (`password`, `cardNumber`, `cvv`, `iban`, `token`, `email`): `"cardNumber":"************4242"`.
- **Redact headers**: `Authorization`, `Cookie`, `Set-Cookie`, API keys.
- Don't put personal data in **URLs** (they land in access logs, gateways, browser history).
- Apply the same rules in the **gateway**, access logs and tracing attributes.
- Retention and access control for logs follow data protection rules (GDPR/DPDP).

### Alternatives

- Boot's `/actuator/httpexchanges` (in-memory, recent requests; no bodies).
- Logbook (Zalando) library: configurable body logging with obfuscation.
- Tracing (Micrometer/OpenTelemetry) for timing and flow, without bodies.

## Q35. How do HTTP/2 and HTTP/3 differ from earlier HTTP versions, and what implications can this have for API communication?

### Evolution

| Version | Transport | Key features | Main limitation |
|---|---|---|---|
| **HTTP/1.1** | TCP | Text protocol, persistent connections, pipelining (rarely usable) | **One request at a time per connection**: browsers open ~6 connections; head-of-line blocking |
| **HTTP/2** | TCP (+ TLS in practice) | **Binary framing**, **multiplexing** many streams on one connection, **HPACK header compression**, stream priorities; server push (now deprecated/removed in browsers) | TCP-level head-of-line blocking: one lost packet stalls **all** streams |
| **HTTP/3** | **QUIC over UDP** | Multiplexing with **independent streams** (no TCP head-of-line blocking), TLS 1.3 built in, **faster connection setup** (1-RTT, 0-RTT resumption), **connection migration** (phone switches Wi-Fi to 4G without reconnecting), QPACK compression | UDP blocked by some networks; more CPU; tooling and server support still maturing |

```text
HTTP/1.1:  conn1: [req A][resp A][req B][resp B]     conn2: [req C][resp C] ...
HTTP/2:    one TCP connection: frames of A, B, C interleaved   (a lost packet blocks all)
HTTP/3:    one QUIC connection: streams A, B, C independent (loss affects one stream)
```

### Implications for API communication

| Area | Implication |
|---|---|
| **Fewer connections** | One HTTP/2 connection carries many concurrent requests: less TLS handshake cost, fewer sockets |
| **Load balancing** | Long-lived multiplexed connections can stick to one backend instance; use **L7 (request-level) load balancing** (Envoy, gRPC-aware LBs), not only L4 |
| **gRPC** | Requires HTTP/2 |
| **Chatty APIs** | Many small requests become cheaper (no need for "bundling" tricks), but latency per call still exists |
| **Header compression** | Repeated large headers (JWTs) cost less |
| **Mobile clients** | HTTP/3 helps on lossy networks and network switches |
| **Proxies and gateways** | Often HTTP/2 or HTTP/3 at the edge, **HTTP/1.1 to the backend**: your service may never see HTTP/2 |
| **Timeouts and limits** | Configure max concurrent streams, idle timeouts, flow-control windows |

### Spring Boot

- Enable HTTP/2: `server.http2.enabled=true` (TLS `h2`, or `h2c` cleartext with extra setup). Tomcat, Jetty and Reactor Netty support it.
- HTTP/3 is usually terminated at a **CDN, load balancer or proxy** (Cloudflare, Envoy, NGINX); Java servers' HTTP/3 support is limited, so it is rarely enabled in the application itself.
- Clients: Java `HttpClient` and Reactor Netty support HTTP/2 (`JdkClientHttpRequestFactory` for `RestClient`).

# Part 3: Advanced — Correctness, Compatibility, and Production Scenarios

## Q36. Request-body validation works on one endpoint but not another. How would you investigate?

### Checklist, most common first

| # | Check | Broken example | Fix |
|---|---|---|---|
| 1 | **`@Valid` / `@Validated` on the parameter** | `create(@RequestBody OrderRequest r)` | `create(@Valid @RequestBody OrderRequest r)` |
| 2 | **Nested objects and list elements** marked `@Valid` | `List<OrderLine> lines` without `@Valid` → line constraints ignored | `List<@Valid OrderLine> lines` or `@Valid List<OrderLine>` |
| 3 | **Correct constraint package** | `javax.validation.constraints.NotNull` in a Boot 3 app (ignored) | `jakarta.validation.constraints.*` |
| 4 | **Constraint fits the type** | `@NotBlank` on an `Integer`, `@Size` on a number → error or nothing | Use `@NotNull`, `@Min` |
| 5 | **Validation groups** | `@Validated(OnCreate.class)` on one endpoint, constraints in `Default` group only | Align groups |
| 6 | **The body type differs** | Endpoint B receives `Map<String,Object>` or `JsonNode` (no constraints) | Use a validated DTO |
| 7 | **Records / Lombok** | Constraint placed on a getter vs field; Lombok copying annotations differently | Put constraints on record components / fields |
| 8 | **Handler catches it differently** | A local `@ExceptionHandler` or `BindingResult` parameter swallows errors | `BindingResult` right after the parameter means **you** must check it |
| 9 | **Path/query parameter constraints** | `@Min(1) @PathVariable long id` not enforced (Spring < 6.1 without `@Validated` on class) | Spring 6.1+ built-in method validation, or `@Validated` on the controller |
| 10 | **Validation dependency** | Module missing `spring-boot-starter-validation` | Add it (no provider = no validation, only a log line) |
| 11 | **Different controller type** | Functional endpoint (`RouterFunction`) doesn't validate automatically | Call the `Validator` explicitly |

### How to investigate quickly

1. Compare the two methods' **signatures and DTO classes** side by side.
2. Write a `@WebMvcTest` that posts an invalid body to the failing endpoint; assert `400`.
3. Enable `logging.level.org.springframework.web=DEBUG` and check which argument resolver handled the body.
4. Put a breakpoint in the validator (`MethodArgumentNotValidException` creation) to see if validation runs at all.

### Prevent it

- An **ArchUnit** rule: every `@RequestBody` parameter in controllers must also be annotated `@Valid`.
- Shared base test that sends an empty JSON `{}` to every write endpoint and expects `400`.

## Q37. An endpoint returns `405 Method Not Allowed`. How would you diagnose its mappings and the incoming request?

### What 405 means here

Spring found a handler for the **path**, but **none of them accepts the HTTP method**. The response has an `Allow` header listing accepted methods.

```http
HTTP/1.1 405 Method Not Allowed
Allow: GET, HEAD, OPTIONS
```

### Investigation

**1. Look at what the client actually sent** (not what they think they sent)

- Method, full path, headers, from gateway/access logs or `curl -v`.
- A **redirect** can turn a `POST` into a `GET` (clients follow `301`/`302` with `GET`): for example HTTP → HTTPS redirect or a missing trailing slash redirect. Look for a `30x` before the `405`.
- HTML forms only send `GET`/`POST`; `PUT`/`DELETE` from forms need `HiddenHttpMethodFilter` (`spring.mvc.hiddenmethod.filter.enabled=true`).

**2. Look at the mappings**

- `/actuator/mappings` or startup DEBUG logs: which methods are mapped for that path?
- Typical mistakes:

| Mistake | Example |
|---|---|
| Wrong annotation | `@GetMapping` where `@PostMapping` was intended |
| Path collision | `@PostMapping("/orders/{id}")` missing; `@GetMapping("/orders/{id}")` exists, so `POST` gets 405 |
| Class-level `method` restriction | `@RequestMapping(path = "/orders", method = GET)` on the class |
| Trailing slash or prefix difference | Request `/api/orders/`, mapping `/api/orders`; Spring 6 no longer matches trailing slashes (could also give 404) |
| Static resource handler | Request to a path served as a static resource accepts only `GET`/`HEAD` |
| Different servlet/context path | Gateway rewrites `/shop/api/orders` incorrectly |

**3. Look at layers before Spring MVC**

- **Spring Security / CSRF**: usually gives 403, not 405, but check the logs.
- **Gateway / ingress** rules that allow only some methods.
- A **filter** that changes the method.

### Verify with a test

```java
mockMvc.perform(post("/api/orders").contentType(APPLICATION_JSON).content("{}"))
       .andExpect(status().isBadRequest());     // proves POST is mapped (400, not 405)
```

## Q38. A client sends valid JSON but receives an unsupported-media-type or unacceptable-response error. How would you investigate content negotiation?

### Two different errors

| Error | Side | Meaning |
|---|---|---|
| **`415 Unsupported Media Type`** | **Request** | No converter/mapping accepts the request's `Content-Type` |
| **`406 Not Acceptable`** | **Response** | Spring cannot produce any type the client lists in `Accept` |

### 415: check the request

| Cause | Example | Fix |
|---|---|---|
| Missing or wrong `Content-Type` | `text/plain` or none (curl `-d` sends `application/x-www-form-urlencoded`) | Send `Content-Type: application/json` |
| Charset or vendor type not accepted | `application/vnd.shop+json` but mapping has `consumes = "application/json"` | Add the media type to `consumes` and a converter that supports it |
| `consumes` too strict | `consumes = "application/json"` but client sends `application/merge-patch+json` | Declare it |
| No JSON converter | Jackson missing from classpath, or converters replaced by a custom `configureMessageConverters` | Restore defaults (`extendMessageConverters` instead) |
| Multipart vs JSON | Endpoint expects `@RequestPart`, client sends JSON | Agree on the contract |

### 406: check the response side

| Cause | Example |
|---|---|
| Client `Accept` is too narrow | `Accept: application/xml` but no XML converter (Jackson XML not on classpath) |
| `produces` doesn't match `Accept` | `produces = "application/json"`, client sends `Accept: text/csv` |
| **Error responses** | Exception handler returns `ProblemDetail` (`application/problem+json`) but client only accepts `application/pdf`; the error itself becomes a 406 |
| Return type has no converter | Returning a custom object for `text/plain` |
| Path extension / suffix | Old suffix pattern matching (`/orders.xml`) disabled in Spring 6 |

### Investigation steps

1. Capture the **exact headers** (`curl -v`, gateway logs). Proxies sometimes **rewrite** `Content-Type` or `Accept`.
2. `logging.level.org.springframework.web=DEBUG` shows: "Resolved [HttpMediaTypeNotSupportedException: Content-Type 'text/plain;charset=UTF-8' is not supported]" or "No acceptable representation".
3. Check `consumes` / `produces` on the mapping and the class.
4. List registered converters (debugger: `RequestMappingHandlerAdapter.getMessageConverters()`).
5. Reproduce with `MockMvc` using the client's exact headers.

## Q39. An API works from Postman but fails from a browser because of CORS. How would you investigate the request and preflight behavior?

### Why Postman works

**CORS is enforced by browsers**, not servers. Postman, curl and server-to-server calls ignore it. The browser blocks a page from `https://shop.com` from reading responses from `https://api.shop.com` unless the API **explicitly allows** that origin.

### The two kinds of browser requests

```text
Simple request (GET/POST with simple headers and form content types):
  Browser --GET /orders, Origin: https://shop.com--> API
  API     <-- 200 + Access-Control-Allow-Origin: https://shop.com
  (header missing -> browser hides the response from JavaScript)

Preflighted request (PUT/DELETE/PATCH, JSON content type, Authorization header ...):
  Browser --OPTIONS /orders
            Origin: https://shop.com
            Access-Control-Request-Method: POST
            Access-Control-Request-Headers: authorization, content-type--> API
  API     <-- 200/204 + Allow-Origin, Allow-Methods, Allow-Headers, Max-Age
  Browser --POST /orders (actual request)--> API
  API     <-- 201 + Access-Control-Allow-Origin
```

### Investigation steps

**Step 1:** **Browser DevTools → Network**: find the `OPTIONS` request. Look at its status and response headers. Console messages say exactly which header is missing.
**Step 2:** check the typical failures:

| Symptom | Cause |
|---|---|
| Preflight returns **401/403** | Security requires authentication on `OPTIONS` (browsers never send credentials in preflight). Enable CORS **in Spring Security** so preflight is handled first |
| Preflight returns **404/405** | Gateway or server doesn't route `OPTIONS` |
| Missing `Access-Control-Allow-Origin` | Origin not in the allowed list (exact match: scheme, host **and port**) |
| `*` with credentials | `Allow-Origin: *` is not allowed together with cookies/`credentials: 'include'` |
| Header not allowed | Custom header (`X-Request-Id`) not in `Allow-Headers` |
| Response header not readable | JS can't read `Location` or `ETag`: add to `Access-Control-Expose-Headers` |
| Two layers add CORS headers | Gateway **and** app both add `Allow-Origin` → duplicate header → browser rejects |

**Step 3:** reproduce the preflight with curl:

```bash
curl -i -X OPTIONS https://api.shop.com/orders \
  -H "Origin: https://shop.com" \
  -H "Access-Control-Request-Method: POST" \
  -H "Access-Control-Request-Headers: authorization,content-type"
```

### Correct configuration (Spring Security 6/7)

```java
@Bean
SecurityFilterChain api(HttpSecurity http) throws Exception {
    http.cors(Customizer.withDefaults())  // uses the CorsConfigurationSource bean
        .authorizeHttpRequests(a -> a.anyRequest().authenticated())
        .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()));
    return http.build();
}

@Bean
CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration c = new CorsConfiguration();
    c.setAllowedOrigins(List.of("https://shop.com", "https://admin.shop.com"));
    c.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE"));
    c.setAllowedHeaders(List.of("Authorization", "Content-Type", "Idempotency-Key"));
    c.setExposedHeaders(List.of("Location", "ETag"));
    c.setAllowCredentials(true);
    c.setMaxAge(Duration.ofHours(1));
    UrlBasedCorsConfigurationSource src = new UrlBasedCorsConfigurationSource();
    src.registerCorsConfiguration("/api/**", c);
    return src;
}
```

Configure CORS in **one place** (app or gateway), never `allowedOrigins("*")` with credentials, and remember CORS is **not** a security control against non-browser clients.

## Q40. An API works locally but fails behind a production gateway. How would you investigate paths, forwarded headers, routing, and timeouts?

### Picture the production path

```text
Client -> CDN/WAF -> Load balancer (TLS ends here) -> API gateway (/shop/api/** -> service)
       -> Kubernetes ingress -> Service -> Pod (Tomcat on 8080, HTTP)
```

Every hop can change the request.

### 1. Paths

| Problem | Example |
|---|---|
| Prefix stripping mismatch | Gateway forwards `/shop/api/orders` but app expects `/api/orders` (or the gateway strips too much) |
| Double or missing slash | `/api//orders` |
| URL encoding changed | `%2F` decoded by a proxy; Tomcat rejects encoded slashes by default |
| Context path | `server.servlet.context-path=/shop` locally but not in prod |

Check: gateway route config, access logs at each hop, `/actuator/mappings`.

### 2. Forwarded headers

The app sees `http://10.0.3.7:8080`, not `https://api.shop.com`. Without forwarded-header handling, **generated URLs** (`Location` headers, redirects, OAuth2 redirect URIs, HATEOAS links) are wrong, and `request.isSecure()` is false.

```yaml
server:
  forward-headers-strategy: framework   # X-Forwarded-*/Forwarded via ForwardedHeaderFilter
  # or "native" (Tomcat RemoteIpValve); behind Kubernetes/cloud platforms Boot may enable it
```

Only trust forwarded headers from **your own proxies**; otherwise clients can spoof their IP or scheme.

### 3. Routing and load balancing

- Route matches the wrong service or an old version (canary rules, header-based routing).
- Health checks mark pods unhealthy → `503` from the gateway.
- Sticky sessions expected by the app but not configured.
- Request size limits: gateway or ingress rejects large bodies (`413`; NGINX `client_max_body_size` default 1 MB).
- Header size limits (large JWTs or cookies → `431` / `400`).

### 4. Timeouts

```text
client 30 s > CDN 60 s? > LB idle 60 s > gateway 15 s > app server 20 s > DB/HTTP client 5 s
```

- Gateway timeout **shorter** than the app's processing → client sees `504`, but the app **keeps working** and may still commit (retries then cause duplicates: Q45).
- Rule: **each inner timeout should be shorter than the outer one**, and long work should be async (Q52).
- Idle connection timeouts mismatched between LB and app → random `502` on reused connections (set the app's keep-alive **longer** than the LB's idle timeout, or the reverse depending on direction).

### Investigation approach

1. **Compare at each hop**: gateway logs (status, upstream status, upstream time), ingress logs, app access logs. Does the request reach the app at all?
2. Use a **trace ID** propagated from the edge to correlate.
3. Call the service **directly** (port-forward to the pod) to separate app problems from gateway problems.
4. Compare configuration as code: gateway routes, ingress annotations, environment variables.

## Q41. A `OncePerRequestFilter` appears to execute multiple times for one logical request. What dispatch paths and registrations would you inspect?

### Two different causes

**A. The filter is registered more than once**

| Registration path | How it happens |
|---|---|
| `@Component` on the filter | Boot registers every `Filter` bean with the servlet container for all URLs |
| **Plus** a `FilterRegistrationBean` for the same filter | Second registration |
| **Plus** added to the Spring Security chain with `http.addFilterBefore(...)` | Runs inside `FilterChainProxy` **and** as a servlet filter |
| Two `SecurityFilterChain`s both adding it | Runs per chain that matches |

```java
// Using the filter only inside Spring Security: stop Boot from registering it globally
@Bean
FilterRegistrationBean<TenantFilter> disableGlobal(TenantFilter f) {
    FilterRegistrationBean<TenantFilter> reg = new FilterRegistrationBean<>(f);
    reg.setEnabled(false);
    return reg;
}
```

`OncePerRequestFilter` uses a request attribute named after the **filter name**; two registrations with **different names** are treated as different filters, so both run.

**B. One registration, but the request is dispatched several times**

| Dispatch type | When | Default `OncePerRequestFilter` behaviour |
|---|---|---|
| `REQUEST` | Normal request | Runs |
| `ASYNC` | `DeferredResult`, `Callable`, `CompletableFuture`, `StreamingResponseBody` resume on another dispatch | **Skipped** unless `shouldNotFilterAsyncDispatch()` returns false |
| `ERROR` | Exception or `sendError()` → container forwards to `/error` | **Skipped** by default (`shouldNotFilterErrorDispatch()` returns true). A plain `Filter`, or one that overrides this method, runs again. The Spring Security chain is registered for ERROR dispatches too |
| `FORWARD` / `INCLUDE` | Server-side forward to a view or another path | Depends on registration's dispatcher types |

Also: a **client retry** or a **redirect** creates a genuinely new request, which looks like "the same" request in logs.

### Investigation steps

1. Log `request.getDispatcherType()`, `request.getRequestURI()`, the filter's name, and a request ID in the filter.
2. List registrations: debug `ServletContext.getFilterRegistrations()` or Boot's startup DEBUG logs ("Mapping filter: 'tenantFilter' to: [/*]").
3. Check `SecurityFilterChain` beans for `addFilter...` calls with the same filter.
4. Check whether the request ID is the same (one logical request) or different (client retries).

## Q42. An application has many filters and interceptors. How would you assess their ordering, overlapping responsibilities, and performance impact?

### Step 1: build an inventory

| Source | How to list |
|---|---|
| Servlet filters | Startup DEBUG log `o.s.b.w.s.ServletContextInitializerBeans`; `FilterRegistrationBean` beans |
| Spring Security filters | Startup log "Will secure any request with [...]" lists the chain per `SecurityFilterChain`; `logging.level.org.springframework.security=TRACE` shows each filter per request |
| Interceptors | `WebMvcConfigurer.addInterceptors` implementations |
| Body advice | `RequestBodyAdvice`, `ResponseBodyAdvice` beans |
| AOP around controllers | `@Aspect` classes matching controllers |

Write them in **execution order** with their responsibility:

```text
Order  Component                         Responsibility           Cost
-100   ForwardedHeaderFilter             scheme/host               low
 -90   RequestIdFilter (MDC)             correlation               low
 -50   SecurityFilterChain (14 filters)  authn/authz, CORS, CSRF   JWT decode: medium
  10   HttpLoggingFilter                 body logging              HIGH (buffers bodies)
  20   TenantFilter                      tenant from header        low
  --   TenantInterceptor                 tenant from JWT  <-- DUPLICATES TenantFilter
  --   AuditInterceptor                  audit write to DB         HIGH (sync DB insert)
```

### Step 2: check ordering correctness

- **Correlation ID first**, so every later log has it.
- **Forwarded headers** before anything that builds URLs or checks `isSecure()`.
- **Security early**; logging of user identity **after** authentication.
- **Error handling**: filters that catch exceptions must be outside those that throw.
- Explicit `@Order` / `FilterRegistrationBean.setOrder` for every custom filter; never rely on default ordering.

### Step 3: find overlaps

Two components doing the same job (tenant resolution, logging, auth checks) cause conflicts and wasted work. Assign **one owner per concern**.

### Step 4: measure performance

- **Micro-benchmarks** are rarely needed; use **tracing**: wrap filters in Micrometer `Observation`s or look at span timings.
- Compare latency of a trivial endpoint (`/ping`) with and without the filter chain (load test).
- Watch for: body buffering (memory), synchronous I/O in filters (DB/HTTP calls per request), regex-heavy path matching, repeated JWT parsing, large header processing.
- Allocation profiling (JFR) under load shows filters that create garbage.

### Step 5: improve

- Remove duplicates; move per-handler logic to interceptors and global logic to filters.
- Make expensive work **async** (audit to a queue) or **conditional** (`shouldNotFilter` for health checks and static files).
- Document the chain in the service README and keep an integration test that asserts the order.

## Q43. What is an idempotency key? How would you define its scope and retention period?

### Meaning

A **unique value generated by the client** for one logical operation and sent with the request (usually a header). If the same request is sent again with the same key, the server **does not repeat the operation**; it returns the **original result**.

```http
POST /payments
Idempotency-Key: 3f6a1e2c-6d1b-4b1e-a8f7-0c9d2e5b7a11
Content-Type: application/json

{"orderId": 90017, "amount": 810.00, "currency": "INR"}
```

```text
1st request -> process -> store (key, request hash, status 201, response body) -> 201
retry       -> key found, same request hash -> return stored 201 + same body (no new charge)
same key, DIFFERENT body -> 422/409 "key reused with different parameters"
```

### Scope: "unique within what?"

| Scope element | Why |
|---|---|
| **Client / tenant / account** | Two different clients may generate the same key by accident; key `abc` from merchant A must not affect merchant B. Store `(client_id, key)` as the unique identifier |
| **Endpoint / operation** | The same key used for `POST /payments` and `POST /refunds` should not collide. Include the operation name |
| **Request fingerprint** | Store a hash of the significant request fields to detect misuse of a key with a different body |

Rules for clients: generate a **new UUID per logical operation**; reuse it **only for retries** of that same operation.

### Retention period

Keep records **at least as long as clients may retry**, plus a margin:

| Consideration | Example |
|---|---|
| Client retry window | Mobile app retries for up to 1 hour; batch partner retries for 24 hours |
| Business risk | Payments: keep longer (24 h–7 days); low-risk operations: hours |
| Storage cost | Millions of keys per day: use TTL expiry |
| Regulatory needs | The **business record** (payment) is kept for years anyway; the **idempotency record** can expire |

A common choice: **24 hours** (Stripe uses 24 hours). After expiry, the key could be processed again, so also have **natural business uniqueness** where possible (Q46).

## Q44. Where would you store idempotency records, and how would you coordinate concurrent requests arriving at different server instances?

### Storage options

| Store | Pros | Cons |
|---|---|---|
| **Same relational database as the business data** | Record and business change in **one transaction**: strongest guarantee | DB load; need cleanup job |
| **Redis** | Fast, TTL built in, shared across instances | Not in the same transaction as the business write; data loss on failover possible |
| In-memory (per instance) | Fast | **Wrong** for multiple instances: retries hit another pod |

For money or orders, prefer the **database**; Redis is fine for lower-risk operations or as a front cache.

### Table design

```sql
CREATE TABLE idempotency_record (
    client_id      VARCHAR(64)  NOT NULL,
    idem_key       VARCHAR(100) NOT NULL,
    operation      VARCHAR(50)  NOT NULL,
    request_hash   CHAR(64)     NOT NULL,
    status         VARCHAR(20)  NOT NULL,      -- IN_PROGRESS, COMPLETED
    response_code  INT,
    response_body  JSONB,
    resource_id    BIGINT,
    created_at     TIMESTAMPTZ  NOT NULL DEFAULT now(),
    expires_at     TIMESTAMPTZ  NOT NULL,
    PRIMARY KEY (client_id, operation, idem_key)
);
CREATE INDEX idx_idem_expires ON idempotency_record (expires_at);
```

### Coordinating concurrent duplicates

Two identical requests arrive at the same moment on pod A and pod B. The **unique constraint** decides who wins:

```text
Pod A: INSERT (client, op, key, IN_PROGRESS)  -> success  -> processes the payment
Pod B: INSERT (client, op, key, IN_PROGRESS)  -> unique violation
       -> read the record:
            IN_PROGRESS -> 409 Conflict "request in progress, retry later"
                           (with Retry-After)
                           (or wait briefly and poll the record)
            COMPLETED   -> return stored response
            hash differs -> 422 "key reused with different payload"
```

With Redis: `SET idem:{client}:{op}:{key} IN_PROGRESS NX EX 86400`; only one instance gets `OK`.

### Handling crashes while IN_PROGRESS

If pod A dies after inserting `IN_PROGRESS`, the key stays locked. Options:

- Store a **lease expiry** (`locked_until`); after it passes, another attempt may take over, **after checking** whether the business operation actually happened (for example, look up the payment by idempotency key at the provider).
- Do the record insert and the business write in **one transaction**, so a crash rolls back both (works when the operation is only local DB work).

## Q45. A request completes successfully, but the client times out and retries. How would you prevent duplicate processing and return an appropriate result?

### What happened

```text
Client --POST /orders (key K)--> Gateway --> Service: creates order 901, commits
Client times out after 10 s (gateway still waiting, or response lost)
Client --POST /orders (key K) retry-->       Service: ???
```

The server **did** create the order; the client doesn't know.

### Prevention

1. **Idempotency key** in the request (Q43). Retry uses the **same** key.
2. Server stores `(key → status, response)` **in the same transaction** as the order (code below).
3. On the retry, the server returns the **stored response**: same order ID, status `201` (or `200` with a header such as `Idempotent-Replayed: true`).

```java
@Transactional
public OrderResult create(String clientId, UUID key, CreateOrderRequest req) {
    String hash = Hashes.sha256(canonicalJson(req));
    Optional<IdempotencyRecord> existing = idem.find(clientId, "create-order", key);
    if (existing.isPresent()) {
        IdempotencyRecord r = existing.get();
        if (!r.requestHash().equals(hash)) throw new IdempotencyKeyMismatchException(key);
        return OrderResult.replay(r.responseBody(OrderResponse.class));      // same answer
    }
    // unique constraint guards races
    idem.insertInProgress(clientId, "create-order", key, hash);
    Order order = orders.save(Order.create(clientId, req));
    OrderResponse resp = OrderResponse.from(order);
    idem.complete(clientId, "create-order", key, 201, resp);
    return OrderResult.created(resp);
}
```

### Also align timeouts

- The **client timeout** should be longer than the server's normal processing time and the gateway's timeout; otherwise many successful requests look like failures.
- Long operations: return **`202 Accepted`** quickly with a status URL (Q52) instead of making clients wait.

### Without an idempotency key (legacy clients)

- Use **natural keys**: unique `(customer_id, client_order_reference)`, or `(merchant_id, invoice_number)` constraints.
- For a retry the client can **check first** (`GET /orders?clientRef=...`).

## Q46. What parts of idempotency handling belong in a filter or interceptor, and what parts require coordination with business logic and persistence?

### Split of responsibilities

| Concern | Filter / interceptor (generic) | Business logic + persistence (specific) |
|---|---|---|
| Read and validate the `Idempotency-Key` header (format, required for certain endpoints) | **Yes** | |
| Compute request fingerprint (hash of body) | Yes (needs a cached body wrapper) | Or in the service from the DTO |
| Return a stored response for a **completed** key quickly | **Yes** (short-circuit) | |
| Reject concurrent duplicate (`IN_PROGRESS`) with `409` | Yes | |
| Store the **final response** for replay | Possible (capture response in a wrapper) | |
| **Atomicity** between "key recorded" and "business change committed" | **No**: a filter runs outside the business transaction | **Yes**: same transaction, or the business record itself carries the key |
| Deciding what "the same operation" means (which fields matter) | | **Yes** |
| Side effects outside the DB (payment provider call, emails, Kafka events) | | **Yes**: pass the key downstream (provider idempotency key), outbox for events |
| Natural uniqueness (one active subscription per customer) | | **Yes**: DB constraints |

### Why a filter alone is not enough

```text
Filter: key not found -> mark IN_PROGRESS (Redis) -> call controller
Controller/service: DB commit succeeds
Pod crashes before the filter stores COMPLETED
Retry: filter sees IN_PROGRESS (or the lock expired and finds nothing) -> may process AGAIN
```

Only when the **record of the key is committed atomically with the business change** (or the business table has a unique column for the key) can a retry reliably discover "already done".

### Practical design

- **Filter/interceptor**: header validation, fast replay of completed results, concurrency rejection, metrics.
- **Service**: stores the key in the **business row** (`payments.idempotency_key UNIQUE`) or the idempotency table **in the same transaction**; passes the key to external providers; uses the **outbox** for events.
- Annotation to opt endpoints in: `@Idempotent(operation = "create-payment")` read by the interceptor.

## Q47. Design an idempotent money-transfer endpoint. Explain how you would handle concurrent duplicate requests and partial failures.

### Step 1: Clarify requirements

- Transfer money **between two accounts in our own ledger** (same bank/wallet), or to an **external** bank? (Start internal, extend to external.)
- Exactly-once **effect**: never debit twice, never lose money.
- Clients retry on timeouts; requests may arrive at different instances simultaneously.
- Must be **auditable**: every movement is recorded; balances never go negative (unless overdraft allowed).
- Latency target: under 300 ms p99 for internal transfers.

### Step 2: Estimate scale

- Say 2,000 transfers/second at peak, 50 million per day.
- Idempotency records: 50 million/day × ~500 bytes ≈ 25 GB/day; with 7-day retention ≈ 175 GB (partition by day, drop old partitions).
- Hot accounts (merchant accounts) may receive hundreds of credits per second.
- **What this tells us:** use the **database as the source of truth** with unique constraints; avoid row-lock contention on hot accounts (ledger entries, not balance updates only); partition idempotency data by time.

### Step 3: High-level design

```text
Client --POST /transfers  Idempotency-Key: K--> API (any instance)
  |
TransferService (one DB transaction):
   1. INSERT idempotency (client, K, hash, IN_PROGRESS)    unique -> duplicate detection
   2. Lock both accounts in a FIXED ORDER (lowest id first) -> no deadlocks
   3. Check balance / limits
   4. INSERT ledger entries: DEBIT from A, CREDIT to B (double entry, same transfer_id)
   5. UPDATE balances (or derive from ledger)
   6. INSERT transfer row (status COMPLETED, idempotency_key UNIQUE)
   7. INSERT outbox event TransferCompleted
   8. UPDATE idempotency -> COMPLETED + response
  COMMIT
  |
Outbox relay -> Kafka -> notifications, statements, fraud
```

### Step 4: Deep dive

**API contract**

```http
POST /api/v1/transfers
Idempotency-Key: 0a6c...e91
{"fromAccount":"ACC-1001","toAccount":"ACC-2002","amount":"1500.00","currency":"INR",
 "reference":"Rent Dec"}
```

Responses: `201` (created, with transfer ID), replay returns the **same** body, `409` (same key in progress, or insufficient funds with a code), `422` (key reused with a different body), `403` (caller doesn't own the source account).

**Concurrent duplicates**

```text
t0  Pod A: INSERT idem(K) -> OK              Pod B: INSERT idem(K) -> waits on unique index
t1  Pod A: ... COMMIT
t2                                            Pod B: unique violation -> read record
                                              -> COMPLETED -> return Pod A's stored response
```

In PostgreSQL the second insert **blocks** until the first transaction finishes, then fails with a unique violation, so Pod B can return the final result instead of `409`.

**Lost updates and deadlocks**

```sql
SELECT id, balance FROM account WHERE id IN (:a, :b) ORDER BY id FOR UPDATE;
```

Locking in **id order** prevents A→B and B→A transfers from deadlocking. Alternatively, a conditional update: `UPDATE account SET balance = balance - :amt WHERE id = :a AND balance >= :amt` (check updated row count).

**Partial failures**

| Failure | Outcome | Why safe |
|---|---|---|
| Crash before commit | Everything rolls back, including the idempotency row | Retry processes normally |
| Crash after commit, before response | Transfer done | Retry finds `COMPLETED`, returns stored response |
| Kafka down after commit | Event stays in **outbox**, relay retries | No lost notification; consumers deduplicate by `transfer_id` |
| **External transfer** (other bank) | Can't be in our DB transaction | Use a **state machine**: `PENDING → SUBMITTED → SETTLED/FAILED`; reserve funds (hold) locally first; call the external rail **with our transfer ID as its idempotency key**; reconcile with the bank's statements; reverse the hold on failure (compensation) |

**Hot accounts**

For a merchant account receiving many credits, avoid locking its balance row for every credit: append **ledger entries** and compute the balance asynchronously, or split the account into **sub-account buckets** summed for reads.

### Step 5: Trade-offs and bottlenecks

| Choice | Benefit | Cost |
|---|---|---|
| Idempotency in the same DB transaction | Exactly-once effect locally | More DB writes per transfer |
| Pessimistic locks in fixed order | Simple, correct | Contention on hot accounts |
| Ledger-only with async balance | Scales for hot accounts | Balance reads slightly stale, more complex |
| Outbox for events | No lost events | Relay infrastructure; at-least-once delivery → consumers dedupe |
| 7-day key retention | Covers slow partner retries | Storage; partitioning needed |

### Before/after: how an answer sounds

**Before**

> "I'd check if the transfer already exists before inserting it."

**After**

> "The client sends an idempotency key. In one transaction we insert the key with a unique constraint, lock both accounts in id order, write double-entry ledger rows, store the transfer and an outbox event, and save the response against the key. A concurrent duplicate blocks on the unique index and then returns the stored response. External transfers become a state machine with holds, provider-side idempotency and reconciliation."

### Remember this

**A check-then-insert is a race; a unique constraint is a guarantee.**

### Quick self-check

Two identical transfer requests arrive within 5 ms on different pods. Why can't both debit the account?

*(Answer: Both try to insert the same (client, key) idempotency row; the unique index lets only one transaction succeed. The other waits, then gets a unique violation, reads the completed record and returns the original response without debiting.)*

## Q48. How would you design pagination for a dataset containing billions of records?

### Step 1: Clarify requirements

- Who reads it: a UI scrolling through recent items, or an **export/sync** client reading everything?
- Required order: newest first? By ID? Stable while new rows arrive?
- Are **total counts** and "jump to page 5,000" needed? (Usually no.)
- Filters: per customer, date range, status.

### Step 2: Estimate scale

- Say 5 billion rows in `transactions`, growing 20 million per day; page size 100.
- `OFFSET 1,000,000` means the database **reads and throws away** a million rows for every request to that page: seconds of work.
- `count(*)` over billions of rows can take minutes.
- **What this tells us:** offset pagination and exact totals are not viable; use **keyset (cursor) pagination** on an indexed, unique ordering, and partitions for time-based data.

### Step 3: High-level design

```text
GET /transactions?accountId=7&limit=100
  -> first page:  ORDER BY created_at DESC, id DESC LIMIT 101
  -> response: 100 rows + nextCursor = base64({"createdAt":"...","id":...})
     (the 101st row only tells us hasMore = true)

GET /transactions?accountId=7&limit=100&cursor=eyJ...
  -> WHERE account_id = 7 AND (created_at, id) < (:lastCreatedAt, :lastId)
     ORDER BY created_at DESC, id DESC LIMIT 101
Index: (account_id, created_at DESC, id DESC)
```

### Step 4: Deep dive

**Why keyset is fast**

```text
Index (account_id, created_at, id):
   ... [7, 2026-12-08 10:00, 951] [7, 2026-12-08 09:59, 950] [7, ...] ...
                                   ^ seek directly here using the cursor values,
                                     then read the next 101 entries
Cost: O(log n + page size), the same for page 1 and page 1,000,000
```

**Query (PostgreSQL row-value comparison)**

```sql
SELECT id, amount, created_at
FROM transactions
WHERE account_id = :accountId
  AND (created_at, id) < (:cursorCreatedAt, :cursorId)
ORDER BY created_at DESC, id DESC
LIMIT 101;
```

(For databases without row-value comparison: `created_at < :c OR (created_at = :c AND id < :id)`.)

Spring Data supports this with **`ScrollPosition` / `Window<T>`** (Spring Data 3.1+):

```java
Window<Txn> findFirst100ByAccountIdOrderByCreatedAtDescIdDesc(long accountId,
                                                              ScrollPosition position);
```

**Cursor format**

- Opaque, **base64-encoded JSON** of the sort keys (+ filter hash + version), optionally **signed** (HMAC) so clients can't forge it.
- Invalid or expired cursor → `400`.

**Consistency while data changes**

- New rows inserted at the top **don't shift** later pages (unlike offset): no duplicates, no skipped rows.
- Deleted rows simply disappear.

**Totals and jumping**

- Return `hasMore` instead of totals. If a UI needs an approximate total, use estimates (`pg_class.reltuples`, pre-aggregated counters) and label them approximate.
- "Jump to a date" is natural: start the cursor at that timestamp.

**Bulk export / full sync**

- For "give me everything", don't page through the API: provide **asynchronous exports** (job → file in object storage) or **change-data-capture** streams.
- Partition the table by **time** (monthly), so queries for recent data touch only recent partitions.
- Parallel export: split by ID ranges or partitions.

### Step 5: Trade-offs and bottlenecks

| Choice | Benefit | Cost |
|---|---|---|
| Keyset pagination | Constant cost per page, stable results | No random page access; cursor tied to sort order |
| No total count | Fast | UI shows "Load more" instead of page numbers |
| Signed opaque cursors | Freedom to change internals, tamper-proof | Slightly more work |
| Async export for full dumps | Protects OLTP database | Not real time |
| Composite index per sort order | Fast | Each new sort option needs an index (limit sort choices) |

### Before/after: how an answer sounds

**Before**

> "Use page and size parameters with Spring Data's Pageable."

**After**

> "Offset pagination reads and discards all earlier rows, so at billions of rows it collapses. I'd use keyset pagination on (created_at, id) with a matching composite index, return an opaque signed cursor and hasMore instead of totals, partition by time, and offer async exports for clients that need everything."

### Remember this

**Offset says "skip N rows"; keyset says "continue after this row". Only the second scales.**

### Quick self-check

Why must the cursor include `id` and not only `created_at`?

*(Answer: Many rows can share the same created_at; without a unique tie-breaker, rows with the same timestamp at a page boundary could be skipped or repeated.)*

## Q49. How would you serve old and new API versions simultaneously and safely retire the older version?

### Serving both versions

**Option A: one service, two API layers (most common)**

```text
/api/v1/orders  -> OrderControllerV1 -> V1 mapper --\
                                                    --> OrderService (one model) -> DB
/api/v2/orders  -> OrderControllerV2 -> V2 mapper --/
```

- Versions differ only in **DTOs and mapping**; the business logic is shared.
- No duplicated data or logic; bug fixes apply to both.
- Spring Framework 7 can route by version declaratively (`@GetMapping(version = "2.0")`, Q32).

**Option B: separate deployments behind the gateway**

```text
Gateway: /api/v1/** -> orders-v1 service (frozen)
         /api/v2/** -> orders-v2 service
```

Used when v2 is a rewrite. Both must work on **compatible data** (shared DB with expand/contract migrations, or synchronised stores). More operational cost.

### Rules while both exist

- v1 is **frozen**: only security and critical fixes.
- Database changes must stay **compatible with both** (add columns, don't rename/drop until v1 is gone).
- **Contract tests** for both versions run in CI.
- **Metrics per version and per client** (`api_version`, `client_id` tags).

### Retiring v1 safely

1. **Announce** the deprecation with a date (developer portal, email, changelog). Typical: 6–12 months for external clients.
2. Mark responses with `Deprecation`, `Sunset` and `Link` headers (example below).
3. **Track usage** per client; contact the remaining heavy users directly.
4. **Brownouts**: before the final date, return `410 Gone` for short windows (for example 10 minutes, then 1 hour) so forgotten clients notice while there is still time.
5. **Shut down**: return `410 Gone` with a Problem Details body pointing to the migration guide; keep that response for a while.
6. Remove v1 code, mappers, tests, gateway routes; then run the **contract** step of database migrations.

Example deprecation headers:

```http
Deprecation: @1767225600
Sunset: Wed, 30 Jun 2027 23:59:59 GMT
Link: <https://developer.shop.com/migrate-v2>; rel="deprecation"
```

(`Deprecation` header: RFC 9745; `Sunset`: RFC 8594. Spring Framework 7's API versioning can add these for deprecated versions.)

### Remember this

**Two API versions should mean two thin adapters over one domain, plus a dated, measured plan to delete one of them.**

## Q50. Design a webhook receiver that verifies the sender, handles duplicate deliveries, and supports safe retries.

### Step 1: Clarify requirements

- Provider: a payment gateway sends `payment.succeeded`, `payment.failed`, `refund.created`.
- Provider retries on non-2xx or timeouts (say up to 3 days with back-off), and may send **duplicates** and **out-of-order** events.
- We must **never** act on forged events, and never process the same event twice.
- Provider expects a response within **10 seconds**.

### Step 2: Estimate scale

- Normal: 50 events/second; peaks of 1,000/second after a provider outage (retry storm).
- **What this tells us:** the endpoint must **acknowledge fast** and process asynchronously; storage must deduplicate by event ID; processing must tolerate bursts (queue).

### Step 3: High-level design

```text
Provider --POST /webhooks/payments (raw body + signature header)--> Receiver
  1. Verify signature (HMAC over timestamp + raw body), check timestamp window
  2. INSERT webhook_event (provider, event_id UNIQUE, type, payload, RECEIVED)
       duplicate -> already stored -> respond 200 (no reprocessing)
  3. Respond 200 quickly (or 202)
Worker (async, from table/outbox or Kafka):
  4. Process event idempotently (state machine on the payment)
  5. Mark PROCESSED / FAILED (retry with back-off, dead-letter after N attempts)
Reconciliation job: query provider API for payments still PENDING (missed events)
```

### Step 4: Deep dive

**Verifying the sender**

```java
@PostMapping(path = "/webhooks/payments", consumes = "application/json")
ResponseEntity<Void> receive(@RequestHeader("X-Signature") String signature,
                             @RequestHeader("X-Timestamp") long timestamp,
                             @RequestBody byte[] rawBody) {               // RAW bytes
    verifier.verify(rawBody, timestamp, signature);                       // throws -> 401
    WebhookEvent event = parser.parse(rawBody);
    inbox.storeIfNew(event);                                              // unique event_id
    return ResponseEntity.ok().build();
}
```

```java
void verify(byte[] body, long ts, String signatureHex) {
    if (Math.abs(Instant.now().getEpochSecond() - ts) > 300) {
        // replay protection
        throw new InvalidSignatureException("timestamp outside tolerance");
    }
    Mac mac = Mac.getInstance("HmacSHA256");
    mac.init(new SecretKeySpec(secret, "HmacSHA256"));
    mac.update((ts + ".").getBytes(StandardCharsets.UTF_8));
    byte[] expected = mac.doFinal(body);
    byte[] given = HexFormat.of().parseHex(signatureHex);
    if (!MessageDigest.isEqual(expected, given)) {  // constant time
        throw new InvalidSignatureException("bad signature");
    }
}
```

- Sign over the **raw bytes**: re-serialising JSON changes whitespace and breaks the signature.
- **Constant-time comparison** (`MessageDigest.isEqual`).
- Support **two secrets** during rotation.
- Optional extra layers: provider IP allow-list, **mTLS**, or fetching the event back from the provider's API by ID ("verify by callback").

**Handling duplicates**

```sql
CREATE TABLE webhook_inbox (
    provider     VARCHAR(30)  NOT NULL,
    event_id     VARCHAR(100) NOT NULL,
    event_type   VARCHAR(60)  NOT NULL,
    payload      JSONB        NOT NULL,
    status       VARCHAR(20)  NOT NULL DEFAULT 'RECEIVED',
    attempts     INT          NOT NULL DEFAULT 0,
    received_at  TIMESTAMPTZ  NOT NULL DEFAULT now(),
    PRIMARY KEY (provider, event_id)
);
```

`INSERT ... ON CONFLICT DO NOTHING`: a duplicate delivery is stored once; the endpoint still returns `200` so the provider stops retrying.

**Safe processing and ordering**

- Apply events through a **state machine**: `payment.succeeded` on an already `REFUNDED` payment is ignored or logged; an older event (by provider timestamp or sequence) doesn't overwrite newer state.
- Processing is itself idempotent (update `WHERE status = 'PENDING'`).
- Failures: retry with back-off; after N attempts, **dead-letter** with an alert and a replay tool.

**Responses to the provider**

| Situation | Response | Provider behaviour |
|---|---|---|
| Valid, stored (new or duplicate) | `200`/`202` | Stops retrying |
| Invalid signature | `401`/`400` | May retry; alert on spikes (possible attack or wrong secret) |
| Our DB down | `503` | Provider retries later: **that is what we want** |
| Unknown event type | `200` (store and ignore) | Avoids endless retries |

### Step 5: Trade-offs and bottlenecks

| Choice | Benefit | Cost |
|---|---|---|
| Store-then-process async | Fast ack, burst tolerant, replayable | Eventual processing; need worker monitoring |
| Process synchronously | Simpler | Timeouts → provider retries → duplicates and load |
| Inbox table in the same DB | Atomic with business updates | DB load during retry storms |
| Reconciliation job | Catches lost events | Extra API calls to provider |

### Before/after: how an answer sounds

**Before**

> "We expose a POST endpoint and update the payment status when the event arrives."

**After**

> "The receiver verifies an HMAC over the timestamp and raw body with a replay window, stores the event in an inbox table keyed by event ID, and returns 200 within milliseconds. A worker processes events idempotently through the payment state machine, retries with back-off, and dead-letters failures. A reconciliation job catches anything the provider never delivered."

### Remember this

**Verify, store, acknowledge, then process. Duplicates are normal; design for them.**

### Quick self-check

Why must the signature be checked against the raw request bytes and not the parsed object?

*(Answer: The provider signed the exact bytes it sent. Parsing and re-serialising can change field order, whitespace or number formats, so the recomputed HMAC would not match, or an attacker could exploit parsing differences.)*

## Q51. How would you support large file uploads without buffering the entire file in application memory?

### The problem

A naive `@RequestBody byte[]` or `MultipartFile.getBytes()` for a 5 GB file needs 5 GB of heap per upload: a few parallel uploads cause `OutOfMemoryError`.

### Options

**1. Stream the request body directly**

```java
@PutMapping(path = "/files/{name}", consumes = MediaType.APPLICATION_OCTET_STREAM_VALUE)
ResponseEntity<Void> upload(@PathVariable String name, HttpServletRequest request)
        throws IOException {
    try (InputStream in = request.getInputStream()) {
        // copy in chunks (8 KB buffer)
        storage.store(name, in, request.getContentLengthLong());
    }
    return ResponseEntity.status(HttpStatus.CREATED).build();
}
```

The data flows from the socket to storage in small chunks; memory use stays constant.

**2. Multipart with disk spooling (Spring's default)**

```yaml
spring:
  servlet:
    multipart:
      max-file-size: 2GB
      max-request-size: 2GB
      file-size-threshold: 1MB          # above this, parts are written to a temp file
      location: /var/tmp/uploads        # make sure the disk has space
```

`MultipartFile.getInputStream()` or `transferTo(Path)` reads from the temp file, not memory. Avoid `getBytes()`.

**3. Upload directly to object storage with presigned URLs** (Q53): the bytes **never touch** the application. Best for very large files.

**4. Chunked / resumable uploads**: client splits the file into parts (S3 multipart upload, or the **tus** protocol). Each part is small; failed parts are retried alone; uploads resume after network loss.

### Other necessary controls

| Concern | Measure |
|---|---|
| Size limits at every layer | Gateway/ingress (`client_max_body_size`), Tomcat (`server.tomcat.max-swallow-size`), multipart limits |
| Timeouts | Long uploads need longer read timeouts at LB and gateway, or presigned direct upload |
| Threads | Each streaming upload holds a request thread for minutes; use virtual threads or limit concurrency |
| Integrity | Checksum (`Content-MD5`/SHA-256) verified after upload |
| Security | Validate type by **content** (magic bytes), not file name; virus scan; store outside the web root with generated names |
| Cleanup | Delete temp files and incomplete multipart uploads (S3 lifecycle rule) |

## Q52. A large upload requires lengthy processing. How would you acknowledge acceptance and let the client track processing status?

### Step 1: Clarify requirements

- Example: a merchant uploads a 2 GB CSV of 10 million products; validation and import take 20 minutes.
- Client needs: confirmation that the file was accepted, progress, final result with per-row errors.
- Processing must survive restarts and be retried safely.

### Step 2: Estimate scale

- 200 imports per day, up to 10 at the same time, each 20 minutes.
- **What this tells us:** an HTTP request can't stay open for 20 minutes (gateway timeouts ~60 s), so use the **asynchronous request-reply** pattern; processing runs in workers with persisted job state.

### Step 3: High-level design

```text
1. POST /imports  (or upload via presigned URL, then POST /imports {fileKey})
     -> store file, create job (status=QUEUED), enqueue message
     <- 202 Accepted
        Location: /imports/7f3c
        Retry-After: 10

2. Worker: QUEUED -> VALIDATING -> IMPORTING (progress 0..100%) -> COMPLETED / FAILED
     writes progress + error report to the job record

3. Client: GET /imports/7f3c  (polling with Retry-After)
     or receives a webhook / SSE / WebSocket notification on completion

4. GET /imports/7f3c/errors -> downloadable report (CSV of failed rows)
```

### Step 4: Deep dive

**Acceptance response**

```http
HTTP/1.1 202 Accepted
Location: /api/v1/imports/7f3c
Retry-After: 10
Content-Type: application/json

{"id":"7f3c","status":"QUEUED","statusUrl":"/api/v1/imports/7f3c"}
```

**Status resource**

```json
{
  "id": "7f3c",
  "status": "IMPORTING",
  "progress": { "processedRows": 4200000, "totalRows": 10000000, "percent": 42 },
  "startedAt": "2026-12-08T10:00:05Z",
  "errorsSoFar": 1312,
  "_links": {
    "self": "/api/v1/imports/7f3c",
    "cancel": "/api/v1/imports/7f3c/cancellation"
  }
}
```

When done: `"status": "COMPLETED"` with `result` and `errorReport` links. (Some APIs answer the status URL with `303 See Other` to the created resource when finished.)

**Processing reliably**

- Job state in a **database table**; work dispatched through a **queue** (Kafka, SQS, RabbitMQ) or Spring Batch.
- **Chunked processing** with checkpoints (rows 0–100k done), so a crash resumes instead of restarting (Spring Batch restartability).
- Idempotent row handling (upsert by business key) so a resumed chunk doesn't duplicate data.
- **Idempotency key** on `POST /imports` so a retried upload doesn't create two jobs.
- **Cancellation**: `POST /imports/{id}/cancellation` sets a flag the worker checks between chunks.

**Notification options**

| Option | When |
|---|---|
| Polling status URL with `Retry-After` | Simple, works everywhere |
| Webhook to the client | Server-to-server clients |
| Server-Sent Events / WebSocket | Browser UI with live progress |
| Email / in-app notification | Human users |

### Step 5: Trade-offs and bottlenecks

| Choice | Benefit | Cost |
|---|---|---|
| Async request-reply | No timeouts, scalable workers | More moving parts; client must poll or receive callbacks |
| Polling | Simple | Extra requests (use `Retry-After`, ETags) |
| Webhooks | Immediate | Client must host a secure endpoint |
| Checkpointed batch | Resumable | More design and storage |

Bottleneck: database write throughput during imports; throttle workers and run imports with lower priority than live traffic.

### Before/after: how an answer sounds

**Before**

> "The upload endpoint processes the file and returns the result."

**After**

> "The upload returns 202 with a Location for a job resource. Workers process the file in checkpointed chunks with idempotent row handling, updating progress on the job. Clients poll with Retry-After or receive a webhook, and a downloadable error report lists failed rows."

### Remember this

**If it takes longer than a request should, return 202 and give the client a resource to watch.**

### Quick self-check

A worker crashes at 60% progress. What prevents the restarted job from importing the first 60% again?

*(Answer: Checkpoints record completed chunks so processing resumes from the last one, and rows are upserted by business key, so any chunk processed twice does not create duplicates.)*

## Q53. How could presigned object-storage URLs change the design of a file-upload API?

### Meaning

A **presigned URL** is a time-limited URL, signed with the server's credentials, that lets a client `PUT` (or `GET`) **one specific object** in S3/GCS/Azure Blob **directly**, without having cloud credentials.

### New flow

```text
1. Client  --POST /uploads {fileName, size, contentType, checksum}--> API
2. API: validate (allowed type, size limit, user quota), create upload record (PENDING),
        generate presigned PUT URL for key "uploads/{uuid}" valid 15 min
   <-- {uploadId, url, headers to send}
3. Client  --PUT <presigned url> (file bytes)--> Object storage   (API not involved)
4. Storage --event (S3 ObjectCreated)--> queue --> API/worker: verify size, checksum,
        scan for viruses, mark upload READY
        (or the client calls POST /uploads/{id}/complete)
5. Client  --GET /uploads/{id}--> status READY, metadata
```

```java
PutObjectRequest put = PutObjectRequest.builder()
        .bucket("shop-uploads").key("uploads/" + uploadId)
        .contentType(req.contentType())
        .contentLength(req.size())
        .build();
PresignedPutObjectRequest presigned = presigner.presignPutObject(b -> b
        .signatureDuration(Duration.ofMinutes(15))
        .putObjectRequest(put));
return new UploadTicket(uploadId, presigned.url().toString(), presigned.signedHeaders());
```

### What changes

| Before (through the API) | With presigned URLs |
|---|---|
| App servers carry all upload bandwidth | Storage handles it; app handles only metadata |
| Long-running requests, timeouts at gateway | No long requests to the API |
| Memory/disk pressure on app | None |
| Upload size limited by gateway config | Very large files (multipart presigned URLs per part) |
| Scaling app servers for upload traffic | Scale is the cloud provider's problem |

### New responsibilities

- **Upload record and state machine** (`PENDING → UPLOADED → SCANNED → READY / REJECTED`), with cleanup of uploads that never complete.
- **Trust nothing the client says**: verify actual size, type (magic bytes) and checksum **after** upload; virus scan before making it available.
- **Short expiry** and narrow scope: one key, one method, content-type/length conditions.
- Keep the bucket **private**; downloads also via short-lived presigned `GET` URLs after authorization checks.
- **CORS** on the bucket for browser uploads.
- Encryption at rest (SSE-KMS), lifecycle rules for abandoned multipart uploads.

## Q54. JSON serialization becomes a significant part of endpoint latency. How would you investigate payload structure, object mapping, and serialization costs?

### Step 1: confirm with measurements

- **Tracing spans**: controller time vs total server time. Serialization happens **after** the controller returns, inside the return value handler.
- **Profiler** (async-profiler, JFR) on the endpoint under load: look for `ObjectMapper.writeValue`, `BeanSerializer.serialize`, and also **Hibernate proxy initialisation** or `toString` calls inside serialization.
- Measure **payload size** (`Content-Length`, compressed and uncompressed).

### Step 2: typical causes

| Cause | Sign | Fix |
|---|---|---|
| **Payload too big** | MBs of JSON; clients use 10% of it | Field selection, smaller DTOs per use case, pagination |
| **Serializing entities** with lazy associations | SQL queries **during** serialization; N+1 | Map to DTOs inside the transaction; disable Open Session in View |
| Deep or cyclic graphs | Huge output, `@JsonIgnore` workarounds | Flat DTOs |
| Expensive getters | Getter computes something on every call | Precompute in the DTO |
| New `ObjectMapper` per request | Allocation and introspection every time | Reuse the shared, thread-safe Boot `ObjectMapper` |
| Reflection-heavy custom serializers | CPU hotspot | Simplify; Afterburner/Blackbird module (Jackson 2) can help |
| Pretty printing in production | Larger payload | `spring.jackson.serialization.indent-output=false` |
| Large numbers of `BigDecimal`/date formatting | CPU in formatters | Consistent formats, avoid per-field custom formatting |
| No compression | Slow network transfer | `server.compression.enabled=true` (with `min-response-size`) |
| Building whole list in memory | GC pressure, latency spikes | Stream (`StreamingResponseBody`, NDJSON) for large exports |

### Step 3: verify the fix

- JMH micro-benchmark of serialization for a representative DTO (before/after).
- Load test of the endpoint: p50/p99 latency, CPU per request, allocation rate.
- Payload size before/after; and check **clients still receive the fields they use** (contract tests).

### Other options if JSON is fundamentally the bottleneck

- Binary formats for internal traffic (**Protobuf/gRPC**, CBOR, Smile).
- Caching serialized responses (ETag + cache) for read-heavy, rarely changing data.

## Q55. An API returns correct data but has inconsistent response times. How would you separate request processing, downstream calls, serialization, and network time when investigating?

### Break the request into measurable segments

```text
Client timer:   |<-------------------- total seen by the client -------------------->|
Network/TLS:    |-DNS/TLS/connect-|                                        |transfer-|
Gateway:                          |gw|                                 |gw|
Thread queue:                        |-wait-|
Filters/auth:                               |auth|
Controller:                                      |-logic-------|
  DB calls:                                        |db|  |db|
  HTTP calls:                                          |partner|
Serialization:                                                 |json|
```

### Where each number comes from

| Segment | Data source |
|---|---|
| Client total, DNS, connect, TLS, first byte | Client-side metrics/RUM; `curl -w "%{time_connect} %{time_appconnect} %{time_starttransfer} %{time_total}"` |
| Gateway / LB time and upstream time | Gateway access logs (`upstream_response_time` vs `request_time`) |
| Server processing | `http.server.requests` metrics (Micrometer), Tomcat access log `%D` |
| Waiting for a thread / connection | Tomcat thread pool metrics (busy threads, queue), Hikari `hikaricp.connections.pending` and acquire time |
| Downstream DB / HTTP calls | **Tracing** spans (Micrometer Tracing / OpenTelemetry) for JDBC and HTTP clients; `http.client.requests` metrics |
| Serialization | Span from controller end to response complete, or profiler |
| JVM pauses | GC logs, `jvm.gc.pause` metrics |

### Investigation steps

1. **Look at percentiles, not averages** (p50, p95, p99) and over time. "Inconsistent" usually means a long tail.
2. **Pick slow traces** (tail-based sampling or exemplars linking metrics to traces) and compare them with fast ones: which span grew?
3. **Correlate** slow periods with: GC pauses, deployments, cron jobs, traffic spikes, pool saturation, a single slow instance (look per pod), noisy neighbours (CPU throttling in containers).
4. **Check queuing**: if server time is small but gateway upstream time is large, requests wait **before** processing (thread pool exhausted, CPU throttling).
5. **Check the network**: if server time is constant but client time varies, look at payload size, compression, client network, TLS reuse, connection pooling (new TLS handshake per request).

### Common findings

| Finding | Fix |
|---|---|
| Pool waits (DB or HTTP client connections) | Right-size pools, reduce hold time, fix slow queries |
| Cold caches after deploy | Warm-up before readiness |
| GC pauses | Reduce allocation, tune heap/GC (G1/ZGC) |
| One slow downstream dependency | Timeouts, circuit breaker, caching, parallel calls |
| CPU throttling in Kubernetes | Raise CPU limits or remove limits, keep requests accurate |
| Large responses for some customers | Pagination, field selection, compression |
| Connection setup per request | Keep-alive and connection pooling in clients |

### Remember this

**Measure every segment separately, compare slow requests with fast ones, and the segment that changed is your answer.**
