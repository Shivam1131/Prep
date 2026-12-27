# System Design Study Notes

**Day 1: How to Approach a Design Interview**

## Syllabus for Day 1

Each day follows the same 2-hour split: 45 min learn, 45 min practice, 30 min notes.

### Topics

- Functional vs non-functional requirements (scalability, availability, latency, consistency, durability)
- The 5-step framework: clarify requirements, estimate scale, high-level design, deep dive, trade-offs and bottlenecks
- Back-of-envelope math: QPS, peak vs average, storage per year, bandwidth, read/write ratio
- Latency numbers every engineer should know (memory vs SSD vs network vs cross-region)
- SLA vs SLO vs SLI, and what "99.9% vs 99.99%" means in downtime per year

### Practice

- Estimate QPS and storage for Twitter, WhatsApp, and a URL shortener.
- Write the 5-step framework from memory.

### You're done when

You can do a full estimation in 5 minutes without a calculator.

## Concept 1: Functional vs Non-Functional Requirements

### The idea in one line

- **Functional requirement** = what the system does.
- **Non-functional requirement** = how well the system does it.

### Simple example: a food delivery app

**Functional (what it does)**

- Users can search restaurants
- Users can place an order
- Users can pay
- Users can track the delivery

**Non-functional (how well it does it)**

- Search results appear in under 300 ms
- The app still works during a dinner-time rush of 1 million users
- Payments are never lost, even if a server crashes
- The app is up 99.99% of the time

If a feature is missing, the app is incomplete. If a non-functional requirement is missing, the app exists but is slow, crashes, or loses data.

### The 5 non-functional requirements you'll hear most

| Name | Plain-English meaning | Example question to ask |
|---|---|---|
| **Scalability** | Can it handle more users or data without breaking? | How many users today, and in 2 years? |
| **Availability** | Is it up and running when users need it? | Can we afford downtime? How much? |
| **Latency** | How fast does it respond? | What's acceptable: 100 ms or 2 seconds? |
| **Consistency** | Does everyone see the same, correct data? | Is a slightly stale view OK? |
| **Durability** | Once saved, is the data never lost? | Can we ever lose an order or payment? |

### Why these matter in an interview

These requirements decide your design. The same app can be built in very different ways:

**Example: "Likes" on a post vs "Balance" in a bank**

- **Likes count:** if it shows 1,002 on one phone and 1,003 on another for a few seconds, nobody cares. So you choose speed and availability, and eventual consistency is fine.
- **Bank balance:** if two screens show different balances, that's a serious problem. So you choose correctness first, and strong consistency is a must.

The features can look similar, but the non-functional needs lead to completely different designs.

### Quick before/after: how to start an interview answer

**Before (weak start)**

> "Okay, I'll use Kafka, Redis, and microservices..."

You've picked tools without knowing the problem.

**After (strong start)**

> "Before designing, let me clarify. Functionally, users can post and view a feed. For scale, how many daily users? Is a feed delayed by a few seconds acceptable? Can we lose a post, or must posts be durable?"

You're showing the interviewer that you think about the problem first.

### Remember this

1. Ask about **features** (functional) first.
2. Then ask about **numbers and quality** (non-functional): users, speed, uptime, data loss.
3. Let the answers decide your design, not the other way around.

### Quick self-check

For a **WhatsApp-like chat app**, name two functional and two non-functional requirements.

*(Example answer: Functional: send a message, see delivery status. Non-functional: messages arrive in under 1 second, messages are never lost.)*

## Concept 2: The 5-Step Framework

### The idea in one line

A system design question is big and vague. The framework is a fixed order of steps, so you never get lost or freeze.

### The 5 steps

| Step | What you do | Time (in a 45 min interview) |
|---|---|---|
| 1. **Clarify requirements** | Ask what to build and how well it must work | ~5 min |
| 2. **Estimate scale** | Rough numbers: users, requests, storage | ~5 min |
| 3. **High-level design** | Draw the main boxes and how they connect | ~10 min |
| 4. **Deep dive** | Go detailed on 1-2 important parts | ~15 min |
| 5. **Trade-offs and bottlenecks** | What can break? What would you improve? | ~5-10 min |

### Example: "Design a URL shortener"

**Step 1: Clarify**

- Functional: create a short link, open a short link and redirect.
- Non-functional: redirects must be very fast, links must never be lost.
- Ask: do links expire? Can users pick a custom alias?

**Step 2: Estimate**

- Say 100 million new links per month, and reads are 100x more than writes.
- So the system is **read-heavy**. That one finding will shape your design.

**Step 3: High-level design**

- Client → Load balancer → App servers → Database
- Add a cache in front of the database because reads dominate.

**Step 4: Deep dive**

- How do we generate short, unique codes? (counter + Base62, or hashing)
- Which database, and what does the schema look like?

**Step 5: Trade-offs**

- Hash approach: simple, but collisions are possible.
- Counter approach: no collisions, but it needs coordination across servers.
- What if the cache goes down? What if one DB node fails?

### Before/after: how an answer sounds

**Before (no framework)**

> "I'll use a database and some servers... and maybe Redis... and then a hash function..."

It jumps around, and the interviewer can't follow.

**After (with framework)**

> "Let me first clarify requirements, then estimate scale, then draw a high-level design, and then we can deep dive into whichever part you find most interesting."

You sound organised, and you've given the interviewer a map. They'll often steer you to the part they care about.

### Common mistakes

- Jumping to Step 3 (drawing boxes) without Steps 1 and 2.
- Spending 25 minutes on requirements and running out of time.
- Going deep on everything instead of picking the 1-2 most important parts.
- Never mentioning trade-offs.

### Remember this

**Clarify → Estimate → Draw → Deep dive → Trade-offs.**

Say the steps out loud at the start. It calms you down and impresses the interviewer.

### Quick self-check

Say the 5 steps from memory, then write one question you'd ask in Step 1 for a **ride-sharing app**.

*(Example: "Do we need to support only cars, or also bikes and autos? And should we handle live driver tracking?")*

## Concept 3: Back-of-Envelope Estimation

### The idea in one line

Before designing, do rough math to learn how big the system is. You don't need exact answers, only the right **order of magnitude** (hundreds? thousands? millions?).

### Why it matters

The numbers change the design:

- 100 requests/sec → one server and one database are fine.
- 100,000 requests/sec → you need caching, many servers, and probably sharding.

### Numbers to remember

**Time**

- 1 day = 86,400 seconds. **Round it to 100,000** to make mental math easy.

**Handy shortcut**

- **1 million requests/day ≈ 12 requests/sec**
- 100 million requests/day ≈ 1,200 requests/sec

**Data sizes**

| Unit | Size |
|---|---|
| 1 KB | thousand bytes |
| 1 MB | million bytes |
| 1 GB | billion bytes |
| 1 TB | trillion bytes |

### The 3 things you estimate

#### 1. QPS (queries per second)

> QPS = requests per day ÷ 100,000

**Peak QPS** is usually **2-3x** the average, because traffic isn't flat. Design for peak, not average.

#### 2. Storage

> Storage = number of items × size per item × how long you keep them

#### 3. Bandwidth

> Bandwidth = QPS × size of each request or response

### Worked example: URL shortener

**Given (assumptions you state out loud)**

- 100 million new links per month
- Reads are 100x writes
- Each link record is about 500 bytes

**QPS**

- Writes: 100M ÷ 30 days ≈ 3.3M/day → about **40 writes/sec**
- Reads: 40 × 100 = **4,000 reads/sec**
- Peak reads (2x): about **8,000/sec**

**Storage**

- 100M × 500 bytes = 50 GB per month
- × 12 = **600 GB per year**
- × 5 years = **about 3 TB**

**Bandwidth**

- 4,000 reads/sec × 500 bytes = **2 MB/sec**. That's tiny.

**What we learned**

- The system is **read-heavy** (4,000 vs 40), so use a cache.
- 3 TB over 5 years fits on a modest database, so we may not need sharding on day one.
- Bandwidth is not a concern.

Those 3 sentences are what the interviewer wants. The math is only a tool to reach them.

### Before/after: how an answer sounds

**Before**

> "It'll be a lot of traffic, so we need to scale."

This says nothing the interviewer can use.

**After**

> "That's about 4,000 reads per second at peak 8,000. Storage is around 3 TB over five years. So it's read-heavy, and a cache will absorb most of the load."

It's specific, and it leads straight into the design.

### Tips

- **Round aggressively.** Use 100,000 for seconds in a day, and 1 million instead of 1,048,576.
- **Say your assumptions out loud.** "Let me assume 500 bytes per record." The interviewer can correct you.
- **Write units everywhere** (KB, MB, per sec, per day). Most mistakes come from mixed units.
- **Don't spend more than 5 minutes** on this.

### Remember this

**QPS = per day ÷ 100,000. Peak = 2-3x. Storage = items × size × years.** Then say what the numbers mean for the design.

### Quick self-check

An app has **10 million daily users**, and each user makes **10 requests per day**. What are the average and peak QPS?

*(Answer: 100M requests/day ÷ 100,000 = about **1,000 QPS** average. Peak is about **2,000-3,000 QPS**.)*

## Concept 4: Latency Numbers Every Engineer Should Know

### The idea in one line

Some operations are fast and some are painfully slow, and the gap is huge. Good design avoids the slow ones wherever it can.

### The numbers (rounded, easy to remember)

| Operation | Approx. time |
|---|---|
| Read from CPU cache | ~1 ns |
| Read from main memory (RAM) | ~100 ns |
| Read from SSD | ~100 µs (0.1 ms) |
| Network round trip inside the same data center | ~0.5 ms |
| Read from a spinning hard disk (seek) | ~10 ms |
| Network round trip across continents | ~150 ms |

*(1 ms = 1,000 µs, and 1 µs = 1,000 ns)*

You don't need exact values. Remember the **order**: memory is far faster than SSD, SSD is far faster than a network call, and a network call is far faster than a cross-continent call.

### Making the gap feel real

Imagine **1 nanosecond = 1 second**. Then:

| Operation | If 1 ns = 1 second |
|---|---|
| RAM read | ~2 minutes |
| SSD read | ~1 day |
| Same data center round trip | ~6 days |
| Hard disk seek | ~4 months |
| Cross-continent round trip | ~5 years |

So "just call another region" isn't a small cost. It's the difference between a coffee break and years of waiting.

### What this teaches us about design

**1. Keep hot data in memory**

This is why caches like Redis exist. A RAM lookup is thousands of times faster than a disk read.

**2. Avoid many small network calls**

Each call inside a data center costs about 0.5 ms. These add up when calls happen one after another.

Before: a page makes 20 sequential service calls at 2 ms each = **40 ms** wasted on waiting.

After: make independent calls in parallel, or combine them into one call = **~2-5 ms**.

**3. Keep users close to your servers and data**

A user in India calling a server in the US pays ~200 ms each time. Use a CDN or deploy in a nearby region.

**4. Sequential disk access beats random access**

Reading data in order is much faster than jumping around. This is why logs (like Kafka) and LSM-tree databases are so fast at writing.

**5. Compress data before sending it over the network**

Smaller data means less time on the wire.

### Before/after: how an answer sounds

**Before**

> "We'll fetch the user profile from the database on every request."

**After**

> "Profiles are read often and change rarely, so I'll cache them in Redis. That turns a ~5 ms disk-backed query into a sub-millisecond memory read."

You're now backing a design decision with numbers.

### Remember this

**Memory ≪ SSD ≪ network in the same data center ≪ hard disk ≪ cross-continent network.**

Whenever you can, avoid disk and avoid distance.

### Quick self-check

A request needs data from **5 microservices**, called **one after another**, each taking **10 ms**. How long does it take? How can you make it faster?

*(Answer: 5 × 10 = **50 ms**. If the calls don't depend on each other, make them in **parallel**, and the total drops to about **10 ms**.)*

## Concept 5: SLI, SLO, SLA and "the Nines"

### The idea in one line

These are three ways to **measure, target, and promise** how reliable a system is.

### The three terms

| Term | Full name | Plain meaning | Who cares |
|---|---|---|---|
| **SLI** | Service Level Indicator | The **measurement** (what is actually happening) | Engineers |
| **SLO** | Service Level Objective | The **target** you aim for | Engineering and product |
| **SLA** | Service Level Agreement | The **promise to customers**, with a penalty if broken | Business and legal |

### Simple example: a payment API

- **SLI (measure):** the percentage of requests that succeed. Last month it was 99.95%.
- **SLO (target):** "99.9% of requests should succeed each month."
- **SLA (promise):** "If we drop below 99.5%, customers get a refund."

Notice that the SLA is usually **looser** than the SLO. You aim higher internally so you have a safety margin before you break the promise.

*Think of it like this: SLI is your speedometer, SLO is the speed you plan to drive, and SLA is the legal speed limit.*

### What "the nines" really mean

"99.9% available" sounds nearly perfect, but look at the downtime allowed:

| Availability | Downtime per year | Downtime per month |
|---|---|---|
| 99% ("two nines") | ~3.65 days | ~7 hours |
| 99.9% ("three nines") | ~8.8 hours | ~44 minutes |
| 99.99% ("four nines") | ~53 minutes | ~4.4 minutes |
| 99.999% ("five nines") | ~5 minutes | ~26 seconds |

**Each extra nine is about 10x harder and more expensive.** Going from 99.9% to 99.99% means you need redundancy, automatic failover, no manual deployments, and multi-zone setups.

### Error budget (a handy idea)

If your SLO is 99.9%, you're allowed **0.1% failure**. That's your **error budget**, about 44 minutes per month.

- Budget left? You can ship new features and take risks.
- Budget used up? Pause releases and focus on stability.

### Latency SLOs use percentiles, not averages

Average latency hides bad experiences.

**Example:** 99 requests take 100 ms and 1 request takes 10 seconds. The average looks fine (about 200 ms), but one user in a hundred is having a terrible time.

So we say things like:

- **p50** = the typical user (half are faster)
- **p95** = 95% of requests are faster than this
- **p99** = 99% of requests are faster than this

A good SLO sounds like: **"99% of requests complete in under 300 ms."**

### Before/after: how an answer sounds

**Before**

> "The system should be highly available and fast."

That's vague, and nobody can test it.

**After**

> "I'll target 99.99% availability, which allows about 4 minutes of downtime a month, and p99 latency under 300 ms. That means multiple availability zones and no single point of failure."

It's measurable, and it points straight to design choices.

### Remember this

- **SLI** = what we measure, **SLO** = what we aim for, **SLA** = what we promise.
- Each extra nine costs about 10x more effort.
- Use **p95/p99**, not averages, for latency.

### Quick self-check

Your SLO is **99.9% monthly availability**. The service was down for **1 hour** this month. Did you meet the SLO?

*(Answer: **No.** 99.9% allows about 44 minutes of downtime per month, and 1 hour is over that, so the error budget is used up.)*

## Day 1 Wrap-up

### Day 1 is complete

You've covered all five concepts:

1. Functional vs non-functional requirements
2. The 5-step framework
3. Back-of-envelope estimation
4. Latency numbers
5. SLI, SLO, SLA and the nines

### Practice for the remaining time today (about 30-45 min)

- Estimate QPS and storage for **WhatsApp** (assume 500 million daily users, 40 messages each, 100 bytes per message).
- Write the 5 steps from memory.
- Write your one-page notes: one line per concept.
