# Java Interview Answers

**Category 12: Spring Security & API Security (50 Questions)**

# Questions

This set has **50 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic — security and identity fundamentals

**Q1.** What is Spring Security, and what problems does it solve?

**Q2.** What is the difference between authentication and authorization?

**Q3.** How does resource-level authorization differ from simply checking whether a user is authenticated?

**Q4.** What is role-based access control, and how do roles relate to permissions?

**Q5.** How does session-based authentication differ from token-based authentication?

**Q6.** What is a JWT, and what information does each of its components contain?

**Q7.** How do JWT and OAuth 2.0 differ in purpose? How can they be used together?

**Q8.** How does OAuth 2.0 differ from OAuth 1.0?

**Q9.** What is the difference between an access token and a refresh token?

**Q10.** How do JWT access tokens differ from opaque access tokens?

**Q11.** What is Single Sign-On, and how does it work at a high level?

**Q12.** What is SAML, and how does its role compare with OAuth 2.0 and JWT?

**Q13.** How do hashing, encryption, and decryption differ?

**Q14.** How should user passwords be stored? What properties would you look for in a password-hashing mechanism?

**Q15.** What is RSA, and where can it be used in application security?

## Intermediate — Spring Security implementation and token flows

**Q16.** Explain how an HTTP request passes through the Spring Security filter chain.

**Q17.** What are the responsibilities of `AuthenticationManager` and `AuthenticationProvider`?

**Q18.** What information does Spring Security’s `Authentication` object contain?

**Q19.** What is the role of `SecurityContext`, and how does application code access the current authenticated user?

**Q20.** Walk through a JWT-based authentication flow, from credential submission to accessing a protected endpoint.

**Q21.** How does a resource server validate a JWT before accepting it?

**Q22.** What is token introspection, and when would you use it instead of local token validation?

**Q23.** Explain the OAuth 2.0 Authorization Code flow from beginning to end.

**Q24.** What happens at the authorization server’s `/authorize` endpoint?

**Q25.** What happens at its `/token` endpoint?

**Q26.** How would you implement role-based access control in Spring Security?

**Q27.** What is method-level security, and how would you enable and apply it?

**Q28.** How do `@PreAuthorize` and `@PostAuthorize` differ?

**Q29.** What is CSRF, and how would you configure protection for an application’s authentication model?

**Q30.** How would you manage session expiration and concurrent user sessions?

**Q31.** How would you manage access-token expiration and refresh without generating a new token for every API call?

**Q32.** Where would you store tokens in your application architecture, and what risks would influence that decision?

**Q33.** How would you protect health-check and Actuator endpoints while keeping them accessible to authorized monitoring systems?

**Q34.** Where should authentication happen in a microservices architecture, and what should individual services still verify?

**Q35.** Explain an OAuth 2.0 service-to-service interaction, including token acquisition and presentation to the receiving service.

## Advanced — authorization design, scale, and troubleshooting

**Q36.** How would you design authorization when permissions can change without redeploying the application?

**Q37.** Two customers are both authenticated. How would you prevent one from accessing or modifying the other’s data?

**Q38.** How would you secure service-to-service communication using OAuth 2.0 tokens, JWT validation, or mTLS? What does each mechanism establish?

**Q39.** What does zero trust mean for communication between internal services?

**Q40.** How would you optimize token validation in high-traffic microservices without weakening validation?

**Q41.** How would you design an authentication system that remains scalable and available under heavy traffic?

**Q42.** A secured API starts rejecting tokens that clients believe are valid. What would you investigate?

**Q43.** Users experience frequent token-expiration failures. How would you investigate token lifetimes, clock differences, and refresh behavior?

**Q44.** Authentication succeeds, but authorization fails only on certain application instances. What would you compare?

**Q45.** An API receives apparently valid requests from an unexpected client. How would you investigate the caller’s identity, credentials, and granted access?

**Q46.** How would you manage client secrets and other credentials across development, testing, and production?

**Q47.** How would you store user identity information and protect credentials when deploying on AWS?

**Q48.** A secret appears in application logs. What immediate containment and recovery steps would you take?

**Q49.** How would you prevent credentials, tokens, and sensitive user information from leaking through logs or error responses?

**Q50.** Describe your project’s complete authentication and authorization design. Explain its trust boundaries, token or session lifecycle, permission checks, and handling of failures.

---

# Part 1: Basic — Security and Identity Fundamentals

Versions used in this file: **Spring Security 6.x** (Spring Boot 3.x) and **Spring Security 7.x** (Spring Boot 4.x). Code uses the lambda DSL with `authorizeHttpRequests` and `requestMatchers`, which is required in Spring Security 7. Older APIs (`WebSecurityConfigurerAdapter`, `antMatchers`, `@EnableGlobalMethodSecurity`) are mentioned only for migration context.

## Q1. What is Spring Security, and what problems does it solve?

### The idea in one line

Spring Security is a framework that **protects Java applications**: it decides **who** the caller is (authentication), **what** they may do (authorization), and defends against common **web attacks**, all through a configurable chain of servlet filters and method-level checks.

### Problems it solves

| Problem | What Spring Security provides |
|---|---|
| Identifying users | Form login, HTTP Basic, OAuth 2.0 / OpenID Connect login, SAML 2.0, JWT and opaque bearer tokens, X.509 / mTLS, passkeys (WebAuthn, Security 6.4+) |
| Controlling access | URL rules (`authorizeHttpRequests`), method rules (`@PreAuthorize`), domain object checks |
| Storing passwords safely | `PasswordEncoder` (bcrypt, Argon2, scrypt, PBKDF2) with upgrade support |
| Web attacks | CSRF protection, session fixation protection, secure headers (HSTS, X-Frame-Options, CSP, X-Content-Type-Options), CORS integration |
| Sessions | Session creation policy, timeouts, concurrent session limits |
| Acting as OAuth client | Obtaining and refreshing tokens to call other APIs |
| Building an authorization server | Spring Authorization Server (part of Spring Security from version 7) |
| Security context across code | `SecurityContextHolder`, propagation to async tasks |
| Testing | `@WithMockUser`, `jwt()` and `oidcLogin()` request post-processors |

### Smallest useful configuration (resource server)

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
class SecurityConfig {

    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health/**").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/products/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()))
            .sessionManagement(s ->
                    s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .csrf(csrf -> csrf.disable());          // OK only for stateless token APIs
        return http.build();
    }
}
```

### Important point

Adding `spring-boot-starter-security` alone **secures everything by default** (every endpoint requires login, a generated password is printed). This "secure by default" behaviour is intentional: you open things up explicitly.

## Q2. What is the difference between authentication and authorization?

| | Authentication (AuthN) | Authorization (AuthZ) |
|---|---|---|
| Question | **Who are you?** | **What are you allowed to do?** |
| Happens | First | After authentication |
| Inputs | Credentials: password, token, certificate, passkey | Identity + roles/scopes/attributes + the resource and action |
| Failure | `401 Unauthorized` | `403 Forbidden` |
| Spring Security pieces | `AuthenticationManager`, `AuthenticationProvider`, `Authentication` object | `AuthorizationManager`, `authorizeHttpRequests`, `@PreAuthorize` |
| Example | Asha logs in with password + OTP | Asha may view her own orders but not refund them |

### Example in one request

```text
GET /api/orders/42   Authorization: Bearer eyJ...
  1. Authentication: is the token valid? Signature, expiry, issuer
                     -> user = asha, scope = orders.read
  2. Authorization:  is asha allowed to read order 42?
       URL rule:     /api/orders/** requires scope orders.read      -> yes
       Object rule:  order 42 belongs to asha                       -> yes
  3. Controller runs
```

A useful memory trick: **authentication is the ID card at the building entrance; authorization is the key card that opens only certain rooms.**

## Q3. How does resource-level authorization differ from simply checking whether a user is authenticated?

### Three levels of checks

| Level | Question | Example |
|---|---|---|
| **Authenticated** | Is the caller logged in at all? | `anyRequest().authenticated()` |
| **Function-level (role/permission)** | May this kind of user call this operation? | Only `SUPPORT` role can call `POST /refunds` |
| **Resource-level (object-level)** | May **this** user act on **this particular** object? | Customer 7 may read order 42 **only if order 42 belongs to customer 7** |

### Why authentication alone is dangerous

```http
GET /api/orders/1001      Authorization: Bearer <token of customer 7>
```

If the code only checks "authenticated", customer 7 can change the number and read **every customer's orders**. This is **Broken Object Level Authorization (BOLA / IDOR)**, number 1 on the **OWASP API Security Top 10**.

### Implementing resource-level checks

**1. Ownership in the query (most robust)**

```java
@Transactional(readOnly = true)
public OrderDto get(long orderId, String customerId) {
    return repo.findByIdAndCustomerId(orderId, customerId)      // not just findById
               .map(OrderDto::from)
               // 404, hides existence
               .orElseThrow(() -> new OrderNotFoundException(orderId));
}
```

**2. Method security with a bean check**

```java
@PreAuthorize("@orderAccess.canRead(#orderId, authentication)")
public OrderDto get(long orderId) { ... }

@Component("orderAccess")
class OrderAccess {
    boolean canRead(long orderId, Authentication auth) {
        return repo.existsByIdAndCustomerId(orderId, auth.getName())
            || auth.getAuthorities().contains(new SimpleGrantedAuthority("ROLE_SUPPORT"));
    }
}
```

**3. Post-check the returned object**: `@PostAuthorize("returnObject.customerId == authentication.name")` (Q28).

### Good practices

- Return **404** rather than 403 for objects the caller may not see, so IDs can't be probed.
- Prefer **non-guessable IDs** (UUIDs) as defence in depth, not as the only control.
- Test with **two users**: user B must not access user A's resources (automated tests for every endpoint).

## Q4. What is role-based access control, and how do roles relate to permissions?

### Meaning

**RBAC**: users are assigned **roles**, and roles are granted **permissions**. Access decisions check permissions (or roles), never individual users.

```text
Users            Roles                 Permissions
asha    ----->   CUSTOMER     ----->   order:read:own, order:create
ravi    ----->   SUPPORT      ----->   order:read:any, refund:create (<= 5,000)
meera   ----->   ADMIN        ----->   user:manage, refund:create, report:view
               (roles can inherit: ADMIN includes SUPPORT)
```

### Roles vs permissions

| | Role | Permission (authority) |
|---|---|---|
| Granularity | Coarse: a **job function** | Fine: a single **action on a resource type** |
| Changes | Rarely | When features are added |
| Code should check | Avoid where possible | **Prefer**: code asks "can do X?", not "is a manager?" |

Checking permissions in code means that when the business decides "support agents may now also cancel orders", you change the **role-to-permission mapping** (data), not code.

### In Spring Security

- Both are `GrantedAuthority` strings. By convention roles have the prefix **`ROLE_`**: `hasRole("ADMIN")` checks the authority `ROLE_ADMIN`; `hasAuthority("order:read")` checks exactly that string.
- JWT scopes become authorities with prefix `SCOPE_` by default (`hasAuthority("SCOPE_orders.read")`).
- Role hierarchy:

```java
@Bean
static RoleHierarchy roleHierarchy() {
    return RoleHierarchyImpl.fromHierarchy("""
            ROLE_ADMIN > ROLE_SUPPORT
            ROLE_SUPPORT > ROLE_CUSTOMER
            """);
}
```

### Limits of RBAC

RBAC can't express "only during business hours", "only for their own region", "refunds under 5,000". For those, combine with **attribute-based (ABAC)** or **relationship-based (ReBAC)** rules (Q36).

## Q5. How does session-based authentication differ from token-based authentication?

### Session-based

```text
1. POST /login (username, password)
2. Server creates a session (stored in memory/Redis/DB)
   and returns Set-Cookie: SESSION=abc; HttpOnly; Secure
3. Browser sends Cookie: SESSION=abc on every request
4. Server looks up session abc -> user, roles
5. Logout: server deletes the session -> immediately invalid
```

### Token-based (bearer tokens, e.g. JWT)

```text
1. Client obtains an access token from an authorization server (OAuth 2.0 / OIDC)
2. Client sends Authorization: Bearer eyJ... on every request
3. Server validates the token itself (signature, expiry) - no server-side lookup for JWTs
4. Token expires after N minutes; refresh token gets a new one
```

### Comparison

| Point | Session (cookie) | Token (bearer JWT) |
|---|---|---|
| State on server | **Yes** (session store) | **No** for self-contained JWTs |
| Scaling across instances | Needs sticky sessions or shared store (Spring Session + Redis) | Any instance can validate |
| Revocation | **Immediate** (delete session) | Hard: valid until expiry (short lifetimes, denylist, introspection) |
| Client types | Best for **browsers** (same site) | Mobile apps, SPAs via BFF, service-to-service, third parties |
| CSRF risk | **Yes** (cookies sent automatically) → need CSRF protection | No for headers (but XSS can steal tokens stored in JS) |
| Cross-domain / APIs | Cookies limited by domain | Works across domains and services |
| Size per request | Small cookie | Larger header (JWT can be 1–2 KB) |

### Common modern architecture

- **Browser apps**: session cookie between browser and a **Backend-for-Frontend (BFF)**; the BFF holds OAuth tokens server-side and calls APIs with them.
- **APIs and services**: bearer tokens (JWT) validated by each resource server.

## Q6. What is a JWT, and what information does each of its components contain?

### Meaning

A **JSON Web Token** is a compact, URL-safe string carrying **claims** (statements about a subject), **digitally signed** so the receiver can verify who issued it and that it wasn't changed.

```text
eyJhbGciOiJSUzI1NiIsImtpZCI6ImsxIn0 . eyJpc3MiOiJodHRwczovL2F1dGgu... . kWbQx3...
          HEADER (Base64URL)                     PAYLOAD (Base64URL)          SIGNATURE
```

### The three parts

**1. Header**: how it was signed

```json
{ "alg": "RS256", "typ": "JWT", "kid": "2026-12-key-1" }
```

- `alg`: signing algorithm (RS256, ES256, EdDSA; HS256 for shared secrets).
- `kid`: key ID, so the receiver picks the right public key from the issuer's **JWKS**.

**2. Payload**: the claims

```json
{
  "iss": "https://auth.shop.com",
  "sub": "user-7f3c",
  "aud": "orders-api",
  "exp": 1765190400,
  "iat": 1765189500,
  "nbf": 1765189500,
  "jti": "a1b2c3",
  "scope": "orders.read orders.write",
  "tenant": "acme"
}
```

| Claim | Meaning |
|---|---|
| `iss` | Issuer (who created it) |
| `sub` | Subject (the user or client ID) |
| `aud` | Audience (which API it is meant for) |
| `exp`, `nbf`, `iat` | Expiry, not-before, issued-at (seconds since epoch) |
| `jti` | Unique token ID (for replay detection or denylists) |
| Custom | `scope`, roles, tenant, etc. |

**3. Signature**

```text
signature = Sign( base64url(header) + "." + base64url(payload), privateKey )
```

The receiver recomputes/verifies with the **public key**. Any change to header or payload breaks the signature.

### Important facts

- The payload is **encoded, not encrypted**: anyone can read it (paste into a decoder). **Never put secrets or sensitive personal data in a JWT.** (JWE is the encrypted variant, rarely needed.)
- Validation must check **signature, `alg` against an allow-list, `exp`/`nbf`, `iss`, `aud`** (Q21).
- JWTs are hard to revoke: keep access tokens **short-lived** (5–15 minutes).

## Q7. How do JWT and OAuth 2.0 differ in purpose? How can they be used together?

| | JWT | OAuth 2.0 |
|---|---|---|
| What it is | A **token format** (RFC 7519) | An **authorization framework / protocol** (RFC 6749) |
| Answers | "How do I package and sign claims?" | "How does a client get **delegated access** to an API on behalf of a user (or itself)?" |
| Defines | Structure, signing, claims | Roles (resource owner, client, authorization server, resource server), **grant flows**, token endpoint, scopes |
| Token format | Is one | **Doesn't mandate** one: tokens can be JWTs or opaque strings |

### Used together

```text
1. Client app uses OAuth 2.0 Authorization Code + PKCE to get tokens
   from the authorization server
2. The authorization server issues an ACCESS TOKEN in JWT format (RFC 9068 profile)
3. Client calls the API with Authorization: Bearer <JWT>
4. API (resource server) validates the JWT locally using the issuer's public keys
```

And **OpenID Connect (OIDC)** adds an **ID token** (always a JWT) on top of OAuth 2.0, telling the client **who the user is** (authentication), while the access token is for calling APIs (authorization).

### Common confusion

- "We use JWT for authentication" usually means "we issue our own signed tokens after login". That works, but you then reinvent parts of OAuth/OIDC (refresh, revocation, key rotation). For most systems, a standard identity provider (Keycloak, Okta, Entra ID, Cognito, Spring Authorization Server) is safer.

## Q8. How does OAuth 2.0 differ from OAuth 1.0?

| Point | OAuth 1.0 / 1.0a (2010, RFC 5849) | OAuth 2.0 (2012, RFC 6749) |
|---|---|---|
| Request security | **Each request is signed** by the client (HMAC-SHA1 / RSA) with nonce and timestamp | **Bearer tokens** over **TLS**; no per-request signature |
| Complexity for clients | High (signature base strings, canonicalisation) | Much simpler |
| Client types | Mainly server-side web apps | Web apps, SPAs, mobile, devices, server-to-server (**multiple grant types**) |
| Roles | Server combined | Clear separation: **authorization server** and **resource server** |
| Token lifetime | Long-lived tokens | **Short-lived access tokens + refresh tokens** |
| Scopes | Not standardised | Scopes built in |
| Compatibility | — | **Not backward compatible** with 1.0 |
| Extensions | Few | Many: PKCE, token introspection, revocation, JWT access tokens, device flow, token exchange, mTLS-bound tokens, DPoP |

### The trade-off OAuth 2.0 made

Removing request signatures made it easy to use but means **a stolen bearer token can be used by anyone** until it expires. Mitigations: TLS everywhere, short token lifetimes, and **sender-constrained tokens** (mTLS-bound tokens RFC 8705, or DPoP RFC 9449).

### OAuth 2.1 (consolidation, in draft)

Collects best practices: **PKCE required** for all authorization code flows, **implicit grant and password grant removed**, exact redirect URI matching, refresh token rotation or sender-constraining for public clients. Modern implementations already follow these rules.

## Q9. What is the difference between an access token and a refresh token?

| | Access token | Refresh token |
|---|---|---|
| Purpose | Presented to **APIs (resource servers)** to access resources | Presented **only to the authorization server** to get a new access token |
| Lifetime | **Short**: 5–15 minutes typical | **Longer**: hours to days; often with an absolute maximum |
| Sent to | Every API call (`Authorization: Bearer ...`) | Only the token endpoint (`grant_type=refresh_token`) |
| Format | Often JWT (validated locally) | Usually **opaque**, stored server-side by the authorization server |
| Revocation | Hard (JWT valid until expiry) | **Can be revoked** at the authorization server |
| If stolen | Limited damage window | Serious: attacker can mint access tokens, so protect it strongly |

### Refresh flow

```http
POST /oauth2/token
Content-Type: application/x-www-form-urlencoded
Authorization: Basic <client credentials>         (confidential clients)

grant_type=refresh_token&refresh_token=8xLOxBtZp8...
```

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiJ9...",
  "token_type": "Bearer",
  "expires_in": 600,
  "refresh_token": "Q2s1c3p0...",          // NEW refresh token (rotation)
  "scope": "orders.read"
}
```

### Why two tokens

Short-lived access tokens **limit the damage** of a leak and let permission changes take effect quickly, while the refresh token avoids making the user log in again every 10 minutes.

### Protecting refresh tokens

- **Rotation**: each use returns a new refresh token and invalidates the old one. If an old one is reused, **revoke the whole token family** (theft detected).
- Store server-side (BFF) for browser apps; secure storage (Keychain/Keystore) for mobile.
- Bind to the client (client authentication, DPoP or mTLS).
- Absolute session lifetime and idle timeout.

## Q10. How do JWT access tokens differ from opaque access tokens?

| Point | JWT (self-contained) | Opaque (reference) token |
|---|---|---|
| Looks like | `eyJhbGciOi...` with readable claims | Random string `8f3a9c...` with no meaning |
| Validation | **Locally**: verify signature with the issuer's public key, check claims | **Introspection**: call the authorization server (RFC 7662) or look up a shared store |
| Latency | Very low (no network call after keys are cached) | A network call per request (or per cache period) |
| Availability | APIs keep working briefly even if the auth server is down | Depends on the auth server (or cache) |
| Revocation | Not immediate (valid until `exp`) | **Immediate**: auth server says `active: false` |
| Information exposure | Claims visible to anyone holding it | Nothing visible to the client |
| Size | Larger (hundreds of bytes to KBs) | Small |

### Spring Security configuration

```yaml
# JWT
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.shop.com
          audiences: orders-api
```

```yaml
# Opaque
spring:
  security:
    oauth2:
      resourceserver:
        opaquetoken:
          introspection-uri: https://auth.shop.com/oauth2/introspect
          client-id: orders-api
          client-secret: ${INTROSPECTION_SECRET}
```

### Choosing

- **JWT**: high-traffic internal APIs, many services, where short expiry is acceptable.
- **Opaque**: tokens given to third parties or browsers where you don't want claims visible, or where immediate revocation matters (high-risk operations).
- **Hybrid**: opaque at the edge; the gateway introspects and exchanges it for a short-lived internal JWT ("phantom token" pattern).

## Q11. What is Single Sign-On, and how does it work at a high level?

### Meaning

**SSO**: a user logs in **once** with a central **identity provider (IdP)** and can then use **many applications** without logging in again.

### High-level flow (OpenID Connect)

```text
1. User opens app A (Payroll). Not logged in.
2. App A redirects the browser to the IdP:  /authorize?client_id=payroll&...
3. IdP: no IdP session yet -> shows login (password + MFA)
   -> creates an IdP SESSION (cookie on idp.com)
4. IdP redirects back to app A with an authorization code
   -> app A exchanges it for an ID token
5. App A creates its own session for the user.

6. Later the user opens app B (Expenses). Not logged in to B.
7. App B redirects to the IdP.
8. IdP sees its session cookie -> NO login prompt -> immediately redirects back with a code
9. App B creates its session. The user feels "already logged in".
```

The trick is the **IdP's own session cookie**: each application still has its own session, but the IdP can skip the login screen.

### Benefits and responsibilities

| Benefit | Responsibility |
|---|---|
| One strong login (MFA) for everything | IdP becomes critical infrastructure: high availability |
| Central user management and offboarding | **Single logout**: logging out of one app should end the IdP session (OIDC RP-initiated logout, back-channel logout) |
| Fewer passwords, less phishing surface | Session lifetimes must be aligned |
| Audit in one place | Protect the IdP heavily (admin access, monitoring) |

### Protocols

- **OpenID Connect** (on OAuth 2.0): modern web and mobile.
- **SAML 2.0**: enterprise and older systems (Q12).
- In Spring: `spring-boot-starter-oauth2-client` with `.oauth2Login()`, or `spring-security-saml2-service-provider` with `.saml2Login()`.

## Q12. What is SAML, and how does its role compare with OAuth 2.0 and JWT?

### SAML 2.0

**Security Assertion Markup Language**: an XML-based standard (2005) for exchanging **authentication and attribute assertions** between an **Identity Provider** and a **Service Provider**, mainly for **enterprise browser SSO**.

```text
User -> SP (app) -> redirect with AuthnRequest -> IdP (login)
IdP -> browser POSTs a signed XML <Assertion> to the SP's ACS URL
SP validates the XML signature, reads NameID and attributes -> creates a session
```

### Comparison

| | SAML 2.0 | OAuth 2.0 | OpenID Connect | JWT |
|---|---|---|---|---|
| Type | Protocol + assertion format | Authorization **framework** | Authentication layer on OAuth 2.0 | Token **format** |
| Main purpose | **Authentication / SSO** for web apps | **Delegated API access** | **Authentication / SSO** + API access | Carry signed claims |
| Format | XML | Any token format | JSON, ID token = JWT | JSON |
| Typical clients | Browser-based enterprise apps | Web, mobile, SPA, services | Web, mobile, SPA | Used by OAuth/OIDC and others |
| Mobile / API friendly | Poor | Good | Good | Good |
| Complexity | XML signatures, certificate exchange via metadata | Moderate | Moderate | Simple |

### How they fit together

- A company IdP (ADFS, Okta, Entra ID) speaks **SAML** to older SaaS apps and **OIDC** to newer ones.
- Your API never receives a SAML assertion directly; after SAML login, the app creates a session, or a gateway exchanges it for OAuth tokens.
- **JWT** is just the envelope OIDC and many OAuth servers use.

## Q13. How do hashing, encryption, and decryption differ?

| | Hashing | Encryption | Decryption |
|---|---|---|---|
| Direction | **One-way**: cannot get the input back | **Two-way**: plaintext → ciphertext with a key | Ciphertext → plaintext with the (right) key |
| Key | None (salt/pepper for passwords; HMAC uses a key) | Required | Required |
| Output | Fixed size digest | Size similar to input | Original data |
| Purpose | **Integrity**, password storage, fingerprints, deduplication | **Confidentiality** | Reading protected data |
| Examples | SHA-256, SHA-3; for passwords: **bcrypt, Argon2id, scrypt, PBKDF2** | AES-GCM (symmetric), RSA-OAEP / ECIES (asymmetric) | Same algorithms |

### Examples

```java
// Hashing: integrity check of a file
byte[] digest = MessageDigest.getInstance("SHA-256").digest(fileBytes);

// Encryption: AES-GCM (authenticated encryption)
SecretKey key = ...;                                    // from KMS / keystore
byte[] iv = new byte[12];
new SecureRandom().nextBytes(iv);
Cipher cipher = Cipher.getInstance("AES/GCM/NoPadding");
cipher.init(Cipher.ENCRYPT_MODE, key, new GCMParameterSpec(128, iv));
byte[] ciphertext = cipher.doFinal(plainBytes);         // store iv + ciphertext

// Decryption
cipher.init(Cipher.DECRYPT_MODE, key, new GCMParameterSpec(128, iv));
byte[] plain = cipher.doFinal(ciphertext);              // fails if data was modified
```

### Choosing correctly

| Need | Use |
|---|---|
| Store user passwords | **Password hashing** (slow, salted): Argon2id or bcrypt. Never encryption, never plain SHA-256 |
| Store a card number or national ID that must be read later | **Encryption** (AES-GCM) with keys in a KMS; or **tokenization** |
| Verify a message wasn't changed, with a shared secret | **HMAC-SHA256** (webhooks) |
| Prove who signed something | **Digital signature** (RSA/ECDSA): sign with private key, verify with public key |
| Look up encrypted data by value | Store a **keyed hash (HMAC)** of the value as a search index |

Spring Security Crypto provides `PasswordEncoder` implementations and `Encryptors` utilities.

## Q14. How should user passwords be stored? What properties would you look for in a password-hashing mechanism?

### Rule

**Never store passwords in plain text or with reversible encryption.** Store a **slow, salted, adaptive hash**, and compare by hashing the login attempt.

### Properties of a good password hash

| Property | Why |
|---|---|
| **Unique random salt per password** | Same password → different hashes; defeats rainbow tables |
| **Deliberately slow / tunable cost** | Each guess costs time, slowing brute force on stolen hashes |
| **Memory-hard** (Argon2id, scrypt) | Makes GPU/ASIC cracking expensive |
| **Adaptive** | Cost can be raised as hardware gets faster |
| Well-reviewed, standard algorithm | No home-made schemes |
| Constant-time comparison | No timing leaks |

### Recommended algorithms (OWASP guidance)

| Algorithm | Example parameters |
|---|---|
| **Argon2id** (first choice) | m = 19 MiB, t = 2 iterations, p = 1 (or stronger) |
| **scrypt** | N = 2^17, r = 8, p = 1 |
| **bcrypt** | Cost factor ≥ 10 (12 is common); note the 72-byte input limit |
| **PBKDF2-HMAC-SHA256** | 600,000 iterations (when FIPS compliance is required) |

Tune so one hash takes roughly **a few hundred milliseconds** on your servers.

### In Spring Security

```java
@Bean
PasswordEncoder passwordEncoder() {
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();
}
```

The **`DelegatingPasswordEncoder`** stores the algorithm with the hash:

```text
{bcrypt}$2a$12$Vg7s0aT3gq8kP...      (current default for new passwords)
{argon2@SpringSecurity_v5_8}$argon2id$v=19$m=16384,t=2,p=1$...
{noop}password                        (tests only)
```

So you can **migrate algorithms gradually**: old hashes still verify, and `UserDetailsPasswordService` re-hashes with the new algorithm on the user's next successful login.

### Beyond hashing

- Check new passwords against **breached password lists** (Spring Security 6.3+ `CompromisedPasswordChecker` with the HaveIBeenPwned range API).
- Rate-limit and lock out after repeated failures; add **MFA**; consider **passkeys** to remove passwords entirely.
- An optional **pepper** (secret key in a KMS/HSM combined via HMAC) protects hashes if only the database leaks.

## Q15. What is RSA, and where can it be used in application security?

### Meaning

**RSA** (Rivest–Shamir–Adleman, 1977) is an **asymmetric** algorithm: a **key pair** with a **public key** (shared freely) and a **private key** (kept secret). Its security rests on the difficulty of factoring the product of two large primes.

| Operation | Key used | Purpose |
|---|---|---|
| **Encrypt** | Recipient's **public** key | Only the private-key holder can decrypt (confidentiality) |
| **Sign** | Signer's **private** key | Anyone with the public key can verify the signer and integrity |

### Where it is used

| Use | Example |
|---|---|
| **JWT signing** (RS256, PS256) | Authorization server signs with the private key; APIs verify with public keys from JWKS. Services **can't forge** tokens because they never hold the private key |
| **TLS certificates** | Server proves it owns the certificate's private key; certificates signed by CAs |
| **mTLS client certificates** | Services/partners authenticate with their key pairs |
| **Encrypting small secrets / key wrapping** | Encrypt an AES key with RSA-OAEP (hybrid encryption); RSA is too slow for bulk data |
| **Code and artifact signing** | Signed JARs, container images, Git commits |
| **SAML / XML signatures** | IdP signs assertions |
| **SSH keys** | Server and user authentication |

### RSA vs symmetric (HS256) for JWTs

| HS256 (shared secret) | RS256/ES256 (key pair) |
|---|---|
| Every service that verifies tokens **can also create** them | Only the issuer can create; verifiers hold only public keys |
| Secret must be distributed to all services | Public keys published at a JWKS URL |
| OK for a single service | **Preferred** for many services |

### Practical notes

- Use **2048-bit** keys minimum (3072+ for long-term). **ECDSA (ES256) or Ed25519** give equal security with smaller keys and faster signing.
- Use **RSA-OAEP** for encryption and **RSA-PSS** or PKCS#1 v1.5 (still common in JWT RS256) for signatures; never "textbook" RSA.
- Store private keys in a **KMS/HSM** or keystore, rotate them (publish new `kid` in JWKS before switching).
- Quantum computers would break RSA; **post-quantum** algorithms (ML-KEM, ML-DSA) are being introduced (Java 24 added ML-KEM and ML-DSA support).

# Part 2: Intermediate — Spring Security Implementation and Token Flows

## Q16. Explain how an HTTP request passes through the Spring Security filter chain.

### The structure

```text
Servlet container filter chain
  ... other filters ...
  DelegatingFilterProxy ("springSecurityFilterChain")  <- servlet filter, bridge to Spring
     |
  FilterChainProxy                                         <- Spring bean
     | picks the FIRST SecurityFilterChain whose securityMatcher matches the request
     |   chain 1: /actuator/**  (basic auth, ops role)
     |   chain 2: /api/**       (JWT resource server)     <- chosen for /api/orders
     |   chain 3: /**           (form/OIDC login, sessions)
     |
  Filters of that chain, in a fixed order (typical subset):
     DisableEncodeUrlFilter
     WebAsyncManagerIntegrationFilter
     SecurityContextHolderFilter      loads SecurityContext (e.g. from session)
     HeaderWriterFilter               security headers (HSTS, X-Frame-Options...)
     CorsFilter                       CORS, handles preflight
     CsrfFilter                       CSRF token check for state-changing requests
     LogoutFilter
     OAuth2AuthorizationRequestRedirectFilter / OAuth2LoginAuthenticationFilter
     BearerTokenAuthenticationFilter  reads "Authorization: Bearer", authenticates
     UsernamePasswordAuthenticationFilter / BasicAuthenticationFilter
     RequestCacheAwareFilter
     SecurityContextHolderAwareRequestFilter
     AnonymousAuthenticationFilter    sets an anonymous Authentication if none
     SessionManagementFilter
     ExceptionTranslationFilter       turns security exceptions into 401/403 responses
     AuthorizationFilter              checks authorizeHttpRequests rules (last)
     |
  DispatcherServlet -> controller (method security may apply again)
```

### What happens for `GET /api/orders` with a bearer token

1. `FilterChainProxy` selects the `/api/**` chain.
2. `BearerTokenAuthenticationFilter` extracts the token → `AuthenticationManager` → `JwtAuthenticationProvider` validates it → `JwtAuthenticationToken` stored in the `SecurityContext`.
3. `AuthorizationFilter` evaluates rules (`hasAuthority("SCOPE_orders.read")`).
4. If denied: `AccessDeniedException` → `ExceptionTranslationFilter` → `AccessDeniedHandler` → `403`. If not authenticated: `AuthenticationEntryPoint` → `401` with `WWW-Authenticate: Bearer`.
5. If allowed: request continues to the `DispatcherServlet`.
6. After the request, the security context is cleared from the thread.

### Multiple chains

```java
@Bean @Order(1)
SecurityFilterChain actuator(HttpSecurity http) throws Exception {
    http.securityMatcher(EndpointRequest.toAnyEndpoint())
        .authorizeHttpRequests(a -> a.anyRequest().hasRole("OPS"))
        .httpBasic(Customizer.withDefaults());
    return http.build();
}

@Bean @Order(2)
SecurityFilterChain api(HttpSecurity http) throws Exception {
    http.securityMatcher("/api/**")
        .authorizeHttpRequests(a -> a.anyRequest().authenticated())
        .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()));
    return http.build();
}
```

### Debugging

- Startup log lists each chain and its filters.
- `logging.level.org.springframework.security=TRACE` shows every filter invoked and the authorization decision.
- `@EnableWebSecurity(debug = true)` prints request details (development only).

## Q17. What are the responsibilities of `AuthenticationManager` and `AuthenticationProvider`?

### Roles

| Component | Responsibility |
|---|---|
| **`AuthenticationManager`** | Single entry point: `Authentication authenticate(Authentication request)`. Receives an **unauthenticated** token (credentials) and returns an **authenticated** one or throws `AuthenticationException` |
| **`ProviderManager`** | The usual implementation: holds a **list of `AuthenticationProvider`s** and asks each one that `supports()` the token type; can have a **parent** manager |
| **`AuthenticationProvider`** | Knows **one way** to authenticate: `DaoAuthenticationProvider` (username/password via `UserDetailsService` + `PasswordEncoder`), `JwtAuthenticationProvider`, `OpaqueTokenAuthenticationProvider`, LDAP, X.509 |

```text
UsernamePasswordAuthenticationFilter
   -> new UsernamePasswordAuthenticationToken("asha", "secret")   (unauthenticated)
   -> AuthenticationManager (ProviderManager)
        -> DaoAuthenticationProvider.supports(UsernamePassword...) = true
             -> UserDetailsService.loadUserByUsername("asha")
             -> PasswordEncoder.matches("secret", "{bcrypt}$2a$...")
             -> check account locked/disabled/expired
        <- UsernamePasswordAuthenticationToken(principal=UserDetails,
                                               authorities=[ROLE_CUSTOMER])
   -> stored in SecurityContext
```

### Custom provider example: API key authentication

```java
public final class ApiKeyAuthentication extends AbstractAuthenticationToken {
    private final String apiKey;
    private final String clientId;

    private ApiKeyAuthentication(String apiKey, String clientId,
                                 Collection<? extends GrantedAuthority> authorities,
                                 boolean authenticated) {
        super(authorities);
        this.apiKey = apiKey;
        this.clientId = clientId;
        setAuthenticated(authenticated);
    }
    static ApiKeyAuthentication unauthenticated(String key) {
        return new ApiKeyAuthentication(key, null, List.of(), false);
    }
    static ApiKeyAuthentication authenticated(String clientId,
                                              Collection<GrantedAuthority> authorities) {
        return new ApiKeyAuthentication(null, clientId, authorities, true);
    }
    @Override public Object getCredentials() { return apiKey; }
    @Override public Object getPrincipal() { return clientId; }
}

@Component
class ApiKeyAuthenticationProvider implements AuthenticationProvider {
    private final ApiClientRepository clients;

    ApiKeyAuthenticationProvider(ApiClientRepository clients) { this.clients = clients; }

    @Override
    public Authentication authenticate(Authentication auth) {
        String key = (String) auth.getCredentials();
        ApiClient client = clients.findByKeyHash(Hashes.sha256(key))  // store only hashes
                .orElseThrow(() -> new BadCredentialsException("Invalid API key"));
        return ApiKeyAuthentication.authenticated(client.id(), client.authorities());
    }

    @Override
    public boolean supports(Class<?> type) {
        return ApiKeyAuthentication.class.isAssignableFrom(type);
    }
}
```

A filter reads the `X-API-Key` header, creates the unauthenticated token, and calls the manager.

### Notes

- Throw specific exceptions (`BadCredentialsException`, `LockedException`, `DisabledException`), but return the **same generic message** to clients to avoid user enumeration.
- Erase credentials after authentication (`ProviderManager` does it by default).

## Q18. What information does Spring Security's `Authentication` object contain?

```java
public interface Authentication extends Principal, Serializable {
    Collection<? extends GrantedAuthority> getAuthorities();   // roles, scopes, permissions
    Object getCredentials();  // password/token (often erased)
    Object getDetails();  // extra: IP address, session id
    Object getPrincipal();  // who: UserDetails, Jwt, OidcUser
    boolean isAuthenticated();
    void setAuthenticated(boolean authenticated);
    String getName();                                           // usually username / "sub"
}
```

### Common implementations

| Implementation | Principal | Typical source |
|---|---|---|
| `UsernamePasswordAuthenticationToken` | `UserDetails` | Form login, HTTP Basic |
| `JwtAuthenticationToken` | `Jwt` (all claims) | Resource server with JWT |
| `BearerTokenAuthentication` | `OAuth2AuthenticatedPrincipal` | Opaque token introspection |
| `OAuth2AuthenticationToken` | `OidcUser` / `OAuth2User` | OAuth2/OIDC login |
| `AnonymousAuthenticationToken` | `"anonymousUser"` | No credentials supplied |
| `RememberMeAuthenticationToken`, `PreAuthenticatedAuthenticationToken` | Various | Remember-me, gateway-provided identity |

### Example: reading a JWT-based authentication

```java
JwtAuthenticationToken auth = (JwtAuthenticationToken)
        SecurityContextHolder.getContext().getAuthentication();
String userId = auth.getName();                                   // "sub" claim by default
String tenant = auth.getToken().getClaimAsString("tenant");
Set<String> authorities = AuthorityUtils.authorityListToSet(auth.getAuthorities());
// e.g. [SCOPE_orders.read, SCOPE_orders.write]
```

Spring Security 7 adds the concept of **factors** (for multi-factor authentication), recorded as special authorities such as `FACTOR_PASSWORD` and `FACTOR_OTT`, so rules can require a recent second factor.

## Q19. What is the role of `SecurityContext`, and how does application code access the current authenticated user?

### Role

The **`SecurityContext`** holds the current `Authentication`. **`SecurityContextHolder`** makes it available to code running on the current thread (a `ThreadLocal` by default).

```text
Request thread:
  SecurityContextHolderFilter / BearerTokenAuthenticationFilter -> sets context
  Controller, services, @PreAuthorize -> read context
  End of request -> context cleared
```

- For **sessions**, the context is saved in the `HttpSession` through `SecurityContextRepository` (in Spring Security 6+, saving is explicit when you authenticate manually).
- For **stateless APIs**, it is rebuilt from the token on every request.

### Accessing the user

**1. In controllers (preferred): method arguments**

```java
@GetMapping("/me")
UserProfile me(@AuthenticationPrincipal Jwt jwt) {
    return profiles.get(jwt.getSubject());
}

@GetMapping("/me/orders")
List<OrderDto> myOrders(Authentication authentication) {
    return orders.forCustomer(authentication.getName());
}
```

A custom annotation hides the details:

```java
@Target(ElementType.PARAMETER)
@Retention(RetentionPolicy.RUNTIME)
@AuthenticationPrincipal(expression = "claims['customer_id']")
public @interface CurrentCustomerId { }

@GetMapping("/me/orders")
List<OrderDto> myOrders(@CurrentCustomerId String customerId) { ... }
```

**2. In services: an injected abstraction** (keeps business code testable and framework-light)

```java
@Component
class CurrentUser {
    String id() {
        return SecurityContextHolder.getContext().getAuthentication().getName();
    }
}
```

**3. In SpEL**: `@PreAuthorize("#customerId == authentication.name")`.

### Threads

`ThreadLocal` means the context is **not** automatically available in `@Async` methods, `CompletableFuture`s or custom executors. Use `DelegatingSecurityContextExecutor` / `DelegatingSecurityContextAsyncTaskExecutor`, or a `TaskDecorator` that copies the context. With **virtual threads** and structured concurrency the same rule applies: copy the context deliberately.

## Q20. Walk through a JWT-based authentication flow, from credential submission to accessing a protected endpoint.

### Using a standard identity provider (recommended: OAuth 2.0 + OIDC)

```text
1. User opens the app -> redirected to the authorization server (Keycloak, Okta, Cognito,
   Spring Authorization Server) with Authorization Code + PKCE (Q23)
2. User submits credentials (+ MFA) at the AUTHORIZATION SERVER, not at the app
3. App exchanges the code at /token -> access token (JWT, 10 min) + refresh token + ID token
4. App calls the API:   GET /api/orders   Authorization: Bearer eyJ...
5. API (resource server):
     a. BearerTokenAuthenticationFilter extracts the token
     b. JwtDecoder: header kid -> public key from cached JWKS -> verify signature
     c. Validate exp/nbf (with small clock skew), iss, aud
     d. JwtAuthenticationConverter: scope/roles claims -> GrantedAuthorities
     e. SecurityContext populated
     f. AuthorizationFilter + @PreAuthorize check permissions
6. Controller returns data
7. When the access token expires: app uses the refresh token at /token -> new tokens
```

### Self-issued tokens (simple internal setups)

```text
1. POST /auth/login {username, password}
2. AuthenticationManager -> DaoAuthenticationProvider (UserDetailsService + PasswordEncoder)
3. On success: JwtEncoder creates a signed JWT (private key)
   and returns {access_token, expires_in}
4. Client sends Authorization: Bearer <jwt> on each call; same validation as step 5 above
```

```java
@PostMapping("/auth/login")
TokenResponse login(@RequestBody @Valid LoginRequest req) {
    Authentication auth = authenticationManager.authenticate(
            UsernamePasswordAuthenticationToken.unauthenticated(
                    req.username(), req.password()));
    Instant now = Instant.now();
    JwtClaimsSet claims = JwtClaimsSet.builder()
            .issuer("https://shop.com")
            .subject(auth.getName())
            .audience(List.of("shop-api"))
            .issuedAt(now).expiresAt(now.plus(Duration.ofMinutes(10)))
            .claim("scope", scopes(auth))
            .build();
    String token = jwtEncoder.encode(JwtEncoderParameters.from(claims)).getTokenValue();
    return new TokenResponse(token, "Bearer", 600);
}
```

### Lead-level comment

Self-issued tokens are fine for one internal app, but you must then build refresh, revocation, key rotation, MFA, lockout and audit yourself. For customer-facing or multi-service systems, use a real authorization server.

## Q21. How does a resource server validate a JWT before accepting it?

### Validation steps

| Step | Check | Why |
|---|---|---|
| 1. Parse | Three Base64URL parts, valid JSON | Reject garbage early |
| 2. **Algorithm** | `alg` is in the **allow-list** (e.g. RS256, ES256). Never accept `none`; never let `alg` switch from RSA to HMAC | Prevents algorithm-confusion attacks |
| 3. **Key selection** | Find the key by `kid` in the issuer's **JWKS**, fetched from a **trusted, configured** URL (not from the token's `jku` header) | Attackers can't supply their own key |
| 4. **Signature** | Verify with the public key | Integrity and authenticity |
| 5. **Expiry** | `exp` in the future, `nbf` in the past (allow small clock skew, Spring default **60 s**) | Limits lifetime |
| 6. **Issuer** | `iss` equals the expected issuer | Token from the right authorization server |
| 7. **Audience** | `aud` contains **this API** | A token for another API can't be replayed here |
| 8. Type (optional) | `typ` is `at+jwt` (RFC 9068) | Prevents using an ID token as an access token |
| 9. Business claims | Scopes/roles, tenant, `azp` | Authorization decisions |
| 10. Revocation (optional) | `jti` not on a denylist; or introspect for sensitive operations | Handle compromised tokens |

### Spring Security configuration

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.shop.com/realms/shop  # finds jwks_uri, checks iss
          audiences: orders-api                            # validates aud
```

Custom validators and authority mapping:

```java
@Bean
JwtDecoder jwtDecoder() {
    NimbusJwtDecoder decoder = NimbusJwtDecoder
            .withIssuerLocation("https://auth.shop.com/realms/shop")
            .jwsAlgorithm(SignatureAlgorithm.RS256)
            .build();
    OAuth2TokenValidator<Jwt> validators = new DelegatingOAuth2TokenValidator<>(
            JwtValidators.createDefaultWithIssuer("https://auth.shop.com/realms/shop"),
            new JwtClaimValidator<List<String>>("aud",
                    aud -> aud != null && aud.contains("orders-api")),
            new JwtClaimValidator<String>("tenant", t -> t != null && !t.isBlank()));
    decoder.setJwtValidator(validators);
    return decoder;
}

@Bean
JwtAuthenticationConverter jwtAuthenticationConverter() {
    JwtGrantedAuthoritiesConverter roles = new JwtGrantedAuthoritiesConverter();
    roles.setAuthoritiesClaimName("roles");
    roles.setAuthorityPrefix("ROLE_");
    JwtAuthenticationConverter c = new JwtAuthenticationConverter();
    c.setJwtGrantedAuthoritiesConverter(roles);
    c.setPrincipalClaimName("sub");
    return c;
}
```

### Keys and caching

- The JWKS is **fetched once and cached**; when a token arrives with an **unknown `kid`** (key rotation), the decoder refreshes the JWKS.
- The authorization server publishes the **new key before** using it, and keeps the old one until old tokens expire.

## Q22. What is token introspection, and when would you use it instead of local token validation?

### Meaning

**Token introspection** (RFC 7662): the resource server sends the token to the authorization server's **introspection endpoint** and asks "is this token active, and what does it mean?"

```http
POST /oauth2/introspect
Authorization: Basic b3JkZXJzLWFwaTpzZWNyZXQ=          (the API authenticates itself)
Content-Type: application/x-www-form-urlencoded

token=8f3a9c1e...
```

```json
{
  "active": true,
  "sub": "user-7f3c",
  "client_id": "mobile-app",
  "scope": "orders.read",
  "exp": 1765190400,
  "aud": "orders-api"
}
```

Revoked or expired → `{"active": false}`.

### When to prefer introspection

| Situation | Why introspection |
|---|---|
| **Opaque tokens** | There is nothing to validate locally |
| **Immediate revocation** matters | Logout, account lock, stolen token take effect at once |
| Sensitive operations (payments, admin) | Introspect even JWTs for these specific endpoints |
| Tokens visible to third parties | Don't expose claims in a readable JWT |
| Few calls, low traffic | The extra network call is acceptable |

### When local JWT validation is better

High-traffic internal APIs, latency-sensitive paths, and when the authorization server should not be a runtime dependency for every request.

### Making introspection practical

- **Cache** results for a short time (shorter than the token lifetime, for example 30–60 s), keyed by a hash of the token.
- Use connection pooling and timeouts; plan for auth-server outages (fail **closed** for sensitive APIs).
- Spring Security: `.oauth2ResourceServer(o -> o.opaqueToken(Customizer.withDefaults()))` with `SpringOpaqueTokenIntrospector`; wrap it to add caching.

## Q23. Explain the OAuth 2.0 Authorization Code flow from beginning to end.

### Actors

| Actor | Example |
|---|---|
| **Resource owner** | The user, Asha |
| **Client** | The Shop web app (or its BFF), or a mobile app |
| **Authorization server** | Keycloak / Okta / Spring Authorization Server at `auth.shop.com` |
| **Resource server** | Orders API |

### The flow with PKCE (the modern standard for all clients)

```text
 1. Client creates code_verifier (random 43-128 chars)
    and code_challenge = BASE64URL(SHA256(code_verifier));
    also a random state (+ nonce for OIDC)

 2. Browser is redirected to:
    GET https://auth.shop.com/authorize?response_type=code
        &client_id=shop-web&redirect_uri=https://shop.com/callback
        &scope=openid orders.read&state=xyz&nonce=n-0S6
        &code_challenge=E9Melhoa...&code_challenge_method=S256

 3. Authorization server: user logs in (password + MFA, or existing SSO session),
    sees a consent screen if needed

 4. Redirect back:  https://shop.com/callback?code=SplxlOBeZQQ&state=xyz
    Client checks state == xyz  (CSRF protection for the login flow)

 5. Client (back channel, server-to-server):
    POST https://auth.shop.com/token
      grant_type=authorization_code&code=SplxlOBeZQQ
      &redirect_uri=https://shop.com/callback
      &code_verifier=dBjftJeZ4CVP...
      (+ client authentication for confidential clients)

 6. Authorization server checks: code valid, unused, not expired (~1 min), same client,
    same redirect_uri, SHA256(code_verifier) == code_challenge
    -> returns access_token, refresh_token, id_token (OIDC), expires_in

 7. Client calls the API:  Authorization: Bearer <access_token>
 8. Resource server validates the token (Q21) and serves the request
```

### Why each piece exists

| Piece | Protects against |
|---|---|
| **Code instead of token in the redirect** | Tokens never appear in browser URLs/history/logs |
| **Back-channel token exchange** | Token delivered directly to the client |
| **PKCE** | A stolen authorization code is useless without the verifier (mobile apps, SPAs, malicious apps on the device) |
| **`state`** | CSRF on the callback (attacker injecting their own code) |
| **`nonce`** (OIDC) | ID token replay |
| **Exact `redirect_uri` matching** | Codes sent to attacker URLs |

### Spring Security (client side)

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          shop:
            client-id: shop-web
            client-secret: ${SHOP_CLIENT_SECRET}
            scope: openid, orders.read
            authorization-grant-type: authorization_code
            redirect-uri: "{baseUrl}/login/oauth2/code/{registrationId}"
        provider:
          shop:
            issuer-uri: https://auth.shop.com/realms/shop
```

```java
// Spring handles steps 1-6 (PKCE by default for public clients; can be enabled for all)
http.oauth2Login(Customizer.withDefaults());
```

## Q24. What happens at the authorization server's `/authorize` endpoint?

`/authorize` is the **front-channel** endpoint: the **browser** is redirected to it, and the **user** interacts with it.

### Steps inside the authorization server

1. **Validate the client**: `client_id` exists and is enabled.
2. **Validate `redirect_uri`**: must **exactly match** a registered URI. If invalid, show an error page and **do not redirect** (prevents open redirect).
3. **Validate the request**: `response_type=code` supported, requested **scopes** allowed for this client, PKCE `code_challenge` present (required for public clients; recommended for all), `code_challenge_method=S256`.
4. **Authenticate the user**: if an SSO session cookie exists, login may be skipped (unless `prompt=login` or `max_age` requires re-authentication); otherwise show login (password, MFA, passkey, social or enterprise federation).
5. **Consent**: ask the user to approve the requested scopes for third-party clients (often skipped for first-party apps); remember the decision.
6. **Apply policies**: account locked? Risk checks (new device, unusual location)? Step-up MFA for sensitive scopes?
7. **Issue an authorization code**: random, single-use, short-lived (around 1 minute), bound to client ID, redirect URI, user, scopes, PKCE challenge, and nonce.
8. **Redirect back**: `302 Location: https://shop.com/callback?code=...&state=...` (`state` echoed unchanged).

### Errors

Returned to the client via the redirect (when the redirect URI is valid): `?error=access_denied&state=...` (user refused consent), `invalid_scope`, `login_required` (for `prompt=none` silent checks).

### Security headers on these pages

The login pages set anti-clickjacking headers (`frame-ancestors`), CSRF protection for the login form, and rate limits against credential stuffing.

## Q25. What happens at its `/token` endpoint?

`/token` is the **back-channel** endpoint: the **client application** calls it directly (no browser redirects), always with `POST` over TLS.

### Common grant types

| `grant_type` | Used for |
|---|---|
| `authorization_code` | Exchange a code for tokens (Q23) |
| `refresh_token` | Get new tokens with a refresh token |
| `client_credentials` | Service-to-service (no user) (Q35) |
| `urn:ietf:params:oauth:grant-type:token-exchange` | Exchange one token for another (RFC 8693), e.g. downscoping for a downstream service |
| `urn:ietf:params:oauth:grant-type:device_code` | TVs and CLI devices |
| (Removed in OAuth 2.1) `password`, implicit | Don't use |

### Steps for `authorization_code`

1. **Authenticate the client** (confidential clients): `client_secret_basic`, `client_secret_post`, **`private_key_jwt`** (signed JWT assertion, better than shared secrets), or **mTLS**. Public clients (mobile, SPA) don't authenticate; they rely on PKCE.
2. **Validate the code**: exists, **not used before** (if reused, revoke tokens already issued for it), not expired, issued to **this client**, `redirect_uri` matches.
3. **Verify PKCE**: `BASE64URL(SHA256(code_verifier)) == code_challenge`.
4. **Mark the code as used.**
5. **Create tokens**: an **access token** (JWT signed with the current key, or opaque) with `sub`, `aud`, `scope`, `exp`; a **refresh token** if allowed for this client; and an **ID token** for OIDC (`openid` scope) with `nonce`.
6. **Respond** (never cached):

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{"access_token":"eyJ...","token_type":"Bearer","expires_in":600,
 "refresh_token":"Q2s1...","id_token":"eyJ...","scope":"openid orders.read"}
```

### Steps for `refresh_token`

Authenticate client → validate refresh token (active, not revoked, belongs to client, within absolute lifetime) → **rotate** (issue new refresh token, invalidate old; detect reuse) → issue new access token, possibly with **reduced** scopes but never more.

### Errors

`400` with `{"error":"invalid_grant"}` (bad or expired code/refresh token), `invalid_client` (`401`), `unsupported_grant_type`, `invalid_scope`.

## Q26. How would you implement role-based access control in Spring Security?

### 1. Get roles into the `Authentication`

From the database (`UserDetails.getAuthorities()`), or from token claims:

```java
@Bean
JwtAuthenticationConverter jwtAuthenticationConverter() {
    JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
    converter.setJwtGrantedAuthoritiesConverter(jwt -> {
        List<GrantedAuthority> list = new ArrayList<>();
        // Keycloak-style: realm_access.roles = ["ADMIN", "SUPPORT"]
        Map<String, Object> realm = jwt.getClaimAsMap("realm_access");
        if (realm != null && realm.get("roles") instanceof Collection<?> roles) {
            roles.forEach(r -> list.add(new SimpleGrantedAuthority("ROLE_" + r)));
        }
        // scopes -> SCOPE_ authorities
        String scope = jwt.getClaimAsString("scope");
        if (scope != null) {
            Arrays.stream(scope.split(" "))
                  .forEach(s -> list.add(new SimpleGrantedAuthority("SCOPE_" + s)));
        }
        return list;
    });
    return converter;
}
```

### 2. URL-level rules

```java
http.authorizeHttpRequests(auth -> auth
        .requestMatchers("/api/admin/**").hasRole("ADMIN")
        .requestMatchers(HttpMethod.POST, "/api/refunds/**").hasAnyRole("SUPPORT", "ADMIN")
        .requestMatchers(HttpMethod.GET, "/api/orders/**").hasAuthority("SCOPE_orders.read")
        .requestMatchers("/api/public/**").permitAll()
        .anyRequest().authenticated());               // ALWAYS end with a default rule
```

Rules are evaluated **in order**; the first match wins, so put specific rules before general ones.

### 3. Method-level rules (Q27)

```java
@PreAuthorize("hasRole('SUPPORT') and #amount <= 5000")
public Refund refund(long orderId, BigDecimal amount) { ... }
```

### 4. Role hierarchy

`ROLE_ADMIN > ROLE_SUPPORT > ROLE_CUSTOMER` (Q4), so admins don't need every role listed.

### 5. Test it

```java
@Test
void customerCannotAccessAdmin() throws Exception {
    mvc.perform(get("/api/admin/users").with(jwt().authorities(
                    new SimpleGrantedAuthority("ROLE_CUSTOMER"))))
       .andExpect(status().isForbidden());
}
```

### Design advice

- Keep **roles in the identity provider**, map them to **permissions** in one place (converter or a permission service).
- Prefer checking **permissions** (`hasAuthority("refund:create")`) over role names in code.
- Combine with **resource-level checks** (Q3, Q37): a role says *what kind* of action; ownership says *on which data*.

## Q27. What is method-level security, and how would you enable and apply it?

### Meaning

Authorization rules on **service or controller methods**, enforced by an AOP proxy, so security does not depend only on URLs and applies no matter which entry point (REST, messaging, scheduler) calls the method.

### Enable it

```java
@Configuration
@EnableMethodSecurity  // Spring Security 6+: enables @PreAuthorize/@PostAuthorize/
public class MethodSecurityConfig { }   // @PreFilter/@PostFilter by default
// For @Secured and @RolesAllowed:
//   @EnableMethodSecurity(securedEnabled = true, jsr250Enabled = true)
// (@EnableGlobalMethodSecurity is the deprecated older form)
```

### Apply it

```java
@Service
public class OrderService {

    @PreAuthorize("hasAuthority('SCOPE_orders.read')"
            + " and @orderAccess.isOwner(#orderId, authentication)")
    public OrderDto get(long orderId) { ... }

    @PreAuthorize("hasRole('ADMIN')")
    public void deleteAll() { ... }

    @PostAuthorize("returnObject.customerId == authentication.name")
    public Invoice invoice(long invoiceId) { ... }

    @PostFilter("filterObject.region == authentication.principal.claims['region']")
    public List<Store> stores() { ... }                   // filters the returned list
}
```

### Reusable meta-annotations (cleaner code)

```java
@Target({ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@PreAuthorize("hasRole('ADMIN')")
public @interface AdminOnly { }

// Spring Security 6.3+: templated meta-annotations
@PreAuthorize("hasAuthority('{permission}')")
public @interface RequirePermission { String permission(); }
// needs a bean: AnnotationTemplateExpressionDefaults (PrePostTemplateDefaults in 6.3)
```

### Things to know

- It is **proxy-based**: self-invocation (`this.get(...)`) bypasses checks, and `private` methods are not intercepted (same rules as `@Transactional`).
- A failed check throws `AccessDeniedException` → `403` (or `401` if anonymous).
- `@PostFilter` on large lists loads everything first, then filters in memory: prefer filtering in the **query**.
- Since 6.3, **`@AuthorizeReturnObject`** can wrap returned objects so their methods are also secured, and `@HandleAuthorizationDenied` can return a fallback value instead of throwing.

## Q28. How do `@PreAuthorize` and `@PostAuthorize` differ?

| | `@PreAuthorize` | `@PostAuthorize` |
|---|---|---|
| When checked | **Before** the method runs | **After** the method returns |
| Can use | Arguments (`#orderId`), `authentication`, beans | Same + **`returnObject`** |
| If denied | Method never runs | Method **already ran**; result is not returned (`AccessDeniedException`) |
| Side effects | None | Any side effects **already happened** (only safe for read operations) |
| Typical use | Most checks: roles, scopes, argument-based ownership | Ownership checks that need the loaded object |

### Example

```java
@PreAuthorize("#customerId == authentication.name or hasRole('SUPPORT')")
public List<OrderDto> ordersOf(String customerId) { ... }

@PostAuthorize("returnObject.ownerId == authentication.name")
@Transactional(readOnly = true)
public DocumentDto getDocument(long documentId) {
    return DocumentDto.from(repo.findById(documentId).orElseThrow());
}
```

### Cautions with `@PostAuthorize`

- Never on methods that **modify** data or call external systems.
- The data was loaded (cost, and possibly an audit log entry "viewed" was written).
- Timing differences may reveal that an object exists; return a consistent error.

## Q29. What is CSRF, and how would you configure protection for an application's authentication model?

### The attack

**Cross-Site Request Forgery**: a malicious site makes the victim's browser send a **state-changing request** to your site. The browser **automatically attaches cookies**, so if authentication is cookie-based, the request is authenticated.

```html
<!-- on evil.com, victim is logged into bank.com -->
<form action="https://bank.com/transfers" method="POST">
  <input type="hidden" name="to" value="attacker"/>
  <input type="hidden" name="amount" value="50000"/>
</form>
<script>document.forms[0].submit()</script>
```

### Defence: a token the attacker cannot read

The server issues a **CSRF token**; legitimate pages send it back in a header or form field. Evil.com cannot read it (same-origin policy), so its forged requests fail.

### Configuration by authentication model

| Authentication model | CSRF needed? | Configuration |
|---|---|---|
| **Server-rendered pages with session cookie** (Thymeleaf) | **Yes** | Default Spring Security CSRF (token in session, Thymeleaf adds hidden field automatically) |
| **SPA with session cookie (BFF pattern)** | **Yes** | Token in a readable cookie, SPA sends it in a header |
| **Pure bearer-token API** (`Authorization` header, no cookies) | **No** | Browsers don't attach the header automatically; `csrf.disable()` is acceptable |
| API that accepts **both** cookies and tokens | Yes for the cookie path | Don't disable globally |

### SPA + cookie session configuration

```java
http.csrf(csrf -> csrf
        // XSRF-TOKEN cookie
        .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
        .csrfTokenRequestHandler(new SpaCsrfTokenRequestHandler()));  // per Spring docs
// The SPA reads the XSRF-TOKEN cookie and sends the X-XSRF-TOKEN header
// on POST/PUT/PATCH/DELETE
// (Angular does this automatically; for others, add it in the HTTP client)
```

Spring Security 6 uses **`XorCsrfTokenRequestAttributeHandler`** by default (masks the token per request to resist BREACH attacks) and **defers** loading the token until needed. The Spring reference documentation includes the `SpaCsrfTokenRequestHandler` class for SPAs; newer versions offer a shortcut (`csrf.spa()`).

### Additional layers

- **`SameSite=Lax`** (or `Strict`) cookies block most cross-site POSTs.
- Never change state with `GET`.
- Check `Origin` / `Sec-Fetch-Site` headers for sensitive endpoints.

## Q30. How would you manage session expiration and concurrent user sessions?

### Session expiration

| Setting | Meaning | Spring Boot |
|---|---|---|
| **Idle timeout** | Session ends after N minutes without activity | `server.servlet.session.timeout=15m` (or `spring.session.timeout` with Spring Session) |
| **Absolute timeout** | Session ends after N hours regardless of activity | Not built in; store login time in the session and check it in a filter, or rely on the IdP session/refresh token lifetime |
| Cookie settings | Prevent theft and cross-site use | `server.servlet.session.cookie.http-only=true`, `secure=true`, `same-site=lax` |
| Session fixation | New session ID after login | Default `changeSessionId()` |

```java
http.sessionManagement(s -> s
        .sessionFixation(f -> f.changeSessionId())
        .invalidSessionUrl("/login?expired")
        .maximumSessions(1)                       // concurrent session control
            .maxSessionsPreventsLogin(false)  // false: newest login kicks out the oldest
            .expiredUrl("/login?other-device"));  // true: block new logins instead
```

Concurrent session control needs a `SessionRegistry` and the `HttpSessionEventPublisher` bean so Spring learns when sessions end:

```java
@Bean
HttpSessionEventPublisher httpSessionEventPublisher() {
    return new HttpSessionEventPublisher();
}
```

### In a cluster

The default `SessionRegistryImpl` is **in memory**: it knows only sessions on **its own** instance. With several instances use **Spring Session** (Redis/JDBC) and its `SpringSessionBackedSessionRegistry`, so limits and "log out everywhere" work cluster-wide.

### Good practices

- Short idle timeout for sensitive apps (banking: 5–15 minutes), plus an absolute limit (8–12 hours).
- **Warn before expiry** in the UI and offer "stay signed in".
- On logout: invalidate the session, clear cookies, and also end the **IdP session** (OIDC logout) if SSO is used.
- Let users see and **revoke their active sessions** ("devices" page).
- **Re-authenticate** (or step-up MFA) for sensitive actions even within a valid session.

## Q31. How would you manage access-token expiration and refresh without generating a new token for every API call?

### Principle

Get an access token **once**, **reuse it** for all calls until shortly before it expires, then **refresh** it. Never request a new token per call: it overloads the authorization server and adds latency.

### Client-side token cache logic

```text
call API:
   token = cache.get()
   if token == null or token.expiresAt - now < 60 s (refresh margin):
        lock (so only ONE thread refreshes)
            re-check; if still expiring -> refresh (refresh_token or client_credentials)
            cache.put(new token)
   send request with token
   if response is 401 (token revoked/rotated keys):
        invalidate cache, refresh once, retry once
```

### In Spring Security (service-to-service or BFF)

`OAuth2AuthorizedClientManager` does exactly this: stores the **authorized client** (access + refresh token), returns the cached token, and refreshes when it is expired (with a configurable **clock skew**, default 60 s).

```java
@Bean
RestClient ordersClient(RestClient.Builder builder, OAuth2AuthorizedClientManager manager) {
    OAuth2ClientHttpRequestInterceptor interceptor =
            new OAuth2ClientHttpRequestInterceptor(manager);       // Spring Security 6.4+
    interceptor.setClientRegistrationIdResolver(request -> "orders-api");
    return builder.baseUrl("https://orders.internal")
                  .requestInterceptor(interceptor)
                  .build();
}
```

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          orders-api:
            provider: shop
            client-id: billing-service
            client-secret: ${BILLING_CLIENT_SECRET}
            authorization-grant-type: client_credentials
            scope: orders.read
```

### Browser / mobile clients

- **BFF**: the server keeps tokens and refreshes them; the browser only has a session cookie.
- **Mobile**: refresh when the access token is near expiry or after a `401`; serialise refreshes so parallel requests don't trigger several refreshes (with rotation, parallel refreshes can invalidate each other).

### Choosing lifetimes

| Token | Typical | Trade-off |
|---|---|---|
| Access | 5–15 min | Shorter = faster revocation effect, more refresh traffic |
| Refresh | Idle 1–7 days, absolute 30–90 days (consumer apps); hours (banking) | Longer = fewer logins, larger risk if stolen |

## Q32. Where would you store tokens in your application architecture, and what risks would influence that decision?

### Options for browser applications

| Storage | XSS risk | CSRF risk | Notes |
|---|---|---|---|
| `localStorage` / `sessionStorage` | **High**: any injected script can read and send tokens anywhere | No | Common but discouraged for sensitive apps |
| JavaScript memory only | Medium: XSS can still use the token while the page is open | No | Lost on reload; needs silent refresh |
| **HttpOnly, Secure, SameSite cookie** with the token | Low: scripts can't read it | **Yes**: need CSRF protection | Cookie size limits; API must accept cookies |
| **BFF (Backend-for-Frontend)**: tokens stay on the server; browser holds only a session cookie | **Lowest**: tokens never reach the browser | Yes → CSRF protection | **Recommended** by the OAuth for Browser-Based Apps best practice |

```text
Browser --(HttpOnly session cookie)--> BFF (Spring Boot, oauth2Login + Spring Session)
                                        holds access/refresh tokens server-side
                                        --(Bearer token)--> APIs
```

### Mobile and desktop

- iOS **Keychain**, Android **Keystore**-backed encrypted storage; never plain shared preferences or files.
- Use system browser for login (AppAuth), PKCE, refresh token rotation.

### Server-side services

- Tokens in **memory** (cached by `OAuth2AuthorizedClientService`); for a BFF cluster, in **Spring Session** (Redis) or a JDBC `OAuth2AuthorizedClientService`, **encrypted** at rest.
- **Client secrets** in a secret manager, not in config files (Q46).

### Risks that drive the decision

- **XSS** (token theft) vs **CSRF** (forged requests).
- Token **lifetime** and whether refresh tokens are in the browser.
- **Third-party scripts** on the page (analytics, ads) increase XSS risk.
- Compliance requirements (banking, health).
- Logging: tokens must never appear in logs, URLs or analytics.

## Q33. How would you protect health-check and Actuator endpoints while keeping them accessible to authorized monitoring systems?

### Layered approach

**1. Expose only what is needed** (Category 10, Q31): `health`, `info`, `prometheus`.

**2. Separate network path**

```yaml
management:
  server:
    port: 8081            # not routed by the public ingress or gateway
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
  endpoint:
    health:
      probes:
        enabled: true
      show-details: when-authorized
      roles: OPS
```

Kubernetes probes and Prometheus reach port 8081 **inside the cluster**; the internet cannot.

**3. Separate security chain**

```java
@Bean
@Order(1)
SecurityFilterChain management(HttpSecurity http) throws Exception {
    http.securityMatcher(EndpointRequest.toAnyEndpoint())
        .authorizeHttpRequests(a -> a
            // probes: status only
            .requestMatchers(EndpointRequest.to("health")).permitAll()
            .requestMatchers(EndpointRequest.to("prometheus"))
                .hasAuthority("SCOPE_metrics.read")
            .anyRequest().hasRole("OPS"))
        .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()))
        .httpBasic(Customizer.withDefaults());                               // or mTLS
    return http.build();
}
```

**4. Authenticate monitoring systems properly**

| Monitoring caller | Option |
|---|---|
| Kubernetes kubelet probes | Unauthenticated `health` **status only**, on the internal port |
| Prometheus | Bearer token (client credentials) or basic auth from a Kubernetes Secret, or mTLS; or network policy restricting the port to the Prometheus namespace |
| Ops engineers | SSO with an `OPS` role, audited |

**5. Restrict what health reveals**

- `show-details: when-authorized`: anonymous callers see `{"status":"UP"}` only, not database hosts or versions.
- `show-values: never` for `env`/`configprops`; disable `heapdump` (contains secrets in memory).

**6. Network policies**: Kubernetes `NetworkPolicy` allowing the management port only from monitoring namespaces.

## Q34. Where should authentication happen in a microservices architecture, and what should individual services still verify?

### Typical layout

```text
Client --> API Gateway --> Service A --> Service B
            |                |             |
   authenticate user    validate token   validate token
   (token validation,   + authorize      + authorize
    rate limits,        (resource-level) (its own data)
    coarse rules)
```

### Responsibilities

| Layer | Should do |
|---|---|
| **Identity provider / authorization server** | Login, MFA, token issuance, refresh, revocation |
| **API gateway / edge** | Validate the user token (reject garbage early), coarse checks (route requires scope X), rate limiting, WAF, maybe token exchange to an internal token |
| **Each service** | **Validate the token again** (signature, `exp`, `iss`, **`aud` = this service**); enforce **its own authorization** including resource ownership; never trust an unsigned header like `X-User-Id` |

### Why services must still verify (zero trust)

- An attacker inside the network (compromised pod, SSRF) could call a service directly, bypassing the gateway.
- Only the service knows its **data rules** (does order 42 belong to this customer?).
- Gateway misconfiguration (a new route without security) should not open everything.

### Propagating identity between services

| Approach | Notes |
|---|---|
| **Forward the user's access token** | Simple; downstream sees the real user. But the token's audience must include the downstream service, and a stolen token works on many services |
| **Token exchange (RFC 8693)** | Service A exchanges the user token for a new token with **audience = B** and **reduced scopes**; Spring Security 6.3+ supports the token-exchange grant |
| **Service's own token (client credentials)** + user ID as a signed claim | For background work with no user |
| mTLS between services (service mesh) | Proves **which service** is calling, in addition to the user token |

### Remember this

**The gateway is the first check, not the only check.** Every service validates tokens and authorizes access to its own data.

## Q35. Explain an OAuth 2.0 service-to-service interaction, including token acquisition and presentation to the receiving service.

### Scenario

`billing-service` needs to read orders from `orders-api`. No user is involved (a nightly job), so it uses the **client credentials** grant.

### Flow

```text
1. billing-service (client) -> POST https://auth.shop.com/oauth2/token
      grant_type=client_credentials&scope=orders.read
      client authentication: private_key_jwt (signed assertion) or client_secret, or mTLS

2. Authorization server: authenticate client, check it may request orders.read,
   issue access token: { sub: "billing-service", aud: "orders-api",
                         scope: "orders.read", exp: now+10min }

3. billing-service caches the token (reuses it until ~1 min before expiry)

4. billing-service -> GET https://orders-api/api/orders?date=2026-12-07
      Authorization: Bearer eyJ...

5. orders-api (resource server): validate signature, exp, iss, aud = orders-api
   authorize: hasAuthority("SCOPE_orders.read")
   -> 200 with data
```

### Client side (Spring Boot)

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          orders:
            provider: shop
            client-id: billing-service
            client-authentication-method: private_key_jwt
            authorization-grant-type: client_credentials
            scope: orders.read
        provider:
          shop:
            token-uri: https://auth.shop.com/oauth2/token
```

```java
@Bean
OAuth2AuthorizedClientManager authorizedClientManager(
        ClientRegistrationRepository registrations,
        OAuth2AuthorizedClientService clients) {
    var manager = new AuthorizedClientServiceOAuth2AuthorizedClientManager(
            registrations, clients);
    manager.setAuthorizedClientProvider(OAuth2AuthorizedClientProviderBuilder.builder()
            .clientCredentials().build());
    return manager;
}
```

Then `RestClient` with `OAuth2ClientHttpRequestInterceptor` (Q31) attaches and refreshes tokens automatically. (`AuthorizedClientServiceOAuth2AuthorizedClientManager` is the right manager outside an HTTP request, for example in scheduled jobs.)

### Receiving side

```java
http.authorizeHttpRequests(a -> a
        .requestMatchers(HttpMethod.GET, "/api/orders/**").hasAuthority("SCOPE_orders.read")
        .anyRequest().authenticated())
    .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()));
```

### Good practices

- **One client per service**, with **least-privilege scopes**.
- Prefer **`private_key_jwt` or mTLS** over shared client secrets; rotate credentials.
- Token **audience** per target service.
- In Kubernetes, **workload identity** (SPIFFE/SPIRE, cloud workload identity) can remove static secrets entirely.

# Part 3: Advanced — Authorization Design, Scale, and Troubleshooting

## Q36. How would you design authorization when permissions can change without redeploying the application?

### Principle

**Code asks a question; data answers it.** Code checks "can this user do `refund:create` on this resource?"; which users and roles have that permission lives in **data or policy**, managed at runtime.

### Options

| Approach | How permissions change | Good for |
|---|---|---|
| **RBAC in a database** (users ↔ roles ↔ permissions tables) | Admin UI edits role-permission mappings | Most business apps |
| **Roles/groups in the identity provider**, mapped to permissions in the app | Admins change group membership in the IdP | Enterprise SSO environments |
| **Policy engine (ABAC)**: OPA/Rego, Cedar (AWS Verified Permissions), XACML | Policies deployed as data/bundles, versioned separately from the app | Complex rules: amounts, regions, time, risk |
| **Relationship-based (ReBAC)**: Google Zanzibar-style (OpenFGA, SpiceDB) | Relationship tuples ("asha is editor of doc 7") written at runtime | Sharing models: documents, projects, teams |

### Example: permission service + custom `AuthorizationManager`

```java
@Component("perm")
class PermissionEvaluatorService {
    private final PermissionRepository repo;
    private final Cache<String, Set<String>> cache;              // short TTL, e.g. 60 s

    boolean has(Authentication auth, String permission) {
        Set<String> perms = cache.get(auth.getName(),
                user -> repo.permissionsForUser(user));  // joins user->roles->permissions
        return perms.contains(permission);
    }
}

@PreAuthorize("@perm.has(authentication, 'refund:create')")
public Refund createRefund(...) { ... }
```

Or as a URL rule with Spring Security's `AuthorizationManager`:

```java
http.authorizeHttpRequests(a -> a
        .requestMatchers(HttpMethod.POST, "/api/refunds/**")
            .access((auth, ctx) -> new AuthorizationDecision(
                    permissions.has(auth.get(), "refund:create")))
        .anyRequest().authenticated());
```

### Design points

| Concern | Approach |
|---|---|
| **Freshness vs performance** | Cache permissions briefly (seconds to minutes); invalidate via events when admins change roles |
| **Tokens with embedded roles** | Changes only apply after the token is refreshed: keep access tokens short, or load permissions server-side instead of putting them in the token |
| **Audit** | Every permission change recorded: who, what, when, why |
| **Safety** | Changes reviewed (four-eyes for admin roles); no self-elevation |
| **Default deny** | Unknown permission → deny |
| **Testing** | Policy unit tests; "who can do X?" reports for auditors |

## Q37. Two customers are both authenticated. How would you prevent one from accessing or modifying the other's data?

This is **object-level authorization** (BOLA/IDOR prevention). Layer several controls:

**1. Derive the owner from the token, never from the request**

```java
@GetMapping("/api/orders")
List<OrderDto> myOrders(@AuthenticationPrincipal Jwt jwt) {
    return service.ordersOf(jwt.getSubject());      // not ?customerId=... from the client
}
```

**2. Scope every query by owner**

```java
interface OrderRepository extends JpaRepository<Order, Long> {
    Optional<Order> findByIdAndCustomerId(long id, String customerId);
    List<Order> findByCustomerId(String customerId);
}

@Transactional
public OrderDto updateAddress(long orderId, String customerId, Address a) {
    Order order = repo.findByIdAndCustomerId(orderId, customerId)
            .orElseThrow(() -> new OrderNotFoundException(orderId));     // 404 either way
    order.changeAddress(a);
    return OrderDto.from(order);
}
```

**3. Central enforcement so nobody forgets**

- Method security with an ownership bean (`@PreAuthorize("@orderAccess.isOwner(#id, authentication)")`).
- Hibernate **`@Filter`** / `@TenantId` (Hibernate 6) or database **Row-Level Security** (PostgreSQL RLS policies using a session variable set per transaction) for multi-tenant systems.

**4. Writes: also check what the payload references**

A customer updating their order must not be able to set `paymentMethodId` belonging to someone else: validate **every referenced ID** belongs to the caller.

**5. Prevent mass assignment**

DTOs with only allowed fields; never bind `customerId` or `ownerId` from the body.

**6. Test it systematically**

```java
@Test
void customerBCannotReadCustomerAOrder() throws Exception {
    long orderOfA = fixtures.orderFor("customer-a");
    mvc.perform(get("/api/orders/{id}", orderOfA)
                .with(jwt().jwt(j -> j.subject("customer-b"))))
       .andExpect(status().isNotFound());
}
```

Add such tests for **every** endpoint that takes an ID; security scanners and pen tests should include IDOR checks.

**7. Monitor**: alert on a user receiving many `404`/`403`s for sequential IDs (enumeration attempts).

## Q38. How would you secure service-to-service communication using OAuth 2.0 tokens, JWT validation, or mTLS? What does each mechanism establish?

| Mechanism | Establishes | Doesn't establish |
|---|---|---|
| **TLS (server certificate)** | Confidentiality and integrity in transit; the **client knows the server's identity** | Who the client is |
| **mTLS** (both sides present certificates) | **Mutual service identity** at the transport level: "this connection comes from `billing-service`" | Which user the call is for; fine-grained permissions |
| **OAuth 2.0 client credentials token** | The **calling application's identity and granted scopes**, issued by a central authority, with expiry | Transport security (needs TLS); by itself a bearer token can be replayed if stolen |
| **Forwarded user token / token exchange** | **On whose behalf** the call is made (end-user identity and permissions) | Which service is calling (unless combined) |
| **JWT validation** | That the token was issued by a trusted issuer, unmodified, for this audience, not expired | Anything about the network connection |
| **mTLS-bound tokens (RFC 8705)** or **DPoP** | Token can be used **only** by the holder of a specific key: stolen tokens are useless | — |

### A strong combined setup

```text
billing-service --mTLS (service mesh: Istio/Linkerd, SPIFFE IDs)--> orders-api
                  + Authorization: Bearer <JWT: sub=billing-service,
                         aud=orders-api, scope=orders.read, act/user claims if on behalf>
orders-api:
   transport: accept only mesh-authenticated peers (mesh authorization policy)
   application: validate JWT (iss, aud, exp, signature) + scope + resource-level checks
```

- **mTLS** answers "which workload is on the other end?" and encrypts traffic; a mesh automates certificates and rotation.
- **Tokens** answer "what is this caller allowed to do, and for whom?" at the application level.
- Using both gives **defence in depth**: a leaked token alone fails mTLS; a compromised workload with a certificate still needs the right scopes.

## Q39. What does zero trust mean for communication between internal services?

### Meaning

**"Never trust, always verify."** Being **inside the network** grants nothing. Every request is authenticated, authorized and encrypted, based on **identity**, not network location.

### Traditional vs zero trust

| Perimeter model | Zero trust |
|---|---|
| Strong firewall outside, flat trusted network inside | No trusted network; every hop verified |
| Internal calls over plain HTTP, no auth | **mTLS** everywhere + **tokens** checked by every service |
| IP allow-lists as identity | **Workload identity** (certificates, SPIFFE IDs, cloud IAM roles) |
| Broad access once inside | **Least privilege** per service and per operation |
| Long-lived credentials | Short-lived, automatically rotated credentials |
| Limited visibility | **Continuous monitoring** and audit of service calls |

### Practical building blocks

1. **Service identity**: SPIFFE/SPIRE or a service mesh issues each workload a short-lived certificate.
2. **mTLS** for all service traffic (mesh sidecars or ambient mode).
3. **Authorization policies**: "only `billing-service` may call `GET /orders` on `orders-api`" (mesh policies) + application-level token checks.
4. **Network policies** as an extra layer (default deny between namespaces).
5. **Secrets** from a vault, short-lived (dynamic DB credentials).
6. **Logging and anomaly detection** on service-to-service traffic.

### Why it matters

Most serious breaches involve **lateral movement**: an attacker gets into one weak component and then reaches everything else. Zero trust limits the **blast radius** of one compromise.

## Q40. How would you optimize token validation in high-traffic microservices without weakening validation?

### Where the cost is

| Step | Cost | Optimisation |
|---|---|---|
| Fetching JWKS (public keys) | Network call | **Cache keys**; refresh on unknown `kid` or on a schedule; rate-limit refetches |
| Signature verification | CPU (RSA verify ~tens of µs; ECDSA/EdDSA differ) | Usually small; choose efficient algorithms (ES256/EdDSA give smaller tokens) |
| Parsing and claim checks | Small | — |
| Introspection (opaque tokens) | **Network round trip per request** | Cache results briefly (keyed by token hash, TTL < token lifetime), or switch internal calls to JWTs |
| Loading user permissions from DB | DB query per request | Cache permissions (short TTL + invalidation events) |

### Techniques that keep validation strong

1. **Local JWT validation** with cached JWKS (Spring's `NimbusJwtDecoder` caches by default). Never skip signature, `exp`, `iss`, `aud` checks "for performance".
2. **Cache validated tokens** (optional): map token hash → parsed `Jwt` until its `exp`, to skip repeat signature checks for hot clients. Safe because the result can't change before expiry (unless you also check revocation).
3. **Phantom token pattern**: gateway introspects an opaque external token **once**, then sends a short-lived internal JWT to services.
4. **Keep tokens small**: fewer claims (no huge role lists), so parsing and header transfer cost less.
5. **Revocation without per-request introspection**: short access-token lifetime + a **small denylist** of revoked `jti`s or user IDs, pushed to services (Redis pub/sub or event stream).
6. **Separate hot paths**: low-risk reads with local validation; high-risk operations (payouts) with introspection.
7. **Measure**: tracing span for authentication; CPU profile to confirm validation is actually the bottleneck before optimising.

### What not to do

- Trusting a gateway-added `X-User` header without a signature.
- Disabling `aud` checks, using `HS256` with a secret shared across all services, or accepting expired tokens with a huge clock skew.

## Q41. How would you design an authentication system that remains scalable and available under heavy traffic?

### Step 1: Clarify requirements

- Users: 20 million registered, 2 million daily active; web, mobile, partner APIs, 150 internal services.
- Login methods: password + MFA (OTP, passkeys), social login, enterprise SSO for B2B customers.
- Token-based access for APIs; sessions for web via BFF.
- **Availability target: 99.99%** for token validation and refresh; login slightly lower acceptable.
- Security: brute-force protection, credential stuffing defence, audit, GDPR.

### Step 2: Estimate scale

- Logins: 2M/day ≈ 25/s average, **peak 500/s** (morning, campaigns). Each password hash (bcrypt cost 12 ≈ 250 ms CPU) → 500/s × 0.25 CPU-s ≈ **125 CPU cores** at peak just for hashing.
- Token refreshes: tokens last 10 min; 300k concurrent sessions → ~500 refreshes/s.
- **API requests: 50,000/s**, each needing token validation.
- **What this tells us:**
  - API validation must be **local** (JWT + cached JWKS), not a call to the auth server for every request.
  - Login is **CPU-bound**: autoscale the login tier separately and protect it from attacks.
  - The token endpoint and the user store must be highly available (multi-AZ, replicated).

### Step 3: High-level design

```text
                     CDN/WAF (bot detection, rate limits)
                                |
        +-----------------------+-------------------------+
        |                                                 |
  Auth service cluster (stateless pods, multi-AZ)     API Gateway
   /authorize, /token, login UI, MFA                    validates JWT locally
   - password hashing workers (autoscaled)              (cached JWKS)
   - signing keys in KMS/HSM                                 |
   - JWKS endpoint (cached at CDN)                     Services validate JWT again
        |                                                 (cached JWKS, aud check)
  +-----+-------------+-----------------+
  |                   |                 |
User DB (primary +   Session / token   Rate-limit & risk store
replicas, multi-AZ)  store (Redis       (Redis): failed attempts,
                     cluster): refresh  IP/device reputation
                     tokens, IdP sessions
Events -> audit log, security analytics
```

### Step 4: Deep dive

**Stateless validation at scale**

- Access tokens are **JWTs signed with keys in a KMS/HSM**; services validate locally.
- **JWKS published via CDN** with cache headers; services cache keys. Key rotation: publish new key → wait for caches → start signing with it → keep old key until tokens expire.
- The auth server being down does **not** stop API traffic until tokens expire (10 min of resilience) and refresh fails.

**Scaling login**

- Hashing is deliberately slow: scale login pods on CPU; set request **concurrency limits** so a spike queues instead of crashing.
- **Rate limiting** per account, per IP, per device fingerprint; exponential back-off; CAPTCHA/bot challenges after failures.
- Credential stuffing: breached-password checks, anomaly detection (many accounts from one IP), **MFA**.
- Passkeys reduce hashing load and phishing at the same time.

**Refresh and sessions**

- Refresh tokens stored (hashed) in a **replicated Redis cluster** or a database with read replicas; **rotation with reuse detection**.
- BFF sessions in Spring Session (Redis).

**Availability**

| Component | Strategy |
|---|---|
| Auth service | Stateless, ≥3 replicas across AZs, autoscaling, health checks |
| User DB | Primary + synchronous standby (multi-AZ), read replicas for profile reads |
| Redis | Cluster mode, replicas, persistence; degrade gracefully (e.g. rate limiting fails open with conservative local limits) |
| Signing keys | KMS multi-region keys; local signing key cache to avoid KMS latency on each token |
| Multi-region | Active-active for validation (JWKS everywhere), active-passive or active-active for login with data replication |
| Dependencies | MFA SMS provider fallback; email provider fallback |

**Security operations**

- Audit events for every login, failure, MFA change, password reset, token revocation.
- Revocation: short-lived tokens + push denylist events for emergencies (account takeover).
- Separate admin access (strong MFA, just-in-time privileges).

**Build vs buy**

Running an identity platform is hard. Usually: managed IdP (Okta, Entra ID, Cognito, Auth0) or a well-operated **Keycloak / Spring Authorization Server** cluster. Build custom only with a strong reason and dedicated team.

### Step 5: Trade-offs and bottlenecks

| Choice | Benefit | Cost |
|---|---|---|
| JWT local validation | Massive scale, auth server off the hot path | Revocation delay up to token lifetime |
| Short token lifetime (10 min) | Faster revocation | More refresh traffic |
| Strong password hashing | Protects stolen hashes | CPU cost, needs autoscaling |
| Redis for refresh/session | Fast | Another critical component to run highly available |
| Managed IdP | Less operational burden, built-in security features | Cost, vendor limits, data residency |

Bottlenecks: password hashing CPU at peak, the user DB on login storms, and the token endpoint during mass refresh after an outage (add jitter to client refresh timing).

### Before/after: how an answer sounds

**Before**

> "We'll have an auth service that checks the password and returns a JWT, and every service calls it to validate."

**After**

> "APIs validate short-lived JWTs locally with cached JWKS, so the auth service is off the request path. Login is a separately autoscaled, rate-limited, CPU-heavy tier with MFA and bot defences. Refresh tokens rotate with reuse detection in a replicated store, keys live in KMS with planned rotation, and everything runs multi-AZ with audit events for every security action."

### Remember this

**Keep the identity provider off the hot path: validate locally, refresh rarely, protect login fiercely.**

### Quick self-check

The authorization server is down for 5 minutes. What still works?

*(Answer: API calls with unexpired access tokens keep working, because services validate JWTs locally with cached keys. New logins and token refreshes fail until it recovers, so clients whose tokens expire in that window must retry later.)*

## Q42. A secured API starts rejecting tokens that clients believe are valid. What would you investigate?

### First, get the exact error

Spring's resource server returns a `WWW-Authenticate` header describing the problem:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="invalid_token",
  error_description="An error occurred while attempting to decode the Jwt:
  Signed JWT rejected: Another algorithm expected, or no matching key(s) found"
```

Enable `logging.level.org.springframework.security=DEBUG` temporarily (never log full tokens).

### Common causes

| Cause | Clue | Fix |
|---|---|---|
| **Key rotation**: token signed with a new `kid` the service hasn't fetched, or old key removed too early | "no matching key(s) found" | JWKS refresh on unknown `kid`; overlap old and new keys during rotation |
| **Wrong issuer** | `iss` claim differs (e.g. `http` vs `https`, trailing slash, internal vs external hostname of the IdP) | Align `issuer-uri` with the token's `iss` exactly |
| **Audience mismatch** | New `audiences` config, or client requests tokens for another API | Fix token request scopes/resource, or config |
| **Expired / clock skew** | `exp`/`nbf` errors; server clock wrong | NTP on all hosts; check token lifetimes (Q43) |
| **Algorithm change** | IdP switched RS256 → PS256/ES256 | Update allowed algorithms |
| **Token type confusion** | Client sends the **ID token** instead of the access token | Client fix |
| **Malformed header** | `Bearer` missing, extra quotes, token truncated by a proxy header-size limit | Check gateway logs |
| **Different environment** | Token from staging IdP used against production | Client config |
| **Revoked** (introspection) | `active: false` | Expected behaviour; check why revoked |
| **Network to JWKS** | Service can't reach the JWKS URL (egress rule, DNS, TLS trust) and cache expired | Logs show connection errors; fix egress/trust store |
| **Library/config change** | Recent deployment changed decoder/validators | Diff config and dependency versions |

### Investigation steps

1. Decode a failing token (safely, offline) and compare `iss`, `aud`, `exp`, `kid`, `alg` with configuration.
2. Fetch the JWKS the service uses and check whether the `kid` is there.
3. Check **which instances** fail (all vs some: config drift or stale caches, Q44).
4. Correlate with **recent changes**: IdP key rotation, deployments, certificate renewals.

## Q43. Users experience frequent token-expiration failures. How would you investigate token lifetimes, clock differences, and refresh behavior?

### 1. Token lifetimes

- Decode sample tokens: `exp - iat` = actual lifetime. Is it what was intended (maybe the IdP default of 5 minutes)?
- Refresh token idle/absolute lifetimes, session lifetime at the IdP: users may be forced to log in again when **refresh** fails.
- Did anyone shorten lifetimes recently (security hardening)?

### 2. Clock differences

| Where | Effect |
|---|---|
| **Resource server clock ahead** | Valid tokens look expired early |
| **IdP clock ahead** | `nbf`/`iat` in the future → "token not yet valid" |
| **Client device clock wrong** | Client thinks the token is still valid (or refreshes too early/late) if it computes expiry from `exp` instead of `expires_in` |

Check NTP synchronisation on servers (`chronyc tracking`), compare server time with the IdP's `Date` header. Spring allows **clock skew** (default 60 s); don't raise it to hide a real clock problem.

### 3. Refresh behaviour

| Problem | Symptom |
|---|---|
| Client refreshes **only after** a `401` and doesn't retry the original call | User sees an error once per expiry |
| No refresh margin: token expires **during** a long request chain | Downstream call fails mid-operation |
| **Parallel refreshes** with refresh token rotation: request A rotates, request B uses the old refresh token → reuse detection **revokes everything** | Users logged out randomly, especially in apps with many parallel calls |
| Refresh token not stored after rotation (client keeps old one) | Second refresh fails |
| Refresh endpoint rate-limited or failing | Many failures after an outage |
| BFF session store lost tokens (Redis eviction/restart) | Users logged out |

### 4. Data to collect

- Metrics: count of `401 invalid_token` by reason (expired vs other), refresh success/failure counts, refresh-token reuse detections.
- Client logs (mobile/web): when refresh was attempted, timing relative to `exp`.
- IdP logs for refresh grants and revocations.

### Typical fixes

- Refresh **proactively** (60 s before expiry) with a **single-flight lock**; queue other requests until the new token arrives.
- Compute expiry from `expires_in` using the client's own clock at receipt time.
- Tolerate a short grace period for rotated refresh tokens (some IdPs support it) or serialise refresh.
- Align lifetimes with user experience (e.g. 10-minute access, 12-hour sliding refresh for internal tools).

## Q44. Authentication succeeds, but authorization fails only on certain application instances. What would you compare?

The token is valid everywhere, but **some pods return 403**. That means the instances **disagree** on rules, data or configuration.

### Compare

| Area | What could differ |
|---|---|
| **Application version** | Mixed versions during a rolling deploy or canary: new code has a new rule or renamed permission |
| **Configuration** | Different environment variables/ConfigMaps: role mapping claim name, authority prefix, feature flags, `audiences` |
| **Permission caches** | One pod has a stale cache of role → permission mappings (missed invalidation event) |
| **Data source** | Pod reads permissions from a **replica with lag**, or a different database/region |
| **Policy bundles** | OPA/policy engine sidecar on some pods has an older bundle |
| **JWKS/issuer** | Different issuer configs could change how claims are interpreted (e.g. multi-tenant issuers) |
| **Time-based rules** | Different clocks/time zones affecting "business hours" policies |
| **Dependencies** | Different library versions (image built at different times with floating versions) |
| **Security filter chain order** | Conditional beans (`@ConditionalOnProperty`) creating different chains |

### Investigation steps

1. **Identify the failing pods**: add pod name to logs and response headers (internal), and to metrics for `403` by instance.
2. Send the **same token and request** to each pod directly (port-forward) to reproduce.
3. Compare `/actuator/info` (version, Git commit), `/actuator/env` (sanitised), `/actuator/configprops` and `/actuator/beans` between a good and a bad pod.
4. Enable `TRACE` for `org.springframework.security.authorization` on a bad pod to see which rule denies.
5. Check cache metrics and invalidation event delivery; restart one bad pod to see if it heals (points to cache/state).

### Prevent

- Immutable images with **pinned** dependency versions; config from one source per environment.
- Permission changes published as **events** with cache TTL as a safety net.
- Canary analysis that includes **403 rate per version**.

## Q45. An API receives apparently valid requests from an unexpected client. How would you investigate the caller's identity, credentials, and granted access?

### 1. Identify the caller from the token and transport

| Signal | Where |
|---|---|
| `client_id` / `azp` / `sub` claims | Token (decoded from logs that record claims, not the token) |
| Token `jti`, `iat` | When and by which grant it was issued |
| mTLS certificate subject / SPIFFE ID | Mesh or gateway logs |
| Source IP, user agent, geo | Gateway/WAF logs |
| API key ID (if used) | Gateway logs |

### 2. Trace how it got its credentials

- **IdP logs**: which client requested the token, with which grant (client credentials? authorization code for which user?), from which IP.
- Was the **client secret or private key leaked**? (Repo history scan, CI logs, a developer laptop, a decommissioned service whose credentials were never revoked.)
- Was a **user token** replayed by another application (token audience too broad)?
- Is it a **legitimate but undocumented** integration (another team reused credentials)?

### 3. Check what access it was granted

- Client registration: allowed scopes, grant types, redirect URIs.
- Role/permission mappings for the service account.
- Whether the API **validates audience and scopes** properly (maybe it accepts any valid token from the issuer).

### 4. Contain if suspicious

- **Revoke** the client's tokens and **rotate** its credentials; disable the client registration.
- Block at the gateway (client ID, IP) while investigating.
- Review what data was accessed (audit logs) → incident process, notification obligations.

### 5. Prevent

- **One client per workload**, least-privilege scopes, `aud` checks everywhere.
- Prefer `private_key_jwt`/mTLS/workload identity over shared secrets; rotate regularly.
- Inventory of clients with owners; disable unused ones.
- Alerts on new client IDs calling an API, or unusual call patterns.

## Q46. How would you manage client secrets and other credentials across development, testing, and production?

### Principles

1. **Never in source control** (including `application-dev.yml` with real values, test fixtures, Dockerfiles).
2. **Different credentials per environment**; production secrets never used outside production.
3. **Least privilege** and **one credential per service**.
4. **Short-lived and rotated**, ideally **no static secrets at all** (workload identity).
5. **Audited access**.

### By environment

| Environment | Approach |
|---|---|
| **Developer machine** | Local fakes (Testcontainers, WireMock, local Keycloak), throwaway credentials; secrets in a local `.env` ignored by Git or fetched from a dev vault with personal SSO |
| **CI / test** | Secrets injected by the CI system's secret store (GitHub Actions secrets, OIDC federation to cloud instead of long-lived keys); test-only accounts |
| **Staging / production** | Central secret manager: **HashiCorp Vault**, **AWS Secrets Manager**, Azure Key Vault, GCP Secret Manager; delivered at runtime |

### Delivery to Spring Boot apps

```yaml
spring:
  config:
    import:
      - "optional:configtree:/var/run/secrets/app/"   # Kubernetes Secret as files
      # or: "aws-secretsmanager:prod/orders-api"           (Spring Cloud AWS)
      # or: "vault://secret/orders-api"                    (Spring Cloud Vault)
```

- Kubernetes: External Secrets Operator / Secrets Store CSI driver syncing from the cloud secret manager; enable **encryption at rest** for etcd.
- **Dynamic secrets**: Vault issues per-pod database credentials with a TTL.
- **Workload identity**: AWS IRSA / EKS Pod Identity, GCP Workload Identity, Azure Workload Identity give pods cloud access with **no stored key**.

### Rotation

- Support **two valid secrets at once** (old + new) so rotation needs no downtime.
- Automate rotation (Secrets Manager rotation Lambdas, Vault leases).

### Detection

- **Secret scanning** in pre-commit hooks and CI (gitleaks, GitHub secret scanning with push protection).
- Alerts on secret access anomalies.

## Q47. How would you store user identity information and protect credentials when deploying on AWS?

### Identity options

| Option | When |
|---|---|
| **Amazon Cognito user pools** | Managed user directory: sign-up/sign-in, MFA, password policies, OIDC/OAuth tokens, social and SAML federation |
| **IAM Identity Center** | Workforce (employee) SSO to AWS and apps |
| Self-managed (Keycloak on EKS/RDS) | Full control, more operations |
| External IdP (Okta, Entra ID) | Already used by the company |

### If you store users yourself (RDS/Aurora)

- Passwords: **Argon2id/bcrypt** hashes only (Q14); never reversible.
- Personal data (email, phone, address): **encryption at rest** (RDS with KMS), plus **field-level encryption** for highly sensitive values (national ID) using **AWS KMS** envelope encryption (data keys via the AWS Encryption SDK).
- Searchable sensitive fields via HMAC "blind indexes".
- Separate **identity data** from **business data** (different schema/database, different access roles).

### Protecting credentials on AWS

| Concern | AWS service / practice |
|---|---|
| Application secrets (DB passwords, client secrets, API keys) | **Secrets Manager** with automatic rotation (RDS integration); or Parameter Store SecureString |
| App access to AWS | **IAM roles**: EKS Pod Identity / IRSA, ECS task roles, EC2 instance profiles. **No access keys** in code or environment variables |
| Database auth | **IAM database authentication** for RDS/Aurora, or Secrets Manager rotation |
| Encryption keys | **KMS** customer-managed keys, key policies, automatic rotation; CloudHSM for strict compliance |
| JWT signing keys | KMS asymmetric keys (sign without exporting the private key) |
| Network | Private subnets, VPC endpoints for Secrets Manager/KMS, security groups |
| TLS certificates | **ACM** |
| Audit | **CloudTrail** (who read which secret, used which key), GuardDuty, Security Hub |
| Data protection | Macie to discover sensitive data in S3; S3 Block Public Access; bucket encryption |

### Spring Boot integration

**Spring Cloud AWS** imports Secrets Manager and Parameter Store values as property sources (`spring.config.import=aws-secretsmanager:...`) using the pod's IAM role.

## Q48. A secret appears in application logs. What immediate containment and recovery steps would you take?

### Immediate containment (minutes)

1. **Treat it as compromised.** Anything readable by log viewers, log pipelines and backups may have been copied.
2. **Rotate / revoke the secret** at its source: new database password, new client secret, revoke API key, revoke tokens. Deploy the new value (secret manager makes this fast).
3. **Stop the leak**: hotfix the logging code or raise the log level for that logger; or apply a log pipeline filter that drops/masks the pattern.
4. **Restrict access** to the affected log indexes while cleanup happens.

### Assess impact (hours)

- **Scope**: which systems logged it, since when (search logs for the pattern), where logs were shipped (SIEM, third-party log SaaS, backups, developer laptops, support tickets).
- **Use of the secret**: check audit logs of the target system (CloudTrail, DB audit, IdP logs) for unusual access **during the exposure window**.
- Data accessed → involve security/privacy teams; regulatory notification if personal data was exposed.

### Clean up

- **Purge or redact** the secret from log stores and indexes where possible (Elasticsearch delete-by-query, log vendor tools); expire affected backups according to policy.
- Remove from any tickets, chats, or screenshots.

### Recover and prevent (days)

- **Root cause**: e.g. logging a whole request object with an `Authorization` header, `toString()` on a config class, exception message containing a connection string, debug logging left on.
- Fixes:
  - Masking in the logging layer (Logback converters/`MaskingJsonGeneratorDecorator`, structured logging with field allow-lists).
  - Mark secret types: wrap secrets in a `Secret` class whose `toString()` returns `****`; Spring Boot sanitises `/actuator/env` values.
  - Tests that fail if known secret patterns appear in logs.
  - Secret scanning on log streams (detect and alert).
- **Blameless post-incident review** with action items and owners.

## Q49. How would you prevent credentials, tokens, and sensitive user information from leaking through logs or error responses?

### In logs

| Practice | Example |
|---|---|
| **Structured logging with explicit fields** | Log `orderId`, `customerId`, not `request.toString()` |
| **Never log headers wholesale** | Redact `Authorization`, `Cookie`, `Set-Cookie`, `X-API-Key` |
| **Mask known sensitive fields** | `password`, `cardNumber`, `cvv`, `pan`, `ssn`, `iban`, `token`, `secret` → `****`, card shows last 4 digits only |
| **Safe `toString()`** | Records/DTOs containing secrets override `toString()`; Lombok `@ToString.Exclude` |
| **No secrets in URLs** | Query strings appear in access logs; tokens only in headers |
| **Exception messages** | Don't build exception messages from secrets or full payloads (JDBC URLs with passwords) |
| **Debug levels** | Production at INFO; temporary DEBUG with expiry |
| **Tracing attributes** | Don't add personal data or tokens as span attributes |
| **Central filters** | Log pipeline (Fluent Bit/Logstash) applies masking rules as a second line of defence |
| **Tests and scanning** | Unit tests for masking; secret scanners on logs |

### In error responses

- **Generic messages** for unexpected errors: `"Unexpected error"` + `traceId`; details only in server logs.
- Boot defaults: `server.error.include-stacktrace=never`, `include-message=never`, `include-binding-errors=never` (enable only what is safe).
- No SQL, class names, stack traces, internal hostnames, or **other users' data** in messages.
- **Authentication errors** don't reveal whether the user exists ("Invalid username or password").
- Validation errors don't echo back sensitive input values.
- Consistent `404` for objects the caller may not access (no existence leaks).

### Organisational controls

- Data classification (what is "sensitive"), documented logging standards, code review checklists.
- Least-privilege access to log systems; retention limits.

## Q50. Describe your project's complete authentication and authorization design. Explain its trust boundaries, token or session lifecycle, permission checks, and handling of failures.

*(Below is a model answer for a typical e-commerce/banking-style platform. Adapt names and numbers to your real project.)*

### Step 1: Clarify requirements (the context to describe first)

- Clients: customer web app (SPA), mobile apps, partner APIs, internal admin portal.
- About 40 Spring Boot microservices on Kubernetes (EKS), API gateway at the edge.
- Requirements: SSO for staff, MFA for customers on sensitive actions, partner access with limited scopes, auditability (PCI DSS / RBI-style rules), no shared secrets in code.

### Step 2: Estimate scale

- 1 million daily users, peak 8,000 API requests/s, 150 logins/s at peak, 20 partners.
- **What this tells us:** local JWT validation in services, an autoscaled identity provider, cached permissions, and the identity provider outside the request hot path.

### Step 3: High-level design

```text
TRUST BOUNDARY 1: Internet
  Browser (SPA) --cookie--> BFF (Spring Boot: oauth2Login, Spring Session/Redis, CSRF)
  Mobile app    --Bearer (Auth Code + PKCE, tokens in Keychain/Keystore)-->
  Partner       --Bearer (client credentials, private_key_jwt, mTLS)-->
                         |
                    API Gateway (WAF, rate limits, JWT validation, routing)
TRUST BOUNDARY 2: Cluster (zero trust: mesh mTLS between all pods)
                         |
        Services: Spring Security resource servers
          - validate JWT (iss, aud=service, exp, signature, cached JWKS)
          - URL rules (scopes) + method rules (@PreAuthorize permissions)
          - resource ownership in queries
        Service-to-service: token exchange (user context) or client credentials (jobs)
TRUST BOUNDARY 3: Data
  Databases (IAM auth / Vault dynamic creds), KMS for keys, Secrets Manager
Identity provider: Keycloak cluster (or Cognito) - users, MFA, staff SSO via SAML/OIDC
```

### Step 4: Deep dive

**Token/session lifecycle**

| Item | Lifetime | Notes |
|---|---|---|
| Access token (JWT, RS256/ES256, `aud` per API) | 10 min | Claims: `sub`, `scope`, `tenant`, `acr` (MFA level) |
| Refresh token | 30 min idle, 12 h absolute (customers); rotation with reuse detection | Stored server-side in BFF; Keychain/Keystore on mobile |
| BFF session cookie | HttpOnly, Secure, SameSite=Lax; 15 min idle | CSRF token for state changes |
| Partner tokens | 15 min, client credentials | One client per partner, scoped |
| Logout | BFF session invalidated + refresh token revoked + OIDC RP-initiated logout | |

**Permission checks (three levels)**

1. **Gateway**: route requires a valid token and a coarse scope.
2. **Service URL/method rules**: `SCOPE_orders.write`, permissions from roles (role → permission mapping in the IdP or a permission service, cached 60 s).
3. **Object-level**: queries filtered by `customerId`/`tenantId` from the token; PostgreSQL RLS for multi-tenant data; admin actions need `acr=mfa` (step-up) and are audited.

**Failure handling**

| Failure | Behaviour |
|---|---|
| Invalid/expired token | `401` with `WWW-Authenticate`; clients refresh once, then re-login |
| Missing permission | `403` with Problem Details code `ACCESS_DENIED` (no internal details) |
| Not owner | `404` (no existence leak) |
| IdP down | APIs keep working on valid tokens; login/refresh fail gracefully with retry messaging |
| JWKS unreachable | Cached keys keep working; alert |
| Suspicious activity | Rate limits, account lock after N failures, alerts to SOC, token revocation via denylist event |
| Leaked credential | Runbook: rotate in Secrets Manager, revoke tokens, audit (Q48) |

**Audit and monitoring**

Login successes/failures, MFA events, permission changes, admin actions, 401/403 rates per client and per instance; security dashboards and alerts.

### Step 5: Trade-offs and bottlenecks

| Decision | Why | Cost |
|---|---|---|
| BFF for web | Tokens never in the browser | Extra service, session store |
| JWT with 10-min lifetime | Scales, no auth server on hot path | Revocation delay (mitigated by denylist for emergencies) |
| Permissions not embedded in tokens | Changes apply within a minute | Permission lookup + cache per service |
| Mesh mTLS + tokens | Defence in depth | Operational complexity of the mesh |
| Managed/clustered IdP | Proven security features | Cost / operations |

### Before/after: how an answer sounds

**Before**

> "We use JWT with Spring Security and roles."

**After**

> "The browser talks to a BFF with an HttpOnly session cookie; mobile apps use Authorization Code with PKCE; partners use client credentials with private-key authentication. The gateway and every service validate short-lived JWTs locally with audience checks. Authorization is layered: scopes at the URL, permissions at methods, ownership in queries and row-level security. Failures return 401/403/404 without leaking details, and every security event is audited."

### Remember this

**Describe it by boundaries: who is trusted where, what crosses each boundary, how long it lives, and who checks what.**

### Quick self-check

A support agent's role is removed in the identity provider. How long until they lose access in your design?

*(Answer: At most about a minute for permission checks, because permissions are looked up and cached for 60 seconds rather than embedded in tokens. Their refresh token can also be revoked, so they cannot get new tokens.)*
