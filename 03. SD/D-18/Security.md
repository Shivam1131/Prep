# System Design Study Notes

**Day 18: Security**

## Syllabus for Day 18: Security

Security questions come up in almost every senior interview, often as a follow-up: "How does the user log in?", "How does service A prove who it is to service B?", "Where do you keep the card numbers?" Today gives you the building blocks to answer them **specifically**, with the trade-offs, instead of saying "we'll use JWT and HTTPS."

Each day follows the same 2-hour split: 45 min learn, 45 min practice, 30 min notes.

### Topics

- Authentication vs authorization
- Sessions vs tokens, JWT strengths and weaknesses, refresh tokens
- OAuth2 and OpenID Connect flows (authorization code in particular)
- RBAC vs ABAC
- mTLS and service-to-service security
- Secrets management and key rotation
- Encryption at rest and in transit
- Common attacks and defences: injection, XSS, CSRF, SSRF, DDoS
- Sensitive data: PII handling, tokenization, audit logs, compliance basics (PCI-DSS idea)

### Practice

- Design the login and token flow for a web app, a mobile app, and a backend service calling another backend service.
- Decide how to store and protect card data, or why you'd avoid storing it at all.

### You're done when

You can explain why long-lived JWTs are risky and how you'd handle logout and revocation.

## Concept 1: Authentication vs Authorization

### The idea in one line

**Authentication (AuthN)** answers "**who are you?**" by checking credentials. **Authorization (AuthZ)** answers "**what are you allowed to do?**" by checking permissions for a specific action on a specific resource. They're separate steps, done by different parts of the system, and mixing them up causes some of the most common security bugs.

### Simple example: a hotel

- At **check-in**, the receptionist checks your **passport** against the booking. That's **authentication**: proving who you are.
- You get a **key card**. It opens **your room, the gym and the pool**, but **not** other guests' rooms or the staff kitchen. That's **authorization**: what you're allowed to do.

Being a real, checked-in guest doesn't mean you can enter room 312. A hotel that only checks "is this a valid key card?" and not "is it the key card **for this room**?" has a serious problem.

### Side by side

|   | Authentication | Authorization |
|---|---|---|
| Question | Who are you? | What can you do? |
| Happens | **First** | **After** authentication, on **every** action |
| Input | Credentials: password, passkey, OTP, certificate, token | Identity + **action** + **resource** + context |
| Output | An identity (user ID, client ID) | Allow or deny |
| Failure response | **401 Unauthorized** (really means "unauthenticated") | **403 Forbidden** |
| Typical place | Identity provider, login service, API gateway token check | **Each service**, close to the data, plus gateway coarse checks |
| Examples | Login with password + MFA, OAuth/OIDC, mTLS certificate | "Can user 42 view order 1001?", "Can this service call /refunds?" |

### Authentication: proving identity

| Factor | Examples | Notes |
|---|---|---|
| **Something you know** | Password, PIN | Weakest alone: reused, phished, leaked |
| **Something you have** | Phone (authenticator app, push), security key, smart card | Strong. SMS codes are weaker (SIM swapping) |
| **Something you are** | Fingerprint, face | Usually unlocks a device key rather than being sent anywhere |

| Practice | Why |
|---|---|
| **MFA** (multi-factor) | Stolen passwords alone aren't enough |
| **Passkeys / WebAuthn** | Phishing-resistant: a key pair on the device, bound to the site, no shared secret |
| **Store passwords with a slow hash** (**Argon2id, bcrypt, scrypt**), salted | A database leak doesn't reveal passwords quickly. Never plain text, never fast hashes like MD5/SHA-256 alone |
| **Rate limit and lock out** login attempts | Stop brute force and credential stuffing (Day 13) |
| **Use an identity provider** rather than building it | Keycloak, Auth0/Okta, AWS Cognito, Microsoft Entra ID. Auth is easy to get subtly wrong |
| **Machine identity** for services | Certificates (mTLS) or client credentials, never shared user passwords (Concepts 3, 5) |

### Authorization: deciding access

#### Where checks go wrong: broken object-level authorization

The **most common API vulnerability** (top of the **OWASP API Security Top 10**) is checking that a user is **logged in**, but not that they **own** the thing they're asking for:

```
GET /api/orders/1001     ← user 42 is logged in, so... return order 1001?
                           Order 1001 belongs to user 77!
```

```
// Wrong: only authentication
@GetMapping("/orders/{id}")
public Order get(@PathVariable String id) {
    return orderRepo.findById(id).orElseThrow();
}

// Right: authorization on the object
@GetMapping("/orders/{id}")
public Order get(@PathVariable String id, @AuthenticationPrincipal Jwt jwt) {
    Order o = orderRepo.findById(id).orElseThrow(NotFound::new);
    if (!o.customerId().equals(jwt.getSubject()) && !hasRole(jwt, "SUPPORT")) {
        throw new NotFound();   // 404 (not 403) to avoid revealing that it exists
    }
    return o;
}
```

Or in the query itself: `findByIdAndCustomerId(id, userId)`.

#### Principles

| Principle | Meaning |
|---|---|
| **Least privilege** | Give only the permissions needed, for only as long as needed |
| **Deny by default** | No rule allowing it → denied |
| **Check on every request, server-side** | Never trust the client to hide buttons. Attackers call the API directly |
| **Check close to the data** | The service that owns the data knows the ownership rules. The gateway can do **coarse** checks (valid token, right scope) |
| **Separate duties** | The person who requests a refund shouldn't approve it |
| **Log authorization decisions** for sensitive actions | Audit trail (Concept 9) |

#### Layers of authorization in a microservice system

| Layer | Checks | Example |
|---|---|---|
| **API gateway** | Token is valid, not expired, has the right **scope/audience** for this API | `orders:read` scope required for `GET /orders/**` |
| **Service (endpoint)** | Role or permission for the operation | Only `ROLE_SUPPORT` can call `POST /refunds` |
| **Service (object)** | Ownership and attributes of the specific resource | Order belongs to this customer, or to this tenant |
| **Data layer** | Row-level security, tenant filters | PostgreSQL **row-level security** by `tenant_id` |
| **Service-to-service** | Which **service** may call which endpoint | Only Order Service may call Payments `/charge` (mesh policy, Concept 5) |

### Before/after: how an answer sounds

**Before**

> "Users log in, and then they can access the API."

The interviewer will ask, "Can a logged-in user read someone else's orders by changing the ID in the URL?"

**After**

> "Authentication is handled by our identity provider with passwords hashed with Argon2, MFA, and passkeys as an option, and login attempts rate limited. The gateway validates the access token and checks coarse scopes. Authorization happens in each service on every request: endpoint-level permissions by role, and object-level checks against the data, for example the order query includes the customer ID or tenant ID, returning 404 if it doesn't match, so changing the ID in the URL reveals nothing. Sensitive actions like refunds need a support role and are audit-logged."

### Remember this

- **AuthN** = who you are (**401**). **AuthZ** = what you can do (**403**).
- Strong AuthN: **MFA, passkeys**, passwords hashed with **Argon2id/bcrypt**, rate-limited logins, a real **identity provider**.
- AuthZ on **every request, server-side**, **deny by default**, **least privilege**.
- The #1 API flaw: **broken object-level authorization**. Check the **specific resource**, not just "logged in."
- Layers: gateway (token, scopes) → service (role) → **object** (ownership, tenant) → data (row-level security).

### Quick self-check

A mobile app hides the "Delete account" button for non-admin users, so the team didn't add any check to `DELETE /api/users/{id}`. Why is this a serious bug, and how should it be fixed?

*(Answer: Hiding a button is **not** authorization: anyone can call the API directly (curl, a proxy, a modified app) and delete **any** user's account. The server must check, on every request: the caller is **authenticated**, has **permission** for this action (admin, or the user themselves for their own account), and the **target** is one they're allowed to act on. Deny by default, return 403 (or 404 for objects they shouldn't know about), require **re-authentication or MFA** for destructive actions, and **audit-log** them.)*

## Concept 2: Sessions vs Tokens, JWT Strengths and Weaknesses, Refresh Tokens

### The idea in one line

After login, the server needs to recognise the user on later requests. With **sessions**, the server keeps the login **state** and gives the browser a random **session ID** in a cookie. With **tokens** like **JWTs**, the server hands the client a **signed, self-contained** pass that any service can **verify without a lookup**. Self-contained tokens scale easily but are **hard to revoke**, so they're kept **short-lived** and paired with **refresh tokens**. Today's "done when" is about exactly that trade-off.

### Simple example: a cloakroom ticket vs a festival wristband

- **Session = cloakroom ticket.** You get a ticket with a **number**. The ticket itself means nothing: the attendant **looks up** the number in their book to find your coat. If your ticket is stolen, the attendant can **cross it out** in the book, and it's instantly useless.
- **JWT = festival wristband.** It's printed with your name, ticket type ("VIP") and the dates, with a **tamper-proof seal**. Any gate can **check it by looking at it**, with no phone call to the box office. Fast and simple. But if someone steals a VIP wristband, **every gate will accept it until it expires**, because no gate checks a central list.

### Server-side sessions

```
1. POST /login (password OK)
2. Server creates session: sess_8f3a… → { userId: 42, roles: [...], expires: ... }
   stored in Redis (shared by all app servers)
3. Response: Set-Cookie: SESSION=sess_8f3a…; HttpOnly; Secure; SameSite=Lax
4. Every request: browser sends the cookie → server looks up the session in Redis
5. Logout: delete the session from Redis → immediately invalid
```

| Strengths | Weaknesses |
|---|---|
| **Instant revocation**: delete the session | A **lookup on every request** (Redis: fast, but another dependency) |
| Session ID is **opaque**: reveals nothing | Shared session store needed for many servers (Spring Session + Redis) |
| Small cookie | Cookies are tied to **browsers and domains**. Less natural for mobile apps and third-party APIs |
| Easy to change permissions mid-session | CSRF protection needed for cookies (Concept 8) |

### Tokens and JWT

A **JWT** (JSON Web Token) has three parts, base64url-encoded and separated by dots: **header.payload.signature**.

```
Header:   { "alg": "RS256", "kid": "key-2026-11" }
Payload:  { "iss": "https://auth.shop.com", "sub": "user-42", "aud": "orders-api",
            "exp": 1764410400, "iat": 1764409500, "jti": "a1b2c3",
            "scope": "orders:read orders:write", "tenant": "t-7" }
Signature: RSA signature over header + payload, by the auth server's PRIVATE key
```

| Claim | Meaning |
|---|---|
| `iss` | Issuer: who created it |
| `sub` | Subject: the user (or client) ID |
| `aud` | Audience: which API it's meant for |
| `exp`, `iat`, `nbf` | Expiry, issued-at, not-before |
| `jti` | Unique token ID (useful for revocation lists) |
| `scope` / roles | What it allows |

**Verifying:** any service fetches the issuer's **public keys** (a **JWKS** endpoint), checks the **signature**, `iss`, `aud`, `exp`, and the **algorithm**, then trusts the claims. **No database lookup.**

**Important: a JWT is signed, not encrypted.** Anyone holding it can **read** the payload. Never put secrets or sensitive personal data in it.

#### JWT strengths

| Strength | Why |
|---|---|
| **Stateless verification** | Any service checks it with a public key. No shared session store, scales easily |
| **Works across services and domains** | Natural for APIs, mobile apps, microservices |
| **Carries claims** | User ID, scopes, tenant, available without extra calls |
| **Asymmetric signing** (RS256, ES256) | Only the auth server can **create** tokens. Services can only **verify** |

#### JWT weaknesses

| Weakness | Detail |
|---|---|
| **Hard to revoke** | Valid until `exp`, wherever it's presented. Logout, password change or a ban doesn't stop it by itself |
| **Stale claims** | Roles and permissions are frozen at issue time. Remove someone's admin role, and their token still says admin |
| **Theft = full access** until expiry | A stolen token (XSS, logs, a malicious browser extension) works for anyone |
| **Size** | Larger than a session ID, sent with every request |
| **Easy to implement wrongly** | Accepting `alg: none`, confusing HS256/RS256 keys, not checking `aud` or `exp`. Use a well-tested library |
| **Readable payload** | Don't put PII or secrets in it |

### Refresh tokens

The fix for "hard to revoke" is to make **access tokens short-lived** and use a separate **refresh token** to get new ones.

|   | Access token | Refresh token |
|---|---|---|
| Used for | Calling APIs | Getting **new access tokens** from the auth server |
| Lifetime | **Short**: 5 to 15 minutes | Longer: hours to weeks (with limits) |
| Sent to | Every API call | **Only** the auth server's token endpoint |
| Format | Often JWT (stateless) | Usually **opaque**, stored **server-side** (so it **can** be revoked) |
| Where kept (browser) | Memory, or not at all with a BFF | **HttpOnly, Secure cookie**, or kept server-side in a BFF |

```
Access token expires (every ~10 min)
  → client calls POST /oauth/token  grant_type=refresh_token
  → auth server checks the refresh token in ITS DATABASE:
       revoked? user disabled? password changed? → refuse → user must log in again
       OK → issue new access token (+ a NEW refresh token: rotation)
```

#### Refresh token rotation

Each time a refresh token is used, issue a **new** one and invalidate the old. If an **old** refresh token is ever used again, that means it was **stolen**, so **revoke the whole family** of tokens for that session and force a new login.

### Today's "done when": why long-lived JWTs are risky, and how to handle logout and revocation

#### Why long-lived JWTs are risky

| Risk | Example |
|---|---|
| **Can't take them back** | A token valid for 30 days stays valid for 30 days after logout, a password reset, or an account ban |
| **Theft window is huge** | A token leaked in a log file or stolen by XSS gives an attacker **weeks** of access |
| **Stale permissions** | A fired employee's token still carries `role: admin` until it expires |
| **No server knowledge** | Since nothing is looked up, the server can't see or stop active use |
| **Key compromise** | If the signing key leaks, every token signed with it is trusted until rotated (Concept 6) |

#### How to handle logout and revocation

| Technique | How it works | Trade-off |
|---|---|---|
| **1. Short-lived access tokens** (5 to 15 min) | Limits how long any token is useful | More refresh calls |
| **2. Revocable refresh tokens, stored server-side** | Logout **deletes/revokes the refresh token**. The access token dies within minutes and can't be renewed | Up to one access-token lifetime of continued access after logout |
| **3. Refresh token rotation + reuse detection** | Detects stolen refresh tokens and revokes the session | Must handle concurrent refreshes carefully |
| **4. Denylist of revoked tokens** (by `jti` or session ID) | Gateway checks a fast store (Redis) for revoked IDs, kept only until each token's `exp` | Adds a **lookup** (partly undoing statelessness), but the list is small |
| **5. Per-user "tokens valid after" timestamp** | On password change or "log out everywhere," store `revokedBefore = now`. Reject tokens with `iat` earlier than that | One small lookup per user (cacheable) |
| **6. Token introspection / opaque tokens** for high-risk APIs | API asks the auth server "is this token still active?" (RFC 7662), or uses **opaque** tokens checked centrally | Central dependency and latency, but **instant** revocation |
| **7. Event-driven revocation** | Auth server publishes `SessionRevoked`; gateways update their local denylists | Near-instant, no per-request remote call |
| **8. Sender-constrained tokens** (DPoP, mTLS-bound tokens) | Token works only with the client's private key | A stolen token alone is useless. More complex clients |
| **9. Rotate signing keys** (`kid`) on compromise | Invalidates everything signed with the old key | Everyone must log in again |

**Logout flow, put together:**

```
User clicks "Log out"
  1. Client calls POST /logout  (BFF or auth server)
  2. Auth server REVOKES the refresh token (and the session) in its DB
  3. Optional: add the access token's jti to the denylist until its exp (≤ 10 min)
  4. Client deletes tokens from memory; BFF clears its cookie
  5. Any refresh attempt → refused. Any access token → expires within minutes
     (or is rejected immediately if the denylist is checked)
"Log out of all devices" / password change:
  set revokedBefore = now for the user → all sessions' refresh tokens revoked,
  and gateways reject access tokens issued before that time
```

#### How to say it in an interview

> "A JWT is self-contained, so services accept it until it expires without asking anyone. If it lives for days, logout, a password reset or removing someone's admin role doesn't take effect, and a stolen token gives an attacker days of access. So access tokens live about 10 minutes and are refreshed with an opaque refresh token stored server-side. Logout revokes the refresh token, so the session can't be renewed, and the access token dies within minutes. For immediate cut-off, like a compromised account, gateways check a small Redis denylist of revoked token IDs, or a per-user 'revoked before' timestamp, kept only until those tokens expire. Refresh tokens rotate on every use, and reuse of an old one revokes the whole session. For the most sensitive operations we can use introspection or sender-constrained tokens."

### Choosing: sessions or tokens?

| Situation | Good choice |
|---|---|
| **Traditional web app**, same domain | **Server-side sessions** with secure cookies (simple, instant revocation) |
| **SPA + APIs** | A **BFF** holding tokens server-side, with a session cookie to the browser (Concept 3) |
| **Mobile apps** | OAuth/OIDC with **short access tokens + refresh tokens** in secure device storage (Keychain/Keystore) |
| **Microservices** | **JWT access tokens** verified locally by each service (plus mTLS between services) |
| **Third-party API clients** | OAuth2 tokens with scopes, or API keys for simple cases |

### Before/after: how an answer sounds

**Before**

> "We'll use JWTs that expire after 30 days so users don't have to log in often."

The interviewer will ask, "A user's laptop is stolen and they reset their password. What happens to the token on the stolen laptop?"

**After**

> "Users stay logged in through a 30-day refresh token, but the JWT access token lives only 10 minutes. The refresh token is opaque and stored in the auth server's database, rotated on every use, so a password reset revokes all of that user's refresh tokens and sets a 'revoked before' timestamp the gateways check, so even the 10-minute access token is rejected. Gateways verify JWT signatures locally with cached JWKS keys, check issuer, audience and expiry, and only consult the small Redis denylist for revoked IDs."

### Remember this

- **Sessions:** opaque ID in a cookie, state on the server. **Instant revocation**, needs a lookup.
- **JWT:** signed, self-contained, **verified locally** (JWKS). Scales well. **Signed, not encrypted.**
- JWT weaknesses: **hard to revoke, stale claims, theft = access until expiry**, easy to misuse.
- **Access tokens short** (5 to 15 min), **refresh tokens** long, **opaque, server-side, rotated**, with **reuse detection**.
- **Logout/revocation:** revoke the refresh token; for instant cut-off, a **denylist by** **`jti`** or a **per-user revoked-before time**; introspection or **sender-constrained** tokens for high risk.
- Long-lived JWTs are risky because you **can't take them back**.

### Quick self-check

An admin removes a user's `ADMIN` role at 10:00. The user's JWT (issued at 09:55, valid 24 hours) has `"roles": ["ADMIN"]`. What happens, and what would you change?

*(Answer: Every service that trusts the JWT's claims still treats the user as **admin until 09:55 tomorrow**, because the token is self-contained and nothing is checked centrally. Changes: make access tokens **short-lived** (around 10 minutes) so new tokens get the **current** roles at refresh; on **role changes**, revoke the user's refresh tokens or set a **revoked-before** timestamp so gateways reject older tokens; and for very sensitive permissions, look up the **current** role server-side (or use introspection) instead of trusting a token claim.)*

## Concept 3: OAuth2 and OpenID Connect (Authorization Code Flow in Particular)

### The idea in one line

**OAuth 2.0** is a standard for letting an application get **limited access** (an **access token** with **scopes**) to an API on a user's behalf, **without** the app ever seeing the user's password. **OpenID Connect (OIDC)** adds a **login** layer on top: an **ID token** that says **who the user is**. For web and mobile apps, the right flow is **Authorization Code with PKCE**; for one backend calling another, it's **Client Credentials**.

### Simple example: a hotel valet key

You arrive at a hotel and give the valet a **valet key**, not your full key. It can **start and park the car**, but can't open the boot or glovebox, and it only works today.

- You never hand over your **master key** (your password).
- The valet gets **limited permission** (scopes: "drive, park") for a **limited time** (expiry).
- The hotel desk (**authorization server**) checks your ID and issues the valet key; the car (**resource server**) accepts it.

And OIDC is like the desk also giving the valet a **name badge** saying "this car belongs to Priya Sharma": proof of **identity**, not just permission.

### The roles

| Role | Meaning | Example |
|---|---|---|
| **Resource owner** | The user who owns the data | Priya |
| **Client** | The app that wants access | Your web app, mobile app, or a partner's app |
| **Authorization server** (identity provider) | Authenticates the user, gets consent, **issues tokens** | Keycloak, Auth0/Okta, Cognito, Entra ID, Google |
| **Resource server** | The API that accepts access tokens | Orders API |

| Token | Purpose | For whom |
|---|---|---|
| **Access token** | Call APIs, with **scopes** (`orders:read`) | The **resource server** (API) |
| **Refresh token** | Get new access tokens (Concept 2) | The **authorization server** only |
| **ID token** (OIDC) | **Who logged in**: `sub`, name, email, `auth_time`. Always a JWT | The **client** app. **Never** send it to APIs as an access token |

| Client type | Can keep a secret? | Examples |
|---|---|---|
| **Confidential** | **Yes** (runs on a server) | Server-side web app, BFF, backend service |
| **Public** | **No** (code runs on the user's device) | SPA in the browser, mobile app, desktop app |

### The Authorization Code flow with PKCE

```
1. User clicks "Log in". The client:
     generates code_verifier (random secret)
     code_challenge = SHA256(code_verifier)
     redirects the browser to the Authorization Server:
       /authorize?response_type=code&client_id=web
         &redirect_uri=https://shop.com/callback
         &scope=openid profile orders:read
         &state=xyz&code_challenge=...&code_challenge_method=S256

2. Authorization Server shows its login page (password, MFA, passkey),
   checks the credentials, asks for consent.

3. Browser is redirected back:
     https://shop.com/callback?code=AUTH_CODE&state=xyz
   Client checks that state matches.

4. Client → Authorization Server (back channel):
     POST /token  grant_type=authorization_code, code=AUTH_CODE,
                  code_verifier=..., (client_secret if confidential)
   Server checks the code and that SHA256(verifier) == challenge
   ← { access_token, id_token, refresh_token, expires_in }

5. Client → API:  Authorization: Bearer <access_token>   (API verifies the JWT)
```

| Element | Why it exists |
|---|---|
| **Redirect to the auth server** | The **password is only ever typed into the auth server**, never the app |
| **Authorization code** | A short-lived, **one-time** code passed through the browser. The **tokens** are fetched in a separate **back-channel** call, not exposed in the URL |
| **PKCE** (Proof Key for Code Exchange) | Stops a **stolen code** from being used: only the client that created the `code_verifier` can exchange it. **Required for public clients**, recommended for all |
| **`state`** | Protects against **CSRF** on the callback (and carries app state) |
| **`nonce`** (OIDC) | Ties the ID token to this login request, preventing replay |
| **Exact redirect URI matching** | Stops codes being sent to an attacker's site |

#### Flows to avoid

| Flow | Why it's deprecated or discouraged |
|---|---|
| **Implicit** (tokens returned in the URL fragment) | Tokens leak via browser history, referrers, logs. Replaced by **Code + PKCE** (OAuth 2.0 Security BCP, OAuth 2.1 draft) |
| **Resource Owner Password Credentials** (app collects the password) | Defeats the point of OAuth, no MFA or SSO. Only for legacy migration |

### Client Credentials: service to service

When **no user** is involved, a backend authenticates **as itself**:

```
Order Service → POST /token  grant_type=client_credentials
                client_id=order-service, client authentication
                (private_key_jwt or mTLS preferred; client_secret at minimum)
                scope=payments:charge
             ← access_token (short-lived, aud=payments-api)
Order Service → Payments API  Authorization: Bearer <token>
```

Cache the token until shortly before it expires. Combine with **mTLS** (Concept 5) for strong service identity.

**Token exchange** (RFC 8693) is used when a service must call another **on behalf of the user**, exchanging the user's token for a new one with a narrower audience, instead of forwarding the original token everywhere.

### Practice: login and token flows for web, mobile, and service-to-service

#### 1. Web app (SPA or server-rendered): the BFF pattern

```
Browser ──(session cookie: HttpOnly, Secure, SameSite)──→ Web BFF (confidential client)

Web BFF:
  Auth Code + PKCE + client secret ──→ Auth server
  stores access/refresh tokens SERVER-SIDE (in its session store)
  calls APIs with  Authorization: Bearer <access token>
```

| Decision | Reason |
|---|---|
| The **BFF** (Day 12) is the OAuth client, not JavaScript in the browser | **Tokens never reach the browser**, so XSS can't steal them |
| Browser holds only an **HttpOnly, Secure, SameSite=Lax/Strict** session cookie | JavaScript can't read it. SameSite + CSRF tokens protect against CSRF |
| BFF refreshes tokens server-side | Short access tokens, invisible to the user |
| Logout: BFF revokes the refresh token, clears the session, and calls the auth server's **logout** endpoint (ends the SSO session) | Real logout, not just deleting a cookie |

(If the SPA must hold tokens itself, use Code + PKCE, keep access tokens **in memory only**, and use refresh token rotation. The BFF is the safer recommendation.)

#### 2. Mobile app

| Decision | Reason |
|---|---|
| **Authorization Code + PKCE**, via the **system browser** (ASWebAuthenticationSession on iOS, Custom Tabs on Android), using a library like **AppAuth** | Users type passwords into the trusted auth server page, which supports SSO, MFA and passkeys. Embedded web views are discouraged |
| App is a **public client**: **no client secret** in the app | Anything in the app can be extracted |
| Redirect via **claimed HTTPS links** (Universal Links / App Links) rather than custom schemes where possible | Prevents other apps intercepting the code |
| Store the refresh token in the **Keychain / Android Keystore** | Hardware-backed secure storage |
| **Short access tokens**, **rotating refresh tokens**, revocable on logout | Concept 2 |
| Optional: **app attestation** (App Attest, Play Integrity) | Makes it harder for fake apps to use your APIs |

#### 3. Backend service calling another backend service

| Decision | Reason |
|---|---|
| **mTLS** inside the mesh (Concept 5) | Encrypts traffic, proves **which workload** is calling |
| **Client Credentials** tokens with narrow **scopes** and **audience** (`aud=payments-api`, `scope=payments:charge`) | Application-level permission, auditable per client |
| Client authenticates with **`private_key_jwt`** or **mTLS-bound** credentials rather than a shared secret | No long-lived shared secrets to leak |
| When acting **for a user**, use **token exchange** or pass a separate user context, and **re-check authorization** in the callee | The callee knows both **who is calling** (service) and **for whom** (user) |
| Tokens cached until near expiry | Avoids calling the auth server on every request |
| Mesh **authorization policy**: only `order-service` may call `payments:/charge` | Defence in depth |

#### The whole picture

```
Web browser ─cookie─→ Web BFF ──Code+PKCE──→ Auth server (Keycloak / Auth0 / Cognito)
Mobile app  ──Code+PKCE (system browser)──→ Auth server
                 │ access token (10 min JWT) + rotating refresh token
                 ▼
            API Gateway: verify JWT (JWKS), iss, aud, exp, scopes, rate limits
                 ▼
            Order Service ──mTLS + client-credentials token (aud=payments)──→ Payments
                 each service: object-level authorization on every request
```

### Before/after: how an answer sounds

**Before**

> "The app sends the username and password to our API, which returns a JWT."

The interviewer will ask, "How does that support MFA, SSO and Google login? And where does the browser keep the token?"

**After**

> "Login uses OpenID Connect with Authorization Code and PKCE against Keycloak, so passwords and MFA only ever happen on the identity provider's page. For the web app, a BFF is the confidential client: it holds tokens server-side and gives the browser only an HttpOnly, SameSite session cookie, so XSS can't steal tokens. The mobile app uses the system browser via AppAuth, keeps no client secret, and stores a rotating refresh token in the Keychain or Keystore. Access tokens are 10-minute JWTs with scopes and an audience, verified at the gateway. Services call each other over mTLS with client-credentials tokens scoped to the target API, and each service still does object-level authorization."

### Remember this

- **OAuth2** = delegated, **scoped** access without sharing passwords. **OIDC** = OAuth2 + **login** (**ID token**).
- Roles: **resource owner, client, authorization server, resource server**. Clients are **confidential** or **public**.
- **Authorization Code + PKCE** for web and mobile. **`state`**, **`nonce`**, exact redirect URIs.
- **Avoid** the implicit and password grants.
- **Client Credentials** for service-to-service. **Token exchange** for on-behalf-of calls.
- Web: **BFF** keeps tokens server-side, browser gets an **HttpOnly cookie**. Mobile: **system browser**, **no secret**, **Keychain/Keystore**. Services: **mTLS + scoped client-credentials tokens**.
- **ID tokens are for the client; access tokens are for APIs.**

### Quick self-check

A team's single-page app uses the OAuth implicit flow and stores the access token in `localStorage`, valid for 24 hours. What are the risks, and what would you change?

*(Answer: The **implicit flow** returns tokens in the **URL**, where they can leak through history, referrers and logs, and it has no PKCE protection; it's **deprecated**. Tokens in **`localStorage`** can be read by **any JavaScript** on the page, so one **XSS** bug lets an attacker steal a token valid for **24 hours**. Change to **Authorization Code + PKCE**, ideally through a **BFF** that keeps tokens **server-side** and gives the browser an **HttpOnly, Secure, SameSite** cookie; make access tokens **short-lived** (around 10 minutes) with **rotating refresh tokens**; and add a strong **Content Security Policy** to reduce XSS risk.)*

## Concept 4: RBAC vs ABAC

### The idea in one line

**Role-Based Access Control (RBAC)** grants permissions to **roles** ("Support Agent," "Admin") and assigns roles to users: simple and easy to audit. **Attribute-Based Access Control (ABAC)** decides each request by evaluating **attributes** of the user, the resource, the action and the context ("support agents can view orders **in their own region**, **during working hours**"): far more precise, but harder to reason about. Most real systems use **roles for the broad strokes** and **attributes or relationships for the fine detail**.

### Simple example: a hospital

- **RBAC:** "**Nurses** can view patient charts. **Doctors** can view and edit charts and prescribe. **Receptionists** can view appointments." Your job title decides what you can do.
- **ABAC:** "A **doctor** can view a patient's chart **if the patient is on their ward**, **or** they're the patient's assigned doctor, **and** they're on shift, **or** it's an emergency (and the access is logged)." The decision depends on **who**, **what**, **which patient**, and **when**.

RBAC alone would let **every** nurse read **every** patient's chart. ABAC can restrict it to the patients they actually care for.

### RBAC

```
Users ──assigned──→ Roles ──granted──→ Permissions
Priya   →  SUPPORT_AGENT  → orders:read, refunds:request
Arjun   →  SUPPORT_LEAD   → orders:read, refunds:request, refunds:approve
Meera   →  ADMIN          → everything in the admin console
```

```
@PreAuthorize("hasAuthority('refunds:approve')")
@PostMapping("/refunds/{id}/approve")
public void approve(@PathVariable String id) { ... }
```

| Strengths | Weaknesses |
|---|---|
| **Simple** to understand, implement and **audit** ("who has ADMIN?") | **Coarse**: can't express "only their own region" or "only their own team's documents" |
| Matches how organisations think (job functions) | **Role explosion**: `SUPPORT_AGENT_UK`, `SUPPORT_AGENT_UK_NIGHT`, `SUPPORT_AGENT_DE`... |
| Supported everywhere (Spring Security, Keycloak, cloud IAM, Kubernetes RBAC) | Ownership checks ("my orders") still need extra logic |

### ABAC

A **policy** evaluates attributes:

| Attribute type | Examples |
|---|---|
| **Subject** (user) | Role, department, region, clearance, tenant, employment status |
| **Resource** | Owner, tenant, region, classification (public/confidential), status |
| **Action** | read, update, approve, export |
| **Environment** (context) | Time, IP/network, device trust, MFA used recently, risk score |

```
Policy (pseudo-code):
  allow "refunds:approve" if
       user.role == "SUPPORT_LEAD"
   and user.region == refund.order.region
   and refund.amount <= user.approvalLimit
   and refund.requestedBy != user.id          // separation of duties
   and context.mfaWithinMinutes(15)
```

| Strengths | Weaknesses |
|---|---|
| **Fine-grained** and **context-aware** | Harder to **understand and audit** ("who can see this document?" requires evaluating policies) |
| Avoids role explosion: one rule with attributes replaces many roles | Needs **reliable attribute data** at decision time (performance and correctness) |
| Handles multi-tenancy, regions, data classification, time limits | Policies can become complex. Needs testing like code |

#### Policy engines (externalised authorization)

Instead of scattering `if` statements across services, many teams **externalise** policies:

| Tool | Notes |
|---|---|
| **Open Policy Agent (OPA)** | General-purpose policy engine, policies in **Rego**. Used for APIs, Kubernetes admission, and more |
| **AWS Cedar** (Amazon Verified Permissions) | A policy language designed for application authorization |
| **Keycloak Authorization Services**, Spring Security expressions | In-ecosystem options |
| **XACML** | An older, XML-based ABAC standard |

Architecture: services act as **Policy Enforcement Points** (PEP) that ask a **Policy Decision Point** (PDP), often running as a **sidecar or library** for low latency, with policies managed and versioned centrally.

### ReBAC: relationship-based access (worth knowing)

For "**who can see this document?**"-style questions in sharing apps:

| Model | Idea | Examples |
|---|---|---|
| **ReBAC** | Permission comes from **relationships** in a graph: user → member of → team → owner of → folder → contains → document | Google's **Zanzibar** paper (Google Drive, YouTube). Open-source: **OpenFGA**, **SpiceDB**, Ory Keto |

Good for **sharing, folders, organisations, nested groups**.

### Comparing them

|   | RBAC | ABAC | ReBAC |
|---|---|---|---|
| Decides by | User's **roles** | **Attributes** of user, resource, action, context | **Relationships** between users and objects |
| Granularity | Coarse | **Fine** | Fine, per object |
| Audit "who can do X?" | **Easy** | Hard | Medium (graph queries) |
| Typical use | Admin consoles, internal tools, cloud IAM basics | Multi-tenant SaaS, regulated data, context rules | Document sharing, social apps, collaboration |
| Risk | Role explosion | Policy complexity | Graph consistency and performance |

### A practical combined design

```
1. Coarse:  JWT scopes at the gateway       (orders:read required for /orders/**)
2. Role:    RBAC in the service             (SUPPORT_LEAD may approve refunds)
3. Object:  ownership / tenant check        (order.tenantId == user.tenantId)
4. Context: ABAC rule for sensitive actions (amount ≤ limit, same region, recent MFA,
                                            not the same person who requested it)
5. Data:    row-level security as a backstop (tenant_id filter in the database)
6. Audit:   log every sensitive decision     (who, what, which resource, allow/deny, why)
```

### Before/after: how an answer sounds

**Before**

> "We'll have admin and user roles."

The interviewer will ask, "Can a support agent in Germany see a UK customer's orders? Can they approve their own refund request?"

**After**

> "Roles give the broad permissions: support agents can view orders and request refunds, support leads can approve them. On top of that, attributes refine each decision: agents only see orders from their own tenant and region, approvals need the amount within the lead's limit, MFA in the last 15 minutes, and the approver must not be the requester. These rules live in OPA policies evaluated by a sidecar, versioned and tested like code, with every approval decision audit-logged. Customers' own access is ownership-based: their orders are queried by their user ID, with row-level security on tenant ID as a backstop."

### Remember this

- **RBAC:** users → **roles** → permissions. **Simple, auditable**, but **coarse** and prone to **role explosion**.
- **ABAC:** decisions on **subject, resource, action, environment** attributes. **Fine-grained, contextual**, harder to audit.
- **ReBAC:** permissions from **relationships** (Zanzibar, OpenFGA, SpiceDB). Great for sharing.
- Externalise policies with **OPA** or **Cedar**: services enforce, a policy engine decides.
- Combine: **scopes → roles → ownership/tenant → ABAC for sensitive actions → row-level security → audit**.

### Quick self-check

A B2B SaaS app has grown from 3 roles to 140, like `REPORT_VIEWER_EMEA_FINANCE` and `REPORT_VIEWER_APAC_SALES`, and nobody knows who can see what. How would you redesign the access model?

*(Answer: That's **role explosion**: roles are encoding **attributes** (region, department). Redesign with a few **functional roles** (REPORT_VIEWER, REPORT_EDITOR, ADMIN) plus **attributes** on users (region, department, tenant) and on reports (region, department, classification), evaluated by **ABAC policies** like "viewers can see reports whose region and department match their own." Put the policies in **OPA or Cedar**, versioned and tested, and add **audit logs** and an "**explain**" view of why access was granted. If reports are **shared** with specific people or teams, add **ReBAC** (OpenFGA/SpiceDB) for those relationships. Migrate gradually by mapping old roles to role + attributes.)*

## Concept 5: mTLS and Service-to-Service Security

### The idea in one line

Inside a system of many services, you can't assume that anything "inside the network" is trustworthy (**zero trust**). Each service needs a **strong identity**, every call should be **encrypted and mutually authenticated** with **mTLS**, and each service should be **authorised** to call only the specific endpoints it needs. Day 12 showed how a service mesh provides mTLS; today focuses on the **security reasoning** behind it.

### Simple example: office building passes

An old-style office has a **guard at the front door**, but once you're inside, any door opens. An intruder who slips in, or a contractor with a stolen badge, can walk into the server room.

A **zero-trust** office checks your pass at **every door**: the server room only opens for the infrastructure team's passes, the finance office only for finance. Passes **expire daily** and are **reissued** automatically each morning. Getting into the building doesn't get you everywhere.

### Why "inside the network" isn't safe

| Threat | Example |
|---|---|
| **A compromised service or pod** | An attacker exploits a vulnerable library in the image-resizing service, then calls the payments API from inside |
| **Lateral movement** | One foothold, then moving to more valuable systems |
| **Snooping on internal traffic** | Plain HTTP between services can be read by anyone with access to the network or a compromised node |
| **Spoofing** | A service pretends to be another (IP addresses change constantly in Kubernetes) |
| **Misconfiguration** | A test service accidentally pointed at production |

### TLS vs mTLS

|   | TLS (normal HTTPS) | mTLS (mutual TLS) |
|---|---|---|
| Server proves identity with a certificate | **Yes** | **Yes** |
| Client proves identity with a certificate | No | **Yes** |
| Traffic encrypted | Yes | Yes |
| Typical use | Browsers to websites | **Service to service**, partner B2B APIs, IoT devices |

```
Order Service (cert: spiffe://shop/ns/prod/sa/order-service)
   ── TLS handshake: both sides present certificates, both verify them
   ── against the trusted CA ──→
Payments Service (cert: spiffe://shop/ns/prod/sa/payments)
   → encrypted channel + Payments now KNOWS the caller is order-service
```

### Workload identity

The hard part of mTLS isn't the protocol, it's **managing certificates** for thousands of short-lived pods.

| Concept | Detail |
|---|---|
| **Workload identity** | An identity tied to **what the workload is** (namespace + service account), not its IP |
| **SPIFFE** | An open standard for workload identities, like `spiffe://shop.example/ns/prod/sa/payments`, in X.509 certificates (**SVIDs**) |
| **SPIRE** | A SPIFFE implementation that **attests** workloads (checks they are what they claim) and issues certificates |
| **Service mesh** (Istio, Linkerd, Day 12) | Issues, **rotates** (often every 24 hours or less) and checks certificates automatically, with sidecars doing mTLS transparently |
| **Short-lived certificates** | Hours to a day. A stolen certificate is useful only briefly, and revocation lists matter less |

### Authorizing service calls

mTLS answers "**who** is calling?" You still need "**is it allowed**?"

| Layer | Example |
|---|---|
| **Mesh authorization policy** | Istio `AuthorizationPolicy`: only principal `order-service` may `POST /charge` on `payments` |
| **Network policies** | Kubernetes `NetworkPolicy`: pods in `analytics` can't connect to `payments` at all |
| **Application tokens** | Client-credentials token with `aud=payments-api` and `scope=payments:charge` (Concept 3), so the app can check permissions and log the caller |
| **User context** | For calls on behalf of a user, pass a **token-exchanged** user token and **re-check** object-level authorization |

```
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata: { name: payments-charge, namespace: prod }
spec:
  selector: { matchLabels: { app: payments } }
  action: ALLOW
  rules:
    - from: [ { source: { principals: ["cluster.local/ns/prod/sa/order-service"] } } ]
      to:   [ { operation: { methods: ["POST"], paths: ["/charge"] } } ]
```

With a default **deny-all** policy, anything not explicitly allowed is blocked.

### Other service-to-service practices

| Practice | Why |
|---|---|
| **Separate service accounts** per service, with **least privilege** | A compromised service can only do what that one service could |
| **Cloud workload identity** (IRSA / EKS Pod Identity, GKE Workload Identity, Azure Workload Identity) | Pods get **short-lived cloud credentials** for S3, KMS, databases, without stored access keys |
| **Database credentials per service**, ideally **dynamic** (Vault, Concept 6) or IAM database auth | No shared admin password |
| **Egress control** | Restrict which external hosts services can call. Limits data exfiltration and SSRF damage (Concept 8) |
| **Signed and scanned images**, admission policies | Only trusted code runs (supply-chain security) |
| **Audit logs** of service calls to sensitive APIs | Investigations |

### mTLS for external partners

mTLS is also common for **B2B APIs** (banks, payment networks, open banking): each partner gets a client certificate, and the gateway requires it. Certificate-bound tokens (RFC 8705) can tie OAuth tokens to that certificate, so a stolen token alone is useless.

### Before/after: how an answer sounds

**Before**

> "Services are inside a private VPC, so they don't need authentication between them."

The interviewer will ask, "If an attacker compromises the image-resizing service, what stops them calling the payments API?"

**After**

> "We don't trust the network. Every pod gets a SPIFFE identity from the mesh, and all service-to-service traffic uses mTLS with certificates rotated daily, so traffic is encrypted and the callee knows exactly which workload is calling. A default-deny mesh policy allows only order-service to POST /charge on payments, and Kubernetes network policies stop other namespaces even connecting. Payments also requires a client-credentials token scoped to payments:charge and audits every call. Pods use cloud workload identity and dynamic database credentials, so there are no long-lived secrets to steal from the image-resizing service."

### Remember this

- **Zero trust:** "inside the network" isn't trusted. Authenticate and authorise **every call**.
- **mTLS:** both sides present certificates. **Encryption + caller identity**.
- **Workload identity** (SPIFFE/SPIRE, mesh): identity by service account, **short-lived, auto-rotated** certificates.
- Identity isn't permission: add **mesh authorization policies**, **network policies**, **scoped tokens**, and **object-level checks**, with **default deny**.
- Use **cloud workload identity** and **per-service, dynamic credentials**, plus **egress control**.

### Quick self-check

All internal services in a company call each other over plain HTTP inside a VPC, and every service uses the same database admin credentials from a shared config file. An attacker gets code execution in a low-value internal service. What can they do, and what would you change?

*(Answer: They can **read internal traffic** (plain HTTP), **call any internal API** (no service authentication or authorization), and use the **shared admin database credentials** to read or change **all data**: complete lateral movement. Changes: **mTLS** everywhere with **workload identities** (mesh or SPIRE) and **default-deny authorization policies** so each service can call only what it needs; Kubernetes **network policies**; **per-service, least-privilege database users**, ideally **dynamic credentials** from Vault or IAM auth; secrets in a **secrets manager**, not shared files; and **egress restrictions** plus **audit logs**.)*

## Concept 6: Secrets Management and Key Rotation

### The idea in one line

**Secrets** (database passwords, API keys, private keys, signing keys) must **never live in code, images or config files**. Keep them in a **secrets manager**, give each service access only to **its own** secrets, prefer **short-lived, dynamically generated** credentials, and **rotate** keys regularly and quickly after a leak, using **key IDs and overlap periods** so rotation causes **no downtime**.

### Simple example: office keys

A badly run office tapes the **master key under the doormat** (a secret in the Git repository). Everyone knows it's there, ex-employees too, and changing the lock means telling everyone.

A well-run office keeps keys in a **key safe** (secrets manager). Each person can only open **their own** slots, every key taken out is **logged**, temporary visitors get a **pass that expires at 6 p.m.** (dynamic credentials), and the locks are **changed regularly**, with old and new keys both working for a day during the switch (rotation with overlap).

### Where secrets leak

| Leak | Example |
|---|---|
| **Source code / Git history** | `password=…` committed once, removed later, still in history forever |
| **Container images** | Secrets baked into a Docker layer |
| **Environment variables printed in logs** | A crash dump or debug endpoint prints all env vars |
| **CI/CD logs** | A build script echoes a token |
| **Shared config files / wikis / chat** | "Here's the prod password" in a team channel |
| **Overly broad access** | Every service can read every secret |
| **Long-lived keys** | An AWS access key from 2019 that nobody knows is still used |

Automated **secret scanning** (GitHub secret scanning, gitleaks, trufflehog) in repositories and CI catches many of these.

### Secrets managers

| Tool | Notes |
|---|---|
| **HashiCorp Vault** (and OpenBao, its open-source fork) | Static secrets, **dynamic secrets** (database, cloud credentials on demand), PKI, encryption as a service, leases and revocation |
| **AWS Secrets Manager** / Parameter Store | Managed, with built-in rotation for RDS and others |
| **Azure Key Vault**, **Google Secret Manager** | Cloud equivalents |
| **Kubernetes Secrets** | Basic. Only base64 by default: enable **encryption at rest** (KMS provider), strict RBAC, or sync from an external manager with **External Secrets Operator** / Secrets Store CSI driver |

#### Good practices

| Practice | Why |
|---|---|
| **Identity-based access**: services authenticate to the secrets manager with their **workload identity** (Concept 5) | No "secret to get the secrets" |
| **Least privilege**: each service reads only its own paths | Limits damage from a compromise |
| **Audit every read** | Know who accessed what, and when |
| **Inject at runtime** (files in memory-backed volumes, or fetched by the app), not baked into images | Images stay safe to share |
| **Encrypt secrets at rest** inside the manager, backed by a **KMS/HSM** | Defence in depth |
| **Don't log secrets**: mask them in logs and error messages | Logs are widely accessible |

### Dynamic, short-lived credentials

Instead of one long-lived database password shared for years:

```
Payments pod starts
  → authenticates to Vault with its Kubernetes service account
  → Vault CREATES a database user just for this pod:
       user v-payments-7f3a, password random, privileges: payments schema only
       lease: 1 hour (renewable)
  → pod uses it; lease renewed while the pod runs
  → pod dies → lease expires → Vault DROPS the user automatically
```

| Benefit | Detail |
|---|---|
| **Nothing long-lived to steal** | Leaked credentials expire within hours |
| **Unique per instance** | Database audit logs show exactly which pod did what |
| **Instant revocation** | Revoke a lease and the credential stops working |

Similar: **IAM database authentication** (RDS, Cloud SQL) with short-lived tokens, and **cloud workload identity** instead of access keys.

### Key rotation

**Rotation** means replacing a key or secret with a new one on a schedule, and **immediately** after a suspected leak.

#### Rotating without downtime: overlap

```
Phase 1  Create the NEW key. Systems that VERIFY / DECRYPT accept OLD and NEW.
Phase 2  Switch systems that SIGN / ENCRYPT to the NEW key.
Phase 3  Wait until nothing uses the OLD key (tokens expired, data re-encrypted).
Phase 4  Retire the OLD key.
```

| Key type | How rotation works |
|---|---|
| **JWT signing keys** | Publish the new public key in the **JWKS** (with a new **`kid`**) **before** signing with it. Verifiers pick the key by `kid`. Remove the old key after the longest token lifetime has passed |
| **Database passwords** | Create a second credential (or user), switch apps, then remove the old one. Or use dynamic secrets so rotation is constant |
| **API keys for partners** | Allow **two active keys** per client so they can switch without an outage |
| **TLS certificates** | Automate issuance and renewal (**cert-manager**, ACME/Let's Encrypt, mesh CAs). Alert well before expiry |
| **Data encryption keys** | **Envelope encryption** (Concept 7): rotate the **key-encryption key** in KMS without re-encrypting all data; new data uses the new version |

| Rotation frequency (typical) | Example |
|---|---|
| **Hours to a day** | Mesh workload certificates, dynamic DB credentials |
| **Days to weeks** | Short-lived access tokens are effectively rotated constantly |
| **Months to a year** | JWT signing keys, KMS key versions (automatic yearly rotation is common), static API keys |
| **Immediately** | Any suspected compromise |

#### When a secret leaks: incident steps

1. **Revoke or rotate** the secret immediately (don't wait to investigate first).
2. **Check audit logs** for use of the leaked secret.
3. **Remove** it from wherever it leaked (rewrite Git history if needed, but assume it's already copied).
4. Find **how** it leaked and fix that (scanning, access, logging).
5. Practise rotation regularly, so doing it in an emergency is routine.

### Before/after: how an answer sounds

**Before**

> "The database password is in application.properties, encrypted with Jasypt."

The interviewer will ask, "Where's the decryption key? And how do you rotate the password without downtime?"

**After**

> "No secrets in code, images or config. Services authenticate to Vault with their Kubernetes service-account identity and get dynamic PostgreSQL credentials, unique per pod, limited to their own schema, with a one-hour lease that Vault revokes automatically. Third-party API keys sit in Vault with per-service read policies and every read audited. JWT signing keys rotate every six months: the new public key is published in JWKS with a new kid first, signing switches over, and the old key is removed once the longest token has expired. Certificates are issued and renewed by cert-manager, and a leaked secret is revoked first, investigated second."

### Remember this

- **Never** put secrets in **code, Git, images, plain config, logs, or chat**. Scan for them.
- Use a **secrets manager** (Vault, AWS/Azure/GCP managers). Access by **workload identity**, **least privilege**, **audited**. Inject at runtime.
- Prefer **dynamic, short-lived credentials** (Vault DB secrets, IAM DB auth, cloud workload identity).
- **Rotate** with **overlap**: accept old and new, switch signing/encryption, retire old. Use **`kid`** for JWT keys, two active API keys for partners, **automated** certificate renewal.
- On a leak: **revoke first**, then investigate.

### Quick self-check

A team needs to rotate the RSA key used to sign their JWT access tokens (valid 10 minutes). If they simply replace the private key and public key at the same moment, what breaks, and what's the right procedure?

*(Answer: Tokens signed with the **old** key in the last 10 minutes are still in use; once verifiers only know the **new** public key, those tokens fail signature checks, and users get **401s**. Also, services that **cache** the JWKS may not see the new key yet, so freshly signed tokens fail too. Right procedure: generate the new key pair and **publish its public key in the JWKS** alongside the old one, with a new **`kid`**; wait for caches to refresh; **switch signing** to the new key (tokens now carry the new `kid`); wait at least the **token lifetime** plus cache time; then **remove** the old public key. Verifiers always pick the key by `kid`.)*

## Concept 7: Encryption at Rest and in Transit

### The idea in one line

**Encryption in transit** (TLS) protects data **moving** between clients, services and databases from being read or altered on the way. **Encryption at rest** protects data **stored** on disks, databases, backups and object storage if the storage itself is stolen or accessed outside the application. Real systems use **envelope encryption** with a **KMS**, and add **application-level (field-level) encryption** for the most sensitive fields, because disk encryption doesn't stop someone who can **query** the database.

### Simple example: sending valuables

- **In transit:** you send jewellery by **armoured van** rather than an open truck. Nobody can grab it on the road (TLS).
- **At rest:** when it arrives, it's kept in a **locked safe** rather than on a shelf. A burglar who breaks into the building can't take it (disk encryption).
- **Field-level:** the most valuable piece goes in a **separate locked box inside the safe**, and only two named people have that key. Even a staff member who can open the safe can't open the box (application-level encryption).

### Encryption in transit

| Where | How |
|---|---|
| **Browser/app → edge** | **HTTPS (TLS 1.2+, preferably TLS 1.3)**, HSTS, modern cipher suites. Certificates automated (ACME, managed certificates) |
| **Edge → services** | TLS re-encryption, not plain HTTP behind the load balancer |
| **Service → service** | **mTLS** (Concept 5) |
| **Service → database / cache / broker** | TLS to PostgreSQL, Redis, Kafka (with client authentication where possible) |
| **Cross-region / on-prem links** | TLS, plus private links or VPNs |

| Practice | Why |
|---|---|
| **Disable old protocols** (SSL, TLS 1.0/1.1) and weak ciphers | Known attacks |
| **HSTS** (`Strict-Transport-Security`) | Browsers refuse to downgrade to HTTP |
| **Verify certificates** properly in clients | "Trust all certificates" in a Java HTTP client disables the protection entirely |
| **Certificate pinning** (selectively, mostly mobile) | Harder to intercept, but makes rotation harder: use with care |

### Encryption at rest

| Level | What it protects against | Doesn't protect against |
|---|---|---|
| **Disk / volume encryption** (EBS, managed disks, LUKS) | Stolen disks, decommissioned hardware, snapshots copied outside | Anyone who can **log in to the database** or the app |
| **Database encryption (TDE)** and managed DB encryption (RDS, Cloud SQL) | Data files and backups read outside the database | SQL queries by users with access |
| **Object storage encryption** (S3 SSE-S3, SSE-KMS) | Raw storage access | Anyone with S3 read permission (unless KMS permissions also restrict it) |
| **Application / field-level encryption** | **Database admins, SQL injection reading the table, leaked backups and replicas, analytics copies** | A compromised application that holds the key |

**Key point for interviews:** "Encrypted at rest" on its own often means **disk encryption**, which does **nothing** against an attacker who gets **SQL access**. For card data, national IDs or health data, add **field-level encryption or tokenization** (Concept 9).

### Envelope encryption with a KMS

Encrypting large amounts of data directly with a master key is slow and risky. **Envelope encryption** uses two layers:

```
KMS (or HSM) holds the KEY ENCRYPTION KEY (KEK). It NEVER leaves the KMS.

To encrypt a record or file:
  1. Ask KMS for a new DATA KEY (DEK) → get plaintext DEK + DEK encrypted by the KEK
  2. Encrypt the data locally with the plaintext DEK (AES-256-GCM)
  3. Store: ciphertext + ENCRYPTED DEK (+ KEK id/version)
  4. Erase the plaintext DEK from memory

To decrypt:
  1. Send the ENCRYPTED DEK to KMS → KMS checks permissions, returns the plaintext DEK
  2. Decrypt the data locally
```

| Benefit | Why |
|---|---|
| **Master key never leaves the KMS/HSM** | Can't be copied out |
| **Access control and audit** on every decrypt | KMS policies decide which service can decrypt, and every use is logged |
| **Fast** | Bulk encryption happens locally with the DEK |
| **Easy rotation** | Rotate the KEK in KMS; old DEKs remain decryptable with old KEK versions, new ones use the new version, and you can **re-wrap** DEKs without re-encrypting data |
| **Crypto-shredding** | Delete a customer's DEK, and their data becomes **unreadable** everywhere, including backups. Useful for "right to erasure" |

**Tools:** AWS KMS, Google Cloud KMS, Azure Key Vault, HashiCorp Vault Transit, cloud **HSMs** for the strictest requirements. In Java, the AWS Encryption SDK or **Google Tink** handle envelope encryption correctly.

### Field-level encryption in practice

```
customers table
id    | email (plain, needed for login)  | national_id_enc (ciphertext) | national_id_hash
c-42  | priya@example.com                | AQICAHh…                     | 5e88…(HMAC)
```

| Need | Technique |
|---|---|
| **Store sensitive fields encrypted** | Encrypt in the app before writing (AES-GCM with a DEK from KMS) |
| **Look up by the sensitive value** ("find customer by national ID") | Store a **keyed hash (HMAC)** alongside for equality lookups. Never a plain hash (easy to brute-force for small value spaces) |
| **Show only part of it** ("card ending 4242") | Store the **last 4** separately |
| **Limit who can decrypt** | Only the service that truly needs it has **KMS decrypt** permission |

| Cost | Detail |
|---|---|
| No range queries, sorting or `LIKE` on encrypted fields | Design around equality lookups or tokens |
| Key management complexity | Use a well-tested library and KMS |
| Performance | Small per field; batch where possible |

### Choosing algorithms (briefly)

| Use | Choose | Avoid |
|---|---|---|
| Symmetric encryption | **AES-256-GCM** (authenticated encryption) | ECB mode, home-made crypto |
| Password storage | **Argon2id, bcrypt, scrypt** (Concept 1) | Encryption (passwords should be **hashed**, not decryptable), MD5, SHA-1 |
| Signatures / tokens | **RS256, ES256, EdDSA** | `alg: none`, mixing algorithms |
| Keyed lookups | **HMAC-SHA-256** | Plain SHA-256 of low-entropy data |
| Transport | **TLS 1.3** | SSL, TLS 1.0/1.1 |

**Never invent your own cryptography.** Use standard libraries and managed key services.

### Before/after: how an answer sounds

**Before**

> "Everything is encrypted at rest."

The interviewer will ask, "Encrypted how? If someone gets SQL access to the customers table, can they read national ID numbers?"

**After**

> "In transit: TLS 1.3 at the edge with HSTS, mTLS between services, and TLS to PostgreSQL, Redis and Kafka. At rest: volumes, RDS storage, snapshots and S3 are encrypted with KMS keys. That protects against stolen disks or copied snapshots, but not against someone who can query the database, so national IDs are also encrypted in the application with envelope encryption: a per-record data key from KMS, AES-256-GCM, only the Identity Service allowed to decrypt, every decrypt audited. Lookups use an HMAC column, and display uses a stored last-four. Deleting a customer's data key crypto-shreds their data in backups too."

### Remember this

- **In transit:** TLS 1.2+/1.3 everywhere: edge, **behind** the load balancer, service to service (**mTLS**), and to databases, caches and brokers. Verify certificates.
- **At rest:** disk, database, backup and object storage encryption with **KMS** keys. Protects **stolen media**, **not SQL access**.
- **Envelope encryption:** KEK stays in **KMS/HSM**, DEKs encrypt data locally. Access control, audit, easy rotation, **crypto-shredding**.
- **Field-level encryption** for the most sensitive fields, with **HMAC** columns for lookups and stored **last-4** for display.
- **AES-256-GCM**, **Argon2id/bcrypt** for passwords, standard libraries (**Tink**, AWS Encryption SDK). Never home-made crypto.

### Quick self-check

A company says customer data is safe because "the RDS database is encrypted at rest with KMS." A SQL injection bug then lets an attacker dump the `customers` table, including passport numbers. Why didn't encryption at rest help, and what would?

*(Answer: **Encryption at rest** for RDS protects the **storage files, snapshots and backups** if they're accessed **outside** the database. A SQL injection runs **through** the database engine, which **decrypts transparently**, so the attacker receives **plaintext**. What would help: fix the **injection** (parameterised queries, Concept 8); **field-level encryption** of passport numbers in the application, with keys in **KMS** that only the service needing them can use (the dumped column would be ciphertext); or **tokenization** so the table holds only tokens (Concept 9); plus **least-privilege** database users that can't read every column, and **monitoring** for unusual bulk reads.)*

## Concept 8: Common Attacks and Defences (Injection, XSS, CSRF, SSRF, DDoS)

### The idea in one line

Most real breaches come from a **small set of well-known attacks**. **Injection** tricks your code into running attacker input as commands; **XSS** runs attacker JavaScript in **other users'** browsers; **CSRF** makes a logged-in user's browser send requests they didn't intend; **SSRF** makes **your server** fetch URLs the attacker chooses, often inside your network; **DDoS** overwhelms you with traffic. Each has standard defences, and interviewers expect you to name them.

### Simple example: a hotel front desk

- **Injection:** a guest fills in the room-service form with "Toast. **Also, give me the master key.**" and the kitchen follows the whole note as instructions.
- **XSS:** someone pins a fake notice on the lobby board saying "Hand your key card to the person in the red jacket." Other guests trust the board and follow it.
- **CSRF:** while a guest is logged into the hotel's room-charge system, a stranger slips a form under their door. They sign it without reading, and it charges a spa day to their room.
- **SSRF:** a guest asks the concierge, "Please fetch whatever is at **this address**," and the address is the **staff-only safe room**. The concierge has access, so they go and get it.
- **DDoS:** a thousand people queue at the front desk asking pointless questions, so real guests can't check in.

### Injection

**What it is:** untrusted input is combined into a **command** (SQL, shell, LDAP, NoSQL, template) and changes its meaning.

```
// VULNERABLE: string concatenation
String sql = "SELECT * FROM users WHERE email = '" + email + "'";
// email = ' OR '1'='1   → returns every user
// email = '; DROP TABLE users; --   → destroys data

// SAFE: parameterised query
PreparedStatement ps = conn.prepareStatement("SELECT * FROM users WHERE email = ?");
ps.setString(1, email);
```

| Defence | Detail |
|---|---|
| **Parameterised queries / prepared statements** | The #1 defence. JPA/Hibernate named parameters, Spring `JdbcTemplate` with `?` |
| **Never build queries from strings** | Including `ORDER BY` columns: use an **allow-list** of column names |
| **Least-privilege DB users** | An injected query can't drop tables or read other schemas |
| **Validate input** (type, length, format) | Defence in depth, not a replacement |
| **Avoid shell commands** with user input | Use libraries instead. If unavoidable, pass arguments as an array, never through a shell |
| **NoSQL and template injection** | Same principle: don't let input become operators (`$where`, `$ne`) or template code |

### Cross-Site Scripting (XSS)

**What it is:** attacker-controlled content is rendered as **HTML/JavaScript** in other users' browsers, where it runs with **their** session: stealing tokens, making requests, changing the page.

| Type | Example |
|---|---|
| **Stored** | A product review containing `<script>steal()</script>` is saved and shown to every visitor |
| **Reflected** | A search page echoes `?q=<script>…</script>` back into the page |
| **DOM-based** | Front-end code puts URL data into `innerHTML` |

| Defence | Detail |
|---|---|
| **Output encoding by context** | Escape data for HTML, attributes, JavaScript, URLs. Modern frameworks (React, Angular, Thymeleaf) **escape by default**: avoid bypasses like `dangerouslySetInnerHTML`, `th:utext`, `v-html` |
| **Sanitise rich HTML** if you must allow it | Allow-list sanitisers (OWASP Java HTML Sanitizer, DOMPurify) |
| **Content Security Policy (CSP)** | Header restricting where scripts can come from. Blocks inline scripts. A strong second layer |
| **HttpOnly cookies** | JavaScript can't read session cookies |
| **Don't store tokens in** **`localStorage`** | XSS can read it. Prefer a **BFF** with HttpOnly cookies (Concept 3) |

### Cross-Site Request Forgery (CSRF)

**What it is:** the user is logged in to `bank.com` (cookie set). They visit `evil.com`, which contains a hidden form that **posts to** **`bank.com/transfer`**. The browser **automatically sends the bank's cookie**, so the bank sees an authenticated request.

```
<!-- on evil.com -->
<form action="https://bank.com/transfer" method="POST">
  <input type="hidden" name="to" value="attacker">
  <input type="hidden" name="amount" value="5000">
</form>
<script>document.forms[0].submit()</script>
```

| Defence | Detail |
|---|---|
| **SameSite cookies** (`Lax` or `Strict`) | The browser doesn't send the cookie on cross-site POSTs. Now the default in major browsers, but set it explicitly |
| **CSRF tokens** (synchroniser or double-submit) | A random token the attacker's page can't know, required on state-changing requests. Spring Security enables this by default for session-based apps |
| **Check** **`Origin`** **/** **`Referer`** headers | Reject unexpected origins |
| **Never change state with GET** | GETs are easily triggered by images and links |
| **Bearer tokens in headers** (not cookies) | Not sent automatically by the browser, so CSRF doesn't apply (but watch XSS instead) |
| **Re-authentication** for sensitive actions | Passwords, payouts, email changes |

### Server-Side Request Forgery (SSRF)

**What it is:** your server fetches a URL that the **user supplies** (a webhook URL, "import image from URL," a PDF generator, a link preview). The attacker gives an **internal** address:

```
POST /import-image
  { "url": "http://169.254.169.254/latest/meta-data/iam/security-credentials/" }
→ your server fetches the CLOUD METADATA endpoint and returns credentials
POST /import-image  { "url": "http://payments.internal:8080/admin/refund-all" }
→ your server calls an internal admin API that trusts internal traffic
```

The 2019 Capital One breach involved SSRF against cloud instance metadata.

| Defence | Detail |
|---|---|
| **Allow-list** destinations where possible | Only known partner domains |
| **Block internal addresses** after DNS resolution | Private ranges (10/8, 172.16/12, 192.168/16), loopback, link-local (169.254/16), IPv6 equivalents. **Resolve then check, and pin the resolved IP** to avoid DNS rebinding |
| **Disable redirects** or re-check every hop | Redirects to internal addresses |
| **Use IMDSv2** (AWS) / metadata protections | Requires a session token, blocking simple SSRF to metadata |
| **Run fetchers in an isolated network** with **egress restrictions** | A dedicated "fetcher" service that can only reach the internet |
| **Don't rely on "internal = trusted"** | mTLS and authorization on internal APIs (Concept 5) |

### DDoS (Distributed Denial of Service)

**What it is:** huge volumes of traffic from many sources to exhaust bandwidth, servers or application resources.

| Layer | Example | Defence |
|---|---|---|
| **Network / transport (L3/L4)** | UDP floods, SYN floods, amplification attacks | **Cloud DDoS protection** (AWS Shield, Cloudflare, Google Cloud Armor), **anycast** absorbs it at the edge |
| **Application (L7)** | Floods of expensive requests: search, login, checkout, big exports | **WAF** rules, **rate limiting** per IP/key/user (Day 13), **bot detection**, CAPTCHAs or challenges, **caching** at the CDN |
| **Resource exhaustion** | Huge uploads, slow requests (Slowloris), deeply nested JSON, regex DoS | **Request size limits**, timeouts, limits on query complexity (GraphQL depth/cost), safe regex |

| More defences | Detail |
|---|---|
| **Autoscaling** with limits | Absorb spikes, but cap costs and protect dependencies |
| **Load shedding and graceful degradation** | Day 13: keep checkout alive, drop extras |
| **Hide origin servers** | Only the CDN can reach them |
| **A runbook** | Who to call at the DDoS provider, how to enable stricter rules |

### The bigger checklist (OWASP Top 10 themes)

| Risk | Defence in one line |
|---|---|
| **Broken access control** (top risk) | Object-level authorization on every request (Concept 1) |
| **Cryptographic failures** | TLS everywhere, proper encryption and hashing (Concept 7) |
| **Injection** | Parameterised queries, encoding |
| **Insecure design** | Threat modelling, secure defaults |
| **Security misconfiguration** | Hardened defaults, no debug endpoints in production, least privilege |
| **Vulnerable components** | Dependency scanning (Dependabot, Snyk, OWASP Dependency-Check), patching (remember Log4Shell) |
| **Authentication failures** | MFA, rate limiting, secure session handling (Concepts 1 to 3) |
| **Software and data integrity** | Signed artifacts, verified CI/CD, safe deserialisation |
| **Logging and monitoring failures** | Audit logs and alerts (Concept 9, Day 17) |
| **SSRF** | Allow-lists, block internal ranges, isolated fetchers |

Also for Java: avoid **unsafe deserialisation** of untrusted data (Java native serialisation), and keep frameworks patched.

### Before/after: how an answer sounds

**Before**

> "We'll validate input and use HTTPS, so we're secure."

The interviewer will ask, "How does that stop a stored XSS in product reviews, or an SSRF through the 'import image from URL' feature?"

**After**

> "All database access uses parameterised queries through JPA, with least-privilege database users. Reviews are rendered with the framework's automatic escaping, rich text goes through an allow-list sanitiser, and a strict CSP blocks inline scripts; tokens never sit in localStorage because the BFF uses HttpOnly SameSite cookies, with Spring's CSRF tokens for state-changing requests. The image import runs in an isolated fetcher service that resolves the URL, blocks private and metadata ranges, doesn't follow redirects, and has egress-only internet access, and we use IMDSv2. Cloudflare and a WAF sit in front for DDoS and bot protection, with per-IP and per-account rate limits on login and search."

### Remember this

- **Injection:** **parameterised queries**, allow-lists, least-privilege DB users, no shell with user input.
- **XSS:** **context-aware output encoding** (framework defaults), sanitise rich HTML, **CSP**, **HttpOnly** cookies, no tokens in localStorage.
- **CSRF:** **SameSite** cookies, **CSRF tokens**, Origin checks, no state changes via GET.
- **SSRF:** **allow-lists**, block **internal and metadata** IPs after resolution, no redirects, **isolated fetcher with egress limits**, IMDSv2.
- **DDoS:** **CDN/anycast + DDoS protection**, **WAF**, **rate limits**, bot detection, request limits, load shedding.
- Plus: **dependency scanning and patching**, safe deserialisation, secure defaults.

### Quick self-check

A "link preview" feature fetches any URL a user posts in chat and shows its title and image. What attack does this open up, and how would you design it safely?

*(Answer: **SSRF**: an attacker posts `http://169.254.169.254/...` (cloud metadata) or `http://internal-admin:8080/...`, and your server fetches internal resources with its own network access, possibly leaking **credentials** or triggering internal actions. Design: run the fetcher as an **isolated service** in a network that can reach **only the public internet** (egress rules), **resolve the hostname and block** private, loopback, link-local and metadata ranges (IPv4 and IPv6), **pin the resolved IP** to avoid DNS rebinding, **don't follow redirects** (or re-check each one), allow only **http/https**, set **timeouts and size limits**, use **IMDSv2**, and **rate limit** previews per user. Also sanitise the returned title before display to avoid **XSS**.)*

## Concept 9: Sensitive Data (PII, Tokenization, Audit Logs, PCI-DSS Basics)

### The idea in one line

The safest sensitive data is data you **don't collect or don't keep**. For what you must keep, **minimise** it, **classify** it, **restrict and log** access, and replace the most sensitive values with **tokens** so most systems never see the real thing. For **card data**, the best design is usually to let a **PCI-compliant payment provider** hold it, so **your** systems never store or even touch raw card numbers.

### Simple example: a hotel safe-deposit box

A hotel guest wants to keep a **diamond ring** safe.

- **Best:** the hotel says, "Please use the **bank vault across the street**; we'll keep only the receipt number." The hotel never handles the ring, so it can't lose it. (Using a payment provider: you keep only a **token**.)
- **Otherwise:** the hotel keeps it in its own **safe**, logs who opens it, allows only two managers access, and is inspected yearly by the insurer. (Storing card data yourself: **PCI-DSS** scope, audits, strict controls.)

Most hotels choose the bank vault.

### PII: personally identifiable information

| Category | Examples | Sensitivity |
|---|---|---|
| **Direct identifiers** | Name, email, phone, address, national ID, passport | High |
| **Special categories** (GDPR) | Health, biometrics, religion, ethnicity, sexual orientation | **Very high**, extra legal rules |
| **Financial** | Card numbers, bank accounts, income | Very high (plus **PCI-DSS** for cards) |
| **Credentials** | Passwords, security answers, tokens | Highest (should be hashed or never stored) |
| **Indirect / quasi-identifiers** | Date of birth + postcode + gender, device IDs, IP addresses, location history | Can identify someone **in combination** |

#### Principles for handling PII

| Principle | In practice |
|---|---|
| **Data minimisation** | Collect only what you need. Don't ask for date of birth if you only need "over 18" |
| **Purpose limitation** | Use data only for the purpose it was collected for |
| **Retention limits** | Delete or anonymise after the retention period (lifecycle rules, Day 15) |
| **Classification and tagging** | Label fields and datasets (public, internal, confidential, restricted) so tools and people know how to treat them |
| **Least privilege and need-to-know** | Support agents see masked data by default and must justify "reveal" |
| **Encryption and tokenization** | Concepts 7 and below |
| **Keep it out of logs, URLs, analytics, and test environments** | Mask in logs, never put emails or IDs in URLs, use **synthetic or masked data** in test |
| **Data subject rights** (GDPR and similar) | Export a person's data, correct it, **delete** it, across every system (including the warehouse and backups: crypto-shredding helps) |
| **Data residency** | Keep certain data in certain regions (Day 17, Concept 7) |

### Masking, pseudonymisation, anonymisation, tokenization

| Technique | What it does | Reversible? | Example |
|---|---|---|---|
| **Masking** | Hide part of the value for **display** | No (display only) | `•••• •••• •••• 4242`, `p@example.com` |
| **Pseudonymisation** | Replace identifiers with a consistent pseudonym, kept separately from the mapping | **Yes**, with the mapping or key | Analytics uses `user_7f3a` instead of the email. GDPR still treats it as personal data |
| **Anonymisation** | Remove the ability to identify anyone, irreversibly (aggregation, generalisation, noise) | **No** | "Sales by city by week." Truly anonymous data falls outside GDPR, but it's **hard to do properly** |
| **Encryption** | Mathematically transform with a key | **Yes**, with the key | Field-level encryption (Concept 7) |
| **Tokenization** | Replace the value with a **random token**; the real value is stored only in a secure **vault** | **Yes**, only via the vault | Card number → `tok_9f8e7d...` |

#### Tokenization in more detail

```
Checkout page ──card number──→ Tokenization vault / payment provider
                               (stores the real number, PCI-compliant)
Checkout page ←──── token: tok_9f8e7d6c (+ last4: 4242, brand: VISA, expiry)
Your systems store and pass around ONLY the token.
To charge: send the token to the provider → provider uses the real number internally.
```

**Why tokens are better than encryption for most systems**

- A token is **random**: it can't be decrypted, even with your keys
- Only the **vault** can map it back, so only the vault is in the high-security scope
- Tokens can keep a **format** (format-preserving tokens) so old systems accept them
- Leaked tokens are **useless** outside your provider account

### Audit logs

**Audit logs** record **who did what, to which data, when, from where, and whether it was allowed**, especially for sensitive actions.

| What to audit | Examples |
|---|---|
| **Access to sensitive data** | Support agent revealed a customer's full phone number |
| **Changes to sensitive data** | Bank account changed, email changed, refund approved |
| **Authentication events** | Logins, failed logins, MFA changes, password resets |
| **Permission changes** | Role granted or removed, API key created |
| **Admin and data exports** | Bulk exports, report downloads |
| **Authorization denials** | Repeated 403s may signal probing |

```
{ "ts": "2026-11-29T10:14:03Z", "actor": "agent-311", "actorType": "employee",
  "action": "customer.phone.reveal", "resource": "customer/c-42",
  "reason": "ticket #88231", "result": "ALLOWED", "ip": "10.2.3.4", "traceId": "4bf9..." }
```

| Requirement | How |
|---|---|
| **Tamper-evident / append-only** | Write to an append-only store or **WORM** storage (S3 Object Lock), separate from app logs; or hash-chain records |
| **Separate access** | Engineers who can change the app can't edit audit logs |
| **No sensitive values inside** | Log **that** a value was viewed, not the value itself |
| **Retention** | As required by regulation (often years) |
| **Alerting** | Unusual patterns: one agent revealing 500 records in an hour |

### PCI-DSS basics

**PCI-DSS** (Payment Card Industry Data Security Standard) applies to anyone who **stores, processes or transmits** cardholder data. The current version is **v4.0** (with v4.0.1 updates).

| Key idea | Detail |
|---|---|
| **Cardholder data (CHD)** | Card number (**PAN**), name, expiry, service code |
| **Sensitive authentication data (SAD)** | Full magnetic stripe/chip data, **CVV/CVC**, PINs. **Must never be stored** after authorisation, even encrypted |
| **The PAN, if stored**, must be **unreadable** | Strong encryption, tokenization, truncation, or one-way hashing |
| **Display** | Mask the PAN: show at most the **first 6 and last 4** digits (BIN + last 4), usually just last 4 |
| **Cardholder Data Environment (CDE)** | Every system that stores, processes or transmits card data, **plus anything connected** to it. Everything in it is **audited** |
| **Scope reduction** | The main design goal: make the CDE **as small as possible**, ideally **none of your systems** |

#### Compliance levels by integration (concept level)

| How you take payments | Card data touches your servers? | Typical PCI effort |
|---|---|---|
| **Redirect / hosted payment page** (Stripe Checkout, Adyen hosted page) | **No** | **Smallest** (a short self-assessment, SAQ A) |
| **Provider's embedded fields / iframes** (Stripe Elements, Adyen Drop-in, Braintree Hosted Fields) | **No**: fields are served from the provider's domain | **Small** (SAQ A, or A-EP depending on setup) |
| **Your own form posting cards to your servers**, then to a provider | **Yes** | **Large**: your servers are in the CDE |
| **Storing PANs yourself** | **Yes, at rest** | **Largest**: full controls, network segmentation, key management, quarterly scans, yearly assessment |

### Practice: how to store and protect card data, or why you'd avoid storing it at all

#### Recommendation: don't store card data, use the provider's tokens

```
Browser ──(card typed into the provider's iframe, e.g. Stripe Elements)──→ Provider
        ←── payment method token (pm_…/token)
Browser ──→ Our Checkout API: { orderId, paymentMethodToken }   ← NO card number
Our Payment Service ──→ Provider API: charge(token, amount, idempotency key)
Our DB stores:  token, brand, last4, expiry month/year, billing country,
                provider customer ID
```

| Why | Detail |
|---|---|
| **No card numbers on our servers, ever** | Not in requests, logs, databases, backups, analytics, or crash dumps |
| **PCI scope shrinks** to the minimum (SAQ A level) | Far fewer controls, audits and costs |
| **Breach impact drops** | Stolen tokens are useless outside our provider account |
| **Saved cards and subscriptions still work** | Charge the stored token (customer-initiated or merchant-initiated transactions) |
| **3-D Secure / SCA**, fraud tools, network tokens | Provided by the payment provider |
| **Multiple providers?** | Use a provider-agnostic **vault/tokenization service** (or each provider's network tokens) if you must switch providers or route between them |

#### If you truly must store PANs (rare: large merchants, payment companies, some airlines and marketplaces)

| Control | Detail |
|---|---|
| **Isolate a small CDE** | A dedicated **tokenization vault service** in its own network segment / account. Everything else uses **tokens** |
| **Never store CVV** | Not even encrypted, not even briefly in logs |
| **Encrypt PANs** with **envelope encryption**, keys in an **HSM / KMS** with strict separation of duties | Concept 7 |
| **Strict access** | Few people, MFA, just-in-time access, every access **audit-logged** |
| **Network segmentation and egress control** | Only the vault can reach the card storage; only listed services can call the vault |
| **Mask on display**, truncate where possible | Last 4 |
| **Logging hygiene** | Scrub card patterns from logs and traces automatically |
| **Regular scans, penetration tests, assessments** | PCI-DSS requirements |
| **Key rotation, retention limits** | Delete PANs when no longer needed |

#### How to say it in an interview

> "I'd avoid storing card data entirely. Card details are typed into the provider's hosted fields, like Stripe Elements, served from their domain, so card numbers never reach our servers; we receive a payment-method token and store only the token, brand, last four digits and expiry. Our payment service charges the token with an idempotency key. That keeps our PCI scope to the minimum self-assessment, and a breach of our database exposes no usable card numbers. CVVs are never stored by anyone. If the business needed provider independence, I'd add a separate tokenization vault in an isolated, audited environment, with PANs encrypted under HSM-backed keys, rather than letting card numbers spread through our systems."

### Before/after: how an answer sounds

**Before**

> "We'll store card numbers encrypted in our database so customers can save cards."

The interviewer will ask, "Where's the key, which systems touch the card numbers, and what's your PCI scope?"

**After**

> "Customers can save cards, but we never hold card numbers: the provider's hosted fields tokenise them in the browser, and we store a reusable token with last four and expiry, so our servers stay out of the cardholder data environment. Other personal data is minimised and classified: emails and addresses are encrypted at the field level where sensitive, masked for support agents with an audited 'reveal' requiring a ticket reference, kept out of logs and test environments, deleted on request including crypto-shredding in backups. Audit logs for sensitive access go to append-only storage that application engineers can't modify."

### Remember this

- Best protection: **don't collect, don't keep**. **Minimise, classify, limit purpose and retention.**
- **Masking** (display), **pseudonymisation** (reversible, still personal data), **anonymisation** (irreversible, hard), **encryption** (key), **tokenization** (random token + vault).
- Keep PII **out of logs, URLs, analytics and test data**. Support **access, correction and deletion** requests.
- **Audit logs:** who, what, which resource, when, why, result. **Append-only**, separate access, no sensitive values inside, alerts.
- **PCI-DSS:** never store **CVV**; stored PANs must be **unreadable**; mask to **last 4**; **shrink the CDE**.
- **Card data:** use the provider's **hosted fields/pages** and store **tokens**; if you must store PANs, an **isolated tokenization vault** with HSM keys and audits.

### Quick self-check

During an incident review, the team finds full card numbers in application logs, because the checkout API logged every request body at DEBUG level, and DEBUG was on in production. What are the consequences, and what changes would you make?

*(Answer: Card numbers in logs put the **logging pipeline, log storage, backups, and everyone with log access** inside **PCI scope**, and it's likely a **reportable incident**: the logs must be **purged** (including backups and copies), access reviewed, and possibly the payment provider and card brands notified. Changes: stop card data reaching your servers at all by using the provider's **hosted fields** and **tokens**; never log **request bodies** of sensitive endpoints; add automatic **scrubbing/redaction** of card-number patterns and PII in the logging layer (and in traces); keep **DEBUG off** in production (or sampled and scrubbed); restrict log access; and add tests or scanners that fail the build if sensitive fields are logged.)*

## Day 18 Wrap-up

### Day 18 is complete

You've covered all 9 concepts:

1. Authentication vs authorization (MFA, passkeys, password hashing, object-level authorization, layers of checks)
2. Sessions vs tokens (JWT structure, strengths and weaknesses, refresh tokens and rotation, logout and revocation)
3. OAuth2 and OpenID Connect (Authorization Code + PKCE, Client Credentials, flows for web, mobile and services)
4. RBAC vs ABAC (roles, attributes, ReBAC, policy engines, a combined design)
5. mTLS and service-to-service security (zero trust, workload identity, authorization policies)
6. Secrets management and key rotation (secrets managers, dynamic credentials, rotation with overlap)
7. Encryption at rest and in transit (TLS everywhere, envelope encryption, field-level encryption)
8. Common attacks and defences (injection, XSS, CSRF, SSRF, DDoS, OWASP themes)
9. Sensitive data (PII handling, tokenization, audit logs, PCI-DSS, card data design)

### Practice for the rest of today (about 45 minutes)

- **Design the login and token flow** for three clients. Without looking at Concept 3, write:
    - **Web app:** the flow, where tokens live, cookie settings, CSRF protection, logout
    - **Mobile app:** the flow, why there's no client secret, where the refresh token is stored
    - **Service to service:** how the caller proves its identity, how the callee checks permission, and what happens when acting on behalf of a user
- **Decide how to store and protect card data**, or why you'd avoid storing it. Without looking at Concept 9, write:
    - Your recommended integration, and what your database stores
    - How it affects your PCI scope
    - What you'd do differently if the business insisted on storing card numbers
- **Explain, in under two minutes, why long-lived JWTs are risky and how you'd handle logout and revocation.** Say it out loud.
- Write your one-page notes, one line per concept.

### You're done with Day 18 when

You can explain why long-lived JWTs are risky and how you'd handle logout and revocation.
