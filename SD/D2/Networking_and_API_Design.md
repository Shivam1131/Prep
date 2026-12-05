# System Design Study Notes

**Day 2: Networking and APIs**

## Syllabus for Day 2

Each day follows the same 2-hour split: 45 min learn, 45 min practice, 30 min notes.

### Topics

- What happens when you type a URL: DNS, TCP handshake, TLS, HTTP
- HTTP/1.1 vs HTTP/2 vs HTTP/3, and TCP vs UDP
- Load balancers: L4 vs L7, algorithms (round robin, least connections, consistent hashing), health checks
- Reverse proxy vs forward proxy vs API gateway
- REST vs gRPC vs GraphQL: when to pick which
- Real-time options: polling, long polling, SSE, WebSockets
- API design: pagination (offset vs cursor), idempotency keys, versioning, error handling, PUT vs PATCH

### Practice

- Design the API for a "create order" endpoint that is safe to retry.
- Decide the protocol for a chat app, a stock ticker, and a file upload.

### You're done when

You can explain why cursor pagination beats offset pagination at scale.

## Concept 1: What Happens When You Type a URL

### The idea in one line

Before a page appears, your browser does a series of small steps. Knowing them shows you where time is spent and where things can fail.

### The journey of https://shop.com

**Step 1: DNS lookup (find the address)**

- Computers talk using IP addresses (like `93.184.216.34`), not names.
- DNS is the "phone book" that turns `shop.com` into an IP address.
- Your browser checks its own cache first, then your OS, then your internet provider's DNS server.

**Step 2: TCP connection (open the line)**

- Your browser and the server do a quick "hello" exchange, called the **3-way handshake**:
1. Client: "Can we talk?" (SYN)
2. Server: "Yes, can you hear me?" (SYN-ACK)
3. Client: "Yes, I can." (ACK)
- This costs one network round trip.

**Step 3: TLS handshake (make it secure)**

- Because the URL is `https`, both sides agree on encryption keys.
- The server proves its identity with a certificate.
- After this, everything sent is encrypted.

**Step 4: HTTP request and response**

- Browser: `GET /products` → Server: `200 OK` plus the page data.

**Step 5: Render**

- The browser reads the HTML, then fetches CSS, JavaScript, and images, and draws the page.

### Simple picture

```
Browser → DNS: "Where is shop.com?"     → gets IP
Browser → Server: TCP handshake          → connection open
Browser ↔ Server: TLS handshake          → secure channel
Browser → Server: GET /products          → gets response
Browser: draws the page
```

### Why this matters for system design

Every step costs time, and the first visit is the slowest. That tells us how to speed things up:

| Problem | Fix |
|---|---|
| DNS lookup is slow | DNS caching, long TTLs |
| Every request opens a new connection | **Keep-alive** and connection reuse |
| TLS handshake adds round trips | TLS session reuse, HTTP/2 and HTTP/3 |
| Server is far from the user | CDN and nearby regions |

### Before/after: how an answer sounds

**Before**

> "The user opens the website and the server returns the page."

**After**

> "The client resolves the domain through DNS, opens a TCP connection, does a TLS handshake, and sends an HTTP request. For repeat visits we reuse connections, and we put static files on a CDN so the user doesn't pay a long round trip."

### Remember this

**DNS → TCP → TLS → HTTP → Render.** Each step is a cost, and each has a known fix.

### Quick self-check

Why is the **second** request to the same server usually faster than the first?

*(Answer: DNS is already cached, and the TCP and TLS connection can be **reused** with keep-alive, so those steps are skipped.)*

## Concept 2: HTTP/1.1 vs HTTP/2 vs HTTP/3, and TCP vs UDP

### The idea in one line

Each new HTTP version is mostly about one goal: **send more data faster over the same connection.** TCP and UDP are the transport layers underneath.

### First, TCP vs UDP (the road underneath)

|   | TCP | UDP |
|---|---|---|
| Style | Careful, like a registered courier | Fast, like throwing letters in a mailbox |
| Delivery | Guaranteed and in order | No guarantee, may be lost or out of order |
| Setup | Needs a handshake first | No handshake |
| Speed | Slower | Faster |
| Used for | Web pages, APIs, payments, email | Video calls, live games, DNS lookups, streaming |

**Example:**

- Downloading a bank statement: use **TCP**. Every byte must arrive, and in the right order.
- A live video call: use **UDP**. If one frame is lost, skip it. Waiting for it would freeze the call.

### HTTP/1.1 (the old way)

- One request at a time per connection.
- If request 1 is slow, request 2 has to wait. This is called **head-of-line blocking**.
- Browsers worked around it by opening 6 connections per site.

**Example:** a page needs 30 files. With 6 connections, files still queue up in groups.

### HTTP/2 (the better way)

- **Multiplexing:** many requests and responses share **one connection** at the same time.
- Headers are compressed.
- The server can push data early.

**Before (HTTP/1.1):** 30 files, 6 connections, requests wait in line.

**After (HTTP/2):** 30 files, 1 connection, all in flight together.

**Catch:** HTTP/2 still runs on TCP. If one TCP packet is lost, **all** streams on that connection pause until it's resent. The blocking problem moved from HTTP down to TCP.

### HTTP/3 (the newest way)

- Runs on **QUIC**, which is built on **UDP** (with reliability added on top).
- Each stream is independent, so one lost packet only slows its own stream.
- Faster connection setup: TCP and TLS are combined into fewer round trips.
- Survives network changes. If your phone switches from Wi-Fi to mobile data, the connection continues.

### Side-by-side

|   | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Transport | TCP | TCP | UDP (QUIC) |
| Requests per connection | One at a time | Many at once | Many at once |
| Blocked by one lost packet? | Yes | Yes, whole connection | Only that one stream |
| Best for | Simple or legacy | Most websites today | Mobile and poor networks |

### Why this matters in system design

- Mention **HTTP/2 or HTTP/3** when talking about client-to-server speed, especially for mobile users on weak networks.
- Pick **TCP** by default for correctness. Pick **UDP** only when speed matters more than perfect delivery (live video, gaming, metrics).
- Between internal services, **gRPC** uses HTTP/2, which is one reason it's fast. We'll cover that in a later concept.

### Before/after: how an answer sounds

**Before**

> "We'll call the API over HTTP."

**After**

> "Clients will use HTTP/2 so many requests share one connection. For mobile users on unstable networks, HTTP/3 helps because it avoids head-of-line blocking and survives network switches."

### Remember this

- **TCP = reliable, UDP = fast.**
- **HTTP/1.1** = one at a time → **HTTP/2** = many at once over TCP → **HTTP/3** = many at once over UDP (QUIC).

### Quick self-check

Why does a **live video call** prefer UDP over TCP?

*(Answer: With TCP, one lost packet makes everything wait for a resend, causing freezes. With UDP, a lost frame is simply skipped and the call keeps flowing.)*

## Concept 3: Load Balancers

### The idea in one line

A load balancer sits in front of your servers and **spreads incoming requests across them**, so no single server gets overwhelmed.

### Simple example

You run a shop with one cashier. At lunch time, 100 people queue up and everyone waits. Now you open 5 counters and put a person at the door saying "you go to counter 2, you go to counter 4...". That person is the **load balancer**.

```
            ┌→ Server 1
Clients → Load Balancer → Server 2
            └→ Server 3
```

### What it gives you

- **Scalability:** add more servers behind it as traffic grows.
- **Availability:** if one server dies, traffic goes to the others.
- **No downtime deploys:** take one server out, update it, put it back.

### L4 vs L7 load balancers

The "L" means a layer of the network.

|   | L4 (Transport layer) | L7 (Application layer) |
|---|---|---|
| Looks at | IP address and port only | The full HTTP request: URL, headers, cookies |
| Speed | Very fast, simple | Slower, but smarter |
| Can do | Forward traffic | Route by URL, handle TLS, add auth, rewrite headers |
| Example | Raw TCP traffic, databases | Websites and APIs |

**Example of L7 smartness:**

- `/api/*` → API servers
- `/images/*` → image servers
- `/admin/*` → admin servers

An L4 balancer can't do this, because it never reads the URL.

**Rule of thumb:** L4 for speed and simplicity, L7 for smart routing. Many systems use both: L4 at the edge, L7 inside.

### Load balancing algorithms (how it picks a server)

| Algorithm | How it works | Good when |
|---|---|---|
| **Round robin** | 1, 2, 3, 1, 2, 3... in turn | Servers are identical and requests are similar |
| **Weighted round robin** | Stronger servers get more turns | Servers have different capacity |
| **Least connections** | Sends to the server with the fewest active requests | Requests take very different amounts of time |
| **IP hash** | The same client IP always goes to the same server | You want "sticky" behaviour |
| **Consistent hashing** | Maps a key to a server, with minimal reshuffling when servers change | Caches and sharded systems |

**Example where round robin fails:** some requests take 10 ms and others take 10 seconds. Round robin might pile all slow requests on one server. **Least connections** handles this better.

### Health checks

The balancer must know which servers are alive.

- It regularly calls something like `GET /health` on each server.
- If a server fails several checks in a row, it's **removed** from rotation.
- When it passes again, it's **added back**.

**Before:** a server crashes and 1 out of 3 users get errors until someone notices.

**After:** the health check removes it in seconds, and users never see the failure.

### Sticky sessions (and why to avoid them)

- **Sticky sessions** mean the same user always lands on the same server, usually because that server holds the user's session in memory.
- Problem: if that server dies, the session is lost, and load becomes uneven.
- **Better approach:** keep servers **stateless** and store sessions in a shared place like Redis. Then any server can handle any request.

### The balancer itself can fail

A single load balancer is a **single point of failure**.

- Run **two or more**, in active-active or active-passive mode.
- Use a floating IP or DNS to switch between them.
- Cloud load balancers (AWS ALB/NLB) do this for you.

### Before/after: how an answer sounds

**Before**

> "We'll put a load balancer in front."

**After**

> "An L7 load balancer will route by path and terminate TLS. It uses least-connections because request times vary, and health checks remove bad servers. Servers are stateless, with sessions in Redis, so any server can take any request. The balancer itself runs as a redundant pair."

### Remember this

- **L4 = fast and simple, L7 = smart routing.**
- **Round robin** for equal work, **least connections** for uneven work.
- Always add **health checks**, keep servers **stateless**, and avoid a single balancer as a single point of failure.

### Quick self-check

Your requests vary a lot in duration (some milliseconds, some many seconds). Which algorithm fits better, round robin or least connections?

*(Answer: **Least connections**, because it sends new work to the server with the fewest requests in progress, avoiding overload on one server.)*

## Concept 4: Reverse Proxy vs Forward Proxy vs API Gateway

### The idea in one line

A proxy is a **middleman** that passes requests between two sides. The difference is **whose side it stands on**.

### Forward proxy (stands for the client)

It sits in front of **users** and talks to the internet on their behalf. The website sees the proxy, not the user.

```
Users → Forward Proxy → Internet / Websites
```

**Example:** a company office. All employees' internet traffic goes through one proxy that:

- Blocks certain websites
- Hides employees' real IPs
- Caches popular pages

A VPN works in a similar spirit.

**Key point:** the server doesn't know who the real client is.

### Reverse proxy (stands for the server)

It sits in front of **your servers** and receives requests on their behalf. The user sees the proxy, not your servers.

```
Users → Reverse Proxy → Your Servers
```

**Example:** Nginx in front of 5 app servers. It can:

- Spread load (it acts as a load balancer)
- Handle TLS, so your servers don't have to
- Cache responses
- Compress data
- Hide your internal servers from the outside

**Key point:** the client doesn't know which server really answered.

### Easy way to remember

|   | Forward proxy | Reverse proxy |
|---|---|---|
| Protects / represents | The **client** | The **server** |
| Hides | Who the user is | Which servers you have |
| Set up by | Client side (company, user) | Server side (you) |
| Typical tools | Squid, corporate proxies | Nginx, HAProxy, Envoy |

Notice that a load balancer is really a **special kind of reverse proxy** focused on spreading traffic.

### API gateway (a reverse proxy with extra jobs)

An API gateway is the **single front door** for all your microservices. It does everything a reverse proxy does, plus API-level work.

```
Mobile app ┐                   ┌→ User Service
Web app    ├→ API Gateway  ────┼→ Order Service
Partner    ┘                   └→ Payment Service
```

**What it typically handles:**

- **Routing:** `/orders/*` goes to the Order Service
- **Authentication:** check the token once, at the door
- **Rate limiting:** stop abusive clients
- **Request/response transformation**
- **Logging, metrics, and tracing**
- **Combining responses** from several services into one

**Before (no gateway):** the mobile app must know 10 service addresses, and each service repeats login checks, rate limits, and logging.

**After (with gateway):** the app calls one address, and cross-cutting work lives in one place.

**Examples:** Kong, AWS API Gateway, Spring Cloud Gateway, Apigee.

### How they compare

|   | Load balancer | Reverse proxy | API gateway |
|---|---|---|---|
| Main job | Spread traffic | Front servers, TLS, cache | Manage and secure APIs |
| Understands APIs? | Not much | Some | Yes (auth, quotas, versions) |
| Typical place | Edge or internal | Edge | Edge for microservices |

In real systems they often overlap, and one tool can play more than one role.

### One warning

An API gateway can become a **bottleneck or single point of failure**.

- Run several instances.
- Keep it thin: don't put business logic in it.

### Before/after: how an answer sounds

**Before**

> "Clients will call our services."

**After**

> "Clients go through an API gateway that handles authentication, rate limiting, and routing. Behind it, a load balancer spreads traffic across stateless service instances. The gateway runs as multiple instances and holds no business logic."

### Remember this

- **Forward proxy** = for the client. **Reverse proxy** = for the server.
- **Load balancer** is a reverse proxy focused on traffic spreading.
- **API gateway** is a reverse proxy with API features (auth, rate limits, routing).

### Quick self-check

A company wants to **block employees from visiting certain websites**. Do they need a forward proxy or a reverse proxy?

*(Answer: A **forward proxy**, because it sits on the client side and controls where users can go.)*

## Concept 5: REST vs gRPC vs GraphQL

### The idea in one line

These are three different ways for one program to **ask another program for data**. Each is best at something different.

### REST (the common default)

You work with **resources** (things) using standard HTTP verbs.

| Action | Request |
|---|---|
| Get an order | `GET /orders/42` |
| Create an order | `POST /orders` |
| Update an order | `PUT /orders/42` or `PATCH /orders/42` |
| Delete an order | `DELETE /orders/42` |

- Data is usually **JSON**, easy to read and debug.
- Works in any browser, with any language, with simple tools like curl.
- Easy to cache, since `GET` responses can be cached by browsers and CDNs.

**Weak spots:**

- **Over-fetching:** `GET /users/1` returns 40 fields when you needed 2.
- **Under-fetching:** to show a profile page you call `/users/1`, then `/users/1/orders`, then `/users/1/reviews`. That's 3 round trips.

### gRPC (fast, for service-to-service)

You call a function on another service as if it were local. The contract is defined in a `.proto` file.

```
service OrderService {
  rpc GetOrder (OrderRequest) returns (OrderReply);
}
```

- Uses **Protobuf**, a compact binary format that is smaller and faster than JSON.
- Runs on **HTTP/2**, so it supports multiplexing and **streaming** in both directions.
- Generates client and server code in many languages, including Java.
- Strongly typed, so mismatches are caught early.

**Weak spots:**

- Not human-readable, so debugging is harder.
- Browsers can't call it directly without a helper layer (gRPC-Web).
- Harder to test casually.

### GraphQL (the client chooses the data)

There's **one endpoint**, and the client writes a query asking for exactly the fields it needs.

```
query {
  user(id: 1) {
    name
    orders { id total }
  }
}
```

The response contains only `name`, `orders`, `id`, and `total`. Nothing more.

- Fixes over-fetching and under-fetching: **one request, exactly the data needed**.
- Great when many different clients (mobile, web, TV) need different slices of the same data.

**Weak spots:**

- Caching is harder, since everything is usually a `POST` to one URL.
- A client can write an **expensive query** and hurt your servers, so you need depth and cost limits.
- More setup and complexity on the server side.
- The **N+1 problem** can appear if resolvers aren't designed carefully.

### Side-by-side

|   | REST | gRPC | GraphQL |
|---|---|---|---|
| Format | JSON | Protobuf (binary) | JSON |
| Transport | HTTP/1.1 or 2 | HTTP/2 | HTTP (usually POST) |
| Speed | Good | Fastest | Good |
| Streaming | Not natively | Yes | Subscriptions |
| Human-readable | Yes | No | Yes |
| Caching | Easy | Harder | Harder |
| Best for | Public APIs, simple CRUD | Internal microservices | Flexible client-driven data needs |

### How to choose

- **Public API for outside developers** → REST. It's familiar and easy to cache.
- **Internal calls between microservices, high speed** → gRPC.
- **Mobile and web apps needing different data shapes** → GraphQL.

**Common real-world combo:**

```
Mobile/Web → (REST or GraphQL) → API Gateway → (gRPC) → Internal services
```

Friendly outside, fast inside.

### Before/after: how an answer sounds

**Before**

> "We'll use REST for everything."

**After**

> "REST for the public API because it's simple and cacheable. Between internal services I'll use gRPC for lower latency and smaller payloads. If our mobile app starts making many calls per screen, I'd consider GraphQL on top to cut round trips."

### Remember this

- **REST** = simple and universal.
- **gRPC** = fast and strongly typed, great inside your system.
- **GraphQL** = flexible, the client picks the fields.
- There's no single winner. Choose by **who the caller is** and **what they need**.

### Quick self-check

A mobile screen currently makes **4 separate REST calls** to build one page and is slow on weak networks. Which option could reduce this, and why?

*(Answer: **GraphQL** (or a purpose-built backend-for-frontend endpoint), because one request can fetch exactly the combined data the screen needs.)*

## Concept 6: Real-Time Options (Polling, Long Polling, SSE, WebSockets)

### The idea in one line

Normally the client asks and the server answers. But what if the **server has news** (a new message, a price change) and needs to tell the client right away? These four techniques solve that.

### 1. Short polling (keep asking)

The client asks again and again on a timer.

```
Client: "Any new messages?"  → Server: "No"
(wait 5 sec)
Client: "Any new messages?"  → Server: "No"
(wait 5 sec)
Client: "Any new messages?"  → Server: "Yes, 1 new"
```

- **Simple** to build.
- **Wasteful:** most requests return nothing.
- **Delayed:** you only see news at the next poll.

**Good for:** low-frequency updates where a delay is fine (checking a report's status every 10 seconds).

### 2. Long polling (ask, and the server waits)

The client asks, and the server **holds the request open** until it has something, or a timeout hits. Then the client immediately asks again.

```
Client: "Any new messages?"  ... server waits ...  → "Yes, 1 new" (after 20 sec)
Client: "Any new messages?"  ... server waits ...
```

- Much closer to real time than short polling.
- Fewer empty responses.
- Still a new request after every message, and holding many open requests costs server resources.

**Good for:** near real-time updates when WebSockets aren't available (older systems, restrictive networks).

### 3. SSE: Server-Sent Events (server pushes, one way)

The client opens **one connection**, and the server keeps **streaming events down** to it. The client doesn't send anything back on that connection.

```
Client ──open──→ Server
Client ←─ event 1 ─ Server
Client ←─ event 2 ─ Server
Client ←─ event 3 ─ Server
```

- Simple, runs over normal HTTP.
- Browsers **auto-reconnect** for you.
- **One-way only**, server to client.

**Good for:** live scores, stock tickers, notifications, progress bars, live dashboards.

### 4. WebSockets (two-way, always open)

One connection is upgraded and stays open. **Both sides can send any time.**

```
Client ←→ Server   (both talk freely, low overhead)
```

- True **two-way** real-time communication.
- Very low overhead per message after the initial handshake.
- **Harder to scale:** each user holds an open connection, so servers must manage many long-lived connections, and you need a way to route a message to the right server.

**Good for:** chat apps, multiplayer games, collaborative editing, live trading screens.

### Side-by-side

|   | Short polling | Long polling | SSE | WebSockets |
|---|---|---|---|---|
| Direction | Client asks | Client asks | Server → client | Both ways |
| Connection | New each time | New each time | One, long-lived | One, long-lived |
| Latency | High | Low | Low | Lowest |
| Complexity | Very low | Medium | Low | Higher |
| Extra load | High (many empty calls) | Medium | Low | Low per message |

### How to choose

Ask two questions:

1. **Does the server need to push updates?** If not, plain requests or polling may be enough.
2. **Does the client also need to send frequent messages?**
    - No, server push only → **SSE**
    - Yes, both ways → **WebSockets**

**Examples:**

- Order status page → SSE or even short polling
- Live cricket score → SSE
- WhatsApp-style chat → WebSockets
- Multiplayer game → WebSockets (often with UDP for speed)

### Design note: WebSockets at scale

With millions of connected users, there are extra problems:

- Which server is each user connected to? Keep a mapping (often in Redis).
- If user A is on server 1 and user B is on server 5, how does the message cross? Use a **message broker** (like Kafka or Redis pub/sub) between servers.
- Load balancers need to support long-lived connections.

We'll build this fully when we design the chat system in Week 3.

### Before/after: how an answer sounds

**Before**

> "The app will keep refreshing to show new data."

**After**

> "Since updates only flow server to client, I'll use SSE: it's simple, uses plain HTTP, and reconnects automatically. For the chat feature, where both sides send messages, I'll use WebSockets."

### Remember this

- **Short polling** = keep asking. **Long polling** = ask and wait.
- **SSE** = server pushes, one way. **WebSockets** = both ways.
- Choose the **simplest one** that meets the need.

### Quick self-check

You are building a **live notification bell** that only shows new alerts to the user. Do you need WebSockets?

*(Answer: **No.** Updates flow one way, from server to client, so **SSE** is simpler and enough.)*

## Concept 7 (Part 1 of 5): API Design, Pagination

### The idea in one line

When a list is huge (a million orders), you never send it all at once. You send it **page by page**.

### Why we need it

- Sending everything is **slow** and uses a lot of memory.
- It wastes bandwidth if the user only looks at the first 20 items.
- It can crash the server or the app.

### Method 1: Offset pagination (page number)

You say "skip N items, give me the next M."

```
GET /orders?offset=40&limit=20
```

SQL behind it:

```
SELECT * FROM orders ORDER BY id LIMIT 20 OFFSET 40;
```

**Pros**

- Very simple.
- Easy to jump to any page (page 5, page 50).

**Cons**

- **Slow on big tables.** For `OFFSET 1000000`, the database still has to walk past a million rows before returning 20.
- **Unstable results.** If a new item is added while the user is browsing, rows shift, so the user may see a duplicate or miss an item.

**Example of the shifting problem:**

1. The user loads page 1 (items 1-20).
2. Meanwhile, 3 new items are added at the top.
3. The user loads page 2 and sees items that were already on page 1.

### Method 2: Cursor pagination (bookmark)

Instead of "skip N," you say "give me the items **after this one**."

```
GET /orders?limit=20&after=order_id_1050
```

SQL behind it:

```
SELECT * FROM orders
WHERE id > 1050
ORDER BY id
LIMIT 20;
```

The response includes a pointer to the next page:

```
{
  "data": [ ... 20 orders ... ],
  "next_cursor": "order_id_1070"
}
```

The client sends `next_cursor` to get the next page.

**Pros**

- **Fast at any depth.** With an index on `id`, the database jumps straight to the spot.
- **Stable results.** New items don't shift what you've already seen.

**Cons**

- You **can't jump to page 50** directly. You move forward (and backward) step by step.
- The cursor must be based on a **unique, ordered column** (like `id` or `created_at + id`).

### Before/after: why cursor wins at scale

**Before (offset):** page 10,000 means `OFFSET 200000`, so the database scans 200,000 rows and the call takes seconds.

**After (cursor):** `WHERE id > last_seen_id LIMIT 20` uses the index and takes milliseconds, no matter how deep you are.

### Side-by-side

|   | Offset | Cursor |
|---|---|---|
| Ease | Very easy | Slightly more work |
| Speed on deep pages | Slow | Fast |
| Stable when data changes | No | Yes |
| Jump to any page | Yes | No |
| Best for | Small data, admin screens with page numbers | Feeds, timelines, large lists, infinite scroll |

### Tips

- Always set a **maximum limit** (for example, 100), so nobody asks for a million rows.
- Always use a **stable sort order**. If sorting by `created_at`, add `id` as a tie-breaker.
- Make cursors **opaque** (for example, a Base64 string) so clients don't depend on how they're built.

### Remember this

- **Offset** = simple but slow and shaky on big, changing data.
- **Cursor** = fast and stable, ideal for feeds and large lists.

### Quick self-check

You are designing the API for a **Twitter-style feed** where new tweets arrive constantly. Offset or cursor?

*(Answer: **Cursor.** New tweets keep arriving, so offset would show duplicates and skip items, and deep pages would be slow.)*

## Concept 7 (Part 2 of 5): API Design, Idempotency

### The idea in one line

An operation is **idempotent** if doing it **once or many times gives the same result**. This makes retries safe.

### Why we need it

Networks fail in annoying ways. Imagine this:

1. The client sends "pay ₹500."
2. The server charges the card successfully.
3. The response is **lost** on the way back.
4. The client sees a timeout and thinks it failed, so it **retries**.
5. The customer is charged **twice**.

The client can't tell the difference between "request never arrived" and "request worked but the reply was lost." So retries must be made safe.

### Simple example

**Idempotent:** "Set the light to ON." Do it 5 times, the light is still on.

**Not idempotent:** "Toggle the light." Do it 5 times, and the result depends on the count.

Same idea in APIs:

- "Set balance to 500" is idempotent.
- "Add 100 to balance" is **not**, because a retry adds 100 again.

### Which HTTP methods are idempotent?

| Method | Idempotent? | Why |
|---|---|---|
| `GET` | Yes | Only reads |
| `PUT` | Yes | Replaces the resource with the same data |
| `DELETE` | Yes | Deleting twice leaves it deleted |
| `POST` | **No** | Usually creates something new each time |
| `PATCH` | Depends | Safe if it sets values, not if it increments |

The risky one is `POST`, and that's the method used for payments and orders.

### The fix: idempotency keys

The client generates a **unique key** (like a UUID) for each logical action and sends it with the request.

```
POST /payments
Idempotency-Key: 7f3a9c-1b2d
{ "amount": 500 }
```

**How the server handles it:**

1. Check: have I seen this key before?
2. **No** → process the payment, save the key along with the result.
3. **Yes** → don't process again. Return the **saved result**.

```
Request 1 (key=abc) → charge card → save {abc: success} → return success
Request 2 (key=abc) → found in store → return the same success
```

So the customer is charged once, however many times the client retries.

### Before/after

**Before (no key):** timeout, retry, **two charges**.

**After (with key):** timeout, retry with the same key, **one charge**, same response returned.

### Implementation notes

- Store keys in a table or Redis with a **unique constraint** on the key.
- Keep keys for a limited time (for example, 24 hours).
- Save the **response** with the key, so retries get the same answer.
- Watch for **two requests with the same key arriving at the same moment**. The unique constraint or a lock ensures only one runs, and the other waits or gets a "in progress" response.
- The client must reuse the **same key on retry**, and a new key for a new action.

### Where else this matters

- **Message consumers (Kafka, queues):** messages can be delivered more than once, so processing must be idempotent. A common trick is to store processed message IDs.
- **Order creation, bookings, transfers, refunds:** anywhere money or inventory is involved.

### Before/after: how an answer sounds

**Before**

> "If the call fails, the client will retry."

**After**

> "Retries can cause duplicates, so the create-order API takes an idempotency key. The server stores the key with the result under a unique constraint, so a retry returns the original response instead of creating a second order."

### Remember this

- **Retries are unavoidable, so operations must be safe to repeat.**
- Use **idempotency keys** for `POST` actions that move money or create important records.
- Save the **result** along with the key.

### Quick self-check

A user taps "Place order" twice quickly on a slow connection. How does an idempotency key prevent two orders?

*(Answer: Both taps carry the **same key**. The server processes the first, stores the key and result, and for the second returns the stored result without creating another order.)*

## Concept 7 (Part 3 of 5): API Design, Versioning

### The idea in one line

Once other people use your API, you can't change it freely without breaking them. **Versioning** lets you improve the API while old clients keep working.

### Why we need it

Your API returns this:

```
{ "name": "Ravi Kumar" }
```

Later you decide to split the name:

```
{ "firstName": "Ravi", "lastName": "Kumar" }
```

Every old mobile app that reads `name` now **breaks**, and you can't force all users to update their app today. Versions solve this: old clients keep calling v1, new clients use v2.

### Breaking vs non-breaking changes

**Non-breaking (safe, no new version needed)**

- Adding a **new optional field** to a response
- Adding a **new endpoint**
- Adding an **optional** request parameter

**Breaking (needs a new version)**

- Removing or renaming a field
- Changing a field's type (number to string)
- Making an optional parameter required
- Changing the meaning of existing behaviour

**Example rule:** old clients should ignore fields they don't know about. This lets you add fields freely.

### Common ways to version

| Style | Example | Pros | Cons |
|---|---|---|---|
| **URL path** | `/v1/orders`, `/v2/orders` | Very clear, easy to test and route | URLs change between versions |
| **Header** | `Accept: application/vnd.shop.v2+json` | Clean URLs | Harder to see and test |
| **Query parameter** | `/orders?version=2` | Simple | Easy to forget, messy |

**Most common choice:** URL path versioning, since it's visible and simple to route at the gateway.

### Real-world flow

```
Mobile app (old) → /v1/orders → returns { name }
Mobile app (new) → /v2/orders → returns { firstName, lastName }
```

The API gateway routes each version to the right code.

### Retiring old versions (important)

Creating versions is easy. Removing them is the hard part.

1. **Announce** the deprecation with a clear date.
2. Add a **warning header** to responses, like `Deprecation: true` and `Sunset: <date>`.
3. **Track usage** of the old version.
4. Contact heavy users directly.
5. Remove it only when traffic is near zero.

### Tips to avoid needing new versions

- **Add, don't change.** Prefer adding new fields over altering old ones.
- Design for **tolerant readers**: clients should ignore unknown fields.
- Keep **few** active versions (ideally 2 or 3), since each one costs maintenance and testing.
- For internal services, a **schema registry** or contract tests can catch breaking changes before release.

### Before/after

**Before (no versioning):** you rename a field and every old app crashes in production.

**After (with versioning):** v1 stays as is, v2 ships the new shape, and old apps are migrated over months.

### Before/after: how an answer sounds

**Before**

> "If the API changes, clients will update."

**After**

> "I'll version the public API in the URL path, like `/v1/`. Additive changes stay within a version, and breaking changes go to `/v2/`. We keep old versions running with a published sunset date and track their usage before removing them."

### Remember this

- **Additive changes are safe. Renames, removals, and type changes are breaking.**
- Use **URL path versions** like `/v1/`, `/v2/`.
- Plan how to **retire** old versions, not just create new ones.

### Quick self-check

Is **adding a new optional field** `middleName` to a response a breaking change?

*(Answer: **No**, as long as clients ignore unknown fields. It's an additive change and doesn't need a new version.)*

## Concept 7 (Part 4 of 5): API Design, Error Handling

### The idea in one line

When something goes wrong, the API should tell the client **what happened, whose fault it is, and whether to retry**, in a clear and consistent way.

### Use the right HTTP status code

Status codes are grouped by the first digit:

| Range | Meaning | Whose problem |
|---|---|---|
| **2xx** | Success | None |
| **4xx** | Client error | The caller sent something wrong |
| **5xx** | Server error | Our system failed |

**The ones you'll use most:**

| Code | Name | When to use |
|---|---|---|
| 200 | OK | Request worked |
| 201 | Created | A new resource was created |
| 204 | No Content | Worked, nothing to return (like a delete) |
| 400 | Bad Request | Invalid input |
| 401 | Unauthorized | Not logged in, or bad token |
| 403 | Forbidden | Logged in, but not allowed |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Clashes with current state (duplicate, version mismatch) |
| 422 | Unprocessable Entity | Format is fine, but the data fails validation rules |
| 429 | Too Many Requests | Rate limit hit |
| 500 | Internal Server Error | Unexpected bug on our side |
| 502 / 503 / 504 | Bad Gateway / Unavailable / Timeout | Dependency down, overloaded, or too slow |

**Common mix-up:** 401 means "who are you?" and 403 means "I know who you are, but you can't do this."

### Don't return 200 with an error inside

**Before (bad):**

```
HTTP 200 OK
{ "success": false, "message": "Order not found" }
```

Monitoring, caches, and clients think everything worked.

**After (good):**

```
HTTP 404 Not Found
{ "error": { ... } }
```

Tools and clients can react correctly.

### Use a consistent error body

Every error across all endpoints should look the same:

```
{
  "error": {
    "code": "INSUFFICIENT_BALANCE",
    "message": "Your balance is too low for this payment.",
    "details": [
      { "field": "amount", "issue": "exceeds available balance" }
    ],
    "traceId": "a1b2c3d4"
  }
}
```

**Why each part helps:**

- **code:** a stable, machine-readable value the client can switch on (messages may change, codes shouldn't).
- **message:** a human-readable explanation.
- **details:** which field failed and why, so forms can highlight it.
- **traceId:** lets support and engineers find the exact request in logs.

### Tell the client whether to retry

| Situation | Should the client retry? |
|---|---|
| 400, 401, 403, 404, 422 | **No.** The same request will fail again. Fix it first. |
| 429 | **Yes, later.** Wait, using the `Retry-After` header. |
| 503, 504 | **Yes**, with backoff. |
| 500 | Maybe once or twice, carefully. |

When retrying, use **exponential backoff with jitter** (wait 1s, then 2s, then 4s, with a small random offset), and combine it with **idempotency keys** from Part 2.

### Safety rules

- **Never leak internals.** Don't return stack traces, SQL errors, or server paths to clients. Log them on the server, and return a safe message plus a `traceId`.
- **Don't reveal too much in security errors.** For login failures, say "Invalid username or password," not "User not found."
- Validate input **early** and return all field errors at once, so users don't fix them one by one.

### Before/after: how an answer sounds

**Before**

> "If something fails, we return an error."

**After**

> "Errors use proper status codes: 4xx for client mistakes, 5xx for our failures. The body has a stable error code, a readable message, field-level details, and a trace ID. Clients retry only on 429 and 503/504, using backoff, and never see stack traces."

### Remember this

- **4xx = caller's fault, 5xx = our fault.**
- Keep one **consistent error format** with a stable `code` and a `traceId`.
- Say clearly **what is safe to retry**, and never expose internals.

### Quick self-check

A user is logged in but tries to open **another user's order**. Which status code?

*(Answer: **403 Forbidden.** They're authenticated, but not allowed to access that resource. Some systems return 404 instead, to avoid revealing that the order exists.)*

## Concept 7 (Part 5 of 5): API Design, PUT vs PATCH

### The idea in one line

Both update a resource. **PUT replaces the whole thing. PATCH changes only the parts you send.**

### Example: a user record

Current data on the server:

```
{ "id": 1, "name": "Ravi", "email": "ravi@old.com", "city": "Pune" }
```

#### PUT (replace everything)

You send the **complete** new version:

```
PUT /users/1
{ "name": "Ravi", "email": "ravi@new.com", "city": "Pune" }
```

Result: the record is replaced with exactly what you sent.

**Danger:** if you forget a field, it gets wiped.

```
PUT /users/1
{ "email": "ravi@new.com" }
```

Now `name` and `city` are **gone or reset**, because you replaced the whole resource with a smaller one.

#### PATCH (change only some fields)

You send **only what changes**:

```
PATCH /users/1
{ "email": "ravi@new.com" }
```

Result: `email` changes, and `name` and `city` stay untouched.

### Side-by-side

|   | PUT | PATCH |
|---|---|---|
| What you send | The full resource | Only the changed fields |
| Missing fields | Removed or reset | Left as they are |
| Idempotent? | **Yes**, always | Usually, if it sets values |
| Payload size | Larger | Smaller |
| Best for | Replacing a whole object | Small updates |

### The idempotency catch with PATCH

- `PATCH { "email": "new@x.com" }` is idempotent. Repeating it gives the same result.
- `PATCH { "balance": "+100" }` (an increment) is **not**. Each retry adds again.

So for PATCH, prefer **"set to this value"** over **"add this amount"**, or use an idempotency key (Part 2).

### Which should you pick?

- Editing one or two fields on a profile page → **PATCH**
- A settings screen that saves the full form every time → **PUT** is fine
- Large resources or mobile networks → **PATCH**, to save bandwidth
- You want simple, predictable replace behaviour → **PUT**

In practice, many teams use **PATCH** for most updates because clients usually change only a few fields.

### Two PATCH tips

- **Concurrent edits:** two people patch the same record at once. Use a **version number** or an **ETag**, and reject the update with `409 Conflict` (or `412 Precondition Failed`) if the data changed since it was read.
- **Clearing a field:** decide how to say "set to empty." For example, `{ "city": null }` means clear it, and leaving `city` out means don't touch it.

### Before/after: how an answer sounds

**Before**

> "We'll use PUT to update users."

**After**

> "Profile edits use PATCH, since clients change a few fields at a time. We set values rather than increment them, so retries are safe, and we use a version field to return 409 if two edits collide."

### Recap: API Design (all 5 parts)

| Part | Key point |
|---|---|
| 1. Pagination | **Cursor** beats offset for big or changing data |
| 2. Idempotency | Use **idempotency keys** so retries don't duplicate actions |
| 3. Versioning | **Additive changes are safe**, breaking changes need `/v2/`, and plan retirement |
| 4. Error handling | **4xx = client, 5xx = server**, consistent error body, say what is retryable |
| 5. PUT vs PATCH | **PUT replaces, PATCH changes parts**, and prefer "set" over "increment" |

### Quick self-check

A client sends `PUT /users/1` with only `{ "email": "new@x.com" }`. What's the risk, and what would you use instead?

*(Answer: PUT replaces the whole resource, so `name` and `city` could be wiped. Use **PATCH** to change only the email.)*

## Day 2 Wrap-up

### Day 2 is complete

You've covered all 7 concepts:

1. What happens when you type a URL
2. HTTP/1.1 vs 2 vs 3, and TCP vs UDP
3. Load balancers
4. Reverse proxy, forward proxy, API gateway
5. REST vs gRPC vs GraphQL
6. Real-time options (polling, long polling, SSE, WebSockets)
7. API design (pagination, idempotency, versioning, errors, PUT vs PATCH)

### Practice for the rest of today (about 45 min)

- Design the API for a **"create order"** endpoint that is safe to retry. Include the URL, method, idempotency key, success response, and two error responses.
- Choose the protocol for: a chat app, a stock ticker, and a 2 GB file upload, with one line of reasoning each.
- Write your one-page notes, one line per concept.
